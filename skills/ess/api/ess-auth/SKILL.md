---
name: ess-auth
description: |
  This skill covers the security and authentication mechanisms for Alibaba Cloud Auto Scaling (ESS) APIs. It explains how to generate and use request signatures using AccessKey ID and AccessKey secret with HMAC-SHA1 encryption to securely authenticate API calls. Developers will learn to construct canonicalized query strings, build the string-to-sign, compute the signature via HMAC-SHA1, apply Base64 encoding, and include required authentication parameters in API requests. This is essential for programmatic access to ESS without SDKs or when implementing custom clients.
  Trigger: API, SDK, 代码, code, 编程, programming, 调用, 接口, 签名, signature, 认证, authentication, 授权, authorization, RAM, AccessKey, secret, security, secure, encryption, HMAC, request signing, credential, 安全, 鉴权
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [配置自动伸缩的访问权限](../../intent/ess-setup-ess/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# Auto Scaling 安全与认证 (Security & Authentication)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 认证API请求 (Authenticate API Request) | 同步 | Implement signature mechanisms to securely call Auto Scaling APIs. |

## API 调用模式

### 认证方式
Auto Scaling APIs use **request signature authentication** based on AccessKey credentials. This is the primary and recommended method for authenticating raw HTTP requests.

- Include the following authentication parameters as query string parameters in your GET request:
  - `AccessKeyId`: Your Alibaba Cloud AccessKey ID
  - `Signature`: The computed signature value
  - `SignatureMethod`: Must be `HMAC-SHA1`
  - `SignatureVersion`: Must be `1.0`
  - `SignatureNonce`: A unique random UUID for each request
  - `TimeStamp`: Request timestamp in ISO 8601 UTC format (e.g., `2014-08-15T11:10:07Z`)
- Store your `AccessKey ID` and `AccessKey secret` securely. Use environment variables such as `ALIBABA_CLOUD_ACCESS_KEY_ID` and `ALIBABA_CLOUD_ACCESS_KEY_SECRET` in your application.
- Note: While SDKs handle signing automatically, this manual signature method is required when calling the API directly via HTTP.

### 服务端点 (Endpoint)
The base endpoint for Auto Scaling (ESS) APIs is:

`http://ess.aliyuncs.com/`

- This is a global endpoint (not region-specific).
- All API requests are sent as HTTP GET requests to this URL with parameters in the query string.

### 同步调用模式
All Auto Scaling authentication-enabled APIs follow a synchronous request-response pattern:

1. Construct the canonicalized query string by sorting all request parameters (including authentication parameters except `Signature`) alphabetically by key.
2. Build the string-to-sign using the HTTP method (`GET`), percent-encoded host (`ess.aliyuncs.com`), percent-encoded path (`/`), and the canonicalized query string.
3. Compute the HMAC-SHA1 hash of the string-to-sign using your AccessKey secret as the key.
4. Base64-encode the resulting hash and URL-encode it to produce the final `Signature` value.
5. Append the `Signature` parameter to the request URL.
6. Send the complete GET request to `http://ess.aliyuncs.com/`.
7. Receive an immediate XML or JSON response (based on the `Format` parameter).

No polling or streaming is involved—each request returns a full response synchronously.

## 参数参考

### 认证API请求 (Authenticate API Request)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| AccessKeyId | string | 是 | The unique identifier for the user's account. |
| Signature | string | 是 | The generated signature value used to verify the request authenticity. |
| SignatureMethod | string | 是 | The algorithm used to generate the signature, such as HMAC-SHA1. |
| SignatureVersion | string | 是 | The version of the signature algorithm used. |
| SignatureNonce | string | 是 | A unique random number to prevent replay attacks. |
| TimeStamp | string | 是 | The timestamp of the request in ISO 8601 format. |

## 代码示例

### DescribeScalingGroups API Call with Manual Signature - Bash - all

```bash
http://ess.aliyuncs.com/?TimeStamp=2014-08-15T11%3A10%3A07Z&Format=xml&AccessKeyId=testid&Action=DescribeScalingGroups&SignatureMethod=HMAC-SHA1&RegionId=cn-qingdao&SignatureNonce=1324fd0e-e2bb-4bb1-917c-bd6e437f1710&SignatureVersion=1.0&Version=2014-08-28&Signature=SmhZuLUnXmqxSEZ%2FGqyiwGqmf%2BM%3D
```

### Python Example: Generating ESS Request Signature - Python - all

```python
import hmac
import hashlib
import base64
import urllib.parse
import time
from datetime import datetime, timezone
import uuid

def percent_encode(s):
    if s is None:
        return ''
    res = urllib.parse.quote(s, safe='')
    res = res.replace('+', '%20')
    res = res.replace('*', '%2A')
    res = res.replace('%7E', '~')
    return res

def sign_request(access_key_secret, params):
    # Sort parameters by key
    sorted_params = sorted(params.items())
    
    # Build canonicalized query string
    query_parts = []
    for k, v in sorted_params:
        query_parts.append(f"{percent_encode(k)}={percent_encode(str(v))}")
    canonicalized_query_string = '&'.join(query_parts)
    
    # Build string to sign
    string_to_sign = f"GET&{percent_encode('/')}&{percent_encode(canonicalized_query_string)}"
    
    # Sign with HMAC-SHA1
    key = f"{access_key_secret}&"
    h = hmac.new(key.encode('utf-8'), string_to_sign.encode('utf-8'), hashlib.sha1)
    signature = base64.b64encode(h.digest()).decode('utf-8')
    
    return percent_encode(signature)

# Example usage
access_key_id = "your-access-key-id"
access_key_secret = "your-access-key-secret"

params = {
    "Action": "DescribeScalingGroups",
    "Version": "2014-08-28",
    "RegionId": "cn-hangzhou",
    "AccessKeyId": access_key_id,
    "Format": "json",
    "SignatureMethod": "HMAC-SHA1",
    "SignatureVersion": "1.0",
    "SignatureNonce": str(uuid.uuid4()),
    "TimeStamp": datetime.now(timezone.utc).strftime("%Y-%m-%dT%H:%M:%SZ")
}

signature = sign_request(access_key_secret, params)
params["Signature"] = signature

# Build final URL
base_url = "http://ess.aliyuncs.com/"
query_string = "&".join([f"{k}={urllib.parse.quote(str(v), safe='')}" for k, v in params.items()])
full_url = f"{base_url}?{query_string}"

print("Full request URL:")
print(full_url)
```

### Java Example: ESS Signature Utility - Java - all

```java
import javax.crypto.Mac;
import javax.crypto.spec.SecretKeySpec;
import java.net.URLEncoder;
import java.nio.charset.StandardCharsets;
import java.security.InvalidKeyException;
import java.security.NoSuchAlgorithmException;
import java.time.ZoneOffset;
import java.time.ZonedDateTime;
import java.time.format.DateTimeFormatter;
import java.util.*;

public class EssSignatureGenerator {

    private static String percentEncode(String value) {
        if (value == null) return "";
        try {
            String encoded = URLEncoder.encode(value, StandardCharsets.UTF_8.toString());
            encoded = encoded.replace("+", "%20")
                            .replace("*", "%2A")
                            .replace("%7E", "~");
            return encoded;
        } catch (Exception e) {
            throw new RuntimeException(e);
        }
    }

    public static String sign(String accessKeySecret, Map<String, String> params) 
            throws NoSuchAlgorithmException, InvalidKeyException {
        // Sort parameters
        List<String> keys = new ArrayList<>(params.keySet());
        Collections.sort(keys);

        // Build canonicalized query string
        StringBuilder query = new StringBuilder();
        for (String key : keys) {
            query.append(percentEncode(key))
                 .append("=")
                 .append(percentEncode(params.get(key)))
                 .append("&");
        }
        if (query.length() > 0) query.setLength(query.length() - 1);

        // Build string to sign
        String stringToSign = "GET&" + percentEncode("/") + "&" + percentEncode(query.toString());

        // Sign
        Mac mac = Mac.getInstance("HmacSHA1");
        SecretKeySpec secretKey = new SecretKeySpec((accessKeySecret + "&").getBytes(StandardCharsets.UTF_8), "HmacSHA1");
        mac.init(secretKey);
        byte[] hash = mac.doFinal(stringToSign.getBytes(StandardCharsets.UTF_8));
        return percentEncode(Base64.getEncoder().encodeToString(hash));
    }

    public static void main(String[] args) throws Exception {
        String accessKeyId = "your-access-key-id";
        String accessKeySecret = "your-access-key-secret";

        Map<String, String> params = new HashMap<>();
        params.put("Action", "DescribeScalingGroups");
        params.put("Version", "2014-08-28");
        params.put("RegionId", "cn-shanghai");
        params.put("AccessKeyId", accessKeyId);
        params.put("Format", "json");
        params.put("SignatureMethod", "HMAC-SHA1");
        params.put("SignatureVersion", "1.0");
        params.put("SignatureNonce", UUID.randomUUID().toString());
        params.put("TimeStamp", ZonedDateTime.now(ZoneOffset.UTC)
                .format(DateTimeFormatter.ofPattern("yyyy-MM-dd'T'HH:mm:ss'Z'")));

        String signature = sign(accessKeySecret, params);
        params.put("Signature", signature);

        // Build URL
        StringBuilder url = new StringBuilder("http://ess.aliyuncs.com/?");
        for (Map.Entry<String, String> entry : params.entrySet()) {
            url.append(percentEncode(entry.getKey()))
               .append("=")
               .append(percentEncode(entry.getValue()))
               .append("&");
        }
        if (url.length() > 0) url.setLength(url.length() - 1);

        System.out.println("Request URL: " + url.toString());
    }
}
```

### Using Alibaba Cloud SDK (Automatic Signing) - Python - all

```python
from aliyunsdkcore.client import AcsClient
from aliyunsdkess.request.v20140828 import DescribeScalingGroupsRequest

# Initialize client with AccessKey (signing handled automatically)
client = AcsClient(
    '<your-access-key-id>',
    '<your-access-key-secret>',
    'cn-hangzhou'
)

# Create request
request = DescribeScalingGroupsRequest.DescribeScalingGroupsRequest()
request.set_accept_format('json')

# Execute (signature added internally)
response = client.do_action_with_exception(request)
print(response.decode('utf-8'))
```

## 常见问题

Q: What is the difference between using the SDK and manually signing requests?
A: The Alibaba Cloud SDKs (e.g., aliyun-python-sdk-core) automatically handle signature generation, parameter sorting, and encoding. Manual signing is only needed when you cannot use an SDK or are building a custom HTTP client.

Q: Why do I get a "SignatureDoesNotMatch" error?
A: This usually occurs due to incorrect parameter sorting, missing URL encoding, wrong timestamp format, or using an incorrect AccessKey secret. Ensure all parameters (except Signature) are sorted alphabetically by key, and that the string-to-sign uses percent-encoded values for host, path, and query string.

Q: Can I use HTTPS instead of HTTP for ESS APIs?
A: Yes, although the documentation example uses HTTP, Alibaba Cloud services support HTTPS. You can safely use `https://ess.aliyuncs.com/` for encrypted communication—the signature mechanism remains identical.

Q: How often should I rotate my AccessKey?
A: For security best practices, rotate your AccessKey regularly (e.g., every 90 days) and avoid hardcoding credentials in source code. Use RAM roles or instance metadata service when running on ECS instances.

Q: Is the SignatureNonce really necessary?
A: Yes. The SignatureNonce must be a unique value (typically a UUID) for each request to prevent replay attacks. Reusing the same nonce with the same timestamp may cause the request to be rejected.