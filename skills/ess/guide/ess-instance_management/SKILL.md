---
name: ess-instance_management
description: |
  This guide covers console operations for Auto Scaling instance management including creating, managing, and monitoring scaling groups, instances, configurations, rules, and related resources. It provides step-by-step instructions for performing these operations through the web interface.
  Trigger: 控制台,console,操作,界面,管理台,dashboard,页面,UI,web interface,可视化,visual,步骤,step-by-step,how-to,manual,伸缩组,scaling group,实例管理,instance management,Auto Scaling,ECS,ECI,scaling configuration,scaling rule,event-triggered task,scheduled task,lifecycle hook,event notification,instance refresh,scaling activity,permissions,deployment,resource release
---

# Auto Scaling 实例管理 (Instance Management) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 创建伸缩组 (Create Scaling Group) | Console > Auto Scaling > Scaling Groups > Create Scaling Group | Launch template or custom image prepared; VPC/vSwitch created | Create a new scaling group with specified parameters and instance configuration |
| 管理伸缩组 (Manage Scaling Group) | Console > Auto Scaling > Scaling Groups | Scaling group already exists | View, modify, enable, disable, or delete existing scaling groups |
| 管理伸缩组内实例 (Manage Instances in Scaling Group) | Console > Auto Scaling > Scaling Groups > Select Group > Instances | Scaling group contains instances | Add, remove, protect, stop, or view instances within a scaling group |
| 自动扩缩容实例 (Scale Instances Automatically) | Console > Auto Scaling > Scaling Groups | Scaling group and configuration created | Configure automatic scaling using rules, event-triggered tasks, and scheduled tasks |
| 管理伸缩规则 (Manage Scaling Rules) | Console > Auto Scaling > Scaling Groups > Select Group > Scaling Rules | Scaling group exists | Create, execute, modify, or delete scaling rules |
| 管理定时任务 (Manage Scheduled Tasks) | Console > Auto Scaling > Scheduled Tasks | Scaling rule exists | Create, enable, disable, modify, or delete scheduled scaling tasks |
| 管理事件触发任务 (Manage Event-Triggered Tasks) | Console > Auto Scaling > Event-triggered Tasks | Scaling group and CloudMonitor metrics available | Configure and manage event-triggered scaling tasks |
| 管理生命周期挂钩 (Manage Lifecycle Hooks) | Console > Auto Scaling > Scaling Groups > Select Group > Lifecycle Hooks | Scaling group exists | Create, modify, or delete lifecycle hooks for custom actions during instance lifecycle |
| 管理事件通知 (Manage Event Notifications) | Console > Auto Scaling > Scaling Groups > Select Group > Notifications | MNS topic created | Configure, modify, delete, or view event notification settings |
| 管理伸缩配置 (Manage Scaling Configurations) | Console > Auto Scaling > Scaling Groups > Select Group > Scaling Configurations | Scaling group exists | Import, export, modify, or delete scaling configurations |
| 管理实例刷新 (Manage Instance Refresh) | Console > Auto Scaling > Instance Refresh | Scaling group exists with instances | Refresh instances to update their configuration without service interruption |
| 监控伸缩活动 (Monitor Scaling Activities) | Console > Auto Scaling > Scaling Activities | Scaling activities have been triggered | View status and details of scaling activities |
| 授权Auto Scaling (Grant Permissions to Auto Scaling) | Console > Auto Scaling > Permissions | Auto Scaling service enabled | Grant necessary permissions via service-linked roles or normal service roles |
| 自动化部署 (Automate Deployment) | Console > EDAS/Apsara DevOps > Applications/Pipelines | Application deployed in ECS cluster; Container Registry set up | Use Auto Scaling with other services for automated application deployment |
| 释放资源 (Release Resources) | Console > Auto Scaling > Scaling Groups > Lifecycle Hooks | ECS instances with EIPs or secondary ENIs | Automatically release EIPs or secondary ENIs during scale-in operations |

## 操作步骤

### 创建伸缩组 (Create Scaling Group)

**Navigation**: Console > Auto Scaling > Scaling Groups > Create Scaling Group

**Prerequisites**:
- A launch template must be created before creating a scaling group (if using launch templates)
- The launch template must include valid instance type, image, and security group configurations
- VPC and vSwitch already created (for VPC network type)
- Security group already created
- RAM role with appropriate permissions for Auto Scaling service

**Steps**:

1. Click **Create Scaling Group** (button) — top-right corner of the Scaling Groups page
2. Configure basic parameters for the scaling group:
   - Element: **Scaling Group Name** (text_input) — main content area
   - Element: **Type** (dropdown) — main content area (options: ECS, ECI)
   - Element: **Instance Configuration Source** (dropdown) — main content area (options: Launch Templates, Select Existing Instance, Create from Scratch)
3. Set instance limits:
   - Element: **Minimum Number of Instances** (number_input) — main content area
   - Element: **Maximum Number of Instances** (number_input) — main content area
4. Configure network settings:
   - Element: **Network Type** (dropdown) — main content area (options: VPC, Classic Network)
   - Element: **VPC** (dropdown) — main content area (required if VPC selected)
   - Element: **vSwitch** (dropdown) — main content area (required if VPC selected)
5. If using launch templates:
   - Element: **Launch Template** (radio) — Scaling Configuration section
   - Element: **Select Launch Template** (dropdown) — Launch Template section
6. Configure additional settings as needed:
   - Element: **Scaling Policy** (dropdown) — main content area
   - Element: **Instance Reclaim Mode** (dropdown) — main content area
   - Element: **Associate CLB Instance** (checkbox) — main content area
   - Element: **Associate ALB and NLB Server Groups** (checkbox) — main content area
   - Element: **Associate ApsaraDB RDS Instance** (checkbox) — main content area
7. Click **OK** (button) — bottom of the form to create the scaling group

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Scaling Group Name | text_input | Yes | — | The name must be 2 to 64 characters in length, and can contain letters, digits, periods (.), underscores (_), and hyphens (-). The name must start with a letter or a digit. |
| Type | dropdown | Yes | ECS, ECI | The type of instances that provide computing power in the scaling group. |
| Instance Configuration Source | dropdown | Yes | Launch Templates, Select Existing Instance, Create from Scratch | Auto Scaling creates instances based on this value. |
| Minimum Number of Instances | number_input | Yes | — | The minimum number of instances that must be maintained in the scaling group. |
| Maximum Number of Instances | number_input | Yes | — | The maximum number of instances that can be created in the scaling group. |
| Network Type | dropdown | Yes | VPC, Classic Network | The network type for the instance. |
| VPC | dropdown | Yes | — | Select an existing VPC. |
| vSwitch | dropdown | Yes | — | Select one or more vSwitches after selecting a VPC. |
| Scaling Policy | dropdown | No | Priority Policy, Balanced Distribution Policy, Cost Optimization Policy, Custom Combination Policy | Available only if Type is ECS and Network Type is VPC. |
| Instance Reclaim Mode | dropdown | No | Release, Economical Mode, Forcibly Release, Forcibly Recycle | Available only if Type is ECS and Network Type is VPC. |
| Associate CLB Instance | checkbox | No | — | Whether to associate the scaling group with a CLB instance. |
| Associate ALB and NLB Server Groups | checkbox | No | — | Whether to associate the scaling group with ALB and NLB server groups. |
| Associate ApsaraDB RDS Instance | checkbox | No | — | Whether to associate the scaling group with an ApsaraDB RDS instance. |

### 管理伸缩组 (Manage Scaling Group)

**Navigation**: Console > Auto Scaling > Scaling Groups

**Prerequisites**:
- An Auto Scaling group must already be created
- User must have appropriate RAM permissions for ECS and Auto Scaling

**Steps**:

1. Navigate to the Auto Scaling section:
   - Element: **Auto Scaling** (menu) — left navigation panel
2. Access the scaling groups list:
   - Element: **Scaling Groups** (link) — top of the Auto Scaling page
3. Select the target scaling group:
   - Element: **Scaling Group ID or Name** (checkbox) — main content area
4. Perform management operations:
   - To modify: Click **Modify** (button) — top-right corner
   - To enable: Click **Enable** (link) — Actions column
   - To disable: Click **Disable** (link) — Actions column
   - To delete: Click **Delete** (button) — Actions column
   - To set deletion protection: Click **Set Deletion Protection** (link) — Actions column
5. If modifying, adjust parameters in the dialog:
   - Element: **Minimum Instance Count** (number_input) — form fields in dialog
   - Element: **Maximum Instance Count** (number_input) — form fields in dialog
   - Element: **Lifecycle Hook** (toggle) — form fields in dialog
6. Confirm changes or actions:
   - Element: **OK** (button) — bottom of dialog

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Minimum Instance Count | number_input | Yes | — | The minimum number of instances that must be maintained in the scaling group. |
| Maximum Instance Count | number_input | Yes | — | The maximum number of instances that can be created by the scaling group. |
| Lifecycle Hook | toggle | No | Enabled, Disabled | Enables or disables lifecycle hooks for instances in the group. |
| Deletion Protection | toggle | No | Enabled, Disabled | After you enable this feature, you cannot delete the scaling group in the Auto Scaling console or by calling API operations. |
| Instance Health Check | toggle | No | Enabled, Disabled | After you enable this feature, Auto Scaling checks the status of instances on a regular basis. |
| When you associate ApsaraDB RDS instances with or disassociate ApsaraDB RDS instances from the scaling group, existing ECS instances in the scaling group are added to or removed from the whitelists of the ApsaraDB RDS instances | checkbox | No | Yes, No | Controls whether existing ECS instances are automatically added to or removed from the ApsaraDB RDS instance whitelist. |
| When you associate SLB instances with or disassociate SLB instances from the scaling group, existing ECS instances in the scaling group are added to or removed from the server groups of the SLB instances | checkbox | No | Yes, No | Controls whether existing ECS instances are automatically added to or removed from the backend server groups of SLB instances. |

### 管理伸缩组内实例 (Manage Instances in Scaling Group)

**Navigation**: Console > Auto Scaling > Scaling Groups > Select Group > Instances

**Prerequisites**:
- The scaling group is in the Enabled state
- The scaling group has no scaling activities in progress (for manual removal)

**Steps**:

1. Navigate to the Auto Scaling console:
   - Element: **Auto Scaling** (menu) — left navigation panel
2. Select the target scaling group:
   - Element: **Scaling Groups** (link) — main content area
3. Access the instances tab:
   - Element: **Instances** (tab) — top of the scaling group details panel
4. View instances:
   - Element: **Auto Created** (tab) — top of the instances list
   - Element: **Manually Added** (tab) — top of the instances list
5. Manage instance states:
   - To protect: Click **Switch to Protected** (button) — Actions column
   - To remove protection: Click **Remove from Protected** (button) — Actions column
   - To stop (Economical Mode): Click **Switch to Stopped** (link) — Actions column
   - To remove from standby: Click **Remove from Standby** (button) — Actions column
6. Remove or delete instances:
   - Select instances using checkboxes in the first column
   - Click **Remove from Scaling Group** (button) — bottom of the page
   - Click **Delete Instance** (button) — bottom of the page
7. Confirm operations:
   - Element: **OK** (button) — confirmation dialog
   - Element: **Disassociate from SLB and RDS** (checkbox) — confirmation dialog (specify whether to disassociate from related services)

### 管理伸缩规则 (Manage Scaling Rules)

**Navigation**: Console > Auto Scaling > Scaling Groups > Select Group > Scaling Rules

**Prerequisites**:
- No overdue payments within the account
- The scaling group is in the Enabled state
- If expected number of instances is disabled: no scaling activities in progress

**Steps**:

1. Navigate to the scaling group details:
   - Element: **Scaling Groups** (link) — left navigation panel
   - Element: **Scaling Group Name** (link) — main content area
2. Access the scaling rules tab:
   - Element: **Scaling Rules** (tab) — top navigation
3. Create a new scaling rule:
   - Element: **Create Scaling Rule** (button) — upper-left corner of the Scaling Rules tab
4. Execute a scaling rule:
   - Locate the desired rule in the list
   - Click **Execute** (button) — Actions column
   - Click **OK** (button) — confirmation modal
5. Modify a scaling rule:
   - Find the rule and click **Edit** (button) — Actions column
   - Update parameters (cannot modify Rule Type)
   - Click **OK** (button) — bottom of the form
6. Delete a scaling rule:
   - Click **Delete** (button) — Actions column
   - Click **OK** (button) — confirmation dialog

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Rule Name | text_input | Yes | — | The name of the scaling rule. Must be 2 to 64 characters in length. |
| Rule Type | dropdown | Yes | Simple Scaling Rule, Target Tracking Scaling Rule | The type of scaling rule to create. |
| Operation | dropdown | Yes | Add 1 Instance, Remove 1 Instance, Change to 1 Instances | The action to perform during scaling. |
| Metric Type | dropdown | Yes | (ECS) Average CPU Utilization, (ECS) Average Network Inbound Traffic | The metric used to trigger scaling actions (for target tracking rules). |
| Target Value | number_input | Yes | — | The target value for the metric to maintain (for target tracking rules). |

### 管理生命周期挂钩 (Manage Lifecycle Hooks)

**Navigation**: Console > Auto Scaling > Scaling Groups > Select Group > Lifecycle Hooks

**Prerequisites**:
- An Auto Scaling group must be created
- The user must have permissions to manage lifecycle hooks

**Steps**:

1. Navigate to the scaling group details:
   - Element: **Auto Scaling Groups** (link) — left navigation panel
   - Select the target group from the list
2. Access the lifecycle hooks tab:
   - Element: **Lifecycle Hooks** (tab) — top navigation bar
3. Create a lifecycle hook:
   - Element: **Create Lifecycle Hook** (button) — top-right corner
   - Enter **Hook Name** (text_input) — form fields in modal
   - Select **Event Type** (dropdown) — form fields in modal (InstanceLaunch or InstanceTermination)
   - Set **Default Result** (dropdown) — form fields in modal (Continue or Abort)
   - Set **Timeout** (number_input) — form fields in modal (in minutes)
4. Modify a lifecycle hook:
   - Select the hook from the list
   - Click **Modify** (button) — top-right corner
   - Update parameters in the dialog
   - Click **Save** (button) — bottom of dialog
5. Delete a lifecycle hook:
   - Select the hook using checkbox
   - Click **Delete** (button) — top-right corner
   - Confirm deletion

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Hook Name | text_input | Yes | — | A unique identifier for the lifecycle hook within the Auto Scaling group. |
| Event Type | dropdown | Yes | InstanceLaunch, InstanceTermination | Specifies when the lifecycle hook should trigger. |
| Default Result | dropdown | Yes | Continue, Abort | The action to take if no response is received before the timeout expires. |
| Timeout | number_input | Yes | — | The number of minutes to wait for a response before taking the default result. |
| Heartbeat Timeout (seconds) | number_input | Yes | — | Sets the maximum time (in seconds) that the system waits for a heartbeat response. |
| Notification Topic ARN | text_input | No | — | Specifies the ARN of the SNS topic to which notifications are sent. |

## 常见问题

Q: Where do I find the option to put an ECS instance into the Protected state?
A: You can put an ECS instance into the Protected state by navigating to the Instances tab of your scaling group, finding the target instance in the list, and clicking the "Switch to Protected" button in the Actions column.

Q: What happens if I leave the Minimum Number of Instances field empty when creating a scaling group?
A: The Minimum Number of Instances field is required and cannot be left empty. You must specify a value (typically 0 or higher) to define the minimum capacity that Auto Scaling will maintain in your scaling group.

Q: Can I modify the launch template used by a scaling group after it's been created?
A: You cannot directly modify the launch template association of an existing scaling group. Instead, you need to create a new scaling configuration with the updated launch template and then enable it for your scaling group.

Q: What permissions do I need to manage Auto Scaling resources through the console?
A: You need either the AliyunESSFullAccess policy attached to your RAM user, or a custom policy that includes permissions for Auto Scaling operations. Additionally, Auto Scaling requires a service-linked role (AliyunServiceRoleForAutoScaling) to access other Alibaba Cloud resources like ECS and VPC.

Q: How can I verify that my event-triggered task is working correctly?
A: You can verify your event-triggered task by checking the Monitoring Details tab of the task configuration, which shows metric trends and alert status. You can also monitor the Scaling Activities page to see if scaling actions are being triggered as expected when your defined conditions are met.