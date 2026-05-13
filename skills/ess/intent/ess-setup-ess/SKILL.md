---
name: ess-setup-ess
description: |
  This skill helps users choose the right path to Set up access control for Auto Scaling. It covers 2 alternative approaches: [通过RAM配置细粒度访问策略, 实现API请求签名认证], comparing trade-offs in [权限管理层级（用户/角色 vs 请求级）, 适用场景（组织治理 vs 开发集成）, 技术门槛]. Use this skill BEFORE diving into implementation details — it routes you to the appropriate detail skill based on your situation.
  Trigger: 怎么配置自动伸缩权限, how to set up ESS access control, 配置ESS权限, ESS access control, RAM授权自动伸缩, 自动伸缩最小权限, 控制台授权子账号, API调用ESS认证, ESS signature auth, AccessKey调用ESS, 如何限制用户管理特定伸缩组, Can I restrict scaling group access, 使用RAM策略控制ESS, ESS API签名, ess.aliyuncs.com, 阿里云ESS权限管理, deploy autoscaling policy, 给角色分配ESS权限, ESS authentication method, autoscaling permission setup, grant ESS permissions, assign autoscaling rights, enable user access to ESS, 怎么给子账号开ESS权限, 如何设置RAM策略用于自动伸缩, Can I limit ESS access by group?, 怎样授权RAM用户使用ESS, RAM console, Policies, Custom Policy, http://ess.aliyuncs.com/, AccessKeyId, SignatureMethod=HMAC-SHA1, autoscailing permission, autosclaing setup, 自动伸缩权限咋配, 搞懂ESS授权, 弄好自动伸缩访问控制, make ESS work with RAM, get autoscaling permissions right, 配置ESS权限用RAM, ESS权限怎么弄, deploy ESS policy, set ESS access via RAM, 用RAM控制台配ESS权限, SignatureVersion=1.0
---

# Auto Scaling 配置自动伸缩的访问权限 (Set up access control for Auto Scaling)

> 这是一个**路径选择 skill**：帮你在多种实现方式之间做选择。具体操作请跳转到下方推荐的 detail skill。  
> This is a **routing skill**: it helps you pick the right approach. Once you've picked a path, jump to the recommended detail skill for step-by-step instructions.

## 我想做什么 (What You Want to Do)

你希望安全地控制谁可以管理阿里云自动伸缩（ESS）资源——无论是通过控制台为团队成员分配权限，还是在代码中直接调用 ESS API 并完成身份验证。

**典型用户问题 (Typical User Questions)**:
- 如何给子账号授权使用自动伸缩？
- Can I restrict a user to only manage specific scaling groups?

## 决策树 (Decision Tree)

按你的情况选择最合适的路径：

- **如果** 你需要在 **RAM console** 中为团队成员或应用角色分配基于身份的权限（例如限制只能操作 `acs:ess:cn-hangzhou:123456789012****:scalinggroup/asg-****`） → 使用 **通过RAM配置细粒度访问策略** (跳转到 `skills/ess/guide/ess-identity/SKILL.md`)
- **如果** 你正在开发程序并需要向 **http://ess.aliyuncs.com/** 发送 HTTP 请求，且必须手动计算 **Signature**（使用 **AccessKeyId** 和 HMAC-SHA1） → 使用 **实现API请求签名认证** (跳转到 `skills/ess/api/ess-auth/SKILL.md`)
- **否则 (default)** → 如果你是企业管理员或通过控制台管理权限，优先选择 **通过RAM配置细粒度访问策略**，因为它支持最小权限原则且无需编码。

## 路径对比 (Path Comparison)

| 路径 (Path) | 适合场景 (Best For) | 复杂度 (Complexity) | 需要写代码 (Code Required) | 自动化友好 (Automation) | 关键事实 (Key Fact) | 详细 Skill |
|------------|---------------------|---------------------|---------------------------|------------------------|---------------------|-----------|
| 通过RAM配置细粒度访问策略 | 企业环境中需对不同团队/角色分配最小权限的场景。 | medium | No | No | 权限策略需在 RAM console 手动创建，依赖如 `autoscaling:DescribeScalingGroups` 的 Action 和 `acs:ess:cn-hangzhou` 格式的资源 ARN | `ess/guide/ess-identity` |
| 实现API请求签名认证 | 直接调用Auto Scaling API时确保请求安全的身份验证。 | high | Yes | Yes | 所有请求必须发送至 `http://ess.aliyuncs.com/`，并包含 `SignatureMethod=HMAC-SHA1`、`SignatureVersion=1.0`、唯一 `SignatureNonce` 和符合 `ISO 8601` 格式的 `TimeStamp` | `ess/api/ess-auth` |

## 路径详解 (Path Details)

### 路径 1: 通过RAM配置细粒度访问策略

**适合 (Best For)**: 企业环境中需对不同团队/角色分配最小权限的场景。

**简要说明 (Brief Description)**: 此方法通过 **RAM console** 创建 **Custom Policy**，在 **Policy Document** 中定义允许的操作（如 `autoscaling:DescribeScalingGroups`）和资源（如 `acs:ess:cn-hangzhou:123456789012****:scalinggroup/asg-****`），然后将策略 **Attach policy** 到 **Identities**（用户或角色）。整个过程无需编码，但需具备 `ram:CreatePolicy` 权限，并指定 **Policy Name**。

**关键事实 (Key Facts)** — pulled from fact_card.facts:  
*(其他字段在 fact_card 中为 null，故省略)*

**何时选这条路 (When to Use)**:
- Administrator needs to assign least-privilege permissions to different teams/roles via GUI
- Organization requires audit-friendly, human-readable access policies managed in console
- User lacks coding capability but has RAM console access

**何时不要选 (When NOT to Use)**:
- Application needs to programmatically authenticate direct API calls to Auto Scaling
- CI/CD pipeline requires automated credential handling without console interaction
- Developer is implementing a custom client that cannot use SDKs

**已知限制 (Known Limitations)**:
- Requires manual configuration through Alibaba Cloud console UI — not scriptable or automatable
- Policy granularity depends on correct specification of Auto Scaling ARNs (e.g., acs:ess:cn-hangzhou:123456789012****:scalinggroup/asg-****) in JSON policy documents
- No direct support for programmatic or API-driven policy creation within this path
- Limited to identity-based access control; does not handle request-level authentication for raw API calls

**→ 详细操作 (Detailed Steps)**: See `skills/ess/guide/ess-identity/SKILL.md`

### 路径 2: 实现API请求签名认证

**适合 (Best For)**: 直接调用Auto Scaling API时确保请求安全的身份验证。

**简要说明 (Brief Description)**: 此方法要求你使用 **AccessKeyId** 和对应的 AccessKey secret，按照阿里云规范构造请求：生成唯一的 **SignatureNonce**（如 UUID），设置 **TimeStamp** 为 **ISO 8601** 格式（如 `2024-06-01T12:00:00Z`），构建 **canonicalized query string**，拼接 **string-to-sign**，并通过 **HMAC-SHA1** 算法计算 **Signature**。最终请求必须以 HTTP GET 方式发送至 **http://ess.aliyuncs.com/**，并包含参数如 **SignatureMethod=HMAC-SHA1** 和 **SignatureVersion=1.0**。

**关键事实 (Key Facts)** — pulled from fact_card.facts:  
*(其他字段在 fact_card 中为 null，故省略)*

**何时选这条路 (When to Use)**:
- Calling Auto Scaling APIs directly via HTTP without using an SDK
- Building a custom client in a language without official Alibaba Cloud SDK support
- Need deterministic, code-driven authentication for automation or embedded systems

**何时不要选 (When NOT to Use)**:
- User prefers GUI-based access control configuration
- Organization enforces use of temporary credentials via RAM roles or STS
- Team lacks cryptographic implementation expertise to safely handle signature logic

**已知限制 (Known Limitations)**:
- Requires manual implementation of signature generation logic (e.g., canonicalization, HMAC-SHA1, Base64 and URL encoding) if not using an SDK
- All requests must be sent as HTTP GET to a global endpoint (http://ess.aliyuncs.com/) — no POST or region-specific endpoints supported
- Does not support temporary security tokens (STS) or RAM role-based credentials — only long-term AccessKey pairs
- Vulnerable to replay attacks if SignatureNonce is not truly unique per request

**→ 详细操作 (Detailed Steps)**: See `skills/ess/api/ess-auth/SKILL.md`

## 路径对比维度说明 (Comparison Dimensions Explained)

- **权限管理层级（用户/角色 vs 请求级）**：RAM 策略在用户或角色层面授权（谁能做什么），而 API 签名在每次 HTTP 请求层面验证身份（每个请求是否合法）。
- **适用场景（组织治理 vs 开发集成）**：RAM 适合企业 IT 治理和多团队协作；API 签名适合开发者集成 ESS 到自研系统或无 SDK 支持的环境。
- **技术门槛**：RAM 路径需理解策略语法和资源 ARN，但无需编程；API 签名需实现加密逻辑，对开发能力要求高。

## 常见问题 (FAQ)

Q: 我应该用哪个路径开始？  
A: 如果你是管理员或通过控制台管理权限，从 **通过RAM配置细粒度访问策略** 开始；如果你在写代码调用 ESS API 且不用 SDK，则用 **实现API请求签名认证**。

Q: 如果我的应用运行在 ECS 上并使用 RAM 角色（临时凭证），但选了 **实现API请求签名认证**，会怎样？  
A: 你会遇到认证失败，因为该路径 **不支持临时安全令牌（STS）或 RAM 角色凭证**，仅接受长期有效的 AccessKey ID/secret。

Q: 如果我需要在 CI/CD 流水线中自动创建 ESS 权限策略，但选了 **通过RAM配置细粒度访问策略**，会怎样？  
A: 你会无法自动化，因为该路径 **要求手动在 RAM console 配置**，不支持脚本或 API 驱动的策略创建。

Q: 我能否用 RAM 策略限制用户只能查看某个地域的伸缩组？  
A: 可以，在 **Policy Document** 中指定资源 ARN 为 `acs:ess:cn-hangzhou:*:scalinggroup/*`，并授予 `autoscaling:DescribeScalingGroups` 权限。

Q: 为什么 ESS API 必须用 GET 方法发送到 http://ess.aliyuncs.com/？  
A: 这是当前 ESS API 的设计限制——**所有请求必须为 HTTP GET 且发往全局端点**，不支持 POST 或区域化 endpoint。

Q: SignatureNonce 必须是什么格式？  
A: 它必须是 **全局唯一字符串**（通常用 UUID），用于防止重放攻击；重复的 Nonce 会导致请求被拒绝。

Q: 如果我使用 RAM 策略但未正确指定 **Policy Name**，会发生什么？  
A: 策略将无法被创建或识别，因为 **Policy Name** 是在 RAM console 中创建 Custom Policy 时的必填字段。

## 相关 Skill (Related Detail Skills)

- `skills/ess/guide/ess-identity/SKILL.md` — 通过RAM配置细粒度访问策略
- `skills/ess/api/ess-auth/SKILL.md` — 实现API请求签名认证