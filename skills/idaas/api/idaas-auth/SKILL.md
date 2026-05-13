---
name: idaas-auth
description: |
  This skill covers the IDaaS (Identity as a Service) Authentication APIs for implementing user authentication flows, managing tokens, integrating WebAuthn, and supporting OpenID Connect (OIDC). It includes synchronous API patterns for token validation, login configuration retrieval, password reset, consent management, access token acquisition via OAuth 2.0 client_credentials flow, WebAuthn registration URL generation, and OIDC-based login. Use this skill to build secure, standards-compliant authentication experiences in applications integrated with Alibaba Cloud IDaaS.
  Trigger: auth, authenticate user, authentication, authentication API, login, login API, token, verify, code, programming, API, OIDC API, SDK, WebAuthn API, generate URL, register authenticator, 接口, 代码, 编程, 调用
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [配置用户认证方式](../../intent/idaas-configure-authentication/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# IDaaS 认证 (Authentication)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 执行认证流程 (Perform Authentication Flow) | 同步 | Execute the complete authentication process including token validation, login config, terms, and password reset. |
| 获取访问令牌 (Obtain Access Token) | 同步 | Retrieve access tokens using OAuth 2.0 client_credentials flow. |
| 管理WebAuthn认证 (Manage WebAuthn Authentication) | 同步 | Generate registration URLs for WebAuthn authenticators. |
| 使用OIDC认证 (Authenticate with OIDC) | 同步 | Implement OpenID Connect authentication flows for user login. |

## API 调用模式

### 认证方式
The primary authentication method is **Bearer Token**.

- Use the header: `Authorization: BearerToken`
- Store your token in the environment variable: `IDAAS_BEARER_TOKEN`
- Note: Some endpoints (e.g., token acquisition) do not require authentication, while others (e.g., user-facing flows) require a valid BearerToken issued by IDaaS.

### 服务端点 (Endpoint)
IDaaS Authentication APIs use multiple base URLs depending on the function:

- General CIAM APIs: `https://api.bff.v1.2/developer/ciam/...` (global, no region specificity)
- Token endpoint: `https://api.idaas.com/v1/token` (global)
- WebAuthn API (via Alibaba Cloud API Gateway):
  - China regions: `https://api.aliyun.com/api/Eiam/2021-12-01/...`
  - International regions: `https://api.alibabacloud.com/api/Eiam/2021-12-01/...`

Common regions for Eiam APIs include `cn-hangzhou`, `cn-shanghai`, and `ap-southeast-1`.

### 同步调用模式
All functions in this domain use **synchronous** API calls:
- Send a single HTTP request (GET or POST)
- Receive an immediate JSON response
- No polling or streaming required
- Handle errors via standard HTTP status codes (4xx/5xx)

For example:
- Token validation: `GET /developer/ciam/oauth/token/check` returns token status immediately
- Access token acquisition: `POST /v1/token` returns JWT tokens in response body
- WebAuthn URL generation: `POST /GenerateWebAuthnAuthenticatorRegistrationUrl` returns registration URL and parameters

## 参数参考

### 执行认证流程 (Perform Authentication Flow)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| access_Token | string | true | The access token to validate. |
| idaasAppId | string | false | The application ID. The service retrieves this from request parameters first. If not found, it checks the request header. If still not found, it uses the system's default application ID. |
| userType | string | false | The user type code. If not provided, the system uses the default user type. |
| includeContent | boolean | true | Whether to include term details. Always set to True. |
| recordExternalId | string | true | External term ID. |
| versionNumber | string | false | Term version number. |
| enterpriseAuthId | string | true | IDaaS authentication source ID. Get this from the authentication source list. |
| newPassword | string | true | New password entered by the user. |
| fId | string | true | Flow ID returned by the previous API. |

### 获取访问令牌 (Obtain Access Token)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| client_id | string | true | The unique identifier for the application registered in IDaaS. |
| client_secret | string | true | The secret key associated with the client_id, used for authentication during token acquisition. |
| response_type | string | false | Specifies the type of tokens to return. Set to 'token id_token' to receive both access_token and id_token. |

### 管理WebAuthn认证 (Manage WebAuthn Authentication)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| InstanceId | string | true | The instance ID. |
| UserId | string | true | The user ID. |
| DomainId | string | false | The domain ID. |

## 代码示例

### Validate Access Token - Python - all

```python
import requests

def validate_token(access_token):
    url = f"https://api.bff.v1.2/developer/ciam/oauth/token/check?access_Token={access_token}"
    headers = {"Authorization": "BearerToken"}
    response = requests.get(url, headers=headers)
    return response.json()
```

### Retrieve Login Configuration - JavaScript - all

```javascript
async function retrieveLoginConfig(idaasAppId, userType) {
  const url = `https://api.bff.v1.2/developer/ciam/config/loginpage`;
  const params = new URLSearchParams();
  if (idaasAppId) params.append('idaasAppId', idaasAppId);
  if (userType) params.append('userType', userType);
  const response = await fetch(`${url}?${params}`, {
    method: 'GET',
    headers: {
      'Authorization': 'BearerToken'
    }
  });
  return response.json();
}
```

### Obtain Access Token via OAuth 2.0 - Python - all

```python
import requests

def get_access_token(client_id, client_secret):
    url = "https://api.idaas.com/v1/token"
    headers = {"Content-Type": "application/x-www-form-urlencoded"}
    data = {
        "grant_type": "client_credentials",
        "client_id": client_id,
        "client_secret": client_secret
    }
    response = requests.post(url, headers=headers, data=data)
    if response.status_code == 200:
        return response.json().get("access_token")
    else:
        raise Exception(f"Failed to obtain token: {response.text}")

# Usage
access_token = get_access_token("your_client_id", "your_client_secret")
```

### Obtain Access Token - curl - all

```bash
curl -X POST https://api.idaas.com/v1/token \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "grant_type=client_credentials&client_id=your_client_id&client_secret=your_client_secret"
```

### Validate Token - bash - all

```bash
curl -X GET 'https://api.bff.v1.2/developer/ciam/oauth/token/check?access_Token=your_access_token' \
-H 'Authorization: BearerToken'
```

### WebAuthn Registration Response Example - json - all

```json
{
  "RequestId": "0441BD79-92F3-53AA-8657-F8CE4A2B912A",
  "WebAuthnAuthenticatorRegistrationUrl": {
    "RegistrationUrl": "https://012cnaliyunidaas..com./login/webauthn/registration",
    "RegistrationUrlParameters": "eyJhbGciOiJkaXIiLCJlbmMiOiJBMjU2R0NNIiwia2lkIjoia2V5X29ueWNzbXNib3Y1bmV2anlncHgyZnlsbjdhIn0"
  }
}
```

## 常见问题

Q: How do I obtain the initial BearerToken for calling authenticated APIs?
A: First, use the `/v1/token` endpoint with your `client_id` and `client_secret` (from the CIAM console) via the OAuth 2.0 client_credentials flow to get an access token. This token is your BearerToken for subsequent API calls.

Q: Are the CIAM APIs region-specific?
A: Most CIAM APIs (e.g., `/developer/ciam/...`) are global and do not require region selection. However, low-level identity APIs like WebAuthn use regional endpoints (`api.aliyun.com` for China, `api.alibabacloud.com` for international).

Q: What should I do if I receive a 401 Unauthorized error?
A: Verify that your BearerToken is valid and not expired. Ensure the `Authorization: BearerToken` header is correctly formatted (note: it's "BearerToken", not "Bearer <token>"). Also confirm your application has the necessary permissions in the CIAM console.

Q: Can I use standard OpenID Connect libraries with IDaaS OIDC APIs?
A: Yes, IDaaS supports standard OIDC flows. Use the authorization and token endpoints documented in the OIDC API reference with any compliant OIDC client library (e.g., AppAuth, oidc-client).

Q: How do I handle multi-step authentication flows (e.g., password reset)?
A: Follow the sequence: (1) call an initialization API to get a flow ID (`fId`), (2) use that `fId` in subsequent steps (e.g., submitting a new password). Each step returns updated state, and the flow completes when the final action succeeds.