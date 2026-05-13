---
name: idaas-identity_management
description: |
  This guide covers step-by-step console operations for IDaaS 身份管理 (Identity Management), including managing RAM users, configuring authentication methods, creating and managing applications, handling account lifecycle, batch importing/exporting accounts via CSV/XLS, setting up SMS gateway, managing federated credentials, application roles, client secrets, and auditing user operations. It also includes organization management, social logon configuration, node events, third-party interaction flows, and administrator assignment.
  Trigger: 控制台,console,操作,CSV,CSV import,OU,account,account management,account settings,batch export,batch import,brand,bulk upload,cloud account,create account,dashboard,data import,file import,file upload,group,hierarchy,identity,import files,management,modify account,organization,profile,role,structure,user,user account,修改账号,创建账号,如何,批量导入,批量导出,指南,控制台,操作,教程,文件导入,步骤,用户账号,界面,管理台,账号管理,账号设置,页面
---

# IDaaS 身份管理 (Identity Management) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前置条件 | 说明 |
|------|-----------|---------|------|
| 管理RAM用户 (Manage RAM User) | Console > RAM > Users > Create User | Alibaba Cloud account with administrator permissions | Create and configure RAM users with access methods and permissions |
| 管理身份权限 (Manage Identity Permissions) | Console > IDaaS > Identity Management > Policies | User must have administrative privileges | Configure identity-based and system policies for access control |
| 密码注册/登录 (Password Registration/Logon) | Console > IDaaS > Identity Management > Account Registration & Logon | SMS gateway configured in IDaaS | Set up password-based registration and login with security measures |
| 配置认证方式 (Configure Authentication Method) | Console > Identity & Access Management > Authentication Methods | Admin privileges to configure authentication settings | Enable and configure various authentication methods like SSO and MFA |
| 批量导入导出账号 (Batch Import/Export) | Console > IDaaS > Account Management > Batch Import/Export | Accounts prepared in CSV or XLS format | Import or export up to 5,000 accounts using file uploads |
| 创建应用 (Create Application) | 控制台 > IDaaS > 应用管理 > 创建应用 | 已登录IDaaS控制台 | Create new applications with specified types and configurations |
| 管理账号生命周期 (Manage Account Lifecycle) | Console > CIAM > Account Management > Create Account | Administrator account with sufficient permissions | Handle full lifecycle from creation to permanent deletion of accounts |
| 配置短信网关 (Configure SMS Gateway) | Console > CIAM > Manage > Branding > Gateway Service | None | Set up custom SMS gateway for verification and notifications |
| 添加管理员 (Add Administrator) | Console > Settings > Other Settings > Add Administrator | RAM user has AliyunYundunIdaasFullAccess permission | Assign system administrator roles to RAM users |
| 审计用户操作 (Audit User Operations) | Console > IDaaS CIAM > Log Audit | IDaaS CIAM service activated | View and filter logs of user and administrator operations |

## 操作步骤

### 管理RAM用户 (Manage RAM User)

**Navigation**: Console > RAM > Users > Create User

**Prerequisites**:
- Alibaba Cloud account with administrator permissions
- Understanding of basic RAM concepts

**Steps**:

1. Click **Create User** (button) — top-right corner
   - Notes: Ensure you are logged in with an admin account.

2. Enter username in **Username** (text_input) — main content area
   - Notes: Choose between Console Access and OpenAPI Access in the **Access Method** (radio) field.

3. Enable multi-factor authentication by checking **Enable MFA** (checkbox) — security settings section
   - Notes: Recommended for enhanced security.

4. Assign permissions by clicking **Add Permissions** (button) — permissions tab
   - Notes: Select policies that grant only necessary permissions based on least privilege principle.

5. Add user to a group using **Add to Group** (dropdown) — group management section
   - Notes: Use existing groups or create new ones for role-based access.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Username | text_input | Yes | — | Unique identifier for the RAM user |
| Access Method | radio | Yes | Console Access, OpenAPI Access | Specifies how the user will access Alibaba Cloud resources |
| Enable MFA | checkbox | No | — | Enables multi-factor authentication for console login |
| Permissions | dropdown | Yes | Administrator Access, ReadOnlyAccess, Custom Policy | Assigns predefined or custom policies to the user |
| Group | dropdown | No | — | Adds the user to a RAM user group for centralized permission management |

### 管理身份权限 (Manage Identity Permissions)

**Navigation**: Console > IDaaS > Identity Management > Policies

**Prerequisites**:
- User must have administrative privileges
- Identity provider configured

**Steps**:

1. Click **Policies** (menu) — left navigation panel

2. Click **Create Policy** (button) — top-right corner
   - Notes: The button is only visible to users with admin privileges.

3. Enter a unique name in **Policy Name** (text_input) — main content area
   - Notes: Policy names must be unique within the account.

4. Select policy type from **Policy Type** (dropdown) — main content area
   - Notes: Options include 'Custom', 'System', and 'Template'.

5. Define permissions in the **Policy Editor** (textarea) — main content area
   - Notes: Each statement can specify actions, resources, and conditions.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Policy Name | text_input | Yes | — | A unique name for the identity-based policy |
| Policy Type | dropdown | Yes | Custom, System, Template | Determines whether the policy is user-defined or predefined |
| Description | text_input | No | — | Optional description to explain the purpose of the policy |

### 密码注册/登录 (Password Registration/Logon)

**Navigation**: Console > IDaaS > Identity Management > Account Registration & Logon

**Prerequisites**:
- Short Message Service (SMS) gateway configured in IDaaS
- Cloud Communication service activated
- Verified phone number available for registration

**Steps**:

1. Navigate to **Identity Management** (menu) — left navigation panel

2. Click **Account Registration & Logon** (link) — main content area

3. Configure SMS gateway by clicking **Configure SMS Gateway** (button) — top-right corner
   - Notes: Requires activation of Cloud Communication service and completion within 5 minutes.

4. Review required registration info under **Required Registration Information** (tab) — main content area
   - Notes: Phone number must be verified during registration.

5. Enable Captcha protection via **Enable Captcha Protection** (toggle) — Security Settings section
   - Notes: Default: Enabled after 2 failed attempts within 3 minutes.

6. Enable two-factor authentication by checking **Enable Two-Factor Authentication** (checkbox) — Authentication Methods section
   - Notes: Uses text message Captcha for additional verification.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Account Identity Type | radio | Yes | Username, Email Address, Phone Number | Select the identity type used for registration and login |
| Password Policy | dropdown | Yes | Standard, Strict, Custom | Define minimum length, character requirements, and expiration rules |
| SMS Verification | checkbox | Yes | — | Enables SMS-based verification for phone number registration |

### 配置认证方式 (Configure Authentication Method)

**Navigation**: Console > Identity & Access Management > Authentication Methods

**Prerequisites**:
- An active IDaaS account
- Admin privileges to configure authentication settings
- A configured identity provider (IdP) if using SSO

**Steps**:

1. Navigate to **Authentication Methods** (link) — left navigation panel

2. Click **Add Authentication Method** (button) — top-right corner

3. Select authentication type from **Authentication Type** (dropdown) — form field section
   - Notes: Available options include: Password, SSO, MFA, OAuth2.0

4. Configure settings under **Configure Settings** (tab) — main content area
   - Notes: For SSO, upload IdP metadata or enter issuer URL; for MFA, enable SMS or TOTP.

5. Click **Save** (button) — bottom of form
   - Notes: Changes take effect immediately after saving.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Authentication Type | dropdown | Yes | Password, SSO, MFA, OAuth2.0 | Choose the type of authentication method to configure |
| Enable Multi-Factor Authentication | toggle | No | — | Turn on MFA for additional security during login |
| IdP Metadata File | text_input | No | — | Upload the XML file containing identity provider metadata for SSO setup |
| Issuer URL | text_input | No | — | Enter the issuer URL of the identity provider when not using metadata file |

### 批量导入导出账号 (Batch Import/Export)

**Navigation**: Console > IDaaS > Account Management > Batch Import/Export

**Prerequisites**:
- Accounts must be prepared in CSV or XLS format
- Unique identifiers for existing accounts must be available for updates
- Password policy configuration must be defined before import

**Steps**:

1. Navigate to **Account Management** (menu) — left navigation panel

2. Click **Batch Import/Export** (button) — main content area

3. Upload file using **Upload File** (button) — top-right corner
   - Notes: File size must not exceed 10 MB; supported formats: .csv, .xls, .xlsx

4. Select operation type from **Operation Type** (dropdown) — form field area
   - Notes: If updating, ensure unique identifiers are included in the file.

5. Configure initial password policy via **Initial Password Policy** (dropdown) — form field area
   - Notes: Options include 'Allow user to set password on first login', 'Set default password'

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Upload File | text_input | Yes | — | Upload a CSV or XLS file with account information |
| Operation Type | dropdown | Yes | Import New Accounts, Update Existing Accounts | Choose whether to create new accounts or update existing ones |
| Initial Password Policy | dropdown | No | Allow user to set password on first login, Set default password, Require password reset on first login | Defines how users will handle their initial password after import |

### 创建应用 (Create Application)

**Navigation**: 控制台 > IDaaS > 应用管理 > 创建应用

**Prerequisites**:
- 已登录IDaaS控制台
- 拥有创建应用的权限

**Steps**:

1. Click **创建应用** (button) — 应用管理页面顶部

2. Enter application name in **应用名称** (text_input) — 表单主区域
   - Notes: 应用名称需唯一且不超过64个字符

3. Select application type from **应用类型** (dropdown) — 表单中部
   - Notes: 支持Web应用、移动应用、API应用等类型

4. Click **保存** (button) — 表单底部
   - Notes: 创建成功后将跳转至应用详情页

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| 应用名称 | text_input | Yes | — | 用于标识应用的唯一名称 |
| 应用类型 | dropdown | Yes | Web应用, 移动应用, API应用 | 定义应用的接入方式和认证流程 |
| 描述 | text_input | No | — | 可选的应用说明信息 |

### 管理账号生命周期 (Manage Account Lifecycle)

**Navigation**: Console > CIAM > Account Management > Create Account

**Prerequisites**:
- Administrator account with sufficient permissions
- Account format template downloaded for Excel import
- Correct field types ensured in Excel file
- No modification of extension fields during import

**Steps**:

1. Log on using **Log on** (button) — top-right corner

2. Navigate to **Account** (menu) — left navigation panel

3. Select **Account Management** (menu) — left navigation panel

4. Click **Create Account** (button) — main content area

5. Fill in required fields like **Username** (text_input) — form fields
   - Notes: Username cannot start with special characters and must be 4+ characters long; password must meet strength requirements.

6. Upload Excel file via **Upload File** (button) — file upload section
   - Notes: Ensure no extension fields are modified after template download.

7. Confirm and click **Import File** (button) — file upload section

8. Search accounts using **Search bar** (text_input) — top of account list

9. Toggle **Enable Status** (toggle) — Enable Status column

10. Click **Archive** (button) — Operation column
    - Notes: Archived accounts retain basic properties but release unique resources.

11. Go to Archived Accounts and click **Physical Delete** (button) — Archived Accounts tab
    - Notes: After physical deletion, the account cannot be recovered.

12. Click **Recover** (button) — Archived Accounts tab

13. Click **Edit** (button) — Operation column

14. Click **Reset Password** (button) — Operation column
    - Notes: Password reset can be sent via email or phone number.

15. Click **Account Details** (button) — Operation column

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Parent | dropdown | No | — | Confirm the parent node to which the account belongs |
| Phone number | text_input | No | — | Add an associated phone number for the account |
| Username | text_input | No | — | Set the login name; min 4 chars, allowed: letters, numbers, -, _, . |
| Password | text_input | Yes | — | Must include uppercase, lowercase, numbers, special chars; min 6 chars |
| Nickname | text_input | No | — | Display name; length limited to 2-18 characters |
| Email | text_input | No | — | Associated email address for login or recovery |

### 配置短信网关 (Configure SMS Gateway)

**Navigation**: Console > CIAM > Manage > Branding > Gateway Service

**Prerequisites**:
- None

**Steps**:

1. Log on and select instance using **Manage** (button) — Actions column

2. Click **Branding** (menu) — left menu bar

3. Select SMS provider tab like **China Mobile** (tab) — service provider tab section

4. Fill in required parameters in the form fields
   - Notes: Includes fields like Gateway name, SMS URL, API account, API password, etc.

5. Click **Save** (button) — bottom of form

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Gateway name | text_input | No | — | Enter a custom SMS gateway name |
| Gateway number | text_input | No | / | Enter the SMS gateway number (optional) |
| SMS URL | text_input | Yes | https:/*********/msg/send | API address provided by the SMS service provider |
| API account | text_input | Yes | IDaaS_SSO | Account ID provided by the SMS service provider |
| API password | text_input | Yes | ******** | Account password provided by the SMS service provider |
| SMS title | text_input | No | 【Cloud IDaaS Platform】 | The signature displayed before SMS content |
| API extension field | text_input | No | / | Additional parameters as required by provider |
| Gateway description | text_input | No | / | Description for the SMS gateway |
| Enable SMS gateway | checkbox | No | — | Enable this SMS gateway |
| Test SMS content | text_input | No | / | Content for test SMS |
| Send test message | text_input | No | / | Phone number for testing |

### 添加管理员 (Add Administrator)

**Navigation**: Console > Settings > Other Settings > Add Administrator

**Prerequisites**:
- Alibaba Cloud RAM user account
- RAM user has the AliyunYundunIdaasFullAccess permission
- UID of the RAM user must be attached to CIAM

**Steps**:

1. Log on to **IDaaS Management Console** (link) — top navigation

2. Click **Settings** (menu) — left navigation panel

3. Click **Other Settings** (menu) — left navigation panel

4. Click **Add Administrator** (menu) — left navigation panel
   - Notes: Screenshot shows role selection options.

5. Select role from **Authorization Role** (dropdown) — main content area
   - Notes: The role determines the level of access and permissions.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Authorization Role | dropdown | Yes | Super Administrator, Security Administrator, User Administrator, Application Administrator, Audit Administrator, Custom Role | Specifies the set of permissions assigned to the administrator |

### 审计用户操作 (Audit User Operations)

**Navigation**: Console > IDaaS CIAM > Log Audit

**Prerequisites**:
- IDaaS CIAM service activated
- User or administrator account with appropriate permissions

**Steps**:

1. Navigate to **Log Audit** (link) — left navigation panel

2. View events under **Operation Events** (tab) — main content area

3. Filter logs using **Filter** (dropdown) — top-right corner
   - Notes: Supports multi-dimensional queries including time range, user identity, and operation category

## 常见问题

Q: Where can I find the option to enable multi-factor authentication for a user?
A: In the RAM console, when creating or editing a user, look for the "Enable MFA" checkbox in the security settings section. For existing users, go to Users > [User] > Security Settings.

Q: What file formats are supported for batch account import?
A: The system supports CSV, XLS, and XLSX files. The file size must not exceed 10 MB, and you can import up to 5,000 accounts at a time.

Q: Can I modify an application's redirect URI after creation?
A: Yes. Navigate to Console > IDaaS > Applications, select your application, click "Edit Basic Information", and update the "Redirect URI" field in the form.

Q: How do I associate an existing user account with an organization?
A: Go to Console > IDaaS > Organization Management, open the account details panel for the user, and click the "Associate with Organization" button to select from available organizations.

Q: What happens if I leave the "Group" field empty when creating a RAM user?
A: The user will be created without membership in any RAM user group. You can add them to a group later through the user details page or manage groups separately for batch permission assignment.