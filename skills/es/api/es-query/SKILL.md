---
name: es-query
description: |
  This skill covers Elasticsearch query optimization capabilities in Alibaba Cloud OpenSearch, including slow query diagnostics, result caching (via searcher_cache and cache clauses), and dynamic parameter-based performance tuning. It enables developers to analyze, monitor, and improve search query performance through API-driven configuration and analysis tools.
  Trigger: API, SDK, analysis, code, database optimization, diagnose, disable, enable, monitoring, performance, performance tuning, programming, query optimization, searcher_cache, slow query, slow query analyzer, 代码, 动态参数, 性能优化, 接口, 查询缓存, 结果缓存, 缓存子句, 编程, 调用
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [分析搜索性能与用户行为](../../intent/es-analyze-performance/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# Elasticsearch 查询优化 (Query Optimization)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 列出慢查询类别 (List Slow Query Categories) | 同步 | Lists the optimization suggestions for slow queries from Search Diagnosis. |
| 列出慢查询 (List Slow Queries) | 同步 | Lists the slow queries from the Query Optimizer. |
| 启动慢查询分析 (Start Slow Query Analysis) | 同步 | Starts a slow query analysis task for OpenSearch. |
| 禁用慢查询 (Disable Slow Query) | 同步 | Disables the slow query service for Search Diagnoser. |
| 启用慢查询 (Enable Slow Query) | 同步 | Enables the slow query service for the optimizer. |
| 配置查询结果缓存 (Configure Query Result Caching) | 同步 | The searcher_cache clause allows you to configure caching of query results in Elasticsearch to improve query performance by reducing repeated sorting operations. |
| 配置查询缓存 (Configure Query Caching) | 同步 | The cache clause in OpenSearch Retrieval Engine Edition allows you to configure caching of query results to improve query performance by reducing repeated sorting operations. |
| 优化查询性能 (Optimize Query Performance) | 同步 | This document explains how to use question marks as placeholders in SQL statements to specify dynamic parameters in OpenSearch Retrieval Engine Edition, improving query performance through execution plan caching. |

## API 调用模式

### 认证方式
Use **Bearer Token** authentication for all management APIs (slow query diagnostics, enable/disable, analysis).

- Header format: `Authorization: Bearer <your_api_key>`
- Store your token in the environment variable: `OPENSEARCH_API_KEY`
- Note: Query-level features (searcher_cache, cache clause, dynamic parameters) are embedded in search requests and do not require separate API authentication.

### 服务端点 (Endpoint)
Management APIs use region-specific endpoints:

- China regions: `https://api.aliyun.com/api/OpenSearch/2017-12-25/{Action}`
- International regions: `https://api.alibabacloud.com/api/OpenSearch/2017-12-25/{Action}`

Common regions include `cn-hangzhou`, `cn-shanghai`, and `cn-beijing`.

### 同步调用模式
All listed functions use synchronous HTTP requests:
- **GET** for listing operations (`list_slow_query_categories`, `list_slow_queries`)
- **POST** for control operations (`enable_slow_query`, `disable_slow_query`, `start_slow_query_analysis`)
- Parameters are passed as query string (GET) or path variables (POST)
- Responses return immediately with JSON results or status confirmation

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

### 启动慢查询分析 / 启用慢查询 / 禁用慢查询

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| appGroupIdentity | string | 是 | The name of the application. |

### 配置查询结果缓存 (searcher_cache clause)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| use | string | 否 | Specifies whether to enable the searcher cache feature. Valid values: yes and no. |
| key | string | 否 | Specifies a field as the cache key. Must be included in the query statement. |
| expire_time | expression | 否 | Cache duration in seconds (UINT32). Can be an attribute/function/virtual/arithmetic expression. |
| cur_time | number | 否 | Used to compare with expire_time for expiration check. Defaults to system time if omitted. |
| cache_filter | expression | 否 | Conditions to filter cached items using standard filtering syntax. |
| cache_doc_num_limit | string | 否 | Max number of documents to cache (e.g., "100;200;300"). Behavior depends on required_topK. |
| refresh_attributes | string | 否 | Attributes to update on cache hit (e.g., "price;count"). Only schema-included fields supported. |

### 配置查询缓存 (cache clause)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| enabled | boolean | 否 | Specifies whether to enable the searcher cache feature. Valid values: true and false. |
| cache_key | string | 否 | The cache key of the request. If not specified, hash of query is used. |
| expire_time | string | 否 | Cache duration (e.g., "now()+300"). Must evaluate to UINT32. |
| current_time | integer | 否 | Used to compare with expire_time for expiration. Defaults to system time. |
| cache_filter | string | 否 | Conditions to filter cached items (standard filtering syntax). |
| cache_doc_num_limit | array | 否 | Max cached docs per hierarchy (e.g., [200, 3000]). |
| refresh_attributes | array | 否 | Attribute fields to refresh on cache hit (e.g., ["price", "sell_count"]). |

### 优化查询性能 (Dynamic parameters)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| iquan.plan.prepare.level | string | 否 | Query phase to replace ? with dynamic values. Default: jni.post.optimize. |
| dynamic_params | array | 是 | Two-dimensional array of parameter values matching SQL placeholders. |
| iquan.plan.cache.enable | boolean | 否 | Enable execution plan caching for the specified phase. |

## 代码示例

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

### List Slow Query Categories - Bash - All Regions

```bash
GET /v4/openapi/app-groups/kevintest2/optimizers/slow-query/categories?end=1589990340&sort=max&start=1589986800
```

### Enable Slow Query Diagnostics - HTTP Request

```http
POST /v4/openapi/app-groups/{appGroupIdentity}/optimizers/slow-query/actions/enable HTTP/1.1
```

### Configure Query Result Caching - Plain Text

```text
searcher_cache=use:yes,key:xxx,expire_time:func(end_time, 15, 10),cur_time:123456,cache_filter:expr,cache_doc_num_limit:280;780,refresh_attributes:price;count
```

### Use Dynamic Parameters in SQL - SQL

```sql
SELECT
    price,
    title,
    compute(
        longitude,
        latitude,
        city_id,
        CAST(? AS double),
        CAST(? AS double),
        CAST(1 AS bigint)
    ) AS distance
FROM
    store,
    unnest(store.sub_table)
WHERE
    MATCHINDEX('shop', ?)
    AND QUERY(name, ?)
```

### Configure Query Caching via JSON - JSON

```json
{
  "cache" : {
    "enabled" : true,
    "cache_key" : 1234567890,
    "expire_time" : "now()+300",
    "current_time" : 1235,
    "cache_filter" : "a > 10",
    "cache_doc_num_limit" : [200, 3000],
    "refresh_attributes": ["price", "sell_count"]
  }
}
```

## 常见问题

Q: How do I authenticate API calls for slow query management?
A: Use a Bearer token in the `Authorization` header: `Authorization: Bearer <your_api_key>`. Obtain the token from Alibaba Cloud OpenSearch console and store it securely (e.g., in `OPENSEARCH_API_KEY` environment variable).

Q: What is the difference between searcher_cache and cache clauses?
A: Both enable result caching but use different syntax and parameter names. `searcher_cache` uses a URL-encoded clause format with parameters like `use` and `key`, while `cache` uses a JSON object with `enabled` and `cache_key`. Choose based on your query interface (RESTful vs. native OpenSearch DSL).

Q: Can I use dynamic parameters with any SQL query?
A: Yes, but all placeholder values in `dynamic_params` must have consistent data types across executions. Also, enable plan caching with `iquan.plan.cache.enable:true` to benefit from performance improvements.

Q: Are slow query diagnostics enabled by default?
A: No. You must explicitly call `EnableSlowQuery` to activate diagnostics. After enabling, you can run analysis tasks and retrieve categorized slow queries.

Q: How are cache expiration times evaluated?
A: For both caching mechanisms, `expire_time` is evaluated per document, and the minimum value across all returned documents is used as the cache TTL. This ensures cached results remain valid for the shortest-lived item.