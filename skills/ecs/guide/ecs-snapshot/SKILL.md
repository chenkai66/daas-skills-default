---
name: ecs-snapshot
description: |
  This guide covers console operations for managing ECS snapshots, including creating, viewing, modifying, applying, canceling, and deleting automatic snapshot policies, as well as deleting snapshot-consistent groups. It provides step-by-step instructions for navigating the Alibaba Cloud ECS console to perform these actions through the GUI.
  Trigger: 控制台,console,操作,界面,管理台,dashboard,页面,自动快照,快照策略,创建快照策略,删除快照策略,修改快照策略,应用快照策略,取消快照策略,查看快照策略,snapshot policy,automatic snapshot,ECS snapshot,manage snapshots,apply policy,cancel policy,delete policy,view policies,modify policy,snapshot group
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [配置ECS数据保护策略](../../intent/ecs-configure-protection/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# ECS 快照管理 (Snapshot Management) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 创建快照策略 (Create Snapshot Policy) | Console > ECS > Snapshots > Automatic Snapshot Policies > Create Policy | An ECS instance with system or data disks; A valid organization and resource set configured | Create a reusable policy to automatically take snapshots of disks on a schedule |
| 查看快照策略 (View Snapshot Policies) | Console > ECS > Snapshots > Automatic Snapshot Policies | 无 | View a list of all existing automatic snapshot policies |
| 应用或取消快照策略 (Apply or Cancel Snapshot Policy) | Console > ECS > Disks > Apply or Cancel Policy | Disk must be in a state that allows snapshot operations; Snapshot policies must be created before applying | Apply an existing snapshot policy to one or more disks, or cancel it from disks already using it |
| 修改快照策略 (Modify Snapshot Policy) | Console > ECS > Snapshots > Automatic Snapshot Policies > Modify Policy | An automatic snapshot policy must be created | Update settings such as name, creation time, frequency, or retention period of an existing policy |
| 删除快照策略 (Delete Snapshot Policy) | Console > ECS > Snapshots > Automatic Snapshot Policies > Delete Policy | 无 | Permanently delete a snapshot policy, which also cancels it from all associated disks |
| 删除快照组 (Delete Snapshot Group) | Console > ECS > Snapshots > Snapshot-Consistent Groups > Delete | 无 | Delete a snapshot-consistent group that is no longer needed |

## 操作步骤

### 创建快照策略 (Create Snapshot Policy)

**Navigation**: Console > ECS > Snapshots > Automatic Snapshot Policies > Create Policy

**Prerequisites**:
- An ECS instance with system or data disks
- A valid organization and resource set configured

**Steps**:

1. In the left navigation panel, click **Snapshots** (menu)
   - Element: **Snapshots** (menu) — left navigation panel

2. On the Snapshots page, click the **Automatic Snapshot Policies** tab (tab)
   - Element: **Automatic Snapshot Policies** (tab) — main content area

3. Click **Create Policy** in the top-right corner (button)
   - Element: **Create Policy** (button) — top-right corner

4. In the **Create Policy** dialog box, configure the following parameters:
   - Element: **Create Policy** (dialog) — main content area
   - Notes: All required fields must be filled before proceeding

5. Click **OK** to confirm and create the policy
   - Element: **OK** (button) — dialog box footer
   - Notes: After clicking OK, wait for the success message to appear

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Organization | dropdown | Yes | — | The organization in which to apply the automatic snapshot policy. |
| Resource Set | dropdown | Yes | — | The resource set in which to apply the automatic snapshot policy. |
| Region | dropdown | Yes | — | The ID of the region in which to apply the automatic snapshot policy. |
| Policy Name | text_input | Yes | — | The name of the automatic snapshot policy. The name must be 2 to 128 characters in length and cannot start with a digit or a special character. |
| Sharing Scope | dropdown | Yes | Current Organization and Subordinate Organizations, Current Resource Set, Current Organization | The scope in which the automatic snapshot policy can be shared. |
| Creation Time | dropdown | Yes | 00:00, 01:00, 02:00, 03:00, 04:00, 05:00, 06:00, 07:00, 08:00, 09:00, 10:00, 11:00, 12:00, 13:00, 14:00, 15:00, 16:00, 17:00, 18:00, 19:00, 20:00, 21:00, 22:00, 23:00 | The time of the day at which to create an automatic snapshot. |
| Frequency | checkbox | Yes | Monday, Tuesday, Wednesday, Thursday, Friday, Saturday, Sunday | The day of the week when to create automatic snapshots. |
| Retention Period | radio | No | Custom Period, Permanently | The retention period of the automatic snapshots. |

### 查看快照策略 (View Snapshot Policies)

**Navigation**: Console > ECS > Snapshots > Automatic Snapshot Policies

**Prerequisites**:
- 无

**Steps**:

1. In the left navigation panel, click **Snapshots** (menu)
   - Element: **Snapshots** (menu) — left navigation panel

2. On the Snapshots page, click the **Automatic Snapshot Policies** tab (tab)
   - Element: **Automatic Snapshot Policies** (tab) — main content area

3. View the list of created automatic snapshot policies in the table
   - Element: **View created automatic snapshot policies** (text_input) — main content area
   - Notes: The table shows policy name, region, creation time, frequency, retention period, and applied disk count

### 应用或取消快照策略 (Apply or Cancel Snapshot Policy)

**Navigation**: Console > ECS > Disks > Apply or Cancel Policy

**Prerequisites**:
- Disk must be in a state that allows snapshot operations
- User must have appropriate permissions to manage disks
- Snapshot policies must be created before applying

**Steps**:

1. Navigate to **Disks** in the left navigation panel (menu)
   - Element: **Disks** (menu) — left navigation panel

2. Find the target disk or snapshot policy in the list

3. In the **Actions** column, click **Apply or Cancel Policy** (button)
   - Element: **Apply or Cancel Policy** (button) — Actions column

4. In the dialog box, select the appropriate tab:
   - To apply: click the **Disks Without Policy Applied** tab (tab)
   - To cancel: click the **Disks With Policy Applied** tab (tab)
   - Element: **Disks Without Policy Applied** (tab) — Apply or Cancel Policy dialog box

5. Select one or more disks in the list

6. Click **Apply Policy** or **Cancel Policy** in the lower part of the tab (button)
   - Element: **Apply Policy** (button) — lower part of the tab (for applying)
   - Element: **Cancel Policy** (button) — lower part of the tab (for canceling)
   - Notes: **Apply Policy** is only available for disks without a policy; **Cancel Policy** only for disks with a policy

### 修改快照策略 (Modify Snapshot Policy)

**Navigation**: Console > ECS > Snapshots > Automatic Snapshot Policies > Modify Policy

**Prerequisites**:
- An automatic snapshot policy must be created

**Steps**:

1. Go to **Automatic Snapshot Policies** under **Snapshots**
   - Element: **Automatic Snapshot Policies** (link) — main content area

2. Find the policy you want to modify and click **Modify Policy** in the **Actions** column (button)
   - Element: **Modify Policy** (button) — Actions column

3. In the **Modify Policy** dialog box, update the desired parameters
   - Element: **Modify Policy** (dialog) — Main content area
   - Notes: For parameter details, refer to the form fields in "Create Snapshot Policy"

4. Click **OK** to save changes
   - Element: **OK** (button) — Bottom of dialog box
   - Notes: Changes to the retention period do not affect existing snapshots and take effect only on subsequent snapshots

### 删除快照策略 (Delete Snapshot Policy)

**Navigation**: Console > ECS > Snapshots > Automatic Snapshot Policies > Delete Policy

**Prerequisites**:
- 无

**Steps**:

1. Navigate to **Automatic Snapshot Policies** under **Snapshots**

2. Find the policy to delete and click **Delete Policy** in the **Actions** column (button)
   - Element: **Delete Policy** (button) — Actions column

3. In the confirmation message, click **Delete** (button)
   - Element: **Delete** (button) — confirmation message
   - Notes: This action cancels the policy for all disks it was applied to and permanently removes the policy

### 删除快照组 (Delete Snapshot Group)

**Navigation**: Console > ECS > Snapshots > Snapshot-Consistent Groups > Delete

**Prerequisites**:
- 无

**Steps**:

1. In the left navigation panel, click **Snapshots** (menu)

2. Click the **Snapshot-Consistent Groups** tab (tab)
   - Element: **Snapshot-Consistent Groups** (tab) — main content area

3. Find the group to delete and click **Delete** in the **Actions** column (button)
   - Element: **Delete** (button) — Actions column

4. In the confirmation dialog, click **Delete** (button)
   - Element: **Delete** (button) — confirmation dialog

## 常见问题

Q: Where can I find the list of all my automatic snapshot policies?
A: Go to Console > ECS > Snapshots, then click the "Automatic Snapshot Policies" tab to view all policies.

Q: What happens if I delete a snapshot policy?
A: Deleting a snapshot policy permanently removes it and automatically cancels it from all disks that were using it. Existing snapshots are not deleted, but no new ones will be created based on that policy.

Q: Can I apply one snapshot policy to multiple disks at once?
A: Yes. When you click "Apply or Cancel Policy" on a policy, you can select multiple disks in the "Disks Without Policy Applied" tab and click "Apply Policy" to assign the same policy to all selected disks.

Q: Are there any restrictions on the Policy Name field?
A: Yes. The policy name must be 2 to 128 characters long and cannot start with a digit or a special character.

Q: Does changing the retention period affect existing snapshots?
A: No. Changes to the retention period only apply to snapshots created after the modification. Existing snapshots retain their original retention settings.