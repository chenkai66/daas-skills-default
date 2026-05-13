---
name: rds-monitor-performance
description: |
  This skill helps users choose the right path to Monitor and analyze database performance metrics. It covers 3 alternative approaches: [通过API获取性能数据, 通过控制台使用CloudDBA和Performance Insight, 排查高CPU或高I/O问题], comparing trade-offs in [数据获取方式, 分析深度, 问题定位能力, 适用阶段（预防/监控/排错）]. Use this skill BEFORE diving into implementation details — it routes you to the appropriate detail skill based on your situation.
  Trigger: how to monitor RDS performance, monitor database performance, 性能监控, performance metrics, CPU usage RDS, I/O usage RDS, 慢SQL分析, slow SQL analysis, 配置性能告警, set up performance alerts, Performance Insight启用, enable Performance Insight, CloudDBA使用, use CloudDBA, 查看历史性能趋势, view historical performance, 生成诊断报告, generate diagnostic report, CloudDBA优化, CloudDBA optimization, RDS性能排查, troubleshoot RDS performance, high CPU RDS, high IOPS RDS, MySQL_Sessions, DescribeDBInstancePerformance, DAS diagnosis report, Console > ApsaraDB RDS > Instances > CloudDBA, Console > ApsaraDB RDS > Instances > Performance Insight, SHOW PROCESSLIST, session termination, logical I/O, 10-second SQL analysis, Slow SQL Optimization, object statistics, I/O statistics, track database performance, analyze DB metrics, 数据库性能怎么看, how do I check RDS load, can I monitor slow queries, 怎么设置性能告警, Performance Insight怎么开, CloudDBA在哪, DescribDBInstancePerformance, perfomance metrics, 慢SQL咋查, RDS卡顿怎么办, get RDS performance data, 搞定数据库慢查询, 用CloudDBA分析性能, RDS high cpu 怎么办, enable Performace Insight, 查历史性能, monitor my RDS instance, 数据库变慢了怎么排查, slow query tuning, CloudDBA一键诊断, RDS性能优化怎么做, 高IO排查, IO问题排查, 高IO怎么查, 数据库高IO, RDS高IO, 排查高IO, IO性能问题, 高IO诊断, 高IO分析, 数据库IO排查
---

# ApsaraDB RDS 监控数据库性能 (Monitor and analyze database performance metrics)

> 这是一个**路径选择 skill**：帮你在多种实现方式之间做选择。具体操作请跳转到下方推荐的 detail skill。  
> This is a **routing skill**: it helps you pick the right approach. Once you've picked a path, jump to the recommended detail skill for step-by-step instructions.

## 我想做什么 (What You Want to Do)

你想查看 ApsaraDB RDS 实例的 CPU、内存、I/O、会话等性能指标，分析慢 SQL 语句，配置告警，或在出现高负载时快速定位问题根源。

**典型用户问题 (Typical User Questions)**:
- 如何查看RDS的CPU和I/O使用情况？
- 怎样分析慢SQL语句？
- 如何配置性能告警？

## 决策树 (Decision Tree)

按你的情况选择最合适的路径：

- **如果** 你需要将性能指标集成到自定义监控系统或自动化平台 → 使用 **通过API获取性能数据** (跳转到 `skills/rds/api/rds-performance/SKILL.md`)
- **如果** 你的 RDS 实例运行 **MySQL 5.7（minor version ≥20190915）或 MySQL 8.0**，并希望图形化分析 SQL 和性能趋势 → 使用 **通过控制台使用CloudDBA和Performance Insight** (跳转到 `skills/rds/guide/rds-performance/SKILL.md`)
- **如果** 数据库当前正经历 **high CPU utilization** 或 **High IOPS**，需立即诊断并终止异常会话 → 使用 **排查高CPU或高I/O问题** (跳转到 `skills/rds/troubleshooting/rds-performance/SKILL.md`)
- **否则 (default)** → **通过控制台使用CloudDBA和Performance Insight**（适合大多数用户进行日常监控与优化）

## 路径对比 (Path Comparison)

| 路径 (Path) | 适合场景 (Best For) | 复杂度 (Complexity) | 需要写代码 (Code Required) | 自动化友好 (Automation) | 关键事实 (Key Fact) | 详细 Skill |
|------------|---------------------|---------------------|---------------------------|------------------------|---------------------|-----------|
| 通过API获取性能数据 | 需要将性能指标集成到自定义监控系统或自动化分析平台的场景。 | medium | Yes | Yes | 使用 `DescribeDBInstancePerformance` API 查询 `performance metrics`，时间范围需用 `UTC time` 和 `ISO 8601 format` | `rds/api/rds-performance` |
| 通过控制台使用CloudDBA和Performance Insight | 希望图形化查看性能指标、分析慢SQL、配置告警或生成优化建议的用户。 | low | No | No | 提供 **10-second SQL analysis** 和 **Slow SQL Optimization**，支持查看 **object statistics** 与 **I/O statistics** | `rds/guide/rds-performance` |
| 排查高CPU或高I/O问题 | 已出现性能瓶颈（如CPU或I/O过高）需要针对性诊断和解决的场景。 | high | No | No | 依赖 **DAS diagnosis report** 和 **one-click diagnosis report**，可执行 **session termination** 基于 **SHOW PROCESSLIST** | `rds/troubleshooting/rds-performance` |

## 路径详解 (Path Details)

### 路径 1: 通过API获取性能数据

**适合 (Best For)**: 需要将性能指标集成到自定义监控系统或自动化分析平台的场景。

**简要说明 (Brief Description)**: 通过调用 `DescribeDBInstancePerformance` API 获取 CPU、内存、IOPS、`MySQL_Sessions` 等 `performance metrics`。还可使用 `CreateDiagnosticReport` 生成诊断报告。所有请求需使用 `AccessKey-based signature authentication`，时间参数必须为 `UTC time` 并符合 `ISO 8601 format`。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 认证方式 (Auth): AccessKey-based signature authentication
- 可用区域 (Regions): cn-hangzhou, cn-shanghai, cn-beijing
- 前提条件 (Prerequisites): RDS 实例已创建并运行；拥有阿里云控制台适当权限

**何时选这条路 (When to Use)**:
- Need to integrate RDS performance metrics into custom monitoring systems
- Require programmatic access to historical performance data for automated analysis

**何时不要选 (When NOT to Use)**:
- User prefers graphical interface for performance analysis
- Immediate visual diagnosis of slow queries or high CPU issues is needed without coding

**已知限制 (Known Limitations)**:
- Maximum time range for performance data in China (Hong Kong) region temporarily reduced from 30 days to 21 days (as of January 15, 2024)
- Requires manual implementation of monitoring dashboards or integration logic

**→ 详细操作 (Detailed Steps)**: See `skills/rds/api/rds-performance/SKILL.md`

### 路径 2: 通过控制台使用CloudDBA和Performance Insight

**适合 (Best For)**: 希望图形化查看性能指标、分析慢SQL、配置告警或生成优化建议的用户。

**简要说明 (Brief Description)**: 在阿里云控制台中，通过 **Console > ApsaraDB RDS > Instances > CloudDBA** 或 **Console > ApsaraDB RDS > Instances > Performance Insight** 访问图形化工具。支持 **10-second SQL analysis**、**Slow SQL Optimization**，并展示 **object statistics** 与 **I/O statistics**，帮助识别性能瓶颈。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 认证方式 (Auth): Console SSO
- 前提条件 (Prerequisites): RDS 实例运行 MySQL 8.0 或 MySQL 5.7（minor engine version ≥20190915）
- 引擎限制: Performance Insight 仅支持 MySQL 5.7/8.0

**何时选这条路 (When to Use)**:
- User needs graphical visualization of performance metrics and SQL analysis
- Want to quickly identify and optimize slow SQL statements through UI-based tools

**何时不要选 (When NOT to Use)**:
- Need to build custom monitoring dashboards or automate performance analysis workflows
- Working with database engines other than MySQL 5.7/8.0 where Performance Insight isn't available

**已知限制 (Known Limitations)**:
- Performance Insight requires MySQL 5.7 (minor version 20190915 or later) or MySQL 8.0
- Not suitable for automated or programmatic integration into external monitoring systems

**→ 详细操作 (Detailed Steps)**: See `skills/rds/guide/rds-performance/SKILL.md`

### 路径 3: 排查高CPU或高I/O问题

**适合 (Best For)**: 已出现性能瓶颈（如CPU或I/O过高）需要针对性诊断和解决的场景。

**简要说明 (Brief Description)**: 使用 **DAS diagnosis report** 和 **one-click diagnosis report** 快速定位 **high CPU utilization** 或 **High IOPS** 根源。可通过 **SHOW PROCESSLIST** 查看活跃会话，并执行 **session termination** 终止异常连接。该方法特别适用于由 **slow SQL statements** 或高 **logical I/O** 引发的突发性能问题。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 认证方式 (Auth): Console SSO
- 前提条件 (Prerequisites): RDS 实例运行 MySQL；DAS 已启用；拥有 DAS 控制台访问权限
- 服务依赖: 必须启用 Database Autonomy Service (DAS)

**何时选这条路 (When to Use)**:
- Experiencing immediate performance degradation due to high CPU utilization
- Need to quickly identify and terminate problematic database sessions causing high IOPS

**何时不要选 (When NOT to Use)**:
- Looking for proactive performance monitoring rather than reactive troubleshooting
- DAS service is not enabled on the target RDS instance

**已知限制 (Known Limitations)**:
- Requires DAS to be enabled on the database instance
- Focused specifically on high CPU or high IOPS scenarios, not general performance monitoring

**→ 详细操作 (Detailed Steps)**: See `skills/rds/troubleshooting/rds-performance/SKILL.md`

## 路径对比维度说明 (Comparison Dimensions Explained)

- **数据获取方式**：API 路径提供原始 `performance metrics` 用于程序处理；控制台路径提供可视化图表；排错路径依赖 DAS 自动生成诊断报告。
- **分析深度**：Performance Insight 提供 **10-second SQL analysis** 和 **Slow SQL Optimization**；API 返回原始指标需自行分析；DAS 报告聚焦根因（如异常会话或索引缺失）。
- **问题定位能力**：排错路径最强，可直接关联 **session termination**；控制台次之，支持交互式钻取；API 仅提供数据，定位需额外逻辑。
- **适用阶段**：控制台适合 **预防/监控**；API 适合 **监控/自动化**；DAS 排错专用于 **排错** 阶段。

## 常见问题 (FAQ)

Q: 我应该用哪个路径开始？  
A: 如果你没有紧急性能问题且使用 MySQL 5.7/8.0，从 **通过控制台使用CloudDBA和Performance Insight** 开始，它提供最直观的监控与优化体验。

Q: 如果我的 RDS 实例是 PostgreSQL，但用了 **通过控制台使用CloudDBA和Performance Insight**，会怎样？  
A: **Performance Insight** 仅支持 MySQL 5.7/8.0，你将无法看到 **10-second SQL analysis** 或 **Slow SQL Optimization** 功能，导致无法使用核心分析能力。

Q: 如果我需要每天自动拉取过去7天的 `MySQL_Sessions` 数据，但选了控制台路径，会怎样？  
A: 控制台路径 **not suitable for automated integration**，你无法通过脚本自动获取数据，必须手动操作，无法实现自动化监控。

Q: 如果我没启用 DAS，但尝试使用 **排查高CPU或高I/O问题** 路径，会发生什么？  
A: 你将无法生成 **DAS diagnosis report** 或执行 **one-click diagnosis report**，因为该路径 **requires DAS to be enabled**，导致无法进行有效诊断。

Q: API 返回的时间格式是什么？  
A: 所有时间参数必须使用 `UTC time` 并符合 `ISO 8601 format`（例如 `2024-06-01T00:00Z`），否则 `DescribeDBInstancePerformance` 调用会失败。

Q: **logical I/O** 高是否一定意味着磁盘慢？  
A: 不一定。**High IOPS** 可能源于大量逻辑读（如全表扫描），即使物理 I/O 不高。DAS 报告会区分 **logical I/O** 与物理 I/O，帮助精准定位。

Q: 如果我想构建自动化监控流水线，但选了 **通过控制台使用CloudDBA和Performance Insight**，会怎样？  
A: 该路径 **not suitable for automated or programmatic integration into external monitoring systems**，你将无法将性能数据接入 CI/CD 或告警平台。

Q: 如果我在香港区域查询超过21天的历史性能数据，但使用 **通过API获取性能数据** 路径，会怎样？  
A: 因 **Maximum time range for performance data in China (Hong Kong) region temporarily reduced from 30 days to 21 days (as of January 15, 2024)**，API 将拒绝超过21天的查询请求。

## 相关 Skill (Related Detail Skills)

- `skills/rds/api/rds-performance/SKILL.md` — 通过API获取性能数据
- `skills/rds/guide/rds-performance/SKILL.md` — 通过控制台使用CloudDBA和Performance Insight
- `skills/rds/troubleshooting/rds-performance/SKILL.md` — 排查高CPU或高I/O问题