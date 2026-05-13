---
name: idaas-security_compliance-guide
description: |
  This guide covers step-by-step console operations for IDaaS Security and Compliance features, including risk control configuration, account lockout rules, privacy clause management, M2M API gateway setup, and secure AI access without static keys. It supports administrators in enforcing security policies, ensuring regulatory compliance (e.g., GDPR), and enabling secure machine-to-machine authentication for AI and backend services.
  Trigger: 控制台,console,操作,security,compliance,2fa,MFA policy,account lockout,password policy,privacy,clause,GDPR,AI security console,API security console,API gateway,M2M API,secure AI,identity protection,risk detection,conditional access,dashboard,管理台,界面,页面
---

# IDaaS 安全与合规 (Security and Compliance) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 配置风控设置 (Configure Risk Control Settings) | Console > Risk Management > Risk control | Administrator account access to the CIAM management platform | Configure IP-based, account-based, and password-based risk control mechanisms |
| 配置账户锁定规则 (Configure Account Lockout Rules) | Security Settings > Logon/Sign-up > Logon | Access to the IDaaS console, Jushita customer status, API integration documentation for X-Client-IP parameter | Set failed login attempt thresholds and lockout durations to prevent brute-force attacks |
| 管理隐私条款 (Manage Privacy Clauses) | Console > IDaaS > Privacy Clause Management | Enterprise legal approval for clause content, Integration of IDaaS into business applications, User consent tracking enabled | Manage unified privacy policy clauses across applications with consent lifecycle tracking |
| 配置M2M API网关 (Configure M2M API Gateway) | Console > API Gateway > Manage APIs > API Groups > Create Group | You have an M2M application server and client in IDaaS | Configure Alibaba Cloud API Gateway with JWT and parameter access control plugins for secure M2M authentication |
| 无静态密钥安全访问AI (Secure AI Access Without Static Keys) | Console > AI Gateway > Instances > Services > Create Service | An existing Alibaba Cloud account, Access to the Model Studio console to obtain an API key, VPC and vSwitch already created, Internet NAT gateway configured, IDaaS instance created and M2M management enabled | Securely access Model Studio AI services using IDaaS M2M JWT tokens instead of static API keys |

## 操作步骤

### 配置风控设置 (Configure Risk Control Settings)

**Navigation**: Console > Risk Management > Risk control

**Prerequisites**:
- Administrator account access to the CIAM management platform

**Steps**:

1. Log on to the CIAM management platform with an administrator account  
   - Element: **Log on to the CIAM management platform** (text_input) — top-right corner

2. Navigate to Risk Management > Risk control  
   - Element: **Risk Management** (menu) — left navigation panel

3. Click Configuration to set parameters  
   - Element: **Configuration** (button) — main content area

4. Set IP whitelist parameters  
   - Element: **Application page to configure** (button) — main content area

5. Select target application and click IP Whitelist Configuration  
   - Element: **IP Whitelist Configuration** (button) — application list

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Time range | text_input | No | — | The counting time range for authentication failures or frequency. |
| Authentication failure count | number_input | No | — | The maximum number of allowed authentication failures before triggering protection. |
| Enable | checkbox | No | On, Off | Turns the feature on or off. |
| Blacklist IP list | text_input | No | — | Addresses in the IP blacklist cannot use any application's Client_ID, Client_Secret, or Access_Token to call interfaces. |
| IP whitelist | text_input | No | — | Only API requests from IP addresses on the whitelist are processed. |
| Frequency count | number_input | No | — | The range of authentication frequency that triggers protection. |
| Lock time range | text_input | No | — | The duration during which access is locked after exceeding limits. |
| Verification count | number_input | No | — | The maximum number of SMS/email verification code verifications allowed in a single login flow. |
| Password history | number_input | No | — | The number of historical passwords to check against when setting a new password. |
| Password validity period | dropdown | No | 10 days, 30 days, 60 days, 180 days, 360 days | The valid usage period for the current password before it must be changed. |
| Minimum length | number_input | No | — | The minimum required length for a password. |
| Password complexity | checkbox | No | The password must contain at least one uppercase letter, The password must contain at least one lowercase letter, The password must contain at least one digit 0-9, The password must contain at least one special character (!@ # $ % & * ~), The password cannot contain the username, The password cannot contain the pinyin of the user's name, The password cannot contain the phone number, The password cannot contain the email prefix | Complexity requirements for password strength. |

### 配置账户锁定规则 (Configure Account Lockout Rules)

**Navigation**: Security Settings > Logon/Sign-up > Logon

**Prerequisites**:
- Access to the IDaaS console
- Jushita customer status
- API integration documentation for X-Client-IP parameter

**Steps**:

1. Navigate to Security Settings > Logon/Sign-up > Logon  
   - Element: **Security Settings &gt; Logon/Sign-up &gt; Logon** (menu) — left navigation panel

2. Set the account lockout threshold to 6 incorrect attempts  
   - Element: **Account lockout threshold** (text_input) — main content area  
   - Notes: Enter '6' as the number of failed attempts before lockout.

3. Set the lockout duration to 30 minutes  
   - Element: **Lockout duration** (text_input) — main content area  
   - Notes: Enter '30' and select 'minutes' from the dropdown.

4. Save the configuration  
   - Element: **Save** (button) — bottom of the form  
   - Notes: The changes take effect immediately after saving.

5. Navigate to Security Settings > IP Access Control  
   - Element: **Security Settings &gt; IP Access Control** (menu) — left navigation panel

6. Add IP addresses to the blacklist  
   - Element: **Add IP Address** (button) — main content area  
   - Notes: Enter one or more IP addresses to block access from.

7. Navigate to Applications > Application List > Details > IP Whitelist Configuration  
   - Element: **Applications &gt; Application List &gt; Details &gt; IP Whitelist Configuration** (menu) — left navigation panel

8. Configure the server-side IP address whitelist  
   - Element: **IP Whitelist Configuration** (text_input) — main content area  
   - Notes: Only allow API requests from specified IP addresses. Enter each allowed IP in a new line.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Account lockout threshold | number_input | Yes | — | Number of failed login attempts before locking an account. |
| Lockout duration | dropdown | Yes | 1 minute, 5 minutes, 10 minutes, 30 minutes, 1 hour | Duration for which the account remains locked after exceeding the threshold. |
| IP Address | text_input | Yes | — | IP address to be added to the blacklist or whitelist. |

### 管理隐私条款 (Manage Privacy Clauses)

**Navigation**: Console > IDaaS > Privacy Clause Management

**Prerequisites**:
- Enterprise legal approval for clause content
- Integration of IDaaS into business applications
- User consent tracking enabled

**Steps**:

1. Navigate to the Privacy Clause Management section  
   - Element: **Privacy Clause Management** (menu) — left navigation panel

2. Click on the 'Clause Management List' tab  
   - Element: **Clause Management List** (tab) — main content area

3. Edit the clause content using the editor  
   - Element: **Edit** (button) — top-right corner  
   - Notes: The editor allows legal managers to update clause text and set effective dates.

4. Select applications to apply the updated clause to  
   - Element: **Apply to Applications** (button) — bottom of the form  
   - Notes: Users can choose all applications or select individual ones for independent clause settings.

5. View user consent history and status  
   - Element: **Consent History** (link) — management dashboard  
   - Notes: This shows a timeline of user actions including consent, withdrawal, and updates.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Clause Title | text_input | Yes | — | The name or title of the privacy clause being managed. |
| Effective Date | date_picker | Yes | — | The date when the clause becomes active. |
| Application Scope | dropdown | Yes | All Applications, Selected Applications, Custom List | Determines which applications will receive the updated clause. |
| Enable Evidence Tracking | toggle | No | On, Off | Turns on logging for consent events to support compliance audits. |

### 配置M2M API网关 (Configure M2M API Gateway)

**Navigation**: Console > API Gateway > Manage APIs > API Groups > Create Group

**Prerequisites**:
- You have an M2M application server and client in IDaaS

**Steps**:

1. Log on to the API Gateway console  
   - Element: **API Gateway** (link) — top navigation panel

2. Navigate to API Groups section  
   - Element: **Manage APIs > API Groups** (menu) — left navigation pane

3. Click Create Group  
   - Element: **Create Group** (button) — main content area

4. Choose Backend Services in the menu  
   - Element: **Backend Services** (menu) — left navigation pane

5. Click Create Backend Service  
   - Element: **Create Backend Service** (button) — main content area

6. Attach your business service endpoint to the backend service  
   - Element: **Attach your business service endpoint** (text_input) — backend service configuration form

7. In the backend service, click Create API  
   - Element: **Create API** (button) — backend service details page

8. Set Security Authentication to No Authentication  
   - Element: **No Authentication** (radio) — Request Basic Settings section

9. Enter Request Path and select HTTP Method  
   - Element: **Request Path** (text_input) — Request Basic Settings section

10. Define backend service request path  
    - Element: **Actual request path** (text_input) — backend service mapping section

11. Select response ContentType and complete API creation  
    - Element: **Complete API creation** (button) — bottom of form

12. Prepare debugging environment and publish the API  
    - Element: **Publish** (button) — debugging environment setup

13. Debug the API in the staging environment by sending a request  
    - Element: **Send Request** (button) — debugging interface

14. Go to the IDaaS console and navigate to your M2M application  
    - Element: **IDaaS console** (link) — top navigation panel

15. Find your M2M application and grant it the required permission scopes  
    - Element: **Authorized applications** (section) — M2M application settings

16. Go to the API Gateway console and navigate to Plugins section  
    - Element: **Manage APIs > Plugins** (menu) — left navigation pane

17. Click Create Plugin and set Plugin Type to JWT Authentication  
    - Element: **Create Plugin** (button) — Plugin List page

18. Enter script configuration with JWK information from the M2M server's Public Key Endpoint  
    - Element: **jwk** (text_input) — script configuration editor  
    - Notes: Replace the jwk section with the public key retrieved from the M2M server's Public Key Endpoint URL

19. Set Plugin Type to Parametric Access Control  
    - Element: **Parametric Access Control** (dropdown) — Plugin Type selection

20. Enter script content to implement access control using condition validation  
    - Element: **condition** (text_input) — script configuration editor

21. For each plugin, click Bind API in the Actions column  
    - Element: **Bind API** (button) — Actions column

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Request Path | text_input | Yes | — | The path used to invoke the API |
| HTTP Method | dropdown | Yes | GET, POST, PUT, DELETE, PATCH | The HTTP method used to invoke the API |
| Security Authentication | dropdown | Yes | No Authentication, API Key, OAuth 2.0, JWT Authentication | The type of security authentication to apply to the API |
| Response Content Type | dropdown | Yes | application/json, text/plain, application/xml, text/html | The content type of the API response |
| parameter | text_input | Yes | — | The parameter name from which to extract the JWT token |
| parameterLocation | dropdown | Yes | query, header | Where to read the JWT token from (query string or HTTP header) |
| claimParameters | form_field | No | — | Mapping of JWT claims to backend parameters |
| condition | text_input | Yes | — | Validation rule for access control based on clientId and scope |

### 无静态密钥安全访问AI (Secure AI Access Without Static Keys)

**Navigation**: Console > AI Gateway > Instances > Services > Create Service

**Prerequisites**:
- An existing Alibaba Cloud account
- Access to the Model Studio console to obtain an API key
- VPC and vSwitch already created
- Internet NAT gateway configured
- IDaaS instance created and M2M management enabled

**Steps**:

1. Go to the Key Management page of Model Studio console  
   - Element: **Key Management** (menu) — left navigation panel

2. Click Create API Key on the API Key tab  
   - Element: **Create API Key** (button) — main content area

3. Select Owner Account and Owner Workspace in the dialog box  
   - Element: **Owner Account** (dropdown) — dialog box  
   - Notes: Select Alibaba Cloud account and Default Workspace

4. Click OK to create the API key  
   - Element: **OK** (button) — dialog box

5. Copy the newly created API key  
   - Element: **Copy icon** (icon) — next to API key  
   - Notes: The icon is represented as an image

6. Go to the Internet NAT Gateway purchase page  
   - Element: **Internet NAT Gateway purchase page** (link) — top navigation

7. Select Pay-as-you-go billing method  
   - Element: **Pay-as-you-go** (radio) — configuration table

8. Select China (Hangzhou) region  
   - Element: **China (Hangzhou)** (dropdown) — configuration table

9. Select TEST_VPC and vSwitch for the NAT gateway  
   - Element: **TEST_VPC** (dropdown) — configuration table

10. Purchase a new Elastic IP Address  
    - Element: **Purchase New EIP** (button) — configuration table

11. Log in to the VPC console and navigate to NAT Gateway > Internet NAT Gateway  
    - Element: **NAT Gateway** (menu) — left navigation panel

12. Locate the target instance and click its instance ID  
    - Element: **Instance ID** (link) — table

13. Choose the SNAT Management tab and click Create SNAT Entry  
    - Element: **Create SNAT Entry** (button) — top-right corner

14. Set SNAT Entry Granularity to VPC and select the associated EIP  
    - Element: **Elastic IP Address** (dropdown) — Create SNAT Entry page

15. Go to the AI Gateway purchase page  
    - Element: **AI Gateway purchase page** (link) — top navigation

16. Select Dedicated Instance (Pay-as-you-go) product type  
    - Element: **Dedicated Instance (Pay-as-you-go)** (radio) — configuration table

17. Select China (Hangzhou) region  
    - Element: **China (Hangzhou)** (dropdown) — configuration table  
    - Notes: Must match the NAT gateway region

18. Enter test_gateway as the gateway name  
    - Element: **Gateway Name** (text_input) — configuration table

19. Select aigw.small.x1 as the gateway specification  
    - Element: **aigw.small.x1** (dropdown) — configuration table

20. Select Public Network as the network access type  
    - Element: **Public Network** (radio) — configuration table

21. Select TEST_VPC as the VPC  
    - Element: **TEST_VPC** (dropdown) — configuration table  
    - Notes: Must match the NAT gateway VPC

22. Select Automatic Assignment for zone selection  
    - Element: **Automatic Assignment** (radio) — configuration table

23. Select VSW_1 as the vSwitch  
    - Element: **VSW_1** (dropdown) — configuration table

24. Click all Create Service-linked Role buttons to create required roles  
    - Element: **Create Service-linked Role** (button) — configuration table  
    - Notes: Creates AliyunServiceRoleForNativeApiGw and AliyunServiceRoleForNativeApiGwInvokeFC

25. Review order details and click Buy Now  
    - Element: **Buy Now** (button) — bottom of page

26. Return to the AI Gateway Instances page and wait for status to change to Running  
    - Element: **Status** (text_input) — table  
    - Notes: May take 1-5 minutes

27. Log in to the AI Gateway console and switch to the destination region  
    - Element: **AI Gateway console** (link) — top navigation

28. Navigate to AI Gateway > Instances in the left navigation pane  
    - Element: **AI Gateway** (menu) — left navigation panel

29. Locate the target instance and click its ID to open the instance details page  
    - Element: **Instance ID** (link) — table

30. In the left navigation pane, choose Services and click Create Service  
    - Element: **Create Service** (button) — top-right corner

31. Configure service parameters including Service Source, Service Name, Large Model Provider, etc.  
    - Element: **Create Service** (panel) — center of screen

32. Select AI Service as the Service Source  
    - Element: **AI Service** (radio) — configuration panel

33. Enter test_bailian as the Service Name  
    - Element: **Service Name** (text_input) — configuration panel

34. Select Alibaba Cloud Model Studio as the Large Model Provider  
    - Element: **Alibaba Cloud Model Studio** (dropdown) — configuration panel

35. Keep OpenAI/v1 as the Model Protocol  
    - Element: **OpenAI/v1** (dropdown) — configuration panel

36. Keep https://dashscope.aliyuncs.com/compatible-mode/v1 as the Endpoint  
    - Element: **Endpoint (base_url)** (text_input) — configuration panel

37. Select Manual Input as the Generation Method  
    - Element: **Manual Input** (radio) — configuration panel

38. Paste the Model Studio API key into the API-KEY field  
    - Element: **API-KEY** (text_input) — configuration panel  
    - Notes: Example: sk-4901******8a59

39. On the AI Gateway instance details page, choose Model API in the left navigation pane  
    - Element: **Model API** (menu) — left navigation panel

40. Click Create Model API  
    - Element: **Create Model API** (button) — top-right corner

41. Select Text Generation scenario and click Create  
    - Element: **Create** (button) — center of screen

42. Configure protocol, API name, domain name, service type, and service name  
    - Element: **Create Model API** (panel) — center of screen

43. Select OpenAI Compatible as the Protocol  
    - Element: **OpenAI Compatible** (dropdown) — configuration panel

44. Enter test_api as the API Name  
    - Element: **API Name** (text_input) — configuration panel

45. Enter example.aliyun.com as the Domain Name  
    - Element: **Domain Name** (text_input) — configuration panel

46. Select Single Model Service as the Service Type  
    - Element: **Single Model Service** (radio) — configuration panel

47. Select test_bailian as the Service Name  
    - Element: **Service Name** (dropdown) — configuration panel

48. Go to Consumer Authentication tab and click Edit  
    - Element: **Edit** (button) — top-right corner

49. Turn on Enable switch and set Authentication Method to JWT  
    - Element: **Enable** (toggle) — configuration panel

50. Log in to the IDaaS Management Console and switch to the destination region  
    - Element: **IDaaS Management Console** (link) — top navigation

51. Click Create Instance in the EIAM instance list  
    - Element: **Create Instance** (button) — right panel

52. Click Open Console in the Actions column to open the management backend  
    - Element: **Open Console** (button) — Actions column

53. Navigate to Identity Provider > M2M in the left navigation pane  
    - Element: **Identity Provider** (menu) — left navigation panel

54. Click Upgrade in the dialog box to enable M2M Management  
    - Element: **Upgrade** (button) — upgrade page

55. Enable M2M Management and click Buy Now  
    - Element: **Buy Now** (button) — bottom of page

56. Navigate to Identity Provider > M2M in the left navigation pane  
    - Element: **Identity Provider** (menu) — left navigation panel

57. Click Create Application  
    - Element: **Create Application** (button) — top-right corner

58. Set application name to M2M Client and click Create  
    - Element: **Create** (button) — bottom of form

59. Click Create Secret under Certificate section  
    - Element: **Create Secret** (button) — Certificate section

60. Select validity period and click OK  
    - Element: **OK** (button) — dialog box

61. Click Show next to client_secret to reveal and copy values  
    - Element: **Show** (button) — client_secret field  
    - Notes: Copy both client_id and client_secret

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Owner Account | dropdown | Yes | Alibaba Cloud account | Select the owner account for the API key |
| Owner Workspace | dropdown | Yes | Default Workspace | Select the owner workspace for the API key |
| Billing Method | radio | Yes | Pay-as-you-go | Only Pay-as-you-go is supported |
| Region | dropdown | Yes | China (Hangzhou) | Select the region where you want to create the Internet NAT gateway |
| Network and Zone | dropdown | Yes | TEST_VPC | Select the VPC and vSwitch for the Internet NAT gateway |
| Elastic IP Address | radio | Yes | Purchase New EIP | Select based on whether you have already created an elastic IP address (EIP) |
| Product Type | radio | Yes | Dedicated Instance (Pay-as-you-go), Dedicated Instance (Subscription), Serverless (Pay-as-you-go) | Select the product type for the AI Gateway instance |
| Gateway Name | text_input | Yes | — | Enter a custom name for the gateway |
| Gateway Specifications | dropdown | No | aigw.small.x1 | Select the node specifications as needed |
| Network Access Type | radio | Yes | Public Network, Private Network, Public and Private Network | Select the access type for the gateway |
| VPC | dropdown | Yes | TEST_VPC | Select the VPC where the gateway instance runs |
| Zone Selection | radio | Yes | Automatic Assignment, Manual Selection | Select automatic or manual assignment of zones |
| vSwitch | dropdown | Yes | VSW_1 | Select the vSwitch where the gateway instance runs |
| Service Source | radio | Yes | AI Service | Select the type of service to proxy |
| Service Name | text_input | Yes | — | Enter a custom service name |
| Large Model Provider | dropdown | Yes | Alibaba Cloud Model Studio | Select the large model provider to proxy |
| Model Protocol | dropdown | Yes | OpenAI/v1 | Specify the model protocol |
| Endpoint (base_url) | text_input | Yes | — | Set the endpoint provided by the large model provider |
| Generation Method | radio | Yes | Manual Input | Specify the generation method for the key required to access the large model |
| API-KEY | text_input | Yes | — | Set the credential required to access the large model |
| Protocol | dropdown | Yes | OpenAI Compatible | Different protocols correspond to built-in default route descriptions |
| API Name | text_input | Yes | — | Enter a custom API name. It must be globally unique within your account |
| Domain Name | text_input | Yes | — | The domain name to access this API |
| Service Type | radio | Yes | Single Model Service, Multi-model Service (by Model Name), Multi-model Service (by Weight) | Supports different service types |

## 常见问题

Q: Where can I configure account lockout rules in the IDaaS Jushita version?
A: Navigate to Security Settings > Logon/Sign-up > Logon in the IDaaS console. You can set the account lockout threshold and lockout duration there.

Q: What happens if I leave the IP whitelist empty in risk control settings?
A: If the IP whitelist is empty, the system does not enforce IP-based access restrictions. Only if you add IP addresses will the whitelist policy take effect, blocking all non-listed IPs.

Q: Can I modify a privacy clause after it has been published to users?
A: Yes. You can edit the clause content and set a new effective date. Existing users will be prompted to re-consent to the updated clause upon their next login, depending on your application integration.

Q: Do I need to configure both JWT Authentication and Parameter Access Control plugins for M2M API security?
A: Yes. The JWT Authentication plugin validates the token signature and issuer, while the Parameter Access Control plugin enforces scope-based authorization using condition logic. Both are required for full M2M security.

Q: Why must the AI Gateway region match the NAT gateway region?
A: Because the AI Gateway instance relies on the NAT gateway for outbound internet access to reach Model Studio. They must reside in the same region and VPC to ensure proper network routing and connectivity.