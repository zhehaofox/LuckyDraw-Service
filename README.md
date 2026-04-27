# LuckyDraw Service

LuckyDraw Service 是一个基于 Go 的抽奖后端服务，面向活动抽奖、奖品库存控制、优惠券发放和防刷限流等场景。项目使用 Kratos 作为服务框架，同时提供 HTTP 和 gRPC 接口，数据层依赖 MySQL 与 Redis，并通过定时任务维护抽奖次数、发奖计划和奖品池。

## 功能概览

- 抽奖接口：提供 `v1`、`v2`、`v3` 三套抽奖逻辑，逐步引入缓存和奖品池优化。
- 奖品管理：支持新增单个奖品、批量新增奖品、清空奖品数据。
- 优惠券发放：支持不同优惠券码导入、缓存导入和发放。
- 库存控制：通过数据库原子扣减、Redis 缓存和奖品池减少超发风险。
- 防刷限制：支持用户每日抽奖次数限制、IP 次数限制、用户/IP 黑名单限制。
- 发奖计划：可按周期生成发奖计划，并定时向 Redis 奖品池补充可发放库存。
- 服务治理：支持 Kratos HTTP/gRPC server、日志配置、etcd 注册发现。

## 技术栈

- Go 1.20
- Kratos v2
- Gin
- gRPC / Protobuf
- GORM / MySQL
- Redis
- robfig/cron
- Google Wire

## 项目结构

```text
.
├── api/lottery/v1        # 本地 proto 与生成代码
├── cmd/lotterysvr        # 服务启动入口和 Wire 装配
├── configs               # 默认配置文件
├── internal/biz          # 核心业务逻辑
├── internal/data         # MySQL / Redis 数据访问层
├── internal/interfaces   # Gin HTTP 路由与 handler
├── internal/server       # Kratos HTTP/gRPC server
├── internal/service      # gRPC service 与抽奖流程编排
├── internal/task         # 定时任务调度
├── scripts               # 压测脚本
├── sql                   # 数据库表结构
└── third_party           # proto 依赖
```

## 运行依赖

启动服务前需要准备：

- MySQL，并创建 `lottery_system` 数据库
- Redis
- etcd，供服务注册发现使用
- Go 1.20+

初始化数据库：

```bash
mysql -u root -p lottery_system < sql/lottery.sql
```

按实际环境修改 [configs/config.yaml](configs/config.yaml)：

- `server.http.addr`：HTTP 监听地址，默认 `0.0.0.0:10080`
- `server.grpc.addr`：gRPC 监听地址，默认 `0.0.0.0:10081`
- `data.database`：MySQL 连接配置
- `data.redis`：Redis 连接配置
- `micro.lb.addr`：etcd 地址列表
- `log`：日志级别、路径、滚动策略

## 本地启动

安装或更新依赖：

```bash
go mod download
```

生成代码：

```bash
make all
```

运行服务：

```bash
go run ./cmd/lotterysvr -conf ./configs
```

构建二进制：

```bash
make build
```

## HTTP 接口

默认 HTTP 端口为 `10080`。

健康检查：

```bash
curl http://localhost:10080/ping
```

抽奖接口：

```bash
curl -X POST http://localhost:10080/lottery/v3/get_lucky \
  -H "Content-Type: application/json" \
  -H "User-ID: 1001" \
  -d '{
    "user_name": "alice",
    "ip": "127.0.0.1"
  }'
```

可用抽奖版本：

- `POST /lottery/v1/get_lucky`：基础版，主要依赖数据库查询与扣减。
- `POST /lottery/v2/get_lucky`：缓存优化版，奖品、黑名单、抽奖次数等读取优先走 Redis。
- `POST /lottery/v3/get_lucky`：奖品池优化版，基于 Redis 奖品池控制发放节奏。

管理接口：

| Method | Path | 说明 |
| --- | --- | --- |
| POST | `/admin/add_prize` | 新增单个奖品 |
| POST | `/admin/add_prize_list` | 批量新增奖品 |
| POST | `/admin/clear_prize` | 清空奖品 |
| POST | `/admin/import_coupon` | 导入优惠券 |
| POST | `/admin/import_coupon_cache` | 导入优惠券并写入缓存 |
| POST | `/admin/clear_coupon` | 清空优惠券 |
| POST | `/admin/clear_lottery_times` | 清空用户抽奖次数 |
| POST | `/admin/clear_result` | 清空中奖结果 |

新增奖品示例：

```bash
curl -X POST http://localhost:10080/admin/add_prize \
  -H "Content-Type: application/json" \
  -d '{
    "user_id": 1,
    "prize": {
      "title": "10 元优惠券",
      "img": "",
      "prize_num": 100,
      "prize_code": "0-99",
      "prize_time": 7,
      "prize_type": 2,
      "display_order": 1,
      "begin_time": "2026-01-01T00:00:00+08:00",
      "end_time": "2026-12-31T23:59:59+08:00"
    }
  }'
```

奖品字段说明：

- `prize_num`：奖品总量；大于 `0` 表示限量奖品。
- `prize_code`：中奖编码区间，范围基于 `0-9999`，例如 `0-99` 约等于 1% 概率。
- `prize_time`：发奖周期天数，`v3` 可据此生成分时发奖计划。
- `prize_type`：奖品类型，`0` 虚拟币，`1` 相同券码，`2` 不同券码，`3` 实物小奖，`4` 实物中奖，`5` 实物大奖。

## gRPC 接口

默认 gRPC 端口为 `10081`。服务定义位于 [api/lottery/v1/lottery.proto](api/lottery/v1/lottery.proto)，主要接口为：

```proto
rpc LotteryV1 (LotteryReq) returns (LotteryRsp)
```

当前服务实现使用 `github.com/BitofferHub/proto_center/api/lotterysvr/v1` 中的 proto 包注册 gRPC service，本地 `api/lottery/v1` 可作为接口结构参考。

## 定时任务

配置位于 [configs/config.yaml](configs/config.yaml) 的 `server.task.tasks`：

- `job1`：重置 IP 抽奖次数。
- `job2`：重置用户每日抽奖次数。
- `job3`：重置所有奖品发奖计划。
- `job4`：按计划填充 Redis 奖品池。

任务支持 `once` 和 `cron` 两种类型。`once` 任务执行后，代码会重新注册下一次执行时间。

## 常用 Make 命令

```bash
make init      # 安装 protobuf、kratos、wire 等生成工具
make api       # 生成 API proto 代码和 OpenAPI 文档
make config    # 生成内部配置 proto 代码
make generate  # go mod tidy 并执行 go generate
make all       # 依次执行 api、config、generate
make build     # 构建二进制文件到 bin/
```

## 数据表

[sql/lottery.sql](sql/lottery.sql) 定义了核心表：

- `t_prize`：奖品表
- `t_coupon`：优惠券表
- `t_result`：中奖记录表
- `t_black_user`：用户黑名单表
- `t_black_ip`：IP 黑名单表
- `t_lottery_times`：用户每日抽奖次数表
- `t_user`：用户表

## 备注

- 默认配置文件中包含示例内网地址和密码，部署前请替换为真实环境配置，并避免提交生产密钥。
- Dockerfile 可作为容器化参考，实际使用时请确认暴露端口和启动二进制名称与当前构建结果一致。
