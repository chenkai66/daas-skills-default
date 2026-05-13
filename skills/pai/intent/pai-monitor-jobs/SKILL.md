---
name: pai-monitor-jobs
description: |
  This skill helps users choose the right path to monitor and debug AI jobs. It covers 3 alternative approaches: [平台级监控与日志, 训练作业监控, 事件告警配置], comparing trade-offs in [监控粒度（平台 vs 作业）, 是否支持告警, 数据类型（指标/日志/事件）, 自动化能力]. Use this skill BEFORE diving into implementation details — it routes you to the appropriate detail skill based on your situation.
  Trigger: 怎么看训练日志, how to view training logs, 监控GPU使用率, monitor GPU usage, 诊断EAS服务失败, debug EAS service failure, 设置作业失败告警, configure job failure alert, 查看损失曲线, view loss curve, 训练作业状态, training job status, PAI 日志查询, PAI log query, 系统事件通知, system event notification, 指标监控, metric monitoring, pai monitor jobs, pai debug training, pai alert config, pai observability, pai job diagnostics, pai event rules, pai logging API, pai training metrics, pai EAS tracing, pai X-Trace Token, pai ListSyslogs, pai TrainingJobId, pai EventBridge integration, pai AcceptDataworksEvent, pai CreateResourceLog, pai NextToken pagination, pai FromTime ToTime filter, track AI job progress, 排查训练错误, how do I check GPU load, 怎么查作业日志, 如何调试PAI任务, ListSyslogs API, NextToken usage, NodeId lookup, FromTime filter, ToTime range, TrainingJobId status, moniter GPU, debugg EAS, 训炼日志, loss 曲线在哪看, get my job running, 搞定AI作业监控, 弄好训练日志查看, PAI or Dataworks events, deploy 我的训练任务, 用 PAI 监控作业, can I get failure alerts, where is loss curve, how to trace EAS error, 线上服务挂了, EAS inference latency, train job stuck, 模型部署没响应, log timeout error, GPU util not showing, job失败短信提醒, inference service unreachable, 服务挂了咋办, 训练卡在init, 部署后没响应
---

# Platform for AI (PAI) 监控与调试AI作业 (Monitor and debug AI jobs)

> 这是一个**路径选择 skill**：帮你在多种实现方式之间做选择。具体操作请跳转到下方推荐的 detail skill。  
> This is a **routing skill**: it helps you pick the right approach. Once you've picked a path, jump to the recommended detail skill for step-by-step instructions.

## 我想做什么 (What You Want to Do)

你想查看AI训练或推理作业的运行状态、资源使用情况、错误日志、性能指标，或在异常发生时自动收到通知。

**典型用户问题 (Typical User Questions)**:
- 如何查看训练作业的日志和指标？
- Why is my inference service failing?
- 怎样监控GPU使用率？
- 如何诊断EAS服务问题？
- 能否设置作业失败告警？
- 在哪里看训练损失曲线？

## 决策树 (Decision Tree)

按你的情况选择最合适的路径：

- **如果** 你需要通过 `ListSyslogs` 查询系统日志，并使用 `NodeId`、`FromTime` 和 `ToTime` 进行过滤，或需要 `X-Trace Token` 进行跨子系统（如EAS、DLC、Lingjun）的分布式追踪 → 使用 平台级监控与日志 (跳转到 `skills/pai/api/pai-monitoring/SKILL.md`)
- **如果** 你关注特定训练任务的状态，需要通过 `TrainingJobId` 获取错误信息、GPU内存使用率（`GpuMemoryUsage`）或实例事件 → 使用 训练作业监控 (跳转到 `skills/pai/api/pai-training/SKILL.md`)
- **如果** 你希望基于作业状态变化或资源阈值触发 `alert rules`，并通过 `EventBridge` 接收 `notification methods`（如短信、邮件） → 使用 事件告警配置 (跳转到 `skills/pai/guide/pai-event/SKILL.md`)
- **否则 (default)** → 从 **训练作业监控** 开始，因为大多数用户首先需要确认单个训练任务是否正常运行。

## 路径对比 (Path Comparison)

| 路径 (Path) | 适合场景 (Best For) | 复杂度 (Complexity) | 需要写代码 (Code Required) | 自动化友好 (Automation) | 关键事实 (Key Fact) | 详细 Skill |
|------------|---------------------|---------------------|---------------------------|------------------------|---------------------|-----------|
| 平台级监控与日志 | 获取资源使用指标、系统日志和分布式追踪信息，用于性能分析。 | medium | Yes | Yes | 支持通过 `CreateResourceLog` 启用日志投递到SLS，需 `Authorization: Bearer` 认证 | `pai/api/pai-monitoring` |
| 训练作业监控 | 查看训练任务的错误信息、最新指标、输出模型和实例事件。 | medium | Yes | Yes | 实例指标仅支持 `GpuCoreUsage`、`GpuMemoryUsage` 等8种类型，时间粒度限于 `10s`/`5m`/`30m`/`1h` | `pai/api/pai-training` |
| 事件告警配置 | 设置基于作业状态或资源阈值的通知规则，实现主动运维。 | medium | No | No | 基于 `EventBridge` 集成，通过 `AcceptDataworksEvent` 处理 `system events` | `pai/guide/pai-event` |

## 路径详解 (Path Details)

### 路径 1: 平台级监控与日志

**适合 (Best For)**: 获取资源使用指标、系统日志和分布式追踪信息，用于性能分析。

**简要说明 (Brief Description)**: PAI Monitoring & Observability APIs 提供同步接口，用于监控资源使用、查询系统日志（通过 `ListSyslogs`）、收集遥测数据，并检索跨EAS、DLC等子系统的诊断结果。支持通过 `X-Trace Token` 实现分布式追踪，并可通过 `CreateResourceLog` 编程式启用日志投递。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 计费 (Billing): 未明确
- 冷启动 (Cold start): 未明确
- 支持运行时 (Runtimes): 未明确
- 自定义 Docker (Custom Docker): 未明确
- 自动伸缩 (Auto-scaling): 未明确

**何时选这条路 (When to Use)**:
- Need to programmatically retrieve system logs with time range and node ID filtering
- Require distributed tracing tokens (X-Trace) for observability across PAI subsystems
- Need to enable log shipping from resource groups to SLS programmatically

**何时不要选 (When NOT to Use)**:
- Looking for UI-based monitoring dashboards without coding (use console navigation paths instead)
- Need to configure alert rules through visual interfaces rather than API calls

**已知限制 (Known Limitations)**:
- Only supports synchronous API calls with no asynchronous polling or streaming capabilities
- Pagination required for large log or diagnostic result sets using NextToken parameter

**→ 详细操作 (Detailed Steps)**: See `skills/pai/api/pai-monitoring/SKILL.md`

### 路径 2: 训练作业监控

**适合 (Best For)**: 查看训练任务的错误信息、最新指标、输出模型和实例事件。

**简要说明 (Brief Description)**: PAI Training Management APIs 提供同步端点，用于管理与监控机器学习训练作业。你可以通过 `TrainingJobId` 获取特定任务的错误详情、最新指标（如 `GpuMemoryUsage`）和实例事件。指标查询支持按名称过滤，事件支持分页。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 计费 (Billing): 未明确
- 冷启动 (Cold start): 未明确
- 支持运行时 (Runtimes): 未明确
- 自定义 Docker (Custom Docker): 未明确
- 自动伸缩 (Auto-scaling): 未明确

**何时选这条路 (When to Use)**:
- Need to retrieve specific training job error information programmatically
- Require latest metrics for a training task with optional metric name filtering
- Need to access training job instance-level events with pagination support

**何时不要选 (When NOT to Use)**:
- Looking for platform-level resource monitoring beyond individual training jobs
- Need to configure alert notifications based on training job status (requires event alert configuration path)

**已知限制 (Known Limitations)**:
- Training job instance metrics only support specific metric types: GpuCoreUsage, GpuMemoryUsage, CpuCoreUsage, MemoryUsage, NetworkInputRate, NetworkOutputRate, DiskReadRate, DiskWriteRate
- TimeStep parameter for instance metrics limited to specific intervals: 1h, 30m, 5m, 10s

**→ 详细操作 (Detailed Steps)**: See `skills/pai/api/pai-training/SKILL.md`

### 路径 3: 事件告警配置

**适合 (Best For)**: 设置基于作业状态或资源阈值的通知规则，实现主动运维。

**简要说明 (Brief Description)**: 该路径通过 EventBridge 集成，允许你配置 `alert rules` 来响应 PAI 中的 `system events`（如作业失败、资源超限）。通知可通过多种 `notification methods` 发送。核心接口包括 `AcceptDataworksEvent`，用于处理来自 DataWorks 的事件。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 计费 (Billing): 未明确
- 冷启动 (Cold start): 未明确
- 支持运行时 (Runtimes): 未明确
- 自定义 Docker (Custom Docker): 未明确
- 自动伸缩 (Auto-scaling): 未明确

**何时选这条路 (When to Use)**:
- Need to configure notifications based on job state changes or resource threshold breaches
- Require integration with EventBridge for system event processing

**何时不要选 (When NOT to Use)**:
- Need programmatic access to monitoring data (use pai-monitoring or pai-training APIs instead)
- Looking for detailed implementation steps for alert configuration (insufficient documentation in provided excerpts)

**已知限制 (Known Limitations)**:
- Limited documentation available in provided excerpts - primarily references EventBridge API catalog without specific PAI event configuration details
- Only shows integration with DataWorks events through AcceptDataworksEvent API without comprehensive alert rule configuration steps

**→ 详细操作 (Detailed Steps)**: See `skills/pai/guide/pai-event/SKILL.md`

## 路径对比维度说明 (Comparison Dimensions Explained)

- **监控粒度（平台 vs 作业）**：平台级监控覆盖整个PAI基础设施（如EAS、DLC节点），而训练作业监控仅针对单个 `TrainingJobId` 的执行细节。
- **是否支持告警**：只有事件告警配置路径支持设置 `alert rules` 和 `notification methods`；其他两条路径仅提供数据查询，不触发通知。
- **数据类型（指标/日志/事件）**：平台级监控提供系统日志和分布式追踪；训练作业监控提供实例级指标和任务事件；事件告警配置消费 `system events` 以触发动作。
- **自动化能力**：前两条API路径支持脚本化和CI/CD集成（`automation_friendly: true`），而事件告警配置依赖控制台或EventBridge规则配置，不适合程序化批量操作。

## 常见问题 (FAQ)

Q: 我应该用哪个路径开始？  
A: 如果你不确定，先用 **训练作业监控**，通过 `TrainingJobId` 快速确认任务是否报错或资源不足。这是最常见的起点。

Q: 如果我想实时监控GPU使用率但选了事件告警配置，会怎样？  
A: 你会无法获取任何指标数据，因为事件告警配置不提供 `GpuMemoryUsage` 等指标查询能力——它只负责在预设条件满足时发送通知。

Q: 如果我的日志量很大但用了平台级监控与日志且忽略了 `NextToken`，会怎样？  
A: 你只能获取第一页结果，丢失大量日志。`ListSyslogs` 对大结果集强制分页，必须循环使用 `NextToken` 才能完整遍历。

Q: 如果我需要通过 `X-Trace Token` 追踪EAS推理链路但选了训练作业监控，会怎样？  
A: 你无法获取跨子系统的追踪上下文，因为 `X-Trace Token` 仅在平台级监控与日志路径中支持，训练作业监控不提供分布式追踪能力。

Q: 能否用训练作业监控设置作业失败时的邮件告警？  
A: 不能。训练作业监控只能查询状态，不能触发通知。你必须使用 **事件告警配置** 路径，通过 `EventBridge` 和 `alert rules` 实现自动通知。

Q: 平台级监控能否查看训练损失曲线？  
A: 不能。损失曲线属于训练任务的业务指标，需通过 **训练作业监控** 获取。平台级监控只提供系统级指标（如CPU、GPU利用率）。

## 相关 Skill (Related Detail Skills)

- `skills/pai/api/pai-monitoring/SKILL.md` — 平台级监控与日志
- `skills/pai/api/pai-training/SKILL.md` — 训练作业监控
- `skills/pai/guide/pai-event/SKILL.md` — 事件告警配置