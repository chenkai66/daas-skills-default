---
name: rds-database_migration
description: |
  This guide covers step-by-step console operations for migrating databases and data to ApsaraDB RDS instances using the web management dashboard. It includes creating RDS PostgreSQL instances for cloud migration, configuring general data migration tasks, setting up database migration via Data Transfer Service (DTS), and initiating data migration, synchronization, or subscription workflows. All instructions are based on UI interactions in the ApsaraDB RDS console.
  Trigger: DTS, cloud migration, console, dashboard, data migration, data transfer, database migration, database transfer, migrate to RDS, migration, migration configuration, migration guide, migration overview, migration process, migration steps, subscription, synchronization, 上云, 割接, 同步, 控制台, 操作, 数据迁移, 界面, 管理台, 评估, 迁移, 页面
---

# ApsaraDB RDS 数据库迁移 (Database Migration) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 云迁移至RDS PostgreSQL实例 (Cloud Migration to RDS PostgreSQL Instance) | Console > Database & Storage > ApsaraDB RDS > Instances > Create Instance | Source database is accessible and running, Network connectivity between source and target instances is established, Required permissions for RDS instance creation are granted, Security group rules allow inbound traffic on PostgreSQL port (5432) | Create a new RDS for PostgreSQL instance as the target for cloud database migration. |
| 数据迁移 (Data Migration) | Console > RDS > Data Migration > Create Migration Task | Source database is accessible from the internet or VPC, Target RDS instance is created and running, Network connectivity between source and target is established, Required permissions for database access are granted | Configure and launch a general data migration task to an existing RDS instance. |
| 迁移数据库 (Migrate Database) | Console > RDS > Data Transfer Service > Create Migration Task | Source database accessible from the internet or via VPC, Target RDS instance already created, Network connectivity between source and target, Required permissions for DTS to access both source and target databases | Use Data Transfer Service (DTS) to migrate database structure and data with support for full or incremental modes. |
| 迁移数据 (Migrate Data) | Console > RDS > Instances > Data Migration & Synchronization | An existing RDS instance is created, Source database is accessible and has network connectivity to the RDS instance, Required permissions are granted for data migration operations | Initiate data migration, synchronization, or subscription directly from the instance management page. |

## 操作步骤

### 云迁移至RDS PostgreSQL实例 (Cloud Migration to RDS PostgreSQL Instance)

**Navigation**: Console > Database & Storage > ApsaraDB RDS > Instances > Create Instance

**Prerequisites**:
- Source database is accessible and running
- Network connectivity between source and target instances is established
- Required permissions for RDS instance creation are granted
- Security group rules allow inbound traffic on PostgreSQL port (5432)

**Steps**:

1. Navigate to the ApsaraDB RDS console
   - Element: **Console** (menu) — top navigation bar

2. Select 'ApsaraDB RDS' from the product list
   - Element: **ApsaraDB RDS** (link) — left navigation panel

3. Click 'Create Instance' to start the migration setup
   - Element: **Create Instance** (button) — main content area
   - Notes: Ensure the correct region is selected before proceeding.

4. Configure instance specifications including storage, CPU, and memory
   - Element: **Instance Specifications** (tab) — main form area
   - Notes: Review recommended configurations based on workload size.

5. Set up network access by selecting a VPC and configuring security groups
   - Element: **Network Configuration** (tab) — main form area
   - Notes: Add a rule to allow inbound traffic on port 5432 from the source database IP.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Instance Type | dropdown | Yes | Basic, High-availability, Cluster | Choose the deployment type for your RDS instance. |
| Engine Version | dropdown | Yes | PostgreSQL 12, PostgreSQL 13, PostgreSQL 14, PostgreSQL 15 | Select the PostgreSQL version to use for the new instance. |
| Storage Capacity | number_input | Yes | — | Specify the initial storage capacity in GB. |
| Enable Backup | checkbox | No | — | Enable automated backups for data protection. |

### 数据迁移 (Data Migration)

**Navigation**: Console > RDS > Data Migration > Create Migration Task

**Prerequisites**:
- Source database is accessible from the internet or VPC
- Target RDS instance is created and running
- Network connectivity between source and target is established
- Required permissions for database access are granted

**Steps**:

1. Click on 'Create Migration Task' in the Data Migration page
   - Element: **Create Migration Task** (button) — top-right corner
   - Notes: Ensure you are in the correct region where the target RDS instance resides.

2. Select the source database type from the dropdown menu
   - Element: **Source Database Type** (dropdown) — main content area
   - Notes: Supported types include MySQL, PostgreSQL, SQL Server, and MariaDB.

3. Enter the connection details for the source database
   - Element: **Connection Information** (textarea) — main content area
   - Notes: Include hostname, port, username, and password. Test connection before proceeding.

4. Select the target RDS instance from the list
   - Element: **Target Instance** (dropdown) — main content area
   - Notes: The instance must be in the same region as the migration task.

5. Review the migration settings and click 'Start Migration'
   - Element: **Start Migration** (button) — bottom of the form
   - Notes: Migration may take several minutes depending on data size.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Source Database Type | dropdown | Yes | MySQL, PostgreSQL, SQL Server, MariaDB | Specifies the type of the source database being migrated. |
| Host Name | text_input | Yes | — | The hostname or IP address of the source database server. |
| Port | text_input | Yes | — | The port number used by the source database (default varies by type). |
| Username | text_input | Yes | — | The database user with read access to the source data. |
| Password | text_input | Yes | — | The password for the source database user. |
| Target Instance | dropdown | Yes | — | The ApsaraDB RDS instance where the data will be migrated. |

### 迁移数据库 (Migrate Database)

**Navigation**: Console > RDS > Data Transfer Service > Create Migration Task

**Prerequisites**:
- Source database accessible from the internet or via VPC
- Target RDS instance already created
- Network connectivity between source and target
- Required permissions for DTS to access both source and target databases

**Steps**:

1. Navigate to the Data Transfer Service section in the RDS console
   - Element: **Data Transfer Service** (link) — left navigation panel

2. Click the 'Create Migration Task' button to start a new migration
   - Element: **Create Migration Task** (button) — top-right corner

3. Select the migration type as 'Database Migration'
   - Element: **Database Migration** (radio) — main content area

4. Choose the source database type and enter connection details
   - Element: **Source Database Type** (dropdown) — form fields
   - Notes: Must match the actual database engine (e.g., MySQL, PostgreSQL)

5. Enter the target RDS instance details including endpoint and credentials
   - Element: **Target Instance** (text_input) — form fields
   - Notes: Ensure the target instance is in the same region as the migration task

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Migration Type | dropdown | Yes | Structure Migration, Full Migration, Incremental Migration | Specifies the type of migration to perform on the database objects |
| Source Database Type | dropdown | Yes | MySQL, PostgreSQL, SQL Server, MariaDB | The type of the source database being migrated |
| Target Instance | text_input | Yes | — | The ApsaraDB RDS instance where the data will be migrated to |
| Enable Incremental Migration | checkbox | No | — | If checked, DTS will synchronize ongoing changes during migration |

### 迁移数据 (Migrate Data)

**Navigation**: Console > RDS > Instances > Data Migration & Synchronization

**Prerequisites**:
- An existing RDS instance is created
- Source database is accessible and has network connectivity to the RDS instance
- Required permissions are granted for data migration operations

**Steps**:

1. Click on 'Data Migration & Synchronization' in the left navigation panel
   - Element: **Data Migration & Synchronization** (link) — left navigation panel

2. Select the source database type from the dropdown menu
   - Element: **Source Database Type** (dropdown) — main content area
   - Notes: Available options include MySQL, PostgreSQL, SQL Server, and MariaDB

3. Enter the connection details for the source database
   - Element: **Connection Details** (textarea) — main content area
   - Notes: Include hostname, port, username, and password

4. Click the 'Start Migration' button to initiate the process
   - Element: **Start Migration** (button) — top-right corner
   - Notes: A confirmation dialog will appear before proceeding

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Source Database Type | dropdown | Yes | MySQL, PostgreSQL, SQL Server, MariaDB | Specifies the type of the source database being migrated |
| Host Name | text_input | Yes | — | The hostname or IP address of the source database server |
| Port | text_input | Yes | — | The port number used by the source database |
| Username | text_input | Yes | — | The database user with sufficient privileges to access the source data |
| Password | text_input | Yes | — | The password for the source database user |

## 常见问题

Q: Where can I find the Data Transfer Service (DTS) in the RDS console?
A: In the left navigation panel of the ApsaraDB RDS console, click **Data Transfer Service** under the "Migration & Sync" section.

Q: What happens if I leave the "Enable Incremental Migration" checkbox unchecked during database migration?
A: Only the initial full data snapshot will be migrated. Any changes made to the source database after the migration starts will not be synchronized to the target RDS instance.

Q: Can I modify the target RDS instance after creating a migration task?
A: No. The target instance must be selected at task creation time and cannot be changed afterward. You would need to cancel the task and create a new one with the correct target.

Q: Do I need to open specific ports in the security group for PostgreSQL migration?
A: Yes. You must configure the security group of the target RDS for PostgreSQL instance to allow inbound traffic on port 5432 from the source database's IP address or CIDR block.

Q: What permissions are required to perform data migration via the console?
A: Your account must have permissions to access the source database (read access), manage the target RDS instance, and create/modify DTS migration tasks (typically granted via AliyunDTSFullAccess or custom policies).