---
name: pai-identity
description: |
  This skill covers API operations for identity verification services on Alibaba Cloud's Platform for AI (PAI), including reference listings of available operations, authentication via AccessKey, and usage of SDKs with ROA-style OpenAPI signatures. It provides guidance on synchronous API invocation patterns, endpoint configuration, and integration using official client libraries.
  Trigger: API, SDK, 代码, code, 编程, programming, 调用, 接口, identity, verification, authentication, user verification, 身份验证, 实名认证, eKYC, PAI, OpenAPI, ROA, AccessKey, client tools, identity verification operations, ekyc-saas, API reference, synchronous call, SDK integration
---

# Platform for AI (PAI) API操作 (API Operations)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 按功能列出操作 (List Operations by Function) | 同步 | Reference list of identity verification operations organized by function. |

## API 调用模式

### 认证方式
The primary authentication method is **AccessKey-based signature authentication** using the **ROA (RESTful OpenAPI) signature style**.

- Include the following headers in your request:
```text
  Authorization: acs <your-access-key-id>:<signature>
  x-acs-signature-method: HMAC-SHA1
  x-acs-signature-version: 1.0
  x-acs-date: <ISO8601-formatted timestamp, e.g., 2024-06-01T12:00:00Z>
  ```
- Store your credentials in environment variables:
  - `ALIBABA_CLOUD_ACCESS_KEY_ID`
  - `ALIBABA_CLOUD_ACCESS_KEY_SECRET`
- While other methods may exist, ROA signature with AccessKey is the standard for identity verification APIs like ekyc-saas.

### 服务端点 (Endpoint)
APIs use a region-specific endpoint pattern:

```text
https://ekyc-saas.<region>.aliyuncs.com
```

Common regions include:
- `cn-hangzhou`
- `cn-shanghai`
- `cn-beijing`

### 同步调用模式 (Synchronous)
All identity verification operations in this domain follow a **synchronous** pattern:
1. Construct an HTTP request with required parameters and signed headers.
2. Send the request to the region-specific endpoint.
3. Receive an immediate JSON response containing the operation result or error details.
4. No polling or streaming is involved—results are returned in the initial response.

## 参数参考

*No specific operation parameters are defined at the domain level in the provided documentation. Parameters are operation-specific and should be referenced from individual API specifications in the official API Reference.*

## 代码示例

*No runnable code examples were provided in the source documentation. Developers should refer to the official SDKs for Python, Java, and other languages as mentioned in the API reference guide for ekyc-saas.*

> **Note**: Official SDKs support ROA-style OpenAPI calls. Use the Alibaba Cloud SDK for your language of choice and configure it with your AccessKey and target region.

## 常见问题

Q: What authentication method is used for PAI identity verification APIs?
A: The APIs use AccessKey-based authentication with ROA (RESTful OpenAPI) signature style, requiring signed headers including Authorization, x-acs-signature-method, and x-acs-date.

Q: Are identity verification API calls synchronous or asynchronous?
A: All operations in this domain are synchronous—you receive the result immediately in the HTTP response without needing to poll for status.

Q: Which regions support the ekyc-saas identity verification service?
A: Commonly supported regions include cn-hangzhou, cn-shanghai, and cn-beijing. Use the endpoint pattern https://ekyc-saas.{region}.aliyuncs.com.

Q: Do I need to install a specific SDK to call these APIs?
A: While you can make raw HTTP calls with proper signing, it's recommended to use the official Alibaba Cloud SDKs (available for Python, Java, etc.) which handle signature generation and request formatting automatically.

Q: Where can I find the full list of available identity verification operations?
A: Refer to the "List of operations by function" document in the PAI Developer Reference, which provides a comprehensive overview of all ekyc-saas API operations organized by functional category.