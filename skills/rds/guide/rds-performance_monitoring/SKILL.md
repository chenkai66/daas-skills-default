---
name: rds-performance_monitoring
description: |
  This guide covers step-by-step console operations for ApsaraDB RDS performance monitoring, including viewing metrics, configuring alert rules, enabling Performance Insight, analyzing slow SQL, setting up event alerting, and managing alert groups. It supports PostgreSQL, MariaDB, and PPAS instances through the RDS web console.
  Trigger: performance monitoring, 性能监控, console, 控制台, operation, 操作, dashboard, 监控大盘, alert rule, 告警规则, alert group, 告警组, Performance Insight, 性能洞察, slow SQL, 慢SQL分析, CloudDBA, 实时监控, event alerting, 事件告警, monitoring frequency, 监控频率, database performance, 数据库性能, UI, 界面, web, 页面, how-to, 指南, tutorial, 教程
---

# ApsaraDB RDS 性能监控 (Performance Monitoring) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前置条件 | 说明 |
|------|-----------|---------|------|
| CloudDBA数据库性能优化 (CloudDBA Database Performance Optimization) | Console > ApsaraDB RDS > Instances > CloudDBA | An ApsaraDB RDS instance is created and running | Use CloudDBA to receive and apply performance optimization suggestions |
| 查看和配置监控 (View and Configure Monitoring) | Console > RDS > Instances > Monitoring Management | An ApsaraDB RDS instance must be created and running | View real-time metrics and configure collection intervals and thresholds |
| 管理告警规则 (Manage Alert Rules) | Console > RDS > Instances > [Instance ID] > Monitoring and Alerts > Alerts | An RDS instance exists; alert contact group configured | Enable Initiative Alert or manage custom alert rules via CloudMonitor |
| 监控数据库性能 (Monitor Database Performance) | Console > ApsaraDB RDS > Instances > Monitoring and Alerts | An RDS instance must be created and running | View CPU, disk I/O, memory, and connection metrics on the monitoring dashboard |
| 启用性能洞察 (Enable Performance Insight) | Console > ApsaraDB RDS > Instances > [Instance ID] > Monitoring And Alerts > Performance Insight | RDS instance running PostgreSQL 13+, High-availability or Cluster Edition, engine version ≥20240530 | Activate deep performance analysis using Average Active Sessions (AAS) |
| 查看性能趋势 (View Performance Trends) | Console > RDS > Instances > [Instance ID] > Autonomy Service > Dashboard | An ApsaraDB RDS for PostgreSQL instance deployed in the desired region | Analyze historical metric trends with DAS Performance Trends |
| 分析慢SQL语句 (Analyze Slow SQL Statements) | Console > RDS > Instances > [Instance ID] > Autonomy Services > Slow Query Logs | RDS instance running High-availability Edition | Identify, sample, and optimize slow SQL queries using DAS |
| 设置监控与告警 (Set Up Monitoring and Alerts) | Console > ApsaraDB RDS > Instances > Monitoring and Alerts | An ApsaraDB RDS instance must be created and running | Create custom alert rules with thresholds and notification methods |
| 启用事件告警 (Enable Event Alerting) | Console > RDS > Autonomous Service > Diagnosis & Optimization > Self-Governance Center | RDS for PostgreSQL High-availability Edition | Subscribe to event notifications for failovers, maintenance, and health issues |
| 配置告警组 (Configure Alert Group) | Console > ApsaraDB RDS for PostgreSQL > Instances > Monitoring and Alerts > Alerts | Instance must be PostgreSQL 10/11 Cluster Edition (Standard SSD) | Create or manage contact groups for alert notifications |

## 操作步骤

### CloudDBA数据库性能优化 (CloudDBA Database Performance Optimization)

**Navigation**: Console > ApsaraDB RDS > Instances > CloudDBA

**Prerequisites**:
- An ApsaraDB RDS instance is created and running
- Access to the Alibaba Cloud console with appropriate permissions
- Basic understanding of database performance metrics

**Steps**:

1. Navigate to the CloudDBA dashboard  
   - Element: **CloudDBA** (link) — left navigation panel

2. Select the target RDS instance from the instance list  
   - Element: **Instance List** (dropdown) — main content area  
   - Notes: The instance must be in a running state to access CloudDBA features.

3. Click on 'Performance Optimization' tab  
   - Element: **Performance Optimization** (tab) — top navigation bar

4. Review the recommended optimization suggestions  
   - Element: **Recommendations** (section) — main content area  
   - Notes: Suggestions may include query tuning, index creation, or configuration adjustments.

5. Apply a recommended optimization action  
   - Element: **Apply** (button) — bottom of each recommendation card  
   - Notes: Some actions require confirmation before execution.

### 查看和配置监控 (View and Configure Monitoring)

**Navigation**: Console > RDS > Instances > Monitoring Management

**Prerequisites**:
- An ApsaraDB RDS instance must be created and running
- User must have permissions to view and configure monitoring settings

**Steps**:

1. Navigate to the RDS console  
   - Element: **RDS** (link) — left navigation panel

2. Select the target RDS instance from the instance list  
   - Element: **Instance ID or DB Instance ID** (text_input) — main content area  
   - Notes: Use the search bar if needed to filter instances

3. Click on the 'Monitoring' tab  
   - Element: **Monitoring** (tab) — top navigation bar of the instance details page

4. Configure monitoring parameters such as metric collection intervals and alert thresholds  
   - Element: **Edit Monitoring Settings** (button) — top-right corner of the monitoring dashboard  
   - Notes: Screenshots may show the metric selection interface with checkboxes for CPU, Memory, Disk I/O, etc.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Metric Collection Interval | dropdown | Yes | 1 minute, 5 minutes, 10 minutes, 15 minutes | Sets how frequently performance metrics are collected and stored |
| Enable Alerts | toggle | No | On, Off | Enables sending alerts when thresholds are exceeded |
| CPU Usage Threshold (%) | number_input | No | — | Threshold value for triggering CPU usage alerts |
| Memory Usage Threshold (%) | number_input | No | — | Threshold value for triggering memory usage alerts |

### 管理告警规则 (Manage Alert Rules)

**Navigation**: Console > RDS > Instances > [Instance ID] > Monitoring and Alerts > Alerts

**Prerequisites**:
- An ApsaraDB RDS for MariaDB or PostgreSQL instance must exist
- Access to the Alibaba Cloud console
- A configured alert contact group (for sending notifications)

**Steps**:

1. Go to the Instances page and select the region where your instance resides, then click the instance ID  
   - Element: **Instances** (link) — top navigation bar

2. Click Monitoring and Alerts in the left-side navigation pane  
   - Element: **Monitoring and Alerts** (menu) — left navigation panel

3. Click the Alerts tab  
   - Element: **Alerts** (tab) — main content area

4. Turn on Initiative Alert in the upper-right corner of the tab  
   - Element: **Initiative Alert** (checkbox) — upper-right corner  
   - Notes: This enables automatic alerting for key metrics without manual rule configuration.

5. Click Alert Rule Settings to open the CloudMonitor console  
   - Element: **Alert Rule Settings** (button) — upper-right corner  
   - Notes: Redirects to the CloudMonitor console for advanced alert management.

6. On the Alert Rules page, find the desired rule and choose an action (Details, Alert History, Modify, Disable, Enable, Delete)  
   - Element: **Details** (button) — table_row  
   - Notes: Actions are available per rule in the table; each button performs a specific management function.

### 监控数据库性能 (Monitor Database Performance)

**Navigation**: Console > ApsaraDB RDS > Instances > Monitoring and Alerts

**Prerequisites**:
- An RDS instance must be created and running
- Permissions to access the RDS console
- Notification method (e.g., email, SMS) configured in the account settings

**Steps**:

1. Navigate to the RDS console  
   - Element: **RDS** (link) — top navigation panel

2. Select the target instance from the instance list  
   - Element: **Instance ID or Instance Name** (link) — instance list table

3. Click on the 'Monitoring and Alerts' tab  
   - Element: **Monitoring and Alerts** (tab) — top navigation panel of the instance details page

4. Configure alert thresholds for CPU usage, disk I/O, and connection count  
   - Element: **Set Threshold** (button) — Monitoring and Alerts section  
   - Notes: Adjust values based on workload patterns; default thresholds may not suit all use cases.

5. Select notification methods for alerts  
   - Element: **Notification Channels** (dropdown) — Alert Settings panel  
   - Notes: Ensure the selected channels are active and have valid contact information.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| CPU Usage Threshold | number_input | Yes | — | The percentage of CPU utilization at which an alert is triggered. |
| Disk I/O Threshold | number_input | Yes | — | The disk I/O rate threshold (in IOPS) that triggers an alert. |
| Connection Count Threshold | number_input | Yes | — | The maximum number of concurrent connections before an alert is issued. |
| Notification Method | checkbox | No | Email, SMS, Webhook | Choose one or more methods to receive alert notifications. |

### 启用性能洞察 (Enable Performance Insight)

**Navigation**: Console > ApsaraDB RDS > Instances > [Instance ID] > Monitoring And Alerts > Performance Insight

**Prerequisites**:
- An RDS instance running PostgreSQL 13 or later
- An instance in the High-availability Edition or Cluster Edition
- A minor engine version of 20240530 or later

**Steps**:

1. Log on to the ApsaraDB RDS console and select the region where your instance resides, then click the instance ID  
   - Element: **Instances** (link) — top navigation panel

2. In the left navigation pane, choose Monitoring And Alerts, then click the Performance Insight tab  
   - Element: **Monitoring And Alerts** (menu) — left navigation panel

3. Click Enable Performance Insight. In the dialog box, click OK  
   - Element: **Enable Performance Insight** (button) — main content area  
   - Notes: To disable the feature, click Disable Performance Insight on the Performance Insight tab.

4. Wait a few moments for data to appear on the Performance Insight page  
   - Notes: Data may take up to 1–2 minutes to populate after enabling.

5. Select a time range and click View to analyze performance  
   - Element: **View** (button) — top-right corner

### 查看性能趋势 (View Performance Trends)

**Navigation**: Console > RDS > Instances > [Instance ID] > Autonomy Service > Dashboard

**Prerequisites**:
- An ApsaraDB RDS for PostgreSQL instance deployed in the desired region
- Access to the Alibaba Cloud console with appropriate permissions

**Steps**:

1. Go to the Instances page and select the region where the instance resides, then click the instance ID  
   - Element: **Instances** (link) — top navigation bar

2. In the left navigation pane, choose Autonomy Service > Dashboard  
   - Element: **Autonomy Service** (menu) — left navigation panel

3. Use the time range selector to query a specific time period  
   - Element: **time range selector** (dropdown) — top of the Dashboard page  
   - Notes: Historical data is available for the last 30 days

4. Click the real-time refresh icon next to the time range selector  
   - Element: **real-time mode icon** (button) — next to the time range selector  
   - Notes: Dashboard refreshes every 5 seconds in real-time mode

5. Set Data Granularity to 5 seconds, 30 seconds, or 1 minute  
   - Element: **Data Granularity** (dropdown) — top of the Dashboard page

6. Click the metric details icon next to a metric name to view sub-metrics and descriptions  
   - Element: **metric details icon** (button) — next to each metric name  
   - Notes: Icon appears as a small 'i' or chart symbol

7. For Cluster Edition instances, select one or more nodes to compare metrics side by side  
   - Element: **node selection** (checkbox) — top of the Dashboard page

8. Click Previous Version in the upper-right corner to access the previous version of Performance Trends  
   - Element: **Previous Version** (button) — upper-right corner of the Dashboard page  
   - Notes: Available only on the current version of the Dashboard

9. On the Performance Trends page, click More Metrics to choose which metrics to display  
   - Element: **More Metrics** (button) — top of the Performance Trends page  
   - Notes: Opens a modal to select metrics

10. Select event levels to overlay on charts  
    - Element: **event level selector** (checkbox) — top of the Performance Trends page  
    - Notes: Events appear as markers on the CPU Utilization chart

11. Drag across a metric chart to select a time window, then click Diagnosis to run a diagnosis on that period  
    - Element: **Diagnosis** (button) — top of the selected chart

12. Click Details in any chart to zoom in and adjust the time range  
    - Element: **Details** (button) — top of the chart

13. On the Custom Charts page, click New Monitoring Market to create a new dashboard  
    - Element: **New Monitoring Market** (button) — top of the Custom Charts page

14. Enter a market name and click OK  
    - Element: **OK** (button) — in the modal dialog

15. Click Add Nodes and Metrics to select target nodes and metrics  
    - Element: **Add Nodes and Metrics** (button) — top of the Custom Charts page

16. Click the confirmation icon to add selected metrics  
    - Element: **confirmation icon** (button) — next to the added metrics  
    - Notes: Icon appears as a checkmark

17. Click OK to save the custom chart  
    - Element: **OK** (button) — bottom of the modal

### 分析慢SQL语句 (Analyze Slow SQL Statements)

**Navigation**: Console > RDS > Instances > [Instance ID] > Autonomy Services > Slow Query Logs

**Prerequisites**:
- An RDS instance running RDS High-availability Edition

**Steps**:

1. Go to the Instances page and select the region where the instance resides. Find the instance and click its ID.  
   - Element: **Instances** (link) — top navigation bar

2. In the left-side navigation pane, choose Autonomy Services > Slow Query Logs.  
   - Element: **Autonomy Services** (menu) — left-side navigation panel

3. On the Slow Log Analysis tab, set a time range to view the trend chart, statistics, and details for slow queries within that period.  
   - Element: **Slow Log Analysis** (tab) — main content area  
   - Notes: The end time must be later than the start time, and the interval cannot exceed 24 hours. You can query slow query logs from the past month.

4. Click a time point in the trend chart to view statistics and details for slow queries at that moment.  
   - Notes: Interactive chart allows point-in-time inspection.

5. Click Export Slow Log to download the slow query logs.  
   - Element: **Export Slow Log** (button) — main content area

6. On the Slow Log Statistics tab, view slow queries grouped by SQL template.  
   - Element: **Slow Log Statistics** (tab) — main content area

7. Click Sample in the Actions column to open the Slow Log Sample dialog and view details of individual query executions.  
   - Element: **Sample** (button) — Actions column

8. Click Optimize in the Actions column to open the SQL Diagnostic Optimization dialog. DAS analyzes the query and provides optimization suggestions.  
   - Element: **Optimize** (button) — Actions column  
   - Notes: Optimization suggestions may take more than 20 seconds to appear.

9. After analysis completes, copy the optimized SQL using the Copy button or discard suggestions using Cancel.  
   - Element: **Copy** (button) — upper-right corner

10. On the Slow Log Details tab, find a specific SQL template and click Optimize in the Actions column to run SQL diagnostic optimization.  
    - Element: **Optimize** (button) — Actions column

### 设置监控与告警 (Set Up Monitoring and Alerts)

**Navigation**: Console > ApsaraDB RDS > Instances > Monitoring and Alerts

**Prerequisites**:
- An ApsaraDB RDS instance must be created and running
- Access permissions to the RDS console

**Steps**:

1. Navigate to the ApsaraDB RDS console  
   - Element: **ApsaraDB RDS** (link) — left navigation panel

2. Select the target RDS instance from the instance list  
   - Element: **Instances** (menu) — left navigation panel

3. Click on the 'Monitoring and Alerts' tab  
   - Element: **Monitoring and Alerts** (tab) — main content area

4. Configure alert rules by setting thresholds for metrics such as CPU usage or disk space  
   - Element: **Create Alert Rule** (button) — top-right corner  
   - Notes: Specify metric, threshold value, and duration for triggering the alert

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Metric | dropdown | Yes | CPU Usage, Disk Space, Connection Count, IOPS, Latency | Select the performance metric to monitor |
| Threshold | number_input | Yes | — | Set the value at which the alert will be triggered |
| Duration | text_input | Yes | 1 minute, 5 minutes, 10 minutes, 30 minutes | Define how long the threshold must be exceeded before triggering an alert |
| Notification Method | checkbox | No | Email, SMS, DingTalk | Choose one or more channels to receive alert notifications |

### 启用事件告警 (Enable Event Alerting)

**Navigation**: Console > RDS > Autonomous Service > Diagnosis & Optimization > Self-Governance Center

**Prerequisites**:
- An ApsaraDB RDS for PostgreSQL instance running RDS High-availability Edition

**Steps**:

1. Go to the Self-Governance Center page  
   - Element: **Self-Governance Center** (menu) — left navigation panel

2. Click the Enable Subscription Service switch  
   - Element: **Enable Subscription Service** (switch) — main content area

3. Set the severity level of events that trigger notifications  
   - Element: **Severity Level** (dropdown) — main content area  
   - Notes: Options: Critical, Warning, Optimization, Notification

4. Select contacts or groups to receive notifications  
   - Element: **Select Contact (Group)** (button) — main content area  
   - Notes: Click the icon to move contacts or groups to the Selected Contacts (Groups) list

5. Choose notification methods  
   - Element: **Notification Method** (dropdown) — main content area  
   - Notes: Options: Text message, Webhook, Text message + Webhook, Text message + Email. Webhook supports DingTalk, WeCom, Lark, and ARMS.

6. Set the notification language  
   - Element: **Notification Language** (dropdown) — main content area  
   - Notes: Only Chinese is supported currently

7. Set the minimum notification interval  
   - Element: **Minimum Notification Interval** (text_input) — main content area

8. Click OK to save settings  
   - Element: **OK** (button) — bottom-right corner

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Severity Level | dropdown | No | Critical, Warning, Optimization, Notification | The severity level of events that trigger notifications. |
| Select Contact (Group) | button | No | — | Click to move contacts or groups to the Selected Contacts (Groups) list. When an event is triggered, the selected contacts or groups are notified. |
| Notification Method | dropdown | No | Text message, Webhook, Text message + Webhook, Text message + Email | The method used to send notifications when an event is triggered. |
| Notification Language | dropdown | No | Chinese | Currently, only Chinese is supported. |
| Minimum Notification Interval | text_input | No | — | The minimum interval at which notifications are resent. If an event continues to be triggered after the initial notification, a new notification is sent after this interval. |

### 配置告警组 (Configure Alert Group)

**Navigation**: Console > ApsaraDB RDS for PostgreSQL > Instances > Monitoring and Alerts > Alerts

**Prerequisites**:
- Instance edition must be PostgreSQL 11 Cluster Edition (Standard SSD) or PostgreSQL 10 Cluster Edition (Standard SSD)

**Steps**:

1. Log on to the ApsaraDB RDS for PostgreSQL console  
   - Element: **ApsaraDB RDS for PostgreSQL console** (link) — upper-left corner of the page

2. Select the region where the instance is located  
   - Element: **region dropdown** (dropdown) — upper-left corner of the page

3. Find the instance and click the instance ID  
   - Element: **instance ID** (link) — main content area

4. Choose Monitoring and Alerts > Alerts from the left-side navigation pane  
   - Element: **Monitoring and Alerts** (menu) — left-side navigation panel

5. Click 'Not configured. Click here to configure alert settings.' on the Alerts tab  
   - Element: **Not configured. Click here to configure alert settings.** (button) — main content area

6. Click 'Add Contact Group' in the dialog box, enter the group name, and click OK  
   - Element: **Add Contact Group** (button) — dialog box  
   - Notes: The contact group is shared by different instances. If already created, you can skip to step 9.

7. Click 'Add Contact', then choose either 'Sync Contacts with CloudMonitor' or 'Create Contact'  
   - Element: **Add Contact** (button) — main content area

8. Select contacts to add and click 'Add'  
   - Element: **Add** (button) — main content area

9. Click 'Next'  
   - Element: **Next** (button) — main content area

10. Click 'Submit' and then 'OK' in the message box  
    - Element: **Submit** (button) — main content area

11. (For editing existing group) Click the alert group name next to Configured Contact Group  
    - Element: **Configured Contact Group** (link) — main content area

12. Perform operations: Add Contact, Modify, or Remove  
    - Element: **Add Contact** (button) — page  
    - Notes: Available actions include adding, modifying, or removing contacts from the group.

## 常见问题

Q: Where can I view real-time CPU and memory usage for my RDS instance?
A: Navigate to Console > RDS > Instances > [Your Instance ID] > Monitoring and Alerts. The Monitoring tab displays real-time charts for CPU, memory, disk I/O, and connections.

Q: What happens if I leave the alert threshold fields empty when creating an alert rule?
A: Alert rules require a threshold value to be set. The form will not allow submission without a valid numeric threshold for the selected metric.

Q: Can I modify Performance Insight settings after enabling it?
A: Yes. After enabling Performance Insight, you can return to the same tab to disable it or adjust the time range and analysis parameters. However, the core data collection cannot be customized beyond enabling/disabling.

Q: Do I need to configure an alert group before setting up alert rules?
A: Yes. Alert rules require at least one contact or contact group to notify. You must first configure an alert group via the Alerts tab or CloudMonitor before creating functional alert rules.

Q: How long does it take for slow SQL analysis data to appear after enabling logging?
A: Slow query logs are processed by Database Autonomy Service (DAS). Data typically appears within 5–10 minutes after queries are executed, provided slow query logging is enabled on the RDS instance.