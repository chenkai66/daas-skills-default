---
name: idaas-ciam_setup
description: |
  This guide covers step-by-step console operations for initializing and configuring Alibaba Cloud IDaaS Customer Identity & Access Management (CIAM), including creating a CIAM instance, configuring RAM user access, creating applications, setting login methods, and managing user accounts.
  Trigger: 控制台, console, 操作, 界面, 管理台, dashboard, 页面, CIAM, access, application, quick start, IDaaS, instance setup, user management, logon configuration, SSO, administrator account, RAM user, application creation, login method, registration settings
---

# IDaaS CIAM 初始化与配置 (CIAM Setup) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 创建CIAM实例 (Create CIAM Instance) | Console > IDaaS > CIAM Instance List > Purchase Instance | Alibaba Cloud account, RAM user with appropriate permissions, Region and specifications selected | Set up a new CIAM instance with initial configuration. |
| 配置RAM用户访问 (Configure RAM User Access) | Console > IDaaS > CIAM Instance List > [Instance ID] > Settings > Other Settings > Administrator account | CIAM instance created, RAM user exists | Grant a RAM user administrative access to the CIAM console. |
| 创建应用 (Create Application) | Console > IDaaS > CIAM Instance List > [Instance ID] > Application > Application Management | CIAM instance active, administrator access configured | Create and configure an application integrated with CIAM. |
| 设置登录方式 (Set Login Methods) | Console > IDaaS > CIAM Instance List > [Instance ID] > Application > Application Management > [Application] > Configure > Registration And Logon Settings | Application created | Configure the primary login method for end users. |
| 管理用户账号 (Manage User Accounts) | Console > IDaaS > CIAM Instance List > [Instance ID] > User Management | CIAM instance active, application configured | Perform basic user account operations such as viewing or managing registered users. |

## 操作步骤

### 创建CIAM实例 (Create CIAM Instance)

**Navigation**: Console > IDaaS > CIAM Instance List > Purchase Instance

**Prerequisites**:
- Alibaba Cloud account
- RAM user with appropriate permissions
- Region and specifications selected for the instance

**Steps**:

1. Log on to the CIAM console and click **Purchase Instance**  
   - Element: **Purchase Instance** (button) — top of the page

2. Select region and specifications, then click **Buy Now**  
   - Element: **Buy Now** (button) — bottom of the pricing page

3. Return to the console to view the purchased instance  
   - Notes: The instance should now appear in the instance list.

### 配置RAM用户访问 (Configure RAM User Access)

**Navigation**: Console > IDaaS > CIAM Instance List > [Instance ID] > Settings > Other Settings > Administrator account

**Prerequisites**:
- CIAM instance created
- RAM user exists

**Steps**:

1. Log on to the RAM console and select the target RAM user  
   - Element: **RAM console** (link) — top navigation

2. Ensure the RAM user has **AliyunYundunIdaasFullAccess** permission  
   - Element: **AliyunYundunIdaasFullAccess** (checkbox) — permissions section  
   - Notes: This is required for accessing the IDaaS console.

3. Log on to the CIAM console using your Alibaba Cloud account and click the **Instance ID**  
   - Element: **Instance ID** (link) — instance list

4. Click **Settings** > **Other Settings** > **Administrator account** > **Add administrator**  
   - Element: **Add administrator** (button) — Administrator account section  
   - Notes: This step grants the RAM user access to the console.

5. Enter **Account name**, **RAM sub-account**, **External ID**, and **Authorized role**  
   - Element: form fields (text_input / dropdown) — form section  
   - Notes: These are required fields for adding an administrator.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Account name | text_input | Yes | — | The unique name for the administrator account. |
| RAM sub-account | text_input | Yes | — | The RAM user's account ID or name. |
| External ID | text_input | Yes | — | A unique identifier used to link the RAM user to the IDaaS instance. |
| Authorized role | dropdown | Yes | AliyunYundunIdaasFullAccess | The IAM role assigned to the RAM user for access control. |

### 创建应用 (Create Application)

**Navigation**: Console > IDaaS > CIAM Instance List > [Instance ID] > Application > Application Management

**Prerequisites**:
- CIAM instance active
- Administrator access configured

**Steps**:

1. Click **Application** > **Application Management** > **Add an application**  
   - Element: **Add an application** (button) — Application Management section

2. Set **Icon**, **Application Name**, **Application Type**, and **SSO Protocol**  
   - Element: form fields (text_input / dropdown) — application creation form  
   - Notes: Application Type should be Website for management purposes.

3. On the Application Management page, select the application and click **Configure**  
   - Element: **Configure** (button) — Actions column

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Icon | text_input | No | — | Upload or enter a custom icon for the application. |
| Application Name | text_input | Yes | — | The name of the application being created. |
| Application Type | dropdown | Yes | Website, Mobile App, Miniapp | Specifies the type of application being integrated. |
| SSO Protocol | dropdown | Yes | SAML 2.0, OAuth 2.0, OpenID Connect | The single sign-on protocol used for authentication. |

### 设置登录方式 (Set Login Methods)

**Navigation**: Console > IDaaS > CIAM Instance List > [Instance ID] > Application > Application Management > [Application] > Configure > Registration And Logon Settings

**Prerequisites**:
- Application created

**Steps**:

1. On the application configuration page, click the **Registration And Logon Settings** tab  
   - Element: **Registration And Logon Settings** (tab) — top of the settings page

2. Set the **Primary Logon Method** (e.g., Phone Code or Password-based Logon)  
   - Element: **Primary Logon Method** (dropdown) — settings form  
   - Notes: This determines the default login method shown on the login page.

### 管理用户账号 (Manage User Accounts)

**Navigation**: Console > IDaaS > CIAM Instance List > [Instance ID] > User Management

**Prerequisites**:
- CIAM instance active
- Application configured

**Steps**:

1. Navigate to **User Management** under the CIAM instance  
   - Element: **User Management** (link) — left navigation panel

2. View, search, or manage registered user accounts in the table  
   - Element: user table (table_row) — main content area  
   - Notes: Actions may include resetting passwords or disabling accounts depending on permissions.

## 常见问题

Q: Where do I find the CIAM console?
A: The CIAM console is accessible at https://yundun.console.aliyun.com/. Navigate to IDaaS > CIAM Instance List.

Q: What permissions does a RAM user need to access the CIAM console?
A: The RAM user must be granted the **AliyunYundunIdaasFullAccess** policy. Additionally, they must be added as an administrator in the CIAM instance with a valid External ID and role assignment.

Q: Can I change the SSO Protocol after creating an application?
A: Yes, you can modify the SSO Protocol by going to Application Management, selecting the application, clicking **Configure**, and updating the protocol in the application settings.

Q: What happens if I leave the Icon field empty when creating an application?
A: The application will use a default placeholder icon. You can upload a custom icon later in the application configuration.

Q: Is it possible to support multiple login methods for users?
A: Yes, while you set a **Primary Logon Method**, additional methods (e.g., email, social login) can be enabled in the **Registration And Logon Settings** tab under secondary options, depending on your CIAM plan and configuration.