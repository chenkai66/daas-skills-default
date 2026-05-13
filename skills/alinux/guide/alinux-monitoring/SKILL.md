---
name: alinux-monitoring
description: |
  This guide covers console operations for Alibaba Cloud Linux system monitoring and diagnosis features including I/O diagnostics, GPU profiling, Java memory analysis, hot spot tracking, system health monitoring, and alert configuration. It provides step-by-step instructions for navigating the web console to perform diagnostic tasks, configure monitoring tools like SysAK and SysOM, enable PSI for cgroup v1, and set up anomaly detection with notification policies.
  Trigger: GPU, I/O, Java, MCP, PSI, SysAK, SysOM, alerting, console, dashboard, profiling, 健康, 告警, 异常, 异常事件, 快速诊断, 性能, 持续分析, 控制台, 操作, 检查, 活动, 热点, 状态, 界面, 监控, 策略, 管理台, 系统健康, 诊断, 负载, 通知, 页面
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [诊断和解决系统性能问题](../../intent/alinux-troubleshoot-performance/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# Alibaba Cloud Linux 系统监控与诊断 (System Monitoring and Diagnosis) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| I/O快速诊断 (I/O Quick Diagnostics) | Console > ECS > System Diagnostics > Storage Diagnostics > I/O Quick Diagnostics | 无 | Diagnose high I/O latency, bursts, and I/O wait issues |
| 热点对比分析 (Hot Spot Comparison Analysis) | System Observation > Hot Spot Comparison Analysis | Access to system observation; Java hot spot tracing configured | Compare performance hot spots across time or processes |
| 监控系统健康 (Monitor System Health) | Console > System Management > System Health | SysOM component installed | View overall health scores for clusters and nodes |
| 进程热点跟踪 (Process Hot Spot Tracking) | System Observation > Process Hot Spot Tracking | Instance selected; PID set to Java; storage path configured | Track and analyze process-level performance bottlenecks |
| GPU诊断 (GPU Diagnosis) | Console > GPU Performance and Diagnosis > GPU Diagnosis | Region support; GPU-accelerated instance; supported OS | Diagnose AI job and GPU-related system exceptions |
| Java内存诊断 (Java Memory Diagnosis) | Console > Operating System > System Diagnosis | RAM user has AliyunECSReadOnlyAccess and AliyunSysomFullAccess; instance managed by OS console | Analyze high Java memory usage and potential leaks |
| 运行快速诊断 (Run Quick Diagnosis) | Console > Diagnose > System Diagnostics | SysOM ≥ v3.7.0; instance in Chinese mainland or China (Hong Kong) | Perform end-to-end diagnostics for multi-kernel subsystem issues |
| 分析性能热点 (Analyze Performance Hotspots) | Component Management > Create Configuration > Activate Configuration > GPU Performance and Diagnostics | SysOM ≥ v3.9.0 installed | Enable and run GPU continuous profiling for CPU/GPU heat maps |
| 查看系统健康状态 (View System Health Status) | Console > 系统管理 > 集群健康 | 安装SysOM组件 | Check cluster and node health status in Chinese interface |
| 配置告警策略 (Configure Alert Policy) | 异常事件告警 > 策略管理 > 新建策略 | 云监控服务已开通; ECS实例运行中 | Set up alert policies for abnormal events like node downtime |
| 配置异常告警 (Configure Anomaly Alerting) | Anomalous Activity Alerting > Policy Management | Cloud Monitor enabled; Cloud Assistant Agent installed | Configure anomaly detection and notifications via DingTalk/email |

## 操作步骤

### I/O快速诊断 (I/O Quick Diagnostics)

**Navigation**: Console > ECS > System Diagnostics > Storage Diagnostics > I/O Quick Diagnostics

**Prerequisites**:
- None

**Steps**:

1. In the left navigation pane, click **System Diagnostics** (link)
   - Element: **System Diagnostics** (link) — left navigation pane

2. In the Diagnostic Type list, select **Storage Diagnostics** (dropdown)
   - Element: **Storage Diagnostics** (dropdown) — Diagnostic Type list

3. In the Diagnostic Item list, select **I/O Quick Diagnostics** (dropdown)
   - Element: **I/O Quick Diagnostics** (dropdown) — Diagnostic Item list

4. Click **Run Diagnostics** (button)
   - Element: **Run Diagnostics** (button) — main content area

5. After diagnostics complete, click **View Report** (link) in the Diagnostic Records section
   - Element: **View Report** (link) — Diagnostic Records section
   - Notes: Wait for the success message before viewing the report

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Instance ID | text_input | Yes | — | The ID of the target ECS instance. |
| Diagnostic Duration | text_input | No | — | The duration of the diagnostics. A duration of at least 30 seconds is recommended. |

### 热点对比分析 (Hot Spot Comparison Analysis)

**Navigation**: System Observation > Hot Spot Comparison Analysis

**Prerequisites**:
- Access to the system observation feature
- Instances with Java hot spot tracing configured (for memory or lock hot spots)

**Steps**:

1. In the left navigation pane, click **System Observation** (menu)
   - Element: **System Observation** (menu) — left navigation pane

2. Select **Hot Spot Comparison Analysis** (menu)
   - Element: **Hot Spot Comparison Analysis** (menu) — left navigation pane

3. To compare specific processes, enter a PID in the **PID (Optional)** field, then click **Perform Comparative Analysis** (button)
   - Element: **PID (Optional)** (text_input) — main content area
   - Element: **Perform Comparative Analysis** (button) — main content area
   - Notes: For memory or lock hot spots, instances must be configured for Java hot spot tracing.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| PID (Optional) | text_input | No | — | Select a specific process for comparison. |

### 监控系统健康 (Monitor System Health)

**Navigation**: Console > System Management > System Health

**Prerequisites**:
- The SysOM component is installed

**Steps**:

1. In the left-side navigation pane, click **System Management** (menu)
   - Element: **System Management** (menu) — left-side navigation pane

2. In the Managed tab, use filters to find your instance and enter its **Instance ID/Name** (text_input)
   - Element: **Instance ID/Name** (text_input) — Managed tab

3. In the Actions column for the instance, click **Node Health** (button)
   - Element: **Node Health** (button) — Actions column

### 进程热点跟踪 (Process Hot Spot Tracking)

**Navigation**: System Observation > Process Hot Spot Tracking

**Prerequisites**:
- Instance selected
- PID set to Java
- Storage path configured

**Steps**:

1. From the **Instance ID** dropdown, select an instance
   - Element: **Instance ID** (dropdown) — left navigation panel

2. From the **PID** dropdown, select **Java**
   - Element: **PID** (dropdown) — left navigation panel

3. Click **Configure Java Hot Spot Tracking** (button)
   - Element: **Configure Java Hot Spot Tracking** (button) — main content area
   - Notes: The button is disabled by default until prerequisites are met

4. In the configuration panel, check **Enable Java Memory/Lock Hot Spot Tracking** (checkbox)
   - Element: **Enable Java Memory/Lock Hot Spot Tracking** (checkbox) — configuration panel

5. Enter a valid path in **Set Storage Path** (text_input)
   - Element: **Set Storage Path** (text_input) — configuration panel
   - Notes: Ensure the user process can access this path

6. Set **Runtime Duration** (text_input) (maximum 7 days)
   - Element: **Runtime Duration** (text_input) — configuration panel

7. Back in the main content area, select a **Hot Spot Type** and time range from the dropdown
   - Element: **Hot Spot Type** (dropdown) — main content area

8. Click **Execute Hot Spot Tracking** (button)
   - Element: **Execute Hot Spot Tracking** (button) — main content area

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Memory/Lock Hot Spot Tracking | checkbox | No | — | Specifies whether to enable Java memory/lock hot spot tracking |
| Set Storage Path | text_input | Yes | — | The path to store the ATP Agent and the hot spot information collected by the ATP Agent |
| Runtime Duration | text_input | Yes | — | The duration for Java memory/lock hot spot tracking |

### GPU诊断 (GPU Diagnosis)

**Navigation**: Console > GPU Performance and Diagnosis > GPU Diagnosis

**Prerequisites**:
- Region support for GPU diagnosis
- Supported operating systems for GPU diagnosis
- GPU-accelerated instances

**Steps**:

1. In the left navigation pane, click **GPU Performance and Diagnosis** (menu)
   - Element: **GPU Performance and Diagnosis** (menu) — left navigation pane

2. Select **GPU Diagnosis** (menu)
   - Element: **GPU Diagnosis** (menu) — left navigation pane

3. Enter the pod name of your training job in **Training job ID** (text_input)
   - Element: **Training job ID** (text_input) — diagnosis page

4. Enter the diagnosis duration in seconds in **Runtime** (text_input)
   - Element: **Runtime** (text_input) — diagnosis page

5. After submission, go to the Analysis Records section and click **View Report** (button)
   - Element: **View Report** (button) — Analysis Records section

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Training job ID | text_input | Yes | — | Specify the pod name of the training job |
| Runtime | number_input | Yes | — | Specify the duration of the diagnosis in seconds |

### Java内存诊断 (Java Memory Diagnosis)

**Navigation**: Console > Operating System > System Diagnosis

**Prerequisites**:
- RAM user must have AliyunECSReadOnlyAccess and AliyunSysomFullAccess system policies
- The instance must be managed by the operating system console

**Steps**:

1. Go to the **System Diagnosis page** (link) in the upper-left corner
   - Element: **System Diagnosis page** (link) — upper-left corner of the page

2. Select the region where the target instance is located using the **Region selector** (dropdown)
   - Element: **Region selector** (dropdown) — upper-left corner of the page

3. Set **Diagnostic Mode** to **Node Diagnosis** (dropdown)
   - Element: **Diagnostic Mode** (dropdown) — main content area

4. From the **Diagnostic Type** list, select **Memory Diagnosis** (dropdown)
   - Element: **Diagnostic Type** (dropdown) — main content area

5. From the **Diagnostic Item** list, select **Java Memory Diagnosis** (dropdown)
   - Element: **Diagnostic Item** (dropdown) — main content area

6. Enter the **Instance ID** of the target instance (text_input)
   - Element: **Instance ID** (text_input) — main content area

7. Choose between **Diagnose Java process** or **Diagnose the pod where the Java process resides** (radio)
   - Element: **Diagnose Java process / Diagnose the pod where the Java process resides** (radio) — main content area

8. Select a duration for JNI memory allocation profiling using the **Duration selector** (dropdown)
   - Element: **Duration selector** (dropdown) — main content area

9. Click **Run Diagnosis** (button)
   - Element: **Run Diagnosis** (button) — main content area

10. In the Diagnostic Records section, click **View Report** (link)
    - Element: **View Report** (link) — Diagnostic Records section

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Instance ID | text_input | Yes | — | Enter the Instance ID of the target instance |
| Diagnostic Mode | dropdown | Yes | Node Diagnosis | Set the diagnostic mode |
| Diagnostic Type | dropdown | Yes | Memory Diagnosis | Select the type of diagnosis |
| Diagnostic Item | dropdown | Yes | Java Memory Diagnosis | Select the specific diagnostic item |
| Duration | dropdown | Yes | Disable, 1 minute, 5 minutes, 10 minutes, 15 minutes, 30 minutes | Select the duration for JNI memory allocation profiling |

### 运行快速诊断 (Run Quick Diagnosis)

**Navigation**: Console > Diagnose > System Diagnostics

**Prerequisites**:
- SysOM component version 3.7.0 or later
- Instance located in Chinese mainland or China (Hong Kong)

**Steps**:

1. Navigate to the **System Diagnostics** page via the link in the upper-left corner
   - Element: **System Diagnostics** (link) — upper-left corner of the page

2. Select the region using the **Region dropdown** (dropdown)
   - Element: **Region dropdown** (dropdown) — upper-left corner of the page

3. In the Diagnostics Mode section, select **Node Diagnostics** (menu)
   - Element: **Node Diagnostics** (menu) — Diagnostics Mode section

4. In the Diagnostics Type section, select **Scenario Diagnostics** (menu)
   - Element: **Scenario Diagnostics** (menu) — Diagnostics Type section

5. In the Diagnostics Item section, select **Quick Diagnostics** (menu)
   - Element: **Quick Diagnostics** (menu) — Diagnostics Item section

6. Enter the **Instance ID** and click **Execute Diagnosis** (button)
   - Element: **Execute Diagnosis** (button) — bottom of the page

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Instance ID | text_input | Yes | — | Enter the ID of the instance you want to diagnose |

### 分析性能热点 (Analyze Performance Hotspots)

**Navigation**: Component Management > Create Configuration > Activate Configuration > GPU Performance and Diagnostics

**Prerequisites**:
- SysOM component installed and upgraded to version 3.9.0 or later

**Steps**:

1. In the left navigation panel, click **Component Management** (menu)
   - Element: **Component Management** (menu) — left navigation panel

2. On the Component Management page, click **Create a new configuration** (button)
   - Element: **Create a new configuration** (button) — Component Management page

3. Enter a name (e.g., "gpu-continuous-profiling-config") and check **Enable GPU continuous profiling** (checkbox)
   - Element: **Enable GPU continuous profiling** (checkbox) — Configuration creation form
   - Notes: After enabling, the memory limit for the SysOM Agent changes from 300 MB to 2 GB

4. Click **Submit** (button) to save the configuration
   - Element: **Submit** (button) — Configuration settings page

5. Navigate to the GPU Performance and Diagnostics page and select the instance using **Select instance** (dropdown)
   - Element: **Select instance** (dropdown) — GPU Performance and Diagnostics page

6. Select the PID of your AI application and a time range using **Select PID and time range** (text_input)
   - Element: **Select PID and time range** (text_input) — GPU Performance and Diagnostics page

7. Click **Start Analysis** (button)
   - Element: **Start Analysis** (button) — GPU Performance and Diagnostics page

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Configuration Name | text_input | Yes | — | Enter a name for the configuration |
| Enable GPU continuous profiling | checkbox | Yes | Enable GPU continuous profiling | Select this option to enable GPU continuous profiling |

### 查看系统健康状态 (View System Health Status)

**Navigation**: Console > 系统管理 > 集群健康

**Prerequisites**:
- 安装SysOM组件

**Steps**:

1. 在左侧导航栏，单击**系统管理** (menu)
   - Element: **系统管理** (menu) — 左侧导航栏

2. 在主内容区域，选择“已纳管”，输入目标实例ID/名称，或通过条件筛选实例，然后点击**操作** (button) 下的“节点健康”
   - Element: **操作** (button) — 主内容区域
   - Notes: After selecting the instance, click "节点健康" in the Actions menu

### 配置告警策略 (Configure Alert Policy)

**Navigation**: 异常事件告警 > 策略管理 > 新建策略

**Prerequisites**:
- 已开通云监控服务
- ECS实例为运行中

**Steps**:

1. 在左侧导航栏选择**异常事件告警** (menu)
   - Element: **异常事件告警** (menu) — 左侧导航栏

2. 单击**新建策略** (button)
   - Element: **新建策略** (button) — 策略管理页面

3. 配置**策略名称** (text_input)、**集群名称** (dropdown) 和异常事件（如勾选**节点宕机检测**）
   - Element: **策略名称** (text_input) — 页面中
   - Element: **对节点和POD添加异常事件** (checkbox) — 页面中
   - Notes: 支持多选异常事件

4. 勾选**本次编辑是否生效** (checkbox) 并保存（默认已勾选）
   - Element: **本次编辑是否生效** (checkbox) — 页面中

5. 登录**云监控控制台** (link) 以配置通知
   - Element: **云监控控制台** (link) — 页面中
   - Notes: 需要激活联系人的邮箱才能使用

6. 添加联系人并创建联系人组：点击**创建联系人** (button)
   - Element: **创建联系人** (button) — 报警联系人页面

7. 创建订阅策略：点击**创建订阅策略** (button)
   - Element: **创建订阅策略** (button) — 事件订阅页面

8. 调试事件订阅：点击**调试事件订阅** (button)
   - Element: **调试事件订阅** (button) — 页面中

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| 策略名称 | text_input | Yes | — | 填写策略的名称 |
| 集群名称 | dropdown | Yes | — | 选择已纳管的集群 |
| 对节点和POD添加异常事件 | checkbox | No | 节点宕机检测 | 支持多选，本文以节点宕机检测为例 |
| 名称 | text_input | Yes | — | 填写订阅策略的名称 |
| 订阅类型 | dropdown | Yes | 系统事件 | 选择订阅类型 |
| 产品 | text_input | Yes | — | 输入sysom，选择阿里云操作系统智能运维平台 |
| 联系组 | dropdown | Yes | — | 选择上一步创建的联系人组 |

### 配置异常告警 (Configure Anomaly Alerting)

**Navigation**: Anomalous Activity Alerting > Policy Management

**Prerequisites**:
- The Cloud Monitor service is enabled.
- The ECS instance is in the Running state, and the Cloud Assistant Agent is installed.

**Steps**:

1. In the left navigation pane, navigate to **Anomalous Activity Alerting > Policy Management** (menu)
   - Element: **Anomalous Activity Alerting > Policy Management** (menu) — left navigation pane

2. Click **Create Policy** (button)
   - Element: **Create Policy** (button) — Policy Management page

3. Enter a **Policy Name** (text_input)
   - Element: **Policy Name** (text_input) — Policy Management page

4. Select a managed cluster from **Cluster Name** (dropdown)
   - Element: **Cluster Name** (dropdown) — Policy Management page

5. Select anomaly detection items (e.g., **node breakdown detection**) under **Add anomalous events for nodes and pods** (checkbox)
   - Element: **Add anomalous events for nodes and pods** (checkbox) — Policy Management page

6. Click **Save** (button) and ensure **Take Effect Immediately** is checked
   - Element: **Save** (button) — Policy Management page

7. Go to **Alert Contacts** (link) and click **Create Contact** (button)
   - Element: **Alert Contacts** (link) — left navigation pane
   - Element: **Create Contact** (button) — Alert Contacts page

8. Go to **Contact Groups** (link) and click **Create Contact Group** (button)
   - Element: **Contact Groups** (link) — left navigation pane
   - Element: **Create Contact Group** (button) — Contact Groups page

9. Navigate to **Event Subscription** (menu) and click **Create Subscription Policy** (button)
   - Element: **Event Subscription** (menu) — left sidebar
   - Element: **Create Subscription Policy** (button) — Event Subscription page

10. Set **Subscription Type** to **System Event** (dropdown)
    - Element: **Subscription Type** (dropdown) — Subscription Policy page

11. In **Product** (text_input), enter "sysom" and select the appropriate product
    - Element: **Product** (text_input) — Subscription Policy page

12. Click **Create Notification Configuration** (button) and select the contact group
    - Element: **Create Notification Configuration** (button) — Notification Configuration section

13. Click **Submit** (button)
    - Element: **Submit** (button) — Subscription Policy page

14. To test, click **Debug Event Subscription** (button), select product "sysom", and choose your policy
    - Element: **Debug Event Subscription** (button) — Event Subscription page
    - Element: **Product** (text_input) — Debug Event Subscription dialog
    - Element: **Subscription Policy** (dropdown) — Debug Event Subscription dialog

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Policy Name | text_input | Yes | — | Enter a name for the policy. |
| Cluster Name | dropdown | Yes | — | Select a managed cluster. |
| Add anomalous events for nodes and pods | checkbox | No | node breakdown detection, other anomaly items | Select multiple items for anomaly detection. |
| Name | text_input | Yes | — | Enter a name for the subscription policy. |
| Subscription Type | dropdown | Yes | System Event | Set the subscription type to 'System Event'. |
| Product | text_input | Yes | — | Enter 'sysom' and select the appropriate product. |
| Contact Group | dropdown | Yes | — | Select the contact group for notifications. |

## 常见问题

Q: Where do I find the I/O Quick Diagnostics feature in the console?
A: Navigate to Console > ECS > System Diagnostics > Storage Diagnostics > I/O Quick Diagnostics. You must first select your region and instance.

Q: What permissions are required to run Java Memory Diagnosis?
A: Your RAM user must have both AliyunECSReadOnlyAccess and AliyunSysomFullAccess system policies attached, and the target instance must be managed by the operating system console.

Q: Can I modify the GPU continuous profiling configuration after activation?
A: Yes, you can update the configuration in Component Management. Note that enabling GPU profiling increases the SysOM Agent memory limit from 300 MB to 2 GB.

Q: Why is the "Configure Java Hot Spot Tracking" button disabled?
A: The button is disabled until you select a Java process (PID = Java) and ensure the instance is properly configured. Also verify that the storage path is accessible by the user process.

Q: How do I receive alerts for node downtime?
A: First create an alert policy under 异常事件告警 > 策略管理 with "节点宕机检测" enabled. Then configure a subscription policy in Cloud Monitor with a contact group that includes your email or DingTalk webhook.