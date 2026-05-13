---
name: idaas-sms
description: |
  This guide covers step-by-step console operations for configuring SMS and email gateways, and applying for SMS signatures and templates in the IDaaS (Identity as a Service) messaging integration system. It includes navigation paths, form field details, prerequisites, and automation-ready UI element references.
  Trigger: SMS, SMS management, SMS signature, SMS template, SMTP, apply, console, dashboard, email, gateway, mail, notification, notification SMS, review, text message, verification, verification code, 审核, 控制台, 操作, 申请, 界面, 短信模板, 短信签名, 短信管理, 管理台, 通知短信, 页面, 验证码
---

# IDaaS 消息集成 (Messaging Integration) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 配置短信网关 (Configure SMS Gateway) | Console > IDaaS > CIAM > Manage > Branding > Gateway Service > Alibaba Cloud Platform | Alibaba Cloud Short Message Service activated, IDaaS CIAM service activated | Configure Alibaba Cloud SMS gateway and link SMS templates via extension ID |
| 申请短信签名和模板 (SMS Signature/Template) | Console > IDaaS > SMS Management > Signature Management / Template Management | Access to IDaaS console, valid business license or ICP filing, supporting documents | Apply for SMS sender signatures and message templates for user notifications or verification |
| 配置邮件网关 (Configure Mail Gateway) | Console > CIAM > Branding > Gateway Service > Mail Gateway | Mail gateway service activated, IDaaS CIAM service activated | Set up and test email gateway configuration for sending notifications |

## 操作步骤

### 配置短信网关 (Configure SMS Gateway)

**Navigation**: Console > IDaaS > CIAM > Manage > Branding > Gateway Service > Alibaba Cloud Platform

**Prerequisites**:
- Alibaba Cloud Short Message Service activated
- IDaaS CIAM service activated

**Steps**:

1. Log on to the IDaaS console and select the corresponding instance  
   - Element: **Manage** (button) — operation column  
   - Notes: Ensure you are managing the correct CIAM instance

2. Navigate to Branding settings  
   - Element: **Branding** (menu) — left menu bar  

3. Open Gateway Service settings  
   - Element: **Gateway Service** (menu) — left menu bar  

4. Select Alibaba Cloud Platform  
   - Element: **Alibaba Cloud Platform** (menu) — left menu bar  

5. Create a new gateway instance  
   - Element: **Create a gateway instance** (button) — main content area  
   - Notes: Obtain AccessKey ID, AccessKey Secret, and region ID from Alibaba Cloud SMS console

6. Configure SMS template mapping  
   - Element: **Configure SMS template information** (button) — main content area  
   - Notes: In the **extension ID field**, enter the exact Alibaba Cloud SMS template ID. This is required due to gateway service limitations.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Mobile number | text_input | Yes | — | The mobile number that will receive the SMS during testing |
| Alibaba Cloud SMS template | dropdown | Yes | Registration verification code, Registration notification, Logon verification code, Logon notification, Forgot password, Administrator password reset, Password expiration modification, Bind a mobile number, Bind a mailbox, User locked, Unusual logon notification, Secondary authentication | The SMS template to test the gateway connection |

### 申请短信签名和模板 (SMS Signature/Template)

**Navigation**: Console > IDaaS > SMS Management > Signature Management / Template Management

**Prerequisites**:
- Access to the IDaaS console
- Valid business license or ICP filing for the organization
- Supporting documents such as unified business license or Letter of Authorization
- For apps/Official Accounts: verification through app store or WeChat platform

**Steps**:

1. Log on to the IDaaS console  
   - Element: **IDaaS console** (link) — top navigation bar  

2. Open SMS Management  
   - Element: **SMS Management** (menu) — left navigation panel  

3. Switch to Signature Management and add a new signature  
   - Element: **Add Signature** (button) — main content area  

4. Fill in signature details  
   - Element: **Signature Name** (text_input) — form fields  
   - Notes: Use your real company, app, or website name

5. Submit for review  
   - Element: **Submit** (button) — bottom of form  

6. Switch to Template Management tab  
   - Element: **Template Management** (tab) — top navigation  

7. Add a new SMS template  
   - Element: **Add Template** (button) — main content area  

8. Enter template configuration  
   - Element: **Template Name** (text_input) — form fields  

9. Submit template for approval  
   - Element: **Submit** (button) — bottom of form  

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Signature Name | text_input | Yes | — | The content of the signature in the text message. An SMS signature identifies the sender. Set the signature content to the real name of your application, website, or company. |
| Signature Source | dropdown | Yes | Full name or abbreviation of an enterprise or public institution, Full name or abbreviation of a website with an ICP filing, Full name or abbreviation of an app, Full name or abbreviation of an Official Account or Mini Program, Full name or abbreviation of an e-commerce platform store, Full name or abbreviation of a trademark | When you apply for a signature, you must specify a source. Enterprise users can set the following signature sources. |
| Scenario Description | textarea | Yes | — | The scenario description is one of the reference points for signature review. Describe the use case for your online business in detail. Provide website links, domain names with ICP filings, app store download links, or the full name of your Official Account or Mini Program to verify your business. |
| Template Name | text_input | Yes | — | The template name cannot exceed 30 characters. |
| Template CODE | text_input | Yes | — | The unique identifier for the SMS template. Developers use this property when they call the API to send text messages. A combination of numbers, letters, underscores, or periods. It cannot start with a period or an underscore. It must be 4 to 40 characters long. |
| Template Type | radio | Yes | Notification, Captcha, International SMS | The following template types are available. |
| Template Content | textarea | Yes | — | The SMS template must clearly state the actual content of the text message. |
| Scenario Description | textarea | Yes | — | The scenario description is one of the reference points for template review. Describe the use case for your online business in detail. Provide website links, domain names with ICP filings, app store download links, or the full name of your Official Account or Mini Program to verify your business. |

### 配置邮件网关 (Configure Mail Gateway)

**Navigation**: Console > CIAM > Branding > Gateway Service > Mail Gateway

**Prerequisites**:
- Mail gateway service activated
- IDaaS CIAM service activated

**Steps**:

1. Log on to the IDaaS console and navigate to CIAM  
   - Element: **IDaaS console** (link) — top navigation  

2. Select your IDaaS instance and manage it  
   - Element: **Manage** (button) — Operation column  

3. Navigate to Branding > Gateway Service  
   - Element: **Branding** (menu) — left navigation panel  

4. Open Mail Gateway settings  
   - Element: **Mail Gateway** (menu) — left navigation panel  
   - Notes: Complete all mail server fields (SMTP host, port, username, password, sender address) according to your email provider’s specifications

5. Test the email configuration  
   - Element: **send** (button) — main content area  
   - Notes: Enter a valid receiving mailbox address. After clicking **send**, wait for the success confirmation and verify that the test email arrives in the inbox

## 常见问题

Q: Where do I find the Alibaba Cloud SMS template ID needed for the SMS gateway extension ID field?
A: The SMS template ID is assigned by Alibaba Cloud after your SMS template is approved. You can find it in the Alibaba Cloud Short Message Service console under "Template Management".

Q: Can I modify an SMS signature or template after submitting it for review?
A: No. Once submitted, you cannot edit a signature or template while it is under review. If changes are needed, you must wait for rejection or approval, then create a new application.

Q: What happens if I leave the Scenario Description blank when applying for a signature or template?
A: The application will likely be rejected. The Scenario Description is a mandatory field used by reviewers to verify the legitimacy and context of your business use case.

Q: Do I need separate approvals for SMS signatures and templates?
A: Yes. Signatures and templates undergo independent review processes. Both must be approved before you can send SMS messages using them.

Q: What permissions are required to configure gateways or manage SMS settings in IDaaS?
A: You need administrative access to the IDaaS CIAM instance, typically granted through RAM roles with permissions for `idaas:UpdateInstance` and `idaas:ManageBranding`.