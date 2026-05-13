---
name: rocketmq-configure-attributes
description: |
  This skill helps users choose the right path to Configure message metadata and custom attributes. It covers 3 alternative approaches: [设置/获取标准元数据（ID、Tag）, 管理自定义用户属性, 在构造消息时设置业务标识（Key）], comparing trade-offs in [属性类型（标准 vs 自定义）, 设置时机（构造时 vs 运行时）, 消费者可用性]. Use this skill BEFORE diving into implementation details — it routes you to the appropriate detail skill based on your situation.
  Trigger: 配置消息元数据, 设置消息属性, 如何设置 Tag, 怎样添加自定义属性, 获取消息 ID, message metadata, custom attributes, user properties, set Tag, get Message ID, 消息标签, 消息ID, 业务标识 key, putUserProperty, getUserProperty, getMessageId, getTag, setTag, send, sendAsync, sendOneway, 顺序消息, 事务消息, rocketmq 自定义字段, 消息头设置, how to set message key, can I add custom props, 消息属性怎么传, 配置消息头, assign message tags, define custom message fields, attach metadata to message, 怎么给消息加 key, 如何传自定义参数, 消息的 tag 怎么设, 能加用户属性吗, MessageExt, DefaultMQProducer, msg.putUserProperty, msg.getUserProperty, msg.setTags, msg.getKeys, mesage ID, custome attributes, set tage, get msg id, 搞定消息属性, 弄好自定义字段, 配置 rocketmq 消息头, add custom props to message, rocketmq how to set key, 消息key怎么传, set message business key, 自定义消息头, msg tags 设置, user props in rocketmq
---

# RocketMQ 配置消息元数据与自定义属性 (Configure message metadata and custom attributes)

> 这是一个**路径选择 skill**：帮你在多种实现方式之间做选择。具体操作请跳转到下方推荐的 detail skill。  
> This is a **routing skill**: it helps you pick the right approach. Once you've picked a path, jump to the recommended detail skill for step-by-step instructions.

## 我想做什么 (What You Want to Do)

你想在 RocketMQ 消息中设置或读取元数据，包括内置字段（如 Message ID、Tag）或业务自定义的键值对属性，并确保消费者能正确使用这些信息。

**典型用户问题 (Typical User Questions)**:
- 如何为消息设置 Tag 或 Key？
- 怎样添加自定义消息属性？

## 决策树 (Decision Tree)

按你的情况选择最合适的路径：

- **如果** 你需要通过本地 SDK 方法（如 `getMessageId`, `getTag`, `setTag`）操作 RocketMQ 内置字段 → 使用 设置/获取标准元数据（ID、Tag） (跳转到 `skills/rocketmq/api/rocketmq-metadata/SKILL.md`)
- **如果** 你需要在消息中携带业务自定义的键值对（如 `userId`、`traceId`），并通过 `putUserProperty` / `getUserProperty` 管理 → 使用 管理自定义用户属性 (跳转到 `skills/rocketmq/api/rocketmq-user/SKILL.md`)
- **如果** 你在创建 `Message` 对象时就想指定业务唯一标识（Key），并调用 `send`、`sendAsync` 或 `sendOneway` 发送 → 使用 在构造消息时设置业务标识（Key） (跳转到 `skills/rocketmq/api/rocketmq-message/SKILL.md`)
- **否则 (default)** → 优先使用 **管理自定义用户属性**，因为大多数业务场景需要灵活的自定义属性，且该路径无地域限制、无额外认证依赖。

## 路径对比 (Path Comparison)

| 路径 (Path) | 适合场景 (Best For) | 复杂度 (Complexity) | 需要写代码 (Code Required) | 自动化友好 (Automation) | 关键事实 (Key Fact) | 详细 Skill |
|------------|---------------------|---------------------|---------------------------|------------------------|---------------------|-----------|
| 设置/获取标准元数据（ID、Tag） | 需要使用 RocketMQ 内置的 Tag、Key、Message ID 等字段。 | low | Yes | Yes | 仅支持通过本地 SDK 方法调用（如 `msg.getTag()`），不支持 HTTP API；Tag 长度 ≤255 字符 | `rocketmq/api/rocketmq-metadata` |
| 管理自定义用户属性 | 需要在消息中携带业务自定义的键值对属性。 | low | Yes | Yes | 用户属性 key/value 必须为字符串，value 不宜过大；操作基于 property map，无需网络调用 | `rocketmq/api/rocketmq-user` |
| 在构造消息时设置业务标识（Key） | 在创建消息对象阶段就指定业务唯一标识。 | low | Yes | Yes | 支持多种发送模式（同步、异步、单向、顺序、事务）；消息体默认 ≤4M | `rocketmq/api/rocketmq-message` |

## 路径详解 (Path Details)

### 路径 1: 设置/获取标准元数据（ID、Tag）

**适合 (Best For)**: 需要使用 RocketMQ 内置的 Tag、Key、Message ID 等字段。

**简要说明 (Brief Description)**: 该功能通过本地 SDK 方法调用实现，用于操作消息的内置字段如 Message ID 和 Tag，无需远程 HTTP API 调用。常用方法包括 `getMessageId`、`getTag`、`setTag`、`msg.getTag()` 和 `sendResult.getMessageId()`。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 认证方式 (Auth): 本地 SDK 方法调用，无需网络认证；但创建 Producer/Consumer 时需阿里云 AccessKey 进行实例连接认证
- 可用地域 (Regions): cn-hangzhou, cn-shanghai, cn-beijing

**何时选这条路 (When to Use)**:
- 需要使用 RocketMQ 内置的 Tag、Key、Message ID 等字段进行消息过滤、分类或追踪
- 希望在生产者或消费者端直接通过同步本地方法操作消息元数据

**何时不要选 (When NOT to Use)**:
- 需要携带业务自定义的键值对属性（应使用 rocketmq-user 路径）
- 试图通过 curl 或 HTTP API 操作元数据（不支持）

**已知限制 (Known Limitations)**:
- Tag 只能包含字母、数字、下划线、短横线和点号，长度不超过 255 字符
- 无法通过 REST API 直接获取消息的 ID 或标签，必须通过官方 SDK 在代码中访问

**→ 详细操作 (Detailed Steps)**: See `skills/rocketmq/api/rocketmq-metadata/SKILL.md`

### 路径 2: 管理自定义用户属性

**适合 (Best For)**: 需要在消息中携带业务自定义的键值对属性。

**简要说明 (Brief Description)**: 该功能允许开发者通过 `putUserProperty` 和 `getUserProperty` 方法在消息中设置和读取自定义键值对属性，属于客户端本地同步操作。所有用户属性存储在消息的 property map 中，可在消费端通过 SQL92 表达式过滤。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 认证方式 (Auth): 客户端本地操作，无需网络调用或服务端认证

**何时选这条路 (When to Use)**:
- 需要在消息中携带业务自定义的键值对属性（如 userId、traceId、businessType）
- 希望在消费端基于自定义属性实现业务逻辑或过滤（配合 SQL92 表达式）

**何时不要选 (When NOT to Use)**:
- 仅需使用 RocketMQ 内置的标准元数据（如 Tag、Message ID），此时应使用 rocketmq-metadata 路径
- 试图修改系统属性（如 MSG_TYPE、BORN_TIMESTAMP），这些由 RocketMQ 内部管理

**已知限制 (Known Limitations)**:
- 用户属性的 key 和 value 都必须是字符串类型，且不能为 null
- value 不宜过大，以免影响网络传输性能

**→ 详细操作 (Detailed Steps)**: See `skills/rocketmq/api/rocketmq-user/SKILL.md`

### 路径 3: 在构造消息时设置业务标识（Key）

**适合 (Best For)**: 在创建消息对象阶段就指定业务唯一标识。

**简要说明 (Brief Description)**: 在创建 `Message` 对象时，可通过构造函数或 setter 设置业务标识（Key）、消息体和 Topic，并调用 `send`、`sendAsync` 或 `sendOneway` 发送。该路径支持普通、异步、顺序消息和事务消息等多种模式。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 认证方式 (Auth): 依赖阿里云 RAM 的 AccessKey 体系，在初始化 Producer/Consumer 时传入 accessKey 和 secretKey
- 可用地域 (Regions): cn-hangzhou, cn-shanghai, cn-beijing
- 前提条件 (Prerequisites): 需在 RocketMQ 控制台获取实例接入点（Endpoint）

**何时选这条路 (When to Use)**:
- 在创建消息对象阶段就指定业务唯一标识（Key），例如订单 ID
- 需要发送不同类型的 RocketMQ 消息（普通、异步、顺序、事务）

**何时不要选 (When NOT to Use)**:
- 仅需读取或修改已存在消息的元数据（应使用 rocketmq-metadata 路径）
- 仅需操作自定义用户属性而不涉及消息构造或发送（应使用 rocketmq-user 路径）

**已知限制 (Known Limitations)**:
- 消息体长度默认不超过 4M
- Topic 名称最长不超过 255 个字符，且只能包含 a-z, A-Z, 0-9 和中划线

**→ 详细操作 (Detailed Steps)**: See `skills/rocketmq/api/rocketmq-message/SKILL.md`

## 路径对比维度说明 (Comparison Dimensions Explained)

- **属性类型（标准 vs 自定义）**：标准元数据（如 Tag、Message ID）由 RocketMQ 内置管理，用于系统级过滤和追踪；自定义属性（user properties）由业务定义，用于应用逻辑，两者存储位置和访问方式不同。
- **设置时机（构造时 vs 运行时）**：业务标识（Key）通常在构造 `Message` 对象时设置；而标准元数据（如 Tag）和用户属性可在构造后通过 setter 修改，但必须在发送前完成。
- **消费者可用性**：所有属性（包括 Tag、Key、user properties）在消费端均可通过对应 API（如 `getTag`、`getUserProperty`）读取，但只有 Tag 和 Key 支持在订阅时通过 Broker 级别过滤，用户属性需配合 SQL92 表达式。

## 常见问题 (FAQ)

Q: 我应该用哪个路径开始？  
A: 如果你的需求是传递业务上下文（如 traceId、userId），优先使用 **管理自定义用户属性**；如果要做消息分类或追踪，用 **设置/获取标准元数据**；如果在发消息时就要绑定唯一业务 ID（如订单号），用 **在构造消息时设置业务标识（Key）**。

Q: 如果我需要传递非字符串类型的自定义属性（比如整数或布尔值），但用了 `putUserProperty`，会怎样？  
A: 你会遇到运行时错误或数据丢失，因为 `putUserProperty` 要求 key 和 value 都必须是字符串类型，且不能为 null（参考 rocketmq-user 路径的限制）。

Q: 如果我想通过 HTTP API 获取消息的 Tag，但选了 `rocketmq-metadata` 路径，会怎样？  
A: 你会失败，因为该路径明确指出“无法通过 REST API 直接获取消息的 ID 或标签，必须通过官方 SDK 在代码中访问”——这是 `rocketmq-metadata` 的核心限制。

Q: 我的消息体有 5MB，但用了 `rocketmq-message` 路径发送，会发生什么？  
A: 发送会失败，因为该路径限制消息体长度默认不超过 4M（见其 limitations）。

Q: 能否在消费端修改消息的用户属性？  
A: 不能。用户属性（custom attributes）在消息发送后即不可变，消费端只能读取（通过 `getUserProperty`），不能修改。

Q: Tag 和业务标识（Key）有什么区别？  
A: Tag 是 RocketMQ 内置的字符串标签，用于简单分类和过滤（如 “Order”, “Payment”）；业务标识（Key）通常是业务唯一 ID（如订单号），用于精确查询和幂等处理。两者都可通过标准 API 设置，但用途不同。

Q: 如果我在没有配置阿里云 AccessKey 的情况下使用 `rocketmq-message`，会怎样？  
A: 初始化 Producer 会失败，因为该路径依赖阿里云 RAM 的 AccessKey 体系进行实例连接认证（见其 auth_method 和 prerequisites）。

Q: 如果我想设置一个包含空格的 Tag，但选了 `rocketmq-metadata` 路径，会怎样？  
A: 你会遇到非法参数异常，因为 Tag 只能包含字母、数字、下划线、短横线和点号，不能包含空格（见 rocketmq-metadata 的 limitations）。

Q: 如果我尝试通过 `putUserProperty` 设置 null 值，但选了 `rocketmq-user` 路径，会怎样？  
A: 你会触发 NullPointerException 或被 SDK 拒绝，因为用户属性的 key 和 value 都不能为 null（见 rocketmq-user 的 limitations）。

## 相关 Skill (Related Detail Skills)

- `skills/rocketmq/api/rocketmq-metadata/SKILL.md` — 设置/获取标准元数据（ID、Tag）
- `skills/rocketmq/api/rocketmq-user/SKILL.md` — 管理自定义用户属性
- `skills/rocketmq/api/rocketmq-message/SKILL.md` — 在构造消息时设置业务标识（Key）