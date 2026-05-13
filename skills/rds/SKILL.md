---
name: rds
description: |
  ApsaraDB RDS is a fully managed relational database service supporting multiple engines including MySQL, PostgreSQL, SQL Server, and PPAS. It provides comprehensive capabilities across instance lifecycle management, backup & recovery, account & security control, performance monitoring & optimization, database migration, spatial data processing, AI/vector operations, and more.

  This entry skill routes users to domain-specific sub-skills based on intent and interaction type:
  - **API/SDK/code/编程** → api skills
  - **Console/UI/控制台/操作** → guide skills
  - **Errors/FAQs/diagnostics/问题/排查** → troubleshooting skills

  Domains include: Instance Management, Backup & Recovery, Account Management, Security, Performance Monitoring, Performance Optimization, Database Migration, Snapshot, Storage Analysis, SQL Log Analysis, Database Extensions, Spatial Data, AI & Vector, Billing, Text Search, Troubleshooting, Resource & Notification, Storage Management, Access Control, Development Tools, Service Integration, High Availability, User Authentication, Business Intelligence, Domain-Specific Analytics, Compute Acceleration, and Edge Computing.

  Trigger: ApsaraDB RDS, RDS, 数据库, database, instance, 实例, backup, 备份, account, 账号, security, 安全, performance, 性能, migration, 迁移, snapshot, 快照, storage, 存储, SQL log, SQL日志, extension, 扩展, spatial, 空间数据, AI, 向量, billing, 计费, text search, 文本搜索, troubleshooting, 故障排查, API, SDK, 代码, code, 编程, programming, 调用, 接口, 控制台, console, 操作, 界面, management, 管理, error, 错误, FAQ, 问题, diagnose, 排查
---

# ApsaraDB RDS Skill

## 我想做什么 (Common User Intents)

- **管理数据库实例 (Manage database instance lifecycle and configuration)** — Create, modify, or release RDS instances → `skills/rds/intent/rds-manage-instance/SKILL.md` (2 alternative paths)
- **备份与恢复数据库 (Backup and restore database data)** — Perform manual/automatic backups and restore from them → `skills/rds/intent/rds-backup-database/SKILL.md` (2 alternative paths)
- **管理数据库账号与权限 (Manage database accounts and permissions)** — Create accounts, grant privileges, reset passwords → `skills/rds/intent/rds-manage-accounts/SKILL.md` (2 alternative paths)
- **迁移数据库数据 (Migrate database data to or between RDS instances)** — Use DTS or cloud migration tools for data transfer → `skills/rds/intent/rds-migrate-data/SKILL.md` (3 alternative paths)
- **监控数据库性能 (Monitor and analyze database performance metrics)** — View CPU, I/O, slow SQL, and set up alerts → `skills/rds/intent/rds-monitor-performance/SKILL.md` (3 alternative paths)
- **优化数据库性能 (Optimize database performance using diagnostic tools)** — Customize query plans, analyze storage, use pg_hint_plan → `skills/rds/intent/rds-optimize-performance/SKILL.md` (3 alternative paths)

## 平台概述

| 能力领域 | 类型 | 子 Skill | 说明 |
|----------|------|----------|------|
| 实例管理 (Instance Management) | api/guide | rds-instance / rds-instance_management | Manage RDS instance lifecycle, configuration, and topology |
| 备份与恢复 (Backup and Recovery) | api/guide | rds-backup / rds-backup_and_recovery | Configure backups, restore data, manage cross-region backup |
| 账号管理 (Account Management) | api/guide | rds-account / rds-account_management | Create, delete, and manage database accounts and permissions |
| 安全 (Security) | api/guide | rds-network / rds-security | Manage IP whitelists, SSL, TDE, security groups, and SQL audit |
| 性能监控 (Performance Monitoring) | api/guide/troubleshooting | rds-performance / rds-performance_monitoring / rds-performance_monitoring-troubleshooting | Monitor metrics, configure alerts, diagnose high CPU/I/O |
| 性能优化 (Performance Optimization) | guide | rds-query-opt | Customize query execution plans using pg_hint_plan |
| 数据库迁移 (Database Migration) | api/guide/troubleshooting | rds-migration / rds-database_migration / rds-database_migration-troubleshooting | Migrate data to/from RDS, troubleshoot DTS issues |
| 快照 (Snapshot) | api | rds-snapshot | Create and delete snapshots for dedicated cluster instances |
| 存储分析 (Storage Analysis) | guide | rds-storage | Analyze table/index storage usage and space consumption |
| SQL日志分析 (SQL Log Analysis) | api | rds-sql-analysis | Query SQL log reports for performance optimization |
| 数据库扩展 (Database Extensions) | api/guide | rds-extension / rds-database_extensions | Manage PostgreSQL extensions like pg_hint_plan, postgis |
| 空间数据 (Spatial Data) | api/guide/troubleshooting | rds-spatial / rds-spatial_data / rds-spatial_data-troubleshooting | Process H3 grids, trajectories, 3D models, and raster data |
| AI与向量 (AI and Vector) | api/guide | rds-conversation / rds-vector | Build RAG apps, store/query vectors, enable AP acceleration |
| 计费与成本 (Billing and Cost) | guide/troubleshooting | rds-billing-guide / rds-billing | Handle billing method changes, savings plans, overdue payments |
| 文本搜索 (Text Search) | api/troubleshooting | rds-text_search / rds-search | Enable Chinese full-text search and troubleshoot MySQL search |
| 故障排查 (Troubleshooting) | troubleshooting | rds-troubleshooting | Diagnose common API and client-side errors |
| 资源与通知管理 (Resource and Notification Management) | api/guide | rds-event / rds-resource | Manage tags, event notifications, and Autonomy Center |
| 存储管理 (Storage Management) | api | rds-storage_management | Configure disk type, capacity, IOPS, and throughput |
| 访问控制 (Access Control) | guide | rds-identity | Manage RAM-based access policies for RDS resources |
| 开发工具 (Development Tools) | guide | rds-dev | Debug stored procedures using pldebugger in console |
| 服务集成 (Service Integration) | guide | rds-integration | Set up service-linked roles for cross-service integration |
| 高可用与容灾 (High Availability and Disaster Recovery) | guide | rds-dr | Configure one-click disaster recovery for PostgreSQL |
| 用户认证 (User Authentication) | guide | rds-auth | Set up third-party auth (Alipay, GitHub, email, SMS) for Supabase |
| 商业智能 (Business Intelligence) | guide | rds-reporting | Set up SSRS reporting with RDS SQL Server |
| 领域专用分析 (Domain-Specific Analytics) | api | rds-text | Calculate string similarity using fuzzystrmatch |
| 计算加速 (Compute Acceleration) | guide | rds-gpu | Install GPU drivers and CUDA on Custom AI nodes |
| 边缘计算 (Edge Computing) | guide | rds-container | Manage ACK Edge clusters and node pools |

## 意图路由指南

- **高层用户意图（如：怎么部署模型 / how to deploy）** → intent skills (recommended starting point)
- **API/SDK/代码/编程/code/programming/调用/接口** → api skills
- **控制台/操作/console/界面/dashboard/管理台/page/steps/how-to** → guide skills
- **问题/错误/FAQ/排查/诊断/故障/error/troubleshoot/debug/resolve** → troubleshooting skills

Domain-specific routing keywords:
- **实例管理**: instance, create instance, modify spec, restart, release, migrate zone, renew, billing change
- **备份与恢复**: backup, restore, PITR, cross-region backup, retention, snapshot, download backup
- **账号管理**: account, user, permission, grant, revoke, reset password, lock/unlock
- **安全**: IP whitelist, SSL, TDE, security group, SQL audit, KMS, masking, VPC
- **性能监控**: CPU, I/O, latency, CloudDBA, alert, metric, slow SQL, Performance Insight
- **性能优化**: pg_hint_plan, query plan, hint, execution plan, storage analysis
- **数据库迁移**: DTS, cloud migration, assessment, switch workload, incremental sync
- **快照**: snapshot, create snapshot, delete snapshot
- **存储分析**: table size, index size, disk usage, capacity planning
- **SQL日志分析**: SQL log report, query pattern, performance statistics
- **数据库扩展**: PostgreSQL extension, pg_hint_plan, postgis, create extension
- **空间数据**: Ganos, H3, trajectory, 3D model, raster, vector tile, ST_ functions
- **AI与向量**: pgvector, RAG, embedding, LLM, chatbot, AP acceleration, HTAP
- **计费与成本**: savings plan, overdue, billing method, cost allocation, renewal failure
- **文本搜索**: full-text search, zhparser, pg_bigm, match against, fuzzy search
- **故障排查**: error code, 404, 500, connection refused, timeout, throttling
- **资源与通知**: tag, cost allocation, event notification, Autonomy Center
- **存储管理**: disk type, IOPS, throughput, resize storage, EBS, local disk
- **访问控制**: RAM, custom policy, identity-based policy, access control
- **开发工具**: stored procedure, debug, pldebugger
- **服务集成**: service-linked role, RAM role, cross-service permission
- **高可用与容灾**: disaster recovery, one-click DR, failover
- **用户认证**: Alipay, GitHub, email, SMS, third-party auth, webhook
- **商业智能**: SSRS, reporting services, report data source
- **领域专用分析**: string similarity, fuzzystrmatch, Levenshtein
- **计算加速**: GPU, Tesla driver, CUDA, cuDNN, AI node
- **边缘计算**: ACK Edge, edge cluster, node pool, Kubernetes

## 通用信息

### API Information
- **Base URL**: API endpoints follow the standard Alibaba Cloud RPC or REST conventions. Refer to specific API documentation for exact URLs.
- **Authentication**: APIs require valid Alibaba Cloud credentials (AccessKey ID and Secret). Use [Alibaba Cloud SDKs](https://github.com/aliyun) for simplified authentication.
- **Environment Variables**: Set `ALIBABA_CLOUD_ACCESS_KEY_ID` and `ALIBABA_CLOUD_ACCESS_KEY_SECRET` for SDK-based integrations.
- **SDK Installation**: Install official SDKs via package managers (e.g., `pip install alibabacloud_rds20140815` for Python).

### Console Information
- **Console URL**: [ApsaraDB RDS Console](https://rdsnext.console.aliyun.com/)
- **Login Instructions**: Log in with your Alibaba Cloud account. Ensure your account has appropriate RAM permissions for RDS operations.
- **Navigation Patterns**: 
  - Instances are listed on the main dashboard; click an instance ID to access its detail page.
  - Domain-specific features (e.g., Backup, Accounts, Monitoring) appear as tabs or menu items on the instance detail page.
  - Global settings (e.g., Tags, Notifications) are accessible via the left-side navigation menu.

## 常见问题

**Q1: When should I use the API vs. the console?**  
Use the **console** for one-off tasks, exploratory operations, or when you prefer a visual interface. Use the **API/SDK** for automation, integration into applications, or managing large numbers of resources programmatically.

**Q2: How do I get started with API access?**  
First, create an AccessKey pair in the [Alibaba Cloud Console](https://usercenter.console.aliyun.com/). Then, install the appropriate SDK for your language and configure it with your credentials. Always follow the principle of least privilege by using RAM roles instead of root account keys.

**Q3: Why can’t I see certain options in the console?**  
Feature availability depends on your RDS engine type (MySQL, PostgreSQL, etc.), instance edition (Basic, High-availability, Cluster), and region. Some advanced features (e.g., AP acceleration, Ganos) require specific engine versions or add-ons.

**Q4: How do I troubleshoot API errors like "403 Forbidden" or "400 InvalidParameter"?**  
- **403**: Check RAM permissions and ensure your account has the required action permissions (e.g., `rds:DescribeDBInstances`).
- **400**: Validate request parameters against the API specification. Common issues include invalid instance IDs, unsupported values, or missing required fields.
- Refer to the `rds-troubleshooting` skill for detailed error code explanations.

**Q5: Where can I find logs for auditing or debugging?**  
Enable **SQL Explorer (SQL Audit)** in the console to capture all SQL statements. Error logs, slow query logs, and audit logs are available under the **Logs** section of each instance. For programmatic access, use the `rds-network` API skill to query logs.