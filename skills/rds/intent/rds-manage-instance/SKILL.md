---
name: rds-manage-instance
description: |
  This skill helps users choose the right path to Manage database instance lifecycle and configuration. It covers 2 alternative approaches: [通过API管理实例, 通过控制台管理实例], comparing trade-offs in [自动化能力, 操作便捷性, 学习曲线, 适合场景（批量 vs 单次）]. Use this skill BEFORE diving into implementation details — it routes you to the appropriate detail skill based on your situation.
  Trigger: how to create RDS instance, 如何创建RDS实例, modify RDS specs, 修改RDS规格, delete RDS instance, 释放RDS实例, 跨可用区迁移RDS, renew RDS instance, 续费RDS, switch billing method, 切换计费方式, restart RDS, 重启数据库, manage RDS via API, RDS console操作, deploy RDS with code, RDS 自动化管理, RDS 图形界面, RDS 控制台, RDS API管理, rds instance management, 怎么改RDS配置, can I change RDS specs, RDS pay-as-you-go to subscription, RDS 批量操作, RDS 单次配置, deply RDS, RDS 管理, manage database instance, set up RDS instance, 配置RDS实例, how do I resize RDS, RDS规格能改吗, CreateDBInstance, TransformDBInstancePayType, RDS console, deplpy RDS, 释放数据库实例, 搞掂RDS配置, get RDS running, 用API管理RDS, RDS怎么续费, change RDS billing type, RDS 计费方式切换, 重启RDS实例, RDS实例删除, deploy my RDS, RDS 上线, manage RDS in console
---

# ApsaraDB RDS 管理数据库实例 (Manage database instance lifecycle and configuration)

> 这是一个**路径选择 skill**：帮你在多种实现方式之间做选择。具体操作请跳转到下方推荐的 detail skill。
> This is a **routing skill**: it helps you pick the right approach. Once you've picked a path, jump to the recommended detail skill for step-by-step instructions.

## 我想做什么 (What You Want to Do)

You want to perform lifecycle or configuration operations on an ApsaraDB RDS instance—such as creating, resizing, restarting, deleting, renewing, changing billing type, or managing account permissions.

**典型用户问题 (Typical User Questions)**:
- How do I create an RDS instance?
- Can I switch billing methods for my RDS instance?

## 决策树 (Decision Tree)

按你的情况选择最合适的路径：

- **如果** 你需要将数据库管理集成到 CI/CD 流水线或通过脚本批量操作多个实例 → 使用 通过API管理实例 (跳转到 `skills/rds/api/rds-instance/SKILL.md`)
- **如果** 你偏好图形界面、仅执行一次性配置或不熟悉编程 → 使用 通过控制台管理实例 (跳转到 `skills/rds/guide/rds-instance/SKILL.md`)
- **如果** 你需要调用 `CreateDBInstance`、`TransformDBInstancePayType` 或 `GrantAccountPrivilege` 等操作且具备 AccessKey → 使用 通过API管理实例 (跳转到 `skills/rds/api/rds-instance/SKILL.md`)
- **否则 (default)** → 通过控制台管理实例，因其操作直观、无需编码，适合大多数单次管理任务。

## 路径对比 (Path Comparison)

| 路径 (Path) | 适合场景 (Best For) | 复杂度 (Complexity) | 需要写代码 (Code Required) | 自动化友好 (Automation) | 关键事实 (Key Fact) | 详细 Skill |
|------------|---------------------|---------------------|---------------------------|------------------------|---------------------|-----------|
| 通过API管理实例 | 需要自动化、脚本化或集成到CI/CD流程中的实例管理操作。 | medium | Yes | Yes | Uses `https://rds.aliyuncs.com/` with `AccessKey-based signature authentication` and `HMAC-SHA1` | `rds/api/rds-instance` |
| 通过控制台管理实例 | 偏好图形界面、一次性操作或不熟悉API的用户。 | low | No | No | Accessed via `Alibaba Cloud Console` as a `graphical user interface` | `rds/guide/rds-instance` |

## 路径详解 (Path Details)

### 路径 1: 通过API管理实例

**适合 (Best For)**: 需要自动化、脚本化或集成到CI/CD流程中的实例管理操作。

**简要说明 (Brief Description)**: ApsaraDB RDS Instance Management API is a programmatic interface for managing database instance lifecycle and configuration via HTTP requests to `https://rds.aliyuncs.com/` with `AccessKey-based signature authentication`. Key operations include `CreateDBInstance`, `TransformDBInstancePayType`, `GrantAccountPrivilege`, and `Action=CreateAccount`, all requiring parameters like `DBInstanceId` and `RegionId`.

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 计费 (Billing): Supports both subscription (Prepaid) and pay-as-you-go (Postpaid) billing methods, with manual renewal and auto-renewal options for subscription instances.

**何时选这条路 (When to Use)**:
- Need to integrate database management into CI/CD pipelines
- Require automated, scriptable instance lifecycle operations
- Building custom cloud management tools that need programmatic access to RDS functionality
- Performing bulk operations across multiple instances that would be tedious in console

**何时不要选 (When NOT to Use)**:
- User prefers graphical interface for one-time operations
- User is not familiar with API authentication mechanisms
- Quick, ad-hoc instance configuration changes are needed without writing code
- User lacks programming experience or automation requirements

**已知限制 (Known Limitations)**:
- Requires manual implementation of request signing with HMAC-SHA1 algorithm
- All API calls must include common request parameters like AccessKeyId, SignatureMethod, Timestamp, etc.
- No built-in SDK mentioned in the documentation excerpts - users must construct raw HTTP requests
- Complex parameter validation required (e.g., password must be 8-32 characters with specific character type requirements)

**→ 详细操作 (Detailed Steps)**: See `skills/rds/api/rds-instance/SKILL.md`

### 路径 2: 通过控制台管理实例

**适合 (Best For)**: 偏好图形界面、一次性操作或不熟悉API的用户。

**简要说明 (Brief Description)**: ApsaraDB RDS Console Management is a graphical user interface accessible through the `Alibaba Cloud Console` for managing database instances without writing code. Common tasks include navigating to `Console > RDS > Instances > Renew Instance` for billing or `Console > RDS > Account Management > Account Permissions` to use `Edit Permissions` under `Account Management`.

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- (No non-null facts provided beyond auth and prerequisites)

**何时选这条路 (When to Use)**:
- User prefers graphical interface over command-line or API interactions
- Performing one-time instance configuration changes
- User is not familiar with API usage or programming
- Quick, ad-hoc management tasks without need for repeatability

**何时不要选 (When NOT to Use)**:
- Need to automate database management operations
- Require integration with other systems or scripts
- Managing multiple instances simultaneously
- Building infrastructure as code or DevOps pipelines

**已知限制 (Known Limitations)**:
- Not suitable for automation or integration into CI/CD pipelines
- Requires manual navigation through console UI for each operation
- Limited to one-time or occasional management tasks
- Cannot perform bulk operations across multiple instances efficiently

**→ 详细操作 (Detailed Steps)**: See `skills/rds/guide/rds-instance/SKILL.md`

## 路径对比维度说明 (Comparison Dimensions Explained)

- **自动化能力**: API 支持脚本和程序调用，适合重复或批量任务；控制台需人工点击，无法自动化。
- **操作便捷性**: 控制台提供向导式界面，适合新手；API 需构造 HTTP 请求并处理签名，步骤更繁琐。
- **学习曲线**: 控制台几乎零学习成本；API 要求理解 `AccessKey-based signature authentication` 和 `HMAC-SHA1` 签名机制。
- **适合场景（批量 vs 单次）**: API 适合跨多个实例的批量操作（如统一修改规格）；控制台适合单实例的一次性调整（如临时续费）。

## 常见问题 (FAQ)

Q: 我应该用哪个路径开始？
A: 如果你只是偶尔管理一个实例（如续费、改密码），用控制台；如果你需要写脚本、集成到系统或管理多个实例，用 API。

Q: 如果我需要频繁修改多个 RDS 实例的权限但用了控制台，会怎样？
A: 你会被迫重复手动导航到 `Console > RDS > Account Management > Account Permissions` 并点击 `Edit Permissions` 每次操作，效率极低且易出错。

Q: 如果我不熟悉 HMAC-SHA1 签名但强行使用 API，会遇到什么问题？
A: 你的请求会因签名无效被拒绝，因为所有调用必须包含正确计算的 `AccessKey-based signature authentication`，且文档未提供现成 SDK，需自行实现 `HMAC-SHA1` 签名逻辑。

Q: 能否通过控制台切换计费方式（如按量转包年包月）？
A: 可以，但该操作在控制台中属于一次性流程；若需对 10 个实例批量执行 `TransformDBInstancePayType`，API 是唯一可行方案。

Q: API 是否支持所有控制台功能？
A: 核心功能均有对应 API（如 `CreateAccount` 对应 `Action=CreateAccount`），但某些高级控制台引导功能可能无直接 API，需组合多个调用。

Q: 我能否在没有 AccessKey 的情况下使用 API？
A: 不能。API 强制要求 `Alibaba Cloud AccessKey ID and Secret` 进行身份验证，这是使用 `https://rds.aliyuncs.com/` 的前提。

## 相关 Skill (Related Detail Skills)

- `skills/rds/api/rds-instance/SKILL.md` — 通过API管理实例
- `skills/rds/guide/rds-instance/SKILL.md` — 通过控制台管理实例