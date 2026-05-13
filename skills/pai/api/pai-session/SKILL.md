---
name: pai-session
description: |
  This skill covers the Platform for AI (PAI) Interactive Sessions API, specifically the ability to close active interactive sessions such as Jupyter or terminal sessions. It provides guidance on synchronous API usage, authentication, endpoints, and required parameters for session termination. Developers can use this to programmatically manage session lifecycle in PAI environments.
  Trigger: API, SDK, 代码, code, 编程, programming, 调用, 接口, session, interactive, Jupyter, terminal, 会话, 交互式, 终端, close, 关闭会话, session management, PAI, 交互式会话, terminate session, session token, session ID
---

# Platform for AI (PAI) 交互式会话 (Interactive Sessions)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 关闭会话 (Close Session) | 同步 | An interface for closing a session and tracking its status. |

## API 调用模式

### 认证方式
The primary authentication method is **Bearer Token** using an Alibaba Cloud API key.

- Include the header: `Authorization: Bearer <your_api_key>`
- Store your credential in the environment variable: `ALIBABA_CLOUD_ACCESS_KEY_ID` (or use a configured SDK credential provider)
- While other methods like STS tokens may be supported in broader Alibaba Cloud contexts, Bearer Token via API key is recommended for direct REST API calls to this endpoint.

### 服务端点 (Endpoint)
The API uses region-agnostic global endpoints based on deployment scope:

- China region: `https://api.aliyun.com/api/eflo-controller/2022-12-15/CloseSession`
- International region: `https://api.alibabacloud.com/api/eflo-controller/2022-12-15/CloseSession`

These are fixed endpoints—no dynamic region substitution is needed.

### 同步 (Synchronous)
The CloseSession API operates synchronously:
1. Send a POST request to the appropriate endpoint with session identification parameters.
2. The server immediately processes the request and returns a JSON response indicating success or failure.
3. No polling or follow-up requests are required—the response confirms session closure status.

Key headers:
- `Content-Type: application/json`
- `Authorization: Bearer <your_api_key>`

## 参数参考

### 关闭会话 (Close Session)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| SessionToken | string | false | Session token. |
| SessionId | string | false | The session ID. |

> **Note**: At least one of `SessionToken` or `SessionId` must be provided to identify the session to close.

## 代码示例

### Close Session Using curl - Bash - Global

```bash
curl -X POST \
  https://api.alibabacloud.com/api/eflo-controller/2022-12-15/CloseSession \
  -H "Authorization: Bearer $ALIBABA_CLOUD_ACCESS_KEY_ID" \
  -H "Content-Type: application/json" \
  -d '{
    "SessionId": "sess-1234567890abcdef"
  }'
```

### Close Session with SessionToken - Bash - China

```bash
curl -X POST \
  https://api.aliyun.com/api/eflo-controller/2022-12-15/CloseSession \
  -H "Authorization: Bearer $ALIBABA_CLOUD_ACCESS_KEY_ID" \
  -H "Content-Type: application/json" \
  -d '{
    "SessionToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.xxxxx"
  }'
```

### Python Example Using requests - Python - Global

```python
import os
import requests
import json

api_key = os.getenv("ALIBABA_CLOUD_ACCESS_KEY_ID")
url = "https://api.alibabacloud.com/api/eflo-controller/2022-12-15/CloseSession"

headers = {
    "Authorization": f"Bearer {api_key}",
    "Content-Type": "application/json"
}

payload = {
    "SessionId": "sess-1234567890abcdef"
}

response = requests.post(url, headers=headers, data=json.dumps(payload))
print(response.json())
```

### Java Example Using HttpURLConnection - Java - China

```java
import java.io.*;
import java.net.*;
import java.nio.charset.StandardCharsets;

public class CloseSessionExample {
    public static void main(String[] args) throws Exception {
        String apiKey = System.getenv("ALIBABA_CLOUD_ACCESS_KEY_ID");
        URL url = new URL("https://api.aliyun.com/api/eflo-controller/2022-12-15/CloseSession");
        HttpURLConnection conn = (HttpURLConnection) url.openConnection();
        
        conn.setRequestMethod("POST");
        conn.setRequestProperty("Authorization", "Bearer " + apiKey);
        conn.setRequestProperty("Content-Type", "application/json");
        conn.setDoOutput(true);
        
        String jsonInputString = "{\"SessionToken\":\"eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.xxxxx\"}";
        
        try(OutputStream os = conn.getOutputStream()) {
            byte[] input = jsonInputString.getBytes(StandardCharsets.UTF_8);
            os.write(input, 0, input.length);
        }
        
        try(BufferedReader br = new BufferedReader(
                new InputStreamReader(conn.getInputStream(), StandardCharsets.UTF_8))) {
            StringBuilder response = new StringBuilder();
            String responseLine;
            while ((responseLine = br.readLine()) != null) {
                response.append(responseLine.trim());
            }
            System.out.println(response.toString());
        }
    }
}
```

## 常见问题

Q: Do I need both SessionId and SessionToken to close a session?
A: No. You only need to provide one of them. The API uses either identifier to locate and terminate the session.

Q: What happens if I try to close a session that is already terminated?
A: The API will typically return a success response or a benign error indicating the session no longer exists. Always check the response code and message for confirmation.

Q: Is there a rate limit for the CloseSession API?
A: Yes, like all Alibaba Cloud APIs, it is subject to default rate limits. If you encounter 429 errors, implement exponential backoff or contact support to adjust quotas.

Q: Can I close sessions created by other users?
A: Only if your API key has sufficient permissions (e.g., administrator role in the workspace). Session operations are governed by RAM policies and workspace ownership rules.

Q: Which endpoint should I use—aliyun.com or alibabacloud.com?
A: Use `api.aliyun.com` for deployments in mainland China, and `api.alibabacloud.com` for international (outside China) deployments. Choose based on where your PAI instance is hosted.