---
name: opensearch-monitor-logs
description: |
  This skill helps users choose the right path to Monitor and analyze operational logs. It covers 2 alternative approaches: [通过API查询统计日志, 在控制台配置监控与日志], comparing trade-offs in [集成灵活性, 可视化能力, 技术门槛, 实时性]. Use this skill BEFORE diving into implementation details — it routes you to the appropriate detail skill based on your situation.
  Trigger: 怎么查看OpenSearch日志, how to monitor OpenSearch logs, OpenSearch监控告警, 查看统计日志, 获取运营报告, SDK日志配置, CloudMonitor集成, 查询慢日志, hotword排名, error log分析, ListStatisticLogs, ListStatisticReport, View CloudMonitor Metrics, Business Operation Report, Report Statistics, Initiative Alert, Application Name dropdown, Business Scenario dropdown, Date picker, UNIX timestamp, Authorization: Bearer, appGroupIdentity, moduleName=hot, pageNumber, pageSize, OpenSearch High-performance Search Edition, log4j2.xml, CloudMonitor console, 配置日志推送, 分析查询性能, 控制台看报表, API取日志, 外部系统集成日志, 自定义监控仪表盘, deploy logging, 日志实时告警, track OpenSearch logs, review operational logs, inspect query performance, how to check OpenSearch stats, 如何分析日志, 可以看慢查询日志吗, ListErrorLogs, moduleName=slow, opensearh日志, cloumonitor集成, 搞定日志监控, 弄好报表查看, 用CloudMonitor看日志, OpenSearch 日志怎么查, monitor opensearch with cloudmonitor, sdk日志咋配, 查看hotword报表, error日志怎么看, 业务指标查看, 在哪看业务指标, 查看业务指标, 业务指标在哪, 怎么看业务指标, 业务指标查询, 查业务指标, 业务指标位置, 找业务指标
---

# OpenSearch 监控与分析日志 (Monitor and analyze operational logs)

> 这是一个**路径选择 skill**：帮你在多种实现方式之间做选择。具体操作请跳转到下方推荐的 detail skill。  
> This is a **routing skill**: it helps you pick the right approach. Once you've picked a path, jump to the recommended detail skill for step-by-step instructions.

## 我想做什么 (What You Want to Do)

你想获取 OpenSearch 应用的运行日志、错误信息、热词排名或慢查询数据，并用于监控、告警或业务分析。你可以选择通过 API 程序化拉取结构化统计日志，或在控制台使用预置报表和云监控功能。

**典型用户问题 (Typical User Questions)**:
- 如何查看OpenSearch的统计日志？
- Can I monitor OpenSearch with CloudMonitor?
- How to get business operation reports?

## 决策树 (Decision Tree)

按你的情况选择最合适的路径：

- **如果** 你需要将日志数据集成到外部监控系统（如 Grafana、自研 BI 平台）或通过脚本自动化分析 → 使用 通过API查询统计日志 (跳转到 `skills/opensearch/api/opensearch-log/SKILL.md`)
- **如果** 你使用的是 **OpenSearch High-performance Search Edition** 并希望在控制台直接设置 **CloudMonitor 告警** 或查看 **Business Operation Report** → 使用 在控制台配置监控与日志 (跳转到 `skills/opensearch/guide/opensearch-logging/SKILL.md`)
- **如果** 你需要基于 **UNIX timestamp**、**appGroupIdentity** 和分页参数（**pageNumber**, **pageSize**）调用 **ListStatisticLogs** 或 **ListStatisticReport** 接口 → 使用 通过API查询统计日志
- **否则 (default)** → 在控制台配置监控与日志（适合大多数希望快速可视化、无需编码的用户）

## 路径对比 (Path Comparison)

| 路径 (Path) | 适合场景 (Best For) | 复杂度 (Complexity) | 需要写代码 (Code Required) | 自动化友好 (Automation) | 关键事实 (Key Fact) | 详细 Skill |
|------------|---------------------|---------------------|---------------------------|------------------------|---------------------|-----------|
| 通过API查询统计日志 | 需要程序化获取日志数据用于自定义分析或集成到外部监控系统。 | medium | Yes | Yes | 支持 **ListStatisticLogs** 和 **ListStatisticReport** API，需 **Authorization: Bearer** 认证 | `opensearch/api/opensearch-log` |
| 在控制台配置监控与日志 | 希望通过云监控或内置报表快速查看应用状态和业务指标，无需开发。 | low | No | No | 提供 **View CloudMonitor Metrics** 和 **Business Operation Report**，仅限 **OpenSearch High-performance Search Edition** | `opensearch/guide/opensearch-logging` |

## 路径详解 (Path Details)

### 路径 1: 通过API查询统计日志

**适合 (Best For)**: 需要程序化获取日志数据用于自定义分析或集成到外部监控系统。

**简要说明 (Brief Description)**: 该路径使用 OpenSearch 的 **ListStatisticLogs** 和 **ListStatisticReport** API，通过同步 HTTP GET 请求程序化获取统计日志，包括热词排名（**moduleName=hot**）、应用错误日志（**moduleName=error**）和慢查询日志（**moduleName=slow-log**）。调用时需提供 **appGroupIdentity**、时间范围（以 **UNIX timestamp** 表示）以及分页参数 **pageNumber** 和 **pageSize**，并使用 **Authorization: Bearer** 进行认证。

**关键事实 (Key Facts)** — pulled from fact_card.facts:  
（无具体计费、冷启动等数据，fact_card 中相关字段为 null）

**何时选这条路 (When to Use)**:
- Need to integrate OpenSearch log data into external monitoring or analytics systems programmatically
- Building custom dashboards or business intelligence reports requiring hotword rankings, error logs, or slow query data
- Automating operational log analysis via scripts or CI/CD pipelines

**何时不要选 (When NOT to Use)**:
- User prefers GUI-based log exploration without writing code
- Need real-time alerting based on log patterns (requires CloudMonitor integration via console path)
- Looking for raw query/write logs rather than pre-aggregated statistical logs

**已知限制 (Known Limitations)**:
- Only supports specific module types for statistical logs: 'hot' (hotword rankings), 'error' (application error logs), and 'slow-log' (slow query logs)
- Time range parameters must be provided as UNIX timestamps in seconds, not milliseconds
- Pagination is required for large result sets using pageNumber and pageSize parameters
- Bearer Token authentication is required; other auth methods like AccessKey are not recommended for these APIs

**→ 详细操作 (Detailed Steps)**: See `skills/opensearch/api/opensearch-log/SKILL.md`

### 路径 2: 在控制台配置监控与日志

**适合 (Best For)**: 希望通过云监控或内置报表快速查看应用状态和业务指标，无需开发。

**简要说明 (Brief Description)**: 该路径通过 OpenSearch 控制台提供 **View CloudMonitor Metrics**、**Business Operation Report** 和 **Report Statistics** 功能。用户可通过 **Application Name dropdown**、**Business Scenario dropdown** 和 **Date picker** 筛选数据，并设置 **Initiative Alert**。注意：**CloudMonitor 集成仅适用于 OpenSearch High-performance Search Edition**，而 SDK 日志（如 **log4j2.xml** 配置）仍需在代码中完成，不属于控制台操作。

**关键事实 (Key Facts)** — pulled from fact_card.facts:  
（无具体计费、冷启动等数据，fact_card 中相关字段为 null）

**何时选这条路 (When to Use)**:
- User wants quick visibility into application performance through pre-built business operation reports
- Need to set up CloudMonitor alerts for OpenSearch instance metrics without coding
- Prefer point-and-click interface over API integration for basic log monitoring

**何时不要选 (When NOT to Use)**:
- Need to export log data for external analysis or custom dashboarding
- Working with OpenSearch Vector Search Edition (CloudMonitor button not available)
- Require access to raw SDK logs during development (must configure logging in code, not console)

**已知限制 (Known Limitations)**:
- SDK logging configuration is not a console operation—it requires code-level setup with Log4j and Maven dependencies
- CloudMonitor integration only available for OpenSearch High-performance Search Edition instances
- Business Operation Report requires pre-configured application metrics collection to be useful
- No programmatic access to log data—only manual UI interactions supported

**→ 详细操作 (Detailed Steps)**: See `skills/opensearch/guide/opensearch-logging/SKILL.md`

## 路径对比维度说明 (Comparison Dimensions Explained)

- **集成灵活性**：API 路径支持任意外部系统集成（如通过 **ListStatisticLogs** 拉取数据到 Kafka），而控制台路径仅限阿里云生态内使用。
- **可视化能力**：控制台提供开箱即用的 **Business Operation Report** 和 **CloudMonitor console** 图表；API 路径需自行构建可视化。
- **技术门槛**：控制台路径只需点击操作（低门槛）；API 路径需处理 **UNIX timestamp**、**Bearer Token** 和分页逻辑（中等门槛）。
- **实时性**：两者均非毫秒级实时，但 **CloudMonitor** 支持基于指标的 **Initiative Alert**，而 API 路径需轮询，无法直接触发告警。

## 常见问题 (FAQ)

Q: 我应该用哪个路径开始？  
A: 如果你没有开发资源且使用 **OpenSearch High-performance Search Edition**，从控制台路径开始；如果你需要将日志接入外部系统或自动化分析，请选择 API 路径。

Q: 如果我的实例是 **OpenSearch Vector Search Edition** 但选了控制台路径，会怎样？  
A: 你会在控制台找不到 **View CloudMonitor Metrics** 按钮，因为 **CloudMonitor 集成仅对 OpenSearch High-performance Search Edition 开放**，导致无法设置监控告警。

Q: 如果我需要分析原始 SDK 日志（如调试推送失败），但选了控制台路径，会怎样？  
A: 你无法在控制台看到原始日志——**SDK logging 配置必须通过代码设置 log4j2.xml**，控制台不提供此功能，你会遗漏关键调试信息。

Q: 如果我用 API 路径但传入了毫秒级时间戳，会发生什么？  
A: API 会返回空结果或报错，因为 **ListStatisticLogs** 要求时间范围参数必须是 **UNIX timestamp（秒）**，而非毫秒。

Q: 能否同时使用两个路径？  
A: 可以。例如：用控制台快速查看 **Business Operation Report**，同时用 **ListStatisticReport** API 将热词数据（**moduleName=hot**）同步到内部 BI 系统。

Q: 分页参数 **pageSize** 最大是多少？  
A: fact_card 未明确最大值，但指出“大结果集必须分页”，建议从较小值（如 50）开始，避免超时。

## 相关 Skill (Related Detail Skills)

- `skills/opensearch/api/opensearch-log/SKILL.md` — 通过API查询统计日志
- `skills/opensearch/guide/opensearch-logging/SKILL.md` — 在控制台配置监控与日志