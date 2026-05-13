---
name: alinux-manage-lifecycle
description: |
  This skill helps users choose the right path to Manage ECS instance creation, configuration, and maintenance. It covers 3 alternative approaches: [通过控制台或镜像创建和配置实例, 使用CLI从CentOS迁移至Alibaba Cloud Linux, 解决实例启动、内核升级或Pod删除等故障], comparing trade-offs in [操作阶段（创建 vs 迁移 vs 故障恢复）, 是否需要命令行操作, 自动化支持程度, 前置条件依赖]. Use this skill BEFORE diving into implementation details — it routes you to the appropriate detail skill based on your situation.
  Trigger: how to create ECS, deploy hardened instance, batch create instances, migrate from CentOS, instance won't boot, kernel upgrade failed, CLI migration, console creation, troubleshooting, system diagnosis, custom image deploy, component management, subscription management, deploy ECS, create instance, ECS lifecycle, manage ECS, Alibaba Cloud Linux deployment, alinux setup, CentOS 8 migration, boot failure, fix kernel panic, MLPS 2.0 Level 3 image, Cloud Assistant Agent, ACK clusters, Security Center, OOM error, launch ECS, set up instance, provision server, 怎么创建ECS, 如何配置实例, 可以批量建机吗, Migrate OS, Alibaba Cloud Linux 3, grubby, resize2fs, deply ECS, instnace, centos迁移, ecs搞不定, get instance running, 弄好ECS, deploy 我的ECS, 用CLI创建实例, Alinux怎么装, 实例起不来怎么办, fix boot issue, 系统参数调优, run AC2 containers, 安全加固镜像, 镜像在哪找, 实例开不了机, 开不了机咋整, 用镜像快速部署, 快速部署多台, instance无法启动, instace无法启动, 求解无法启动
---

# Alibaba Cloud Linux 管理ECS实例的创建、配置与维护 (Manage ECS instance creation, configuration, and maintenance)

> 这是一个**路径选择 skill**：帮你在多种实现方式之间做选择。具体操作请跳转到下方推荐的 detail skill。  
> This is a **routing skill**: it helps you pick the right approach. Once you've picked a path, jump to the recommended detail skill for step-by-step instructions.

## 我想做什么 (What You Want to Do)

你希望在 Alibaba Cloud Linux 环境下完成 ECS 实例的全生命周期管理——包括首次创建、从现有系统迁移，或修复运行中的严重故障。

**典型用户问题 (Typical User Questions)**:
- 如何从CentOS迁移到Alibaba Cloud Linux？
- 怎样批量创建多个实例？
- 实例无法启动怎么办？
- 如何配置系统性能参数？

## 决策树 (Decision Tree)

按你的情况选择最合适的路径：

- **如果** 你正在新建 ECS 实例、使用 **MLPS 2.0 Level 3 image** 或需通过 **Custom Image** 批量部署 → 使用 **通过控制台或镜像创建和配置实例** (跳转到 `skills/alinux/guide/alinux-instance/SKILL.md`)
- **如果** 你已有 **CentOS 8** ECS 实例且处于 **Stopped state**，希望迁移到 **Alibaba Cloud Linux 3** → 使用 **使用CLI从CentOS迁移至Alibaba Cloud Linux** (跳转到 `skills/alinux/cli/alinux-instance/SKILL.md`)
- **如果** 实例已运行但遭遇 **kernel panic**、**Page Fault exception**、**GRUB configuration corruption** 或 **OOM error** → 使用 **解决实例启动、内核升级或Pod删除等故障** (跳转到 `skills/alinux/troubleshooting/alinux-instance/SKILL.md`)
- **否则 (default)** → 从 **通过控制台或镜像创建和配置实例** 开始，这是最通用的起点，适用于首次部署和标准配置场景。

## 路径对比 (Path Comparison)

| 路径 (Path) | 适合场景 (Best For) | 复杂度 (Complexity) | 需要写代码 (Code Required) | 自动化友好 (Automation) | 关键事实 (Key Fact) | 详细 Skill |
|------------|---------------------|---------------------|---------------------------|------------------------|---------------------|-----------|
| 通过控制台或镜像创建和配置实例 | 首次创建实例、使用安全加固镜像或批量部署的标准操作。 | low | No | No | Requires **Security Center** baseline checks for batch creation from hardened images | `alinux/guide/alinux-instance` |
| 使用CLI从CentOS迁移至Alibaba Cloud Linux | 已有CentOS系统，希望平滑迁移到Alibaba Cloud Linux的用户。 | medium | Yes | Yes | Only supports migration from **CentOS 8** in **Stopped state** via **Migrate OS** CLI | `alinux/cli/alinux-instance` |
| 解决实例启动、内核升级或Pod删除等故障 | 实例已创建但遇到生命周期中断问题（如无法启动、升级失败）。 | high | Yes | No | Fixes require tools like **grubby**, **resize2fs**, **lvextend** for **THP** or LVM issues | `alinux/troubleshooting/alinux-instance` |

## 路径详解 (Path Details)

### 路径 1: 通过控制台或镜像创建和配置实例

**适合 (Best For)**: 首次创建实例、使用安全加固镜像或批量部署的标准操作。

**简要说明 (Brief Description)**: 该路径通过阿里云控制台完成 **Create Instance** 操作，支持选择 **MLPS 2.0 Level 3 image** 实现安全加固，并可通过 **Custom Image** 批量部署。用户可配置 **Logon Credentials**，并通过 **Component Management** 和 **Subscription Management** 管理运行时组件，利用 **System Diagnosis** 功能进行基础排错。

**关键事实 (Key Facts)** — pulled from fact_card.facts:  
*(所有字段在 fact_card 中均为 null，故省略)*

**何时选这条路 (When to Use)**:
- User needs to create first-time ECS instances with MLPS 2.0 security hardening
- User wants to deploy AI models using pre-configured Alibaba Cloud Linux 3.2104 LTS images via GUI
- User prefers point-and-click interface over CLI or scripting
- User needs to perform one-off system diagnostics (OOM, I/O traffic) through console

**何时不要选 (When NOT to Use)**:
- User requires automated, scriptable deployment (use CLI migration path instead)
- User is migrating from CentOS and needs programmatic OS transition
- Instance is already running but experiencing boot/kernel failures (requires troubleshooting path)

**已知限制 (Known Limitations)**:
- Username and password authentication 在该路径下支持有限或需额外配置 — 请查阅 detail skill 确认
- Requires pre-existing hardened instance that passed Security Center baseline checks for batch creation from custom image
- Component Management requires managed ACK clusters
- Subscription Management requires Cloud Assistant Agent to be installed
- Not automation-friendly — relies on manual console navigation

**→ 详细操作 (Detailed Steps)**: See `skills/alinux/guide/alinux-instance/SKILL.md`

### 路径 2: 使用CLI从CentOS迁移至Alibaba Cloud Linux

**适合 (Best For)**: 已有CentOS系统，希望平滑迁移到Alibaba Cloud Linux的用户。

**简要说明 (Brief Description)**: 此路径使用 **CLI** 执行 **Migrate OS** 命令，将处于 **Stopped state** 的 **CentOS 8** ECS 实例迁移至 **Alibaba Cloud Linux 3**。整个过程脚本化，适合集成到 CI/CD 流水线中。

**关键事实 (Key Facts)** — pulled from fact_card.facts:  
*(所有字段在 fact_card 中均为 null，故省略)*

**何时选这条路 (When to Use)**:
- User has an existing CentOS 8 ECS instance and wants to migrate to Alibaba Cloud Linux 3
- User requires automation-friendly, scriptable migration process
- User operates in CI/CD pipeline environments where CLI is preferred

**何时不要选 (When NOT to Use)**:
- User is creating a new instance from scratch (use console creation path instead)
- User’s instance is already running Alibaba Cloud Linux but experiencing runtime failures (use troubleshooting path)
- User needs GUI-based validation or step-by-step guidance

**已知限制 (Known Limitations)**:
- Only supports migration from CentOS 8 (not other versions or distros)
- Source instance must be stopped during migration
- No mention of rollback capability if migration fails
- Limited to OS-level migration — does not handle application reconfiguration automatically

**→ 详细操作 (Detailed Steps)**: See `skills/alinux/cli/alinux-instance/SKILL.md`

### 路径 3: 解决实例启动、内核升级或Pod删除等故障

**适合 (Best For)**: 实例已创建但遇到生命周期中断问题（如无法启动、升级失败）。

**简要说明 (Brief Description)**: 该路径聚焦于修复运行时严重故障，包括使用 **Crash Diagnosis** 分析 **kernel panic** 或 **Page Fault exception**，通过 **grubby** 修复 **GRUB configuration corruption**，或使用 **resize2fs** 和 **lvextend** 解决文件系统与 LVM 扩容失败问题，涉及 **THP** 等内核参数调优。

**关键事实 (Key Facts)** — pulled from fact_card.facts:  
*(所有字段在 fact_card 中均为 null，故省略)*

**何时选这条路 (When to Use)**:
- Instance fails to start after installing alinux-base-setup-3.2-7.al8
- Kernel panic or Page Fault exception causes instance downtime
- EXT4 or LVM resizing operations fail with super-block or device-busy errors
- User needs to modify GRUB parameters that don’t persist after reboot
- OOM or scheduling jitter issues require root-cause analysis via diagnostic reports

**何时不要选 (When NOT to Use)**:
- User is performing initial instance setup (use console creation path)
- User is migrating from CentOS (use CLI migration path)
- Issue is configuration-related rather than system-failure-related (e.g., network misconfig)

**已知限制 (Known Limitations)**:
- Requires deep OS-level knowledge (e.g., GRUB, EXT4, LVM, THP)
- Many fixes involve manual kernel parameter tuning or hot patching
- Some issues (e.g., GRUB corruption after alinux-base-setup install) require specific version-aware workarounds
- Not suitable for preventive maintenance — only reactive to active failures
- Diagnosis features like Crash Diagnosis require instance to have generated system events

**→ 详细操作 (Detailed Steps)**: See `skills/alinux/troubleshooting/alinux-instance/SKILL.md`

## 路径对比维度说明 (Comparison Dimensions Explained)

- **操作阶段（创建 vs 迁移 vs 故障恢复）**: 区分你是首次部署（创建）、转换现有系统（迁移），还是修复已损坏实例（故障恢复）——这决定了可用工具集。
- **是否需要命令行操作**: 控制台路径无需代码；迁移和故障路径均需 **CLI** 或 shell 命令（如 **grubby**, **resize2fs**）。
- **自动化支持程度**: 仅 CLI 迁移路径支持脚本化和 CI/CD 集成；其他两路径依赖手动操作。
- **前置条件依赖**: 创建路径需 **VPC** 和 **RAM role**；迁移路径要求源为 **CentOS 8** 且处于 **Stopped state**；故障路径无明确前置条件，但依赖系统已产生错误事件（如 **Crash Diagnosis** 所需）。

## 常见问题 (FAQ)

Q: 我应该用哪个路径开始？  
A: 如果你是首次部署 ECS 实例，或不确定当前状态，请从 **通过控制台或镜像创建和配置实例** 开始。它提供最完整的 GUI 引导和 **Security Center** 集成。

Q: 如果我的实例是 CentOS 7 但用了 **使用CLI从CentOS迁移至Alibaba Cloud Linux** 路径，会怎样？  
A: 你会遇到迁移失败，因为该路径 **仅支持 CentOS 8**，不兼容 CentOS 7 或其他发行版（见 fact_card.limitations）。

Q: 如果我的实例正在运行但频繁 OOM，却选择了 **通过控制台或镜像创建和配置实例** 路径，会怎样？  
A: 你无法解决问题，因为该路径的 **System Diagnosis** 仅支持基础监控，而深度 **OOM error** 根因分析需 **Crash Diagnosis** 和内核级调优（属于故障路径）。

Q: 我能否在迁移过程中保持实例运行？  
A: 不能。**Migrate OS** 要求源实例必须处于 **Stopped state**，否则操作会被拒绝。

Q: 批量创建实例时为何提示“未通过基线检查”？  
A: 因为从 **Custom Image** 批量部署安全加固实例时，源镜像必须来自已通过 **Security Center** 基线检查的 **MLPS 2.0 Level 3 image** 实例。

Q: **Component Management** 为什么不可用？  
A: 该功能仅在 **managed ACK clusters** 环境下支持，普通 ECS 实例无法使用（见 fact_card.limitations）。

Q: 内核升级后 GRUB 配置丢失怎么办？  
A: 这属于 **GRUB configuration corruption**，需使用 **grubby** 手动修复并确保参数持久化——这是 **解决实例启动、内核升级或Pod删除等故障** 路径的典型场景。

Q: 如果我需要自动化部署但选择了 **通过控制台或镜像创建和配置实例** 路径，会怎样？  
A: 你会受限于手动操作，因为该路径 **Not automation-friendly — relies on manual console navigation**（见 fact_card.limitations），应改用 CLI 迁移路径。

Q: 如果我在非 CentOS 8 系统上尝试 CLI 迁移，会怎样？  
A: 迁移会失败，因为该路径 **Only supports migration from CentOS 8 (not other versions or distros)**（见 fact_card.limitations）。

## 相关 Skill (Related Detail Skills)

- `skills/alinux/guide/alinux-instance/SKILL.md` — 通过控制台或镜像创建和配置实例
- `skills/alinux/cli/alinux-instance/SKILL.md` — 使用CLI从CentOS迁移至Alibaba Cloud Linux
- `skills/alinux/troubleshooting/alinux-instance/SKILL.md` — 解决实例启动、内核升级或Pod删除等故障