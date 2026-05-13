---
name: opensearch-configure-search
description: |
  This skill helps users choose the right path to Configure geospatial search. It covers 2 alternative approaches: [通过API执行地理空间查询, 在控制台体验“附近的人”搜索], comparing trade-offs in [功能完整性, 开发成本, 适用场景, 可扩展性]. Use this skill BEFORE diving into implementation details — it routes you to the appropriate detail skill based on your situation.
  Trigger: how to do geo search, geospatial search setup, configure geo search, 地理空间搜索配置, nearby people search, 附近的人功能, geo polygon query, 地理围栏, distance calculation, 计算两点距离, point in polygon, 判断点是否在区域内, OpenSearch geo API, 控制台测试geo, geo without code, vector and geo together, geo functions in OpenSearch, OpenSearch地理搜索, geo query API, 使用控制台做geo搜索, deploy geo search, geo search POC, geo search demo, geo indexing, lon lat to GEO_POINT, StringCatenateExtractor usage, in_polygon example, circle() query, distance() function, Index Schema, enable geospatial search, set up nearby search, 开启地理搜索, 搭建附近的人功能, how to configure geo search, 怎么设置地理围栏, 如何做附近搜索, geo search 怎么弄, can I use geo queries, 支持地理搜索吗, OpsGeoPoint usage, GEO_POINT format, in_query_polygon example, geosearch typo, geosptial search, 地理搜素配置, 附近人功能实现, 搞定地理搜索, get geo search working, 弄好附近的人, 用 OpenSearch 做 geo, geo search with console, deploy geo 搜索, geo indexing setup, calculate distance OpenSearch, geo query in 控制台, geo-fence support, 圈一块区域, 按地理位置过滤, distance calc coords, 限制搜索范围, 地理查询 控制台, geo fence, 地图圈区域, 地理位置过滤结果, 搜索范围 圈内, 跑地理查询
---

# OpenSearch 配置地理空间搜索 (Configure geospatial search)

> 这是一个**路径选择 skill**：帮你在多种实现方式之间做选择。具体操作请跳转到下方推荐的 detail skill。  
> This is a **routing skill**: it helps you pick the right approach. Once you've picked a path, jump to the recommended detail skill for step-by-step instructions.

## 我想做什么 (What You Want to Do)

你想在 OpenSearch 中实现基于地理位置的搜索功能，例如“附近的人”、判断点是否在多边形内、计算球面距离，或构建地理围栏系统。

**典型用户问题 (Typical User Questions)**:
- 如何实现“附近的人”功能？
- Can I search within a polygon area?

## 决策树 (Decision Tree)

按你的情况选择最合适的路径：

- **如果** 你需要在生产应用中集成精确地理计算（如使用 `in_polygon`、`distance` 或自定义评分逻辑） → 使用 通过API执行地理空间查询 (跳转到 `skills/opensearch/api/opensearch-vector/SKILL.md`)
- **如果** 你的数据源包含分离的经纬度字段（如 `lon,lat`），且希望通过图形界面快速验证基础“附近的人”功能 → 使用 在控制台体验“附近的人”搜索 (跳转到 `skills/opensearch/guide/opensearch-geo/SKILL.md`)
- **如果** 你需要执行动态多边形查询（如 `in_query_polygon`）或结合向量与地理联合检索 → 使用 通过API执行地理空间查询 (跳转到 `skills/opensearch/api/opensearch-vector/SKILL.md`)
- **否则 (default)** → 使用 **在控制台体验“附近的人”搜索**，适合快速原型验证和无需编码的演示场景。

## 路径对比 (Path Comparison)

| 路径 (Path) | 适合场景 (Best For) | 复杂度 (Complexity) | 需要写代码 (Code Required) | 自动化友好 (Automation) | 关键事实 (Key Fact) | 详细 Skill |
|------------|---------------------|---------------------|---------------------------|------------------------|---------------------|-----------|
| 通过API执行地理空间查询 | 需要在应用中集成精确的地理计算（如距离、多边形包含判断）或批量处理。 | medium | Yes | Yes | 地理函数必须嵌入OpenSearch查询字符串中，通过 `/openapi/ha3/instances/{instanceId}/vector-query` 调用 | `opensearch/api/opensearch-vector` |
| 在控制台体验“附近的人”搜索 | 快速验证地理搜索功能或进行原型演示，无需编码。 | low | No | No | 必须使用 `StringCatenateExtractor` 将分离的 `lon,lat` 字段合并为 `GEO_POINT` 格式 | `opensearch/guide/opensearch-geo` |

## 路径详解 (Path Details)

### 路径 1: 通过API执行地理空间查询

**适合 (Best For)**: 需要在应用中集成精确的地理计算（如距离、多边形包含判断）或批量处理。

**简要说明 (Brief Description)**: 该路径使用 OpenSearch Vector Search Edition 的 REST API 执行地理空间计算，支持 `in_polygon`、`in_query_polygon`、`distance` 等函数，并通过 `OpsGeoPoint` 类型进行球面距离计算。查询需通过 POST 请求发送至 `/openapi/ha3/instances/{instanceId}/vector-query`，并在请求体中以 `kvpairs` 形式传递参数，认证方式为 `Authorization: Bearer`。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 支持区域 (Regions): cn-hangzhou, cn-shanghai, cn-beijing
- 认证方式 (Auth): Authorization: Bearer

**何时选这条路 (When to Use)**:
- 需要在应用程序中集成精确的地理计算（如判断点是否在多边形内、计算球面距离）
- 需要批量处理地理空间查询或与其他API集成
- 需要自定义评分逻辑（通过Cava scorer结合ProximaScore和OpsGeoPoint）

**何时不要选 (When NOT to Use)**:
- 用户希望无需编码快速验证地理搜索功能（应选择控制台路径）
- 数据源中的经纬度是分开的字段，且没有能力在应用层进行预处理合并
- 不熟悉OpenSearch查询语法和API调用方式

**已知限制 (Known Limitations)**:
- 地理空间函数（如 `in_polygon`、`distance`）不能作为独立REST API调用，必须嵌入在OpenSearch查询字符串中使用
- 向量查询需要预先配置好向量索引和embedding模型，且维度必须匹配
- 地理坐标字段必须使用 `GEO_POINT` 类型并启用 Geographic Location Analyzer 才能支持空间查询

**→ 详细操作 (Detailed Steps)**: See `skills/opensearch/api/opensearch-vector/SKILL.md`

### 路径 2: 在控制台体验“附近的人”搜索

**适合 (Best For)**: 快速验证地理搜索功能或进行原型演示，无需编码。

**简要说明 (Brief Description)**: 该路径通过 OpenSearch 控制台图形化配置 `GEO_POINT` 字段，使用 `Geographic Location Analyzer` 和 `Data Processing Plug-ins`（如 `StringCatenateExtractor`）将分离的经纬度字段（`lon,lat`）合并为地理点格式，并支持基础的 `circle()` 和 `distance()` 查询，用于实现“Search for People Nearby”功能。配置过程依赖于 **Index Schema** 定义，确保字段类型正确。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 前提条件 (Prerequisites): An OpenSearch Industry Algorithm Edition application, Source data that includes separate longitude and latitude fields
- 认证方式 (Auth): Console SSO

**何时选这条路 (When to Use)**:
- 用户希望快速验证地理搜索功能或进行原型演示
- 数据源已包含分离的经纬度字段，且希望通过图形界面配置合并
- 只需要基础的“附近的人”圆形范围搜索功能

**何时不要选 (When NOT to Use)**:
- 需要执行复杂的地理空间计算（如动态多边形查询、精确距离排序）
- 需要将地理搜索集成到自动化工作流或应用程序中
- 需要自定义地理位置相关的评分和排序逻辑

**已知限制 (Known Limitations)**:
- 必须使用 `StringCatenateExtractor` 等数据处理插件将分离的经纬度字段合并为 `GEO_POINT` 格式，无法直接使用原始分离字段
- 修改 `GEO_POINT` 字段配置后可能需要重新索引数据
- 仅支持基础的地理空间查询（如圆形范围查询），不支持复杂的多边形动态查询（需API路径）
- 无法进行自定义评分逻辑开发（如结合其他信号的复合排序）

**→ 详细操作 (Detailed Steps)**: See `skills/opensearch/guide/opensearch-geo/SKILL.md`

## 路径对比维度说明 (Comparison Dimensions Explained)

- **功能完整性**：API 路径支持 `in_polygon`、`in_query_polygon` 等高级函数，而控制台仅支持 `circle()` 和 `distance()`，功能受限。
- **开发成本**：控制台路径无需编码，适合非开发者；API 路径需熟悉 OpenSearch 查询语法和 REST 调用，开发成本较高。
- **适用场景**：控制台适用于 POC 和演示；API 适用于生产环境集成和批量处理。
- **可扩展性**：API 路径支持自动化、自定义评分和复杂查询，可扩展性强；控制台路径无法嵌入 CI/CD 或程序化调用。

## 常见问题 (FAQ)

Q: 我应该用哪个路径开始？  
A: 如果你只是想快速验证“附近的人”功能且数据有分离的经纬度字段，从**控制台路径**开始；如果你要构建生产级地理搜索服务（如支持多边形围栏或精确距离排序），直接使用**API 路径**。

Q: 如果我的数据只有分离的 `lon` 和 `lat` 字段，但用了 API 路径且没做预处理，会怎样？  
A: 地理查询会失败，因为 API 要求字段必须是 `GEO_POINT` 类型。你必须在应用层将 `lon,lat` 合并为 `"lat,lon"` 字符串格式，或改用控制台的 `StringCatenateExtractor` 插件。

Q: 如果我需要动态传入多边形顶点做围栏查询（如 `in_query_polygon`），但选了控制台路径，会怎样？  
A: 你会无法实现该功能，因为控制台仅支持静态圆形范围查询（`circle()`），不支持动态多边形查询。必须使用 API 路径并通过 `in_query_polygon` 函数实现。

Q: 控制台配置的 `GEO_POINT` 字段能否直接用于 API 查询？  
A: 可以，只要字段类型正确且启用了 `Geographic Location Analyzer`，API 路径也能使用该字段。但反向不成立——API 创建的索引若未在控制台同步配置，可能无法在图形界面操作。

Q: 使用 API 路径时，是否必须同时使用向量搜索？  
A: 不一定。虽然路径名为 `vector-query`，但你可以仅使用其中的地理函数（如 `distance`、`OpsGeoPoint`），前提是实例支持 Vector Search Edition。纯地理查询无需向量模型。

Q: 如果你希望执行动态多边形查询（如 `in_query_polygon`）但选择了控制台路径，会怎样？  
A: 你会遇到功能缺失，因为控制台路径仅支持 `circle()` 查询，不支持动态多边形。必须切换到 API 路径。

Q: 如果你的数据源包含分离的 `lon,lat` 字段但没有使用 `StringCatenateExtractor` 插件就尝试控制台路径，会怎样？  
A: 地理搜索将无法正常工作，因为控制台要求输入字段必须是合并后的 `GEO_POINT` 类型，而分离字段无法被直接解析。

## 相关 Skill (Related Detail Skills)

- `skills/opensearch/api/opensearch-vector/SKILL.md` — 通过API执行地理空间查询
- `skills/opensearch/guide/opensearch-geo/SKILL.md` — 在控制台体验“附近的人”搜索