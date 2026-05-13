---
name: pai-eval
description: |
  This skill covers the Platform for AI (PAI) Model Evaluation APIs, enabling developers to create, manage, and retrieve results from online evaluation tasks for LLM applications using trace data. It supports task lifecycle operations (create, list, get, update, stop, delete), result querying, and evaluation configuration via structured APIs. The system uses models such as qwen, gpt, pai-judge, and themis for automated trace-based evaluation.
  Trigger: API, SDK, 代码, code, 编程, programming, 调用, 接口, evaluation, eval task, trace, 评估, 评测, 在线评估, 模型评估, PAI, LLM evaluation, trace evaluation, task management, evaluation results, model judging, prompt templates
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [部署模型用于在线推理](../../intent/pai-deploy-inference/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# Platform for AI (PAI) 模型评估 (Model Evaluation)

## 能力概述

| 子能力 | 模型 | 调用模式 | 说明 |
|--------|------|----------|------|
| 管理在线评估任务 (Manage Online Evaluation Tasks) | pai-judge, themis, qwen, gpt 等 4 个 | 同步 | Create, get, list, stop, delete, or update online evaluation tasks using models like Qwen, GPT, etc. |
| 评估模型 (Evaluate Models) | — | 同步 | Perform model evaluations using evaluation configurations and templates. |

> **Note**: The "评估模型" function does not directly invoke AI models via this API layer; it provides configuration structures and template retrieval. Actual model inference is handled internally by the evaluation system using the configured models (e.g., qwen, pai-judge).

## 模型选择指南

### 管理在线评估任务 (Manage Online Evaluation Tasks)

| 模型 ID | 调用模式 |
|---------|----------|
| pai-judge | 同步 |
| themis | 同步 |
| qwen | 同步 |
| gpt | 同步 |

## API 调用模式

### 认证方式
Use **Bearer Token** authentication, which is the primary and recommended method across all PAI Model Evaluation APIs.

- Include the header: `Authorization: Bearer <your_access_token>`
- Store your token in the environment variable: `ALIBABA_CLOUD_ACCESS_TOKEN`
- While other Alibaba Cloud authentication methods exist (e.g., AccessKey), the Bearer Token is consistently used in all provided code examples and is required for these endpoints.

### 服务端点 (Endpoint)
All APIs use a single global base URL (not region-specific):

```text
https://api.alibabacloud.com/api/PaiLLMTrace/2024-03-11
```

Commonly referenced endpoints include:
- `POST /CreateOnlineEvalTask`
- `GET /ListOnlineEvalTasks`
- `GET /GetOnlineEvalTask`
- `PUT /UpdateOnlineEvalTask`
- `PUT /StopOnlineEvalTask`
- `DELETE /DeleteOnlineEvalTask/{TaskId}`
- `GET /ListOnlineEvalTaskResults`
- `GET /ListEvalResults`
- `GET /GetEvaluationTemplates`

### 同步 (Synchronous)
All APIs in this domain follow a synchronous request-response pattern:
1. Send an HTTP request (GET, POST, PUT, or DELETE) to the appropriate endpoint with required parameters and headers.
2. The server processes the request immediately.
3. Receive a JSON response containing the result or status.
4. Handle success (HTTP 2xx) or error (HTTP 4xx/5xx) responses accordingly.

No polling or streaming is required—each call completes within a single round trip.

## 参数参考

### 管理在线评估任务 (Manage Online Evaluation Tasks)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| TaskId | string | 是 (for Get/Delete/Stop/Update) | The ID of the online evaluation task. |
| TaskName | string | 否 | The task name. |
| AppName | string | 否 | The name of the user application in the trace data. |
| StartTime | string | 否 | The start time of the trace data, in UTC format (e.g., "2025-04-05 14:00:01"). |
| EndTime | string | 否 | The end time of the trace data, in UTC format. |
| SamplingFrequencyMinutes | integer | 否 | Time window width (in minutes) for each trace data search. |
| SamplingRatio | integer | 否 | Percentage (0–100) of sampled data used as evaluation input. |
| Description | string | 否 | The description of the task. |
| Filters | array<object> | 否 | List of filter conditions to select trace data. |
| EvaluationConfig | EvaluationConfig | 否 | Configuration defining JSON paths to extract query, answer, and context from trace data. |
| ModelConfig | ModelConfig | 否 | Access configuration for the evaluation model (e.g., qwen, pai-judge). |
| PageNumber | integer | 否 | Page number for paginated results (default: 1). |
| PageSize | integer | 否 | Number of items per page (default: 10, max: 50). |
| Keyword | string | 否 | Search keyword matching task name, app name, description, or metric name. |

### 评估模型 (Evaluate Models) - EvaluationConfig

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| Query | object | 是 | Specifies JSON path to extract the user's question from trace data. |
| Answer | object | 是 | Specifies JSON path to extract the LLM's response. |
| Context | object | 是 | Specifies JSON path to extract reference context used by the model. |

Each field (Query, Answer, Context) contains sub-properties like `SpanName` and `JsonPath` to locate values within trace spans.

## 代码示例

### 创建在线评估任务 - Bash - Global

```bash
curl -X POST 'https://api.alibabacloud.com/api/PaiLLMTrace/2024-03-11/CreateOnlineEvalTask' \
-H 'Content-Type: application/json' \
-H 'Authorization: Bearer <your_access_token>' \
-d '{"TaskName":"my-llm-app-eval-task-1","AppName":"my-best-llm-app","StartTime":"2025-04-05 14:00:01","EndTime":"2025-06-05 14:00:01","SamplingFrequencyMinutes":9,"Description":"April to June data assessment","SamplingRatio":50}'
```

### 删除在线评估任务 - Python - Global

```python
import requests

url = 'https://api.alibabacloud.com/api/PaiLLMTrace/2024-03-11/DeleteOnlineEvalTask/1d3f2shp3cfjum4l74odz5gkkh'
headers = {
    'Authorization': 'Bearer <your_access_token>'
}

response = requests.delete(url, headers=headers)
print(response.status_code)
print(response.json())
```

### 列出在线评估任务 - Python - Global

```python
import requests

url = "https://api.alibabacloud.com/api/PaiLLMTrace/2024-03-11/ListOnlineEvalTasks"
headers = {
    "Content-Type": "application/json",
    "Authorization": "Bearer <your_access_token>"
}

response = requests.get(url, headers=headers)
print(response.json())
```

### 查询评估结果列表 - Bash - Global

```bash
curl -X GET 'https://api.alibabacloud.com/api/PaiLLMTrace/2024-03-11/ListOnlineEvalTaskResults' \
-H 'Authorization: Bearer <your_access_token>'
```

### 获取评估模板 - Bash - Global

```bash
curl -X GET 'https://api.alibabacloud.com/api/PaiLLMTrace/2024-03-11/GetEvaluationTemplates' \
-H 'Authorization: Bearer <your_access_token>'
```

### 停止评估任务 - HTTP - Global

```http
PUT /api/PaiLLMTrace/2024-03-11/StopOnlineEvalTask/1d3f2shp3cfjum4l74odz5gkkh HTTP/1.1
Host: api.alibabacloud.com
Authorization: Bearer <your_access_token>
```

## 常见问题

Q: What authentication method should I use for PAI Model Evaluation APIs?
A: Use Bearer Token authentication with the `Authorization: Bearer <your_access_token>` header. Obtain your token from the Alibaba Cloud console and store it securely (e.g., in the `ALIBABA_CLOUD_ACCESS_TOKEN` environment variable).

Q: Are these APIs region-specific?
A: No. All PAI Model Evaluation APIs use a single global endpoint: `https://api.alibabacloud.com/api/PaiLLMTrace/2024-03-11`. There is no need to specify a region like cn-hangzhou.

Q: Which models can be used for evaluation?
A: Supported models include `qwen`, `gpt`, `pai-judge`, and `themis`. These are specified in the `ModelConfig` when creating or updating an evaluation task. The actual model selection affects how traces are judged but does not change the API calling pattern.

Q: How do I retrieve evaluation results after starting a task?
A: Use `ListOnlineEvalTaskResults` or `ListEvalResults` with the `EvaluationId` (task ID) to fetch paginated results. Both APIs support filtering by trace IDs and pagination via `PageNumber` and `PageSize`.

Q: What is EvaluationConfig used for?
A: `EvaluationConfig` defines how to extract the user query, model answer, and context from your trace data (which is in JSON format). It uses JSON path expressions within specific span names to locate the relevant fields for evaluation.