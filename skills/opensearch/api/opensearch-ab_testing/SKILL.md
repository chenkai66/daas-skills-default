---
name: opensearch-ab_testing
description: |
  This skill covers the OpenSearch A/B Testing API for managing experiments, test groups, and test scenarios.
  It enables developers to create, configure, and control A/B tests for search relevance tuning and feature validation.
  Supported operations include defining experiment traffic splits, managing test group status, and configuring scenario parameters.
  All APIs are synchronous RESTful calls with JSON payloads.
  Trigger keywords include both English and Chinese terms commonly used in experimentation workflows.
  Trigger: A/B test, API, SDK, code, control group, experiment, experiment group, experimentation, feature testing, programming, scenario, test group, testing, testing configuration, traffic split, variant, variant management, 代码, 接口, 编程, 调用
---

# OpenSearch A/B测试 (A/B Testing)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 创建A/B测试实验 (Create A/B Test Experiment) | 同步 | Set up a new A/B testing experiment. |
| 管理A/B测试组 (Manage A/B Test Group) | 同步 | Create, update, and delete A/B test groups. |
| 管理A/B测试场景 (Manage A/B Test Scenarios) | 同步 | Configure and manage different testing scenarios. |

## API 调用模式

### 认证方式
OpenSearch A/B Testing APIs use Alibaba Cloud AccessKey-based authentication via HTTP headers.

- Use the `Authorization` header with the format:  
  `Authorization: acs <access_key_id>:<signature>`
- The signature is generated using HMAC-SHA1 over the request content (standard Alibaba Cloud RPC signing).
- Store credentials in environment variables:  
  `ALIBABA_CLOUD_ACCESS_KEY_ID` and `ALIBABA_CLOUD_ACCESS_KEY_SECRET`
- While other auth methods exist in broader Alibaba Cloud APIs, **AccessKey + signature** is the primary and recommended method for OpenSearch management APIs.

### 服务端点 (Endpoint)
The base URL follows the region-specific pattern:

`https://opensearch.<region>.aliyuncs.com`

Common regions include:
- `cn-hangzhou`
- `cn-shanghai`
- `cn-beijing`

All A/B testing management APIs are accessed under this base endpoint with specific URI paths (e.g., `/v4/openapi/...`).

### 同步调用模式
All A/B testing APIs in this domain are **synchronous**:

1. Send an HTTP POST/PUT/DELETE request to the appropriate endpoint with a JSON body.
2. Include required headers: `Content-Type: application/json`, `Date`, and `Authorization`.
3. Receive an immediate JSON response with operation result or error details.
4. No polling or async handling is needed — the response indicates success or failure directly.

Example flow for creating an experiment:
- POST `/v4/openapi/.../experiments`
- Body contains `name`, `traffic`, `online`, etc.
- Response returns created experiment ID or error code.

## 参数参考

### 创建A/B测试实验 (Create A/B Test Experiment)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| name | string | 是 | The alias of the experiment. |
| traffic | integer | 是 | The percentage of traffic for experiment bucketing. Valid values: 0 to 100. |
| online | boolean | 是 | The status of the experiment. |
| params | object | 否 | The parameters of the experiment. |

### 管理A/B测试组 (Manage A/B Test Group)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| name | string | 是 | The alias of the test group. |
| status | integer | 是 | The status of the test group. Valid values: 0 (not in effect), 1 (in effect). |

### 管理A/B测试场景 (Manage A/B Test Scenarios)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| name | string | 是 | The alias of the test scenario. |
| values | array | 是 | The ID of the test scenario |
| status | integer | 是 | The status of the test scenario. Valid values: 0: not in effect, 1: in effect |

## 代码示例

### Create A/B Test Experiment - Python - cn-hangzhou

```python
import json
import hmac
import hashlib
import base64
from datetime import datetime
import requests

def sign_request(access_key_secret, method, headers, resource):
    # Simplified signature logic for illustration
    string_to_sign = f"{method}\n\n{headers.get('Content-Type', '')}\n{headers.get('Date', '')}\n{resource}"
    signature = base64.b64encode(
        hmac.new(
            access_key_secret.encode('utf-8'),
            string_to_sign.encode('utf-8'),
            hashlib.sha1
        ).digest()
    ).decode('utf-8')
    return f"acs {access_key_id}:{signature}"

access_key_id = "your-access-key-id"
access_key_secret = "your-access-key-secret"
region = "cn-hangzhou"
endpoint = f"https://opensearch.{region}.aliyuncs.com"
path = "/v4/openapi/app-groups/my-app/ab-test/experiments"
url = endpoint + path

payload = {
    "name": "search-relevance-v2",
    "traffic": 20,
    "online": True,
    "params": {"algorithm_version": "v2.1"}
}

headers = {
    "Content-Type": "application/json",
    "Date": datetime.utcnow().strftime('%a, %d %b %Y %H:%M:%S GMT')
}
headers["Authorization"] = sign_request(access_key_secret, "POST", headers, path)

response = requests.post(url, headers=headers, data=json.dumps(payload))
print(response.json())
```

### Update A/B Test Group Status - curl - cn-shanghai

```bash
#!/bin/bash
ACCESS_KEY_ID="your-access-key-id"
ACCESS_KEY_SECRET="your-access-key-secret"
REGION="cn-shanghai"
ENDPOINT="https://opensearch.${REGION}.aliyuncs.com"
PATH="/v4/openapi/app-groups/my-app/ab-test/groups/test-group-1"

# Generate Date header
DATE=$(date -u "+%a, %d %b %Y %H:%M:%S GMT")

# Build string to sign (simplified)
CONTENT_TYPE="application/json"
STRING_TO_SIGN="PUT\n\n${CONTENT_TYPE}\n${DATE}\n${PATH}"

# Generate signature (requires OpenSSL)
SIGNATURE=$(printf "%s" "${STRING_TO_SIGN}" | openssl sha1 -hmac "${ACCESS_KEY_SECRET}" -binary | base64)

AUTH_HEADER="acs ${ACCESS_KEY_ID}:${SIGNATURE}"

curl -X PUT "${ENDPOINT}${PATH}" \
  -H "Content-Type: ${CONTENT_TYPE}" \
  -H "Date: ${DATE}" \
  -H "Authorization: ${AUTH_HEADER}" \
  -d '{
    "name": "test-group-1",
    "status": 1
  }'
```

### Create A/B Test Scenario - Java - cn-beijing

```java
import java.net.http.HttpClient;
import java.net.http.HttpRequest;
import java.net.http.HttpResponse;
import java.time.ZoneOffset;
import java.time.format.DateTimeFormatter;
import javax.crypto.Mac;
import javax.crypto.spec.SecretKeySpec;
import java.util.Base64;
import java.net.URI;

public class OpenSearchABTestExample {
    private static final String ACCESS_KEY_ID = "your-access-key-id";
    private static final String ACCESS_KEY_SECRET = "your-access-key-secret";
    private static final String REGION = "cn-beijing";
    private static final String ENDPOINT = "https://opensearch." + REGION + ".aliyuncs.com";
    private static final String PATH = "/v4/openapi/app-groups/my-app/ab-test/scenarios";

    public static void main(String[] args) throws Exception {
        String date = java.time.ZonedDateTime.now(ZoneOffset.UTC)
            .format(DateTimeFormatter.ofPattern("EEE, dd MMM yyyy HH:mm:ss z"));

        String contentType = "application/json";
        String payload = "{\"name\":\"scenario-v1\",\"values\":[\"scene-001\"],\"status\":1}";

        String stringToSign = "POST\n\n" + contentType + "\n" + date + "\n" + PATH;
        Mac mac = Mac.getInstance("HmacSHA1");
        mac.init(new SecretKeySpec(ACCESS_KEY_SECRET.getBytes(), "HmacSHA1"));
        String signature = Base64.getEncoder().encodeToString(mac.doFinal(stringToSign.getBytes()));

        HttpRequest request = HttpRequest.newBuilder()
            .uri(URI.create(ENDPOINT + PATH))
            .header("Content-Type", contentType)
            .header("Date", date)
            .header("Authorization", "acs " + ACCESS_KEY_ID + ":" + signature)
            .POST(HttpRequest.BodyPublishers.ofString(payload))
            .build();

        HttpResponse<String> response = HttpClient.newHttpClient().send(request, HttpResponse.BodyHandlers.ofString());
        System.out.println(response.body());
    }
}
```

### Delete A/B Test Experiment - curl - cn-hangzhou

```bash
#!/bin/bash
ACCESS_KEY_ID="your-access-key-id"
ACCESS_KEY_SECRET="your-access-key-secret"
REGION="cn-hangzhou"
ENDPOINT="https://opensearch.${REGION}.aliyuncs.com"
PATH="/v4/openapi/app-groups/my-app/ab-test/experiments/exp-123"

DATE=$(date -u "+%a, %d %b %Y %H:%M:%S GMT")
STRING_TO_SIGN="DELETE\n\n\n${DATE}\n${PATH}"
SIGNATURE=$(printf "%s" "${STRING_TO_SIGN}" | openssl sha1 -hmac "${ACCESS_KEY_SECRET}" -binary | base64)

curl -X DELETE "${ENDPOINT}${PATH}" \
  -H "Date: ${DATE}" \
  -H "Authorization: acs ${ACCESS_KEY_ID}:${SIGNATURE}"
```

## 常见问题

Q: How do I authenticate OpenSearch A/B Testing API requests?
A: Use Alibaba Cloud AccessKey ID and Secret with HMAC-SHA1 signing. Include the `Authorization: acs <id>:<signature>` header, along with `Date` and `Content-Type`.

Q: Are A/B testing APIs asynchronous or synchronous?
A: All A/B testing management APIs (experiment, group, scenario) are synchronous — they return results immediately without requiring polling.

Q: What are valid values for the `status` field in test groups and scenarios?
A: The `status` field accepts integer values: 0 means "not in effect" (disabled), and 1 means "in effect" (enabled/active).

Q: Can I adjust traffic distribution after creating an experiment?
A: Yes, you can update the `traffic` parameter of an existing experiment via a PUT request to modify the percentage of traffic allocated to the test.

Q: Which regions support OpenSearch A/B Testing APIs?
A: The APIs are available in all regions where OpenSearch is offered, including cn-hangzhou, cn-shanghai, and cn-beijing. Use the region-specific endpoint pattern.