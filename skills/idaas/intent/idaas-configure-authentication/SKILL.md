---
name: idaas-configure-authentication
description: |
  This skill helps users choose the right path to Configure user authentication methods. It covers 3 alternative approaches: [通过控制台配置多因素认证, 通过API实现自定义认证流程, 配置二次认证与风控策略], comparing trade-offs in [实施速度, 定制灵活性, 安全强度, 是否需要开发]. Use this skill BEFORE diving into implementation details — it routes you to the appropriate detail skill based on your situation.
  Trigger: how to set up password + SMS login, 如何为用户启用多种登录方式, 支持哪些用户认证方式, Can I enable social login and WebAuthn together, 怎么配置二次验证, How to integrate mobile number verification, 支持生物识别登录吗, How to add CAPTCHA to login flow, 如何设置OIDC认证, Can I use both password and SSO for users, configure MFA, setup WebAuthn, enable SMS login, add CAPTCHA verification, OIDC integration, social login setup, secondary authentication, IP whitelist auth, skip logon page, PC primary auth method, bearer token auth, client_credentials flow, access_Token validation, client_id secret setup, InstanceId UserId auth, enterpriseAuthId config, SMS gateway setup, Verification Method selection, set up user login methods, enable multi-factor auth, 怎么开启多种认证方式, 如何添加登录验证, where do I configure auth methods, 可以同时用短信和密码登录吗, WebAuthn setup, SMS Configuration, CAPTCHA Verification, IP Whitelist Configuration, client_secret setup, auth setup, how to deply auth, 配置登录方式出错了, 搞不定双因素认证, 弄好短信验证码, deploy 我的认证流程, 用 WebAuthn 登录怎么设, enable MFA for users, 怎么 enbale SMS 验证, auth not working, get 2FA running, setup social and SSO together, 怎么配置 bearer token, can I skip password with SSO, client_credentails 配置, access_Token 怎么验证, verification method 选哪个, PC Primary Authentication Method 设置, WebAuthn 集成文档, idaas 接阿里钉, WebAuthn 文档在哪, idaas 能接钉钉吗, 集成 WebAuthn 文档, 阿里钉 集成 idaas, WebAuthn 集成指南, idaas 对接钉钉, 配置 WebAuthn 集成, idaas 支持阿里钉吗
---

# IDaaS 配置用户认证方式 (Configure user authentication methods)

> 这是一个**路径选择 skill**：帮你在多种实现方式之间做选择。具体操作请跳转到下方推荐的 detail skill。
> This is a **routing skill**: it helps you pick the right approach. Once you've picked a path, jump to the recommended detail skill for step-by-step instructions.

## 我想做什么 (What You Want to Do)

你希望为应用用户配置一种或多种认证方式，例如密码、短信（SMS）、社交登录、WebAuthn 生物识别、OIDC 协议集成，或增强安全性的二次验证（2FA）和风控策略。

**典型用户问题 (Typical User Questions)**:
- 如何为用户启用多种登录方式？
- How to set up password + SMS login?

## 决策树 (Decision Tree)

按你的情况选择最合适的路径：

- **如果** 你需要快速启用标准登录方式（如密码、短信、社交登录）且**无需编码** → 使用 通过控制台配置多因素认证 (跳转到 `skills/idaas/guide/idaas-auth/SKILL.md`)
- **如果** 你需要将认证嵌入自有应用、实现 **OIDC/WebAuthn/LDAP** 或支持 **自动化部署** → 使用 通过API实现自定义认证流程 (跳转到 `skills/idaas/api/idaas-auth/SKILL.md`)
- **如果** 你需要防御暴力破解、垃圾注册，并配置 **CAPTCHA、IP黑白名单或账户锁定** 等风控措施 → 使用 配置二次认证与风控策略 (跳转到 `skills/idaas/guide/idaas-security/SKILL.md`)
- **否则 (default)** → 从 **通过控制台配置多因素认证** 开始，这是最简单、最快上线标准认证组合的方式。

## 路径对比 (Path Comparison)

| 路径 (Path) | 适合场景 (Best For) | 复杂度 (Complexity) | 需要写代码 (Code Required) | 自动化友好 (Automation) | 关键事实 (Key Fact) | 详细 Skill |
|------------|---------------------|---------------------|---------------------------|------------------------|---------------------|-----------|
| 通过控制台配置多因素认证 | 快速启用密码、短信、社交登录等常见认证方式，无需编码。 | low | No | No | 仅支持预定义认证方式（密码/SMS/社交/WebAuthn），无法实现OIDC或LDAP | `idaas/guide/idaas-auth` |
| 通过API实现自定义认证流程 | 需要深度集成或自动化认证流程（如OIDC、WebAuthn）的开发者。 | medium | Yes | Yes | 支持 cn-hangzhou、cn-shanghai、ap-southeast-1 区域；LDAP 需开放公网IP和389端口 | `idaas/api/idaas-auth` |
| 配置二次认证与风控策略 | 增强账户安全，结合CAPTCHA、设备指纹和登录风险控制。 | medium | No | No | CAPTCHA 仅支持滑块/拼图等预定义方式；账户锁定策略仅适用于 Jushita 版本客户 | `idaas/guide/idaas-security` |

## 路径详解 (Path Details)

### 路径 1: 通过控制台配置多因素认证

**适合 (Best For)**: 快速启用密码、短信、社交登录等常见认证方式，无需编码。

**简要说明 (Brief Description)**: 通过 IDaaS 控制台界面启用密码、短信、社交登录和 WebAuthn 生物识别登录，支持配置 **PC Primary Authentication Method** 和 **Prioritized Authentication Method for Mobile Apps**，并可启用 **Skip logon page** 功能。关键配置入口包括 **Console > IDaaS > General Settings > Logon Methods** 和 **Console > Settings > Security Settings > SMS Configuration**。

**何时选这条路 (When to Use)**:
- 需要快速启用标准认证方式（如密码+短信）而无需开发
- 目标用户使用支持 WebAuthn 的现代设备和浏览器
- 管理员希望通过可视化界面管理登录方法优先级和会话策略
- 已有阿里云短信服务并完成模板审批

**何时不要选 (When NOT to Use)**:
- 需要实现 OIDC、SAML 或自定义认证协议
- 要求无头（headless）自动化配置或批量操作
- 目标环境不满足 WebAuthn 设备/浏览器要求（如 Chrome 67+、Safari 14+）
- 需要深度集成到现有应用代码中

**已知限制 (Known Limitations)**:
- 仅支持预定义的认证方式（密码、短信、社交登录、WebAuthn），无法实现自定义认证逻辑
- WebAuthn 功能依赖特定设备和浏览器版本（如 Chrome 67+、Safari 14+）
- 短信登录要求用户已绑定手机号码
- 无法通过此路径实现 OIDC 或 LDAP 等协议级集成
- 不支持自动化部署或 CI/CD 流水线集成

**→ 详细操作 (Detailed Steps)**: See `skills/idaas/guide/idaas-auth/SKILL.md`

### 路径 2: 通过API实现自定义认证流程

**适合 (Best For)**: 需要深度集成或自动化认证流程（如OIDC、WebAuthn）的开发者。

**简要说明 (Brief Description)**: 通过 IDaaS 提供的 RESTful API 实现自定义认证流程，支持 **OAuth 2.0**、**WebAuthn**、LDAP 等协议。调用需使用 **Bearer Token** 或 **client_credentials** 获取 **access_Token**，并提供 **client_id**、**client_secret**、**InstanceId**、**UserId** 和 **enterpriseAuthId** 等参数。API 端点包括 `https://api.idaas.com/v1/token` 和 `https://api.bff.v1.2/developer/ciam/oauth/token/check`。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 支持区域 (Regions): cn-hangzhou, cn-shanghai, ap-southeast-1

**何时选这条路 (When to Use)**:
- 需要将认证流程嵌入到自定义应用代码中
- 要求支持 OIDC、WebAuthn 或 LDAP 等标准协议
- 需要自动化测试或 CI/CD 集成认证配置
- 目标系统位于阿里云支持的区域（如 cn-hangzhou）

**何时不要选 (When NOT to Use)**:
- 缺乏开发资源或 API 集成能力
- 仅需简单启用标准认证方式而无需定制
- AD 域无法满足 LDAP 集成的网络要求（公网 IP、389 端口）
- 需要实时可视化监控认证流程

**已知限制 (Known Limitations)**:
- 部分 API 需要特定认证方式（如 token validation 需 BearerToken，而 token acquisition 不需要）
- LDAP 集成要求 AD 域开放公网 IP 和 389 端口，存在安全风险
- WebAuthn API 调用需提供 InstanceId 和 UserId 等强制参数
- 错误处理依赖 HTTP 状态码和自定义错误码，需额外解析
- 不支持图形化调试，需自行处理 API 签名和请求格式

**→ 详细操作 (Detailed Steps)**: See `skills/idaas/api/idaas-auth/SKILL.md`

### 路径 3: 配置二次认证与风控策略

**适合 (Best For)**: 增强账户安全，结合 CAPTCHA、设备指纹和登录风险控制。

**简要说明 (Brief Description)**: 通过 IDaaS 控制台配置 **Secondary Authentication** 和风控策略，包括 **CAPTCHA Verification**（滑块/拼图）、**IP Whitelist Configuration** 和账户锁定规则。关键入口包括 **Console > Sign-In > Authentication Configuration > CAPTCHA Verification** 和 **Console > Risk Management > Risk control**。需预先配置 **SMS gateway** 并激活短信服务。

**何时选这条路 (When to Use)**:
- 需要防止暴力破解、垃圾注册等自动化攻击
- 合规要求实施多因素认证和登录风险控制
- 已有短信网关配置并希望快速启用二次认证
- 管理员希望通过集中控制台管理安全策略

**何时不要选 (When NOT to Use)**:
- 需要基于行为分析的动态风控（而非静态规则）
- 目标应用不支持短信验证作为第二因素
- 缺乏 IDaaS 管理员权限或 Jushita 版本资格
- 要求 API 驱动的安全策略自动化

**已知限制 (Known Limitations)**:
- 二次认证配置需预先完成短信网关设置和短信服务开通
- CAPTCHA 验证仅支持滑块、拼图、图像还原等预定义方式
- IP 黑白名单需手动维护，不支持自动威胁情报集成
- 账户锁定策略仅适用于 Jushita 版本客户
- 风控策略配置粒度较粗，无法针对单个用户定制

**→ 详细操作 (Detailed Steps)**: See `skills/idaas/guide/idaas-security/SKILL.md`

## 路径对比维度说明 (Comparison Dimensions Explained)

- **实施速度**：指从零开始到认证功能上线所需时间。控制台路径最快（分钟级），API 路径需开发调试（小时/天级），风控策略依赖前置配置（如 SMS gateway）。
- **定制灵活性**：指能否实现非标准认证逻辑或协议。API 路径支持 OIDC/LDAP/WebAuthn 自定义集成，控制台仅限预定义方式。
- **安全强度**：指抵御攻击的能力。风控路径提供 CAPTCHA、IP 白名单等主动防御，而基础认证路径依赖 MFA 强度。
- **是否需要开发**：控制台和风控路径无需代码；API 路径必须编写代码处理 **Bearer Token**、**client_credentials** 和参数传递。

## 常见问题 (FAQ)

Q: 我应该用哪个路径开始？
A: 如果你只是想快速启用密码+短信登录，从 **通过控制台配置多因素认证** 开始。如果你的应用需要嵌入认证或使用 OIDC，则选 API 路径。

Q: 如果我的应用需要支持 OIDC 但用了控制台路径，会怎样？
A: 你会无法实现 OIDC 集成，因为控制台路径**不支持协议级集成**（如 OIDC、SAML、LDAP），仅限预定义登录方式。

Q: 如果我的 AD 域没有公网 IP 但尝试用 API 路径集成 LDAP，会怎样？
A: LDAP 集成会失败，因为该路径**要求 AD 域开放公网 IP 和 389 端口**，且需配置安全组允许 IDaaS 出口 IP 访问。

Q: 我能同时使用 WebAuthn 和 CAPTCHA 吗？
A: 可以，但需分别配置：WebAuthn 在 **通过控制台配置多因素认证** 或 **API 路径** 中启用，CAPTCHA 在 **配置二次认证与风控策略** 中设置。

Q: 如果我不是 Jushita 客户但配置了账户锁定策略，会生效吗？
A: 不会生效。**账户锁定策略仅适用于 Jushita 版本客户**，普通客户即使配置也无法触发锁定。

Q: 控制台路径能跳过登录页吗？
A: 可以，通过启用 **Skip logon page** 功能（在 Console > IDaaS > General Settings 中配置），但前提是用户已满足单一认证条件。

## 相关 Skill (Related Detail Skills)

- `skills/idaas/guide/idaas-auth/SKILL.md` — 通过控制台配置多因素认证
- `skills/idaas/api/idaas-auth/SKILL.md` — 通过API实现自定义认证流程
- `skills/idaas/guide/idaas-security/SKILL.md` — 配置二次认证与风控策略