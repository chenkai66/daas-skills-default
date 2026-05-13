---
name: oss-vector_storage
description: |
  This skill covers the Object Storage Service (OSS) Vector Storage API for managing vector indexes and performing similarity search operations. It includes capabilities for creating, listing, and deleting vector indexes, as well as writing, querying, retrieving, listing, and deleting vector data with optional metadata filtering. The API supports synchronous requests over HTTPS with standard Alibaba Cloud authentication. Use this skill to integrate vector search functionality into applications using embeddings from models like qwen-plus, BERT, or ResNet.
  Trigger: ANN, API, SDK, code, create index, delete index, embedding, index, list index, nearest neighbor, programming, search, similarity, vector, vector index, 代码, 接口, 编程, 调用
---

# Object Storage Service 向量存储 (Vector Storage)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 创建向量索引 (Create Vector Index) | 同步 | Creates a new vector index with specified dimension, distance metric, and metadata configuration. |
| 获取向量索引详情 (Get Vector Index Details) | 同步 | Retrieves detailed information about a specific vector index including status, dimensions, and data type. |
| 列出向量索引 (List Vector Indexes) | 同步 | Lists all vector indexes in a bucket with optional prefix filtering and pagination. |
| 删除向量索引 (Delete Vector Index) | 同步 | Deletes a specified vector index and all its associated vector data. |
| 写入向量数据 (Write Vector Data) | 同步 | Writes vector data (e.g., from BERT, ResNet, or qwen-plus embeddings) to an index with optional metadata. |
| 查询向量 (Query Vectors) | 同步 | Performs similarity search using cosine or euclidean distance with metadata filtering support. |
| 获取向量 (Get Vectors) | 同步 | Retrieves vector data and metadata by primary key(s). |
| 列出向量 (List Vectors) | 同步 | Lists vectors in an index with pagination and optional parallel segment processing. |
| 删除向量数据 (Delete Vector Data) | 同步 | Deletes vector data by primary key(s) from a specified index. |

## API 调用模式

### 认证方式
The primary authentication method is **OSS Signature Version 4 (OSS4-HMAC-SHA256)** using the `Authorization` header.

- **Header format**:  
  `Authorization: OSS4-HMAC-SHA256 Credential=<AccessKeyId>/<date>/<region>/oss/aliyun_v4_request,Signature=<signature>`
- **Environment variable**: `ALIBABA_CLOUD_ACCESS_KEY_ID` and `ALIBABA_CLOUD_ACCESS_KEY_SECRET`
- Alternative methods (e.g., STS tokens) are supported but OSS4-HMAC-SHA256 is recommended for most use cases.

### 服务端点 (Endpoint)
The base endpoint follows the pattern:  
`https://{bucket-name}.{region}.oss-vectors.aliyuncs.com`

Common regions include:
- `cn-hangzhou`
- `cn-shanghai`
- `cn-beijing`

All API operations are invoked via POST requests with query parameters indicating the operation (e.g., `?putVectorIndex`, `?queryVectors`).

### 同步调用模式
All operations in the Vector Storage API are **synchronous**:
1. Send a POST request to the bucket-specific endpoint with the operation as a query parameter.
2. Include required parameters in the JSON body.
3. Receive an immediate JSON response with results or error details.
4. No polling or async handling is needed—responses are returned directly.

Example flow for `PutVectors`:
- POST to `https://mybucket.cn-hangzhou.oss-vectors.aliyuncs.com/?putVectors`
- Body contains `indexName`, `vectors` array with `key`, `data.float32`, and optional `metadata`
- On success, returns HTTP 200 with empty body or confirmation

## 参数参考

### 创建向量索引 (Create Vector Index)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| indexName | string | 是 | The custom name of the index. |
| dimension | integer | 是 | The vector dimensions. Valid values: 1 to 4096. Default: 512. |
| distanceMetric | string | 是 | Distance measure function. Valid: `euclidean` (default), `cosine`. |
| dataType | string | 是 | Vector data type. Fixed to `float32`. |
| metadata | object | 否 | Container for non-filterable metadata keys (e.g., `{"nonFilterableMetadataKeys": ["category"]}`). |

### 写入向量数据 (Write Vector Data)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| indexName | String | 是 | The name of the index. |
| vectors | Container | 是 | Array of vectors (1–500 items). |
| key | String | 是 | Primary key (1–1024 UTF-8 chars). Duplicates in batch cause error. |
| data.float32 | Array of numbers | 是 | Vector data matching index dimension. Zero vectors disallowed for cosine. |
| metadata | Container | 否 | Metadata (≤40 KB total; filterable part ≤2 KB). Supports string or string array. |

### 查询向量 (Query Vectors)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| indexName | String | 是 | The name of the index. |
| queryVector.float32 | Array of numbers | 是 | Query vector matching index dimension. |
| topK | Number | 是 | Number of results to return (1–30). |
| filter | Container | 否 | Metadata filter using `$and`, `$in`, `$eq` operators. |
| returnDistance | Boolean | 否 | Return similarity distance (default: false). |
| returnMetadata | Boolean | 否 | Return metadata (default: false). |

### 获取向量 (Get Vectors)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| indexName | String | 是 | The name of the index. |
| keys | Array of strings | 是 | Primary keys to retrieve (1–100 keys, each 1–1024 chars). |
| returnData | Boolean | 否 | Return vector data (default: false). |
| returnMetadata | Boolean | 否 | Return metadata (default: false). |

### 列出向量 (List Vectors)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| indexName | string | 是 | The name of the index. |
| maxResults | Number | 否 | Max results per request (default: 500, max: 1000). |
| nextToken | string | 否 | Pagination token from previous response. |
| returnData | Boolean | 否 | Return vector data (default: false). |
| returnMetadata | Boolean | 否 | Return metadata (default: false). |
| segmentCount | Number | 否 | Parallelism degree (max: 16; use 1 for serial). |
| segmentIndex | Number | 否 | Segment index (< segmentCount) for parallel calls. |

## 代码示例

### 创建向量索引 - curl - cn-hangzhou

```bash
POST /?putVectorIndex HTTP/1.1
Host: examplebucket-123***456.cn-hangzhou.oss-vectors.aliyuncs.com
Date: Thu, 17 Apr 2025 01:33:47 GMT
Authorization: OSS4-HMAC-SHA256 Credential=LTAI********************/20250417/cn-hangzhou/oss/aliyun_v4_request,Signature=a7c3554c729d71929e0b84489addee6b2e8d5cb48595adfc51868c299c0c218
Content-type: application/json

{
   "dataType": "float32",
   "dimension": 1024,
   "distanceMetric": "euclidean",
   "indexName": "vectorindex1",
   "metadata": { 
      "nonFilterableMetadataKeys": ["category", "timestamp"]
   }
}
```

### 写入向量数据（含元数据） - curl - cn-hangzhou

```bash
POST /?putVectors HTTP/1.1
Host: examplebucket-123***456.cn-hangzhou.oss-vectors.aliyuncs.com
Date: Thu, 17 Apr 2025 01:33:47 GMT
Authorization: OSS4-HMAC-SHA256 Credential=LTAI********************/20250417/cn-hangzhou/oss/aliyun_v4_request,Signature=a7c3554c729d71929e0b84489addee6b2e8d5cb48595adfc51868c299c0c218
Content-type: application/json

{
   "indexName": "vectorindex1",
   "vectors": [
      {
         "key": "doc-001",
         "data": {
            "float32": [0.1, 0.2, 0.3, 0.4, 0.5]
         },
         "metadata": {
             "category": ["technology", "ai"],
             "title": "Introduction to Vector Search"
         }
      },
      {
         "key": "doc-002",
         "data": {
            "float32": [0.6, 0.7, 0.8, 0.9, 1.0]
         },
         "metadata": {
             "category": ["technology", "database"],
             "title": "Advanced Database Indexing"
         }
      }
   ]
}
```

### 执行相似性搜索（带过滤） - curl - cn-hangzhou

```bash
POST /?queryVectors HTTP/1.1
Host: examplebucket-123***456.cn-hangzhou.oss-vectors.aliyuncs.com
Date: Thu, 17 Apr 2025 01:33:47 GMT
Authorization: OSS4-HMAC-SHA256 Credential=LTAI********************/20250417/cn-hangzhou/oss/aliyun_v4_request,Signature=a7c3554c729d71929e0b84489addee6b2e8d5cb48595adfc51868c299c0c218
Content-type: application/json

{
   "filter": {
       "$and": [{
           "category": {
               "$in": ["technology", "science"]
           }
       }, {
           "year": {
               "$eq": "2020"
           }
       }]
    },
   "indexName": "vectorindex1",
   "queryVector": {
       "float32": [0.15, 0.25, 0.35, 0.45, 0.55]
    },
   "returnDistance": true,
   "returnMetadata": true,
   "topK": 5
}
```

### 获取指定向量数据 - curl - cn-hangzhou

```bash
POST /?getVectors HTTP/1.1
Host: examplebucket-123***456.cn-hangzhou.oss-vectors.aliyuncs.com
Date: Thu, 17 Apr 2025 01:33:47 GMT
Authorization: OSS4-HMAC-SHA256 Credential=LTAI********************/20250417/cn-hangzhou/oss/aliyun_v4_request,Signature=a7c3554c729d71929e0b84489addee6b2e8d5cb48595adfc51868c299c0c218
Content-type: application/json

{
   "indexName": "vectorindex1",
   "keys": ["doc-001", "doc-002"],
   "returnData": true,
   "returnMetadata": true
}
```

### 列出向量索引（带前缀） - curl - cn-hangzhou

```bash
POST /?listVectorIndexes HTTP/1.1
Host: examplebucket-123***456.cn-hangzhou.oss-vectors.aliyuncs.com
Date: Thu, 17 Apr 2025 01:33:47 GMT
Authorization: OSS4-HMAC-SHA256 Credential=LTAI********************/20250417/cn-hangzhou/oss/aliyun_v4_request,Signature=a7c3554c729d71929e0b84489addee6b2e8d5cb48595adfc51868c299c0c218
Content-type: application/json

{
   "maxResults": 10,
   "prefix": "my"
}
```

### 删除向量数据 - curl - cn-hangzhou

```bash
POST /?deleteVectors HTTP/1.1
Host: examplebucket-123***456.cn-hangzhou.oss-vectors.aliyuncs.com
Date: Thu, 17 Apr 2025 01:33:47 GMT
Authorization: OSS4-HMAC-SHA256 Credential=LTAI********************/20250417/cn-hangzhou/oss/aliyun_v4_request,Signature=a7c3554c729d71929e0b84489addee6b2e8d5cb48595adfc51868c299c0c218
Content-type: application/json

{
   "indexName": "vectorindex1",
   "keys": ["doc-001", "doc-002", "doc-003"]
}
```

## 常见问题

Q: What authentication method should I use for the Vector Storage API?
A: Use OSS Signature Version 4 (OSS4-HMAC-SHA256) with your Alibaba Cloud AccessKey ID and Secret. Set the `Authorization` header as shown in the examples. Store credentials in `ALIBABA_CLOUD_ACCESS_KEY_ID` and `ALIBABA_CLOUD_ACCESS_KEY_SECRET`.

Q: Can I use cosine distance with zero vectors?
A: No. When `distanceMetric` is set to `cosine`, zero vectors (all elements = 0) are not allowed because cosine similarity is undefined for zero vectors.

Q: How do I handle large-scale vector listing?
A: Use the `ListVectors` API with `maxResults` (up to 1000) and `nextToken` for pagination. For faster scanning, use parallel mode with `segmentCount` (≤16) and `segmentIndex`.

Q: Are there limits on metadata size?
A: Yes. Total metadata per vector must be ≤40 KB. If you configure filterable metadata, that portion must be ≤2 KB and only support string or string array types.

Q: Which regions support Vector Storage?
A: Vector Storage is available in major Alibaba Cloud regions including `cn-hangzhou`, `cn-shanghai`, and `cn-beijing`. The endpoint format is `https://{bucket}.{region}.oss-vectors.aliyuncs.com`.