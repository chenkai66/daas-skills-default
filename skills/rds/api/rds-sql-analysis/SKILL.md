---
name: rds-sql-analysis
description: |
  This skill enables developers to programmatically retrieve SQL log analysis reports from ApsaraDB RDS instances for performance monitoring, query pattern analysis, and database optimization. It provides access to latency and QPS (queries per second) top-N statistics over specified time ranges with pagination support. The API returns structured data including SQL text, execution counts, and average latency, all in UTC time using ISO 8601 format.
  Trigger: API, SDK, 代码, code, 编程, programming, 调用, 接口, SQL analysis, log reports, performance, optimization, query patterns, metrics, statistics, SQL日志分析, RDS监控, 数据库优化, 慢查询, 执行频率, 延迟分析, 分页查询, 时间范围过滤, UTC时间, ISO8601
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [优化数据库性能](../../intent/rds-optimize-performance/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# ApsaraDB RDS SQL日志分析 (SQL Log Analysis)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 查询SQL日志报告 (Query SQL Log Reports) | 同步 | Queries SQL log reports for ApsaraDB RDS instances, including latency and query frequency data for SQL statements. The API supports filtering by time range and pagination. |

## API 调用模式

### 认证方式
The primary authentication method is Bearer Token via the `Authorization` header.

- Use the header: `Authorization: Bearer <your_api_key>`
- Store your API key in the environment variable: `ALIBABA_CLOUD_ACCESS_KEY_ID` (for Alibaba Cloud credentials) or use a valid bearer token as issued by Alibaba Cloud Security Token Service (STS)
- While RAM-based AccessKey/SecretKey signing is supported for other RDS APIs, this specific endpoint (`DescribeSQLLogReportList`) uses bearer token authentication in the provided examples. Always refer to the latest API documentation for updates.

### 服务端点 (Endpoint)
The API uses a global endpoint:

- Base URL: `https://api.alibabacloud.com/api/Rds/2014-08-15/DescribeSQLLogReportList`
- This endpoint is region-agnostic ("all" regions), so no region substitution is needed.

### 同步调用模式
This API operates in synchronous mode:

1. Send a POST request to the endpoint with required parameters in JSON body
2. Include the `Authorization: Bearer <token>` header
3. The server processes the request immediately and returns a full JSON response
4. No polling or async task ID handling is required — results are returned directly
5. Handle pagination on the client side using `PageNumber` and `PageSize` if `TotalRecordCount` exceeds a single page

## 参数参考

### 查询SQL日志报告 (Query SQL Log Reports)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| DBInstanceId | string | 是 | The instance ID. You can call the DescribeDBInstances operation to query the instance ID. |
| StartTime | string | 是 | The beginning of the time range to query. Specify the time in the ISO 8601 standard in the yyyy-MM-ddTHH:mm:ssZ format. The time must be in UTC. |
| EndTime | string | 是 | The end of the time range to query. Specify the time in the ISO 8601 standard in the yyyy-MM-ddTHH:mm:ssZ format. The time must be in UTC. The end time must be later than the start time. |
| PageSize | integer | 否 | The number of entries per page. Valid values: 30, 50, 100. Default value: 30. |
| PageNumber | integer | 否 | The page number. Valid values: any non-zero positive integer. Default value: 1. |

## 代码示例

### Query SQL Log Report - curl - all

```bash
curl -X POST "https://api.alibabacloud.com/api/Rds/2014-08-15/DescribeSQLLogReportList" \
  -H "Authorization: Bearer YOUR_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "DBInstanceId": "rm-xxxxxxxxxxxx",
    "StartTime": "2019-03-27T15:00:00Z",
    "EndTime": "2019-03-27T16:00:00Z",
    "PageSize": 30,
    "PageNumber": 1
  }'
```

### Parse SQL Log Report Response - Python - all

```python
import json

# Example response parsing
response_json = '''
{
  "RequestId": "08A3B71B-FE08-4B03-974F-CC7EA6DB1828",
  "PageNumber": 1,
  "PageRecordCount": 30,
  "TotalRecordCount": 60,
  "Items": {
    "Item": [
      {
        "ReportTime": "2019-03-27T16:00:00Z",
        "LatencyTopNItems": {
          "LatencyTopNItem": [
            {
              "SQLText": "SELECT * FROM table_name;",
              "SQLExecuteTimes": 5,
              "AvgLatency": 500
            }
          ]
        },
        "QPSTopNItems": {
          "QPSTopNItem": [
            {
              "SQLExecuteTimes": 5,
              "SQLText": "SELECT * FROM table_name;"
            }
          ]
        }
      }
    ]
  }
}
'''

data = json.loads(response_json)
for item in data["Items"]["Item"]:
    report_time = item["ReportTime"]
    for latency_item in item["LatencyTopNItems"]["LatencyTopNItem"]:
        print(f"[{report_time}] High-latency SQL: {latency_item['SQLText']} | Avg Latency: {latency_item['AvgLatency']} ms")
```

### Full Request with Error Handling - Python - all

```python
import requests
import os
import json
from datetime import datetime, timedelta

def query_sql_log_report(db_instance_id, start_time, end_time, page_size=30, page_number=1):
    url = "https://api.alibabacloud.com/api/Rds/2014-08-15/DescribeSQLLogReportList"
    headers = {
        "Authorization": f"Bearer {os.getenv('ALIBABA_CLOUD_ACCESS_KEY_ID')}",
        "Content-Type": "application/json"
    }
    payload = {
        "DBInstanceId": db_instance_id,
        "StartTime": start_time,
        "EndTime": end_time,
        "PageSize": page_size,
        "PageNumber": page_number
    }
    
    response = requests.post(url, headers=headers, json=payload)
    if response.status_code == 200:
        return response.json()
    else:
        raise Exception(f"API request failed with status {response.status_code}: {response.text}")

# Example usage
if __name__ == "__main__":
    # Ensure ALIBABA_CLOUD_ACCESS_KEY_ID is set in environment
    result = query_sql_log_report(
        db_instance_id="rm-xxxxxxxxxxxx",
        start_time="2024-06-01T00:00:00Z",
        end_time="2024-06-01T01:00:00Z"
    )
    print(json.dumps(result, indent=2))
```

### Paginated Report Fetching - Python - all

```python
def fetch_all_sql_reports(db_instance_id, start_time, end_time, page_size=100):
    all_items = []
    page_number = 1
    while True:
        response = query_sql_log_report(db_instance_id, start_time, end_time, page_size, page_number)
        items = response["Items"]["Item"]
        all_items.extend(items)
        total = response["TotalRecordCount"]
        current_total = len(all_items)
        if current_total >= total or len(items) == 0:
            break
        page_number += 1
    return all_items
```

## 常见问题

Q: What time format should I use for StartTime and EndTime?
A: You must use UTC time in ISO 8601 format: `yyyy-MM-ddTHH:mm:ssZ` (e.g., `2024-06-01T12:00:00Z`). Local time zones are not accepted.

Q: Why am I getting an authentication error even with a valid AccessKey?
A: This specific API (`DescribeSQLLogReportList`) uses Bearer Token authentication, not standard AccessKey/SecretKey signing. Ensure you're using a valid bearer token (e.g., from STS) in the `Authorization: Bearer <token>` header, not raw credentials.

Q: How do I handle large result sets that span multiple pages?
A: Use the `PageSize` (max 100) and `PageNumber` parameters to paginate. Check `TotalRecordCount` in the response to determine how many pages exist, then loop through pages until all data is retrieved.

Q: Is this API available in all Alibaba Cloud regions?
A: Yes, the endpoint `https://api.alibabacloud.com/api/Rds/2014-08-15/DescribeSQLLogReportList` is global and works for RDS instances in any region. No region-specific endpoint is required.

Q: What permissions does my RAM user need to call this API?
A: Your RAM user or role must have the `rds:DescribeSQLLogReportList` permission attached via a policy. Additionally, the RDS instance must have SQL log collection enabled.