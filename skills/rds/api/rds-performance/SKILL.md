---
name: rds-performance
description: |
  This skill enables developers to interact with the ApsaraDB RDS Performance Monitoring API to retrieve performance metrics, create diagnostic reports, and manage enhanced monitoring configurations. It supports querying CPU, memory, IOPS, latency, disk usage, and other telemetry data for RDS instances across MySQL, PostgreSQL, SQL Server, and PolarDB engines. Use this skill to build observability dashboards, automate performance analysis, trigger alerts, or integrate RDS health insights into custom applications.
  Trigger: API, CPU, CloudDBA, CloudMonitor, IOPS, SDK, alert, code, dashboard, database tuning, diagnostic report, diagnostics, disk, enhanced monitoring, health, latency, memory, metrics, monitor, observe, optimization, performance, performance analysis, performance metrics, performance monitoring, performance optimization, programming, resource usage, status, synchronous, telemetry, throughput, 代码, 性能参数, 接口, 监控数据, 编程, 调用
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [监控数据库性能](../../intent/rds-monitor-performance/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# ApsaraDB RDS 性能监控 (Performance Monitoring)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 创建诊断报告 (Create Diagnostics Report) | 同步 | Generate a comprehensive performance diagnostic report for an RDS instance. |
| 查看诊断报告列表 (View Diagnostic Report List) | 同步 | List all available diagnostic reports for performance analysis. |
| 查询性能数据 (Query Performance Data) | 同步 | Retrieve performance metrics and monitoring data for RDS instances. |
| 查询实例性能 (Describe DB Instance Performance) | 同步 | Query performance parameters and monitoring metrics for RDS instances. |

## API 调用模式

### 认证方式
The primary authentication method is **AccessKey-based signature authentication** using Alibaba Cloud credentials.

- Include your AccessKey ID and AccessKey secret when initializing the SDK client.
- Environment variables: `ALIBABA_CLOUD_ACCESS_KEY_ID` and `ALIBABA_CLOUD_ACCESS_KEY_SECRET`
- While some examples show bearer tokens or API keys in headers, the recommended and most consistent approach across RDS APIs is to use the official Alibaba Cloud SDKs with AccessKey credentials.

### 服务端点 (Endpoint)
All APIs use the global RDS endpoint:

- Base URL: `https://rds.aliyuncs.com`
- This endpoint is region-agnostic; the target region is specified via the `region_id` parameter in SDK clients or inferred from the instance ID in direct HTTP calls.
- Common regions include `cn-hangzhou`, `cn-shanghai`, and `cn-beijing`.

### 同步调用模式
All functions in this domain follow a **synchronous** request-response pattern:

1. Construct a request with required parameters (`Action`, `DBInstanceId`, time range, etc.)
2. Send a GET or POST request to `https://rds.aliyuncs.com/`
3. Receive an immediate JSON or XML response containing the requested data (e.g., report ID, metric values, or report list)
4. Parse the response body for results; no polling or streaming is required

Headers must include standard Alibaba Cloud common request parameters (e.g., `Version`, `Timestamp`, `Signature`, `SignatureMethod`). When using SDKs, these are handled automatically.

## 参数参考

### 创建诊断报告 (Create Diagnostics Report)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| Action | String | 是 | The operation that you want to perform. Set the value to CreateDiagnosticReport. |
| DBInstanceId | String | 是 | The ID of the instance. |
| StartTime | String | 是 | The start time of the monitored data. |
| EndTime | String | 是 | The end time of the monitored data. |
| AccessKeyId | String | 否 | The AccessKey ID that Alibaba Cloud issues to a user for service access. |

### 查看诊断报告列表 (View Diagnostic Report List)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| Action | String | 是 | The operation that you want to perform. Set the value to DescribeDiagnosticReportList. |
| DBInstanceId | String | 是 | The ID of the instance. |
| AccessKeyId | String | 否 | The AccessKey ID that Alibaba Cloud issues to a user for service access. |

### 查询性能数据 (Query Performance Data)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| Action | String | 是 | The operation that you want to perform (e.g., DescribeDBInstancePerformance, DescribeAvailableMetrics). |
| DBInstanceId / DBInstanceName | String | 是 | The ID of the RDS instance. |
| Key | String | 是 | The performance metrics to query (e.g., MySQL_Sessions, os.cpu_usage.sys.avg). |
| StartTime | String | 是 | The beginning of the time range to query (UTC, yyyy-MM-ddTHH:mmZ). |
| EndTime | String | 是 | The end of the time range to query (UTC, yyyy-MM-ddTHH:mmZ). |
| ResourceGroupId | String | 否 | The ID of the resource group to which the instance belongs. |
| NodeId | String | 否 | The unique ID of the instance (for cluster instances). |
| MetricsConfig | String | 是 | The keys of the Enhanced Monitoring metrics to display (comma-separated). |
| Scope | String | 是 | Application scope: `instance` or `region`. |

### 查询实例性能 (Describe DB Instance Performance)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| StartTime | string | 是 | The start time of the time range for querying performance data. |
| EndTime | string | 是 | The end time of the time range for querying performance data. |
| DBInstanceId | string | 是 | The ID of the RDS instance for which performance data is being queried. |
| Key | string | 是 | One or more performance metric keys that specify the type of performance data to retrieve. Valid keys vary by database engine. |

## 代码示例

### 查询实例性能 - Python - cn-beijing

```python
import json
from aliyunsdkcore.client import AcsClient
from aliyunsdkrds.request.v20140815 import DescribeDBInstancePerformanceRequest

# Initialize client
client = AcsClient(
    region_id='cn-beijing',
    access_key_id='your-access-key-id',
    access_secret='your-access-secret'
)

# Create request
request = DescribeDBInstancePerformanceRequest.DescribeDBInstancePerformanceRequest()
request.set_DBInstanceId('rm-1234567890abcdefg')
request.set_StartTime('2023-01-01T00:00:00Z')
request.set_EndTime('2023-01-01T01:00:00Z')
request.set_Key('MySQL_MemCpuUsage')

# Send request
response = client.do_action_with_exception(request)
print(json.loads(response))
```

### 创建诊断报告 - Bash - all

```bash
http(s)://rds.aliyuncs.com/?Action=CreateDiagnosticReport\
&DBInstanceId=rm-uf6wjk5xxxxxx\
&StartTime=2018-06-11T15:00Z\
&EndTime=2018-06-12T15:00Z\
&<Common request parameters>
```

### 查看诊断报告列表 - JSON Response - all

```json
{
	"requestId":"B7E9A79C-DE1B-4398-845F-D654FC0958BD",
	"reportList":[
		{
			"startTime":"2018-01-10T15:30:00Z",
			"downloadURL":"http://rdsreport-hzi-v2.oss-cn-hangzhou-i.aliyuncs.com/xxxxx",
			"score":100,
			"diagnosticTime":"2018-01-17T12:46:09Z",
			"endTime":"2018-01-10T15:31:00Z"
		}
	]
}
```

### 查询可用增强监控指标 - Curl - all

```bash
http(s)://rds.aliyun.cs/?Action=DescribeAvailableMetrics\
&DBInstanceName=pgm-bp1s1j103lo6****\
&<Common request parameters>
```

### 修改显示的增强监控指标 - JSON Request - all

```json
{
    "data": {
        "RequestId": "B55934BB-FFAA-5276-80A8-E0FDB12810B3",
        "Scope": "instance",
        "DBInstanceId": "pgm-bp1s1j103lo6****"
    }
}
```

### 查询已启用的增强监控指标 - XML Response - all

```xml
<DescribeDBInstanceMetrics>
<TotalRecordCount>1</TotalRecordCount>
<RequestId>318C3754-F6D0-54BB-A55C-23EAA04708B7</RequestId>
  <Items>
     <Description>System CPU utilization, which is the ratio of CPU resources used by the kernel to the total CPU resources.</Description>
     <GroupKeyType>CPU Utilization</GroupKeyType>
     <MetricsKey>os.cpu_usage.sys.avg</MetricsKey>
     <GroupKey>os.cpu_usage</GroupKey>
     <Dimension>os</Dimension>
     <Method>avg</Method>
     <Unit>%</Unit>
     <SortRule>1</SortRule>
     <MetricsKeyAlias>os.cpu_usage.sys</MetricsKeyAlias>
  </Items>
</DescribeDBInstanceMetrics>
```

## 常见问题

Q: How do I authenticate API requests to the RDS Performance Monitoring endpoints?
A: Use Alibaba Cloud AccessKey ID and AccessKey secret with the official SDKs (e.g., aliyunsdkcore). The SDK handles signature generation automatically. Avoid embedding credentials directly in HTTP headers.

Q: What time format should I use for StartTime and EndTime?
A: Use UTC time in ISO 8601 format: `yyyy-MM-ddTHH:mmZ` (e.g., `2023-01-01T00:00Z`). The time range must be longer than the instance's monitoring frequency (typically 1 minute to 1 hour).

Q: Why can't I query more than 7 days of performance data?
A: RDS retains detailed performance metrics for up to 7 days (varies by instance type and monitoring level). For longer-term analysis, export data to CloudMonitor or enable log archiving.

Q: Are diagnostic reports available for all RDS engines?
A: Diagnostic reports via CloudDBA are primarily supported for MySQL and PostgreSQL instances. Check the RDS console or API documentation for engine-specific availability.

Q: How do I find valid metric keys for my database engine?
A: Call `DescribeAvailableMetrics` with your instance ID to get a list of supported metrics. Metric keys differ by engine (e.g., `MySQL_Sessions` vs. `SQLServer_Sessions`).