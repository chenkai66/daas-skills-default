---
name: cas-apply-certificate
description: |
  This skill helps users choose the right path to Apply for an SSL/TLS certificate. It covers 2 alternative approaches: [通过API申请证书, 通过控制台申请证书], comparing trade-offs in [自动化能力, 操作复杂度, 是否需要编码, 适合单次 vs 批量操作]. Use this skill BEFORE diving into implementation details — it routes you to the appropriate detail skill based on your situation.
  Trigger: apply for SSL certificate, 申请SSL证书, how to get HTTPS cert, 怎么在阿里云上申请HTTPS证书, Can I apply for an SSL certificate via API, 控制台怎么申请DV证书, 如何用CSR申请证书, SSL证书申请流程是什么, 是否支持通过API批量申请证书, 申请证书需要哪些步骤, create SSL cert, 阿里云证书申请, DV证书申请, CSR-based certificate, programmatic certificate request, automated cert renewal, GUI certificate wizard, 创建证书申请, 证书类型, 域名, 有效期, 创建 CSR, 组织名称, 部门, 城市, CreateCertificateRequest, CreateCertificateWithCsrRequest, DescribeCertificateState, RAM user, AliyunYundunCertFullAccess, AccessKey, OrderId, ValidateType
---

# Certificate Management Service 申请SSL/TLS证书 (Apply for an SSL/TLS certificate)

> 这是一个**路径选择 skill**：帮你在多种实现方式之间做选择。具体操作请跳转到下方推荐的 detail skill。  
> This is a **routing skill**: it helps you pick the right approach. Once you've picked a path, jump to the recommended detail skill for step-by-step instructions.

## 我想做什么 (What You Want to Do)

你希望在阿里云 Certificate Management Service (CAS) 上申请一个 SSL/TLS 证书，用于启用 HTTPS 加密。你可以选择通过图形化控制台手动操作，或通过 OpenAPI 实现程序化申请。

**典型用户问题 (Typical User Questions)**:
- 如何申请SSL证书？
- Can I apply for an SSL certificate via API?

## 决策树 (Decision Tree)

按你的情况选择最合适的路径：

- **如果** 你需要通过脚本、CI/CD 流水线或 Terraform 自动化申请证书 → 使用 **通过API申请证书** (跳转到 `skills/cas/api/cas-certificate/SKILL.md`)
- **如果** 你使用 `CreateCertificateRequest` 或 `CreateCertificateWithCsrRequest` API 并需监控状态（如调用 `DescribeCertificateState`）→ 使用 **通过API申请证书** (跳转到 `skills/cas/api/cas-certificate/SKILL.md`)
- **如果** 你是首次申请证书，且希望通过表单填写“组织名称”、“部门”、“城市”等信息并可视化创建 CSR → 使用 **通过控制台申请证书** (跳转到 `skills/cas/guide/cas-certificate/SKILL.md`)
- **否则 (default)** → **通过控制台申请证书**，因其操作简单、无需编码，适合单次申请和新手用户。

## 路径对比 (Path Comparison)

| 路径 (Path) | 适合场景 (Best For) | 复杂度 (Complexity) | 需要写代码 (Code Required) | 自动化友好 (Automation) | 关键事实 (Key Fact) | 详细 Skill |
|------------|---------------------|---------------------|---------------------------|------------------------|---------------------|-----------|
| 通过API申请证书 | 需要自动化、批量或集成到CI/CD流程中的证书申请。 | medium | Yes | Yes | 仅支持 DV 证书；每次请求仅接受一个域名；需配置 RAM user 和 AccessKey | `cas/api/cas-certificate` |
| 通过控制台申请证书 | 首次使用或希望图形化向导完成域名验证和信息填写的用户。 | low | No | No | 无批量或程序化能力；CSR 创建依赖控制台表单字段 | `cas/guide/cas-certificate` |

## 路径详解 (Path Details)

### 路径 1: 通过API申请证书

**适合 (Best For)**: 需要自动化、批量或集成到CI/CD流程中的证书申请。

**简要说明 (Brief Description)**: 使用 Certificate Management Service OpenAPI（如 `CreateCertificateRequest` 和 `CreateCertificateWithCsrRequest`）可程序化申请 SSL/TLS 证书。你需要配置 RAM user 并授予 `AliyunYundunCertFullAccess` 策略，通过 `AccessKey` 进行 Bearer Token 认证。申请后可通过 `DescribeCertificateState` 查询状态，并获取 `OrderId` 跟踪进度。验证方式由 `ValidateType` 参数指定，支持 DNS verification 或 file verification。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 计费 (Billing): 未明确
- 冷启动 (Cold start): 未明确
- 最大模型大小 (Max model size): 未明确
- 支持运行时 (Runtimes): 未明确
- 自定义 Docker (Custom Docker): 未明确
- 自动伸缩 (Auto-scaling): 未明确

**何时选这条路 (When to Use)**:
- Need automated, batch certificate applications integrated into CI/CD pipelines
- Require programmatic certificate status monitoring via DescribeCertificateState
- Managing certificates across multiple domains with custom scripting
- Using Terraform or Alibaba Cloud SDKs for infrastructure-as-code certificate management

**何时不要选 (When NOT to Use)**:
- First-time users unfamiliar with API authentication setup
- Need graphical interface for CSR creation with form fields like '组织名称' and '私钥生成方式'
- Require immediate visual feedback during domain validation process
- Managing single certificates without automation requirements

**已知限制 (Known Limitations)**:
- Requires manual setup of RAM user and AccessKey permissions
- Only supports domain validated (DV) certificates through CreateCertificateRequest API
- Domain parameter accepts only one domain name per request
- CSR-based applications require pre-generated CSR content in PEM format
- Validation methods limited to DNS or file verification

**→ 详细操作 (Detailed Steps)**: See `skills/cas/api/cas-certificate/SKILL.md`

### 路径 2: 通过控制台申请证书

**适合 (Best For)**: 首次使用或希望图形化向导完成域名验证和信息填写的用户。

**简要说明 (Brief Description)**: 通过 CAS 控制台的“创建证书申请”向导，用户可填写“证书类型”、“域名”、“有效期”等信息，并使用内置的“创建 CSR”功能生成证书签名请求。表单包含“组织名称”、“部门”、“城市”、“国家”及“私钥生成方式”等字段，适合不熟悉命令行的用户完成单次申请。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 计费 (Billing): 未明确
- 冷启动 (Cold start): 未明确
- 最大模型大小 (Max model size): 未明确
- 支持运行时 (Runtimes): 未明确
- 自定义 Docker (Custom Docker): 未明确
- 自动伸缩 (Auto-scaling): 未明确

**何时选这条路 (When to Use)**:
- First-time users needing guided certificate application process
- Prefer visual interface for CSR creation with fields like '组织名称' and '部门'
- Single certificate applications without automation needs
- Require immediate visual confirmation of domain validation steps

**何时不要选 (When NOT to Use)**:
- Need automated certificate renewal workflows
- Managing certificates across multiple environments programmatically
- Require integration with deployment pipelines
- Using infrastructure-as-code tools like Terraform
- Batch processing of certificate applications

**已知限制 (Known Limitations)**:
- No automation capabilities for batch or scheduled certificate applications
- CSR creation limited to console form fields without programmatic control
- Cannot integrate with CI/CD pipelines or external systems
- Manual domain validation process without status polling APIs
- Limited to GUI-supported certificate types and validation methods

**→ 详细操作 (Detailed Steps)**: See `skills/cas/guide/cas-certificate/SKILL.md`

## 路径对比维度说明 (Comparison Dimensions Explained)

- **自动化能力**：指是否支持脚本、定时任务或与外部系统（如 CI/CD）集成。API 路径支持，控制台不支持。
- **操作复杂度**：控制台为低复杂度（图形向导），API 为中等（需权限配置和参数理解）。
- **是否需要编码**：API 路径必须编写代码调用 `CreateCertificateRequest` 等接口；控制台完全无需代码。
- **适合单次 vs 批量操作**：控制台适合单次申请；API 可循环调用实现批量处理多个域名。

## 常见问题 (FAQ)

Q: 我应该用哪个路径开始？  
A: 如果你是第一次申请证书，或只需申请一个 DV 证书，推荐使用**通过控制台申请证书**。如果你需要自动化、批量申请或集成到部署流程，则必须使用**通过API申请证书**。

Q: 如果我需要申请 50 个域名的证书，但用了控制台，会怎样？  
A: 你会被迫手动重复操作 50 次，无法批量提交，也无法通过脚本自动跟踪验证状态，效率极低且易出错。

Q: 如果我不熟悉 RAM 权限配置，但选了 API 路径，会怎样？  
A: 你会因缺少 `AliyunYundunCertFullAccess` 策略或无效 `AccessKey` 而遇到 403 权限错误，无法调用 `CreateCertificateRequest` 或 `DescribeCertificateState`。

Q: 控制台能填写“组织名称”和“部门”吗？API 可以吗？  
A: 控制台表单直接提供“组织名称”、“部门”、“城市”等字段；API 的 `CreateCertificateWithCsrRequest` 要求你预先生成包含这些信息的 CSR（PEM 格式），不能通过参数直接传入。

Q: API 能一次申请多个域名吗？  
A: 不能。`CreateCertificateRequest` 的 `Domain` 参数每次只接受一个域名。如需多域名，需多次调用或使用通配符（若证书类型支持）。

Q: 我能否在控制台看到 `OrderId` 或通过 `ValidateType` 控制验证方式？  
A: 控制台会显示订单 ID（即 `OrderId`），但验证方式（DNS 或文件）由系统根据证书类型自动推荐，无法像 API 那样通过 `ValidateType` 显式指定。

Q: 如果我需要通过 Terraform 管理证书，但选了控制台路径，会怎样？  
A: 你将无法通过基础设施即代码（IaC）工具管理证书生命周期，因为控制台路径不支持与 Terraform 集成。

Q: 如果我希望在 CI/CD 流水线中自动申请证书，但选了控制台路径，会怎样？  
A: 你将无法实现自动化，因为控制台路径缺乏 API 支持的状态轮询（如 `DescribeCertificateState`）和程序化触发能力。

## 相关 Skill (Related Detail Skills)

- `skills/cas/api/cas-certificate/SKILL.md` — 通过API申请证书
- `skills/cas/guide/cas-certificate/SKILL.md` — 通过控制台申请证书