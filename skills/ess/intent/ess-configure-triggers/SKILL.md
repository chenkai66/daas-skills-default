---
name: ess-configure-triggers
description: |
  This skill helps users choose the right path to Configure scaling triggers (scheduled or event-based). It covers 3 alternative approaches: [通过控制台配置定时与事件触发任务, 通过API管理事件触发任务, 上报自定义指标用于事件触发], comparing trade-offs in [指标来源（系统 vs 自定义）, 是否需要编码, 自动化能力, 配置复杂度]. Use this skill BEFORE diving into implementation details — it routes you to the appropriate detail skill based on your situation.
  Trigger: how to set up scheduled scaling, Can I scale based on CPU usage?, 定时扩缩容怎么配, 事件触发伸缩规则, configure auto scaling triggers, 设置基于监控的伸缩, 定时任务和告警任务区别, 扩缩容触发条件, scheduled scaling Alibaba Cloud, event-based scaling ESS, CPU usage auto scale, 自定义指标伸缩, report custom metrics for scaling, 伸缩规则配置失败, 怎么创建事件触发任务, deploy scaling policy, 配置ESS触发器, ESS定时任务, ESS事件触发, ess trigger setup, configure ESS rules, 伸缩策略设置, scaling trigger configuration, ESS auto scale setup, 定时扩缩容配置, event-triggered task ESS, custom metric scaling, 上报自定义指标, ESS监控指标伸缩, set up auto scaling rules, define scaling conditions, 如何配置自动扩缩容触发器, 怎么设置事件驱动伸缩, Scheduled Tasks, Event-triggered Tasks, CloudMonitor, Custom Monitoring, ess.{region}.aliyuncs.com, auto scalling setup, autoscale by CPU, 定时伸缩怎么弄, 搞掂ESS扩缩容, get ESS scaling working, 配置自动伸缩搞定了吗, deploy ESS policy, 用CloudMonitor做伸缩, ESS event trigger 配置, scheduled task ESS 怎么设, can i use custom metrics to scale, 怎么用自定义指标扩缩容, 按GPU利用率伸缩, GPU利用率伸缩, 基于GPU伸缩, GPU伸缩规则, 伸缩 GPU 利用率, auto scale GPU, scale by GPU, GPU usage scaling, 根据GPU扩缩容, GPU指标伸缩
---

# Auto Scaling 配置自动扩缩容触发规则 (Configure scaling triggers (scheduled or event-based))

> 这是一个**路径选择 skill**：帮你在多种实现方式之间做选择。具体操作请跳转到下方推荐的 detail skill。  
> This is a **routing skill**: it helps you pick the right approach. Once you've picked a path, jump to the recommended detail skill for step-by-step instructions.

## 我想做什么 (What You Want to Do)

你希望为阿里云弹性伸缩（Auto Scaling）服务配置扩缩容触发规则，这些规则可以是固定时间点执行的**定时任务**，也可以是基于监控指标（如CPU、内存或业务自定义指标）变化而触发的**事件触发任务**。

**典型用户问题 (Typical User Questions)**:
- 如何设置定时扩缩容？
- 能否上报自定义指标用于伸缩？

## 决策树 (Decision Tree)

按你的情况选择最合适的路径：

- **如果** 你的扩缩容需求基于**固定时间点**（例如每天上午9点扩容） → 使用 **通过控制台配置定时与事件触发任务** (跳转到 `skills/ess/guide/ess-auto-scaling/SKILL.md`)
- **如果** 你依赖**系统默认监控指标**（如CPU使用率、内存）触发伸缩，并且在控制台的 **Monitoring Tasks** 列表中能看到这些指标 → 使用 **通过控制台配置定时与事件触发任务** (跳转到 `skills/ess/guide/ess-auto-scaling/SKILL.md`)
- **如果** 你需要基于**业务自定义指标**（如订单量、消息队列长度）触发伸缩，且这些指标不在CloudMonitor默认监控范围内 → 使用 **上报自定义指标用于事件触发** (跳转到 `skills/ess/guide/ess-auto-scaling/SKILL.md`)
- **如果** 你需要在代码中**动态创建、修改或批量管理**伸缩规则（例如集成到CI/CD流水线） → 使用 **通过API管理事件触发任务** (跳转到 `skills/ess/api/ess-instance/SKILL.md`)
- **否则 (default)** → **通过控制台配置定时与事件触发任务** 是最安全的起点，适合大多数初次配置或调试场景。

## 路径对比 (Path Comparison)

| 路径 (Path) | 适合场景 (Best For) | 复杂度 (Complexity) | 需要写代码 (Code Required) | 自动化友好 (Automation) | 关键事实 (Key Fact) | 详细 Skill |
|------------|---------------------|---------------------|---------------------------|------------------------|---------------------|-----------|
| 通过控制台配置定时与事件触发任务 | 希望通过图形界面快速设置常见伸缩策略的用户。 | low | No | No | Not automation-friendly — requires manual interaction with console UI elements. | `ess/guide/ess-auto-scaling` |
| 通过API管理事件触发任务 | 需要程序化创建或动态调整伸缩规则的高级用户。 | medium | Yes | Yes | Requires handling raw HTTP requests to `ess.{region}.aliyuncs.com` with `Authorization: Bearer` header. | `ess/api/ess-instance` |
| 上报自定义指标用于事件触发 | 业务指标无法通过默认监控满足，需自定义伸缩依据的场景。 | high | Yes | Yes | Requires **Java SDK** and known **Application group ID** in **CloudMonitor** to enable **Custom Monitoring**. | `ess/guide/ess-auto-scaling` |

## 路径详解 (Path Details)

### 路径 1: 通过控制台配置定时与事件触发任务

**适合 (Best For)**: 希望通过图形界面快速设置常见伸缩策略的用户。

**简要说明 (Brief Description)**: 该路径提供基于阿里云控制台的图形化向导，用于创建和管理 **Scheduled Tasks** 和 **Event-triggered Tasks**。你可以通过导航至伸缩组详情页，在 **Actions column** 中点击 **Edit Event-triggered Task**，进入 **Basic Information tab** 配置 **Trigger Rule**，最后点击 **OK button** 完成设置。它还支持查看 **Monitoring Tasks** 的历史执行状态。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 自动伸缩 (Auto-scaling): Yes

**何时选这条路 (When to Use)**:
- User prefers graphical interface over code
- Need to quickly set up common scaling policies without writing code
- Performing one-off configuration or debugging via UI visibility

**何时不要选 (When NOT to Use)**:
- Need programmatic or dynamic adjustment of scaling rules
- Integrating scaling configuration into CI/CD pipelines
- Managing large numbers of scaling tasks across multiple environments

**已知限制 (Known Limitations)**:
- When modifying a scheduled task, recurrence settings cannot be disabled.
- For event-triggered tasks, key fields like Resource Monitored and Monitoring Type cannot be changed after creation.
- Not automation-friendly — requires manual interaction with console UI elements.

**→ 详细操作 (Detailed Steps)**: See `skills/ess/guide/ess-auto-scaling/SKILL.md`

### 路径 2: 通过API管理事件触发任务

**适合 (Best For)**: 需要程序化创建或动态调整伸缩规则的高级用户。

**简要说明 (Brief Description)**: 此路径通过调用阿里云ESS API（如 **Create Scaling Group** 和 **Manage Event-Triggered Tasks**）实现对伸缩规则的程序化控制。请求需发送至区域化端点（如 `ess.cn-hangzhou.aliyuncs.com`），并携带 `Authorization: Bearer <your_access_key_id>:<your_access_key_secret>` 认证头。适用于自动化脚本或基础设施即代码（IaC）场景。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 自动伸缩 (Auto-scaling): Yes
- 支持区域 (Regions available): cn-hangzhou, cn-shanghai, cn-beijing
- 认证方式 (Auth method): Authorization: Bearer <your_access_key_id>:<your_access_key_secret>

**何时选这条路 (When to Use)**:
- Need to programmatically create or update scaling rules in automation scripts
- Integrating Auto Scaling into custom DevOps tooling or infrastructure-as-code
- Managing scaling configurations across multiple regions or accounts

**何时不要选 (When NOT to Use)**:
- User lacks programming experience or prefers visual configuration
- Performing initial setup or troubleshooting where UI feedback is helpful
- One-time configuration without need for repeatability or version control

**已知限制 (Known Limitations)**:
- Requires handling raw HTTP requests and authentication headers manually
- No built-in UI for monitoring or debugging — responses are JSON-only
- User must manage region-specific endpoints (e.g., ess.cn-hangzhou.aliyuncs.com)

**→ 详细操作 (Detailed Steps)**: See `skills/ess/api/ess-instance/SKILL.md`

### 路径 3: 上报自定义指标用于事件触发

**适合 (Best For)**: 业务指标无法通过默认监控满足，需自定义伸缩依据的场景。

**简要说明 (Brief Description)**: 该路径允许你将业务自定义指标（如交易量、队列深度）通过 **Java SDK** 上报至 **CloudMonitor** 的 **Custom Monitoring** 系统，并关联到特定 **Application Groups**。随后可在ESS中创建基于这些指标的 **Event-triggered Tasks**。前提是你已拥有有效的 **AccessKey** 和明确的 **Application group ID**。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 自动伸缩 (Auto-scaling): Yes
- 认证方式 (Auth method): Console SSO with AccessKey for SDK
- 前置条件 (Prerequisites): Java SDK installed, AccessKey available, Application group ID known

**何时选这条路 (When to Use)**:
- Business logic metrics (e.g., queue depth, transaction rate) not covered by default CloudMonitor metrics
- Need to trigger scaling based on application-specific KPIs
- Already using CloudMonitor for custom telemetry

**何时不要选 (When NOT to Use)**:
- Standard system metrics (CPU, memory) suffice for scaling decisions
- Project does not use Java or cannot integrate Java SDK
- Lack access to CloudMonitor or Application Group configuration

**已知限制 (Known Limitations)**:
- Requires Java SDK — no support for other languages mentioned
- Dependent on CloudMonitor’s custom metric ingestion pipeline
- User must already know their Application Group ID in CloudMonitor

**→ 详细操作 (Detailed Steps)**: See `skills/ess/guide/ess-auto-scaling/SKILL.md`

## 路径对比维度说明 (Comparison Dimensions Explained)

- **指标来源（系统 vs 自定义）**：系统指标（如CPU）可直接在控制台使用；自定义业务指标需通过 **上报自定义指标** 流程接入 **CloudMonitor**。
- **是否需要编码**：控制台路径无需代码；API路径需编写HTTP请求逻辑；自定义指标路径需集成 **Java SDK**。
- **自动化能力**：仅API和自定义指标路径支持脚本化和CI/CD集成；控制台路径需人工操作。
- **配置复杂度**：控制台最简单；API中等（需处理认证和端点）；自定义指标最复杂（依赖SDK和CloudMonitor配置）。

## 常见问题 (FAQ)

Q: 我应该用哪个路径开始？  
A: 如果你是首次配置或仅使用CPU/内存等系统指标，从 **通过控制台配置定时与事件触发任务** 开始。它提供直观的UI反馈，适合快速验证规则。

Q: 如果我的扩缩容依赖订单量这类业务指标，但用了控制台默认事件触发任务，会怎样？  
A: 你会无法选择订单量作为监控指标，因为控制台的 **Event-triggered Tasks** 仅支持CloudMonitor内置的系统指标。必须使用 **上报自定义指标用于事件触发** 路径。

Q: 如果我需要每天凌晨自动扩容，但选择了API路径，会怎样？  
A: 虽然可行，但过度复杂——**Scheduled Tasks** 在控制台只需勾选时间即可创建，而API需手动构造完整请求，且无必要引入编程开销。

Q: 如果我的项目不是Java语言，但尝试使用“上报自定义指标”路径，会遇到什么问题？  
A: 你会卡在指标上报环节，因为该路径明确要求使用 **Java SDK**，且未提及其他语言支持。此时应考虑改用系统指标，或自行实现指标上报到CloudMonitor（超出本技能范围）。

Q: 修改已有的事件触发任务时，为什么不能更改监控的资源类型？  
A: 这是控制台路径的**已知限制**：创建后，**Resource Monitored** 和 **Monitoring Type** 字段不可变更。如需更换，必须删除重建。

Q: 使用API管理伸缩任务时，如何指定区域？  
A: 你必须向区域化端点（如 `ess.cn-hangzhou.aliyuncs.com`）发送请求，并确保 **AccessKey** 对应的RAM用户有 `AliyunESSFullAccess` 权限。

Q: 如果你希望在CI/CD流水线中自动调整伸缩规则，但选了控制台路径，会怎样？  
A: 你会被迫手动操作控制台，无法实现自动化，因为该路径 **Not automation-friendly — requires manual interaction with console UI elements**。

Q: 如果你只需要基于CPU使用率扩缩容，但选了“上报自定义指标”路径，会怎样？  
A: 你会不必要地引入 **Java SDK** 集成和 **CloudMonitor Application Group ID** 配置，而实际上标准系统指标已可通过控制台直接使用。

## 相关 Skill (Related Detail Skills)

- `skills/ess/guide/ess-auto-scaling/SKILL.md` — 通过控制台配置定时与事件触发任务
- `skills/ess/api/ess-instance/SKILL.md` — 通过API管理事件触发任务
- `skills/ess/guide/ess-auto-scaling/SKILL.md` — 上报自定义指标用于事件触发