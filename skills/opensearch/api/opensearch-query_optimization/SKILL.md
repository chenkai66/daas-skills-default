---
name: opensearch-query_optimization
description: |
  This skill covers the OpenSearch Query Optimization API, which helps developers identify, analyze, and optimize slow queries in Alibaba Cloud OpenSearch applications. It includes capabilities to list slow query categories, retrieve specific slow queries, and trigger on-demand analysis tasks. Use this skill to troubleshoot performance issues, reduce latency, and improve search efficiency.
  Trigger: API, SDK, 代码, code, 编程, programming, 调用, 接口, slow query, query optimization, analyzer, category, performance, latency, troubleshoot query, query analysis, 慢查询, 查询优化, 性能调优, 延迟分析, 诊断
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [优化搜索性能](../../intent/opensearch-optimize-performance/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# OpenSearch 查询优化 (Query Optimization)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 列出慢查询类别 (List Slow Query Categories) | 同步 | Lists the optimization suggestions for slow queries from Search Diagnosis. |
| 列出慢查询 (List Slow Queries) | 同步 | Lists the slow queries from the Query Optimizer. |
| 启动慢查询分析 (Start Slow Query Analysis) | 同步 | Starts a slow query analysis task for OpenSearch. |

## API 调用模式

### 认证方式
The primary authentication method is **Bearer Token** via the `Authorization` header.

- Use the header: `Authorization: Bearer <your_api_token>`
- Store your token in the environment variable: `ALIBABA_CLOUD_BEARER_TOKEN`
- While Alibaba Cloud also supports AccessKey-based authentication for some services, the OpenSearch Query Optimization APIs documented here exclusively use Bearer Token authentication.

### 服务端点 (Endpoint)
The APIs use region-specific endpoints under the Alibaba Cloud API gateway:

- China regions: `https://api.aliyun.com/api/OpenSearch/2017-12-25/{Action}`
- International regions: `https://api.alibabacloud.com/api/OpenSearch/2017-12-25/{Action}`

Common regions include:
- `cn-hangzhou`
- `cn-shanghai`
- `cn-beijing`

Replace `{Action}` with the specific operation name (e.g., `ListSlowQueryCategories`, `ListSlowQueryQueries`, `StartSlowQueryAnalyzer`).

### 同步调用模式
All Query Optimization APIs are synchronous RESTful calls:

1. Send an HTTP request (GET or POST) to the appropriate endpoint with required parameters.
2. Include the `Authorization: Bearer <token>` header.
3. Receive a JSON response immediately containing results or a request ID.
4. No polling or streaming is required — the response is returned in a single round trip.

For GET requests (e.g., listing categories or queries), pass parameters as URL query strings.  
For POST requests (e.g., starting analysis), send an empty body or minimal payload as specified.

## 参数参考

### 列出慢查询类别 (List Slow Query Categories)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| appGroupIdentity | string | 是 | The name of the application. |
| start | integer | 是 | The start of the time range to query. This is a UNIX timestamp and is accurate to the second. |
| end | integer | 是 | The end of the time range to query. This is a UNIX timestamp and is accurate to the second. |
| sort | string | 否 | The sorting method. Valid values: max, avg, sum, queryProportion. |

### 列出慢查询 (List Slow Queries)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| appGroupIdentity | string | 是 | The name of the application. |
| categoryIndex | string | 是 | The ID of the optimization suggestion. |
| start | Integer | 是 | The start UNIX timestamp. Unit: seconds. |
| end | Integer | 是 | The end UNIX timestamp. Unit: seconds. |
| size | Integer | 否 | The number of entries to return. |

### 启动慢查询分析 (Start Slow Query Analysis)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| appGroupIdentity | string | 是 | The name of the application. |

## 代码示例

### List Slow Query Categories - Bash - All Regions

```bash
GET /v4/openapi/app-groups/kevintest2/optimizers/slow-query/categories?end=1589990340&sort=max&start=1589986800
```

> Note: In practice, use the full endpoint URL with `curl` and include the Authorization header.

### List Slow Queries - Bash - China

```bash
curl -X GET 'https://api.aliyun.com/api/OpenSearch/2017-12-25/ListSlowQueryQueries?appGroupIdentity=my_app_group_name&categoryIndex=0&start=1589986800&end=1589990340&size=10' -H 'Authorization: Bearer <token>'
```

### List Slow Queries - Python - China

```python
import requests

url = 'https://api.aliyun.com/api/OpenSearch/2017-12-25/ListSlowQueryQueries'
params = {
    'appGroupIdentity': 'my_app_group_name',
    'categoryIndex': '0',
    'start': '1589986800',
    'end': '1589990340',
    'size': '10'
}
headers = {
    'Authorization': 'Bearer <token>'
}

response = requests.get(url, params=params, headers=headers)
print(response.json())
```

### Start Slow Query Analysis - HTTP Request Template - All Regions

```http
POST /v4/openapi/app-groups/{appGroupIdentity}/optimizers/slow-query/actions/run HTTP/1.1
Host: api.aliyun.com
Authorization: Bearer <token>
Content-Length: 0
```

### Start Slow Query Analysis - Expected Response - All Regions

```json
{
  "result": {},
  "requestId": "D77D0DAF-790D-F5F5-A9C0-133738165014"
}
```

## 常见问题

Q: What authentication method should I use for OpenSearch Query Optimization APIs?
A: Use Bearer Token authentication with the `Authorization: Bearer <token>` header. Set your token via the `ALIBABA_CLOUD_BEARER_TOKEN` environment variable or pass it directly in code.

Q: Are these APIs asynchronous or synchronous?
A: All three APIs (`ListSlowQueryCategories`, `ListSlowQueryQueries`, `StartSlowQueryAnalyzer`) are synchronous. You receive the full response immediately without needing to poll.

Q: How do I specify the time range for slow query analysis?
A: Use UNIX timestamps (in seconds) for the `start` and `end` parameters. Ensure the time range is valid and within the retention period supported by OpenSearch Search Diagnosis.

Q: What does the `categoryIndex` parameter represent in `ListSlowQueryQueries`?
A: It refers to the ID of an optimization suggestion category obtained from the `ListSlowQueryCategories` API. Use it to filter slow queries belonging to a specific performance issue type.

Q: Can I run slow query analysis on demand?
A: Yes, call the `StartSlowQueryAnalyzer` API with your `appGroupIdentity` to trigger an immediate analysis task. The system will process recent queries and update diagnostic data accordingly.