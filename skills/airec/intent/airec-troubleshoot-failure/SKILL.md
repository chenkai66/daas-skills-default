---
name: airec-troubleshoot-failure
description: |
  This skill helps users choose the right path to Troubleshoot AIRec deployment failures. It covers 2 alternative approaches: [系统级部署故障排查, 实例级部署与安装问题诊断], comparing trade-offs in [问题层级（系统 vs 实例）, 日志来源, 所需诊断工具, 典型错误类型]. Use this skill BEFORE diving into implementation details — it routes you to the appropriate detail skill based on your situation.
  Trigger: 部署失败, deploy failed, 部署卡住, deployment stuck, 滚动更新失败, rolling update failed, 服务没起来, service not starting, 部署日志报错, deployment log error, how to debug deployment, 怎么排查部署问题, API deployment error, bootstrap failure, ReconcileDeployment timeout, asi_service.log missing, desired state not reached, clone status abnormal, machine info report incomplete, Deployment Summary error, addNonStandardMachineType issue, server role group misconfig, installation tags mismatch, configuration drift detected, provisioning timeout, timeoutInSeconds exceeded, rolling task failed, 部署超时, Error during cloud product deployment, Pending API status, 机器状态异常, publish model, serve model, 上线模型, how to fix deployment, 怎么解决部署问题, 如何让服务跑起来, bootstrap, ReconcileDeployment, asi_service.log, timeoutInSeconds, deploye, deply, 上现, 训陈, get it running, make it work, 搞定部署, 弄好AIRec, deploy 我的模型, 用 AIRec 部署, PAI or AIRec, redeploy without losing, losing config, dashboard for deploy, deploy logs dashboard, 权限配置影响部署, 影响部署吗, can I redeploy, is there a dashboard, 部署配置丢失, 保留配置重新部署, 线上服务起不来, 查哪里, 在线推理部署, 部署不成功, 部署流程, 走到一半不动, 服务起不来查, 推理部署不成功
---

# AIRec 排查AIRec部署失败问题 (Troubleshoot AIRec deployment failures)

> 这是一个**路径选择 skill**：帮你在多种实现方式之间做选择。具体操作请跳转到下方推荐的 detail skill。
> This is a **routing skill**: it helps you pick the right approach. Once you've picked a path, jump to the recommended detail skill for step-by-step instructions.

## 我想做什么 (What You Want to Do)

你正在尝试部署 AIRec 服务，但过程失败、卡住或未达到预期状态，需要根据错误现象定位是系统级（API/引导层）还是实例级（机器/安装层）的问题，并选择对应的排查路径。

**典型用户问题 (Typical User Questions)**:
- AIRec部署失败了怎么办？
- 部署卡住了怎么排查？
- Why did my AIRec deployment fail?
- How to debug deployment errors?
- 部署日志报错怎么分析？
- 服务没起来怎么查？
- 滚动更新失败如何处理？

## 决策树 (Decision Tree)

按你的情况选择最合适的路径：

- **如果** 错误信息包含 "Error during cloud product deployment"、API 状态为 "Pending" 或 "Inactive"、或部署挂起超过 10 分钟 → 使用 系统级部署故障排查 (跳转到 `skills/airec/troubleshooting/airec-system/SKILL.md`)
- **如果** 机器 Final Status 非 Normal、安装卡在 IDC_CHECK 阶段、或滚动任务失败需查看详情 → 使用 实例级部署与安装问题诊断 (跳转到 `skills/airec/troubleshooting/airec-instance/SKILL.md`)
- **否则 (default)** → 从 **系统级部署故障排查** 开始，因为多数高层部署失败（如 bootstrap、API deployment、ReconcileDeployment 超时）表现为整体服务不可用，而实例问题通常有明确机器状态异常提示。

## 路径对比 (Path Comparison)

| 路径 (Path) | 适合场景 (Best For) | 复杂度 (Complexity) | 需要写代码 (Code Required) | 自动化友好 (Automation) | 关键事实 (Key Fact) | 详细 Skill |
|------------|---------------------|---------------------|---------------------------|------------------------|---------------------|-----------|
| 系统级部署故障排查 | 遇到底层系统或API层面的部署错误时使用。 | high | Yes | No | 需访问 ASI 服务日志（asi_service.log 和 asi.log） | `airec/troubleshooting/airec-system` |
| 实例级部署与安装问题诊断 | 机器未达预期状态、安装进度卡住等实例层面问题。 | medium | No | No | 依赖 Apsara Infrastructure Management Framework 控制台操作 | `airec/troubleshooting/airec-instance` |

## 路径详解 (Path Details)

### 路径 1: 系统级部署故障排查

**适合 (Best For)**: 遇到底层系统或API层面的部署错误时使用。

**简要说明 (Brief Description)**: 该路径用于诊断 AIRec 系统部署及 API 发布过程中的底层错误，包括 bootstrap 失败、API deployment 未激活、ReconcileDeployment 协调超时等问题。关键日志来自 ASI 服务的 `asi_service.log` 和 `asi.log`，并涉及 `timeoutInSeconds` 配置和 configuration drift 检测。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 计费 (Billing): 未明确
- 冷启动 (Cold start): 未明确
- 最大模型大小 (Max model size): 未明确
- 支持运行时 (Runtimes): 未明确
- 自定义 Docker (Custom Docker): 未明确
- 自动伸缩 (Auto-scaling): 未明确

**何时选这条路 (When to Use)**:
- 部署过程中出现"Error during cloud product deployment"错误
- API发布后状态为"Pending"或"Inactive"
- 部署过程长时间挂起或超时（>10分钟）

**何时不要选 (When NOT to Use)**:
- 问题表现为机器未达到预期状态、安装进度卡住等实例层面现象
- 需要通过Apsara Infrastructure Management Framework控制台检查机器克隆状态或滚动任务失败详情

**已知限制 (Known Limitations)**:
- 仅适用于系统引导、API发布、状态协调等高层部署问题，不处理实例安装卡住或机器状态异常等底层实例问题
- 需要访问ASI服务日志文件（asi_service.log 和 asi.log），若日志不可用则无法诊断

**→ 详细操作 (Detailed Steps)**: See `skills/airec/troubleshooting/airec-system/SKILL.md`

### 路径 2: 实例级部署与安装问题诊断

**适合 (Best For)**: 机器未达预期状态、安装进度卡住等实例层面问题。

**简要说明 (Brief Description)**: 该路径聚焦于实例层面的 provisioning 问题，通过 Apsara Infrastructure Management Framework 控制台检查机器是否达到 desired state、clone status 是否正常、以及滚动任务（rolling task）是否失败。关键操作包括查看 machine info report、Deployment Summary，以及处理 server role group 和 installation tags 配置，必要时使用 addNonStandardMachineType。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 计费 (Billing): 未明确
- 冷启动 (Cold start): 未明确
- 最大模型大小 (Max model size): 未明确
- 支持运行时 (Runtimes): 未明确
- 自定义 Docker (Custom Docker): 未明确
- 自动伸缩 (Auto-scaling): 未明确

**何时选这条路 (When to Use)**:
- 机器状态未达到预期（如Final Status非Normal）
- 安装进度卡在IDC_CHECK或部署阶段
- 滚动任务失败需查看详细错误信息

**何时不要选 (When NOT to Use)**:
- 错误信息明确指向API发布失败或系统引导错误（如"Error during cloud product deployment"）
- 需要检查ASI服务日志（asi_service.log）而非机器或任务状态

**已知限制 (Known Limitations)**:
- 依赖Apsara Infrastructure Management Framework控制台操作，无法通过纯命令行或API解决
- 仅适用于实例安装、机器克隆、滚动任务等底层基础设施问题，不处理API激活或系统引导等高层部署错误

**→ 详细操作 (Detailed Steps)**: See `skills/airec/troubleshooting/airec-instance/SKILL.md`

## 路径对比维度说明 (Comparison Dimensions Explained)

- **问题层级（系统 vs 实例）**: 系统级关注 API deployment、bootstrap 和 ReconcileDeployment 等全局协调问题；实例级关注单台机器的 provisioning、clone status 和 rolling task 执行状态。
- **日志来源**: 系统级依赖 ASI 服务日志（如 `asi_service.log`）；实例级依赖控制台中的 machine info report 和 Deployment Summary。
- **所需诊断工具**: 系统级需 CLI 或日志访问权限；实例级必须使用 Apsara Infrastructure Management Framework 控制台。
- **典型错误类型**: 系统级常见 configuration drift、timeoutInSeconds 超时；实例级常见 desired state 未达成、installation tags 不匹配或 server role group 配置错误。

## 常见问题 (FAQ)

Q: 我应该用哪个路径开始？
A: 如果你不确定错误来源，先检查是否有明确的机器状态异常（如 Final Status ≠ Normal）。如果没有，优先从系统级部署故障排查开始，因为 API deployment 或 bootstrap 失败更常见于初始部署阶段。

Q: 如果我的问题是机器安装卡住，但我用了系统级排查路径，会怎样？
A: 你会无法获取机器克隆状态或滚动任务失败详情，因为系统级路径不访问 Apsara Infrastructure Management Framework 控制台，也无法查看 machine info report 或 Deployment Summary，导致无法定位实例层根本原因。

Q: 如果错误是 "Error during cloud product deployment"，但我用了实例级诊断，会怎样？
A: 你将浪费时间检查 clone status 和 rolling task，而真正的问题出在 ReconcileDeployment 协调失败或 asi_service.log 中的 bootstrap 错误，实例控制台不会显示这些系统级日志。

Q: configuration drift 会影响哪个路径？
A: configuration drift 是系统级部署故障排查的关键指标，通常导致 ReconcileDeployment 无法将系统带入 desired state，属于高层协调问题，应使用系统级路径。

Q: addNonStandardMachineType 属于哪个问题范畴？
A: addNonStandardMachineType 是实例级部署中用于注册非标机型的操作，若配置错误会导致机器 provisioning 失败或 installation tags 不匹配，属于实例级路径的诊断范围。

Q: timeoutInSeconds 设置过短会导致什么现象？
A: 会导致 ReconcileDeployment 在 bootstrap 或 API deployment 阶段超时，表现为部署长时间挂起后失败，属于系统级部署故障排查的典型场景。

## 相关 Skill (Related Detail Skills)

- `skills/airec/troubleshooting/airec-system/SKILL.md` — 系统级部署故障排查
- `skills/airec/troubleshooting/airec-instance/SKILL.md` — 实例级部署与安装问题诊断