---
name: eb-delivery
description: |
  This skill covers configuring EventBridge event delivery targets including OSS, MQTT, and RabbitMQ sinks. It provides API parameters and JSON examples for setting up event rules that deliver events to these destinations using synchronous API calls. Developers can use this to define sink configurations such as bucket names, MQTT topics, RabbitMQ exchanges, and dynamic content transformations.
  Trigger: API, SDK, 代码, code, 编程, programming, 调用, 接口, OSS sink, MQTT sink, RabbitMQ sink, event delivery, event target parameters, sink configuration, deliver to OSS, configure MQTT, RabbitMQ parameters, event destination API, 配置MQTT目标, 投递事件到OSS, 配置RabbitMQ目标
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [将事件投递到存储或消息队列](../../intent/eb-deliver-mq/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# EventBridge 事件集成 (Event Integration)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 配置MQTT目标 (Configure MQTT Sink) | 同步 | Configures an EventBridge event rule to deliver events to an ApsaraMQ for MQTT endpoint. |
| 投递事件到OSS (Deliver Events to OSS) | 同步 | Defines how EventBridge delivers events to an Object Storage Service (OSS) bucket. |
| 配置RabbitMQ目标 (Configure RabbitMQ Sink) | 同步 | Defines connection and message parameters for delivering events to an ApsaraMQ for RabbitMQ instance. |

## API 调用模式

### 认证方式
The primary authentication method is **Bearer Token** when calling the EventBridge console API endpoints directly.

- Use the header: `Authorization: Bearer <your_api_key>`
- Store your credential in the environment variable: `ALIBABA_CLOUD_ACCESS_KEY_ID` (for SDK usage) or obtain a session token via Alibaba Cloud STS for console API access.
- Note: Most sink configuration is performed via the `CreateRule` or `UpdateRule` APIs, which require standard Alibaba Cloud authentication (AccessKey ID/Secret). For direct REST calls to the console API, a valid session token (as a Bearer token) is required.

### 服务端点 (Endpoint)
EventBridge rule management APIs use region-specific endpoints:

- Base pattern: `https://eventbridge.{region}.aliyuncs.com`
- Common regions: `cn-hangzhou`, `cn-shanghai`, `cn-beijing`

However, the sink parameter objects (`SinkOSSParameters`, `SinkMQTTParameters`, etc.) are embedded within the request body of rule creation/update operations and do not have standalone endpoints.

### 同步 (Synchronous)
All sink configuration functions use a **synchronous** calling pattern:
1. Construct a JSON object containing the sink-specific parameters (e.g., `SinkOSSParameters`)
2. Embed this object in the `Sink` field of a `CreateRule` or `UpdateRule` API request
3. Send a POST request to the EventBridge rule management endpoint
4. Receive an immediate JSON response indicating success or failure

No polling or streaming is involved—configuration takes effect upon successful API response.

## 参数参考

### 配置MQTT目标 (Configure MQTT Sink)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| InstanceId | string | true | The ID of the ApsaraMQ for MQTT instance that receives delivered events. |
| ParentTopic | string | true | The parent topic of the MQTT message. EventBridge combines ParentTopic and SubTopic to form the full MQTT topic. |
| SubTopic | object | true | The sub-topic appended to ParentTopic. Supports static and dynamic values through the Form/Value/Template pattern. |
| Payload | object | true | The message body published to the MQTT topic. Supports static and dynamic values through the Form/Value/Template pattern. |
| Mqtt5UserProperty | object | true | Key-value metadata attached to the MQTT 5.0 PUBLISH packet header. Supports static and dynamic values through the Form/Value/Template pattern. |

### 投递事件到OSS (Deliver Events to OSS)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| BucketName | string | true | Name of the destination OSS bucket. |
| RegionId | string | true | Region where the OSS bucket is located. |
| Endpoint | string | true | OSS endpoint for the bucket. Format: https://oss-{region}.aliyuncs.com. |
| RoleArn | string | true | Alibaba Cloud Resource Name (ARN) of the RAM role that EventBridge assumes to write to the bucket. |
| SSLEnabled | boolean | false | Whether to enable SSL/TLS for the connection to OSS. |
| RotateSizeBytes | string | false | Maximum file size in bytes before rotation. |
| RotateIntervalMs | string | false | Maximum time interval in milliseconds before rotation. |
| PathFormat | string | false | Path format pattern for the OSS object key. Use time-based placeholders to organize files by time. |
| CompressionType | string | false | Compression algorithm for output files. If not specified, files are not compressed. |
| TimeZone | string | false | Time zone used to resolve time-based placeholders in PathFormat. |
| TaskConcurrency | string | false | Number of concurrent delivery tasks. |
| ContentTransform | object | false | Content transformation configuration. Contains the Form, Value, and Template sub-parameters. |

### 配置RabbitMQ目标 (Configure RabbitMQ Sink)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| InstanceType | string | true | The edition of the ApsaraMQ for RabbitMQ instance. |
| InstanceId | string | true | The ID of the ApsaraMQ for RabbitMQ instance to which events are delivered. |
| Endpoint | string | true | The endpoint used to connect to the ApsaraMQ for RabbitMQ instance. |
| VirtualHostName | string | true | The name of the virtual host (vhost) on the RabbitMQ instance. |
| Username | string | true | The username for authenticating with the RabbitMQ instance. |
| Password | string | true | The password for authenticating with the RabbitMQ instance. |
| NetworkType | string | true | The network type used to connect to the RabbitMQ instance. |
| VpcId | string | false | The ID of the Virtual Private Cloud (VPC) in which the RabbitMQ instance resides. |
| VSwitchIds | string | false | The vSwitch IDs in the VPC. |
| SecurityGroupId | string | false | The ID of the security group associated with the VPC. |

## 代码示例

### Basic OSS Sink Configuration - JSON - all

```json
{
  "BucketName": "my-event-logs",
  "RegionId": "cn-hangzhou",
  "Endpoint": "https://oss-cn-hangzhou.aliyuncs.com",
  "RoleArn": "acs:ram::123456789:role/eventbridge-oss-role"
}
```

### Advanced OSS Sink with Rotation and Transformation - JSON - all

```json
{
  "BucketName": "my-event-logs",
  "RegionId": "cn-hangzhou",
  "Endpoint": "https://oss-cn-hangzhou.aliyuncs.com",
  "RoleArn": "acs:ram::123456789:role/eventbridge-oss-role",
  "SSLEnabled": true,
  "RotateSizeBytes": "67108864",
  "RotateIntervalMs": "3600000",
  "PathFormat": "yyyy/MM/dd/HH",
  "CompressionType": "gzip",
  "TimeZone": "Asia/Shanghai",
  "TaskConcurrency": "1",
  "ContentTransform": {
    "Form": "TEMPLATE",
    "Value": "$.data",
    "Template": "The event ${eventName} occurred at ${time}"
  }
}
```

### MQTT Sink with Dynamic Topic and Payload - JSON - all

```json
{
  "InstanceId": "mqtt-cn-xxxx",
  "ParentTopic": "deviceTelemetry",
  "SubTopic": {
    "Form": "TEMPLATE",
    "Value": "{\"deviceType\": \"$.data.type\", \"deviceId\": \"$.data.id\"}",
    "Template": "/${deviceType}/${deviceId}"
  },
  "Payload": {
    "Form": "JSONPATH",
    "Value": "$.data"
  },
  "Mqtt5UserProperty": {
    "Form": "CONSTANT",
    "Value": "[{\"key\": \"source\", \"value\": \"eventbridge\"}, {\"key\": \"version\", \"value\": \"1.0\"}]"
  }
}
```

### RabbitMQ Connection Parameters - JSON - all

```json
{
  "InstanceType": "<instance-type>",
  "InstanceId": "amqp-cn-******",
  "Endpoint": "amqp-cn-******.mq-amqp.cn-hangzhou-a.aliyuncs.com",
  "VirtualHostName": "/",
  "Username": "<username>",
  "Password": "<password>",
  "NetworkType": "PrivateNetwork",
  "VpcId": "<vpc-id>",
  "VSwitchIds": "<vswitch-id>",
  "SecurityGroupId": "<security-group-id>"
}
```

### RabbitMQ Message with Dynamic Body - JSON - all

```json
{
  "Body": {
    "Form": "TEMPLATE",
    "Value": "{\"orderId\": \"12345\", \"status\": \"completed\"}",
    "Template": "Order ${orderId} is now ${status}."
  }
}
```

### RabbitMQ Exchange Configuration - JSON - all

```json
{
  "Exchange": {
    "Form": "CONSTANT",
    "Value": "my-exchange"
  }
}
```

## 常见问题

Q: How do I specify dynamic values in sink parameters like MQTT topics or OSS paths?
A: Use the Form/Value/Template pattern. Set `Form` to `CONSTANT`, `JSONPATH`, or `TEMPLATE`. For `TEMPLATE`, provide a JSON string in `Value` and a template string in `Template` with placeholders like `${fieldName}`.

Q: What authentication is required to configure EventBridge event delivery rules?
A: You need valid Alibaba Cloud credentials (AccessKey ID and Secret) with permissions to call `eventbridge:CreateRule` or `eventbridge:UpdateRule`. When using the console API directly, a session token (as a Bearer token) is required.

Q: Can I compress events delivered to OSS?
A: Yes. Set the `CompressionType` parameter in `SinkOSSParameters` to a supported algorithm such as `gzip`. If omitted, files are stored uncompressed.

Q: What network types are supported for RabbitMQ connections?
A: Supported values for `NetworkType` include `PublicNetwork` and `PrivateNetwork`. For `PrivateNetwork`, you must also specify `VpcId`, `VSwitchIds`, and `SecurityGroupId`.

Q: How are MQTT topics constructed from ParentTopic and SubTopic?
A: EventBridge concatenates `ParentTopic` and the resolved value of `SubTopic` (after applying the Form/Value/Template logic) to form the full MQTT topic. For example, if ParentTopic is `sensor/` and SubTopic resolves to `temp/123`, the full topic is `sensor/temp/123`.