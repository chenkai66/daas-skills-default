---
name: es-vector
description: |
  This skill covers the Elasticsearch Vector Search API in Alibaba Cloud, enabling developers to perform vector similarity searches using the Vector Search Edition of OpenSearch. It includes synchronous querying of vector results with support for different query types (vector, primary_key, vector_text) and vector modalities (vector, image, text). Use this for building semantic search, recommendation systems, or multimodal retrieval applications.
  Trigger: vector search, 向量搜索, embedding, similarity, 语义搜索, vector query, 向量查询, API, SDK, code, 代码, programming, 编程, 调用, 接口, recall, retrieval, kNN, nearest neighbor, ANN, approximate search, vector database, 向量数据库, semantic similarity
---

# Elasticsearch 向量搜索 (Vector Search)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 列出向量查询结果 (List Vector Query Result) | 同步 | Retrieves the results of a vector query test in Vector Search Edition. |

## API 调用模式

### 认证方式
The primary authentication method is **Bearer Token** via the `Authorization` header.

- Use the header: `Authorization: Bearer <your_access_token>`
- Store your token in the environment variable: `ALIBABA_CLOUD_ACCESS_TOKEN`
- Alternative methods (e.g., AccessKey-based signature) exist but are not recommended for this API; Bearer Token is used in all official examples.

### 服务端点 (Endpoint)
The API uses a path-based endpoint under the OpenSearch service:

- Base URL pattern: `https://opensearch.<region>.aliyuncs.com`
- Common regions: `cn-hangzhou`, `cn-shanghai`, `cn-beijing`

Full endpoint for vector query:
```http
POST /openapi/ha3/instances/{instanceId}/vector-query
```

### 同步调用模式
This API uses a **synchronous** request-response pattern:

1. Send a `POST` request to `/openapi/ha3/instances/{instanceId}/vector-query`
2. Include required parameters in the path (`instanceId`) and optional parameters in the JSON body or query string
3. The server processes the vector query immediately and returns results in the response body
4. No polling or async task ID handling is needed — the response contains the final results

Key headers:
- `Content-Type: application/json`
- `Authorization: Bearer <token>`

## 参数参考

### 列出向量查询结果 (List Vector Query Result)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| instanceId | string | 是 | The instance ID. |
| path | string | 否 | Reserved field; typically unused. |
| queryType | string | 否 | The query type. Valid values: `vector`, `primary_key`, and `vector_text`. |
| vectorQueryType | string | 否 | The vector query type. Valid values: `vector`, `image`, and `text`. |
| body | object | 否 | The request body containing the actual query vector, topK, and other search parameters. |

> Note: The `body` object structure depends on `queryType` and `vectorQueryType`. For example, when `vectorQueryType=text`, the body may include a `text` field instead of raw vector data.

## 代码示例

### List Vector Query Result - HTTP Request

```http
POST /openapi/ha3/instances/my-instance-123/vector-query HTTP/1.1
Host: opensearch.cn-hangzhou.aliyuncs.com
Authorization: Bearer your_access_token_here
Content-Type: application/json

{
  "queryType": "vector",
  "vectorQueryType": "text",
  "body": {
    "text": "a red sports car",
    "topK": 10
  }
}
```

### Vector Search with Text Query - Python

```python
import requests
import os

instance_id = "my-instance-123"
region = "cn-hangzhou"
base_url = f"https://opensearch.{region}.aliyuncs.com"
endpoint = f"/openapi/ha3/instances/{instance_id}/vector-query"
url = base_url + endpoint

headers = {
    "Authorization": f"Bearer {os.getenv('ALIBABA_CLOUD_ACCESS_TOKEN')}",
    "Content-Type": "application/json"
}

payload = {
    "queryType": "vector_text",
    "vectorQueryType": "text",
    "body": {
        "text": "mountain landscape with lake",
        "topK": 20
    }
}

response = requests.post(url, headers=headers, json=payload)
print(response.json())
```

### Vector Search with Raw Vector - Python

```python
import requests
import os

instance_id = "my-instance-123"
url = f"https://opensearch.cn-hangzhou.aliyuncs.com/openapi/ha3/instances/{instance_id}/vector-query"

headers = {
    "Authorization": f"Bearer {os.getenv('ALIBABA_CLOUD_ACCESS_TOKEN')}",
    "Content-Type": "application/json"
}

payload = {
    "queryType": "vector",
    "vectorQueryType": "vector",
    "body": {
        "vector": [0.1, 0.9, -0.3, 0.7],  # example 4D vector
        "topK": 5
    }
}

response = requests.post(url, headers=headers, json=payload)
print(response.json())
```

### Primary Key Lookup with Vector Context - curl

```bash
curl -X POST \
  'https://opensearch.cn-shanghai.aliyuncs.com/openapi/ha3/instances/prod-es-vec-01/vector-query' \
  -H "Authorization: Bearer $ALIBABA_CLOUD_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "queryType": "primary_key",
    "vectorQueryType": "vector",
    "body": {
      "primaryKey": "item_8892",
      "vector": [0.25, -0.1, 0.88, 0.42],
      "topK": 15
    }
  }'
```

## 常见问题

Q: What is the difference between `queryType=vector` and `queryType=vector_text`?
A: `vector` expects a raw numerical vector in the request body, while `vector_text` accepts a natural language text string that the system internally embeds into a vector using a built-in text encoder.

Q: Do I need to manage vector indexing separately before querying?
A: Yes. Vector data must be indexed into your OpenSearch Vector Search Edition instance beforehand via the data ingestion pipeline. This API only performs search over already-indexed vectors.

Q: Which regions support the Vector Search Edition?
A: The Vector Search Edition is available in major regions including `cn-hangzhou`, `cn-shanghai`, `cn-beijing`, `cn-shenzhen`, and `ap-southeast-1`. Check the Alibaba Cloud console for the latest regional availability.

Q: How do I obtain the `instanceId`?
A: The `instanceId` is assigned when you create a Vector Search Edition instance in the OpenSearch console under "Instances". It appears in the instance list and details page.

Q: Is there a limit on vector dimensionality or `topK`?
A: Yes. Maximum vector dimension is typically 2048, and `topK` is capped at 1000 per request. Exact limits depend on your instance specification — refer to your instance’s quota settings in the console.