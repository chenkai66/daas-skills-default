---
name: es-api-response
description: |
  This skill covers handling and parsing standard Elasticsearch OpenAPI responses, including both successful and error response structures. It explains the common fields such as requestId, result, httpCode, code, and message, and provides guidance on interpreting API results in application code.
  Trigger: API, SDK, 代码, code, 编程, programming, 调用, 接口, API response, response parsing, OpenAPI response, Elasticsearch response, response API, response SDK, response handling, 解析响应, 响应结构, 错误码, requestId, result, httpCode, code, message, 异常处理, 成功响应
---

# Elasticsearch API响应处理 (API Response Handling)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 解析API响应 (Parse API Response) | 同步 | Parse and handle OpenAPI response structures from Elasticsearch. |

## API 调用模式

### 认证方式
Elasticsearch OpenAPI responses themselves do not define an authentication method — authentication is handled at the API request level by the calling service (e.g., Alibaba Cloud Elasticsearch instance APIs). However, when invoking Elasticsearch-compatible endpoints on Alibaba Cloud, the primary authentication method is **AccessKey-based signature**.

- Use standard Alibaba Cloud request signing (typically via SDKs)
- Set credentials via environment variables: `ALIBABA_CLOUD_ACCESS_KEY_ID` and `ALIBABA_CLOUD_ACCESS_KEY_SECRET`
- For direct HTTP calls, sign requests using the [Alibaba Cloud Signature Version 1.0](https://help.aliyun.com/document_detail/31952.html) process

> Note: The response structure described in this skill is independent of authentication — it applies to any valid API call that returns a standard OpenAPI-compliant response.

### 服务端点 (Endpoint)
Elasticsearch API responses follow a consistent structure regardless of endpoint. The base URL pattern for Alibaba Cloud Elasticsearch APIs is:

```text
https://elasticsearch.{region}.aliyuncs.com
```

Common regions include:
- `cn-hangzhou`
- `cn-shanghai`
- `cn-beijing`

### 同步
All Elasticsearch OpenAPI responses in this domain are synchronous:
1. Client sends an HTTP request to the Elasticsearch API endpoint
2. Server processes the request immediately
3. Server returns a JSON response with either success or error structure
4. Client parses the top-level fields (`requestId`, `result`, `httpCode`, etc.) to determine outcome

No polling or streaming is involved — the full response is returned in a single HTTP round-trip.

## 参数参考

### 解析API响应 (Parse API Response)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| requestId | string | 是 | Unique identifier for the API request, used for troubleshooting and log tracing |
| result | object / array | 否 | The actual data returned by the API on success; present only in successful responses |
| httpCode | integer | 否 | HTTP status code mirrored in the response body; typically appears in error responses |
| code | string | 否 | Machine-readable error code (e.g., "App.NotFound"); present only in error responses |
| message | string | 否 | Human-readable error description; present only in error responses |

> Note: In successful responses, `result` contains the payload (e.g., search hits, cluster stats), while `requestId` is always present. In error responses, `result` is absent, and `httpCode`, `code`, and `message` describe the failure.

## 代码示例

### Successful Response Structure - JSON - all

```json
{
    "requestId": "D77D0DAF-790D-F5F5-A9C0-133738165014",
    "result": (Array|Object)
}
```

### Error Response Structure - JSON - all

```json
{
    "requestId": "BD1EA715-DF6F-06C2-004C-C1FA0D3A9820",
    "httpCode": 404,
    "code": "App.NotFound",
    "message": "App not found"
}
```

### Parse Response in Python - Python - cn-hangzhou

```python
import json
import requests
from alibabacloud_tea_openapi import models as open_api_models
from alibabacloud_tea_util import models as util_models

# Example assumes you've made a request via Alibaba Cloud SDK
# and received a response object with a body attribute

def handle_es_response(response_body: str):
    data = json.loads(response_body)
    
    if "result" in data:
        print(f"Request succeeded: {data['requestId']}")
        return data["result"]
    else:
        print(f"Request failed: {data['requestId']}")
        print(f"Error {data['httpCode']}: {data['code']} - {data['message']}")
        raise Exception(data["message"])

# Usage (pseudo-code)
# response = client.get_cluster_info()
# cluster_info = handle_es_response(response.body)
```

### Handle Response with Error Checking in Java - Java - cn-shanghai

```java
import com.alibaba.fastjson.JSON;
import com.alibaba.fastjson.JSONObject;

public class ESResponseHandler {
    public static Object parseResponse(String responseBody) throws Exception {
        JSONObject json = JSON.parseObject(responseBody);
        
        if (json.containsKey("result")) {
            System.out.println("Success: " + json.getString("requestId"));
            return json.get("result");
        } else {
            String requestId = json.getString("requestId");
            int httpCode = json.getIntValue("httpCode");
            String errorCode = json.getString("code");
            String message = json.getString("message");
            
            System.err.printf("Error [%s]: %d %s - %s%n", requestId, httpCode, errorCode, message);
            throw new RuntimeException(message);
        }
    }
}
```

## 常见问题

Q: Is the `requestId` guaranteed to be present in every response?
A: Yes. Every Elasticsearch OpenAPI response from Alibaba Cloud includes a `requestId` field, regardless of success or failure. Use it for support tickets and log correlation.

Q: What does it mean if both `result` and error fields (`code`, `message`) appear in the same response?
A: This should not occur in standard responses. A well-formed response will contain either `result` (success) or the error triplet (`httpCode`, `code`, `message`) — never both. If observed, treat it as an internal server anomaly and contact support with the `requestId`.

Q: How do I distinguish between HTTP-level errors (e.g., 401 Unauthorized) and application-level errors (e.g., "App.NotFound")?
A: HTTP-level errors may prevent a JSON response body entirely (e.g., returning plain text). However, when the Elasticsearch API returns a JSON body with `httpCode`, `code`, and `message`, it indicates an application-level error that was successfully processed by the service but rejected due to business logic (e.g., invalid resource ID).

Q: Can the `result` field be null or empty?
A: Yes. Some successful operations (e.g., index deletion, configuration updates) may return a `result` that is `null`, an empty object `{}`, or an empty array `[]`. Always check for the presence of the `result` key rather than its content to determine success.

Q: Are the error codes like "App.NotFound" standardized across Alibaba Cloud services?
A: No. Error codes are service-specific. "App.NotFound" is specific to the context of Elasticsearch or related PaaS offerings. Always refer to the Elasticsearch API documentation for the exact meaning of each error code.