---
name: rds-security
description: |
  This guide covers step-by-step console operations for managing security features in ApsaraDB RDS, including network access controls, IP whitelists, database security settings, user secrets, KMS authorization for TDE, SQL audit, SQL Explorer (SQL洞察), and log management. It supports compliance requirements such as GDPR, HIPAA, PCI DSS, and data protection at rest and in transit.
  Trigger: 安全, security, 控制台, console, 操作, operation, configure, setup, enable SQL Explorer, SQL审计, SQL洞察, SSL, TDE, KMS, IP whitelist, ACL, access control, audit logs, log management, encryption, compliance, GDPR, HIPAA, PCI DSS, PII, sensitive data, 数据库安全, 网络安全, 审计日志, 密钥管理, 权限, 授权, 防火墙, whitelist, security group, VPC, private endpoint, credential, secret, dashboard, web interface, management console, UI, button, menu, navigate, workflow, procedure, manual, user guide, documentation, tutorial, 指南, 使用说明, 教程, 管理台, 页面, 界面
---

# ApsaraDB RDS 安全 (Security) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前置条件 | 说明 |
|------|-----------|---------|------|
| 配置网络访问 (Configure Network Access) | Console > RDS > Instances > Network Management | An RDS instance must be created; The instance must be in a VPC; RAM permissions for network configuration | Configure security group rules to control inbound and outbound traffic to your RDS instance. |
| 配置IP白名单 (Configure IP Whitelist) | Console > RDS > Instances > [Instance ID] > Whitelist and SecGroup | The RDS instance must be in a region accessible from the client device; For ECS instances, ensure correct network type (VPC or classic) | Set up IP address whitelists to allow specific clients to connect to your PostgreSQL or other RDS instances. |
| 配置数据库安全 (Configure Database Security) | Console > RDS > Instances > Security Management | An RDS instance must be created; User must have necessary permissions | Manage IP whitelists and security groups to enhance database access control. |
| 管理用户密钥 (Manage User Secrets) | Console > RDS > User Secrets | An active ApsaraDB RDS instance; RAM role with sufficient permissions | Create and manage secure credentials (secrets) for database authentication. |
| 授权RDS访问KMS (Authorize RDS to Access KMS) | Console > RAM > Policies / Console > RAM > Roles | An Alibaba Cloud account with access to the RAM console | Create a RAM policy and service role to authorize RDS to use KMS for Transparent Data Encryption (TDE). |
| 日志管理 (Log Management) | Console > RDS > Instances > Log Management | RDS instance must be running; User must have read permissions; Log retention period configured | View and download error logs, slow logs, audit logs, and general logs for monitoring and troubleshooting. |
| 启用SQL审计 (Enable SQL Audit) | Console > ApsaraDB for RDS > Instances > Select Instance > SQL Audit | An ApsaraDB RDS for PPAS instance must be created; Appropriate console permissions | Enable or disable SQL Audit to record executed SQL statements for compliance and analysis (incurs additional charges). |
| 启用SQL洞察 (Enable SQL Explorer) | Console > RDS > Instances > SQL Explorer and Audit | RDS instance runs High-availability or Enterprise Edition; RAM user has AliyunRDSFullAccess | Enable SQL Explorer for SQL statement analysis, performance diagnosis, and security auditing with configurable retention. |
| SQL洞察与审计 (SQL Explorer and Audit) | Instances > Autonomy Services > SQL Explorer and Audit | RDS instance uses subscription or pay-as-you-go billing; DAS Enterprise Edition enabled; RAM users need AliyunRDSReadOnlyWithSQLLogArchiveAccess | Enable advanced SQL auditing and exploration with DAS Enterprise Edition, including log export and retention management. |
| 数据库日志 (Database Logs) | Console > ApsaraDB RDS > Instances > Logs and Audit | An RDS instance must be created and running; Sufficient permissions to access logs | View error logs, slow logs, and primary/secondary switchover events; clean up disk space used by logs (SQL Server only). |

## 操作步骤

### 配置网络访问 (Configure Network Access)

**Navigation**: Console > RDS > Instances > Network Management

**Prerequisites**:
- An RPS instance must be created
- The instance must be in a VPC
- RAM permissions for network configuration

**Steps**:

1. Navigate to the RDS console and select the target instance  
   - Element: **Instances** (menu) — left navigation panel

2. Click on the 'Network Management' tab  
   - Element: **Network Management** (tab) — main content area

3. Click 'Add Rule' to configure a new security group rule  
   - Element: **Add Rule** (button) — top-right corner  
   - Notes: You can specify IP address ranges, port ranges, and protocol types.

4. Select the rule type (inbound or outbound)  
   - Element: **Rule Type** (dropdown) — form fields section  
   - Notes: Inbound rules control incoming traffic; outbound rules control outgoing traffic.

5. Enter the source IP range or CIDR block  
   - Element: **Source IP** (text_input) — form fields section  
   - Notes: Use 0.0.0.0/0 to allow access from any IP address (not recommended for production).

6. Set the port range and protocol  
   - Element: **Port Range** (text_input) — form fields section  
   - Notes: For MySQL, use port 3306; for PostgreSQL, use port 5432.

7. Click 'Confirm' to save the rule  
   - Element: **Confirm** (button) — bottom of form  
   - Notes: Changes take effect immediately.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Rule Type | dropdown | Yes | Inbound, Outbound | Specifies whether the rule applies to incoming or outgoing traffic. |
| Source IP | text_input | Yes | — | The IP address or CIDR block that is allowed to connect to the RDS instance. |
| Port Range | text_input | Yes | — | The range of ports to allow access to (e.g., 3306-3306 for MySQL). |
| Protocol | dropdown | Yes | TCP, UDP, ICMP | The network protocol used by the connection. |

### 配置IP白名单 (Configure IP Whitelist)

**Navigation**: Console > RDS > Instances > [Instance ID] > Whitelist and SecGroup

**Prerequisites**:
- The RDS instance must be in a region accessible from the client device
- For ECS instances, ensure they are in the correct network type (VPC or classic) as required by the connection scenario
- If connecting from outside Alibaba Cloud, the self-managed host must have a public IP address

**Steps**:

1. Go to the Instances page and select the region of the RDS instance  
   - Element: **Instances** (link) — top navigation bar

2. Click the instance ID to access the instance details  
   - Element: **instance ID** (link) — main content area

3. Click Whitelist and SecGroup in the left-side navigation pane  
   - Element: **Whitelist and SecGroup** (link) — left navigation panel

4. Click Create Whitelist or Modify to edit an existing whitelist  
   - Element: **Create Whitelist** (button) — main content area

5. Enter IP addresses or CIDR blocks separated by commas  
   - Element: **IP Addresses** (text_input) — form field  
   - Notes: Do not add spaces before or after commas. Example: 192.168.0.1,172.16.213.9

6. Click OK to save the changes  
   - Element: **OK** (button) — dialog box

7. Optionally, synchronize the whitelist to read-only instances  
   - Element: **Synchronize Whitelist to Read-only Instance** (checkbox) — form field  
   - Notes: Select specific read-only instances if multiple exist

8. Optionally, add internal IP addresses of ECS instances  
   - Element: **Add Internal IP Addresses of ECS Instances** (button) — main content area  
   - Notes: Available only when using standard or enhanced whitelist modes

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Whitelist Name | text_input | Yes | — | A unique name for the IP address whitelist |
| Network Isolation Mode | dropdown | Yes | Classic Network, VPC | Specifies whether the whitelist applies to classic network or VPC connections. Only available in enhanced whitelist mode |
| IP Addresses | text_input | Yes | — | Comma-separated list of IP addresses or CIDR blocks that are allowed to access the RDS instance |
| Synchronize Whitelist to Read-only Instance | checkbox | No | — | When enabled, synchronizes the IP address whitelist to attached read-only instances |

### 配置数据库安全 (Configure Database Security)

**Navigation**: Console > RDS > Instances > Security Management

**Prerequisites**:
- An RDS instance must be created
- User must have the necessary permissions to modify security settings

**Steps**:

1. Navigate to the RDS console and select the target instance  
   - Element: **Instances** (menu) — left navigation panel

2. Click on the Security Management tab for the selected instance  
   - Element: **Security Management** (tab) — main content area

3. Add or edit IP addresses in the IP whitelist  
   - Element: **Add IP Address** (button) — top-right corner  
   - Notes: Enter a single IP address or CIDR block (e.g., 192.168.1.0/24)

4. Select or create a security group for the instance  
   - Element: **Security Group** (dropdown) — main content area  
   - Notes: If no security group exists, click 'Create New Security Group'

5. Save the updated security settings  
   - Element: **Apply** (button) — bottom of the page  
   - Notes: Changes take effect immediately

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| IP Address | text_input | Yes | — | Enter the IP address or CIDR block that is allowed to connect to the RDS instance |
| Security Group | dropdown | No | Default Security Group, Custom Security Group 1, Custom Security Group 2 | Select a security group to apply network access rules to the instance |
| Description | text_input | No | — | Optional description for the security rule |

### 管理用户密钥 (Manage User Secrets)

**Navigation**: Console > RDS > User Secrets

**Prerequisites**:
- An active ApsaraDB RDS instance
- RAM role with sufficient permissions to manage secrets

**Steps**:

1. Navigate to the User Secrets page  
   - Element: **User Secrets** (link) — left navigation panel

2. Click the Create Secret button  
   - Element: **Create Secret** (button) — top-right corner  
   - Notes: The button is only visible if the user has the required permissions.

3. Enter the secret name and value  
   - Element: **Secret Name** (text_input) — main content area  
   - Notes: The secret name must be unique within the region.

4. Select the target RDS instance  
   - Element: **Target Instance** (dropdown) — main content area  
   - Notes: Only instances in the same region can be selected.

5. Click Confirm to save the secret  
   - Element: **Confirm** (button) — bottom of form  
   - Notes: After confirmation, the secret is immediately available for use by the selected instance.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Secret Name | text_input | Yes | — | The unique identifier for the secret in the current region. |
| Secret Value | text_input | Yes | — | The actual credential or sensitive data to be stored securely. |
| Target Instance | dropdown | Yes | rds-instance-01, rds-instance-02, rds-instance-03 | The RDS instance that will use this secret for authentication or configuration. |

### 授权RDS访问KMS (Authorize RDS to Access KMS)

**Navigation**: Console > RAM > Policies > Create Policy / Console > RAM > Roles > Create Role

**Prerequisites**:
- An Alibaba Cloud account with access to the RAM console

**Steps**:

1. Go to the Policies page in the RAM console  
   - Element: **Policies** (link) — left navigation panel

2. Click the Create Policy button  
   - Element: **Create Policy** (button) — top-right corner

3. Switch to the JSON tab and paste the policy JSON  
   - Element: **JSON** (tab) — top of the policy creation form

4. Enter the policy name and description  
   - Element: **Name** (text_input) — form fields  
   - Notes: Enter 'AliyunRDSInstanceEncryptionRolePolicy' as the name and a description like 'Authorize RDS to access KMS'

5. Go to the Roles page in the RAM console  
   - Element: **Roles** (link) — left navigation panel

6. Click the Create Role button  
   - Element: **Create Role** (button) — top-right corner

7. Select Alibaba Cloud Service as the role type  
   - Element: **Alibaba Cloud Service** (radio) — role type selection

8. Select Normal Service Role  
   - Element: **Normal Service Role** (radio) — role type selection

9. Enter the RAM role name  
   - Element: **RAM Role Name** (text_input) — form fields  
   - Notes: Enter 'AliyunRDSInstanceEncryptionDefaultRole'

10. Select RDS as the trusted service  
    - Element: **Select Trusted Service** (dropdown) — form fields  
    - Notes: Choose 'RDS' from the dropdown list

11. Click Add Permissions to RAM Role after role creation  
    - Element: **Add Permissions to RAM Role** (button) — Actions column  
    - Notes: If the confirmation page is closed, go back to the Roles page and click 'Grant Permission' in the Actions column

12. Select the policy to attach  
    - Element: **AliyunRDSInstanceEncryptionRolePolicy** (checkbox) — Selected Policy section  
    - Notes: Ensure the policy is selected in the 'Selected Policy' section

13. Click Grant permissions  
    - Element: **Grant permissions** (button) — bottom of the panel

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Name | text_input | Yes | — | Enter the name of the policy, such as AliyunRDSInstanceEncryptionRolePolicy |
| Description | text_input | No | — | Provide a description for the policy, e.g., 'Authorize RDS to access KMS' |
| Role Type | radio | Yes | Normal Service Role | Select the type of RAM role. For this task, choose 'Normal Service Role' |
| RAM Role Name | text_input | Yes | — | Enter the name of the service role, such as AliyunRDSInstanceEncryptionDefaultRole |
| Note | text_input | No | — | Enter a description for the role |
| Select Trusted Service | dropdown | Yes | RDS | Choose the service that will trust this role. Select 'RDS' to allow RDS to assume this role |

### 日志管理 (Log Management)

**Navigation**: Console > RDS > Instances > Log Management

**Prerequisites**:
- RDS instance must be running
- User must have read permissions for the instance
- Log retention period must be configured

**Steps**:

1. Navigate to the RDS console and select the target instance  
   - Element: **Instances** (link) — left navigation panel

2. Click on the 'Log Management' tab under the instance details  
   - Element: **Log Management** (tab) — main content area

3. Select the type of log to view (e.g., Error Log, Slow Log, Audit Log)  
   - Element: **Log Type** (dropdown) — top-right corner  
   - Notes: Available options: Error Log, Slow Log, Audit Log, General Log

4. Choose a time range for log retrieval using the date picker  
   - Element: **Date Range** (date_picker) — top-right corner  
   - Notes: Default is last 24 hours; maximum range is 7 days

5. Click 'View Logs' to display the log entries  
   - Element: **View Logs** (button) — top-right corner  
   - Notes: Logs are displayed in a scrollable text area with pagination

6. Click 'Download' to save the log file to local storage  
   - Element: **Download** (button) — top-right corner  
   - Notes: File is downloaded as a .txt or .sql file depending on log type

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Log Type | dropdown | Yes | Error Log, Slow Log, Audit Log, General Log | Specifies which type of log file to retrieve |
| Date Range | date_picker | Yes | — | Sets the time window for log data retrieval |

### 启用SQL审计 (Enable SQL Audit)

**Navigation**: Console > ApsaraDB for RDS > Instances > Select Instance > SQL Audit

**Prerequisites**:
- An ApsaraDB RDS for PPAS instance must be created
- Access to the RDS console with appropriate permissions
- Understanding of potential additional fees after enabling SQL Audit

**Steps**:

1. Navigate to the RDS console and select the target instance  
   - Element: **Instances** (menu) — left navigation panel

2. Click on the SQL Audit tab or section  
   - Element: **SQL Audit** (tab) — instance details page

3. Click the Enable button to activate the SQL Audit feature  
   - Element: **Enable** (button) — top-right corner of the SQL Audit section  
   - Notes: The feature is disabled by default. Enabling it will start logging SQL statements and may incur additional charges.

4. Click the Disable button to deactivate the SQL Audit feature  
   - Element: **Disable** (button) — top-right corner of the SQL Audit section  
   - Notes: Disabling the feature stops new SQL logging but does not delete existing logs.

### 启用SQL洞察 (Enable SQL Explorer)

**Navigation**: Console > RDS > Instances > SQL Explorer and Audit

**Prerequisites**:
- Your RDS instance runs RDS High-availability Edition or RDS Enterprise Edition
- The RAM user is granted read and write permissions on ApsaraDB RDS (e.g., AliyunRDSFullAccess policy)

**Steps**:

1. Click SQL Explorer and Audit in the left-side navigation pane  
   - Element: **SQL Explorer and Audit** (menu) — left-side navigation pane

2. Enable the SQL Explorer feature  
   - Element: **Enable** (button) — top of the page  
   - Notes: If in supported regions, click 'Enable' for SQL Explorer and Audit. If not in supported regions, click 'Official Edition', set Storage Duration, then click OK.

3. Click Service Settings to modify retention period  
   - Element: **Service Settings** (button) — main content area

4. Select a retention period and click OK  
   - Element: **OK** (button) — dialog box  
   - Notes: Default retention is 30 days; logs older than this are automatically deleted.

5. Click Export in the Logs section of the Search tab  
   - Element: **Export** (button) — Logs section

6. Configure Exported Fields and Export Time Range, then click OK  
   - Element: **OK** (button) — export dialog

7. Click View Exported Logs and download the file  
   - Element: **View Exported Logs** (link) — after export completes

8. Click Service Settings again and turn off the Enable switch  
   - Element: **Enable** (toggle) — Service Settings dialog  
   - Notes: After disabling, all SQL audit logs are deleted. Must export first if needed.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Storage Duration | dropdown | No | 7 Days, 14 Days, 30 Days, 90 Days, 180 Days | Specifies how long SQL audit logs are retained before deletion. |
| Exported Fields | checkbox | No | Database, User, Client IP Address, Operation Type, Execution Duration, Scanned Rows, SQL Statement | Select which fields to include in the exported log file. |
| Export Time Range | date_picker | Yes | — | Define the time range for the SQL audit logs to be exported. |

### SQL洞察与审计 (SQL Explorer and Audit)

**Navigation**: Instances > Autonomy Services > SQL Explorer and Audit

**Prerequisites**:
- An RDS instance using subscription or pay-as-you-go billing (serverless instances not supported)
- Database Autonomy Service (DAS) Enterprise Edition enabled on the Alibaba Cloud account
- (RAM users only) The AliyunRDSReadOnlyWithSQLLogArchiveAccess permission granted to use the Audit feature

**Steps**:

1. Go to the Instances page and select the region of the RDS instance, then click the instance ID  
   - Element: **Instances** (link) — top navigation bar

2. In the left-side navigation pane, choose Autonomy Services > SQL Explorer and Audit  
   - Element: **Autonomy Services** (menu) — left-side navigation panel

3. Click Enable Audit Logs, then configure and activate features in the pop-up window  
   - Element: **Enable Audit Logs** (button) — main content area  
   - Notes: The console enables the highest DAS Enterprise Edition supported in the current region.

4. Verify that both Audit and SQL Explorer tabs are visible on the SQL Explorer and Audit page  
   - Element: **SQL Explorer and Audit** (tab) — top navigation  
   - Notes: If both tabs are visible, the feature is active and ready to use.

5. Click Service Settings to modify storage duration  
   - Element: **Service Settings** (button) — main content area

6. Modify the storage duration and submit changes  
   - Element: **Submit** (button) — form footer  
   - Notes: For DAS Enterprise V3, different storage durations can be set for individual subfeatures.

7. On the Audit tab, in the Logs area, click Export  
   - Element: **Export** (button) — Logs area

8. Specify Export Field and Export Time Range, then click Next  
   - Element: **Next** (button) — dialog box

9. Download the exported log file from View Exported Logs (V1/V2) or Tasks (V3)  
   - Element: **View Exported Logs** (button) — Audit tab  
   - Notes: For DAS Enterprise V1/V2: Click View Exported Logs and download the file. For DAS Enterprise V3: Click Tasks and download from task list.

10. Click Service Settings to disable SQL Explorer and Audit  
    - Element: **Service Settings** (button) — main content area

11. Uncheck all SQL Explorer and Audit features and click Submit (for DAS Enterprise V3)  
    - Element: **Submit** (button) — form footer  
    - Notes: Disabling permanently deletes all collected logs. Export logs before disabling.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Audit Retention | number_input | No | — | Sets the duration (in days) for which audit logs are retained |
| CSV Separator | dropdown | No | Comma, Semicolon, Tab | Specifies the delimiter used in exported CSV files when hybrid storage is enabled |

### 数据库日志 (Database Logs)

**Navigation**: Console > ApsaraDB RDS > Instances > Logs and Audit

**Prerequisites**:
- An RDS instance must be created and running
- User must have sufficient permissions to access logs and audit data

**Steps**:

1. Navigate to the RDS console  
   - Element: **RDS** (link) — left navigation panel

2. Select the target instance from the instance list  
   - Element: **Instance ID or Instance Name** (link) — main content area

3. Click on the 'Logs and Audit' tab  
   - Element: **Logs and Audit** (tab) — top navigation bar of the instance details page

4. Select the type of log to view (e.g., Error Log, Slow Log, Audit Log)  
   - Element: **Log Type dropdown** (dropdown) — top of the logs section  
   - Notes: Available options: Error Log, Slow Log, Audit Log, General Log

5. Set the time range for log retrieval  
   - Element: **Time Range selector** (date_picker) — above the log table  
   - Notes: Default is last 24 hours; can be extended up to 7 days

6. Click 'Query' to retrieve logs  
   - Element: **Query** (button) — right side of the time range selector

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Log Type | dropdown | Yes | Error Log, Slow Log, Audit Log, General Log | Specifies which type of log to retrieve. Each log type contains different kinds of database activity records. |
| Time Range | date_picker | Yes | — | Defines the time period for which logs will be fetched. Maximum supported duration is 7 days. |

## 常见问题

Q: Where can I find the SQL audit logs after enabling SQL Explorer?
A: After enabling SQL Explorer and Audit, go to the instance details page, click "Autonomy Services" in the left navigation, then select "SQL Explorer and Audit". The logs appear under the "Audit" tab once collection begins.

Q: What happens if I disable SQL Audit or SQL Explorer?
A: Disabling either feature permanently deletes all collected audit logs. Always export important logs before disabling the feature.

Q: Can I modify the IP whitelist after creating an RDS instance?
A: Yes, you can add, remove, or modify IP addresses in the whitelist at any time via the "Whitelist and SecGroup" section of the instance details page.

Q: Do I need special permissions to view audit logs as a RAM user?
A: Yes, RAM users require the "AliyunRDSReadOnlyWithSQLLogArchiveAccess" permission to access the Audit feature and view SQL audit logs.

Q: How long are database logs retained by default?
A: Error logs and slow logs are typically retained for up to 7 days in the console. SQL audit logs (via SQL Explorer) have a default retention of 30 days, which can be adjusted in Service Settings.