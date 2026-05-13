---
name: ess-monitoring
description: |
  This guide covers step-by-step console operations for managing monitoring tasks and viewing instance metrics in the Auto Scaling service. It includes instructions for enabling, disabling, and deleting monitoring tasks, as well as accessing real-time performance charts for CPU, memory, disk I/O, network bandwidth, and QPS. Designed for users navigating the web-based management console to configure or troubleshoot monitoring settings visually.
  Trigger: 控制台,console,操作,UI,web interface,界面,management台,步骤,step-by-step,how-to,manual,dashboard,metrics,指标,monitoring,监控,CPU,内存,磁盘,IOPS,网络,吞吐量,延迟,性能,健康,状态,实时,历史,可视化,图表,基础监控,操作系统监控,应用监控,可用性
---

# Auto Scaling 监控 (Monitoring) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前置条件 | 说明 |
|------|-----------|---------|------|
| 管理监控任务 (Manage Monitoring Tasks) | Console > Auto Scaling > Monitoring Tasks | 无 | Enable, disable, or delete existing monitoring tasks |
| 查看实例指标 (View Instance Metrics) | Console > Auto Scaling > Scaling Groups > Select Group > Monitoring | Auto Scaling group must be of ECS type; Monitoring feature must be enabled | View real-time charts for CPU, memory, disk I/O, network, and QPS metrics |

## 操作步骤

### 管理监控任务 (Manage Monitoring Tasks)

**Navigation**: Console > Auto Scaling > Monitoring Tasks

**Prerequisites**:
- For **Enable**: The monitoring task must be in the Disable state
- For **Disable**: The monitoring task must be in Normal, Alert, or Insufficient Data state
- For **Delete**: No specific prerequisites

**Steps**:

1. Navigate to the **Monitoring Tasks** page and locate the target monitoring task in the main content area.
   - Element: **Find the target monitoring task** (text_input) — main content area

2. In the **Actions** column of the target task row, click the appropriate action button based on your goal:
   - To **disable**: Click **Disable**
     - Element: **Disable** (button) — Actions column
   - To **enable**: Click **Enable**
     - Element: **Enable** (button) — Actions column
   - To **delete**: Click **Delete**
     - Element: **Delete** (button) — Actions column

3. A confirmation dialog appears. Click **OK** to confirm the operation.
   - Element: **OK** (button) — confirmation dialog
   - Notes: After clicking OK, the system processes the request. Wait for the success message or status update before proceeding.

**Form Fields**: None

### 查看实例指标 (View Instance Metrics)

**Navigation**: Console > Auto Scaling > Scaling Groups > Select Group > Monitoring

**Prerequisites**:
- The scaling group must be of ECS instance type
- Monitoring must already be enabled for the scaling group (typically via an event-triggered task)

**Steps**:

1. Open the details page of your target scaling group, then click the **Monitoring** tab in the upper part of the page.
   - Element: **Monitoring** (tab) — upper part of the page

2. View the dynamic metric charts displayed in the main content area. Supported metrics include:
   - CPU Utilization (%)
   - Memory Usage (%)
   - Loads
   - System Disk Read/Write BPS (byte/s)
   - System Disk IOPS (count/s)
   - Public Bandwidth (bit/s)
   - Internal Bandwidth (bit/s)
   - QPS per Backend Server
   - Element: **View the changing metric statistics** (text_input) — main content area
   - Notes: If no data appears, the system may prompt you to create an event-triggered task. Follow the on-screen guidance to enable monitoring first.

**Form Fields**: None

## 常见问题

Q: Where can I find the list of all monitoring tasks?
A: Go to Console > Auto Scaling > Monitoring Tasks. The list appears in the main content area with each task’s status and an Actions column for management.

Q: What happens if I delete a monitoring task?
A: The monitoring task is permanently removed. Any associated alert rules or scaling actions tied to that task will no longer trigger. Ensure the task is no longer needed before deletion.

Q: Why don’t I see any metrics on the Monitoring tab?
A: Metrics only appear if monitoring is enabled for the scaling group, usually by creating an event-triggered task. If the chart is empty, check whether a monitoring task exists and is in the Normal or Alert state.

Q: Can I modify a monitoring task after creation?
A: The console does not support direct editing of existing monitoring tasks. You must delete the current task and create a new one with updated parameters.

Q: Do I need special permissions to manage monitoring tasks?
A: Yes, your RAM user must have permissions for Auto Scaling monitoring operations, such as `ess:Describe*`, `ess:Enable*`, `ess:Disable*`, and `ess:Delete*` actions on monitoring resources.