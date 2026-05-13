---
name: idaas
description: |
  IDaaS (Identity as a Service) provides comprehensive identity and access management capabilities, including user lifecycle management, authentication, authorization, application integration, security compliance, logging, and more. It supports API-driven automation, console-based operations, and troubleshooting for common issues.
  
  Domains covered:
  - Identity Management: Users, groups, organizations, cloud accounts, roles, custom fields
  - Authentication: Password, SMS, TOTP, WebAuthn, OIDC, SDK integrations
  - Application Management: App creation, templates, SSO, SCIM, event handling
  - Security: MFA, secondary authentication, password policies
  - Access Control: RBAC, ABAC, data permissions, policy server
  - Identity Federation: SAML, OIDC identity providers, federated credentials
  - Logging & Monitoring: Audit logs, behavior analysis, authentication statistics
  - Instance & Resource Management: Licenses, quotas, network endpoints
  - Identity Synchronization: Sync to DingTalk, AD, Entra ID
  - CIAM Setup: Initial configuration of customer identity systems
  - Messaging Integration: SMS and email gateway setup
  - Reporting: User activity reports and analytics
  - Session Management: Single logout (SLO), session termination

  Trigger keywords include both high-level intents (e.g., "how to deploy", "configure auth") and domain-specific terms in Chinese and English.

Trigger: IDaaS, 身份即服务, identity as a service, authentication, 认证, user management, 用户管理, SSO, 单点登录, MFA, 多因素认证, 2FA, 二次认证, API, 接口, SDK, 代码, code, programming, 编程, 控制台, console, dashboard, 管理台, 操作, 界面, 页面, error, 错误, troubleshoot, 排查, FAQ, 问题, 部署, deploy, integrate, 集成, authorize, 授权, sync, 同步, log, 日志, instance, 实例, compliance, 合规, security, 安全, federation, 联合, reporting, 报告
---

# IDaaS Skill

## 我想做什么 (Common User Intents)

- **配置用户认证方式 (Configure user authentication methods)** — Set up password, SMS, TOTP, or social login for users → `skills/idaas/intent/idaas-configure-authentication/SKILL.md` (3 alternative paths)
- **管理应用访问权限 (Manage application access permissions)** — Grant app access to users/groups and configure roles → `skills/idaas/intent/idaas-manage-access/SKILL.md` (3 alternative paths)
- **为应用集成单点登录（SSO） (Integrate SSO for an application)** — Implement OIDC or SAML-based SSO with IDaaS → `skills/idaas/intent/idaas-integrate-application/SKILL.md` (4 alternative paths)
- **排查认证相关问题 (Troubleshoot authentication issues)** — Diagnose SMS failures, login errors, or verification problems → `skills/idaas/intent/idaas-troubleshoot-issues/SKILL.md` (4 alternative paths)

## 平台概述

| 能力领域 | 类型 | 子 Skill | 说明 |
|----------|------|----------|------|
| 身份管理 (Identity Management) | api | idaas-identity | Manage users, groups, organizations, cloud accounts, roles, and custom fields via API |
| 身份管理 (Identity Management) | guide | idaas-identity_management | Perform identity operations in the console (create users, import CSV, manage permissions) |
| 身份管理 (Identity Management) | troubleshooting | idaas-identity_management-troubleshooting | Resolve common identity-related issues and SMS gateway problems |
| 认证 (Authentication) | api | idaas-auth | Authenticate users via OIDC, WebAuthn, or token APIs |
| 认证 (Authentication) | guide | idaas-authentication | Configure login methods, integrate mobile SDKs, set up CAPTCHA and SMS |
| 认证 (Authentication) | troubleshooting | idaas-phone | Troubleshoot phone verification, SMS delivery, and SDK error codes |
| 应用管理 (Application Management) | api | idaas-app | Manage apps via API (templates, SSO, SCIM, event handling, JWT validation) |
| 应用管理 (Application Management) | guide | idaas-application_management | Onboard apps, configure SSO, and manage settings in the console |
| 安全 (Security) | guide | idaas-security | Enable secondary authentication (MFA/2FA) through the console |
| 访问控制 (Access Control) | guide | idaas-access | Configure RBAC, ABAC, data permissions, and policy server rules |
| 身份联合 (Identity Federation) | api | idaas-federation | Manage IdPs, federated credentials, and sync configurations via API |
| 身份联合 (Identity Federation) | guide | idaas-identity_federation | Configure SAML/OIDC federation and SSO in the console |
| 安全与合规 (Security and Compliance) | api | idaas-security_compliance | Change passwords, verify 2FA, update contact info, manage privacy terms |
| 安全与合规 (Security and Compliance) | guide | idaas-security_compliance-guide | Set password policies, account lockout rules, and M2M API security |
| 安全与合规 (Security and Compliance) | troubleshooting | idaas-compliance | Troubleshoot password policy and compliance configuration issues |
| 日志与监控 (Logging and Monitoring) | api | idaas-audit | List event types and access audit trails programmatically |
| 日志与监控 (Logging and Monitoring) | guide | idaas-monitoring | View, search, export, and analyze logs and authentication statistics |
| 实例与资源管理 (Instance and Resource Management) | api | idaas-instance | Manage instances, licenses, quotas, network endpoints, and zones |
| 实例与资源管理 (Instance and Resource Management) | guide | idaas-resource | Configure balance alerts and monitor resource usage |
| 身份同步 (Identity Synchronization) | guide | idaas-sync | Sync identity data (e.g., AD to DingTalk) via the console |
| 身份同步 (Identity Synchronization) | troubleshooting | idaas-identity_synchronization | Resolve sync failures, provisioning errors, and attribute mapping issues |
| 消息集成 (Messaging Integration) | guide | idaas-sms | Configure SMS/email gateways and apply for signatures/templates |
| CIAM 初始化与配置 (CIAM Setup) | api | idaas-iam | Enable/disable app API invocation and manage grant scopes |
| CIAM 初始化与配置 (CIAM Setup) | guide | idaas-ciam_setup | Create CIAM instances, configure apps, and set login methods |
| CIAM 初始化与配置 (CIAM Setup) | troubleshooting | idaas-ciam_setup-troubleshooting | Diagnose API invocation and setup failures |
| 报告 (Reporting) | guide | idaas-reporting | View user activity reports and analytics dashboards |
| 会话与登出管理 (Session and Logout Management) | guide | idaas-session | Configure and initiate single logout (SLO) across applications |

## 意图路由指南

Use this guide to route user queries to the appropriate skill type:

- **高层用户意图（如：怎么部署模型 / how to deploy）** → intent skills (recommended starting point)
- **API/SDK/代码/编程/接口/调用/code/programming/SDK/API** → api skills
- **控制台/操作/console/界面/管理台/dashboard/页面/guide/tutorial/how-to/steps** → guide skills
- **错误/问题/排查/诊断/故障/报错/失败/FAQ/error/troubleshoot/issue** → troubleshooting skills

Domain-specific routing keywords:

- **身份管理 (Identity Management)**: user, 用户, group, 组, organization, 组织, cloud account, 云账号, role, 角色, custom field, 自定义字段, CSV import, 批量导入
- **认证 (Authentication)**: login, 登录, password, 密码, SMS, 短信, TOTP, WebAuthn, 指纹, CAPTCHA, 人机验证, OIDC, SDK, 移动端
- **应用管理 (Application Management)**: application, 应用, SSO, 单点登录, SCIM, template, 模板, event, 事件, JWT, Spring Boot
- **安全 (Security)**: MFA, 2FA, secondary auth, 二次认证, multi-factor
- **访问控制 (Access Control)**: permission, 权限, RBAC, ABAC, policy, 策略, data security, 数据安全, field-level, 字段级
- **身份联合 (Identity Federation)**: SAML, OIDC, IdP, 身份提供商, federation, 联合, metadata, 元数据
- **安全与合规 (Security and Compliance)**: password policy, 密码策略, account lockout, 账户锁定, GDPR, 隐私, privacy, compliance
- **日志与监控 (Logging and Monitoring)**: log, 日志, audit, 审计, behavior, 行为, SLS, 认证统计, failure rate, 失败率
- **实例与资源管理 (Instance and Resource Management)**: instance, 实例, license, 许可证, quota, 配额, VPC endpoint, 网络端点, zone, 区域
- **身份同步 (Identity Synchronization)**: sync, 同步, AD, DingTalk, 钉钉, provisioning, 自动分配, delta sync, 增量同步
- **消息集成 (Messaging Integration)**: SMS gateway, 短信网关, email, 邮件, signature, 签名, template, 模板
- **CIAM 初始化与配置 (CIAM Setup)**: CIAM, quick start, 快速开始, initial setup, 初始化
- **报告 (Reporting)**: report, 报告, analytics, 分析, metrics, 指标, overview, 概览
- **会话与登出管理 (Session and Logout Management)**: session, 会话, logout, 登出, SLO, 单点登出, timeout, 超时

## 通用信息

### API Information
- **Base URL**: `https://idaas.dingtalk.com/api/v1` (may vary by region and instance)
- **Authentication**: Bearer token or client credentials (OAuth 2.0). Tokens are obtained via `/oauth2/token` or console-generated secrets.
- **SDK Installation**: Available for Java, Python, and Node.js. Install via package managers (e.g., `pip install alibabacloud-idaas-sdk`).
- **Environment Variables**: Use `IDAAS_INSTANCE_ID`, `CLIENT_ID`, and `CLIENT_SECRET` for programmatic access.

### Console Access
- **Console URL**: [https://idaas.console.aliyun.com](https://idaas.console.aliyun.com)
- **Login**: Use your Alibaba Cloud account. RAM users require explicit permissions.
- **Navigation**: After login, select your IDaaS instance. Use left-side menu to access domains (Identity, Applications, Security, etc.).
- **Common Patterns**: Most guide skills follow: 1) Navigate to domain → 2) Select resource → 3) Perform action (create/edit/delete) → 4) Confirm/save.

## 常见问题

**Q1: 我应该使用 API 还是控制台？**  
A: Use the **console (guide skills)** for one-off tasks, exploration, or UI-based workflows (e.g., creating a test user). Use **APIs (api skills)** for automation, bulk operations, or integration into applications.

**Q2: 如何获取 API 调用所需的密钥？**  
A: In the console, go to **Application Management > Your App > Client Secrets** to create or view secrets. Ensure the application has API invocation enabled under **CIAM Setup**.

**Q3: 控制台操作需要什么权限？**  
A: You need appropriate RAM policies. For full access, attach the `AliyunIDAASFullAccess` policy. Granular permissions are available per domain (e.g., `idaas:Identity:ManageUser`).

**Q4: 遇到错误时该查哪个技能？**  
A: If you see an error message, use **troubleshooting skills**. Include the exact error code or message. For SMS issues → `idaas-phone`; for sync failures → `idaas-identity_synchronization`.

**Q5: 如何开始集成 SSO 到我的应用？**  
A: Start with the **intent skill** `idaas-integrate-application`. It routes you to either OIDC (developer-focused) or SAML (admin-focused) guides based on your needs.