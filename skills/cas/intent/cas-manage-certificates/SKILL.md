---
name: cas-manage-certificates
description: |
  This skill helps users choose the right path to Manage private CA and private certificates. It covers 2 alternative approaches: [通过API管理私有CA和证书, 通过控制台管理私有证书], comparing trade-offs in [自动化能力, 适用规模（单次 vs 批量）, 技术门槛, 是否支持客户端证书管理]. Use this skill BEFORE diving into implementation details — it routes you to the appropriate detail skill based on your situation.
  Trigger: manage private CA, manage private certificates, 私有CA管理, 私有证书管理, 如何创建私有CA, Can I issue private certificates via API, 怎么在控制台管理私有证书, 如何吊销私有CA, 私有证书的生命周期如何管理, 是否支持API管理私有CA, create private CA, issue private cert, revoke private CA, CSR management, Certificate Signing Request, 控制台创建CSR, API签发证书, 批量管理证书, 自动化证书管理, deploy PKI system, PKI automation, certificate lifecycle, manage CSR via console, CreateCsr API, DeletePCACert usage, ListCert query, 生成私钥, 组织信息填写, 证书类型选择, 域名配置, Console图形界面, Bearer Token认证, RequestId跟踪, 创建证书申请, setup private CA, configure private certs, 怎么吊销证书, 如何用API发证书, CreateCsr, DeletePCACert, ListCert, PrivateKey, 创建 CSR, 组织信息, privte CA, sertificate, 搞定私有CA, 弄好证书管理, deploy 私有CA, 用API管理certs, console怎么创建CA, 可以 revoke 证书吗
---

# Certificate Management Service 管理私有CA和私有证书 (Manage private CA and private certificates)

> 这是一个**路径选择 skill**：帮你在多种实现方式之间做选择。具体操作请跳转到下方推荐的 detail skill。  
> This is a **routing skill**: it helps you pick the right approach. Once you've picked a path, jump to the recommended detail skill for step-by-step instructions.

## 我想做什么 (What You Want to Do)

你希望在阿里云 Certificate Management Service (CAS) 中创建、签发、查询或吊销私有证书颁发机构（Private CA）及私有证书，包括处理 Certificate Signing Request (CSR) 和私钥（PrivateKey）。

**典型用户问题 (Typical User Questions)**:
- 如何创建私有CA？
- Can I issue private certificates via API?

## 决策树 (Decision Tree)

按你的情况选择最合适的路径：

- **如果** 需要调用 `CreateCsr`、`DeletePCACert` 或 `ListCert` 等 OpenAPI 实现批量或自动化管理 → 使用 通过API管理私有CA和证书 (跳转到 `skills/cas/api/cas-certificate/SKILL.md`)
- **如果** 需要在 CI/CD 流水线中集成证书签发或执行加密/解密/签名/验签等密码学操作 → 使用 通过API管理私有CA和证书 (跳转到 `skills/cas/api/cas-certificate/SKILL.md`)
- **如果** 只需偶尔在图形界面中手动创建单个 CSR 或证书，且不熟悉编程 → 使用 通过控制台管理私有证书 (跳转到 `skills/cas/guide/cas-certificate/SKILL.md`)
- **否则 (default)** → 如果你不确定是否需要自动化，且仅进行一次性操作，优先使用 **通过控制台管理私有证书**，因其无需代码且操作直观。

## 路径对比 (Path Comparison)

| 路径 (Path) | 适合场景 (Best For) | 复杂度 (Complexity) | 需要写代码 (Code Required) | 自动化友好 (Automation) | 关键事实 (Key Fact) | 详细 Skill |
|------------|---------------------|---------------------|---------------------------|------------------------|---------------------|-----------|
| 通过API管理私有CA和证书 | 需要程序化创建、签发或吊销私有CA及客户端证书的企业PKI场景。 | high | Yes | Yes | 支持 `CreateCsr`、`DeletePCACert`、`ListCert` 等 API，需 Bearer Token 认证 | `cas/api/cas-certificate` |
| 通过控制台管理私有证书 | 希望通过图形界面操作私有CA、签发和吊销私有证书的管理员。 | medium | No | No | 提供“创建 CSR”、“生成私钥”、“组织信息”等图形界面操作 | `cas/guide/cas-certificate` |

## 路径详解 (Path Details)

### 路径 1: 通过API管理私有CA和证书

**适合 (Best For)**: 需要程序化创建、签发或吊销私有CA及客户端证书的企业PKI场景。

**简要说明 (Brief Description)**: Certificate Management Service 提供 OpenAPI 用于程序化管理私有CA和私有证书，包括 CSR 创建、证书申请、吊销、加密解密等操作。关键 API 包括 `CreateCsr`（用于生成 Certificate Signing Request）、`DeletePCACert`（吊销私有CA证书）和 `ListCert`（查询证书列表），并支持密码学操作如 `Encrypt`、`Sign` 等。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 认证方式 (Auth method): Bearer Token authentication using Alibaba Cloud API key
- 支持区域 (Regions available): cn-hangzhou, cn-shanghai, cn-beijing
- 前置条件 (Prerequisites): RAM user with AliyunYundunCertFullAccess policy, AccessKey configuration, SDK dependency installation

**何时选这条路 (When to Use)**:
- 需要自动化批量创建和管理私有CA及证书
- 需要集成证书管理到CI/CD流水线
- 需要执行加密/解密/签名/验签等密码学操作
- 需要程序化查询和管理CSR(Certificate Signing Request)

**何时不要选 (When NOT to Use)**:
- 用户不熟悉编程或API调用
- 只需要一次性简单操作不需要自动化
- 没有RAM用户权限配置能力
- 无法处理SDK依赖和环境变量配置

**已知限制 (Known Limitations)**:
- 必须使用RAM用户并配置AliyunYundunCertFullAccess策略才能访问API
- 需要安装特定SDK依赖如com.aliyun:cas20200407和com.aliyun:credentials-java
- API调用需要处理RequestId用于跟踪和故障排除
- 部分操作如CreateCsr要求指定精确的参数如KeySize(2048/3072/4096)和Algorithm(RSA/SM2/ECC)

**→ 详细操作 (Detailed Steps)**: See `skills/cas/api/cas-certificate/SKILL.md`

### 路径 2: 通过控制台管理私有证书

**适合 (Best For)**: 希望通过图形界面操作私有CA、签发和吊销私有证书的管理员。

**简要说明 (Brief Description)**: 通过 Certificate Management Service 控制台图形界面管理私有CA和私有证书，包括“创建 CSR”、“生成私钥”、“组织信息”填写、“证书类型”选择、“域名”配置、“创建证书申请”等步骤，最终“提交”完成证书申请。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 认证方式 (Auth method): Console SSO
- 前置条件 (Prerequisites): An active Alibaba Cloud account with proper permissions, Valid identity verification completed, Access to the Certificate Management Service console

**何时选这条路 (When to Use)**:
- 管理员希望通过图形界面直观地管理私有CA和证书
- 只需要偶尔进行证书管理操作
- 不熟悉编程但熟悉阿里云控制台操作
- 需要快速创建单个CSR或证书而不需要批量处理

**何时不要选 (When NOT to Use)**:
- 需要批量或自动化管理大量证书
- 需要集成到自动化系统或脚本中
- 需要执行API特有的密码学操作如加密/解密/签名/验签
- 需要精确控制CSR参数如KeySize和Algorithm

**已知限制 (Known Limitations)**:
- 不支持自动化操作，每次都需要手动在控制台操作
- 无法集成到CI/CD流水线或自动化脚本中
- 功能可能受限于控制台UI提供的选项，不如API灵活
- 需要完整的身份验证和账户权限才能访问控制台

**→ 详细操作 (Detailed Steps)**: See `skills/cas/guide/cas-certificate/SKILL.md`

## 路径对比维度说明 (Comparison Dimensions Explained)

- **自动化能力**：API 路径支持脚本调用和系统集成，控制台路径仅支持手动点击操作。
- **适用规模（单次 vs 批量）**：控制台适合单次或少量操作；API 可高效处理成百上千的证书请求。
- **技术门槛**：API 路径要求熟悉 SDK、Bearer Token 认证和错误处理（如 RequestId）；控制台只需基本阿里云账号操作能力。
- **是否支持客户端证书管理**：两条路径均支持私有证书管理，但 API 提供更完整的 CSR 生命周期控制（如 `CreateCsr`、`UploadCsr`）和密码学原语（如 `Decrypt`、`Verify`）。

## 常见问题 (FAQ)

Q: 我应该用哪个路径开始？  
A: 如果你只是偶尔创建一个私有证书，且不写代码，从 **控制台** 开始。如果你需要自动化、批量处理或集成到系统中，必须使用 **API**。

Q: 如果我需要精确指定 CSR 的 KeySize 为 4096 并使用 SM2 算法，但用了控制台，会怎样？  
A: 控制台可能不提供对 KeySize 和 Algorithm 的精细控制选项，导致无法满足合规或安全要求；此时必须使用 API 的 `CreateCsr` 接口。

Q: 如果我没有 RAM 用户权限，但尝试使用 API 路径，会怎样？  
A: 即使配置了 AccessKey，若 RAM 用户未绑定 `AliyunYundunCertFullAccess` 策略，所有 API 调用（如 `ListCert`、`DeletePCACert`）将返回权限拒绝错误。

Q: 控制台能否执行加密或签名操作？  
A: 不能。控制台仅支持证书生命周期管理（如创建 CSR、提交申请），而 `Encrypt`、`Sign` 等密码学操作仅在 API 路径中可用。

Q: API 调用失败时如何排查？  
A: 所有 API 响应包含 `RequestId`，可用于联系阿里云技术支持追踪问题；控制台操作则无此类机制，排查依赖 UI 提示。

Q: 能否在控制台中查看所有已签发的私有证书列表？  
A: 可以，但功能有限；若需程序化查询（如按标签过滤或导出），必须使用 `ListCert` API。

Q: 如果你需要批量创建证书但选择了控制台路径，会怎样？  
A: 你将不得不重复手动操作多次，无法自动化，效率低下且容易出错。

Q: 如果你熟悉编程但选择了控制台路径来管理大量证书，会怎样？  
A: 你会浪费开发资源，错过API提供的批量处理和CI/CD集成能力，增加运维负担。

## 相关 Skill (Related Detail Skills)

- `skills/cas/api/cas-certificate/SKILL.md` — 通过API管理私有CA和证书
- `skills/cas/guide/cas-certificate/SKILL.md` — 通过控制台管理私有证书