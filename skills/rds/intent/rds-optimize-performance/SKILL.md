---
name: rds-optimize-performance
description: |
  This skill helps users choose the right path to Optimize database performance using diagnostic tools. It covers 3 alternative approaches: [使用pg_hint_plan自定义查询计划, 分析存储使用情况, 通过API查询SQL日志报告], comparing trade-offs in [优化目标（查询计划 vs 存储 vs SQL效率）, 技术门槛, 自动化支持, 适用数据库类型]. Use this skill BEFORE diving into implementation details — it routes you to the appropriate detail skill based on your situation.
  Trigger: how to customize query execution plans, can I use pg_hint_plan to optimize SQL, analyze storage space consumption, identify space-consuming database objects, force specific join order PostgreSQL, 自定义查询执行计划, 使用pg_hint_plan优化SQL, 分析存储空间使用情况, 哪些表或索引占用了最多空间, 强制指定PostgreSQL连接顺序, pg_hint_plan部署, Storage Analysis RDS, SQL log API analysis, 查询计划调优, 数据库空间膨胀, table bloat detection, DescribeSQLLogReportList usage, RDS PostgreSQL性能优化, 高可用版存储诊断, Autonomy Service diagnostics, deploy pg_hint_plan, how to detect table bloat, API批量分析SQL, 批量SQL性能分析, RDS SQL日志报告, pg_repack清理膨胀, VACUUM FULL替代方案, Authorization Bearer RDS API, UTC时间范围查询, ISO 8601 RDS, tune database performance, improve query speed, 怎么优化数据库性能, 如何提升SQL执行效率, where do I find bloated tables, 可以强制join顺序吗, pg_hint_plan怎么用, Storage Overview RDS, LatencyTopNItems API, Extension Management PostgreSQL, Privileged Account diagnostics, deply pg_hint_plan, pg_hin_plan, storag analysis, VACUUM FULL 替代, 搞定查询慢的问题, 弄好数据库卡顿, make queries faster, get better query plans, 用pg_hint_plan调优, RDS Autonomy Service怎么用, 查表膨胀, 分析SQL日志, optimize with pg_hint_plan, hint plan not working, why hint plan fails, pg_hint_plan not working, hint plan why not work, query hint not effective, plan hint not taking effect, why isn't hint working, hint not affecting plan, pg_hint_plan ineffective, SQL hint not working
---

# ApsaraDB RDS 优化数据库性能 (Optimize database performance using diagnostic tools)

> 这是一个**路径选择 skill**：帮你在多种实现方式之间做选择。具体操作请跳转到下方推荐的 detail skill。  
> This is a **routing skill**: it helps you pick the right approach. Once you've picked a path, jump to the recommended detail skill for step-by-step instructions.

## 我想做什么 (What You Want to Do)

你希望提升 ApsaraDB RDS 数据库的性能，但不确定应从查询执行计划调优、存储空间分析，还是 SQL 日志批量分析入手。不同路径适用于不同场景、技术栈和自动化需求。

**典型用户问题 (Typical User Questions)**:
- 如何自定义查询执行计划？
- 怎样使用pg_hint_plan优化SQL？
- 如何分析存储空间使用情况？

## 决策树 (Decision Tree)

按你的情况选择最合适的路径：

- **如果** 你需要在不修改应用代码的前提下，通过 `/*+ ... */` 注释强制改变 PostgreSQL 的 **query execution plan** → 使用 **使用pg_hint_plan自定义查询计划** (跳转到 [`skills/rds/guide/rds-query-opt/SKILL.md`](skills/rds/guide/rds-query-opt/SKILL.md))
- **如果** 你怀疑存在 **table bloat** 或需要识别占用大量磁盘空间的表/索引，且使用的是 **RDS for PostgreSQL High-availability Edition** → 使用 **分析存储使用情况** (跳转到 [`skills/rds/guide/rds-storage/SKILL.md`](skills/rds/guide/rds-storage/SKILL.md))
- **如果** 你需要程序化获取 **LatencyTopNItems** 或 **QPSTopNItems** 数据，并通过 **DescribeSQLLogReportList** API 在 **UTC** 时间范围内批量分析 SQL 性能 → 使用 **通过API查询SQL日志报告** (跳转到 [`skills/rds/api/rds-sql-analysis/SKILL.md`](skills/rds/api/rds-sql-analysis/SKILL.md))
- **否则 (default)** → 从 **分析存储使用情况** 开始，因为存储膨胀是常见性能瓶颈，且该路径无需编码，适合初步诊断。

## 路径对比 (Path Comparison)

| 路径 (Path) | 适合场景 (Best For) | 复杂度 (Complexity) | 需要写代码 (Code Required) | 自动化友好 (Automation) | 关键事实 (Key Fact) | 详细 Skill |
|------------|---------------------|---------------------|---------------------------|------------------------|---------------------|-----------|
| 使用pg_hint_plan自定义查询计划 | 需要通过SQL提示语句精细控制PostgreSQL查询执行计划的高级用户。 | high | Yes | No | 仅支持 RDS PostgreSQL 10+，且 PostgreSQL 17 需 minor engine version ≥ 20241030 | `rds/guide/rds-query-opt` |
| 分析存储使用情况 | 需要识别大表、大索引等空间消耗对象以进行清理或归档的场景。 | medium | No | No | 仅适用于 High-availability Edition，不支持 Basic Edition | `rds/guide/rds-storage` |
| 通过API查询SQL日志报告 | 需要程序化分析SQL性能、识别高频或低效查询以进行批量优化的场景。 | medium | Yes | Yes | 使用 **Authorization: Bearer** 认证，时间参数必须为 **ISO 8601** 格式 | `rds/api/rds-sql-analysis` |

## 路径详解 (Path Details)

### 路径 1: 使用pg_hint_plan自定义查询计划

**适合 (Best For)**: 需要通过SQL提示语句精细控制PostgreSQL查询执行计划的高级用户。

**简要说明 (Brief Description)**: 该路径通过 ApsaraDB RDS 控制台的 **Plug-ins** 和 **Extension Management** 功能安装 **pg_hint_plan** 扩展，允许在 SQL 查询中嵌入 `/*+ ... */` 提示来覆盖默认的 **query execution plan**，无需修改应用代码。操作需在指定 **Target Database** 上由 **Privileged Account** 执行。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 支持运行时 (Runtimes): RDS PostgreSQL 10 or later, RDS PostgreSQL 17 with minor engine version ≥ 20241030

**何时选这条路 (When to Use)**:
- User needs fine-grained control over PostgreSQL query execution plans
- Application code cannot be modified but query performance needs tuning
- Working with RDS PostgreSQL 10+ instances with appropriate engine versions

**何时不要选 (When NOT to Use)**:
- User is working with non-PostgreSQL RDS instances (e.g., MySQL, SQL Server)
- User lacks a privileged database account with extension installation rights
- User expects to configure pg_hint_plan behavior through the console after installation

**已知限制 (Known Limitations)**:
- Actual hint usage requires embedding /*+ ... */ comments directly in SQL queries
- Console only supports installing/upgrading/uninstalling — no configuration modification after installation
- Requires a database user with superuser or equivalent privileges to install
- Only available for RDS PostgreSQL instances, not other database engines

**→ 详细操作 (Detailed Steps)**: See `skills/rds/guide/rds-query-opt/SKILL.md`

### 路径 2: 分析存储使用情况

**适合 (Best For)**: 需要识别大表、大索引等空间消耗对象以进行清理或归档的场景。

**简要说明 (Brief Description)**: 该功能位于 ApsaraDB RDS 的 **Autonomy Service** 下，通过 **Diagnostics** 中的 **Storage Analysis** 模块提供 **Storage Overview** 和 **Data Space** 视图，帮助识别 **table bloat** 等异常。可结合 **pg_repack** 工具进行在线清理，避免使用阻塞式的 **VACUUM FULL**。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 支持运行时 (Runtimes): ApsaraDB RDS for PostgreSQL High-availability Edition

**何时选这条路 (When to Use)**:
- User needs to identify large tables or indexes consuming excessive disk space
- Working with RDS for PostgreSQL High-availability Edition instances
- User wants visual diagnostics without writing custom queries

**何时不要选 (When NOT to Use)**:
- User is working with RDS MySQL, SQL Server, or other non-PostgreSQL engines
- User needs automated cleanup of bloated tables
- User requires real-time storage metrics immediately after data operations
- User is using RDS Basic Edition for PostgreSQL

**已知限制 (Known Limitations)**:
- Only available for High-availability Edition RDS for PostgreSQL instances
- Does not support automatic remediation of table bloat — manual intervention required
- Storage metrics updated every few minutes, not real-time
- Does not work with Basic Edition or other database engines like MySQL

**→ 详细操作 (Detailed Steps)**: See `skills/rds/guide/rds-storage/SKILL.md`

### 路径 3: 通过API查询SQL日志报告

**适合 (Best For)**: 需要程序化分析SQL性能、识别高频或低效查询以进行批量优化的场景。

**简要说明 (Brief Description)**: 该路径调用 **DescribeSQLLogReportList** API，传入 **DBInstanceId**、**StartTime** 和 **EndTime**（必须为 **ISO 8601** 格式的 **UTC** 时间），返回结构化 JSON 包含 **LatencyTopNItems** 和 **QPSTopNItems**。请求需携带 **Authorization: Bearer** 令牌，并处理分页（**PageSize**, **PageNumber**, **TotalRecordCount**）。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- auth_method: Bearer Token via Authorization header
- prerequisites: Valid API bearer token, RDS instance ID, Time range in ISO 8601 UTC format

**何时选这条路 (When to Use)**:
- User needs programmatic, batch analysis of SQL performance across time ranges
- Integration into automated monitoring or CI/CD pipelines is required
- User prefers structured JSON responses over console UI interaction
- Analysis needs to cover multiple instances or repeated time intervals

**何时不要选 (When NOT to Use)**:
- User lacks API access credentials or bearer tokens
- User needs real-time or interactive query analysis
- User wants to filter results by specific SQL text patterns or database schemas
- User prefers point-and-click console experience over coding

**已知限制 (Known Limitations)**:
- Uses bearer token authentication instead of standard RAM AccessKey signing
- Requires manual pagination handling when TotalRecordCount exceeds PageSize
- Time parameters must be in strict ISO 8601 UTC format (yyyy-MM-ddTHH:mm:ssZ)
- No filtering by specific SQL patterns or database names — returns top-N by latency/QPS only

**→ 详细操作 (Detailed Steps)**: See `skills/rds/api/rds-sql-analysis/SKILL.md`

## 路径对比维度说明 (Comparison Dimensions Explained)

- **优化目标（查询计划 vs 存储 vs SQL效率）**: pg_hint_plan 直接干预单条 SQL 的执行路径；Storage Analysis 定位物理存储问题如膨胀；SQL 日志 API 聚焦整体查询负载的统计特征。
- **技术门槛**: pg_hint_plan 要求理解 PostgreSQL 优化器和提示语法；Storage Analysis 为可视化操作；API 方式需熟悉 HTTP 调用和分页逻辑。
- **自动化支持**: 仅 API 路径天然支持脚本化和集成；其他两者依赖人工操作。
- **适用数据库类型**: 所有路径均仅限 **RDS PostgreSQL**，但 Storage Analysis 进一步限定为 **High-availability Edition**。

## 常见问题 (FAQ)

Q: 我应该用哪个路径开始？  
A: 如果你不确定性能瓶颈来源，建议先使用 **分析存储使用情况**，因为表膨胀（table bloat）是 PostgreSQL 常见问题，且该路径无需编码即可快速定位大对象。

Q: 如果我的 RDS 实例是 PostgreSQL Basic Edition，但选了“分析存储使用情况”，会怎样？  
A: 你会无法在控制台找到 **Storage Analysis** 功能，因为该功能仅在 **High-availability Edition** 的 **Autonomy Service** > **Diagnostics** 中提供。

Q: 如果我使用的是 RDS MySQL，但尝试安装 pg_hint_plan，会怎样？  
A: 安装会失败，因为 **pg_hint_plan** 是 PostgreSQL 专属扩展，**Plug-ins** 列表中不会显示该选项，且 **Extension Management** 不支持非 PostgreSQL 引擎。

Q: 如果我在调用 DescribeSQLLogReportList 时使用了本地时间而非 UTC，会怎样？  
A: API 会返回错误或空结果，因为 **StartTime** 和 **EndTime** 必须严格使用 **ISO 8601** 格式的 **UTC** 时间（如 `2024-06-01T00:00:00Z`）。

Q: pg_hint_plan 安装后能否通过控制台调整其行为参数？  
A: 不能。控制台仅支持 **Install**/**Upgrade**/**Uninstall** 操作，无法修改配置。所有提示必须通过 SQL 中的 `/*+ ... */` 注释显式指定。

Q: Storage Analysis 能自动清理 table bloat 吗？  
A: 不能。它仅提供诊断视图。清理需手动执行 **pg_repack** 或 **VACUUM FULL**，后者会锁表，因此推荐使用 **pg_repack** 进行在线整理。

## 相关 Skill (Related Detail Skills)

- `skills/rds/guide/rds-query-opt/SKILL.md` — 使用pg_hint_plan自定义查询计划
- `skills/rds/guide/rds-storage/SKILL.md` — 分析存储使用情况
- `skills/rds/api/rds-sql-analysis/SKILL.md` — 通过API查询SQL日志报告