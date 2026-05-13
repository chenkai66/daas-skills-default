---
name: eb
description: |
  EventBridge is a serverless event bus service that enables you to build event-driven architectures by connecting applications, services, and data sources. It supports event ingestion, transformation, routing, delivery, orchestration, monitoring, and integration with external systems.

  Domains include:
  - Identity & Access Management: Manage service-linked roles and IAM permissions.
  - Security: Handle API authentication and request signing.
  - Data Processing: Build AI-powered data pipelines via the console.
  - Event Integration: Connect external apps (e.g., DingTalk, Jenkins) using HTTP/API destinations.
  - Event Stream Management: Configure event sources like RocketMQ and Kafka.
  - Message Routing: Route messages across queues, regions, and instances with transformations.
  - Software Development: Install and configure SDKs for multiple languages.
  - Monitoring: Set up alerts, dashboards, and export metrics.
  - Data Integration: Integrate databases (e.g., PostgreSQL CDC) and backup to OSS/Elasticsearch.
  - Event Orchestration: Manage event buses, rules, sources, targets, and streams via API or console.
  - Event Transformation: Process events using API destinations, connections, and agents.

  Trigger: EventBridge, 事件总线, event bus, 事件规则, event rule, 事件源, event source, 事件目标, event target, 集成, integration, HTTP, API destination, webhook, 钉钉, dingtalk, jenkins, lark, wecom, 消息队列, message queue, RocketMQ, Kafka, MQTT, RabbitMQ, OSS, PostgreSQL, CDC, 监控, monitoring, 告警, alert, 仪表板, dashboard, SDK, 控制台, console, API, 代码, code, 调用, 接口, 编程, programming, 操作, 管理, 界面, 权限, IAM, RAM, 安全, security, 认证, authentication, 签名, signature
---

# EventBridge Skill

## 我想做什么 (Common User Intents)

- **集成外部服务或应用 (Integrate external services or applications)** — Connect DingTalk, Jenkins, or custom HTTP endpoints to EventBridge → `skills/eb/intent/eb-integrate-service/SKILL.md` (2 alternative paths)
- **将事件投递到存储或消息队列 (Deliver events to storage or message queues)** — Send events to OSS, RabbitMQ, or MQTT sinks → `skills/eb/intent/eb-deliver-mq/SKILL.md` (2 alternative paths)
- **管理事件规则与动态路由 (Manage event rules and dynamic routing)** — Set up content-based routing, filtering, and cross-region message flows → `skills/eb/intent/eb-manage-routing/SKILL.md` (2 alternative paths)
- **监控事件流并设置告警 (Monitor event streams and set up alerts)** — Create dashboards, configure alerts, and export metrics for event streams → `skills/eb/intent/eb-monitor-events/SKILL.md` (2 alternative paths)

## 平台概述

| 能力领域 | 类型 | 子 Skill | 说明 |
|----------|------|----------|------|
| 身份与访问管理 (Identity and Access Management) | api | eb-iam | Manage service-linked roles and IAM permissions for EventBridge. |
| 安全 (Security) | api | eb-security | Implement API request authentication and signature mechanisms. |
| 数据处理 (Data Processing) | guide | eb-data | Build AI-powered data processing pipelines through the console. |
| 事件集成 (Event Integration) | guide | eb-integration | Integrate external applications (e.g., DingTalk, Jenkins) via HTTP/API destinations in the console. |
| 事件集成 (Event Integration) | api | eb-delivery | Deliver events to sinks like OSS, MQTT, and RabbitMQ via API. |
| 事件流管理 (Event Stream Management) | guide | eb-event-stream-management | Configure event sources such as RocketMQ and Apache Kafka in the console. |
| 消息路由 (Message Routing) | guide | eb-message-routing | Route messages across queues, regions, and instances with transformations (e.g., content mapping, splitting). |
| 软件开发 (Software Development) | guide | eb-sdk | Install and configure EventBridge SDKs for C++, Go, Java, PHP, JavaScript, and TypeScript. |
| 监控 (Monitoring) | guide | eb-monitoring | Set up alert rules, create dashboards, and export monitoring data via the console. |
| 数据集成 (Data Integration) | api | eb-data_integration | Configure PostgreSQL CDC and other data sources via API. |
| 数据集成 (Data Integration) | guide | eb-data_integration-guide | Set up backup and sink connectors (e.g., OSS, Elasticsearch) in the console. |
| 事件编排 (Event Orchestration) | api | eb-event | Manage event buses, rules, sources, targets, streams, and publish/query events via API. |
| 事件编排 (Event Orchestration) | guide | eb-event_orchestration | Perform event management tasks (e.g., view buses, publish events) in the console. |
| 事件转换 (Event Transformation) | api | eb-processing | Manage API destinations, connections, agents, and test event patterns via API. |
| 事件转换 (Event Transformation) | guide | eb-event_transformation | Start connectors and manage event processing workflows in the console. |

## 意图路由指南

- **高层用户意图（如：怎么部署模型 / how to deploy）** → intent skills (recommended starting point)
- **API/SDK/代码/编程/code/programming/调用/接口** → api skills
- **控制台/操作/console/界面/管理台/dashboard/页面** → guide skills

By domain:
- **身份与访问管理**: IAM, RAM, service linked role, 权限管理, 角色创建
- **安全**: authentication, signature, API security, 请求签名, 安全认证
- **数据处理**: AI, inference, data pipeline, 人工智能, 数据管道, 处理
- **事件集成**: integration, HTTP, API destination, webhook, 钉钉, jenkins, lark, wecom, 集成, 连接外部系统
- **事件流管理**: RocketMQ, Kafka, SLS, event source, 事件源, 日志流, 消息队列, 流配置
- **消息路由**: message routing, cross-region, cross-instance, content mapping, 动态路由, 内容拆分, 消息转换, 队列管理
- **软件开发**: SDK, C++, Go, Java, PHP, TypeScript, install, dependency, 编程语言, 开发库
- **监控**: monitoring, alert, dashboard, metrics, Cloud Eye, 告警, 仪表板, 实时监控, 指标导出
- **数据集成**: PostgreSQL, CDC, data backup, OSS sink, 数据备份, 数据归档, 数据库集成
- **事件编排**: event bus, event rule, event source, event target, publish event, 事件总线, 事件规则, 发布事件, 查询事件
- **事件转换**: API destination, connection, agent, event pattern, 事件模式测试, 连接器管理

## 通用信息

### API Information
- **Base URL**: API endpoints follow the standard regional format (e.g., `https://eventbridge.{region}.aliyuncs.com`)
- **Authentication**: All API requests require signature-based authentication using your AccessKey ID and Secret.
- **Environment Variables**: Store credentials securely using environment variables (e.g., `ALIBABA_CLOUD_ACCESS_KEY_ID`, `ALIBABA_CLOUD_ACCESS_KEY_SECRET`).
- **SDK Installation**: Use language-specific package managers (e.g., `pip install alibabacloud_eventbridge`, `npm install @alicloud/eventbridge`).

### Console Information
- **Console URL**: Access EventBridge via the cloud console at [EventBridge Console](https://eventbridge.console.aliyun.com/)
- **Login**: Log in with your Alibaba Cloud account and ensure appropriate RAM permissions.
- **Navigation**: Use the left-side menu to access domains like Event Buses, Rules, Streams, Connectors, Monitoring, and Integrations.

## 常见问题

1. **Should I use the API or the console?**  
   Use the **console** for initial setup, exploration, and one-off operations. Use the **API/SDK** for automation, CI/CD integration, or programmatic control.

2. **How do I get started with EventBridge permissions?**  
   Ensure your RAM user has the necessary policies (e.g., `AliyunEventBridgeFullAccess`) or create a service-linked role via the `eb-iam` skill.

3. **Can I monitor event delivery failures?**  
   Yes—use the **monitoring** domain to set up alert rules on metrics like `DeliveryFailedCount` and create dashboards for visibility.

4. **How do I integrate a third-party app like DingTalk?**  
   Start with the **intent skill** for integration, which routes to either the `eb-integration` (console) or `eb-delivery`/`eb-processing` (API) based on your approach.

5. **Where do I find SDK installation instructions?**  
   Refer to the **software development** (`eb-sdk`) guide skill for language-specific setup steps and dependency management.