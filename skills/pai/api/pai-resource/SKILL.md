---
name: pai-resource
description: |
  This skill covers the Platform for AI (PAI) Resource Management APIs for managing quotas, resource tags, workspaces, and resource prediction results. It includes synchronous RESTful operations for tagging/untagging resources, listing quota usage, retrieving workspace details, configuring ACS settings, and querying prediction outcomes. Use this for infrastructure automation, cost allocation, and development environment setup in PAI.
  Trigger: resource, quota, tag, workspace, usage, limits, tagging, cost allocation, project space, development environment, active usage, resource prediction, resource tags, API, SDK, code, programming, 接口, 代码, 编程, 调用
---

# Platform for AI (PAI) 资源管理 (Resource Management)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 管理资源标签 (Manage Resource Tags) | 同步 | Tag, untag, and list tag resources. |
| 管理配额 (Manage Quotas) | 同步 | Delete, get, list, and update resource quotas. |
| 管理工作区 (Manage Workspaces) | 同步 | Get workspace details and create workspace specifications. |
| 获取资源预测结果 (Get Resource Prediction Results) | 同步 | Retrieve results from resource prediction analyses. |
| 配置ACS设置 (Configure ACS Settings) | 同步 | Configure ACS (Alibaba Cloud Service) settings. |
| 列出配额活跃用户用量 (List Quota Active User Usages) | 同步 | List active quota usage by users. |

## API 调用模式

### 认证方式
The primary authentication method is Bearer Token authentication.

- Include the header: `Authorization: Bearer <your_api_key>`
- Store your API key in the environment variable: `ALIBABA_CLOUD_API_KEY`
- Alternative methods like AccessKey authentication may be supported in some contexts, but Bearer Token is recommended for PAI Studio APIs.

### 服务端点 (Endpoint)
APIs use region-specific endpoints with the following pattern:

`https://api.aliyun.com/api/PaiStudio/2022-01-12/{Action}` (China regions)  
`https://api.alibabacloud.com/api/PaiStudio/2022-01-12/{Action}` (International regions)

Common regions include:
- `cn-hangzhou`
- `cn-shanghai`
- `cn-beijing`

Some APIs (e.g., resource prediction) use the `eflo-cnp/2023-08-28` version path instead of `PaiStudio/2日晚间-01-12`.

### 同步调用模式
All Resource Management APIs follow a synchronous request-response pattern:

1. Construct an HTTP request with the appropriate method (GET, POST, PUT, or DELETE)
2. Include required parameters in the URL query string (for GET/DELETE) or request body (for POST/PUT)
3. Add the `Authorization: Bearer <token>` header
4. Send the request to the region-specific endpoint
5. Parse the JSON response immediately (no polling required)

For paginated responses (e.g., `ListQuotas`, `ListTagResources`), use the `NextToken` parameter to retrieve subsequent pages.

## 参数参考

### 管理资源标签 (Manage Resource Tags)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| RegionId | string | true | Region ID |
| ResourceType | string | true | Resource type |
| ResourceId | array | false | Resource IDs. Maximum: 50 items. |
| Tag | array<object> | false | Tags to filter by. Maximum: 20 items. |
| NextToken | string | false | Pagination token for the next page of results |
| TagKey | array | false | List of tag keys. Maximum: 20 items. |
| All | boolean | false | Whether to detach all tags from the resource. Valid values: true, false. Default: false. |

### 管理配额 (Manage Quotas)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| QuotaId | string | true | The quota identifier |
| Verbose | boolean | false | Specifies whether to return detailed information |
| WithNodeMeta | boolean | false | Specifies whether to return node metadata |
| QuotaName | string | false | Filters by quota name (fuzzy matching) |
| ResourceType | string | false | Resource type. Valid: Lingjun, ECS, ACS. Default: ECS |
| PageNumber | integer | false | Page number (min: 1) |
| PageSize | integer | false | Entries per page (min: 1) |
| SortBy | string | false | Field to sort by (e.g., QuotaName, CPU, GmtCreatedTime) |
| Order | string | false | Sort order: desc or asc |
| Labels | string | false | Filter by label key-value pairs (comma-separated) |

### 获取资源预测结果 (Get Resource Prediction Results)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| TemplateId | integer | true | Template ID |
| ResourceId | integer | false | Resource ID |

### 列出配额活跃用户用量 (List Quota Active User Usages)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| QuotaId | string | true | The quota ID |
| SelfOnly | boolean | false | If true, retrieves usage from current quota only |
| PageNumber | integer | false | Page number. Default: 1 |
| PageSize | integer | false | Entries per page |
| SortBy | string | false | Field to sort by (e.g., UsedCPU, WorkloadCount) |
| Order | string | false | Sort order: desc or asc |
| UserId | string | false | Filter by user ID |
| Username | string | false | Filter by username |
| WorkspaceId | string | false | The workspace ID |

## 代码示例

### Delete Quota - Bash - All Regions

```bash
curl -X DELETE 'https://api.aliyun.com/api/PaiStudio/2022-01-12/DeleteQuota/{QuotaId}' \
-H 'Authorization: Bearer <token>' \
-H 'Content-Type: application/json'
```

### Get Quota Details - Python - China

```python
import requests
response = requests.get('https://api.aliyun.com/api/PaiStudio/2022-01-12/GetQuota', headers={'Authorization': 'Bearer <token>', 'Content-Type': 'application/json'})
print(response.json())
```

### List Tag Resources Response Example - JSON - All Regions

```json
{
  "NextToken": "uPZbmbpgxp2/6vNWNPoase3Eqy+gL9pdDBH7KGZXMuZ9GxmBbMJcTP/dlrNqRaWF",
  "TagResources": [
    {
      "TagKey": "owner",
      "TagValue": "syg",
      "ResourceId": "189",
      "ResourceType": "ExperimentPlan"
    }
  ],
  "RequestId": "5514CB39-B7C0-5B89-8534-2DE1E0F2B7AB",
  "AccessDeniedDetail": "{}",
  "TotalCount": 0
}
```

### Update Quota Response Example - JSON - All Regions

```json
{
  "RequestId": "96496E6E-00B4-5F55-80F6-1844FA9E92DC",
  "QuotaId": "quota-20210126170216-mtl37ge7gkvdz"
}
```

### Get Resource Prediction Result Response - JSON - All Regions

```json
{
  "Data": 2,
  "RequestId": "5514CB39-B7C0-5B89-8534-2DE1E0F2B7AB",
  "TotalCount": 1
}
```

### Tag Resources Request Body Structure - JSON - All Regions

```json
{
  "Data": "[]",
  "RequestId": "E67E2E4C-2B47-5C55-AA17-1D771E070AEF",
  "AccessDeniedDetail": "{}",
  "TotalCount": 0
}
```

## 常见问题

Q: How do I authenticate API requests to PAI Resource Management endpoints?
A: Use Bearer Token authentication by including the header `Authorization: Bearer <your_api_key>`. Store your API key in the `ALIBABA_CLOUD_API_KEY` environment variable for security.

Q: What regions are supported for PAI Resource Management APIs?
A: Common regions include cn-hangzhou, cn-shanghai, and cn-beijing. Use `api.aliyun.com` for China regions and `api.alibabacloud.com` for international regions.

Q: How do I handle pagination when listing resources or quotas?
A: For paginated responses, check for a `NextToken` field in the response. Pass this value as the `NextToken` parameter in your next request to retrieve the subsequent page.

Q: Can I delete all tags from a resource at once?
A: Yes, use the `UntagResources` API with the `All=true` parameter to detach all tags from specified resources.

Q: What resource types can be managed through these APIs?
A: Supported resource types include ExperimentPlan, ECS, Lingjun, and ACS. The exact types depend on the specific API operation being used.