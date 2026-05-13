---
name: bailian-manage-authentication
description: |
  This skill helps users choose the right path to manage API keys and authentication securely. It covers 3 alternative approaches: [通过API生成临时密钥或获取公钥, 通过控制台配置长期密钥与安全策略, 在开发工具中配置API密钥（如VS Code/Cursor）], comparing trade-offs in [密钥有效期, 网络隔离能力, 开发集成便捷性, 安全等级]. Use this skill BEFORE diving into implementation details — it routes you to the appropriate detail skill based on your situation.
  Trigger: 怎么管理API密钥, how to manage API key, API认证, API authentication, 密钥泄露怎么办, secure API key, 临时密钥, temporary API key, VPC访问API, VS Code配置密钥, 配置环境变量, set environment variable, DASHSCOPE_API_KEY, 百炼安全策略, Bailian security, Model Studio配置, PrivateLink连接, 零代码SFT, Qwen3-8B微调, AI安全护栏, Cursor插件, 硬编码风险, IDE重启生效, RSA公钥加密, Bearer Token认证, expire_in_seconds, dashscope.aliyuncs.com/api/v1/tokens, dashscope.aliyuncs.com/api/v1/public-keys/latest, 1800秒有效期, 安全存储工作区, VPC endpoint, 编码辅助, deploy key securely, api密钥管理, manage auth, rotate API key, 如何轮换API密钥, 怎么重置密钥, can I revoke API key, API密钥过期了怎么办, 临时token怎么用, env var安全吗, DASHSCOPE_API_KEY放哪, PrivateLink怎么连, VPC endpoint配置, apik ey, tempory key, bearer token怎么传, 搞定了密钥配置, 弄好认证, 用VSCode配API key, 在Cursor里设密钥, Bailian or PAI, 密钥放环境变量行吗, RSA公钥在哪看, 密钥丢了, 丢了咋整, 内网调用接口, 支持内网调用, 密钥丢失怎么办, 内网能调API吗, API密钥丢了, 怎么处理密钥丢失, 内网访问API, 密钥找不到了

---

# 百炼 管理API密钥与认证 (Manage API keys and authentication securely)

> 这是一个**路径选择 skill**：帮你在多种实现方式之间做选择。具体操作请跳转到下方推荐的 detail skill。  
> This is a **routing skill**: it helps you pick the right approach. Once you've picked a path, jump to the recommended detail skill for step-by-step instructions.

## 我想做什么 (What You Want to Do)

你希望安全地创建、存储或使用百炼（Bailian）平台的API密钥，可能涉及临时凭证、VPC网络隔离、IDE集成或端到端加密等场景。

**典型用户问题 (Typical User Questions)**:
- 如何创建API密钥？
- 能否生成临时API密钥？
- 是否支持VPC内网访问API？
- 如何在VS Code中配置密钥？
- API密钥泄露了怎么办？

## 决策树 (Decision Tree)

按你的情况选择最合适的路径：

- **如果** 你需要短期访问凭证（有效期1–1800秒）或需获取RSA公钥用于端到端加密 → 使用 **通过API生成临时密钥或获取公钥** (跳转到 `skills/bailian/api/bailian-security/SKILL.md`)
- **如果** 你在企业VPC环境中调用API，且VPC位于中国（北京）区域并跨越G/H/L可用区中的任意两个 → 使用 **通过控制台配置长期密钥与安全策略** (跳转到 `skills/bailian/guide/bailian-security/SKILL.md`)
- **如果** 你主要在VS Code或Cursor中使用百炼模型进行编码辅助 → 使用 **在开发工具中配置API密钥（如VS Code/Cursor）** (跳转到 `skills/bailian/guide/bailian-text/SKILL.md`)
- **否则 (default)** → **通过控制台配置长期密钥与安全策略**，这是最通用的安全配置方式，适合大多数开发测试和企业合规场景。

## 路径对比 (Path Comparison)

| 路径 (Path) | 适合场景 (Best For) | 复杂度 (Complexity) | 需要写代码 (Code Required) | 自动化友好 (Automation) | 关键事实 (Key Fact) | 详细 Skill |
|------------|---------------------|---------------------|---------------------------|------------------------|---------------------|-----------|
| 通过API生成临时密钥或获取公钥 | 需要短期访问凭证或实现端到端加密通信的高级安全场景。 | high | Yes | Yes | 按请求次数计费；临时密钥最长有效期1800秒 | `bailian/api/bailian-security` |
| 通过控制台配置长期密钥与安全策略 | 常规开发测试，需配置环境变量、VPC访问或AI审核等安全策略。 | low | No | No | 仅支持中国（北京）区域的VPC endpoint配置 | `bailian/guide/bailian-security` |
| 在开发工具中配置API密钥（如VS Code/Cursor） | 开发者希望在IDE中直接使用百炼模型进行编码辅助。 | low | No | No | 仅适用于本地开发环境，不支持生产级安全策略 | `bailian/guide/bailian-text` |

## 路径详解 (Path Details)

### 路径 1: 通过API生成临时密钥或获取公钥

**适合 (Best For)**: 需要短期访问凭证或实现端到端加密通信的高级安全场景。

**简要说明 (Brief Description)**: 百炼安全与运维API提供生成**临时API密钥**（有效期1–1800秒）和获取**RSA公钥**的功能。通过调用 `POST /api/v1/tokens`（即 `dashscope.aliyuncs.com/api/v1/tokens`）可生成临时密钥，使用 `GET /api/v1/public-keys/latest`（即 `dashscope.aliyuncs.com/api/v1/public-keys/latest`）可获取最新公钥。请求需携带 **Authorization: Bearer** 头，使用永久密钥作为 **Bearer Token** 进行身份验证，并可通过 `expire_in_seconds` 参数指定有效期。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 计费 (Billing): 按请求次数计费（per-request），每次成功调用generate_temporary_api_key或get_rsa_public_key均计为一次请求

**何时选这条路 (When to Use)**:
- 需要在浏览器或移动App等不可信环境中安全调用模型服务
- 需要实现端到端加密通信，要求获取最新RSA公钥进行数据加密
- 需要短期访问凭证（1-1800秒内有效）而非长期密钥
- 需要通过自动化脚本或CI/CD流程管理API密钥

**何时不要选 (When NOT to Use)**:
- 只需要配置长期密钥用于常规开发测试
- 不希望编写代码而希望通过控制台UI进行配置
- 不需要临时凭证或加密通信的高级安全功能
- 需要配置VPC访问或AI审核等安全策略

**已知限制 (Known Limitations)**:
- 临时密钥生成接口有调用频率限制：单个永久密钥每分钟最多调用10次
- 临时密钥有效期最长为1800秒（30分钟），无法设置更长有效期
- RSA公钥获取需要有效的永久API密钥进行身份验证，否则返回401错误
- 仅支持Bearer Token认证方式，不支持其他认证机制

**→ 详细操作 (Detailed Steps)**: See `skills/bailian/api/bailian-security/SKILL.md`

### 路径 2: 通过控制台配置长期密钥与安全策略

**适合 (Best For)**: 常规开发测试，需配置环境变量、VPC访问或AI审核等安全策略。

**简要说明 (Brief Description)**: 通过阿里云**Model Studio**控制台，可配置长期API密钥、**VPC endpoint**、**PrivateLink**连接及**AI安全护栏**。支持在**安全存储工作区**中进行**零代码SFT**，对**Qwen3-8B**模型进行安全合规微调。所有配置通过UI完成，无需代码，但需满足严格的网络前提条件。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- regions_available: China (Beijing)

**何时选这条路 (When to Use)**:
- 需要配置长期API密钥用于常规开发测试环境
- 需要设置VPC私有网络访问以避免互联网暴露
- 需要通过零代码SFT对Qwen3-8B模型进行安全合规微调
- 希望通过控制台UI而非代码方式管理安全策略
- 需要配置AI安全护栏和对抗性防护

**何时不要选 (When NOT to Use)**:
- 需要在前端或移动端等不可信环境中使用临时访问凭证
- 需要实现端到端加密通信获取RSA公钥
- 希望通过自动化脚本或CI/CD流程管理安全配置
- 需要短期（<30分钟）访问凭证而非长期密钥

**已知限制 (Known Limitations)**:
- VPC配置仅支持中国（北京）区域，且必须跨越G、H、L三个可用区中的任意两个
- 安全组不能包含其他云组件，且不能设置出站/入站规则
- 零代码SFT合规训练需要高质量的训练数据集，且必须为JSONL或Excel格式
- PrivateLink连接配置需要预先激活Model Studio安全存储工作区
- 不支持自动化脚本配置，必须通过控制台UI操作

**→ 详细操作 (Detailed Steps)**: See `skills/bailian/guide/bailian-security/SKILL.md`

### 路径 3: 在开发工具中配置API密钥（如VS Code/Cursor）

**适合 (Best For)**: 开发者希望在IDE中直接使用百炼模型进行编码辅助。

**简要说明 (Brief Description)**: 在本地开发环境中，将DashScope API密钥设为**环境变量** `DASHSCOPE_API_KEY`，即可在**VS Code**或**Cursor**中启用百炼模型的**编码辅助**功能。此方法避免在代码中**硬编码**密钥，提升安全性，但仅适用于开发阶段。

**关键事实 (Key Facts)** — pulled from fact_card.facts:  
*(No non-null facts provided — omitting all fields)*

**何时选这条路 (When to Use)**:
- 开发者希望在VS Code或Cursor等IDE中直接使用百炼模型进行编码辅助
- 需要避免在代码中硬编码API密钥以减少泄露风险
- 只需要基本的API密钥配置而不需要高级安全功能
- 在本地开发环境中快速设置模型访问

**何时不要选 (When NOT to Use)**:
- 需要在生产环境中实现高级安全策略（如VPC、PrivateLink）
- 需要临时访问凭证用于前端或移动端应用
- 需要端到端加密通信获取RSA公钥
- 希望通过控制台UI配置AI安全审核或合规策略

**已知限制 (Known Limitations)**:
- 配置环境变量后可能需要重启IDE才能生效
- 仅适用于开发环境中的编码辅助场景，不适合生产环境部署
- 不提供临时密钥或高级安全策略配置功能
- 无法配置VPC访问或PrivateLink等网络安全设置

**→ 详细操作 (Detailed Steps)**: See `skills/bailian/guide/bailian-text/SKILL.md`

## 路径对比维度说明 (Comparison Dimensions Explained)

- **密钥有效期**：指API密钥的有效时长。临时API密钥最长1800秒，而控制台和IDE配置的长期密钥无固定过期时间（除非手动轮换）。
- **网络隔离能力**：指是否支持VPC endpoint或PrivateLink等私有网络访问。仅控制台路径支持，且限中国（北京）区域。
- **开发集成便捷性**：指在常见开发工具（如VS Code/Cursor）中配置的简易程度。IDE路径最便捷，但功能最基础。
- **安全等级**：综合评估凭证生命周期、加密能力与合规策略。API路径支持RSA公钥加密和短期凭证，控制台路径支持AI安全护栏和零代码SFT，两者均高于IDE路径。

## 常见问题 (FAQ)

Q: 我应该用哪个路径开始？  
A: 如果你是普通开发者进行本地测试，从**在开发工具中配置API密钥**开始；如果是企业用户或需合规部署，优先选**通过控制台配置长期密钥与安全策略**。

Q: 如果我的VPC不在中国（北京）区域，但用了控制台路径配置VPC endpoint，会怎样？  
A: 你会无法完成配置，因为该功能**仅支持中国（北京）区域**，且VPC必须跨越G/H/L可用区中的任意两个。

Q: 如果我在前端Web应用中直接使用长期密钥（而非临时API密钥），会怎样？  
A: 长期密钥一旦嵌入前端代码极易泄露，而**临时API密钥**设计用于此类不可信环境，有效期最长达**1800秒**，可显著降低风险。

Q: 配置了DASHSCOPE_API_KEY环境变量但在VS Code中没生效，为什么？  
A: 可能需要**IDE重启**才能加载新的环境变量，这是**VS Code**和**Cursor**的常见行为。

Q: 我想对Qwen3-8B做安全微调但不想写代码，该选哪条路？  
A: 必须使用**通过控制台配置长期密钥与安全策略**路径，它提供**零代码SFT**功能，可在**Model Studio**的**安全存储工作区**中完成。

Q: 如果我需要在CI/CD流水线中自动轮换密钥，但选了控制台路径，会怎样？  
A: 你会失败，因为控制台路径**不支持自动化脚本配置**，必须手动操作UI。此时应改用**通过API生成临时密钥或获取公钥**路径。

Q: 如果你需要在浏览器中使用API但选择了**在开发工具中配置API密钥**路径，会怎样？  
A: 你会无法获得适合前端使用的临时凭证，且长期密钥若硬编码到前端将导致严重泄露风险。

Q: 如果你希望实现端到端加密但选择了**通过控制台配置长期密钥与安全策略**路径，会怎样？  
A: 你将无法获取RSA公钥，因为该路径不提供公钥获取接口，也无法生成临时密钥用于加密通信。

## 相关 Skill (Related Detail Skills)

- `skills/bailian/api/bailian-security/SKILL.md` — 通过API生成临时密钥或获取公钥
- `skills/bailian/guide/bailian-security/SKILL.md` — 通过控制台配置长期密钥与安全策略
- `skills/bailian/guide/bailian-text/SKILL.md` — 在开发工具中配置API密钥（如VS Code/Cursor）