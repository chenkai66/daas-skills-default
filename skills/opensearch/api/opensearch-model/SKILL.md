---
name: opensearch-model
description: |
  This skill covers the OpenSearch Model Management API for managing, debugging, and configuring AI and machine learning models in Alibaba Cloud OpenSearch.
  It includes operations for embedding models (text, image), analysis models, behavioral ML models (pop, cp, hot, hint, suggest), and custom sorting features.
  Developers can create, list, get, modify, and debug models using synchronous REST APIs with Bearer token authentication.
  Supported model types include text_embedding, image_embedding, image_analyze, text_sparse_embedding, qwen-plus, cosyvoice-v3-flash, pop, cp, hot, hint, and suggest.
  Trigger keywords include model creation, embedding, feature configuration, ranking modeling, and model testing workflows.
  Trigger: AI debugging, AI model, API, CosyVoice, Qwen, SDK, code, cp model, custom rank, custom sorting, debug model, embedding, feature configuration, feature setup, hot model, image analysis, image embedding, machine learning, machine learning model, model, model configuration, model features, model inference, model testing, pop model, programming, ranking features, ranking modeling, sorting attributes, test prediction, text embedding, 代码, 接口, 编程, 调用
---

# OpenSearch 模型管理 (Model Management)

## 能力概述

| 子能力 | 模型 | 调用模式 | 说明 |
|--------|------|----------|------|
| 管理模型 (Manage Model) | text_embedding, text_sparse_embedding, image_embedding, image_analyze 等 4 个 | 同步 | Create, get, list, and modify embedding and analysis models. |
| 调试模型 (Debug Model) | qwen-plus, cosyvoice-v3-flash 等 2 个 | 同步 | Test and debug AI models with sample inputs. |
| 配置模型 (Configure Model) | pop, cp, hot, hint, suggest 等 5 个 | 同步 | Set up various machine learning models including pop, cp, hot, hint, and suggest models. |
| 配置自定义排序特征 (Configure Custom Sorting Features) |  | 同步 | 配置自定义排序模型的特征属性 |

## 模型选择指南

### 管理模型 (Manage Model)

| 模型 ID | 调用模式 |
|---------|----------|
| text_embedding | 同步 |
| text_sparse_embedding | 同步 |
| image_embedding | 同步 |
| image_analyze | 同步 |

### 调试模型 (Debug Model)

| 模型 ID | 调用模式 |
|---------|----------|
| qwen-plus | 同步 |
| cosyvoice-v3-flash | 同步 |

### 配置模型 (Configure Model)

| 模型 ID | 调用模式 |
|---------|----------|
| pop | 同步 |
| cp | 同步 |
| hot | 同步 |
| hint | 同步 |
| suggest | 同步 |

## API 调用模式

### 认证方式
The primary authentication method is **Bearer Token**.

- Use the header: `Authorization: Bearer <your_opensearch_token>`
- Store your token in the environment variable: `OPENSEARCH_API_TOKEN`
- While some endpoints may support other methods, Bearer token is consistently used across all model management APIs and is strongly recommended.

### 服务端点 (Endpoint)
APIs use region-specific base URLs:

- China regions: `https://api.aliyun.com/api/searchengine/2021-10-25/{Action}`
- International regions: `https://api.alibabacloud.com/api/searchengine/2021-10-25/{Action}`

Common regions include:
- `cn-hangzhou`
- `cn-shanghai`
- `cn-beijing`

For debugging endpoints, the pattern is:
- China: `https://api.aliyun.com/openapi/ha3/instances/{instanceId}/models/{modelName}/actions/debug`
- International: `https://api.alibabacloud.com/openapi/ha3/instances/{instanceId}/models/{modelName}/actions/debug`

### 同步 (Synchronous)
All model management APIs are synchronous:

1. Send a single HTTP request (GET, POST, or PUT) to the endpoint
2. Include required parameters in query string (GET) or JSON body (POST/PUT)
3. Include the `Authorization: Bearer <token>` header
4. Receive an immediate JSON response with result or error
5. No polling or streaming is required — the operation completes in one round trip

This applies to all functions: model creation, listing, retrieval, modification, debugging, and configuration.

## 参数参考

### 管理模型 (Manage Model)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| instanceId | string | 是 | The instance ID. |
| name | string | 是 | The model name. |
| modelType | string | 否 | The model type. Supported types: text_embedding, text_sparse_embedding, image_embedding, image_analyze. |
| dimension | integer | 否 | The dimension of the model. Required if `modelType` is `text_embedding` or `image_embedding`. |
| url | string | 否 | The endpoint of the model service. |
| method | string | 否 | The HTTP method to access the model service. Supported methods: PUT and POST. |
| Authorization | string | 否 | The authentication information. Format: Bearer access_token |
| Content-Type | string | 否 | The content type of the HTTP request. |
| dryRun | string | 否 | Specifies whether to perform only a dry run. Default: false. |

### 调试模型 (Debug Model)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| instanceId | string | 否 | The instance ID. |
| modelName | string | 否 | The name of the model. |
| isOnline | string | 否 | Specifies whether to perform an online query. true = search config, false = build config. |
| input | string | 否 | The input of the model. |
| body | object | 否 | The request body. |

### 配置模型 (Configure Model)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| name | String | 是 | Model name. Must match regex /^(?!ops_)[a-zA-Z]\w{0,29}$/. |
| type | String | 是 | Model type: pop, cp, hot, hint, or suggest. |
| industry | String | 否 | Industry: general, ecommerce, or content. |
| trainTarget | String | 否 | Training goal: click, buy, cart, collect, like, comment, share, subscribe, gift, download, read, tip. |
| behaviorEnabled | Boolean | 否 | Use behavioral data for training. Default: true. |
| behaviorFromGroupName | String | 否 | Source application for behavioral data. Defaults to current app. |
| cron | String | 否 | Cron expression for scheduled training. |
| cronEnabled | Boolean | 否 | Enable scheduled training. Default: true. |
| filter | String | 否 | Filter expression during data import. Use <, >, =, !=, >=, <=. Separate conditions with commas. |
| fields | Object | 否 | Application fields used for training. |
| extend | Object | 否 | Extended configuration for the model. |

### 配置自定义排序特征 (Configure Custom Sorting Features)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| feature_name | string | 是 | Name of the feature. Used as output prefix. |
| feature_type | string | 是 | Type of the feature. |
| value_dimension | int | 否 | Output field dimension. Default: 1. |
| map | string | 是 | Multi-value STRING field in k1:v2 format (e.g., system_query_ctr_decay). |
| key | string | 是 | Field whose value matches keys in map (e.g., system_raw_q_ultra). |
| combiner | string | 否 | Aggregation method for multiple matches: sum, mean, max, min. Default: sum. |
| query | string | 是 | Query-side multi-value STRING field (e.g., "user:attr1"). |
| title | string | 是 | Title-side multi-value STRING field (e.g., "item:attr2"). |
| method | string | 是 | Overlap calculation method. |

## 代码示例

### Create Text Embedding Model - Python - China

```python
import requests

url = "https://api.aliyun.com/api/searchengine/2021-10-25/CreateModel"
headers = {
    "Authorization": "Bearer OS-v0********6vvs",
    "Content-Type": "application/json"
}
body = {
    "name": "test",
    "modelType": "text_embedding",
    "dimension": 128,
    "url": "http://***.platform-cn-shanghai.opensearch.aliyuncs.com/v3/openapi/workspaces/default/text-embedding/ops-text-embedding-001",
    "method": "POST",
    "request": {
        "header": {
            "Authorization": "Bearer OS-v0********6vvs",
            "Content-Type": "application/json"
        },
        "urlParams": {
            "build": "key: value",
            "search": "key: value"
        },
        "parameters": {
            "build": {
                "input_type": "query"
            },
            "search": {
                "input_type": "document"
            }
        },
        "requestBody": "{\"input\": [\"%{input}\"], \"input_type\": \"%{input_type}\"}"
    }
}

response = requests.post(url, headers=headers, json=body)
print(response.status_code)
print(response.json())
```

### Get Model Configuration - Bash - China

```bash
curl -X GET 'https://api.aliyun.com/api/searchengine/2021-10-25/GetModel?instanceId=ha-cn-pl32rf0****&modelName=test' -H 'Authorization: Bearer OS-v0********6vvs'
```

### List Models with Filters - Python - China

```python
import requests

url = 'https://api.aliyun.com/api/searchengine/2021-10-25/ListModels'
params = {
    'instanceId': 'ha-cn-test',
    'name': 'test1',
    'type': 'text_embedding',
    'pageNumber': 1,
    'pageSize': 10
}
headers = {
    'Authorization': 'Bearer OS-v0********6vvs',
    'Content-Type': 'application/json'
}

response = requests.get(url, params=params, headers=headers)
print(response.json())
```

### Debug Model with Sample Input - Python - China

```python
import requests

url = 'https://api.aliyun.com/openapi/ha3/instances/{instanceId}/models/{modelName}/actions/debug'
headers = {'Content-Type': 'application/json'}
payload = {"input": "test"}

response = requests.post(url, headers=headers, json=payload)
print(response.text)
```

### Debug Model via cURL - Bash - China

```bash
curl -X POST 'https://api.aliyun.com/openapi/ha3/instances/{instanceId}/models/{modelName}/actions/debug' -H 'Content-Type: application/json' -d '{"input": "test"}'
```

### Get Model - Python - International

```python
import requests

url = 'https://api.alibabacloud.com/api/searchengine/2021-10-25/GetModel'
params = {
    'instanceId': 'ha-cn-pl32rf0****',
    'modelName': 'test'
}
headers = {
    'Authorization': 'Bearer OS-v0********6vvs'
}

response = requests.get(url, params=params, headers=headers)
print(response.json())
```

## 常见问题

Q: What authentication method should I use for OpenSearch model APIs?
A: Use Bearer Token authentication with the header `Authorization: Bearer <your_token>`. Store your token securely, preferably in an environment variable like `OPENSEARCH_API_TOKEN`.

Q: Are model management APIs synchronous or asynchronous?
A: All model management APIs (create, get, list, modify, debug) are synchronous. You send one request and receive the result immediately in the response—no polling or async handling is needed.

Q: What are the supported model types for embedding and analysis?
A: Supported types include `text_embedding`, `text_sparse_embedding`, `image_embedding`, and `image_analyze`. When creating these models, you must specify the correct `modelType` and provide required parameters like `dimension` for embedding models.

Q: Can I debug any model using the DebugModel API?
A: The DebugModel API supports specific AI models like `qwen-plus` and `cosyvoice-v3-flash`. For embedding and analysis models, debugging may be limited to configuration validation rather than full inference testing.

Q: How do I configure behavioral ML models like pop or cp?
A: Use the model configuration API with `type` set to `pop`, `cp`, `hot`, `hint`, or `suggest`. You can enable behavioral data training, set cron schedules, define filters, and map application fields for training.