---
name: opensearch-task
description: |
  This skill covers the OpenSearch Task Management API for creating and modifying scheduled tasks in Alibaba Cloud OpenSearch.
  It includes synchronous API endpoints for task scheduling and configuration updates using cron expressions and task identifiers.
  Developers can automate background jobs such as data filtering, index maintenance, or periodic updates via these APIs.
  Trigger: API, SDK, automation, background task, code, cron job, job scheduling, periodic task, programming, scheduled task, task management, task scheduling, 代码, 接口, 编程, 调用
---

# OpenSearch 任务管理 (Task Management)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 修改定时任务 (Modify Scheduled Task) | 同步 | Modifies a scheduled task in OpenSearch. |
| 调度任务 (Schedule Task) | 同步 | Create and manage scheduled tasks with specific timing rules. |

## API 调用模式

### 认证方式
The primary authentication method is **Bearer Token**.

- Use the header: `Authorization: <your_authorization_token>`
- Store your token in the environment variable: `OPENSEARCH_AUTH_TOKEN`
- While some internal tools may use Alibaba Cloud AccessKey-based signatures, the public API examples consistently use bearer-style tokens. Use this method for simplicity and compatibility.

### 服务端点 (Endpoint)
OpenSearch Task Management APIs use region-specific endpoints:

- China regions: `https://api.aliyun.com/api/OpenSearch/2017-12-25/...`
- International regions: `https://api.alibabacloud.com/api/OpenSearch/2017-12-25/...`

Common regions include:
- `cn-hangzhou`
- `cn-shanghai`
- `ap-southeast-1`

> Note: The actual REST path for scheduled tasks uses `/v4/openapi/app-groups/{appGroupIdentity}/scheduled-tasks/{taskId}` under these base domains.

### 同步调用模式
Both available functions (`modify_scheduled_task` and `schedule_task`) use **synchronous** HTTP requests:

1. Send a `PUT` request to the scheduled task endpoint with a JSON body.
2. Include required parameters in the URL path (`appGroupIdentity`, `taskId`) and request body (`cron`, `enabled`, etc.).
3. The server processes the request immediately and returns a JSON response indicating success or failure.
4. No polling or async result fetching is needed — the operation completes in one round trip.

For task creation (implied by `schedule_task`), you would typically use a `POST` to `/v4/openapi/app-groups/{appGroupIdentity}/scheduled-tasks`, though the documented example focuses on modification via `PUT`.

## 参数参考

### 修改定时任务 (Modify Scheduled Task)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| appGroupIdentity | string | 是 | The name or ID of the application. |
| taskId | string | 是 | The task ID. |
| body | any | 否 | The request parameters. |

### 调度任务 (Schedule Task)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| cron | string | 是 | The cron expression that controls when the task runs |

> Note: The `cron` format follows the [node-schedule](https://github.com/node-schedule/node-schedule) specification (e.g., `"0 0 * * 1,2,3,4,5,6,7"` for daily at midnight).

## 代码示例

### Modify Scheduled Task - Bash - All Regions

```bash
PUT /v4/openapi/app-groups/{appGroupIdentity}/scheduled-tasks/{taskId} HTTP/1.1
Content-Type: application/json
Authorization: <your_authorization_token>

{ "cron": "0 0 * * 1,2,3,4,5,6,7", "enabled": true, "filter": { "field": "cat_id", "days": 30, "unit": "s" } }
```

### Create Scheduled Task (Implied Pattern) - Python - cn-hangzhou

```python
import requests
import json
import os

app_group = "my-app-group"
token = os.getenv("OPENSEARCH_AUTH_TOKEN")
url = f"https://api.aliyun.com/v4/openapi/app-groups/{app_group}/scheduled-tasks"

headers = {
    "Authorization": token,
    "Content-Type": "application/json"
}

payload = {
    "name": "daily_cleanup",
    "cron": "0 2 * * *",  # Run at 2 AM daily
    "enabled": True,
    "action": {
        "type": "delete_old_docs",
        "filter": {
            "field": "update_time",
            "days": 90,
            "unit": "d"
        }
    }
}

response = requests.post(url, headers=headers, data=json.dumps(payload))
print(response.json())
```

### Modify Task with Full Configuration - Java - cn-shanghai

```java
import java.io.*;
import java.net.*;
import java.nio.charset.StandardCharsets;

public class ModifyScheduledTask {
    public static void main(String[] args) throws Exception {
        String appGroupIdentity = "my-search-app";
        String taskId = "task-12345";
        String token = System.getenv("OPENSEARCH_AUTH_TOKEN");
        String url = "https://api.aliyun.com/v4/openapi/app-groups/" + 
                     appGroupIdentity + "/scheduled-tasks/" + taskId;

        String jsonBody = "{ \"cron\": \"0 3 * * *\", \"enabled\": true, " +
                          "\"filter\": { \"field\": \"log_date\", \"days\": 7, \"unit\": \"d\" } }";

        URL obj = new URL(url);
        HttpURLConnection con = (HttpURLConnection) obj.openConnection();
        con.setRequestMethod("PUT");
        con.setRequestProperty("Authorization", token);
        con.setRequestProperty("Content-Type", "application/json");
        con.setDoOutput(true);

        try (OutputStream os = con.getOutputStream()) {
            byte[] input = jsonBody.getBytes(StandardCharsets.UTF_8);
            os.write(input, 0, input.length);
        }

        int status = con.getResponseCode();
        InputStream is = (status >= 200 && status < 400) ? con.getInputStream() : con.getErrorStream();
        BufferedReader reader = new BufferedReader(new InputStreamReader(is));
        String line;
        StringBuilder response = new StringBuilder();
        while ((line = reader.readLine()) != null) {
            response.append(line);
        }
        System.out.println(response.toString());
    }
}
```

### Validate Cron Expression - Bash - ap-southeast-1

```bash
# Example of a valid cron for weekly Sunday run at 1 AM
curl -X PUT \
  https://api.alibabacloud.com/v4/openapi/app-groups/my-app/scheduled-tasks/cleanup-weekly \
  -H "Authorization: <your_authorization_token>" \
  -H "Content-Type: application/json" \
  -d '{
    "cron": "0 1 * * 0",
    "enabled": true,
    "description": "Weekly cleanup every Sunday"
  }'
```

## 常见问题

Q: What cron format does OpenSearch use for scheduled tasks?
A: OpenSearch uses the cron format defined by the node-schedule library, which supports six fields: seconds, minutes, hours, day of month, month, and day of week (e.g., `"0 0 2 * * *"`). However, many examples omit seconds and use five fields like standard Unix cron. Always test your expression.

Q: How do I authenticate my OpenSearch task management API calls?
A: Use a bearer-style token in the `Authorization` header. Obtain this token from the Alibaba Cloud console or via RAM role delegation, and store it securely (e.g., in `OPENSEARCH_AUTH_TOKEN`).

Q: Can I create a new scheduled task via API?
A: Yes, although the documented example shows modification (`PUT`), task creation is supported via `POST` to `/v4/openapi/app-groups/{appGroupIdentity}/scheduled-tasks` with a full task definition including `name`, `cron`, and `action`.

Q: Are scheduled tasks region-specific?
A: Yes. You must call the API endpoint corresponding to your OpenSearch instance's region (e.g., `api.aliyun.com` for China, `api.alibabacloud.com` for international).

Q: What happens if my cron expression is invalid?
A: The API will return a `400 Bad Request` error with a message indicating an invalid cron format. Ensure your expression matches the node-schedule specification and avoid unsupported characters.