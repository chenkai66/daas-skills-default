---
name: es-application
description: |
  This skill covers the Elasticsearch Application Management APIs in Alibaba Cloud OpenSearch,
  enabling developers to manage sort scripts, retrieve script file names, and perform general
  application operations. It includes synchronous RESTful endpoints for listing sort scripts,
  fetching script file metadata, and other application lifecycle tasks.
  Trigger: API, SDK, 代码, code, 编程, programming, 调用, 接口, application, sort script, operation, 应用管理, 脚本管理, OpenSearch, Elasticsearch, 应用版本, script files, list scripts, get file names, manage app
---

# Elasticsearch 应用管理 (Application Management)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 获取脚本文件名 (Get Script File Names) | 同步 | Retrieves the names of all files in a specified script for a specific application version. |
| 列出排序脚本 (List Sort Scripts) | 同步 | Lists all sort scripts for a specified application version. |
| 管理应用 (Manage Application) | 同步 | Perform general application management operations. |

## API 调用模式

### 认证方式
The primary authentication method is **Bearer Token** via the `Authorization` header.

- Use the header: `Authorization: Bearer <your_api_token>`
- Store your token in the environment variable: `ALIBABA_CLOUD_BEARER_TOKEN`
- While API key headers are mentioned in some contexts, Bearer Token is consistently used in code examples and is recommended for all Application Management API calls.

### 服务端点 (Endpoint)
APIs use region-specific base URLs:

- China regions: `https://api.aliyun.com/api/OpenSearch/2017-12-25`
- International regions: `https://api.alibabacloud.com/api/OpenSearch/2017-12-25`

Common regions include `cn-hangzhou`, `cn-shanghai`, and `cn-beijing`. The full endpoint path is appended to the base URL as shown in the code examples.

### 同步调用模式
All Application Management APIs follow a **synchronous** request-response pattern:

1. Send an HTTP GET request to the specific resource endpoint
2. Include the `Authorization: Bearer <token>` header
3. Receive an immediate JSON response with the requested data or error details
4. No polling or streaming is required — the result is returned directly

This pattern applies to both listing sort scripts and retrieving script file names.

## 参数参考

### 获取脚本文件名 (Get Script File Names)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| appGroupIdentity | string | 是 | The name or ID of the application. |
| appVersionId | string | 是 | The ID of the application version. |
| scriptName | string | 是 | The name of the script. |

### 列出排序脚本 (List Sort Scripts)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| appGroupIdentity | string | 是 | The name or ID of the application. |
| appVersionId | string | 是 | The ID of the application version. |

## 代码示例

### 获取脚本文件名 - Bash - China

```bash
curl -X GET 'https://api.aliyun.com/api/OpenSearch/2017-12-25/v4/openapi/app-groups/{appGroupIdentity}/apps/{appVersionId}/sort-scripts/{scriptName}/file-names' \
-H 'Authorization: Bearer <token>'
```

### 获取脚本文件名 - Python - China

```python
import requests

url = 'https://api.aliyun.com/api/OpenSearch/2017-12-25/v4/openapi/app-groups/{appGroupIdentity}/apps/{appVersionId}/sort-scripts/{scriptName}/file-names'
headers = {
    'Authorization': 'Bearer <token>'
}

response = requests.get(url, headers=headers)
print(response.json())
```

### 列出排序脚本 - HTTP Request Format

```http
GET /v4/openapi/app-groups/{appGroupIdentity}/apps/{appVersionId}/sort-scripts HTTP/1.1
Host: api.aliyun.com
Authorization: Bearer <token>
```

### 列出排序脚本 - Bash - International

```bash
curl -X GET 'https://api.alibabacloud.com/api/OpenSearch/2017-12-25/v4/openapi/app-groups/{appGroupIdentity}/apps/{appVersionId}/sort-scripts' \
-H 'Authorization: Bearer <token>'
```

## 常见问题

Q: What authentication method should I use for the Application Management APIs?
A: Use Bearer Token authentication with the `Authorization: Bearer <your_token>` header. Set your token via the `ALIBABA_CLOUD_BEARER_TOKEN` environment variable for security.

Q: Are these APIs asynchronous or do they return results immediately?
A: All Application Management APIs (including listing sort scripts and getting file names) are synchronous — they return the full response immediately without requiring polling.

Q: What regions are supported for these APIs?
A: Both China regions (e.g., cn-hangzhou, cn-shanghai) via `api.aliyun.com` and international regions via `api.alibabacloud.com` are supported. Use the appropriate base URL for your deployment region.

Q: Do I need to specify a version in the API path?
A: Yes, the API path includes the fixed version `2017-12-25` and the resource path `/v4/openapi/...` as shown in the examples. Do not omit or modify these segments.

Q: What should I do if I get a 403 or 401 error?
A: Verify that your Bearer token is valid, has the necessary permissions for OpenSearch Application Management, and is correctly formatted in the Authorization header without extra spaces.