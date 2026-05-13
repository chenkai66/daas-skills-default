---
name: pai-training
description: |
  This skill covers the Platform for AI (PAI) Training Management APIs for managing and monitoring machine learning training jobs on Alibaba Cloud. It includes capabilities to create, list, stop, and delete training jobs; manage job labels; retrieve logs, metrics, events, and error info; define hyperparameters and training metrics; and control hyperparameter optimization (HPO) experiments and trials. Supported algorithms include ev_classification. Key concepts include training config, job instances, spot instances, HPO methods (grid search, random search, bayesian), and metric tracking.
  Trigger: API, ML, SDK, bayesian, code, ev_classification, experiment, grid search, hpo, hyperparameter, instance events, instance metrics, job events, job instance, job logs, job metrics, machine learning, metric, model training, optimization, programming, random search, stop training, train, training config, training instance, training job, training labels, trial, tuning, 代码, 优化, 实验, 接口, 编程, 网格搜索, 试验, 调优, 调用, 贝叶斯, 超参优化, 超参数, 随机搜索
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是以下路径选择 skill 的一种实现路径。如果你不确定该用哪条路径，先查看对应的 routing skill：

> - [监控与调试AI作业](../../intent/pai-monitor-jobs/SKILL.md)
> - [训练机器学习模型](../../intent/pai-train-model/SKILL.md)


# Platform for AI (PAI) 训练管理 (Training Management)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 管理训练作业 (Manage Training Jobs) | 同步 | Create, delete, get, list, and stop training jobs. |
| 监控训练作业 (Monitor Training Jobs) | 同步 | Get training job error info, latest metrics, logs, events, and output models. |
| 管理训练作业标签 (Manage Training Job Labels) | 同步 | Update and delete labels for training jobs. |
| 获取共享令牌 (Get Share Token) | 同步 | Retrieve a token for sharing training job access. |
| 创建训练作业 (Create Training Job) | 同步 | Create a machine learning training job for specific models like ev_classification. |
| 定义超参数 (Define Hyperparameters) | 同步 | Define hyperparameter definitions and ranges for model training. |
| 定义训练指标 (Define Training Metrics) | 同步 | Define metric definitions for tracking during model training. |
| 列出训练作业实例事件 (List Training Job Instance Events) | 同步 | List events occurring at the training job instance level. |
| 重启HPO试验 (Restart HPO Trials) | 同步 | 重启超参数优化试验 |
| 更新HPO实验 (Update HPO Experiment) | 同步 | 更新超参数优化实验配置 |

## API 调用模式

### 认证方式
Use Bearer Token authentication with your Alibaba Cloud API key.

- Include the header: `Authorization: Bearer <your_api_key>`
- Store your credential in the environment variable: `ALIBABA_CLOUD_API_KEY`
- This is the primary and recommended authentication method for all PAI Training Management APIs.

### 服务端点 (Endpoint)
The base URL pattern for PAI Training Management APIs is region-specific:

`https://api.aliyun.com/api/PaiStudio/2022-01-12` (China regions)  
`https://api.alibabacloud.com/api/PaiStudio/2022-01-12` (International regions)

Common regions include:
- cn-hangzhou
- cn-shanghai  
- cn-beijing

For HPO-specific APIs (e.g., RestartHpoTrials, UpdateHpoExperiment), use:
`https://api.alibabacloud.com/api/paiAutoML/2022-08-28` (all regions)

### 同步
All APIs in this domain follow a synchronous request-response pattern:
1. Send an HTTP request (GET, POST, PUT, or DELETE) to the appropriate endpoint
2. Include required parameters as query string (GET) or JSON body (POST/PUT)
3. Include the `Authorization: Bearer <token>` header
4. Receive an immediate JSON response with results or status
5. Handle errors based on HTTP status codes and error fields in the response

No polling or streaming is required — each call completes in a single round trip.

## 参数参考

### 创建训练作业 (Create Training Job)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| AlgorithmName | string | false | Algorithm name. |
| AlgorithmProvider | string | false | Algorithm provider. |
| AlgorithmVersion | string | false | Algorithm version. |
| ComputeResource | object | false | Compute resource configuration. |
| HyperParameters | array<object> | false | Training hyperparameters configuration. |
| InputChannels | array<object> | false | Training input data configuration. |

### 列表训练作业 (List Training Jobs)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| WorkspaceId | string | false | The ID of the workspace. |
| PageNumber | integer | false | The page number of the results to return. |
| PageSize | integer | false | The number of entries to return on each page. |
| SortBy | string | false | The field to sort the results by. |
| Order | string | false | The sort order. Valid values: ASC, DESC. |
| TrainingJobName | string | false | The name of the training job. |
| Status | string | false | The status of the training job. |
| TrainingJobId | string | false | The ID of the training job. |
| Labels | object | false | The labels of the training job, specified as key-value pairs. |
| StartTime | string | false | The start of the time range to filter training jobs by creation time. The default is 7 days ago. |
| EndTime | string | false | The end of the time range to filter training jobs by creation time. The default is the current time. |
| AlgorithmProvider | string | false | The provider of the algorithm. |
| AlgorithmName | string | false | The name of the algorithm. |
| IsTempAlgo | boolean | false | Specifies whether the algorithm is temporary. |

### 定义超参数 (Define Hyperparameters)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| DefaultValue | string | false | The default value of the hyperparameter. |
| Type | string | false | The type of the hyperparameter. |
| Description | string | false | The description of the hyperparameter. |
| Required | boolean | false | Specifies whether the parameter is required. |
| Name | string | false | The name of the parameter. |
| Range | object | false | The value range of the parameter. |
| DisplayName | string | false | The display name of the parameter. |

### 定义超参数范围 (HyperParameterRange)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| Enum | array | false | Hyperparameter enumeration list. |
| MinLength | integer | false | Minimum length. |
| MaxLength | integer | false | Maximum length. |
| Minimum | string | false | Minimum value. |
| Maximum | string | false | Maximum value. |
| ExclusiveMinimum | boolean | false | Whether the minimum value is exclusive. |
| ExclusiveMaximum | boolean | false | Whether the maximum value is exclusive. |
| Pattern | string | false | Regular expression. |

### 定义训练指标 (Define Training Metrics)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| Description | string | true | The description of the metric. |
| Regex | string | true | The regular expression to collect metrics from logs. |
| Name | string | true | The name of the metric. |

### 重启HPO试验 (Restart HPO Trials)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| ExperimentId | string | false | The ID of the experiment. |
| TrialIds | array | false | The IDs of the trials that you want to restart. |
| TrialHyperParameters | string | false | A new hyperparameter configuration of a trial. The system starts a new trial by using this configuration. |

## 代码示例

### 获取训练作业详情 - Python - China

```python
import requests

url = "https://api.aliyun.com/api/PaiStudio/2022-01-12/GetTrainingJob"
params = {
    "TrainingJobId": "train129f212o89d"
}
headers = {
    "Authorization": "Bearer <token>"
}

response = requests.get(url, params=params, headers=headers)
print(response.json())
```

### 列出训练作业日志 - Python - China

```python
import requests

url = "https://api.aliyun.com/api/PaiStudio/2022-01-12/ListTrainingJobLogs"
params = {
    "TrainingJobId": "train129f212o89d",
}
headers = {
    "Authorization": "Bearer <token>"
}

response = requests.get(url, params=params, headers=headers)
print(response.json())
```

### 获取训练作业最新指标 - Bash - All Regions

```bash
curl -X GET 'https://api.aliyun.com/api/PaiStudio/2022-01-12/GetTrainingJobLatestMetrics' -H 'Authorization: Bearer <token>'
```

### 列出训练作业实例指标 - Python - All Regions

```python
import requests

url = 'https://api.aliyun.com/api/PaiStudio/2022-01-12/ListTrainingJobInstanceMetrics'
params = {
    'TrainingJobId': 'trains930928remn',
    'MetricType': 'GpuCoreUsage',
    'TimeStep': '10s'
}
headers = {
    'Authorization': 'Bearer <token>'
}

response = requests.get(url, params=params, headers=headers)
print(response.json())
```

### 列出训练作业输出模型 - Bash - China

```bash
curl -X GET 'https://api.aliyun.com/api/PaiStudio/2022-01-12/ListTrainingJobOutputModels?TrainingJobId=traineyfz0m2hsfv' -H 'Authorization: Bearer <token>'
```

### 列出训练作业实例事件 - Python - All Regions

```python
import requests

url = 'https://api.aliyun.com/api/PaiStudio/2022-01-12/ListTrainingJobInstanceEvents'
params = {
    'TrainingJobId': 'train76rcaupa2cz',
    'InstanceId': 'train76rcaupa2cz-master-0',
    'pageNumber': '1',
    'pageSize': '100',
    'startTime': '2020-11-08T16:00:00Z',
    'endTime': '2020-11-08T16:00:00Z'
}
headers = {
    'Authorization': 'Bearer <token>'
}

response = requests.get(url, params=params, headers=headers)
print(response.json())
```

### 重启HPO试验 - Bash - All Regions

```bash
curl -X POST 'https://api.alibabacloud.com/api/paiAutoML/2022-08-28/RestartHpoTrials' -H 'Content-Type: application/json' -d '{"ExperimentId": "abcde", "body": {"TrialIds": ["xrYq99", "xrYq9N"]}}'
```

### 列出训练作业 - Python - China

```python
import requests

url = 'https://api.aliyun.com/api/PaiStudio/2022-01-12/ListTrainingJobs'
headers = {
    'Authorization': 'Bearer <token>',
    'Content-Type': 'application/json'
}

response = requests.get(url, headers=headers)
print(response.json())
```

## 常见问题

Q: How do I authenticate API calls to PAI Training Management?
A: Use Bearer Token authentication by including the header `Authorization: Bearer <your_api_key>` in all requests. Store your API key in the `ALIBABA_CLOUD_API_KEY` environment variable.

Q: What regions are supported for PAI Training Management APIs?
A: For China regions, use endpoints under `api.aliyun.com`. For international regions, use `api.alibabacloud.com`. Common regions include cn-hangzhou, cn-shanghai, and cn-beijing. HPO APIs use a separate endpoint that works across all regions.

Q: How can I monitor my training job's progress and performance?
A: Use multiple monitoring APIs: `GetTrainingJobLatestMetrics` for current metric values, `ListTrainingJobMetrics` for historical metric data, `ListTrainingJobLogs` for log output, `ListTrainingJobInstanceMetrics` for resource utilization (GPU/CPU/memory), and `ListTrainingJobEvents` for lifecycle events.

Q: What hyperparameter optimization methods are supported?
A: The platform supports grid search, random search, and Bayesian optimization through the HPO (hyperparameter optimization) APIs. You can define hyperparameter ranges using the `HyperParameterDefinition` and `HyperParameterRange` structures.

Q: How do I handle failed training jobs or trials?
A: For regular training jobs, use `GetTrainingJobErrorInfo` to retrieve detailed error information. For HPO experiments, you can restart failed trials using the `RestartHpoTrials` API by specifying the trial IDs or hyperparameter configurations to retry.