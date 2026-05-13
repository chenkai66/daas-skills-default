---
name: es-security_and_access
description: |
  This guide covers step-by-step console operations for Elasticsearch 安全与访问控制 (Security and Access Control) in Alibaba Cloud OpenSearch. It includes configuring RAM permissions, enabling MFA, connecting via PrivateLink, managing API keys, and creating accounts with AccessKey pairs. All instructions are based on the official web console UI and are intended for browser automation or manual user guidance.
  Trigger: 安全,安全管理,访问控制,权限,授权,密钥管理,API密钥,AccessKey,账号,控制台,console,操作,dashboard,界面,管理台,页面,准备工作,MFA,RAM,VPC,PrivateLink
---

# Elasticsearch 安全与访问控制 (Security and Access Control) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 配置 RAM 权限 (Configure RAM Permissions) | Console > RAM > Overview | Alibaba Cloud account with OpenSearch applications, RAM user created | Configure custom authorization policies for RAM users to access OpenSearch resources |
| 启用 MFA (Enable MFA) | Account Console > Security Settings | Alibaba Cloud account, smartphone with internet access | Enable multi-factor authentication using Alibaba Cloud app or compatible authenticator |
| 通过 PrivateLink 连接 (Connect via PrivateLink) | Console > VPC > Endpoints | VPC already created, security group configured, ECS instance in VPC | Create an interface endpoint to securely connect to OpenSearch within a VPC |
| 管理 API 密钥 (Manage API Key) | Console > OpenSearch LLM-Based Conversational Search Edition > Instance Management > [Instance] > Manage > API keys | Region selected, instance exists in region | Create, view, and manage API keys for OpenSearch LLM-Based Conversational Search Edition |
| 创建账号和 AccessKey (Create Account and AccessKey) | OpenSearch Console > Profile Picture > AccessKey Management | Alibaba Cloud account creation, real-name verification completed | Create and manage AccessKey pairs for authenticating OpenSearch service requests |

## 操作步骤

### 配置 RAM 权限 (Configure RAM Permissions)

**Navigation**: Console > RAM > Overview

**Prerequisites**:
- An Alibaba Cloud account with OpenSearch applications
- RAM user created in the account
- Access to the RAM console
- Understanding of OpenSearch application and ApsaraDB RDS instance configurations

**Steps**:

1. Navigate to the RAM console overview page  
   - Element: **Overview** (tab) — top navigation panel

2. Create a custom authorization policy  
   - Element: **Create Policy** (button) — main content area  
   - Notes: Use the provided JSON code examples as templates for the policy.

3. Attach the policy to a RAM user  
   - Element: **Users** (tab) — left navigation panel  
   - Notes: Select the RAM user and attach the newly created policy from the list.

### 启用 MFA (Enable MFA)

**Navigation**: Account Console > Security Settings

**Prerequisites**:
- Access to Alibaba Cloud account
- A smartphone with internet access
- Ability to download apps from official stores

**Steps**:

1. Navigate to the security settings page  
   - Element: **Secure** (link) — top navigation panel  
   - Notes: The link is accessible from the account console homepage.

2. Click on the option to enable MFA  
   - Element: **Enable an MFA device** (link) — main content area  
   - Notes: This link directs to a separate guide with detailed steps.

3. Download the Alibaba Cloud app or use a compatible MFA app  
   - Element: **Download the Alibaba Cloud app** (link) — main content area  
   - Notes: Scan the QR code using the app to link it to your account.

### 通过 PrivateLink 连接 (Connect via PrivateLink)

**Navigation**: Console > VPC > Endpoints

**Prerequisites**:
- A VPC already created
- A security group configured
- ECS instance in the specified VPC

**Steps**:

1. Log on to the VPC console  
   - Element: **Virtual Private Cloud (VPC) console** (link) — top navigation bar

2. Click Endpoints  
   - Element: **Endpoints** (menu) — left-side navigation pane

3. Select a region  
   - Element: **Region selector** (dropdown) — top navigation bar

4. Click Create Endpoint  
   - Element: **Create Endpoint** (button) — Interface Endpoint tab

5. Specify VPC, security group, and zones  
   - Element: **VPC, security group, and zones fields** (text_input) — Create Endpoint page

6. Enter endpoint service name  
   - Element: **Endpoint Service parameter** (text_input) — Create Endpoint page  
   - Notes: Example: com.aliyuncs.cn-hangzhou.opensearch

7. Click Verify  
   - Element: **Verify** (button) — Create Endpoint page

8. Click OK  
   - Element: **OK** (button) — Create Endpoint page

9. Check connection status  
   - Element: **Connection status** (tab) — Endpoint details page  
   - Notes: The endpoint should be in the Available state

10. Test the connection  
    - Element: **Domain Name of Endpoint Service section** (text_input) — Endpoint details page  
    - Notes: Copy the domain name and run the curl command on an ECS instance

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| VPC | dropdown | Yes | — | Select a VPC for the endpoint |
| Security Group | dropdown | Yes | — | Select a security group for the endpoint |
| Zones | dropdown | Yes | — | Select at least two zones for the endpoint |
| Endpoint Type | dropdown | Yes | Interface Endpoint | Set the endpoint type to Interface Endpoint |
| Endpoint Service | dropdown | Yes | Other Endpoint Services | Set the endpoint service to Other Endpoint Services |
| Endpoint Service Name | text_input | Yes | — | Enter the endpoint service name (e.g., com.aliyuncs.cn-hangzhou.opensearch) |

### 管理 API 密钥 (Manage API Key)

**Navigation**: Console > OpenSearch LLM-Based Conversational Search Edition > Instance Management > [Instance] > Manage > API keys

**Prerequisites**:
- Region must be selected correctly
- Instance must exist in the selected region
- Access to the OpenSearch console

**Steps**:

1. Log on to the OpenSearch console  
   - Element: **OpenSearch console** (link) — top navigation bar

2. Select the region where your instance resides  
   - Element: **region dropdown** (dropdown) — top navigation bar

3. Select OpenSearch LLM-Based Conversational Search Edition from the left-side menu  
   - Element: **OpenSearch LLM-Based Conversational Search Edition** (menu) — upper-left corner

4. Find the target instance and click Manage in the Actions column  
   - Element: **Manage** (button) — Actions column

5. In the left-side pane, click API keys  
   - Element: **API keys** (tab) — left-side pane

6. Click Create API Key  
   - Element: **Create API Key** (button) — main content area

7. Copy or download the generated API key  
   - Element: **Copy** (button) — after API key generation  
   - Notes: The API key is displayed only once. Make sure to save it immediately.

8. Confirm that you have saved the API key  
   - Element: **I have saved my API KEY** (checkbox) — confirmation dialog

9. Click OK to confirm  
   - Element: **OK** (button) — confirmation dialog

### 创建账号和 AccessKey (Create Account and AccessKey)

**Navigation**: OpenSearch Console > Profile Picture > AccessKey Management

**Prerequisites**:
- Alibaba Cloud account creation
- Real-name verification completion

**Steps**:

1. Click Free Trial  
   - Element: **Free Trial** (link) — upper-right corner of the Alibaba Cloud official website

2. Complete real-name verification  
   - Element: **Real-name verification** (link) — Account console

3. Log on to OpenSearch console  
   - Element: **OpenSearch console** (link) — browser

4. Click AccessKey Management  
   - Element: **AccessKey Management** (menu) — upper-right corner profile picture dropdown

5. Click Use Current AccessKey Pair  
   - Element: **Use Current AccessKey Pair** (button) — Note message

6. Click Create AccessKey  
   - Element: **Create AccessKey** (button) — AccessKey Pair page

7. Click Verify now next to By Phone Verification  
   - Element: **Verify now** (link) — Security Verification dialog box

8. Enter verification code  
   - Element: **Verification Code** (text_input) — Security Verification dialog box

9. Click Confirm  
   - Element: **Confirm** (button) — Security Verification dialog box

10. Click Save AccessKey Information  
    - Element: **Save AccessKey Information** (button) — Create AccessKey Pair message

## 常见问题

Q: Where can I configure RAM permissions for OpenSearch?
A: You can configure RAM permissions in the RAM console under Console > RAM > Overview. You need to create a custom policy and attach it to a RAM user.

Q: What happens if I lose my API key after creation?
A: The API key is displayed only once during creation. If you lose it, you must create a new API key. Old keys cannot be retrieved.

Q: Can I modify the endpoint service name after creating a PrivateLink endpoint?
A: No, the endpoint service name is fixed at creation time. If you need to change it, you must delete the existing endpoint and create a new one.

Q: Do I need real-name verification to create an AccessKey?
A: Yes, real-name verification is required before you can create an AccessKey pair for your Alibaba Cloud account.

Q: Is MFA mandatory for accessing OpenSearch?
A: MFA is not mandatory by default, but it is strongly recommended for enhanced account security. You can enable it voluntarily in the Account Console under Security Settings.