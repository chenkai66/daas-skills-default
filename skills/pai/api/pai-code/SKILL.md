---
name: pai-code
description: |
  This skill covers the Platform for AI (PAI) Source Code Management API, enabling developers to publish private code sources to make them publicly accessible within a workspace. It supports operations like publishing code repositories or artifacts for sharing and reuse in PAI workflows. Use this skill when working with code source lifecycle management in PAI AI WorkSpace.
  Trigger: API, SDK, 代码, code, 编程, programming, 调用, 接口, code source, publish, 代码源, 发布, 源代码管理, code management, PAI, AI WorkSpace, PublishCodeSource, CodeSourceId, workspace, sharing, reuse, repository, artifact, version control, collaboration
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [训练机器学习模型](../../intent/pai-train-model/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# Platform for AI (PAI) 源代码管理 (Source Code Management)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 发布代码源 (Publish Code Source) | 同步 | Publishes a private code source, making it public in a workspace. |

## API 调用模式

### 认证方式
The primary authentication method is **Bearer Token** using an Alibaba Cloud access token.

- Include the header: `Authorization: Bearer <your_access_token>`
- Store your credential in the environment variable: `ALIBABA_CLOUD_ACCESS_TOKEN`
- Alternative methods (e.g., AccessKey-based signature) may exist, but Bearer Token is recommended for simplicity and consistency with PAI AI WorkSpace APIs.

### 服务端点 (Endpoint)
The API uses region-specific endpoints under the Alibaba Cloud API gateway:

- Base pattern: `https://api.aliyun.com/api/AIWorkSpace/2021-02-04/PublishCodeSource` (China regions)
- International pattern: `https://api.alibabacloud.com/api/AIWorkSpace/2021-02-04/PublishCodeSource`

Common regions include:
- `cn-hangzhou`
- `cn-shanghai`
- `cn-beijing`

> Note: The actual HTTP request targets a RESTful path (`/api/v1/codesources/{CodeSourceId}/publish`) via the gateway endpoint above.

### 同步 (Synchronous)
This API follows a synchronous request-response pattern:

1. Send a `PUT` request to the publish endpoint with the `CodeSourceId` in the URL path.
2. Include the `Authorization: Bearer <token>` header.
3. If successful, the server returns an immediate `200 OK` response with an empty body or minimal confirmation.
4. No polling or follow-up requests are needed — the operation completes in one call.

## 参数参考

### 发布代码源 (Publish Code Source)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| CodeSourceId | string | 是 | The ID of the code source to publish. For more information, see ListCodeSources. |

## 代码示例

### Publish a Code Source - HTTP Request - All Regions

```http
PUT /api/v1/codesources/{CodeSourceId}/publish HTTP/1.1
Host: api.aliyun.com
Authorization: Bearer YOUR_ACCESS_TOKEN
Content-Length: 0
```

### Publish a Code Source - Python - cn-hangzhou

```python
import os
import requests

access_token = os.getenv("ALIBABA_CLOUD_ACCESS_TOKEN")
code_source_id = "your-code-source-id"

url = f"https://api.aliyun.com/api/AIWorkSpace/2021-02-04/PublishCodeSource"
# Note: The actual path is handled by the backend; the gateway maps to /api/v1/codesources/.../publish

headers = {
    "Authorization": f"Bearer {access_token}",
}

# The CodeSourceId is typically passed as a path parameter in the underlying REST API.
# Since the public gateway uses action-based routing, the ID must be included in the request context.
# For direct REST usage (if supported), use:
rest_url = f"https://pai-workspace.cn-hangzhou.aliyuncs.com/api/v1/codesources/{code_source_id}/publish"

response = requests.put(rest_url, headers=headers)
response.raise_for_status()
print("Code source published successfully.")
```

> **Note**: While the official documentation lists the gateway URL, many PAI services also support direct regional REST endpoints like `https://pai-workspace.{region}.aliyuncs.com`. Use the regional endpoint for lower latency if available.

### Publish a Code Source - Bash (curl) - International

```bash
export ALIBABA_CLOUD_ACCESS_TOKEN="your-access-token"
CODE_SOURCE_ID="your-code-source-id"

curl -X PUT \
  "https://api.alibabacloud.com/api/AIWorkSpace/2021-02-04/PublishCodeSource" \
  -H "Authorization: Bearer $ALIBABA_CLOUD_ACCESS_TOKEN" \
  -H "Content-Length: 0"
```

> **Important**: When using the global API gateway (`api.aliyun.com` or `api.alibabacloud.com`), ensure your `CodeSourceId` corresponds to a code source in the correct workspace and region. For production use, prefer direct regional endpoints.

### List Available Code Sources First (Prerequisite) - Python - cn-shanghai

```python
import os
import requests

access_token = os.getenv("ALIBABA_CLOUD_ACCESS_TOKEN")
workspace_id = "your-workspace-id"

# Example endpoint for listing code sources (not part of this skill but often used before publishing)
url = f"https://pai-workspace.cn-shanghai.aliyuncs.com/api/v1/workspaces/{workspace_id}/codesources"

headers = {
    "Authorization": f"Bearer {access_token}",
}

response = requests.get(url, headers=headers)
response.raise_for_status()
code_sources = response.json()
for cs in code_sources:
    print(f"ID: {cs['codeSourceId']}, Name: {cs['name']}")
```

## 常见问题

Q: What permissions are required to publish a code source?
A: You must be the owner of the code source or have explicit "publish" permission in the workspace. Typically, only workspace administrators or the creator can publish private code sources.

Q: Can I unpublish a code source after publishing it?
A: The current API only supports publishing. To restrict access again, you may need to delete the public version or manage visibility through workspace policies—check PAI documentation for revocation options.

Q: Is the CodeSourceId globally unique?
A: Yes, each CodeSourceId is unique within your Alibaba Cloud account and workspace context. Obtain it from the ListCodeSources API or the PAI console.

Q: Why do I get a 403 error when calling PublishCodeSource?
A: This usually indicates missing permissions or an invalid access token. Verify that your token has the `aiworkspace:PublishCodeSource` action allowed in RAM policies and that the token hasn’t expired.

Q: Does publishing a code source expose my source code publicly on the internet?
A: No. Publishing makes the code source visible and reusable within your PAI workspace or organization, not on the public internet. Access is still governed by Alibaba Cloud account and workspace membership.