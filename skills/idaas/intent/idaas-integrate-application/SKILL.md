---
name: idaas-integrate-application
description: |
  This skill helps users choose the right path to Integrate SSO for an application. It covers 4 alternative approaches: [通过控制台配置预集成应用SSO, 集成自研Java应用SSO（Spring Boot示例）, 通过API配置身份联合与元数据, 通过OIDC/SCIM API实现完整SSO+同步], comparing trade-offs in [集成速度, 协议支持（OIDC/SAML）, 是否含用户同步, 自动化程度]. Use this skill BEFORE diving into implementation details — it routes you to the appropriate detail skill based on your situation.
  Trigger: 怎么接入SSO, how to integrate SSO, 配置单点登录, SSO integration, OIDC SSO, SAML SSO, 集成企业微信SSO, 钉钉SSO配置, Spring Boot SSO, SCIM同步, JIT provisioning, SSO with user sync, automate SSO setup, identity federation API, Application Marketplace, Configure Common Applications, Enable Single Sign-On, 应用模板, authorization code flow, client_id, redirect_uri, scope=openid email profile, CreateApplicationFederatedCredential, Identity Provider, SAML 2.0 SSO, FederatedCredentialProviderId, Bearer Token, Metadata URL, Address Book Events, JWT signature verification, event callback, deploy SSO, SSO implementation, set up SSO, enable SSO, connect app to SSO, 怎么配置SSO, 如何集成单点登录, can I add SSO, SSO搞定了吗, 弄好SSO, make SSO work, get SSO running, SSO typo, singel sign on, sso integraton, OIDC login, SAML federation, SCIM 2.0, 用Spring Boot接SSO, IDaaS SSO怎么配, SSO metadata url, federated credential, jwt verify, SSO回调地址, SSO scope设置, 支持samal协议, samal协议支持, 是否支持samal, samal协议吗, 支持SAML协议吗, 支持saml协议, saml协议支持, 是否支持saml, saml协议吗, 现成的SpringBoot例子, SpringBoot例子, IDaaS替代Auth0, 替代Auth0, 自动同步用户信息
---

# IDaaS 为应用集成单点登录（SSO） (Integrate SSO for an application)

> 这是一个**路径选择 skill**：帮你在多种实现方式之间做选择。具体操作请跳转到下方推荐的 detail skill。  
> This is a **routing skill**: it helps you pick the right approach. Once you've picked a path, jump to the recommended detail skill for step-by-step instructions.

## 我想做什么 (What You Want to Do)

你希望将一个应用（无论是标准SaaS还是自研系统）接入IDaaS，实现单点登录（SSO），可能还包含用户自动同步（JIT provisioning）或自动化配置需求。

**典型用户问题 (Typical User Questions)**:
- 如何为我的应用接入IDaaS的SSO？
- How to implement OIDC-based SSO with IDaaS?
- 支持SAML吗？
- Can I use SCIM for user provisioning with SSO?

## 决策树 (Decision Tree)

按你的情况选择最合适的路径：

- **如果** 你要集成的应用是钉钉、企业微信等且出现在IDaaS的**Application Marketplace**中 → 使用 **通过控制台配置预集成应用SSO** (跳转到 `skills/idaas/guide/idaas-app/SKILL.md`)
- **如果** 你的应用是**自研Java/Spring Boot**应用，且只需实现OIDC SSO（无需用户同步） → 使用 **集成自研Java应用SSO（Spring Boot示例）** (跳转到 `skills/idaas/guide/idaas-app/SKILL.md`)
- **如果** 你需要通过程序化方式管理**Identity Provider**配置、处理**SAML 2.0 SSO**元数据（如Metadata URL）或调用**CreateApplicationFederatedCredential** API → 使用 **通过API配置身份联合与元数据** (跳转到 `skills/idaas/api/idaas-federation/SKILL.md`)
- **否则（默认）** → 如果你需要在SSO登录时自动创建/更新用户账号（即**JIT provisioning**），并且能提供HTTPS **event callback**端点处理**Address Book Events**，则使用 **通过OIDC/SCIM API实现完整SSO+同步**

## 路径对比 (Path Comparison)

| 路径 (Path) | 适合场景 (Best For) | 复杂度 (Complexity) | 需要写代码 (Code Required) | 自动化友好 (Automation) | 关键事实 (Key Fact) | 详细 Skill |
|------------|---------------------|---------------------|---------------------------|------------------------|---------------------|-----------|
| 通过控制台配置预集成应用SSO | 使用IDaaS内置模板快速配置常见SaaS应用（如钉钉、企业微信）的SSO。 | low | No | No | 仅支持预集成应用模板，无代码配置 | `idaas/guide/idaas-app` |
| 集成自研Java应用SSO（Spring Boot示例） | 开发者需将自研Java应用接入IDaaS OIDC SSO，有参考代码。 | medium | Yes | No | 仅提供Java/Spring Boot示例，需配置client_id和redirect_uri | `idaas/guide/idaas-app` |
| 通过API配置身份联合与元数据 | 需要自动化创建/更新身份提供商（IdP）配置或处理SAML元数据。 | high | Yes | Yes | 支持SAML 2.0 SSO和OIDC，需使用Bearer Token调用CreateApplicationFederatedCredential | `idaas/api/idaas-federation` |
| 通过OIDC/SCIM API实现完整SSO+同步 | 同时需要SSO登录和用户/组自动同步（JIT provisioning）的企业集成。 | high | Yes | Yes | 需实现SCIM 2.0接口和JWT signature verification，接收Address Book Events | `idaas/api/idaas-app` |

## 路径详解 (Path Details)

### 路径 1: 通过控制台配置预集成应用SSO

**适合 (Best For)**: 使用IDaaS内置模板快速配置常见SaaS应用（如钉钉、企业微信）的SSO。

**简要说明 (Brief Description)**: 通过IDaaS控制台的**Application Marketplace**，选择目标应用并点击**Configure Common Applications**，然后**Enable Single Sign-On**即可完成配置。全程无需编码，依赖IDaaS提供的**应用模板**。

**何时选这条路 (When to Use)**:
- 需要快速为钉钉、企业微信等常见SaaS应用配置SSO
- 没有开发资源或不想编写代码
- 应用已在IDaaS应用市场中提供模板

**何时不要选 (When NOT to Use)**:
- 需要集成自研应用
- 需要自动化或批量配置SSO
- 应用不在IDaaS预集成模板列表中

**已知限制 (Known Limitations)**:
- 仅支持IDaaS内置的应用模板，无法用于自研应用
- 不支持自动化配置，必须通过控制台手动操作
- 仅适用于预集成的常见SaaS应用（如钉钉、企业微信）

**→ 详细操作 (Detailed Steps)**: See `skills/idaas/guide/idaas-app/SKILL.md`

### 路径 2: 集成自研Java应用SSO（Spring Boot示例）

**适合 (Best For)**: 开发者需将自研Java应用接入IDaaS OIDC SSO，有参考代码。

**简要说明 (Brief Description)**: 基于**OIDC**协议，使用**authorization code flow**实现SSO。需在Spring Boot应用中配置**client_id**、**redirect_uri**，并请求**scope=openid email profile**以获取用户信息。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 支持运行时 (Runtimes): Java, Spring Boot
- auth_method: Bearer Token

**何时选这条路 (When to Use)**:
- 正在开发基于Java/Spring Boot的自研应用
- 需要通过OIDC标准协议实现SSO
- 有开发资源可以集成认证逻辑

**何时不要选 (When NOT to Use)**:
- 应用不是Java技术栈
- 需要同时实现用户自动同步（JIT provisioning）
- 希望完全无代码配置

**已知限制 (Known Limitations)**:
- 仅提供Java/Spring Boot示例，其他语言需自行适配
- 需要开发者理解OIDC授权码流程
- 必须配置有效的redirect_uri
- 不支持自动化部署，需手动集成代码

**→ 详细操作 (Detailed Steps)**: See `skills/idaas/guide/idaas-app/SKILL.md`

### 路径 3: 通过API配置身份联合与元数据

**适合 (Best For)**: 需要自动化创建/更新身份提供商（IdP）配置或处理SAML元数据。

**简要说明 (Brief Description)**: 通过调用**CreateApplicationFederatedCredential**等API，以编程方式配置**Identity Provider**。支持**SAML 2.0 SSO**，可传入**Metadata URL**进行联合身份配置，认证使用**Bearer Token**。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- regions_available: cn-hangzhou, cn-shanghai, cn-beijing
- auth_method: Bearer Token
- prerequisites: InstanceId, ApplicationId, FederatedCredentialProviderId

**何时选这条路 (When to Use)**:
- 需要自动化创建/更新身份提供商(IdP)配置
- 需要处理SAML元数据文件或URL
- 正在构建CI/CD流水线集成身份联合配置

**何时不要选 (When NOT to Use)**:
- 只需要简单配置一个预集成应用
- 没有API调用能力或开发资源
- 只需要基本SSO而不需要身份联合高级功能

**已知限制 (Known Limitations)**:
- 必须通过API调用，无控制台UI支持
- 需要预先获取InstanceId、ApplicationId等参数
- 仅支持同步调用模式，无异步作业支持（除状态检查外）
- 要求对SAML/OIDC协议有深入理解

**→ 详细操作 (Detailed Steps)**: See `skills/idaas/api/idaas-federation/SKILL.md`

### 路径 4: 通过OIDC/SCIM API实现完整SSO+同步

**适合 (Best For)**: 同时需要SSO登录和用户/组自动同步（JIT provisioning）的企业集成。

**简要说明 (Brief Description)**: 结合**OIDC**实现登录，并通过**SCIM 2.0**实现用户同步。需暴露HTTPS **event callback**端点接收**Address Book Events**，并对事件数据进行**JWT signature verification**（可能还需解密）。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- supported_runtimes: Java
- regions_available: cn-hangzhou, cn-shanghai, cn-beijing
- auth_method: Bearer Token
- prerequisites: Exposed HTTPS endpoint for event callbacks, JWT signature verification capability, SCIM 2.0 compliance

**何时选这条路 (When to Use)**:
- 需要同时实现SSO登录和用户/组自动同步
- 企业要求JIT provisioning（即时用户供应）
- 有开发资源实现完整的身份生命周期管理

**何时不要选 (When NOT to Use)**:
- 只需要基本SSO功能而不需要用户同步
- 应用无法暴露公网HTTPS回调端点
- 没有资源实现SCIM 2.0接口或JWT验证

**已知限制 (Known Limitations)**:
- 必须实现HTTPS回调端点接收通讯录事件
- 需要处理JWT签名验证和可选的数据解密
- 仅提供Java示例，其他语言需自行实现
- SCIM同步需要应用端支持SCIM 2.0标准

**→ 详细操作 (Detailed Steps)**: See `skills/idaas/api/idaas-app/SKILL.md`

## 路径对比维度说明 (Comparison Dimensions Explained)

- **集成速度**：指从开始到SSO可用所需的时间。控制台模板最快（分钟级），API路径需开发调试（小时至天级）。
- **协议支持（OIDC/SAML）**：OIDC适用于现代Web/API应用；SAML 2.0 SSO多用于传统企业应用。路径3明确支持SAML，其他主要基于OIDC。
- **是否含用户同步**：仅路径4通过SCIM 2.0支持JIT provisioning，其余路径仅处理认证，不处理用户生命周期。
- **自动化程度**：路径3和4可通过代码/CI/CD自动化；路径1和2需人工操作或手动集成。

## 常见问题 (FAQ)

Q: 我应该用哪个路径开始？  
A: 如果你的应用是钉钉、企业微信等标准SaaS，从路径1开始；如果是自研Java应用且只需登录，选路径2；若需用户自动同步，选路径4；若需批量管理IdP或处理SAML，选路径3。

Q: 如果我的应用是自研的但不是Java，却用了“集成自研Java应用SSO”路径，会怎样？  
A: 你会缺少可用的代码示例，需自行将OIDC逻辑适配到其他语言，且文档不提供支持，增加开发风险。

Q: 如果我需要用户自动同步（JIT provisioning），但选了“通过控制台配置预集成应用SSO”，会怎样？  
A: 你只能实现登录，无法在用户首次登录时自动创建账号，因为该路径不支持SCIM或事件回调机制。

Q: “通过API配置身份联合与元数据”能否用于钉钉这类预集成应用？  
A: 技术上可行，但没必要——预集成应用已有控制台模板（路径1），用API反而增加复杂度且无额外收益。

Q: 我的应用无法暴露公网HTTPS端点，还能用路径4（OIDC/SCIM）吗？  
A: 不能。路径4强制要求**event callback**端点可被IDaaS访问以接收**Address Book Events**，否则无法实现JIT provisioning。

Q: 路径3中的FederatedCredentialProviderId是什么？从哪里获取？  
A: 它是身份提供商的唯一标识，需在调用**CreateApplicationFederatedCredential**前通过IDaaS管理接口创建或查询获得，属于高级配置参数。

## 相关 Skill (Related Detail Skills)

- `skills/idaas/guide/idaas-app/SKILL.md` — 通过控制台配置预集成应用SSO
- `skills/idaas/guide/idaas-app/SKILL.md` — 集成自研Java应用SSO（Spring Boot示例）
- `skills/idaas/api/idaas-federation/SKILL.md` — 通过API配置身份联合与元数据
- `skills/idaas/api/idaas-app/SKILL.md` — 通过OIDC/SCIM API实现完整SSO+同步