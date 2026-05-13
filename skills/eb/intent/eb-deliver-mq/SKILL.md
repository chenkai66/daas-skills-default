---
name: eb-deliver-mq
description: |
  This skill helps users choose the right path to deliver events to storage or message queues. It covers 2 alternative approaches: [配置MQ/RabbitMQ/MQTT目标（API）, 创建OSS/MaxCompute/Elasticsearch连接器（控制台）], comparing trade-offs in [目标系统类型, 配置方式, 是否支持批处理, 运维复杂度]. Use this skill BEFORE diving into implementation details — it routes you to the appropriate detail skill based on your situation.
  Trigger: deliver events to storage, send EventBridge events to OSS, 投递事件到消息队列, how to send events to RabbitMQ, 配置EventBridge到MQTT, backup events to MaxCompute, write events to Elasticsearch, event delivery to OSS, EventBridge MQTT integration, RabbitMQ event target, MaxCompute event sink, Elasticsearch event ingestion, event persistence, 消息队列投递, 数据湖事件写入, CreateRule, SinkMQTTParameters, SinkOSSParameters, InstanceId, BucketName, ParentTopic, VirtualHostName, RoleArn, Bearer Token, Create Task, HTTP Endpoint, Authentication Type, Integration Center, API Destination, event to OSS via console, programmatic event rule, CI/CD event deployment, forward events to storage, push events to queue, 事件转发到OSS, 如何将事件存入MaxCompute, 怎么配置MQTT投递, EventBridge能接RabbitMQ吗, CreateRule API, SinkOSSParameters配置, deply events to OSS, event persistance, 搞定EventBridge投递, 弄好事件到消息队列, deploy event rule, 用EventBridge发事件到OSS, EventBridge对接MQTT, events to RabbitMQ怎么配, store events in OSS, event delivery setup, 配置事件持久化, EventBridge投递失败怎么办, 事件自动存到对象存储, oss连接器配置, 事件存到对象存储, 自动存到OSS, 配置oss连接器, 事件能否存OSS, 对象存储事件自动保存, oss连接器在哪, 事件自动存储, 存到对象存储
---

# EventBridge 将事件投递到存储或消息队列 (Deliver events to storage or message queues)

> 这是一个**路径选择 skill**：帮你在多种实现方式之间做选择。具体操作请跳转到下方推荐的 detail skill。  
> This is a **routing skill**: it helps you pick the right approach. Once you've picked a path, jump to the recommended detail skill for step-by-step instructions.

## 我想做什么 (What You Want to Do)

你希望将 EventBridge 中的事件路由并持久化到外部系统，例如对象存储（OSS）、大数据分析平台（MaxCompute、Elasticsearch）或消息中间件（RabbitMQ、MQTT）。你需要根据目标系统的类型和你的运维偏好选择合适的配置方式。

**典型用户问题 (Typical User Questions)**:
- 如何把EventBridge事件存到OSS？
- Can I send events to RabbitMQ from EventBridge?
- 怎样将事件持久化到对象存储？

## 决策树 (Decision Tree)

按你的情况选择最合适的路径：

- **如果** 目标系统是 **ApsaraMQ for RabbitMQ 或 ApsaraMQ for MQTT**，且需要配置 `VirtualHostName`、`InstanceId` 或动态 `ParentTopic` → 使用 [配置MQ/RabbitMQ/MQTT目标（API）] (跳转到 `skills/eb/api/eb-delivery/SKILL.md`)
- **如果** 目标系统是 **OSS、MaxCompute 或 Elasticsearch**，且希望通过图形界面快速创建连接器，无需编写 JSON 或代码 → 使用 [创建OSS/MaxCompute/Elasticsearch连接器（控制台）] (跳转到 `skills/eb/guide/eb-integration/SKILL.md`)
- **如果** 你需要通过 **CI/CD 自动化部署事件规则** 或使用 `CreateRule` API 嵌入 `SinkOSSParameters` → 使用 [配置MQ/RabbitMQ/MQTT目标（API）]
- **否则 (default)** → 如果你只是做一次性数据备份到 OSS 且不熟悉 API，优先使用 [创建OSS/MaxCompute/Elasticsearch连接器（控制台）]，因其操作简单、无需代码。

## 路径对比 (Path Comparison)

| 路径 (Path) | 适合场景 (Best For) | 复杂度 (Complexity) | 需要写代码 (Code Required) | 自动化友好 (Automation) | 关键事实 (Key Fact) | 详细 Skill |
|------------|---------------------|---------------------|---------------------------|------------------------|---------------------|-----------|
| 配置MQ/RabbitMQ/MQTT目标（API） | 通过API精确控制消息队列参数，适合自动化部署和复杂网络配置。 | medium | Yes | Yes | 支持通过 `SinkMQTTParameters` 配置动态子主题（如 `${deviceType}`） | `eb/api/eb-delivery` |
| 创建OSS/MaxCompute/Elasticsearch连接器（控制台） | 通过控制台向导快速创建数据备份连接器，适合一次性或低频任务。 | low | No | No | 仅通过 **Integration Center > Create Task** 支持 OSS 批量聚合写入 | `eb/guide/eb-integration` |

## 路径详解 (Path Details)

### 路径 1: 配置MQ/RabbitMQ/MQTT目标（API）

**适合 (Best For)**: 通过API精确控制消息队列参数，适合自动化部署和复杂网络配置。

**简要说明 (Brief Description)**: 此路径通过调用 `CreateRule` 或 `UpdateRule` API，在请求体中嵌入 `SinkMQTTParameters` 或 `SinkOSSParameters` 对象，直接指定目标系统的连接参数。例如，为 MQTT 配置 `InstanceId` 和 `ParentTopic`，或为 OSS 指定 `BucketName` 和完整 `Endpoint` URL。必须提供 `RoleArn` 以授权 EventBridge 写入 OSS。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 认证方式 (Auth method): Bearer Token via Authorization header for console API; standard Alibaba Cloud AccessKey ID/Secret for rule management APIs

**何时选这条路 (When to Use)**:
- Need precise control over MQTT topic structure using dynamic SubTopic templates (e.g., /${deviceType}/${deviceId})
- Automating event rule deployment via CI/CD pipelines requiring programmatic API access
- Configuring RabbitMQ targets with private network (VPC) connectivity requiring VpcId and SecurityGroupId parameters
- Implementing custom payload transformations for MQTT/RabbitMQ using JSONPATH or TEMPLATE patterns

**何时不要选 (When NOT to Use)**:
- User prefers point-and-click configuration without writing JSON or code
- Setting up simple one-time OSS backups where console wizard suffices
- Lack of RAM role ARN for OSS write permissions (required parameter)
- Unfamiliarity with Alibaba Cloud API authentication mechanisms (AccessKey vs. Bearer Token)

**已知限制 (Known Limitations)**:
- Requires manual construction of JSON sink configuration objects (e.g., SinkOSSParameters) embedded within CreateRule/UpdateRule API calls
- Authentication for RabbitMQ requires explicit Username/Password and network configuration (VpcId, NetworkType), increasing setup complexity
- OSS delivery requires specifying full endpoint URL (e.g., https://oss-cn-hangzhou.aliyuncs.com) rather than inferring from region
- No built-in UI validation — misconfigured parameters (e.g., invalid InstanceId) only surface as API errors

**→ 详细操作 (Detailed Steps)**: See `skills/eb/api/eb-delivery/SKILL.md`

### 路径 2: 创建OSS/MaxCompute/Elasticsearch连接器（控制台）

**适合 (Best For)**: 通过控制台向导快速创建数据备份连接器，适合一次性或低频任务。

**简要说明 (Brief Description)**: 此路径通过 EventBridge 控制台的 **Integration Center**，使用 **Create Task** 向导配置 HTTP 或 OSS 目标。用户通过表单填写 `HTTP Endpoint`、选择 `Authentication Type`（如 Basic Auth 或 API Key），并设置批处理参数（如文件大小）。该方式不支持直接配置 RabbitMQ 或原生 MQTT。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 认证方式 (Auth method): Console SSO

**何时选这条路 (When to Use)**:
- Performing one-time or low-frequency data exports to OSS using batch aggregation settings (file size/time window)
- Integrating third-party SaaS applications (DingTalk, Jenkins) via pre-built HTTP/webhook templates
- User lacks API/JSON configuration expertise and prefers form-based input
- Quickly setting up basic HTTP event targets with authentication type selection (Basic Auth, API Key)

**何时不要选 (When NOT to Use)**:
- Need dynamic topic routing for MQTT (e.g., device-specific subtopics via JSONPATH)
- Requiring programmatic automation of connector creation (no API equivalent documented)
- Configuring RabbitMQ or native MQTT targets (only HTTP/webhook and OSS via Kafka Tasks supported)
- Advanced OSS delivery requirements like custom PathFormat with time placeholders or compression types

**已知限制 (Known Limitations)**:
- Only supports OSS sink connectors via ApsaraMQ for Kafka Tasks interface, not direct EventBridge-to-OSS configuration
- Limited to predefined form fields (e.g., Batch Aggregation File Size) without support for dynamic content transformations
- Cannot configure advanced message queue parameters like MQTT user properties or RabbitMQ virtual hosts
- Requires manual navigation through multi-step wizards (e.g., Integration Center > API Destination) for non-OSS targets

**→ 详细操作 (Detailed Steps)**: See `skills/eb/guide/eb-integration/SKILL.md`

## 路径对比维度说明 (Comparison Dimensions Explained)

- **目标系统类型**: 消息队列（如 RabbitMQ、MQTT）通常需 API 精细控制；数据湖/分析服务（OSS、MaxCompute、ES）可通过控制台快速对接。
- **配置方式**: API 方式需手写 JSON 参数（如 `SinkOSSParameters`），控制台方式通过表单（如 `Create Task`）简化输入。
- **是否支持批处理**: 控制台路径支持 OSS 批量聚合（按文件大小或时间窗口），API 路径需自行实现批处理逻辑。
- **运维复杂度**: API 路径适合 DevOps 场景但调试困难；控制台路径易上手但缺乏灵活性，错误仅在运行时暴露。

## 常见问题 (FAQ)

Q: 我应该用哪个路径开始？  
A: 如果你只是备份事件到 OSS 且不写代码，从控制台路径开始；如果你对接 RabbitMQ/MQTT 或需自动化，请用 API 路径。

Q: 如果我的目标是 RabbitMQ，但用了控制台的 **Create Task**，会怎样？  
A: 你会失败，因为控制台路径仅支持 HTTP/Webhook 和 OSS（通过 Kafka Tasks），**不支持 RabbitMQ 或原生 MQTT** 配置。

Q: 如果我想用动态 MQTT 子主题（如 `/sensor/${id}`），但选了控制台路径，会怎样？  
A: 无法实现，因为控制台路径**不支持 `SinkMQTTParameters` 中的动态 `SubTopic` 模板**，只有 API 路径支持通过 JSONPATH 实现。

Q: 使用 API 路径写入 OSS 时，没提供 `RoleArn` 会怎样？  
A: `CreateRule` 调用会失败，因为 `RoleArn` 是 OSS 写入权限的**必需参数**，用于授予 EventBridge 临时凭证。

Q: 控制台路径能配置 Elasticsearch 吗？  
A: 可以，但需通过 **Integration Center > API Destination** 配置为 HTTP Endpoint，并手动设置 `Authentication Type` 和索引 URL，不支持原生 ES 协议。

Q: API 路径能否用于 MaxCompute？  
A: 当前事实卡未提及 MaxCompute 在 API 路径的支持情况，而控制台路径明确列出 MaxCompute 为支持目标，建议优先使用控制台方式。

Q: 如果你想通过控制台配置 RabbitMQ，但选了 [创建OSS/MaxCompute/Elasticsearch连接器（控制台）]，会怎样？  
A: 无法完成配置，因为该路径**仅支持 HTTP/Webhook 和 OSS（通过 Kafka Tasks）**，RabbitMQ 必须使用 API 路径并提供 `Username/Password`、`VpcId` 等参数。

Q: 如果你需要在 OSS 路径中使用自定义时间占位符（如 `${yyyy}/${MM}/${dd}`）的 PathFormat，但选了控制台路径，会怎样？  
A: 无法实现，因为控制台路径**不支持高级 OSS 路径格式或压缩类型配置**，这些需求需使用 API 路径并通过 `SinkOSSParameters` 手动构造。

## 相关 Skill (Related Detail Skills)

- `skills/eb/api/eb-delivery/SKILL.md` — 配置MQ/RabbitMQ/MQTT目标（API）
- `skills/eb/guide/eb-integration/SKILL.md` — 创建OSS/MaxCompute/Elasticsearch连接器（控制台）