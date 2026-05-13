---
name: alinux-system
description: |
  This guide covers console operations for Alibaba Cloud Linux system management, including OS console navigation, OOM diagnosis, system load diagnosis, startup script configuration, Kdump setup on Arm64, enabling EnhanceOOMCollector, configuring FastOOM, and defining complex tasks via files. It provides step-by-step instructions for using the web-based management interface to perform diagnostics, component management, and system configuration.
  Trigger: 控制台,console,操作,管理台,界面,页面,OS,操作系统,System Management,系统管理,OOM,EnhanceOOMCollector,FastOOM,kdump,SysOM,任务,僵尸Memcg,启动脚本,复杂任务,文件定义,系统负载,dashboard
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [诊断和解决系统性能问题](../../intent/alinux-troubleshoot-performance/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# Alibaba Cloud Linux 系统管理 (System Management) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前置条件 | 说明 |
|------|-----------|---------|------|
| 管理OS控制台 (Manage OS Console) | Console > OS Console 或 Console > ECS > Operating System Console | RAM用户已授权AliyunECSReadOnlyAccess、AliyunSubManageFullAccess和AliyunSysomFullAccess策略 | 访问操作系统控制台以进行系统诊断、组件管理和订阅管理 |
| OOM诊断 (OOM Diagnosis) | Console > ECS > System Diagnosis > Memory Diagnosis | ECS实例运行Alibaba Cloud Linux，且已接入控制台 | 分析内存溢出(OOM)错误的根本原因 |
| 系统负载诊断 (System Load Diagnosis) | Console > ECS > System Diagnosis > System Load Diagnosis | ECS实例存在高系统负载问题 | 诊断导致系统负载过高的调度或资源问题 |
| 配置系统启动 (Configure System Startup) | 无（需通过SSH命令行操作） | 无 | 为Alibaba Cloud Linux 4配置systemd兼容的启动脚本（因默认无/etc/rc.local） |
| 配置Kdump (Configure Kdump) | 无（需通过SSH命令行操作） | 实例使用Alibaba Cloud Linux 3 64-bit for Arm，内核版本≥5.10.134-17.2 | 在Arm64架构上启用Kdump内存访问优化并配置crashkernel参数 |
| 启用OOM收集器 (Enable OOM Collector) | Operating System Console - Component Management | RAM用户已授权AliyunECSReadOnlyAccess和AliyunSysomFullAccess | 通过SysOM组件启用EnhanceOOMCollector以预测并收集OOM事件前的内存信息 |
| 配置FastOOM (Configure FastOOM) | Console > System Management > Component Management | 已访问Alibaba Cloud Linux控制台 | 配置SysOM FastOOM功能以在OOM发生前检测内存抖动并终止进程 |
| 定义复杂任务 (Define Complex Tasks) | 无（通过OS Copilot文件上传） | 无 | 使用预定义文件通过OS Copilot执行复杂任务 |

## 操作步骤

### 管理OS控制台 (Manage OS Console)

**Navigation**: Console > OS Console 或 Console > ECS > Operating System Console

**Prerequisites**:
- RAM user has been granted the system policies AliyunECSReadOnlyAccess, AliyunSubManageFullAccess, and AliyunSysomFullAccess
- Console permissions have been granted

**Steps**:

1. Log on to the OS console
   - Element: **OS console** (link) — top navigation panel

2. Navigate to the operating system console from ECS
   - Element: **Operating System Console** (link) — left navigation panel in ECS console
   - Notes: Only managed instances can access the operating system console features.

3. Install SysOM for the target ECS instance or ACK cluster
   - Element: **Install SysOM** (link) — main content area

4. View system overview or access diagnostic modules
   - Element: **System Overview** (tab) — main content area
   - Element: **System Diagnostics** (menu) — main content area
   - Element: **AI Observation** (menu) — main content area
   - Element: **Component Management** (menu) — main content area

5. Access OS Copilot
   - Element: **OS Copilot icon** (icon) — upper-right corner of the OS console

### OOM诊断 (OOM Diagnosis)

**Navigation**: Console > ECS > System Diagnosis > Memory Diagnosis

**Prerequisites**:
- ECS instance with Alibaba Cloud Linux
- Access to the ECS console

**Steps**:

1. Click System Diagnosis in the left navigation pane
   - Element: **System Diagnosis** (menu) — left navigation pane

2. Select Memory Diagnosis from the Diagnosis Type drop-down list
   - Element: **Memory Diagnosis** (dropdown) — Diagnosis Type drop-down list

3. Select OOM Diagnosis from the Diagnostic Item drop-down list
   - Element: **OOM Diagnosis** (dropdown) — Diagnostic Item drop-down list

4. Configure parameters and execute diagnosis
   - Element: **Execute Diagnosis** (button) — main content area
   - Notes: Instance ID is required.

5. View the diagnostic report after execution completes
   - Element: **View Report** (button) — Diagnostic Records section

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Instance ID | text_input | Yes | — | The ID of the target ECS instance. |
| OOM time | dropdown | No | Select time, Do not specify time | Select time: Analyzes the OOM error that occurred closest to the specified time. Do not specify time: Analyzes the last OOM error that occurred on the system. |

### 系统负载诊断 (System Load Diagnosis)

**Navigation**: Console > ECS > System Diagnosis > System Load Diagnosis

**Prerequisites**:
- Access to the ECS console
- An ECS instance with high system load

**Steps**:

1. Click System Diagnosis in the left navigation pane
   - Element: **System Diagnosis** (menu) — left navigation pane

2. Select Scheduling Diagnosis from the Diagnosis Type drop-down list
   - Element: **Diagnosis Type** (dropdown) — main content area

3. Select System Load Diagnosis from the Diagnostic Item drop-down list
   - Element: **Diagnostic Item** (dropdown) — main content area

4. Select an Instance ID and click Run Diagnosis
   - Element: **Instance ID** (dropdown) — main content area

5. View the diagnostic report
   - Element: **View Report** (button) — main content area

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Diagnosis Type | dropdown | Yes | Scheduling Diagnosis | Select the type of diagnosis to perform. |
| Diagnostic Item | dropdown | Yes | System Load Diagnosis | Select the specific item to diagnose. |
| Instance ID | dropdown | Yes | — | Select the ECS instance to diagnose. |

### 启用OOM收集器 (Enable OOM Collector)

**Navigation**: Operating System Console - Component Management

**Prerequisites**:
- RAM user must have AliyunECSReadOnlyAccess and AliyunSysomFullAccess system policies
- Console service must be authorized on first login

**Steps**:

1. Go to the Component Management page
   - Element: **Operating System Console - Component Management** (link) — main content area

2. Install a component on the target ECS instance
   - Element: **install a component** (link) — Component Management page

3. After installation, click Details
   - Element: **Details** (button) — Component Management page

4. Create Configuration and enable Java memory collection
   - Element: **Create Configuration** (button) — Component Management page
   - Notes: Configure to enable Java memory collection feature

5. Navigate to System Administration
   - Element: **System Administration** (menu) — left navigation panel

6. Select target nodes and click Change Component
   - Element: **Change Component** (button) — Managed tab

7. Submit the SysOM component configuration
   - Element: **Submit** (button) — Component Management page

### 配置FastOOM (Configure FastOOM)

**Navigation**: Console > System Management > Component Management

**Prerequisites**:
- Access to the Alibaba Cloud Linux console
- Understanding of system memory management concepts

**Steps**:

1. Navigate to the Component Management page
   - Element: **Component Management** (link) — left navigation panel

2. Click Details for the SysOM component
   - Element: **Details** (button) — top-right corner

3. Click Create Configuration
   - Element: **Create Configuration** (button) — main content area

4. Enter configuration details and click OK
   - Element: **OK** (button) — bottom of the form

5. Select target nodes and click Change Component
   - Element: **Change Component** (button) — main content area

6. Select the SysOM component configuration and click Submit
   - Element: **Submit** (button) — bottom of the form

7. To modify later, click Modify in the Actions column
   - Element: **Modify** (link) — Actions column

8. Enable or disable the FastOOM feature
   - Element: **Enable Custom FastOOM Feature** (checkbox) — configuration form

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Configuration Name | text_input | Yes | — | Enter a name for the FastOOM configuration |
| Enable Custom FastOOM Feature | checkbox | No | — | Select this option to enable node-level FastOOM |
| Memory pressure level | dropdown | Yes | Medium, High | Select the memory pressure level that triggers process termination |
| Terminate the entire process group on OOM | checkbox | No | — | Select this option to terminate all processes in the process group |
| Process names to prefer terminating on OOM | text_input | No | — | Enter regular expressions for processes to prioritize for termination |
| Process names to avoid terminating on OOM | text_input | No | — | Enter regular expressions for processes to avoid terminating |
| Pod name | text_input | Yes | — | Enter the name of the pod to apply the pod-level FastOOM policy |
| Namespace | text_input | No | — | Enter the namespace containing the pods to be matched |

## 常见问题

Q: Where do I find the OOM diagnosis feature in the console?
A: Navigate to Console > ECS > System Diagnosis, then select "Memory Diagnosis" as the Diagnosis Type and "OOM Diagnosis" as the Diagnostic Item.

Q: Can I configure startup scripts for Alibaba Cloud Linux 4 through the console?
A: No, startup scripts for Alibaba Cloud Linux 4 must be configured via SSH command line using systemd service units, as the traditional /etc/rc.local file is not enabled by default.

Q: What permissions are required to use the OS console and SysOM features?
A: Your RAM user must be granted the AliyunECSReadOnlyAccess, AliyunSubManageFullAccess, and AliyunSysomFullAccess system policies, and you must authorize the console service on first login.

Q: Is Kdump configuration available in the web console?
A: No, Kdump configuration on Arm64 architecture requires command-line operations to set kernel parameters like crashkernel and manage the defer_reserve_crashmem feature.

Q: How do I enable the EnhanceOOMCollector to monitor Java memory usage?
A: Go to Component Management in the OS console, install the SysOM component, create a configuration with Java memory collection enabled, and apply it to your target nodes via the Change Component action.