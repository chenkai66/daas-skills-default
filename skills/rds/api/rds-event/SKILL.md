---
name: rds-event
description: |
  This skill covers the ApsaraDB RDS Resource and Notification Management APIs, specifically focused on event management operations such as modifying event information (e.g., archiving or undoing events) in the RDS event center. It provides guidance on synchronous API usage, authentication, endpoints, parameters, and code examples for developers integrating with Alibaba Cloud RDS event systems.
  Trigger: API, SDK, 代码, code, 编程, programming, 调用, 接口, event, event info, modify event, event management, RDS event, database event, event API, event operations, 事件管理, 修改事件, 归档事件, 取消归档, RDS事件中心
---

# ApsaraDB RDS 资源与通知管理 (Resource and Notification Management)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 修改事件信息 (Modify Event Info) | 同步 | Modifies information about events in the ApsaraDB RDS event center. This API allows users to archive or undo specific events by providing event IDs and action parameters. |

## API 调用模式

### 认证方式
The primary authentication method is **Bearer Token** using Alibaba Cloud AccessKey credentials.

- Include the header: `Authorization: Bearer <your_access_key_id>:<your_access_key_secret>`
- Alternatively, most Alibaba Cloud SDKs accept `accessKeyId` and `accessKeySecret` directly.
- Store credentials securely using environment variables: `ALIBABA_CLOUD_ACCESS_KEY_ID` and `ALIBABA_CLOUD_ACCESS_KEY_SECRET`.
- While RAM roles and STS tokens are supported for advanced scenarios, AccessKey-based Bearer authentication is recommended for simplicity in standard integrations.

### 服务端点 (Endpoint)
The API uses a global endpoint pattern:

- Base URL: `https://api.alibabacloud.com/api/Rds/2014-08-15/ModifyEventInfo`
- This endpoint is region-agnostic (`region: all`), so no region substitution is needed.
- Common regions where RDS instances reside include `cn-hangzhou`, `cn-shanghai`, and `cn-beijing`, but the ModifyEventInfo API itself does not require region-specific routing.

### 同步调用模式
The ModifyEventInfo API operates in **synchronous** mode:

1. Send a POST request to the endpoint with required parameters in the body (typically JSON or form-encoded).
2. The server processes the request immediately.
3. A JSON response is returned synchronously with:
   - `RequestId`: Unique identifier for the request
   - `SuccessCount`: Number of successfully processed events
   - `SuccessEventId` / `ErrorEventId`: IDs of affected events
   - `ErrorCode`: Result status (e.g., success or error code)
4. No polling or async result retrieval is needed — the response contains the final outcome.

## 参数参考

### 修改事件信息 (Modify Event Info)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| RegionId | string | 是 | The region ID. You can call the DescribeRegions operation to query the most recent region list. |
| EventId | string | 是 | The event ID. You can call the DescribeEvents operation to obtain the IDs of the events. Separate multiple event IDs with commas (,). You can specify up to 20 event IDs. |
| EventAction | string | 否 | The event handling action. Valid values: `archive`, `undo`. Note: This parameter is required. |
| ActionParams | string | 否 | The action-related parameters. You can add action-related parameters based on your business requirements. The parameter value varies with the value of the TaskAction parameter. |

## 代码示例

### Modify Event Info - JSON Response Example - all

```json
{
  "RequestId": "224DB9F7-3100-4899-AB9C-C938BCCB43E7",
  "ErrorEventId": 12343,
  "SuccessCount": 1,
  "ErrorCode": "mst.errorcode.success.errormessage",
  "SuccessEventId": 234221
}
```

### Modify Event Info - Python SDK - cn-hangzhou

```python
from aliyunsdkcore.client import AcsClient
from aliyunsdkrds.request.v20140815 import ModifyEventInfoRequest

# Initialize client (uses ALIBABA_CLOUD_ACCESS_KEY_ID and ALIBABA_CLOUD_ACCESS_KEY_SECRET from env)
client = AcsClient(region_id='cn-hangzhou')

request = ModifyEventInfoRequest.ModifyEventInfoRequest()
request.set_EventId("234221,12343")
request.set_EventAction("archive")
request.set_ActionParams("{}")  # Optional JSON string

response = client.do_action_with_exception(request)
print(response.decode('utf-8'))
```

### Modify Event Info - Java SDK - cn-shanghai

```java
import com.aliyuncs.DefaultAcsClient;
import com.aliyuncs.IAcsClient;
import com.aliyuncs.exceptions.ClientException;
import com.aliyuncs.profile.DefaultProfile;
import com.aliyuncs.rds.model.v20140815.ModifyEventInfoRequest;
import com.aliyuncs.rds.model.v20140815.ModifyEventInfoResponse;

public class ModifyEventExample {
    public static void main(String[] args) throws ClientException {
        DefaultProfile profile = DefaultProfile.getProfile("cn-shanghai", 
            System.getenv("ALIBABA_CLOUD_ACCESS_KEY_ID"),
            System.getenv("ALIBABA_CLOUD_ACCESS_KEY_SECRET"));
        IAcsClient client = new DefaultAcsClient(profile);

        ModifyEventInfoRequest request = new ModifyEventInfoRequest();
        request.setEventId("234221");
        request.setEventAction("undo");

        ModifyEventInfoResponse response = client.getAcsResponse(request);
        System.out.println("RequestId: " + response.getRequestId());
        System.out.println("SuccessCount: " + response.getSuccessCount());
    }
}
```

### Modify Event Info - curl Request - all

```bash
curl -X POST "https://api.alibabacloud.com/api/Rds/2014-08-15/ModifyEventInfo" \
  -H "Authorization: Bearer ${ALIBABA_CLOUD_ACCESS_KEY_ID}:${ALIBABA_CLOUD_ACCESS_KEY_SECRET}" \
  -H "Content-Type: application/json" \
  -d '{
    "RegionId": "cn-hangzhou",
    "EventId": "234221",
    "EventAction": "archive"
  }'
```

## 常见问题

Q: What permissions are required to call ModifyEventInfo?
A: The RAM user or role must have the `rds:ModifyEventInfo` permission attached via a policy. Ensure your account has sufficient privileges in the target region.

Q: Can I modify more than 20 events in one request?
A: No. The `EventId` parameter accepts up to 20 comma-separated event IDs per request. For larger batches, split into multiple requests.

Q: Is the EventAction parameter really optional if the documentation says it's required?
A: Despite being marked as "not required" in some metadata, the documentation explicitly states: "This parameter is required." Always provide either `archive` or `undo`.

Q: Why am I getting an error even when my AccessKey is correct?
A: Verify that your AccessKey has permissions for the specific RDS instance region (e.g., `cn-hangzhou`). Also ensure the event IDs exist and belong to your account.

Q: Does this API support asynchronous processing?
A: No. ModifyEventInfo is a synchronous API — the response is returned immediately after processing, and no task ID or polling is involved.