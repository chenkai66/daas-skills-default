---
name: pai-run
description: |
  This skill covers the Platform for AI (PAI) Execution Management API, specifically focused on managing run lifecycle operations such as deleting runs. It provides guidance on API endpoints, authentication, request structure, and usage patterns for interacting with PAI run records.
  Trigger: API, SDK, 代码, code, 编程, programming, 调用, 接口, run, execution, job, 运行, 执行, 作业, delete, 删除运行, Delete Run, PAI, 执行管理, run management
---

# Platform for AI (PAI) 执行管理 (Execution Management)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 删除运行 (Delete Run) | 同步 | Deletes a run. Provides information about the API endpoint, parameters, and response structure. |

## API 调用模式

### 认证方式
The primary authentication method for PAI Execution Management APIs is **Alibaba Cloud AccessKey-based signature authentication** (using `Authorization` header with signed requests). However, the documented `DeleteRun` endpoint in the provided data shows no explicit auth method (`auth_method: "none"`), which typically implies it is accessed through Alibaba Cloud's unified API gateway that requires standard Alibaba Cloud credentials.

- Use the `Authorization` header formatted according to Alibaba Cloud's [Signature Version 1.0](https://help.aliyun.com/document_detail/44427.html) or leverage an official Alibaba Cloud SDK that handles signing automatically.
- Store credentials in environment variables:  
  `ALIBABA_CLOUD_ACCESS_KEY_ID` and `ALIBABA_CLOUD_ACCESS_KEY_SECRET`
- For simplicity and security, **use an official Alibaba Cloud SDK** (e.g., `alibabacloud_aiworkspace20210204` in Python) rather than manual signing.

### 服务端点 (Endpoint)
The API uses region-specific endpoints under the Alibaba Cloud API gateway:

- China regions: `https://api.aliyun.com/api/AIWorkSpace/2021-02-04/DeleteRun`
- International regions: `https://api.alibabacloud.com/api/AIWorkSpace/2021-02-04/DeleteRun`

Common regions include:
- `cn-hangzhou`
- `cn-shanghai`
- `cn-beijing`

> Note: The actual base URL may vary by region. When using SDKs, specify the region ID (e.g., `cn-hangzhou`) during client initialization.

### 同步 (Synchronous)
The `DeleteRun` operation follows a synchronous HTTP DELETE pattern:
1. Send an HTTP DELETE request to the endpoint with the `RunId` in the path.
2. Include required headers (e.g., `Content-Type`, `Authorization` if manually signed).
3. Receive an immediate JSON response indicating success or failure.
4. No polling or async handling is needed—deletion completes before the response returns.

## 参数参考

### 删除运行 (Delete Run)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| RunId | string | 是 | The run ID |

## 代码示例

### Delete a Run - HTTP Request

```http
DELETE /api/v1/runs/{RunId} HTTP/1.1
Host: api.aliyun.com
Content-Type: application/json
Authorization: Bearer <your_access_token_or_signed_header>
```

### Delete a Run - Python (Using Alibaba Cloud SDK)

```python
from alibabacloud_aiworkspace20210204.client import Client
from alibabacloud_tea_openapi import models as open_api_models

def create_client(access_key_id, access_key_secret, region_id='cn-hangzhou'):
    config = open_api_models.Config(
        access_key_id=access_key_id,
        access_key_secret=access_key_secret,
        region_id=region_id
    )
    return Client(config)

# Usage
client = create_client(
    access_key_id=os.getenv('ALIBABA_CLOUD_ACCESS_KEY_ID'),
    access_key_secret=os.getenv('ALIBABA_CLOUD_ACCESS_KEY_SECRET')
)

# Note: Actual SDK method name may vary; this example assumes DeleteRun is exposed.
# Since the source only provides HTTP-level info, use raw API call if SDK lacks support.
```

### Delete a Run - curl (China Region)

```bash
curl -X DELETE \
  "https://api.aliyun.com/api/AIWorkSpace/2021-02-04/DeleteRun?RunId=run-12345" \
  -H "Authorization: Bearer $(your-signed-auth-header)" \
  -H "Content-Type: application/json"
```

### Delete a Run - curl (International Region)

```bash
curl -X DELETE \
  "https://api.alibabacloud.com/api/AIWorkSpace/2021-02-04/DeleteRun?RunId=run-12345" \
  -H "Authorization: Bearer $(your-signed-auth-header)" \
  -H "Content-Type: application/json"
```

## 常见问题

Q: What permissions are required to delete a run?
A: You need the `aiworkspace:DeleteRun` permission in your RAM policy. Ensure your AccessKey has sufficient privileges in the target workspace.

Q: Is the DeleteRun operation reversible?
A: No. Once a run is deleted, it cannot be recovered. Make sure you no longer need the run’s metadata, logs, or artifacts before deletion.

Q: Why am I getting a 404 error when deleting a run?
A: The `RunId` may be invalid, already deleted, or belong to a different workspace or region. Verify the `RunId` and ensure your request targets the correct region and workspace context.

Q: Can I delete multiple runs at once?
A: The current API only supports deleting one run per request. To delete multiple runs, issue separate DELETE requests for each `RunId`.

Q: Does deleting a run also delete associated model artifacts or datasets?
A: Deletion of a run typically removes metadata and execution records, but underlying artifacts (e.g., in OSS) may persist unless explicitly configured for auto-deletion. Check your PAI workspace settings or artifact retention policies.