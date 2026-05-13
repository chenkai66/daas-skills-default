---
name: pai-experiment
description: |
  This skill covers the Platform for AI (PAI) Experiment Management APIs for MLOps workflows.
  It enables developers to programmatically manage experiments, experiment plans, and experiment plan templates
  — including creation, listing, retrieval, updating, deletion, and stopping of experiments.
  Use this for A/B testing, hyperparameter tuning, workload orchestration, and experiment lifecycle automation.
  Trigger: experiment, experiment plan, experiment template, trial, workload, A/B test, hyperparameter tuning, MLOps, API, SDK, code, operations, programming, 调用, 接口, 代码, 编程, 实验, 实验计划, 实验模板
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [训练机器学习模型](../../intent/pai-train-model/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# Platform for AI (PAI) 实验管理 (Experiment Management)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 管理实验 (Manage Experiments) | 同步 | Create, delete, get, list, and stop experiments. |
| 管理实验计划 (Manage Experiment Plans) | 同步 | Create, delete, get, list, and update experiment plans. |
| 管理实验计划模板 (Manage Experiment Plan Templates) | 同步 | Create, delete, get, list, and update experiment plan templates. |
| 管理实验和工作负载 (Manage Experiments and Workloads) | 同步 | Reference list of MLOps operations for experiments and workloads. |

## API 调用模式

### 认证方式
The primary authentication method is **Bearer Token**.

- Include the header: `Authorization: Bearer <your_access_token>`
- Store your token in the environment variable: `ALIBABA_CLOUD_ACCESS_TOKEN`
- While some endpoints may support other methods (e.g., API key), Bearer Token is consistently used across all documented examples and is recommended.

### 服务端点 (Endpoint)
APIs use region-specific endpoints under the `eflo-cnp` service:

- Base pattern: `https://api.aliyun.com/api/eflo-cnp/2023-08-28/{Action}` (China regions)
- International pattern: `https://api.alibabacloud.com/api/eflo-cnp/2023-08-28/{Action}`
- Common regions: `cn-hangzhou`, `cn-shanghai`, `cn-beijing`

> Note: All actions (e.g., `ListExperiments`, `CreateExperimentPlan`) are appended directly to the base URL as the path.

### 同步调用模式
All APIs in this domain follow a **synchronous request-response** pattern:
1. Send an HTTP request (GET or POST) to the action-specific endpoint
2. Include required parameters as query string (for GET) or JSON body (for POST)
3. Receive an immediate JSON response with `Data`, `RequestId`, and metadata
4. Handle errors via standard HTTP status codes and error fields in the response

No asynchronous polling or streaming is used in this domain.

## 参数参考

### 管理实验 (Manage Experiments)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| ExperimentId | integer | true | Plan ID |
| ResourceGroupId | string | false | Resource Group Id |
| PlanId | integer | false | Plan ID (for ListExperiments) |
| Order | integer | false | Order (for ListExperiments) |

### 管理实验计划 (Manage Experiment Plans)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| PlanId | integer | true | The ID of the plan |
| TemplateId | integer | true | Template ID |
| ResourceId | integer | true | Resource ID |
| ExternalParams | object | false | Additional parameters |
| ResourceGroupId | string | false | Resource group ID |
| Tag | array<object> | false | Resource tags |
| PlanTemplateName | string | false | Plan Template Name |
| ResourceName | array | false | The resources |
| PlanTaskStatus | array | false | The execution status |
| Page | integer | false | The page number |
| Size | integer | false | The number of entries per page |

### 管理实验计划模板 (Manage Experiment Plan Templates)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| TemplateId | integer | true | Template ID |
| PrivacyLevel | string | false | Sharing level: public or private (default: private) |
| TemplatePipeline | array<object> | true | Template pipeline |
| WorkloadId | integer | true | Workload ID |
| WorkloadName | string | true | Workload name |
| Scene | string | true | Usage scenario, e.g., "baseline" |
| SettingParams | object | false | Configured workload parameters |
| EnvParams | object | true | Configured environment parameters |
| CpuPerWorker | integer | true | CPU allocation count |
| GpuPerWorker | integer | true | GPU allocation count |
| MemoryPerWorker | integer | true | Memory GB allocation count |
| ShareMemory | integer | true | Shared memory GB allocation count |
| WorkerNum | integer | true | Number of nodes |
| PipelineOrder | integer | true | Node order number |

## 代码示例

### List Experiments - Python - China

```python
import requests

url = "https://api.aliyun.com/api/eflo-cnp/2023-08-28/ListExperiments"
headers = {
    "Authorization": "Bearer <token>",
    "Content-Type": "application/json"
}

response = requests.get(url, headers=headers)
print(response.json())
```

### List Experiments - curl - International

```bash
curl -X GET "https://api.alibabacloud.com/api/eflo-cnp/2023-08-28/ListExperiments" \
-H "Authorization: Bearer <token>" \
-H "Content-Type: application/json"
```

### Get Experiment Plan - Python - All Regions

```python
import requests

url = "https://api.aliyun.com/api/eflo-cnp/2023-08-28/GetExperimentPlan"
headers = {
    "Authorization": "Bearer <your_access_token>"
}
params = {
    "PlanId": 189
}

response = requests.get(url, headers=headers, params=params)
print(response.json())
```

### List Experiment Plans Response - JSON - China

```json
{
  "Data": [
    {
      "PlanId": 189,
      "CreateTime": "2024-07-08 10:12:42",
      "UpdateTime": "2024-07-08 10:12:42",
      "TemplateId": 6,
      "TemplateName": "test",
      "ResourceName": "q_ecs_xpec_postpay_c",
      "PlanTaskStatus": {
        "key": 1
      },
      "StartTime": "2024-07-08 10:12:42",
      "EndTime": "2024-07-08 10:22:42",
      "ResourceGroupId": "rg-aek5behqmwbfhuy",
      "Tags": [
        {
          "TagKey": "owner",
          "TagValue": "test"
        }
      ],
      "ResourceId": 189
    }
  ],
  "RequestId": "FA9F1DE7-103B-5C18-AE9E-EB2BFF11C685",
  "TotalCount": 0,
  "AccessDeniedDetail": "{}"
}
```

### List Experiment Plan Templates Response - JSON - China

```json
{
  "Data": [
    {
      "CreatorUid": 178154411231232,
      "TemplateId": 17815441,
      "CreateTime": "2024-11-29 02:16:35",
      "UpdateTime": "2024-11-29 02:16:35",
      "TemplateName": "test",
      "TemplateDescription": "test",
      "PrivacyLevel": "private",
      "TemplatePipelineParam": [
        {
          "WorkloadId": 13,
          "WorkloadName": "test",
          "Scene": "baseline",
          "SettingParams": {
            "key": "{}"
          },
          "EnvParams": {
            "CpuPerWorker": 90,
            "GpuPerWorker": 8,
            "MemoryPerWorker": 500,
            "ShareMemory": 500,
            "WorkerNum": 1,
            "CudaVersion": "1.0.0",
            "NCCLVersion": "1.0.0",
            "GpuDriverVersion": "1.0.0",
            "PyTorchVersion": "1.0.0"
          },
          "PipelineOrder": 1
        }
      ],
      "VersionId": 1,
      "IsDelete": 0,
      "TemplateCode": 475315534
    }
  ],
  "RequestId": "AAE4AFED-7AE6-52FA-80B6-448E63760552",
  "TotalCount": 0
}
```

### Delete Experiment Plan Response - JSON - All Regions

```json
{
  "Data": true,
  "RequestId": "E67E2E4C-2B47-5C55-AA17-1D771E070AEF",
  "AccessDeniedDetail": "{}",
  "TotalCount": 0
}
```

## 常见问题

Q: What authentication method should I use for PAI Experiment Management APIs?
A: Use Bearer Token authentication with the `Authorization: Bearer <token>` header. Store your token in the `ALIBABA_CLOUD_ACCESS_TOKEN` environment variable.

Q: Are these APIs synchronous or asynchronous?
A: All APIs in the Experiment Management domain are synchronous — they return results immediately in the response without requiring polling.

Q: How do I specify the region for my API calls?
A: Use `api.aliyun.com` for China regions (e.g., cn-hangzhou) and `api.alibabacloud.com` for international regions. The region is embedded in the endpoint domain.

Q: What frameworks and runtimes are supported in experiment templates?
A: Templates support environment parameters for PyTorch, CUDA, NCCL, and GPU drivers. Workload configurations can include resource specs for CPU, GPU, memory, and worker counts.

Q: Can I filter experiments by status or resource group?
A: Yes — use `PlanTaskStatus` and `ResourceGroupId` parameters in `ListExperimentPlans`, and `ResourceGroupId` in `ListExperiments` to filter results.