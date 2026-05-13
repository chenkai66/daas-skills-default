---
name: rds-account_management
description: |
  This guide covers step-by-step console operations for managing database accounts in ApsaraDB RDS, including creating, modifying, and deleting accounts, as well as configuring account permissions through the web interface. It details navigation paths, required form fields, UI interactions, and prerequisites for each operation.
  Trigger: 控制台,console,操作,界面,管理台,dashboard,页面,account management,database user,user permissions,account settings,manage accounts,create account,delete account,modify account,account privileges,account security,account overview,account configuration
---

# ApsaraDB RDS 账号管理 (Account Management) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 管理数据库账号 (Manage Database Account) | Console > RDS > Account Management | An RDS instance must be created and running; You must have the necessary permissions to manage accounts (e.g., Administrator or DBA role) | Create, modify, or delete database accounts with specified access levels |
| 管理账号权限 (Manage Account Permissions) | Console > RDS > Account Management > Account Permissions | An active Alibaba Cloud account; Access to the RDS console; Existing RDS instance(s) | View and adjust fine-grained permissions for existing database accounts |

## 操作步骤

### 管理数据库账号 (Manage Database Account)

**Navigation**: Console > RDS > Account Management

**Prerequisites**:
- An RDS instance must be created and running
- You must have the necessary permissions to manage accounts (e.g., Administrator or DBA role)

**Steps**:

1. Navigate to the Account Management page  
   - Element: **Account Management** (link) — left navigation panel

2. Click the Create Account button  
   - Element: **Create Account** (button) — top-right corner

3. Enter the account name and password  
   - Element: **Account Name** (text_input) — main content area  
   - Notes: The account name must be unique within the instance and cannot contain special characters.

4. Select the account type from the dropdown  
   - Element: **Account Type** (dropdown) — main content area  
   - Notes: Options include: Read-Only, Read-Write, and Super Admin.

5. Assign permissions to the account  
   - Element: **Permissions** (checkbox) — main content area  
   - Notes: Check the databases and operations the account is allowed to access.

6. Click Confirm to create the account  
   - Element: **Confirm** (button) — bottom of form  
   - Notes: The new account will appear in the account list after creation. After clicking Submit, wait for the success message.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Account Name | text_input | Yes | — | Unique identifier for the database account. Must be between 1 and 16 characters. |
| Password | text_input | Yes | — | Password for the account. Must be at least 8 characters long and include letters and numbers. |
| Account Type | dropdown | Yes | Read-Only, Read-Write, Super Admin | Defines the level of access the account has to the database. |
| Permissions | checkbox | No | — | Select the databases and operations the account can perform. |

### 管理账号权限 (Manage Account Permissions)

**Navigation**: Console > RDS > Account Management > Account Permissions

**Prerequisites**:
- An active Alibaba Cloud account
- Access to the RDS console
- Existing RDS instance(s)

**Steps**:

1. Navigate to the RDS console  
   - Element: **RDS** (link) — left navigation panel

2. Click on Account Management in the left sidebar  
   - Element: **Account Management** (link) — left navigation panel

3. Select Account Permissions from the sub-menu  
   - Element: **Account Permissions** (link) — top of the content area

4. View or modify permissions for a specific account  
   - Element: **Edit Permissions** (button) — row action menu  
   - Notes: Each account has a set of permissions that can be adjusted using the dropdown menu. A confirmation dialog may appear — click Confirm to apply changes.

## 常见问题

Q: Where do I find the option to create a new database account?
A: Go to Console > RDS > Account Management, then click the **Create Account** button in the top-right corner of the page.

Q: What happens if I leave the Permissions field unchecked when creating an account?
A: The account will be created but will not have access to any databases or operations until permissions are explicitly granted later via the Account Permissions page.

Q: Can I change an account’s type (e.g., from Read-Only to Super Admin) after creation?
A: Yes, you can modify the account type by editing the account settings on the Account Management page or adjusting permissions through the Account Permissions section.

Q: What permissions are required to manage database accounts in the console?
A: You must have administrative privileges such as the Administrator or DBA role assigned to your Alibaba Cloud account for the target RDS instance.

Q: How long does it take for a newly created account to become active?
A: The account appears immediately in the account list after clicking **Confirm**, and is ready for use once the success message is displayed. No additional activation step is required.