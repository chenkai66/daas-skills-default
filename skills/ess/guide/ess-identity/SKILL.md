---
name: ess-identity
description: |
  This guide covers console-based operations for managing security and authentication settings for Auto Scaling using Resource Access Management (RAM). It includes steps to manage RAM identities (users, groups, roles) and configure custom RAM policies with fine-grained permissions for Auto Scaling resources. The guide is intended for administrators performing GUI-driven access control configuration in the Alibaba Cloud console.
  Trigger: ACL,RAM,STS,console,dashboard,临时凭证,主体,凭证,动作,安全,密钥,授权,授权策略,控制台,操作,操作权限,效果,服务角色,权限,条件,用户,界面,策略,策略文档,策略语法,管理台,组,角色,认证,访问控制,账号,资源,资源权限,身份,鉴权,页面
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [配置自动伸缩的访问权限](../../intent/ess-setup-ess/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# Auto Scaling 安全与认证 (Security & Authentication) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 管理RAM身份对自动伸缩的访问 (Identity Management) | Console > RAM > Identities | Alibaba Cloud account with sufficient permissions, Access to the RAM console | Configure access permissions for RAM users, groups, or roles to Auto Scaling resources |
| 配置自动伸缩的RAM策略 (Use RAM to Enable Access Control) | Console > RAM > Policies > Create Policy | An Alibaba Cloud account with sufficient privileges to manage RAM policies, Understanding of Auto Scaling resource types (e.g., scaling groups, instances) | Create a custom RAM policy with granular permissions for Auto Scaling actions and resources |

## 操作步骤

### 管理RAM身份对自动伸缩的访问 (Identity Management)

**Navigation**: Console > RAM > Identities

**Prerequisites**:
- Alibaba Cloud account with sufficient permissions
- Access to the RAM console

**Steps**:

1. Navigate to the RAM console  
   - Element: **RAM** (link) — left navigation panel  
   - Notes: Ensure you are logged in with an account that has RAM management permissions.

2. Select the identity type to manage  
   - Element: **Identities** (tab) — top navigation bar  
   - Notes: From here, you can manage RAM users, user groups, or roles. Assign Auto Scaling permissions by attaching appropriate policies to these identities.

### 配置自动伸缩的RAM策略 (Use RAM to Enable Access Control)

**Navigation**: Console > RAM > Policies > Create Policy

**Prerequisites**:
- An Alibaba Cloud account with sufficient privileges to manage RAM policies
- Understanding of Auto Scaling resource types (e.g., scaling groups, instances)

**Steps**:

1. Navigate to the RAM console  
   - Element: **RAM** (link) — left navigation panel  
   - Notes: You must have the `ram:CreatePolicy` permission to proceed.

2. Click on 'Policies' in the left navigation menu  
   - Element: **Policies** (link) — left navigation panel  

3. Click the 'Create Policy' button  
   - Element: **Create Policy** (button) — top-right corner  

4. Select 'Custom Policy' as the policy type  
   - Element: **Custom Policy** (radio) — policy type selection section  

5. Enter a name and description for the policy  
   - Element: **Policy Name** (text_input) — main content area  
   - Notes: Use a descriptive name like 'AutoScaling-ReadOnly'

6. Paste the JSON policy document into the policy document editor  
   - Element: **Policy Document** (text_input) — main content area  
   - Notes: The JSON must include actions related to Auto Scaling resources such as 'autoscaling:DescribeScalingGroups', 'autoscaling:AttachInstances', etc.

7. Click 'Confirm' to create the policy  
   - Element: **Confirm** (button) — bottom of the form  
   - Notes: After clicking, wait for the success notification. The new policy will appear in the Policies list.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Policy Name | text_input | Yes | — | A unique name for the RAM policy. Must be globally unique across your Alibaba Cloud account. |
| Description | text_input | No | — | Optional field to describe the purpose of the policy (e.g., 'Allows read-only access to Auto Scaling groups'). |
| Policy Document | text_input | Yes | — | A JSON-formatted policy document defining the allowed actions, resources, and conditions. Must follow RAM policy syntax. |

## 常见问题

Q: Where do I manage permissions for RAM users to access Auto Scaling?
A: Go to the RAM console (https://ram.console.aliyun.com), navigate to Identities, and attach a policy that includes Auto Scaling actions (e.g., autoscaling:*) to the desired user, group, or role.

Q: What happens if I leave the Description field empty when creating a RAM policy?
A: The policy will still be created successfully. The Description field is optional and used only for administrative clarity.

Q: Can I modify a RAM policy after it has been created?
A: Yes. In the RAM console under Policies, find your policy, click **Edit Policy**, and update the Policy Document or Description. Changes apply immediately to all attached identities.

Q: What permissions do I need to create a custom RAM policy for Auto Scaling?
A: Your account must have the `ram:CreatePolicy` permission. Typically, this is granted to administrators or users with full RAM access.

Q: How do I ensure my policy only allows access to specific Auto Scaling scaling groups?
A: In the Policy Document, specify the full ARN of the target scaling group(s) in the "Resource" field (e.g., `acs:ess:cn-hangzhou:123456789012****:scalinggroup/asg-****`). Use RAM’s resource-level permission syntax.