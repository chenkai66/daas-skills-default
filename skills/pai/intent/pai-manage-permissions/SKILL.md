---
name: pai-manage-permissions
description: |
  This skill helps users choose the right path to Manage platform access and permissions. It covers 2 alternative approaches: [RAM权限API管理, Designer权限配置指南], comparing trade-offs in [操作方式（API vs 控制台指南）, 适用范围（全平台 vs 特定组件）, 自动化支持]. Use this skill BEFORE diving into implementation details — it routes you to the appropriate detail skill based on your situation.
  Trigger: how to grant PAI permissions, configure RAM role, set up service identity role, Designer needs what permissions, configure workspace access, manage RAM policy, Bearer Token auth, ListPermissions API, Machine Learning Designer setup, Activate and Authorize, All Cloud Product Dependencies, RAM console access, Create Policy for OSS, Script Editor usage, restrict user to workspace, PAI service account, Action Resource Condition, ARN-based policy, deploy ML model with permissions, authorize Designer, configure OSS permission, MaxCompute authorization, Flink dependency permission, permission automation, batch configure RAM policies, deploy permission config, model access control, make API with auth, model permission management, deploy my model permission, PAI or RAM, 怎么给团队授权, 配置RAM角色, 授权Designer, 配置OSS权限, MaxCompute授权, Flink依赖权限, 权限自动化, 批量配置RAM策略, grant access, assign permissions, control who can access, how to set up access, 如何设置权限, 怎么限制访问, where do I configure roles, 可以只给部分权限吗, Manage RAM Permissions, RAM policy, Action, Resource, Machine Learning Designer, RAM console, Create Policy, deply model, modle access, 授权搞不定, 弄好权限, deploy 我的模型, 用PAI授权, PAI or Bailian, get it running with right perms, make it work securely, permisson设置不对, 限制同事只能看某个项目, Designer和EAS权限一样吗, 用户登录后看不到数据, 是不是权限问题, 给实习生开只读权限, PAI里怎么控制谁能跑训练任务
---

# Platform for AI (PAI) 管理平台访问权限 (Manage platform access and permissions)

> 这是一个**路径选择 skill**：帮你在多种实现方式之间做选择。具体操作请跳转到下方推荐的 detail skill。  
> This is a **routing skill**: it helps you pick the right approach. Once you've picked a path, jump to the recommended detail skill for step-by-step instructions.

## 我想做什么 (What You Want to Do)

You want to grant users or services the necessary permissions to access Platform for AI (PAI) resources—either across the entire platform using fine-grained policies, or specifically for Machine Learning Designer and its dependent services like OSS, MaxCompute, and Flink.

**典型用户问题 (Typical User Questions)**:
- 如何给团队成员授权？
- What RAM roles are needed for PAI?
- Designer需要哪些权限？
- 如何配置服务身份角色？
- 能否限制用户只能访问特定工作区？

## 决策树 (Decision Tree)

按你的情况选择最合适的路径：

- **如果** 你需要通过程序化方式批量配置细粒度 RAM policy（例如在 CI/CD 或多账号环境中） → 使用 RAM权限API管理 (跳转到 `skills/pai/api/pai-security/SKILL.md`)
- **如果** 你仅为 Machine Learning Designer 组件配置基础权限，并需授权 OSS、MaxCompute、Flink 等依赖服务 → 使用 Designer权限配置指南 (跳转到 `skills/pai/guide/pai-account/SKILL.md`)
- **否则 (default)** → 如果你是首次为 Designer 用户设置权限且偏好图形界面，使用 Designer权限配置指南；若需跨工作区或自动化管理，则选 RAM权限API管理

## 路径对比 (Path Comparison)

| 路径 (Path) | 适合场景 (Best For) | 复杂度 (Complexity) | 需要写代码 (Code Required) | 自动化友好 (Automation) | 关键事实 (Key Fact) | 详细 Skill |
|------------|---------------------|---------------------|---------------------------|------------------------|---------------------|-----------|
| RAM权限API管理 | 通过API批量配置细粒度权限策略，适合自动化账号管理。 | medium | Yes | Yes | 支持通过 `ListPermissions` 和 `Manage RAM Permissions` API 管理 WorkspaceId 级权限，使用 Bearer Token 认证 | `pai/api/pai-security` |
| Designer权限配置指南 | 为Machine Learning Designer用户授予必要权限的分步操作指引。 | medium | No | No | 需通过 RAM console 的 Script Editor 创建自定义策略以授权 OSS、MaxCompute、Flink 等依赖服务 | `pai/guide/pai-account` |

## 路径详解 (Path Details)

### 路径 1: RAM权限API管理

**适合 (Best For)**: 通过API批量配置细粒度权限策略，适合自动化账号管理。

**简要说明 (Brief Description)**: This path uses the Platform for AI (PAI) security API set to programmatically manage RAM authorization policies, service-linked roles, and workspace permissions via HTTP requests. Key operations include `Manage RAM Permissions`, `CreateServiceIdentityRole`, and `GetServiceIdentityRole`, all authenticated with a **Bearer Token**.

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 认证方式 (Auth method): Bearer Token
- 支持区域 (Regions available): cn-hangzhou, cn-shanghai, cn-beijing

**何时选这条路 (When to Use)**:
- User needs to automate bulk configuration of fine-grained RAM policies across multiple accounts or workspaces
- Integration into CI/CD pipelines or infrastructure-as-code systems requiring programmatic permission management
- Precise control over PAI resource access using custom RAM policy conditions and ARN-based resource targeting

**何时不要选 (When NOT to Use)**:
- User prefers GUI-based permission setup without writing code or handling API requests
- Immediate visual feedback on permission status is required (this path returns raw JSON responses)
- Managing permissions specifically for Machine Learning Designer components like OSS, MaxCompute, or Flink dependencies (covered in console guide path)

**已知限制 (Known Limitations)**:
- Only supports synchronous API calls — no asynchronous or streaming operations
- Requires manual construction of RAM policy JSON structures with **Action**, **Resource**, and **Condition** elements
- Limited to regions explicitly listed (e.g., cn-hangzhou, cn-shanghai, cn-beijing); not all Alibaba Cloud regions may be supported
- Authentication strictly requires Bearer Token method for direct API calls; AccessKey-based auth is only mentioned as possibly supported via SDKs but not recommended

**→ 详细操作 (Detailed Steps)**: See `skills/pai/api/pai-security/SKILL.md`

### 路径 2: Designer权限配置指南

**适合 (Best For)**: 为Machine Learning Designer用户授予必要权限的分步操作指引。

**简要说明 (Brief Description)**: This is a step-by-step console guide for granting required permissions to use **Machine Learning Designer** by configuring RAM policies and verifying authorizations for dependent cloud services like **OSS**, **MaxCompute**, and **Flink** through the PAI and **RAM console**. It includes using **Activate and Authorize**, **All Cloud Product Dependencies**, and the **Script Editor** to **Create Policy**.

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 认证方式 (Auth method): Console SSO
- 前提条件 (Prerequisites): Alibaba Cloud root account, access to PAI console and RAM console, a PAI workspace

**何时选这条路 (When to Use)**:
- User is setting up Machine Learning Designer for the first time and needs to authorize dependent services (OSS, MaxCompute, Flink)
- Administrator prefers visual confirmation of authorization status through console UI rather than parsing API responses
- Custom OSS bucket access policies need to be defined interactively using the Script Editor interface

**何时不要选 (When NOT to Use)**:
- User needs to manage permissions at scale across multiple workspaces or accounts (requires API automation)
- Environment lacks console access (e.g., headless deployment scenarios)
- Permission requirements extend beyond Machine Learning Designer dependencies to general PAI resource access control

**已知限制 (Known Limitations)**:
- Requires manual navigation through multiple console pages (RAM and PAI) with no automation support
- Dependent on creating custom RAM policies via Script Editor for OSS access — no pre-built policy templates provided
- Only applicable to Machine Learning Designer component; does not cover general PAI platform permissions
- Root account or highly privileged RAM user required for initial setup — cannot be performed by regular users

**→ 详细操作 (Detailed Steps)**: See `skills/pai/guide/pai-account/SKILL.md`

## 路径对比维度说明 (Comparison Dimensions Explained)

- **操作方式（API vs 控制台指南）**: RAM权限API管理 requires coding and HTTP requests with Bearer Token, while Designer权限配置指南 uses interactive web consoles (RAM console and PAI console) with no code.
- **适用范围（全平台 vs 特定组件）**: The API path supports general PAI resource permissions via ARN and RAM policy constructs (**Action**, **Resource**, **Condition**), whereas the console guide only covers **Machine Learning Designer** and its explicit dependencies (**OSS**, **MaxCompute**, **Flink**).
- **自动化支持**: Only the API path is automation-friendly, enabling integration into scripts or CI/CD; the console path is manual-only and not suitable for headless environments.

## 常见问题 (FAQ)

Q: 我应该用哪个路径开始？  
A: 如果你是首次为 Designer 用户配置权限并能访问控制台，从 Designer权限配置指南开始；如果你需要批量、跨工作区或程序化管理权限（如通过脚本），则必须使用 RAM权限API管理。

Q: 如果我需要限制用户只能访问特定工作区（WorkspaceId），但用了 Designer权限配置指南，会怎样？  
A: 你会无法实现工作区级别的细粒度控制，因为该指南仅处理 Machine Learning Designer 的基础依赖授权，不支持通过 RAM policy 中的 **ARN** 和 **Condition** 元素限定 **WorkspaceId** 范围。

Q: 如果我的环境是无头部署（无浏览器访问），但选了 Designer权限配置指南，会怎样？  
A: 你将无法完成权限配置，因为该路径强制要求通过 **RAM console** 和 **Script Editor** 进行交互式操作，不支持 CLI、API 或自动化工具。

Q: RAM权限API管理是否支持为 OSS、MaxCompute 等服务自动授权？  
A: 不直接支持。该 API 主要管理 PAI 平台自身的权限（如工作区、服务角色）。若需授权外部服务（如 OSS），仍需单独创建 RAM policy，但可通过 API 构造包含 **Action**、**Resource**（如 OSS ARN）和 **Condition** 的完整策略。

Q: 使用 RAM权限API管理时，能否查看当前用户的权限列表？  
A: 可以，通过调用 `ListPermissions` API 获取当前主体对 PAI 资源的授权详情，返回结构化 JSON 数据，便于程序解析。

Q: 如果我偏好图形界面但选了 RAM权限API管理，会怎样？  
A: 你会收到原始 JSON 响应而无可视化反馈，需自行解析结果，不适合希望直观确认权限状态的用户。

Q: 如果我需要为多个工作区批量配置权限但选了 Designer权限配置指南，会怎样？  
A: 你将不得不重复手动操作每个工作区，因为该路径不支持自动化或批量处理，效率低下且易出错。

## 相关 Skill (Related Detail Skills)

- `skills/pai/api/pai-security/SKILL.md` — RAM权限API管理
- `skills/pai/guide/pai-account/SKILL.md` — Designer权限配置指南