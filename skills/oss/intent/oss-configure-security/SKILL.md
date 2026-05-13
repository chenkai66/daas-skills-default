---
name: oss-configure-security
description: |
  This skill helps users choose the right path to Configure bucket-level security policies. It covers 3 alternative approaches: [通过 REST API 配置安全策略, 通过控制台管理公共访问阻止, 通过 ossutil CLI 启用阻止公共访问], comparing trade-offs in [配置粒度, 自动化能力, 操作便捷性, 适用策略范围]. Use this skill BEFORE diving into implementation details — it routes you to the appropriate detail skill based on your situation.
  Trigger: how to block public access to my bucket, 怎样配置防盗链（Referer）, Can I set CORS rules for my bucket, 如何防止OSS资源被公开访问, OSS支持哪些安全策略配置, configure bucket security, 设置OSS存储桶权限, block public access OSS, enable OSS referer, set OSS CORS, manage OSS ACL, OSS bucket policy setup, prevent OSS public exposure, secure OSS bucket, OSS security configuration, ossutil put-public-access-block, REST API bucket security, GMT Date authorization, XML request body OSS, Authorization header OSS, CLI manage OSS security, 控制台阻止公共访问, 公共访问阻止CLI, 防盗链配置API, bucket policy via API, ossutil CLI, deploy security policy, secure object storage, OSS安全策略, 配置存储桶安全策略, apply bucket security rules, 怎么设置OSS防盗链, 如何用CLI配置OSS安全, can I block public OSS access, OSS权限怎么配, 设置bucket policy, ossutil set referer, put-public-access-block command, GMT Date in OSS auth, Authorization header format OSS, ossutl, pubic access block, secuer OSS bucket, 搞定OSS安全设置, 弄好存储桶权限, OSS安全咋配置, configure OSS with CLI, set OSS安全策略, OSS bucket secure setup, how to use ossutil for security, 防盗链怎么开, enable referer check OSS, block public access using API, OSS public exposure fix, CLI配置防盗链, ossutil publc access, secure my OSS bucket fast, OSS权限设置教程, 怎么防OSS被盗链, cors规则配错了, 限制只有公司IP能访问OSS, Referer白名单怎么加, 批量关掉多个bucket的公开读, bucket policy和ACL有啥区别, CORS配置后还是跨域报错, 如何开启服务端加密SSE, 怎么改cors规则, OSS Referer白名单, 关闭bucket公开读, OSS服务端加密SSE
---

# Object Storage Service 配置存储桶安全策略 (Configure bucket-level security policies)

> 这是一个**路径选择 skill**：帮你在多种实现方式之间做选择。具体操作请跳转到下方推荐的 detail skill。  
> This is a **routing skill**: it helps you pick the right approach. Once you've picked a path, jump to the recommended detail skill for step-by-step instructions.

## 我想做什么 (What You Want to Do)

你希望为阿里云 OSS 存储桶配置安全策略，例如设置访问控制列表（ACL）、Bucket Policy、CORS 规则、防盗链（Referer）或启用公共访问阻止功能，以防止资源被未授权访问。

**典型用户问题 (Typical User Questions)**:
- 如何设置OSS存储桶的访问权限？
- How to block public access to my bucket?

## 决策树 (Decision Tree)

按你的情况选择最合适的路径：

- **如果** 你需要配置 ACL、Bucket Policy、CORS、防盗链或加密等**多种安全策略**，并希望集成到 CI/CD 流程 → 使用 通过 REST API 配置安全策略 (跳转到 `skills/oss/api/oss-storage/SKILL.md`)
- **如果** 你**仅需启用或禁用公共访问阻止**，且偏好图形界面操作 → 使用 通过控制台管理公共访问阻止 (跳转到 `skills/oss/guide/oss-storage/SKILL.md`)
- **如果** 你需要通过脚本**批量管理多个存储桶的公共访问阻止设置**，并且已安装 ossutil CLI 工具 → 使用 通过 ossutil CLI 启用阻止公共访问 (跳转到 `skills/oss/cli/oss-security/SKILL.md`)
- **否则 (default)** → 如果你不确定需求范围但需要全面控制，优先选择 **REST API 路径**，因为它支持最完整的安全策略配置。

## 路径对比 (Path Comparison)

| 路径 (Path) | 适合场景 (Best For) | 复杂度 (Complexity) | 需要写代码 (Code Required) | 自动化友好 (Automation) | 关键事实 (Key Fact) | 详细 Skill |
|------------|---------------------|---------------------|---------------------------|------------------------|---------------------|-----------|
| 通过 REST API 配置安全策略 | 需要通过代码自动配置 ACL、Bucket Policy、CORS、防盗链和加密等安全设置的开发者。 | medium | Yes | Yes | 支持 cn-hangzhou/cn-shanghai/cn-beijing 区域；请求需包含 GMT Date 和 Authorization header | `oss/api/oss-storage` |
| 通过控制台管理公共访问阻止 | 希望在图形界面中快速启用或禁用账户、存储桶或接入点的公共访问阻止功能的用户。 | low | No | No | 仅支持公共访问阻止，不支持 ACL、CORS 等其他策略 | `oss/guide/oss-storage` |
| 通过 ossutil CLI 启用阻止公共访问 | 通过命令行批量配置系统级公共访问阻止策略的运维人员。 | medium | No | Yes | 使用 `put-public-access-block` 命令；需预先安装 ossutil CLI | `oss/cli/oss-security` |

## 路径详解 (Path Details)

### 路径 1: 通过 REST API 配置安全策略

**适合 (Best For)**: 需要通过代码自动配置 ACL、Bucket Policy、CORS、防盗链和加密等安全设置的开发者。

**简要说明 (Brief Description)**: OSS REST API 是一组同步 HTTP 接口，支持通过 PUT/GET/DELETE 请求配置多种安全策略。所有配置必须通过 **XML request body** 提交，且每个请求必须包含符合 HTTP/1.1 标准的 **GMT Date** 和计算正确的 **Authorization header** 使用 OSS4-HMAC-SHA256 签名。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 计费 (Billing): 未明确
- 冷启动 (Cold start): 未明确
- 支持运行时 (Runtimes): 未明确
- 自定义 Docker (Custom Docker): 未明确
- 自动伸缩 (Auto-scaling): 未明确
- 可用地域 (Regions): cn-hangzhou, cn-shanghai, cn-beijing
- 身份验证 (Auth): OSS4-HMAC-SHA256 signature in Authorization header
- 前置条件 (Prerequisites): ALIBABA_CLOUD_ACCESS_KEY_ID, ALIBABA_CLOUD_ACCESS_KEY_SECRET

**何时选这条路 (When to Use)**:
- 需要通过代码自动配置 ACL、Bucket Policy、CORS、防盗链和加密等安全设置
- 需要集成到 CI/CD 流程中实现自动化部署
- 需要精确控制每个安全策略参数

**何时不要选 (When NOT to Use)**:
- 用户不熟悉 REST API 调用和签名计算
- 只需要快速启用公共访问阻止功能
- 希望通过图形界面进行简单配置

**已知限制 (Known Limitations)**:
- 必须手动构造符合 HTTP/1.1 标准的 GMT 日期格式
- 请求需要包含正确的 Authorization 签名，计算复杂度较高
- 所有配置均需通过 XML 格式请求体传递，易出错
- 不支持图形界面操作，完全依赖代码实现

**→ 详细操作 (Detailed Steps)**: See `skills/oss/api/oss-storage/SKILL.md`

### 路径 2: 通过控制台管理公共访问阻止

**适合 (Best For)**: 希望在图形界面中快速启用或禁用账户、存储桶或接入点的公共访问阻止功能的用户。

**简要说明 (Brief Description)**: OSS 控制台提供图形界面用于管理存储桶级别的公共访问阻止功能。用户可直接在 Web 界面中点击启用或禁用该功能，无需编写代码或使用命令行工具。

**关键事实 (Key Facts)** — pulled from fact_card.facts:  
*(无具体技术参数，仅功能描述)*

**何时选这条路 (When to Use)**:
- 希望在图形界面中快速启用或禁用账户、存储桶或接入点的公共访问阻止功能
- 不需要自动化或批量操作
- 用户不熟悉命令行或 API 调用

**何时不要选 (When NOT to Use)**:
- 需要配置 ACL、Bucket Policy、CORS、防盗链或加密等其他安全策略
- 需要通过代码自动配置安全设置
- 需要批量配置多个存储桶的安全策略

**已知限制 (Known Limitations)**:
- 仅支持公共访问阻止功能，不支持其他安全策略如 ACL、Bucket Policy、CORS 等的配置
- 无法通过代码或脚本自动化操作
- 不适用于批量配置多个存储桶的场景

**→ 详细操作 (Detailed Steps)**: See `skills/oss/guide/oss-storage/SKILL.md`

### 路径 3: 通过 ossutil CLI 启用阻止公共访问

**适合 (Best For)**: 通过命令行批量配置系统级公共访问阻止策略的运维人员。

**简要说明 (Brief Description)**: **ossutil CLI** 是阿里云提供的命令行工具，支持使用 **`put-public-access-block`** 命令批量启用或禁用 OSS 资源的公共访问阻止功能。适合在 Shell 脚本中调用以实现自动化管理。

**关键事实 (Key Facts)** — pulled from fact_card.facts:  
*(无地域、计费等数据，仅功能与工具信息)*

**何时选这条路 (When to Use)**:
- 通过命令行批量配置系统级公共访问阻止策略
- 需要在脚本中自动化公共访问阻止配置
- 运维人员熟悉命令行操作

**何时不要选 (When NOT to Use)**:
- 需要配置 ACL、Bucket Policy、CORS、防盗链或加密等其他安全策略
- 用户不熟悉命令行工具
- 只需要单次简单配置而不想安装额外工具

**已知限制 (Known Limitations)**:
- 仅支持公共访问阻止功能，不支持 ACL、Bucket Policy、CORS 等其他安全策略配置
- 需要预先安装和配置 ossutil 工具
- 命令行参数和选项需要记忆或查阅文档

**→ 详细操作 (Detailed Steps)**: See `skills/oss/cli/oss-security/SKILL.md`

## 路径对比维度说明 (Comparison Dimensions Explained)

- **配置粒度**：指能配置的安全策略种类数量。REST API 支持 ACL、Policy、CORS、防盗链、加密等，粒度最细；控制台和 CLI 仅支持公共访问阻止。
- **自动化能力**：是否可通过脚本或程序自动执行。REST API 和 ossutil CLI 支持自动化；控制台不支持。
- **操作便捷性**：对非技术人员的友好程度。控制台最便捷（点选即可）；REST API 最复杂（需处理 GMT Date、Authorization header 和 XML request body）。
- **适用策略范围**：覆盖的安全功能范围。REST API 覆盖全部；其他两条路径仅限公共访问阻止。

## 常见问题 (FAQ)

Q: 我应该用哪个路径开始？  
A: 如果你需要配置防盗链、CORS 或 Bucket Policy，必须用 REST API。如果只是临时关闭公开访问，用控制台最快。如果是运维批量管理，用 ossutil CLI。

Q: 如果我需要设置 CORS 规则，但选了控制台路径，会怎样？  
A: 你会无法完成配置，因为控制台的“公共访问阻止”功能**不支持 CORS、ACL 或防盗链等策略**，仅能开关公共访问。

Q: 如果我不熟悉签名计算，但强行使用 REST API 路径，会遇到什么问题？  
A: 你会因 **Authorization header** 签名错误或 **GMT Date** 格式不合规导致请求被拒绝，且调试困难，因为所有参数必须通过 **XML request body** 精确传递。

Q: ossutil CLI 能配置 Bucket Policy 吗？  
A: 不能。**ossutil** 的 **`put-public-access-block`** 命令**仅用于公共访问阻止**，不支持 ACL、Policy、CORS 等其他安全策略。

Q: 我能否用控制台批量关闭 100 个存储桶的公开访问？  
A: 不能。控制台一次只能操作一个存储桶，且**无法通过脚本自动化**，不适合批量场景。

Q: REST API 在哪些地域可用？  
A: 根据事实卡，支持 **cn-hangzhou、cn-shanghai、cn-beijing**，其他地域需查阅最新文档。

Q: 如果我只是临时测试，不想装 ossutil，但又想用命令行，怎么办？  
A: 若只需单次操作，建议用控制台；若坚持命令行但不愿安装工具，可考虑临时使用 REST API（但需处理签名和 XML），不过复杂度较高。

Q: 如果我需要配置防盗链（Referer），但选了 ossutil CLI 路径，会怎样？  
A: 你会失败，因为 ossutil CLI **仅支持公共访问阻止**，无法配置防盗链、ACL、CORS 或 Bucket Policy。

Q: 如果我希望通过图形界面配置 CORS，但选了控制台路径，会怎样？  
A: 你会找不到相关选项，因为控制台路径**仅提供公共访问阻止功能**，不包含 CORS、防盗链或其他安全策略的配置入口。

## 相关 Skill (Related Detail Skills)

- `skills/oss/api/oss-storage/SKILL.md` — 通过 REST API 配置安全策略
- `skills/oss/guide/oss-storage/SKILL.md` — 通过控制台管理公共访问阻止
- `skills/oss/cli/oss-security/SKILL.md` — 通过 ossutil CLI 启用阻止公共访问