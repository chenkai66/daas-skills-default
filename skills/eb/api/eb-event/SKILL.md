---
name: eb-event
description: |
  This skill covers the EventBridge 事件编排 (Event Orchestration) API for managing event buses, rules, sources, targets, streams, publishing events, and querying events. It includes synchronous API operations for creating, updating, deleting, and listing resources in Alibaba Cloud EventBridge. The APIs support event-driven architectures with features like event filtering, routing, and transformation.
  Trigger: API, SDK, 代码, code, 编程, programming, 调用, 接口, event bus, event rule, event source, event target, create event bus, delete event rule, list event sources, update event target, put events, query events, event management API, eventbridge API, event resource API, event operations, event API reference
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是以下路径选择 skill 的一种实现路径。如果你不确定该用哪条路径，先查看对应的 routing skill：

> - [监控事件流并设置告警](../../intent/eb-monitor-events/SKILL.md)
> - [管理事件规则与动态路由](../../intent/eb-manage-routing/SKILL.md)


# EventBridge 事件编排 (Event Orchestration)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 管理事件总线 (Manage Event Bus) | 同步 | Create, delete, update, list, and get details of event buses. |
| 管理事件规则 (Manage Event Rule) | 同步 | Create, delete, enable, disable, update, list, and get details of event rules. |
| 管理事件源 (Manage Event Source) | 同步 | Create, delete, update, and list event sources including official and user-defined sources. |
| 管理事件目标 (Manage Event Target) | 同步 | Create, delete, and list event targets for rules. |
| 发布事件 (Publish Event) | 同步 | Publish events to an event bus using the PutEvents API. |
| 查询事件 (Query Event) | 同步 | Query events by ID, time range, or other criteria. |
| 管理事件流 (Manage Event Stream) | 同步 | Create, delete, start, pause, update, and get details of event streams. |
| 管理目录与元数据 (Manage Catalog and Metadata) | 同步 | Manage event catalogs, tables, namespaces, conversations, and metadata. |

## API 调用模式

### 认证方式
The primary authentication method is Bearer Token authentication using an access token.

- Header format: `Authorization: Bearer <your_access_token>`
- Environment variable: `ALIBABA_CLOUD_ACCESS_TOKEN`

For SDK usage, AccessKey authentication is recommended:
- Use `AccessKeyId` and `AccessKeySecret` credentials
- Environment variables: `ALIBABA_CLOUD_ACCESS_KEY_ID` and `ALIBABA_CLOUD_ACCESS_KEY_SECRET`

### 服务端点 (Endpoint)
EventBridge APIs use region-specific endpoints with the following pattern:

`https://api.aliyun.com/api/eventbridge/2020-04-01/{operation}` (China regions)
`https://api.alibabacloud.com/api/eventbridge/2020-04-01/{operation}` (International regions)

Common regions include:
- cn-hangzhou
- cn-shanghai  
- cn-beijing

For direct service endpoints, use the pattern: `{account_id}.eventbridge.{region}.aliyuncs.com`

### 同步调用模式
All EventBridge orchestration APIs follow a synchronous request-response pattern:

1. **Request**: Send an HTTP POST or GET request to the appropriate endpoint with required parameters in JSON format
2. **Authentication**: Include the Authorization header with your access token or configure SDK with AccessKey credentials
3. **Response**: Receive an immediate JSON response containing either success data or error information
4. **Error Handling**: Check the `Success` field and `Code` field to determine if the operation succeeded

For POST operations, include all parameters in the request body as JSON. For GET operations, pass parameters as query string parameters.

Most operations return a standard response structure with fields like `Message`, `RequestId`, `Data`, `Code`, and `Success`.

## 参数参考

### 管理事件总线 (Manage Event Bus)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| EventBusName | string | true | Indicates whether the request is successful. The value true indicates that the request is successful. |
| Description | string | false | The description of the event bus. |

### 管理事件规则 (Manage Event Rule)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| EventBusName | string | true | The name of the event bus. |
| RuleName | string | true | The name of the event rule. |
| Status | string | false | The status of the rule. Valid values: ENABLE: The rule is enabled. This is the default value. DISABLE: The rule is disabled. |
| FilterPattern | string | true | The event pattern, in JSON format. Valid values: stringEqual pattern. stringExpression pattern. Each field can have up to five expressions in a map structure. |
| EventTargets | array<object> | false | The list of event targets. |

### 管理事件源 (Manage Event Source)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| EventSourceName | string | true | The name of the event source. |
| EventBusName | string | true | The name of the event bus to which the event source is attached. |
| Description | string | false | The description of the event source. |
| LinkedExternalSource | boolean | false | Specifies whether to connect to an external data source. |
| ExternalSourceType | string | false | The type of the external data source. |

### 管理事件目标 (Manage Event Target)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| EventBusName | string | true | The name of the event bus. |
| RuleName | string | true | The name of the event rule. |
| Targets | array<object> | true | The list of event targets to create or update. |
| TargetIds | array | false | The IDs of the event targets that you want to delete. |

### 发布事件 (Publish Event)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| specversion | string | true | The version of the CloudEvents specification. |
| aliyuneventbusname | string | true | The name of the event bus that receives the event. |
| id | string | true | The ID of the event. |
| source | string | true | The event source. |
| time | Timestamp | true | The time when the event occurred. |
| type | string | true | The type of the event. |
| datacontenttype | string | false | The content type of the data parameter. Set the value of this parameter to application/json. |
| data | Struct | false | The content of the event. |
| subject | string | false | The subject of the event. |

### 查询事件 (Query Event)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| EventBusName | string | true | The name of the event bus. |
| EventId | string | true | The event ID. |
| EventSource | string | false | The name of the event source. This parameter is required if you query the system event bus. |

### 管理事件流 (Manage Event Stream)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| EventStreamingName | string | true | The name of the event stream. |
| Description | string | false | The description of the event stream. |
| FilterPattern | string | true | The event filtering rule. If you do not specify this parameter, all events are matched. |
| Source | object | true | The event source. You must specify a source, and you can specify only one source. |

## 代码示例

### List Event Rules - Python - China

```python
import requests

url = "https://api.aliyun.com/api/eventbridge/2020-04-01/ListRules"
headers = {
    "Authorization": "Bearer <your_access_token>",
    "Content-Type": "application/json"
}
params = {
    "EventBusName": "default",
    "Limit": 50
}

response = requests.get(url, headers=headers, params=params)
print(response.json())
```

### Update Event Source - Python - China

```python
import requests

url = "https://api.aliyun.com/api/eventbridge/2020-04-01/UpdateEventSource"
headers = {
    "Content-Type": "application/json",
    "Authorization": "Bearer <your_access_token>"
}

data = {
    "EventSourceName": "myrabbitmq.source",
    "Description": "RabbitMQ事件源",
    "LinkedExternalSource": True,
    "ExternalSourceType": "SLS",
    "ExternalSourceConfig": "{\"ConsumePosition\":\"end\",\"LogStore\":\"oss_log\",\"Project\":\"slsaudit-center-5795350335281001-cn-beijing\",\"RoleName\":\"sls-beijing-tf\"}",
    "EventBusName": "my-event-bus"
}

response = requests.post(url, headers=headers, json=data)
print(response.status_code)
print(response.json())
```

### Create Event Stream - Python - China

```python
import requests

url = "https://api.aliyun.com/api/eventbridge/2020-04-01/CreateEventStreaming"
headers = {
    "Authorization": "Bearer <your_access_token>",
    "Content-Type": "application/json"
}

payload = {
    "EventStreamingName": "myeventstreaming",
    "Description": "rocketmq2mns",
    "FilterPattern": "{ \"source\": [ { \"prefix\": \"acs:mns\" } ], \"type\": [ { \"prefix\": \"mns:Queue\" } ], \"subject\": [ { \"prefix\": \"acs:mns:cn-hangzhou:123456789098****:queues/zeus\" } ] }",
    "Source": {
        "SourceMNSParameters": {
            "RegionId": "cn-beijing",
            "QueueName": "queue_api_1642474203601",
            "IsBase64Decode": True
        }
    }
}

response = requests.post(url, headers=headers, json=payload)
print(response.status_code)
print(response.json())
```

### List Event Rules - Bash - China

```bash
curl -X GET "https://api.aliyun.com/api/eventbridge/2020-04-01/ListRules?EventBusName=default&Limit=50" \
-H "Authorization: Bearer <your_access_token>" \
-H "Content-Type: application/json"
```

### Update Event Source - Bash - International

```bash
curl -X POST https://api.alibabacloud.com/api/eventbridge/2020-04-01/UpdateEventSource \
-H "Content-Type: application/json" \
-H "Authorization: Bearer <your_access_token>" \
-d '{"EventSourceName":"myrabbitmq.source","Description":"RabbitMQ事件源","LinkedExternalSource":true,"ExternalSourceType":"SLS","ExternalSourceConfig":"{\"ConsumePosition\":\"end\",\"LogStore\":\"oss_log\",\"Project\":\"slsaudit-center-5795350335281001-cn-beijing\",\"RoleName\":\"sls-beijing-tf\"}","EventBusName":"my-event-bus"}'
```

### List Event Streams - Bash - China

```bash
curl -X GET "https://api.aliyun.com/api/eventbridge/2020-04-01/ListEventStreamings" \
-H "Authorization: Bearer <your_access_token>" \
-H "Content-Type: application/json"
```

### Create Event Bus - C# - All

```csharp
using System;
using System.Collections.Generic;

using Tea;

namespace Alibabacloud
{
    public class Client
    {

        /**
         * Uses the CreateClient() function to initialize common request parameters.
         */
        public static AlibabaCloud.SDK.EventBridge.EventBridgeClient CreateClient()
        {
            AlibabaCloud.SDK.EventBridge.Models.Config config = new AlibabaCloud.SDK.EventBridge.Models.Config();
            // Your AccessKey ID.
            config.AccessKeyId = "<accessKeyId>";
            // Your AccessKey secret.
            config.AccessKeySecret = "<accessKeySecret>";
            // Your endpoint.
            config.Endpoint = "<endpoint>";
            return new AlibabaCloud.SDK.EventBridge.EventBridgeClient(config);
        }

        public static void CreateEventBusSample(AlibabaCloud.SDK.EventBridge.EventBridgeClient client)
        {
            try
            {
                AlibabaCloud.SDK.EventBridge.Models.CreateEventBusRequest createEventBusRequest = new AlibabaCloud.SDK.EventBridge.Models.CreateEventBusRequest();
                createEventBusRequest.EventBusName = "demo-bus";
                AlibabaCloud.SDK.EventBridge.Models.CreateEventBusResponse response = client.CreateEventBus(createEventBusRequest);
                Console.WriteLine("--------------------Create bus success --------------------");
                Console.WriteLine(AlibabaCloud.TeaUtil.Common.ToJSONString(response.ToMap()));
            }
            catch (TeaException error)
            {
                Console.WriteLine(error.Message);
            }
            catch (Exception _error)
            {
                TeaException error = new TeaException(new Dictionary<string, object>
                { { "message", _error.Message }
                });
                Console.WriteLine(error.Message);
            }
        }

        static void Main(string[] args)
        {
            AlibabaCloud.SDK.EventBridge.EventBridgeClient client = CreateClient();
            CreateEventBusSample(client);
            Console.ReadKey();
        }
    }
}
```

### Publish Events - C# - All

```csharp
using System;
using System.Collections.Generic;

using Tea;

namespace Alibabacloud.Sample
{
    public class Client
    {

        /**
         * Uses the CreateClient() function to initialize common request parameters.
         */
        public static AlibabaCloud.SDK.EventBridge.EventBridgeClient CreateClient()
        {
            AlibabaCloud.SDK.EventBridge.Models.Config config = new AlibabaCloud.SDK.EventBridge.Models.Config();
            // Your AccessKey ID.
            config.AccessKeyId = "<accessKeyId>";
            // Your AccessKey secret.
            config.AccessKeySecret = "<accessKeySecret>";
            // Your endpoint.
            config.Endpoint = "<endpoint>";
            return new AlibabaCloud.SDK.EventBridge.EventBridgeClient(config);
        }

        /**
         * PutEvents
         */
        public static void PutEvents(AlibabaCloud.SDK.EventBridge.EventBridgeClient client)
        {
            AlibabaCloud.SDK.EventBridge.Models.CloudEvent event_ = new AlibabaCloud.SDK.EventBridge.Models.CloudEvent();
            event_.Datacontenttype = "application/json";
            event_.Data = AlibabaCloud.TeaUtil.Common.ToBytes("test");
            event_.Id = "a5074581-7e74-4e4c-868f-47e7afdf****";
            event_.Source = "acs.oss";
            event_.Specversion = "1.0";
            event_.Type = "oss:ObjectCreated:PostObject";
            event_.Time = "2020-08-24T13:54:05.965Asia/Shanghai";
            event_.Subject = "1.0";
            event_.Type = "acs:oss:cn-hangzhou:1234567:xls-papk/game_apk/123.jpg";
            event_.Extensions = new Dictionary<string, object>
            { { "aliyuneventbusname", "demo-bus" },
            };
            try
            {
                AlibabaCloud.SDK.EventBridge.Models.PutEventsResponse resp = client.PutEvents(new List<AlibabaCloud.SDK.EventBridge.Models.CloudEvent>
                {
                    event_
                });
                Console.WriteLine("--------------------Publish event to the aliyun EventBus--------------------");
                Console.WriteLine(AlibabaCloud.TeaUtil.Common.ToJSONString(resp.ToMap()));
            }
            catch (TeaException error)
            {
                Console.WriteLine(error.Message);
            }
            catch (Exception _error)
            {
                TeaException error = new TeaException(new Dictionary<string, object>
                { { "message", _error.Message }
                });
                Console.WriteLine(error.Message);
            }
        }

        static void Main(string[] args)
        {
            AlibabaCloud.SDK.EventBridge.EventBridgeClient client = Client.CreateClient();
            Client.PutEvents(client);
            Console.ReadKey();
        }

    }
}
```

## 常见问题

Q: What authentication methods are supported for EventBridge APIs?
A: EventBridge supports both Bearer Token authentication (using access tokens) and AccessKey authentication (using AccessKeyId and AccessKeySecret). For programmatic access via SDKs, AccessKey authentication is recommended, while Bearer Token is suitable for direct API calls.

Q: How do I handle pagination when listing resources like event buses or rules?
A: Use the `Limit` and `NextToken` parameters for pagination. Set `Limit` to control the number of items returned per request (maximum 100), and use the `NextToken` from the response in subsequent requests to retrieve the next page of results.

Q: What is the difference between the api.aliyun.com and api.alibabacloud.com endpoints?
A: The `api.aliyun.com` endpoints are used for China regions, while `api.alibabacloud.com` endpoints are used for international regions. Choose the appropriate endpoint based on your deployment region.

Q: How do I specify event patterns for filtering in event rules?
A: Event patterns use JSON format with stringEqual or stringExpression patterns. Each field can have up to five expressions in a map structure. The pattern defines which events match and trigger the rule.

Q: What CloudEvents specification version is supported for publishing events?
A: EventBridge supports CloudEvents specification version 1.0. When publishing events, ensure the `specversion` parameter is set to "1.0" and follow the CloudEvents format for other required fields.