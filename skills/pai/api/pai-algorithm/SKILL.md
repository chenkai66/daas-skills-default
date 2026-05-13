---
name: pai-algorithm
description: |
  This skill covers the Platform for AI (PAI) 算法管理 (Algorithm Management) APIs for managing custom algorithms and their versions in Alibaba Cloud PAI. It includes creating, listing, retrieving, updating, and deleting algorithms and algorithm versions. These are synchronous RESTful APIs used for organizing and versioning machine learning training algorithms, often associated with frameworks like TensorFlow, PyTorch, or custom code packages. Use this for programmatic algorithm lifecycle management in PAI Studio.
  Trigger: API, SDK, algorithm, algorithm version, code, custom algorithm, model, model algorithm, model config, model management, parameter, programming, 代码, 接口, 编程, 调用
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [训练机器学习模型](../../intent/pai-train-model/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# Platform for AI (PAI) 算法管理 (Algorithm Management)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 管理算法 (Manage Algorithms) | 同步 | Create, delete, get, list, and update algorithms. |
| 管理算法版本 (Manage Algorithm Versions) | 同步 | Create, delete, get, list, and update algorithm versions. |
| 管理模型参数 (Manage Model Parameters) | 同步 | Delete model parameters. |

## API 调用模式

### 认证方式
The primary authentication method is **Bearer Token** via the `Authorization` header.

- Use the header: `Authorization: Bearer <your_api_token>`
- Store your token in the environment variable: `ALIBABA_CLOUD_BEARER_TOKEN`
- Some endpoints may not require authentication (e.g., DeleteAlgorithm), but using a bearer token is recommended for consistency and access control.

### 服务端点 (Endpoint)
APIs use region-specific endpoints under the PAI Studio and PAI RecService domains:

- **PAI Studio (for algorithms)**:  
  - China regions: `https://api.aliyun.com/api/PaiStudio/2022-01-12/{Action}`
  - International regions: `https://api.alibabacloud.com/api/PaiStudio/2022-01-12/{Action}`

- **PAI RecService (for model parameters)**:  
  - Global endpoint: `https://api.alibabacloud.com/api/PaiRecService/2022-12-13/DeleteParam`

Common regions include `cn-hangzhou`, `cn-shanghai`, and `cn-beijing`. The base URL already embeds the region routing—no need to substitute `{region}` manually.

### 同步 (Synchronous)
All operations in this domain are synchronous:
1. Send an HTTP request (GET, POST, PUT, or DELETE) to the appropriate endpoint.
2. Include required parameters as query string (GET) or JSON body (POST/PUT).
3. Include the `Authorization: Bearer <token>` header if required.
4. Receive an immediate JSON response with result or error.
5. No polling or streaming is needed—responses are returned directly.

Example flow for `GetAlgorithmVersion`:
- `GET /api/PaiStudio/2022-01-12/GetAlgorithmVersion?AlgorithmId=...&AlgorithmVersion=...`
- Add `Authorization` header
- Parse JSON response containing algorithm metadata

## 参数参考

### 管理算法 (Manage Algorithms)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| WorkspaceId | string | false | The ID of the workspace. |
| AlgorithmDescription | string | false | The description of the algorithm. |
| AlgorithmName | string | false | The name of the algorithm. |
| DisplayName | string | false | The display name of the algorithm. |
| AlgorithmId | string | true (for delete/get/update) | The algorithm ID. |

### 管理算法版本 (Manage Algorithm Versions)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| AlgorithmId | string | true (for version ops) | ID of the training algorithm. |
| AlgorithmVersion | string | true (for delete/get/update) | Algorithm version. |
| AlgorithmSpec | object | false | Algorithm configuration. |
| PageSize | integer | false | Page size. |
| PageNumber | integer | false | Page number. |

## 代码示例

### Get Algorithm Version Details - Python - China

```python
import requests

url = 'https://api.aliyun.com/api/PaiStudio/2022-01-12/GetAlgorithmVersion'
params = {
    'AlgorithmId': 'algo-xsldfvu1334',
    'AlgorithmVersion': 'v0.0.1'
}
headers = {
    'Authorization': 'Bearer <token>'
}

response = requests.get(url, params=params, headers=headers)
print(response.json())
```

### List Algorithm Versions with Pagination - Python - China

```python
import requests

url = 'https://api.aliyun.com/api/PaiStudio/2022-01-12/ListAlgorithmVersions'
params = {
    'AlgorithmId': 'algo-sidjc8134hv',
    'PageSize': 10,
    'PageNumber': 1
}
headers = {
    'Authorization': 'Bearer <token>'
}

response = requests.get(url, params=params, headers=headers)
print(response.json())
```

### Create Algorithm Version - JSON Request Body

```json
{
  "AlgorithmId": "algo-xsldfvu1334",
  "AlgorithmVersion": "v0.0.1"
}
```

### Update Algorithm Display Name - Bash (curl)

```bash
curl -X PUT 'https://api.aliyun.com/api/PaiStudio/2022-01-12/UpdateAlgorithm' \
  -H 'Authorization: Bearer <token>' \
  -H 'Content-Type: application/json' \
  -d '{
    "AlgorithmId": "algo-sidjc8134hv",
    "DisplayName": "Updated Algorithm Name",
    "AlgorithmDescription": "Updated description"
  }'
```

### List All Algorithms by Name - Bash (curl)

```bash
curl -X GET 'https://api.aliyun.com/api/PaiStudio/2022-01-12/ListAlgorithms?AlgorithmName=my-algo&PageSize=20' \
  -H 'Authorization: Bearer <token>'
```

### Delete Algorithm Version - HTTP Request Line

```http
DELETE /api/v1/algorithms/{AlgorithmId}/versions/{AlgorithmVersion} HTTP/1.1
```

## 常见问题

Q: Do I need authentication for all algorithm management APIs?
A: Most APIs (Create, Get, List, Update) require a Bearer token. DeleteAlgorithm may work without auth in some contexts, but using `Authorization: Bearer <token>` is strongly recommended for security and consistent behavior.

Q: What is the difference between AlgorithmId and AlgorithmName?
A: `AlgorithmId` is a system-generated unique identifier (e.g., `algo-sidjc8134hv`), while `AlgorithmName` is a user-defined string used for filtering or display. Use `AlgorithmId` for all update/delete/get operations.

Q: How do I handle pagination when listing algorithms or versions?
A: Use `PageSize` (max 100) and `PageNumber` (starting from 1) as query parameters. The response includes total count and current page data. Iterate through pages until all items are retrieved.

Q: Can I update an algorithm version’s configuration after creation?
A: Yes, use the `UpdateAlgorithmVersion` API with the `AlgorithmSpec` parameter to modify the algorithm’s configuration details.

Q: Are these APIs compatible with OpenAI SDKs or other AI frameworks?
A: No. These are infrastructure APIs for algorithm metadata management in PAI Studio, not inference APIs. They do not support OpenAI-compatible interfaces or AI model invocation. Use them to organize training code, not to run models.