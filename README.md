# my_feed_system

> 独立设计并实现的短视频 Feed 流后端服务，支撑关注流分发、视频详情读取与实时热榜聚合，采用 **Go API 与异步 Worker 双进程解耦**架构，配套 Vue 3 前端与全栈可观测体系。

[![Go](https://img.shields.io/badge/Go-1.25-00ADD8?style=flat-square&logo=go&logoColor=white)](https://go.dev/)
[![Gin](https://img.shields.io/badge/Gin-1.11-008ECF?style=flat-square&logo=go&logoColor=white)](https://gin-gonic.com/)
[![MySQL](https://img.shields.io/badge/MySQL-8.4-4479A1?style=flat-square&logo=mysql&logoColor=white)](https://www.mysql.com/)
[![Redis](https://img.shields.io/badge/Redis-7.4-DC382D?style=flat-square&logo=redis&logoColor=white)](https://redis.io/)
[![RabbitMQ](https://img.shields.io/badge/RabbitMQ-3.13-FF6600?style=flat-square&logo=rabbitmq&logoColor=white)](https://www.rabbitmq.com/)
[![Vue](https://img.shields.io/badge/Vue-3-42B883?style=flat-square&logo=vue.js&logoColor=white)](https://vuejs.org/)
[![Docker Compose](https://img.shields.io/badge/Docker%20Compose-ready-2496ED?style=flat-square&logo=docker&logoColor=white)](https://docs.docker.com/compose/)

---

## 系统架构

```mermaid
flowchart LR
    Client["Web Client (Vue 3)"] --> Nginx["Nginx 反向代理"]
    Nginx --> API["Go HTTP API (Gin + Ristretto L1)"]
    Nginx -. 预签名直传 / 媒体读取 .-> Silo["Silo (S3 对象存储)"]

    API --> MySQL[("MySQL 8.4 (业务库 + Outbox)")]
    API --> Redis[("Redis 7.4 (L2 缓存 / 时间线 / 热榜)")]
    API --> Silo

    MySQL --> Poller["Outbox Poller (两段式 Claim)"]
    Poller --> MQ[("RabbitMQ (事件路由 + 死信队列)")]
    MQ --> Worker["Go Async Worker (写扩散 / 热度 / 转码 / 审核)"]
    Worker --> MySQL
    Worker --> Redis
    Worker --> Silo

    API -. Metrics / Logs .-> Obs["Prometheus + Loki + Alloy + Grafana"]
    Worker -. Logs .-> Obs
```

- **进程解耦**：API 进程专注低延迟同步请求，Worker 进程专注消费异步事件与重任务（粉丝写扩散、热度投影、媒体转码、内容审核、失效广播），共享配置但独立扩缩容。
- **配置边界**：敏感凭据全部经环境变量注入，启动阶段对必填项与 `JWT_SECRET` 长度（≥ 32 位）做 fail-fast 校验，仓库不含任何真实密钥。

---

## 核心架构与工程设计

### 1. 关注流推拉结合（三档分级 + 故障兜底）
- **作者分级策略**：按粉丝量划分为三档（阈值可由 `FEED_FANOUT_PUSH_THRESHOLD` / `FEED_FANOUT_PULL_THRESHOLD` 配置，默认 `5,000` / `100,000`）：
  - **普通作者**：发布时全量写扩散至粉丝收件箱；
  - **中 V 作者**：仅向活跃窗口内（默认 `168h`）的活跃粉丝写扩散，冷粉丝上线后按需回源重建；
  - **大 V 作者**：只写入作者发件箱，由读路径实时拉取合并（限制单次拉取大 V 上限避免读放大）。
- **完整性与降级**：收件箱未满时直接视为内容完整；收件箱截断或 Redis 故障时整页回退 MySQL `(created_at, id)` 游标分页，保证核心功能不降级。
- **核心代码**：[`fanout_store.go`](./backend/internal/feed/fanout_store.go) · [`service.go`](./backend/internal/feed/service.go) · [`fanout_worker.go`](./backend/internal/worker/fanout_worker.go)（测试：[`following_fanout_test.go`](./backend/internal/feed/following_fanout_test.go)、[`service_fallback_test.go`](./backend/internal/feed/service_fallback_test.go)）

### 2. 异步链路最终一致性（Outbox + 幂等消费 + 死信留证）
- **可靠投递**：业务状态变更与 `Outbox` 事件在同一数据库事务内落库；独立 Poller 基于 `lease_token` 执行两段式 claim，并配合锁超时接管与指数退避补投至 RabbitMQ，避免双写不一致与消息丢失。
- **幂等与死信**：消费端基于 `(consumer_group, event_id)` 唯一索引去重；消费失败 `nack` 进入死信队列，由专门的死信消费者按 `body_sha256` 去重落库留证，便于异常排查与重放。
- **核心代码**：[`poller.go`](./backend/internal/outbox/poller.go) · [`repo.go`](./backend/internal/outbox/repo.go) · [`consumer.go`](./backend/internal/mq/consumer.go) · [`processed_message.go`](./backend/internal/mq/processed_message.go) · [`dead_letter_consumer.go`](./backend/internal/mq/dead_letter_consumer.go)

### 3. 视频详情三级缓存（防穿透 / 击穿 / 雪崩）
- **多级缓存链路**：`Ristretto L1（进程内）` → `Redis L2` → `MySQL` 回源，数据变更经 MQ 失效消费者广播同步淘汰缓存。
- **三大并发防护**：
  - **防击穿**：同视频 ID 并发回源通过 `singleflight` 合并为单次 DB 查询，并打点记录复用次数量化效果；
  - **防穿透**：空结果写入短 TTL 负缓存，拦截无效 ID 穿透；
  - **防雪崩**：缓存过期时间统一叠加 `±20%` 随机抖动，打散集中失效峰值。
- **核心代码**：[`detail_cache.go`](./backend/internal/video/detail_cache.go) · [`local_detail_cache.go`](./backend/internal/video/local_detail_cache.go) · [`invalidation_consumer.go`](./backend/internal/video/invalidation_consumer.go) · [`jitter.go`](./backend/internal/cachex/jitter.go)

### 4. 热榜滚动窗口（分钟桶聚合 + 原子去重 + 稳定翻页）
- **原子计分去重**：热度事件写入通过 Redis **Lua 脚本**（`SET NX + ZINCRBY`）保证同一事件在窗口内仅统计一次。
- **滑动窗口与稳定翻页**：事件按分钟桶累计，聚合成 60 桶 `ZUNIONSTORE` 快照（对齐 10 秒边界复用快照，降低高频查询开销）；分页采用 `as_of + offset` 快照锚点，避免榜单实时滚动引发的翻页重复与漏项。
- **核心代码**：[`service.go`](./backend/internal/popularity/service.go) · [`projection_poller.go`](./backend/internal/popularity/projection_poller.go) · [`popularity_worker.go`](./backend/internal/worker/popularity_worker.go)（测试：[`service_test.go`](./backend/internal/popularity/service_test.go)）

---

## 功能范围

| 模块 | 核心能力 |
| --- | --- |
| **账号与认证** | 注册、登录、登出、改名改密、邮箱验证码、Passkey（WebAuthn）、JWT 鉴权 |
| **视频与媒体** | Silo（S3 兼容）预签名分片直传、媒体探测与异步转码、视频生命周期与可见性管理、内容审核 |
| **Feed 与推荐** | 最新流、关注流（推拉结合）、点赞排行、60 分钟热榜、冷启动 / MMR 推荐混排、游标分页 |
| **社交互动** | 点赞、评论与回复、弹幕、私信、关注/取关、消息通知（`@mention`）、举报治理 |
| **工程与治理** | 路由限流 + 全局天花板与异常流量处罚箱、Outbox + 死信留证、Prometheus / Loki / Grafana / `pprof` |

---

## 仓库结构

```text
my_feed_system/
├── backend/                     # Go API (cmd/main.go)、异步 Worker (cmd/worker) 与核心业务模块
│   ├── cmd/                     # API 与 Worker 双进程入口
│   ├── configs/                 # 本地与容器配置模板（环境变量占位符注入）
│   └── internal/                # feed / outbox / mq / video / popularity / worker / middleware 等模块
├── frontend/                    # Vue 3 + TypeScript + Vite 前端应用
├── monitoring/                  # Prometheus、Loki、Grafana Alloy 配置与预置仪表盘
├── nginx/                       # 反向代理与开发辅助配置
├── docker-compose.yaml          # 全栈服务、对象存储与监控栈编排
└── my_feed_system系统设计说明.md # 完整系统设计文档
```

---

## 快速启动（Docker Compose）

### 环境要求
- Docker Engine / Docker Desktop
- Docker Compose v2

### 一键启动

```bash
git clone https://github.com/Lygxiaobai/my_feed_system.git
cd my_feed_system

cp .env.example .env
# 编辑 .env，补齐必填环境变量（见下表）
docker compose up -d --build
```

**必填环境变量**（缺省会在启动阶段直接报错并列出缺失项）：

| 变量 | 说明 |
| --- | --- |
| `MYSQL_ROOT_PASSWORD` | MySQL root 密码 |
| `RABBITMQ_PASSWORD` | RabbitMQ 默认账号 `admin` 的密码 |
| `JWT_SECRET` | JWT 签名密钥（至少 32 位，可用 `openssl rand -base64 48` 生成） |
| `GRAFANA_PASSWORD` | Grafana 管理员密码（账号默认 `GRAFANA_USER=admin`） |
| `SILO_ROOT_USER` / `SILO_ROOT_PASSWORD` | Silo 对象存储管理凭据 |
| `SILO_ACCESS_KEY` / `SILO_SECRET_KEY` | 后端访问对象存储的 S3 Access / Secret Key |

**启动后默认入口**：

| 服务 | 地址 |
| --- | --- |
| Web 前端 | <http://localhost:5173> |
| API 健康检查 | <http://localhost:8080/ping> |
| RabbitMQ 管理台 | <http://localhost:15672> |
| Grafana 监控面板（仅绑定 `127.0.0.1`） | <http://127.0.0.1:3000> |

停止与清理：

```bash
# 仅停止容器
docker compose down

# 连同 MySQL / Redis / RabbitMQ / Silo / 监控数据卷一并清理（谨慎执行）
docker compose down -v
```

---

## 本地开发与验证

1. 准备后端环境变量：

```bash
cd backend
cp .env.example .env
# 填写本地 MYSQL_PASSWORD / RABBITMQ_PASSWORD / JWT_SECRET（至少 32 位）
```

2. 分别启动 API、Worker 与前端：

```bash
# 终端 1：后端 API（默认 127.0.0.1:8081）
cd backend && go run ./cmd

# 终端 2：异步 Worker
cd backend && go run ./cmd/worker

# 终端 3：前端开发服务器（默认 127.0.0.1:5173，代理规则见 frontend/vite.config.ts）
cd frontend && npm install && npm run dev
```

3. 运行测试与构建检查：

```bash
# 后端单元测试
cd backend && go test ./...

# 前端类型检查与生产构建
cd frontend && npm run build
```

---

## 可观测性

Compose 默认拉起 **Prometheus + Loki + Grafana Alloy + Grafana**，且全部仅监听 `127.0.0.1`（远端服务器部署时通过 `ssh -L 3000:127.0.0.1:3000 <server>` 隧道访问），数据源与「Feed 系统总览」/「流量治理」仪表盘自动装配。

| 组件 | 职责 | 保留策略 |
| --- | --- | --- |
| **Prometheus** | 采集 API RED 指标、限流指标与三级缓存 / `singleflight` 命中指标 | 15 天 / 2 GB |
| **Loki** | 汇总容器 JSON 日志，按 `service`、`level` 索引 | 7 天 |
| **Grafana Alloy** | 只读挂载 Docker socket 采集日志（替代已 EOL 的 Promtail），保留 `docker logs` 可用性 | — |
| **Grafana** | 指标可视化与 LogQL 日志排障 | — |

常用排障查询：
- **按 `requestId` 追踪全链路**：`{service=~"backend|worker"} |= "<requestId>"`
- **筛选告警与错误日志**：`{service=~"backend|worker", level=~"ERROR|WARN"}`

---

## 延伸文档

- [系统设计说明](./my_feed_system系统设计说明.md)
- [Docker Compose 编排文件](./docker-compose.yaml)
- [后端配置模板（容器 / 本地）](./backend/configs/config.docker.yaml) · [`config.yaml`](./backend/configs/config.yaml)
