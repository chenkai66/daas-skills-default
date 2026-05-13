---
name: terraform-manage-access
description: |
  This skill helps users choose the right path to Manage identity and access (RAM, SSO, DMS). It covers 3 alternative approaches: [通过指南管理 RAM 与 SSO 身份, 通过 CLI 管理服务关联角色, 通过服务目录管理 DMS 权限], comparing trade-offs in [身份类型（RAM vs SSO vs DMS）, 适用治理层级, 自动化程度, 配置复杂度]. Use this skill BEFORE diving into implementation details — it routes you to the appropriate detail skill based on your situation.
  Trigger: manage identity and access, 管理身份与访问权限, RAM 用户创建, create RAM user, Cloud SSO Terraform, DMS 权限模板, configure DMS permissions, 服务关联角色, service-linked role, create_service_linked_role, 多账号 AccessKey, multi-account AccessKey, secure account creation, Account Factory, alicloud_ram_policy, policy_document, Resource Access Management (RAM), CloudSSO, DMS Permission Templates, AccessKey pairs, terraform apply, ApsaraDB RDS for PostgreSQL, RAM permissions, alicloud_service_catalog_portfolio, create_proxy_access, create_authority_template, register_dms_enterprise_user, portfolio_name, provider_name, product_id, tid, set up identity access, 配置访问控制, how to manage RAM users, 怎么创建服务角色, 如何用Terraform管权限, can I use CloudSSO with TF, RAM role setup, alicloud_sso_user, dms_authority_template, ram_user_creation, AccesKey, manag identity, CloudSSO integration, get RAM working, 搞定多账号AK, 弄好DMS权限, deploy RAM policy, 用Terraform配SSO, TF manage access, RAM策略配置, create ram role, Cloud SSO setup, DMS perm template, servce-linked role, multi-acc AccessKey, secure acc creation, terraform创建accesskey, 统一管多个云账号, TF支持SSO用户同步, 咋创建accesskey, 管多个云账号登录, SSO用户同步, 创建accesskey terraform, 多云账号登录管理, terraform accesskey 创建, 云账号统一登录
---

# Terraform 管理身份与访问权限（RAM、SSO、DMS） (Manage identity and access (RAM, SSO, DMS))

> 这是一个**路径选择 skill**：帮你在多种实现方式之间做选择。具体操作请跳转到下方推荐的 detail skill。  
> This is a **routing skill**: it helps you pick the right approach. Once you've picked a path, jump to the recommended detail skill for step-by-step instructions.

## 我想做什么 (What You Want to Do)

你希望使用 Terraform 在阿里云上自动化管理身份与访问控制资源，包括 RAM 用户/角色、Cloud SSO 集成、DMS 权限模板或服务关联角色。

**典型用户问题 (Typical User Questions)**:
- 如何用 Terraform 创建 RAM 用户和角色？
- Can I manage Cloud SSO users with Terraform?
- Terraform 能否配置 DMS 权限模板？
- 怎样创建服务关联角色？
- 如何管理多账号 AccessKey？
- Does Terraform support secure account creation?

## 决策树 (Decision Tree)

按你的情况选择最合适的路径：

- **如果** 你需要配置 **数据管理服务（DMS）的企业级权限**（如 `create_proxy_access` 或 `create_authority_template`） → 使用 **通过服务目录管理 DMS 权限** (跳转到 `skills/terraform/api/terraform-catalog/SKILL.md`)
- **如果** 你只需为特定云服务（如 **ApsaraDB RDS for PostgreSQL**）自动创建 **service-linked role** → 使用 **通过 CLI 管理服务关联角色** (跳转到 `skills/terraform/cli/terraform-iam/SKILL.md`)
- **如果** 你需要管理 **RAM 用户/组/策略**、**CloudSSO 用户** 或 **多账号 AccessKey pairs** → 使用 **通过指南管理 RAM 与 SSO 身份** (跳转到 `skills/terraform/guide/terraform-iam/SKILL.md`)
- **否则 (default)** → **通过指南管理 RAM 与 SSO 身份**，因为它覆盖最广泛的通用身份管理场景，包括 `alicloud_ram_policy` 和 `policy_document` 配置。

## 路径对比 (Path Comparison)

| 路径 (Path) | 适合场景 (Best For) | 复杂度 (Complexity) | 需要写代码 (Code Required) | 自动化友好 (Automation) | 关键事实 (Key Fact) | 详细 Skill |
|------------|---------------------|---------------------|---------------------------|------------------------|---------------------|-----------|
| 通过指南管理 RAM 与 SSO 身份 | 适合需要创建 RAM 用户/组、Cloud SSO 集成或多账号密钥管理的用户。 | medium | Yes | Yes | Requires manual console verification after `terraform apply` | `terraform/guide/terraform-iam` |
| 通过 CLI 管理服务关联角色 | 适合仅需为特定云服务（如 ACK）自动创建服务角色的场景。 | low | Yes | Yes | Limited to services that support `service-linked role` (e.g., ApsaraDB RDS for PostgreSQL) | `terraform/cli/terraform-iam` |
| 通过服务目录管理 DMS 权限 | 适合在企业治理上下文中配置 DMS 代理访问和权限模板的用户。 | high | Yes | Yes | Only available in regions: `cn-hangzhou`, `cn-shanghai`, `cn-beijing` | `terraform/api/terraform-catalog` |

## 路径详解 (Path Details)

### 路径 1: 通过指南管理 RAM 与 SSO 身份

**适合 (Best For)**: 适合需要创建 RAM 用户/组、Cloud SSO 集成或多账号密钥管理的用户。

**简要说明 (Brief Description)**: 此路径结合 Terraform 配置与阿里云控制台导航，用于管理 **Resource Access Management (RAM)** 资源，包括 `alicloud_ram_policy`、`policy_document`、**CloudSSO** 用户、**DMS Permission Templates** 和 **AccessKey pairs**。它还支持通过 **Account Factory** 实现安全账号创建。

**关键事实 (Key Facts)** — pulled from fact_card.facts:  
*(其他字段未明确，故省略)*

**何时选这条路 (When to Use)**:
- Need to create RAM users, groups, and roles with policy attachments
- Require Cloud SSO user provisioning integrated with Terraform workflows
- Managing multi-account AccessKey pairs in automation scenarios
- Configuring DMS permission templates through guided console navigation

**何时不要选 (When NOT to Use)**:
- Only need to create service-linked roles for specific cloud services (use CLI path instead)
- Operating in pure API/code-only environments without console interaction
- Lack required RAM permissions for Cloud SSO or DMS operations

**已知限制 (Known Limitations)**:
- Requires manual console verification steps after `terraform apply`
- DMS permission template creation requires full Alibaba Cloud account permissions
- Cloud SSO user creation requires specific RAM permissions (`AliyunCloudSSOFullAccess`)
- Secure account creation via Account Factory requires enterprise verification

**→ 详细操作 (Detailed Steps)**: See `skills/terraform/guide/terraform-iam/SKILL.md`

### 路径 2: 通过 CLI 管理服务关联角色

**适合 (Best For)**: 适合仅需为特定云服务（如 ACK）自动创建服务角色的场景。

**简要说明 (Brief Description)**: 此路径专注于使用 Terraform CLI 调用 `create_service_linked_role` API，为支持该功能的云服务（如 **ApsaraDB RDS for PostgreSQL**）自动创建 **service-linked role**，依赖 **RAM permissions** 完成授权。

**关键事实 (Key Facts)** — pulled from fact_card.facts:  
*(其他字段未明确，故省略)*

**何时选这条路 (When to Use)**:
- Need to automatically create service-linked roles for specific cloud services like ACK or ApsaraDB RDS
- Operating in automated CI/CD pipelines requiring minimal identity setup
- Only require service-specific roles without broader identity management needs

**何时不要选 (When NOT to Use)**:
- Need to manage RAM users, groups, or custom policies (use guide path instead)
- Require Cloud SSO integration or DMS permission templates
- Working with cloud services that don't support service-linked roles

**已知限制 (Known Limitations)**:
- Limited to service-linked roles only — cannot manage general RAM users, groups, or policies
- Only applicable to cloud services that explicitly support service-linked roles (e.g., ApsaraDB RDS for PostgreSQL)
- Does not support Cloud SSO or DMS permission management
- No console navigation guidance provided — purely CLI/Terraform focused

**→ 详细操作 (Detailed Steps)**: See `skills/terraform/cli/terraform-iam/SKILL.md`

### 路径 3: 通过服务目录管理 DMS 权限

**适合 (Best For)**: 适合在企业治理上下文中配置 DMS 代理访问和权限模板的用户。

**简要说明 (Brief Description)**: 此路径基于 Terraform API，使用 `alicloud_service_catalog_portfolio`、`create_proxy_access`、`create_authority_template` 和 `register_dms_enterprise_user` 等组件，在 **DMS Enterprise** 租户中管理权限。需指定 `portfolio_name`、`provider_name`、`product_id` 和租户 ID (`tid`)。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- Regions available: `cn-hangzhou`, `cn-shanghai`, `cn-beijing`

**何时选这条路 (When to Use)**:
- Need to provision Service Catalog portfolios and products programmatically
- Configuring DMS Enterprise proxy access and authority templates in governance contexts
- Operating in enterprise environments requiring strict resource provisioning controls
- Building automated governance pipelines with Terraform

**何时不要选 (When NOT to Use)**:
- Need basic RAM user/group management (use IAM guide path instead)
- Only require service-linked roles for cloud services (use CLI path instead)
- Lack Service Catalog portfolio/product IDs or DMS tenant context

**已知限制 (Known Limitations)**:
- Requires explicit knowledge of Service Catalog product/portfolio IDs for DMS operations
- DMS user management requires tenant ID (`tid`) and user UID parameters
- Proxy access creation requires pre-existing `proxy_id` and `user_id` values
- Authority template creation limited to DMS Enterprise tenants only
- No console navigation guidance — purely API/code focused

**→ 详细操作 (Detailed Steps)**: See `skills/terraform/api/terraform-catalog/SKILL.md`

## 路径对比维度说明 (Comparison Dimensions Explained)

- **身份类型（RAM vs SSO vs DMS）**：指路径支持的身份系统范围——RAM 用于基础账号权限，CloudSSO 用于多账号统一登录，DMS 权限模板用于数据操作治理。
- **适用治理层级**：指南路径适用于账号级治理，CLI 路径适用于服务级自动授权，服务目录路径适用于企业级集中治理（需 `tid` 和 `portfolio_name`）。
- **自动化程度**：三者均支持自动化，但指南路径需人工验证，而 CLI 和 API 路径可完全代码驱动。
- **配置复杂度**：CLI 路径最简单（仅调用 `create_service_linked_role`），指南路径中等（需编写 `policy_document`），服务目录路径最复杂（需管理 `product_id`、`proxy_id` 等上下文参数）。

## 常见问题 (FAQ)

Q: 我应该用哪个路径开始？  
A: 如果你不确定，从 **通过指南管理 RAM 与 SSO 身份** 开始，它覆盖了 `alicloud_ram_policy`、`AccessKey pairs` 和 `CloudSSO` 等最常见需求。

Q: 如果我需要为 **ApsaraDB RDS for PostgreSQL** 创建角色，但用了 **服务目录路径**，会怎样？  
A: 你会失败，因为 `alicloud_service_catalog_portfolio` 和 `create_authority_template` 与数据库服务角色无关，且该路径不支持 `service-linked role` 创建。

Q: 如果我想管理 **CloudSSO 用户**，但选了 **CLI 管理服务关联角色** 路径，会怎样？  
A: 你会无法实现目标，因为该路径仅支持 `create_service_linked_role`，明确 **不支持 Cloud SSO 或 DMS 权限管理**。

Q: 使用 **服务目录路径** 时，是否可以在 `cn-shenzhen` 区域操作 DMS？  
A: 不可以。该路径仅在 `cn-hangzhou`、`cn-shanghai`、`cn-beijing` 可用，其他区域会因 API 不支持而失败。

Q: 我能否用 **指南路径** 完全自动创建 DMS 权限模板而无需控制台？  
A: 不能。尽管可通过 Terraform 配置，但 **fact_cards 明确指出需要 manual console verification steps after `terraform apply`**。

Q: 如果我没有企业认证账号，能否使用 **Account Factory** 功能？  
A: 不能。**Secure account creation via Account Factory requires enterprise verification**，这是硬性前提。

Q: 如果我需要管理 RAM 用户但选了 **服务目录路径**，会怎样？  
A: 你会失败，因为该路径 **loses_when**: "Need basic RAM user/group management (use IAM guide path instead)"，且其 limitations 明确指出不支持 RAM 用户管理。

Q: 如果我在纯代码环境中工作但选了 **指南路径**，会怎样？  
A: 你会受阻，因为该路径 **loses_when**: "Operating in pure API/code-only environments without console interaction"，且 requires manual console verification。

## 相关 Skill (Related Detail Skills)

- `skills/terraform/guide/terraform-iam/SKILL.md` — 通过指南管理 RAM 与 SSO 身份
- `skills/terraform/cli/terraform-iam/SKILL.md` — 通过 CLI 管理服务关联角色
- `skills/terraform/api/terraform-catalog/SKILL.md` — 通过服务目录管理 DMS 权限