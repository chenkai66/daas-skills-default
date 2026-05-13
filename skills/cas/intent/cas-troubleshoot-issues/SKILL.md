---
name: cas-troubleshoot-issues
description: |
  This skill helps users choose the right path to Troubleshoot SSL/TLS certificate issues. It covers 3 alternative approaches: [排查证书申请与续订问题, 排查浏览器兼容性与TLS配置问题, 排查网站代理HTTPS冲突], comparing trade-offs in [问题发生阶段（申请 vs 部署 vs 访问）, 涉及组件（证书服务 vs 浏览器 vs 代理）, 错误类型（验证失败 vs 协议不兼容 vs 资源冲突）]. Use this skill BEFORE diving into implementation details — it routes you to the appropriate detail skill based on your situation.
  Trigger: 怎么排查SSL问题, how to troubleshoot SSL, 证书错误, SSL error, HTTPS打不开, Chrome证书警告, 证书申请失败, certificate renewal failed, 域名验证不通过, domain validation failed, IIS部署SSL失败, NET::ERR_CERTIFICATE_TRANSPARENCY_REQUIRED, Website Proxy HTTPS报错, cas certificate issue, SSL troubleshooting, 证书续订后仍过期, deploy SSL certificate, SSL配置错误, ssl_ciphers配置, CSR上传失败, certificate transparency error, Chrome version 53 error, AH00526 syntax error, mod_ssl module missing, http_ssl_module not found, socache_shmcb_module required, Server Name Indication SNI issue, This domain name is already in use, WAF CDN conflict, Anti-DDoS Pro HTTPS, proxy-based protection error, fix SSL certificate, resolve TLS error, 如何解决证书问题, 怎么处理HTTPS错误, 可以修复证书吗, DescribeCertificateState, CreateCsr, CommonName, TLS 1.2 cipher suite, Web Application Firewall (WAF), Anti-DDoS Premium, sssl error, ceritificate issue, HTTPS打不开咋办, 搞定SSL证书, 弄好HTTPS, make SSL work, get HTTPS running, deploy 我的证书, 用WAF部署SSL, 证书过期了怎么办, Chrome提示不安全怎么解决, certificate expired after renew, 证书链不完整, mixed content warning, ceritificate expired, 证书链问题, site mixed content, renewed certificate still expired, incomplete certificate chain, HTTPS mixed content
---

# Certificate Management Service 排查SSL/TLS证书问题 (Troubleshoot SSL/TLS certificate issues)

> 这是一个**路径选择 skill**：帮你在多种实现方式之间做选择。具体操作请跳转到下方推荐的 detail skill。  
> This is a **routing skill**: it helps you pick the right approach. Once you've picked a path, jump to the recommended detail skill for step-by-step instructions.

## 我想做什么 (What You Want to Do)

你遇到了与SSL/TLS证书相关的错误，可能是证书申请失败、浏览器显示安全警告，或启用HTTPS时出现冲突。你需要根据错误的具体表现和发生阶段，选择正确的排查路径。

**典型用户问题 (Typical User Questions)**:
- 网站HTTPS打不开怎么办？
- Chrome提示证书透明度错误怎么解决？
- 证书申请失败如何排查？
- Why does my site show a security warning in Chrome?
- 域名验证一直不通过怎么办？
- 证书续订后仍显示过期？
- IIS部署SSL后无法访问，如何修复？

## 决策树 (Decision Tree)

按你的情况选择最合适的路径：

- **如果** 你遇到 `NET::ERR_CERTIFICATE_TRANSPARENCY_REQUIRED` 错误、Chrome version 53 报警、`AH00526 syntax error`、或需要配置 `TLS 1.2 cipher suite` / `ssl_ciphers` / `mod_ssl module` / `http_ssl_module` / `socache_shmcb_module` / `Server Name Indication (SNI)` → 使用 排查浏览器兼容性与TLS配置问题 (跳转到 `skills/cas/troubleshooting/cas-network/SKILL.md`)
- **如果** 你在调用 `DescribeCertificateState`、使用 `OrderId` 查询状态、生成 `CSR`（含 `CommonName`、`Sans`、`KeySize`、`Algorithm`）或管理 `Domain validated (DV) certificate` 生命周期 → 使用 排查证书申请与续订问题 (跳转到 `skills/cas/troubleshooting/cas-certificate/SKILL.md`)
- **如果** 你尝试启用 `Website Proxy HTTPS` 时收到 “This domain name is already in use” 错误，且域名已接入 `Web Application Firewall (WAF)`、`Anti-DDoS Pro`、`Anti-DDoS Premium` 或 `CDN` → 使用 排查网站代理HTTPS冲突 (跳转到 `skills/cas/troubleshooting/cas-website/SKILL.md`)
- **否则 (default)** → 从 **排查证书申请与续订问题** 开始，因为大多数 SSL 问题 originate from certificate issuance or configuration during the application phase.

## 路径对比 (Path Comparison)

| 路径 (Path) | 适合场景 (Best For) | 复杂度 (Complexity) | 需要写代码 (Code Required) | 自动化友好 (Automation) | 关键事实 (Key Fact) | 详细 Skill |
|------------|---------------------|---------------------|---------------------------|------------------------|---------------------|-----------|
| 排查证书申请与续订问题 | 解决证书生命周期中的通用问题，如申请失败、续订异常、CSR上传错误等。 | medium | Yes | No | Requires RAM user with AliyunYundunCertFullAccess policy for API access | `cas/troubleshooting/cas-certificate` |
| 排查浏览器兼容性与TLS配置问题 | 解决Chrome等浏览器报错、TLS密码套件不兼容、HTTPS绑定失败等问题。 | medium | No | No | Chrome version 53 has known certificate transparency bugs causing NET::ERR_CERTIFICATE_TRANSPARENCY_REQUIRED | `cas/troubleshooting/cas-network` |
| 排查网站代理HTTPS冲突 | 解决启用网站代理HTTPS时因域名已被占用导致的错误。 | low | No | No | Cannot enable Website Proxy HTTPS if domain is already protected by WAF, Anti-DDoS, or CDN | `cas/troubleshooting/cas-website` |

## 路径详解 (Path Details)

### 路径 1: 排查证书申请与续订问题

**适合 (Best For)**: 解决证书生命周期中的通用问题，如申请失败、续订异常、CSR上传错误等。

**简要说明 (Brief Description)**: 此路径聚焦于 Certificate Management Service 的证书生命周期管理能力，包括通过 `CreateCsr` 生成包含 `CommonName` 和 `Sans` 的 CSR，使用 `DescribeCertificateState` 查询基于 `OrderId` 的申请状态，以及上传或管理 `Domain validated (DV) certificate`。适用于需要程序化控制证书申请流程的场景。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 计费 (Billing): 未明确
- 冷启动 (Cold start): 未明确
- 最大模型大小 (Max model size): 未明确
- 支持运行时 (Runtimes): 未明确
- 自定义 Docker (Custom Docker): 未明确
- 自动伸缩 (Auto-scaling): 未明确

**何时选这条路 (When to Use)**:
- User needs to programmatically check certificate application status using OrderId
- User requires custom CSR generation with specific cryptographic parameters (key algorithm, SANs, organization details)
- User needs to manage certificate application orders through API (create/delete/query)
- User wants to upload existing certificates with private keys via API

**何时不要选 (When NOT to Use)**:
- User is troubleshooting browser-specific SSL errors (use cas-network path instead)
- User encounters domain conflicts with existing security services like WAF/CDN (use cas-website path instead)
- User needs to resolve TLS cipher suite compatibility issues with web servers

**已知限制 (Known Limitations)**:
- Only supports domain validated (DV) certificates through CreateCertificateRequest API
- CSR key algorithms limited to RSA, ECC, and SM2 with specific key lengths (2048/3072/4096 for RSA)
- Certificate application deletion only allowed for orders in 'review failed' or 'pending application' status
- Requires RAM user setup with specific permissions (AliyunYundunCertFullAccess policy) for API access
- Java SDK dependency required for programmatic access (com.aliyun:cas20200407 version 1.0.13)

**→ 详细操作 (Detailed Steps)**: See `skills/cas/troubleshooting/cas-certificate/SKILL.md`

### 路径 2: 排查浏览器兼容性与TLS配置问题

**适合 (Best For)**: 解决Chrome等浏览器报错、TLS密码套件不兼容、HTTPS绑定失败等问题。

**简要说明 (Brief Description)**: 此路径处理浏览器和 Web 服务器层面的 SSL/TLS 兼容性问题，包括 Chrome 的 `NET::ERR_CERTIFICATE_TRANSPARENCY_REQUIRED`（尤其在 Chrome version 53）、Apache 的 `AH00526 syntax error`（需启用 `socache_shmcb_module`）、Nginx 的 `http_ssl_module` 缺失，以及 IIS 的 `TLS 1.2 cipher suite` 配置。也涵盖 `Server Name Indication (SNI)` 多站点证书匹配问题。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 计费 (Billing): 未明确
- 冷启动 (Cold start): 未明确
- 最大模型大小 (Max model size): 未明确
- 支持运行时 (Runtimes): 未明确
- 自定义 Docker (Custom Docker): 未明确
- 自动伸缩 (Auto-scaling): 未明确

**何时选这条路 (When to Use)**:
- User encounters browser-specific SSL errors (Chrome NET::ERR_CERTIFICATE_TRANSPARENCY_REQUIRED, Firefox security warnings)
- User needs to configure TLS cipher suites for IIS/Apache/Nginx server compatibility
- User experiences web server restart failures after SSL certificate installation
- User needs to resolve Java client 'unable to find valid certification path' errors
- User has multiple sites sharing same IP/port causing certificate mismatches (requires SNI configuration)

**何时不要选 (When NOT to Use)**:
- User is troubleshooting certificate application/issuance failures (use cas-certificate path instead)
- User encounters 'domain already in use' errors when enabling website proxy HTTPS (use cas-website path instead)
- User needs programmatic certificate lifecycle management via APIs

**已知限制 (Known Limitations)**:
- Chrome version 53 and QQ Browser 9.5.1 have known certificate transparency bugs causing NET::ERR_CERTIFICATE_TRANSPARENCY_REQUIRED errors
- IIS requires specific cipher suite optimization (via ITrusIIS tool or registry file) for Chrome compatibility after SSL installation
- Apache requires socache_shmcb_module enabled to avoid AH00526 syntax errors after SSL certificate installation
- Nginx requires recompilation with --with-http_ssl_module flag if ssl module errors occur
- Firefox may display security warnings due to weak encryption algorithms requiring cipher suite updates

**→ 详细操作 (Detailed Steps)**: See `skills/cas/troubleshooting/cas-network/SKILL.md`

### 路径 3: 排查网站代理HTTPS冲突

**适合 (Best For)**: 解决启用网站代理HTTPS时因域名已被占用导致的错误。

**简要说明 (Brief Description)**: 此路径专门处理 `Website Proxy HTTPS` 功能启用失败的问题，当系统返回 “This domain name is already in use” 时，通常是因为该域名已由 `Web Application Firewall (WAF)`、`Anti-DDoS Pro`、`Anti-DDoS Premium` 或 `CDN` 提供 `proxy-based protection`。此时不应重复启用 HTTPS 代理，而应在原有服务中配置 HTTPS。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 计费 (Billing): 未明确
- 冷启动 (Cold start): 未明确
- 最大模型大小 (Max model size): 未明确
- 支持运行时 (Runtimes): 未明确
- 自定义 Docker (Custom Docker): 未明确
- 自动伸缩 (Auto-scaling): 未明确

**何时选这条路 (When to Use)**:
- User receives 'This domain name is already in use' error when trying to enable Website Proxy HTTPS
- Domain is already fronted by WAF, Anti-DDoS, or CDN services requiring native HTTPS configuration in those services
- User needs to resolve conflicts between Certificate Management Service and existing proxy-based security services

**何时不要选 (When NOT to Use)**:
- User is troubleshooting certificate issuance/application failures (use cas-certificate path instead)
- User encounters browser compatibility or TLS cipher suite issues (use cas-network path instead)
- Domain is not associated with any existing security or acceleration services

**已知限制 (Known Limitations)**:
- Cannot enable Website Proxy HTTPS for domains already using WAF, Anti-DDoS Pro/Premium, or CDN services
- Attempting to enable Website Proxy HTTPS on protected domains creates conflicting proxy layers that compromise security
- Users must configure HTTPS directly within the existing security/acceleration service instead of using Certificate Management Service's Website Proxy HTTPS
- System intentionally blocks redundant proxy setup to preserve security integrity

**→ 详细操作 (Detailed Steps)**: See `skills/cas/troubleshooting/cas-website/SKILL.md`

## 路径对比维度说明 (Comparison Dimensions Explained)

- **问题发生阶段（申请 vs 部署 vs 访问）**: 证书申请阶段的问题（如 CSR 错误、验证失败）属于 `cas-certificate`；部署阶段（如 IIS/Apache 配置）属于 `cas-network`；访问阶段因代理冲突导致的 HTTPS 启用失败属于 `cas-website`。
- **涉及组件（证书服务 vs 浏览器 vs 代理）**: 若错误来自 Certificate Management Service API（如 `DescribeCertificateState`），选 `cas-certificate`；若来自浏览器（如 Chrome 的 `NET::ERR_CERTIFICATE_TRANSPARENCY_REQUIRED`），选 `cas-network`；若来自 Alibaba Cloud 代理服务（如 WAF/CDN），选 `cas-website`。
- **错误类型（验证失败 vs 协议不兼容 vs 资源冲突）**: 域名验证失败是 `cas-certificate` 的典型问题；TLS 协议或密码套件不兼容属于 `cas-network`；“域名已被占用”这类资源冲突属于 `cas-website`。

## 常见问题 (FAQ)

Q: 我应该用哪个路径开始？  
A: 如果不确定，先检查是否在证书申请/续订过程中出错（如订单状态异常、CSR 上传失败），优先尝试 **排查证书申请与续订问题**。若已成功获取证书但网站无法访问，则转向 **排查浏览器兼容性与TLS配置问题**。

Q: 如果我的域名已接入 CDN，但尝试启用 Website Proxy HTTPS，会怎样？  
A: 你会收到 “This domain name is already in use” 错误，因为 CDN 已提供 `proxy-based protection`，重复启用 `HTTPS proxy feature` 会导致 `conflicting proxy layers`，系统会主动阻止此操作。

Q: 如果我在 IIS 上部署 SSL 后网站无法访问，但选了 cas-certificate 路径，会怎样？  
A: 你会浪费时间排查证书申请状态（如 `DescribeCertificateState`），而实际问题是 IIS 缺少 `TLS 1.2 cipher suite` 优化或未正确配置，应使用 `cas-network` 路径处理 `mod_ssl module` 或 `ssl_ciphers` 相关问题。

Q: 如果我用 Chrome version 53 访问 HTTPS 网站看到 NET::ERR_CERTIFICATE_TRANSPARENCY_REQUIRED，但选了 cas-website 路径，能解决问题吗？  
A: 不能。该错误是浏览器兼容性问题，与 `Website Proxy HTTPS` 或 `WAF/CDN` 无关。应使用 `cas-network` 路径，可能需更新证书或调整服务器 TLS 配置。

Q: CSR 中的 KeySize 或 Algorithm 不符合要求，会导致什么后果？  
A: 证书申请会失败，因为 `cas-certificate` 路径仅支持 RSA（2048/3072/4096）、ECC 和 SM2 算法。若使用其他参数，`CreateCsr` 会拒绝生成有效 CSR。

Q: 多个网站共用一个 IP 地址时，为什么会出现证书错误？  
A: 因为缺少 `Server Name Indication (SNI)` 支持，浏览器无法正确匹配证书。这属于 `cas-network` 路径的典型场景，需在 Web 服务器（如 Nginx/Apache）中启用 SNI。

Q: 如果我遇到浏览器证书错误，但选了 cas-certificate 路径，会怎样？  
A: 你会排查证书申请状态或 CSR 参数，但实际问题是浏览器与服务器 TLS 配置不兼容（如 Chrome version 53 的证书透明度 bug），应改用 cas-network 路径。

Q: 如果我的域名已由 WAF 保护，但尝试通过 cas-certificate 路径管理证书，会怎样？  
A: 你能成功申请证书，但无法通过 Certificate Management Service 的 Website Proxy HTTPS 功能启用 HTTPS，因为 WAF 已提供代理层；应使用 cas-website 路径在 WAF 中配置 HTTPS。

## 相关 Skill (Related Detail Skills)

- `skills/cas/troubleshooting/cas-certificate/SKILL.md` — 排查证书申请与续订问题
- `skills/cas/troubleshooting/cas-network/SKILL.md` — 排查浏览器兼容性与TLS配置问题
- `skills/cas/troubleshooting/cas-website/SKILL.md` — 排查网站代理HTTPS冲突