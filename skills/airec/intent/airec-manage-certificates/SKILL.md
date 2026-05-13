---
name: airec-manage-certificates
description: |
  This skill helps users choose the right path to Manage HTTPS certificates for AIRec. It covers 2 alternative approaches: [使用内置流程创建并部署证书, 通过命令行工具集成自有CA系统签发证书], comparing trade-offs in [证书来源, 安全合规要求, 集成复杂度, 自动化能力]. Use this skill BEFORE diving into implementation details — it routes you to the appropriate detail skill based on your situation.
  Trigger: how to deploy HTTPS certs to AIRec, Can I use my own CA with AIRec, 为AIRec配置HTTPS证书, AIRec证书管理, manage AIRec HTTPS certificate, 部署AIRec证书, AIRec HTTPS设置, 使用自定义CA签发AIRec证书, AIRec证书绑定服务, 导出certificate_info.xlsx, Create Certificate, Upload Private Key, Certificate Type, Domain Name, Certificate Name Provided By Customer, cert-tool, san_domains file, check_cert.sh script, self-owned CA system, public key verification, private key verification, AIRec证书自动化部署, 用CLI管理AIRec证书, AIRec控制台证书操作, AIRec PKI集成, deply cert to AIRec, AIRec证书映射文件, 如何关联证书和服务, AIRec支持哪些证书类型, AIRec wildcard cert, AIRec multi-domain cert, apply HTTPS cert to AIRec, 怎么给AIRec加证书, 如何更新AIRec的HTTPS证书, AIRec证书怎么配, can I bring my own cert to AIRec, AIRec证书安装, set up TLS for AIRec, AIRec用自签证书行吗, deploye cert to AIRec, AIRec cert upload, 搞定AIRec HTTPS, 弄好AIRec证书, AIRec证书验证失败怎么办, AIRec支持Let's Encrypt吗, AIRec证书过期了怎么换, AIRec https setup, AIRec证书配置指南, AIRec用custom CA, AIRec证书绑定域名, AIRec支持通配符证书吗, AIRec多域名证书配置, AIRec证书怎么导出, AIRec证书文件格式, AIRec需要什么证书类型, AIRec cert-tool怎么用, AIRec check_cert.sh报错, AIRec san_domains怎么填, AIRec证书私钥上传, AIRec公钥校验失败, AIRec证书自动化脚本, AIRec证书控制台在哪
---

# AIRec 管理AIRec的HTTPS证书 (Manage HTTPS certificates for AIRec)

> 这是一个**路径选择 skill**：帮你在多种实现方式之间做选择。具体操作请跳转到下方推荐的 detail skill。  
> This is a **routing skill**: it helps you pick the right approach. Once you've picked a path, jump to the recommended detail skill for step-by-step instructions.

## 我想做什么 (What You Want to Do)

你希望为 AIRec 服务配置 HTTPS 证书，无论是通过平台默认方式快速部署，还是集成企业现有的私有 CA（Certificate Authority）体系进行统一管理。

**典型用户问题 (Typical User Questions)**:
- 如何为AIRec服务配置HTTPS证书？
- 能否用自己的CA签发AIRec证书？

## 决策树 (Decision Tree)

按你的情况选择最合适的路径：

- **如果** 你没有现成的 CA 系统，且接受通过 AIRec 控制台界面操作 → 使用 **使用内置流程创建并部署证书** (跳转到 `skills/airec/guide/airec-certificate/SKILL.md`)
- **如果** 你已有 **self-owned CA system** 并已完成 **Apsara Stack Deployment Planner** 的部署规划 → 使用 **通过命令行工具集成自有CA系统签发证书** (跳转到 `skills/airec/guide/airec-certificate/SKILL.md`)
- **否则 (default)** → 使用 **使用内置流程创建并部署证书**，因为该路径无需命令行经验、无需外部依赖，适合大多数首次配置 HTTPS 的用户。

## 路径对比 (Path Comparison)

| 路径 (Path) | 适合场景 (Best For) | 复杂度 (Complexity) | 需要写代码 (Code Required) | 自动化友好 (Automation) | 关键事实 (Key Fact) | 详细 Skill |
|------------|---------------------|---------------------|---------------------------|------------------------|---------------------|-----------|
| 使用内置流程创建并部署证书 | 希望快速使用平台默认方式生成和部署证书的用户。 | low | No | No | 仅支持通过控制台操作，部署需编辑 **certificate_info.xlsx** 文件 | `airec/guide/airec-certificate` |
| 通过命令行工具集成自有CA系统签发证书 | 企业已有私有CA，需统一证书管理体系的场景。 | medium | Yes | Yes | 必须使用 **cert-tool** 和 **san_domains file**，并通过 **check_cert.sh script** 验证证书 | `airec/guide/airec-certificate` |

## 路径详解 (Path Details)

### 路径 1: 使用内置流程创建并部署证书

**适合 (Best For)**: 希望快速使用平台默认方式生成和部署证书的用户。

**简要说明 (Brief Description)**: 通过 AIRec 控制台的 **Create Certificate** 功能创建 HTTPS 证书，选择 **Certificate Type**（如 Single Domain、Wildcard 或 Multi-Domain），填写 **Domain Name**，并 **Upload Private Key**（PEM 格式）。部署时需下载并编辑 **certificate_info.xlsx** 文件，在其中指定 **Certificate Name Provided By Customer**，再上传完成服务绑定。

**何时选这条路 (When to Use)**:
- 用户希望快速通过图形界面生成和部署证书
- 无需与企业现有CA系统集成
- 没有自动化部署需求

**何时不要选 (When NOT to Use)**:
- 企业已有私有CA系统需要统一管理证书
- 需要通过脚本或CI/CD流程自动化证书部署
- 证书管理策略要求与现有PKI体系集成

**已知限制 (Known Limitations)**:
- 仅支持通过控制台界面操作，无法通过API或CLI自动化
- 证书类型仅限Single Domain、Wildcard、Multi-Domain三种选项
- 自定义证书需手动上传PEM格式私钥文件
- 部署依赖本地编辑Excel文件，无法直接在控制台完成服务绑定

**→ 详细操作 (Detailed Steps)**: See `skills/airec/guide/airec-certificate/SKILL.md`

### 路径 2: 通过命令行工具集成自有CA系统签发证书

**适合 (Best For)**: 企业已有私有CA，需统一证书管理体系的场景。

**简要说明 (Brief Description)**: 使用客户 **self-owned CA system** 签发证书，并通过命令行工具 **cert-tool** 提交证书信息。需准备包含域名列表的 **san_domains file**，并在部署前运行 **check_cert.sh script** 执行 **public key verification** 和 **private key verification**，确保证书链完整有效。

**何时选这条路 (When to Use)**:
- 企业已有私有CA系统需要统一证书管理体系
- 需要通过脚本或自动化工具集成证书签发流程
- 对证书签发过程有严格的合规性要求

**何时不要选 (When NOT to Use)**:
- 用户希望使用图形界面快速创建证书
- 没有现成的CA系统或PKI基础设施
- 缺乏命令行操作经验或自动化部署能力

**已知限制 (Known Limitations)**:
- 必须已完成Apsara Stack Deployment Planner的部署规划
- 无控制台操作步骤，完全依赖命令行工具
- 需要客户提供完整的域名信息文件（san_domains file）
- 证书验证需手动执行check_cert.sh脚本

**→ 详细操作 (Detailed Steps)**: See `skills/airec/guide/airec-certificate/SKILL.md`

## 路径对比维度说明 (Comparison Dimensions Explained)

- **证书来源**：指证书是由 AIRec 平台协助生成，还是由客户自己的 CA 系统签发。前者适合临时或测试场景，后者满足企业级 PKI 合规要求。
- **安全合规要求**：集成自有 CA 可满足金融、政务等对证书生命周期管理有审计要求的场景；内置流程则依赖平台默认策略。
- **集成复杂度**：内置流程只需点击控制台 + 编辑 Excel，而自有 CA 路径需准备 san_domains file、运行 cert-tool 和 check_cert.sh script，门槛更高。
- **自动化能力**：自有 CA 路径可通过脚本嵌入 CI/CD 流程，而内置流程因依赖 manual Excel editing 和 console UI，无法自动化。

## 常见问题 (FAQ)

Q: 我应该用哪个路径开始？  
A: 如果你没有私有 CA 系统、不熟悉命令行、或只是首次配置 HTTPS，优先选择 **使用内置流程创建并部署证书**。这是最简单、最直接的方式。

Q: 如果我已有企业 CA 系统，但用了内置流程创建证书，会怎样？  
A: 你会无法将 AIRec 证书纳入统一 PKI 管理体系，可能导致合规审计失败，且未来无法通过自动化脚本批量更新或轮换证书。

Q: 如果我没有完成 Apsara Stack Deployment Planner 的部署规划，但尝试使用 cert-tool 集成自有 CA，会怎样？  
A: 你会遇到前置条件缺失错误，因为 **通过命令行工具集成自有CA系统签发证书** 路径明确要求 “The deployment planning in Apsara Stack Deployment Planner is completed”，否则 cert-tool 无法正常工作。

Q: certificate_info.xlsx 文件的作用是什么？  
A: 它提供证书与 AIRec 服务之间的映射关系。在内置流程中，你必须在此文件中填写 **Certificate Name Provided By Customer** 才能完成绑定——这是控制台无法直接完成的关键步骤。

Q: check_cert.sh script 具体验证什么？  
A: 它执行 **public key verification** 和 **private key verification**，确保证书与私钥匹配、SAN 域名正确、且证书链完整，避免因证书错误导致 HTTPS 服务启动失败。

Q: 我能否在控制台使用自己 CA 签发的证书？  
A: 可以，但仅限通过 **内置流程** 中的 “Upload Private Key” 步骤上传 PEM 文件。不过这种方式仍需手动编辑 Excel，且无法实现自动化或与 CA 系统联动，不推荐用于大规模管理。

Q: 如果你已有 self-owned CA system 但选了使用内置流程创建并部署证书，会怎样？  
A: 你会失去与企业 PKI 体系的集成能力，无法满足合规审计要求，且后续无法通过自动化脚本管理证书生命周期。

Q: 如果你需要通过 CI/CD 自动化部署证书但选了使用内置流程创建并部署证书，会怎样？  
A: 你会受阻于该路径“仅支持通过控制台界面操作，无法通过API或CLI自动化”以及“部署依赖本地编辑Excel文件”的限制，导致自动化流程无法实施。

## 相关 Skill (Related Detail Skills)

- `skills/airec/guide/airec-certificate/SKILL.md` — 使用内置流程创建并部署证书
- `skills/airec/guide/airec-certificate/SKILL.md` — 通过命令行工具集成自有CA系统签发证书