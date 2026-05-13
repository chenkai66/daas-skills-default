---
name: idaas-authentication
description: |
  This guide covers console operations for Alibaba Cloud IDaaS authentication features including SMS verification setup, CAPTCHA configuration, security SDK integration (Android/iOS), service activation, package purchase, SMS signature authorization, fingerprint authentication enablement, and phone number verification. It provides step-by-step navigation and UI interaction instructions for the web management console.
  Trigger: 控制台,console,操作,dashboard,界面,页面,authentication,auth,security,verify,verification,login,identity verification,real-name verification,phone verification,SMS signature,activate service,purchase,CAPTCHA,bot protection,fingerprint,security policy,security authentication,token,confirm,人机验证,安全,安全策略,安全认证,实名认证,手机号验证,指纹识别,授权书,服务开通,管理台,认证安全,购买,身份验证,风险控制,验证码
---

# IDaaS 认证 (Authentication) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前置条件 | 说明 |
|------|-----------|---------|------|
| 短信验证码注册/登录 (SMS Verification Code Registration/Logon) | Console > Settings > Security Settings > SMS Configuration > SMS Gateway | SMS service provider account configured, SMS template approved in Alibaba Cloud Management Console | Configure SMS gateway for passwordless login via SMS codes |
| 启用CAPTCHA验证 (CAPTCHA Verification) | Console > Sign-In > Authentication Configuration > CAPTCHA Verification | Access to the Alibaba Cloud IDaaS console, A configured IDaaS instance | Enable slider, puzzle, or image restoration CAPTCHA to prevent bot attacks |
| 开通服务 (Activate Service) | Console > Yundun > IDaaS > Security Authentication Service | Register an Alibaba Cloud account, Complete identity verification | Create a free trial instance of the Security Authentication service |
| 如何购买 (How to Purchase) | Console > IDaaS > Security Authentication > Overview > Purchase Now | Create a security authentication instance | Purchase paid packages with different quota specifications |
| 授权书 (Letter of Authorization) | Console > IDaaS > SMS Signature Application > Submit Letter of Authorization | Valid business license, Original supporting documents, Access to the Letter of Authorization template, Ability to scan documents with red official seals | Submit required documentation for SMS signature approval |
| 指纹识别 (Fingerprint Recognition) | Console > IDaaS CIAM > Authentication Source > Security Authentication Source | Security Authentication must be enabled in advance, Application ID and secret must match those in the security authentication source | Enable fingerprint-based authentication as a login method |
| 手机号验证 (Phone Number Verification) | Console > IDaaS > Identity Verification > Phone Number Verification | A valid phone number registered in the system, Access rights to the IDaaS console, SMS or voice service enabled in the account | Verify user identity by sending SMS or voice verification codes |

## 操作步骤

### 短信验证码注册/登录 (SMS Verification Code Registration/Logon)

**Navigation**: Console > Settings > Security Settings > SMS Configuration > SMS Gateway

**Prerequisites**:
- SMS service provider account configured
- SMS template approved in Alibaba Cloud Management Console

**Steps**:

1. Navigate to SMS Gateway configuration
   - Element: **Settings** (menu) — left navigation panel

2. Select Security Settings from the submenu
   - Element: **Security Settings** (menu) — left navigation panel

3. Click on SMS Configuration
   - Element: **SMS Configuration** (menu) — left navigation panel

4. Click on SMS Gateway
   - Element: **SMS Gateway** (menu) — left navigation panel

5. Enter SMS gateway details such as API account, password, URL, and title
   - Element: **API account** (text_input) — main content area
   - Notes: Ensure all fields are correctly filled before testing.

6. Enable custom template if needed
   - Element: **Enable SMS gateway custom template** (checkbox) — main content area

7. Send a test SMS to verify configuration
   - Element: **Send test SMS** (button) — main content area
   - Notes: Enter a valid phone number to test the connection.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| SMS service provider | dropdown | Yes | Alibaba Cloud, Tencent Cloud, Huawei Cloud, Other | Select the SMS service provider to use for sending verification codes. |
| Gateway name | text | Yes | — | Enter a unique name for this SMS gateway configuration. |
| Gateway description | text | No | — | Provide a brief description of the gateway for internal reference. |
| SMS URL | text | Yes | — | Enter the API endpoint URL for the SMS service provider. |
| API account | text | Yes | — | Enter the API account provided by the SMS service provider. |
| API password | text | Yes | — | Enter the API password for authentication with the SMS service provider. |
| SMS title | text | Yes | — | Set the sender ID or display name shown in the SMS message. |
| API extension field | text | No | — | Optional field for additional parameters required by some providers. |

### 启用CAPTCHA验证 (CAPTCHA Verification)

**Navigation**: Console > Sign-In > Authentication Configuration > CAPTCHA Verification

**Prerequisites**:
- Access to the Alibaba Cloud IDaaS console
- A configured IDaaS instance

**Steps**:

1. Log on to the Alibaba Cloud IDaaS console and select your IDaaS instance
   - Element: **Alibaba Cloud IDaaS console** (link) — top navigation bar

2. Click on the Sign-In menu and then click on Authentication Configuration
   - Element: **Sign-In** (menu) — left navigation panel

3. Click on the CAPTCHA Verification tab
   - Element: **CAPTCHA Verification** (tab) — main content area
   - Notes: Screenshot shows the CAPTCHA configuration interface with available verification methods.

4. Turn on the Enable CAPTCHA Verification switch
   - Element: **Enable CAPTCHA Verification** (toggle) — main content area

5. Select a verification method from the list: Slider CAPTCHA, Puzzle CAPTCHA, or Image Restoration
   - Element: **Verification Method** (dropdown) — main content area
   - Notes: Screenshot shows the three available verification types with visual examples.

6. Click Save to apply the configuration
   - Element: **Save** (button) — bottom of the form

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Enable CAPTCHA Verification | toggle | No | On, Off | Enables or disables CAPTCHA verification for sign-in attempts. |
| Verification Method | dropdown | Yes | Slider CAPTCHA, Puzzle CAPTCHA, Image Restoration | Specifies the type of CAPTCHA challenge presented to users during sign-in. |

### 开通服务 (Activate Service)

**Navigation**: Console > Yundun > IDaaS > Security Authentication Service

**Prerequisites**:
- Register an Alibaba Cloud account
- Complete identity verification

**Steps**:

1. Go to the IDaaS console
   - Element: **IDaaS console** (link) — top navigation bar
   - Notes: Navigate to https://yundun.console.aliyun.com/?p=idaas#/doraemon/overview

2. Select the Security Authentication service and click Create Instance for Free
   - Element: **Create Instance for Free** (button) — main content area
   - Notes: Screenshot shows the instance list with '创建实例' button visible

3. Agree to the Security Authentication Service Terms and click Create Instance for Free again
   - Element: **Create Instance for Free** (button) — confirmation dialog
   - Notes: Screenshot shows '确认创建' confirmation screen

4. Click Access Console to go to the Security Authentication console
   - Element: **Access Console** (button) — post-creation dashboard
   - Notes: Screenshot shows the access console button after instance creation

### 如何购买 (How to Purchase)

**Navigation**: Console > IDaaS > Security Authentication > Overview > Purchase Now

**Prerequisites**:
- Create a security authentication instance

**Steps**:

1. Access the IDaaS console and go to the instance
   - Element: **Access the IDaaS console and go to the instance** (link) — top navigation panel
   - Notes: Screenshot shows the IDaaS console landing page with instance list.

2. Click Purchase Now on the Overview page
   - Element: **Purchase Now** (button) — main content area
   - Notes: Located under the quota summary section on the Overview page.

3. Select the package specifications and quantity
   - Element: **Package specifications** (dropdown) — form section
   - Notes: Dropdown lists available package tiers and their features.

4. Click Purchase Now and complete the payment
   - Element: **Purchase Now** (button) — bottom of the form
   - Notes: Redirects to payment gateway after confirmation.

5. Go to the Security Authentication console and view the available quota
   - Element: **Go to the Security Authentication console** (link) — confirmation page
   - Notes: Directs user to the main console dashboard after purchase.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Package Specifications | dropdown | Yes | Basic Package, Standard Package, Premium Package | Choose the tier that matches your authentication needs. |
| Quantity | number_input | Yes | — | Enter the number of instances or units to purchase. |

### 授权书 (Letter of Authorization)

**Navigation**: Console > IDaaS > SMS Signature Application > Submit Letter of Authorization

**Prerequisites**:
- Valid business license
- Original supporting documents
- Access to the Letter of Authorization template
- Ability to scan documents with red official seals

**Steps**:

1. Download the Letter of Authorization template
   - Element: **Download the Letter of Authorization** (link) — top of the page
   - Notes: The template is available in Word format for editing.

2. Fill in the Authorized Party field
   - Element: **Authorized Party** (text_input) — main content area
   - Notes: Must be entered as 'Alibaba Cloud Computing Co., Ltd.' exactly as shown; otherwise, application will not be approved.

3. Enter the Authorizer's name
   - Element: **Authorizer** (text_input) — main content area
   - Notes: This is the party responsible for sending text messages.

4. Specify the risk bearer
   - Element: **Risk bearer of the Letter of Authorization** (text_input) — main content area
   - Notes: This should match the party sending the messages.

5. Set the authorization period
   - Element: **Authorization period** (text_input) — main content area
   - Notes: Recommended to set longer than one year to avoid frequent renewals.

6. Sign the document with legal representative signature
   - Element: **Signature of the legal representative or owner** (text_input) — bottom section
   - Notes: Must be signed by the legal representative or owner of the Authorizer.

7. Apply the official seal
   - Element: **Seal in the Letter of Authorization** (text_input) — bottom section
   - Notes: The seal must be red in scanned copies.

8. Upload supporting documents
   - Element: **Upload supporting documents** (button) — file upload section
   - Notes: Documents must be JPG, PNG, GIF, or JPEG images, each under 2 MB, and must be scanned copies with red seals.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Authorized Party | text | Yes | — | The authorized entity that will process the SMS signature application. Must be entered exactly as specified. |
| Authorizer | text | Yes | — | The party responsible for sending text messages. The message content belongs to this party. |
| Risk bearer of the Letter of Authorization | text | Yes | — | The party that bears the risk associated with the SMS messages sent using the signature. |
| Authorization period | text | Yes | — | The duration for which the authorization is valid. Recommended to exceed one year. |
| Signature of the legal representative or owner | text | Yes | — | Signature of the legal representative or owner of the Authorizer. |
| Seal in the Letter of Authorization | text | Yes | — | Official seal of the party sending the messages. Must appear in red in scanned copies. |

### 指纹识别 (Fingerprint Recognition)

**Navigation**: Console > IDaaS CIAM > Authentication Source > Security Authentication Source

**Prerequisites**:
- Security Authentication must be enabled in advance
- Application ID and secret must match those in the security authentication source

**Steps**:

1. Navigate to Authentication Source and select Security Authentication Source
   - Element: **Authentication Source** (menu) — left navigation panel

2. Select the fingerprint recognition authentication source icon
   - Element: **Security Authentication Source** (menu) — left navigation panel

3. Fill in the required information for the authentication source
   - Element: **fingerprint recognition authentication source icon** (button) — main content area
   - Notes: Application ID, application secret, and other information must match the security authentication source configuration.

4. Enable the fingerprint recognition authentication source
   - Element: **Enable** (button) — main content area
   - Notes: After configuration is complete, click Enable to activate the feature.

5. Go to Application Management and select the target application
   - Element: **Application Management** (menu) — left navigation panel

6. In the login methods of the application, reference the fingerprint recognition login method
   - Element: **fingerprint recognition login method** (checkbox) — main content area
   - Notes: After saving, the configuration is complete.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Application ID | text_input | Yes | — | The unique identifier for the application in the security authentication source. |
| Application Secret | text_input | Yes | — | The secret key used to authenticate the application with the security authentication source. |

### 手机号验证 (Phone Number Verification)

**Navigation**: Console > IDaaS > Identity Verification > Phone Number Verification

**Prerequisites**:
- A valid phone number registered in the system
- Access rights to the IDaaS console
- SMS or voice service enabled in the account

**Steps**:

1. Click on 'Phone Number Verification' in the left navigation panel
   - Element: **Phone Number Verification** (link) — left navigation panel

2. Click the 'Add Verification' button to start a new verification process
   - Element: **Add Verification** (button) — top-right corner
   - Notes: The user must have permission to create new verification entries.

3. Enter the target phone number and select the verification method (SMS or voice)
   - Element: **Phone Number** (text_input) — main content area
   - Notes: The phone number must be in international format (e.g., +8613800138000).

4. Select the preferred verification method from the dropdown menu
   - Element: **Verification Method** (dropdown) — main content area
   - Notes: Options include SMS and Voice. SMS is default.

5. Click 'Send Code' to trigger the verification message
   - Element: **Send Code** (button) — main content area
   - Notes: A verification code will be sent within seconds. If not received, check spam folder or retry.

6. Enter the received code in the input field and click 'Verify'
   - Element: **Verify** (button) — main content area
   - Notes: The code is valid for 5 minutes only.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Phone Number | text | Yes | — | The mobile number to be verified, must be in international format with country code. |
| Verification Method | dropdown | Yes | SMS, Voice | Choose how the verification code will be delivered: via text message or automated voice call. |

## 常见问题

Q: Where can I find the SMS gateway configuration settings?
A: Navigate to Console > Settings > Security Settings > SMS Configuration > SMS Gateway in the IDaaS console.

Q: What happens if I leave the SMS title field empty when configuring the gateway?
A: The SMS title field is required. Leaving it empty will prevent successful SMS delivery as it defines the sender ID displayed to recipients.

Q: Can I modify the CAPTCHA verification method after initial configuration?
A: Yes, you can return to Console > Sign-In > Authentication Configuration > CAPTCHA Verification at any time to change the verification method or disable CAPTCHA entirely.

Q: What permissions do I need to create a Security Authentication instance?
A: You need an Alibaba Cloud account with completed identity verification. No special RAM permissions are required for the initial free instance creation.

Q: Why was my SMS signature application rejected despite submitting all documents?
A: Common reasons include: (1) Authorized Party not exactly matching "Alibaba Cloud Computing Co., Ltd.", (2) scanned documents missing red official seals, or (3) authorization period set to less than one year.