---
name: idaas-access
description: |
  This guide covers step-by-step console operations for managing access control in IDaaS, including permission management, application authorization, policy server role configuration, and data authorization rules. It supports both RBAC and ABAC models with field-level and row-level security capabilities.
  Trigger: access control, authorization, permission, policy, console, dashboard, 控制台, 操作, 界面, 管理台, 页面, 授权管理, 权限策略, 策略服务器, 角色管理, 数据权限, 字段级权限, 行级权限, ABAC, RBAC, authorization rule, data security, grant, permissions, policy server
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [管理应用访问权限](../../intent/idaas-manage-access/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# IDaaS 访问控制 (Access Control) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 管理权限 (Manage Permissions) | Console > IDaaS > Permission Management | Administrator privileges in the IDaaS console, Existing roles and resources to assign permissions to | Configure general permission rules by assigning roles to resources with specific access levels. |
| 授权用户访问应用 (Authorize Users to Access Application) | Console > Permission Management > Application Authorization > Authorize Groups By Application | 无 | Grant selected user groups access to a specific application. |
| 策略服务器 (Policy Server) | Console > Authorization > Policy Servers | Log on to the IDaaS console as an IT administrator | Create, manage, and delete roles within a policy server, including permission assignment and status control. |
| 配置数据授权规则 (Data Permission Management) | Console > Application Identity Management Console > [EIAM Instance] > Open Console > Permission Center | 无 | Define data authorization rules that link identities (users/groups/apps) to assets (cloud roles, credentials) with validity periods. |

## 操作步骤

### 管理权限 (Manage Permissions)

**Navigation**: Console > IDaaS > Permission Management

**Prerequisites**:
- Administrator privileges in the IDaaS console
- Existing roles and resources to assign permissions to

**Steps**:

1. Navigate to the Permission Management page  
   - Element: **Permission Management** (menu) — left navigation panel

2. Click the 'Create Permission' button to define a new permission rule  
   - Element: **Create Permission** (button) — top-right corner  
   - Notes: Ensure you have the necessary role privileges to create permissions.

3. Select the target resource from the dropdown menu  
   - Element: **Resource** (dropdown) — main content area  
   - Notes: Available resources are filtered based on your current role.

4. Assign a role to the permission rule  
   - Element: **Role** (dropdown) — main content area  
   - Notes: Only roles with appropriate scope will be listed.

5. Set the permission type (Read, Write, Admin) using the radio buttons  
   - Element: **Permission Type** (radio) — main content area  
   - Notes: The selected permission type determines the level of access granted.

6. Click 'Save' to apply the new permission rule  
   - Element: **Save** (button) — bottom of form  
   - Notes: A confirmation message will appear upon successful save.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Resource | dropdown | Yes | User Directory, Application Access, API Gateway, Data Store | The resource to which the permission applies. |
| Role | dropdown | Yes | Admin, Developer, Viewer, Auditor | The role that will receive the specified permissions. |
| Permission Type | radio | Yes | Read, Write, Admin | Defines the level of access granted to the assigned role. |

### 授权用户访问应用 (Authorize Users to Access Application)

**Navigation**: Console > Permission Management > Application Authorization > Authorize Groups By Application

**Prerequisites**:  
- None

**Steps**:

1. Navigate to the Application Authorization section  
   - Element: **Permission Management** (menu) — left navigation panel

2. Select 'Application Authorization' from the submenu  
   - Element: **Application Authorization** (menu) — left navigation panel

3. Click on 'Authorize Groups By Application'  
   - Element: **Authorize Groups By Application** (link) — main content area

4. Select the target application from the list  
   - Element: **application selection dropdown** (dropdown) — main content area

5. Select one or more groups to authorize  
   - Element: **group selection checkboxes** (checkbox) — main content area

6. Click the Save button to apply authorization  
   - Element: **Save** (button) — top-right corner  
   - Notes: A confirmation is applied immediately; the interface may display region-specific labels (e.g., China).

### 策略服务器 (Policy Server)

**Navigation**: Console > Authorization > Policy Servers

**Prerequisites**:  
- Log on to the IDaaS console as an IT administrator

**Steps**:

1. Log on to the IDaaS console as an IT administrator  
   - Element: **Logon** (link) — in Administrator Guide

2. Navigate to the Policy Servers page  
   - Element: **Authorization > Policy Servers** (menu) — left-side navigation pane

3. Click View Details for a target policy server  
   - Element: **View Details** (button) — Actions column  
   - Notes: Displays General Information and API Information sections

4. Click Create Policy Server in the upper-right corner  
   - Element: **Create Policy Server** (button) — upper-right corner of the page  
   - Notes: Opens the Create Policy Server dialog box

5. Enter a server name and click OK  
   - Element: **OK** (button) — Create Policy Server dialog box

6. Click Manage Roles in the Actions column for a policy server  
   - Element: **Manage Roles** (button) — Actions column

7. Click Create on the Manage Roles page to create a new role  
   - Element: **Create** (button) — Manage Roles page

8. Configure role parameters in the Create Role dialog box  
   - Element: **Create Role** (dialog) — center of screen  
   - Notes: Include Role name, Permission ID, Status, and Description

9. Click Submit after configuring parameters  
   - Element: **Submit** (button) — Create Role dialog box

10. Click Add Permission to grant permissions to a role  
    - Element: **Add Permission** (button) — Manage Roles page  
    - Notes: Select permissions on the Resources tab

11. Click Modify to edit an existing role  
    - Element: **Modify** (button) — Manage Roles page

12. Click Save after modifying role parameters  
    - Element: **Save** (button) — General tab of Manage Roles page

13. Click Delete to remove a role  
    - Element: **Delete** (button) — Manage Roles page  
    - Notes: The default role cannot be deleted

14. Click OK in the system prompt to confirm deletion  
    - Element: **OK** (button) — System Prompt message

15. Select multiple roles and click Batch Delete  
    - Element: **Batch Delete** (button) — bottom of the page  
    - Notes: The default role cannot be deleted

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Role | text_input | Yes | — | The name of the role. The name must be unique. |
| Permission ID | text_input | Yes | — | The permission ID of the role. |
| Status | dropdown | Yes | Enabled, Disabled | Specifies whether to enable the role. |
| Description | text_input | No | — | The description of the role. |

### 配置数据授权规则 (Data Permission Management)

**Navigation**: Console > Application Identity Management Console > [EIAM Instance] > Open Console > Permission Center

**Prerequisites**:  
- None

**Steps**:

1. Log on to the Application Identity Management Console  
   - Element: **Application Identity Management Console** (link) — top navigation bar

2. Locate your target EIAM instance  
   - Element: (button) — navigation bar

3. Open the EIAM instance console  
   - Element: **Open Console** (button) — navigation bar

4. Navigate to the Permission Center  
   - Element: **Permission Center** (menu) — navigation bar

5. Click Add Authorization Rule  
   - Element: **Add Authorization Rule** (button) — main content area

6. Enter a name for the authorization rule  
   - Element: **Authorization Rule Name** (text_input) — form field

7. Associate identities by selecting user, group, or application types  
   - Element: **Add Identity** (button) — Related Identity tab  
   - Notes: Select from User, Group, and Application types

8. Set validity period to Forever or Custom  
   - Element: **Validity Period** (dropdown) — form field  
   - Notes: Custom period allows time-limited access

9. Add assets by selecting cloud roles, credential providers, or credentials  
   - Element: **Add Resource** (button) — Resource Management tab  
   - Notes: Available asset types: Cloud Role, Credential Provider, Credentials

## 常见问题

Q: Where can I find the option to assign permissions to a specific API Gateway resource?
A: In the Permission Management page (Console > IDaaS > Permission Management), select "API Gateway" from the **Resource** dropdown when creating a new permission rule.

Q: Can I modify the Permission ID of a role after it has been created in the Policy Server?
A: No, the Permission ID is set during role creation and cannot be changed afterward. You would need to create a new role if a different ID is required.

Q: What happens if I leave the Description field blank when creating a role in the Policy Server?
A: The Description field is optional. Leaving it blank will not affect role functionality, but it may reduce clarity for other administrators managing the same policy server.

Q: Are there any restrictions on deleting roles in the Policy Server?
A: Yes, the default role cannot be deleted, either individually or via Batch Delete. All other roles can be removed after confirmation.

Q: How do I grant access to individual users (not groups) for an application?
A: The current console interface under "Authorize Groups By Application" only supports group-based authorization. To grant access to individual users, ensure they are added to a group first, then authorize that group.