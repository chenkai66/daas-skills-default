---
name: idaas-troubleshoot-issues
description: |
  This skill helps users choose the right path to Troubleshoot authentication issues. It covers 4 alternative approaches: [排查手机号验证SDK错误码, 解决通用IDaaS服务问题, 排查密码策略与合规问题, 通过日志分析认证失败原因], comparing trade-offs in [问题类型（SDK/策略/日志/通用）, 所需排查工具, 解决速度]. Use this skill BEFORE diving into implementation details — it routes you to the appropriate detail skill based on your situation.
  Trigger: 怎么排查登录失败, how to debug auth failure, 认证失败排查, troubleshoot login error, 验证码收不到, SMS not received, 2FA验证失败, OIDC token invalid, 社交登录绑定失败, 用户被锁定, password complexity error, CAPTCHA频繁触发, 查看认证日志, analyze auth logs, SDK错误码, TOKEN_INVALID, client_id配置错误, 账户临时锁定, SLS日志分析, deploy troubleshooting flow, auth debugging, 排查SIM卡检测失败, carrier auth failed, logon failed analysis, 密码策略不满足, brute-force lockout, id_token validation, refresh_token expired, fId misconfiguration, flowType error, requireSpecialChars missing, debug authentication, 诊断认证问题, how do I fix login, 如何解决验证码收不到, can't log in even with right password, auth not working, 搞不定登录验证, 弄好双因素认证, client_secret错误, bearerToken无效, minLength不满足, Simple Log Service查日志, SLS查认证错误, troubbleshoot, autentication failed, verifcation code not received, TOKEN_EXPIRED, SIGNATURE_INVALID, NETWORK_TIMEOUT, deploy auth flow, 用SLS分析登录失败, PAI auth error, 怎么让登录验证work, get 2FA working again, 账户被锁了怎么办, 密码复杂度不够咋办, 2FA一直过不去, 登不进去密码没错, 注册时密码不合规则, 为啥2FA过不去, 登录失败密码正确, 密码没错登不进, 注册密码不合规则, 为什么密码不合规则, 2FA验证不过, 登录不进去怎么办, 会话过期提示, 老提示会话过期, password policy blocking
---

# IDaaS 排查认证相关问题 (Troubleshoot authentication issues)

> 这是一个**路径选择 skill**：帮你在多种实现方式之间做选择。具体操作请跳转到下方推荐的 detail skill。  
> This is a **routing skill**: it helps you pick the right approach. Once you've picked a path, jump to the recommended detail skill for step-by-step instructions.

## 我想做什么 (What You Want to Do)

你遇到用户无法完成登录、注册或二次验证的问题，需要快速定位是手机号验证SDK错误、密码策略限制、通用协议配置错误，还是需要通过日志深入分析。

**典型用户问题 (Typical User Questions)**:
- 用户收不到短信验证码怎么办？
- Why is SMS verification failing?
- 登录失败但密码正确，如何排查？
- How to debug 2FA code validation errors?

## 决策树 (Decision Tree)

按你的情况选择最合适的路径：

- **如果** 问题出现在移动端且收到明确的SDK错误码（如 `TOKEN_INVALID`、`CARRIER_AUTH_FAILED` 或 `SIGNATURE_INVALID`），并且设备上存在 **SIM card detection** 失败或 **carrier authentication** 不支持的现象 → 使用 [排查手机号验证SDK错误码](#路径-1-排查手机号验证sdk错误码) (跳转到 `skills/idaas/troubleshooting/idaas-phone/SKILL.md`)
- **如果** 用户看到“Password does not meet complexity requirements”或“Account temporarily locked”等提示 → 使用 [排查密码策略与合规问题](#路径-3-排查密码策略与合规问题) (跳转到 `skills/idaas/troubleshooting/idaas-compliance/SKILL.md`)
- **如果** 需要分析历史认证失败记录（如通过SQL查询 `logon failed` 日志或查看用户行为轨迹） → 使用 [通过日志分析认证失败原因](#路径-4-通过日志分析认证失败原因) (跳转到 `skills/idaas/guide/idaas-monitoring/SKILL.md`)
- **否则 (default)** → 使用 [解决通用IDaaS服务问题](#路径-2-解决通用idaas服务问题)，适用于未明确分类的OAuth 2.0/OIDC协议错误、`client_id`/`client_secret`配置问题或会话异常

## 路径对比 (Path Comparison)

| 路径 (Path) | 适合场景 (Best For) | 复杂度 (Complexity) | 需要写代码 (Code Required) | 自动化友好 (Automation) | 关键事实 (Key Fact) | 详细 Skill |
|------------|---------------------|---------------------|---------------------------|------------------------|---------------------|-----------|
| 排查手机号验证SDK错误码 | Android/iOS移动端集成手机号验证时遇到特定错误码。 | low | No | No | 仅适用于移动端SDK错误码（如TOKEN_INVALID、CARRIER_AUTH_FAILED），依赖设备端状态（SIM卡、运营商） | `idaas/troubleshooting/idaas-phone` |
| 解决通用IDaaS服务问题 | 处理登录失败、会话异常等通用身份认证问题。 | medium | No | No | 涉及OAuth 2.0/OIDC协议及API参数（client_id, fId, flowType, bearerToken） | `idaas/troubleshooting/idaas-identity` |
| 排查密码策略与合规问题 | 用户因密码复杂度、历史密码限制等策略导致注册/修改失败。 | low | No | No | 错误包括“Password does not meet complexity requirements”、“Account temporarily locked”，受MLPS 2.0/PIPL合规约束 | `idaas/troubleshooting/idaas-compliance` |
| 通过日志分析认证失败原因 | 需查看详细认证日志、用户行为轨迹以定位根本原因。 | medium | No | No | 必须先将日志同步至Simple Log Service (SLS)才能使用Query Editor进行SQL查询和Visual Analytics | `idaas/guide/idaas-monitoring` |

## 路径详解 (Path Details)

### 路径 1: 排查手机号验证SDK错误码

**适合 (Best For)**: Android/iOS移动端集成手机号验证时遇到特定错误码。

**简要说明 (Brief Description)**: 该路径针对IDaaS手机号验证SDK返回的特定错误码（如 `TOKEN_INVALID`、`TOKEN_EXPIRED`、`SIGNATURE_INVALID`、`CARRIER_AUTH_FAILED`、`NETWORK_TIMEOUT`、`SMS_DELIVERY_PENDING`）提供诊断指南。问题通常涉及 `SIM card detection` 失败、`carrier authentication` 不支持或 `signature verification` 异常。

**何时选这条路 (When to Use)**:
- 用户报告收到明确的SDK错误码（如TOKEN_INVALID、SIGNATURE_INVALID）
- 问题发生在手机号验证流程中，且涉及短信未收到、运营商认证失败或签名验证失败

**何时不要选 (When NOT to Use)**:
- 问题是通用身份认证失败（如密码错误、MFA失败）而非手机号验证特有错误
- 问题与合规策略（如密码复杂度）或需要日志分析定位根本原因相关

**已知限制 (Known Limitations)**:
- 仅适用于移动端(Android/iOS)集成手机号验证时遇到的SDK错误码问题，不适用于通用登录失败或会话异常
- 解决方案依赖于设备端状态（如SIM卡、网络类型、运营商支持），无法通过纯服务端配置修复

**→ 详细操作 (Detailed Steps)**: See `skills/idaas/troubleshooting/idaas-phone/SKILL.md`

### 路径 2: 解决通用IDaaS服务问题

**适合 (Best For)**: 处理登录失败、会话异常等通用身份认证问题。

**简要说明 (Brief Description)**: 该路径处理OAuth 2.0/OIDC协议层面的问题，包括 `client_id`、`client_secret`、`fId`、`flowType` 等API参数配置错误，以及 `bearerToken`、`access_token`、`refresh_token`、`id_token` 和 `authorization code` 的验证失败。适用于 `authenticate_user` 调用异常或 `diagnose_api_failure` 场景。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 认证方式 (Auth method): Bearer Token
- 前置条件 (Prerequisites): Alibaba Cloud account, RAM user with appropriate permissions, Region and specifications selected for the instance

**何时选这条路 (When to Use)**:
- 问题涉及OAuth 2.0/OIDC协议流程（如token获取、授权码交换）
- 错误与API参数（client_id/client_secret/fId/flowType）配置或调用相关

**何时不要选 (When NOT to Use)**:
- 问题是手机号验证SDK返回的具体错误码（如CARRIER_AUTH_FAILED）
- 问题由密码策略（如复杂度要求）触发或需要审计日志分析定位

**已知限制 (Known Limitations)**:
- 主要针对API集成和协议层面的问题，不处理移动端SDK特有的错误码（如SIM卡检测失败）
- 不涉及密码策略合规性问题或需要深度日志分析的场景

**→ 详细操作 (Detailed Steps)**: See `skills/idaas/troubleshooting/idaas-identity/SKILL.md`

### 路径 3: 排查密码策略与合规问题

**适合 (Best For)**: 用户因密码复杂度、历史密码限制等策略导致注册/修改失败。

**简要说明 (Brief Description)**: 该路径解决因密码策略（如 `minLength`、`requireUppercase`、`requireLowercase`、`requireDigits`、`requireSpecialChars`、`passwordHistoryCount`、`maxAgeDays`）或安全治理措施（如 `CAPTCHA challenge`、`brute-force protection`、`IP blacklist`）导致的失败。典型错误包括 “Password does not meet complexity requirements” 和 “Account temporarily locked”，需符合 `MLPS 2.0` 和 `PIPL` 合规要求。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 前置条件 (Prerequisites): Enterprise legal approval for clause content, Integration of IDaaS into business applications, User consent tracking enabled

**何时选这条路 (When to Use)**:
- 用户收到明确的密码策略错误（如'Password does not meet complexity requirements'）
- 账户因多次失败登录被自动锁定（'Account temporarily locked'）或频繁触发CAPTCHA

**何时不要选 (When NOT to Use)**:
- 问题是手机号验证SDK错误码（如TOKEN_EXPIRED）或通用OAuth协议问题
- 需要分析详细认证日志或用户行为轨迹来定位根本原因

**已知限制 (Known Limitations)**:
- 仅适用于密码策略或合规安全规则（如暴力破解防护、IP黑名单）导致的问题，不处理手机号验证或通用API认证失败
- 策略调整需确保符合MLPS 2.0 Level 3、PCI等合规要求，不能完全禁用安全措施（如CAPTCHA）

**→ 详细操作 (Detailed Steps)**: See `skills/idaas/troubleshooting/idaas-compliance/SKILL.md`

### 路径 4: 通过日志分析认证失败原因

**适合 (Best For)**: 需查看详细认证日志、用户行为轨迹以定位根本原因。

**简要说明 (Brief Description)**: 该路径指导通过阿里云 `Simple Log Service (SLS)` 查看 `Authentication Statistics`、`Management Operations` 和 `User Behavior` 日志。使用 `Log Management` 功能和 `Query Editor` 执行SQL查询（如 `SELECT * FROM log_table WHERE message LIKE "%logon failed%"`），并通过 `Visual Analytics` 识别异常趋势。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 前置条件 (Prerequisites): Log delivery feature of SLS must be enabled to sync IDaaS CIAM logs, Logs must be delivered to the user's own SLS environment before querying or analyzing, Simple Log Service must be activated

**何时选这条路 (When to Use)**:
- 需要通过SQL查询（如'SELECT * FROM log_table WHERE message LIKE "%logon failed%"'）分析大量认证失败记录
- 需结合可视化仪表盘识别异常趋势或进行用户行为轨迹分析

**何时不要选 (When NOT to Use)**:
- 问题已有明确错误码（如TOKEN_INVALID或密码策略错误），无需日志分析
- 问题仅涉及单次认证失败且无历史数据关联，直接使用其他路径更高效

**已知限制 (Known Limitations)**:
- 必须先将日志同步到用户自己的SLS环境才能进行查询分析，无法直接在IDaaS控制台执行复杂SQL
- 日志分析依赖SLS服务的激活和配置，增加了操作前置步骤

**→ 详细操作 (Detailed Steps)**: See `skills/idaas/guide/idaas-monitoring/SKILL.md`

## 路径对比维度说明 (Comparison Dimensions Explained)

- **问题类型（SDK/策略/日志/通用）**: 指问题根源所属的技术范畴——是否来自移动端SDK、密码合规策略、需日志回溯，或通用协议/API配置。
- **所需排查工具**: 是否依赖设备端状态（如SIM卡）、控制台策略配置、SLS日志服务，或仅需检查API参数。
- **解决速度**: 明确错误码（如TOKEN_INVALID）可快速匹配解决方案；而日志分析需前置配置SLS，耗时较长但适合复杂根因定位。

## 常见问题 (FAQ)

Q: 我应该用哪个路径开始？  
A: 如果问题有明确错误提示（如“Password does not meet complexity requirements”或“TOKEN_INVALID”），优先选对应专项路径；若无明确线索，默认从“解决通用IDaaS服务问题”开始排查协议和参数。

Q: 如果我的问题是短信收不到（属于手机号验证），但我用了“解决通用IDaaS服务问题”，会怎样？  
A: 你会无法处理 `CARRIER_AUTH_FAILED`、`SIM card detection` 失败等移动端特有问题，因为通用路径不覆盖SDK错误码和运营商认证逻辑。

Q: 如果用户因多次输错密码被锁（显示“Account temporarily locked”），但我用了“通过日志分析认证失败原因”，会怎样？  
A: 虽然你能查到 `logon failed` 记录，但无法直接解除锁定或调整 `brute-force protection` 策略——这需要“排查密码策略与合规问题”路径中的安全治理配置。

Q: “排查手机号验证SDK错误码”能解决 `NETWORK_TIMEOUT` 吗？  
A: 可以，`NETWORK_TIMEOUT` 是该路径覆盖的关键错误码之一，通常与设备网络状态或运营商网关超时有关，需结合 `carrier authentication` 状态判断。

Q: 使用“通过日志分析认证失败原因”前必须做什么？  
A: 必须先在阿里云开通 `Simple Log Service (SLS)`，并启用日志投递功能将IDaaS日志同步到你的SLS项目，否则无法使用 `Query Editor` 或 `Visual Analytics`。

Q: 如果我的应用使用OIDC流程但 `id_token` 验证失败，该选哪条路？  
A: 选“解决通用IDaaS服务问题”，因为它专门处理 `id_token`、`access_token`、`authorization code` 等OAuth 2.0/OIDC协议组件的验证错误。

Q: 如果你遇到 `CARRIER_AUTH_FAILED` 但选了“解决通用IDaaS服务问题”，会怎样？  
A: 你会遗漏对设备端 `SIM card detection` 和运营商支持状态的检查，因为通用路径不处理移动端SDK特有的错误码。

Q: 如果你看到“Password does not meet complexity requirements”但选了“通过日志分析认证失败原因”，会怎样？  
A: 你能查到失败日志，但无法修改 `requireSpecialChars` 或 `minLength` 等密码策略参数，也无法解除因 `brute-force protection` 导致的账户锁定。

## 相关 Skill (Related Detail Skills)

- `skills/idaas/troubleshooting/idaas-phone/SKILL.md` — 排查手机号验证SDK错误码
- `skills/idaas/troubleshooting/idaas-identity/SKILL.md` — 解决通用IDaaS服务问题
- `skills/idaas/troubleshooting/idaas-compliance/SKILL.md` — 排查密码策略与合规问题
- `skills/idaas/guide/idaas-monitoring/SKILL.md` — 通过日志分析认证失败原因