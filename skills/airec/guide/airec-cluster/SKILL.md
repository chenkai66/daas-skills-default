---
name: airec-cluster
description: |
  This guide covers step-by-step console operations for AIRec cluster management, including checking cluster resource request status and creating cluster planning files. It provides navigation paths, UI element references, form field details, and prerequisites for performing these actions in the web-based management dashboard.
  Trigger: 控制台,console,操作,界面,管理台,dashboard,页面,cluster planning,resource request,cluster file,node allocation,capacity planning,cluster topology,deployment plan,cluster status,resource status,planning file,cluster configuration,scaling,node group,cluster design
---

# AIRec 集群管理 (Cluster Management) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前置条件 | 说明 |
|------|-----------|---------|------|
| 检查集群资源请求状态 (Check Cluster Resource Request Status) | Console > Apsara Infrastructure Management Framework > Clusters > Cluster Dashboard | 无 | View the current status of resource allocation requests for a cluster |
| 创建集群规划文件 (Create Cluster Planning File) | Console > AIRec > Cluster Management > Create Cluster Planning File | Access to AIRec console with appropriate permissions; Understanding of cluster requirements (e.g., instance types, network settings) | Define cluster topology and resource allocation by generating a planning file |

## 操作步骤

### 检查集群资源请求状态 (Check Cluster Resource Request Status)

**Navigation**: Console > Apsara Infrastructure Management Framework > Clusters > Cluster Dashboard

**Prerequisites**:
- None

**Steps**:

1. Log on to the Apsara Infrastructure Management Framework console and navigate to the target cluster in the left-side navigation pane.
   - Element: **Dashboard** (link) — next to the cluster icon in the left-side navigation pane
   - Notes: The Dashboard link appears when hovering over the cluster icon. A screenshot shows the cluster list with hover state.

2. Locate the 'Cluster Resource Request Status' and 'Cluster Resource' sections on the Cluster Dashboard page.
   - Element: **Cluster Resource Request Status** (section) — main content area of the Cluster Dashboard
   - Notes: A screenshot displays the Cluster Dashboard with both sections visible. The status is shown as text (e.g., 'Pending', 'Completed').

### 创建集群规划文件 (Create Cluster Planning File)

**Navigation**: Console > AIRec > Cluster Management > Create Cluster Planning File

**Prerequisites**:
- Access to AIRec console with appropriate permissions
- Understanding of cluster requirements (e.g., instance types, network settings)

**Steps**:

1. Navigate to the Cluster Management section in the AIRec console.
   - Element: **Cluster Management** (link) — left navigation panel

2. Click on 'Create Cluster Planning File' button.
   - Element: **Create Cluster Planning File** (button) — main content area
   - Notes: This opens a form for defining cluster parameters.

3. Fill in the required fields such as cluster name, region, and instance type.
   - Element: **Cluster Name** (text_input) — form fields in main content area
   - Notes: The cluster name must be unique within the account.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Cluster Name | text_input | Yes | — | A unique identifier for the cluster. Used for reference in the console and API calls. |
| Region | dropdown | Yes | China (Hangzhou), International (Singapore), China (Shanghai), International (Silicon Valley) | Specifies the geographical location where the cluster will be deployed. |
| Instance Type | dropdown | Yes | ecs.c6.large, ecs.c6.xlarge, ecs.c6.2xlarge, ecs.c6.4xlarge | Defines the compute capacity of each node in the cluster. |

## 常见问题

Q: Where can I find the cluster resource request status in the console?
A: You can find it on the Cluster Dashboard page under the "Cluster Resource Request Status" section after navigating through Console > Apsara Infrastructure Management Framework > Clusters.

Q: What happens if I leave the Cluster Name field empty when creating a planning file?
A: The form will not allow submission because Cluster Name is a required field. You must provide a unique name for your cluster.

Q: Can I modify the cluster planning file after it has been created?
A: The documentation does not specify post-creation modification capabilities. It is recommended to verify all parameters before finalizing the planning file.

Q: Do I need special permissions to access the Cluster Management section in AIRec?
A: Yes, you need appropriate permissions to access the AIRec console and perform cluster management operations. Contact your administrator if you encounter access issues.

Q: How long does it take for a resource request status to update from 'Pending' to 'Completed'?
A: The documentation does not specify exact timing. Status updates depend on backend resource allocation processes and may vary based on system load and configuration complexity.