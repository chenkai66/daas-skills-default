---
name: eb-monitoring
description: |
  This guide covers step-by-step console operations for monitoring EventBridge event streams, including configuring alert rules, creating dashboards, exporting real-time monitoring data, and integrating HUAWEI CLOUD Cloud Eye alerts. It provides navigation paths, UI element references, form parameters, and automation-ready instructions for browser-based workflows.
  Trigger: Cloud Eye, HUAWEI CLOUD, alert, console, dashboard, data export, integration, metrics, monitoring, monitoring configuration, monitoring rules, notification, performance monitoring, real-time monitoring, resource monitoring, system monitoring, 仪表板, 告警, 实时监控, 性能监控, 指标, 控制台, 操作, 数据导出, 界面, 监控, 监控规则, 监控配置, 管理台, 系统监控, 资源监控, 通知, 页面
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [监控事件流并设置告警](../../intent/eb-monitor-events/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# EventBridge 监控 (Monitoring) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 配置告警规则 (Configure Alert Rules) | Console > Event Streams > Metric Monitoring > Configure Alert Rules | Activated EventBridge and granted permissions to a RAM user, Created an event stream | Set up alert rules to monitor event stream metrics and receive notifications when thresholds are breached |
| 创建仪表板 (Create Dashboards) | Console > CloudMonitor > Dashboards > Create Dashboard | EventBridge is activated and the required permissions are granted to a RAM user, An event stream is created, Hybrid Cloud Monitoring is activated, A namespace is created | Create and configure custom dashboards to visualize EventBridge monitoring metrics |
| 导出监控数据 (Export Monitoring Data) | Console > CloudMonitor > Metric Monitoring > Export monitoring data in real time | Activated EventBridge and granted the required permissions to a RAM user, Created a custom event stream, Activated Hybrid Cloud Monitoring | Enable real-time export of monitoring metrics from an event stream to external systems |
| 集成华为云Cloud Eye (Integrate HUAWEI CLOUD Cloud Eye with EventBridge) | EventBridge > Event Buses > Event Tracking | An activated EventBridge service with RAM user permissions, A custom event bus, A HUAWEI CLOUD account | Route HUAWEI CLOUD Cloud Eye alarm notifications to Alibaba Cloud EventBridge via SMN and HTTP event source |

## 操作步骤

### 配置告警规则 (Configure Alert Rules)

**Navigation**: Console > Event Streams > Metric Monitoring > Configure Alert Rules

**Prerequisites**:
- Activated EventBridge and granted permissions to a RAM user
- Created an event stream

**Steps**:

1. Log on to the **EventBridge console** (link) — top navigation bar
2. Select the region where your event stream resides using the **Region selector** (dropdown) — top navigation bar
3. Click the **Event stream name** (link) — main content area
4. Click **Metric Monitoring** (menu) — left-side navigation pane
5. Click the settings icon and then **Configure Alert Rules** (button) — upper-right corner of the Metric Monitoring page
6. Click **Create Alert Rule** (button) — Alert Rules page
7. In the Create Alert Rule panel, set **Product** (dropdown) to "EventStreaming"
   - Element: **Product** (dropdown) — Create Alert Rule panel
8. Set **Resource Range** (dropdown) to "All Resources"
   - Element: **Resource Range** (dropdown) — Create Alert Rule panel
9. Click **Add Rule** (button) to define rule conditions
   - Element: **Add Rule** (button) — Configure Rule Description panel
10. Configure notification by selecting an **Alert Contact Group** (dropdown)
    - Element: **Alert Contact Group** (dropdown) — Configure Notifications section
11. Set advanced options: choose **Mute For** (dropdown) and specify **Effective Period** (text_input)
    - Element: **Mute For** (dropdown) — Configure Advanced Settings section
12. Click **Confirm** (button) to submit the rule
    - Element: **Confirm** (button) — bottom of the Create Alert Rule panel
    - Notes: After clicking Submit, wait for the success message confirming rule creation

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Alert Rule | text_input | Yes | — | Name of the alert rule |
| Metric Type | dropdown | Yes | Simple Metric, Combined Metrics, Expression, Dynamic Threshold | Type of metric to monitor |
| Metric | text_input | Yes | — | Specific metric to monitor |
| Alert Level | dropdown | Yes | Warning (Warn), Critical (Crt) | Severity level of the alert |
| Threshold | text_input | Yes | — | Value that triggers the alert |
| Alert Contact Group | dropdown | Yes | — | Contact group that receives alerts |
| Mute For | dropdown | No | 1 minute, 5 minutes, 15 minutes, 30 minutes, 60 minutes, 3 hours, 6 hours, 12 hours, 24 hours | Time period to suppress duplicate alerts |
| Effective Period | text_input | No | — | Time window during which the alert rule is active |
| Tag | text_input | No | — | Key-value pair for organizing alert rules |

### 创建仪表板 (Create Dashboards)

**Navigation**: Console > CloudMonitor > Dashboards > Create Dashboard

**Prerequisites**:
- EventBridge is activated and the required permissions are granted to a RAM user
- An event stream is created
- Hybrid Cloud Monitoring is activated
- A namespace is created

**Steps**:

1. Select region using the **Region selector** (dropdown) — top navigation bar
2. Click the **Event stream name** (link) — main content area
3. Click **Metric Monitoring** (menu) — left-side navigation pane
4. Click **View Dashboard** (button) — upper-right corner of Metric Monitoring page
5. Navigate to **Dashboards** (tab) — left-side navigation pane
6. Click **Namespace** (menu) — left-side navigation pane
7. Click the **Namespace name** (link) — Namespace page
8. Click **Add metric** (button) — Namespace Details page
9. On the Alibaba Cloud Service Metrics tab, click **Add Account** (button)
   - Element: **Add Account** (button) — Alibaba Cloud Service Metrics tab
10. In the Add Account dialog box, select **Current Account** (dropdown)
    - Element: **Current Account** (dropdown) — Add Account dialog box
11. Click **OK** (button) — Add Account dialog box
12. In the Add Product dialog box, select **EventBridge** (dropdown)
    - Element: **EventBridge** (dropdown) — Add Product dialog box
13. Click **OK** (button) — Add Product dialog box
14. Click **Add metric** (button) — Add metric dialog box
15. Select **EventStreaming** (dropdown) as the metric source
    - Element: **EventStreaming** (dropdown) — Add metric dialog box
16. Click **OK** (button) — Add metric dialog box
17. Return to **Dashboards** (menu) — left-side navigation pane
18. Click **View Dashboard** (button) — Dashboards page
19. Click **Folder** (menu) — left-side navigation pane
20. Enter a **Dashboard folder name** (text_input)
    - Element: **Dashboard folder name** (text_input) — Dashboards page
21. Click **Create** (button) — Dashboards page
22. Click **Add an empty panel** (link) — left-side navigation pane
23. On the Query tab, select **Namespace and metrics** (dropdown)
    - Element: **Namespace and metrics** (dropdown) — Query tab
24. On the Panel tab, configure **Panel title and description** (text_input)
    - Element: **Panel title and description** (text_input) — Panel tab
25. Click **Apply** (button) — upper-right corner of page
26. Click **Save** (button) — New dashboard page
    - Notes: The dashboard is saved and becomes available in the specified folder

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Email ID | text_input | Yes | — | The email address to receive dashboard subscription notifications |
| Execution time | text_input | Yes | — | The time at which the dashboard subscription should be executed |
| Dashboard folder name | text_input | Yes | — | The name of the folder where the dashboard will be stored |
| Custom name for the dashboard | text_input | Yes | — | The custom name for the dashboard |

### 导出监控数据 (Export Monitoring Data)

**Navigation**: Console > CloudMonitor > Metric Monitoring > Export monitoring data in real time

**Prerequisites**:
- Activated EventBridge and granted the required permissions to a RAM user
- Created a custom event stream
- Activated Hybrid Cloud Monitoring

**Steps**:

1. Select the region where the event stream resides using the **Region selector** (dropdown) — top navigation bar
2. Click the **Event stream name** (link) — main content area
3. Click **Metric Monitoring** (menu) — left-side navigation pane
4. Click the **Settings icon** (button) — upper-right corner of the Metric Monitoring page
   - Notes: This opens a menu with export options
5. Click **Export monitoring data in real time** (button) — CloudMonitor console
   - Element: **Export monitoring data in real time** (button)
   - Notes: For detailed instructions, see the on-page documentation. The page may take a few seconds to load after navigation.

### 集成华为云Cloud Eye (Integrate HUAWEI CLOUD Cloud Eye with EventBridge)

**Navigation**: EventBridge > Event Buses > Event Tracking

**Prerequisites**:
- An activated EventBridge service with RAM user permissions
- A custom event bus
- A HUAWEI CLOUD account

**Steps**:

1. Log on to the **EventBridge console** (link) — top navigation bar
2. Click **Create Custom Event Source** (button) — top-right corner
   - Notes: Select HTTP/HTTPS Events type when prompted
3. Copy the **Internet request URL** (text_input) from the event source details section
   - Element: **Internet request URL** (text_input) — event source details section
   - Notes: This URL is used for SMN subscription in HUAWEI CLOUD
4. Log on to the **HUAWEI CLOUD SMN console** (link) — top navigation bar
5. Click **Create Topic** (button) — upper-right corner
6. Click **Add Subscription** (button) — upper-right corner
   - Notes: Configure protocol as HTTP and endpoint as the copied Internet request URL
7. Log on to the **HUAWEI CLOUD Cloud Eye console** (link) — top navigation bar
8. Click **Create Alarm Rule** (button) — upper-right corner
   - Notes: Set notification object to the SMN topic created earlier
9. Click **Publish Message** (button) — operation column
   - Notes: Simulates an alarm notification to test integration
10. In the EventBridge console, click **Event Tracking** (menu) — left-side navigation pane
    - Notes: Confirm that the test event appears in the tracking list, indicating successful delivery

## 常见问题

Q: Where do I find the option to configure alert rules for my event stream?
A: Navigate to Console > Event Streams > select your event stream > Metric Monitoring > click the settings icon > Configure Alert Rules.

Q: What permissions are required to create dashboards for EventBridge metrics?
A: You need EventBridge activation, RAM user permissions for CloudMonitor and EventBridge, a created event stream, activated Hybrid Cloud Monitoring, and a pre-created namespace.

Q: Can I modify an alert rule after it has been created?
A: Yes, you can edit existing alert rules through the Alert Rules page in the Metric Monitoring section by clicking the edit icon next to the rule.

Q: Why don’t I see EventBridge metrics when adding metrics to a dashboard?
A: Ensure that Hybrid Cloud Monitoring is activated, a namespace exists, and you have added the EventBridge product under Alibaba Cloud Service Metrics before selecting metrics.

Q: How do I verify that HUAWEI CLOUD Cloud Eye alerts are successfully integrated with EventBridge?
A: After setting up the SMN subscription and alarm rule, publish a test message in HUAWEI CLOUD SMN and check the Event Tracking page in EventBridge console for the received event.