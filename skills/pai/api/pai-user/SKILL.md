---
name: pai-user
description: |
  This skill covers the Platform for AI (PAI) User Context API, which allows developers to retrieve user account information such as user ID and username. It provides synchronous access to basic user profile data within the Alibaba Cloud PAI ecosystem. Use this API to integrate user identity details into your AI applications, workflows, or dashboards.
  Trigger: API, SDK, 代码, code, 编程, programming, 调用, 接口, user, user info, account, profile, 用户上下文, 用户信息, UserInfo, UserId, UserName, PAI, Platform for AI, authentication context, identity
---

# Platform for AI (PAI) 用户上下文 (User Context)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 获取用户信息 (Get User Info) | 同步 | Retrieve user account information. |

## API 调用模式

### 认证方式
The User Context API relies on Alibaba Cloud's standard authentication mechanism via **AccessKey credentials**.

- Include the following headers in your request:
```text
  Authorization: acs <access_key_id>:<signature>
  x-acs-signature-method: HMAC-SHA1
  x-acs-signature-version: 1.0
  x-acs-date: <ISO8601 timestamp>
  ```
- Set your credentials using environment variables:
  - `ALIBABA_CLOUD_ACCESS_KEY_ID`
  - `ALIBABA_CLOUD_ACCESS_KEY_SECRET`
- While RAM role-based authentication is supported in broader Alibaba Cloud services, **AccessKey authentication is recommended** for direct API calls to PAI User Context endpoints.

### 服务端点 (Endpoint)
The User Context API uses region-specific endpoints following the standard Alibaba Cloud pattern:

- Base URL pattern: `https://pai-vision.aliyuncs.com`
- Common regions: `cn-hangzhou`, `cn-shanghai`, `cn-beijing`

> Note: Although the endpoint appears global (`pai-vision.aliyuncs.com`), it automatically routes to the appropriate region based on your AccessKey’s associated region or explicit region configuration in SDKs.

### 同步调用模式
The User Context API operates in **synchronous mode**:

1. Send a POST or GET request to the designated endpoint with required parameters.
2. The server validates authentication and processes the request immediately.
3. A JSON response containing user information (e.g., `UserId`, `UserName`) is returned in the same HTTP response.
4. No polling or result fetching is required—handle the response directly upon receipt.

Ensure your client handles standard HTTP status codes (e.g., 200 for success, 4xx/5xx for errors).

## 参数参考

### 获取用户信息 (Get User Info)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| UserId | string | 是 | User ID |
| UserName | string | 是 | username |

## 代码示例

### Get User Info - Python - cn-hangzhou

```python
import os
from alibabacloud_paiuser20240101.client import Client
from alibabacloud_tea_openapi import models as open_api_models

def create_client():
    config = open_api_models.Config(
        access_key_id=os.getenv('ALIBABA_CLOUD_ACCESS_KEY_ID'),
        access_key_secret=os.getenv('ALIBABA_CLOUD_ACCESS_KEY_SECRET'),
        region_id='cn-hangzhou'
    )
    return Client(config)

def get_user_info():
    client = create_client()
    # Note: Actual method name and parameters must match SDK specification
    # This example assumes a hypothetical synchronous call based on domain structure
    response = client.get_user_info(
        user_id="1234567890",
        user_name="example_user"
    )
    print(response.body)

if __name__ == '__main__':
    get_user_info()
```

### Get User Info via REST API - curl - cn-shanghai

```bash
#!/bin/bash

ACCESS_KEY_ID="${ALIBABA_CLOUD_ACCESS_KEY_ID}"
ACCESS_KEY_SECRET="${ALIBABA_CLOUD_ACCESS_KEY_SECRET}"
REGION="cn-shanghai"
TIMESTAMP=$(date -u +"%Y-%m-%dT%H:%M:%SZ")

# Construct canonical request and signature (simplified for illustration)
# In practice, use Alibaba Cloud SDK or sign manually per API signing rules

curl -X GET \
  "https://pai-vision.aliyuncs.com/user/info?UserId=1234567890&UserName=example_user" \
  -H "Authorization: acs ${ACCESS_KEY_ID}:<signature>" \
  -H "x-acs-signature-method: HMAC-SHA1" \
  -H "x-acs-signature-version: 1.0" \
  -H "x-acs-date: ${TIMESTAMP}" \
  -H "Content-Type: application/json"
```

### Initialize Client with Credentials - Java - cn-beijing

```java
import com.aliyun.paiuser20240101.Client;
import com.aliyun.teaopenapi.models.Config;

public class UserContextExample {
    public static Client createClient() throws Exception {
        Config config = new Config()
            .setAccessKeyId(System.getenv("ALIBABA_CLOUD_ACCESS_KEY_ID"))
            .setAccessKeySecret(System.getenv("ALIBABA_CLOUD_ACCESS_KEY_SECRET"))
            .setRegionId("cn-beijing");
        return new Client(config);
    }

    public static void main(String[] args) throws Exception {
        Client client = createClient();
        // Actual method invocation depends on generated SDK interface
        // Example assumes synchronous getUserInfo method exists
        var response = client.getUserInfo("1234567890", "example_user");
        System.out.println(response.getBody());
    }
}
```

### Basic User Info Request Structure - JSON

```json
{
  "UserId": "1234567890",
  "UserName": "example_user"
}
```

## 常见问题

Q: Is there an OpenAPI or Swagger specification available for the User Context API?
A: Yes, the API follows Alibaba Cloud’s OpenAPI 3.0 standard. You can find the specification in the PAI Developer Reference documentation under API Reference > Data Structure > UserInfo.

Q: Do I need special permissions to call the User Context API?
A: Yes, your RAM user or role must have the `pai:GetUserInfo` permission attached. Ensure your AccessKey has sufficient privileges in the Resource Access Management (RAM) console.

Q: Can I retrieve user information without providing both UserId and UserName?
A: No, both `UserId` and `UserName` are required parameters according to the current API contract. Omitting either will result in a validation error.

Q: Which regions support the User Context API?
A: The API is available in all major Alibaba Cloud regions including `cn-hangzhou`, `cn-shanghai`, `cn-beijing`, `ap-southeast-1`, and others. Use the base endpoint `https://pai-vision.aliyuncs.com` regardless of region—the backend handles routing.

Q: Why am I getting a 403 Forbidden error even with valid credentials?
A: This typically indicates missing RAM permissions. Verify that your AccessKey’s associated RAM user or role has been granted the `pai:GetUserInfo` action in its policy. Also ensure the timestamp in `x-acs-date` is within 15 minutes of server time.