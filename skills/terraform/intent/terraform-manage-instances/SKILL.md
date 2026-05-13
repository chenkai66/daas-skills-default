---
name: terraform-manage-instances
description: |
  This skill helps users choose the right path to Manage database instances (create, configure, backup). It covers 2 alternative approaches: [通过指南式配置管理数据库, 通过 API 风格资源定义管理数据库], comparing trade-offs in [抽象层级, 配置粒度, 文档引导性, 适用场景覆盖]. Use this skill BEFORE diving into implementation details — it routes you to the appropriate detail skill based on your situation.
  Trigger: 怎么用 Terraform 创建 RDS, 如何管理 PostgreSQL 数据库, Terraform 创建只读实例, 配置 RDS 备份策略, 克隆 RDS 实例, 设置数据库账户权限, Terraform 支持 MongoDB 吗, 管理 pg_hba.conf, deploy RDS with Terraform, create read-only RDS instance, configure database backup Terraform, Terraform database account privilege, manage MongoDB via Terraform, edit pg_hba.conf Terraform, main.tf, terraform init, terraform plan, terraform apply, terraform show, ApsaraDB RDS console, Console > RDS > Instances > Create Instance, region, alicloud_db_instance, alicloud_db_database, alicloud_db_account, alicloud_db_backup_policy, alicloud_db_readonly_instance, alicloud_mongodb_sharding_instance, engine, instance_type, provision RDS instance, setup database with Terraform, 怎么用 Terraform 配置备份, 如何克隆数据库实例, Terraform 能创建 RDS 吗, alicloud_db_parameter_group, terraform validate, terrafom apply, RDS bakcup config, 搞掂数据库部署, 用 Terraform 搞定 RDS, deploy my RDS, 怎么弄好数据库权限, set up read replica Terraform, Terraform 部署数据库实例, configure db backup policy, alicloud rds instance create, terraform destroy db, init terraform for RDS
---

# Terraform 管理数据库实例（创建、配置、备份） (Manage database instances (create, configure, backup))

> 这是一个**路径选择 skill**：帮你在多种实现方式之间做选择。具体操作请跳转到下方推荐的 detail skill。  
> This is a **routing skill**: it helps you pick the right approach. Once you've picked a path, jump to the recommended detail skill for step-by-step instructions.

## 我想做什么 (What You Want to Do)

你希望使用 Terraform 在阿里云上创建、配置或管理 ApsaraDB RDS 或 MongoDB 数据库实例，包括设置只读副本、备份策略、数据库账户、权限或修改 `pg_hba.conf` 等操作。

**典型用户问题 (Typical User Questions)**:
- 如何用 Terraform 创建 RDS 实例？
- Terraform 怎么管理 PostgreSQL 数据库？
- Can I create a read-only RDS instance with Terraform?
- How to configure RDS backups using Terraform?

## 决策树 (Decision Tree)

按你的情况选择最合适的路径：

- **如果** 你需要操作数据库内部对象（如账户、权限、`pg_hba.conf`） → 使用 **通过 API 风格资源定义管理数据库** (跳转到 `skills/terraform/api/terraform-database/SKILL.md`)
- **如果** 你希望参考完整场景（如只读实例、备份管理）的端到端示例，并依赖 **ApsaraDB RDS console** 和 **main.tf** 文件逐步操作 → 使用 **通过指南式配置管理数据库** (跳转到 `skills/terraform/guide/terraform-database/SKILL.md`)
- **否则 (default)** → **通过 API 风格资源定义管理数据库**，因为它更适合基础设施即代码（IaC）自动化和精细参数控制。

## 路径对比 (Path Comparison)

| 路径 (Path) | 适合场景 (Best For) | 复杂度 (Complexity) | 需要写代码 (Code Required) | 自动化友好 (Automation) | 关键事实 (Key Fact) | 详细 Skill |
|------------|---------------------|---------------------|---------------------------|------------------------|---------------------|-----------|
| 通过指南式配置管理数据库 | 适合需要详细步骤指导和场景化示例的用户，如部署 WordPress 关联数据库或管理备份策略。 | medium | Yes | Yes | 操作依赖 **Console > RDS > Instances > Create Instance** 和 **main.tf** 文件创建流程 | `terraform/guide/terraform-database` |
| 通过 API 风格资源定义管理数据库 | 适合熟悉 HCL 资源语法、希望直接声明数据库实例、账户、权限等资源的用户。 | medium | Yes | Yes | 使用 **alicloud_db_instance**、**alicloud_db_account** 等资源类型直接声明配置 | `terraform/api/terraform-database` |

## 路径详解 (Path Details)

### 路径 1: 通过指南式配置管理数据库

**适合 (Best For)**: 适合需要详细步骤指导和场景化示例的用户，如部署 WordPress 关联数据库或管理备份策略。

**简要说明 (Brief Description)**: 该路径提供基于 **ApsaraDB RDS console** 的分步操作指南，结合 **main.tf** 文件编写和 **terraform init / plan / apply / show** 命令执行，引导用户完成 RDS PostgreSQL、MongoDB 实例、只读副本及 `pg_hba.conf` 配置。操作涉及明确的 UI 导航路径和表单字段（如 **region**、**zone_id**、**instance_type**、**engine**）。

**关键事实 (Key Facts)** — pulled from fact_card.facts:  
*(所有字段在 fact_card 中均为 null，故省略)*

**何时选这条路 (When to Use)**:
- 用户需要详细的、场景化的分步操作指导（如部署 WordPress 关联数据库或管理备份策略）
- 用户偏好通过 Web 控制台结合 Terraform CLI 进行交互式操作
- 用户需要明确的 UI 元素引用和表单字段说明以进行浏览器自动化或手动执行

**何时不要选 (When NOT to Use)**:
- 用户熟悉 HCL 资源语法并希望直接声明数据库实例、账户、权限等资源
- 用户需要完全自动化的、无 UI 交互的基础设施即代码（IaC）流程
- 用户操作的数据库类型或配置选项未在指南的明确支持列表中（如非 PostgreSQL 或 MongoDB 的数据库引擎）

**已知限制 (Known Limitations)**:
- 仅支持通过控制台入口进行操作，不直接提供纯代码资源定义方式
- 操作步骤依赖于特定的 UI 元素（如 **main.tf** 文件创建、**terraform CLI** 命令执行）和控制台导航路径
- 表单字段和参数值受限于文档中明确列出的选项（如 **region**、**zone_id**、**instance_type** 等）
- 部分操作（如修改 **pg_hba.conf**）仅适用于 ApsaraDB RDS for PostgreSQL 实例

**→ 详细操作 (Detailed Steps)**: See `skills/terraform/guide/terraform-database/SKILL.md`

### 路径 2: 通过 API 风格资源定义管理数据库

**适合 (Best For)**: 适合熟悉 HCL 资源语法、希望直接声明数据库实例、账户、权限等资源的用户。

**简要说明 (Brief Description)**: 该路径使用 Terraform HCL 语法直接声明阿里云数据库资源，包括 **alicloud_db_instance**（用于创建 RDS 实例）、**alicloud_db_database**、**alicloud_db_account**、**alicloud_db_backup_policy**（用于备份策略）、**alicloud_db_readonly_instance**（只读实例）和 **alicloud_mongodb_sharding_instance**（MongoDB 分片集群）。用户通过 **engine**、**instance_type**、**instance_storage** 等参数精确控制资源配置。

**关键事实 (Key Facts)** — pulled from fact_card.facts:  
*(所有字段在 fact_card 中均为 null，故省略)*

**何时选这条路 (When to Use)**:
- 用户熟悉 HCL 资源语法，希望直接声明数据库实例、账户、权限、备份策略等资源
- 用户需要将数据库资源配置作为基础设施即代码（IaC）的一部分进行版本控制和自动化部署
- 用户需要精细控制数据库资源的各个参数（如实例存储容量、备份保留天数、日志保留小时数等）

**何时不要选 (When NOT to Use)**:
- 用户不熟悉 Terraform HCL 语法，需要详细的分步操作指导和场景化示例
- 用户偏好通过 Web 控制台进行交互式操作而非编写代码
- 用户对数据库资源的具体参数要求不明确，需要 UI 引导来选择合适的配置选项

**已知限制 (Known Limitations)**:
- 必须熟悉 Terraform HCL 语法和阿里云 Terraform Provider 的特定资源参数
- 资源定义依赖于具体的参数约束（如 **alicloud_db_backup_policy** 要求 **preferred_backup_period** 至少指定两天）
- 部分资源（如 **alicloud_db_database**）存在已弃用的参数（如 **name** 参数应使用 **data_base_name** 替代）
- 不同数据库引擎（MySQL, SQLServer, PostgreSQL, MariaDB）和实例类型需通过 **engine** 和 **instance_type** 参数精确指定

**→ 详细操作 (Detailed Steps)**: See `skills/terraform/api/terraform-database/SKILL.md`

## 路径对比维度说明 (Comparison Dimensions Explained)

- **抽象层级**：指南式路径更贴近 UI 操作流程，抽象较低；API 风格路径直接操作资源声明，抽象更高，更接近 IaC 原则。
- **配置粒度**：API 风格路径允许精细控制每个参数（如 **backup_retention_period**、**privilege**），而指南式路径仅覆盖文档中列出的表单字段。
- **文档引导性**：指南式路径提供强引导，包含 **Console > RDS > Instances > Create Instance** 等 UI 路径；API 风格路径假设用户已熟悉 HCL 和资源模型。
- **适用场景覆盖**：指南式路径覆盖特定场景（如 WordPress + RDS、`pg_hba.conf` 修改）；API 风格路径理论上支持所有阿里云数据库资源类型，但需用户自行组合。

## 常见问题 (FAQ)

Q: 我应该用哪个路径开始？  
A: 如果你不熟悉 Terraform HCL 或需要手把手示例，从**指南式配置**开始；否则，默认选择**API 风格资源定义**，它更适合自动化和长期维护。

Q: 如果我需要修改 `pg_hba.conf` 但用了 API 风格路径，会怎样？  
A: **alicloud_db_instance** 等资源本身不直接暴露 `pg_hba.conf` 编辑能力——该操作在指南式路径中有专门说明，且仅适用于 ApsaraDB RDS for PostgreSQL。若强行用 API 路径，可能无法找到对应参数，导致配置失败。

Q: 如果我想创建 MongoDB 分片集群但用了指南式路径，会怎样？  
A: 指南式路径主要覆盖 RDS PostgreSQL 和基础 MongoDB 实例，未必包含 **alicloud_mongodb_sharding_instance** 的完整示例。你可能会找不到对应的 UI 导航或 **main.tf** 模板，导致部署受阻。

Q: 我能否在指南式路径中使用 **alicloud_db_backup_policy**？  
A: 不能。指南式路径依赖控制台表单和 **main.tf** 示例，不直接使用 **alicloud_db_backup_policy** 等 HCL 资源。如果你需要程序化控制备份策略（如设置 **preferred_backup_period**），必须使用 API 风格路径。

Q: 如果我对 **instance_type** 或 **engine** 参数不确定，该选哪个路径？  
A: 选**指南式配置管理数据库**，因为它在 **Console > RDS > Instances > Create Instance** 流程中会引导你选择有效的 **region**、**instance_type** 和 **engine** 组合，避免因参数错误导致 **terraform apply** 失败。

## 相关 Skill (Related Detail Skills)

- `skills/terraform/guide/terraform-database/SKILL.md` — 通过指南式配置管理数据库
- `skills/terraform/api/terraform-database/SKILL.md` — 通过 API 风格资源定义管理数据库