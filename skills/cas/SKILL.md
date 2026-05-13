---
name: cas
description: |
  Certificate Management Service (CAS) provides end-to-end management of SSL/TLS certificates, including application, issuance, deployment, renewal, revocation, and monitoring. It also supports private CA management, client certificates, cryptographic operations, and integration with web servers and cloud resources. The service includes three skill types: **api** for programmatic access via SDKs or REST APIs, **guide** for console-based workflows and server configuration tutorials, and **troubleshooting** for diagnosing errors, failures, and security warnings.
  
  Domains covered:
  - **证书管理 (Certificate Management)**: Full lifecycle of public and private certificates.
  - **网络安全 (Network Security)**: Browser compatibility, TLS configuration, certificate transparency.
  - **网站代理安全 (Website Proxy Security)**: HTTPS proxy setup and domain conflicts.
  - **应用部署 (Application Deployment)**: Deploying Django apps with Nginx/uWSGI.
  - **Web服务器配置 (Web Server Configuration)**: Configuring Nginx/Apache for SSL.
  - **证书监控 (Certificate Monitoring)**: Expiration alerts and domain monitoring.

  Trigger: Certificate Management Service, CAS, 证书服务, SSL证书, TLS证书, HTTPS证书, certificate, SSL, TLS, HTTPS, API, SDK, 代码, code, 编程, programming, 调用, 接口, 控制台, console, 操作, 管理台, dashboard, 页面, 界面, 问题, error, 错误, troubleshoot, FAQ, 排查, 诊断, 部署, deploy, 申请, apply, 吊销, revoke, 续订, renew, 私有CA, private CA, CSR, 域名验证, domain validation, 一键HTTPS, one-click HTTPS, 证书监控, certificate monitoring
---

# Certificate Management Service Skill

## 我想做什么 (Common User Intents)

- **申请SSL/TLS证书 (Apply for an SSL/TLS certificate)** — Apply for public or private certificates via API or console → `skills/cas/intent/cas-apply-certificate/SKILL.md` (2 alternative paths)
- **部署SSL证书到服务器 (Deploy SSL certificate to servers or cloud resources)** — Deploy certificates to ECS, Nginx, IIS, or other cloud resources → `skills/cas/intent/cas-deploy-certificate/SKILL.md` (4 alternative paths)
- **排查SSL/TLS证书问题 (Troubleshoot SSL/TLS certificate issues)** — Diagnose browser errors, activation failures, or deployment issues → `skills/cas/intent/cas-troubleshoot-issues/SKILL.md` (3 alternative paths)
- **管理私有CA和私有证书 (Manage private CA and private certificates)** — Create and manage private CAs and issue internal certificates → `skills/cas/intent/cas-manage-certificates/SKILL.md` (2 alternative paths)

## 平台概述

| 能力领域 | 类型 | 子 Skill | 说明 |
|----------|------|----------|------|
| 证书管理 (Certificate Management) | api | cas-certificate | Manage certificates programmatically: apply, deploy, renew, revoke, CSR, CA, client certs, quotas, crypto ops |
| 证书管理 (Certificate Management) | guide | cas-certificate_management | Console workflows for certificate lifecycle, installation, private CA, one-click HTTPS |
| 证书管理 (Certificate Management) | troubleshooting | cas-certificate_management-troubleshooting | Resolve common errors: activation failure, CSR upload, renewal, expired certs, wrong type |
| 网络安全 (Network Security) | guide | cas-network | Verify certificates in browser, configure HTTPS/TLS, manage service-linked roles |
| 网络安全 (Network Security) | troubleshooting | cas-network_security | Fix Chrome errors, IIS SSL issues, certificate transparency, cipher suites |
| 网站代理安全 (Website Proxy Security) | troubleshooting | cas-website | Resolve "domain already in use" when enabling website proxy HTTPS |
| 应用部署 (Application Deployment) | guide | cas-app | Step-by-step guide to deploy Django apps using Nginx and uWSGI |
| Web服务器配置 (Web Server Configuration) | guide | cas-webserver | Configure Nginx to support SSL certificate deployment |
| 证书监控 (Certificate Monitoring) | guide | cas-monitoring | Set up domain and certificate expiration alerts and notifications |

## 意图路由指南

Route user queries based on **intent**, **skill type**, and **keywords**:

- **高层用户意图（如：怎么部署模型 / how to deploy）** → **Intent skills** (recommended starting point for goal-oriented users)
- **API/SDK/代码/编程/code/programming/调用/接口** → **api** skills
- **控制台/console/操作/界面/管理台/dashboard/页面/指南/教程/如何/配置** → **guide** skills
- **问题/error/错误/troubleshoot/FAQ/排查/诊断/故障/报错/失败** → **troubleshooting** skills

Domain-specific routing keywords:

- **证书管理 (Certificate Management)**: certificate, SSL, TLS, HTTPS, apply, renew, revoke, CSR, private CA, client certificate, quota, crypto, lifecycle
- **网络安全 (Network Security)**: browser, Chrome, IIS, cipher suite, certificate transparency, TLS config, HTTPS binding, verify certificate
- **网站代理安全 (Website Proxy Security)**: website proxy, HTTPS proxy, domain in use
- **应用部署 (Application Deployment)**: Django, uWSGI, deploy app, web application, project setup
- **Web服务器配置 (Web Server Configuration)**: Nginx, Apache, web server, SSL config, server setup
- **证书监控 (Certificate Monitoring)**: monitoring, alert, notification, expiration, domain expiry, certificate expiry

## 通用信息

### API Access (for api skills)
- **Base URL**: `https://cas.aliyuncs.com` (REST API)
- **Authentication**: Use AccessKey ID and AccessKey Secret via [Alibaba Cloud SDKs](https://github.com/aliyun)
- **SDK Installation**: Install via package manager (e.g., `pip install aliyun-python-sdk-cas` for Python)
- **Environment Variables**: Set `ALIBABA_CLOUD_ACCESS_KEY_ID` and `ALIBABA_CLOUD_ACCESS_KEY_SECRET`

### Console Access (for guide skills)
- **Console URL**: [https://cas.console.aliyun.com](https://cas.console.aliyun.com)
- **Login**: Use your Alibaba Cloud account credentials
- **Navigation**: Main sections include *Certificates*, *Private CA*, *Monitoring*, *Deployments*, and *Statistics*
- **Permissions**: Ensure your RAM user has `cas:*` permissions or appropriate fine-grained policies

## 常见问题

**Q1: 我应该使用 API 还是控制台来管理证书？**  
A: Use the **console** for one-off tasks, visual workflows, or initial setup. Use the **API/SDK** for automation, bulk operations, or integration into CI/CD pipelines.

**Q2: 如何获取 API 调用所需的凭证？**  
A: Go to the [Alibaba Cloud RAM Console](https://ram.console.aliyun.com/users), create or select a user, and generate an AccessKey pair. Assign the `AliyunCASFullAccess` policy or custom permissions.

**Q3: 控制台无法访问或功能缺失怎么办？**  
A: Verify your account has activated Certificate Management Service and that your RAM user has sufficient permissions. Some features (e.g., Private CA) may require region-specific enablement.

**Q4: 证书申请失败，但不知道原因？**  
A: Check the **troubleshooting** skill for common issues like domain validation failure, missing base domains in CSR, or unsupported certificate types. Also review email/SMS notifications from the CA.

**Q5: 部署证书后浏览器仍提示不安全？**  
A: This is often a **network security** issue. Verify the full certificate chain is installed, check TLS cipher compatibility (especially for IIS), and ensure no mixed content is loaded over HTTP.