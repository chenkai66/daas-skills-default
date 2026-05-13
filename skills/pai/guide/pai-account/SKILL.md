---
name: pai-account
description: |
  This guide explains how to grant required permissions for using Machine Learning Designer in the Platform for AI (PAI) console. It covers navigating the RAM and PAI consoles, creating custom policies for OSS access, and verifying authorization status for dependent cloud services such as OSS, MaxCompute, and Flink. The guide is intended for administrators managing account permissions via the web interface.
  Trigger: 控制台,console,操作,界面,管理台,dashboard,页面,账号管理,account management,permissions,RAM,授权,权限,云产品依赖,Machine Learning Designer,OSS,MaxCompute,Flink,PAI service account,RAM user,authorization,policy,custom policy,cloud dependencies
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [管理平台访问权限](../../intent/pai-manage-permissions/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# Platform for AI (PAI) 安全 (Security) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 授予权限 (Grant Permissions) | Activate and Authorize > All Cloud Product Dependencies | An Alibaba Cloud account (root account), Access to the PAI console and RAM console, A PAI workspace | Grants necessary permissions for Machine Learning Designer by configuring RAM policies and verifying cloud product authorizations |

## 操作步骤

### 授予权限 (Grant Permissions)

**Navigation**: Console > Activate and Authorize > All Cloud Product Dependencies

**Prerequisites**:
- An Alibaba Cloud account (root account)
- Access to the PAI console and RAM console
- A PAI workspace

**Steps**:

1. Log on to the **RAM console**
   - Element: **RAM console** (link) — left navigation pane
   - Notes: Required for granting permissions to RAM users.

2. Navigate to **Permission Management** > **Policies**
   - Element: **Permission Management** (menu) — left navigation pane
   - Notes: Required for creating custom OSS policies.

3. Click **Create Policy**
   - Element: **Create Policy** (button) — Policies page
   - Notes: Required for defining custom access policies.

4. Switch to the **Script Editor** tab and enter the policy document
   - Element: **Script Editor** (tab) — Create Policy page
   - Notes: Required for defining specific OSS access permissions. Use a policy that grants read/write access to the required OSS buckets used by PAI.

5. Click **OK** after entering the policy details
   - Element: **OK** (button) — Create Policy page
   - Notes: Required to finalize the policy creation. Wait for the success confirmation message.

6. Return to the PAI console and navigate to **Activate and Authorize** > **All Cloud Product Dependencies**
   - Element: **Activate and Authorize** (menu) — left navigation pane
   - Notes: This section shows authorization status for dependent services including OSS, MaxCompute, and Flink.

7. Check the authorization status under the **Designer** section
   - Element: **Actions** (column) — Designer section table
   - Notes: If OSS (or other services) shows as unauthorized, click **Authorize** to grant permissions using your RAM user or root account. Ensure the PAI service account has been properly configured.

**Form Fields**: None

## 常见问题

Q: Where can I check if OSS is authorized for Machine Learning Designer?
A: In the PAI console, go to Activate and Authorize > All Cloud Product Dependencies, then look at the Designer section. The Actions column shows whether OSS is authorized.

Q: Do I need to create a custom policy for OSS access?
A: Yes, if your use case requires access to specific OSS buckets not covered by default policies. You must create a custom RAM policy via the Script Editor in the RAM console.

Q: Can I use a RAM user to perform these operations?
A: Only if the RAM user has administrative permissions for RAM and PAI. Otherwise, you must use the Alibaba Cloud root account to grant initial permissions.

Q: What cloud services require authorization for Machine Learning Designer?
A: At minimum, OSS, MaxCompute, and Flink must be authorized. Additional services may be required depending on your workflow components.

Q: What happens if I skip the authorization step?
A: Machine Learning Designer may fail to read data from OSS, execute jobs on MaxCompute, or run real-time pipelines on Flink, resulting in runtime errors.