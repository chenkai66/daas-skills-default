---
name: pai-marketing
description: |
  This skill enables developers to use the Platform for AI (PAI) Marketing Automation API to manage marketing campaigns, audience groups, message templates, signatures, and SMS delivery. It supports creating reach plans, sending messages, retrieving metrics, and configuring message services—all via RESTful synchronous APIs. Ideal for building automated customer engagement workflows in e-commerce, growth marketing, and retention systems.
  Trigger: API, SDK, audience, campaign, code, group, marketing, message, programming, reach plan, schedule, signature, template, 人群, 代码, 受众, 接口, 模板, 消息, 签名, 编程, 营销, 营销活动, 触达计划, 调用
---

# Platform for AI (PAI) 营销自动化 (Marketing Automation)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 创建触达计划 (Create Reach Plan) | 同步 | Create marketing reach plans for audience engagement. |
| 管理营销活动 (Manage Campaigns) | 同步 | Create, get, list, update, or delete marketing campaigns. |
| 管理受众群组 (Manage Audience Groups) | 同步 | Get audience details or list audience groups. |
| 管理消息 (Manage Messages) | 同步 | List messages or view message metrics. |
| 发送消息 (Send Messages) | 同步 | Send text messages through the message service. |
| 管理消息配置 (Manage Message Configuration) | 同步 | Retrieve message service configuration settings. |
| 管理模板 (Manage Templates) | 同步 | Create, get, list, or delete message templates. |
| 管理签名 (Manage Signatures) | 同步 | Delete or list message signatures. |

## API 调用模式

### 认证方式
The primary authentication method is **Bearer Token**.

- Include the header: `Authorization: Bearer <your_api_token>`
- Store your token in the environment variable: `PAI_MARKETING_API_TOKEN`
- While some endpoints may support other auth schemes, Bearer Token is consistently used across all documented examples and is recommended for all integrations.

### 服务端点 (Endpoint)
All APIs use a unified base URL pattern with region-specific domains:

- China (Mainland): `https://api.aliyun.com/api/PaiPlugin/2022-01-12`
- International: `https://api.alibabacloud.com/api/PaiPlugin/2022-01-12`

Common regions include `cn-hangzhou`, `cn-shanghai`, and `cn-beijing`, though the endpoint itself does not embed region codes—the domain handles routing.

### 同步 (Synchronous)
All operations in this domain are synchronous:
1. Send an HTTP request (GET, POST, PUT, or DELETE) to the appropriate endpoint.
2. Include the `Authorization: Bearer <token>` header.
3. For POST/PUT requests, send JSON payload in the request body with `Content-Type: application/json`.
4. Receive an immediate JSON response containing `Data`, `ErrorCode`, `ErrorMessage`, and `RequestId`.
5. Check `ErrorCode == 0` to confirm success.

No polling, streaming, or WebSocket connections are required—every call returns final results directly.

## 参数参考

### 创建触达计划 (Create Reach Plan)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| Name | string | true | Reach plan name. The length is 2 to 30 characters. It supports letters, numbers, Chinese characters, and underscores (_). |
| GroupId | string | true | Group ID. For more information on how to get a group ID, see ListGroups. |
| ExecuteTime | string | false | Execution time (UTC+8): If empty, execute immediately. If you set an execution time, set the recurrence (RepeatCycle). |
| EndTime | string | false | End time (UTC+8). |
| RepeatCycle | integer | false | Recurrence. Execute based on the recurrence and recurrence unit. |
| RepeatCycleUnit | integer | false | Recurrence unit. If you specify an execution time (ExecuteTime), execute based on the recurrence unit. |
| RepeatTimes | integer | false | Number of recurrences. Values are as follows: -1: No end time (default). 0: No recurrence. N: Stop after N recurrences. |
| SignName | string | false | Signature name. For more information on how to get a signature name, see ListSignatures. |
| SignatureId | string | false | Signature ID. For more information on how to get a signature ID, see ListSignatures. |
| TemplateCode | string | false | Template Code. For more information on how to get a template Code, see ListTemplates. |
| TemplateId | string | false | The ID or code of the template. For more information, see ListTemplates. |
| AISendStartDate | string | false | Smart send start time. |
| AISendEndDate | string | false | Smart send end time. |
| PaymentType | string | false | Billing type (defaults to pay-as-you-go if empty). Values are as follows: PayAsYouGo: Pay-as-you-go, Subscription: Subscription, MixPay: Mixed payment. |

### 发送消息 (Send Messages)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| PhoneNumbers | array | false | Mobile phone number. Each mobile phone number corresponds to a template variable, an upstream extension code, and an external extension field. The maximum number of mobile phone numbers is 1000. Example: ["1234567890"] |
| TemplateParams | array | false | The actual value corresponding to the SMS template variable, in JSON format. Supports multiple parameters. Example: [{"name":"Zhang San","number":"15038****76"}] |
| SignName | string | false | Signature name. |
| SignatureId | string | false | Signature ID. Specify either the signature name or the signature ID. |
| TemplateCode | string | false | Template Code. |
| TemplateId | string | false | Template ID. Specify either the template Code or the template ID. |
| GroupId | string | false | The group ID. Use it to associate groups. |
| ScheduleId | string | false | The send schedule ID. Use it to associate send schedules. |
| OutIds | array | false | External extension field. Example: ["1234567890"] |
| SmsUpExtendCodes | array | false | SMS upstream extension code. Example: ["1234567890"] |
| PaymentType | string | false | Billing type (pay-as-you-go by default if empty). PayAsYouGo: Pay-as-you-go Subscription: Subscription |

### 管理模板 (Manage Templates)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| Name | string | false | Template name. |
| Content | string | false | Template content. Note that the total number of characters must not exceed 70. Any excess will be billed as a long text message, with each segment of 67 characters counted as one message. Marketing messages must end with "Reply T to unsubscribe." |
| Type | integer | false | Template type. |
| Signature | string | false | Signature name. |
| SignatureId | string | false | Signature ID. You can obtain a list of signatures with the review status set to Pass by calling ListSignatures, and then retrieve the signature ID. |
| Description | string | false | Application description. |

### 管理受众群组 (Manage Audience Groups) - ListGroups

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| Name | string | false | Audience name filter. |
| Remark | string | false | Audience remark filter. |
| PhoneNumber | boolean | false | Filter by whether the audience includes phone numbers. |
| Source | integer | false | Source filter. |
| Status | integer | false | Review status filter. |
| PageNumber | integer | false | Page number, starting from 1, default is 1. |
| PageSize | integer | false | Page size, default is 10. |

## 代码示例

### 创建营销活动 - Bash - All Regions

```bash
curl -X POST https://api.aliyun.com/api/PaiPlugin/2022-01-12/CreateCampaign \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <your_api_token>' \
  -d '{
    "Name": "VIP客户",
    "Remark": "双十一活动"
  }'
```

### 获取受众群组详情 - Bash - All Regions

```bash
curl -X GET 'https://api.aliyun.com/api/PaiPlugin/2022-01-12/GetGroup/0bddaf8f-5628-427a-8652-5e24f6b4c35d' \
  -H 'Authorization: Bearer <your_api_token>'
```

### 查询消息指标 - Python - All Regions

```python
import requests

url = 'https://api.aliyun.com/api/PaiPlugin/2022-01-12/ListMessageMetrics'
headers = {
    'Authorization': 'Bearer <your_api_token>',
    'Content-Type': 'application/json'
}
params = {
    'StartDate': '20220101',
    'EndDate': '20220131',
    'PageNumber': 1,
    'PageSize': 10
}

response = requests.get(url, headers=headers, params=params)
print(response.json())
```

### 列出已审核通过的签名 - Python - All Regions

```python
import requests

url = "https://api.aliyun.com/api/PaiPlugin/2022-01-12/ListSignatures"
headers = {
    "Authorization": "Bearer <your_api_token>"
}
params = {
    "Status": 0,  # 0 = Approved
    "PageNumber": 1,
    "PageSize": 20
}

response = requests.get(url, headers=headers, params=params)
print(response.json())
```

### 删除签名 - Python - All Regions

```python
import requests

signature_id = "your-signature-id"
url = f'https://api.aliyun.com/api/PaiPlugin/2022-01-12/DeleteSignature/{signature_id}'
headers = {
    'Authorization': 'Bearer <your_api_token>'
}

response = requests.delete(url, headers=headers)
print(response.text)
```

### 查询消息列表 - Bash - China

```bash
curl -X GET 'https://api.aliyun.com/api/PaiPlugin/2022-01-12/ListMessages?Datetime=20220101' \
  -H 'Authorization: Bearer <your_api_token>'
```

## 常见问题

Q: Do I need to register a signature and template before sending SMS?
A: Yes. Before calling SendMessage, you must first create and get approval for both a signature (via CreateTemplate or console) and a message template (via CreateTemplate). Use ListSignatures and ListTemplates to verify their Status is 0 (approved).

Q: What is the difference between TemplateId and TemplateCode?
A: TemplateId is the internal UUID assigned by the system (e.g., "0a54e195-..."), while TemplateCode is the human-readable alias (e.g., "SMS_123456"). You can use either in SendMessage or CreateReachPlan, but not both simultaneously.

Q: How do I handle pagination in list APIs like ListCampaigns or ListGroups?
A: Use PageNumber (starting at 1) and PageSize (default 10, max typically 100). The response includes total count metadata. Iterate PageNumber until you retrieve all items.

Q: Are the APIs region-specific?
A: The endpoints differ by geography (aliyun.com for China, alibabacloud.com for international), but the API paths and parameters are identical. Choose the domain based on your account's target market.

Q: What does ErrorCode 0 mean?
A: ErrorCode 0 indicates success. Any non-zero value represents an error; refer to ErrorMessage and the API documentation for troubleshooting. Always check ErrorCode before processing Data.