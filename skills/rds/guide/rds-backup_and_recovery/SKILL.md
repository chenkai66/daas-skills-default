---
name: rds-backup_and_recovery
description: |
  This guide covers console-based backup and recovery operations for ApsaraDB RDS, including creating manual and automated backups, restoring from backups (by time or backup set), managing retention policies, downloading backup files, uploading SQL Server .bak files, configuring cross-region backup and restoration, performing incremental data migration via OSS, and recovering accidentally deleted data. It provides step-by-step instructions for navigating the RDS console, interacting with UI elements, and configuring form fields.
  Trigger: backup, recovery, restore, backup and recovery, backup configuration, backup policy, backup settings, backup management, backup operations, backup overview, backup history, backup files, retention, snapshot, point-in-time recovery, cross-region backup, cross-region, download backup, upload backup, SQL Server, OSS备份, 备份, 恢复, 控制台, 操作, 管理台, 界面, 页面, 指南, 教程, 步骤, 保留期, 全量备份, 增量迁移, 备份策略, 备份文件, 快照, 数据恢复, 日志备份, 时间点恢复, 误删恢复, 跨地域备份, 逻辑备份
---

# ApsaraDB RDS 备份与恢复 (Backup and Recovery) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 创建手动备份 (Create Manual Backup) | Console > RDS > Instances > Select Instance > Backup & Recovery | An RDS instance must be created and running; sufficient storage capacity | Initiates an immediate one-time backup of the database |
| 配置备份策略 (Configure Backup Policy) | Console > ApsaraDB for RDS > Instances > [Instance ID] > Backup and Restoration > Backup Settings | Region selected; RDS instance already created | Sets automated backup cycle, retention periods, and log backup settings |
| 从备份恢复 (Restore from Backup) | Console > ApsaraDB for RDS > Instances > [Instance ID] > Backup and Restoration > Restore Database (Previously Clone Database) | Original instance is running and not locked; log backup enabled for point-in-time restore | Creates a new RDS instance by restoring from a backup set or specific point in time |
| 下载备份文件 (Download Backup Files) | Console > RDS > Instances > Backup and Restoration | RAM user has write permissions; target RDS PPAS instance exists | Downloads log backup files using internal or public URLs |
| 上传SQL Server备份文件 (Upload SQL Server Backup Files) | Console > RDS > Instances > Upload Backup File | ApsaraDB RDS instance created; .bak file ready; sufficient cloud storage | Uploads local SQL Server .bak files to cloud for migration or recovery |
| 跨地域备份 (Cross-Region Backup) | Console > ApsaraDB RDS > Instances > Select Instance > Backup & Restoration > Cross-region Backup | Source RDS instance created; cross-region feature enabled; target region supported | Replicates backups to another geographic region for disaster recovery |
| 跨地域恢复 (Cross-Region Restoration) | Console > ApsaraDB RDS > Instances > Cross-region Backup and Restoration | Source instance with backup exists; source and target regions support cross-region ops | Restores an RDS instance in a different region from a cross-region backup |
| 增量数据迁移 (Incremental Data Migration) | Console > RDS > Instances > Incremental Data Migration | RDS for SQL Server instance exists; OSS backup files available; OSS access permissions | Migrates incremental data using OSS-stored SQL Server backup files |
| 恢复误删数据 (Restore Accidentally Deleted Data) | Console > ApsaraDB RDS > Instances > Restore Data | Data Management (DMS) service enabled; appropriate permissions | Recovers accidentally deleted data using DMS or backup restoration |

## 操作步骤

### 创建手动备份 (Create Manual Backup)

**Navigation**: Console > RDS > Instances > Select Instance > Backup & Recovery

**Prerequisites**:
- An RDS instance must be created and running
- The instance must have sufficient storage space for backups
- User must have appropriate permissions (e.g., RDS ReadOnlyAccess or FullAccess)

**Steps**:

1. Navigate to the RDS console and select the target instance
   - Element: **Instances** (link) — left navigation panel

2. Click on the 'Backup and Recovery' tab
   - Element: **Backup and Recovery** (tab) — main content area

3. Click 'Create Manual Backup' to initiate a one-time backup
   - Element: **Create Manual Backup** (button) — top-right corner
   - Notes: A confirmation dialog will appear. Ensure the backup name is unique.

4. Select a backup retention period from the dropdown
   - Element: **Retention Period** (dropdown) — form field section
   - Notes: Options include 7 days, 14 days, 30 days, and custom settings.

5. Click 'Confirm' to start the backup process
   - Element: **Confirm** (button) — bottom of modal dialog
   - Notes: Backup status can be monitored in the 'Backup History' table.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Backup Name | text_input | Yes | — | A unique name for the manual backup. Must not contain special characters. |
| Retention Period | dropdown | Yes | 7 days, 14 days, 30 days, Custom | How long the backup will be retained before automatic deletion. |
| Enable Automated Backup | toggle | No | — | Enables scheduled daily backups for the instance. |

### 配置备份策略 (Configure Backup Policy)

**Navigation**: Console > ApsaraDB for RDS > Instances > [Instance ID] > Backup and Restoration > Backup Settings

**Prerequisites**:
- Region selected in the console
- RDS instance already created
- Access to the ApsaraDB for RDS console

**Steps**:

1. Log on to the ApsaraDB for RDS console
   - Element: **ApsaraDB for RDS console** (link) — top navigation bar

2. Select the region where the target RDS instance resides
   - Element: **region dropdown** (dropdown) — top navigation bar

3. Click the ID of the target RDS instance
   - Element: **instance ID** (link) — list of instances

4. Click the Backup and Restoration tab in the left-side navigation pane
   - Element: **Backup and Restoration** (menu) — left navigation panel

5. Click the Backup Settings tab and then the Edit button
   - Element: **Backup Settings** (tab) — main content area

6. Configure backup parameters and click OK
   - Element: **OK** (button) — dialog box footer
   - Notes: Screenshot shows Backup Settings dialog with form fields

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Data Retention Period | number | No | — | Number of days to retain data backup files. Valid values: 7 to 730. |
| Backup Cycle | checkbox | No | Monday, Tuesday, Wednesday, Thursday, Friday, Saturday, Sunday | Days of the week when backups are created. Select one or more days. |
| Backup Time | text_input | No | — | Hour at which the backup is scheduled to run. |
| Log backup | toggle | No | Enabled, Disabled | Switch to enable or disable the log backup function. Disabling deletes all binary logs and prevents point-in-time recovery. |
| Log Retention Period | number | No | — | Number of days to retain binary log files. Must be less than or equal to the data retention period. |

### 从备份恢复 (Restore from Backup)

**Navigation**: Console > ApsaraDB for RDS > Instances > [Instance ID] > Backup and Restoration > Restore Database (Previously Clone Database)

**Prerequisites**:
- The original RDS instance is in the Running state and is not locked.
- The original RDS instance does not have an ongoing migration task.
- If restoring to a point in time, the log backup function is enabled.
- If restoring from a backup set, at least one backup set exists.

**Steps**:

1. Log on to the ApsaraDB for RDS console
   - Element: **ApsaraDB for RDS console** (link) — top navigation bar

2. Select the region where the original RDS instance resides
   - Element: **Region Selector** (dropdown) — top-right corner

3. Find the original RDS instance and click its ID
   - Element: **[Instance ID]** (link) — main content area

4. Click Backup and Restoration in the left-side navigation pane
   - Element: **Backup and Restoration** (menu) — left navigation panel

5. Click Restore Database (Previously Clone Database) in the upper-right corner
   - Element: **Restore Database (Previously Clone Database)** (button) — upper-right corner

6. Configure billing method, restore mode, edition, zone, instance type, capacity, network type, resource group
   - Notes: Billing Method: Subscription or Pay-As-You-Go. Restore Mode: By Time or By Backup Set. Edition: High-availability only. Zone: Select primary zone; secondary assigned automatically. Instance Type: Entry-level or Enterprise-level. Capacity: Increases in 5 GB increments. Network Type: Classic Network or VPC (requires VPC and VSwitch if selected). Resource Group: Select existing group.

7. Click Next: Instance Configuration
   - Element: **Next:Instance Configuration** (button) — bottom of form

8. Configure network type, resource group
   - Notes: Network Type: Classic Network or VPC. If VPC, must specify VPC and VSwitch of Primary Node. Resource Group: Select existing group.

9. Click Next: Confirm Order
   - Element: **Next: Confirm Order** (button) — bottom of form

10. Confirm settings, select purchase plan and duration (for subscription), accept terms of service, and click Pay Now
    - Element: **Pay Now** (button) — bottom of order confirmation page
    - Notes: Duration required only for subscription instances.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Billing Method | radio | Yes | Subscription, Pay-As-You-Go | Choose between subscription (long-term use, cost-effective) or pay-as-you-go (hourly billing, short-term use). |
| Restore Mode | radio | Yes | By Time, By Backup Set | Select whether to restore to a specific point in time (if log backup enabled) or from a backup set. |
| Edition | radio | Yes | High-availability | Only High-availability edition is supported. Provides primary and secondary instances for high availability. |
| Zone | dropdown | Yes | — | Select the primary zone; system automatically assigns a secondary zone. |
| Instance Type | radio | Yes | Entry-level, Enterprise-level | Entry-level: general-purpose with shared CPU/storage. Enterprise-level: dedicated with exclusive resources. |
| Capacity | number | Yes | — | Storage capacity in 5 GB increments. Fixed for local SSD dedicated instances. |
| Network Type | radio | Yes | Classic Network, VPC | Classic Network: traditional. VPC: isolated, secure, high-performance. If VPC, must also specify VPC and VSwitch of Primary Node. |
| Resource Group | dropdown | No | — | The resource group to which the new RDS instance belongs. |
| Purchase Plan | radio | Yes | Subscription, Pay-As-You-Go | Select the billing plan for the new instance. |
| Duration | text_input | No | — | Specify duration only when creating a subscription instance. |

### 下载备份文件 (Download Backup Files)

**Navigation**: Console > RDS > Instances > Backup and Restoration

**Prerequisites**:
- The RAM user must have write permissions to download backup files
- The target RDS PPAS instance must exist
- The user must be able to access the RDS console

**Steps**:

1. Navigate to the Backup and Restoration page
   - Element: **Backup and Restoration** (menu) — left-side navigation pane

2. Search for the target log backup file by selecting a time range
   - Element: **Search** (button) — top of the Archive List tab

3. Click the Download button in the Actions column for the target log backup file
   - Element: **Download** (button) — Actions column

4. Select a download method in the dialog box
   - Element: **Know and Download** (button) — dialog box
   - Notes: Use this method to download via browser

5. Copy the internal URL for faster and more secure download
   - Element: **Copy Intranet Download** (button) — dialog box
   - Notes: Best for ECS instances in the same region as the RDS instance

6. Copy the public URL for external download or tool-based download
   - Element: **Copy Extranet Download** (button) — dialog box
   - Notes: Useful when downloading with tools like wget

### 上传SQL Server备份文件 (Upload SQL Server Backup Files)

**Navigation**: Console > RDS > Instances > Upload Backup File

**Prerequisites**:
- An ApsaraDB RDS instance is created
- SQL Server backup file in .bak format
- Access to the RDS console with appropriate permissions
- Storage space available in the cloud

**Steps**:

1. Navigate to the RDS console and select the target instance
   - Element: **RDS** (link) — left navigation panel

2. Click on the 'Upload Backup File' button
   - Element: **Upload Backup File** (button) — main content area
   - Notes: This option appears under the instance details section.

3. Select the SQL Server backup file from local storage
   - Element: **Choose File** (button) — file upload dialog
   - Notes: Only .bak files are supported. Ensure the file size does not exceed the limit.

4. Enter a name for the backup file and confirm upload
   - Element: **Confirm** (button) — bottom of the upload form
   - Notes: The file will be validated before upload begins.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Backup File Name | text_input | Yes | — | A custom name for the uploaded backup file in the cloud. |
| File Format | dropdown | Yes | SQL Server (.bak) | Specifies the format of the uploaded backup file. |
| Region | dropdown | Yes | China (Hangzhou), International (Singapore) | The region where the backup file will be stored. |

### 跨地域备份 (Cross-Region Backup)

**Navigation**: Console > ApsaraDB RDS > Instances > Select Instance > Backup & Restoration > Cross-region Backup

**Prerequisites**:
- An ApsaraDB RDS instance is created in the source region
- The source region has enabled cross-region backup feature
- Target region must have sufficient storage capacity
- Required RAM permissions for cross-region operations

**Steps**:

1. Navigate to the ApsaraDB RDS console and select the target instance
   - Element: **Instances** (link) — left navigation panel

2. Click on the 'Backup & Restoration' tab
   - Element: **Backup & Restoration** (tab) — main content area

3. Select the 'Cross-region Backup' option
   - Element: **Cross-region Backup** (link) — backup management section

4. Choose the target region for backup replication
   - Element: **Target Region** (dropdown) — form field area
   - Notes: Available regions depend on your account's access rights and service availability

5. Click 'Start Backup' to initiate cross-region replication
   - Element: **Start Backup** (button) — bottom of the form
   - Notes: A task will be created; monitoring can be done via the task list

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Target Region | dropdown | Yes | China (Beijing), China (Shanghai), International (Singapore), International (Virginia) | The region where the backup will be stored. Must be a supported region with cross-region backup enabled. |
| Backup Retention Period | number | No | — | Number of days to retain the cross-region backup. Minimum is 1 day. |
| Enable Encryption | toggle | No | — | Encrypts the backup data using KMS keys. Enabled by default. |

### 跨地域恢复 (Cross-Region Restoration)

**Navigation**: Console > ApsaraDB RDS > Instances > Cross-region Backup and Restoration

**Prerequisites**:
- An ApsaraDB RDS instance must be created in the source region
- The source and target regions must support cross-region backup
- Proper RAM permissions for backup and restore operations
- Network connectivity between source and target regions

**Steps**:

1. Navigate to the ApsaraDB RDS console
   - Element: **ApsaraDB RDS** (link) — left navigation panel

2. Select the target region from the region selector
   - Element: **Region Selector** (dropdown) — top-right corner
   - Notes: Ensure the selected region supports cross-region backup.

3. Click on 'Cross-region Backup and Restoration' in the left sidebar
   - Element: **Cross-region Backup and Restoration** (menu) — left navigation panel

4. Select the source RDS instance from the list
   - Element: **Source Instance** (dropdown) — main content area
   - Notes: Only instances with enabled backup are listed.

5. Choose the target region for restoration
   - Element: **Target Region** (dropdown) — main content area
   - Notes: Must be a supported region for cross-region restoration.

6. Click 'Start Restoration' to initiate the process
   - Element: **Start Restoration** (button) — bottom of the form
   - Notes: A confirmation dialog will appear before proceeding.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Source Instance | dropdown | Yes | — | The RDS instance from which the backup will be taken. |
| Target Region | dropdown | Yes | — | The geographic region where the instance will be restored. |
| Backup Set | dropdown | Yes | — | Select the specific backup set to restore from. |
| Instance Type | dropdown | Yes | — | Choose the instance type for the restored database. |
| Storage Capacity | number | Yes | — | Set the storage capacity for the new instance. |

### 增量数据迁移 (Incremental Data Migration)

**Navigation**: Console > RDS > Instances > Incremental Data Migration

**Prerequisites**:
- An existing ApsaraDB RDS for SQL Server instance
- Backup files stored in OSS
- Proper permissions to access OSS bucket
- Network connectivity between OSS and RDS

**Steps**:

1. Navigate to the RDS console
   - Element: **RDS** (link) — left navigation panel

2. Select the target RDS instance
   - Element: **Instances** (menu) — left navigation panel

3. Click on 'Incremental Data Migration' under the instance actions
   - Element: **Incremental Data Migration** (button) — main content area
   - Notes: The video demonstration shows this step clearly.

4. Upload or specify the OSS backup file path
   - Element: **OSS Backup File Path** (text_input) — form field section
   - Notes: Must be in format oss://bucket-name/path/to/backup.bak

5. Start the migration process
   - Element: **Start Migration** (button) — bottom of form
   - Notes: A confirmation dialog appears before execution.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| OSS Backup File Path | text_input | Yes | — | The full path to the backup file in OSS, including the bucket name and file path. |
| Target Database Name | dropdown | Yes | master, model, msdb, tempdb, custom_database_name | The database within the RDS instance where the backup will be restored. |
| Overwrite Existing Data | checkbox | No | — | If checked, existing data in the target database will be replaced with the migrated data. |

### 恢复误删数据 (Restore Accidentally Deleted Data)

**Navigation**: Console > ApsaraDB RDS > Instances > Restore Data

**Prerequisites**:
- Access to the ApsaraDB RDS console
- Data Management (DMS) service enabled
- Permissions to access and restore data in the target RDS instance

**Steps**:

1. Navigate to the ApsaraDB RDS console
   - Element: **ApsaraDB RDS** (menu) — left navigation panel

2. Select the target RDS instance
   - Element: **Instances** (tab) — top navigation bar

3. Click on the 'Restore' option
   - Element: **Restore** (button) — main content area
   - Notes: Available only if the instance supports data restoration

4. Use Data Management (DMS) for small-scale data restoration
   - Element: **Data Management (DMS)** (link) — side panel
   - Notes: Requires DMS to be enabled and configured for the database

## 常见问题

Q: Where can I find the backup history for my RDS instance?
A: Navigate to Console > RDS > Instances > Select Instance > Backup & Recovery. The backup history is displayed in a table on this page, showing both automated and manual backups.

Q: What happens if I disable log backup for my RDS instance?
A: Disabling log backup deletes all existing binary logs and prevents point-in-time recovery. You will only be able to restore from full or incremental backup sets, not to an arbitrary point in time.

Q: Can I modify the retention period of an existing manual backup?
A: No, the retention period must be set at the time of backup creation. However, you can configure the default retention period in the backup policy for future automated backups.

Q: What permissions are required to perform cross-region backup operations?
A: You need RAM permissions such as rds:CreateBackup, rds:DescribeBackups, and specific cross-region permissions like rds:StartBackupReplication. Your account must also have access to both source and target regions.

Q: Why can't I see the 'Upload Backup File' option for my RDS instance?
A: The upload feature is only available for certain database engines like SQL Server. Ensure your instance type supports backup file uploads and that you have the necessary permissions (e.g., rds:UploadBackup).