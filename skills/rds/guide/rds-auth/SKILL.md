---
name: rds-auth
description: |
  This guide covers step-by-step console operations for configuring third-party user authentication methods in ApsaraDB RDS Supabase, including Alipay, GitHub, email (via SMTP), and SMS (via Alibaba Cloud SMS or custom webhook). It details navigation paths, prerequisite setup, form field configuration, network settings, and verification steps—all through the web management console.  
  Trigger: 控制台,console,操作,界面,管理台,dashboard,页面,Alipay,GitHub,email,SMS,third-party auth,authentication,webhook,支付宝,邮箱,短信,第三方认证
---

# ApsaraDB RDS 用户认证 (User Authentication) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 配置支付宝认证 (Configure Alipay Authentication) | Console > AI Application Development > Supabase Instances > [Instance Name] > Authentication | Active RDS Supabase project; Alipay Open Platform account with developer verification | Enables users to sign in via Alipay OAuth using AppID and App Secret |
| 配置邮箱认证 (Configure Email Authentication) | Console > AI Application Development > RDS Supabase Instance > Auth Configuration | Running RDS Supabase instance; SMTP server (e.g., NetEase Mail) ready | Sets up email-based sign-in, confirmation, and password reset via SMTP |
| 配置短信认证 (Configure SMS Authentication) | Console > AI Application Development > [Instance ID] > Auth Configuration | Active RDS Supabase instance; Alibaba Cloud SMS activated with approved signature/template | Enables phone number + OTP login using Alibaba Cloud SMS or custom Function Compute webhook |
| 配置 GitHub 认证 (Configure GitHub Authentication) | Console > AI Application Development > Project ID > Auth Configuration > Identity Providers > GitHub | Active RDS Supabase instance; GitHub account | Allows sign-in via GitHub OAuth using Client ID and Client Secret |

## 操作步骤

### 配置支付宝认证 (Configure Alipay Authentication)

**Navigation**: Console > AI Application Development > Supabase Instances > [Instance Name] > Authentication

**Prerequisites**:
- An active RDS Supabase project
- An Alipay Open Platform account with developer identity verification completed

**Steps**:

1. Log on to the RDS Console and navigate to **AI Application Development**
   - Element: **AI Application Development** (menu) — left-side navigation panel

2. Click the instance ID to open the instance details page
   - Element: **[Instance ID]** (link) — Supabase instances page

3. Navigate to the Network section and copy the public endpoint
   - Element: **Public Endpoint** (text_input) — Network section of instance details

4. Create a new application on the Alipay Open Platform
   - Element: **Create Web/Mobile App** (button) — Web & Mobile Apps tab

5. Configure the interface signing method by uploading the app public key
   - Element: **Details** (link) — Application details page

6. Set the authorized redirect URI in the Alipay application settings
   - Element: **Authorization Callback URL** (text_input) — Development Settings

7. Return to the RDS Supabase instance and click the Authentication configuration button
   - Element: **Authentication** (button) — instance details page

8. Select Alipay as the authentication provider and enter the AppID and App Secret
   - Element: **Alipay Provider** (menu) — Authentication configuration page

9. Add client IP addresses to the whitelist
   - Element: **Add** (button) — Whitelist section

10. Enable public network access for the instance
    - Element: **Bind Elastic Network** (toggle) — Network section

11. Restart the instance to apply changes
    - Element: **OK** (button) — bottom of configuration form
    - Notes: The instance will automatically restart after clicking OK.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Alipay AppID | text | Yes | — | The AppID of the application created in the Alipay Open Platform. |
| Alipay App Secret | text | Yes | — | The single-line, Base64-encoded app secret from the Alipay Open Platform. |
| authorized redirect URI | text | Yes | — | Format: http(s)://your-supabase-url/auth/v1/callback. Replace your-supabase-url with the public endpoint of your Supabase instance. |

### 配置邮箱认证 (Configure Email Authentication)

**Navigation**: Console > AI Application Development > RDS Supabase Instance > Auth Configuration

**Prerequisites**:
- RDS Supabase instance is running
- SMTP mail server ready (e.g., NetEase Mail)

**Steps**:

1. Sign in to NetEase Mail (163.com) and enable SMTP service
   - Element: **Settings** (link) — top navigation bar

2. Enable POP3/SMTP/IMAP service and obtain authorization code
   - Element: **Enable** (button) — IMAP/SMTP service section
   - Notes: Save the authorization code securely — it is displayed only once.

3. Go to RDS Console Home and navigate to **AI Application Development**
   - Element: **AI Application Development** (menu) — left-side navigation pane

4. Select target RDS Supabase instance by Project ID
   - Element: **Project ID** (link) — RDS Supabase list

5. Record the public endpoint from Basic Information page
   - Element: **public endpoint** (text_input) — Network Information section

6. Click **Auth Configuration** in left navigation pane
   - Element: **Auth Configuration** (menu) — left-side navigation pane

7. Click **Configured** or **Not Configured** next to Email to open email configuration panel
   - Element: **Configured** (button) — Authentication providers section

8. Enter SMTP details including port, user, password, host, and other parameters
   - Element: **OK** (button) — bottom of configuration panel
   - Notes: After configuration, wait for instance restart.

9. Add client IP address to access allowlist
   - Element: **Add allowlist group** (button) — Allowlist information section

10. Upload custom HTML email templates to Supabase Storage
    - Element: **Create a new bucket** (button) — Storage section
    - Notes: Bucket must be public for access via URL.

11. Enter the URL of the uploaded template in the Auth Configuration panel
    - Element: **Password reset template** (text_input) — Email Configuration tab
    - Notes: After entering, click Confirm and wait for instance restart.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Enable Email Provider | toggle | No | — | Turn on the switch to enable the email sign-in feature. |
| SMTP port | text | Yes | — | Enter the SSL-encrypted port (e.g., 465). |
| Email Sender Name | text | Yes | — | Enter the display name for the sender, visible to recipients. |
| SMTP User | text | Yes | — | Enter your email address (e.g., your_email@163.com). |
| SMTP Password | text | Yes | — | Enter the authorization code obtained from the email provider (not your account password). |
| Admin Email | text | Yes | — | Enter the administrator's email address (typically same as SMTP User). |
| SMTP Host | text | Yes | — | Enter the SMTP server address (e.g., smtp.163.com). |
| Email Auto Confirmation | toggle | No | — | When disabled, users must confirm their email address to complete registration. Recommended to keep disabled for valid email verification. |
| site URL | text | Yes | — | Enter your application's frontend URL used as base for confirmation links in emails. |
| API endpoint | text | Yes | — | Enter the public endpoint of your RDS Supabase instance in the specified format. |
| Email OTP Length | number | No | — | The length of the email One-Time Password (OTP). |
| Email OTP Expiry | number | No | — | The duration in seconds for which the email OTP is valid (default: 1 hour). |

### 配置短信认证 (Configure SMS Authentication)

**Navigation**: Console > AI Application Development > [Instance ID] > Auth Configuration

**Prerequisites**:
- Active Alibaba Cloud RDS Supabase instance created
- Alibaba Cloud Short Message Service activated
- SMS signature and template applied and approved in the SMS console
- Optional: Function Compute activated for SMS Webhook method

**Steps**:

1. Log on to the RDS console and navigate to **AI Application Development**
   - Element: **AI Application Development** (menu) — left navigation panel

2. Select your region and click on the target instance ID
   - Element: **Region dropdown** (dropdown) — top of the page

3. Click on **Auth Configuration** in the left navigation pane
   - Element: **Auth Configuration** (menu) — left navigation panel

4. Configure Access Key ID and Access Key Secret
   - Element: **Access Key ID** (text_input) — main content area
   - Notes: Use a RAM user's credentials, not root account

5. Enter the SMS Signature Name and Template Code
   - Element: **SMS Signature Name** (text_input) — main content area
   - Notes: Must match values from Alibaba Cloud SMS console

6. Set SMS OTP Time-to-Live (TTL) and enable/disable Auto Confirm
   - Element: **SMS OTP Time-to-Live (TTL) (seconds)** (number) — main content area
   - Notes: Default is 60 seconds; disable Auto Confirm for security

7. For SMS Webhook method, enter the public endpoint URL and path
   - Element: **SMS Service URL** (text_input) — main content area
   - Notes: Format: https://xxx.fcapp.run/hooks/send-sms

8. Add a Hook key for security (optional but recommended)
   - Element: **SMS Hook Key** (text_input) — main content area
   - Notes: Starts with v1,whsec_, followed by 60-character Base64 string

9. Configure the whitelist with client IP address
   - Element: **Whitelist Information** (tab) — main content area

10. Enable public network access for the instance
    - Element: **Bind Elastic Network** (toggle) — Network settings section
    - Notes: Required for outbound calls to SMS gateway or webhook

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Access Key ID | text | Yes | — | The AccessKey ID of the RAM user with SMS permissions |
| Access Key Secret | text | Yes | — | The AccessKey Secret of the RAM user with SMS permissions |
| SMS Region | dropdown | Yes | ap-southeast-1, cn-hangzhou, cn-shanghai | The Alibaba Cloud region where SMS service is hosted |
| SMS Signature Name | text | Yes | — | The approved SMS signature name registered in Alibaba Cloud SMS console |
| SMS Template Code | text | Yes | — | The approved SMS template code registered in Alibaba Cloud SMS console |
| Use system-provided SMS signature and template | checkbox | No | Enabled, Disabled | Whether to use Alibaba Cloud's default test signature and template |
| SMS OTP Time-to-Live (TTL) (seconds) | number | No | — | How long the OTP remains valid before expiring |
| SMS Auto Confirm | checkbox | No | Enabled, Disabled | If enabled, users are confirmed immediately after registration |
| SMS Service URL | text | Yes | — | The public HTTPS endpoint of the SMS Webhook function |
| SMS Hook Key | text | No | — | A shared secret to authenticate incoming webhook requests |

### 配置 GitHub 认证 (Configure GitHub Authentication)

**Navigation**: Console > AI Application Development > Project ID > Auth Configuration > Identity Providers > GitHub

**Prerequisites**:
- An active RDS Supabase instance
- A GitHub account

**Steps**:

1. Go to GitHub developer settings
   - Element: **developer settings** (link) — top navigation pane

2. Click on **OAuth Apps** and then **New OAuth App**
   - Element: **OAuth Apps** (menu) — left navigation pane

3. Fill in the application registration form with a name, homepage URL, and authorization callback URL
   - Element: **Register application** (button) — bottom of form
   - Notes: Do not include a port number in the Supabase public endpoint.

4. Record the Client ID from the application details page
   - Element: **Client ID** (text_input) — application details section

5. Generate a new client secret and save it securely
   - Element: **Generate a new client secret** (button) — application details section
   - Notes: The Client Secret is shown in full only once. Save it securely before leaving this page.

6. Go to the RDS console and navigate to **AI Application Development**
   - Element: **AI Application Development** (menu) — left navigation panel

7. Select the region and click on the Project ID of your instance
   - Element: **Project ID** (link) — RDS Supabase list

8. Click on **Auth Configuration** and then **Identity Providers > GitHub**
   - Element: **Auth Configuration** (menu) — left navigation pane

9. Configure the GitHub authentication parameters: enable logon, enter Client ID, Client Secret, and Authorization callback URL
   - Element: **GitHub** (tab) — Identity Providers section

10. Click **Confirm** to apply the settings
    - Element: **Confirm** (button) — bottom of configuration form
    - Notes: The instance restarts automatically to apply the settings. Wait for the restart to complete.

11. Add your client's public IP address to the whitelist
    - Element: **Add Whitelist Group** (button) — Whitelist Information section

12. Turn on the **Allow Instance to Access Public Network** switch
    - Element: **Allow Instance to Access Public Network** (toggle) — Network Information section
    - Notes: If your application is deployed in a region outside China, use an RDS Supabase instance in a region outside China to ensure stable performance for the OAuth flow.

13. Click **Log on with GitHub** on the test frontend page
    - Element: **Log on with GitHub** (button) — main content area
    - Notes: The page redirects to the GitHub authorization page.

14. After authorization, verify that user information is displayed and synchronized in the RDS Supabase Users list
    - Element: **Users** (menu) — left navigation pane under Authentication
    - Notes: The new user who just logged on with GitHub should appear in the list, confirming that user data is synchronized to RDS Supabase.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Application name | text | Yes | — | A name for your application |
| Homepage URL | text | Yes | — | The homepage URL of your application |
| Authorization callback URL | text | Yes | — | The public endpoint of your RDS Supabase instance with the path /auth/v1/callback appended. The format is https://<Supabase public endpoint>/auth/v1/callback |
| Enable GitHub Logon | toggle | No | — | Turn on this switch to enable GitHub logon |
| Client ID of the GitHub OAuth App | text | Yes | — | The Client ID from Step 1 |
| Client Secret of the GitHub OAuth App | text | Yes | — | The Client Secret from Step 1 |
| Authorization callback URL | text | Yes | — | The same Authorization callback URL that you configured in Step 1 |

## 常见问题

Q: Where do I find the public endpoint for my RDS Supabase instance?
A: The public endpoint is displayed in the **Network Information** section of the instance details page, accessible via Console > AI Application Development > [Instance Name].

Q: What happens if I leave the "Email Auto Confirmation" field enabled?
A: If enabled, users are automatically confirmed upon registration without verifying their email address. This is not recommended for production environments as it bypasses email validation.

Q: Can I modify authentication settings after initial configuration?
A: Yes, you can return to the **Auth Configuration** page at any time to update credentials, toggle providers, or adjust OTP settings. Changes typically require an instance restart to take effect.

Q: Why is public network access required for third-party authentication?
A: Public network access allows the RDS Supabase instance to communicate with external OAuth providers (e.g., GitHub, Alipay) or send emails/SMS messages. Without it, callback URLs and outbound requests will fail.

Q: What permissions does the RAM user need for SMS authentication?
A: The RAM user must have permissions to call Alibaba Cloud SMS APIs, specifically `sms:SendSms` and related actions. Using root account credentials is strongly discouraged for security reasons.