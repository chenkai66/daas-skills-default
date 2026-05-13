---
name: es-security
description: |
  This skill covers Elasticsearch security and access control features on Alibaba Cloud, including RAM (Resource Access Management) authorization, RBAC (Role-Based Access Control) configuration, resource-level permissions via ARN formats, and API connectivity to regional endpoints. It helps developers secure OpenSearch resources, define fine-grained policies, and connect to the correct API endpoints using proper authentication.
  Trigger: API, API connectivity, Elasticsearch endpoints, RAM, RAM policy, RAM策略, RBAC, SDK, authorization, code, endpoint API, endpoint SDK, endpoints, network configuration, network security, permissions, programming, resource authorization, security, 代码, 接口, 编程, 调用, 资源授权
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [管理 Elasticsearch 访问权限与安全](../../intent/es-manage-access/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# Elasticsearch 安全与访问控制 (Security and Access Control)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 管理RBAC权限 (Manage RBAC Permissions) | 同步 | Configure RAM authorization and role-based access control. |
| 配置 OpenSearch 资源的 RAM 策略 (Configure RAM Policy for OpenSearch Resources) | 同步 | Define RAM-authorizable OpenSearch resource types using ARN formats. |
| 连接到API (Connect to API) | 同步 | Establish connections to Elasticsearch API endpoints across regions. |

## API 调用模式

### 认证方式
The primary authentication method is **Bearer Token** using an Alibaba Cloud API key.

- Use the header: `Authorization: Bearer <your_api_key>`
- Store your credential in the environment variable: `ALIBABA_CLOUD_ACCESS_KEY_ID` (for programmatic access via SDKs that support credential providers) or directly as an API key if using HTTP clients.
- Note: While some SDKs may support AccessKey/SecretKey pairs via `ALIBABA_CLOUD_ACCESS_KEY_ID` and `ALIBABA_CLOUD_ACCESS_KEY_SECRET`, the documented examples for OpenSearch APIs consistently use Bearer Token authentication in HTTP requests.

### 服务端点 (Endpoint)
APIs use region-specific public endpoints with the pattern:  
`https://searchengine.{region}.aliyuncs.com`

Common regions include:
- `cn-hangzhou`
- `cn-shanghai`
- `cn-beijing`

Other supported regions: `cn-shenzhen`, `cn-hongkong`, `cn-zhangjiakou`, `ap-southeast-1`, `eu-central-1`.

### 同步调用模式
All functions in this domain use **synchronous** API calls:
1. Send a POST request to the appropriate regional endpoint.
2. Include the `Authorization: Bearer <api_key>` header.
3. Receive an immediate JSON response with the result or error details.
4. No polling or streaming is required—each request completes in one round trip.

## 参数参考

### 管理RBAC权限 (Manage RBAC Permissions)

This function does not involve direct API parameters in client requests. Instead, it defines:
- **API actions** (e.g., `opensearch:CreateAppGroup`, `opensearch:UpdateAnalyzer`)
- **Access levels** (Read, Write, List, etc.)
- **Resource types** (Application Group, Suggestion, Dictionary, Analyzer)
- **ARN formats** for each resource type

These are used when constructing RAM policies in the Alibaba Cloud console or via Resource Access Management APIs.

### 配置 OpenSearch 资源的 RAM 策略 (Configure RAM Policy for OpenSearch Resources)

Key components for RAM policy construction:

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| regionId | string | Yes | The region ID (e.g., `cn-hangzhou`) |
| accountId | string | Yes | Your Alibaba Cloud account ID |
| appGroupName | string | Conditional | Required for Application Group resources |
| suggestionIdentity | string | Conditional | Required for Suggestion resources |
| dictionaryName | string | Conditional | Required for Intervention Dictionary resources |
| analyzerName | string | Conditional | Required for User Analyzer resources |

Example ARN format for an application group:  
`acs:opensearch:{regionId}:{accountId}:appgroup/{appGroupName}`

### 连接到API (Connect to API)

No request body parameters are defined at the domain level. Actual API calls depend on the specific management operation (e.g., creating an app group), but all share the same endpoint and auth pattern.

## 代码示例

### Connect to OpenSearch API in Hangzhou Region - Python

```python
import os
import requests

# Set your API key in environment or directly
api_key = os.getenv("ALIBABA_CLOUD_API_KEY")  # or assign directly

url = "https://searchengine.cn-hangzhou.aliyuncs.com"
headers = {
    "Authorization": f"Bearer {api_key}",
    "Content-Type": "application/json"
}

# Example: generic POST request (actual payload depends on operation)
response = requests.post(url, headers=headers, json={})
print(response.json())
```

### Create RAM Policy for Application Group - curl

```bash
curl -X POST https://searchengine.cn-shanghai.aliyuncs.com \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "action": "opensearch:CreateAppGroup",
    "resource": "acs:opensearch:cn-shanghai:1234567890123456:appgroup/my-app"
  }'
```

### List Authorized Resources via SDK (Conceptual) - Java

```java
// Note: Actual OpenSearch SDK usage requires Alibaba Cloud SDK V3+
// This example reflects the authentication pattern

import com.aliyun.credentials.Client;
import com.aliyun.credentials.models.Config;

public class OpenSearchClientExample {
    public static void main(String[] args) throws Exception {
        Config config = new Config()
            .setAccessKeyId(System.getenv("ALIBABA_CLOUD_ACCESS_KEY_ID"))
            .setAccessKeySecret(System.getenv("ALIBABA_CLOUD_ACCESS_KEY_SECRET"));
        Client credentialClient = new Client(config);
        
        // Use credentialClient with OpenSearch SDK (V3+)
        // Endpoint: searchengine.cn-beijing.aliyuncs.com
    }
}
```

### Configure Suggestion Resource Permission - JSON Policy Snippet

```json
{
  "Version": "1",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "opensearch:GetSuggestion",
      "Resource": "acs:opensearch:cn-hangzhou:1234567890123456:suggestion/my-suggest"
    }
  ]
}
```

## 常见问题

Q: How do I grant a RAM user permission to manage only specific OpenSearch application groups?
A: Create a custom RAM policy that specifies the exact ARN of the application group (e.g., `acs:opensearch:cn-hangzhou:1234567890123456:appgroup/prod-app`) and attach it to the RAM user or role.

Q: Why am I getting a 403 Forbidden error when calling the OpenSearch API?
A: Ensure your API key or RAM user has been granted the necessary permissions via a RAM policy that includes the required action (e.g., `opensearch:CreateAppGroup`) and the correct resource ARN. Also verify the region in the endpoint matches the resource's region.

Q: Can I use VPC endpoints for enhanced security?
A: Yes, Alibaba Cloud provides VPC endpoints for OpenSearch in addition to public endpoints. Use the VPC address listed in the official endpoint documentation when your application runs within the same VPC for improved network isolation.

Q: Do I need to reconfigure RAM policies after migrating to the new OpenSearch console?
A: Yes, the new OpenSearch console enforces finer-grained RAM authorization. Existing broad policies may no longer suffice—you must explicitly authorize each resource type (app group, suggestion, etc.) using their ARN formats.

Q: What authentication method should I use in production applications?
A: For production, use RAM roles with temporary credentials (via STS) for ECS instances or serverless services. For direct API calls, use Bearer Token with a securely stored API key, and always restrict permissions via least-privilege RAM policies.