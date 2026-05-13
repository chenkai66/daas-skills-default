---
name: pai-knowledge
description: |
  This skill covers the Platform for AI (PAI) Knowledge Base Management APIs for building, managing, and querying RAG systems. It includes creating and deleting knowledge bases, configuring embedding models (e.g., text-embedding-v4, multimodal-embedding-v1), managing ingestion jobs, handling document chunks, performing semantic retrieval with rerankers (e.g., gte-rerank-v2) and LLMs (e.g., qwen-max, qwen-plus), and evaluating AI system traces. Also supports trace listing and metadata filtering.
  Trigger: API, RAG, SDK, chunk, code, document, embedding, evaluation, file, knowledge base, monitoring, multimodal embedding, programming, qwen, rerank, retrieval, semantic search, text embedding, trace, vector, 代码, 接口, 监控, 编程, 评估, 调用, 轨迹
---

# Platform for AI (PAI) 知识库管理 (Knowledge Base Management)

## 能力概述

| 子能力 | 模型 | 调用模式 | 说明 |
|--------|------|----------|------|
| 创建知识库 (Create Knowledge Base) | text-embedding-v1, text-embedding-v2, text-embedding-v3 等 6 个 | 同步 | Create a new knowledge base with specified embedding models. |
| 检索知识库 (Retrieve Knowledge Base) | gte-rerank-v2, qwen-max, qwen-plus 等 5 个 | 同步 | Perform semantic search and retrieval from a knowledge base using rerankers and LLMs. |
| 获取知识库详情 (Get Knowledge Base Details) | text-embedding-v4 | 同步 | Retrieve configuration and metadata of a knowledge base. |
| 删除知识库 (Delete Knowledge Base) |  | 同步 | Permanently remove a knowledge base and its data. |
| 列出知识库 (List Knowledge Bases) |  | 同步 | Enumerate all available knowledge bases in the account. |
| 更新知识库 (Update Knowledge Base) |  | 同步 | Modify properties or settings of an existing knowledge base. |
| 管理知识库任务 (Manage Knowledge Base Job) |  | 同步 | Create, delete, update, and monitor ingestion jobs for knowledge bases. |
| 管理知识库片段 (Manage Knowledge Base Chunks) |  | 同步 | List and update individual document chunks within a knowledge base. |
| 评估轨迹 (Evaluate Trace) |  | 同步 | Perform evaluation on trace data from AI systems. |
| 列出轨迹数据 (List Traces Data) |  | 同步 | Retrieve trace data for analysis and evaluation. |

## 模型选择指南

### 创建知识库 (Create Knowledge Base)

| 模型 ID | 调用模式 |
|---------|----------|
| text-embedding-v1 | 同步 |
| text-embedding-v2 | 同步 |
| text-embedding-v3 | 同步 |
| text-embedding-v4 | 同步 |
| multimodal-embedding-v1 | 同步 |
| qwen2.5-vl-embedding | 同步 |

### 检索知识库 (Retrieve Knowledge Base)

| 模型 ID | 调用模式 |
|---------|----------|
| gte-rerank-v2 | 同步 |
| qwen-max | 同步 |
| qwen-plus | 同步 |
| qwen-flash | 同步 |
| qwen3-max | 同步 |

### 获取知识库详情 (Get Knowledge Base Details)

| 模型 ID | 调用模式 |
|---------|----------|
| text-embedding-v4 | 同步 |

## API 调用模式

### 认证方式
Use **Bearer Token** authentication as the primary method.

- Include the header: `Authorization: Bearer <your_access_token>`
- Store your token in the environment variable: `ALIBABA_CLOUD_ACCESS_TOKEN`
- All API requests must include this header; alternative methods (e.g., AK/SK) are not used in these endpoints.

### 服务端点 (Endpoint)
All Knowledge Base Management APIs use a single global endpoint pattern:

- Base URL: `https://api.alibabacloud.com/api/PAILangStudio/2024-07-10/{Action}`
- Trace APIs (for evaluation and listing) use: `https://api.alibabacloud.com/api/PaiLLMTrace/2024-03-11/{Action}`

These endpoints are **region-agnostic** (work globally), though some examples reference Chinese regions like `cn-hangzhou`. No region substitution is needed in the URL.

### 同步调用模式
All functions in this domain use **synchronous** HTTP requests:
- **POST**: For create/update actions (`CreateKnowledgeBase`, `CreateKnowledgeBaseJob`, `RetrieveKnowledgeBase`)
- **GET**: For queries (`GetKnowledgeBase`, `ListKnowledgeBases`, `ListTracesDatas`)
- **PUT**: For updates (`UpdateKnowledgeBase`, `UpdateKnowledgeBaseJob`, `EvaluateTrace`)
- **DELETE**: For deletions (`DeleteKnowledgeBase`, `DeleteKnowledgeBaseJob`)

Responses return immediately with full results or error details. No polling or async job tracking is required.

## 参数参考

### 创建知识库 (Create Knowledge Base)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| WorkspaceId | string | 是 | The ID of the workspace. |
| Name | string | 是 | The name of the knowledge base. |
| KnowledgeBaseType | string | 是 | The type of the knowledge base. |
| OutputDir | string | 是 | Storage path for output data. |
| DataSources | array<object> | 是 | Data source. |
| ChunkConfig | object | 是 | File slicing configuration. |
| EmbeddingConfig | object | 是 | Vector index configuration. |
| VectorDBConfig | object | 是 | Vector store configuration. |
| Description | string | 否 | Custom description of the knowledge base. |
| Accessibility | string | 否 | The visibility of the workspace. |
| RuntimeId | string | 否 | Runtime ID. |
| MetaDataConfig | object | 否 | The metadata configurations. |

### 检索知识库 (Retrieve Knowledge Base)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| WorkspaceId | string | 是 | Workspace ID where the knowledge base is located. |
| Query | string | 是 | Retrieval content. |
| KnowledgeBaseId | string | 否 | Knowledge base ID. |
| TopK | integer | 否 | Number of top-ranked results to return. |
| ScoreThreshold | float | 否 | Similarity score threshold. Floating point value in the range [0, 1]. |
| MetaDataFilterConditions | string | 否 | Optional. Metadata filter conditions for retrieval. The format is a JSON string. |
| QueryMode | string | 否 | Retrieval mode. |
| VersionName | string | 否 | Knowledge base version. Defaults to v1. |
| RerankConfig | string | 否 | Rerank configuration, optional. JSON format string. |
| RewriteConfig | string | 否 | Rewrite configuration, optional. JSON format string. |
| HybridStrategyConfig | string | 否 | Hybrid retrieval strategy configuration, optional. JSON format string. |

### 列出轨迹数据 (List Traces Data)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| MinTime | string | 是 | The lower limit of the search time range, in UTC format. |
| MaxTime | string | 否 | The upper limit of the search time range, in UTC format. |
| PageSize | integer | 否 | The number of entries per page. Default: 20, Max: 100. |
| PageNumber | integer | 否 | The page number. Starts from 1. |
| TraceIds | array | 否 | The list of trace IDs. |
| SpanIds | array | 否 | The list of span IDs. |
| LlmAppName | string | 否 | Exact match for application name in trace records. |
| OpentelemetryCompatible | boolean | 否 | Whether to return OpenTelemetry-compatible JSON. |
| HasStatusMessage | boolean | 否 | Return only traces with non-empty statusMessage. |
| HasEvents | boolean | 否 | Return only traces with non-empty events. |
| EndUserId | string | 否 | User ID in trace attributes. |
| SortBy | string | 否 | Field to sort by: StartTime or Duration. |
| SortOrder | string | 否 | Sorting order: ASC or DESC (default). |

## 代码示例

### 创建知识库 - Python - Global

```python
import requests

url = "https://api.alibabacloud.com/api/PAILangStudio/2024-07-10/CreateKnowledgeBase"
headers = {
    "Content-Type": "application/json",
    "Authorization": "Bearer <your_access_token>"
}

data = {
    "WorkspaceId": "478**",
    "Name": "myName",
    "KnowledgeBaseType": "TEXT",
    "OutputDir": "oss://test-bucket.oss-cn-hangzhou-internal.aliyuncs.com/langstudio/output/",
    "DataSources": [{"Uri": "oss://test-bucket.oss-cn-hangzhou-internal.aliyuncs.com/langstudio/source/"}],
    "ChunkConfig": {"ChunkSize": 1024, "ChunkOverlap": 200, "ChunkDuration": 30, "ChunkStrategy": "Default"},
    "EmbeddingConfig": {"ConnectionId": "conn-r3o7******38bh", "Model": "text-embedding-v4"},
    "VectorDBConfig": {"VectorDBType": "Milvus", "ConnectionId": "conn-7y5y******jja7"}
}

response = requests.post(url, headers=headers, json=data)
print(response.status_code)
print(response.json())
```

### 获取知识库详情 - Python - China

```python
import requests

url = 'https://api.alibabacloud.com/api/PAILangStudio/2024-07-10/GetKnowledgeBase'
params = {
    'KnowledgeBaseId': 'd-ksicx823d',
    'WorkspaceId': '478**',
    'VersionName': 'v1'
}
headers = {
    'Authorization': 'Bearer <token>'
}

response = requests.get(url, params=params, headers=headers)
print(response.json())
```

### 检索知识库（含重排和重写） - Python - Global

```python
import requests

url = "https://api.alibabacloud.com/api/PAILangStudio/2024-07-10/RetrieveKnowledgeBase"
headers = {
    "Content-Type": "application/json",
    "Authorization": "Bearer <your_access_token>"
}

payload = {
    "body": {
        "WorkspaceId": "174***",
        "Query": "red car",
        "TopK": 5,
        "ScoreThreshold": 0.5,
        "MetaDataFilterConditions": "{ \"FilterCondition\": \"and\", \"MetaDataFilters\": [ { \"Key\": \"key1\", \"Value\": \"value1\", \"Operator\": \"==\" }, { \"Key\": \"key2\", \"Value\": \"value2\", \"Operator\": \"!=\" }, { \"Key\": \"file_name\", \"Value\": \"prefix\", \"Operator\": \"contains\" } ] }",
        "QueryMode": "dense",
        "VersionName": "v1",
        "RerankConfig": "{ \"ConnectionId\": \"conn-xxx\", \"Model\": \"qwen-max\", \"TopK\": 5 }",
        "RewriteConfig": "{ \"ConnectionId\": \"conn-xxx\", \"Model\": \"qwen-max\", \"Temperature\": 0.7, \"TopP\": 0.9, \"PresencePenalty\": 0.5, \"FrequencyPenalty\": 0.5, \"Seed\": 0, \"MaxTokens\": 1024, \"Stop\": [], \"EnableThinking\": true }",
        "HybridStrategyConfig": "{ \"Strategy\": \"rrf\", \"RRFK\": 60, \"Weight\": 0.5 }"
    }
}

response = requests.post(url, headers=headers, json=payload)
print(response.status_code)
print(response.json())
```

### 列出轨迹数据 - Python - China

```python
import requests

url = "https://api.alibabacloud.com/api/PaiLLMTrace/2024-03-11/ListTracesDatas"
headers = {
    "Content-Type": "application/json",
    "Authorization": "Bearer <your_access_token>"
}

params = {
    "MinTime": "2024-01-31",
    "MaxTime": "2024-12-31 23:59:59",
    "PageSize": 10
}

response = requests.get(url, headers=headers, params=params)
print(response.json())
```

### 删除知识库任务 - Bash - Global

```bash
curl -X DELETE 'https://api.alibabacloud.com/api/PAILangStudio/2024-07-10/DeleteKnowledgeBaseJob?WorkspaceId=478***&KnowledgeBaseId=d-nacr******sxd2&KnowledgeBaseJobId=kbjob-9m******54' -H 'Authorization: Bearer <your_authorization_token>'
```

### 列出知识库 - Bash - Global

```bash
GET /api/v1/langstudio/knowledgebases HTTP/1.1
```

## 常见问题

Q: What embedding models are supported for knowledge base creation?
A: Supported models include text-embedding-v1 through v4, multimodal-embedding-v1, and qwen2.5-vl-embedding. These are specified in the EmbeddingConfig.Model field during CreateKnowledgeBase.

Q: How do I authenticate API requests?
A: Use a Bearer token in the Authorization header: `Authorization: Bearer <your_access_token>`. Obtain the token via Alibaba Cloud’s security mechanisms and store it securely (e.g., in ALIBABA_CLOUD_ACCESS_TOKEN).

Q: Can I filter retrieval results by metadata?
A: Yes. Use the MetaDataFilterConditions parameter in RetrieveKnowledgeBase as a JSON string with FilterCondition ("and"/"or") and MetaDataFilters (key, value, operator). Supported operators include "==", "!=", and "contains".

Q: Are the APIs region-specific?
A: No. The Knowledge Base APIs use global endpoints (e.g., api.alibabacloud.com) and do not require region specification. Trace APIs also use the same global domain.

Q: What LLMs can be used for query rewriting or reranking?
A: For reranking, use gte-rerank-v2. For query rewriting or generation, supported models include qwen-max, qwen-plus, qwen-flash, and qwen3-max, configured via RerankConfig or RewriteConfig in RetrieveKnowledgeBase.