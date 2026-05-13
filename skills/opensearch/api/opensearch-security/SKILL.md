---
name: opensearch-security
description: |
  This skill covers OpenSearch security and authentication features on Alibaba Cloud, including RBAC permission management via RAM, API endpoint connectivity, and authentication configuration using SDKs (e.g., C# Config class). It explains how to securely connect to OpenSearch APIs using AccessKey or STS tokens, configure endpoints by region, and apply role-based access control policies. 
  Trigger: API, API access, API endpoints, IAM, RAM, RBAC, SDK, access control, authentication, authorization, code, config class, connection settings, connectivity, endpoints, network security, permission, programming, role, security policy, 代码, 接口, 编程, 调用
---

# OpenSearch 安全与认证 (Security and Authentication)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 管理RBAC权限 (Manage RBAC Permissions) | 同步 | Configure RAM authorization and role-based access control. |
| 连接OpenSearch API (Connect to OpenSearch API) | 同步 | Configure authentication settings using C# Config class. |
| 连接API端点 (Connect to API Endpoints) | 同步 | Configure and connect to OpenSearch API endpoints. |

## API 调用模式

### 认证方式
The primary authentication method is **AccessKey-based authentication** using Alibaba Cloud credentials.

- Use the `Authorization` header with signature-based requests, or configure credentials directly in the SDK.
- For C# SDK, set `Type = "access_key"` and provide `AccessKeyId` and `AccessKeySecret`.
- Store credentials securely using environment variables:
  - `ALIBABA_CLOUD_ACCESS_KEY_ID`
  - `ALIBABA_CLOUD_ACCESS_KEY_SECRET`
  - (For STS) `ALIBABA_CLOUD_SECURITY_TOKEN`
- STS (Security Token Service) is also supported for temporary credentials by setting `Type = "sts"` and providing the `SecurityToken`.

### 服务端点 (Endpoint)
OpenSearch API endpoints follow the pattern:  
`https://searchengine.{region}.aliyuncs.com`

Common regions include:
- `cn-hangzhou`
- `cn-shanghai`
- `cn-beijing`

Other available regions: `cn-shenzhen`, `cn-hongkong`, `cn-zhangjiakou`, `ap-southeast-1`, `eu-central-1`.

Use the public endpoint for internet access or VPC endpoint for internal Alibaba Cloud network access (not listed here but available in console).

### 同步调用模式
All OpenSearch security and authentication APIs use **synchronous** request-response patterns:
- Send a single HTTP(S) request (typically POST or GET).
- Receive an immediate JSON response.
- No polling or streaming is required.
- Errors are returned with standard HTTP status codes (e.g., 403 for permission denied, 401 for invalid credentials).

## 参数参考

### 连接OpenSearch API (Connect to OpenSearch API)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| Endpoint | string | false | The OpenSearch API endpoint. Omit the http:// or https:// prefix — the protocol is set separately by the Protocol parameter. |
| Protocol | string | false | The request protocol. Valid values: HTTP, HTTPS. |
| Type | string | false | The authentication method. Valid values: access_key (Alibaba Cloud account or RAM user) and sts (Security Token Service). |
| AccessKeyId | string | false | The AccessKey ID used to access OpenSearch. |
| AccessKeySecret | string | false | The AccessKey secret used to access OpenSearch. |
| SecurityToken | string | false | The security token for Security Token Service (STS) authentication. Required only when Type is set to sts. |
| UserAgent | string | false | Custom user agent information. Leave blank in most cases. |

## 代码示例

### C# Config Class Definition - C# - all

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using Tea;

public class Config : TeaModel
{
    [NameInMap("endpoint")]
    [Validation(Required = false)]
    public string Endpoint { get; set; }

    [NameInMap("protocol")]
    [Validation(Required = false)]
    public string Protocol { get; set; }

    [NameInMap("type")]
    [Validation(Required = false)]
    public string Type { get; set; }

    [NameInMap("securityToken")]
    [Validation(Required = false)]
    public string SecurityToken { get; set; }

    [NameInMap("accessKeyId")]
    [Validation(Required = false)]
    public string AccessKeyId { get; set; }

    [NameInMap("accessKeySecret")]
    [Validation(Required = false)]
    public string AccessKeySecret { get; set; }

    [NameInMap("userAgent")]
    [Validation(Required = false)]
    public string UserAgent { get; set; }
}
```

### Connect Using AccessKey - C# - all

```csharp
var config = new Config
{
    Endpoint        = "<your-endpoint>",
    Protocol        = "HTTPS",
    Type            = "access_key",
    AccessKeyId     = Environment.GetEnvironmentVariable("ALIBABA_CLOUD_ACCESS_KEY_ID"),
    AccessKeySecret = Environment.GetEnvironmentVariable("ALIBABA_CLOUD_ACCESS_KEY_SECRET"),
};
```

### Connect Using STS Token - C# - all

```csharp
var config = new Config
{
    Endpoint        = "<your-endpoint>",
    Protocol        = "HTTPS",
    Type            = "sts",
    AccessKeyId     = Environment.GetEnvironmentVariable("ALIBABA_CLOUD_ACCESS_KEY_ID"),
    AccessKeySecret = Environment.GetEnvironmentVariable("ALIBABA_CLOUD_ACCESS_KEY_SECRET"),
    SecurityToken   = Environment.GetEnvironmentVariable("ALIBABA_CLOUD_SECURITY_TOKEN"),
};
```

### Example Endpoint Usage - Bash - cn-hangzhou

```bash
# Example curl call (requires proper signature; shown for endpoint reference only)
curl -X POST "https://searchengine.cn-hangzhou.aliyuncs.com/api/v1/..." \
  -H "Content-Type: application/json" \
  -H "Authorization: <signed-auth-header>"
```

> **Note**: Actual API calls require request signing per Alibaba Cloud standards. Use official SDKs for automatic signature handling.

## 常见问题

Q: How do I grant fine-grained permissions to OpenSearch resources?
A: Use Alibaba Cloud RAM to create custom policies that specify allowed API actions (e.g., `opensearch:ListInstances`, `opensearch:UpdateInstance`) and attach them to RAM users or roles. Refer to the RAM authorization documentation for supported actions and resource formats.

Q: Can I use temporary credentials from STS to access OpenSearch APIs?
A: Yes. Set the authentication `Type` to `"sts"` in the C# Config class and provide the `AccessKeyId`, `AccessKeySecret`, and `SecurityToken` obtained from STS. This is recommended for applications running on ECS instances with instance RAM roles.

Q: What protocol should I use for secure communication?
A: Always use `HTTPS` (set `Protocol = "HTTPS"`) in production environments. HTTP is only for testing or internal trusted networks and is not recommended.

Q: Where can I find the correct endpoint for my OpenSearch instance?
A: The endpoint depends on your instance region. Use `searchengine.{region}.aliyuncs.com` (e.g., `searchengine.cn-hangzhou.aliyuncs.com`). You can also find the exact endpoint in the Alibaba Cloud OpenSearch console under instance details.

Q: Why am I getting a 403 error when calling the API?
A: A 403 error typically indicates insufficient permissions. Verify that your RAM user or role has been granted the necessary OpenSearch API permissions via a RAM policy, and that the credentials are correctly configured in your SDK.