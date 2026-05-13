---
name: ecs-monitoring
description: |
  This guide covers step-by-step console operations for viewing ECS instance monitoring data, listing monitored organizations, and configuring monitoring thresholds for resource utilization. It includes navigation paths, UI interactions, and form configurations specific to the Alibaba Cloud ECS monitoring management interface.
  Trigger: console, dashboard, 告警, 实例监控, 控制台, 操作, 查看监控, 界面, 监控, 监控信息, 监控指标, 监控数据, 监控阈值, 管理台, 组织, 组织监控, 组织管理, 资源优化, 资源监控, 资源管理, 资源配置, 配置监控, 阈值, 阈值配置, 页面
---

# ECS 监控管理 (Monitoring Management) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 查看实例监控 (View Instance Monitoring) | Console > CloudMonitor > ECS Instances > Monitoring Charts | Access to the CloudMonitor console, ECS instance created and running | View real-time monitoring charts for CPU, memory, and network metrics of an ECS instance |
| 查看监控的组织 (View Monitored Organizations) | Monitoring & Maintenance > Organization | 无 | View organizations categorized by high or low quota usage during the monitoring period |
| 配置监控阈值 (Configure Monitoring Thresholds) | Console > Monitoring & Maintenance > Organization | Admin account access to the organization | Set thresholds for CPU, memory, and storage quota usage over a specified monitoring period |

## 操作步骤

### 查看实例监控 (View Instance Monitoring)

**Navigation**: Console > CloudMonitor > ECS Instances > Monitoring Charts

**Prerequisites**:
- Access to the CloudMonitor console
- ECS instance created and running

**Steps**:

1. Navigate to the **CloudMonitor** console at https://cloudmonitor.console.aliyun.com.
   - Element: **CloudMonitor** (link) — main console landing page

2. In the left navigation pane, click **ECS Instances**.
   - Element: **ECS Instances** (menu) — left-side navigation pane

3. Locate your target ECS instance in the instance list.
   - Element: **Instance ID** (table_row) — main content area

4. Click the monitoring icon in the **Monitoring** column for the instance.
   - Element: **Monitoring** (button) — Monitoring column
   - Notes: The icon is displayed only for running instances.

5. View the monitoring information on the **Monitoring Charts** page.
   - Element: **Monitoring Charts** (link) — main content area
   - Notes: This page displays real-time charts for CPU utilization, memory usage, disk I/O, and network traffic.

**Form Fields**: None

### 查看监控的组织 (View Monitored Organizations)

**Navigation**: Monitoring & Maintenance > Organization

**Prerequisites**:  
- 无

**Steps**:

1. Log in to the Apsara Uni-manager console at https://apsara.uni-manager.console.aliyun.com.
   - Element: **Apsara Uni-manager** (link) — browser URL

2. In the left-side navigation pane, click **Monitoring & Maintenance**.
   - Element: **Monitoring & Maintenance** (menu) — left-side navigation pane

3. On the top navigation bar, click the **Organization** tab.
   - Element: **Organization** (tab) — top navigation

4. Select either the **High Quota Usage** or **Low Quota Usage** tab based on your monitoring focus.
   - Element: **High Quota Usage** (tab) — top navigation
   - Notes: The **High Quota Usage** tab shows organizations exceeding resource thresholds; **Low Quota Usage** shows underutilized organizations.

5. Review the list of organizations, including quota usage percentages and optimization suggestions.
   - Element: **Organization Name** (table_row) — main content area

**Form Fields**: None

### 配置监控阈值 (Configure Monitoring Thresholds)

**Navigation**: Console > Monitoring & Maintenance > Organization

**Prerequisites**:
- Admin account access to the organization

**Steps**:

1. Log in to the ECS console at https://ecs.console.aliyun.com.
   - Element: **ECS Console** (link) — browser URL

2. In the left-side navigation pane, click **Monitoring & Maintenance**.
   - Element: **Monitoring & Maintenance** (menu) — left-side navigation pane

3. On the top navigation bar, click the **Organization** tab.
   - Element: **Organization** (tab) — top navigation

4. Select either the **High Quota Usage** or **Low Quota Usage** tab.
   - Element: **High Quota Usage** (tab) — top navigation
   - Notes: Threshold configuration applies to the selected quota usage type.

5. In the dialog box that appears, click **Set Thresholds**.
   - Element: **Set Thresholds** (button) — dialog box

6. In the threshold configuration dialog, select a **Monitoring Period** from the dropdown.
   - Element: **Monitoring Period** (dropdown) — dialog box
   - Notes: Valid values: 7 Days, 15 Days, and 30 Days.

7. Enter threshold values for CPU, memory, and storage quota usage.
   - Element: **Average CPU Quota Usage** (text_input) — dialog box
   - Notes: For high quota usage, thresholds must be between 60% and 95%. For low quota usage, between 5% and 40%.

8. Click **OK** to save the configuration.
   - Element: **OK** (button) — dialog box
   - Notes: After clicking OK, wait for the success message. The new thresholds take effect immediately for the selected monitoring period.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Monitoring Period | dropdown | Yes | 7 Days, 15 Days, 30 Days | Specify the monitoring period. |
| Average CPU Quota Usage | text_input | Yes | — | Specify a threshold for the average CPU quota usage. |
| Average Memory Quota Usage | text_input | Yes | — | Specify a threshold for the average memory quota usage. |
| Average Storage Quota Usage | text_input | Yes | — | Specify a threshold for the average storage quota usage. |

## 常见问题

Q: Where can I view real-time performance metrics for my ECS instance?
A: Go to the CloudMonitor console, navigate to ECS Instances, and click the **Monitoring** button in the Monitoring column for your instance to access the **Monitoring Charts** page.

Q: What quota usage thresholds are allowed when configuring monitoring for organizations?
A: For high quota usage, thresholds must be between 60% and 95%. For low quota usage, thresholds must be between 5% and 40%. Values outside these ranges are not accepted.

Q: Do I need special permissions to configure monitoring thresholds for an organization?
A: Yes, you must have admin account access to the organization to modify monitoring thresholds in the **Monitoring & Maintenance > Organization** section.

Q: Can I change the monitoring period after setting thresholds?
A: Yes, you can return to the **Set Thresholds** dialog at any time to update the monitoring period and metric thresholds. Changes apply immediately.

Q: Why don’t I see the Monitoring button next to my ECS instance?
A: The **Monitoring** button only appears for running ECS instances. Ensure your instance is in the **Running** state and that you have access to the CloudMonitor service.