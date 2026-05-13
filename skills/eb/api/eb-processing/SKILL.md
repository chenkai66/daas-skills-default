---
name: eb-processing
description: |
  This skill covers EventBridge event transformation and processing APIs, including managing API destinations, connections, testing event patterns, and handling agent/message data structures. It provides guidance on synchronous API calls for event routing, authentication, and configuration in Alibaba Cloud EventBridge.
  Trigger: API, SDK, 代码, code, 编程, programming, 调用, 接口, API destination, connection, agent, event message, event row, event column, test event pattern, event processing API, eventbridge processing, message processing API, event transformation, event routing, 事件转换, 事件处理, API目标, 连接管理, 事件模式测试
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [集成外部服务或应用](../../intent/eb-integrate-service/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# EventBridge 事件转换 (Event Transformation)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 管理API目标 (Manage API Destination) | 同步 | Create, delete, update, list, and get details of API destinations. |
| 管理连接 (Manage Connection) | 同步 | Create, delete, update, list, and get details of connections. |
| 测试事件模式 (Test Event Pattern) | 同步 | Test event patterns to validate event matching. |
| 管理代理与消息 (Manage Agent and Message) | 同步 | Manage agents, process event messages, rows, and columns. |

## API 调用模式

### 认证方式
The primary authentication method is **Bearer Token** via the `Authorization` header.

- Use the header: `Authorization: Bearer <your_access_token>`
- Store your token in the environment variable: `ALIBABA_CLOUD_ACCESS_TOKEN`
- While other methods like AccessKey may be supported in broader Alibaba Cloud contexts, all EventBridge event transformation APIs documented here use Bearer Token authentication.

### 服务端点 (Endpoint)
APIs use region-specific endpoints with the following pattern:

```text
https://api.aliyun.com/api/eventbridge/2020-04-01/{Action}
```
for China regions, and
```text
https://api.alibabacloud.com/api/eventbridge/2020-04-01/{Action}
```
for international regions.

Common regions include:
- `cn-hangzhou`
- `cn-shanghai`
- `cn-beijing`

### 同步调用 (Synchronous Calls)
All operations in this domain are synchronous:
1. Send an HTTP request (POST or GET) to the appropriate endpoint
2. Include required parameters in the query string (for GET) or JSON body (for POST)
3. Include the `Authorization: Bearer <token>` header
4. Receive an immediate JSON response with result or error
5. Parse the `Code`, `Message`, and `Data` fields in the response

No polling or streaming is required—each call completes in a single round trip.

## 参数参考

### 管理API目标 (Manage API Destination)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| ApiDestinationName | string | 是 | The name of the API destination. The name must be 2 to 127 characters in length. |
| ConnectionName | string | 是 | The name of the connection. The name must be 2 to 127 characters in length. |
| Description | string | 否 | The description of the API destination. The description can be up to 255 characters in length. |
| HttpApiParameters | object | 是 | The parameters that are configured for the API destination. |
| Endpoint | string | 是 | The endpoint of the API destination. The endpoint can be up to 127 characters in length. |
| Method | string | 是 | The HTTP request method. Valid values: GET, POST, HEAD, DELETE, PUT, PATCH. |

### 管理连接 (Manage Connection)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| ConnectionName | string | 是 | The name of the connection. The name must be 2 to 127 characters in length. |
| Description | string | 否 | The description of the connection. The description can be up to 255 characters in length. |
| NetworkParameters | object | 是 | The parameters that are configured for the network. |
| AuthParameters | object | 否 | The parameters that are configured for authentication. |

### 测试事件模式 (Test Event Pattern)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| Event | string | 是 | The event. |
| EventPattern | string | 是 | The event pattern. |

### 管理代理与消息 (Manage Agent and Message)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| Name | string | 否 | Name of the agent or attachment. |
| Description | string | 否 | Description of the agent. |
| Prompt | string | 否 | Prompt associated with the agent. |
| Metadata | object | 否 | Additional metadata. |
| Columns | array | 否 | An array of Column objects that define the structure of the Row. |
| Id | string | 否 | Unique identifier for the message. |
| Role | string | 否 | Role associated with the message. |
| Content | string | 否 | Main content of the message. |

## 代码示例

### 创建连接 - Python - China

```python
import requests

url = "https://api.aliyun.com/api/eventbridge/2020-04-01/CreateConnection"
headers = {
    "Authorization": "Bearer <token>",
    "Content-Type": "application/json"
}

payload = {
    "ConnectionName": "connection-name",
    "Description": "demo",
    "NetworkParameters": {
        "NetworkType": "PublicNetwork",
        "VpcId": "eb-test/vpc-bp1symadadwnwg****",
        "VswitchId": "vsw-bp1iu4x7aeradadown1og8,vsw-bp193sqmadadlaszpeq****",
        "SecurityGroupId": "eb-167adad548759-security_grop/sg-bp1addad26peuh9qh9****"
    },
    "AuthParameters": {
        "AuthorizationType": "BASIC_AUTH",
        "BasicAuthParameters": {
            "Username": "admin",
            "Password": "*******"
        }
    }
}

response = requests.post(url, headers=headers, json=payload)
print(response.text)
```

### 获取连接详情 - Python - All Regions

```python
import requests

url = "https://api.aliyun.com/api/eventbridge/2020-04-01/GetConnection"
headers = {
    "Authorization": "Bearer <your_access_token>",
    "Content-Type": "application/json"
}
params = {
    "ConnectionName": "connection-name"
}

response = requests.get(url, headers=headers, params=params)
print(response.json())
```

### 获取连接详情 - Bash - All Regions

```bash
curl -X GET "https://api.aliyun.com/api/eventbridge/2020-04-01/GetConnection?ConnectionName=connection-name" \
-H "Authorization: Bearer <your_access_token>" \
-H "Content-Type: application/json"
```

### 更新连接 - Python - China

```python
import requests

url = "https://api.aliyun.com/api/eventbridge/2020-04-01/UpdateConnection"
headers = {
    "Authorization": "Bearer <token>",
    "Content-Type": "application/json"
}

payload = {
    "ConnectionName": "connection-name",
    "Description": "The description of the connection.",
    "NetworkParameters": {
        "NetworkType": "PublicNetwork",
        "VpcId": "eb-test/vpc-bp1symadadwnwgmqud",
        "VswitchId": "vsw-bp1iu4x7aeradadown1og8,vsw-bp193sqmadadlaszpeqbt2c",
        "SecurityGroupId": "eb-167adad548759-security_grop/sg-bp1addad26peuh9qh9rtyb"
    },
    "AuthParameters": {
        "AuthorizationType": "BASIC_AUTH",
        "BasicAuthParameters": {
            "Username": "admin",
            "Password": "admin"
        }
    }
}

response = requests.post(url, headers=headers, json=payload)
print(response.text)
```

### 测试事件模式响应示例 - JSON - All Regions

```json
{
  "RequestId": "96D7C0AB-DCE5-5E82-96B8-4725E1706BB1",
  "Message": "无",
  "Code": "Success",
  "Success": true,
  "Data": {
    "Result": true
  }
}
```

### 获取API目标详情响应示例 - JSON - All Regions

```json
{
  "RequestId": "B896B484-F16D-59DE-9E23-DD0E5C361108",
  "Message": "success",
  "Code": "Success",
  "Data": {
    "ApiDestinationName": "demo",
    "ConnectionName": "test-basic",
    "Description": "demo",
    "HttpApiParameters": {
      "Endpoint": "http://127.0.0.1:8001/api\n",
      "Method": "POST"
    },
    "GmtCreate": 1649055710565
  }
}
```

## 常见问题

Q: What authentication method should I use for EventBridge event transformation APIs?
A: Use Bearer Token authentication with the `Authorization: Bearer <your_access_token>` header. Store your token securely, preferably in the `ALIBABA_CLOUD_ACCESS_TOKEN` environment variable.

Q: Are these APIs synchronous or asynchronous?
A: All EventBridge event transformation APIs (including API destinations, connections, and event pattern testing) are synchronous—you receive the full response immediately after making the request.

Q: What are the valid HTTP methods for API destinations?
A: Valid methods are: GET, POST, HEAD, DELETE, PUT, and PATCH. Specify the method when creating or updating an API destination.

Q: How do I handle pagination when listing API destinations or connections?
A: Use the `MaxResults` parameter to limit results per page and the `NextToken` from the response to fetch subsequent pages. Continue until `NextToken` is no longer returned.

Q: Can I test my event pattern before deploying rules?
A: Yes, use the `TestEventPattern` API to validate whether a sample event matches your event pattern. It returns a boolean `Result` indicating a match.