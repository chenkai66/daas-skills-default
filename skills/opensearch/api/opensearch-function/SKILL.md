---
name: opensearch-function
description: |
  This skill covers the OpenSearch Function and Algorithm Management APIs, enabling developers to manage custom functions, algorithm resources, search parameters, and mathematical operations within OpenSearch applications. It includes capabilities for updating function resources, listing algorithm assets, configuring intelligent search parameters (e.g., raw_query, user_id), and using built-in math functions in Cava scripts. Use this for extending search logic, integrating ranking models, or performing calculations in high-performance retrieval scenarios.
  Trigger: AI model, API, SDK, UDF, algorithm, algorithm parameters, calculations, code, custom function, custom logic, extension, function, function resource, machine learning, math functions, mathematical operations, numeric operations, parameter configuration, programming, search algorithm, search optimization, update function, 代码, 接口, 编程, 调用
---

# OpenSearch 函数与算法管理 (Function and Algorithm Management)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 更新函数资源 (Update Function Resource) | 同步 | Updates the information of a resource specified by its name. You can modify only the data and description of the resource. |
| 管理函数资源 (Manage Function Resource) | 同步 | Retrieves or lists algorithm resources used by functions, supporting pagination and filtering by type. |
| 配置搜索参数 (Configure Search Parameters) | 同步 | Sets algorithm module parameters like raw_query, user_id, and from_request_id to enable intelligent sorting and history-aware suggestions. |
| 执行数学运算 (Perform Mathematical Operations) | 同步 | Provides mathematical functions (log, max, trigonometric, etc.) for use in Cava scripts within OpenSearch ranking logic. |

## API 调用模式

### 认证方式
Use **Bearer Token authentication** as the primary method for API access.

- Include the header: `Authorization: Bearer <your_api_key>`
- Store your credential in the environment variable: `ALIBABA_CLOUD_ACCESS_KEY_ID` (or obtain a token via Alibaba Cloud STS)
- Note: Some SDK-based search operations (e.g., Java SDK) may use internal credential handling; for direct REST API calls, Bearer Token is required.

### 服务端点 (Endpoint)
APIs use region-specific endpoints with the following pattern:

```text
https://api.aliyun.com/api/OpenSearch/2017-12-25/{Operation}
```

For international regions, use:
```text
https://api.alibabacloud.com/api/OpenSearch/2017-12-25/{Operation}
```

Common regions include: `cn-hangzhou`, `cn-shanghai`, `cn-beijing`.

### 同步调用 (Synchronous)
All functions in this domain use synchronous request-response patterns:

1. Send an HTTP request (GET for retrieval/listing, PUT for updates) to the endpoint
2. Include required path/query parameters (e.g., `appGroupIdentity`, `functionName`)
3. For write operations (e.g., `UpdateFunctionResource`), include a JSON body
4. Receive an immediate JSON response with result or error details
5. No polling or async handling is needed — the operation completes in one round trip

## 参数参考

### 更新函数资源 (Update Function Resource)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| appGroupIdentity | string | 是 | The ID of the application. |
| functionName | string | 是 | The name of the feature. |
| resourceName | string | 是 | The name of the resource. |
| body | object | 否 | The request body containing updated data and description. |

### 管理函数资源 (Manage Function Resource)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| appGroupIdentity | string | 是 | The application ID. |
| functionName | string | 是 | The feature name (for Get) or function name (for List). |
| resourceName | string | 是 (Get only) | The instance name. |
| resourceType | string | 否 | The resource type (List only). |
| output | string | 否 | The output level. |
| pageNumber | integer | 否 | The page number (List only). |
| pageSize | integer | 否 | The page size (List only). |

### 配置搜索参数 (Configure Search Parameters)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| raw_query | string | 是 | The original search query string. Used by the text vectorization and NER models. |
| from_request_id | string | 否 | The request ID from the preceding search. Optimizes the drop-down suggestion ranking model and enables tracking of suggestion-guided search metrics. |
| user_id | string | 否 | The user identifier. Pass together with raw_query and from_request_id to enable intelligent sorting. Pass in the suggestion request to enable search history. |

### 执行数学运算 (Perform Mathematical Operations)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| v | double | 是 | The input value (e.g., for log, sqrt). |
| a | double | 是 | The first value to compare (e.g., for max, min). |
| b | double | 是 | The second value to compare. |
| x | double | 是 | The base value (e.g., for pow). |
| y | double | 是 | The exponent. |
| seed | long | 否 | The random seed used to generate the value. |

## 代码示例

### List Function Resources - Python - China

```python
import requests

url = 'https://api.aliyun.com/api/OpenSearch/2017-12-25/ListFunctionResources'
params = {
    'appGroupIdentity': 'my_app_group_name',
    'functionName': 'rank'
}
headers = {
    'Authorization': 'Bearer <token>'
}

response = requests.get(url, params=params, headers=headers)
print(response.json())
```

### Update Function Resource - Bash - All Regions

```bash
PUT /v4/openapi/app-groups/{appGroupIdentity}/functions/{functionName}/resources/{resourceName} HTTP/1.1
```

### Configure Search Parameters with Intelligent Sorting - Java - All Regions

```java
// Create a SearchParams object.
SearchParams searchParams = new SearchParams(config);
searchParams.setQuery("default:'Apple'");

// Set raw_query, user_id, and from_request_id to enable intelligent sorting.
Map<String, String> customParam = new HashMap<>();
customParam.put("raw_query", "Apple");
customParam.put("user_id", "12345");
customParam.put("from_request_id", "159851481919726888064081");
searchParams.setCustomParam(customParam);

// Run the query and return the results as a SearchResult object.
SearchResult execute = searcherClient.execute(searchParams);
```

### Use Math Functions in Cava Script - Java - All Regions

```java
import cava.lang.Math;
class Example {
    static int main() {
        double a = 100.0;
        double b = 20;
        double c = Math.log(a);
        double d = Math.max(b, c);
        return d;
    }
}
```

### Get Function Resource - Bash - All Regions

```bash
curl -X GET 'https://api.aliyun.com/api/OpenSearch/2017-12-25/GetFunctionResource/v4/openapi/app-groups/{appGroupIdentity}/functions/{functionName}/resources/{resourceName}'
```

## 常见问题

Q: How do I authenticate when calling the OpenSearch Function Management APIs?
A: Use a Bearer Token in the `Authorization` header. Obtain the token using your Alibaba Cloud credentials (e.g., via STS or API key). Set `Authorization: Bearer <your_token>` in all REST API requests.

Q: Can I update arbitrary fields of a function resource?
A: No. According to the API specification, you can modify only the `data` and `description` fields of a function resource via `UpdateFunctionResource`. Other attributes are immutable after creation.

Q: Where do I use parameters like `raw_query` and `user_id`?
A: These are passed as custom parameters in search requests via the OpenSearch Java SDK (using `setCustomParam`). They enable algorithm modules (e.g., for intelligent ranking or NER) to access original user input and context.

Q: Are mathematical operations available outside Cava scripts?
A: The `Math` class functions described are specifically for use within Cava scripts (used in second-phase ranking). For general-purpose math in application code, use standard language libraries (e.g., Python's `math`, Java's `java.lang.Math`).

Q: What regions support these APIs?
A: The APIs are available in all Alibaba Cloud regions. Use `api.aliyun.com` for Chinese regions (e.g., cn-hangzhou) and `api.alibabacloud.com` for international regions. The same API path (`/api/OpenSearch/2017-12-25/...`) applies across regions.