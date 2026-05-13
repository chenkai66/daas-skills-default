---
name: es-analyze-performance
description: |
  This skill helps users choose the right path to Analyze search performance and user behavior. It covers 3 alternative approaches: [通过 API 分析慢查询与缓存, 在控制台查看搜索报告与设置告警, 通过 API 查询日志统计与报表], comparing trade-offs in [分析粒度（查询级 vs 业务级）, 自动化集成能力, 用户角色, 数据导出需求]. Use this skill BEFORE diving into implementation details — it routes you to the appropriate detail skill based on your situation.
  Trigger: how to analyze search performance, search analytics, top search terms, slow query analysis, set up search alert, drop-down suggestion metrics, export search logs, user search behavior, analyze Elasticsearch performance, OpenSearch console report, query-level optimization, business metrics dashboard, T+1 report delay, searcher_cache usage, ListStatisticLogs API, Bearer Token auth, Console SSO login, Drop-down Suggestion Report, Hint Report, Business Operation Report, Statistical Reports, hot module data, moduleName parameter, pageNumber pagination, pageSize limit, columns selection, config clause tuning, dynamic parameters in query, UNIX timestamp range, error module unsupported, slow-log module unsupported, evaluate search effectiveness, assess user search patterns, 怎么分析搜索性能, 如何查看用户行为数据, where do I find slow queries, 可以导出搜索日志吗, ListStatisticReport, cache clause, Top search report, seach analytics, serach performance, sloq query, drop down suggestion, 搞定搜索监控, 弄好查询分析, make search faster, get search insights, 用OpenSearch分析行为, 查慢查询怎么搞, BearerToken, searcher cache, moduleName配置, hot module, deploy search dashboard, 上线搜索报表, query anlysis, stat report delay, console login fail, drop-down suggest, hint report export, business op report, T+1延迟, pageSize设置, 控制台 热门搜索词, es 搜索点击率, latency alert es, 搜不到结果, 下拉推荐 评估, query recall low
---

# Elasticsearch 分析搜索性能与用户行为 (Analyze search performance and user behavior)

> 这是一个**路径选择 skill**：帮你在多种实现方式之间做选择。具体操作请跳转到下方推荐的 detail skill。  
> This is a **routing skill**: it helps you pick the right approach. Once you've picked a path, jump to the recommended detail skill for step-by-step instructions.

## 我想做什么 (What You Want to Do)

你想诊断 Elasticsearch（Alibaba Cloud OpenSearch）的搜索性能问题，或分析用户搜索行为（如热门词、提示点击率、查询召回率），并可能设置监控告警或将数据导出用于深度分析。

**典型用户问题 (Typical User Questions)**:
- 如何查看热门搜索词和下拉提示效果？
- Can I get statistics on slow queries?
- 怎样监控搜索服务的健康状态？
- Where are the logs for search analytics?
- 如何诊断低召回率的查询？
- How do I set up alerts for high latency?

## 决策树 (Decision Tree)

按你的情况选择最合适的路径：

- **如果** 你需要优化具体查询语句的执行效率，并在代码中使用 `searcher_cache` 或 `cache clause` 动态控制缓存 → 使用 通过 API 分析慢查询与缓存 (跳转到 `skills/es/api/es-query/SKILL.md`)
- **如果** 你关注业务指标（如热门词、转化率）或需通过 **Console** 设置 **Cloud Monitor** 告警，且能接受 **T+1** 数据延迟 → 使用 在控制台查看搜索报告与设置告警 (跳转到 `skills/es/guide/es-analytics/SKILL.md`)
- **如果** 你需要通过 `ListStatisticLogs` 或 `ListStatisticReport` API 将结构化数据（如 `hot module` 热词排名）导出至外部 BI 系统，并处理 `pageNumber`/`pageSize` 分页和 `columns` 字段筛选 → 使用 通过 API 查询日志统计与报表 (跳转到 `skills/es/api/es-log/SKILL.md`)
- **否则 (default)** → **在控制台查看搜索报告与设置告警**，因为大多数运营和产品团队只需预定义的可视化 **metrics**（如 **Top search report**, **Hint Report**），无需编码。

## 路径对比 (Path Comparison)

| 路径 (Path) | 适合场景 (Best For) | 复杂度 (Complexity) | 需要写代码 (Code Required) | 自动化友好 (Automation) | 关键事实 (Key Fact) | 详细 Skill |
|------------|---------------------|---------------------|---------------------------|------------------------|---------------------|-----------|
| 通过 API 分析慢查询与缓存 | 开发者需程序化识别性能瓶颈并优化查询语句。 | medium | Yes | Yes | 仅支持通过 API 管理查询分析规则，不提供控制台 UI 操作 | `es/api/es-query` |
| 在控制台查看搜索报告与设置告警 | 运营或产品团队需监控热门搜索、提示点击率及实例健康状态。 | low | No | No | 报表数据有 T+1 延迟，当天数据次日才可查看 | `es/guide/es-analytics` |
| 通过 API 查询日志统计与报表 | 需将搜索行为数据导出至外部 BI 系统进行深度分析。 | medium | Yes | Yes | `ListStatisticLogs` 目前仅支持 `hot module`，error 和 slow-log 模块未实际支持 | `es/api/es-log` |

## 路径详解 (Path Details)

### 路径 1: 通过 API 分析慢查询与缓存

**适合 (Best For)**: 开发者需程序化识别性能瓶颈并优化查询语句。

**简要说明 (Brief Description)**: Alibaba Cloud OpenSearch 提供一组 API，用于程序化诊断 **slow query**、管理 **query analysis** 规则（如同义词、停用词）和配置查询结果缓存。关键组件包括 `searcher_cache` clause、`cache clause` 和 `config clause`，支持通过 **Bearer Token** 认证调用，并可在查询中使用 **dynamic parameters** 控制缓存行为。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 支持区域 (Regions): cn-hangzhou, cn-shanghai, cn-beijing
- 认证方式 (Auth): Bearer Token

**何时选这条路 (When to Use)**:
- 开发者需要通过代码自动识别和优化慢查询
- 需要程序化管理查询分析规则（如同义词、停用词）
- 希望在查询级别动态配置缓存策略以提升性能

**何时不要选 (When NOT to Use)**:
- 用户没有开发资源或不想编写代码
- 只需要查看预定义的统计报表而不需要原始查询数据
- 团队角色是运营或产品而非开发人员

**已知限制 (Known Limitations)**:
- 仅支持通过 API 管理查询分析规则，不提供控制台 UI 操作
- 查询缓存功能需要在查询语句中显式添加 `searcher_cache` 或 `cache` 子句
- 慢查询诊断 API 需要指定 UNIX 时间戳范围，且仅对已启用慢查询服务的应用有效

**→ 详细操作 (Detailed Steps)**: See `skills/es/api/es-query/SKILL.md`

### 路径 2: 在控制台查看搜索报告与设置告警

**适合 (Best For)**: 运营或产品团队需监控热门搜索、提示点击率及实例健康状态。

**简要说明 (Brief Description)**: Alibaba Cloud OpenSearch **Console** 提供可视化 **Statistical Reports**，包括 **Top search report**、**Drop-down Suggestion Report**、**Hint Report** 和 **Business Operation Report**。这些报表展示业务 **metrics**（如热门词、提示点击率），并可集成 **Cloud Monitor** 设置告警。但数据有 **T+1** 延迟，且部分指标需在请求中包含 `user_id`。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 认证方式 (Auth): Console SSO
- A/B 测试支持: Yes
- 前置条件 (Prerequisites): Behavioral data must be uploaded, User_id field specified in search requests, Data collection feature must be enabled

**何时选这条路 (When to Use)**:
- 运营或产品团队需要监控热门搜索词和用户行为指标
- 希望快速查看预定义的业务报表而无需编写代码
- 需要设置实例健康状态的监控告警

**何时不要选 (When NOT to Use)**:
- 需要将搜索行为数据导出到外部系统进行深度分析
- 要求实时（非 T+1）的数据访问
- 需要程序化或自动化的数据获取方式

**已知限制 (Known Limitations)**:
- 报表数据有 T+1 延迟，当天数据次日才可查看
- 部分用户行为指标（如留存率）需要在搜索请求中包含 user_id 参数
- 无法直接导出原始数据到外部 BI 系统，仅提供可视化图表
- 不支持自动化脚本访问，必须通过控制台手动操作

**→ 详细操作 (Detailed Steps)**: See `skills/es/guide/es-analytics/SKILL.md`

### 路径 3: 通过 API 查询日志统计与报表

**适合 (Best For)**: 需将搜索行为数据导出至外部 BI 系统进行深度分析。

**简要说明 (Brief Description)**: Alibaba Cloud OpenSearch 提供 `ListStatisticLogs` 和 `ListStatisticReport` API，用于程序化查询热词排名、A/B 测试报告等结构化数据。调用需使用 **Bearer Token**，并通过 `moduleName` 参数指定模块（如 app, suggest, abtest），同时需处理 `pageNumber` 和 `pageSize` 分页逻辑，并可指定返回字段 `columns`。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 支持区域 (Regions): cn-hangzhou, cn-shanghai, cn-beijing
- 认证方式 (Auth): Bearer Token
- A/B 测试支持: Yes

**何时选这条路 (When to Use)**:
- 需要将搜索行为数据导出至外部 BI 系统进行深度分析
- 希望程序化获取热词排名、A/B 测试报告等结构化数据
- 需要构建自定义监控或分析管道

**何时不要选 (When NOT to Use)**:
- 用户没有开发资源或不想编写代码
- 只需要快速查看预定义的可视化报表
- 对数据实时性要求高（API 也受底层 T+1 数据延迟限制）

**已知限制 (Known Limitations)**:
- `ListStatisticLogs` API 目前仅支持 `hot module`（热词排名），error 和 slow-log 模块虽有文档但未实际支持
- 需要处理分页逻辑（`pageNumber` 和 `pageSize` 参数）来获取完整数据集
- 统计报表 API 的 `moduleName` 参数必须使用特定枚举值（如 app, suggest, abtest 等）
- 不提供控制台 UI，完全依赖 API 调用

**→ 详细操作 (Detailed Steps)**: See `skills/es/api/es-log/SKILL.md`

## 路径对比维度说明 (Comparison Dimensions Explained)

- **分析粒度（查询级 vs 业务级）**：`es-query` 聚焦单个查询的执行细节（如缓存命中、解析规则），而 `es-analytics` 和 `es-log` 提供聚合业务指标（如热门词、点击率）。
- **自动化集成能力**：`es-query` 和 `es-log` 支持脚本调用和 CI/CD 集成，`es-analytics` 仅限手动控制台操作。
- **用户角色**：开发者倾向 API 路径（`es-query`, `es-log`），运营/产品团队更适合控制台（`es-analytics`）。
- **数据导出需求**：若需原始数据进 BI 系统，必须用 `es-log`；若只需图表，`es-analytics` 更便捷。

## 常见问题 (FAQ)

Q: 我应该用哪个路径开始？  
A: 如果你是运营或产品人员，且只需看热门词、提示效果等预定义报表，请从 **在控制台查看搜索报告与设置告警** 开始。如果你是开发者需优化查询性能或导出数据，则选对应 API 路径。

Q: 如果我需要实时分析今天发生的搜索行为，但选了 **在控制台查看搜索报告与设置告警**，会怎样？  
A: 你会遇到 **T+1 延迟**——当天数据要到次日才能在 **Statistical Reports** 中查看，无法满足实时分析需求。

Q: 如果我想导出原始搜索日志到公司数据仓库，但用了 **在控制台查看搜索报告与设置告警**，会怎样？  
A: 你将无法导出原始数据，因为该路径 **仅提供可视化图表**，不支持数据导出或 API 访问。

Q: 如果我调用 `ListStatisticLogs` 时指定了 `error` 模块，会发生什么？  
A: 虽然文档提及 `error module`，但该模块 **未实际支持**，你只能成功获取 `hot module`（热词排名）数据。

Q: 使用 **通过 API 分析慢查询与缓存** 时，是否需要修改查询语句？  
A: 是的，必须显式添加 `searcher_cache` 或 `cache clause` 才能启用缓存，且需通过 `config clause` 管理 **query analysis** 规则。

Q: **在控制台查看搜索报告与设置告警** 能看到用户留存率吗？  
A: 仅当你在搜索请求中包含 `user_id` 字段，且已上传行为数据并启用数据收集功能时，才能在 **Business Operation Report** 中查看相关指标。

Q: 如果我需要程序化获取 A/B 测试报告，但选了 **在控制台查看搜索报告与设置告警**，会怎样？  
A: 你将无法通过脚本或 API 获取数据，因为该路径 **不支持自动化脚本访问**，必须通过控制台手动操作。

Q: 如果我对数据实时性要求高（比如需要分钟级延迟），但选了 **通过 API 查询日志统计与报表**，会怎样？  
A: 你仍会遇到 **T+1 延迟**，因为该 API 也受底层数据生成机制限制，无法提供实时数据。

## 相关 Skill (Related Detail Skills)

- `skills/es/api/es-query/SKILL.md` — 通过 API 分析慢查询与缓存
- `skills/es/guide/es-analytics/SKILL.md` — 在控制台查看搜索报告与设置告警
- `skills/es/api/es-log/SKILL.md` — 通过 API 查询日志统计与报表