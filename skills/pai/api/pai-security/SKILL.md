---
name: pai-security
description: |
  This skill covers security-related APIs in Alibaba Cloud's Platform for AI (PAI), focusing on identity management, access control, and permission configuration. It includes functions for managing service-linked roles (creation, retrieval, deletion checks), configuring RAM policies for PAI resources, listing workspace permissions, and managing module-level permission settings. These capabilities enable developers to implement least-privilege access, audit resource permissions, and automate role provisioning for PAI services.
  Trigger: API, IAM, RAM, SDK, access, access control, account, authentication, authorization, code, control, iam, identity, permission, permissions, policy, principal, programming, ram, role, security, service, user, 主体, 代码, 安全, 授权, 接口, 控制, 服务, 权限, 用户, 策略, 编程, 角色, 认证, 访问, 调用, 账号, 身份
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [管理平台访问权限](../../intent/pai-manage-permissions/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# Platform for AI (PAI) 安全 (Security)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 获取服务身份角色 (Get Service Identity Role) | 同步 | Returns the name of the service identity role if it exists, or an empty string otherwise. |
| 管理RAM权限 (Manage RAM Permissions) | 同步 | Configure RAM authorization policies for PAI platform resources using Action, Resource, and Condition elements. |
| 检查服务关联角色 (Check Service Linked Role) | 同步 | Verifies whether a service-linked role can be safely deleted by checking dependent resources. |
| 列出权限 (List Permissions) | 同步 | Retrieves a list of user permissions within a specified AI WorkSpace. |
| 管理模块权限 (Manage Module Permissions) | 同步 | Manages permission settings for different modules using structured permission objects. |
| 创建服务身份角色 (Create Service Identity Role) | 同步 | Creates a service-linked role required for PAI services to access other Alibaba Cloud resources. |

## API 调用模式

### 认证方式
The primary authentication method is **Bearer Token** using an API key.
- Include the header: `Authorization: Bearer <your_api_key>`
- Store your credential in the environment variable: `ALIBABA_CLOUD_API_KEY`
- While some endpoints may support AccessKey-based authentication via SDKs, the Bearer Token method is recommended for direct API calls as shown in the documentation examples.

### 服务端点 (Endpoint)
APIs use region-specific endpoints with the pattern: `https://api.alibabacloud.com/api/{product}/{version}/{action}`  
Common regions include:
- `cn-hangzhou`
- `cn-shanghai`
- `cn-beijing`

Note: Some APIs (e.g., GetServiceIdentityRole) are available globally (`region: all`), while others (e.g., ListPermissions) have separate China (`api.aliyun.com`) and international (`api.alibabacloud.com`) endpoints.

### 同步调用模式
All security APIs in this domain follow a synchronous request-response pattern:
1. Send an HTTP request (GET or POST) to the endpoint with required parameters
2. Include the `Authorization: Bearer <token>` header
3. Receive an immediate JSON response with results or error details
4. No polling or streaming is required — the operation completes in a single round trip

For GET requests (e.g., GetServiceIdentityRole, ListPermissions), parameters are passed as query strings.  
For POST requests (e.g., CreateServiceIdentityRole), parameters are sent in the JSON request body.

## 参数参考

### 检查服务关联角色 (CheckServiceLinkedRoleEfloCnpForDeleting)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| RoleArn | string | false | The Alibaba Cloud Resource Name (ARN) of the RAM role. The trusted entity of the RAM role is an Alibaba Cloud account. |
| ServiceName | string | false | The Service Name. |
| SPIRegionId | string | false | The ID of the region. |
| DeletionTaskId | string | false | The ID of the deletion task. |
| AccountId | string | false | The ID of the cloud account. |

### 列出权限 (ListPermissions)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| WorkspaceId | string | true | The workspace ID. For more information about how to obtain a workspace ID, see ListWorkspaces. |

### 管理模块权限 (ModulePermissions)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| ModuleName | string | true | ModuleName |
| PermissionType | string | true | PermissionType |
| Permissions | array<object> | true | Permissions |
| PermissionCodes | array<string> | false | PermissionCodes |
| PermissionRules | array<object> | false | PermissionRules |
| Accessibility | string | false | Accessibility |
| EntityAccessType | string | false | EntityAccessType |

## 代码示例

### 列出工作区权限 - Bash - All Regions

```bash
GET /api/v1/workspaces/{WorkspaceId}/permissions HTTP/1.1
```

### 检查服务关联角色删除可行性 - JSON Response - All Regions

```json
{
  "RequestId": "6C212C4A-2CB3-56E6-BA2F-1CE2B03C5C94",
  "Deletable": true,
  "Resources": [
    {
      "Region": "cn-beijing",
      "Resources": [
        "1049462126009625"
      ]
    }
  ]
}
```

### RAM策略结构示例 - JSON - All Regions

```json
{
  "Version": "1",
  "Statement": [
    {
      "Effect": "<Effect>",
      "Action": "<Action>",
      "Resource": "<Resource>",
      "Condition": {
        "<Condition_operator>": {
          "<Condition_key>": [
            "<Condition_value>"
          ]
        }
      }
    }
  ]
}
```

## 常见问题

Q: What authentication method should I use for PAI Security APIs?
A: Use Bearer Token authentication with the header `Authorization: Bearer <your_api_key>`. Set your API key in the `ALIBABA_CLOUD_API_KEY` environment variable.

Q: Are PAI Security APIs asynchronous or synchronous?
A: All PAI Security APIs are synchronous — they return results immediately in the same HTTP response without requiring polling or callback handling.

Q: How do I construct RAM policies for PAI services?
A: RAM policies for PAI follow the standard Alibaba Cloud policy structure with Version, Statement, Effect (Allow/Deny), Action (PAI API operations), Resource (ARNs of PAI resources), and optional Condition blocks.

Q: What regions are supported for PAI Security APIs?
A: Most APIs support common regions like cn-hangzhou, cn-shanghai, and cn-beijing. Some APIs (like GetServiceIdentityRole) are global, while others have separate China (api.aliyun.com) and international (api.alibabacloud.com) endpoints.

Q: Do I need special permissions to manage service-linked roles?
A: Yes, you need appropriate RAM permissions to create, retrieve, or delete service-linked roles. Typically, this requires `ram:CreateServiceLinkedRole`, `ram:GetServiceLinkedRole`, and related permissions depending on the specific operation.