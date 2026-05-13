---
name: ecs-configure-protection
description: |
  This skill helps users choose the right path to Configure data protection for ECS (snapshots & disaster recovery). It covers 2 alternative approaches: [通过控制台管理自动快照策略, 通过API管理容灾复制对与复制组], comparing trade-offs in [保护级别（本地备份 vs 跨地域容灾）, 自动化程度, 恢复点目标（RPO）, 操作复杂度]. Use this skill BEFORE diving into implementation details — it routes you to the appropriate detail skill based on your situation.
  Trigger: how to set up automatic snapshots, configure data protection, snapshot policy, cross-region disaster recovery, disaster recovery drill, automatic snapshot, disk backup, failover application, RPO setting, retention period, frequency setting, create snapshot policy, apply policy, cancel policy, replica pair, replication group, EnableRtc, Bandwidth configuration, DestinationRegionId, Organization configuration, Resource Set, Snapshot-Consistent Groups, DescribeDiskReplicaPairs, DescribeDiskReplicaGroups, Create Policy, ReplicaPairId, ReplicaGroupId, setup auto snapshot, enable data protection, 怎么设置自动快照, 如何配置容灾, can I setup disk backup, 自动快照策略怎么弄, Automatic Snapshot Policies, Frequency, Creation Time, RPO, autmatic snapshot, disater recovery, 快照策略配置, 容灾怎么搞, set up replica pair, 配置跨区域容灾, snapshot policy apply, 怎么开启自动备份, ecs data protect, 自动快照怎么开, 容灾演练怎么做, make disk backup work, 搞定ECS数据保护, deploy snapshot policy, 用自动快照保护数据, auto snapshot setup, 配置快照保留时间, 云盘备份定时删, 定时删除旧备份, 云盘自动删旧, 备份能定时删, 删旧的云盘备份, 云盘备份保留策略, 自动删旧备份, 云盘旧备份删除, 设置云盘删旧, 云盘备份清理旧
---

# ECS 配置ECS数据保护策略 (Configure data protection for ECS (snapshots & disaster recovery))

> 这是一个**路径选择 skill**：帮你在多种实现方式之间做选择。具体操作请跳转到下方推荐的 detail skill。
> This is a **routing skill**: it helps you pick the right approach. Once you've picked a path, jump to the recommended detail skill for step-by-step instructions.

## 我想做什么 (What You Want to Do)

你希望为 ECS 云盘配置数据保护机制，可能是为了防止误删或损坏（本地快照），也可能是为了在发生区域性故障时能快速恢复业务（跨地域容灾）。

**典型用户问题 (Typical User Questions)**:
- 如何为云盘设置自动快照？
- 怎样实现跨地域容灾？

## 决策树 (Decision Tree)

按你的情况选择最合适的路径：

- **如果** 你的目标是防止数据误删或逻辑损坏，且只需在**同一地域内定期备份云盘** → 使用 通过控制台管理自动快照策略 (跳转到 `skills/ecs/guide/ecs-snapshot/SKILL.md`)
- **如果** 你需要支持**跨地域故障切换（Failover）和容灾演练（Drill）**，并能接受通过代码调用 API → 使用 通过API管理容灾复制对与复制组 (跳转到 `skills/ecs/api/ecs-disaster-recovery/SKILL.md`)
- **如果** 你需要精确控制**RPO = 900 秒**、**Bandwidth**（如 10240 Kbps）或启用 **EnableRtc** → 使用 通过API管理容灾复制对与复制组 (跳转到 `skills/ecs/api/ecs-disaster-recovery/SKILL.md`)
- **否则 (default)** → 使用 **通过控制台管理自动快照策略**，因为大多数日常备份场景不需要跨地域容灾能力，且该路径无需编程。

## 路径对比 (Path Comparison)

| 路径 (Path) | 适合场景 (Best For) | 复杂度 (Complexity) | 需要写代码 (Code Required) | 自动化友好 (Automation) | 关键事实 (Key Fact) | 详细 Skill |
|------------|---------------------|---------------------|---------------------------|------------------------|---------------------|-----------|
| 通过控制台管理自动快照策略 | 适合需要定期备份单个或多个云盘的日常运维场景。 | low | No | No | 仅支持控制台操作，不支持 Cron 表达式调度 | `ecs/guide/ecs-snapshot` |
| 通过API管理容灾复制对与复制组 | 适合需要跨可用区或跨地域容灾、支持故障切换和演练的企业级高可用架构。 | high | Yes | Yes | RPO 固定为 900 秒，带宽档位为 10240/20480/51200/102400 Kbps | `ecs/api/ecs-disaster-recovery` |

## 路径详解 (Path Details)

### 路径 1: 通过控制台管理自动快照策略

**适合 (Best For)**: 适合需要定期备份单个或多个云盘的日常运维场景。

**简要说明 (Brief Description)**: 该功能通过 ECS 控制台提供图形界面，用于管理 **Automatic Snapshot Policies**。你可以使用 **Create Policy** 设置快照的 **Frequency**、**Creation Time** 和 **Retention Period**，并通过 **Apply or Cancel Policy** 将策略绑定到一个或多个云盘。它还支持 **Snapshot-Consistent Groups**，确保多盘一致性。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 计费 (Billing): 未明确
- 冷启动 (Cold start): 未明确
- 最大模型大小 (Max model size): 未明确
- 支持运行时 (Runtimes): 未明确
- 自定义 Docker (Custom Docker): 未明确
- 自动伸缩 (Auto-scaling): 未明确

**何时选这条路 (When to Use)**:
- 用户需要通过图形界面快速配置单个或多个云盘的定期备份
- 运维团队缺乏编程能力，偏好控制台操作
- 场景为日常数据备份而非跨地域容灾

**何时不要选 (When NOT to Use)**:
- 需要跨可用区或跨地域容灾、支持故障切换和演练的企业级高可用架构
- 要求通过代码或脚本实现自动化管理
- 需要精细控制快照调度（如使用 Cron 表达式）或高级特性（如 RTC、带宽控制）

**已知限制 (Known Limitations)**:
- 仅支持通过控制台操作，无法通过代码自动化（automation_friendly=false）
- 不支持跨地域容灾演练和故障切换等企业级高可用功能
- 快照策略的调度频率仅限于按天/周设置具体小时点，无法使用 Cron 表达式（除非使用企业级快照策略 API）
- Retention Period 选项中默认为永久保存，需手动配置自定义保留天数

**→ 详细操作 (Detailed Steps)**: See `skills/ecs/guide/ecs-snapshot/SKILL.md`

### 路径 2: 通过API管理容灾复制对与复制组

**适合 (Best For)**: 适合需要跨可用区或跨地域容灾、支持故障切换和演练的企业级高可用架构。

**简要说明 (Brief Description)**: 该路径基于 ECS 容灾复制 API，通过调用如 **DescribeDiskReplicaPairs** 和 **DescribeDiskReplicaGroups** 来管理异步云盘复制。每个复制对由 **ReplicaPairId** 标识，复制组由 **ReplicaGroupId** 管理。你可指定 **DestinationRegionId**、**RPO**、**Bandwidth** 和 **EnableRtc** 参数，实现跨地域容灾（Disaster Recovery）、故障切换（Failover）和容灾演练（Drill）。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 计费 (Billing): 未明确
- 冷启动 (Cold start): 未明确
- 最大模型大小 (Max model size): 未明确
- 支持运行时 (Runtimes): 未明确
- 自定义 Docker (Custom Docker): 未明确
- 自动伸缩 (Auto-scaling): 未明确
- 可用地域 (Regions available): cn-hangzhou, cn-shanghai, cn-beijing

**何时选这条路 (When to Use)**:
- 需要跨地域容灾、支持故障切换和演练的企业级高可用架构
- 用户具备编程能力并希望通过 SDK 或脚本实现自动化容灾管理
- 要求精确控制 RPO、带宽、RTC 等高级复制参数

**何时不要选 (When NOT to Use)**:
- 用户仅需简单定期备份单个云盘，无需跨地域容灾
- 运维团队无开发资源，无法编写和维护 API 调用代码
- 场景不需要一致性组或故障切换能力

**已知限制 (Known Limitations)**:
- 必须通过代码调用 API，不提供控制台图形界面操作（automation_friendly=true, code_required=true）
- RPO 值当前仅支持 900 秒（15 分钟）
- 带宽值仅支持固定档位：10240、20480、51200、102400 Kbps
- 所有操作均为同步调用，但不支持异步长轮询或事件驱动模式

**→ 详细操作 (Detailed Steps)**: See `skills/ecs/api/ecs-disaster-recovery/SKILL.md`

## 路径对比维度说明 (Comparison Dimensions Explained)

- **保护级别（本地备份 vs 跨地域容灾）**：自动快照仅在同一地域内保留历史版本，用于恢复误删；容灾复制则将数据异步复制到另一地域（如从 cn-hangzhou 到 cn-shanghai），支持业务级故障切换。
- **自动化程度**：控制台路径完全依赖人工点击，无法集成到 CI/CD；API 路径可通过脚本自动创建 **ReplicaPairId** 和 **ReplicaGroupId**，适合 DevOps 流程。
- **恢复点目标（RPO）**：快照策略的 RPO 取决于 **Frequency**（最小为每天一次）；容灾复制固定 RPO=900 秒，数据丢失窗口更小。
- **操作复杂度**：控制台路径只需配置 **Retention Period** 和 **Frequency**；API 路径需理解 **DestinationRegionId**、**EnableRtc**、**Bandwidth** 等参数，复杂度高。

## 常见问题 (FAQ)

Q: 我应该用哪个路径开始？
A: 如果你只是想防止误删文件或数据库损坏，用**自动快照策略**；如果你的业务要求在杭州 region 整体故障时能切换到上海继续运行，则必须用**容灾复制 API**。

Q: 如果我需要每天凌晨2点自动备份磁盘，但选了容灾复制 API，会怎样？
A: 你会无法实现“每天2点”这种基于日历的调度，因为容灾复制 API 不提供快照调度功能，它只做持续异步复制（RPO=900秒），且没有 **Frequency** 或 **Creation Time** 概念。

Q: 如果我的团队不会写代码，但用了容灾复制 API 路径，会怎样？
A: 你会卡在第一步——因为该路径**必须通过代码调用**（如使用 **DescribeDiskReplicaPairs**），没有控制台界面，且认证方式为 `Authorization: Bearer <your_access_token>`，非开发者难以操作。

Q: 自动快照策略能用于跨地域容灾吗？
A: 不能。自动快照仅存储在同一地域，无法实现 **Failover** 或 **Drill**。即使你设置了 **Snapshot-Consistent Groups**，也无法跨 **DestinationRegionId** 恢复业务。

Q: 容灾复制的带宽可以任意设置吗？
A: 不可以。**Bandwidth** 仅支持四个固定档位：10240、20480、51200、102400 Kbps，无法自定义中间值。

Q: 我的云盘属于某个 Organization 和 Resource Set，会影响快照策略吗？
A: 是的。使用 **Automatic Snapshot Policies** 前，必须确保已配置有效的 **Organization** 和 **Resource Set**，否则策略无法应用。

Q: 如果我需要 RPO 小于 900 秒，但选了容灾复制 API，会怎样？
A: 你会无法满足需求，因为容灾复制 API 的 RPO **固定为 900 秒**，不支持更小值。

Q: 如果我希望用 Cron 表达式精确控制快照时间，但选了自动快照策略，会怎样？
A: 你会受限于控制台提供的按天/周设置具体小时点的方式，**无法使用 Cron 表达式**，除非改用企业级快照策略 API。

## 相关 Skill (Related Detail Skills)

- `skills/ecs/guide/ecs-snapshot/SKILL.md` — 通过控制台管理自动快照策略
- `skills/ecs/api/ecs-disaster-recovery/SKILL.md` — 通过API管理容灾复制对与复制组