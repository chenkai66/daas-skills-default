---
name: idaas-identity_federation
description: |
  This guide covers step-by-step console operations for managing identity federation in IDaaS, including configuring SSO for applications and managing federated credentials. It provides navigation paths, UI element references, form parameters, and automation hints for browser-based workflows.
  Trigger: OIDC, SAML, SSO, console, credential, dashboard, federation, login, single sign-on, 控制台, 操作, 界面, 管理台, 页面, 身份联合, 联合凭证, 单点登录, 应用配置, 凭证管理, SAML 2.0, OpenID Connect, OAuth 2.0, IdP, SP, metadata
---

# IDaaS 身份联合 (Identity Federation) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 管理联合凭证 (Manage Federated Credentials) | Console > IDaaS > Identity Federation > Credential Management | An existing identity provider (IdP) configured in IDaaS, Administrative permissions for identity federation settings, At least one federated application registered in the system | Manage authentication protocols and credential rotation settings for federated applications |
| 为应用配置SSO (Configure SSO for Application) | Console > IDaaS > SSO Management > Application Configuration | An existing Identity Provider (IdP) configured in IDaaS, Application metadata (e.g., Entity ID, ACS URL) from the service provider, Valid SSL certificate for the IdP endpoint, Administrative access to both IDaaS console and the application's admin panel | Set up SAML 2.0-based single sign-on between IDaaS and a service provider application |

## 操作步骤

### 管理联合凭证 (Manage Federated Credentials)

**Navigation**: Console > IDaaS > Identity Federation > Credential Management

**Prerequisites**:
- An existing identity provider (IdP) configured in IDaaS
- Administrative permissions for identity federation settings
- At least one federated application registered in the system

**Steps**:

1. Navigate to the Identity Federation section in the IDaaS console  
   - Element: **Identity Federation** (menu) — left navigation panel  
   - Notes: Ensure you are in the correct workspace or tenant if multi-tenancy is enabled

2. Click on the Credential Management tab  
   - Element: **Credential Management** (tab) — main content area  

3. Select a federated application from the list  
   - Element: **Application List** (dropdown) — top-right corner  
   - Notes: The list displays all registered applications with their status and last updated timestamp.

4. Click the 'Manage Credentials' button to open the credential configuration panel  
   - Element: **Manage Credentials** (button) — top-right corner  
   - Notes: This action opens a modal dialog showing current credential details and options for update or rotation.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Credential Type | dropdown | Yes | SAML 2.0, OpenID Connect, OAuth 2.0 | Specifies the protocol used for authentication between the IdP and the application. |
| Enable Credential Rotation | toggle | No | On, Off | Automatically rotate credentials at regular intervals to enhance security. |
| Rotation Interval (days) | number_input | No | — | Number of days after which credentials will be automatically rotated if rotation is enabled. Default: 90. |

### 为应用配置SSO (Configure SSO for Application)

**Navigation**: Console > IDaaS > SSO Management > Application Configuration

**Prerequisites**:
- An existing Identity Provider (IdP) configured in IDaaS
- Application metadata (e.g., Entity ID, ACS URL) from the service provider
- Valid SSL certificate for the IdP endpoint
- Administrative access to both IDaaS console and the application's admin panel

**Steps**:

1. Navigate to the SSO Management section in the IDaaS console  
   - Element: **SSO Management** (menu) — left navigation panel  

2. Click on 'Application Configuration' to start setting up a new SSO connection  
   - Element: **Application Configuration** (tab) — top navigation bar  

3. Click the 'Create New Application' button to begin the configuration wizard  
   - Element: **Create New Application** (button) — main content area  

4. Enter the application name and select the SSO protocol (SAML 2.0) from the dropdown  
   - Element: **Protocol** (dropdown) — form fields section  
   - Notes: Only SAML 2.0 is supported for this version of IDaaS

5. Upload the SP metadata XML file or paste the metadata content into the text area  
   - Element: **Upload Metadata File or Paste Content** (text_input) — form fields section  
   - Notes: The file must be in valid XML format and contain the correct Entity ID and ACS URL

6. Review the automatically populated settings and adjust if necessary  
   - Element: **Review Settings** (button) — bottom of form  
   - Notes: Ensure the IdP entity ID matches the SP's expected value

7. Download the IdP metadata XML file for upload to the application's admin panel  
   - Element: **Download IdP Metadata** (link) — right sidebar  
   - Notes: This file must be uploaded to the application's SSO configuration page to complete trust establishment

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Application Name | text_input | Yes | — | A unique name for the application in IDaaS |
| Protocol | dropdown | Yes | SAML 2.0 | The SSO protocol used for authentication between IdP and SP |
| Entity ID | text_input | Yes | — | Unique identifier for the application in the SSO flow |
| ACS URL | text_input | Yes | — | The URL where the IdP sends the SAML response after authentication |
| IdP Certificate | text_input | Yes | — | Public certificate used to verify SAML assertions from the IdP |

## 常见问题

Q: Where can I find the Credential Management page in the IDaaS console?
A: Navigate via Console > IDaaS > Identity Federation > Credential Management. The "Identity Federation" menu is in the left navigation panel.

Q: What happens if I enable credential rotation but don’t specify an interval?
A: The system uses the default rotation interval of 90 days. You can modify this value before saving the configuration.

Q: Can I configure SSO using protocols other than SAML 2.0 in the current IDaaS console?
A: No. As of this version, only SAML 2.0 is supported for application SSO configuration through the console. Other protocols like OpenID Connect are available only in credential management for existing federations.

Q: Do I need to re-upload IdP metadata to my application every time I rotate credentials?
A: Yes. Credential rotation typically generates a new certificate. You must download the updated IdP metadata and re-upload it to your service provider application to maintain trust.

Q: What permissions are required to perform these operations?
A: You need administrative permissions for identity federation settings in IDaaS, including the ability to manage applications, credentials, and SSO configurations.