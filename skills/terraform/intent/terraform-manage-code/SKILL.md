---
name: terraform-manage-code
description: |
  This skill helps users choose the right path to Manage infrastructure as code with modules. It covers 2 alternative approaches: [通过模块化指南管理基础设施, 通过 CLI 命令直接管理基础设施], comparing trade-offs in [抽象层级, 复用能力, 操作方式（声明式 vs 命令式）, 工程化程度]. Use this skill BEFORE diving into implementation details — it routes you to the appropriate detail skill based on your situation.
  Trigger: 怎么用 Terraform 模块, 如何复用 Terraform 配置, Terraform 模块怎么写, manage infra as code, IaC with modules, reuse Terraform config, Terraform module best practices, 查看已部署资源, Terraform 依赖管理, how to use Terraform modules, Terraform child module, Terraform Registry usage, variables and outputs in module, for_each in Terraform, count in module, depends_on Terraform, terraform init, terraform plan, terraform apply, terraform destroy, Terraform CLI workflow, HCL configuration files, execution plan, resource destruction, CLI based Terraform, deploy infra with Terraform, Terraform state file, 模块化管理基础设施, Terraform 多环境部署, apply infra as code, organize Terraform with modules, 怎么复用 Terraform 模块, 如何用 module 管理资源, Terraform source argument, module block usage, terrafomr apply, Terraform registery, moduel variables, get infra running with Terraform, 搞定 Terraform 模块, 弄好 IaC, deploy my infra with modules, 用 Terraform Registry 部署, Terraform 怎么复用配置, can I modularize Terraform?, 怎么写 module block, outputs in Terraform module, abstract TF configs, abstract Terraform configs, Can I abstract, abstract common configs, TF config abstraction, Terraform config reuse, reuse common TF, modularize TF configs, common Terraform configs, abstract infrastructure config
---

# Terraform 以模块化方式管理基础设施 (Manage infrastructure as code with modules)

> 这是一个**路径选择 skill**：帮你在多种实现方式之间做选择。具体操作请跳转到下方推荐的 detail skill。
> This is a **routing skill**: it helps you pick the right approach. Once you've picked a path, jump to the recommended detail skill for step-by-step instructions.

## 我想做什么 (What You Want to Do)

你希望使用 Terraform 以代码形式定义和管理云基础设施，并在多个项目或环境中高效复用配置，同时清晰处理资源依赖和查看部署结果。

**典型用户问题 (Typical User Questions)**:
- 如何用 Terraform 模块管理基础设施？
- Can I reuse Terraform configurations across projects?

## 决策树 (Decision Tree)

按你的情况选择最合适的路径：

- **如果** 你需要在 dev/staging/prod 等多个环境中复用同一套基础设施配置，或团队要求代码符合安全合规标准 → 使用 通过模块化指南管理基础设施 (跳转到 `skills/terraform/guide/terraform-infrastructure/SKILL.md`)
- **如果** 你熟悉 `terraform plan` / `apply` / `destroy` 等 CLI 命令，并希望将操作集成到 CI/CD 管道中 → 使用 通过 CLI 命令直接管理基础设施 (跳转到 `skills/terraform/cli/terraform-infrastructure/SKILL.md`)
- **如果** 你的项目仅需一次性创建简单资源（如单个 ECS 实例），且无复用需求 → 使用 通过 CLI 命令直接管理基础设施 (跳转到 `skills/terraform/cli/terraform-infrastructure/SKILL.md`)
- **否则 (default)** → **通过模块化指南管理基础设施**，因为它提供更好的可维护性、依赖显式管理和长期工程化收益

## 路径对比 (Path Comparison)

| 路径 (Path) | 适合场景 (Best For) | 复杂度 (Complexity) | 需要写代码 (Code Required) | 自动化友好 (Automation) | 关键事实 (Key Fact) | 详细 Skill |
|------------|---------------------|---------------------|---------------------------|------------------------|---------------------|-----------|
| 通过模块化指南管理基础设施 | 适合希望实现可复用、模块化基础设施代码的用户，涵盖依赖管理与输出查看。 | medium | Yes | Yes | 必须显式定义 `source argument` 才能调用模块 | `terraform/guide/terraform-infrastructure` |
| 通过 CLI 命令直接管理基础设施 | 适合熟悉 Terraform CLI（plan/apply/destroy）并希望直接执行命令的用户。 | low | Yes | Yes | 支持实例类型包括 `ecs.gn7i-c8g1.2xlarge` 和 `ecs.g6.xlarge` | `terraform/cli/terraform-infrastructure` |

## 路径详解 (Path Details)

### 路径 1: 通过模块化指南管理基础设施

**适合 (Best For)**: 适合希望实现可复用、模块化基础设施代码的用户，涵盖依赖管理与输出查看。

**简要说明 (Brief Description)**: 此方式基于 Terraform 的 `module block`，通过 `source argument` 引用本地路径、Git 仓库或 Terraform Registry 中的子模块（child module）。它利用 `variables` 输入参数、`outputs` 返回结果，并支持 `count`、`for_each` 循环以及 `depends_on` 显式声明依赖，配合 `providers meta-argument` 实现多云管理。

**关键事实 (Key Facts)** — pulled from fact_card.facts:  
*(所有字段在 fact_card 中均为 null，故省略)*

**何时选这条路 (When to Use)**:
- 需要在多个环境（如 dev/staging/prod）中复用同一套基础设施配置
- 团队要求基础设施代码符合安全合规标准并支持版本化管理
- 希望将复杂基础设施拆分为可组合、可测试的子模块

**何时不要选 (When NOT to Use)**:
- 仅需一次性创建简单资源而无需复用或标准化
- 用户不熟悉 HCL 语法或模块 `variables`/`outputs` 机制
- 项目无多环境或多团队协作需求

**已知限制 (Known Limitations)**:
- 必须显式定义模块的 `source argument`（本地路径、Terraform Registry、Git 仓库等）才能调用模块
- 模块间依赖需通过 `depends_on` 或变量传递显式声明，无法自动推断跨模块资源依赖

**→ 详细操作 (Detailed Steps)**: See `skills/terraform/guide/terraform-infrastructure/SKILL.md`

### 路径 2: 通过 CLI 命令直接管理基础设施

**适合 (Best For)**: 适合熟悉 Terraform CLI（plan/apply/destroy）并希望直接执行命令的用户。

**简要说明 (Brief Description)**: 此方式直接使用 Terraform CLI 执行生命周期命令：`terraform init` 初始化 provider 和模块依赖，`terraform plan` 生成执行计划（execution plan），`terraform apply` 创建资源，`terraform destroy` 执行资源销毁（resource destruction）。所有操作基于 HCL 编写的 `configuration files`，并依赖本地或远程 `state file` 跟踪资源状态。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 支持实例类型 (Supported instance types): ecs.gn7i-c8g1.2xlarge, ecs.g6.xlarge
- 先决条件 (Prerequisites): VPC already created, RAM role configured, Terraform installed, Git setup

**何时选这条路 (When to Use)**:
- 用户熟悉 Terraform CLI 工作流并希望完全控制执行流程
- 需要将基础设施操作集成到 CI/CD 管道中实现自动化
- 调试或快速验证单个资源配置（如 ECS 实例、VPC）

**何时不要选 (When NOT to Use)**:
- 用户偏好图形界面而非命令行操作
- 缺乏对 Terraform `state file` 管理和远程后端（如 OSS）的理解
- 项目复杂度高但未采用模块化结构导致配置难以维护

**已知限制 (Known Limitations)**:
- 必须预先安装 Terraform CLI 并配置好认证（如 AccessKey 或 RAM 角色）
- 执行前需手动运行 `terraform init` 初始化 provider 和模块依赖

**→ 详细操作 (Detailed Steps)**: See `skills/terraform/cli/terraform-infrastructure/SKILL.md`

## 路径对比维度说明 (Comparison Dimensions Explained)

- **抽象层级**：模块化路径通过 `module block` 提供更高抽象，隐藏内部实现；CLI 路径直接操作底层 `configuration files`，抽象较低。
- **复用能力**：模块化路径天然支持通过 `Terraform Registry` 或 Git 仓库复用 `child module`；CLI 路径需手动复制配置文件，复用性差。
- **操作方式（声明式 vs 命令式）**：两者均基于声明式 HCL，但 CLI 路径更强调命令式执行流程（`init` → `plan` → `apply`），而模块化路径聚焦声明结构。
- **工程化程度**：模块化路径支持变量输入、输出封装、版本控制和依赖隔离，工程化程度高；CLI 路径适合简单场景，复杂项目易失控。

## 常见问题 (FAQ)

Q: 我应该用哪个路径开始？  
A: 如果你是团队开发、有多环境需求或希望代码长期可维护，请从**模块化指南**开始；如果只是临时调试或单次部署简单资源，可用**CLI 命令**。

Q: 如果我的项目需要在生产环境复用配置，但选了 CLI 路径，会怎样？  
A: 你会被迫手动复制粘贴 `configuration files`，难以保证一致性，且无法利用 `variables`/`outputs` 实现参数化，导致后续维护成本剧增。

Q: 如果我不熟悉 HCL 模块机制，但强行使用模块化路径，会遇到什么问题？  
A: 你可能无法正确设置 `source argument` 或理解 `child module` 的输入输出接口，导致 `terraform plan` 报错，甚至因错误依赖（缺少 `depends_on`）造成资源创建顺序混乱。

Q: 使用 CLI 路径时，是否必须运行 `terraform init`？  
A: 是的，根据限制说明，每次新目录或更新 provider 后都必须先运行 `terraform init`，否则 `terraform plan` 会失败。

Q: 模块化路径能否使用 `for_each` 和 `count`？  
A: 可以，这两个元参数是模块化设计的关键特性，可用于动态创建多个资源实例，属于 `key_apis_or_components` 明确支持的功能。

Q: 如果我用 CLI 路径部署了资源，还能后续迁移到模块化结构吗？  
A: 可以，但需小心处理 `state file` 导入（`terraform import`），否则 Terraform 会认为资源不存在而尝试重新创建，可能导致冲突或重复计费。

Q: 如果你希望在多个环境复用配置，但选了 CLI 路径，会怎样？  
A: 你会失去模块化带来的参数化能力，无法通过 `variables` 统一管理环境差异，导致配置碎片化和部署错误风险上升。

Q: 如果你不熟悉 HCL 语法，但选了模块化路径，会怎样？  
A: 你可能无法正确编写 `module block` 或理解 `outputs` 的使用方式，导致模块调用失败或资源状态混乱。

## 相关 Skill (Related Detail Skills)

- `skills/terraform/guide/terraform-infrastructure/SKILL.md` — 通过模块化指南管理基础设施
- `skills/terraform/cli/terraform-infrastructure/SKILL.md` — 通过 CLI 命令直接管理基础设施