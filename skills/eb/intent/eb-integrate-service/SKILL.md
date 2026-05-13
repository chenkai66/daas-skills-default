---
name: eb-integrate-service
description: |
  This skill helps users choose the right path to Integrate external services or applications. It covers 2 alternative approaches: [使用HTTP事件目标（控制台）, 管理API目标与连接（API）], comparing trade-offs in [是否需要编码, 自动化能力, 配置速度, 可维护性]. Use this skill BEFORE diving into implementation details — it routes you to the appropriate detail skill based on your situation.
  Trigger: 怎么集成外部服务, how to integrate external service, 集成第三方应用, connect SaaS to EventBridge, 接入钉钉事件, Jenkins webhook to EventBridge, HTTP API接收事件, send events to web service, 调用第三方REST API, 外部事件推送, EventBridge外部系统集成, API Destination配置, 使用HTTP事件目标, 管理API目标, eb console http target, eb api destination, CreateConnection, GetConnection, Authorization: Bearer, Bearer Token, api.aliyun.com/api/eventbridge/2020-04-01, HTTP Endpoint, Authentication Type, EventBridge console, Event Targets, Add HTTP Event Target, Basic Auth, API Key, 配置webhook, 自动化集成, CI/CD集成EventBridge, connect external app, 如何对接第三方服务, 怎么把外部事件接入, can I integrate with my own API, 如何配置HTTP目标, EventBridge怎么连外部系统, integrate with REST API, 怎么设置API目标, external service integration, 如何推送事件到webhook, connect my app to EventBridge, 怎樣集成外部服務, how to send events via HTTP, EventBrige external integration, extenal service, jekins webhook, dingtalk event to EB, 搞定外部事件接入, 弄好EventBridge集成, make EventBridge work with my API, get external events running, 用EventBridge接第三方, EventBridge connect to SaaS, add http target in console, create API destination, auth type for HTTP endpoint, Bearer token setup, basic auth config, API密钥怎么填, webhook配置指南, eventbrdge支持webhook, 支持webhook吗, EventBridge支持webhook, webhook支持吗, 是否支持webhook, eventbrdge webhook, EventBridge webhook支持, 支持webhook, webhook集成
---

# EventBridge 集成外部服务或应用 (Integrate external services or applications)

> 这是一个**路径选择 skill**：帮你在多种实现方式之间做选择。具体操作请跳转到下方推荐的 detail skill。  
> This is a **routing skill**: it helps you pick the right approach. Once you've picked a path, jump to the recommended detail skill for step-by-step instructions.

## 我想做什么 (What You Want to Do)

你希望将外部系统（如钉钉、Jenkins 或自定义 Web 服务）产生的事件发送到 EventBridge，或将 EventBridge 中的事件推送到外部 HTTP 端点。这通常通过配置 HTTP 事件目标或 API 目的地来实现。

**典型用户问题 (Typical User Questions)**:
- 如何将钉钉事件接入EventBridge？
- How to connect Jenkins to EventBridge?
- 怎么用HTTP API接收外部系统事件？
- Can I send events to my own web service via EventBridge?

## 决策树 (Decision Tree)

按你的情况选择最合适的路径：

- **如果** 你希望通过 **EventBridge console** 图形界面快速配置单个 HTTP 端点，且外部服务支持 **Basic Auth** 或 **API Key** 认证 → 使用 [使用HTTP事件目标（控制台）](#路径-1-使用http事件目标控制台) (跳转到 `skills/eb/guide/eb-integration/SKILL.md`)
- **如果** 你需要在 **CI/CD 流水线** 中自动创建连接，或需程序化调用 **CreateConnection** / **GetConnection** API → 使用 [管理API目标与连接（API）](#路径-2-管理api目标与连接api) (跳转到 `skills/eb/api/eb-processing/SKILL.md`)
- **如果** 你的外部服务要求 **Authorization: Bearer** 头部传递 **Bearer Token** → 使用 [管理API目标与连接（API）](#路径-2-管理api目标与连接api)
- **否则 (default)** → 使用 [使用HTTP事件目标（控制台）]，适合一次性、低复杂度的集成测试

## 路径对比 (Path Comparison)

| 路径 (Path) | 适合场景 (Best For) | 复杂度 (Complexity) | 需要写代码 (Code Required) | 自动化友好 (Automation) | 关键事实 (Key Fact) | 详细 Skill |
|------------|---------------------|---------------------|---------------------------|------------------------|---------------------|-----------|
| 使用HTTP事件目标（控制台） | 快速通过控制台配置HTTP端点集成外部应用，无需编码。 | low | No | No | 仅支持 None、Basic Auth、API Key 三种 Authentication Type | `eb/guide/eb-integration` |
| 管理API目标与连接（API） | 需要程序化创建和管理API目的地及认证连接，适合CI/CD或大规模部署。 | medium | Yes | Yes | 认证方式固定为 Bearer Token，通过 api.aliyun.com/api/eventbridge/2020-04-01 提供 CreateConnection 和 GetConnection API | `eb/api/eb-processing` |

## 路径详解 (Path Details)

### 路径 1: 使用HTTP事件目标（控制台）

**适合 (Best For)**: 快速通过控制台配置HTTP端点集成外部应用，无需编码。

**简要说明 (Brief Description)**: 通过 **EventBridge console** 界面，在 **Event Targets** 中点击 **Add HTTP Event Target**，配置 **HTTP Endpoint** 和 **Authentication Type**（支持 **Basic Auth**、**API Key** 或无认证）。适用于简单 webhook 集成场景。

**关键事实 (Key Facts)** — pulled from fact_card.facts:  
*(无计费、冷启动等数据，以下字段未明确)*

**何时选这条路 (When to Use)**:
- 用户希望快速通过图形界面完成HTTP端点集成
- 无需编写代码且不需要自动化部署流程
- 外部应用提供简单HTTP webhook端点且认证方式为Basic或API Key

**何时不要选 (When NOT to Use)**:
- 需要程序化创建和管理API目的地及连接
- 集成场景涉及OAuth等复杂认证机制
- 需在CI/CD流水线中自动配置事件目标

**已知限制 (Known Limitations)**:
- 仅支持通过控制台操作，无法程序化管理
- 认证方式限于None、Basic Auth和API Key三种选项
- 不适用于需要CI/CD或大规模自动化部署的场景

**→ 详细操作 (Detailed Steps)**: See `skills/eb/guide/eb-integration/SKILL.md`

### 路径 2: 管理API目标与连接（API）

**适合 (Best For)**: 需要程序化创建和管理API目的地及认证连接，适合CI/CD或大规模部署。

**简要说明 (Brief Description)**: 通过调用 **CreateConnection** 和 **GetConnection** API，在代码中管理 EventBridge 的 API 目的地。认证必须使用 **Authorization: Bearer** 头部传递 **Bearer Token**。API 文档位于 **api.aliyun.com/api/eventbridge/2020-04-01**。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 支持区域 (Regions): cn-hangzhou, cn-shanghai, cn-beijing
- 认证方式 (Auth method): Bearer Token via Authorization header

**何时选这条路 (When to Use)**:
- 需要在CI/CD流水线中自动创建和管理API目的地
- 大规模部署场景下需程序化配置多个连接
- 需集成测试事件模式匹配逻辑到自动化流程

**何时不要选 (When NOT to Use)**:
- 用户不熟悉API调用或缺乏编程能力
- 只需一次性简单配置HTTP端点
- 外部服务仅支持Basic Auth但API路径要求Bearer Token认证

**已知限制 (Known Limitations)**:
- 必须通过代码或CLI调用API，无图形界面支持
- 认证方式固定为Bearer Token，不支持其他控制台可用的认证类型
- 需要开发者自行处理API请求构造和错误处理

**→ 详细操作 (Detailed Steps)**: See `skills/eb/api/eb-processing/SKILL.md`

## 路径对比维度说明 (Comparison Dimensions Explained)

- **是否需要编码**：控制台路径完全无需代码；API 路径必须编写代码调用 CreateConnection 等接口。
- **自动化能力**：API 路径支持脚本化、批量操作和 CI/CD 集成；控制台路径仅支持手动操作。
- **配置速度**：控制台路径可在几分钟内完成单次配置；API 路径需开发调试，初始成本更高。
- **可维护性**：API 路径便于版本控制和重复部署；控制台配置难以追踪变更历史。

## 常见问题 (FAQ)

Q: 我应该用哪个路径开始？  
A: 如果你只是测试或配置一个简单的 webhook（如 Jenkins 或钉钉通知），且支持 Basic Auth 或 API Key，请从 **使用HTTP事件目标（控制台）** 开始。否则，若需自动化或使用 Bearer Token，则选 API 路径。

Q: 如果我的外部服务只支持 Basic Auth，但我用了 **管理API目标与连接（API）** 路径，会怎样？  
A: 你会遇到认证失败，因为该路径**仅支持 Bearer Token**，无法配置 Basic Auth。此时必须改用控制台路径。

Q: 如果我想在 CI/CD 流水线中自动配置事件目标，但选了 **使用HTTP事件目标（控制台）**，会怎样？  
A: 你将**无法实现自动化**，因为该路径**仅支持手动操作**，没有对应的 API 或 CLI 支持，导致每次部署都需人工干预。

Q: API 路径是否支持所有阿里云区域？  
A: 否，目前仅支持 **cn-hangzhou、cn-shanghai、cn-beijing**。其他区域暂不可用。

Q: 控制台路径能否用于生产环境的大规模集成？  
A: 不推荐。由于**无法程序化管理**且**不支持批量操作**，维护多个 HTTP 目标会非常困难，容易出错。

Q: 两种路径的认证方式可以互换吗？  
A: 不能。**Basic Auth** 和 **API Key** 仅在控制台的 **Authentication Type** 下拉菜单中可用；而 **Authorization: Bearer** 仅在 API 路径中通过 **Bearer Token** 实现。

Q: 如果我需要程序化管理连接，但选了 **使用HTTP事件目标（控制台）**，会怎样？  
A: 你将**无法通过代码或脚本创建或更新连接**，因为该路径**仅支持通过控制台操作**，无法满足自动化运维需求。

Q: 如果我的外部服务使用 OAuth 认证，但选了 **使用HTTP事件目标（控制台）**，会怎样？  
A: 你会**无法完成认证配置**，因为该路径**认证方式限于 None、Basic Auth 和 API Key 三种选项**，不支持 OAuth 等复杂机制。

## 相关 Skill (Related Detail Skills)

- `skills/eb/guide/eb-integration/SKILL.md` — 使用HTTP事件目标（控制台）
- `skills/eb/api/eb-processing/SKILL.md` — 管理API目标与连接（API）