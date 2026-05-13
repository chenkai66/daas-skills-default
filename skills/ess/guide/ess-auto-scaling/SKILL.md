---
name: ess-auto-scaling
description: |
  This guide covers step-by-step console operations for managing Auto Scaling core features, including scheduled tasks, event-triggered tasks, triggered rules, and custom metric reporting to CloudMonitor. It provides navigation paths, UI element identification, and form field details for browser automation or manual execution.
  Trigger: 控制台,console,操作,dashboard,UI,web interface,界面,管理台,how-to,manual,step-by-step,steps,页面,可视化,图表,监控,CloudMonitor,指标,metric,报警,阈值,事件,触发,上报,自定义,业务指标,资源使用率,性能,数据,日志,跟踪,采集
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [配置自动扩缩容触发规则](../../intent/ess-configure-triggers/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# Auto Scaling 自动伸缩核心功能 (Auto Scaling Core Features) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前置条件 | 说明 |
|------|-----------|---------|------|
| 管理定时任务 (Manage Scheduled Tasks) | Console > Auto Scaling > Scheduled Tasks | 无 | Enable, disable, modify, or delete scheduled scaling tasks |
| 管理事件触发任务 (Manage Event-Triggered Tasks) | Console > Auto Scaling > Event-triggered Tasks | Event-triggered task must exist | Modify or view event-triggered scaling tasks and their configurations |
| 编辑触发规则 (Edit Triggered Rules) | Console > ECS > Auto Scaling > Monitoring Tasks | Monitoring task and scaling group must exist in the same region | Add or delete triggered rules associated with a monitoring task |
| 上报自定义指标到云监控 (Custom Monitoring Event-Triggered Tasks) | Console > CloudMonitor > Application Groups / Custom Monitoring | Java SDK installed; AccessKey available; Application group ID known | View application groups and reported custom metrics in CloudMonitor console |

## 操作步骤

### 管理定时任务 (Manage Scheduled Tasks)

**Navigation**: Console > Auto Scaling > Scheduled Tasks

**Prerequisites**:
- None for general access
- For **Enable**: The scheduled task must be in the Stopped state
- For **Disable**: The scheduled task must be in the Running state

**Steps**:

1. Navigate to the **Scheduled Tasks** page  
   - Element: **Scheduled Tasks** (link) — left navigation panel

2. Locate the target scheduled task in the list  
   - Element: **Find the target scheduled task** (text_input) — main content area

3. Perform the desired action via the **Actions** column:
   - To **Delete**: Click **Delete** (button) — Actions column → Confirm with **OK** (button) in confirmation dialog
   - To **Disable**: Click **Disable** (button) — Actions column → Confirm with **OK** (button)
   - To **Enable**: Click **Enable** (button) — Actions column → Confirm with **OK** (button)
   - To **Modify**: Click **Edit** (button) — Actions column → Update parameters → Click **OK** (button)

4. After clicking **OK**, wait for the success notification. The page may refresh automatically.

**Notes**:
- When modifying a scheduled task, recurrence settings cannot be disabled.
- All actions require confirmation via the **OK** button in a dialog.

### 管理事件触发任务 (Manage Event-Triggered Tasks)

**Navigation**: Console > Auto Scaling > Event-triggered Tasks

**Prerequisites**:
- An event-triggered task must already exist
- User must have permissions to modify event-triggered tasks
- For viewing details: Monitored resource must have valid CloudMonitor metric data

**Steps**:

1. Go to the **Event-triggered Tasks** page  
   - Element: **Event-triggered Tasks** (link) — left navigation panel

2. (Optional) If you are a partner user, access the partner console  
   - Element: **Partner Console** (link) — top-right corner

3. Select the target task by clicking its name  
   - Element: **Task Name or ID** (link) — main content area

4. To **modify** the task:  
   - Click **Actions** (column) — main content area  
   - Click **Edit Event-triggered Task** (button) — Actions column  
   - Update parameter settings in the form (note: **Resource Monitored** and **Monitoring Type** cannot be changed)  
   - Click **OK** (button) — bottom-right corner of modal

5. To **view details**:  
   - After opening the task, navigate between tabs:  
     - **Basic Information** (tab) — top of details page  
     - **Trigger Rule** (tab) — top of details page  
     - **Monitoring Details** (tab) — top of details page  
   - Review full configuration and metric status  
   - Note: If **Status** shows "Insufficient Data", CloudMonitor may not be collecting the metric

6. To **disable** a monitoring task (if applicable):  
   - On the monitoring tasks list, click **Disable** (button) — Actions column  
   - Click **OK** (button) — confirmation dialog  
   - Prerequisite: Task must be in Normal, Alert, or Insufficient Data state

**Notes**:
- Modification is limited; key fields like monitored resource and monitoring type are immutable after creation.
- Viewing details helps diagnose why scaling isn’t triggering (e.g., due to missing metric data).

### 编辑触发规则 (Edit Triggered Rules)

**Navigation**: Console > ECS > Auto Scaling > Monitoring Tasks

**Prerequisites**:
- A monitoring task must already be created
- The scaling group to be monitored must exist in the same region

**Steps**:

1. On the **Monitoring Tasks** page, locate the target task  
   - Element: **More** (menu) — Actions column

2. Open the action menu and select edit option  
   - Element: **Edit Triggered Rule** (menu) — More dropdown

3. In the rule configuration panel, add or delete triggered rules  
   - Element: **Add or delete triggered rules** (text_input) — rule configuration panel  
   - You can associate multiple scaling groups (in the same region) with the monitoring task

4. Save changes  
   - Element: **OK** (button) — bottom of dialog

**Notes**:
- This operation modifies which scaling actions are triggered when metric thresholds are breached.
- Deleting all rules effectively disables scaling responses for that monitoring task.

### 上报自定义指标到云监控 (Custom Monitoring Event-Triggered Tasks)

**Navigation**: Console > CloudMonitor > Application Groups, Console > CloudMonitor > Custom Monitoring

**Prerequisites**:
- Java SDK installed in your project
- Alibaba Cloud AccessKey ID and Secret available
- Application group ID in CloudMonitor known

**Steps**:

1. Open the **CloudMonitor console**  
   - Element: **CloudMonitor console** (link) — accessible from documentation or direct URL

2. View application group information  
   - Element: **Application Groups** (tab) — top navigation panel

3. View reported custom metrics  
   - Element: **Custom Monitoring** (tab) — top navigation panel  
   - This displays time series charts for your custom metrics (e.g., `myCustomMetric`)

**Notes**:
- This section is for **viewing** custom metrics only; actual metric reporting is done via Java SDK (code example provided in source doc).
- Ensure your custom metric name (e.g., `myCustomMetric`), group ID (e.g., `54504L`), and dimensions (`key1=value1`) match what was reported.
- Use this data to configure event-triggered tasks in Auto Scaling that respond to your business-specific metrics.

## 常见问题

Q: Where can I find the Actions column to manage scheduled or event-triggered tasks?
A: The Actions column appears in the main table on both the Scheduled Tasks and Event-triggered Tasks pages. It contains buttons like Edit, Delete, Enable, or Disable depending on the task state.

Q: Can I change the monitored resource or metric type after creating an event-triggered task?
A: No. The "Resource Monitored" and "Monitoring Type" fields cannot be modified after task creation. You must create a new task if these need to change.

Q: What does "Insufficient Data" mean in the monitoring task status?
A: It indicates that CloudMonitor is not receiving metric data for the monitored resource. Verify that the resource exists, metrics are being collected, and the correct region is selected.

Q: Do I need special permissions to modify Auto Scaling tasks in the console?
A: Yes. Your RAM user must have permissions such as `ess:ModifyScheduledTask`, `ess:ModifyAlarm`, or equivalent actions to perform edits or deletions.

Q: How do I verify that my custom metrics are being reported correctly to CloudMonitor?
A: Go to the CloudMonitor console, navigate to Custom Monitoring, and check if your metric (e.g., `myCustomMetric`) appears with recent data points. Ensure the application group ID and dimensions match your reporting code.