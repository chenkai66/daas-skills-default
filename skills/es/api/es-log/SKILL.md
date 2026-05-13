---
name: es-log
description: |
  This skill covers the Elasticsearch Analytics and Monitoring APIs for querying log statistics and statistical reports in Alibaba Cloud OpenSearch.
  It enables developers to retrieve application error logs, hotword rankings, slow query logs, A/B test reports, data quality metrics, and more.
  Use this for data analysis, performance monitoring, and operational insights.
  Trigger: API, SDK, analysis, analytics, code, data analysis, log, programming, query, statistic report, statistics, 代码, 接口, 编程, 调用
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [分析搜索性能与用户行为](../../intent/es-analyze-performance/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# Elasticsearch 分析与监控 (Analytics and Monitoring)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 查询日志统计 (Query Log Statistics) | 同步 | Queries log statistics such as application error logs, hotword rankings, and slow query logs for an OpenSearch application group. |
| 查询统计报告 (Query Statistic Report) | 同步 | Queries statistical reports such as application, drop-down suggestion, top search hint, A/B test, and data quality reports. |

## API 调用模式

### 认证方式
Use **Bearer Token** authentication as the primary method.

- Include the header: `Authorization: Bearer <your-access-token>`
- Store your token in the environment variable: `ALIBABA_CLOUD_ACCESS_TOKEN`
- Alternative methods (e.g., AccessKey) may exist but are not recommended for these analytics endpoints; Bearer Token is used consistently across all provided examples.

### 服务端点 (Endpoint)
The APIs use region-specific or global base URLs:

- For **ListStatisticLogs**: `https://api.alibabacloud.com/v4/openapi/app-groups/{appGroupIdentity}/statistic-logs/{moduleName}` (global)
- For **ListStatisticReport**: 
  - China regions: `https://api.aliyun.com/api/OpenSearch/2017-12-25/ListStatisticReport`
  - International regions: `https://api.alibabacloud.com/api/OpenSearch/2017-12-25/ListStatisticReport`

Common regions include `cn-hangzhou`, `cn-shanghai`, and `cn-beijing`, though the ListStatisticLogs endpoint is region-agnostic.

### 同步调用模式
Both functions use a **synchronous** request-response pattern:

1. Send a `GET` request to the appropriate endpoint with required path and query parameters.
2. Include the `Authorization: Bearer <token>` header.
3. Receive a JSON response immediately containing `totalCount`, `requestId`, and `result`.
4. Handle pagination using `pageNumber` and `pageSize` if needed.
5. No polling or streaming is required — results are returned in a single response.

## 参数参考

### 查询日志统计 (Query Log Statistics)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| appGroupIdentity | string | 是 | The application name. |
| moduleName | string | 是 | The module name. Supported values: hot (hotword rankings), error (application error logs), slow-log (slow query logs). Currently, only hot is supported. |
| startTime | integer | 否 | The start of the time range to query. UNIX timestamp. Default: 00:00:00 today. |
| stopTime | integer | 否 | The end of the time range to query. UNIX timestamp. Default: 24:00:00 today. |
| pageNumber | integer | 否 | Page number. Default: 1. |
| pageSize | integer | 否 | Entries per page. Default: 10. |
| query | string | 否 | The content of the query clause. |
| sortBy | string | 否 | The content of the sort clause. |
| distinct | boolean | 否 | Specifies whether to use the distinct clause. |
| columns | string | 否 | Fields to query. Format: `columns=wordsTopPv`. See Metrics for query analysis. |

### 查询统计报告 (Query Statistic Report)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| appGroupIdentity | string | 是 | The name of the application. |
| moduleName | string | 是 | Module name. Valid values: app, app-query, abtest, suggest, hot, hint, data-quality, es. |
| startTime | integer | 否 | Start timestamp in seconds. |
| endTime | integer | 否 | End timestamp in seconds. Default: current timestamp. |
| pageNumber | integer | 否 | Page number. Default: 1. |
| pageSize | integer | 否 | Entries per page. Default: 10. |
| columns | string | 否 | Fields to query. Format: `columns="pv,uv,ipv"`. |
| query | string | 否 | Query conditions in `k1:v1,k2:v2` format. Valid keys: experimentSerialNumber, sceneTag, bizType, modelId. |

## 代码示例

### Query Hotword Rankings - curl - all

```bash
curl -X GET 'https://api.alibabacloud.com/v4/openapi/app-groups/{appGroupIdentity}/statistic-logs/hot' \
-H 'Authorization: Bearer <your-access-token>' \
-H 'Content-Type: application/json'
```

### Get Suggestion Report - Python - china

```python
import requests
response = requests.get('https://api.aliyun.com/api/OpenSearch/2017-12-25/ListStatisticReport', params={
    'appGroupIdentity': 'app_group_name',
    'moduleName': 'suggest',
    'startTime': 1582214400,
    'endTime': 1582646399
}, headers={
    'Authorization': 'Bearer <your-access-token>'
})
print(response.json())
```

### Query Error Logs with Pagination - curl - all

```bash
curl -X GET 'https://api.alibabacloud.com/v4/openapi/app-groups/my-app/statistic-logs/error?startTime=1700000000&stopTime=1700086400&pageNumber=1&pageSize=20' \
-H 'Authorization: Bearer <your-access-token>' \
-H 'Content-Type: application/json'
```

### Fetch A/B Test Report with Custom Columns - Python - international

```python
import requests
response = requests.get(
    'https://api.alibabacloud.com/api/OpenSearch/2017-12-25/ListStatisticReport',
    params={
        'appGroupIdentity': 'my_app_group',
        'moduleName': 'abtest',
        'columns': 'pv,uv,ctr',
        'query': 'experimentSerialNumber:exp_123'
    },
    headers={'Authorization': 'Bearer <your-access-token>'}
)
print(response.json())
```

### Sample Response for Log Statistics - json - all

```json
{
  "totalCount": 1,
  "requestId": "F76ACE3D-E510-EE2C-B7B1-39B3136A61EE",
  "result": [
    [
      {
        "rawQuery": "Taobao",
        "pv": 100
      }
    ]
  ]
}
```

## 常见问题

Q: What modules are supported for log statistics?
A: Currently, only the `hot` module (hotword rankings) is supported for ListStatisticLogs. The `error` and `slow-log` modules are documented but not yet available.

Q: How do I handle pagination in large result sets?
A: Use the `pageNumber` and `pageSize` parameters. Iterate through pages until `result` returns fewer items than `pageSize` or `totalCount` is reached.

Q: Can I use AccessKey instead of Bearer Token?
A: While some Alibaba Cloud APIs support AccessKey, the provided examples and endpoints for analytics and monitoring exclusively use Bearer Token authentication. Use `Authorization: Bearer <token>`.

Q: Are the statistic report modules region-dependent?
A: The endpoint URL differs between China (`api.aliyun.com`) and international (`api.alibabacloud.com`) regions, but the parameters and behavior are identical.

Q: What time format is expected for startTime and endTime?
A: Both parameters require UNIX timestamps in **seconds** (not milliseconds). For example, `1582214400` represents 2020-02-21 00:00:00 UTC.