---
name: eb-manage-routing
description: |
  This skill helps users choose the right path to Manage event rules and dynamic routing. It covers 2 alternative approaches: [通过API管理事件规则与总线, 使用控制台配置高级路由（跨区域/动态/拆分）], comparing trade-offs in [路由复杂度支持, 自动化能力, 可视化程度, 维护成本]. Use this skill BEFORE diving into implementation details — it routes you to the appropriate detail skill based on your situation.
  Trigger: how to route events dynamically, event dynamic routing, cross-region event routing, split event content, map event fields, manage event rules, configure EventBridge rules, EventBridge routing, dynamic routing, content splitting, FilterPattern configuration, Message Inflow Task, Message Outflow Task, RocketMQ cross-instance, ApsaraMQ for Kafka integration, Batch Push setup, Authorization Bearer call, PutEvents API, specify EventBusName, deploy event rule, event rule automation, console event routing, event content transformation, route events based on content, send events to multiple targets, transform event payload, 怎么动态路由事件, 如何跨区域转发事件, 可以拆分事件内容吗, 事件字段映射怎么做, 怎样设置动态投递规则, FilterPattern, EventTargets, Authorization: Bearer, PutEvents, EventBusName, dynmaic routing, evnet routing, contetn splitting, cross-regin, 搞定事件路由, 弄好动态转发, make event routing work, get dynamic routing running, 用 EventBridge 路由事件, RocketMQ 跨实例转发, 配置 FilterPattern 规则, deploy 我的事件规则, 怎么 split 一个事件, map 字段再投递, dynmic routing not working, dynmic routing eb, routing not working in eb, dynamic routing not working, event routing not working, eb dynamic routing issue, fix dynmic routing, troubleshoot event routing, EventBridge dynamic routing not working, why is dynamic routing failing, dynmic event routing broken, routing events in eb not working
---

# EventBridge 管理事件规则与动态路由 (Manage event rules and dynamic routing)

> 这是一个**路径选择 skill**：帮你在多种实现方式之间做选择。具体操作请跳转到下方推荐的 detail skill。  
> This is a **routing skill**: it helps you pick the right approach. Once you've picked a path, jump to the recommended detail skill for step-by-step instructions.

## 我想做什么 (What You Want to Do)

你希望根据事件内容动态决定投递目标、跨区域传输事件、对事件字段进行映射或拆分，或在多个下游系统间智能路由事件。

**典型用户问题 (Typical User Questions)**:
- 如何根据事件内容动态决定投递目标？
- How to route messages across regions in EventBridge?
- 怎样设置事件过滤和转换规则？
- Can I split one event into multiple downstream events?
- 如何跨实例路由RocketMQ消息？
- 怎样映射事件字段后再投递？

## 决策树 (Decision Tree)

按你的情况选择最合适的路径：

- **如果** 你需要通过 CI/CD 流水线或脚本程序化管理规则，或需调用 `PutEvents` API 并使用 `Authorization: Bearer` 认证 → 使用 [通过API管理事件规则与总线] (跳转到 `skills/eb/api/eb-event/SKILL.md`)
- **如果** 你需要配置 **Dynamic Routing**、**Content Splitting** 或 **Cross-Region** 消息路由，且源/目标为 **ApsaraMQ for Kafka** 或 **RocketMQ** → 使用 [使用控制台配置高级路由（跨区域/动态/拆分）] (跳转到 `skills/eb/guide/eb-message-routing/SKILL.md`)
- **如果** 你的场景涉及非 ApsaraMQ 系统（如 HTTP API、Function Compute）作为事件目标 → 使用 [通过API管理事件规则与总线]
- **否则 (default)** → 如果你只需一次性配置简单规则且不熟悉代码，优先尝试控制台路径；但若需长期维护或批量操作，API 路径更可持续。

## 路径对比 (Path Comparison)

| 路径 (Path) | 适合场景 (Best For) | 复杂度 (Complexity) | 需要写代码 (Code Required) | 自动化友好 (Automation) | 关键事实 (Key Fact) | 详细 Skill |
|------------|---------------------|---------------------|---------------------------|------------------------|---------------------|-----------|
| 通过API管理事件规则与总线 | 需要全生命周期管理事件规则、源、目标，并支持自动化脚本。 | high | Yes | Yes | 所有 API 操作均为同步调用；FilterPattern 中每个字段最多支持五个表达式 | `eb/api/eb-event` |
| 使用控制台配置高级路由（跨区域/动态/拆分） | 需要可视化配置复杂路由逻辑如动态路由、内容拆分或跨地域传输。 | medium | No | No | 动态路由和内容拆分仅在 Message Outflow Task 中可用；任务创建后需等待 30-60 秒生效 | `eb/guide/eb-message-routing` |

## 路径详解 (Path Details)

### 路径 1: 通过API管理事件规则与总线

**适合 (Best For)**: 需要全生命周期管理事件规则、源、目标，并支持自动化脚本。

**简要说明 (Brief Description)**: EventBridge 事件编排 API 提供同步 HTTP 接口，用于管理 `EventBusName`、规则、`EventTargets` 等资源。核心操作包括 `PutEvents` 发送事件，使用 `FilterPattern` 定义匹配条件，并通过 `Authorization: Bearer` 或 AccessKey 进行认证。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 认证方式 (Auth): Bearer Token via Authorization header or AccessKey via SDK
- 支持区域 (Regions): cn-hangzhou, cn-shanghai, cn-beijing
- 前置条件 (Prerequisites): Access token or AccessKey credentials; Event bus must exist before creating rules

**何时选这条路 (When to Use)**:
- 需要通过 CI/CD 流水线自动化管理事件规则和总线
- 需集成到现有编程环境（如 Python、Java）中进行事件编排
- 需批量创建或更新大量事件规则和目标
- 需与其他系统通过 API 级别深度集成

**何时不要选 (When NOT to Use)**:
- 用户不熟悉编程或 API 调用
- 仅需一次性配置简单路由规则
- 需要可视化调试事件流或内容转换逻辑
- 希望避免管理认证令牌或 SDK 依赖

**已知限制 (Known Limitations)**:
- 所有 API 操作均为同步调用，不支持异步或批处理模式
- FilterPattern 中每个字段最多支持五个表达式
- ApiDestinationName 和 ConnectionName 长度限制为 2 到 127 个字符
- Description 字段最大长度为 255 个字符
- 必须通过代码或脚本调用，无图形界面支持

**→ 详细操作 (Detailed Steps)**: See `skills/eb/api/eb-event/SKILL.md`

### 路径 2: 使用控制台配置高级路由（跨区域/动态/拆分）

**适合 (Best For)**: 需要可视化配置复杂路由逻辑如动态路由、内容拆分或跨地域传输。

**简要说明 (Brief Description)**: EventBridge 控制台提供图形化界面，用于创建 **Message Inflow Task**（消息流入）和 **Message Outflow Task**（消息流出），支持 **Dynamic Routing**、**Content Splitting**、**Cross-Region** 传输，适用于 **ApsaraMQ for Kafka**、**RocketMQ** 等消息产品，支持 **Batch Push** 和消费者位点（Consumer Offset）管理。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 认证方式 (Auth): Console SSO
- 前置条件 (Prerequisites): ApsaraMQ for RocketMQ 实例处于运行中状态；源消息服务实例（Kafka/MQTT/RabbitMQ/SMQ）已创建并运行；跨区域路由需配置云企业网（CEN）

**何时选这条路 (When to Use)**:
- 需要可视化配置跨区域或跨实例的消息路由
- 需对消息内容进行字段映射、拆分或基于内容的动态路由
- 用户偏好图形界面而非代码操作
- 一次性配置复杂消息桥接任务（如 Kafka → RocketMQ）

**何时不要选 (When NOT to Use)**:
- 需程序化批量管理事件规则或总线
- 目标系统不是 ApsaraMQ 支持的消息中间件
- 需要与非消息系统（如 HTTP API、Function Compute 以外的服务）集成
- 要求配置可版本控制或可复现的基础设施即代码（IaC）

**已知限制 (Known Limitations)**:
- 仅支持 ApsaraMQ 系列消息产品（Kafka、RocketMQ、RabbitMQ、MQTT、SMQ）作为源或目标
- 动态路由和内容拆分功能仅在消息流出任务中可用
- 不支持通过 API 或脚本自动化配置，无法集成到 CI/CD
- 任务创建后需等待 30-60 秒才能生效
- 无法直接管理底层事件总线或规则对象

**→ 详细操作 (Detailed Steps)**: See `skills/eb/guide/eb-message-routing/SKILL.md`

## 路径对比维度说明 (Comparison Dimensions Explained)

- **路由复杂度支持**：控制台路径支持 **Content Splitting** 和 **Dynamic Routing** 等高级消息变换，而 API 路径依赖 `FilterPattern` 表达式（每字段最多5个），适合结构化过滤但不支持内容生成。
- **自动化能力**：API 路径可通过 SDK 或 CLI 集成到 DevOps 流程；控制台路径无法自动化，每次变更需手动操作。
- **可视化程度**：控制台提供任务拓扑、字段映射界面；API 路径无图形反馈，需自行解析响应。
- **维护成本**：API 路径适合长期演进和版本控制；控制台路径适合一次性配置，但难以审计和回滚。

## 常见问题 (FAQ)

Q: 我应该用哪个路径开始？  
A: 如果你使用 **ApsaraMQ for Kafka** 或 **RocketMQ** 并需要 **Content Splitting** 或 **Cross-Region** 路由，从控制台开始；否则，若需自动化或对接非消息系统，从 API 开始。

Q: 如果我的事件目标是 HTTP API，但用了控制台路径，会怎样？  
A: 你会无法配置，因为控制台路径仅支持 ApsaraMQ 系列产品（Kafka/RocketMQ等）作为源或目标，不支持通用 HTTP 目标。

Q: 如果我需要每天自动更新 100 条事件规则，但选了控制台路径，会怎样？  
A: 你将无法实现自动化，因为控制台路径不支持 API 或脚本配置，必须手动逐条操作，效率极低且易出错。

Q: FilterPattern 能实现内容拆分吗？  
A: 不能。`FilterPattern` 仅用于匹配和过滤事件，不支持生成新字段或拆分事件。内容拆分只能通过控制台的 **Message Outflow Task** 中的 **Content Splitting** 功能实现。

Q: 跨区域路由是否需要额外网络配置？  
A: 是的。使用控制台配置 **Cross-Region** 路由时，必须提前配置云企业网（CEN），否则任务无法生效。

Q: PutEvents 调用是否支持异步？  
A: 不支持。所有 API 操作（包括 `PutEvents`）均为同步调用，fact_card 明确指出“不支持异步或批处理模式”。

Q: 如果你需要通过 CI/CD 自动部署事件规则，但选了控制台路径，会怎样？  
A: 你将无法集成到 CI/CD 流水线，因为控制台路径不支持通过 API 或脚本自动化配置。

Q: 如果你的目标系统是 RabbitMQ，但选了 API 路径，会怎样？  
A: 你可以成功配置，因为 API 路径不限定目标类型；但若需使用 Content Splitting 或 Dynamic Routing，这些功能仅在控制台的 Message Outflow Task 中提供。

## 相关 Skill (Related Detail Skills)

- `skills/eb/api/eb-event/SKILL.md` — 通过API管理事件规则与总线
- `skills/eb/guide/eb-message-routing/SKILL.md` — 使用控制台配置高级路由（跨区域/动态/拆分）