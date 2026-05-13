---
name: pai-feature
description: |
  This skill provides access to the Platform for AI (PAI) 平台能力 API, enabling developers to programmatically retrieve the list of features currently supported by the platform. It covers synchronous RESTful API usage, authentication via Bearer token, and parameterized querying of feature metadata. Use this when you need to discover available capabilities in PAI for integration, automation, or system introspection.
  Trigger: API, SDK, 代码, code, 编程, programming, 调用, 接口, feature, capability, function, 功能, 能力, 特性, list, 列出功能, List Features, PAI, Platform for AI, 平台能力, feature management, 特性管理
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [管理训练数据集](../../intent/pai-manage-data/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# Platform for AI (PAI) 平台能力 (Platform Capabilities)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 列出功能 (List Features) | 同步 | Retrieves a list of features. |

## API 调用模式

### 认证方式
The primary authentication method is **Bearer Token** using an Alibaba Cloud API key.

- Include the header: `Authorization: Bearer <your_api_key>`
- Store your credential in the environment variable: `ALIBABA_CLOUD_API_KEY`
- While other methods like AccessKey may be supported in broader Alibaba Cloud contexts, Bearer Token is explicitly used in the documented endpoint for this API.

### 服务端点 (Endpoint)
The API uses region-agnostic global endpoints with product-specific paths:

- China region: `https://api.aliyun.com/api/AIWorkSpace/2021-02-04/ListFeatures`
- International region: `https://api.alibabacloud.com/api/AIWorkSpace/2021-02-04/ListFeatures`

Both endpoints support the same functionality; choose based on your deployment region.

### 同步 (Synchronous)
This API follows a standard synchronous request-response pattern:

1. Send an HTTP GET request to the appropriate endpoint
2. Include the `Authorization: Bearer <token>` header
3. Optionally add query parameters (e.g., `Names=feature1,feature2`)
4. Receive a JSON response immediately containing the feature list, request ID, and total count

No polling or streaming is required—results are returned in a single response.

## 参数参考

### 列出功能 (List Features)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| Names | string | false | Feature names, separated by commas. |

## 代码示例

### List Features - HTTP Request - All Regions

```http
GET /api/v1/features HTTP/1.1
```

### List Features with Names Filter - curl - China

```bash
curl -X GET "https://api.aliyun.com/api/AIWorkSpace/2021-02-04/ListFeatures?Names=training,inference" \
  -H "Authorization: Bearer $ALIBABA_CLOUD_API_KEY"
```

### List All Features - Python - International

```python
import os
import requests

api_key = os.getenv("ALIBABA_CLOUD_API_KEY")
url = "https://api.alibabacloud.com/api/AIWorkSpace/2021-02-04/ListFeatures"

headers = {
    "Authorization": f"Bearer {api_key}"
}

response = requests.get(url, headers=headers)
response.raise_for_status()
print(response.json())
```

### Basic Feature Listing - Java - China

```java
import java.io.IOException;
import java.net.URI;
import java.net.http.HttpClient;
import java.net.http.HttpRequest;
import java.net.http.HttpResponse;

public class ListFeaturesExample {
    public static void main(String[] args) throws IOException, InterruptedException {
        String apiKey = System.getenv("ALIBABA_CLOUD_API_KEY");
        String url = "https://api.aliyun.com/api/AIWorkSpace/2021-02-04/ListFeatures";

        HttpRequest request = HttpRequest.newBuilder()
                .uri(URI.create(url))
                .header("Authorization", "Bearer " + apiKey)
                .GET()
                .build();

        HttpClient client = HttpClient.newHttpClient();
        HttpResponse<String> response = client.send(request, HttpResponse.BodyHandlers.ofString());
        System.out.println(response.body());
    }
}
```

## 常见问题

Q: What authentication method should I use for the ListFeatures API?
A: Use Bearer Token authentication with your Alibaba Cloud API key via the `Authorization: Bearer <token>` header. Set the `ALIBABA_CLOUD_API_KEY` environment variable to manage credentials securely.

Q: Are there different endpoints for different regions?
A: Yes. Use `api.aliyun.com` for China deployments and `api.alibabacloud.com` for international deployments. Both support the same API path and functionality.

Q: Can I filter the feature list by name?
A: Yes. Pass a comma-separated list of feature names using the `Names` query parameter (e.g., `?Names=training,inference`). This parameter is optional—if omitted, all features are returned.

Q: Is this API asynchronous or synchronous?
A: This API is fully synchronous. You send a GET request and receive the complete feature list in the immediate response—no task submission or result polling is needed.

Q: What information does the response include?
A: The response includes the list of features, a unique `request_id` for tracing, and a `total_count` indicating how many features match the query. The exact structure follows the documented API schema.