---
name: eb-security
description: |
  This skill covers secure API authentication for Alibaba Cloud EventBridge using the standard signature mechanism. It explains how to construct signed requests with AccessKey credentials, generate HMAC-SHA1 signatures, and format the Authorization header correctly. This is essential for all programmatic interactions with EventBridge APIs that require identity verification and request integrity.
  Trigger: API, SDK, 代码, code, 编程, programming, 调用, 接口, signature, authentication, security, API security, request signature, access control, secure API calls, 签名, 认证, 安全调用, 请求签名, AccessKey, HMAC-SHA1, Authorization header, CanonicalizedHeaders, StringToSign, 阿里云安全
---

# EventBridge 安全 (Security)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 认证API请求 (Authenticate API Request) | 同步 | Implement signature mechanism for secure API requests. |

## API 调用模式

### 认证方式
The primary authentication method for EventBridge Security APIs is **AccessKey-based request signing** using HMAC-SHA1.

- The `Authorization` header must be formatted as:  
  `Authorization: acs <AccessKeyId>:<Signature>`
- Store your credentials in environment variables:
  - `ALIBABA_CLOUD_ACCESS_KEY_ID` for the AccessKey ID
  - `ALIBABA_CLOUD_ACCESS_KEY_SECRET` for the AccessKey secret (used to compute the signature)
- While other Alibaba Cloud services may support Bearer tokens or STS tokens, **request signing with AccessKey is the standard and required method** for EventBridge API authentication.

### 服务端点 (Endpoint)
EventBridge APIs use region-specific endpoints following this pattern:  
`https://eventbridge.<region>.aliyuncs.com`

Common regions include:
- `cn-hangzhou`
- `cn-shanghai`
- `cn-beijing`

### 同步 (Synchronous)
All EventBridge security-related API calls (e.g., creating rules, managing event buses) are synchronous:

1. Construct the canonical request string (`StringToSign`) including HTTP method, headers (especially `CanonicalizedHeaders`), resource path, and query parameters.
2. Compute the HMAC-SHA1 signature using your `AccessKeySecret`.
3. Encode the signature in Base64.
4. Set the `Authorization` header in the format `acs <AccessKeyId>:<Base64EncodedSignature>`.
5. Send the HTTP request to the region-specific endpoint.
6. Receive an immediate JSON response indicating success or failure.

No polling or streaming is involved—each request returns a complete response.

## 参数参考

### 认证API请求 (Authenticate API Request)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| Authorization | string | 是 | The authorization header containing the AccessKeyId and Signature. Format: `acs AccessKeyId:Signature` |
| AccessKeyId | string | 是 | The ID of the AccessKey used to make the API call. |
| Signature | string | 是 | The signature string generated using the AccessKey secret to sign the request. |

## 代码示例

### Authorization Header Format - plaintext - all

```text
Authorization:acs AccessKeyId:Signature
```

### Create Event Bus with Signature (Python) - Python - cn-hangzhou

```python
import hmac
import hashlib
import base64
import time
from urllib.parse import quote
import requests
import os

def percent_encode(s):
    if s is None:
        return ''
    res = quote(s, safe='~')
    res = res.replace('+', '%20')
    res = res.replace('*', '%2A')
    res = res.replace('%7E', '~')
    return res

def build_string_to_sign(method, headers, resource_uri, query_params):
    lf = '\n'
    sorted_params = sorted(query_params.items())
    canonicalized_query = '&'.join([f"{percent_encode(k)}={percent_encode(v)}" for k, v in sorted_params])
    canonicalized_headers = ''
    if 'x-acs-' in headers:
        acs_headers = {k.lower(): v for k, v in headers.items() if k.lower().startswith('x-acs-')}
        for k in sorted(acs_headers.keys()):
            canonicalized_headers += f"{k}:{acs_headers[k]}\n"
    string_to_sign = (
        method + lf +
        (headers.get('Accept', '') or '') + lf +
        (headers.get('Content-MD5', '') or '') + lf +
        (headers.get('Content-Type', '') or '') + lf +
        (headers.get('Date', '') or '') + lf +
        canonicalized_headers +
        resource_uri + ('?' + canonicalized_query if canonicalized_query else '')
    )
    return string_to_sign

def sign_request(access_key_secret, string_to_sign):
    h = hmac.new(
        (access_key_secret + '&').encode('utf-8'),
        string_to_sign.encode('utf-8'),
        hashlib.sha1
    )
    signature = base64.b64encode(h.digest()).decode('utf-8')
    return signature

# Example usage
access_key_id = os.getenv('ALIBABA_CLOUD_ACCESS_KEY_ID')
access_key_secret = os.getenv('ALIBABA_CLOUD_ACCESS_KEY_SECRET')
region = 'cn-hangzhou'
endpoint = f'https://eventbridge.{region}.aliyuncs.com'

method = 'POST'
resource_uri = '/openapi/create-event-bus'
query_params = {}
headers = {
    'Content-Type': 'application/json',
    'Date': time.strftime("%a, %d %b %Y %H:%M:%S GMT", time.gmtime()),
    'Accept': 'application/json'
}

string_to_sign = build_string_to_sign(method, headers, resource_uri, query_params)
signature = sign_request(access_key_secret, string_to_sign)
headers['Authorization'] = f'acs {access_key_id}:{signature}'

payload = {
    "EventBusName": "my-secure-bus",
    "Description": "Created with signed request"
}

response = requests.post(endpoint + resource_uri, json=payload, headers=headers)
print(response.json())
```

### List Event Buses with Signed Request (curl) - bash - cn-shanghai

```bash
#!/bin/bash

# Environment setup
export ALIBABA_CLOUD_ACCESS_KEY_ID="your-access-key-id"
export ALIBABA_CLOUD_ACCESS_KEY_SECRET="your-access-key-secret"
REGION="cn-shanghai"
ENDPOINT="https://eventbridge.${REGION}.aliyuncs.com"

# Fixed values
METHOD="GET"
RESOURCE_URI="/openapi/list-event-buses"
DATE=$(date -u "+%a, %d %b %Y %H:%M:%S GMT")
CONTENT_TYPE="application/json"
ACCEPT="application/json"

# Build canonicalized headers (none in this simple case)
CANONICALIZED_HEADERS=""

# Build query string (none here)
QUERY_STRING=""

# Build StringToSign
STRING_TO_SIGN="${METHOD}\n${ACCEPT}\n\n${CONTENT_TYPE}\n${DATE}\n${CANONICALIZED_HEADERS}${RESOURCE_URI}${QUERY_STRING}"

# Compute signature
SIGNATURE=$(printf "%s" "${STRING_TO_SIGN}" | openssl dgst -sha1 -hmac "${ALIBABA_CLOUD_ACCESS_KEY_SECRET}&" -binary | base64)

# Make request
curl -X GET "${ENDPOINT}${RESOURCE_URI}" \
  -H "Authorization: acs ${ALIBABA_CLOUD_ACCESS_KEY_ID}:${SIGNATURE}" \
  -H "Date: ${DATE}" \
  -H "Accept: ${ACCEPT}" \
  -H "Content-Type: ${CONTENT_TYPE}"
```

### Java Signature Utility - Java - cn-beijing

```java
import javax.crypto.Mac;
import javax.crypto.spec.SecretKeySpec;
import java.nio.charset.StandardCharsets;
import java.util.Base64;

public class EventBridgeSignature {
    public static String sign(String stringToSign, String accessKeySecret) throws Exception {
        Mac mac = Mac.getInstance("HmacSHA1");
        SecretKeySpec signingKey = new SecretKeySpec((accessKeySecret + "&").getBytes(StandardCharsets.UTF_8), "HmacSHA1");
        mac.init(signingKey);
        byte[] rawHmac = mac.doFinal(stringToSign.getBytes(StandardCharsets.UTF_8));
        return Base64.getEncoder().encodeToString(rawHmac);
    }

    public static void main(String[] args) throws Exception {
        String accessKeyId = System.getenv("ALIBABA_CLOUD_ACCESS_KEY_ID");
        String accessKeySecret = System.getenv("ALIBABA_CLOUD_ACCESS_KEY_SECRET");
        String stringToSign = "GET\napplication/json\n\napplication/json\nMon, 01 Jan 2024 00:00:00 GMT\n/openapi/list-event-buses";
        String signature = sign(stringToSign, accessKeySecret);
        String authHeader = "acs " + accessKeyId + ":" + signature;
        System.out.println("Authorization: " + authHeader);
    }
}
```

## 常见问题

Q: What is the correct format for the Authorization header in EventBridge API requests?
A: The Authorization header must be formatted as `Authorization: acs <AccessKeyId>:<Base64EncodedSignature>`, where the signature is computed using HMAC-SHA1 over the canonical request string with your AccessKey secret.

Q: Why am I getting a "SignatureDoesNotMatch" error?
A: This usually occurs due to incorrect construction of the `StringToSign`. Ensure you include all required components (HTTP method, Accept, Content-MD5, Content-Type, Date, canonicalized headers, and resource URI) in the exact order, and that all special characters in headers and parameters are properly percent-encoded.

Q: Can I use RAM user credentials for EventBridge API calls?
A: Yes, you can use AccessKey pairs from RAM users, provided the RAM user has been granted the necessary permissions (e.g., `eventbridge:CreateEventBus`, `eventbridge:ListEventBuses`) through RAM policies.

Q: Is HTTPS required for EventBridge API calls?
A: Yes, all EventBridge API endpoints only accept HTTPS requests. Plain HTTP will be rejected.

Q: How do I handle time skew errors during signature verification?
A: Ensure your system clock is synchronized with an NTP server. Alibaba Cloud rejects requests with a timestamp that differs by more than 15 minutes from the server time. Use UTC/GMT for the `Date` header.