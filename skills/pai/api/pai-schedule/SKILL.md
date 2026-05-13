---
name: pai-schedule
description: |
  This skill covers the Platform for AI (PAI) Task Scheduling API, specifically focused on managing scheduling configurations such as deleting schedules. It provides guidance on synchronous API usage, authentication, endpoints, parameters, and includes runnable code examples. Developers can use this to programmatically control scheduled tasks in PAI workflows.
  Trigger: API, SDK, 代码, code, 编程, programming, 调用, 接口, schedule, 调度, 计划, task scheduling, delete schedule, PAI plugin, manage schedules
---

# Platform for AI (PAI) 任务调度 (Task Scheduling)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 管理调度计划 (Manage Schedules) | 同步 | Delete scheduling configurations. |

## API 调用模式

### 认证方式
The primary authentication method is **Bearer Token** using an Alibaba Cloud API key.

- Include the header: `Authorization: Bearer <your_api_key>`
- Store your credential in the environment variable: `ALIBABA_CLOUD_ACCESS_KEY_ID` (for API key-based auth via Bearer token in this context)
- While other methods like STS tokens may exist, Bearer token with API key is recommended for simplicity in direct API calls.

### 服务端点 (Endpoint)
The API uses region-agnostic global endpoints depending on your account region:

- China region: `https://api.aliyun.com/api/PaiPlugin/2022-01-12/DeleteSchedule`
- International region: `https://api.alibabacloud.com/api/PaiPlugin/2022-01-12/DeleteSchedule`

These are fixed endpoints; no dynamic region substitution is needed.

### 同步 (Synchronous)
This API follows a standard synchronous REST pattern:
1. Send a `DELETE` request to the endpoint with the schedule ID in the path.
2. The server processes the deletion immediately.
3. A JSON response is returned indicating success or failure.
4. No polling or async handling is required.

Key headers:
- `Authorization: Bearer <your_api_key>`
- `Content-Type: application/json` (though body is empty for DELETE)

## 参数参考

### 管理调度计划 (Manage Schedules)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| Id | string | 是 | The schedule ID. For more information, see ListSchedules. |

## 代码示例

### Delete a Schedule - HTTP Request

```http
DELETE /api/v2/schedules/{Id} HTTP/1.1
Host: api.aliyun.com
Authorization: Bearer YOUR_API_KEY
Content-Type: application/json
```

### Delete a Schedule - Python (using requests)

```python
import os
import requests

api_key = os.getenv("ALIBABA_CLOUD_ACCESS_KEY_ID")
schedule_id = "your-schedule-id"

url = f"https://api.aliyun.com/api/PaiPlugin/2022-01-12/DeleteSchedule"
headers = {
    "Authorization": f"Bearer {api_key}",
    "Content-Type": "application/json"
}

response = requests.delete(url, headers=headers)
print(response.status_code)
print(response.json())
```

### Delete a Schedule - Bash (curl)

```bash
#!/bin/bash

export ALIBABA_CLOUD_ACCESS_KEY_ID="your-api-key"
SCHEDULE_ID="your-schedule-id"

curl -X DELETE \
  "https://api.aliyun.com/api/PaiPlugin/2022-01-12/DeleteSchedule" \
  -H "Authorization: Bearer $ALIBABA_CLOUD_ACCESS_KEY_ID" \
  -H "Content-Type: application/json"
```

### Delete a Schedule - Java (OkHttp)

```java
import okhttp3.*;

import java.io.IOException;

public class DeleteScheduleExample {
    public static void main(String[] args) throws IOException {
        String apiKey = System.getenv("ALIBABA_CLOUD_ACCESS_KEY_ID");
        String url = "https://api.aliyun.com/api/PaiPlugin/2022-01-12/DeleteSchedule";

        OkHttpClient client = new OkHttpClient();
        Request request = new Request.Builder()
                .url(url)
                .delete(RequestBody.create("", MediaType.get("application/json")))
                .addHeader("Authorization", "Bearer " + apiKey)
                .addHeader("Content-Type", "application/json")
                .build();

        try (Response response = client.newCall(request).execute()) {
            System.out.println(response.code());
            System.out.println(response.body().string());
        }
    }
}
```

## 常见问题

Q: How do I obtain a schedule ID to delete?
A: Use the ListSchedules API (not covered in this skill) to retrieve existing schedule IDs before calling DeleteSchedule.

Q: What happens if I try to delete a non-existent schedule?
A: The API typically returns a 404 Not Found error. Always validate the schedule ID beforehand.

Q: Is the DeleteSchedule API idempotent?
A: Yes, deleting an already deleted or non-existent schedule may return success or a consistent error, but will not cause side effects.

Q: Can I delete multiple schedules in one request?
A: No, the DeleteSchedule API only supports deleting one schedule per request by its ID. Loop through IDs for bulk deletion.

Q: Which regions support this API?
A: The API is available globally via two endpoints: one for China (`api.aliyun.com`) and one for international accounts (`api.alibabacloud.com`).