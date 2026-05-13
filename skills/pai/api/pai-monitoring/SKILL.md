---
name: pai-monitoring
description: |
  This skill covers the Platform for AI (PAI) Monitoring & Observability APIs, enabling developers to monitor resource usage, track job metrics, query system logs, collect telemetry data, obtain distributed tracing tokens, enable log shipping for resource groups, and retrieve diagnostic results for troubleshooting. It supports synchronous API interactions across multiple PAI subsystems including EAS, DLC, Lingjun, and LLMTrace.
  Trigger: API, SDK, audit, code, collection, dashboard, data, debug, diagnosis, diagnostic, enable, health, health check, job, list, log, logging, logshipper, metrics, monitor, monitoring, observability, performance, programming, query, resource group, resource usage, result, run, service, statistics, status, syslog, telemetry, trace, tracking, troubleshoot, xtrace, 代码, 仪表板, 作业, 健康, 健康检查, 可观测性, 审计, 性能, 指标, 排查, 接口, 收集, 数据, 日志, 状态, 监控, 系统日志, 结果, 编程, 诊断, 调用, 调试, 运行, 追踪, 遥测
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [监控与调试AI作业](../../intent/pai-monitor-jobs/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# Platform for AI (PAI) 监控与可观测性 (Monitoring & Observability)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 监控资源使用情况 (Monitor Resource Usage) | 同步 | Monitor resource usage metrics. |
| 跟踪作业指标 (Track Job Metrics) | 同步 | 跟踪和获取作业的运行指标 |
| 查询系统日志 (Query System Logs) | 同步 | 检索系统生成的日志信息。 |
| 收集指标数据 (Collect Metric Data) | 同步 | 收集平台指标数据 |
| 获取追踪令牌 (Get X-Trace Token) | 同步 | Obtain a token for distributed tracing and observability. |
| 为资源组启用日志投递 (Enable Log Shipper for Resource Group) | 同步 | Enable log shipper functionality for PAI resource groups to collect and forward logs. |
| 列出诊断结果 (List Diagnostic Results) | 同步 | 查询已执行的诊断任务的结果列表。 |
| 查询服务诊断 (Describe Service Diagnosis) | 同步 | Retrieve diagnostic information for troubleshooting service issues. |

## API 调用模式

### 认证方式
The primary authentication method is **Bearer Token**.

- Use the header: `Authorization: Bearer <your_api_token>`
- Store your token in the environment variable: `ALIBABA_CLOUD_BEARER_TOKEN`
- While some endpoints may support other Alibaba Cloud credential methods (e.g., AccessKey), Bearer Token is consistently used across the provided examples and is recommended for PAI monitoring APIs.

### 服务端点 (Endpoint)
APIs use region-specific endpoints with the following pattern:

`https://api.aliyun.com/api/{service}/{version}/{action}` (for China regions)  
`https://api.alibabacloud.com/api/{service}/{version}/{action}` (for international regions)

Common regions include:
- `cn-hangzhou`
- `cn-shanghai`
- `cn-beijing`

Service names in endpoints include `eas`, `eflo-controller`, and `PaiLLMTrace`.

### 同步调用 (Synchronous)
All functions in this domain use synchronous API calls:
1. Send an HTTP request (GET or POST) to the endpoint with required parameters and headers.
2. Include the `Authorization: Bearer <token>` header.
3. For POST requests, send parameters in the JSON body.
4. Receive a complete JSON response immediately containing the requested data or operation result.
5. Handle pagination using `NextToken` when present in responses (e.g., in `ListSyslogs` or `ListDiagnosticResults`).

No asynchronous polling or streaming is used in this domain.

## 参数参考

### 监控资源使用情况 / 收集指标数据 (Monitor Resource Usage / Collect Metric Data)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| Time | integer | 是 | The UNIX timestamp (in milliseconds for Collect Metric Data). |
| Value | string / number | 是 | The metric value. |

### 跟踪作业指标 (Track Job Metrics)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| Value | float | 否 | The metric value. |
| Step | long | 否 | The step number that generated the metric. |
| Timestamp | long | 否 | The timestamp when the metric was generated. |
| Key | string | 否 | The metric name. |

### 查询系统日志 (Query System Logs)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| ToTime | string | 是 | The end time. |
| FromTime | string | 是 | The start time. |
| NodeId | string | 是 | The node ID. |
| Query | string | 否 | The query condition. |
| Reverse | boolean | 否 | Specifies whether to sort the results by time in descending order. |
| NextToken | string | 否 | The token for the next page. To retrieve the next page of results, include the token in the next request. |

### 为资源组启用日志投递 (Enable Log Shipper for Resource Group)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| ClusterId | string | 是 | The ID of the region to which the resource group belongs. |
| ResourceId | string | 是 | The ID of the resource group. |
| ProjectName | string | 是 | The Log Service project that is associated with the resource group. |
| LogStore | string | 是 | The Logstore of Log Service. |
| body | object | 否 | The request body. |

### 列出诊断结果 (List Diagnostic Results)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| NextToken | string | 否 | NextToken for the next page. Include this value when requesting the next page. |
| MaxResults | integer | 否 | Number of items per page in a paginated query. The maximum value is 100. |
| DiagType | string | 否 | Type of diagnosis, indicating which diagnostic rules are hit. |
| ResourceGroupId | string | 否 | The resource group ID. |

### 查询服务诊断 (Describe Service Diagnosis)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| ClusterId | string | 是 | The ID of the region where the service is deployed. |
| ServiceName | string | 是 | The service name. |

## 代码示例

### 为资源组启用日志投递 - Bash - China

```bash
curl -X POST 'https://api.aliyun.com/api/eas/2021-07-01/CreateResourceLog' \
-H 'Authorization: Bearer <token>' \
-H 'Content-Type: application/json' \
-d '{"ClusterId":"cn-shanghai","ResourceId":"eas-r-asdasdasd****","ProjectName":"eas-r-asdasdasd-sls","LogStore":"access_log"}'
```

### 为资源组启用日志投递 - Python - China

```python
import requests

url = 'https://api.aliyun.com/api/eas/2021-07-01/CreateResourceLog'
headers = {
    'Authorization': 'Bearer <token>',
    'Content-Type': 'application/json'
}
data = {
    'ClusterId': 'cn-shanghai',
    'ResourceId': 'eas-r-asdasdasd****',
    'ProjectName': 'eas-r-asdasdasd-sls',
    'LogStore': 'access_log'
}

response = requests.post(url, headers=headers, json=data)
print(response.text)
```

### 获取追踪令牌 - HTTP Request - All Regions

```http
GET /api/v1/PAILLMTrace/XtraceToken HTTP/1.1
```

### 查询服务诊断 - HTTP Request - All Regions

```http
GET /api/v2/services/{ClusterId}/{ServiceName}/diagnosis HTTP/1.1
```

### 查询系统日志响应示例 - JSON - China

```json
{
  "RequestId": "2FE2B22C-CF9D-59DE-BF63-DC9B9B33A9D1",
  "NextToken": "563d42ae0b17572449ec8c97f7f66069",
  "Logs": [
    {
      "ClusterId": "i119583961673208491760",
      "Domain": "ALIYUN_PUBLIC",
      "Facility": "kern",
      "Hostname": "damo-m53kr8kd-0008",
      "Ip": "114.55.254.44",
      "Msg": "bond4: failed to get link speed/duplex for eth8",
      "NodeId": "e01-cn-9lb36u4s601",
      "Severity": "warning",
      "Sn": "21A401332",
      "Source": "damo-m53kr8kd-0008\n",
      "Syslogtag": "kernel",
      "TagHostname": "damo-m53kr8kd-0008\n",
      "TagPackId": "D990314D3C25D7E8-1080",
      "TagPath": "/var/log/kern",
      "TagReceiveTime": "1687363348",
      "TagUserDefinedId": "application_b",
      "Time": "1687363346",
      "Topic": "logserver"
    }
  ]
}
```

### 列出诊断结果响应示例 - JSON - All Regions

```json
{
  "RequestId": "AC4F0004-7BCE-52E0-891B-CAC7D64E3368",
  "DiagnosticResults": [
    {
      "DiagContent": "Test diagnostic information",
      "ResourceId": "e01-cn-bl03ofg6****",
      "ClusterId": "i11857814169474524****",
      "DiagId": "123",
      "Status": "succeed",
      "CreationTime": "2024-01-15T02:01:12Z",
      "FinishedTime": "2024-10-16T02:04Z",
      "DiagResult": "Success",
      "ServerName": "proxy-rps.mos.csvw.com",
      "ClusterName": "pjlab-lingjun"
    }
  ],
  "NextToken": "a3f2224a5ec7224116c4f5246120****",
  "MaxResults": 20
}
```

### 查询服务诊断响应示例 - JSON - All Regions

```json
{
  "RequestId": "40325405-579C-4D82****",
  "DiagnosisList": [
    {
      "Error": "Container worker0 failed to pull image.",
      "Causes": [
        "Failed to pull image \"busybox:no_exist_tag\": rpc error: code = NotFound."
      ],
      "Advices": [
        "Please make sure the container image exists."
      ]
    }
  ]
}
```

## 常见问题

Q: What authentication method should I use for PAI monitoring APIs?
A: Use Bearer Token authentication with the header `Authorization: Bearer <your_token>`. Set your token via the `ALIBABA_CLOUD_BEARER_TOKEN` environment variable.

Q: How do I handle pagination in log or diagnostic result queries?
A: When the response includes a `NextToken` field, include it as a parameter in your next request to retrieve the subsequent page of results.

Q: Are these APIs asynchronous or synchronous?
A: All monitoring and observability APIs in this domain are synchronous—you receive the full response immediately after making the request.

Q: What regions are supported for these APIs?
A: Use `api.aliyun.com` for China regions (e.g., cn-hangzhou, cn-shanghai) and `api.alibabacloud.com` for international regions.

Q: Why am I getting permission errors when calling these APIs?
A: Ensure your Bearer Token has the necessary permissions for the specific PAI resources (e.g., resource groups, services, clusters) you are trying to monitor or diagnose.