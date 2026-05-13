---
name: idaas-application_management
description: |
  This guide covers step-by-step console operations for managing applications in the IDaaS (Identity as a Service) platform, including creating applications, configuring basic and advanced settings, onboarding new apps via standard protocols or marketplace templates, and integrating self-developed or enterprise applications with SSO. It supports operations for Web, mobile, and API applications using protocols like OIDC, SAML 2.0, and OAuth 2.0. The guide includes navigation paths, UI element identification for automation, form field specifications, and common troubleshooting tips.
  Trigger: 控制台,console,操作,应用管理,application management,app setup,SSO setup,SAML setup,OIDC setup,SCIM setup,API integration,JWT validation,Java Spring Boot,app onboarding,configuration,settings,dashboard,界面,管理台,页面,application configuration,application lifecycle,developer guide,integration guide,onboard app
---

# IDaaS 应用管理 (Application Management) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 创建应用 (Create Application) | 控制台 > IDaaS > 应用管理 > 创建应用 | 已登录IDaaS控制台, 拥有创建应用的权限 | Create a new application with name, type, and description |
| 管理应用基本信息 (Manage Basic Application Information) | Console > IDaaS > Applications > Manage Basic Information | User must have administrative privileges in IDaaS, An application must already be created before managing its information | Update application name, description, redirect URI, and activation status |
| 配置应用高级设置 (Configure Advanced Application Settings) | Console > IDaaS > Applications > Advanced Configuration | Application already created in IDaaS, Admin or application owner role permissions, Access to the application's configuration dashboard | Configure custom integration endpoints, authentication methods, and SSO overrides |
| 应用接入 (Application Onboarding) | Console > IDaaS > Applications > Onboard Application | An active IDaaS instance, Administrative access to the IDaaS console, Application details (e.g., URL, protocol type) | Onboard applications via Application Marketplace, Standard protocols, Custom applications, or Legacy compatibility |
| 配置常用应用 (Configure Common Application) | Console > IDaaS > Application Integration > Configure Common Applications | An active IDaaS account with admin privileges, Access to the application's API or configuration interface, Basic understanding of SAML/OAuth protocols | Set up pre-integrated SaaS apps like Salesforce, Slack, Office 365 using SAML 2.0 or OAuth 2.0 |
| 集成SSO应用 (Integrate SSO Application) | Console > IDaaS > Applications > Add Application | Understanding of connecting self-developed applications to IDaaS for SSO, Application created in IDaaS with client_id and client_secret, Access to the issuer URI from IDaaS, Proxy server configured (if applicable) | Register a self-developed Java Spring Boot app for OIDC-based single sign-on |

## 操作步骤

### 创建应用 (Create Application)

**Navigation**: 控制台 > IDaaS > 应用管理 > 创建应用

**Prerequisites**:
- 已登录IDaaS控制台
- 拥有创建应用的权限

**Steps**:

1. Click the **创建应用** (button) in the top area of the 应用管理 page.
   - Element: **创建应用** (button) — located at the top of the 应用管理 page
   - Notes: A form dialog will appear for application creation.

2. Enter a unique name in the **应用名称** field.
   - Element: **应用名称** (text_input) — in the main form area
   - Notes: Application name must be unique and no longer than 64 characters.

3. Select an application type from the **应用类型** dropdown.
   - Element: **应用类型** (dropdown) — in the middle of the form
   - Notes: Options include Web应用, 移动应用, and API应用.

4. Click **保存** to complete creation.
   - Element: **保存** (button) — at the bottom of the form
   - Notes: Upon success, you will be redirected to the application details page.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| 应用名称 | text_input | Yes | — | Used to uniquely identify the application within IDaaS |
| 应用类型 | dropdown | Yes | Web应用, 移动应用, API应用 | Defines the access method and authentication flow |
| 描述 | text_input | No | — | Optional explanatory text about the application |

### 管理应用基本信息 (Manage Basic Application Information)

**Navigation**: Console > IDaaS > Applications > Manage Basic Information

**Prerequisites**:
- User must have administrative privileges in IDaaS
- An application must already be created before managing its information

**Steps**:

1. Navigate to the Applications section using the left panel menu.
   - Element: **Applications** (menu) — in the left navigation panel

2. Click on the desired **Application Name** from the list.
   - Element: **Application Name** (link) — in the main content area
   - Notes: This opens the application details page.

3. Click **Edit Basic Information** to modify settings.
   - Element: **Edit Basic Information** (button) — in the top-right corner
   - Notes: An editable form appears with current application data.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Application Name | text_input | Yes | — | The name used for identification within IDaaS |
| Description | text_input | No | — | Optional context about the application |
| Redirect URI | text_input | Yes | — | URL where users are redirected after authentication |
| Enabled | toggle | No | Yes, No | Controls whether the application is active for authentication requests |

### 配置应用高级设置 (Configure Advanced Application Settings)

**Navigation**: Console > IDaaS > Applications > Advanced Configuration

**Prerequisites**:
- Application already created in IDaaS
- Admin or application owner role permissions
- Access to the application's configuration dashboard

**Steps**:

1. Go to the **Advanced Configuration** page.
   - Element: **Advanced Configuration** (link) — in the left navigation panel under Applications

2. Choose a configuration profile from the dropdown.
   - Element: **Configuration Profile Dropdown** (dropdown) — top-right corner of the configuration panel
   - Notes: Only 'Custom' type profiles are editable.

3. Click **Edit Integration Settings** to open advanced options.
   - Element: **Edit Integration Settings** (button) — in the main content area
   - Notes: A modal with advanced fields appears.

4. Click **Save Changes** to apply updates.
   - Element: **Save Changes** (button) — at the bottom of the form
   - Notes: Changes take effect immediately.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Custom Integration Endpoint | text_input | No | — | URL of the external service endpoint for custom integration |
| Authentication Method | dropdown | Yes | API Key, OAuth 2.0, JWT Token, None | Authentication method used by the external service |
| Enable SSO Override | toggle | No | — | Overrides default SSO behavior for this application |

### 应用接入 (Application Onboarding)

**Navigation**: Console > IDaaS > Applications > Onboard Application

**Prerequisites**:
- An active IDaaS instance
- Administrative access to the IDaaS console
- Application details (e.g., URL, protocol type)

**Steps**:

1. Click **Onboard Application**.
   - Element: **Onboard Application** (button) — top-right corner of the Applications page
   - Notes: Visible only to users with administrative privileges.

2. Select an integration type from the **Integration Type** dropdown.
   - Element: **Integration Type** (dropdown) — in the main content area
   - Notes: Options: Application Marketplace, Standard protocols, Custom applications, Legacy compatibility.

3. Proceed through the wizard by clicking **Next**.
   - Element: **Next** (button) — at the bottom of each wizard step
   - Notes: Form fields vary based on selected integration type.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Application Name | text_input | Yes | — | Unique name as it appears in the user portal |
| Application Type | dropdown | Yes | Application Marketplace, Standard protocols, Custom applications, Legacy compatibility | Integration method matching your app’s capabilities |
| Application URL | text_input | Yes | — | Public URL accessible via SSO |

### 配置常用应用 (Configure Common Application)

**Navigation**: Console > IDaaS > Application Integration > Configure Common Applications

**Prerequisites**:
- An active IDaaS account with admin privileges
- Access to the application's API or configuration interface
- Basic understanding of SAML/OAuth protocols

**Steps**:

1. Navigate to **Application Integration**.
   - Element: **Application Integration** (menu) — in the left navigation panel

2. Click **Configure Common Applications**.
   - Element: **Configure Common Applications** (button) — in the main content area
   - Notes: May require selecting a specific app from a list.

3. Choose a target application from the **Select Application** dropdown.
   - Element: **Select Application** (dropdown) — top-right corner
   - Notes: Includes Salesforce, Slack, Microsoft Office 365, Google Workspace.

4. Enter credentials and endpoints in the **Credentials Input Fields**.
   - Element: **Credentials Input Fields** (text_input) — main form area
   - Notes: Ensure correct protocol (SAML 2.0 or OAuth 2.0) is selected.

5. Click **Save & Activate** and confirm in the dialog.
   - Element: **Save & Activate** (button) — bottom of the form
   - Notes: A confirmation dialog appears—verify before proceeding.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Application Name | text_input | Yes | — | Name as displayed in the user dashboard |
| Authentication Protocol | dropdown | Yes | SAML 2.0, OAuth 2.0 | Protocol for identity federation |
| SP Entity ID | text_input | Yes | — | Unique Service Provider identifier in app metadata |
| IdP Metadata URL | text_input | No | — | URL to IdP metadata file (optional if auto-discovery used) |
| Enable Single Sign-On | toggle | No | — | Enables SSO; if off, users log in directly to the app |

### 集成SSO应用 (Integrate SSO Application)

**Navigation**: Console > IDaaS > Applications > Add Application

**Prerequisites**:
- Understanding of connecting self-developed applications to IDaaS for SSO
- Application created in IDaaS with client_id and client_secret
- Access to the issuer URI from IDaaS
- Proxy server configured (if applicable)

**Steps**:

1. Go to the **Applications** section.
   - Element: **Applications** (menu) — left navigation panel

2. Click **Add Application**.
   - Element: **Add Application** (button) — top-right corner

3. Select **Self-developed Application**.
   - Element: **Self-developed Application** (radio) — in application type selection area

4. Enter **Application Name** and **Redirect URI**.
   - Element: **Application Name** (text_input) — main content area
   - Notes: Redirect URI must exactly match the one in your Spring Boot app’s configuration (e.g., http://localhost:8080/login/oauth2/code/idaas).

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Application Name | text_input | Yes | — | Display name in the IDaaS console |
| Redirect URI | text_input | Yes | — | Post-authentication redirect URL |
| Application Type | radio | Yes | Self-developed Application, Pre-built Application | Indicates whether the app is custom or pre-integrated |

## 常见问题

Q: Where can I find the client_id and client_secret for my self-developed application?
A: After creating the application in the IDaaS console under Applications > Add Application, navigate to the application details page and click "View Credentials" to reveal the client_id and client_secret. Note that the secret cannot be retrieved again after initial display.

Q: What happens if I leave the Redirect URI field empty during application creation?
A: The Redirect URI is required for all application types that support interactive login (Web, mobile). Leaving it empty will prevent successful authentication and cause errors during the OIDC or OAuth 2.0 flow.

Q: Can I change the application type (e.g., from Web应用 to API应用) after creation?
A: No, the application type is immutable after creation. You must delete the application and create a new one with the correct type if a change is needed.

Q: Do I need to configure both SAML and OAuth for common applications like Office 365?
A: No—select only the protocol supported by the target application. Most modern SaaS apps support either SAML 2.0 or OAuth 2.0, but not both simultaneously in the same integration. Check the application’s documentation to choose correctly.

Q: What permissions are required to onboard or manage applications in IDaaS?
A: You need administrative privileges in the IDaaS workspace, typically granted via RAM roles such as "IDaaS Administrator" or custom policies that include actions like eiam:CreateApplication and eiam:UpdateApplication.