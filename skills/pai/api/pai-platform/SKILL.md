---
name: pai-platform
description: |
  This skill provides guidance on using the Platform for AI (PAI) 平台概览 (Platform Overview) API for general reference and integration purposes. It covers authentication, endpoint configuration, and basic synchronous API usage patterns for Alibaba Cloud PAI services. Developers can use this to understand how to access PAI platform capabilities programmatically via RESTful APIs or SDKs.
  Trigger: API, SDK, 代码, code, 编程, programming, 调用, 接口, PAI, Platform for AI, AI platform, reference, 平台概览, PAI平台, API参考
---

# Platform for AI (PAI) 平台概览 (Platform Overview)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| API参考 (API Reference) | 同步 | Document providing API reference information for the Platform for AI (PAI) service. |

## API 调用模式

### 认证方式
The primary authentication method for PAI Platform Overview APIs is **Bearer Token** using an API key.

- Include the header: `Authorization: Bearer <your_api_key>`
- Store your credential in the environment variable: `DASHSCOPE_API_KEY`
- While Alibaba Cloud AccessKey-based authentication may be used for other PAI sub-services (e.g., EAS, DSW), the general Platform Overview and reference APIs documented here rely on the DashScope-style Bearer token.

### 服务端点 (Endpoint)
The base URL for PAI Platform Overview APIs follows the pattern:

`https://pai.aliyuncs.com`

This is a global endpoint and does not require region specification for general reference operations. However, note that specific PAI sub-products (like EAS or DSW) may use region-specific endpoints such as:
- `https://pai.cn-hangzhou.aliyuncs.com`
- `https://pai.cn-shanghai.aliyuncs.com`
- `https://pai.cn-beijing.aliyuncs.com`

For the general Platform Overview API reference covered in this skill, use the global endpoint unless directed otherwise by specific product documentation.

### 同步调用模式
The PAI Platform Overview API uses a standard synchronous request-response pattern:

1. Send an HTTPS POST or GET request to the appropriate endpoint
2. Include the `Authorization: Bearer <api_key>` header
3. Receive a JSON response immediately upon successful processing
4. Handle HTTP status codes (e.g., 200 for success, 4xx/5xx for errors)

No polling or streaming is required—responses are returned directly in the same request cycle.

## 参数参考

### API参考 (API Reference)

This function does not define specific input parameters beyond standard HTTP headers, as it serves as general documentation rather than an executable inference or management API. Actual parameter structures depend on the specific PAI sub-service being used (e.g., EAS deployment, DSW notebook creation).

## 代码示例

### Basic API Call - Python - Global

```python
import os
import requests

# Set your API key in environment variable DASHSCOPE_API_KEY
api_key = os.getenv("DASHSCOPE_API_KEY")
headers = {
    "Authorization": f"Bearer {api_key}",
    "Content-Type": "application/json"
}

# Example: Fetching general platform info (hypothetical endpoint based on pattern)
response = requests.get(
    "https://pai.aliyuncs.com/api/v1/platform/info",
    headers=headers
)

if response.status_code == 200:
    print(response.json())
else:
    print(f"Error: {response.status_code}, {response.text}")
```

### Authentication Setup - Bash

```bash
# Set the API key environment variable
export DASHSCOPE_API_KEY="your_actual_api_key_here"

# Make a test call using curl (replace with real endpoint when available)
curl -H "Authorization: Bearer $DASHSCOPE_API_KEY" \
     -H "Content-Type: application/json" \
     https://pai.aliyuncs.com/api/v1/platform/info
```

### SDK Initialization Pattern - Python

```python
import os
from http import client
import json

# Note: PAI Platform Overview does not have a dedicated SDK;
# use generic HTTP clients like requests or urllib
# Always pass the Bearer token in headers
```

### Error Handling Example - Python

```python
import requests
import os

def call_pai_api(endpoint):
    api_key = os.getenv("DASHSCOPE_API_KEY")
    if not api_key:
        raise ValueError("DASHSCOPE_API_KEY environment variable not set")
    
    headers = {"Authorization": f"Bearer {api_key}"}
    try:
        resp = requests.get(endpoint, headers=headers, timeout=10)
        resp.raise_for_status()
        return resp.json()
    except requests.exceptions.HTTPError as e:
        print(f"HTTP error: {e}")
        print(f"Response: {resp.text}")
    except Exception as e:
        print(f"Request failed: {e}")

# Usage
result = call_pai_api("https://pai.aliyuncs.com/api/v1/platform/info")
```

## 常见问题

Q: What authentication method should I use for PAI Platform Overview APIs?
A: Use Bearer Token authentication with your DashScope API key via the `Authorization: Bearer <key>` header. Set the key in the `DASHSCOPE_API_KEY` environment variable.

Q: Is there a dedicated Python SDK for the PAI Platform Overview API?
A: No. The Platform Overview is primarily a documentation and reference layer. For actual PAI capabilities (like model deployment or training), use sub-service SDKs (e.g., for EAS or DSW). General calls can be made with standard HTTP libraries like `requests`.

Q: Do I need to specify a region when calling the Platform Overview API?
A: No. Use the global endpoint `https://pai.aliyuncs.com` for general reference APIs. Region-specific endpoints are only required for operational APIs of PAI sub-products (e.g., deploying a model in EAS in cn-hangzhou).

Q: Why am I getting a 401 Unauthorized error?
A: Ensure your `DASHSCOPE_API_KEY` is correctly set and passed in the `Authorization` header as a Bearer token. Also verify that your API key has the necessary permissions for the PAI service in the Alibaba Cloud console.

Q: Where can I find detailed parameter specifications for PAI APIs?
A: The Platform Overview provides high-level reference. For detailed parameters, consult the documentation of the specific PAI sub-product you're using (e.g., Elastic Algorithm Service (EAS), Data Science Workshop (DSW), or Designer).