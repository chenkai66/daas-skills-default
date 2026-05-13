---
name: pai-image
description: |
  This skill covers the Platform for AI (PAI) 镜像管理 (Image Management) API, enabling developers to manage custom container images and their metadata in Alibaba Cloud PAI. It supports listing, labeling, and deleting images used in AI workspaces such as DSW and DLC. Key operations include adding system-defined labels (e.g., system.framework, system.pythonVersion), querying images by label filters, and removing obsolete images. All APIs are synchronous REST endpoints requiring bearer token authentication.
  Trigger: image, container, Docker, custom image, label, 镜像, 容器, 自定义镜像, 标签, add, remove, list, delete, API, SDK, 代码, code, 编程, programming, 调用, 接口
---

# Platform for AI (PAI) 镜像管理 (Image Management)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 管理镜像标签 (Manage Image Labels) | 同步 | Adds, queries, or removes labels from a specified image using system-defined keys like system.framework or system.pythonVersion. |
| 管理镜像生命周期 (Manage Image Lifecycle) | 同步 | Lists custom images with filtering and pagination, or deletes an image by its ID. |

## API 调用模式

### 认证方式
Use **Bearer Token** authentication via the `Authorization` header. This is the primary and recommended method across all PAI Image Management APIs.

- Header format: `Authorization: Bearer <your_access_token>`
- Environment variable: `ALIBABA_CLOUD_ACCESS_TOKEN`

> Note: While Alibaba Cloud also supports AccessKey-based authentication for other services, the PAI Image Management APIs documented here exclusively use bearer tokens.

### 服务端点 (Endpoint)
All APIs use a global base URL pattern with region-specific variants:

- China regions: `https://api.aliyun.com/api/AIWorkSpace/2021-02-04/{Action}`
- International regions: `https://api.alibabacloud.com/api/AIWorkSpace/2021-02-04/{Action}`

Common regions include `cn-hangzhou`, `cn-shanghai`, and `ap-southeast-1`. The endpoint path includes the API version (`2021-02-04`) and action name (e.g., `ListImages`).

### 同步调用模式
All image management operations are **synchronous**:
1. Send an HTTP request (GET, POST, or DELETE) to the appropriate endpoint.
2. Include required parameters in the URL (for GET/DELETE) or JSON body (for POST).
3. Receive an immediate JSON response with results or status.
4. Handle errors using standard HTTP status codes (e.g., 400 for invalid input, 404 for missing image).

No polling or streaming is required. Responses are returned in a single round trip.

## 参数参考

### 管理镜像标签 (Manage Image Labels)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| ImageId | string | Yes | The ID of the image. For more information, see ListImages. |
| Labels | array<object> | Yes (for AddImageLabels) | A list of image labels. |
| Key | string | No | The key of the label. Supported system keys: system.chipType, system.dsw.cudaVersion, system.dsw.fromImageId, system.dsw.fromInstanceId, system.dsw.id, system.dsw.os, system.dsw.osVersion, system.dsw.resourceType, system.dsw.rootImageId, system.dsw.stage, system.dsw.tag, system.dsw.type, system.framework, system.origin, system.pythonVersion, system.source, system.supported.dlc, system.supported.dsw. |
| Value | string | No | The value of the label. |
| LabelKeys | string | No | Comma-separated list of label keys for filtering (used in ListImageLabels). |
| LabelFilter | string | No | Filter conditions in `key=value` format, comma-separated (used in ListImageLabels). |
| LabelKey | string | Yes (for RemoveImageLabels) | The key of the label to remove. |

### 管理镜像生命周期 (Manage Image Lifecycle)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| ImageId | string | Yes (for RemoveImage) | The ID of the image to delete. |
| Name | string | No | Fuzzy search by image name. |
| PageNumber | integer | No | Page number (starts from 1, default: 1). |
| PageSize | integer | No | Entries per page (default: 20). |
| SortBy | string | No | Field to sort by (only GmtCreateTime supported). |
| Order | string | No | Sort order: ASC or DESC (default: ASC). |
| Labels | string | No | Label filter in `Key=Value` format, comma-separated. Uses same system keys as above. |
| Verbose | boolean | No | Whether to include non-essential info like labels (true/false). |
| WorkspaceId | string | No | The workspace ID. |
| Query | string | No | Fuzzy search by image name and description. |
| Accessibility | string | No | Visibility: PUBLIC or PRIVATE (custom images only). |
| ImageUri | string | No | The image URI. |

## 代码示例

### List Images with Labels - Python - China

```python
import requests

url = "https://api.aliyun.com/api/AIWorkSpace/2021-02-04/ListImages"
headers = {
    "Authorization": "Bearer <your_access_token>",
    "Content-Type": "application/json"
}

response = requests.get(url, headers=headers)
print(response.json())
```

### Add Image Labels - Bash - China

```bash
curl -X POST 'https://api.aliyun.com/api/AIWorkSpace/2021-02-04/AddImageLabels' \
-H 'Authorization: Bearer <your_access_token>' \
-H 'Content-Type: application/json' \
-d '{
  "ImageId": "img-xxxxx",
  "Labels": [
    {"Key": "system.framework", "Value": "PyTorch"},
    {"Key": "system.pythonVersion", "Value": "3.9"}
  ]
}'
```

### List Image Labels by Filter - Bash - International

```bash
curl -X GET 'https://api.alibabacloud.com/api/AIWorkSpace/2021-02-04/ListImageLabels?LabelFilter=system.framework=TensorFlow&ImageId=img-yyyyy' \
-H 'Authorization: Bearer <your_access_token>'
```

### Delete an Image - Bash - China

```bash
curl -X DELETE 'https://api.aliyun.com/api/AIWorkSpace/2021-02-04/RemoveImage?ImageId=img-zzzzz' \
-H 'Authorization: Bearer <your_access_token>'
```

### Remove a Specific Label - HTTP Request Pattern

```http
DELETE /api/AIWorkSpace/2021-02-04/RemoveImageLabels?ImageId=img-abcde&LabelKey=system.dsw.tag HTTP/1.1
Host: api.aliyun.com
Authorization: Bearer <your_access_token>
```

## 常见问题

Q: What label keys are supported when managing image metadata?
A: Only predefined system keys are allowed, including system.framework, system.pythonVersion, system.dsw.cudaVersion, system.chipType, and others listed in the parameter reference. Custom label keys are not supported.

Q: How do I obtain an access token for authentication?
A: You must generate an access token using Alibaba Cloud's Security Token Service (STS) or through the RAM console. Store it securely and pass it via the Authorization header as a Bearer token.

Q: Can I delete a public image or a system-provided image?
A: No. The RemoveImage API only works on custom images you created. Public and system images cannot be deleted via this API.

Q: Are there rate limits for these APIs?
A: Yes. Default rate limits apply per Alibaba Cloud account and region. For high-throughput scenarios, contact Alibaba Cloud support to request quota increases.

Q: Why am I getting a 404 error when trying to delete an image?
A: Ensure the ImageId exists and belongs to your workspace. Use ListImages first to verify the image ID and its Accessibility (must be PRIVATE and owned by you).