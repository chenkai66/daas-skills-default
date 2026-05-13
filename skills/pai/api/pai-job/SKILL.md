---
name: pai-job
description: |
  This skill covers the Platform for AI (PAI) Job Configuration API, which allows developers to define and manage job-level settings such as resource policies, fault tolerance, RDMA support, OSS append mode, job retention, and advanced runtime configurations. It is used when submitting or updating AI workloads on Alibaba Cloud PAI. The configuration is typically embedded in job submission requests (e.g., for training, inference, or pipeline jobs) and controls non-model-specific execution behavior.
  Trigger: job, job settings, workload config, 作业配置, 作业设置, PAI job, AI job config, configure job, JobSettings, BusinessUserId, PipelineId, EnableRDMA, EnableTideResource, EnableErrorMonitoringInAIMaster, Tags, AdvancedSettings, Driver, SanityCheck, JobReservedPolicy, OversoldType, EnableOssAppend, code, API, SDK, programming, 编程, 调用, 接口
---

# Platform for AI (PAI) 作业配置 (Job Configuration)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 配置作业设置 (Configure Job Settings) | 同步 | Configure general settings for AI jobs. |

## API 调用模式

### 认证方式
The Job Configuration functionality is not a standalone API endpoint but is used as part of job submission requests (e.g., to PAI Training, PAI EAS, or PAI Pipeline APIs). Authentication is handled by the parent service.

- Use **Alibaba Cloud AccessKey-based authentication** via the `Authorization` header or SDK credentials.
- Set environment variables: `ALIBABA_CLOUD_ACCESS_KEY_ID` and `ALIBABA_CLOUD_ACCESS_KEY_SECRET`.
- When using Alibaba Cloud SDKs (e.g., `alibabacloud_paielasticdatasetaccelerator20220801`), credentials are automatically loaded from environment variables or explicit client configuration.

### 服务端点 (Endpoint)
Job configuration parameters are included in requests to PAI service endpoints. Common base URLs follow the region-specific pattern:

- `https://pai.cn-hangzhou.aliyuncs.com`
- `https://pai.cn-shanghai.aliyuncs.com`
- `https://pai.cn-beijing.aliyuncs.com`

The exact endpoint depends on the specific PAI product (e.g., Training, DSP, DSW) and region.

### 同步 (Synchronous)
Job configuration is embedded as a JSON object (typically under a `jobSettings` field) within a synchronous job creation or update request:

1. Construct a job submission payload containing the `JobSettings` object with desired parameters.
2. Send a POST or PUT request to the relevant PAI job management endpoint.
3. The service validates and applies the settings immediately; errors are returned in the response body.
4. No polling or async handling is needed—this is part of the main job submission flow.

Example structure in request body:
```json
{
  "jobSettings": {
    "BusinessUserId": "user-123",
    "PipelineId": "pipeline-456",
    "EnableRDMA": true,
    "Tags": {"env": "prod", "team": "ml"}
  }
}
```

## 参数参考

### 配置作业设置 (Configure Job Settings)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| BusinessUserId | string | 是 | User ID associated with the job. |
| Caller | string | 否 | Caller. |
| Tags | object | 否 | Custom tags. |
| PipelineId | string | 是 | Workflow ID. |
| EnableTideResource | boolean | 否 | Enable the job to use tide resources. |
| EnableErrorMonitoringInAIMaster | boolean | 否 | Enable job fault tolerance monitoring. |
| ErrorMonitoringArgs | string | 否 | Specify configuration parameters for fault tolerance monitoring, such as whether to enable log hang-based detection. |
| EnableRDMA | boolean | 否 | Enable the job to use RDMA. |
| EnableOssAppend | boolean | 否 | Enable OSS append writes. |
| OversoldType | string | 否 | Job's oversold resource usage method (not accepted, accepted, or only accepted). |
| AdvancedSettings | object | 否 | Additional advanced parameter settings. |
| Driver | string | 否 | NVIDIA driver configuration. |
| EnableSanityCheck | boolean | 否 | Enable computing power health check for the job. |
| SanityCheckArgs | string | 否 | Configuration parameters for computing power health check. |
| JobReservedMinutes | integer | 否 | Duration in minutes to retain the job after completion. |
| JobReservedPolicy | string | 否 | Policy for retaining the job after completion. |

## 代码示例

### Submit Training Job with Custom JobSettings - Python - cn-hangzhou

```python
from alibabacloud_paielasticdatasetaccelerator20220801.client import Client
from alibabacloud_tea_openapi import models as open_api_models
from alibabacloud_paielasticdatasetaccelerator20220801 import models as pai_models

def create_client():
    config = open_api_models.Config(
        access_key_id=os.getenv('ALIBABA_CLOUD_ACCESS_KEY_ID'),
        access_key_secret=os.getenv('ALIBABA_CLOUD_ACCESS_KEY_SECRET'),
        region_id='cn-hangzhou'
    )
    return Client(config)

def submit_job():
    client = create_client()
    job_settings = {
        "BusinessUserId": "user-12345",
        "PipelineId": "pipeline-67890",
        "EnableRDMA": True,
        "EnableTideResource": True,
        "Tags": {"project": "vision", "version": "v1"},
        "JobReservedMinutes": 1440,
        "JobReservedPolicy": "Always"
    }
    request = pai_models.CreateJobRequest(
        job_settings=job_settings,
        # other required fields like job_type, image, etc.
    )
    response = client.create_job(request)
    print(response.body.job_id)
```

### Job Configuration in JSON Payload - curl - cn-shanghai

```bash
curl -X POST "https://pai.cn-shanghai.aliyuncs.com/api/v1/jobs" \
  -H "Authorization: Bearer $(echo -n "$ALIBABA_CLOUD_ACCESS_KEY_ID:$ALIBABA_CLOUD_ACCESS_KEY_SECRET" | base64)" \
  -H "Content-Type: application/json" \
  -d '{
    "jobSettings": {
      "BusinessUserId": "alice",
      "PipelineId": "train-pipe-001",
      "EnableErrorMonitoringInAIMaster": true,
      "ErrorMonitoringArgs": "{\"enableLogHangDetection\": true}",
      "EnableOssAppend": true,
      "OversoldType": "accepted"
    },
    "jobType": "tensorflow",
    "image": "registry.cn-shanghai.aliyuncs.com/pai/tf-training:2.12-gpu-py3",
    "command": "python train.py"
  }'
```

### Configure Advanced Job Retention and Sanity Check - Python - cn-beijing

```python
job_config = {
    "BusinessUserId": "ml-team-prod",
    "PipelineId": "daily-train-v3",
    "EnableSanityCheck": True,
    "SanityCheckArgs": '{"gpuStressTest": true, "memoryCheck": true}',
    "JobReservedMinutes": 720,
    "JobReservedPolicy": "OnFailure",
    "Driver": "535.86.05",
    "EnableRDMA": True
}

# This dict is embedded into a larger job submission request
training_job = {
    "name": "resnet50-finetune",
    "jobSettings": job_config,
    "resource": {"instanceType": "ecs.gn7i-c8g1.2xlarge", "count": 4}
}
```

### Minimal JobSettings for Pipeline Execution - JSON

```json
{
  "jobSettings": {
    "BusinessUserId": "user-999",
    "PipelineId": "pipeline-abc-123"
  }
}
```

## 常见问题

Q: Is JobSettings a standalone API I can call directly?
A: No. JobSettings is a data structure embedded within job submission requests to PAI services (e.g., training, inference, pipelines). You include it in the request body when creating or updating a job.

Q: Which PAI services support JobSettings?
A: JobSettings is supported across PAI products including PAI Training, PAI EAS (Elastic Algorithm Service), and PAI Pipelines. The exact supported parameters may vary slightly by service.

Q: Do I need special permissions to use parameters like EnableRDMA or EnableTideResource?
A: Yes. Using advanced features like RDMA, tide resources, or custom drivers may require specific RAM permissions or be restricted to certain instance types and regions. Check your account’s service quotas and instance compatibility.

Q: How do I debug invalid JobSettings?
A: If job submission fails due to JobSettings, the error response will include a message indicating which field is invalid or unsupported. Validate your settings against the parameter reference and ensure your region/service supports the feature.

Q: Can I update JobSettings after a job has started?
A: Generally, no. JobSettings must be specified at job creation time. Some retention or monitoring settings might be adjustable post-start depending on the PAI service, but core settings like RDMA or driver cannot be changed after launch.