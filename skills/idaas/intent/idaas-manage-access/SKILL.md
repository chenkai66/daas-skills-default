---
name: idaas-manage-access
description: |
  This skill helps users choose the right path to Manage application access permissions. It covers 3 alternative approaches: [通过策略服务器配置数据级权限, 通过API管理应用角色与授权, 通过控制台授权用户/组访问应用], comparing trade-offs in [授权粒度, 自动化能力, 实施复杂度, 适用规模]. Use this skill BEFORE diving into implementation details — it routes you to the appropriate detail skill based on your situation.
  Trigger: 怎么授权应用, how to grant app access, 应用授权, app authorization, 批量授权用户, automate app access, manage app permissions, 配置应用角色, assign app roles, 控制台授权, console app access, API 授权, programmatic access control, 策略服务器, Policy Servers, 数据权限, 字段级权限, 行级权限, ABAC, RBAC, Permission Management, AuthorizeApplicationToUsers, RevokeApplicationFromUsers, SetApplicationGrantScope, Bearer Token, InstanceId, ApplicationId, API, 代码, Application Authorization, Authorize Groups By Application, 控制台, 授权, 用户组, 应用访问, 手动分配, grant app permissions, 如何设置应用访问, 怎么给应用加权限, can i assign app access, 应用权限配置, manage who can use app, app access setup, authorize users to app, 批量给用户开权限, app permissons, aplication access, 授予权限, 搞掂应用授权, 弄好应用访问, 用API授权应用, console 授权应用, policy server setup, set app role, access control for apps, give app access, 应用访问控制, enable app for users
---

# IDaaS 管理应用访问权限 (Manage application access permissions)

> 这是一个**路径选择 skill**：帮你在多种实现方式之间做选择。具体操作请跳转到下方推荐的 detail skill。
> This is a **routing skill**: it helps you pick the right approach. Once you've picked a path, jump to the recommended detail skill for step-by-step instructions.

## 我想做什么 (What You Want to Do)

你希望控制哪些用户、用户组或组织单元可以访问特定应用，并可能需要基于用户属性动态限制其在应用内可见的数据范围。

**典型用户问题 (Typical User Questions)**:
- 如何授权用户访问某个应用？
- How to grant app access to a group of users?

## 决策树 (Decision Tree)

按你的情况选择最合适的路径：

- **如果** 你需要基于用户属性（如部门、职级）实现字段级权限或行级权限 → 使用 通过策略服务器配置数据级权限 (跳转到 `skills/idaas/guide/idaas-access/SKILL.md`)
- **如果** 你需要通过代码调用 `AuthorizeApplicationToUsers` 或 `SetApplicationGrantScope` API 实现自动化批量授权，且单次授权目标不超过100个用户/组/组织单元 → 使用 通过API管理应用角色与授权 (跳转到 `skills/idaas/api/idaas-identity/SKILL.md`)
- **如果** 你只需在控制台手动为少量用户或用户组分配应用访问权限 → 使用 通过控制台授权用户/组访问应用 (跳转到 `skills/idaas/guide/idaas-identity/SKILL.md`)
- **否则 (default)** → 从 **通过控制台授权用户/组访问应用** 开始，因其操作最简单，适合一次性或小规模授权场景。

## 路径对比 (Path Comparison)

| 路径 (Path) | 适合场景 (Best For) | 复杂度 (Complexity) | 需要写代码 (Code Required) | 自动化友好 (Automation) | 关键事实 (Key Fact) | 详细 Skill |
|------------|---------------------|---------------------|---------------------------|------------------------|---------------------|-----------|
| 通过策略服务器配置数据级权限 | 需要基于用户属性（如部门、职级）动态控制数据访问的场景。 | high | No | No | 仅支持通过控制台操作，无法自动化或批量处理 | `idaas/guide/idaas-access` |
| 通过API管理应用角色与授权 | 自动化批量授权、角色同步或CI/CD集成。 | medium | Yes | Yes | 单次请求最多支持100个用户ID、组ID或组织单元ID | `idaas/api/idaas-identity` |
| 通过控制台授权用户/组访问应用 | 手动为少量用户或组分配应用访问权限，操作直观。 | low | No | No | 不支持基于复杂用户属性动态控制权限 | `idaas/guide/idaas-identity` |

## 路径详解 (Path Details)

### 路径 1: 通过策略服务器配置数据级权限

**适合 (Best For)**: 需要基于用户属性（如部门、职级）动态控制数据访问的场景。

**简要说明 (Brief Description)**: 此路径使用 IDaaS 控制台中的 **策略服务器 (Policy Servers)** 功能，结合 **Permission Management** 模块，实现 **ABAC**（属性基访问控制）和 **RBAC**（角色基访问控制）混合模型，支持 **字段级权限** 和 **行级权限** 的细粒度数据安全控制。

**何时选这条路 (When to Use)**:
- 需要基于用户属性（如部门、职级）动态控制数据访问的场景
- 需要字段级和行级数据安全控制
- 偏好图形界面操作而非编程接口

**何时不要选 (When NOT to Use)**:
- 需要自动化批量授权或CI/CD集成
- 需要为大量用户或组分配权限
- 没有IT管理员权限

**已知限制 (Known Limitations)**:
- 仅支持通过控制台操作，无法自动化或批量处理
- 需要预先存在角色和资源才能分配权限
- 必须以IT管理员身份登录才能管理策略服务器

**→ 详细操作 (Detailed Steps)**: See `skills/idaas/guide/idaas-access/SKILL.md`

### 路径 2: 通过API管理应用角色与授权

**适合 (Best For)**: 自动化批量授权、角色同步或CI/CD集成。

**简要说明 (Brief Description)**: 此路径通过调用 IDaaS 身份管理 **API**（如 `AuthorizeApplicationToUsers`、`RevokeApplicationFromUsers` 和 `SetApplicationGrantScope`）以 **Bearer Token** 认证方式，程序化管理应用访问权限。需提供有效的 **InstanceId** 和 **ApplicationId** 参数。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 支持区域 (Regions): 未明确 (not specified)
- 认证方式 (Auth method): 未明确 (not specified)

**何时选这条路 (When to Use)**:
- 自动化批量授权、角色同步或CI/CD集成
- 需要程序化管理大量用户的访问权限
- 已有开发团队可以实现API集成

**何时不要选 (When NOT to Use)**:
- 只需要为少量用户手动分配权限
- 没有开发资源或编程能力
- 偏好图形界面操作

**已知限制 (Known Limitations)**:
- 需要编程能力实现API调用
- 单次请求最多支持100个用户ID、组ID或组织单元ID
- 必须提供有效的实例ID和应用ID参数

**→ 详细操作 (Detailed Steps)**: See `skills/idaas/api/idaas-identity/SKILL.md`

### 路径 3: 通过控制台授权用户/组访问应用

**适合 (Best For)**: 手动为少量用户或组分配应用访问权限，操作直观。

**简要说明 (Brief Description)**: 此路径使用 IDaaS **控制台** 中的 **Application Authorization** 功能，通过 **Authorize Groups By Application** 界面为用户或 **用户组** 手动分配 **应用访问** 权限，操作完成后点击 **Save** 生效，无需编写 **代码**。

**何时选这条路 (When to Use)**:
- 手动为少量用户或组分配应用访问权限
- 操作直观，无需技术背景
- 一次性或偶尔的权限分配需求

**何时不要选 (When NOT to Use)**:
- 需要自动化批量授权
- 需要基于用户属性动态控制数据访问
- 有大量用户需要授权

**已知限制 (Known Limitations)**:
- 仅适合少量用户或组的手动授权
- 不支持自动化或批量处理
- 无法基于复杂用户属性动态控制权限

**→ 详细操作 (Detailed Steps)**: See `skills/idaas/guide/idaas-identity/SKILL.md`

## 路径对比维度说明 (Comparison Dimensions Explained)

- **授权粒度**：指权限控制的精细程度。策略服务器支持字段级和行级权限（最细），而控制台和API仅控制“能否访问应用”这一层级。
- **自动化能力**：是否可通过程序自动执行授权操作。仅API路径支持自动化，其他两者依赖人工操作。
- **实施复杂度**：涉及技术门槛和配置步骤。策略服务器需理解ABAC/RBAC模型，复杂度高；控制台操作最简单。
- **适用规模**：指适合管理的用户数量。API适合大规模（可批量），控制台仅适合少量用户，策略服务器虽精细但无法批量处理。

## 常见问题 (FAQ)

Q: 我应该用哪个路径开始？  
A: 如果你不确定，且只需为少数人授权，从 **通过控制台授权用户/组访问应用** 开始。若需自动化或大规模管理，选API；若需动态数据过滤，选策略服务器。

Q: 如果我需要为500个用户批量授权，但用了控制台手动分配，会怎样？  
A: 你会遇到效率瓶颈，因为 **通过控制台授权用户/组访问应用** 不支持批量处理，必须逐个或逐组操作，极易出错且耗时。

Q: 如果我的应用需要根据用户部门动态隐藏某些数据字段，但选了API授权路径，会怎样？  
A: 你只能控制“能否访问应用”，无法实现 **字段级权限** 或 **行级权限**，因为 `AuthorizeApplicationToUsers` 等API不提供数据级过滤能力——这需要 **策略服务器**。

Q: 使用API路径时，能否一次授权200个用户？  
A: 不能。根据限制，单次调用 `AuthorizeApplicationToUsers` 最多支持100个用户ID、组ID或组织单元ID，超过需分批调用。

Q: 策略服务器是否支持非管理员用户配置？  
A: 不支持。必须以IT管理员身份登录IDaaS控制台才能管理 **Policy Servers**，普通用户无此权限。

Q: 控制台授权后，能否通过API撤销？  
A: 可以。无论授权方式如何，只要你知道 **ApplicationId** 和用户ID，就可以调用 `RevokeApplicationFromUsers` API 撤销权限。

Q: 如果我需要自动化授权但选了策略服务器路径，会怎样？  
A: 你会受阻，因为 **通过策略服务器配置数据级权限** 仅支持控制台操作，无法自动化或批量处理 —— 请改用 **通过API管理应用角色与授权**。

Q: 如果我没有IT管理员权限但尝试使用策略服务器，会怎样？  
A: 你将无法访问 **Policy Servers** 配置界面，因为该功能要求必须以IT管理员身份登录。

## 相关 Skill (Related Detail Skills)

- `skills/idaas/guide/idaas-access/SKILL.md` — 通过策略服务器配置数据级权限
- `skills/idaas/api/idaas-identity/SKILL.md` — 通过API管理应用角色与授权
- `skills/idaas/guide/idaas-identity/SKILL.md` — 通过控制台授权用户/组访问应用