---
name: pai-event
description: |
  This skill covers the Platform for AI (PAI) Event Integration API, specifically for receiving and processing system event messages from DataWorks. It enables developers to integrate PAI with DataWorks workflows by accepting structured event notifications via a synchronous HTTP endpoint. The API requires bearer token authentication and supports both China and international regions.
  Trigger: API, SDK, 代码, code, 编程, programming, 调用, 接口, event, DataWorks, notification, webhook, 事件, 通知, 回调, accept
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [监控与调试AI作业](../../intent/pai-monitor-jobs/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# Platform for AI (PAI) 事件集成 (Event Integration)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 接收DataWorks事件 (Accept DataWorks Events) | 同步 | 接收并处理来自DataWorks的数据事件。 |

## API 调用模式

### 认证方式
The primary authentication method is **Bearer Token**.

- Include the header: `Authorization: Bearer <your_api_key>`
- Store your credential in the environment variable: `ALIBABA_CLOUD_BEARER_TOKEN`
- While other Alibaba Cloud services may use AccessKey-based signatures, this specific PAI Event Integration API uses Bearer Token as shown in official examples.

### 服务端点 (Endpoint)
The API uses region-specific endpoints under the Alibaba Cloud API gateway:

- China region: `https://api.aliyun.com/api/AIWorkSpace/2021-02-04/AcceptDataworksEvent`
- International region: `https://api.alibabacloud.com/api/AIWorkSpace/2021-02-04/AcceptDataworksEvent`

Common regions include `cn-hangzhou`, `cn-shanghai`, and `cn-beijing`, though the endpoint is abstracted through the global API gateways above.

### 同步 (Synchronous)
This API follows a standard synchronous request-response pattern:

1. Send a POST request to the endpoint with a JSON body containing event data.
2. Include the `Authorization: Bearer <token>` header.
3. The server processes the event immediately and returns a response with status and request ID.
4. No polling or streaming is required—results are returned in the same HTTP transaction.

## 参数参考

### 接收DataWorks事件 (Accept DataWorks Events)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| body | object | false | The request struct. |
| MessageId | string | false | The ID of the DataWorks open message. |
| Data | object | false | The event content of the message. |

> Note: The top-level JSON payload typically includes a `requestId` field for tracing, as shown in examples.

## 代码示例

### Accept DataWorks Event - HTTP Request - All Regions

```http
POST /api/v1/workspaces/action/acceptdataworksevent HTTP/1.1
Host: api.aliyun.com
Authorization: Bearer YOUR_BEARER_TOKEN
Content-Type: application/json

{
  "requestId": "ADF6D849-*****-7E7030F0CE53"
}
```

### Accept DataWorks Event - JSON Payload - All Regions

```json
{
  "requestId": "ADF6D849-*****-7E7030F0CE53"
}
```

### Accept DataWorks Event - Python - China Region

```python
import os
import requests

url = "https://api.aliyun.com/api/AIWorkSpace/2021-02-04/AcceptDataworksEvent"
headers = {
    "Authorization": f"Bearer {os.getenv('ALIBABA_CLOUD_BEARER_TOKEN')}",
    "Content-Type": "application/json"
}
payload = {
    "requestId": "ADF6D849-*****-7E7030F0CE53"
}

response = requests.post(url, json=payload, headers=headers)
print(response.status_code)
print(response.json())
```

### Accept DataWorks Event - Bash (curl) - International Region

```bash
curl -X POST \
  https://api.alibabacloud.com/api/AIWorkSpace/2021-02-04/AcceptDataworksEvent \
  -H "Authorization: Bearer $ALIBABA_CLOUD_BEARER_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "requestId": "ADF6D849-*****-7E7030F0CE53"
  }'
```

## 常见问题

Q: What authentication method should I use for the PAI Event Integration API?
A: Use Bearer Token authentication with the `Authorization: Bearer <token>` header. Set your token via the `ALIBABA_CLOUD_BEARER_TOKEN` environment variable.

Q: Is this API asynchronous or synchronous?
A: It is a synchronous API—events are processed immediately upon receipt, and the response is returned in the same HTTP call.

Q: Which regions are supported for this API?
A: The API is accessible via two global endpoints: one for China (`api.aliyun.com`) and one for international users (`api.alibabacloud.com`). Underlying resources may reside in regions like cn-hangzhou or cn-shanghai, but you do not need to specify them directly.

Q: What should I include in the request body?
A: At minimum, include a `requestId` field for traceability. Additional event details from DataWorks may be passed in the `Data` object, but the exact structure depends on the originating DataWorks event type.

Q: Can I use Alibaba Cloud AccessKey instead of a Bearer Token?
A: No—the documented examples and endpoint specification require a Bearer Token. Do not attempt to use Signature-based authentication (e.g., with AccessKey ID/Secret) for this specific API.