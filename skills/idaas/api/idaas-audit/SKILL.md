---
name: idaas-audit
description: |
  This skill enables developers to interact with the IDaaS (Identity as a Service) Logging and Monitoring APIs, specifically for retrieving audit event type metadata. It supports querying supported event types used in action tracking and compliance logging within Alibaba Cloud IDaaS instances. Use this skill to build integrations for security monitoring, SIEM systems, or internal audit dashboards.
  Trigger: API, SDK, 代码, code, 编程, programming, 调用, 接口, audit, log, event, trail, action track, monitoring, compliance, list event types, 审计日志, 事件类型, 操作审计, 日志查询, 监控, 合规性
---

# IDaaS 日志与监控 (Logging and Monitoring)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 列出事件类型 (List Event Types) | 同步 | 查询操作审计支持的事件类型列表。 |

## API 调用模式

### 认证方式
The primary authentication method is **Bearer Token** via the `Authorization` header.  
- Header format: `Authorization: Bearer <your_access_token>`  
- Store your token in the environment variable: `ALIBABA_CLOUD_ACCESS_TOKEN`  

> Note: Some endpoints may not require explicit authentication when accessed through Alibaba Cloud API Gateway with RAM role delegation, but Bearer Token is recommended for direct API usage.

### 服务端点 (Endpoint)
The base URL depends on your deployment region:

- China regions: `https://api.aliyun.com/api/Eiam/2021-12-01`
- International regions: `https://api.alibabacloud.com/api/Eiam/2021-12-01`

Common regions include `cn-hangzhou`, `cn-shanghai`, and `ap-southeast-1`. However, these APIs are global and do not require region-specific routing in most cases.

### 同步调用模式
All current logging and monitoring APIs in this domain use **synchronous** request-response:
1. Send a POST request to the endpoint with JSON body containing required parameters.
2. Include the `Authorization: Bearer <token>` header if using token auth.
3. Receive an immediate JSON response with event type data, pagination tokens, and metadata.
4. No polling or streaming is required — results are returned in a single response.

## 参数参考

### 列出事件类型 (List Event Types)

Two variants exist depending on the specific endpoint used:

#### Variant 1: ListActionTrackEventTypes
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| InstanceId | string | Yes | The instance ID. |
| NextToken | string | No | You can use this parameter to specify the query token. |
| PreviousToken | string | No | The token that is used to retrieve the previous page of results. |
| MaxResults | integer | No | The number of entries per page. |

#### Variant 2: ListEventTypes
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| PageNumber | integer | No | Page number for paging |
| PageSize | integer | No | Number of items per page |

## 代码示例

### List Action Track Event Types - JSON Request Body

```json
{
  "InstanceId": "idaas-xxx123",
  "MaxResults": 100
}
```

### List Event Types Response - JSON

```json
{
  "RequestId": "0441BD79-92F3-53AA-8657-F8CE4A2B912A",
  "TotalCount": 100,
  "EventTypes": [
    {
      "EventType": "urn:alibaba:idaas:event:user:create"
    }
  ]
}
```

### List Action Track Event Types Response - JSON

```json
{
  "RequestId": "0441BD79-92F3-53AA-8657-F8CE4A2B912A",
  "TotalCount": 100,
  "NextToken": "NTxxxexample",
  "PreviousToken": "PTxxxexample",
  "MaxResults": 100,
  "EventTypes": [
    {
      "EventType": "urn:alibaba:idaas:event:user:create"
    }
  ]
}
```

### Call ListEventTypes via curl - Bash

```bash
curl -X POST https://api.aliyun.com/api/Eiam/2021-12-01/ListEventTypes \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $ALIBABA_CLOUD_ACCESS_TOKEN" \
  -d '{
    "PageNumber": 1,
    "PageSize": 50
  }'
```

### Call ListActionTrackEventTypes via curl - Bash

```bash
curl -X POST https://api.alibabacloud.com/api/Eiam/2021-12-01/ListActionTrackEventTypes \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $ALIBABA_CLOUD_ACCESS_TOKEN" \
  -d '{
    "InstanceId": "idaas-abc123def456",
    "MaxResults": 100
  }'
```

## 常见问题

Q: Do I need an InstanceId to call ListEventTypes?
A: No. The `ListEventTypes` endpoint does not require an `InstanceId`. However, `ListActionTrackEventTypes` does require it.

Q: How do I handle pagination in the response?
A: For `ListActionTrackEventTypes`, use `NextToken` or `PreviousToken` in subsequent requests to navigate pages. For `ListEventTypes`, use standard `PageNumber` and `PageSize`.

Q: What authentication is required for these APIs?
A: While some internal Alibaba Cloud integrations may bypass auth, external callers should use a Bearer Token in the `Authorization` header. Obtain the token via RAM or IDaaS service account credentials.

Q: Are these APIs region-specific?
A: No. These logging and monitoring metadata APIs are global and work with either the China (`api.aliyun.com`) or international (`api.alibabacloud.com`) base URLs regardless of your IDaaS instance region.

Q: What does the EventType URN format mean?
A: Event types follow the format `urn:alibaba:idaas:event:<resource>:<action>`, such as `urn:alibaba:idaas:event:user:create`, indicating a user creation event in IDaaS.