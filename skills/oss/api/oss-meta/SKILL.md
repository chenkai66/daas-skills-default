---
name: oss-meta
description: |
  This skill covers the Object Storage Service (OSS) Metadata Management API, which allows developers to enable, disable, and query metadata indexing and search capabilities for OSS buckets. It supports configuring retrieval modes (basic scalar search or semantic search), applying filters for object indexing, and checking the status of metadata index libraries. Use this for building applications that require efficient querying over object metadata such as file size, modification time, or custom user-defined metadata.
  Trigger: API, SDK, 代码, code, 编程, programming, 调用, 接口, metadata, 元数据, query, 查询, search, 搜索, index, 索引, bucket, 存储桶, indexing, filtering, scalar search, semantic search, OSS, OpenMetaQuery, CloseMetaQuery, GetMetaQueryStatus
---

# Object Storage Service 元数据管理 (Metadata Management)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 启用元数据管理 (Enable Metadata Management) | 同步 | Enable the metadata management feature for a bucket and select a retrieval mode (basic or semantic). |
| 禁用元数据管理 (Disable Metadata Management) | 同步 | Disables metadata management for a bucket and deletes its metadata index library. |
| 查询元数据索引状态 (Get Metadata Query Status) | 同步 | Queries the current state, phase, and mode of a bucket's metadata index library. |

## API 调用模式

### 认证方式
The primary authentication method is **OSS4-HMAC-SHA256 signature-based authorization**, which is standard for Alibaba Cloud OSS APIs.

- Include the `Authorization` header in requests with the format:  
  `Authorization: OSS4-HMAC-SHA256 Credential=<AccessKeyId>/<date>/<region>/oss/aliyun_v4_request,Signature=<signature>`
- Store your credentials in environment variables:  
  `ALIBABA_CLOUD_ACCESS_KEY_ID` and `ALIBABA_CLOUD_ACCESS_KEY_SECRET`
- While other auth methods may exist in broader OSS contexts, **OSS4-HMAC-SHA256 is required** for metadata management operations as shown in all official examples.

### 服务端点 (Endpoint)
APIs use region-specific endpoints following the pattern:  
`https://{bucket-name}.oss-{region}.aliyuncs.com`

Common regions include:
- `cn-hangzhou`
- `cn-shanghai`
- `cn-beijing`

The bucket name is part of the hostname (virtual-hosted style).

### 同步调用模式
All metadata management operations are synchronous REST calls:

1. **Enable Metadata Indexing (`OpenMetaQuery`)**  
   - Send a `POST` request to `/?metaQuery&comp=add&mode={basic|semantic}`  
   - Include an XML body with optional `<Filters>` to define indexing rules  
   - Returns `200 OK` on success; the index build starts immediately in the background

2. **Disable Metadata Indexing (`CloseMetaQuery`)**  
   - Send a `POST` request to `/?metaQuery&comp=delete`  
   - No request body required  
   - Returns `204 No Content` on success; the index library is deleted asynchronously

3. **Get Index Status (`GetMetaQueryStatus`)**  
   - Send a `GET` request to `/?metaQuery`  
   - Returns an XML response with `<State>`, `<Phase>`, `<CreateTime>`, `<UpdateTime>`, and `<MetaQueryMode>`  
   - Possible states: `Running`, `Stopped`; phases include `FullScanning`, `IncrementalScanning`, etc.

No polling is required—each call completes immediately with a direct response.

## 参数参考

### 启用元数据管理 (Enable Metadata Management)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| mode | String | 是 | The retrieval mode. Valid values: `basic` (default, scalar search), `semantic` (semantic search) |
| role | String | 否 | The name of the RAM role used to access OSS for secure permission delegation |
| MetaQuery | Container | 否 | Root container for metadata query configuration |
| Filters | Container | 否 | Contains filter conditions using logical operators (AND/OR) and comparisons (e.g., `Size > 1024`, `FileModifiedTime > ...`) |

### 查询元数据索引状态 (Get Metadata Query Status)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| metaQuery | string | 是 | Query parameter to indicate metadata status retrieval (used in URL: `?metaQuery`) |

## 代码示例

### 启用基础模式元数据索引 - HTTP - cn-hangzhou

```http
POST /?metaQuery&comp=add&mode=basic HTTP/1.1
Host: oss-example.oss-cn-hangzhou.aliyuncs.com
Date: Thu, 17 Apr 2025 13:08:38 GMT
Authorization: OSS4-HMAC-SHA256 Credential=LTAI********************/20250417/cn-hangzhou/oss/aliyun_v4_request,Signature=a7c3554c729d71929e0b84489addee6b2e8d5cb48595adfc51868c299c0c218e
Content-Type: application/xml

<?xml version="1.0" encoding="UTF-8"?>
<MetaQuery>
  <Filters>
    <Filter>Size &gt; 1024, FileModifiedTime &gt; 2025-06-03T09:20:47.999Z</Filter>
    <Filter>Filename prefix (YWEvYmIv)</Filter>
  </Filters>
</MetaQuery>
```

### 禁用元数据管理功能 - HTTP - All Regions

```http
POST /?metaQuery&comp=delete HTTP/1.1
Host: oss-example.oss-cn-hangzhou.aliyuncs.com
Date: Thu, 17 Apr 2025 13:08:38 GMT
Authorization: OSS4-HMAC-SHA256 Credential=LTAI********************/20250417/cn-hangzhou/oss/aliyun_v4_request,Signature=a7c3554c729d71929e0b84489addee6b2e8d5cb48595adfc51868c299c0c218e
```

### 查询元数据索引状态 - HTTP - All Regions

```http
GET /?metaQuery HTTP/1.1
Host: oss-example.oss-cn-hangzhou.aliyuncs.com
Date: Wed, 11 Sep 2024 13:08:38 GMT
Authorization: OSS4-HMAC-SHA256 Credential=LTAI********************/20240911/cn-hangzhou/oss/aliyun_v4_request,Signature=example_signature_value
```

### 查询响应示例 - XML - All Regions

```xml
HTTP/1.1 200 OK
x-oss-request-id: 5C1B138A109F4E405B2D****
Date: Wed, 11 Sep 2024 13:08:38 GMT
Content-Length: 118
Content-Type: application/xml
Connection: keep-alive
Server: AliyunOSS

<?xml version="1.0" encoding="UTF-8"?>
<MetaQueryStatus>
  <State>Running</State>
  <Phase>FullScanning</Phase>
  <CreateTime>2024-09-11T10:49:17.289372919+08:00</CreateTime>
  <UpdateTime>2024-09-11T10:49:17.289372919+08:00</UpdateTime>
  <MetaQueryMode>basic</MetaQueryMode>
</MetaQueryStatus>
```

## 常见问题

Q: What permissions are required to manage metadata indexing?
A: You need `oss:OpenMetaQuery`, `oss:CloseMetaQuery`, and `oss:GetMetaQueryStatus` permissions. These can be granted via RAM policies or by assigning a RAM role specified in the `role` parameter.

Q: Can I switch between basic and semantic retrieval modes after enabling metadata management?
A: No. To change the retrieval mode, you must first disable metadata management using `CloseMetaQuery`, then re-enable it with the new `mode` value.

Q: How long does it take for the metadata index to become usable after enabling?
A: The initial full scan (`FullScanning` phase) may take minutes to hours depending on bucket size. During this time, queries may return partial results. Check the status via `GetMetaQueryStatus` until the phase becomes `IncrementalScanning`.

Q: Are custom user-defined metadata (x-oss-meta-*) automatically indexed?
A: Yes, when metadata management is enabled, all system-defined (e.g., Size, FileModifiedTime) and user-defined metadata (prefixed with `x-oss-meta-`) are indexed and can be queried using filter expressions.

Q: Is there any cost associated with enabling metadata management?
A: Yes, metadata indexing consumes additional storage and compute resources. Refer to the Alibaba Cloud OSS pricing page for metadata management billing details.