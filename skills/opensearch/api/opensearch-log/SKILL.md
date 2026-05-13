---
name: opensearch-log
description: |
  This skill enables developers to interact with OpenSearch Logging and Monitoring APIs for retrieving statistical logs and pre-generated reports. It supports querying application error logs, slow query logs, hotword rankings, A/B test reports, data quality metrics, and more. Use this for analytics, dashboards, business intelligence, and operational monitoring.
  Trigger: API, SDK, analytics, audit log, business intelligence, code, dashboard, data analysis, log, logging, metrics, monitoring, operation log, programming, reporting, statistic log, statistic report, 代码, 接口, 编程, 调用
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [监控与分析日志](../../intent/opensearch-monitor-logs/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# OpenSearch 日志与监控 (Logging and Monitoring)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 查询统计日志 (Query Statistic Logs) | 同步 | Queries log statistics, such as application error logs, hotword rankings, and slow query logs. |
| 查询统计报告 (Query Statistic Report) | 同步 | Queries statistical reports such as application, drop-down suggestion, top search hint, A/B test, and data quality reports. |

## API 调用模式

### 认证方式
The primary authentication method is **Bearer Token**.

- Include the header: `Authorization: Bearer <your_api_token>`
- Store your token in the environment variable: `OPENSEARCH_API_TOKEN`
- While Alibaba Cloud AccessKey-based authentication is supported in some contexts, Bearer Token is recommended for OpenSearch Logging and Monitoring APIs based on official examples.

### 服务端点 (Endpoint)
The APIs use region-specific base URLs:

- China regions: `https://api.aliyun.com/api/OpenSearch/2017-12-25/`
- International regions: `https://api.alibabacloud.com/api/OpenSearch/2017-12-25/`

Common regions include:
- `cn-hangzhou`
- `cn-shanghai`
- `ap-southeast-1`

### 同步调用模式
Both supported functions (`ListStatisticLogs` and `ListStatisticReport`) use synchronous HTTP GET requests.

**Calling flow:**
1. Construct a GET request to the appropriate endpoint with query parameters.
2. Include the `Authorization: Bearer <token>` header.
3. The server returns a JSON response immediately with the requested logs or report data.
4. Handle pagination using `pageNumber` and `pageSize` if needed.

No polling or streaming is required—responses are returned in a single round trip.

## 参数参考

### 查询统计日志 (Query Statistic Logs)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| appGroupIdentity | string | 是 | The application name. |
| moduleName | string | 是 | The module name. This is an enumeration. |
| startTime | integer | 否 | The start of the time range to query. The value must be a UNIX timestamp. The default value is the UNIX timestamp for 00:00:00 on the current day. |
| stopTime | integer | 否 | The end of the time range to query. The value must be a UNIX timestamp. The default value is the UNIX timestamp for 24:00:00 on the current day. |
| pageNumber | integer | 否 | The page number. The default value is 1. |
| pageSize | integer | 否 | The number of entries to return on each page. The default value is 10. |
| query | string | 否 | The content of the query clause. |
| sortBy | string | 否 | The content of the sort clause. |
| distinct | boolean | 否 | Specifies whether to use the distinct clause. |
| columns | string | 否 | The fields to query. Format: columns=wordsTopPv. |

### 查询统计报告 (Query Statistic Report)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| appGroupIdentity | string | 是 | The name of the application. |
| moduleName | string | 是 | The name of the module. Valid values: app, app-query, abtest, suggest, hot, hint, data-quality, es. |
| startTime | integer | 否 | The start timestamp, in seconds. |
| endTime | integer | 否 | The end timestamp, in seconds. The default value is the current timestamp. |
| pageNumber | integer | 否 | The page number. Default value: 1. |
| pageSize | integer | 否 | The number of entries to return on each page. Default value: 10. |
| columns | string | 否 | The fields to query. Specify the fields in the columns="pv,uv,ipv" format. |
| query | string | 否 | The query conditions, in the k1:v1,k2:v2 format. Valid values: experimentSerialNumber, sceneTag, bizType, modelId. |

## 代码示例

### Query Hotword Rankings - Bash - China

```bash
curl -X GET 'https://api.aliyun.com/api/OpenSearch/2017-12-25/ListStatisticLogs?appGroupIdentity=app_group_name&moduleName=hot' -H 'Authorization: Bearer <token>'
```

### Retrieve Statistical Logs with Time Range - Python - International

```python
import requests

url = 'https://api.alibabacloud.com/api/OpenSearch/2017-12-25/ListStatisticLogs'
params = {
    'appGroupIdentity': 'app_group_name',
    'moduleName': 'hot',
    'startTime': 1582214400,
    'stopTime': 1682222400
}
headers = {
    'Authorization': 'Bearer <token>'
}

response = requests.get(url, params=params, headers=headers)
print(response.json())
```

### Fetch Drop-down Suggestion Report - Python - China

```python
import requests
response = requests.get('https://api.aliyun.com/api/OpenSearch/2017-12-25/ListStatisticReport', params={
    'appGroupIdentity': 'app_group_name',
    'moduleName': 'suggest',
    'startTime': 1582214400,
    'endTime': 1582646399
}, headers={
    'Authorization': 'Bearer <token>'
})
print(response.json())
```

### Get A/B Test Report with Custom Columns - Bash - China

```bash
curl -X GET 'https://api.aliyun.com/api/OpenSearch/2017-12-25/ListStatisticReport?appGroupIdentity=my_app&moduleName=abtest&columns=pv,uv,ctr' -H 'Authorization: Bearer <token>'
```

## 常见问题

Q: What modules are supported for statistical reports?
A: Supported modules include: app, app-query, abtest, suggest, hot, hint, data-quality, and es. Each corresponds to a specific type of analytical report.

Q: How do I handle pagination when retrieving large result sets?
A: Use the `pageNumber` and `pageSize` parameters. Start with `pageNumber=1` and increment until the returned data length is less than `pageSize`.

Q: What time format should I use for startTime and endTime?
A: Use UNIX timestamps in seconds (not milliseconds). For example, 1582214400 represents 2020-02-21 00:00:00 UTC.

Q: Can I filter results by custom fields like experiment ID?
A: Yes, for statistical reports, use the `query` parameter in the format `k1:v1,k2:v2`. Supported keys include experimentSerialNumber, sceneTag, bizType, and modelId.

Q: Are there rate limits on these APIs?
A: Yes, OpenSearch APIs are subject to Alibaba Cloud rate limiting. Monitor HTTP 429 responses and implement exponential backoff if needed. Check your service quota in the Alibaba Cloud console.