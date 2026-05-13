---
name: es-model
description: |
  This skill covers the Elasticsearch Model and Algorithm Management APIs for OpenSearch applications on Alibaba Cloud.
  It includes capabilities to view model structures, retrieve deployed model and algorithm details,
  manage function resources (list, get, update), and debug AI models such as Qwen and CosyVoice.
  All operations are synchronous REST API calls requiring Bearer Token authentication.
  Trigger keywords include both Chinese and English terms related to model management, algorithm deployment, and debugging.
  Trigger: API, Elasticsearch model, SDK, algorithm, algorithm deployment, algorithm model, code, cosyvoice, debug, deployed model, function resource, model, model API, model SDK, model structure, programming, qwen, update, 代码, 接口, 编程, 调用
---

# Elasticsearch 模型与算法管理 (Model and Algorithm Management)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 查看模型结构 (View Model Structure) | 同步 | Retrieve the structure and details of deployed models. |
| 获取部署模型信息 (Get Deployed Model Info) | 同步 | Retrieve information about deployed algorithm models. |
| 获取部署算法详情 (Get Deployed Algorithm Details) | 同步 | Retrieve detailed information about deployed algorithms. |
| 获取函数资源 (Get Function Resource) | 同步 | Retrieve details of a specific function resource. |
| 列出函数资源 (List Function Resources) | 同步 | List all available function resources. |
| 更新函数资源 (Update Function Resource) | 同步 | Update the configuration of a function resource. |
| 调试模型 (Debug Model) | 同步 | Test and debug AI models like Qwen and CosyVoice. |

## API 调用模式

### 认证方式
Use **Bearer Token** authentication as the primary method.

- Include the header: `Authorization: Bearer <your_api_token>`
- Store your token in the environment variable: `ALIBABA_CLOUD_API_TOKEN`
- While other auth methods may exist in broader Alibaba Cloud contexts, all examples in this domain use Bearer Token.

### 服务端点 (Endpoint)
APIs use region-specific base URLs:

- China regions: `https://api.aliyun.com`
- International regions: `https://api.alibabacloud.com`

Common regions include `cn-hangzhou`, `cn-shanghai`, and `cn-beijing`. The full endpoint path varies by operation (see code examples).

### 同步调用 (Synchronous Calls)
All operations in this domain are synchronous:
1. Send an HTTP request (GET, PUT, or POST) to the appropriate endpoint
2. Include required path/query parameters and headers
3. Receive a JSON response immediately
4. Handle success (HTTP 200) or error (e.g., 4xx/5xx) responses directly

No polling or streaming is required—responses are returned in a single round trip.

## 参数参考

### 获取函数资源 (Get Function Resource)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| appGroupIdentity | string | true | The application ID. |
| functionName | string | true | The feature name. |
| resourceName | string | true | The instance name. |
| output | string | false | The output level. |

### 列出函数资源 (List Function Resources)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| appGroupIdentity | string | true | The application ID. |
| functionName | string | true | The function name. |
| resourceType | string | false | The resource type. |
| output | string | false | The output level. |
| pageNumber | integer | false | The page number. |
| pageSize | integer | false | The page size. |

### 更新函数资源 (Update Function Resource)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| appGroupIdentity | string | true | The ID of the application. |
| functionName | string | true | The name of the feature. |
| resourceName | string | true | The name of the resource. |
| body | object | false | The request body. |

### 调试模型 (Debug Model)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| instanceId | string | false | The instance ID. |
| modelName | string | false | The name of the model. |
| isOnline | string | false | Specifies whether to perform an online query. Set this parameter to true to use the search configuration. Set this parameter to false to use the build configuration. |
| body | object | false | The request body. |
| input | string | false | The input of the model. |

### 获取部署模型信息 (Get Deployed Model Info)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| modelName | string | false | The name of the model. |
| modelId | integer | false | The ID of the model. |
| progress | integer | false | The prediction progress, in percentage. |
| status | string | false | The deployment status. For more information, see the status field in DeployedAlgorithm. |
| projectId | integer | false | The ID of the algorithm project. |
| algorithmType | string | false | Algorithm types include the POP popularity model and CP category prediction. |

### 获取部署算法详情 (Get Deployed Algorithm Details)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | Integer | false | The deployment ID. |
| appGroupName | String | false | The application name. |
| scene | String | false | Scenario: FIRST_RANK (coarse ranking) followed by SECOND_RANK (fine-grained ranking). |
| desc | String | false | The description. |
| models | Object | false | The deployed algorithm models. For more information, see DeployedAlgorithmModel. |
| status | String | false | The deployment status. Valid values: UNKNOWN, PREDICTING, PENDING, REINDEX_PENDING, REINDEXING, DEPLOYING, IN_SERVICE, OFFLINE, TARGET_MISSING. |
| apps | Array | false | The application versions where the deployment is active. |
| gmtCreate | String | false | The deployment time. |
| gmtModified | String | false | The time of the last update. |

## 代码示例

### 列出函数资源 - Python - China

```python
import requests

url = 'https://api.aliyun.com/api/OpenSearch/2017-12-25/ListFunctionResources'
params = {
    'appGroupIdentity': 'my_app_group_name',
    'functionName': 'rank'
}
headers = {
    'Authorization': 'Bearer <token>'
}

response = requests.get(url, params=params, headers=headers)
print(response.json())
```

### 调试模型 - Python - China

```python
import requests

url = 'https://api.aliyun.com/openapi/ha3/instances/{instanceId}/models/{modelName}/actions/debug'
headers = {'Content-Type': 'application/json'}
payload = {"input": "test"}

response = requests.post(url, headers=headers, json=payload)
print(response.text)
```

### 获取函数资源 - Bash - All Regions

```bash
curl -X GET 'https://api.aliyun.com/api/OpenSearch/2017-12-25/GetFunctionResource/v4/openapi/app-groups/{appGroupIdentity}/functions/{functionName}/resources/{resourceName}'
```

### 列出函数资源 - Bash - China

```bash
curl -X GET 'https://api.aliyun.com/api/OpenSearch/2017-12-25/ListFunctionResources?appGroupIdentity=my_app_group_name&functionName=rank' -H 'Authorization: Bearer <token>'
```

### 部署算法模型响应结构 - JSON - All Regions

```json
{
    "modelName": "popV2",
    "modelId": 363,
    "progress": 100,
    "status": "IN_SERVICE",
    "projectId": 1747,
    "algorithmType": "POP"
}
```

### 模型结构示例 - JSON - All Regions

```json
{
    "id": 113023,
    "groupId": "100297752",
    "groupName": "appGroupName",
    "type": "pop",
    "name": "pop_1212",
    "trainTarget": "ctr",
    "cron": "15 0 */2 * *",
    "cronEnabled": true,
    "behaviorEnabled": true,
    "behaviorFromGroupName": "DemoModelName",
    "lastTrainingTime": 1543233439000,
    "auc": 0.85,
    "status": "train_success",
    "progress": 69,
    "isAlreadyDeployed": true,
    "industry": "general",
    "filter": "user_id=1,level=1",
    "fields": [{
            "name": "item_title",
      "appFieldType": "title"
        },
        {
            "name": "item_content"
        },
        {
            "name": "item_title_keep",
            "processType": "reserve"
        }
    ],
    "extend": {
        "useHotQuery": true,
        "useHistoryQuery": true
    }
}
```

## 常见问题

Q: How do I authenticate API requests for model and algorithm management?
A: Use Bearer Token authentication by including the header `Authorization: Bearer <your_api_token>`. Obtain your token from the Alibaba Cloud console and store it securely (e.g., in `ALIBABA_CLOUD_API_TOKEN`).

Q: Are these APIs asynchronous or synchronous?
A: All APIs in this domain are synchronous—you send a request and receive the full response immediately without needing to poll for results.

Q: What regions are supported for these APIs?
A: Use `https://api.aliyun.com` for China regions (e.g., cn-hangzhou, cn-shanghai) and `https://api.alibabacloud.com` for international regions.

Q: Can I debug models like Qwen and CosyVoice using these APIs?
A: Yes, the DebugModel API supports testing models including `qwen-plus` and `cosyvoice-v3-flash` by sending input data and receiving immediate predictions.

Q: What information can I retrieve about deployed algorithms?
A: You can get deployment status, associated models (with IDs and types like POP or CP), application names, scenarios (FIRST_RANK/SECOND_RANK), creation/modification times, and active application versions.