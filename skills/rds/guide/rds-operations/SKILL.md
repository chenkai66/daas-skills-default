---
name: rds-operations
description: |
  This guide covers step-by-step console operations for ApsaraDB RDS database management tasks including deadlock analysis, parameter management, database replication, logical replication slot configuration, data change tracking, read/write splitting setup and verification, read-only instance creation, and data synchronization to AnalyticDB.
  Trigger: 控制台, console, 操作, UI, dashboard, management console, portal, web interface, navigate, navigation, menu, button, click, steps, procedure, workflow, setup, configure, configuration, setting, option, page, 界面, 管理台, 操作指南
---

# ApsaraDB RDS 数据库操作 (Database Operations) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 查看死锁分析 (View Deadlock Analysis) | Console > DAS > Lock Analysis | ApsaraDB RDS for MySQL or PolarDB for MySQL instance created, DAS service enabled on the instance | Analyze deadlock events with session, transaction, table, and SQL details |
| 参数管理 (Parameter Management) | Console > ApsaraDB RDS > Parameter Groups > Manage Parameters | An ApsaraDB RDS instance is created, User has permissions to modify parameter groups, Instance is in a state that allows parameter changes | View, modify, and apply database parameter settings |
| 数据库复制 (Database Replication) | Console > RDS > Instances > [Instance ID] > Databases > Replicate to Another Instance | Destination instance database engine version ≥ source version, Sufficient storage on destination, Matching region/network type | Replicate databases between RDS instances with optional user/permission sync |
| 确保逻辑复制槽在主备切换后存活 (Ensure Logical Replication Slots Survive Switchover) | N/A (SQL-based configuration) | The RDS instance runs PostgreSQL 10 or later, Feature supported on minor engine version | Configure logical replication slot failover via SQL commands |
| 跟踪数据变更 (Track Data Changes) | Console > DTS > Change Tracking Tasks > Create Change Tracking Task | Source RDS for PostgreSQL instance created, wal_level=logical, PostgreSQL 9.4–13, Privileged account owns database | Create DTS task to monitor data changes using logical replication |
| 配置读写分离 (Configure Read/Write Splitting) | Console > RDS > Instances > Select Instance > Read/Write Splitting | RDS instance running, Supported engine (MySQL/PostgreSQL), At least one read-only replica | Enable read/write splitting with routing policy and failover settings |
| 管理读写分离 (Manage Read/Write Splitting) | Console > RDS > Instances > Select Instance > Configuration > Read/Write Splitting | Read/write splitting enabled on instance, Administrative access | Disable splitting, modify latency thresholds, adjust read weights, switch network types |
| 验证读写分离效果 (Verify Read/Write Splitting Effect) | Console > RDS > Instances > Basic Information > Monitoring and Alarms | Read/write splitting enabled, Access to RDS console | Monitor TPS/QPS metrics and verify traffic distribution across primary and replicas |
| 创建只读实例 (Create Read-Only Instance) | Console > RDS > Dedicated Clusters (Host Groups) > Instances > Actions > More > Create Read-only Instance | Primary RDS instance created (MySQL or PostgreSQL) | Create read-only replicas to offload read traffic and improve throughput |
| 将数据从 RDS 同步到 AnalyticDB (Synchronize Data from RDS to AnalyticDB) | Console > DTS > Create Synchronization Job | Tables have primary keys, Destination AnalyticDB instance exists, wal_level=logical on RDS | Configure DTS job to sync data from RDS for PostgreSQL to AnalyticDB for PostgreSQL |

## 操作步骤

### 查看死锁分析 (View Deadlock Analysis)

**Navigation**: Console > DAS > Lock Analysis

**Prerequisites**:
- ApsaraDB RDS for MySQL or PolarDB for MySQL instance created
- DAS service enabled on the instance

**Steps**:

1. Navigate to the DAS console
   - Element: **DAS** (link) — left navigation panel

2. Click on the Lock Analysis tab
   - Element: **Lock Analysis** (tab) — main content area

3. Select a time period for deadlock analysis
   - Element: **Time Period** (dropdown) — top-right corner
   - Notes: Time period can be set to minute or second accuracy

4. View the list of detected deadlocks
   - Element: **Deadlock List** (table) — main content area
   - Notes: Each row shows details of a deadlock event

5. Click on a deadlock entry to view detailed information
   - Element: **View Details** (button) — row action column
   - Notes: Displays full deadlock log including session, transaction, table, index, and SQL details

### 参数管理 (Parameter Management)

**Navigation**: Console > ApsaraDB RDS > Parameter Groups > Manage Parameters

**Prerequisites**:
- An ApsaraDB RDS instance is created
- User has permissions to modify parameter groups
- Instance is in a state that allows parameter changes (not during maintenance)

**Steps**:

1. Navigate to the ApsaraDB RDS console
   - Element: **ApsaraDB RDS** (link) — left navigation panel

2. Click on 'Parameter Groups' in the left-side menu
   - Element: **Parameter Groups** (link) — left navigation panel

3. Select the target parameter group from the list
   - Element: **Parameter Group Name** (link) — main content area
   - Notes: Click on the name of the parameter group associated with your instance

4. Click the 'Edit Parameters' button to modify values
   - Element: **Edit Parameters** (button) — top-right corner

5. Modify the desired parameter value in the input field
   - Element: **Value** (text_input) — parameter table row
   - Notes: Ensure the new value is within valid range for the parameter

6. Click 'Apply Changes' to save and apply the updated parameters
   - Element: **Apply Changes** (button) — bottom of the form
   - Notes: Changes may require instance restart or take effect immediately depending on the parameter

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Parameter Name | text | No | — | The name of the database parameter to be modified |
| Value | text | Yes | — | The new value for the selected parameter |
| Description | text | No | — | Brief explanation of the parameter's purpose and impact |

### 数据库复制 (Database Replication)

**Navigation**: Console > RDS > Instances > [Instance ID] > Databases > Replicate to Another Instance

**Prerequisites**:
- Destination instance database engine version must be greater than or equal to source instance version
- Destination instance RDS edition must be greater than or equal to source instance edition
- Destination instance must have available storage larger than total size of databases to replicate
- Instance families can be the same or different (general-purpose or dedicated)

**Steps**:

1. Go to the Instances page and select the region of the source instance
   - Element: **Instances** (link) — top navigation bar

2. Click the instance ID of the source instance
   - Element: **[Instance ID]** (link) — main content area

3. Click Databases in the left-side navigation pane
   - Element: **Databases** (menu) — left-side navigation panel

4. Click Replicate to Another Instance
   - Element: **Replicate to Another Instance** (button) — main content area

5. Configure parameters in the dialog box
   - Element: **OK** (button) — dialog box bottom
   - Notes: The Source Instance Name is displayed automatically. Destination Instance Name must match region and network type. Select databases to replicate using right/left arrow icons. Choose whether to copy users and permissions.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Source Instance Name | text | Yes | — | The name of the source RDS instance. Displayed automatically. |
| Destination Instance Name | text | Yes | — | The name of the destination RDS instance. The region and network type must match the source instance; zones can differ. |
| Source Databases | dropdown | Yes | — | The databases to replicate. Click right or left arrow icons to move databases between selection lists. Databases that share a name with an existing destination database are skipped. Selecting a database replicates both its schema and table data. |
| Copy Users and Permissions | radio | No | Users and permissions are also replicated, Only databases are replicated. Users and permissions are not replicated. | Controls whether accounts and permissions are replicated to the destination instance. If selected, existing accounts on the destination are overwritten; new accounts are created with matching permissions. |

### 跟踪数据变更 (Track Data Changes)

**Navigation**: Console > DTS > Change Tracking Tasks > Create Change Tracking Task

**Prerequisites**:
- The source ApsaraDB RDS for PostgreSQL instance is created.
- The wal_level parameter is set to logical for the source instance.
- The source instance runs PostgreSQL 9.4, 10, 11, 12, or 13.
- The source database must be accessible with a privileged account that owns the database.

**Steps**:

1. Click Create Change Tracking Task
   - Element: **Create Change Tracking Task** (button) — top-right corner of the DTS console

2. Select PostgreSQL as the database type
   - Element: **PostgreSQL** (radio) — Source Database Type section

3. Select Alibaba Cloud Instance as the source type
   - Element: **Alibaba Cloud Instance** (radio) — Source Type section

4. Select the region where the RDS instance resides
   - Element: **Region** (dropdown) — Region selection dropdown

5. Select the instance ID of the RDS instance
   - Element: **Instance ID** (dropdown) — Instance ID field

6. Enter the name of the source database
   - Element: **Database Name** (text_input) — Database Name field

7. Enter the privileged account of the RDS instance
   - Element: **Account** (text_input) — Account field
   - Notes: The account must be the owner of the database.

8. Enter the password for the privileged account
   - Element: **Password** (text_input) — Password field

9. Configure basic settings such as task name and description
   - Element: **Basic Settings** (tab) — Top navigation panel

10. Configure advanced settings including replication slot behavior
    - Element: **Advanced Settings** (tab) — Top navigation panel

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Database Name | text | Yes | — | Enter the name of the source database to track. |
| Account | text | Yes | — | Enter the privileged account of the RDS instance. The account must be the owner of the database. |
| Password | text | Yes | — | Enter the password for the privileged account. |
| Task Name | text | Yes | — | Provide a unique name for the change tracking task. |
| Description | text | No | — | Optional description for the task. |

### 配置读写分离 (Configure Read/Write Splitting)

**Navigation**: Console > RDS > Instances > Select Instance > Read/Write Splitting

**Prerequisites**:
- An ApsaraDB RDS instance is created and running
- The instance is in a supported engine version (MySQL, PostgreSQL, etc.)
- The instance has at least one read-only replica

**Steps**:

1. Click on the instance name in the instance list
   - Element: **Instance Name** (link) — main content area

2. Navigate to the 'Read/Write Splitting' tab
   - Element: **Read/Write Splitting** (tab) — top navigation panel

3. Click the 'Enable Read/Write Splitting' button
   - Element: **Enable Read/Write Splitting** (button) — center of the page
   - Notes: This action will create a read-only endpoint for the instance.

4. Review the configuration settings and confirm
   - Element: **Confirm** (button) — bottom-right corner
   - Notes: Ensure that the read-only endpoint is correctly assigned to the available replicas.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Read-Only Endpoint | text_input | No | — | The endpoint used for read operations. Automatically generated when read/write splitting is enabled. |
| Connection Routing Policy | dropdown | Yes | Round Robin, Weighted Round Robin, Least Connections | Determines how read requests are distributed among read-only replicas. |
| Failover Behavior | radio | Yes | Failover to primary if all replicas are unavailable, Return error if no replicas are available | Defines system behavior when all read-only replicas are unreachable. |

### 管理读写分离 (Manage Read/Write Splitting)

**Navigation**: Console > ApsaraDB RDS > Instances > Select Instance > Configuration > Read/Write Splitting

**Prerequisites**:
- An ApsaraDB RDS instance with read/write splitting enabled
- Administrative access to the RDS console

**Steps**:

1. Navigate to the RDS instance list and select the target instance
   - Element: **Instances** (link) — left navigation panel

2. Click on the instance name to open its details page
   - Element: **Instance Name** (link) — main content area

3. Go to the Configuration tab and locate the Read/Write Splitting section
   - Element: **Configuration** (tab) — top navigation bar

4. Click the Disable button next to Read/Write Splitting
   - Element: **Disable** (button) — Read/Write Splitting section
   - Notes: A confirmation dialog will appear. Confirm to proceed.

**Modify Latency Threshold and Weights Steps**:

1. Navigate to the ApsaraDB RDS console
   - Element: **ApsaraDB RDS** (link) — left navigation panel

2. Select the target RDS instance from the instance list
   - Element: **Instances** (menu) — top navigation bar

3. Click on the 'Read-Write Splitting' tab
   - Element: **Read-Write Splitting** (tab) — main content area

4. Click the 'Modify Latency Threshold and Weights' button
   - Element: **Modify Latency Threshold and Weights** (button) — top-right corner
   - Notes: This opens a configuration dialog for adjusting settings.

5. Adjust the latency threshold value using the slider or input field
   - Element: **Latency Threshold** (text_input) — configuration form
   - Notes: The default is typically 50ms. Values can be set between 10ms and 200ms.

6. Set the weight distribution for read replicas using the dropdowns
   - Element: **Weight Distribution** (dropdown) — configuration form
   - Notes: Each replica can have a custom weight (e.g., 1–100). Higher values increase the share of read traffic.

7. Click 'Confirm' to save the changes
   - Element: **Confirm** (button) — bottom of the dialog
   - Notes: Changes take effect immediately after confirmation.

**Switch Network Types Steps**:

1. Log on to the RDS console
   - Element: **RDS console** (link) — top navigation bar

2. Select the region where the target instance is located
   - Element: (dropdown) — top-right corner

3. Click the target instance ID to enter the Basic Information page
   - Element: **Basic Information** (tab) — left-side navigation panel

4. Click Connection Options in the left-side navigation pane
   - Element: **Connection Options** (menu) — left-side navigation panel

5. Click the Read/Write Splitting tab
   - Element: **Read/Write Splitting** (tab) — main content area

6. Click Switch to Internet Address or Switch to Intranet Address based on current configuration
   - Element: **Switch to Internet Address** (button) — main content area
   - Notes: If switching from Internet to intranet, use 'Switch to Intranet Address' instead.

7. Click Confirm in the dialog box
   - Element: **Confirm** (button) — dialog box

**Form Fields** (for Modify Latency Threshold):

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Latency Threshold | number | Yes | — | Sets the maximum acceptable latency for a read request before it is routed to a less loaded replica. |
| Weight Distribution | dropdown | Yes | 1, 10, 20, 30, 40, 50, 60, 70, 80, 90, 100 | Defines the relative proportion of read traffic assigned to each read replica. |

### 验证读写分离效果 (Verify Read/Write Splitting Effect)

**Navigation**: Console > RDS > Instances > Basic Information > Monitoring and Alarms

**Prerequisites**:
- Access to the RDS console
- Region selection capability
- An existing RDS instance with read/write splitting enabled

**Steps**:

1. Log on to the RDS console
   - Element: **RDS console** (link) — top navigation bar or homepage

2. Select the region where the target instance is located
   - Element: **region dropdown** (dropdown) — top-right corner

3. Click the ID of the instance to visit the Basic Information page
   - Element: **instance ID** (link) — main content area

4. Click Monitoring and Alarms in the left-side navigation pane
   - Element: **Monitoring and Alarms** (menu) — left navigation panel

5. Select Engine Monitoring on the Monitoring tab page
   - Element: **Engine Monitoring** (radio) — Monitoring tab page
   - Notes: Refer to the figure showing the monitoring configuration interface

6. Query the number of read and write operations based on TPS and QPS
   - Notes: View metrics for master database and read-only databases involved in read/write splitting

**Verify Read/Write Splitting Effect Steps**:

1. Navigate to the RDS console and select the target instance
   - Element: **RDS** (link) — left navigation panel

2. Click on the instance name to open its details page
   - Element: **Instance Name** (link) — instance list

3. Go to the Connection Management tab
   - Element: **Connection Management** (tab) — top navigation bar

4. Click the 'Verify Read/Write Splitting' button
   - Element: **Verify Read/Write Splitting** (button) — main content area
   - Notes: This action triggers a diagnostic test that sends read and write queries to the instance and logs which node handled each request.

### 创建只读实例 (Create Read-Only Instance)

**Navigation**: Console > RDS > Dedicated Clusters (Host Groups) > Instances > Actions > More > Create Read-only Instance

**Prerequisites**:
- An RDS for MySQL instance is created (or PostgreSQL 11 for PostgreSQL variant)

**Steps**:

1. Log on to the ApsaraDB for RDS console
   - Element: **ApsaraDB for RDS console** (link) — top navigation bar

2. Select the region where the target ApsaraDB for RDS console resides
   - Element: **region dropdown** (dropdown) — top navigation bar
   - Notes: Screenshot shows region selection interface

3. Click Dedicated Clusters (Host Groups) in the left-side navigation pane
   - Element: **Dedicated Clusters (Host Groups)** (menu) — left navigation panel

4. Find the target ApsaraDB for RDS console and click Details in the Actions column
   - Element: **Details** (button) — Actions column

5. In the navigation tree, click Instances
   - Element: **Instances** (tab) — navigation tree

6. Find the target RDS instance and choose More > Create Read-only Instance in the Actions column
   - Element: **More > Create Read-only Instance** (menu) — Actions column
   - Notes: Screenshot shows the create read-only instance dialog

7. Configure parameters including VSwitch, Type Code, and Storage Capacity
   - Element: **OK** (button) — bottom of configuration form
   - Notes: If using Enhanced SSD storage type, payment must be completed. If using Local SSD, no extra fees apply.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| VSwitch | dropdown | Yes | — | The VSwitch of the read-only instance. You can log on to the VPC console to view information about the VSwitch. |
| Type Code | text | Yes | — | The type of the read-only instance. |
| Storage Capacity | number | Yes | — | The storage capacity of the read-only instance. The storage capacity must be greater than or equal to that of the primary instance. |
| Zone | dropdown | Yes | — | The zone of the read-only instance. A zone is an independent physical location within a region. |

### 将数据从 RDS 同步到 AnalyticDB (Synchronize Data from RDS to AnalyticDB)

**Navigation**: Console > DTS > Create Synchronization Job

**Prerequisites**:
- The tables to be synchronized must have primary keys.
- A destination AnalyticDB for PostgreSQL instance has been created.

**Steps**:

1. Log on to the ApsaraDB RDS console
   - Element: **ApsaraDB RDS console** (link) — top navigation bar

2. Click Instances in the left navigation pane
   - Element: **Instances** (menu) — left navigation panel

3. Select the region where the instance resides
   - Element: **Region dropdown** (dropdown) — top navigation bar

4. Find the destination instance and click the instance ID
   - Element: **Instance ID** (link) — instance list

5. Click Parameter Settings in the left navigation pane
   - Element: **Parameter Settings** (menu) — left navigation panel

6. Set the wal_level parameter to logical
   - Element: **wal_level** (text_input) — Parameter Settings page
   - Notes: After modification, restart the instance for changes to take effect. Perform during off-peak hours.

7. Purchase a data synchronization job
   - Element: **Purchase procedure** (link) — top-level section
   - Notes: When purchasing, select PostgreSQL as source, AnalyticDB for PostgreSQL as destination, and One-way Synchronization as topology.

8. Log on to the DTS console
   - Element: **DTS console** (link) — top navigation bar
   - Notes: If redirected to DMS console, hover over the robot icon and click the return to old version icon.

9. Configure source and destination instances
   - Element: **Configure Source and Destination Instance Information** (text_input) — main content area
   - Notes: Source: Select RDS Instance, specify Instance ID, Database Name, Account, Password. Destination: Fixed to AnalyticDB for PostgreSQL; select Instance ID, Database Name, Account, Password.

10. Configure synchronization policy and objects
    - Element: **Configure Synchronization Policy and Objects** (text_input) — main content area
    - Notes: Select Initial Full Data Synchronization. Choose processing mode: Clear Destination Table or Ignore and Continue. Select operation types: Insert, Update, Delete (AlterTable not supported). Select tables to synchronize using the move icon.

11. Set primary key and distribution columns for destination tables
    - Element: **Set Primary Key and Distribution Column** (text_input) — main content area
    - Notes: Appears only if Initial Schema Synchronization is selected. Refer to documentation for definitions.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Synchronization Job Name | text | No | — | DTS automatically generates a name. We recommend specifying a descriptive name for easy identification. The name does not need to be unique. |
| Instance Type | dropdown | Yes | RDS Instance | Select RDS Instance for the source. |
| Instance Region | dropdown | Yes | — | The region of the source instance that was selected when purchasing the data synchronization instance. This parameter cannot be changed. |
| Instance ID | dropdown | Yes | — | Select the ID of the ApsaraDB RDS for PostgreSQL instance. |
| Database Name | text | Yes | — | Enter the name of the database to which the tables to be synchronized belong. |
| Database Account | text | Yes | — | Enter a privileged account for the ApsaraDB RDS for PostgreSQL database. The account must be the owner of the selected database. |
| Database Password | text | Yes | — | Enter the password that corresponds to the database account. |
| Destination Instance Type | dropdown | No | AnalyticDB for PostgreSQL | Fixed to AnalyticDB for PostgreSQL and does not need to be set. |
| Destination Instance Region | dropdown | Yes | — | The region of the destination instance that was selected when purchasing the data synchronization instance. This parameter cannot be changed. |
| Destination Instance ID | dropdown | Yes | — | Select the instance ID of the AnalyticDB for PostgreSQL instance. |
| Destination Database Name | text | Yes | — | Enter the name of the database to which the destination tables belong. The database must exist in the AnalyticDB for PostgreSQL instance. |
| Destination Database Account | text | Yes | — | Enter the initial account of the AnalyticDB for PostgreSQL instance. You can also enter an account with RDS_SUPERUSER permission. |
| Destination Database Password | text | Yes | — | Enter the password that corresponds to the database account. |
| Initial Synchronization | radio | Yes | Initial Full Data Synchronization | By default, you must select Initial Full Data Synchronization. After precheck, DTS synchronizes existing data from source to destination as baseline for incremental sync. |
| Processing Mode for Existing Destination Tables | radio | Yes | Clear Destination Table, Ignore and Continue | Choose how to handle existing data in destination tables during initial sync. |
| Synchronization Operation Types | checkbox | Yes | Insert, Update, Delete, AlterTable | Select the operation types to synchronize. Note: AlterTable is not supported. |

## 常见问题

Q: Where can I find deadlock analysis for my MySQL RDS instance?
A: Deadlock analysis is available in the Database Autonomy Service (DAS) console under the Lock Analysis tab. You must have DAS enabled on your RDS for MySQL or PolarDB for MySQL instance.

Q: Can I modify database parameters without restarting my RDS instance?
A: It depends on the specific parameter. Some parameters take effect immediately while others require an instance restart. The console will indicate whether a restart is needed when you apply changes.

Q: What happens if I leave the "Copy Users and Permissions" option unchecked during database replication?
A: Only the database schema and table data will be replicated to the destination instance. Existing user accounts and their permissions on the destination will remain unchanged, and no new accounts from the source will be created.

Q: How do I verify that read/write splitting is working correctly?
A: You can monitor TPS and QPS metrics in the RDS console under Monitoring and Alarms > Engine Monitoring to see traffic distribution between primary and read-only instances. You can also use the "Verify Read/Write Splitting" feature in Connection Management to run diagnostic tests.

Q: What are the prerequisites for synchronizing data from RDS PostgreSQL to AnalyticDB?
A: Your RDS PostgreSQL tables must have primary keys, the wal_level parameter must be set to 'logical', and you need a destination AnalyticDB for PostgreSQL instance already created. The RDS instance must run PostgreSQL 9.4 through 13.