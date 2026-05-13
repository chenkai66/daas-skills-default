---
name: rds-backup-database
description: |
  This skill helps users choose the right path to Backup and restore database data. It covers 2 alternative approaches: [通过API执行备份与恢复, 通过控制台执行备份与恢复], comparing trade-offs in [自动化支持, 操作可视化, 功能完整性（如上传/下载）, 适用数据库类型]. Use this skill BEFORE diving into implementation details — it routes you to the appropriate detail skill based on your situation.
  Trigger: how to back up RDS, 手动备份数据库, restore from backup, 备份恢复, CreateBackup API, 控制台备份, Upload Backup File, 跨地域备份, Cross-region Backup and Restoration, 自动备份策略, DeleteBackup, DescribeBackups, Backup & Recovery, Create Manual Backup, Retention Period, SQL Server .bak upload, 配置备份保留期, backup RDS instance, DBInstanceId, Authorization: Bearer, ModifyInstanceCrossBackupPolicy, DescribeCrossRegionBackups, DescribeBackupTasks, ISO 8601 UTC time, console backup UI, programmatic backup, automated restore workflow, cross-region recovery, delete old backups, download backup file, manage RDS backups, backup policy setup, save database copy, recover lost data, 怎么备份数据库, 如何恢复数据, 可以手动备份吗, 备份怎么做, CreateBackup, Delete Backup File, bakup RDS, restor database, 搞掂数据库备份, 弄好数据还原, backup 我的RDS, 用控制台 restore, RDS备份设置, restore DB from snapshot, back up my data, 数据库回滚, 备份失败怎么办
---

# ApsaraDB RDS 备份与恢复数据库 (Backup and restore database data)

> 这是一个**路径选择 skill**：帮你在多种实现方式之间做选择。具体操作请跳转到下方推荐的 detail skill。  
> This is a **routing skill**: it helps you pick the right approach. Once you've picked a path, jump to the recommended detail skill for step-by-step instructions.

## 我想做什么 (What You Want to Do)

你希望对 ApsaraDB RDS 实例执行数据备份或从已有备份中恢复数据，包括手动触发、设置自动策略、跨地域备份管理，或上传自定义 SQL Server 备份文件。

**典型用户问题 (Typical User Questions)**:
- 如何手动备份RDS数据库？
- 怎样从备份恢复数据？
- 如何设置自动备份策略？

## 决策树 (Decision Tree)

按你的情况选择最合适的路径：

- **如果** 你需要通过脚本或程序调用 `CreateBackup`、`RestoreFromBackup` 等 API 实现自动化运维 → 使用 **通过API执行备份与恢复** (跳转到 `skills/rds/api/rds-backup/SKILL.md`)
- **如果** 你需要上传 SQL Server 的 `.bak format` 文件或通过图形界面浏览备份列表并一键恢复 → 使用 **通过控制台执行备份与恢复** (跳转到 `skills/rds/guide/rds-backup/SKILL.md`)
- **如果** 你需要批量管理多个 RDS 实例的备份任务或集成到 CI/CD 流水线 → 使用 **通过API执行备份与恢复**
- **否则 (default)** → **通过控制台执行备份与恢复**（适合一次性操作、无编程需求、需直观查看 `Backup & Recovery` 状态的用户）

## 路径对比 (Path Comparison)

| 路径 (Path) | 适合场景 (Best For) | 复杂度 (Complexity) | 需要写代码 (Code Required) | 自动化友好 (Automation) | 关键事实 (Key Fact) | 详细 Skill |
|------------|---------------------|---------------------|---------------------------|------------------------|---------------------|-----------|
| 通过API执行备份与恢复 | 需要程序化控制备份任务、集成到运维系统或批量操作的场景。 | medium | Yes | Yes | 支持 `CreateBackup`, `DeleteBackup`, `DescribeBackups` 等 RESTful API，需使用 `Authorization: Bearer` 和 `DBInstanceId` 参数 | `rds/api/rds-backup` |
| 通过控制台执行备份与恢复 | 希望直观操作、查看备份列表、一键恢复或上传自定义备份文件的用户。 | low | No | No | 提供 `Backup & Recovery` 图形界面，支持 `Upload Backup File` 和 `Create Manual Backup`，SQL Server 备份需为 `.bak format` | `rds/guide/rds-backup` |

## 路径详解 (Path Details)

### 路径 1: 通过API执行备份与恢复

**适合 (Best For)**: 需要程序化控制备份任务、集成到运维系统或批量操作的场景。

**简要说明 (Brief Description)**: ApsaraDB RDS 提供一组 RESTful API 接口，用于程序化地创建、查询、删除备份集以及管理跨地域备份和恢复操作。关键接口包括 `CreateBackup`、`DeleteBackup`、`DescribeBackups`、`DescribeBackupTasks`、`ModifyInstanceCrossBackupPolicy` 和 `DescribeCrossRegionBackups`。调用时需使用 `Authorization: Bearer` 认证，并指定 `DBInstanceId` 和 `BackupId` 等参数，时间格式必须为 ISO 8601 UTC。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 认证方式 (Auth method): Bearer token authentication using Alibaba Cloud AccessKey credentials

**何时选这条路 (When to Use)**:
- Need to integrate backup operations into automated运维 systems or CI/CD pipelines
- Require batch operations across multiple RDS instances programmatically
- Need fine-grained control over backup parameters like retention period and backup type
- Building custom monitoring dashboards that query backup task status and progress

**何时不要选 (When NOT to Use)**:
- User prefers visual interface to browse available backup sets before restoration
- One-time manual backup operation without need for automation
- Uploading custom SQL Server .bak files which is better supported through console UI
- User lacks programming skills or access to make authenticated API calls

**已知限制 (Known Limitations)**:
- Requires programming knowledge to construct HTTP requests with proper parameters and authentication headers
- Manual handling of pagination for large result sets (`PageSize` and `PageNumber` parameters required)
- Time parameters must be specified in ISO 8601 standard in UTC format
- Some operations like `DeleteBackup` only work on backup sets with `StoreStatus=Enabled`
- Cross-region backup requires source region to have the feature enabled

**→ 详细操作 (Detailed Steps)**: See `skills/rds/api/rds-backup/SKILL.md`

### 路径 2: 通过控制台执行备份与恢复

**适合 (Best For)**: 希望直观操作、查看备份列表、一键恢复或上传自定义备份文件的用户。

**简要说明 (Brief Description)**: ApsaraDB RDS 控制台提供图形界面，允许用户通过点击操作管理备份。核心功能包括 `Backup & Recovery` 页面中的 `Create Backup`、`Create Manual Backup`、`Upload Backup File`、`Delete Backup File`，以及 `Cross-region Backup` 和 `Cross-region Backup and Restoration`。用户可直接设置 `Retention Period` 和 `Backup Type`，SQL Server 备份上传仅支持 `.bak format`。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 认证方式 (Auth method): Console SSO

**何时选这条路 (When to Use)**:
- User wants intuitive visual interface to browse and select from available backup sets
- Performing one-time manual backup or restore operations
- Uploading custom SQL Server .bak files for database migration
- User lacks programming skills but needs to manage backups
- Quick verification of backup status through visual indicators

**何时不要选 (When NOT to Use)**:
- Need to automate backup operations as part of scheduled运维 workflows
- Require integration with existing monitoring or alerting systems
- Managing backups across dozens or hundreds of RDS instances
- Need precise control over backup parameters not exposed in UI forms

**已知限制 (Known Limitations)**:
- Not suitable for programmatic or automated backup operations
- Limited filtering capabilities compared to API parameter options
- Cannot easily integrate with external运维 systems or scripts
- Batch operations across multiple instances require manual repetition
- SQL Server backup file upload limited to .bak format

**→ 详细操作 (Detailed Steps)**: See `skills/rds/guide/rds-backup/SKILL.md`

## 路径对比维度说明 (Comparison Dimensions Explained)

- **自动化支持**: API 路径支持脚本调用和系统集成，适合定时或事件驱动的备份；控制台路径需人工操作，无法自动化。
- **操作可视化**: 控制台提供 `Backup & Recovery` 界面，可直观查看备份状态、时间、大小；API 返回 JSON 数据，需自行解析展示。
- **功能完整性（如上传/下载）**: 控制台原生支持 `Upload Backup File`（仅限 SQL Server `.bak format`），而 API 不直接支持文件上传，更适合管理云上已有备份集。
- **适用数据库类型**: 两者均适用于所有 RDS 支持的引擎，但自定义备份文件上传（`.bak`）仅在控制台对 SQL Server 开放。

## 常见问题 (FAQ)

Q: 我应该用哪个路径开始？  
A: 如果你只是偶尔备份或恢复一次数据，或需要上传 `.bak` 文件，请从 **通过控制台执行备份与恢复** 开始。如果你有自动化、批量或集成需求，则选 API 路径。

Q: 如果我需要上传 SQL Server 的 `.bak` 文件但用了 API 路径，会怎样？  
A: 你会无法完成上传，因为 `CreateBackup` 等 API 不支持直接上传本地 `.bak format` 文件——该功能仅在控制台的 `Upload Backup File` 中提供。

Q: 如果我想每天自动备份并保留 7 天，但只用控制台，能实现吗？  
A: 可以设置自动备份策略（含 `Retention Period`），但若需动态调整策略或跨实例批量配置，则必须使用 `ModifyInstanceCrossBackupPolicy` 等 API。

Q: 如果我用 API 删除备份但未检查 `StoreStatus=Enabled`，会发生什么？  
A: 调用 `DeleteBackup` 会失败，因为该 API 仅对状态为 `Enabled` 的备份集生效——这是 API 的明确限制，控制台则会自动过滤不可删项。

Q: 我在控制台看不到某些备份，但 API 能查到，为什么？  
A: 控制台可能默认只显示最近或特定类型的备份，而 `DescribeBackups` API 可通过 `PageSize`/`PageNumber` 分页获取完整列表，适合全面审计。

Q: 时间参数写错格式会影响 API 调用吗？  
A: 会。API 要求时间必须为 ISO 8601 UTC 格式（如 `2024-06-01T12:00Z`），否则 `CreateBackup` 或恢复请求将被拒绝。

## 相关 Skill (Related Detail Skills)

- `skills/rds/api/rds-backup/SKILL.md` — 通过API执行备份与恢复
- `skills/rds/guide/rds-backup/SKILL.md` — 通过控制台执行备份与恢复