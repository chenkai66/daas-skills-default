---
name: es-optimize-results
description: |
  This skill helps users choose the right path to optimize search result relevance. It covers 3 alternative approaches: [通过 API 管理干预词典, 在控制台配置查询分析与词典, 创建自定义分词器与分析器], comparing trade-offs in [开发效率, 灵活性, 自动化能力, 技术门槛, 适用场景（通用 vs 垂直领域）]. Use this skill BEFORE diving into implementation details — it routes you to the appropriate detail skill based on your situation.
  Trigger: 怎么提升搜索相关性, how to improve search relevance, 优化搜索结果, improve Elasticsearch relevance, 搜索排序调整, intervention dictionary, synonym configuration, spell correction, ner, term_weighting, category_prediction, suggest_allowlist, Console, Create Space, visualized operations, Manage Intervention Dictionary Entry, Define Intervention Dictionary, Create Custom Analyzer, Define Custom Tokenizer Entry, Manage Custom Dictionary, value=kevin test, chn_standard, UserDict, deploy synonym rules, 配置同义词词典, 调整搜索干预, e-commerce search tuning, 定制分词器, 自定义 analyzer, 搜索结果调优, boost certain results, intervention rules via API, enhance search accuracy, tune search ranking, 如何优化搜索相关性, how do I boost search results, 可以调整搜索排序吗, 搜索相关性怎么做, where to configure synonyms, 怎么让搜索更准, intervention_dict, custm analyzer, synonim config, elastisearch relevance, 搜素调优, 搞掂搜索排序, 弄好电商搜索, 用 intervention dictionary 提升结果, 配置 chn_standard 分词, Console 上创建干预词典, 自定义 tokenizer 怎么做, search relevancy tuning, 提升召回准确率, relevance optimization, 怎么配置同义词, manage custom dict, define tokenzier entry, synonym deploy, 干预词典在哪配, search relevence太差, 搜不到商品, customize tokenizer Chinese, query analysis设置, 搜苹果出水果, 为啥搜不到, tokenizer for Chinese, 搜索相关性太差, 怎么搜不到商品, 自定义中文分词器, 搜索结果不对
---

# Elasticsearch 优化搜索结果相关性 (Optimize search result relevance)

> 这是一个**路径选择 skill**：帮你在多种实现方式之间做选择。具体操作请跳转到下方推荐的 detail skill。  
> This is a **routing skill**: it helps you pick the right approach. Once you've picked a path, jump to the recommended detail skill for step-by-step instructions.

## 我想做什么 (What You Want to Do)

你希望提升 Elasticsearch（或阿里云 OpenSearch）返回的搜索结果与用户查询的相关性，例如通过同义词扩展、停用词过滤、拼写纠错、命名实体识别（NER）、结果加权（term_weighting）或干预特定关键词的排序。

**典型用户问题 (Typical User Questions)**:
- 如何提升 Elasticsearch 搜索结果的相关性？
- 怎样配置同义词和停用词来改善搜索？
- Can I use intervention dictionaries to boost certain results?
- Should I use custom analyzers or intervention rules?

## 决策树 (Decision Tree)

按你的情况选择最合适的路径：

- **如果** 你需要通过程序化方式批量更新干预规则（如同义词、拼写纠错），并集成到 CI/CD 流程 → 使用 **通过 API 管理干预词典** (跳转到 `skills/es/api/es-search-optimization/SKILL.md`)
- **如果** 你偏好在图形界面中快速配置基础查询理解功能（如同义词、停用词、spell correction），并即时测试效果 → 使用 **在控制台配置查询分析与词典** (跳转到 `skills/es/guide/es-search/SKILL.md`)
- **如果** 默认分词无法处理行业术语（如电商 SKU、复合词），需为中文、泰语等语言定制 tokenizer（如使用 `chn_standard` 或 `china_ecommerce`）→ 使用 **创建自定义分词器与分析器** (跳转到 `skills/es/api/es-text-analysis/SKILL.md`)
- **否则 (default)** → 从 **在控制台配置查询分析与词典** 开始，因其技术门槛最低，适合快速验证搜索策略。

## 路径对比 (Path Comparison)

| 路径 (Path) | 适合场景 (Best For) | 复杂度 (Complexity) | 需要写代码 (Code Required) | 自动化友好 (Automation) | 关键事实 (Key Fact) | 详细 Skill |
|------------|---------------------|---------------------|---------------------------|------------------------|---------------------|-----------|
| 通过 API 管理干预词典 | 需要程序化控制搜索干预规则，适合自动化或批量更新场景。 | medium | Yes | Yes | 支持 `Manage Intervention Dictionary Entry` 和 `Define Intervention Dictionary` API，仅限预定义干预类型（synonym/stopword/correction） | `es/api/es-search-optimization` |
| 在控制台配置查询分析与词典 | 偏好可视化操作，快速设置同义词、停用词、NER 和拼写纠错等查询理解功能。 | low | No | No | 通过 Console > AI Search Open Platform > Workspace Management 进行 visualized operations，支持 synonym configuration 和 spell correction | `es/guide/es-search` |
| 创建自定义分词器与分析器 | 需要深度定制文本处理逻辑（如行业术语分词），适用于复杂语言处理需求。 | high | Yes | Yes | 支持 `Create Custom Analyzer`、`Define Custom Tokenizer Entry` 和 `Manage Custom Dictionary`，可设置 `value=kevin test` 或 `UserDict` | `es/api/es-text-analysis` |

## 路径详解 (Path Details)

### 路径 1: 通过 API 管理干预词典

**适合 (Best For)**: 需要程序化控制搜索干预规则，适合自动化或批量更新场景。

**简要说明 (Brief Description)**: Elasticsearch 搜索优化 API 提供同步 HTTP 接口，用于程序化管理干预词典（intervention dictionary），包括同义词、停用词、拼写纠错等。关键操作包括 `Define Intervention Dictionary` 和 `Manage Intervention Dictionary Entry`，支持对 `term_weighting`、`category_prediction`、`ner` 和 `suggest_allowlist` 等高级干预类型进行精细控制。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 认证方式 (Auth method): HTTP Basic Authentication with OpenSearch instance credentials or Alibaba Cloud SDK using AccessKey
- 可用地域 (Regions available): cn-hangzhou, cn-shanghai, cn-beijing
- 前提条件 (Prerequisites): OpenSearch application-level access control configured, Valid OpenSearch instance ID and region

**何时选这条路 (When to Use)**:
- 需要自动化批量更新同义词、停用词或拼写纠错规则
- 已有 CI/CD 流程需集成搜索调优逻辑
- 需精确控制干预条目状态（ACTIVE/PENDING）和时间戳

**何时不要选 (When NOT to Use)**:
- 用户无编程能力或偏好图形界面操作
- 仅需一次性简单配置而无需后续程序化维护
- 希望直接在控制台可视化调试查询分析效果

**已知限制 (Known Limitations)**:
- 仅支持同步调用，不支持异步或流式处理
- 必须通过认证（HTTP Basic Auth 或 SDK 凭据）才能进行程序化访问
- 干预词典类型虽多但仅限于预定义类型（如 synonym, stopword, correction 等），无法自定义新类型

**→ 详细操作 (Detailed Steps)**: See `skills/es/api/es-search-optimization/SKILL.md`

### 路径 2: 在控制台配置查询分析与词典

**适合 (Best For)**: 偏好可视化操作，快速设置同义词、停用词、NER 和拼写纠错等查询理解功能。

**简要说明 (Brief Description)**: 通过阿里云 OpenSearch 控制台（Console）的可视化界面配置查询理解功能，无需编写代码。用户可在 AI Search Open Platform 的 Workspace 中执行 visualized operations，完成 synonym configuration、spell correction 等基础干预设置，并结合 Query Test 页面即时验证效果。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 认证方式 (Auth method): Console SSO (via Alibaba Cloud account login)
- 前提条件 (Prerequisites): Access to the AI Search Open Platform console, AI Search Open Platform service activated, Workspace created

**何时选这条路 (When to Use)**:
- 用户偏好图形界面快速设置基础查询理解功能
- 无需代码即可完成同义词、停用词等简单干预配置
- 希望结合 Query Test 页面即时验证搜索效果

**何时不要选 (When NOT to Use)**:
- 需要频繁批量更新干预词典条目
- 系统集成要求通过 API 触发搜索调优
- 需深度定制文本处理逻辑（如行业术语分词）

**已知限制 (Known Limitations)**:
- 不支持自动化或程序化更新干预规则（automation_friendly=false）
- 文档未提及可通过 API 同步控制台配置，暗示配置仅限 UI 操作
- 部分高级功能（如 term_weighting、category_prediction）在控制台路径的文档中未明确说明是否支持

**→ 详细操作 (Detailed Steps)**: See `skills/es/guide/es-search/SKILL.md`

### 路径 3: 创建自定义分词器与分析器

**适合 (Best For)**: 需要深度定制文本处理逻辑（如行业术语分词），适用于复杂语言处理需求。

**简要说明 (Brief Description)**: Elasticsearch 文本处理 API 提供同步接口用于创建自定义分析器（Create Custom Analyzer）、管理自定义词典（Manage Custom Dictionary）及定义分词器条目（Define Custom Tokenizer Entry）。支持对中文（如 `chn_standard`）、泰语、越南语及电商场景进行深度定制，可设置 `value=kevin test` 或 `UserDict` 实现细粒度切分。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 认证方式 (Auth method): Instance-level access via HTTP calls to OpenSearch instance endpoint (no explicit Bearer token; relies on VPC/IP allowlist and RAM permissions)
- 可用地域 (Regions available): cn-hangzhou, cn-shanghai, cn-beijing
- 前提条件 (Prerequisites): Network access to OpenSearch instance endpoint (VPC or public IP allowlist), RAM permissions to call instance control APIs

**何时选这条路 (When to Use)**:
- 需为特定行业（如电商、教育、电竞）定制分词逻辑
- 处理多语言文本（中文、泰语、越南语）需专用 tokenizer
- 需通过 API 精确控制分词条目（如 key-value 映射、splitEnabled 细粒度切分）

**何时不要选 (When NOT to Use)**:
- 仅需标准分词无需定制（应使用内置 analyzer）
- 无网络权限访问 OpenSearch 实例控制端点
- 希望使用通用 NLP 模型而非规则词典方式处理文本

**已知限制 (Known Limitations)**:
- 不使用标准 Authorization 头（如 Bearer token），依赖实例网络和权限配置，增加调试复杂度
- 自定义分析器的 business 字段仅限预定义值（如 chn_standard, china_ecommerce, en_min 等），无法完全自由定义分词逻辑
- 文档未提及支持动态热加载词典，可能需重启或等待状态变为 ACTIVE 才生效

**→ 详细操作 (Detailed Steps)**: See `skills/es/api/es-text-analysis/SKILL.md`

## 路径对比维度说明 (Comparison Dimensions Explained)

- **开发效率**：控制台路径（low）最快上手；API 路径（medium/high）需编码但可复用。
- **灵活性**：自定义分词器路径支持 `chn_standard`、`UserDict` 等深度定制；干预词典 API 仅限预定义类型。
- **自动化能力**：两个 API 路径（es-search-optimization / es-text-analysis）支持 CI/CD 集成；控制台路径无法自动化。
- **技术门槛**：控制台无需代码；API 路径需熟悉 HTTP 调用、认证（AccessKey 或 VPC 权限）。
- **适用场景**：控制台适合通用搜索调优；自定义分词器专为垂直领域（如电商 SKU）设计。

## 常见问题 (FAQ)

Q: 我应该用哪个路径开始？  
A: 如果你是首次尝试优化搜索，建议从 **在控制台配置查询分析与词典** 开始，因其支持 visualized operations 和即时效果验证，技术门槛最低。

Q: 如果我需要每天自动更新上千条同义词，但用了控制台路径，会怎样？  
A: 你会无法自动化更新，因为控制台不支持程序化操作（automation_friendly=false），必须手动逐条配置，效率极低且易出错。

Q: 如果我的业务涉及电商 SKU（如“iPhone15ProMax”需切分为多个词），但只用了干预词典 API，会怎样？  
A: 干预词典无法改变底层分词逻辑，仅能做查询层面的替换或加权。若默认 analyzer 无法正确切分 SKU，搜索召回率仍会很差——此时必须使用 **创建自定义分词器与分析器** 路径。

Q: 干预词典 API 支持 `term_weighting` 和 `category_prediction` 吗？  
A: 是的，这些是干预词典的预定义类型，可通过 `Define Intervention Dictionary` 和 `Manage Intervention Dictionary Entry` API 配置。

Q: 自定义分词器中的 `value=kevin test` 是什么意思？  
A: 这是 `Define Custom Tokenizer Entry` API 中的一个示例字段值，表示将输入文本映射为指定输出（如将“凯文”映射为“kevin test”），用于构建 UserDict 规则。

Q: 控制台路径能配置 NER（命名实体识别）吗？  
A: 根据文档，控制台支持基础查询理解功能，但 `ner`、`term_weighting` 等高级干预类型在控制台路径的 fact_card 中未明确说明是否支持，建议通过 API 路径确保功能可用性。

## 相关 Skill (Related Detail Skills)

- `skills/es/api/es-search-optimization/SKILL.md` — 通过 API 管理干预词典
- `skills/es/guide/es-search/SKILL.md` — 在控制台配置查询分析与词典
- `skills/es/api/es-text-analysis/SKILL.md` — 创建自定义分词器与分析器