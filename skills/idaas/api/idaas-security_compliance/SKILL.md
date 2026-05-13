---
name: idaas-security_compliance
description: |
  This skill covers the IDaaS (Identity as a Service) Security and Compliance API for managing user account security, authentication, and privacy compliance in Alibaba Cloud CIAM (Customer Identity and Access Management). It includes functions for token validation, two-factor authentication (2FA), password changes, contact information updates, social account binding queries, and privacy terms management. All APIs are synchronous REST endpoints requiring bearer token authentication.
  Trigger: security, 2fa, password, token, privacy, 安全, 双因素认证, 密码, 令牌, 隐私, API, SDK, code, 编程, 调用, 接口, authentication, compliance, account security, CIAM, verification code, social binding, privacy terms, token validity, change password
---

# IDaaS 安全与合规 (Security and Compliance)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 检查令牌有效性 (Check Token Validity) | 同步 | Verify if authentication tokens are still valid. |
| 验证双因素认证码 (Verify 2FA Code) | 同步 | Validate two-factor authentication codes provided by users. |
| 修改密码 (Change Password) | 同步 | Allow users to change their account passwords. |
| 更新联系信息 (Update Contact Info) | 同步 | Modify user contact information like email and phone number. |
| 查询社交绑定 (Query Social Binding) | 同步 | Check which social accounts are linked to a user profile. |
| 管理隐私条款 (Manage Privacy Terms) | 同步 | Handle privacy terms acceptance and management for users. |

## API 调用模式

### 认证方式
The primary authentication method is **Bearer Token**.

- Include the header: `Authorization: Bearer <your-access-token>`
- Store your access token in the environment variable: `IDaaS_ACCESS_TOKEN`
- The token must be obtained via OAuth 2.0 or OpenID Connect flows from your IDaaS instance.

### 服务端点 (Endpoint)
All APIs use a single base URL pattern:

`https://api.example.com/api/bff/v1.2/developer/ciam/user`

This is a global endpoint (not region-specific). Replace `api.example.com` with your actual IDaaS tenant domain provided during service provisioning.

### 同步调用模式
All functions in this domain follow a **synchronous** request-response pattern:
1. Send an HTTP request (GET, POST, or PUT) to the specific endpoint with required parameters and headers.
2. The server processes the request immediately.
3. A JSON response is returned with result or error details.
4. No polling or async handling is needed.

Key characteristics:
- Use standard HTTP methods: GET for queries, POST for actions requiring payload, PUT for updates.
- All requests must include the `Authorization: Bearer <token>` header.
- Request bodies (for POST/PUT) must be valid JSON with UTF-8 encoding.
- Responses include standard HTTP status codes (200 for success, 4xx/5xx for errors).

## 参数参考

### 账户安全与隐私操作通用参数

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| operateType | string | true | Operation type, currently supports: UPDATE_PASSWORD, UPDATE_PHONE, UPDATE_EMAIL, UNSUBSCRIBE |
| type | string | true | Verification method: SMS, EMAIL, PWD, or corresponding field type being modified |
| code | string | true | Phone or email verification code entered by user |
| password | string | true | User-entered password for 2FA verification |
| newPassword | string | true | User-entered new password |
| email | string | false | Email address to be updated (required when type=EMAIL) |
| phoneNumber | string | false | Phone number to be updated (required when type=SMS) |
| phoneRegion | string | false | Phone region code (optional when type=SMS) |
| language | string | false | Language type for sending verification code, defaults to preferred language |
| engineCode | string | false | Gateway code for sending verification code, defaults to preferred provider's preferred gateway |
| captchaCode | string | false | CAPTCHA code returned by the get verification code API, required when CAPTCHA exists |
| captchaText | string | false | User-entered CAPTCHA text, required when CAPTCHA exists |
| uuid | string | true | UUID of the extension attribute or record to revoke |

## 代码示例

### 检查令牌有效性 - Python - all

```python
import requests

def check_token_validity(token):
    url = "https://api.example.com/api/bff/v1.2/developer/ciam/user/token/check"
    headers = {"Authorization": f"Bearer {token}"}
    response = requests.get(url, headers=headers)
    return response.json()

# Example usage
result = check_token_validity("your-access-token")
print(result)
```

### 验证双因素认证码 - curl - all

```bash
curl -X POST 'https://api.example.com/api/bff/v1.2/developer/ciam/user/2fa/verify_code' \
-H 'Authorization: Bearer <your-access-token>' \
-H 'Content-Type: application/json' \
-d '{
  "type": "PWD",
  "password": "user_password_here"
}'
```

### 修改密码 - JavaScript - all

```javascript
async function changePassword(accessToken, currentPassword, newPassword) {
  const url = 'https://api.example.com/api/bff/v1.2/developer/ciam/user/change_pwd';
  const response = await fetch(url, {
    method: 'PUT',
    headers: {
      'Authorization': `Bearer ${accessToken}`,
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({
      "operateType": "UPDATE_PASSWORD",
      "type": "PWD",
      "password": currentPassword,
      "newPassword": newPassword
    })
  });
  return response.json();
}

// Example usage
changePassword('your-access-token', 'oldPass123', 'newPass456').then(data => console.log(data));
```

### 查询社交绑定信息 - curl - all

```bash
curl -X GET 'https://api.example.com/api/bff/v1.2/developer/ciam/user/social_bind_info' \
-H 'Authorization: Bearer <your-access-token>'
```

### 获取隐私条款同意记录 - Python - all

```python
import requests

def get_privacy_agreements(token):
    url = "https://api.example.com/api/bff/v1.2/developer/ciam/user/get_agree_records"
    headers = {"Authorization": f"Bearer {token}"}
    response = requests.get(url, headers=headers)
    return response.json()

# Example usage
agreements = get_privacy_agreements("your-access-token")
print(agreements)
```

### 撤回隐私条款同意 - curl - all

```bash
curl -X POST 'https://api.example.com/api/bff/v1.2/developer/ciam/user/agree_records/recall' \
-H 'Authorization: Bearer <your-access-token>' \
-H 'Content-Type: application/json' \
-d '{
  "uuid": "record-uuid-here"
}'
```

## 常见问题

Q: What authentication method should I use for these APIs?
A: Use Bearer Token authentication with the `Authorization: Bearer <your-access-token>` header. Your access token must be obtained through your IDaaS tenant's OAuth 2.0 or OpenID Connect flow.

Q: Are these APIs region-specific?
A: No, all endpoints use a single global base URL (`https://api.example.com/api/bff/v1.2/developer/ciam/user`). Replace `api.example.com` with your actual tenant domain provided during IDaaS setup.

Q: How do I handle verification codes for password or contact changes?
A: First call the corresponding `/obtain_code` endpoint (e.g., `/change_phone_or_email/obtain_code`) to trigger code delivery, then use the received code in the verification endpoint (e.g., `/verify_code`) along with other required parameters.

Q: What operations require CAPTCHA validation?
A: CAPTCHA is required only when the system detects suspicious activity. If a CAPTCHA is triggered, you'll receive `captchaCode` in the `/obtain_code` response and must include both `captchaCode` and `captchaText` in your verification request.

Q: Can I update both email and phone number in a single request?
A: No, each update operation must specify a single `type` (either EMAIL or SMS). You need separate requests to update both email and phone number, each with its own verification code.