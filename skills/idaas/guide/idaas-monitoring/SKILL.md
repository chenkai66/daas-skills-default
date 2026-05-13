---
name: idaas-monitoring
description: |
  This guide covers console operations for viewing, analyzing, exporting, and managing logs and monitoring data in Alibaba Cloud IDaaS (Identity as a Service). It includes steps for accessing system logs, administrator operation logs, user behavior logs, authentication statistics dashboards, and exporting logs to Simple Log Service (SLS). Users can perform filtering, searching, exporting, and real-time analysis through the web interface.
  Trigger: SLS, Simple Log Service, admin logs, analysis, analytics, audit, audit logs, authentication statistics, behavior analysis, behavior logs, console, dashboard, event type, export, failure rate, filter, log query, logs, metrics, monitoring, query, reporting, reports, search, success rate, sync logs, time range, usage, user behavior, 事件类型, 分析, 同步日志, 失败率, 审计, 审计日志, 导出, 成功率, 报表, 指标, 控制台, 搜索, 操作, 日志, 日志查询, 时间范围, 查询, 用户行为, 用量, 界面, 监控, 管理台, 管理员日志, 行为分析, 行为日志, 认证统计, 过滤, 页面
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [排查认证相关问题](../../intent/idaas-troubleshoot-issues/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# IDaaS 日志与监控 (Logging and Monitoring) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 查看和分析日志 (View and Analyze Logs) | Console > Simple Log Service (SLS) > Log Management | Log delivery feature of SLS must be enabled to sync IDaaS CIAM logs; Logs must be delivered to the user's own SLS environment before querying or analyzing | Access and analyze system logs using SQL queries and visual dashboards in SLS |
| 导出日志到SLS (Export Logs to SLS) | Console > Simple Log Service > Audit & Security > Log Audit Service | Simple Log Service must be activated | Enable synchronization of IDaaS management and user behavior logs to SLS |
| 查看和管理日志 (Logs) | Console > IDaaS > Logs | User must have sufficient permissions to access logs; IDaaS service must be enabled in the account | View, filter, and export general system logs directly in the IDaaS console |
| 管理操作日志 (Management Operations) | Console > IDaaS > Manage > Log > Management | 无 | Review administrative actions with advanced filters by operator, object, event type, and result |
| 查询用户行为日志 (User Behavior) | Console > EIAM > [IDaaS Instance] > Manage > Log > User | 无 | Search and analyze user activity logs with detailed filtering options |
| 认证统计 (Authentication Statistics) | Console > IDaaS > Authentication Statistics | Access to the IDaaS console; Authentication requests must be made through billable interfaces | View dashboards showing authentication success/failure rates, methods, applications, and Cost Units (CU) balance |

## 操作步骤

### 查看和分析日志 (View and Analyze Logs)

**Navigation**: Console > Simple Log Service (SLS) > Log Management

**Prerequisites**:
- Log delivery feature of SLS must be enabled to sync IDaaS CIAM logs
- Logs must be delivered to the user's own SLS environment before querying or analyzing

**Steps**:

1. Navigate to the Simple Log Service console  
   - Element: **Simple Log Service (SLS)** (link) — top navigation panel

2. Select the project containing IDaaS CIAM logs  
   - Element: **Project List** (dropdown) — left navigation panel

3. Click on 'Log Management' to view available log groups  
   - Element: **Log Management** (menu) — main content area

4. Use SQL query syntax to filter specific logs such as 'logon failed'  
   - Element: **Query Editor** (text_input) — main content area  
   - Notes: Enter SQL queries like: SELECT * FROM `log_table` WHERE message LIKE '%logon failed%'

5. Apply visual analytics dashboard to identify trends and anomalies  
   - Element: **Visual Analytics** (tab) — top-right corner  
   - Notes: Use pre-built templates or create custom charts for performance optimization and threat detection

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Storage Duration | number_input | No | — | Set the number of days to retain logs; default is 180 days. If multiple log types are enabled, the maximum value among them will be applied. |
| Tiered Storage | toggle | No | Enabled, Disabled | Enables hot/cold storage separation. If enabled, hot storage duration is determined by the maximum value among active log types. |
| Alert Notification Methods | checkbox | No | Phone Call, Text Message, Email, DingTalk Robot | Select one or more methods to receive alerts when keyword-based rules are triggered. |

### 导出日志到SLS (Export Logs to SLS)

**Navigation**: Console > Simple Log Service > Audit & Security > Log Audit Service

**Prerequisites**:
- Simple Log Service must be activated

**Steps**:

1. Click the Audit & Security tab, then click Log Audit Service to go to the configuration page  
   - Element: **Audit & Security** (tab) — Log Application section  
   - Notes: If the configuration page is not displayed, click **Log Audit Service (New Version)** (link), then click **Back to Old Version** to access the correct interface.

2. In the left-side navigation pane, click the Audit Configurations icon and choose Access to Cloud Products > Global Configurations  
   - Element: **Audit Configurations** (icon) — left-side navigation pane

3. In the IDaaS section, turn on EIAM Management Log and EIAM User Behavior Log  
   - Element: **EIAM Management Log** (checkbox) — IDaaS section  
   - Element: **EIAM User Behavior Log** (checkbox) — IDaaS section

4. In the left-side navigation pane, click the Audit Query icon and then choose IDaaS  
   - Element: **Audit Query** (icon) — left-side navigation pane

**Form Fields**:  
None

### 查看和管理日志 (Logs)

**Navigation**: Console > IDaaS > Logs

**Prerequisites**:
- User must have sufficient permissions to access logs
- IDaaS service must be enabled in the account

**Steps**:

1. Navigate to the Logs page in the IDaaS console  
   - Element: **Logs** (link) — left navigation panel

2. Use the search bar to filter logs by time range, event type, or user ID  
   - Element: **Search** (text_input) — top-right corner  
   - Notes: Supports keyword search and advanced filters

3. Click on a log entry to view detailed information  
   - Element: **View Details** (button) — in the log list row  
   - Notes: Displays full log content including timestamp, source IP, and action performed

4. Export selected logs to a CSV file  
   - Element: **Export** (button) — top-right corner  
   - Notes: Available for up to 10,000 records per export

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Time Range | dropdown | Yes | Last 1 hour, Last 6 hours, Last 24 hours, Last 7 days, Custom | Specifies the time period for which logs are displayed |
| Event Type | checkbox | No | Login, Logout, User Creation, Role Assignment, Session Timeout | Filter logs by specific event types |
| User ID | text_input | No | — | Enter a specific user ID to filter logs related to that user |

### 管理操作日志 (Management Operations)

**Navigation**: Console > IDaaS > Manage > Log > Management

**Prerequisites**:  
无

**Steps**:

1. Log on to the IDaaS console and select the corresponding instance  
   - Element: **Manage** (button) — Actions column

2. Navigate to the Management tab under the Log module  
   - Element: **Log > Management** (menu) — top navigation panel

3. Set the time range for logs by editing start/end times or selecting from dropdown  
   - Element: **Time range** (dropdown) — top of the log management interface  
   - Notes: Options include last week, last month, last three years, last six months, etc.

4. Apply advanced search filters using operator type, object type, event type, and event result  
   - Element: **Operator type** (dropdown) — filter panel

5. Execute the search by clicking the Search button  
   - Element: **Search** (button) — filter panel

6. Clear all filter conditions using the Reset button  
   - Element: **Reset** (button) — filter panel

7. View detailed log information by clicking on a log record  
   - Element: **Log record** (link) — results table

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Time range | text_input | No | Last week, Last month, Last three years, Last six months | Specifies the time period for which logs are retrieved. |
| Operator type | dropdown | No | IDaaS account, IDaaS application, RAM user, RAM role | Filters logs by the type of user or entity that performed the operation. |
| Object type | dropdown | No | Account, Organization, User group, Identity provider, Application | Filters logs by the type of resource that was operated on. |
| Event type | dropdown | No | Application, Authentication, Authorization | Filters logs by the category of the operation performed. |
| Event result | dropdown | No | Success, Skipped, Failed | Filters logs by the outcome status of the operation. |

### 查询用户行为日志 (User Behavior)

**Navigation**: Console > EIAM > [IDaaS Instance] > Manage > Log > User

**Prerequisites**:  
无

**Steps**:

1. Log on to the IDaaS console  
   - Element: **IDaaS console** (link) — top navigation

2. Select EIAM from the left-side navigation pane  
   - Element: **EIAM** (menu) — left-side navigation panel

3. Select the corresponding IDaaS instance and click Manage  
   - Element: **Manage** (button) — operation column

4. Navigate to Log > User  
   - Element: **User** (tab) — Log section

5. Set time range for log records  
   - Element: **Time range** (dropdown) — filter panel  
   - Notes: Options include last week, last month, last three months, last six months, or custom range

6. Select operator type from dropdown  
   - Element: **Operator type** (dropdown) — filter panel  
   - Notes: Options: IDaaS account, IDaaS application, RAM user, RAM role, etc.

7. Select event type from dropdown  
   - Element: **Event type** (dropdown) — filter panel  
   - Notes: Options: all event types, account joining organization, registering authenticator, etc.

8. Select object type from dropdown  
   - Element: **Object type** (dropdown) — filter panel  
   - Notes: Options: account, organization, user group, identity provider, application, etc.

9. Select event result status from dropdown  
   - Element: **Event result** (dropdown) — filter panel  
   - Notes: Options: success/skipped, failed, etc.

10. Click Search button to execute query  
    - Element: **Search** (button) — filter panel

11. Click Reset button to clear all filter conditions  
    - Element: **Reset** (button) — filter panel

12. Check Search and collapse to hide filter panel  
    - Element: **Search** (checkbox) — filter panel  
    - Notes: Automatically collapses the filter panel after search

13. Click on a log record to view detailed information  
    - Element: **log record** (table_row) — results table  
    - Notes: Displays full log details in expanded view

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Time range | dropdown | No | Last week, Last month, Last three months, Last six months, Custom | Filter logs by time period |
| Operator type | dropdown | No | IDaaS account, IDaaS application, RAM user, RAM role | Filter logs by the type of user performing the operation |
| Event type | dropdown | No | All event types, Account joining organization, Registering authenticator | Filter logs by specific event such as authentication or registration |
| Object type | dropdown | No | Account, Organization, User group, Identity provider, Application | Filter logs by the type of object being operated on |
| Event result | dropdown | No | Success/Skipped, Failed | Filter logs by the outcome of the operation |

### 认证统计 (Authentication Statistics)

**Navigation**: Console > IDaaS > Authentication Statistics

**Prerequisites**:
- Access to the IDaaS console
- Authentication requests must be made through billable interfaces

**Steps**:

1. Navigate to the Authentication Statistics page  
   - Element: **Authentication Statistics** (link) — left navigation panel

2. Select a time range for the statistics  
   - Element: **Time Range** (dropdown) — top-right corner  
   - Notes: Options include 'Today', 'Last 7 Days', and 'Last 30 Days'

3. Filter by authentication method  
   - Element: **Authentication Method** (dropdown) — filter section  
   - Notes: Available methods include OAuth, SAML, and API Key

4. View application-specific authentication statistics  
   - Element: **Application** (dropdown) — filter section  
   - Notes: Select a specific application to view its authentication metrics

5. View the line chart of authentication trends  
   - Element: **Line Chart** (panel) — main content area  
   - Notes: Displays successful and failed authentications over the last 7 days

6. Check the available balance in Cost Units (CU)  
   - Element: **Available Balance** (text_input) — top-right corner  
   - Notes: Balance increases after renewal and decreases with each authentication request

7. Go to the Authentication Records page for detailed logs  
   - Element: **Authentication Records** (link) — bottom of the page  
   - Notes: Click to view individual request details, including date, method, and status

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Time Range | dropdown | No | Today, Last 7 Days, Last 30 Days | Specifies the time period for which authentication statistics are displayed |
| Authentication Method | dropdown | No | OAuth, SAML, API Key | Filters statistics by the authentication method used |
| Application | dropdown | No | — | Filters statistics by the specific application that initiated the authentication |

## 常见问题

Q: Where can I find logs for administrative actions like user creation or role assignment?
A: Administrative operation logs are available under Console > IDaaS > Manage > Log > Management. You can filter by "Operator type", "Object type", and "Event type" such as "User Creation" or "Role Assignment".

Q: Can I export more than 10,000 log records at once from the IDaaS console?
A: No. The built-in Export button in the IDaaS Logs page supports exporting up to 10,000 records per operation. For larger volumes, enable log export to Simple Log Service (SLS) and use SLS’s export capabilities.

Q: Why don’t I see any logs in the Authentication Statistics dashboard?
A: Authentication statistics only appear if authentication requests were made through billable interfaces (e.g., OAuth, SAML, API Key). Ensure your applications are actively using these methods and that sufficient time has passed for data aggregation.

Q: Do I need to manually enable log delivery to SLS before viewing IDaaS logs there?
A: Yes. You must first activate Simple Log Service and enable "EIAM Management Log" and "EIAM User Behavior Log" in the Log Audit Service under Audit & Security. Synchronization logs are not included in this export.

Q: What happens if I leave the "Time Range" field blank when searching logs?
A: Most log pages apply a default time range (e.g., "Last 24 hours" in the Logs page or "Last 7 Days" in Authentication Statistics). Leaving it blank typically uses this default, but explicit selection ensures accurate results.