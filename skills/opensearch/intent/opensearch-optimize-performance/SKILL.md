---
name: opensearch-optimize-performance
description: |
  This skill helps users choose the right path to Optimize search performance. It covers 2 alternative approaches: [通过API分析慢查询, 在控制台执行查询优化], comparing trade-offs in [自动化能力, 技术门槛, 操作便捷性, 集成灵活性]. Use this skill BEFORE diving into implementation details — it routes you to the appropriate detail skill based on your situation.
  Trigger: how to improve OpenSearch query latency, OpenSearch查询太慢怎么办, 提升OpenSearch查询速度, 优化搜索性能, OpenSearch性能调优, 慢查询分析, slow query analysis, 控制台能做查询优化吗, Is there an API for query optimization, Should I use API or console for query tuning, OpenSearch有哪些性能调优手段, 如何分析慢查询原因, Can I optimize search without changing code, ListSlowQueryCategories, StartSlowQueryAnalyzer, Feature Extensions, Routing Fields (Optional), Document Sorting Method for Inverted Indexes, Timeout Period, Exclusive application, Default Display Fields, Search Result Summary, UNIX timestamp, Authorization: Bearer, appGroupIdentity, categoryIndex, ListSlowQueryQueries, deploy query analyzer, 查询优化API, 控制台优化搜索, 搜索结果摘要配置, 加速OpenSearch查询, speed up OpenSearch search, 怎么优化搜索延迟, 如何让OpenSearch更快, can I tune queries in console, StartSlowQueryAnalyser, ListSlowQeuryQueries, 慢查询咋办, 搞快点搜索, make search faster, OpenSearch查得慢怎么整, 用控制台优化查询, optimize search via API, OpenSerch性能优化, opensearch query slow fix, 提速搜索性能, search performance tuning, 怎么分析慢查询, 如何不用改代码优化搜索, profiler在哪看, 查看profiler, 怎么看profiler, profiler查看位置, profiler在哪, 在哪里看profiler, profiler位置, 找profiler, profiler控制台
---

# OpenSearch 优化搜索性能 (Optimize search performance)

> 这是一个**路径选择 skill**：帮你在多种实现方式之间做选择。具体操作请跳转到下方推荐的 detail skill。  
> This is a **routing skill**: it helps you pick the right approach. Once you've picked a path, jump to the recommended detail skill for step-by-step instructions.

## 我想做什么 (What You Want to Do)

你希望降低 OpenSearch 查询延迟、减少 LCU 消耗，并快速定位或自动修复导致性能瓶颈的慢查询。

**典型用户问题 (Typical User Questions)**:
- 如何提升OpenSearch查询速度？
- OpenSearch查询太慢怎么办？

## 决策树 (Decision Tree)

按你的情况选择最合适的路径：

- **如果** 你需要将慢查询分析集成到 CI/CD 或脚本化监控系统中 → 使用 通过API分析慢查询 (跳转到 `skills/opensearch/api/opensearch-query_optimization/SKILL.md`)
- **如果** 你使用的是独享型（Exclusive application）集群，且希望通过图形界面配置 Routing Fields (Optional)、Document Sorting Method for Inverted Indexes 或进行 A/B Test → 使用 在控制台执行查询优化 (跳转到 `skills/opensearch/guide/opensearch-optimization/SKILL.md`)
- **如果** 你无编程能力，或希望直接查看可视化报告而非解析 JSON 响应 → 使用 在控制台执行查询优化 (跳转到 `skills/opensearch/guide/opensearch-optimization/SKILL.md`)
- **否则 (default)** → 在控制台执行查询优化（适合大多数初次优化场景，无需代码，操作直观）

## 路径对比 (Path Comparison)

| 路径 (Path) | 适合场景 (Best For) | 复杂度 (Complexity) | 需要写代码 (Code Required) | 自动化友好 (Automation) | 关键事实 (Key Fact) | 详细 Skill |
|------------|---------------------|---------------------|---------------------------|------------------------|---------------------|-----------|
| 通过API分析慢查询 | 需要程序化接入慢查询分析或集成到自动化运维流程中。 | medium | Yes | Yes | 所有 API 均为同步调用；仅支持 Bearer Token 认证 | `opensearch/api/opensearch-query_optimization` |
| 在控制台执行查询优化 | 希望使用图形界面快速诊断和优化查询，无需编写代码。 | low | No | No | 支持 A/B 测试；查询超时设置范围为 500–1500 毫秒 | `opensearch/guide/opensearch-optimization` |

## 路径详解 (Path Details)

### 路径 1: 通过API分析慢查询

**适合 (Best For)**: 需要程序化接入慢查询分析或集成到自动化运维流程中。

**简要说明 (Brief Description)**: OpenSearch Query Optimization API 是一组同步 RESTful 接口，用于程序化地列出慢查询类别（ListSlowQueryCategories）、检索具体慢查询（ListSlowQueryQueries）并启动慢查询分析任务（StartSlowQueryAnalyzer），以识别高 LCU 消耗的查询并获取 optimization suggestions。调用时需提供 appGroupIdentity 和 categoryIndex，并在 Authorization: Bearer <token> 头中传递令牌。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 认证方式 (Auth): Bearer Token via Authorization header
- 可用地域 (Regions): 未明确 (not specified)

**何时选这条路 (When to Use)**:
- 需要将慢查询分析集成到自动化运维流程或 CI/CD 管道中
- 已有脚本化监控系统，需通过 API 获取慢查询数据
- 团队具备开发能力，偏好代码而非图形界面操作

**何时不要选 (When NOT to Use)**:
- 用户无编程能力或不愿编写代码
- 需要即时交互式探索查询性能问题
- 希望直接在控制台查看可视化报告而无需解析 JSON 响应

**已知限制 (Known Limitations)**:
- AccessKey 认证在该路径下支持有限或需额外配置 — 请查阅 detail skill 确认
- 所有 API 均为同步调用，无法异步处理大规模分析任务
- 时间范围参数必须使用 UNIX timestamp（秒级精度），不支持自然语言时间表达式

**→ 详细操作 (Detailed Steps)**: See `skills/opensearch/api/opensearch-query_optimization/SKILL.md`

### 路径 2: 在控制台执行查询优化

**适合 (Best For)**: 希望使用图形界面快速诊断和优化查询，无需编写代码。

**简要说明 (Brief Description)**: OpenSearch 控制台提供图形界面操作路径，通过 Feature Extensions 启用 Slow Query Analysis、配置 Routing Fields (Optional)、设置 Document Sorting Method for Inverted Indexes 和 Timeout Period，并可定义 Default Display Fields 与 Search Result Summary。该功能支持 A/B Test，便于比较不同配置对搜索效果的影响。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- A/B 测试支持: Yes
- 前提条件: 需为 Exclusive application 或更高规格应用；已创建实例并上传数据；拥有索引 schema 访问权限

**何时选这条路 (When to Use)**:
- 用户偏好图形界面操作，无需编写任何代码
- 需要快速诊断和优化查询性能问题
- 正在配置新应用的初始搜索设置（如 Default Display Fields、Search Result Summary）
- 需要进行 A/B Test 比较不同搜索配置效果

**何时不要选 (When NOT to Use)**:
- 需要将优化流程集成到自动化系统中
- 团队要求所有操作必须通过代码版本控制
- 应用非独享型规格，无法使用 Routing Fields (Optional) 等高级功能
- 需要精确控制分析时间范围（控制台可能不支持细粒度时间选择）

**已知限制 (Known Limitations)**:
- 专用集群高级功能（如路由字段配置）仅适用于 Exclusive application 或更高规格应用
- 查询超时设置有效范围限制在 500–1500 毫秒
- 无法自动化执行，每次优化需手动在控制台操作
- 慢查询分析功能需先启用“慢查询分析和读承诺”才能使用

**→ 详细操作 (Detailed Steps)**: See `skills/opensearch/guide/opensearch-optimization/SKILL.md`

## 路径对比维度说明 (Comparison Dimensions Explained)

- **自动化能力**：指能否通过脚本、CI/CD 或定时任务自动执行优化流程。API 路径支持自动化，控制台路径需人工操作。
- **技术门槛**：涉及是否需要编程能力。控制台路径为低门槛，API 路径要求熟悉 REST API 调用和 UNIX timestamp 格式。
- **操作便捷性**：控制台提供可视化报告和一键配置（如 Search Result Summary），比解析 JSON 响应更直观。
- **集成灵活性**：API 路径可嵌入任意系统，而控制台路径受限于浏览器操作，但支持 A/B Test 等独特功能。

## 常见问题 (FAQ)

Q: 我应该用哪个路径开始？  
A: 如果你是首次优化且无自动化需求，优先使用控制台路径；如果你已有监控系统或需每日自动分析慢查询，则选 API 路径。

Q: 如果我的应用不是 Exclusive application，但用了控制台路径中的 Routing Fields (Optional)，会怎样？  
A: 你会无法保存或应用该配置，因为 Routing Fields (Optional) 仅对独享型或更高规格应用开放。

Q: 如果我需要分析过去 2 小时的慢查询，但使用了 API 路径却传入了 "last 2 hours" 字符串，会怎样？  
A: 请求会失败，因为 API 要求时间范围必须是 UNIX timestamp（秒级整数），不支持自然语言时间表达式。

Q: 如果我想做 A/B Test 比较两种排序策略的效果，但选择了 API 路径，会怎样？  
A: 你无法通过 API 实现 A/B Test，因为该功能仅在控制台的 Feature Extensions 中提供。

Q: 控制台路径能查看慢查询的 optimization suggestions 吗？  
A: 可以，前提是已启用 Slow Query Analysis 功能，控制台会展示分析结果和优化建议，无需手动调用 StartSlowQueryAnalyzer。

Q: API 路径返回的慢查询数据包含哪些关键字段？  
A: 包括查询文本、LCU consumption、执行时长等，但需自行解析 JSON；而控制台直接可视化这些指标。

Q: 如果你无编程能力但选择了 API 路径，会怎样？  
A: 你将难以调用 ListSlowQueryCategories 或解析 JSON 响应，因为该路径要求编写代码并处理 UNIX timestamp。

Q: 如果你的应用是非独享型但选择了控制台路径并尝试配置 Routing Fields (Optional)，会怎样？  
A: 你将无法使用该功能，因为 Routing Fields (Optional) 仅适用于 Exclusive application 或更高规格应用。

## 相关 Skill (Related Detail Skills)

- `skills/opensearch/api/opensearch-query_optimization/SKILL.md` — 通过API分析慢查询
- `skills/opensearch/guide/opensearch-optimization/SKILL.md` — 在控制台执行查询优化