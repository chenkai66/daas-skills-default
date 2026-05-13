---
name: eb-iam
description: |
  This skill covers the EventBridge Identity and Access Management (IAM) APIs for managing service-linked roles (SLRs). It includes functions to check if an SLR exists and to create one when needed. These APIs are essential for granting EventBridge the necessary permissions to interact with other Alibaba Cloud services such as VPC, OSS, or Function Compute.
  
  Trigger: API, SDK, 代码, code, 编程, programming, 调用, 接口, service linked role, IAM, RAM, access management, role creation, permission management, EventBridge role, security API, 身份管理, 访问控制, 服务关联角色, 权限配置, 安全接口
---

# EventBridge 身份与访问管理 (Identity and Access Management)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 管理服务关联角色 (Manage Service Linked Role) | 同步 | Check and create service-linked roles for EventBridge. |

## API 调用模式

### 认证方式
The primary authentication method is **Bearer Token** using an Alibaba Cloud API key.

- Include the header: `Authorization: Bearer <your_api_key>`
- Store your credential in the environment variable: `ALIBABA_CLOUD_ACCESS_KEY_ID` (for programmatic access via SDKs that support it) or use a valid bearer token obtained through Alibaba Cloud’s security token service.
- While RAM-based access keys (AccessKey ID/Secret) are supported in some Alibaba Cloud APIs, the EventBridge IAM endpoints documented here explicitly use bearer token authentication as shown in the official examples.

### 服务端点 (Endpoint)
The APIs use region-agnostic global endpoints based on geography:

- **China regions**: `https://api.aliyun.com/api/eventbridge/2020-04-01/{Action}`
- **International regions**: `https://api.alibabacloud.com/api/eventbridge/2020-04-01/{Action}`

Common regions include `cn-hangzhou`, `cn-shanghai`, and `cn-beijing`, but these specific IAM APIs do not require region-specific routing—the above base URLs handle all requests.

### 同步调用模式
Both `CheckServiceLinkedRoleForProduct` and `CreateServiceLinkedRoleForProduct` follow a synchronous request-response pattern:

1. Send a POST request to the appropriate endpoint with JSON body containing required parameters.
2. Include the `Authorization: Bearer <token>` header.
3. Receive an immediate JSON response indicating success or failure.
4. Parse the `Success`, `Code`, and `Message` fields to determine outcome.
5. For `CheckServiceLinkedRoleForProduct`, inspect the `Data.CheckPass` field to see if the role is authorized.

No polling or streaming is involved—these are standard RESTful synchronous calls.

## 参数参考

### 管理服务关联角色 (Manage Service Linked Role)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| ProductName | string | 取决于操作 | The name of the service-linked role (SLR) for the cloud product. Required for `CreateServiceLinkedRoleForProduct`; optional for `CheckServiceLinkedRoleForProduct`. Example value: `"EventBridgeConnectVPC"` |

## 代码示例

### Check if Service-Linked Role Exists - JSON Request Body

```json
{
  "ProductName": "EventBridgeConnectVPC"
}
```

### Create Service-Linked Role - JSON Request Body

```json
{
  "ProductName": "EventBridgeConnectVPC"
}
```

### CheckServiceLinkedRoleForProduct Response - JSON

```json
{
  "Message": "Success",
  "RequestId": "34AD682D-5B91-5773-8132-AA38C130****",
  "Data": {
    "StsRoleName": "AliyunServiceRoleForEventBridgeConnectVPC",
    "CheckPass": true
  },
  "Code": "Success",
  "Success": true
}
```

### CreateServiceLinkedRoleForProduct Response - JSON

```json
{
  "Message": "success",
  "RequestId": "C36345A1-75F3-5A1A-BFCF-33B8271971FA",
  "Code": "Success",
  "Success": true,
  "HttpCode": 200
}
```

### Call CheckServiceLinkedRoleForProduct via curl - Bash - China

```bash
curl -X POST https://api.aliyun.com/api/eventbridge/2020-04-01/CheckServiceLinkedRoleForProduct \
  -H "Authorization: Bearer YOUR_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"ProductName": "EventBridgeConnectVPC"}'
```

### Call CreateServiceLinkedRoleForProduct via curl - Bash - International

```bash
curl -X POST https://api.alibabacloud.com/api/eventbridge/2020-04-01/CreateServiceLinkedRoleForProduct \
  -H "Authorization: Bearer YOUR_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"ProductName": "EventBridgeConnectVPC"}'
```

## 常见问题

Q: What is a service-linked role (SLR) in EventBridge?
A: A service-linked role is a RAM role that EventBridge automatically uses to access other Alibaba Cloud services (e.g., VPC, OSS, FC) on your behalf. It has predefined permissions and naming conventions like `AliyunServiceRoleForEventBridgeConnectVPC`.

Q: Do I need to create the service-linked role manually?
A: Usually not—EventBridge creates it automatically when you configure a resource that requires cross-service access. However, you can proactively check or create it using these APIs if automation or pre-validation is needed.

Q: What value should I use for ProductName?
A: Use the exact product identifier as defined by Alibaba Cloud. For VPC integration, use `"EventBridgeConnectVPC"`. Refer to official documentation for other integrations.

Q: Why am I getting an authentication error even with a valid token?
A: Ensure your bearer token has sufficient permissions (via RAM policies) to call `eventbridge:*` actions and manage service-linked roles. Also verify the token hasn’t expired.

Q: Are these APIs available in all Alibaba Cloud regions?
A: Yes—the endpoints are global (split by China/international), so you don’t need to specify a region like `cn-hangzhou` in the URL. The same API call works regardless of your resource location.