---
name: rds-identity
description: |
  This guide covers step-by-step console operations for managing ApsaraDB RDS access control using Resource Access Management (RAM). It includes creating RAM users, RAM roles, and custom identity-based policies to enforce least-privilege access. Operations are performed in the Alibaba Cloud RAM and RDS consoles.  
  Trigger: 控制台,console,操作,界面,管理台,dashboard,页面,identity management,RAM,access control,custom policy,identity-based policy,访问控制,身份管理,RAM用户,RAM角色,自定义策略,权限管理,安全访问,MFA,多因素认证,STS token,可信实体,策略文档
---

# ApsaraDB RDS 访问控制 (Access Control) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 通过 RAM 管理 RDS 访问 (Manage RDS Access via RAM) | Console > RAM > Users / Groups / Roles | Alibaba Cloud account with administrative rights | Create RAM users or roles and assign RDS permissions |
| 创建自定义身份策略 (Create Custom Identity Policy) | Console > RAM > Policies > Create Policy | Administrator or policy creation permissions in RAM | Define fine-grained RDS access policies using JSON |

## 操作步骤

### 通过 RAM 管理 RDS 访问 (Manage RDS Access via RAM)

**Navigation**: Console > RAM > Users, Console > RAM > Groups, Console > RAM > Roles

**Prerequisites**:
- Alibaba Cloud account with administrative rights
- Existing VPC or network configuration (if needed for RDS access)
- Corporate identity provider (for SSO integration)

**Steps**:

1. Navigate to the RAM console  
   - Element: **RAM** (link) — left navigation panel

2. Click on 'Users' to manage RAM users  
   - Element: **Users** (tab) — top navigation bar

3. Click 'Create RAM User' to start user creation  
   - Element: **Create RAM User** (button) — main content area

4. Configure access mode for the user  
   - Element: **Access Mode** (checkbox) — form fields section  
   - Notes: Select one or both options: "Console Access" and/or "Using permanent AccessKey to access"

5. Enable multi-factor authentication (recommended for console users)  
   - Element: **Enable Multi-Factor Authentication** (checkbox) — form fields section  
   - Notes: This adds an extra verification step during login

6. Assign RDS permissions via policies  
   - Element: **Add Permissions** (button) — main content area  
   - Notes: Use system policies (e.g., AliyunRDSFullAccess) or attach custom policies

7. To create a RAM role for application access, switch to the Roles tab  
   - Element: **Roles** (tab) — top navigation bar

8. Click 'Create RAM Role'  
   - Element: **Create RAM Role** (button) — main content area

9. Specify the trusted entity that can assume this role  
   - Element: **Trusted Entity** (dropdown) — form fields section  
   - Notes: Options include "ECS Instance", "Service Account", "Another Alibaba Cloud Account", or "Application"

10. Set the maximum session duration for temporary STS tokens  
    - Element: **Maximum Session Duration** (dropdown) — form fields section  
    - Notes: Choose an appropriate duration (e.g., 1 hour) to minimize security risk

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| User Name | text_input | Yes | — | Unique identifier for the RAM user |
| Display Name | text_input | No | — | Human-readable name for the user |
| Access Mode | checkbox | Yes | Console Access, Using permanent AccessKey to access | Choose how the user will authenticate |
| Multi-Factor Authentication | checkbox | No | — | Enables an additional verification step for console login |
| Trusted Entity | dropdown | Yes | ECS Instance, Service Account, Another Alibaba Cloud Account, Application | Specifies which entity is allowed to assume this RAM role |
| Maximum Session Duration | dropdown | Yes | 1 hour, 2 hours, 4 hours, 6 hours, 8 hours, 12 hours, 24 hours | Sets the validity period of temporary STS tokens |

### 创建自定义身份策略 (Create Custom Identity Policy)

**Navigation**: Console > RAM > Policies > Create Policy

**Prerequisites**:
- An Alibaba Cloud account with RAM access
- Administrator or policy creation permissions in RAM

**Steps**:

1. Navigate to the RAM console  
   - Element: **RAM** (link) — left navigation panel

2. Click on 'Policies' in the top navigation bar  
   - Element: **Policies** (tab) — top navigation bar

3. Click 'Create Policy' in the top-right corner  
   - Element: **Create Policy** (button) — top-right corner of the Policies page

4. Select 'Custom Policy' as the policy type  
   - Element: **Policy Type** (radio) — main content area  
   - Notes: System Policy is not suitable for fine-grained RDS control

5. Enter a unique name and optional description  
   - Element: **Policy Name** (text_input) — form fields section  
   - Notes: The name must be unique within your account

6. Paste a valid JSON policy document that defines RDS permissions  
   - Element: **Policy Document** (text_input) — form fields section  
   - Notes: Ensure the JSON includes correct action names (e.g., rds:DescribeDBInstances) and resource ARNs

7. Click 'Confirm' to save the policy  
   - Element: **Confirm** (button) — bottom of the form  
   - Notes: After creation, you can attach this policy to RAM users or roles

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Policy Name | text_input | Yes | — | A unique identifier for the policy within your RAM account |
| Description | text_input | No | — | Optional field to describe the purpose of the policy |
| Policy Type | radio | Yes | System Policy, Custom Policy | Select 'Custom Policy' to define permissions using JSON syntax |
| Policy Document | text_input | Yes | — | The JSON-formatted policy statement that defines allowed actions and resources |

## 常见问题

Q: Where do I find the RAM console to manage RDS access?
A: Go to the Alibaba Cloud console homepage, then click **RAM** in the left navigation panel. This opens the Resource Access Management console where you can manage users, roles, and policies.

Q: Can I modify a RAM user's access mode after creation?
A: Yes. After creating a RAM user, you can edit their access settings by navigating to the user details page and clicking **Modify Logon Settings** or **Create AccessKey** as needed.

Q: What happens if I leave the Policy Document field empty when creating a custom policy?
A: The policy creation will fail. The **Policy Document** field is required for custom policies and must contain valid JSON that conforms to RAM policy syntax.

Q: Do I need to enable MFA for RAM users that only use AccessKeys?
A: No. Multi-Factor Authentication only applies to users with **Console Access** enabled. Users that authenticate solely via AccessKey do not use MFA.

Q: Can I attach a custom RDS policy to a RAM role used by an ECS instance?
A: Yes. After creating the custom policy, go to the RAM role detail page, click **Add Permissions**, and select your custom policy. Ensure the role’s **Trusted Entity** includes "ECS Instance".