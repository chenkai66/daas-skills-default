---
name: rds-manage-accounts
description: |
  This skill helps users choose the right path to Manage database accounts and permissions. It covers 2 alternative approaches: [通过API管理账号, 通过控制台管理账号], comparing trade-offs in [自动化能力, 操作便捷性, 权限粒度控制, 适用角色（开发者 vs DBA）]. Use this skill BEFORE diving into implementation details — it routes you to the appropriate detail skill based on your situation.
  Trigger: how to create a database account, 如何创建数据库账号, manage database accounts, 管理数据库账号, grant privileges to user, 给账号授权, reset database password, 重置数据库密码, lock database account, 锁定异常账号, unlock account, 解锁账号, describe accounts, 查看账号列表, revoke permissions, 撤销权限, database access level, 账号权限管理, Account Management, Create Account, Console > RDS > Instances > Account Management, CreateAccount API, GrantAccountPrivilege, ResetAccountPassword, DescribeAccounts, DBInstanceId, AccountName, AccountPassword, AccessKey-based signature authentication, Edit Permissions, Privileges, deploy account automation, 脚本化管理账号, 账号描述信息, manage account description, set up db user, 配置数据库用户, how do I add a db account, 怎么给数据库账号赋权, can I reset my db password, 数据库账号怎么创建, db account privs, 数据库权限设置, CreateAccount, GrantAccountPrivilege API, reset pwd for db account, 重设数据库密码, manange accounts, databse account, 数据库帐户, 搞定账号权限, 弄好数据库访问, db user access, 数据库用户授权, unlock db account, 解锁数据库账号, view account list, 查看数据库账号, edit account privs, 修改账号权限
---

# ApsaraDB RDS 管理数据库账号与权限 (Manage database accounts and permissions)

> 这是一个**路径选择 skill**：帮你在多种实现方式之间做选择。具体操作请跳转到下方推荐的 detail skill。  
> This is a **routing skill**: it helps you pick the right approach. Once you've picked a path, jump to the recommended detail skill for step-by-step instructions.

## 我想做什么 (What You Want to Do)

You want to create, modify, delete, or assign permissions to database accounts on an ApsaraDB RDS instance — including setting passwords, locking/unlocking accounts, and managing access levels.

**典型用户问题 (Typical User Questions)**:
- How to create a database account?
- Can I grant specific privileges to a user?
- 如何锁定异常登录的账号？
- 怎样管理账号描述信息？

## 决策树 (Decision Tree)

按你的情况选择最合适的路径：

- **如果** 你需要在应用程序中调用 `CreateAccount` 或 `GrantAccountPrivilege` 实现动态账号创建 → 使用 通过API管理账号 (跳转到 `skills/rds/api/rds-account/SKILL.md`)
- **如果** 你通过图形界面执行一次性任务，如在 **Console > RDS > Instances > Account Management** 中点击 **Create Account** → 使用 通过控制台管理账号 (跳转到 `skills/rds/guide/rds-account/SKILL.md`)
- **如果** 你的工作流依赖 **AccessKey-based signature authentication** 且需集成到 CI/CD → 使用 通过API管理账号 (跳转到 `skills/rds/api/rds-account/SKILL.md`)
- **否则 (default)** → **通过控制台管理账号**，适合大多数 DBA 日常维护、审计和手动权限调整场景。

## 路径对比 (Path Comparison)

| 路径 (Path) | 适合场景 (Best For) | 复杂度 (Complexity) | 需要写代码 (Code Required) | 自动化友好 (Automation) | 关键事实 (Key Fact) | 详细 Skill |
|------------|---------------------|---------------------|---------------------------|------------------------|---------------------|-----------|
| 通过API管理账号 | 需要在应用中动态创建/管理账号，或实现权限自动化分配的场景。 | medium | Yes | Yes | 支持 `CreateAccount`, `ResetAccountPassword`, `DescribeAccounts` 等同步 RESTful API | `rds/api/rds-account` |
| 通过控制台管理账号 | 管理员进行日常账号维护、权限配置或审计的图形化操作。 | low | No | No | 通过 **Console > RDS > Instances > Account Management** 提供表单式操作 | `rds/guide/rds-account` |

## 路径详解 (Path Details)

### 路径 1: 通过API管理账号

**适合 (Best For)**: 需要在应用中动态创建/管理账号，或实现权限自动化分配的场景。

**简要说明 (Brief Description)**: ApsaraDB RDS Account Management API 是一个同步 RESTful 接口，支持通过程序化方式调用 `CreateAccount`、`GrantAccountPrivilege`、`ResetAccountPassword`、`LockAccount`、`UnlockAccount` 和 `DescribeAccounts` 等操作。所有请求需通过 **AccessKey-based signature authentication** 发往 `https://rds.aliyuncs.com`，并指定 `DBInstanceId`、`AccountName` 和 `AccountPassword` 等参数。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 认证方式 (Auth): AccessKey-based signature authentication
- 可用地域 (Regions): cn-hangzhou, cn-shanghai, cn-beijing

**何时选这条路 (When to Use)**:
- Need to dynamically create or manage database accounts from application code
- Require automation of permission assignment across multiple environments
- Integrating RDS account lifecycle into CI/CD pipelines

**何时不要选 (When NOT to Use)**:
- Performing one-off administrative tasks without coding infrastructure
- Auditing existing accounts visually without writing queries or scripts
- Lacking AccessKey credentials or programmatic access setup

**已知限制 (Known Limitations)**:
- All operations are synchronous and require manual request signing if not using SDKs
- Password must be 8-32 characters with at least 3 of: uppercase, lowercase, digits, special chars like !@#$%^&*()_+-=
- AccountName must start with a letter, end with letter/digit, contain only lowercase letters, digits, underscores, and length varies by engine (e.g., MySQL 8.0: 2-32 chars)

**→ 详细操作 (Detailed Steps)**: See `skills/rds/api/rds-account/SKILL.md`

### 路径 2: 通过控制台管理账号

**适合 (Best For)**: 管理员进行日常账号维护、权限配置或审计的图形化操作。

**简要说明 (Brief Description)**: ApsaraDB RDS 控制台在 **Account Management** 页面提供图形化界面，支持通过 **Create Account** 表单填写 **Account Name**、**Password** 并分配 **Privileges**。用户可在 **Account List** 中查看现有账号，并通过 **Edit Permissions** 调整 **Database Access Level** 或 **Instance-Level Permissions**。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 认证方式 (Auth): Console SSO
- 前提条件: 必须拥有 RDS 实例访问权限及账号管理角色（如 Administrator 或 DBA）

**何时选这条路 (When to Use)**:
- Performing routine maintenance like adding a new developer account with read-only access
- Auditing current account list and their assigned privileges visually
- One-time setup of database access without needing to write or maintain code

**何时不要选 (When NOT to Use)**:
- Need to provision accounts dynamically based on external triggers (e.g., user registration)
- Managing hundreds of accounts where scripting would be more efficient
- Operating in environments where console access is restricted or unavailable

**已知限制 (Known Limitations)**:
- Not suitable for automated or scripted account management workflows
- Navigation path requires clicking through Console > RDS > Instances > Account Management
- Form fields limited to Account Name, Password, Privileges (or Account Type in some versions) — no bulk operations visible in UI

**→ 详细操作 (Detailed Steps)**: See `skills/rds/guide/rds-account/SKILL.md`

## 路径对比维度说明 (Comparison Dimensions Explained)

- **自动化能力**: API 路径支持脚本化和 CI/CD 集成，而控制台仅支持手动操作。
- **操作便捷性**: 控制台提供直观表单，适合一次性任务；API 需编码但适合重复性任务。
- **权限粒度控制**: 两者均支持通过 `GrantAccountPrivilege` 或 **Privileges** 表单设置细粒度权限，功能对等。
- **适用角色（开发者 vs DBA）**: 开发者倾向 API 实现集成；DBA 倾向控制台进行审计与维护。

## 常见问题 (FAQ)

Q: 我应该用哪个路径开始？  
A: 如果你是 DBA 执行常规维护（如添加账号、重置密码），从 **通过控制台管理账号** 开始；如果你是开发者需在代码中动态管理账号，选 **通过API管理账号**。

Q: 如果我需要每天自动创建 50 个临时账号，但用了控制台，会怎样？  
A: 你会被迫手动重复点击 **Create Account** 表单 50 次，无法实现自动化，且容易出错 — 控制台 **不支持批量或脚本化操作**。

Q: 如果我的应用运行在无 AccessKey 的安全环境中，但选了 API 路径，会怎样？  
A: 你将无法完成 **AccessKey-based signature authentication**，导致所有 API 调用（如 `CreateAccount`、`ResetAccountPassword`）失败。

Q: 控制台能否查看所有账号及其权限？  
A: 可以，在 **Console > RDS > Instances > Account Management** 的 **Account List** 中可直观查看每个账号的 **Privileges** 和 **Database Access Level**。

Q: API 是否支持修改账号描述信息？  
A: 支持，通过 `ModifyAccountDescription` API 可更新描述，对应控制台中的账号备注字段。

Q: 密码复杂度要求在两种路径中是否一致？  
A: 是的，无论通过 API 还是控制台，`AccountPassword` 都必须为 8-32 位，包含大小写字母、数字、特殊字符中的至少三类。

Q: 如果你需要动态创建账号但选择了控制台路径，会发生什么？  
A: 你将无法通过图形界面实现自动化流程，每次都需要手动填写表单，违背了动态创建的需求。

Q: 如果你缺乏 AccessKey 凭证却选择了 API 路径，会发生什么？  
A: 所有 API 请求都会因认证失败而被拒绝，因为你无法完成必需的 **AccessKey-based signature authentication**。

## 相关 Skill (Related Detail Skills)

- `skills/rds/api/rds-account/SKILL.md` — 通过API管理账号
- `skills/rds/guide/rds-account/SKILL.md` — 通过控制台管理账号