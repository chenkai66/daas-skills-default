---
name: airec-deploy-service
description: |
  This skill helps users choose the right path to Deploy AIRec service. It covers 2 alternative approaches: [通过ASI控制台部署, 通过命令行工具包部署], comparing trade-offs in [用户交互方式, 自动化支持, 部署准备复杂度, 适用环境（私有云/专有云）]. Use this skill BEFORE diving into implementation details — it routes you to the appropriate detail skill based on your situation.
  Trigger: deploy AIRec, how to deploy AIRec, 部署AIRec服务, AIRec怎么安装, install AIRec, deploy recommendation engine, 部署推荐引擎, AIRec deployment, AIRec setup, 配置AIRec, deploy via console, deploy via CLI, ASI console deploy, command line deploy AIRec, automate AIRec deploy, script AIRec installation, AIRec private cloud deploy, AIRec专有云部署, deploy with Auto Scaling, addNonStandardMachineType, Apsara Stack ASI console, AIRec Deployments, Create Deployment, Region selection AIRec, Name AIRec instance, Instance Type AIRec, machineType config, cloudId for AIRec, product feature clusterType, serverRoleGroup AIRec, publish AIRec, serve AIRec, 上线AIRec, 如何部署AIRec, 怎么部署AIRec, 可以部署AIRec吗, AIRec部署怎么做, Apsara Stack console, http://apiServer address/addNonStandardMachineType, deply AIRec, instal AIRec, 部署AIRec, deploye AIRec, get AIRec running, make AIRec work, 搞定AIRec部署, 弄好AIRec, deploy 我的AIRec, 用 ASI 部署AIRec, AIRec or EAS, PAI 部署AIRec, AIRec 自动扩缩容, 支持自动扩缩容吗, AIRec 支持自动, 自动扩缩容 AIRec, AIRec 扩缩容, AIRec auto scaling, AIRec 弹性伸缩, AIRec 是否支持, AIRec 能自动扩缩容吗
---

# AIRec 部署AIRec服务 (Deploy AIRec service)

> 这是一个**路径选择 skill**：帮你在多种实现方式之间做选择。具体操作请跳转到下方推荐的 detail skill。
> This is a **routing skill**: it helps you pick the right approach. Once you've picked a path, jump to the recommended detail skill for step-by-step instructions.

## 我想做什么 (What You Want to Do)

你希望在阿里云专有云或私有云环境中部署 AIRec（智能推荐服务），使其能够提供在线推荐能力。你需要决定是通过图形界面快速完成标准部署，还是通过命令行和 API 实现自动化、定制化的部署流程。

**典型用户问题 (Typical User Questions)**:
- 如何部署AIRec服务？
- Can I deploy AIRec via console or API?

## 决策树 (Decision Tree)

按你的情况选择最合适的路径：

- **如果** 你希望通过 **Apsara Stack ASI console** 的图形界面填写表单（包括 **Region**, **Name**, **Instance Type** 等字段）并启用 **Auto Scaling** → 使用 通过ASI控制台部署 (跳转到 `skills/airec/guide/airec-deployment/SKILL.md`)
- **如果** 你需要调用 **addNonStandardMachineType** API（如 `http://apiServer address/addNonStandardMachineType`）并传入 **cloudId**, **product**, **feature**, **clusterType**, **serverRoleGroup**, **machineType** 等参数以支持非标准机型 → 使用 通过命令行工具包部署 (跳转到 `skills/airec/guide/airec-instance/SKILL.md`)
- **如果** 你的部署环境依赖 **OPS1 eth0 IP address** 和 **port 8848** 的网络连通性 → 使用 通过命令行工具包部署 (跳转到 `skills/airec/guide/airec-instance/SKILL.md`)
- **否则 (default)** → **通过ASI控制台部署**，这是最简单、适合大多数首次部署用户的路径，前提是具备控制台访问权限和标准资源配置需求。

## 路径对比 (Path Comparison)

| 路径 (Path) | 适合场景 (Best For) | 复杂度 (Complexity) | 需要写代码 (Code Required) | 自动化友好 (Automation) | 关键事实 (Key Fact) | 详细 Skill |
|------------|---------------------|---------------------|---------------------------|------------------------|---------------------|-----------|
| 通过ASI控制台部署 | 希望使用图形界面快速完成标准部署的用户。 | low | No | No | 支持 Auto Scaling；实例类型限于 Standard (1 vCPU, 2 GB RAM)、High Performance (4 vCPU, 8 GB RAM)、Enterprise (8 vCPU, 16 GB RAM) | `airec/guide/airec-deployment` |
| 通过命令行工具包部署 | 需要脚本化或自动化部署流程的运维团队。 | medium | Yes | Yes | 支持通过 addNonStandardMachineType 添加自定义 machineType；依赖 OPS1 eth0 IP address 和 port 8848 | `airec/guide/airec-instance` |

## 路径详解 (Path Details)

### 路径 1: 通过ASI控制台部署

**适合 (Best For)**: 希望使用图形界面快速完成标准部署的用户。

**简要说明 (Brief Description)**: 通过 **Apsara Stack ASI console** 的 Web 界面，在 **AIRec** 服务的 **Deployments** 页面点击 **Create Deployment**，填写 **Region**、**Name**、**Instance Type** 等表单字段即可完成部署。该路径内置对 **Auto Scaling** 的支持，适合标准配置场景。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 自动伸缩 (Auto-scaling): Yes

**何时选这条路 (When to Use)**:
- 用户希望使用图形界面快速完成标准部署
- 缺乏命令行或脚本编写经验的用户
- 部署环境已准备好且符合控制台要求的预设配置

**何时不要选 (When NOT to Use)**:
- 需要脚本化或自动化部署流程的运维团队
- 需要自定义超出控制台提供的三种实例类型的资源配置
- 无法访问Apsara Stack ASI控制台或缺少相应权限

**已知限制 (Known Limitations)**:
- 仅支持通过Web控制台操作，无法脚本化或自动化部署流程
- 实例类型选择受限于控制台提供的三种预设选项（Standard、High Performance、Enterprise）
- 必须预先完成业务规划（Business planning）和部署计划数据准备
- 依赖移动硬盘和USB闪存盘等物理介质进行安装包和工具包准备

**→ 详细操作 (Detailed Steps)**: See `skills/airec/guide/airec-deployment/SKILL.md`

### 路径 2: 通过命令行工具包部署

**适合 (Best For)**: 需要脚本化或自动化部署流程的运维团队。

**简要说明 (Brief Description)**: 通过命令行工具调用 API（如 **addNonStandardMachineType** 接口 `http://apiServer address/addNonStandardMachineType`）部署 **AIRec** 服务，需提供 **cloudId**、**product**、**feature**、**clusterType**、**serverRoleGroup**、**machineType** 等参数。适用于需要自定义硬件配置或集成到 CI/CD 流程的场景。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- （无明确计费、冷启动、模型大小等数据）

**何时选这条路 (When to Use)**:
- 需要脚本化或自动化部署流程的运维团队
- 需要添加非标准机器模型或自定义硬件配置
- 已有成熟的CI/CD流程需要集成AIRec部署

**何时不要选 (When NOT to Use)**:
- 用户希望使用图形界面快速完成标准部署
- 缺乏命令行或API调用经验的用户
- 部署环境不满足OPS1系统和特定端口要求

**已知限制 (Known Limitations)**:
- 需要熟悉命令行工具和API调用方式
- 必须手动处理非标准机型添加等复杂配置
- 依赖OPS1系统和特定网络端口（如8848）的可用性
- 缺少图形界面引导，错误排查需查看日志和状态报告

**→ 详细操作 (Detailed Steps)**: See `skills/airec/guide/airec-instance/SKILL.md`

## 路径对比维度说明 (Comparison Dimensions Explained)

- **用户交互方式**：指部署过程中是否依赖图形界面（如 Apsara Stack ASI console）或命令行/API（如 addNonStandardMachineType 调用）。图形界面适合新手，命令行适合高级用户。
- **自动化支持**：是否支持脚本化、批量或程序化部署。命令行路径可集成到 CI/CD，而控制台路径无法自动化。
- **部署准备复杂度**：控制台路径需准备物理介质（如 USB）和预设数据；命令行路径需确保 OPS1 eth0 IP address 和 port 8848 可用，技术门槛更高。
- **适用环境（私有云/专有云）**：两者均适用于阿里云专有云/私有云，但命令行路径对底层系统（如 OPS1）有明确依赖，控制台路径则依赖 ASI 控制台权限。

## 常见问题 (FAQ)

Q: 我应该用哪个路径开始？
A: 如果你是首次部署、无自动化需求、且能访问 Apsara Stack ASI console，优先选择 **通过ASI控制台部署**。否则，若需脚本化或自定义配置，选命令行路径。

Q: 如果我需要部署非标准机型（如 6 vCPU）但用了 **通过ASI控制台部署**，会怎样？
A: 你会受限于控制台仅提供的三种实例类型（Standard、High Performance、Enterprise），无法选择 6 vCPU 等自定义配置，导致资源不匹配业务需求。

Q: 如果我的环境无法访问 **OPS1 eth0 IP address** 或 **port 8848** 被防火墙阻断，但选了 **通过命令行工具包部署**，会怎样？
A: 部署将失败，因为该路径明确依赖 OPS1 系统和 port 8848 的网络连通性，且错误排查需手动分析日志，缺乏图形引导。

Q: 控制台部署是否支持自动扩缩容？
A: 是的，**通过ASI控制台部署** 明确支持 **Auto Scaling** 功能，可在创建部署时配置。

Q: 命令行部署能否使用 Standard (1 vCPU, 2 GB RAM) 实例？
A: 可以，但需通过 **machineType** 参数显式指定，且可能需先通过 **addNonStandardMachineType** 注册该类型（即使它是标准类型），流程比控制台更复杂。

Q: 我能否在没有 USB 闪存盘的情况下使用控制台部署？
A: 根据限制说明，控制台部署“依赖移动硬盘和USB闪存盘等物理介质进行安装包和工具包准备”，若无法提供，可能无法完成前期准备。

## 相关 Skill (Related Detail Skills)

- `skills/airec/guide/airec-deployment/SKILL.md` — 通过ASI控制台部署
- `skills/airec/guide/airec-instance/SKILL.md` — 通过命令行工具包部署