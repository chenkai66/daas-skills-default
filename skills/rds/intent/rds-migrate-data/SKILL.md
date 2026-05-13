---
name: rds-migrate-data
description: |
  This skill helps users choose the right path to Migrate database data to or between RDS instances. It covers 3 alternative approaches: [通过API发起和管理迁移任务, 通过控制台使用DTS迁移数据, 排查DTS迁移问题], comparing trade-offs in [自动化程度, 操作复杂度, 问题诊断支持, 适用阶段（准备/执行/排错）]. Use this skill BEFORE diving into implementation details — it routes you to the appropriate detail skill based on your situation.
  Trigger: migrate database to RDS, how to migrate on-premises DB to RDS, DTS migration, 数据库迁移, 迁移本地数据库到RDS, 使用DTS迁移, assess migration compatibility, 切换流量到新实例, cancel migration task, 迁移任务取消, DTS数量不一致, row count discrepancy, completed count exceeds total count, MySQL estimate, diagnose_dts_migration_discrepancy, migration completion, CreateCloudMigrationTask, Data Transfer Service (DTS), Console > DTS > Data Migration, schema migration, full data migration, incremental data migration, AccessKey-based signature authentication, https://rds.aliyuncs.com, DBInstanceName, SourceIpAddress, SourcePort, ActivateMigrationTargetInstance, DescribeCloudMigrationPrecheckResult, Test Connectivity and Proceed, Migration Types, Source Database Type, Target Instance, deply migration, 迁移排错, DTS错误排查, transfer database to RDS, move data to cloud database, 数据上云, how do I migrate my DB, 怎么把数据库迁到RDS, 可以用DTS迁移吗, Create Migration Task, DTS console, migarate, migarte, 迁移到RDS怎么做, 搞掂数据库迁移, 弄好RDS数据同步, 用DTS做迁移, migrate 我的数据库, RDS 迁移工具, data sync to RDS, 数据库搬上云, dts track changes, track changes not working, dts not working, dts track changes issue, track changes dts, dts changes not working, dts track not working, changes not working dts
---

# ApsaraDB RDS 迁移数据库数据 (Migrate database data to or between RDS instances)

> 这是一个**路径选择 skill**：帮你在多种实现方式之间做选择。具体操作请跳转到下方推荐的 detail skill。  
> This is a **routing skill**: it helps you pick the right approach. Once you've picked a path, jump to the recommended detail skill for step-by-step instructions.

## 我想做什么 (What You Want to Do)

将本地自建数据库或另一个云数据库的数据迁移到 ApsaraDB RDS 实例，或在 RDS 实例之间迁移数据，包括结构迁移、全量数据迁移和增量同步，并确保迁移过程可靠、可监控、可排错。

**典型用户问题 (Typical User Questions)**:
- 如何将本地数据库迁移到RDS？
- 怎样使用DTS迁移数据？
- How to assess migration compatibility before starting?
- What if there's a discrepancy in DTS migration counts?

## 决策树 (Decision Tree)

按你的情况选择最合适的路径：

- **如果** 你需要通过程序自动创建或批量调度多个迁移任务（例如集成到 CI/CD 或自研迁移平台） → 使用 **通过API发起和管理迁移任务** (跳转到 `skills/rds/api/rds-migration/SKILL.md`)
- **如果** 你首次迁移、希望图形化向导引导操作，或需要实时监控迁移进度（如 schema migration、full data migration、incremental data migration） → 使用 **通过控制台使用DTS迁移数据** (跳转到 `skills/rds/guide/rds-migration/SKILL.md`)
- **如果** 迁移任务已失败，或出现 **completed count exceeds total count**、**row count discrepancy** 等数据不一致问题 → 使用 **排查DTS迁移问题** (跳转到 `skills/rds/troubleshooting/rds-migration/SKILL.md`)
- **否则 (default)** → **通过控制台使用DTS迁移数据**，因为该路径提供可视化引导、兼容主流数据库（MySQL、PostgreSQL、SQL Server、MariaDB），适合大多数一次性迁移场景。

## 路径对比 (Path Comparison)

| 路径 (Path) | 适合场景 (Best For) | 复杂度 (Complexity) | 需要写代码 (Code Required) | 自动化友好 (Automation) | 关键事实 (Key Fact) | 详细 Skill |
|------------|---------------------|---------------------|---------------------------|------------------------|---------------------|-----------|
| 通过API发起和管理迁移任务 | 需要程序化创建迁移任务、集成到迁移平台或批量调度的场景。 | high | Yes | Yes | Requires **AccessKey-based signature authentication**; only documented for PostgreSQL and SQL Server | `rds/api/rds-migration` |
| 通过控制台使用DTS迁移数据 | 希望向导式操作、可视化监控迁移进度或处理常见迁移任务的用户。 | medium | No | No | Uses **Data Transfer Service (DTS)** with support for **schema migration**, **full data migration**, and **incremental data migration** | `rds/guide/rds-migration` |
| 排查DTS迁移问题 | 迁移过程中遇到错误（如变更跟踪失败、数量不一致）需要诊断和修复。 | high | No | No | Specifically addresses **completed count exceeds total count** due to inaccurate **MySQL estimate** during **migration completion** | `rds/troubleshooting/rds-migration` |

## 路径详解 (Path Details)

### 路径 1: 通过API发起和管理迁移任务

**适合 (Best For)**: 需要程序化创建迁移任务、集成到迁移平台或批量调度的场景。

**简要说明 (Brief Description)**: ApsaraDB RDS Database Migration API 提供同步 HTTP 端点，用于以编程方式创建、评估、查询、切换和取消云迁移任务。关键 API 包括 **CreateCloudMigrationTask**、**DescribeCloudMigrationPrecheckResult** 和 **ActivateMigrationTargetInstance**，所有请求需通过 **AccessKey-based signature authentication** 发送到 **https://rds.aliyuncs.com**，并指定 **DBInstanceName**、**SourceIpAddress** 和 **SourcePort**。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 认证方式 (Auth): AccessKey-based signature authentication
- 支持区域 (Regions): cn-hangzhou, cn-shanghai, cn-beijing
- 前置条件: 源库与目标 RDS 实例网络互通；源库配置要求未明确 (not specified)

**何时选这条路 (When to Use)**:
- Need to integrate migration tasks into automated CI/CD pipelines or custom migration platforms
- Require batch scheduling of multiple migration tasks across different environments
- Building a custom migration dashboard that consumes raw API responses for analytics

**何时不要选 (When NOT to Use)**:
- User prefers visual workflow guidance and real-time progress tracking (use console path instead)
- Migrating MySQL or MariaDB databases where API documentation is not explicitly provided
- Lack programming resources to implement and maintain API integration code

**已知限制 (Known Limitations)**:
- Only supports PostgreSQL and SQL Server RDS instances according to documented APIs
- Requires manual implementation of request signing with AccessKey credentials
- No built-in progress visualization or monitoring UI — must parse API responses programmatically
- Limited to synchronous operations without native async/polling support in the API design

**→ 详细操作 (Detailed Steps)**: See `skills/rds/api/rds-migration/SKILL.md`

### 路径 2: 通过控制台使用DTS迁移数据

**适合 (Best For)**: 希望向导式操作、可视化监控迁移进度或处理常见迁移任务的用户。

**简要说明 (Brief Description)**: 通过 **Console > DTS > Data Migration** 使用 **Data Transfer Service (DTS)** 创建迁移任务。用户需选择 **Source Database Type** 和 **Target Instance**，配置 **Migration Types**（支持 **schema migration**, **full data migration**, **incremental data migration**），并通过 **Test Connectivity and Proceed** 验证网络连通性。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 认证方式 (Auth): Console SSO
- 前置条件: 目标 RDS 实例已创建；源库可从公网或 VPC 访问；目标实例存储空间需大于源库总数据量

**何时选这条路 (When to Use)**:
- User needs step-by-step visual guidance for one-time migration tasks
- Real-time monitoring of migration progress and error diagnostics through console UI
- Migrating common database types (MySQL, PostgreSQL, SQL Server) with standard configurations

**何时不要选 (When NOT to Use)**:
- Need to automate migration workflows across multiple environments (use API path instead)
- Require custom migration logic or conditional task execution based on external factors
- Building migration solutions that must integrate with third-party orchestration tools

**已知限制 (Known Limitations)**:
- Does not support programmatic automation or batch scheduling of migration tasks
- Limited to databases explicitly supported in the console UI (MySQL, MariaDB, SQL Server, PostgreSQL)
- Requires manual navigation through multiple configuration screens for each migration task
- No direct access to low-level migration parameters available in API-only configurations

**→ 详细操作 (Detailed Steps)**: See `skills/rds/guide/rds-migration/SKILL.md`

### 路径 3: 排查DTS迁移问题

**适合 (Best For)**: 迁移过程中遇到错误（如变更跟踪失败、数量不一致）需要诊断和修复。

**简要说明 (Brief Description)**: 此路径聚焦于诊断特定 DTS 迁移错误，尤其是 **completed count exceeds total count** 问题。该现象通常发生在 **MySQL estimate** 不准确时，在 **migration completion** 阶段导致 **row count discrepancy**。可通过 **diagnose_dts_migration_discrepancy** 文档定位根本原因。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 适用场景: 仅针对已启动的 DTS 迁移任务中的特定错误
- 核心问题: **completed count exceeds total count** in MySQL migrations

**何时选这条路 (When to Use)**:
- Encountering the specific error where 'completed count exceeds total count' during MySQL DTS migrations
- Need to understand root causes of migration validation failures after task initiation
- Troubleshooting data consistency issues that manifest during incremental migration phases

**何时不要选 (When NOT to Use)**:
- Facing migration issues not explicitly documented in troubleshooting guides
- Need proactive monitoring or prevention of migration errors before they occur
- Require API-level diagnostics for integration into automated alerting systems

**已知限制 (Known Limitations)**:
- Only addresses specific documented error scenarios (e.g., row count discrepancies in MySQL migrations)
- Does not provide general-purpose debugging tools or log analysis capabilities
- Limited to issues occurring during active DTS migration tasks rather than pre-migration assessment failures
- No programmatic interfaces for automated error detection and resolution

**→ 详细操作 (Detailed Steps)**: See `skills/rds/troubleshooting/rds-migration/SKILL.md`

## 路径对比维度说明 (Comparison Dimensions Explained)

- **自动化程度**: 指是否支持脚本化、批量或无人工干预的迁移任务。API 路径支持高自动化，而控制台路径需手动操作。
- **操作复杂度**: 控制台路径提供向导式界面（中等复杂度），API 路径需自行实现签名和解析响应（高复杂度），排错路径需理解特定错误机制（高复杂度）。
- **问题诊断支持**: 控制台提供实时错误提示，排错路径专门解决如 **row count discrepancy** 等深层问题，API 路径需自行解析错误码。
- **适用阶段（准备/执行/排错）**: API 和控制台适用于准备与执行阶段，排错路径仅适用于执行后的问题修复阶段。

## 常见问题 (FAQ)

Q: 我应该用哪个路径开始？  
A: 如果你是首次迁移或不确定技术细节，请从 **通过控制台使用DTS迁移数据** 开始。它支持 MySQL、PostgreSQL 等主流数据库，并提供 **Test Connectivity and Proceed** 和进度可视化。

Q: 如果我的数据库是 MySQL，但用了 **通过API发起和管理迁移任务**，会怎样？  
A: 你会遇到文档缺失或 API 不支持的问题，因为当前 **CreateCloudMigrationTask** 等 API 仅明确支持 PostgreSQL 和 SQL Server。建议改用控制台 DTS 路径。

Q: 如果我在迁移中看到 **completed count exceeds total count**，但没使用 **排查DTS迁移问题** 路径，会怎样？  
A: 你可能误判迁移失败或重复执行任务。该现象源于 **MySQL estimate** 不准确，实际数据可能一致。应参考 **diagnose_dts_migration_discrepancy** 确认是否为正常行为。

Q: 如果我想自动化每周迁移 10 个数据库，但选了控制台路径，会怎样？  
A: 你必须手动重复创建 10 次 **Create Migration Task**，无法批量调度，且无法集成到运维系统。应改用 API 路径调用 **CreateCloudMigrationTask** 实现自动化。

Q: 使用 API 路径时，是否可以直接监控迁移进度？  
A: 不能。API 路径无内置 UI，需反复调用 **DescribeCloudMigrationResult** 解析响应，而控制台路径提供实时进度条和错误日志。

Q: 排查路径能预防迁移错误吗？  
A: 不能。**排查DTS迁移问题** 仅适用于迁移已开始后的问题诊断，无法替代预检（如 **DescribeCloudMigrationPrecheckResult**）或网络测试。

Q: 如果我使用控制台路径迁移 PostgreSQL，但选了 API 路径，会怎样？  
A: 你可以成功迁移，但需自行实现认证、请求构造和结果解析，且失去控制台提供的实时监控和错误诊断能力。

Q: 如果我使用 API 路径迁移 SQL Server，但选了控制台路径，会怎样？  
A: 你可以完成迁移，但无法自动化或批量调度任务，每次都需要手动点击配置，增加操作负担和出错风险。

## 相关 Skill (Related Detail Skills)

- `skills/rds/api/rds-migration/SKILL.md` — 通过API发起和管理迁移任务
- `skills/rds/guide/rds-migration/SKILL.md` — 通过控制台使用DTS迁移数据
- `skills/rds/troubleshooting/rds-migration/SKILL.md` — 排查DTS迁移问题