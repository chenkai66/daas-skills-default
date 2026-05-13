---
name: pai-pipeline
description: |
  This skill covers the Platform for AI (PAI) Pipelines & Workflows API for managing ML pipelines and their executions. It includes creating, listing, updating, and deleting pipelines; launching, monitoring, rerunning, and terminating pipeline runs; and inspecting node status, logs, and outputs. All operations are synchronous REST API calls using Bearer Token authentication. Use this skill when working with DAG-based machine learning workflows in Alibaba Cloud PAI.
  Trigger: pipeline, workflow, pipeline job, 管道, 工作流, 管道作业, API, SDK, code, execution, run, programming, 编程, 接口, 调用, 代码
---

# Platform for AI (PAI) 管道与工作流 (Pipelines & Workflows)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 管理管道 (Manage Pipelines) | 同步 | Create, get, list, update, or delete ML pipelines. |
| 管理管道运行 (Manage Pipeline Runs) | 同步 | Create, get, list, start, stop, rerun, or terminate pipeline runs and their nodes. |
| 管理工作流作业 (Manage Workflow Jobs) | 同步 | Reference for managing pipeline and workflow jobs by function. |

## API 调用模式

### 认证方式
The primary authentication method is **Bearer Token**.

- Include the header: `Authorization: Bearer <your_api_key>`
- Store your credential in the environment variable: `ALIBABA_CLOUD_BEARER_TOKEN`
- While other auth methods may exist, Bearer Token is used consistently across all PAI Flow API examples and is recommended for simplicity and compatibility.

### 服务端点 (Endpoint)
The APIs use region-specific endpoints with the following pattern:

`https://api.aliyun.com/api/PAIFlow/2021-02-02/{Action}` (for China regions)  
`https://api.alibabacloud.com/api/PAIFlow/2021-02-02/{Action}` (for international regions)

Common regions include:
- `cn-hangzhou`
- `cn-shanghai`
- `cn-beijing`

### 同步 (Synchronous)
All PAI Pipeline & Workflow APIs follow a synchronous request-response pattern:

1. Send an HTTP request (GET, POST, PUT, or DELETE) to the appropriate endpoint with required parameters in the URL path, query string, or request body.
2. Include the `Authorization: Bearer <token>` header.
3. Receive an immediate JSON response containing the result or error details.
4. No polling or async handling is required — the operation completes before the response is returned.

This pattern applies to all operations: pipeline management (create, get, list, update, delete) and pipeline run management (create, get, list, start, stop, rerun, terminate, plus node status/logs/outputs queries).

## 参数参考

### 管理管道 (Manage Pipelines)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| WorkspaceId | string | true | The workspace ID. You can call ListWorkspaces to obtain the workspace ID. |
| Manifest | string | true | The pipeline definition. For more information, see the sample pipeline definition. |
| PipelineId | string | true | The pipeline ID. You can call ListPipelines to obtain the ID of the pipeline. |
| PageNumber | integer | false | The page number. Pages start from page 1. Default value: 1. |
| PageSize | integer | false | The number of entries per page. |
| PipelineIdentifier | string | false | The pipeline identifier. You can call ListPipelines to obtain the identifier. |
| PipelineProvider | string | false | The pipeline provider. The value is pai if the pipeline is provided by PAI. The value is the ID of the Alibaba Cloud account if the pipeline is created by using the account. |
| PipelineVersion | string | false | The pipeline version. |
| FuzzyMatching | boolean | false | Specifies whether to support fuzzy match. Valid values: false, true. |

### 管理管道运行 (Manage Pipeline Runs)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| PipelineRunId | string | true | The ID of the pipeline job. You can call ListPipelineRuns to obtain the ID of the pipeline job. |
| PipelineId | string | false | The pipeline ID. Must configure PipelineId or PipelineManifest. |
| PipelineManifest | string | false | The pipeline definition. Must configure PipelineId or PipelineManifest. |
| Name | string | false | The name of the pipeline job. If empty, system generates one. |
| Arguments | string | false | The parameters. |
| NoConfirmRequired | boolean | false | Whether to start the job immediately. true (default): start; false: create only. |
| WorkspaceId | string | true | The workspace ID. |
| SourceType | string | false | Source type: UNKNOWN (default), SDK, DESIGNER, M6. |
| SourceId | string | false | The source ID. |
| Options | string | false | JSON-formatted options for job creation. |
| Accessibility | string | false | Pipeline accessibility: PUBLIC (default), PRIVATE. |
| Verbose | boolean | false | Return detailed info including Manifest. |
| ManifestType | string | false | Manifest type: Raw (default), Frozen, Rendered, Expanded, Runtime. |
| NodeId | string | true | The ID of a node in the pipeline job. |
| Depth | integer | false | Query depth for node hierarchy. |
| Type | string | false | Node type: Logical (default), Physical. |
| TokenId | string | false | The ID of the shared pipeline job. |
| Offset | integer | false | Log offset. Default: 0. |
| FromTimeInSeconds | integer | false | Start timestamp (seconds) for log query. |
| ToTimeInSeconds | integer | false | End timestamp (seconds) for log query. |
| Keyword | string | false | Search keyword for logs (fuzzy match). |
| Reverse | boolean | false | Sort logs descending (true) or ascending (false, default). |
| Status | string | false | Filter by status: Initialized, Running, Succeeded, Failed, Terminated, Unknown, Skipped, Terminating. |
| SortBy | string | false | Sort field: PipelineId, UserId, StartedAt, etc. |
| Order | string | false | Sort order: ASC or DESC. |

## 代码示例

### Create a Pipeline - Bash - China

```bash
POST /api/v1/pipelines HTTP/1.1
```

### Get Pipeline Details - Python - International

```python
import requests

url = "https://api.alibabacloud.com/api/PAIFlow/2021-02-02/GetPipeline/pipeline-hynm2bv8wqhp5e****"
headers = {
    "Authorization": "Bearer <token>"
}

response = requests.get(url, headers=headers)
print(response.json())
```

### Create a Pipeline Run with Manifest - Python - International

```python
import requests

url = "https://api.alibabacloud.com/api/PAIFlow/2021-02-02/CreatePipelineRun"
headers = {
    "Content-Type": "application/json"
}
data = {
    "WorkspaceId": "84***",
    "PipelineManifest": "apiVersion: \"core/v1\"\nmetadata:\n  provider: \"1557702098******\"\n  version: \"v1\"\n  identifier: \"my_pipeline\"\n  name: \"source-transform\"\nspec:\n  inputs:\n    parameters:\n    - name: \"execution_maxcompute\"\n      type: \"Map\"\n  pipelines:\n  - apiVersion: \"core/v1\"\n    metadata:\n      provider: \"pai\"\n      version: \"v1\"\n      identifier: \"data_source\"\n      name: \"data_source\"\n      displayName: \"Read-Table-1\"\n    spec:\n      arguments:\n        parameters:\n        - name: \"inputTableName\"\n          value: \"pai_online_project.wumai_data\"\n        - name: \"partition\"\n          value: \"20220101\"\n        - name: \"execution\"\n          from: \"{{inputs.parameters.execution_maxcompute}}\"\n  - apiVersion: \"core/v1\"\n    metadata:\n      provider: \"pai\"\n      version: \"v1\"\n      identifier: \"type_transform\"\n      name: \"type_transform\"\n      displayName: \"Data Type Conversion-1\"\n    spec:\n      arguments:\n        artifacts:\n        - name: \"inputTable\"\n          from: \"{{pipelines.data_source.outputs.artifacts.outputTable}}\"\n        parameters:\n        - name: \"cols_to_double\"\n          value: \"time,hour,pm2,pm10,so2,co,no2\"\n        - name: \"execution\"\n          from: \"{{inputs.parameters.execution_maxcompute}}\"\n      dependencies:\n      - \"data_source\""}

response = requests.post(url, headers=headers, json=data)
print(response.text)
```

### List Pipeline Runs with Filtering - Python - China

```python
import requests

url = "https://api.aliyun.com/api/PAIFlow/2021-02-02/ListPipelineRuns"
headers = {
    "Authorization": "Bearer <your_access_token>",
    "Content-Type": "application/json"
}
params = {
    "PageNumber": 1,
    "PageSize": 10,
    "Status": "Succeeded"
}

response = requests.get(url, headers=headers, params=params)
print(response.json())
```

### Get Node Logs - Python - International

```python
import requests

url = 'https://api.alibabacloud.com/api/PAIFlow/2021-02-02/ListPipelineRunNodeLogs'
params = {
    'PipelineRunId': 'flow-73186********nku43',
    'NodeId': 'node-hh5yc********mz8ms',
    'Offset': 0,
    'PageSize': 100,
    'FromTimeInSeconds': 1612180056,
    'Keyword': 'abc',
    'Reverse': False,
    'ToTimeInSeconds': 1612180056,
    'TokenId': 'https://pai.console.aliyun.com/?regionId=cn-hangzhou&amp;workspaceId=102******&amp;mode=noSidebar#/paiflow/pipeline-runs/flow-6y7******?Token=eyJ0e******'
}
headers = {
    'Authorization': 'Bearer <token>',
    'Content-Type': 'application/json'
}

response = requests.get(url, params=params, headers=headers)
print(response.json())
```

### Get Node Outputs - Bash - China

```bash
curl -X GET 'https://api.aliyun.com/api/PAIFlow/2021-02-02/ListPipelineRunNodeOutputs?PipelineRunId=flow-n06dn********rfc53&NodeId=node-n06dn********rfc53&Depth=2' -H 'Authorization: Bearer <token>'
```

### Sample PAI-Flow Manifest - YAML - All

```yaml
apiVersion: core/v1
metadata:
  provider: '13266******76250'
  version: v1
  identifier: echo
spec:
  inputs:
    parameters:
    - name: outputTableName
      type: String
      value: pai_temp_outputTable
  outputs:
    artifacts:
    - name: outputTable
      metadata:
        type:
          DataSet:
            locationType: MaxComputeTable
      desc: SQL Script Output Port
  container:
    image: 'registry.cn-shanghai.aliyuncs.com/paiflow-core/max-compute-executor:v1.1.4'
    command:
    - sh
    - -c
    args:
    - |
      mkdir -p /pai/outputs/artifacts/outputTable/
      echo '{"metadata":{"type":{"DataSet":{"locationType":"MaxComputeTable"}}}' > /pai/outputs/artifacts/outputTable/metadata
      echo '{"location": {"endpoint": "http://service.cn-shanghai.maxcompute.aliyun.com/api",
      "project": "wyl_t******t2", "table":  "{{inputs.parameters.outputTableName}}"}}' > /pai/outputs/artifacts/outputTable/value
```

## 常见问题

Q: How do I authenticate API requests to PAI Pipelines?
A: Use Bearer Token authentication by setting the `Authorization: Bearer <your_token>` header. Obtain your token from Alibaba Cloud credentials and store it in `ALIBABA_CLOUD_BEARER_TOKEN`.

Q: What is the difference between PipelineId and PipelineRunId?
A: `PipelineId` identifies a reusable pipeline template (DAG definition), while `PipelineRunId` identifies a specific execution instance of that pipeline (a job run).

Q: Can I create a pipeline run without a pre-existing pipeline?
A: Yes. You can either specify a `PipelineId` (to run an existing pipeline) or provide a full `PipelineManifest` inline to define and run a pipeline in one request.

Q: How do I monitor the status of my pipeline run?
A: Use `GetPipelineRun` to check overall status, or `ListPipelineRunNodeStatus` to inspect individual node states. All APIs are synchronous and return current status immediately.

Q: Are there any rate limits on these APIs?
A: Yes, Alibaba Cloud APIs enforce default rate limits per user. For high-throughput scenarios, implement exponential backoff and consult the PAI service quotas documentation for exact limits.