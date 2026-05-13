---
name: terraform-iam
description: |
  This guide covers step-by-step console operations for managing identity and access in Alibaba Cloud using Terraform, including creating RAM roles, RAM users and groups, Cloud SSO users, permission templates, secure accounts, and AccessKey pair management. It provides navigation paths, prerequisites, UI element references, and form details for browser-based or Playwright automation workflows.
  Trigger: Cloud SSO, RAM, access control, access management, console, create_new_account, dashboard, group, identity, integration, manage_accesskey_pairs, permission, permission template, role, user, 控制台, 操作, 界面, 管理台, 页面
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [管理身份与访问权限（RAM、SSO、DMS）](../../intent/terraform-manage-access/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# Terraform 身份和访问管理 (Identity and Access Management) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 创建 RAM 角色 (Create RAM Role) | Resource Access Management (RAM) > Roles | Use a RAM user with minimum required permissions; Have the necessary access policy configured | Create and authorize a RAM role via Terraform and verify in console |
| 创建 RAM 用户和用户组 (Create RAM User and User Group) | Identities > Users / Groups | A RAM user with minimum required permissions; Terraform set up using Terraform Explorer, Cloud Shell, or local installation | Create a RAM user and group using Terraform and confirm in RAM console |
| 创建权限模板 (Create Permission Template) | Console > DMS > Security and Specifications (DBS) > Permission Center > Permission Templates | An Alibaba Cloud account with full permissions on all resources; A RAM user with the AliyunDMSFullAccess permission; Terraform version 0.12.28 or later | Navigate to DMS to access permission template configuration page |
| 创建 Cloud SSO 用户 (Create Cloud SSO User) | Console > CloudSSO > Users | Use a RAM user with the AliyunCloudSSOFullAccess permission; Prepare a Terraform runtime environment (Explorer, Cloud Shell, or local installation) | Create a Cloud SSO user via Terraform and validate result |
| 管理AccessKey对 (Manage AccessKey Pairs) | Console > Resource Management > Resource Directory | An Alibaba Cloud account with appropriate permissions; Terraform installed and configured; Basic understanding of cloud resource management | Set up roles in multi-account automation scenarios to avoid permanent AccessKey usage |
| 创建安全账号 (Create Secure Accounts) | Console > Cloud Governance Center > Account Factory | Enterprise-verified account; Terraform installed; Access to Jenkins or other pipeline tools | Create new secure and compliant cloud accounts using the Account Factory |

## 操作步骤

### 创建 RAM 角色 (Create RAM Role)

**Navigation**: Resource Access Management (RAM) > Roles

**Prerequisites**:
- Use a RAM user with minimum required permissions
- Have the necessary access policy configured

**Steps**:

1. Create a working directory and a configuration file named **main.tf**
   - Element: **main.tf** (text_input) — location: working directory
   - Notes: Copy the provided Terraform code into this file

2. Run the **terraform init** command
   - Element: **terraform init** (button) — location: terminal
   - Notes: Initializes the Terraform environment

3. Run the **terraform apply** command
   - Element: **terraform apply** (button) — location: terminal
   - Notes: Execute the configuration; confirm with 'yes' when prompted

4. Verify the result by running **terraform show**
   - Element: **terraform show** (button) — location: terminal
   - Notes: Displays details of the created RAM role and attached policy

5. Log on to the **Resource Access Management (RAM) console**
   - Element: **Resource Access Management (RAM) console** (link) — location: web browser
   - Notes: Navigate to Policies and Roles pages to confirm the resources appear

### 创建 RAM 用户和用户组 (Create RAM User and User Group)

**Navigation**: Identities > Users / Groups

**Prerequisites**:
- A RAM user with minimum required permissions
- Terraform set up using Terraform Explorer, Cloud Shell, or local installation

**Steps**:

1. Create a working directory and a configuration file named **main.tf**
   - Element: **main.tf** (link) — location: working directory
   - Notes: The file must contain the complete Terraform configuration for user and group creation

2. Run the **terraform init** command
   - Element: **terraform init** (button) — location: terminal/command line
   - Notes: Initializes provider plugins and backend

3. Run the **terraform apply** command
   - Element: **terraform apply** (button) — location: terminal/command line
   - Notes: Applies the configuration to create the RAM user and group

4. Verify the result by checking the **RAM console**
   - Element: **RAM console** (web console) — location: web browser
   - Notes: Navigate to Users and Groups sections to confirm both resources exist and the user is added to the group

### 创建权限模板 (Create Permission Template)

**Navigation**: Console > DMS > Security and Specifications (DBS) > Permission Center > Permission Templates

**Prerequisites**:
- An Alibaba Cloud account with full permissions on all resources
- A RAM user with the AliyunDMSFullAccess permission
- Terraform version 0.12.28 or later

**Steps**:

1. Click **All Features**
   - Element: **All Features** (menu) — location: upper-left corner

2. Select **Security and Specifications (DBS)**
   - Element: **Security and Specifications (DBS)** (menu) — location: left navigation panel

3. Select **Permission Center**
   - Element: **Permission Center** (menu) — location: left navigation panel

4. Select **Permission Templates**
   - Element: **Permission Templates** (menu) — location: left navigation panel
   - Notes: This opens the permission template management page in Data Management (DMS)

### 创建 Cloud SSO 用户 (Create Cloud SSO User)

**Navigation**: Console > CloudSSO > Users

**Prerequisites**:
- Use a RAM user with the AliyunCloudSSOFullAccess permission
- Prepare a Terraform runtime environment (Explorer, Cloud Shell, or local installation)

**Steps**:

1. Create a Terraform working directory and configuration file
   - Element: **main.tf** (link) — location: Working directory
   - Notes: Copy the provided Terraform code into main.tf

2. Run **terraform init** command
   - Element: **terraform init** (button) — location: Terminal
   - Notes: Initialize the Terraform runtime environment

3. Run **terraform apply** command
   - Element: **terraform apply** (button) — location: Terminal
   - Notes: Execute the Terraform configuration to create the CloudSSO user

4. Verify the result using **terraform show** or console
   - Element: **terraform show** (button) — location: Terminal
   - Notes: View the details of created resources; alternatively, check the CloudSSO console

### 管理AccessKey对 (Manage AccessKey Pairs)

**Navigation**: Console > Resource Management > Resource Directory

**Prerequisites**:
- An Alibaba Cloud account with appropriate permissions
- Terraform installed and configured
- Basic understanding of cloud resource management

**Steps**:

1. Create a role in the operations account
   - Element: **Create Role** (button) — location: Resource Management > Roles
   - Notes: Ensure the role has the necessary permissions to call STS

2. Create an automation role in the management account
   - Element: **Create Role** (button) — location: Resource Management > Roles
   - Notes: Configure the trust policy to allow assumption by the operations account

3. Purchase an ECS instance in the operations account
   - Element: **Purchase ECS Instance** (button) — location: ECS Console
   - Notes: Bind the ECS instance to the created role for proper permissions; this avoids storing permanent AccessKey pairs

### 创建安全账号 (Create Secure Accounts)

**Navigation**: Console > Cloud Governance Center > Account Factory

**Prerequisites**:
- Enterprise-verified account
- Terraform installed
- Access to Jenkins or other pipeline tools

**Steps**:

1. Access the **Cloud Governance Center**
   - Element: **Cloud Governance Center** (link) — location: left navigation panel
   - Notes: Requires an enterprise-verified account

2. Navigate to the **Account Factory** section
   - Element: **Account Factory** (tab) — location: main content area
   - Notes: This section allows you to configure account baselines and create new accounts

3. Create a new account
   - Element: **Create New Account** (button) — location: top-right corner
   - Notes: This action initiates the account creation process; a form will appear

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Account Name | text_input | Yes | — | Enter the name for the new account |
| Region | dropdown | Yes | China (Hangzhou), China (Shanghai), China (Beijing), International Regions | Select the region where the new account will be created |
| Baseline Configuration | dropdown | Yes | Default Baseline, Custom Baseline | Choose the baseline configuration to apply to the new account |

## 常见问题

Q: Where can I view the RAM roles created via Terraform?
A: After running terraform apply, log in to the RAM console at https://ram.console.aliyun.com and navigate to Roles. The newly created role should appear in the list.

Q: Do I need to manually add a RAM user to a group after creation via Terraform?
A: No. If your Terraform configuration includes the resource `alicloud_ram_user_group_membership`, the user is automatically added to the group during terraform apply.

Q: Can I modify a permission template after it's created in DMS?
A: Yes. Once created via Terraform or console, you can edit the permission template in the DMS console under Permission Center > Permission Templates.

Q: What permissions does my RAM user need to create Cloud SSO users?
A: Your RAM user must have the **AliyunCloudSSOFullAccess** managed policy attached to perform Cloud SSO operations via Terraform.

Q: Why should I avoid using permanent AccessKey pairs in automation?
A: Permanent AccessKey pairs pose security risks if leaked. Using ECS instance roles with temporary STS tokens (as described in the multi-account automation guide) follows security best practices by eliminating long-term credential storage.