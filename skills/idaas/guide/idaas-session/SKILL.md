---
name: idaas-session
description: |
  This guide covers console-based operations for managing user sessions and configuring Single Logout (SLO) in IDaaS, including navigating to the SSO settings, enabling advanced logout features, and setting up Logout Redirect URIs. It is intended for administrators performing GUI-driven configuration via the web console.
  Trigger: 控制台,console,操作,界面,管理台,dashboard,页面,user guide,session console,SLO,single logout,session termination,logout configuration,session management,end session,global logout,federated logout,SAML SLO,OIDC RP-Initiated Logout,session timeout,idle timeout,logout URL,logout redirect
---

# IDaaS 会话与登出管理 (Session and Logout Management) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 发起单点登出 (Initiate Single Logout) | Console > IDaaS > Applications > Manage > Sign-In > SSO | An application must be configured in IDaaS with SSO enabled; The application must be an OIDC application or self-developed application; The Logout Redirect URIs field must be pre-configured with valid HTTPS URIs | Configure advanced Single Logout (SLO) settings using OpenID Connect protocol |

## 操作步骤

### 发起单点登出 (Initiate Single Logout)

**Navigation**: Console > IDaaS > Applications > Manage > Sign-In > SSO

**Prerequisites**:
- An application must be configured in IDaaS with SSO enabled
- The application must be an OIDC application or self-developed application
- The Logout Redirect URIs field must be pre-configured with valid HTTPS URIs

**Steps**:

1. In the application list, click the **application name** (link) to go to the application details page.
   - Element: **application name** (link) — located in the application list table
   - Notes: Ensure you select the correct application for which you want to configure SLO.

2. Click the **Sign-In** (tab) in the top navigation, then click the **SSO** (subtab).
   - Element: **Sign-In** (tab) — top navigation bar
   - Notes: This reveals the SSO configuration section.

3. Click the **Manage** (button) in the Actions column for the application.
   - Element: **Manage** (button) — located in the Actions column of the application row
   - Notes: This opens the full application management interface.

4. Again, click the **Sign-In** (tab), then the **SSO** (subtab) to access SSO settings.
   - Element: **Sign-In** (tab) — top navigation bar

5. Click **Show Advanced Settings** (button) in the top-right corner to reveal additional configuration options.
   - Element: **Show Advanced Settings** (button) — top-right corner of the SSO configuration panel
   - Notes: Advanced settings include the Logout Redirect URIs field.

6. Locate the **Logout Redirect URIs** (text_input) field in the form and enter one or more complete HTTPS URIs.
   - Element: **Logout Redirect URIs** (text_input) — within the advanced settings form
   - Notes: Up to five URIs can be configured as a whitelist. The value must exactly match the `post_logout_redirect_uri` parameter used in logout requests. Only HTTPS URIs are accepted.

7. (Optional) Review the **end session endpoint** displayed in the Application Settings section (lower part of the page).
   - Element: **end session endpoint** (text_input) — lower part of the SSO page
   - Notes: This endpoint is used by clients to initiate logout. It supports parameters like `id_token_hint` and `post_logout_redirect_uri`.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Logout Redirect URIs | text_input | No | — | Enter one or more HTTPS URIs to redirect to after logout. Must be pre-configured in the whitelist. Supports up to five URIs. The value must match the `post_logout_redirect_uri` parameter in the logout request. |

## 常见问题

Q: Where can I find the end session endpoint for my application?
A: The end session endpoint is displayed in the Application Settings section on the SSO subtab (Console > IDaaS > Applications > Manage > Sign-In > SSO), typically in the lower part of the page.

Q: Can I use HTTP URIs in the Logout Redirect URIs field?
A: No. Only HTTPS URIs are allowed for security reasons. Attempting to save HTTP URIs will result in a validation error.

Q: What happens if the post_logout_redirect_uri in my logout request is not in the configured whitelist?
A: The IDaaS service will ignore the redirect and may display a generic logout confirmation page instead of redirecting the user.

Q: Do I need to enable anything else to use Single Logout (SLO)?
A: Yes. Your application must already have SSO enabled and be configured as an OIDC or self-developed application. Additionally, the relying party (your app) must properly implement the OpenID Connect RP-Initiated Logout flow.

Q: Can I modify the Logout Redirect URIs after the application is created?
A: Yes. You can return to the SSO settings at any time, click **Show Advanced Settings**, and update the **Logout Redirect URIs** field as needed.