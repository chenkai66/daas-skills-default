---
name: opensearch-manage-sources
description: |
  This skill helps users choose the right path to Manage data sources. It covers 2 alternative approaches: [通过API管理数据源, 在控制台配置高级数据源], comparing trade-offs in [数据源类型支持, 配置复杂度, 自动化能力, 错误排查便利性]. Use this skill BEFORE diving into implementation details — it routes you to the appropriate detail skill based on your situation.
  Trigger: 怎么接入RDS, 如何同步数据库, connect RDS to OpenSearch, MaxCompute to OpenSearch, 分库分表配置, 跨区域数据源, 数据源连接验证, 控制台配置数据源, API管理数据源, manage data sources, configure data source, validate connection, sharded database, cross-region RDS, sync DB to OpenSearch, dataSourceType, params, Authorization: Bearer, appGroupIdentity, instanceId, dryRun, scroll_id, Modify Offline Application, Application Schema Creation Method, Data Source Type, RDS Instance ID, Database Name, Username, Password, Select Table, 配置MaxCompute, 数据源API, console data source setup, add data source, link external DB, 导入数据源, how to add data source, 怎么连数据库, 可以接RDS吗, data source setup, DataSource API, connnect RDS, synch DB, 搞掂数据源, 弄好数据同步, deploy data source, 用OpenSearch接MySQL, manage datasource, 数据源咋配, connect my DB, RDS连不上咋办, 配置数据源, data source config, 接入外部数据, sync data to OpenSearch, 怎么配置RDS, data soruce, managa data sources, 数据源设置, link RDS instance, OpenSearch 数据源, connect MaxCompute
---

# OpenSearch 管理数据源 (Manage data sources)

> 这是一个**路径选择 skill**：帮你在多种实现方式之间做选择。具体操作请跳转到下方推荐的 detail skill。  
> This is a **routing skill**: it helps you pick the right approach. Once you've picked a path, jump to the recommended detail skill for step-by-step instructions.

## 我想做什么 (What You Want to Do)

你想将外部数据（如 RDS、PolarDB、MaxCompute）接入 OpenSearch，用于构建搜索或分析应用，并需要决定是通过程序化 API 还是图形化控制台来配置和管理这些数据源。

**典型用户问题 (Typical User Questions)**:
- 如何将RDS接入OpenSearch？
- How to connect MaxCompute to OpenSearch?
- 控制台能配置分库分表吗？
- Is there an API to manage data sources?

## 决策树 (Decision Tree)

按你的情况选择最合适的路径：

- **如果** 你需要配置**分库分表的 RDS/PolarDB**（表名含通配符如 `table_*`）或**MaxCompute**（需处理分区和 DONE 文件） → 使用 **在控制台配置高级数据源** (跳转到 `skills/opensearch/guide/opensearch-integration/SKILL.md`)
- **如果** 你需要设置**跨区域 RDS 数据源**（需 DTS 服务） → 使用 **在控制台配置高级数据源** (跳转到 `skills/opensearch/guide/opensearch-integration/SKILL.md`)
- **如果** 你使用**标准单库单表数据库**且需通过脚本或 CI/CD **自动化创建/验证数据源** → 使用 **通过API管理数据源** (跳转到 `skills/opensearch/api/opensearch-data/SKILL.md`)
- **否则 (default)** → **通过API管理数据源**，适用于大多数可脚本化的标准数据源场景，具备更好的集成灵活性。

## 路径对比 (Path Comparison)

| 路径 (Path) | 适合场景 (Best For) | 复杂度 (Complexity) | 需要写代码 (Code Required) | 自动化友好 (Automation) | 关键事实 (Key Fact) | 详细 Skill |
|------------|---------------------|---------------------|---------------------------|------------------------|---------------------|-----------|
| 通过API管理数据源 | 需要通过程序创建、验证或修改数据源，适合自动化部署场景。 | medium | Yes | Yes | 所有参数（如 `params`）必须为 URL 编码的 JSON 字符串；认证需 `Authorization: Bearer` 头 | `opensearch/api/opensearch-data` |
| 在控制台配置高级数据源 | 需要配置分库分表、跨区域或MaxCompute等复杂数据源，使用图形向导更直观。 | medium | No | No | 分库分表要求表命名规范且分片数 ≤10；MaxCompute 需与 OpenSearch 同账号 | `opensearch/guide/opensearch-integration` |

## 路径详解 (Path Details)

### 路径 1: 通过API管理数据源

**适合 (Best For)**: 需要通过程序创建、验证或修改数据源，适合自动化部署场景。

**简要说明 (Brief Description)**: 使用 OpenSearch Data Management APIs 通过 HTTP 请求管理数据源。调用时需提供 `appGroupIdentity`、`instanceId`、`dataSourceType` 等参数，其中 `params` 字段必须是 URL 编码的 JSON 字符串，并通过 `Authorization: Bearer` 头进行身份验证。支持 `dryRun` 模式验证配置，以及使用 `scroll_id` 分页获取结果。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 认证方式 (Auth): Bearer Token via Authorization header

**何时选这条路 (When to Use)**:
- Need to automate data source creation/validation in CI/CD pipelines
- Building custom ETL workflows that require programmatic control over data ingestion
- Integrating OpenSearch data management into existing codebases using SDKs or direct API calls

**何时不要选 (When NOT to Use)**:
- Configuring complex sharded databases (RDS/PolarDB) which require visual table selection and schema mapping
- Setting up cross-region data sources that need DTS service integration via console
- Working with MaxCompute data sources where console provides guided configuration for partition filtering and DONE file handling

**已知限制 (Known Limitations)**:
- Requires manual construction of HTTP requests with proper authentication headers
- Parameters like 'params' for data source configuration must be URL-encoded JSON strings
- No built-in UI for validation or configuration — all operations must be scripted
- Limited to synchronous API calls; no asynchronous or streaming support mentioned

**→ 详细操作 (Detailed Steps)**: See `skills/opensearch/api/opensearch-data/SKILL.md`

### 路径 2: 在控制台配置高级数据源

**适合 (Best For)**: 需要配置分库分表、跨区域或MaxCompute等复杂数据源，使用图形向导更直观。

**简要说明 (Brief Description)**: 通过 OpenSearch 控制台的 **Modify Offline Application** 流程，选择 **Application Schema Creation Method**，指定 **Data Source Type**（如 RDS 或 MaxCompute），输入 **RDS Instance ID**、**Database Name**、**Username** 和 **Password**，然后使用 **Select Table** 功能可视化选择表并映射字段。对于跨区域场景，需额外 **Purchase DTS** 并配置任务。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 前提条件: 需 OpenSearch 高性能版或行业算法版应用；MaxCompute 项目需与 OpenSearch 应用同属一个阿里云账号；跨区域需激活 DTS 服务

**何时选这条路 (When to Use)**:
- Configuring sharded RDS/PolarDB databases where visual table selection and wildcard pattern matching (e.g., 'table_*') are needed
- Setting up cross-region data replication using DTS with guided console workflow
- Integrating MaxCompute data sources with partition filtering and DONE file handling through form-based UI

**何时不要选 (When NOT to Use)**:
- Need to automate data source management in scripts or CI/CD pipelines
- Working with unsupported data sources (MySQL, OSS, DRDS) that require manual JSON configuration
- Requiring programmatic validation of data sources before deployment

**已知限制 (Known Limitations)**:
- Only supports specific data source types: RDS, PolarDB, MaxCompute (does not support generic MySQL/OSS/DRDS without JSON configuration)
- Sharded database configuration requires tables to follow specific naming conventions and limits database shards to ≤10
- Cross-region data sources require purchasing and configuring DTS service separately
- MaxCompute integration requires same Alibaba Cloud account for both MaxCompute project and OpenSearch application

**→ 详细操作 (Detailed Steps)**: See `skills/opensearch/guide/opensearch-integration/SKILL.md`

## 路径对比维度说明 (Comparison Dimensions Explained)

- **数据源类型支持**：控制台明确支持 RDS、PolarDB、MaxCompute 的复杂配置（如分库分表、DONE 文件），而 API 虽通用但需手动构造所有参数，对非标准源缺乏引导。
- **配置复杂度**：控制台通过图形向导降低复杂数据源（如带通配符的表名）的配置难度；API 要求开发者精确理解 `params` 结构并处理编码。
- **自动化能力**：API 天然适合脚本和 CI/CD 集成；控制台操作无法自动化，每次变更需人工介入。
- **错误排查便利性**：控制台提供即时连接测试和字段预览；API 错误需解析 HTTP 响应，调试成本更高。

## 常见问题 (FAQ)

Q: 我应该用哪个路径开始？  
A: 如果你使用标准单库单表且未来可能自动化，从 **通过API管理数据源** 开始；如果你用分库分表、MaxCompute 或跨区域 RDS，必须用 **在控制台配置高级数据源**。

Q: 如果我的数据库是分库分表（如 user_0 到 user_9）但用了 API 路径，会怎样？  
A: 你会遇到配置困难——API 要求手动拼接所有表名和分片逻辑，而控制台的 **Select Table** 支持通配符（如 `user_*`）自动匹配，避免遗漏或错误。

Q: 如果我需要在 CI/CD 中自动验证数据源连接，但选了控制台路径，会怎样？  
A: 你无法实现自动化——控制台操作无 API 对应，不能在流水线中执行 **dryRun** 或程序化验证，导致部署流程中断。

Q: MaxCompute 项目和 OpenSearch 应用不在同一个阿里云账号下，能用控制台配置吗？  
A: 不能。根据限制，MaxCompute 集成**必须**在同一账号下，否则控制台无法授权访问。此时即使强行配置也会失败。

Q: API 路径中的 `params` 字段格式容易出错吗？  
A: 是的。`params` 必须是 **URL 编码的 JSON 字符串**（如 `{"host":"xxx"}` 编码后传入），若直接传原始 JSON 会导致解析失败，且错误信息不直观。

Q: 跨区域 RDS 同步是否必须购买 DTS？  
A: 是的。控制台路径中，跨区域数据源会引导你 **Purchase DTS** 并配置任务，这是唯一支持的方式；API 路径不提供 DTS 集成能力。

## 相关 Skill (Related Detail Skills)

- `skills/opensearch/api/opensearch-data/SKILL.md` — 通过API管理数据源
- `skills/opensearch/guide/opensearch-integration/SKILL.md` — 在控制台配置高级数据源