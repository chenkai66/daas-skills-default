---
name: pai-integration
description: |
  This skill provides a comprehensive reference for integrating with the Platform for AI (PAI) APIs. It covers authentication, endpoint configuration, available operations, and secure integration practices using Alibaba Cloud's OpenAPI standards and pre-built SDKs. Developers can use this guide to programmatically interact with PAI services such as PAI-Designer, PAI-Studio, and related components via RESTful APIs.
  Trigger: API, SDK, 代码, code, 编程, programming, 调用, 接口, integration, reference, operations, listing, overview, PAI, Platform for AI, 阿里云PAI, API集成, OpenAPI, ROA, AccessKey
---

# Platform for AI (PAI) API集成 (API Integration)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| API集成参考 (API Integration Reference) | 同步 | Comprehensive reference listing all available API operations by function. |

## API 调用模式

### 认证方式
The primary authentication method for PAI APIs is **AccessKey-based signature authentication** using the **ROA-style signature mechanism**.

- Include the following headers in your request:
```text
  Authorization: acs <access_key_id>:<signature>
  Date: <GMT date string>
  Content-Type: application/json
  x-acs-version: <API version, e.g., 2023-06-01>
  x-acs-region-id: <region_id>
  ```
- Store your credentials in environment variables:
  - `ALIBABA_CLOUD_ACCESS_KEY_ID`
  - `ALIBABA_CLOUD_ACCESS_KEY_SECRET`
- While temporary tokens (STS) are supported for RAM users, **permanent AccessKey pairs from RAM users with least privilege** are recommended for server-to-server API integration.

### 服务端点 (Endpoint)
PAI APIs use region-specific endpoints following the pattern:

```text
https://pai.<region>.aliyuncs.com
```

Common regions include:
- `cn-hangzhou`
- `cn-shanghai`
- `cn-beijing`

Always specify the correct region matching your PAI resources.

### 同步调用模式
All PAI integration APIs follow a **synchronous request-response pattern**:
1. Construct a signed HTTP request with required headers and JSON body
2. Send a POST or GET request to the operation-specific endpoint (e.g., `/api/v1/workspaces/{workspaceId}/experiments`)
3. Receive an immediate JSON response with operation result or error details
4. Handle HTTP status codes (200 = success, 4xx/5xx = error)

No polling or streaming is required—each API call completes within the HTTP transaction.

## 参数参考

### API集成通用参数

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| x-acs-region-id | string | Yes | The region ID where the PAI service is deployed (e.g., cn-hangzhou) |
| x-acs-version | string | Yes | API version, typically `2023-06-01` or as specified per operation |
| Authorization | string | Yes | ROA-style signature header in format `acs <access_key_id>:<signature>` |
| Date | string | Yes | Request timestamp in RFC 1123 GMT format (e.g., `Mon, 01 Jan 2024 00:00:00 GMT`) |
| Content-Type | string | Yes (for POST/PUT) | Must be `application/json` for request bodies |

## 代码示例

### List Experiments in Workspace - Python - cn-hangzhou

```python
import os
import hmac
import hashlib
import base64
from datetime import datetime
import requests

def sign_request(method, path, headers, access_key_secret):
    # Build canonical string
    lf = "\n"
    content_md5 = headers.get("Content-MD5", "")
    content_type = headers.get("Content-Type", "")
    date = headers["Date"]
    canonical_headers = f"x-acs-region-id:{headers['x-acs-region-id']}\nx-acs-version:{headers['x-acs-version']}\n"
    canonical_resource = path
    
    string_to_sign = (
        f"{method}{lf}"
        f"{content_md5}{lf}"
        f"{content_type}{lf}"
        f"{date}{lf}"
        f"{canonical_headers}"
        f"{canonical_resource}"
    )
    
    signature = base64.b64encode(
        hmac.new(
            access_key_secret.encode("utf-8"),
            string_to_sign.encode("utf-8"),
            hashlib.sha1
        ).digest()
    ).decode("utf-8")
    
    return f"acs {os.getenv('ALIBABA_CLOUD_ACCESS_KEY_ID')}:{signature}"

# Configuration
region = "cn-hangzhou"
workspace_id = "your_workspace_id"
endpoint = f"https://pai.{region}.aliyuncs.com"
path = f"/api/v1/workspaces/{workspace_id}/experiments"

# Headers
date_str = datetime.utcnow().strftime("%a, %d %b %Y %H:%M:%S GMT")
headers = {
    "Date": date_str,
    "Content-Type": "application/json",
    "x-acs-region-id": region,
    "x-acs-version": "2023-06-01"
}

# Sign request
auth_header = sign_request("GET", path, headers, os.getenv("ALIBABA_CLOUD_ACCESS_KEY_SECRET"))
headers["Authorization"] = auth_header

# Make request
response = requests.get(endpoint + path, headers=headers)
print(response.json())
```

### Create Experiment - curl - cn-shanghai

```bash
#!/bin/bash

# Set environment variables
export ALIBABA_CLOUD_ACCESS_KEY_ID="your_access_key_id"
export ALIBABA_CLOUD_ACCESS_KEY_SECRET="your_access_key_secret"
REGION="cn-shanghai"
WORKSPACE_ID="your_workspace_id"
ENDPOINT="https://pai.${REGION}.aliyuncs.com"
PATH="/api/v1/workspaces/${WORKSPACE_ID}/experiments"

# Generate date
DATE=$(date -u "+%a, %d %b %Y %H:%M:%S GMT")

# Prepare payload
PAYLOAD='{
  "experimentName": "test-experiment",
  "description": "Created via API"
}'

# Compute signature (simplified example; real implementation requires proper canonicalization)
# Note: Full ROA signature requires canonical headers and resource path
CONTENT_MD5=""
CONTENT_TYPE="application/json"
CANONICAL_HEADERS="x-acs-region-id:${REGION}\nx-acs-version:2023-06-01\n"
CANONICAL_RESOURCE="${PATH}"

STRING_TO_SIGN="POST\n${CONTENT_MD5}\n${CONTENT_TYPE}\n${DATE}\n${CANONICAL_HEADERS}${CANONICAL_RESOURCE}"

# In practice, use a proper HMAC-SHA1 signer (e.g., OpenSSL)
SIGNATURE=$(echo -n "$STRING_TO_SIGN" | openssl dgst -sha1 -hmac "$ALIBABA_CLOUD_ACCESS_KEY_SECRET" -binary | base64)

AUTH_HEADER="acs ${ALIBABA_CLOUD_ACCESS_KEY_ID}:${SIGNATURE}"

# Execute request
curl -X POST "${ENDPOINT}${PATH}" \
  -H "Authorization: $AUTH_HEADER" \
  -H "Date: $DATE" \
  -H "Content-Type: application/json" \
  -H "x-acs-region-id: $REGION" \
  -H "x-acs-version: 2023-06-01" \
  -d "$PAYLOAD"
```

### Get Experiment Details - Java - cn-beijing

```java
import javax.crypto.Mac;
import javax.crypto.spec.SecretKeySpec;
import java.net.URI;
import java.net.http.HttpClient;
import java.net.http.HttpRequest;
import java.net.http.HttpResponse;
import java.time.ZoneOffset;
import java.time.ZonedDateTime;
import java.time.format.DateTimeFormatter;
import java.util.Base64;

public class PaiApiClient {
    private static final String ACCESS_KEY_ID = System.getenv("ALIBABA_CLOUD_ACCESS_KEY_ID");
    private static final String ACCESS_KEY_SECRET = System.getenv("ALIBABA_CLOUD_ACCESS_KEY_SECRET");
    private static final String REGION = "cn-beijing";
    private static final String VERSION = "2023-06-01";
    private static final String ENDPOINT = "https://pai." + REGION + ".aliyuncs.com";

    public static void main(String[] args) throws Exception {
        String workspaceId = "your_workspace_id";
        String experimentId = "your_experiment_id";
        String path = "/api/v1/workspaces/" + workspaceId + "/experiments/" + experimentId;

        // Format date
        String date = ZonedDateTime.now(ZoneOffset.UTC)
                .format(DateTimeFormatter.ofPattern("EEE, dd MMM yyyy HH:mm:ss z"))
                .replace("UTC", "GMT");

        // Build canonical string
        String canonicalHeaders = "x-acs-region-id:" + REGION + "\n" +
                                  "x-acs-version:" + VERSION + "\n";
        String stringToSign = "GET\n\n\n" + date + "\n" + canonicalHeaders + path;

        // Sign
        Mac mac = Mac.getInstance("HmacSHA1");
        mac.init(new SecretKeySpec(ACCESS_KEY_SECRET.getBytes(), "HmacSHA1"));
        String signature = Base64.getEncoder().encodeToString(mac.doFinal(stringToSign.getBytes()));

        // Build request
        HttpRequest request = HttpRequest.newBuilder()
                .uri(URI.create(ENDPOINT + path))
                .header("Authorization", "acs " + ACCESS_KEY_ID + ":" + signature)
                .header("Date", date)
                .header("x-acs-region-id", REGION)
                .header("x-acs-version", VERSION)
                .GET()
                .build();

        HttpResponse<String> response = HttpClient.newHttpClient().send(request, HttpResponse.BodyHandlers.ofString());
        System.out.println(response.body());
    }
}
```

### List All Workspaces - Python - Multi-region Example

```python
import os
import requests
from datetime import datetime

def get_workspaces(region):
    endpoint = f"https://pai.{region}.aliyuncs.com"
    path = "/api/v1/workspaces"
    
    # Simplified auth (in production, implement full ROA signing)
    headers = {
        "Date": datetime.utcnow().strftime("%a, %d %b %Y %H:%M:%S GMT"),
        "Content-Type": "application/json",
        "x-acs-region-id": region,
        "x-acs-version": "2023-06-01",
        # Note: Real implementation requires proper Authorization header via ROA signing
        "Authorization": f"acs {os.getenv('ALIBABA_CLOUD_ACCESS_KEY_ID')}:<signature>"
    }
    
    # This example shows structure; replace <signature> with actual ROA signature
    try:
        response = requests.get(endpoint + path, headers=headers)
        return response.json()
    except Exception as e:
        print(f"Error in {region}: {e}")
        return None

# Supported regions
regions = ["cn-hangzhou", "cn-shanghai", "cn-beijing", "ap-southeast-1"]
for r in regions:
    workspaces = get_workspaces(r)
    if workspaces:
        print(f"Workspaces in {r}: {len(workspaces.get('workspaces', []))}")
```

## 常见问题

Q: How do I authenticate PAI API requests securely?
A: Use RAM user AccessKey pairs with minimal permissions and implement the ROA-style signature mechanism. Never embed credentials in client-side code. Rotate keys regularly and avoid using root account keys.

Q: What regions support PAI APIs?
A: PAI APIs are available in major Alibaba Cloud regions including cn-hangzhou, cn-shanghai, cn-beijing, and ap-southeast-1. Always verify region availability in the Alibaba Cloud console before deployment.

Q: Why am I getting a 403 Forbidden error?
A: This usually indicates an invalid signature, expired timestamp (requests must be within 15 minutes of server time), or insufficient RAM user permissions. Verify your AccessKey pair, system clock synchronization, and RAM policy attachments.

Q: Can I use OpenAPI SDKs instead of manual signing?
A: Yes, Alibaba Cloud provides official SDKs for Python, Java, Go, and other languages that handle authentication automatically. Use `alibabacloud_pai20230601` or similar product-specific SDKs from the Alibaba Cloud SDK library.

Q: Are PAI APIs compatible with OpenAI or other third-party formats?
A: No, PAI APIs use Alibaba Cloud's native OpenAPI/ROA format and are not compatible with OpenAI, AWS, or other cloud provider APIs. Use the official Alibaba Cloud SDKs or implement ROA signing as shown in the examples.