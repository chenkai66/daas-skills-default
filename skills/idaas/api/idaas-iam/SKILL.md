---
name: idaas-iam
description: |
  This skill covers the IDaaS CIAM (Customer Identity and Access Management) setup APIs for managing application-level API invocation and grant scopes in Alibaba Cloud's Employee Identity and Access Management (EIAM) service. It includes functions to enable/disable Developer API access for applications and configure fine-grained permissions such as user and organizational unit read/manage scopes. Use this skill to automate CIAM configuration during application onboarding or security policy enforcement.
  Trigger: API, SDK, 代码, code, 编程, programming, 调用, 接口, CIAM, access, application, API invoke, IDaaS, EIAM, identity management, grant scope, application configuration, API authorization, instance management, developer API, permission control, Alibaba Cloud IAM, CIAM setup, application security, API access control
---

# IDaaS CIAM 初始化与配置 (CIAM Setup)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 禁用应用API调用 (Disable Application API Invoke) | 同步 | Disables the Developer API feature for an EIAM application. |
| 启用应用API调用 (Enable Application API Invoke) | 同步 | Enables Developer API calls for an EIAM application. |
| 获取应用授权范围 (Get Application Grant Scope) | 同步 | Queries the permissions of the Developer API feature for an EIAM application. |
| 设置应用授权范围 (Set Application Grant Scope) | 同步 | Configures the permissions for the Developer API feature of an EIAM application. |

## API 调用模式

### 认证方式
The primary authentication method is **Bearer Token** using Alibaba Cloud's standard API credential system.

- Include the header: `Authorization: Bearer <your_access_token>`
- The access token is typically derived from your Alibaba Cloud credentials (AccessKey ID and Secret)
- Store your credentials in the environment variable: `ALIBABA_CLOUD_ACCESS_KEY_ID` and `ALIBABA_CLOUD_ACCESS_KEY_SECRET`
- While other auth methods may exist, Bearer Token via standard Alibaba Cloud SDK credential chain is recommended for simplicity and compatibility.

### 服务端点 (Endpoint)
APIs use region-specific endpoints with the following pattern:

```text
https://api.aliyun.com/api/Eiam/2021-12-01/{OperationName}        (for China regions)
https://api.alibabacloud.com/api/Eiam/2021-12-01/{OperationName}  (for international regions)
```

Common regions:
- China: `cn-hangzhou`, `cn-shanghai`, `cn-beijing`
- International: `ap-southeast-1`, `cn-shanghai`

All operations are **synchronous**: send a POST request with JSON body and receive an immediate JSON response containing `RequestId`.

## 参数参考

### 禁用/启用应用API调用 (Disable/Enable Application API Invoke)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| InstanceId | string | 是 | The ID of the instance. |
| ApplicationId | string | 是 | The ID of the application. |

### 获取/设置应用授权范围 (Get/Set Application Grant Scope)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| InstanceId | string | 是 | The ID of the instance. |
| ApplicationId | string | 是 | The ID of the application. |
| GrantScopes | array | 否 | The permissions of the Developer API feature. Valid values: `urn:alibaba:idaas:scope:user:read_all`, `urn:alibaba:idaas:scope:user:manage_all`, `urn:alibaba:idaas:scope:organizational_unit:read_all`, `urn:alibaba:idaas:scope:organizational_unit:manage_all`. |

## 代码示例

### Disable Application API Invoke - curl - china

```bash
curl -X POST https://api.aliyun.com/api/Eiam/2021-12-01/DisableApplicationApiInvoke \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "InstanceId": "idaas-inst-xxxxx",
    "ApplicationId": "app-xxxxx"
  }'
```

### Enable Application API Invoke - curl - international

```bash
curl -X POST https://api.alibabacloud.com/api/Eiam/2021-12-01/EnableApplicationApiInvoke \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "InstanceId": "idaas-inst-xxxxx",
    "ApplicationId": "app-xxxxx"
  }'
```

### Get Application Grant Scope - Python - all

```python
import requests
import os

url = "https://api.aliyun.com/api/Eiam/2021-12-01/GetApplicationGrantScope"
headers = {
    "Authorization": f"Bearer {os.getenv('ALIBABA_CLOUD_ACCESS_TOKEN')}",
    "Content-Type": "application/json"
}
payload = {
    "InstanceId": "idaas-inst-xxxxx",
    "ApplicationId": "app-xxxxx"
}

response = requests.post(url, json=payload, headers=headers)
print(response.json())
```

### Set Application Grant Scope - Java - all

```java
import java.io.*;
import java.net.*;
import java.util.*;

public class SetApplicationGrantScope {
    public static void main(String[] args) throws Exception {
        String url = "https://api.aliyun.com/api/Eiam/2021-12-01/SetApplicationGrantScope";
        URL obj = new URL(url);
        HttpURLConnection con = (HttpURLConnection) obj.openConnection();
        con.setRequestMethod("POST");
        con.setRequestProperty("Authorization", "Bearer " + System.getenv("ALIBABA_CLOUD_ACCESS_TOKEN"));
        con.setRequestProperty("Content-Type", "application/json");
        con.setDoOutput(true);

        String jsonInputString = "{"
            + "\"InstanceId\": \"idaas-inst-xxxxx\","
            + "\"ApplicationId\": \"app-xxxxx\","
            + "\"GrantScopes\": [\"urn:alibaba:idaas:scope:user:read_all\"]"
            + "}";

        try(OutputStream os = con.getOutputStream()) {
            byte[] input = jsonInputString.getBytes("utf-8");
            os.write(input, 0, input.length);
        }

        BufferedReader in = new BufferedReader(new InputStreamReader(con.getInputStream()));
        String inputLine;
        StringBuilder content = new StringBuilder();
        while ((inputLine = in.readLine()) != null) {
            content.append(inputLine);
        }
        in.close();
        con.disconnect();
        System.out.println(content.toString());
    }
}
```

### Response Example - JSON - all

```json
{
  "RequestId": "0441BD79-92F3-53AA-8657-F8CE4A2B912A"
}
```

### Get Grant Scope Response Example - JSON - all

```json
{
  "RequestId": "0441BD79-92F3-53AA-8657-F8CE4A2B912A",
  "ApplicationGrantScope": {
    "GrantScopes": [
      "urn:alibaba:idaas:scope:user:read_all "
    ]
  }
}
```

## 常见问题

Q: What credentials do I need to call these CIAM setup APIs?
A: You need valid Alibaba Cloud credentials (AccessKey ID and Secret) with appropriate RAM permissions for the EIAM service. The SDKs automatically use credentials from environment variables (`ALIBABA_CLOUD_ACCESS_KEY_ID` and `ALIBABA_CLOUD_ACCESS_KEY_SECRET`) or configured profiles.

Q: Are these APIs synchronous or asynchronous?
A: All CIAM setup APIs in this domain are synchronous. You send a POST request and receive the result immediately in the response body.

Q: What are valid values for GrantScopes?
A: Valid grant scope URNs include: `urn:alibaba:idaas:scope:user:read_all`, `urn:alibaba:idaas:scope:user:manage_all`, `urn:alibaba:idaas:scope:organizational_unit:read_all`, and `urn:alibaba:idaas:scope:organizational_unit:manage_all`.

Q: Can I use the same endpoint for both China and international regions?
A: No. Use `api.aliyun.com` for China regions and `api.alibabacloud.com` for international regions. The path and parameters remain the same.

Q: What does the RequestId in the response indicate?
A: The `RequestId` is a unique identifier for the API call, useful for troubleshooting and support inquiries. It does not indicate success or failure—check HTTP status codes and error fields for that.