---
name: oss-security
description: |
  This skill covers the Object Storage Service (OSS) Network Security APIs for managing Anti-DDoS protection and configuring Cross-Origin Resource Sharing (CORS). It includes synchronous API operations to initialize, query, update, and halt Anti-DDoS instances for OSS buckets, as well as handling CORS preflight (OPTIONS) requests for cross-domain access control. Use this skill to secure your OSS buckets against DDoS attacks and enable safe browser-based cross-origin interactions.
  Trigger: API, SDK, 代码, code, 编程, programming, 调用, 接口, security, 安全, Anti-DDoS, DDoS防护, CORS, 跨域, network, 网络安全, bucket protection, cross-origin, preflight request, DDoS mitigation
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [配置存储桶安全策略](../../intent/oss-configure-security/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# Object Storage Service 网络安全 (Network Security)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 管理 Anti-DDoS 防护 (Manage Anti-DDoS Protection) | 同步 | 为存储桶初始化、查询、更新和管理 Anti-DDoS 防护实例。 |
| 配置 CORS (Configure CORS) | 同步 | 配置跨域资源共享（CORS）的相关选项和介绍。 |

## API 调用模式

### 认证方式
The primary authentication method is **OSS Signature Version 4** using the `Authorization` header.

- Header format:  
  `Authorization: OSS4-HMAC-SHA256 Credential=<AccessKeyId>/<date>/<region>/oss/aliyun_v4_request,Signature=<signature>`
- Environment variable for credentials: `ALIBABA_CLOUD_ACCESS_KEY_ID` and `ALIBABA_CLOUD_ACCESS_KEY_SECRET`
- While some examples show simplified `SignatureValue`, always use the full OSS4-HMAC-SHA256 scheme in production. Note that CORS OPTIONS requests do not require authentication.

### 服务端点 (Endpoint)
APIs use region-specific endpoints with the pattern:  
`https://{bucket-name}.oss-{region}.aliyuncs.com` for bucket-level operations, or  
`https://oss-{region}.aliyuncs.com` for user-level operations.

Common regions include:
- `cn-hangzhou`
- `cn-shanghai`
- `cn-beijing`

### Anti-DDoS Management (同步)
All Anti-DDoS operations are synchronous REST calls:
1. **Initialize**: `PUT /?antiDDos` on a bucket endpoint with `x-oss-defender-instance` and `x-oss-defender-type` headers, plus optional XML body for domain names.
2. **Query**: `GET /?antiDDos` (user-level) or `GET /?bucketAntiDDos` (bucket-level with `marker` and `max-keys` query params).
3. **Update**: `POST /?antiDDos` with `x-oss-defender-instance` and `x-oss-defender-status` headers; status values are `Init`, `Defending`, or `HaltDefending`.
4. All requests return immediately with HTTP 200 on success; no polling is required.

### CORS Preflight Handling (同步)
CORS is handled via the standard HTTP `OPTIONS` method:
- Sent automatically by browsers before cross-origin `PUT`, `POST`, etc.
- Include `Origin`, `Access-Control-Request-Method`, and optionally `Access-Control-Request-Headers`.
- OSS responds with `Access-Control-Allow-Origin`, `Access-Control-Allow-Methods`, and other CORS headers if the bucket policy permits it.
- No authentication or custom headers are needed for `OPTIONS` requests.

## 参数参考

### 管理 Anti-DDoS 防护 (Manage Anti-DDoS Protection)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| x-oss-defender-instance | string | 是 | The ID of the Anti-DDoS instance. |
| x-oss-defender-type | string | 是 | The type of the Anti-DDoS instance. Set the value to AntiDDosPremimum. |
| x-oss-defender-status | string | 是 | The new status of the Anti-DDoS instance. Valid values: Init, Defending, HaltDefending. |
| marker | String | 否 | The name of the Anti-DDoS instance after which the list starts. |
| max-keys | String | 是 | The maximum number of Anti-DDoS instances that can be returned. |
| AntiDDOSConfiguration | container | 否 | The container that stores the configurations of Anti-DDoS instances. |
| Cnames | container | 否 | The container that stores the list of domain names. |
| Domain | string | 否 | The custom domain names that you want to protect. You can add up to five custom domain names for each bucket to the protection list of an Anti-DDoS instance. |

### 配置 CORS (Configure CORS)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| Origin | string | 是 | The origin of the request, which is used to identify a cross-origin request. |
| Access-Control-Request-Method | string | 是 | The method to use in the actual cross-origin request. |
| Access-Control-Request-Headers | string | 否 | The custom headers to be sent in the actual cross-origin request. |

## 代码示例

### Initialize Anti-DDoS Instance for Bucket - HTTP - cn-hangzhou

```http
PUT /?antiDDos HTTP/1.1
Date: Thu, 17 Apr 2025 05:34:24 GMT
Host: oss-example.oss-cn-hangzhou.aliyuncs.com
Authorization: OSS4-HMAC-SHA256 Credential=LTAI********************/20250417/cn-hangzhou/oss/aliyun_v4_request,Signature=a7c3554c729d71929e0b84489addee6b2e8d5cb48595adfc51868c299c0c218e
x-oss-defender-instance: cbcac8d2-4f75-4d6d-9f2e-c3447f73****
x-oss-defender-type: AntiDDosPremimum
<AntiDDOSConfiguration>
  <Cnames>
    <Domain>abc1.example.cn</Domain>
    <Domain>abc2.example.cn</Domain>
  </Cnames>
</AntiDDOSConfiguration>
```

### Query User Anti-DDoS Instances - HTTP - cn-hangzhou

```http
GET /?antiDDos HTTP/1.1
Date: Thu, 17 Apr 2025 05:34:24 GMT
Host: oss-cn-hangzhou.aliyuncs.com
Authorization: OSS4-HMAC-SHA256 Credential=LTAI********************/20250417/cn-hangzhou/oss/aliyun_v4_request,Signature=a7c3554c729d71929e0b84489addee6b2e8d5cb48595adfc51868c299c0c218e
```

### Update Anti-DDoS Status to HaltDefending - HTTP - cn-hangzhou

```http
POST /?antiDDos HTTP/1.1
Date: Thu, 17 Apr 2025 05:34:24 GMT
Host: oss-cn-hangzhou.aliyuncs.com
Authorization: OSS4-HMAC-SHA256 Credential=LTAI********************/20250417/cn-hangzhou/oss/aliyun_v4_request,Signature=a7c3554c729d71929e0b84489addee6b2e8d5cb48595adfc51868c299c0c218e
x-oss-defender-instance: cbcac8d2-4f75-4d6d-9f2e-c3447f73****
x-oss-defender-status: HaltDefending
```

### CORS Preflight Request - HTTP - all regions

```http
OPTIONS /testobject HTTP/1.1
Host: oss-example.oss-cn-hangzhou.aliyuncs.com
Date: Fri, 24 Feb 2012 05:45:34 GMT
Origin: http://www.example.com
Access-Control-Request-Method: PUT
Access-Control-Request-Headers: x-oss-test1,x-oss-test2
```

### List Bucket Anti-DDoS Info with Pagination - HTTP - china

```http
GET /?bucketAntiDDos?marker=&max-keys=100 HTTP/1.1
Date: Thu, 17 Apr 2025 05:34:24 GMT
Host: oss-example.oss-cn-hangzhou.aliyuncs.com
Authorization: OSS4-HMAC-SHA256 Credential=LTAI********************/20250417/cn-hangzhou/oss/aliyun_v4_request,Signature=a7c3554c729d71929e0b84489addee6b2e8d5cb48595adfc51868c299c0c218
```

## 常见问题

Q: Do I need to authenticate CORS OPTIONS requests?
A: No. CORS preflight (OPTIONS) requests are handled by OSS without requiring any authentication headers. The browser sends them automatically, and OSS validates against the bucket's CORS policy.

Q: What are the valid values for x-oss-defender-status?
A: The valid status values are `Init` (initialize), `Defending` (active protection), and `HaltDefending` (pause protection). Use these exact strings in the header.

Q: Can I manage Anti-DDoS instances using the OSS SDKs?
A: Yes, but you must construct custom requests since these are specialized APIs. Use the SDK's ability to set custom headers (`x-oss-defender-*`) and send PUT/POST/GET requests to the `/antiDDos` or `/bucketAntiDDos` endpoints.

Q: How many custom domains can I protect per bucket?
A: You can add up to five custom domain names per bucket to the Anti-DDoS protection list, specified within the `<Cnames>` XML container.

Q: Are Anti-DDoS APIs available in all Alibaba Cloud regions?
A: Anti-DDoS Pro integration with OSS is primarily available in China regions (e.g., cn-hangzhou, cn-shanghai). Verify regional availability in the Alibaba Cloud console before deployment.