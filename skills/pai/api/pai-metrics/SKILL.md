---
name: pai-metrics
description: |
  This skill covers the Platform for AI (PAI) Training Metrics API, which allows developers to define custom metrics for monitoring and evaluating machine learning training jobs. It enables structured definition of metric names, descriptions, and log-parsing regular expressions to extract performance indicators from training logs. Use this API to integrate custom evaluation logic into PAI workflows.
  Trigger: API, SDK, 代码, code, 编程, programming, 调用, 接口, metrics, training metrics, evaluation, model performance, 训练指标, 指标定义, metric definition, regex, log parsing, PAI, Alibaba Cloud PAI, machine learning metrics, training evaluation, model monitoring, custom metrics, metric extraction
---

# Platform for AI (PAI) 训练指标 (Training Metrics)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 定义训练指标 (Define Training Metric) | 同步 | Define metric definitions for training evaluation. |

## API 调用模式

### 认证方式
The Training Metrics API does not require explicit authentication when used within Alibaba Cloud PAI training jobs or through internal service calls. However, when accessed via public endpoints as part of broader PAI API interactions, it typically inherits authentication from the parent service (e.g., PAI Training Service).

- If called as part of a PAI job configuration (e.g., in a YAML spec or SDK job submission), no separate auth header is needed.
- When used in standalone API contexts (rare), standard Alibaba Cloud authentication applies:
  - Header: `Authorization: Bearer <your_access_token>` or use STS tokens
  - Environment variable: `ALIBABA_CLOUD_ACCESS_KEY_ID` and `ALIBABA_CLOUD_ACCESS_KEY_SECRET`
- **Recommendation**: Use within PAI job definitions (e.g., via PAI Python SDK or YAML config) where authentication is handled automatically.

### 服务端点 (Endpoint)
This API is primarily used as a data structure within PAI training job configurations rather than as a standalone REST endpoint. It is embedded in requests to PAI Training Service endpoints such as:

- Base pattern: `https://pai-eas.{region}.aliyuncs.com` (for EAS-based inference) or `https://pai-dlc.{region}.aliyuncs.com` (for DLC training)
- Common regions: `cn-hangzhou`, `cn-shanghai`, `cn-beijing`

The `MetricDefinition` object is passed as part of the job specification payload, not via a dedicated `/metrics` endpoint.

### 同步 (Synchronous)
The metric definition is provided synchronously as part of a larger job submission request (e.g., to PAI DLC or EAS). There is no polling or streaming involved.

- Step 1: Construct a `MetricDefinition` object with `Name`, `Description`, and `Regex`
- Step 2: Embed this object in the training job configuration (e.g., in the `Metrics` field of a DLC job spec)
- Step 3: Submit the job via the appropriate PAI service API (e.g., CreateJob in DLC)
- The system parses training logs using the provided regex during job execution and surfaces metrics in PAI console or via GetJobMetrics APIs

## 参数参考

### 定义训练指标 (Define Training Metric)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| Name | string | 是 | The name of the metric. |
| Description | string | 是 | The description of the metric. |
| Regex | string | 是 | The regular expression to collect metrics from logs. |

> Note: In some contexts (e.g., SDK usage), these fields may be wrapped in a top-level `description` object of type `object`, but the core parameters remain `Name`, `Description`, and `Regex`.

## 代码示例

### Define Custom Training Metric in PAI DLC Job - Python - cn-hangzhou

```python
from alibabacloud_pai_dlc20201203.client import Client as DLCClient
from alibabacloud_tea_openapi import models as open_api_models

# Configure credentials and region
config = open_api_models.Config(
    access_key_id=os.environ['ALIBABA_CLOUD_ACCESS_KEY_ID'],
    access_key_secret=os.environ['ALIBABA_CLOUD_ACCESS_KEY_SECRET'],
    region_id='cn-hangzhou'
)
client = DLCClient(config)

# Define custom metric
metric_definition = {
    "Name": "val_accuracy",
    "Description": "Validation accuracy during training",
    "Regex": r"val_accuracy:\s*(\d+\.\d+)"
}

# Include in job spec (simplified)
job_spec = {
    "JobName": "my-training-job",
    "Image": "registry.cn-hangzhou.aliyuncs.com/pai/tensorflow:2.8.0-cpu-py38-ubuntu20.04",
    "Command": "python train.py",
    "Metrics": [metric_definition]
}

# Submit job (pseudo-code; actual method depends on SDK version)
# response = client.create_job(job_spec)
```

### Metric Definition in YAML Job Spec - text - cn-shanghai

```yaml
JobName: image-classification-job
Image: registry.cn-shanghai.aliyuncs.com/pai/pytorch:1.12.0-cuda11.3-gpu-py38
Command: python main.py --epochs 10
Metrics:
  - Name: loss
    Description: Training loss per epoch
    Regex: "loss:\s*(\d+\.\d+)"
  - Name: accuracy
    Description: Top-1 accuracy
    Regex: "accuracy:\s*(\d+\.\d+)"
```

### Extract Metrics from Log Using Defined Regex - Python - cn-beijing

```python
import re

# Simulated training log line
log_line = "Epoch 5 - loss: 0.2345, accuracy: 0.9210, val_accuracy: 0.8976"

# Metric definitions
metrics_config = [
    {"Name": "loss", "Regex": r"loss:\s*(\d+\.\d+)"},
    {"Name": "accuracy", "Regex": r"accuracy:\s*(\d+\.\d+)"},
    {"Name": "val_accuracy", "Regex": r"val_accuracy:\s*(\d+\.\d+)"}
]

extracted = {}
for metric in metrics_config:
    match = re.search(metric["Regex"], log_line)
    if match:
        extracted[metric["Name"]] = float(match.group(1))

print(extracted)  # {'loss': 0.2345, 'accuracy': 0.921, 'val_accuracy': 0.8976}
```

### Submit Job with Metrics via PAI Console-Compatible JSON - bash - cn-hangzhou

```bash
# This illustrates the JSON payload structure sent to PAI DLC
curl -X POST "https://pai-dlc.cn-hangzhou.aliyuncs.com/api/v1/jobs" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -d '{
    "JobName": "nlp-finetune",
    "Image": "registry.cn-hangzhou.aliyuncs.com/pai/transformers:4.20.0",
    "Command": "python run_glue.py",
    "Metrics": [
      {
        "Name": "eval_f1",
        "Description": "F1 score on validation set",
        "Regex": "eval_f1 = (\\d+\\.\\d+)"
      }
    ]
  }'
```

## 常见问题

Q: How do I test my regex before submitting a training job?
A: Use Python's `re` module or online regex testers with sample log lines from your training script. Ensure the regex captures exactly one numeric group (e.g., `(\d+\.\d+)`) that represents the metric value.

Q: Can I define multiple metrics in a single job?
A: Yes. The `Metrics` field accepts a list of `MetricDefinition` objects. Each must have a unique `Name` and a valid regex that matches your training logs.

Q: What happens if the regex doesn't match any log lines?
A: The metric will not appear in the job's metric timeline or results. Check your training script output format and adjust the regex accordingly. PAI does not throw errors for unmatched metrics.

Q: Are there reserved metric names I should avoid?
A: Avoid names like `loss`, `accuracy`, or framework-specific terms if they conflict with built-in metrics from TensorFlow, PyTorch, or EasyRec. Use descriptive, unique names (e.g., `my_custom_auc_score`).

Q: Is this API available outside of PAI training jobs (e.g., for inference)?
A: The `MetricDefinition` structure is primarily designed for training jobs in PAI DLC or similar services. For inference metrics, use EAS monitoring or custom logging instead.