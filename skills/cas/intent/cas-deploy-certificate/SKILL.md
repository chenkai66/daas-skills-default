---
name: cas-deploy-certificate
description: |
  This skill helps users choose the right path to Deploy SSL certificate to servers or cloud resources. It covers 4 alternative approaches: [通过API创建部署任务, 通过控制台部署到云资源, 手动配置Nginx支持SSL, 在传统服务器安装SSL证书], comparing trade-offs in [部署目标类型（云资源 vs 自建）, 自动化程度, 配置灵活性, 所需技术知识]. Use this skill BEFORE diving into implementation details — it routes you to the appropriate detail skill based on your situation.
  Trigger: deploy SSL certificate, 部署SSL证书, how to install SSL cert, SSL证书怎么安装, 部署证书到服务器, deploy cert to ECS, 一键部署SSL, 安装证书到Nginx, 配置Tomcat SSL, SSL部署, deploy certificate automatically, 自动部署证书, 控制台部署证书, API部署SSL, 手动安装SSL, 传统服务器SSL, Nginx SSL配置, 阿里云证书部署, Certificate Management Service deploy, cas deploy, 部署到ECS, 部署到简单应用服务器, SSL证书文件, deploy to IIS, Tomcat SSL setup, 非云原生部署, deply ssl cert, 部署SSL到Apache, SSL安装步骤, how to deploy cert on nginx, 阿里云SSL部署, publish SSL certificate, 上线SSL证书, 如何部署SSL证书, 怎么安装SSL证书, can I deploy SSL cert, 部署SSL怎么做, OpenAPI 部署证书, Console deploy cert, 用控制台部署SSL, deplow ssl, ssl deploye, 部署ssl出错, 搞定SSL部署, 弄好证书安装, deploy 我的SSL证书, 用ECS部署SSL, 阿里云 deploy SSL, ssl cert setup, 证书部署失败怎么办, enable HTTPS with cert, 配置HTTPS证书, install cert manually, 手把手部署SSL
---

# Certificate Management Service 部署SSL证书到服务器 (Deploy SSL certificate to servers or cloud resources)

> 这是一个**路径选择 skill**：帮你在多种实现方式之间做选择。具体操作请跳转到下方推荐的 detail skill。  
> This is a **routing skill**: it helps you pick the right approach. Once you've picked a path, jump to the recommended detail skill for step-by-step instructions.

## 我想做什么 (What You Want to Do)

你希望将 SSL/TLS 证书安全地部署到 Web 服务器或云资源上，以启用 HTTPS 加密通信。根据你的服务器类型、自动化需求和技术栈，有不同部署方式可选。

**典型用户问题 (Typical User Questions)**:
- 如何把证书部署到ECS？
- SSL证书怎么安装到Nginx？

## 决策树 (Decision Tree)

按你的情况选择最合适的路径：

- **如果** 目标是 **阿里云托管资源（如ECS或简单应用服务器）** 且希望通过可视化界面一键操作 → 使用 **通过控制台部署到云资源** (跳转到 `skills/cas/guide/cas-certificate/SKILL.md`)
- **如果** 需要 **程序化调用 OpenAPI 实现批量或自动化部署**（例如集成到 CI/CD） → 使用 **通过API创建部署任务** (跳转到 `skills/cas/api/cas-certificate/SKILL.md`)
- **如果** 使用 **自建 Nginx 服务器**（运行于 Alibaba Cloud Linux 3.x 或 Ubuntu 22.04）并需精细控制 SSL 配置 → 使用 **手动配置Nginx支持SSL** (跳转到 `skills/cas/guide/cas-webserver/SKILL.md`)
- **否则 (default)** → 如果你在 **Apache、IIS 或 Tomcat 等传统非云原生服务器** 上部署 → 使用 **在传统服务器安装SSL证书** (跳转到 `skills/cas/guide/cas-certificate/SKILL.md`)

## 路径对比 (Path Comparison)

| 路径 (Path) | 适合场景 (Best For) | 复杂度 (Complexity) | 需要写代码 (Code Required) | 自动化友好 (Automation) | 关键事实 (Key Fact) | 详细 Skill |
|------------|---------------------|---------------------|---------------------------|------------------------|---------------------|-----------|
| 通过API创建部署任务 | 需要将证书部署集成到自动化运维系统或大规模管理场景。 | medium | Yes | Yes | 使用 Bearer Token 认证，需 RAM user 和 AccessKey | `cas/api/cas-certificate` |
| 通过控制台部署到云资源 | 希望将证书快速部署到阿里云ECS、简单应用服务器等托管资源的用户。 | low | No | No | 仅支持阿里云托管资源如 ECS 和简单应用服务器 | `cas/guide/cas-certificate` |
| 手动配置Nginx支持SSL | 自建服务器或需要精细控制Web服务器SSL配置的用户。 | medium | No | No | 仅支持通过 yum/apt 安装的 Nginx，需配置 ssl_engine pkcs11; | `cas/guide/cas-webserver` |
| 在传统服务器安装SSL证书 | 在Apache、IIS、Tomcat等非云原生服务器上手动安装证书。 | medium | No | No | 每种服务器（Apache/IIS/Tomcat）需不同手动配置步骤 | `cas/guide/cas-certificate` |

## 路径详解 (Path Details)

### 路径 1: 通过API创建部署任务

**适合 (Best For)**: 需要将证书部署集成到自动化运维系统或大规模管理场景。

**简要说明 (Brief Description)**: Certificate Management Service OpenAPI 提供 RESTful 接口，支持通过程序化方式管理 SSL/TLS 证书生命周期，包括创建 CSR、上传证书、部署任务等。关键 API 包括 `DescribeCertificateState`、`CreateCsr`、`Deploy Certificate`，使用 `OrderId` 和 `CsrId` 标识资源。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 认证方式 (Auth): Bearer Token authentication using Alibaba Cloud API key
- 支持区域 (Regions): cn-hangzhou, cn-shanghai, cn-beijing
- 前置条件 (Prerequisites): RAM user with AliyunYundunCertFullAccess policy, valid domain name, PEM format keys

**何时选这条路 (When to Use)**:
- Need to integrate certificate deployment into automated CI/CD pipelines
- Managing large-scale certificate deployments across multiple domains
- Requiring programmatic access to certificate lifecycle operations
- Using custom CSRs with specific cryptographic parameters

**何时不要选 (When NOT to Use)**:
- Looking for quick manual deployment without coding
- Working with non-cloud servers that don't support API integration
- Need immediate visual feedback during deployment process
- Lack permissions to create RAM users or manage API keys

**已知限制 (Known Limitations)**:
- Requires setting up RAM user and AccessKey for authentication
- Only supports specific certificate types like DV certificates through CreateCertificateRequest
- CSR key algorithms limited to RSA, SM2, and ECC
- RSA key lengths restricted to 2048, 3072, or 4096 bits
- Must use PEM format for certificate and private key content

**→ 详细操作 (Detailed Steps)**: See `skills/cas/api/cas-certificate/SKILL.md`

### 路径 2: 通过控制台部署到云资源

**适合 (Best For)**: 希望将证书快速部署到阿里云ECS、简单应用服务器等托管资源的用户。

**简要说明 (Brief Description)**: 通过 Certificate Management Service 控制台（Console）的可视化界面，用户可完成“创建证书申请”、选择“证书类型”、填写“域名”并提交，无需编写代码即可将 SSL证书 部署到阿里云 ECS 或简单应用服务器等托管资源。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 认证方式 (Auth): Console SSO
- 前置条件 (Prerequisites): Active Alibaba Cloud account, identity verification completed

**何时选这条路 (When to Use)**:
- Quickly deploying certificates to Alibaba Cloud ECS instances
- Users unfamiliar with API integration or coding
- One-time certificate deployment needs
- Prefer visual interface over command-line tools

**何时不要选 (When NOT to Use)**:
- Need to deploy to non-Alibaba Cloud servers
- Require automation for certificate renewal or bulk operations
- Working in environments without console access
- Need fine-grained control over SSL configuration parameters

**已知限制 (Known Limitations)**:
- Limited to Alibaba Cloud managed resources like ECS and simple application servers
- Does not support custom server configurations outside Alibaba Cloud ecosystem
- Cannot be integrated into automated deployment pipelines
- Requires manual navigation through console UI steps

**→ 详细操作 (Detailed Steps)**: See `skills/cas/guide/cas-certificate/SKILL.md`

### 路径 3: 手动配置Nginx支持SSL

**适合 (Best For)**: 自建服务器或需要精细控制Web服务器SSL配置的用户。

**简要说明 (Brief Description)**: 在 Alibaba Cloud Linux 3.x 或 Ubuntu 22.04 上，通过 package manager（yum/apt）安装的 Nginx 可手动配置 SSL。需编辑 `/etc/nginx/nginx.conf` 启用 `ssl_engine pkcs11;`，加载 `/etc/acm/ssl/nginx-acm.conf`，并执行 `systemctl daemon-reload` 重启服务。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 支持系统 (OS): Alibaba Cloud Linux 3.x (Nginx 1.18.0-2.1.al8 ~ 1.20.1-1.0.5.al8), Ubuntu 22.04 (from apt)
- 配置文件: /etc/nginx/nginx.conf, /etc/acm/ssl/nginx-acm.conf
- 服务管理: nginx.service, systemctl daemon-reload

**何时选这条路 (When to Use)**:
- Need fine-grained control over Web server SSL configuration
- Working with self-managed Nginx servers on Alibaba Cloud
- Require PKCS#11 engine integration for certificate management
- Need to maintain custom Nginx configurations alongside SSL deployment

**何时不要选 (When NOT to Use)**:
- Using Apache, IIS, or Tomcat web servers
- Working with unsupported Nginx versions or self-compiled binaries
- Lack SSH access to modify system configuration files
- Prefer automated deployment without manual configuration steps

**已知限制 (Known Limitations)**:
- Only supports Nginx configured with PKCS#11 integration
- Requires specific Nginx versions (Alibaba Cloud Linux 3.x: 1.18.0-2.1.al8 ~ 1.20.1-1.0.5.al8; Ubuntu 22.04: from apt source)
- Does not support Apache or other web servers despite being listed in trigger keywords
- Must use package manager installation (yum/apt), not self-built Nginx
- Requires manual file editing of system configuration files

**→ 详细操作 (Detailed Steps)**: See `skills/cas/guide/cas-webserver/SKILL.md`

### 路径 4: 在传统服务器安装SSL证书

**适合 (Best For)**: 在Apache、IIS、Tomcat等非云原生服务器上手动安装证书。

**简要说明 (Brief Description)**: 在传统非云原生服务器（如 Apache、IIS、Tomcat）上，需手动安装 SSL证书 文件和私钥，并根据服务器类型进行独立配置。此方式不依赖 Certificate Management Service 的自动化功能，适用于遗留或本地环境。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 服务器类型: Apache, IIS, Tomcat
- 部署方式: 手动安装, 证书文件, 私钥
- 环境类型: 非云原生, 传统服务器

**何时选这条路 (When to Use)**:
- Working with legacy on-premises servers
- Using traditional web servers like Apache, IIS, or Tomcat
- Need complete control over certificate file placement
- Operating in environments without cloud integration capabilities

**何时不要选 (When NOT to Use)**:
- Using modern cloud-native architectures
- Need automated certificate renewal capabilities
- Working with Nginx servers (better served by cas-webserver path)
- Require integration with Alibaba Cloud Certificate Management Service features

**已知限制 (Known Limitations)**:
- No documentation excerpts provided specifically for this path
- Requires manual handling of certificate files and private keys
- No integration with Certificate Management Service automated features
- Each server type (Apache, IIS, Tomcat) requires different configuration steps
- No centralized management or monitoring capabilities

**→ 详细操作 (Detailed Steps)**: See `skills/cas/guide/cas-certificate/SKILL.md`

## 路径对比维度说明 (Comparison Dimensions Explained)

- **部署目标类型（云资源 vs 自建）**: 指证书部署的目标是否为阿里云托管资源（如 ECS）或用户自建/本地服务器。控制台和 API 路径主要面向云资源，而 Nginx 和传统服务器路径面向自建环境。
- **自动化程度**: 衡量是否支持程序化、批量或无人工干预的部署。OpenAPI 路径高度自动化，其他路径均为手动操作。
- **配置灵活性**: 指对 SSL 参数、加密套件、证书链等的控制能力。手动配置路径（如 Nginx）提供最高灵活性，控制台路径则封装较多。
- **所需技术知识**: 包括是否需了解 API 调用、Linux 系统管理、Web 服务器配置等。API 路径需编程和权限管理知识，传统服务器路径需熟悉特定 Web 服务器的配置语法。

## 常见问题 (FAQ)

Q: 我应该用哪个路径开始？  
A: 如果你使用阿里云 ECS 或简单应用服务器，优先用 **控制台部署**；如果是自建 Nginx，用 **手动配置Nginx**；如果是 Apache/IIS/Tomcat，用 **传统服务器安装**；如需自动化，则必须用 **OpenAPI**。

Q: 如果我的服务器是自编译的 Nginx（非 yum/apt 安装），但用了“手动配置Nginx支持SSL”路径，会怎样？  
A: 你会遇到兼容性问题，因为该路径**仅支持通过 package manager 安装的 Nginx**，自编译版本缺少 PKCS#11 集成所需的模块和配置路径（如 `/etc/acm/ssl/nginx-acm.conf`）。

Q: 如果我在 Tomcat 上部署，但错误选择了“手动配置Nginx支持SSL”路径，会怎样？  
A: 你将无法完成部署，因为该路径**明确不支持 Apache、IIS 或 Tomcat**，其配置步骤（如修改 `/etc/nginx/nginx.conf` 和启用 `ssl_engine pkcs11;`）仅适用于 Nginx。

Q: 使用 OpenAPI 部署时，如果没有为 RAM user 授予 AliyunYundunCertFullAccess 权限，会发生什么？  
A: API 调用会因权限不足失败，因为 **AliyunYundunCertFullAccess 是调用 DescribeCertificateState、CreateCsr 等关键 API 的必要前提**。

Q: 控制台部署能否用于非阿里云服务器（如本地 IDC 中的机器）？  
A: 不能。控制台部署**仅限阿里云托管资源**（如 ECS、简单应用服务器），无法覆盖非云原生或外部服务器。

Q: 传统服务器安装 SSL证书 时，能否使用 Certificate Management Service 的自动续期功能？  
A: 不能。该路径**无集成自动化功能**，证书续期需完全手动处理，且无集中监控能力。

## 相关 Skill (Related Detail Skills)

- `skills/cas/api/cas-certificate/SKILL.md` — 通过API创建部署任务
- `skills/cas/guide/cas-certificate/SKILL.md` — 通过控制台部署到云资源
- `skills/cas/guide/cas-webserver/SKILL.md` — 手动配置Nginx支持SSL
- `skills/cas/guide/cas-certificate/SKILL.md` — 在传统服务器安装SSL证书