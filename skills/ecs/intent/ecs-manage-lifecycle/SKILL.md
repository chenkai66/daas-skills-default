---
name: ecs-manage-lifecycle
description: |
  This skill helps users choose the right path to Manage ECS instance lifecycle (start/stop/delete/etc.). It covers 2 alternative approaches: [通过控制台管理实例生命周期, 通过云助手远程执行生命周期命令], comparing trade-offs in [操作便捷性, 自动化能力, 是否需实例内执行, 适用规模]. Use this skill BEFORE diving into implementation details — it routes you to the appropriate detail skill based on your situation.
  Trigger: how to start ECS, stop instance, restart ECS, delete ECS, restore instance, batch manage ECS, auto release time, ECS lifecycle, Console Instances Start Stop, Cloud Assistant shutdown script, 云助手批量关机, CreateCommand InvokeCommand, RunShellScript RunBatScript, Bearer Token auth, deploy ECS instance, manage ECS state, ECS运维, ECS operations, ECS怎么删, can I restore deleted ECS, ECS释放后恢复, ECS auto delete, 控制台操作ECS, 怎么启动ECS, 停止实例, 重启ECS, 删除ECS, 恢复实例, 批量管理ECS, 设置自动释放, ECS生命周期, terminate ECS, power on ECS, schedule shutdown, reboot instance, how do I stop my ECS, 如何批量启停ECS, Instances页面启停, InvokeCommand API, RunPowerShellScript, ecs start fail, delet ecs, stopp instance, 搞掂ECS状态, 让ECS跑起来, ECS弄好了吗, start my 云服务器, 用Console启停ECS, 云助手关机脚本, ECS auto release设置, 释放ECS还能找回吗, how to undelete ECS, ECS生命周期管理, 批量启停怎么弄, ecs restart not working, 控制台哪里关机, can I recover deleted ECS, ECS误删恢复, set auto-release time, power off ECS, schedule ECS stop, ECS定时关机, start ECS via CLI, 一键关多个实例, 批量关闭实例, 关多个ECS, 同时关多个实例, 一键停止多个实例, 多实例一键关机, 批量关ECS实例
---

# ECS 管理ECS实例的生命周期 (Manage ECS instance lifecycle (start/stop/delete/etc.))

> 这是一个**路径选择 skill**：帮你在多种实现方式之间做选择。具体操作请跳转到下方推荐的 detail skill。  
> This is a **routing skill**: it helps you pick the right approach. Once you've picked a path, jump to the recommended detail skill for step-by-step instructions.

## 我想做什么 (What You Want to Do)

你希望对阿里云 ECS 实例执行启动（Start）、停止（Stop）、重启（Restart）、删除（Delete）或恢复（Restore）等生命周期操作，并需要根据操作规模、是否需在实例内部执行脚本、以及是否需要自动化来选择合适的方法。

**典型用户问题 (Typical User Questions)**:
- 如何启动或停止我的ECS实例？
- 怎样删除不再需要的ECS实例？
- 如何批量管理多个ECS实例的状态？
- ECS实例释放后还能恢复吗？

## 决策树 (Decision Tree)

按你的情况选择最合适的路径：

- **如果** 你希望通过图形界面直接操作单个或少量实例，且不需要在实例内部运行关机脚本 → 使用 **通过控制台管理实例生命周期** (跳转到 `skills/ecs/guide/ecs-instance/SKILL.md`)
- **如果** 你需要在实例内部执行自定义关机/重启逻辑（例如清理缓存、保存状态），或需对大量实例进行编程式批量操作 → 使用 **通过云助手远程执行生命周期命令** (跳转到 `skills/ecs/api/ecs-cloud-assistant/SKILL.md`)
- **否则 (default)** → **通过控制台管理实例生命周期**，因为这是最简单、无需代码的一次性操作方式，适合大多数新手和临时运维场景。

## 路径对比 (Path Comparison)

| 路径 (Path) | 适合场景 (Best For) | 复杂度 (Complexity) | 需要写代码 (Code Required) | 自动化友好 (Automation) | 关键事实 (Key Fact) | 详细 Skill |
|------------|---------------------|---------------------|---------------------------|------------------------|---------------------|-----------|
| 通过控制台管理实例生命周期 | 适合偏好图形界面、一次性操作或不熟悉命令行的用户。 | low | No | No | 仅支持交互式操作，不支持在实例内部执行脚本 | `ecs/guide/ecs-instance` |
| 通过云助手远程执行生命周期命令 | 适合需要在实例内部执行关机/重启脚本或批量自动化操作的场景。 | medium | Yes | Yes | 支持 RunShellScript / RunBatScript，需 Bearer Token 认证 | `ecs/api/ecs-cloud-assistant` |

## 路径详解 (Path Details)

### 路径 1: 通过控制台管理实例生命周期

**适合 (Best For)**: 适合偏好图形界面、一次性操作或不熟悉命令行的用户。

**简要说明 (Brief Description)**: ECS 控制台（Console）提供图形界面，在 **Instances** 页面可直接点击 **Start**、**Stop**、**Restart**、**Delete** 或 **Restore** 按钮管理实例生命周期。操作直观，无需编写任何代码。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 认证方式 (Auth): Console SSO

**何时选这条路 (When to Use)**:
- 用户偏好图形界面
- 执行一次性操作
- 不熟悉命令行

**何时不要选 (When NOT to Use)**:
- 需要批量自动化操作
- 需要在实例内部执行关机/重启脚本
- 需要编程方式管理实例生命周期

**已知限制 (Known Limitations)**:
- 不适合批量自动化操作
- 不支持在实例内部执行关机/重启脚本
- 仅适用于一次性或交互式操作

**→ 详细操作 (Detailed Steps)**: See `skills/ecs/guide/ecs-instance/SKILL.md`

### 路径 2: 通过云助手远程执行生命周期命令

**适合 (Best For)**: 适合需要在实例内部执行关机/重启脚本或批量自动化操作的场景。

**简要说明 (Brief Description)**: 使用 **Cloud Assistant**（云助手）API，通过 **CreateCommand** 和 **InvokeCommand** 远程执行 **RunShellScript**（Linux）、**RunBatScript** 或 **RunPowerShellScript**（Windows）来触发实例内生命周期操作。适用于需自定义关机逻辑或大规模调度的场景。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 认证方式 (Auth): Bearer Token authentication using an Alibaba Cloud access token
- 可用区域 (Regions): cn-hangzhou, cn-shanghai, cn-beijing
- 前置条件: 实例必须处于 Running 状态，且已安装 Cloud Assistant 客户端；需管理员账户（Linux 为 root，Windows 为 system）

**何时选这条路 (When to Use)**:
- 需要在实例内部执行关机/重启脚本
- 需要批量自动化操作
- 需要编程方式管理实例生命周期

**何时不要选 (When NOT to Use)**:
- 用户偏好图形界面
- 执行一次性操作
- 不熟悉命令行

**已知限制 (Known Limitations)**:
- 命令内容 Base64 编码后不能超过 18 KB
- 每天每个区域最多执行 5,000 次 Cloud Assistant 命令
- 最多可保留 100 个 Cloud Assistant 命令

**→ 详细操作 (Detailed Steps)**: See `skills/ecs/api/ecs-cloud-assistant/SKILL.md`

## 路径对比维度说明 (Comparison Dimensions Explained)

- **操作便捷性**：控制台提供点击式操作，无需代码；云助手需编写脚本并通过 API 调用，便捷性较低但更灵活。
- **自动化能力**：控制台仅支持手动操作；云助手支持通过程序批量调用，适合集成到 CI/CD 或定时任务中。
- **是否需实例内执行**：若需在关机前执行数据落盘、服务优雅退出等逻辑，必须使用云助手；控制台直接强制停止实例，无法执行内部脚本。
- **适用规模**：控制台适合管理 1~10 个实例；云助手可同时对数百实例下发命令，适合大规模运维。

## 常见问题 (FAQ)

Q: 我应该用哪个路径开始？  
A: 如果你是首次操作、只管理少量实例、或不熟悉命令行，请从 **控制台** 开始。只有当你需要在实例内运行脚本或批量操作时，才使用 **云助手**。

Q: 如果我需要在 Linux 实例关机前执行 `sync` 和日志归档，但用了控制台 Stop，会怎样？  
A: 控制台的 **Stop** 操作会直接终止实例，**不会执行任何实例内部脚本**，可能导致数据未落盘或日志丢失。此时必须使用 **云助手** 的 **RunShellScript** 来先执行清理命令再关机。

Q: 如果我要每天凌晨批量重启 200 台 ECS 实例，但用了控制台，会怎样？  
A: 控制台**不支持批量自动化操作**，你必须手动逐个点击，效率极低且易出错。应使用 **云助手** 配合定时任务（如 EventBridge）调用 **InvokeCommand** 实现自动化。

Q: 使用云助手时，命令超过 18 KB 会怎样？  
A: **CreateCommand** 要求命令 Base64 编码后 ≤ 18 KB，超限将返回错误。建议拆分脚本或将大文件上传至 OSS 后在命令中下载执行。

Q: 删除 ECS 实例后还能恢复吗？  
A: 只有在 **控制台** 中“释放”（即删除）时选择了“保留镜像”或“创建快照”，才可能通过快照重建实例；**直接删除不可逆**。云助手无法恢复已删除实例，仅能用于删除前的预处理。

Q: 云助手在哪些地域可用？  
A: 目前支持 **cn-hangzhou**、**cn-shanghai**、**cn-beijing** 等区域，其他区域可能不可用，请以阿里云官方文档为准。

Q: 如果你偏好图形界面但选了云助手，会怎样？  
A: 你会被迫使用命令行和 API 编写脚本，这与你的偏好冲突，增加学习成本和操作复杂度。

Q: 如果你需要批量自动化操作但选了控制台，会怎样？  
A: 控制台**不适合批量自动化操作**，你将无法高效完成任务，且容易因手动操作出错。

## 相关 Skill (Related Detail Skills)

- `skills/ecs/guide/ecs-instance/SKILL.md` — 通过控制台管理实例生命周期
- `skills/ecs/api/ecs-cloud-assistant/SKILL.md` — 通过云助手远程执行生命周期命令