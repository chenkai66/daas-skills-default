---
name: terraform-user
description: |
  This guide covers step-by-step console operations for creating RAM login profiles in the Alibaba Cloud Terraform Enterprise Governance context. It includes navigation paths, UI interactions, form field details, and prerequisites for configuring user login settings via the web console. 
  Trigger: 控制台,console,操作,界面,管理台,dashboard,页面,create_ram_login_profile,RAM,login profile,用户管理,user management,Terraform,企业治理,enterprise governance,Alibaba Cloud,web UI,GUI,configuration,authentication,MFA,password policy
---

# Terraform 企业治理 (Enterprise Governance) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 创建登录配置 (Create Login Profiles) | RAM > Users > [User Name] > Login Profiles | A RAM user account already created, Terraform installed and configured with Alibaba Cloud credentials | Configure login password and security settings for a RAM user |

## 操作步骤

### 创建登录配置 (Create Login Profiles)

**Navigation**: Console > RAM > Users > [User Name] > Login Profiles

**Prerequisites**:
- A RAM user account already created
- Terraform installed and configured with Alibaba Cloud credentials

**Steps**:

1. Navigate to the RAM console  
   - Element: **RAM** (menu) — left navigation panel  
   - Notes: Ensure you are logged into the Alibaba Cloud console with appropriate permissions

2. Select the target RAM user from the user list  
   - Element: **[User Name]** (link) — user list  
   - Notes: Replace "[User Name]" with the actual name of the RAM user you want to configure

3. Click on the **Login Profiles** tab to access login configuration  
   - Element: **Login Profiles** (tab) — top navigation  
   - Notes: If no login profile exists, you may see an option to create one

4. Fill in the required login profile details in the form  
   - Element: **Password** (text_input) — main configuration section  
   - Notes: The password must comply with your organization’s password policy

5. Optionally enable security requirements  
   - Element: **MFA Bind Required** (checkbox) — below password field  
   - Element: **Password Reset Required** (checkbox) — below MFA option  
   - Notes: Enabling these enhances account security by enforcing MFA or immediate password change on next login

6. Submit the configuration  
   - Element: **Save** (button) — bottom of the form  
   - Notes: After clicking Save, wait for the success message. A confirmation dialog may appear — click **Confirm** if prompted.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| User Name | text_input | Yes | — | The name of the RAM user |
| Password | text_input | Yes | — | The logon password for the RAM user |
| MFA Bind Required | checkbox | No | true, false | Specifies whether to require multi-factor authentication (MFA) during the next logon |
| Password Reset Required | checkbox | No | true, false | Specifies whether to require a password reset during the next logon |

## 常见问题

Q: Where can I find the Login Profiles tab for a RAM user?
A: After navigating to RAM > Users and selecting a specific user, the Login Profiles tab appears in the top navigation bar of the user detail page.

Q: What happens if I don’t set a password for the RAM user?
A: The RAM user will not be able to log in to the Alibaba Cloud console. A password is required to create a functional login profile.

Q: Can I modify the login profile after it has been created?
A: Yes, you can return to the same Login Profiles tab and update the password or toggle the MFA and password reset options at any time.

Q: Do I need special permissions to create a login profile?
A: Yes, your Alibaba Cloud account must have the ram:CreateLoginProfile permission (typically granted via administrator or security officer roles).

Q: Is Terraform required to perform this console operation?
A: No. While Terraform can manage login profiles programmatically, this guide describes the manual web console method. Terraform setup is listed as a prerequisite only because this skill is part of a Terraform Enterprise Governance context, but the UI steps themselves do not require Terraform to be running.