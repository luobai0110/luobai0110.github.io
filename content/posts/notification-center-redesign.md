---
title: '通知中心重构设计：Java MVP + RabbitMQ + Go 多消费者'
date: '2026-12-28T17:43:20+08:00'
categories: ['架构设计']
tags: ['通知中心', 'RabbitMQ', 'Outbox', '消息队列', 'Java', 'Go', 'MCP']
description: '把现有 notify-mcp 的通知能力完整重构为接收与发送解耦的通知中心：PostgreSQL Transactional Outbox 可靠受理，RabbitMQ 按渠道分发，Java Worker 先行闭环，Go Worker 按同一契约加入多消费者竞争消费。'
ShowToc: true
---

## 1. 背景与目标

现有通知能力通过 `notify-mcp` 暴露给智能体，支持 Gotify 和邮件。此次不是增量修补，而是完全重构通知中心。

MVP 的核心目标：

1. 接收与发送解耦，外部渠道故障不阻塞通知受理。
2. 从第一版引入独立消息队列，而不是用内存队列或数据库轮询代替 MQ。
3. 支持可靠发布、消费确认、延迟重试和死信处理。
4. Java 先实现完整闭环，后续 Go 实现相同功能的消费者。
5. Java 与 Go 可以竞争消费同一队列，学习多语言协作和并发处理。
6. 保留现有 MCP 的目标路由体验，同时把同步发送语义改为异步受理。

非 MVP 目标：

- 大规模事件回放与流式分析；
- 复杂订阅、模板编排和跨渠道自动降级；
- 精确一次外部投递；
- 一开始拆成大量微服务；
- 为每个业务目标创建独立队列。

## 2. 现有 notify-mcp 契约

当前公开工具为：

```text
send_notification(title, message, target?)
list_targets()
```

已核对的目标配置：

```text
life → gotify + email
work → email
默认目标 → life
```

现有 `send_notification` 的描述表明它会返回每个渠道的发送结果，属于同步发送契约。

重构后保留：

- `title`、`message`、`target` 参数；
- `life`、`work` 等业务目标抽象；
- 一个目标映射多个渠道；
- 不向调用方暴露 Token、SMTP 密码等凭据。

重构后改变：

- 工具调用只等待可靠受理，不等待 Gotify/SMTP 最终发送；
- 返回 `notificationId` 和各渠道初始状态；
- 新增状态查询能力；
- 发送、重试、死信由新通知中心统一负责。

## 3. 总体推荐架构

```text
智能体 / 其他服务
        │
        │ MCP 或 HTTP
        ▼
notify-mcp ──→ Notification API
                    │
                    │ 同一数据库事务
                    ├─ 保存通知与渠道投递记录
                    └─ 写入 Outbox
                    │
                    ▼
              Outbox Publisher
                    │ Publisher Confirm
                    ▼
                RabbitMQ
          ┌─────────┴─────────┐
          ▼                   ▼
    Gotify Queue          Email Queue
          │                   │
     Java / Go Workers  Java / Go Workers
          │                   │
          ▼                   ▼
        Gotify              SMTP
```

核心组件：

- **notify-mcp**：MCP 协议适配器，调用 Notification API。
- **Notification API**：鉴权、校验、目标解析、幂等、状态查询和可靠受理。
- **PostgreSQL**：保存通知、投递状态和 Outbox。
- **Outbox Publisher**：把已提交事件可靠发布到 RabbitMQ。
- **RabbitMQ**：渠道任务分发、重试路由和死信路由。
- **Delivery Worker**：消费任务、调用渠道、更新状态并确认消息。

MVP 可以先部署为：

```text
notification-api       API + Outbox Publisher
notification-worker    Java Worker
rabbitmq
postgresql
```

API 与 Publisher 先在同一进程内运行，Worker 独立部署。这样已经具备真正的 MQ 和独立消费者，又避免过早承担过多微服务运维成本。

## 4. MQ 选型

### 4.1 推荐 RabbitMQ

当前需求本质上是可靠任务分发：

```text
一条投递任务
→ 被某个消费者处理
→ 成功确认
→ 失败重试
→ 最终进入死信
```

RabbitMQ 对任务队列、手动确认、prefetch、死信和多消费者竞争处理支持直接，适合 Java/Go 混合消费。

| 方案 | 结论 | 原因 |
|---|---|---|
| RabbitMQ | MVP 推荐 | 任务分发、ACK、重试、死信和并发控制直观 |
| Redis Streams | 可选 | 已有 Redis 时方便，但可靠消费细节需要更多自行约束 |
| Kafka | 暂不推荐 | 更适合事件日志、高吞吐和回放 |
| NATS JetStream | 可选 | 较轻量，但当前重试/死信模型不如 RabbitMQ 直观 |
| 云托管队列 | 取决于环境 | 运维省心，但绑定云平台 |

如果现有基础设施已经强制使用其他 MQ，应保留本文的 Outbox、幂等、状态机和重试原则，再映射到对应产品能力。

### 4.2 队列类型

主队列、重试队列和死信队列建议使用持久化 Quorum Queue。

开发环境可单节点运行；生产环境再使用至少三节点集群，让复制和高可用真正生效。单节点上的 Quorum Queue 不等于高可用，只是提前采用正确的队列类型。

## 5. 为什么必须使用 Transactional Outbox

引入 MQ 后，最危险的设计是裸双写：

```text
1. 保存通知到数据库
2. 发布消息到 RabbitMQ
```

可能出现：

```text
数据库提交成功 → 进程崩溃 → MQ 没收到消息
```

也可能出现：

```text
MQ 已接收 → 数据库事务回滚 → 查询系统找不到通知
```

数据库事务无法覆盖 RabbitMQ，因此推荐 Transactional Outbox。

API 在一个本地事务中写入：

```text
notifications
deliveries
outbox_events
```

伪代码：

```java
@Transactional
public AcceptResult accept(NotificationCommand command) {
    Notification notification = saveNotification(command);
    List<Delivery> deliveries = createDeliveries(notification, command.target());

    for (Delivery delivery : deliveries) {
        saveDelivery(delivery);
        saveOutboxEvent(DeliveryRequested.from(delivery));
    }

    return AcceptResult.accepted(notification, deliveries);
}
```

事务提交后，Publisher 异步发布到 RabbitMQ，并等待 Publisher Confirm。确认后标记 Outbox 已发布。

这保证：只要通知被接受，待发布事件就一定与通知一起持久化。

但仍可能重复发布：

```text
RabbitMQ 已确认接收
Publisher 尚未更新 Outbox
Publisher 崩溃
重启后再次发布
```

所以整体语义是：

```text
可靠受理 + 至少一次发布 + 至少一次投递
```

消费者必须幂等。

## 6. 领域模型

### 6.1 Notification 与 Delivery

Notification 表示业务上的一次通知请求：

```text
“构建失败，请通知 life 目标。”
```

Delivery 表示某个渠道的一次具体投递：

```text
notification N1
├── delivery D1：Gotify
└── delivery D2：Email
```

每个 Delivery 独立维护状态、尝试次数和错误。Gotify 成功不应因邮件失败而重新发送。

### 6.2 核心表

概念性结构如下，不是完整生产迁移脚本：

```sql
CREATE TABLE notifications (
    id              UUID PRIMARY KEY,
    source          VARCHAR(100) NOT NULL,
    idempotency_key VARCHAR(200) NOT NULL,
    request_hash    CHAR(64) NOT NULL,
    target          VARCHAR(100) NOT NULL,
    title           TEXT NOT NULL,
    message         TEXT NOT NULL,
    content_type    VARCHAR(30) NOT NULL DEFAULT 'text/plain',
    metadata        JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (source, idempotency_key)
);

CREATE TABLE deliveries (
    id                UUID PRIMARY KEY,
    notification_id   UUID NOT NULL REFERENCES notifications(id),
    channel           VARCHAR(30) NOT NULL,
    target_ref        VARCHAR(200) NOT NULL,
    status            VARCHAR(30) NOT NULL,
    attempt_count     INTEGER NOT NULL DEFAULT 0,
    max_attempts      INTEGER NOT NULL DEFAULT 8,
    next_attempt_at   TIMESTAMPTZ,
    last_error_code   VARCHAR(100),
    last_error_detail TEXT,
    result_certainty  VARCHAR(30),
    provider_receipt  TEXT,
    created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    finished_at       TIMESTAMPTZ,
    UNIQUE (notification_id, channel, target_ref)
);

CREATE TABLE outbox_events (
    id              UUID PRIMARY KEY,
    aggregate_id    UUID NOT NULL,
    event_type      VARCHAR(100) NOT NULL,
    schema_version  INTEGER NOT NULL,
    payload         JSONB NOT NULL,
    status          VARCHAR(30) NOT NULL,
    attempt_count   INTEGER NOT NULL DEFAULT 0,
    next_attempt_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    published_at    TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

可选增加 `delivery_attempts` 保存每次尝试历史。MVP 也可以先在 `deliveries` 保存最近错误，并用结构化日志保留历史。

### 6.3 目标配置

`life`、`work` 是路由配置，不是 MQ 队列，也不应在消息中携带真实凭据。

示例：

```yaml
targets:
  life:
    default: true
    channels:
      - type: gotify
        targetRef: life-gotify
      - type: email
        targetRef: life-mailbox
  work:
    channels:
      - type: email
        targetRef: work-mailbox
```

`targetRef` 引用服务端安全配置。Gotify Token、SMTP 密码和真实收件人应由环境变量或密钥管理系统提供，不写入每条消息，不输出到日志。

## 7. API 与 MCP 契约

### 7.1 提交通知

```http
POST /v1/notifications
Authorization: Bearer <service-token>
Idempotency-Key: build-1234-failed
Content-Type: application/json
```

```json
{
  "title": "构建失败",
  "message": "main 分支构建失败，请查看流水线。",
  "target": "life",
  "contentType": "text/plain",
  "metadata": {
    "project": "demo",
    "branch": "main",
    "pipelineId": "1234"
  }
}
```

返回：

```http
HTTP/1.1 202 Accepted
```

```json
{
  "notificationId": "7e90c5a4-4d7b-4f63-a650-8eb9368f4201",
  "status": "ACCEPTED",
  "deliveries": [
    {
      "deliveryId": "d4df9ff1-6dc7-4fb0-b45a-d56a8d208a73",
      "channel": "gotify",
      "status": "ACCEPTED"
    },
    {
      "deliveryId": "a8a98467-65db-4bc5-a4a2-128ce69f1cf2",
      "channel": "email",
      "status": "ACCEPTED"
    }
  ]
}
```

`ACCEPTED` 表示已可靠入库并写入 Outbox，不表示已经送达，也不宜在 Publisher Confirm 前冒充 `QUEUED`。

### 7.2 查询状态

```http
GET /v1/notifications/{notificationId}
```

返回每个渠道的独立状态、尝试次数、下一次重试时间和最近错误。

### 7.3 MCP 工具

保留：

```text
send_notification(title, message, target?)
list_targets()
```

新增：

```text
get_notification_status(notificationId)
```

`send_notification` 内部调用 Notification API，返回异步受理结果。

如果某些调用方需要短暂等待，可提供可选参数：

```text
waitForCompletionMs = 3000
```

其语义只能是：先受理，再短时间查询状态；超时仍返回 `ACCEPTED` 或 `PROCESSING`，不能退化为无限同步发送。

### 7.4 请求幂等

同一调用方的相同幂等键和相同请求内容，应返回原通知。

同一幂等键配不同内容，应返回 `409 Conflict`，不能静默复用旧消息。

请求幂等与外部投递去重是两件事：前者可在数据库中严格保证，后者受外部渠道能力限制。

## 8. RabbitMQ 拓扑

### 8.1 按渠道拆队列

```text
notification.delivery.gotify
notification.delivery.email
```

不要把所有渠道放进一个队列。拆分后可以：

- 避免 SMTP 慢请求阻塞 Gotify；
- 分别设置并发和 prefetch；
- 单独暂停某渠道；
- 分别观察积压和失败率；
- 让 Go 先只实现 Gotify Worker。

### 8.2 Exchange 与 Routing Key

```text
notification.delivery.exchange
    ├─ gotify → notification.delivery.gotify
    └─ email  → notification.delivery.email

notification.retry.exchange
    ├─ gotify.10s → notification.retry.gotify.10s
    ├─ gotify.1m  → notification.retry.gotify.1m
    ├─ email.10s  → notification.retry.email.10s
    └─ email.1m   → notification.retry.email.1m

notification.dead.exchange
    ├─ gotify → notification.dead.gotify
    └─ email  → notification.dead.email
```

重试队列到期后回到 Delivery Exchange。死信队列用于人工检查和受控重投。

### 8.3 不按 target 建队列

```text
life
├─ Gotify Delivery → gotify queue
└─ Email Delivery  → email queue

work
└─ Email Delivery  → email queue
```

否则每增加一个目标都要创建队列，拓扑会迅速膨胀。

## 9. 跨语言消息契约

消息体使用版本化 JSON，AMQP Header 放少量路由与追踪信息。

```json
{
  "schemaVersion": 1,
  "eventId": "evt-01",
  "eventType": "notification.delivery.requested",
  "notificationId": "notif-01",
  "deliveryId": "delivery-01",
  "source": "agent-runtime",
  "target": "life",
  "channel": "gotify",
  "targetRef": "life-gotify",
  "attempt": 1,
  "maxAttempts": 8,
  "createdAt": "2026-12-28T09:40:00Z",
  "traceId": "trace-01",
  "payload": {
    "title": "构建失败",
    "message": "main 分支构建失败，请查看流水线。",
    "contentType": "text/plain",
    "channelOptions": {
      "priority": 8
    }
  }
}
```

AMQP 属性：

```text
content_type      application/json
delivery_mode     persistent
message_id        eventId
correlation_id    notificationId
type              notification.delivery.requested
```

自定义 Header：

```text
x-schema-version
x-delivery-id
x-attempt
x-source
x-trace-id
```

Java 和 Go 必须一致理解：

- `deliveryId` 是业务幂等键；
- `eventId` 标识一次发布事件，重试时可以变化；
- `attempt` 是业务尝试次数；
- `channel` 决定适配器；
- `targetRef` 引用服务端安全配置；
- 时间统一使用 UTC；
- 未知字段应兼容忽略；
- 不支持的 `schemaVersion` 应进入死信，而不是猜测解析。

不要共享 Java Entity 或 Go Struct 作为协议。应共享 JSON Schema、协议文档、状态转换规则和契约测试样例。

## 10. 投递状态机

```text
ACCEPTED
   │ Outbox Publisher 开始发布
   ▼
PUBLISHING
   │ Publisher Confirm
   ▼
QUEUED
   │ Worker 领取
   ▼
PROCESSING
   ├─ 成功 → SUCCEEDED
   ├─ 临时失败且未超限 → RETRY_WAIT → QUEUED
   └─ 永久失败或超过最大次数 → DEAD
```

状态含义：

| 状态 | 含义 |
|---|---|
| `ACCEPTED` | 已入库和写入 Outbox |
| `PUBLISHING` | 正在发布到 MQ |
| `QUEUED` | 已收到 Publisher Confirm |
| `PROCESSING` | Worker 已领取并处理 |
| `RETRY_WAIT` | 重试事件已可靠入队，等待到期 |
| `SUCCEEDED` | 渠道适配器确认成功 |
| `DEAD` | 不再自动重试，等待人工处理 |

另记录：

```text
resultCertainty = CONFIRMED | UNKNOWN
```

SMTP 或 Gotify 超时后，外部可能已经接收消息，应记录 `UNKNOWN`，不能断言肯定失败。

状态更新应幂等，例如：

```sql
UPDATE deliveries
SET status = 'SUCCEEDED',
    updated_at = now(),
    finished_at = now()
WHERE id = :deliveryId
  AND status <> 'SUCCEEDED';
```

重复消息到达时，先检查是否已成功，避免再次调用外部渠道。

## 11. 重试机制

### 11.1 不要立即无限 requeue

错误示例：

```java
catch (Exception e) {
    channel.basicNack(tag, false, true);
}
```

如果 SMTP 持续故障，会形成：

```text
消费 → 失败 → 立即重入队 → 再消费 → 再失败
```

这会浪费 CPU，并冲击外部服务。

### 11.2 显式延迟重试

Worker 遇到临时错误时：

1. 计算下一次重试时间；
2. 构造 `attempt + 1` 的新事件；
3. 发布到 Retry Exchange；
4. 等待 Publisher Confirm；
5. 更新投递记录为 `RETRY_WAIT`；
6. ACK 原消息。

```text
主队列消息
   │
   ├─ 发送成功 → 更新 SUCCEEDED → ACK
   ├─ 永久失败 → 发布 DEAD → Confirm → ACK
   └─ 临时失败 → 发布 RETRY → Confirm → ACK
```

关键顺序：

> 先确认下一条消息已经可靠写入 MQ，再 ACK 当前消息。

如果重试事件发布失败，不要 ACK 原消息，让 RabbitMQ 在连接断开或拒绝后重新投递。该过程仍可能产生重复，因此数据库状态更新必须幂等。

### 11.3 错误分类

| 错误 | 行为 |
|---|---|
| 网络超时、连接失败 | 延迟重试 |
| Gotify 5xx | 延迟重试 |
| HTTP 429 | 优先遵循 `Retry-After` |
| SMTP 临时 4xx | 延迟重试 |
| 非法目标、永久性 SMTP 5xx | 进入死信 |
| 认证配置错误 | 死信并告警 |
| 达到最大尝试次数 | 进入死信 |
| 无法解析或不支持的协议版本 | 进入死信 |

### 11.4 退避策略

```text
delay = min(10s × 2^(attempt - 1), 30min) + jitter
```

MVP 可使用固定延迟档位：

```text
10s
1m
5m
30m
```

Worker 选择最接近的档位。每个档位使用独立 TTL 队列，到期后通过 DLX 回到主交换机。

优点：

- Java/Go 都只需标准 AMQP；
- 不依赖延迟消息插件；
- 不绑定较新 RabbitMQ 版本的原生延迟能力；
- 避免同一队列中不同 per-message TTL 导致队头阻塞。

如果最终部署版本明确支持 Quorum Queue 原生 delayed retry，可以再评估替换；它提供线性退避，不应与本文的指数退避策略混为一谈。

## 12. 死信处理

每渠道独立死信队列：

```text
notification.dead.gotify
notification.dead.email
```

死信至少保留：

```text
notificationId
deliveryId
channel
attempt
lastErrorCode
lastErrorDetail
firstFailedAt
lastFailedAt
originalPayload
```

来源包括：

- 超过最大重试次数；
- 永久性渠道错误；
- 无法解析的消息；
- 不支持的协议版本；
- Broker 检测到的毒消息循环。

重要通知的 Quorum Queue DLX 建议配置为 at-least-once dead-lettering，而不是默认 at-most-once。官方文档要求配合 `overflow=reject-publish`，并建议设置长度上限，防止死信转移失败时源队列无限堆积。

人工重投不应直接把死信原样扔回主队列，而应：

```text
校验当前目标和配置
→ 创建新的 retry event
→ 保留原 deliveryId
→ 记录人工操作审计
→ 重置或调整剩余尝试次数
```

## 13. 多消费者并发规则

RabbitMQ 会把同一队列中的消息分发给多个消费者：

```text
notification.delivery.gotify
    ├─ Java Worker A
    ├─ Java Worker B
    └─ Go Worker C
```

必须遵守：

1. **关闭自动 ACK**：只有完成业务处理后才确认。
2. **有限 prefetch**：避免单个 Worker 拉取过多消息。
3. **每渠道独立并发限制**：Gotify 和 SMTP 不共用线程池。
4. **同一 Channel ACK**：AMQP 0-9-1 的 deliveryTag 只在对应 Channel 内有效。
5. **逐条确认**：MVP 使用 `multiple=false`，避免误批量 ACK。
6. **优雅停机**：停止接收新消息，等待在途任务完成或超时，再关闭连接。
7. **背压**：不要在 Worker 内存中建立无界任务缓冲。

初始配置示例：

```yaml
workers:
  gotify:
    concurrency: 4
    prefetch: 8
  email:
    concurrency: 2
    prefetch: 2
```

这些只是起点，应根据实际渠道承载能力调整。

Publisher Confirm 与 Consumer Ack 是两套独立机制：前者确认消息进入 Broker，后者确认消费者处理完成，不能互相替代。

## 14. 渠道适配器

统一接口：

```java
public interface ChannelAdapter {
    ChannelType type();
    SendResult send(DeliveryContext context);
}
```

结果分为：

```text
Success
RetryableFailure
PermanentFailure
```

Gotify Adapter：

```text
读取目标配置
→ 构造标题、正文、优先级
→ POST 到配置的 Gotify 消息接口
→ 设置连接和读取超时
→ 将 HTTP 状态映射为统一结果
```

Email Adapter：

```text
读取收件人和 SMTP 配置
→ 构造 MIME 邮件
→ 设置主题、正文和业务标识头
→ 发送邮件
→ 将 SMTP 异常映射为统一结果
```

MVP 先支持纯文本。HTML、附件、抄送密送后续扩展；附件会显著增加存储、安全和大小限制问题。

所有外部调用必须有连接、读取和总时限。不要让任务执行时间无限超过 Broker 的消费超时或连接恢复窗口。

## 15. 投递语义与幂等边界

即使使用 RabbitMQ，也存在：

```text
Gotify 已收到消息
Worker 崩溃
没有 ACK
RabbitMQ 重新投递
用户收到重复通知
```

或者：

```text
SMTP 已接受邮件
网络超时
Worker 认为失败
稍后重试
```

因此系统承诺：

> 请求可靠受理，消息至少一次投递，消费者尽量幂等，允许极端故障下重复通知。

降低重复的措施：

- 用 `deliveryId` 做数据库去重；
- 已成功任务不再发送；
- 给 Gotify/邮件附带稳定业务标识；
- 对不确定结果记录 `UNKNOWN`；
- 未来使用渠道原生幂等能力（若支持）。

不能声称普通 MQ + ACK 就能实现外部渠道精确一次。验证码、扣款指令等不允许重复副作用的消息，不应直接套用普通通知重试方式。

## 16. Java 工程边界

建议一个 Java 仓库包含两个可启动模块：

```text
notification-platform
├── notification-api
│   ├── controller
│   ├── application
│   ├── target-routing
│   ├── idempotency
│   ├── persistence
│   └── outbox-publisher
│
├── notification-worker
│   ├── amqp-consumer
│   ├── delivery-application
│   ├── retry-policy
│   ├── channel-adapter
│   │   ├── gotify
│   │   └── email
│   └── status-reporter
│
└── notification-contract
    ├── event-schema
    ├── error-codes
    └── test-fixtures
```

技术组合：

```text
Java 21 LTS
Spring Boot
Spring AMQP
PostgreSQL
Flyway
RabbitMQ Quorum Queues
Jakarta Mail / Spring Mail
Java HTTP Client
Micrometer
```

具体 Spring Boot、RabbitMQ 和客户端版本应在实施时根据兼容性确定，不在设计阶段臆造版本组合。

`notification-contract` 的重点不是给 Go 共享 Java 依赖，而是输出语言无关 schema 和测试样例。

## 17. Go 后续接入

Go 直接消费相同队列，而不是调用 Java Worker 内部接口：

```text
RabbitMQ gotify queue
    ├─ Java Gotify Worker
    └─ Go Gotify Worker
```

建议顺序：

1. Go 先实现 Gotify；
2. 使用相同 JSON 消息契约；
3. 使用相同手动 ACK 和 prefetch 规则；
4. 使用相同错误分类与重试档位；
5. 通过全部契约测试后，再加入 Email；
6. 最后做 Java/Go 混合滚动升级测试。

Go 侧可选择成熟 AMQP 0-9-1 客户端，例如 `amqp091-go`；实施前确认维护状态和版本兼容性。

混合消费者验收标准：

- Java/Go 同时在线时，消息被分摊消费；
- 任意 Worker 崩溃，未 ACK 消息重新投递；
- 两边识别相同错误码；
- 两边都不会立即 requeue 风暴；
- 两边都先发布重试事件并等待 Confirm，再 ACK；
- 已成功 Delivery 不会被重复发送；
- 旧版本 Worker 遇到新 schema 能安全拒绝或死信；
- Go 下线不影响 Java 继续消费。

## 18. 迁移路径

### 阶段 1：建立新核心

完成：

```text
Notification API
PostgreSQL + Outbox
RabbitMQ
Java Gotify Worker
Java Email Worker
```

旧 notify-mcp 暂时保留。

### 阶段 2：替换 MCP 内部实现

保持工具参数兼容，内部改为调用新 API。返回新增 `notificationId`、`status`、`deliveries`，并增加状态查询工具。`list_targets()` 改为读取新服务目标配置。

### 阶段 3：切换调用方

让智能体和其他服务逐步使用异步受理 + 状态查询，不再依赖同步发送结果。

### 阶段 4：加入 Go Worker

先在测试环境验证契约，再混合消费生产队列。

## 19. 观测与测试

### 19.1 指标

```text
notification_accepted_total
outbox_pending_count
outbox_publish_failed_total
delivery_queued_total
delivery_succeeded_total
delivery_failed_total
delivery_retry_total
delivery_dead_total
delivery_duration_seconds
queue_ready_count
queue_unacked_count
queue_oldest_ready_age_seconds
consumer_redelivery_total
```

最有价值的告警：

- Outbox 积压和最老事件年龄；
- 最老待发送任务的等待时间；
- 死信增长速度；
- 某渠道连续失败率；
- unacked 消息异常增长；
- 重复投递次数突然上升。

日志带上：

```text
notificationId
deliveryId
eventId
channel
attempt
workerId
errorCode
traceId
```

不要记录 Token、SMTP 密码、完整邮件正文或敏感收件人信息。

### 19.2 必测场景

1. 相同幂等键、相同请求重复提交；
2. 相同幂等键、不同请求返回冲突；
3. 数据库提交后、MQ 发布前进程崩溃；
4. MQ Confirm 后、Outbox 标记前进程崩溃；
5. Worker 发送成功但 ACK 前崩溃；
6. 重试事件发布失败时原消息不被 ACK；
7. HTTP 429 / 5xx / 超时；
8. SMTP 临时拒绝 / 永久拒绝；
9. 达到最大重试次数进入死信；
10. 死信转移失败时源队列不丢消息；
11. Java/Go 多消费者竞争消费；
12. Java/Go 对同一错误采取一致策略；
13. 滚动升级期间新旧 schema 兼容；
14. MQ 不可用时 API 仍能可靠受理到 Outbox。

## 20. 安全与配置边界

- MCP 和其他服务使用独立服务凭据。
- 调用方只能选择授权目标，不能指定任意 SMTP 服务器或 Gotify URL。
- `targetRef` 由服务端解析，真实地址和凭据不进入消息体。
- 管理接口与提交接口分离权限。
- 死信重投需要审计。
- 限制标题、正文、metadata 和消息总大小。
- 日志和查询结果默认脱敏。
- RabbitMQ 管理接口不暴露给普通调用方。

## 21. 最终决策摘要

1. MQ 选 RabbitMQ，除非现有基础设施强制使用其他产品。
2. MVP 使用 Transactional Outbox，不做数据库和 MQ 裸双写。
3. 按渠道拆队列，`life/work` 只作为目标路由。
4. notify-mcp 保持薄适配器，不承载核心发送和重试逻辑。
5. 重试采用延迟重新发布 + Confirm 后 ACK，不立即无限 requeue。
6. Java 先实现完整闭环，Go 后续加入同一消费组。
7. 系统采用至少一次投递语义，不承诺外部渠道精确一次。

一句话概括：

> 现有 notify-mcp 调用 Java Notification API；API 通过 PostgreSQL Outbox 可靠受理；Outbox Publisher 经 Publisher Confirm 发布到 RabbitMQ；Java Worker 先消费 Gotify/Email 队列，Go 后续按同一协议加入；失败通过延迟重试和死信处理，最终实现接收与发送解耦及多语言并发协作。

## 22. 参考依据

- [RabbitMQ Quorum Queues](https://www.rabbitmq.com/docs/quorum-queues)
- [RabbitMQ Dead Letter Exchanges](https://www.rabbitmq.com/docs/dlx)
- [RabbitMQ Consumer Acknowledgements and Publisher Confirms](https://www.rabbitmq.com/docs/confirms)

以上文档用于确认 Quorum Queue、死信安全策略、发布确认、手动消费确认和 prefetch 的官方语义。具体部署版本、客户端版本、端口、外部服务地址和凭据仍需在实际实施前确认。
