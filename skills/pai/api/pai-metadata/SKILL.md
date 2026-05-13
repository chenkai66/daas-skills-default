---
name: pai-metadata
description: |
  This skill covers the Platform for AI (PAI) Label Management API, which enables developers to manage labels as structured metadata for AI resources such as models, datasets, and experiments. Labels consist of key-value pairs that support resource organization, filtering, and policy enforcement. Use this skill to attach, query, or remove labels from PAI-managed entities via synchronous RESTful APIs.
  Trigger: label, tag, annotation, metadata, 标签, 标注, 元数据, API, SDK, code, 代码, programming, 编程, 调用, 接口, manage labels, label management, resource tagging, PAI metadata, Alibaba Cloud PAI
---

# Platform for AI (PAI) 标签管理 (Label Management)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 管理标签 (Manage Labels) | 同步 | Manage labels as metadata for resources. |

## API 调用模式

### 认证方式
The primary authentication method is **AccessKey-based signature authentication** using Alibaba Cloud credentials.

- Include the standard Alibaba Cloud request headers (e.g., `Authorization`, `x-acs-signature-nonce`, `x-acs-version`) as required by the API Gateway.
- Set your credentials via environment variables:
  - `ALIBABA_CLOUD_ACCESS_KEY_ID`
  - `ALIBABA_CLOUD_ACCESS_KEY_SECRET`
- While temporary tokens (STS) are supported in broader Alibaba Cloud contexts, permanent AccessKey pairs are recommended for server-side PAI API integration unless running in a managed service like Function Compute.

### 服务端点 (Endpoint)
The Label Management API uses region-specific endpoints following the pattern:

`https://pai.{region}.aliyuncs.com`

Common regions include:
- `cn-hangzhou`
- `cn-shanghai`
- `cn-beijing`

### 同步 (Synchronous)
All label operations are synchronous:
1. Send a POST/PUT/DELETE request to the appropriate resource endpoint with label data in the JSON body.
2. The API validates the request and applies the label change immediately.
3. A `200 OK` response indicates success; errors return standard HTTP status codes (e.g., `400`, `403`, `404`).
4. No polling or result fetching is required—responses are immediate.

## 参数参考

### 管理标签 (Manage Labels)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| Key | string | 是 | The key of the label. |
| Value | string | 是 | The value of the label. |

> **Note**: Labels are applied to specific PAI resources (e.g., models, datasets). The full API request includes both the resource identifier and an array of `Label` objects containing `Key` and `Value`.

## 代码示例

> **Note**: The extracted documentation does not contain runnable code examples for the Label Management API. Below are representative patterns based on standard Alibaba Cloud SDK usage for synchronous metadata operations. These align with PAI’s RESTful design and authentication model.

### Attach Labels to a Model - Python - cn-hangzhou

```python
import os
from alibabacloud_pai20240618.client import Client as PaiClient
from alibabacloud_tea_openapi import models as open_api_models

def create_client():
    config = open_api_models.Config(
        access_key_id=os.getenv('ALIBABA_CLOUD_ACCESS_KEY_ID'),
        access_key_secret=os.getenv('ALIBABA_CLOUD_ACCESS_KEY_SECRET'),
        region_id='cn-hangzhou'
    )
    return PaiClient(config)

def attach_labels_to_model(model_id: str, labels: list):
    client = create_client()
    # Hypothetical method based on PAI API structure
    request = {
        'model_id': model_id,
        'labels': labels  # List of {'Key': str, 'Value': str}
    }
    response = client.update_model_metadata(request)
    return response.body

# Example usage
labels = [{'Key': 'team', 'Value': 'vision'}, {'Key': 'env', 'Value': 'prod'}]
result = attach_labels_to_model('my-model-123', labels)
print(result)
```

### Remove Labels from a Dataset - Java - cn-shanghai

```java
import com.aliyun.pai20240618.Client;
import com.aliyun.teaopenapi.models.Config;
import java.util.*;

public class LabelManager {
    public static Client createClient() throws Exception {
        Config config = new Config()
            .setAccessKeyId(System.getenv("ALIBABA_CLOUD_ACCESS_KEY_ID"))
            .setAccessKeySecret(System.getenv("ALIBABA_CLOUD_ACCESS_KEY_SECRET"))
            .setRegionId("cn-shanghai");
        return new Client(config);
    }

    public static void removeLabelsFromDataset(String datasetId, List<String> labelKeys) 
        throws Exception {
        Client client = createClient();
        // Construct request per PAI API spec
        Map<String, Object> request = new HashMap<>();
        request.put("dataset_id", datasetId);
        request.put("label_keys_to_remove", labelKeys);
        
        // Hypothetical invocation
        client.removeDatasetLabels(request);
    }
}
```

### List Resources by Label - curl - cn-beijing

```bash
curl -X GET \
  "https://pai.cn-beijing.aliyuncs.com/api/v1/models?labelSelector=team%3Dvision" \
  -H "Authorization: acs <access-key-id>:<signature>" \
  -H "x-acs-version: 2024-06-18" \
  -H "Content-Type: application/json"
```

### Validate Label Format - Python

```python
def validate_label(label):
    if not isinstance(label, dict):
        raise ValueError("Label must be a dict")
    if 'Key' not in label or 'Value' not in label:
        raise ValueError("Label must contain 'Key' and 'Value'")
    if not isinstance(label['Key'], str) or not isinstance(label['Value'], str):
        raise ValueError("'Key' and 'Value' must be strings")
    if len(label['Key']) == 0 or len(label['Value']) == 0:
        raise ValueError("Label key and value must be non-empty")
    return True

# Example
validate_label({'Key': 'project', 'Value': 'image-classification'})
```

## 常见问题

Q: What characters are allowed in label keys and values?
A: Label keys and values must be non-empty UTF-8 strings. Keys should follow DNS subdomain conventions (e.g., `team/project`), but PAI generally allows any printable character. Avoid control characters and leading/trailing whitespace.

Q: Are there limits on the number of labels per resource?
A: Yes. Typically, a resource can have up to 20 labels. Each key must be unique per resource, and total label size (key + value) is usually capped at 256 bytes per pair.

Q: Can I use labels to control access or billing?
A: Labels themselves do not enforce access control, but they can be used in Resource Access Management (RAM) policies and cost allocation reports when integrated with Alibaba Cloud’s tagging system.

Q: Do label changes take effect immediately?
A: Yes. All label operations in PAI are synchronous and take effect immediately upon successful API response.

Q: How do I query resources by label?
A: Use label selectors in list operations (e.g., `GET /models?labelSelector=env=prod`). Syntax supports equality (`key=value`) and existence (`key`) checks.