---
name: opensearch-application
description: |
  This skill covers the OpenSearch Application Management API for Alibaba Cloud, enabling developers to manage application groups, indexes, index versions, sort scripts, and recovery records. It includes synchronous RESTful APIs for retrieving, listing, modifying, and deleting OpenSearch resources such as applications, index configurations, and versioned artifacts. Use this skill to automate deployment, configuration, and operational tasks in OpenSearch environments.
  Trigger: API, SDK, app group, application, application configuration, code, commodity code, deployment, index, index configuration, index file, index lifecycle, index partition, index recovery, index version, programming, sort script, 代码, 接口, 编程, 调用
---

# OpenSearch 应用管理 (Application Management)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 描述应用组 (Describe App Group) | 同步 | Query an OpenSearch application. |
| 列出排序脚本 (List Sort Scripts) | 同步 | Lists all sort scripts for a specified application version. |
| 管理应用 (Manage Application) | 同步 | Provides a list of API operations for OpenSearch application management. |
| 列出索引恢复记录 (List Index Recover Records) | 同步 | Lists data recovery records for an index in OpenSearch. |
| 管理索引版本 (Manage Index Version) | 同步 | Get, delete, and modify index versions. |
| 管理索引 (Manage Index) | 同步 | Retrieves a list of indexes or details of an index table version. |
| 获取索引版本详情 (Get Index Version Details) | 同步 | Retrieves the details of an index version file. |

## API 调用模式

### 认证方式
The primary authentication method is **Bearer Token**.

- Include the header: `Authorization: Bearer <your_access_token>`
- Store your token in the environment variable: `ALIBABA_CLOUD_ACCESS_TOKEN`
- While some endpoints may support other methods (e.g., API key in header), Bearer Token is consistently used across all documented examples and is recommended.

### 服务端点 (Endpoint)
OpenSearch Application Management APIs use region-specific base URLs:

- China regions: `https://api.aliyun.com/api/OpenSearch/2017-12-25` or `https://api.aliyun.com/api/searchengine/2021-10-25`
- International regions: `https://api.alibabacloud.com/api/OpenSearch/2017-12-25` or `https://api.alibabacloud.com/api/searchengine/2021-10-25`

Some index-related operations use path-based endpoints under `/openapi/ha3/...` without a fixed domain prefix, but still require the same Bearer Token authentication.

Common regions include:
- `cn-hangzhou`
- `cn-shanghai`
- `cn-beijing`

### 同步调用模式
All functions in this domain use **synchronous** API calls:

1. Send an HTTP request (GET, DELETE, or PUT) to the appropriate endpoint with required parameters.
2. Include the `Authorization: Bearer <token>` header.
3. Receive an immediate JSON response with the result or error details.
4. No polling or streaming is required—responses are returned directly.

For example:
- `GET /DescribeAppGroup` returns application group details instantly.
- `DELETE /versions/{versionName}` immediately deletes the specified index version.
- `PUT /index-version` rolls back an index version and returns the result synchronously.

## 参数参考

### 描述应用组 (Describe App Group)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| appGroupIdentity | string | 是 | The application name. |

### 列出排序脚本 (List Sort Scripts)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| appGroupIdentity | string | 是 | The name or ID of the application. |
| appVersionId | string | 是 | The ID of the application version. |

### 列出索引恢复记录 (List Index Recover Records)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| indexName | string | 是 | The index name. |
| instanceId | string | 否 | The instance ID. |

### 管理索引版本 (Manage Index Version)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| instanceId | string | 是 | The instance ID. |
| indexName | string | 是 | The index name. |
| versionName | string | 是 | The name of the version. |
| fileName | string | 是 (for GetFile) | The full path of the file. |
| clusterName | string | 是 (for GetIndexVersion) | The name of the cluster. |
| body | array<object> | 否 (for ModifyIndexVersion) | The request body containing index rollback instructions. |

### 管理索引 (Manage Index)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| instanceId | string | 是 | The instance ID. |
| indexName | string | 是 (for GetIndex) | The index name. |
| newMode | boolean | 否 | Specifies whether to use the new version of the console page. |
| catalog | string | 否 | The ID of the data catalog for the DLF data source. |
| database | string | 否 | The database of the DLF data source. |
| table | string | 否 | The data table of the DLF data source. |

## 代码示例

### Describe App Group - Python - China

```python
import requests

url = "https://api.aliyun.com/api/OpenSearch/2017-12-25/DescribeAppGroup"
headers = {
    "Authorization": "Bearer <your_access_token>",
    "Content-Type": "application/json"
}

response = requests.get(url, headers=headers)
print(response.json())
```

### List Indexes - Python - China

```python
import requests
response = requests.get('https://api.aliyun.com/api/searchengine/2021-10-25/ListIndexes', headers={'Authorization': 'Bearer <token>'})
print(response.json())
```

### Delete Index Version - Bash - All Regions

```bash
curl -X DELETE 'https://api.aliyun.com/openapi/ha3/instances/ose-test1/indexes/my_index/versions/version1' \
-H 'Authorization: Bearer <token>'
```

### List Sort Scripts - HTTP Request Pattern

```http
GET /v4/openapi/app-groups/{appGroupIdentity}/apps/{appVersionId}/sort-scripts HTTP/1.1
```

### Get Index Version Details - Bash - All Regions

```bash
GET /openapi/ha3/instances/ose-test1/indexes/index1/versions/version1?fileName=/root/test.txt
```

### Modify Index Version (Rollback) - Bash - All Regions

```bash
PUT /openapi/ha3/instances/ha3_instance_name/clusters/test_cluster/index-version
[
  {
    "indexName": "index1",
    "version": "123456",
    "buildDeployId": "20201010"
  },
  {
    "indexName": "index1",
    "version": "123456",
    "buildDeployId": "20201010"
  }
]
```

## 常见问题

Q: What authentication method should I use for OpenSearch Application Management APIs?
A: Use Bearer Token authentication with the header `Authorization: Bearer <your_access_token>`. Set your token via the `ALIBABA_CLOUD_ACCESS_TOKEN` environment variable.

Q: Are these APIs asynchronous or synchronous?
A: All Application Management APIs in this domain are synchronous—you receive the full response immediately after making the request.

Q: How do I specify the region for my API calls?
A: Use `api.aliyun.com` for China regions (e.g., cn-hangzhou) and `api.alibabacloud.com` for international regions. Some index management endpoints use relative paths (`/openapi/ha3/...`) but still require region-appropriate base domains.

Q: Can I manage multiple index versions programmatically?
A: Yes. You can list, retrieve details, delete, and roll back index versions using the Manage Index Version APIs, which require `instanceId`, `indexName`, and `versionName`.

Q: What parameters are required to list sort scripts?
A: You must provide both `appGroupIdentity` (application name or ID) and `appVersionId` (the specific version ID) to list available sort scripts.