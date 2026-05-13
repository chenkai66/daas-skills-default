---
name: pai-model
description: |
  This skill covers the Platform for AI (PAI) Model Lifecycle Management APIs, including creating model services in Elastic Algorithm Service (EAS), managing inference jobs (create, list, delete), and performing model inference operations. It provides guidance on API endpoints, authentication, request parameters, and code examples for deploying and managing machine learning models on Alibaba Cloud PAI.
  Trigger: API, API call, SDK, code, create, deploy, deployment, inference, inference job, model, model inference, prediction, programming, service, 代码, 接口, 管理模型服务, 推理任务, 推理作业, 编程, 调用
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [部署模型用于在线推理](../../intent/pai-deploy-inference/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# Platform for AI (PAI) 模型生命周期管理 (Model Lifecycle Management)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 创建模型服务 (Create Model Service) | 同步 | Creates a model service in Elastic Algorithm Service (EAS). |
| 管理推理作业 (Manage Inference Jobs) | 同步 | Create, get, list, or delete inference jobs. |
| API调用 (API Call) | 同步 | Reference list of model inference operations organized by function. |

## API 调用模式

### 认证方式
The primary authentication method is **Bearer Token** via the `Authorization` header.

- Use the header: `Authorization: Bearer <your_api_token>`
- Store your token in the environment variable: `ALIBABA_CLOUD_API_TOKEN`
- While AccessKey-based signature authentication is supported in some PAI APIs, Bearer Token is recommended for EAS and PAI-Plugin APIs as shown in the official examples.

### 服务端点 (Endpoint)
APIs use region-specific endpoints with the following pattern:

- China regions: `https://api.aliyun.com/api/{service}/{version}/{operation}`
- International regions: `https://api.alibabacloud.com/api/{service}/{version}/{operation}`

Common regions include:
- `cn-hangzhou`
- `cn-shanghai`
- `cn-beijing`

Example base URLs:
- EAS (model service): `https://api.aliyun.com/api/eas/2021-07-01/CreateService`
- PAI-Plugin (inference jobs): `https://api.aliyun.com/api/PaiPlugin/2022-01-12/ListInferenceJobs`

### 同步调用模式
All APIs in this domain follow a **synchronous** request-response pattern:

1. Send an HTTP request (POST, GET, or DELETE) to the appropriate endpoint
2. Include the `Authorization: Bearer <token>` header
3. For POST requests, include a JSON body with required parameters
4. Receive an immediate JSON response with result or error details
5. No polling or async handling is needed — the operation completes before the response is returned

This applies to:
- Creating model services (`CreateService`)
- Creating, listing, and deleting inference jobs (`CreateInferenceJob`, `ListInferenceJobs`, `DeleteInferenceJob`)

## 参数参考

### 创建模型服务 (Create Model Service)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| body | string | false | The request body containing service configuration. See EAS documentation for full parameter details. |
| Develop | string | false | Specifies whether to enter development mode. |
| Labels | object | false | Custom labels for the service. |
| WorkspaceId | string | false | The workspace ID. |

### 管理推理作业 (Manage Inference Jobs)

#### CreateInferenceJob
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| Algorithm | string | false | Associated algorithm ID. |
| CampaignId | string | false | Associated operational activity ID. |
| DataPath | string | false | Prediction data path (e.g., OSS URI). |
| Name | string | false | Prediction job name. |
| Remark | string | false | Remarks. |
| TargetPath | string | false | Output data path, which must be an empty folder. |
| TrainingJobId | string | false | Associated training job ID. |
| UserConfig | string | false | User configuration (JSON string). |

#### ListInferenceJobs
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| CampaignId | string | false | Filters prediction tasks by operational activity ID. |
| Name | string | false | Filters prediction tasks by name. |
| PageNumber | integer | false | The page number, starting from 1. Default is 1. |
| PageSize | integer | false | The number of items per page. Default is 10. |
| Remark | string | false | Filters prediction tasks by remark. |
| Status | integer | false | Filters prediction tasks by status. |
| CampaignName | string | false | Filter by campaign name. |
| TrainingJobName | string | false | Filter by training job name. |

#### DeleteInferenceJob
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| Id | string | true | Prediction task ID. Obtain via ListInferenceJobs. |

## 代码示例

### List Inference Jobs - Python - China

```python
import requests

url = 'https://api.aliyun.com/api/PaiPlugin/2022-01-12/ListInferenceJobs'
headers = {'Authorization': 'Bearer <token>'}
response = requests.get(url, headers=headers)
print(response.json())
```

### List Inference Jobs - Bash - China

```bash
curl -X GET 'https://api.aliyun.com/api/PaiPlugin/2022-01-12/ListInferenceJobs' -H 'Authorization: Bearer <token>'
```

### Create Model Service Response Example - JSON

```json
{
  "RequestId": "40325405-579C-4D82****",
  "ServiceId": "eas-m-aaxxxddf",
  "ServiceName": "yourname",
  "Status": "Creating",
  "Region": "cn-shanghai",
  "InternetEndpoint": "http://pai-eas.vpc.cn-shanghai.****",
  "IntranetEndpoint": "http://pai-eas.cn-shanghai.****"
}
```

### Create Inference Job Response Example - JSON

```json
{
  "Data": {
    "Algorithm": "user_recall",
    "CampaignId": "0a54e195-03e2-40bd-869d-b71cb302783e",
    "CreatedTime": "2020-01-01 12:00:00",
    "DataPath": "https://bucket.region.aliyuncs.com/folder/",
    "GroupId": "bdb0b117-3354-4ceb-ba75-e022dd9370d8",
    "History": "Error: Missing Column.",
    "Id": "0a54e195-03e2-40bd-869d-b71cb302783e",
    "Name": "VIP customers",
    "Remark": "Recharge over 10,000",
    "Status": 3,
    "TargetPath": "https://bucket.region.aliyuncs.com/folder/",
    "TrainingJobId": "123",
    "UpdatedTime": "2020-01-01 12:00:00",
    "UserConfig": "{}"
  },
  "ErrorCode": 0,
  "ErrorMessage": "OK",
  "RequestId": "f8651828-609d-4de8-ab49-ab781d7fd85a"
}
```

### Delete Inference Job Request - HTTP

```http
DELETE /api/v2/inference/jobs/{Id} HTTP/1.1
```

## 常见问题

Q: How do I authenticate API calls to PAI model lifecycle management endpoints?
A: Use a Bearer Token in the Authorization header: `Authorization: Bearer <your_api_token>`. Obtain the token from Alibaba Cloud Console and store it securely (e.g., in `ALIBABA_CLOUD_API_TOKEN`).

Q: Are these APIs asynchronous or synchronous?
A: All APIs in this domain (CreateService, CreateInferenceJob, ListInferenceJobs, DeleteInferenceJob) are synchronous — they return a complete response immediately without requiring polling.

Q: What regions are supported for PAI model services and inference jobs?
A: Common regions include cn-hangzhou, cn-shanghai, and cn-beijing. Use `api.aliyun.com` for China regions and `api.alibabacloud.com` for international regions.

Q: How do I get the ID of an inference job to delete it?
A: First call `ListInferenceJobs` to retrieve the list of jobs and their IDs, then use the `Id` field in the `DeleteInferenceJob` request.

Q: What format should the request body be in for CreateService?
A: The request body should be a JSON object containing service configuration parameters as defined in the EAS documentation. The exact structure depends on your model type (e.g., TensorFlow, PyTorch, ONNX) and runtime (e.g., eas-blade).