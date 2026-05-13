---
name: rds-instance_management
description: |
  This guide covers console-based operations for managing ApsaraDB RDS instances, including creating standard and Cluster Edition instances, configuring dedicated clusters, and viewing event history. It provides step-by-step navigation, UI element identification, form field details, and automation-ready instructions for browser tools like Playwright.  
  Trigger: 控制台,console,操作,界面,管理台,dashboard,页面,instance management,RDS console,manage instance,create instance,configure instance,instance settings,instance overview,instance details,instance operations,instance lifecycle,instance configuration,instance monitoring,instance maintenance
---

# ApsaraDB RDS 实例管理 (Instance Management) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 管理RDS实例 (Manage RDS Instance) | Console > ApsaraDB RDS > Instances > Manage Instance | An Alibaba Cloud account with sufficient permissions, A VPC network configured for the instance, RAM role or access key configured if using API, Billing method selected (subscription or pay-as-you-go) | Create and configure standard RDS instances with database engine, storage, backup, and maintenance settings |
| 管理专属集群 (Manage Dedicated Cluster) | Console > RDS > Dedicated Clusters | An Alibaba Cloud account with sufficient permissions, A VPC network configured for the cluster, Billing method selected (subscription or pay-as-you-go) | Create and configure dedicated clusters for hosting RDS instances with custom performance and networking |
| 查看事件历史 (View Event History) | Console > RDS > Instance Management > Event History | An ApsaraDB RDS instance must be created, User must have permissions to view instance events | Access historical system events, user operations, backups, and alerts for a specific RDS instance |
| 创建RDS集群版实例 (Create RDS Cluster Edition Instance) | Console > RDS > Instances > Create Instance | A valid Alibaba Cloud account with billing enabled, VPC and subnet already created, RAM role with appropriate permissions configured, Sufficient quota for RDS resources | Deploy high-availability RDS instances using Cluster Edition with distributed architecture and enhanced scalability |

## 操作步骤

### 管理RDS实例 (Manage RDS Instance)

**Navigation**: Console > ApsaraDB RDS > Instances > Manage Instance

**Prerequisites**:
- An Alibaba Cloud account with sufficient permissions
- A VPC network configured for the instance
- RAM role or access key configured if using API
- Billing method selected (subscription or pay-as-you-go)

**Steps**:

1. Click on **Create Instance** in the top-right corner  
   - Element: **Create Instance** (button) — top-right corner  
   - Notes: Ensure you are in the correct region before proceeding

2. Select the database engine from the dropdown menu  
   - Element: **Database Engine** (dropdown) — main content area  
   - Notes: Supported engines include MySQL, PostgreSQL, SQL Server, and MariaDB

3. Choose an instance type based on performance requirements  
   - Element: **Instance Type** (dropdown) — main content area  
   - Notes: Options range from basic to high-performance configurations

4. Set storage capacity and enable auto-scaling if needed  
   - Element: **Storage Capacity** (text_input) — main content area  
   - Notes: Minimum storage is 20 GB; auto-scaling can be enabled for dynamic growth

5. Configure backup retention period and maintenance window  
   - Element: **Backup Retention Period** (dropdown) — main content area  
   - Notes: Retention options: 1 to 7 days. Maintenance window must be set to avoid peak hours

6. Review settings and click **Confirm and Create**  
   - Element: **Confirm and Create** (button) — bottom of form  
   - Notes: After submission, the instance will be created within minutes

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Database Engine | dropdown | Yes | MySQL, PostgreSQL, SQL Server, MariaDB | The type of database engine to use for the instance |
| Instance Type | dropdown | Yes | Basic, General Purpose, High-Performance, Memory Optimized | The compute and memory configuration for the instance |
| Storage Capacity | number_input | Yes | — | The initial storage size in GB (minimum 20 GB) |
| Backup Retention Period | dropdown | Yes | 1 day, 2 days, 3 days, 4 days, 5 days, 6 days, 7 days | How many days to retain automated backups |
| Maintenance Window | dropdown | Yes | 00:00-02:00, 02:00-04:00, 04:00-06:00, 06:00-08:00, 08:00-10:00, 10:00-12:00, 12:00-14:00, 14:00-16:00, 16:00-18:00, 18:00-20:00, 20:00-22:00, 22:00-24:00 | The time window during which system maintenance can occur |

### 管理专属集群 (Manage Dedicated Cluster)

**Navigation**: Console > RDS > Dedicated Clusters

**Prerequisites**:
- An Alibaba Cloud account with sufficient permissions
- A VPC network configured for the cluster
- Billing method selected (subscription or pay-as-you-go)

**Steps**:

1. Click on **Create Dedicated Cluster**  
   - Element: **Create Dedicated Cluster** (button) — top-right corner of the Dedicated Clusters page  
   - Notes: Ensure you are in the correct region before proceeding

2. Select the cluster type from the dropdown menu  
   - Element: **Cluster Type** (dropdown) — main content area  
   - Notes: Options include Standard, High-Performance, and Custom configurations

3. Enter the cluster name and description  
   - Element: **Cluster Name** (text_input) — form fields section  
   - Notes: The cluster name must be unique within the region

4. Configure network settings by selecting a VPC and subnet  
   - Element: **VPC** (dropdown) — network configuration panel  
   - Notes: The selected VPC must have sufficient IP addresses available

5. Review and confirm the cluster configuration  
   - Element: **Confirm and Create** (button) — bottom of the form  
   - Notes: After confirmation, the cluster creation process begins immediately

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Cluster Name | text_input | Yes | — | The user-defined name for the dedicated cluster |
| Cluster Type | dropdown | Yes | Standard, High-Performance, Custom | Defines the performance level and resource allocation of the cluster |
| Description | text_input | No | — | Optional field to add notes about the cluster's purpose or usage |
| VPC | dropdown | Yes | — | Select the virtual private cloud where the cluster will be deployed |
| Subnet | dropdown | Yes | — | Choose a subnet within the selected VPC for cluster deployment |

### 查看事件历史 (View Event History)

**Navigation**: Console > RDS > Instance Management > Event History

**Prerequisites**:
- An ApsaraDB RDS instance must be created
- User must have permissions to view instance events

**Steps**:

1. Navigate to the RDS console  
   - Element: **RDS** (link) — left navigation panel  

2. Click on **Instance Management** in the left navigation panel  
   - Element: **Instance Management** (link) — left navigation panel  

3. Select the target instance from the instance list  
   - Element: **Instance List** (table_row) — main content area  
   - Notes: The instance must be in a running state to view its event history

4. Click on the **Event History** tab  
   - Element: **Event History** (tab) — top of instance detail panel  

5. Filter events by date range or event type  
   - Element: **Date Range Selector** (dropdown) — top-right corner of event table  
   - Notes: Use the dropdown to select a custom date range or predefined options like 'Last 7 days'

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Event Type | dropdown | No | System Event, User Operation, Alert, Backup, Restore | Filter events by type. For example, view only backup-related events |
| Date Range | dropdown | No | Last 1 hour, Last 6 hours, Last 24 hours, Last 7 days, Custom Range | Set the time period for which event history is displayed |

### 创建RDS集群版实例 (Create RDS Cluster Edition Instance)

**Navigation**: Console > RDS > Instances > Create Instance

**Prerequisites**:
- A valid Alibaba Cloud account with billing enabled
- VPC and subnet already created
- RAM role with appropriate permissions configured
- Sufficient quota for RDS resources

**Steps**:

1. Click on **Create Instance** button in the top-right corner of the Instances page  
   - Element: **Create Instance** (button) — top-right corner  

2. Select **Cluster Edition** from the database engine dropdown menu  
   - Element: **Database Engine** (dropdown) — main content area  
   - Notes: Ensure the selected region supports Cluster Edition instances

3. Choose the desired instance type and storage capacity  
   - Element: **Instance Type** (dropdown) — main content area  
   - Notes: Cluster Edition requires at least 8-core CPU and 16 GB RAM

4. Configure network settings including VPC, subnet, and security group  
   - Element: **Network Configuration** (tab) — left navigation panel  
   - Notes: Security group must allow inbound traffic on port 3306 or 5432

5. Set up database credentials and enable automatic backup  
   - Element: **Advanced Settings** (tab) — main content area  
   - Notes: Automatic backup is mandatory for Cluster Edition instances

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Instance Name | text_input | Yes | — | Unique name for the RDS instance |
| Engine Version | dropdown | Yes | MySQL 8.0, PostgreSQL 14, MariaDB 10.6 | Database engine and version to use |
| Storage Type | radio | Yes | SSD, Enhanced SSD | Type of storage used for data persistence |
| Enable Auto Backup | toggle | No | — | Automatically backs up the database daily |

## 常见问题

Q: Where do I find the option to create a Cluster Edition RDS instance?
A: In the RDS console, go to Instances > Create Instance, then select "Cluster Edition" from the Database Engine dropdown menu.

Q: Can I modify the backup retention period after the RDS instance is created?
A: Yes, you can update the backup retention period in the instance configuration settings after creation through the console.

Q: What happens if I leave the "Description" field empty when creating a dedicated cluster?
A: The field is optional, so leaving it empty will not affect cluster creation; it is only for your internal reference.

Q: Do I need special permissions to view event history for an RDS instance?
A: Yes, your RAM user must have the rds:DescribeEvents permission or equivalent to access event history in the console.

Q: Is automatic backup required for RDS Cluster Edition instances?
A: Yes, according to the console configuration, automatic backup is mandatory for all RDS Cluster Edition instances.