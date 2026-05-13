---
name: opensearch-query_processing
description: |
  This skill covers the OpenSearch Query Processing API for managing query analyzers, custom text processing, named entity recognition (NER), and search query interventions. It includes capabilities for creating and testing query processors, managing user dictionaries, defining custom analyzers, and configuring intervention dictionaries for synonym expansion, stopword filtering, query correction, and more. Developers can use these APIs to fine-tune how search queries are analyzed and transformed before retrieval.
  Trigger: API, NER, NLP, SDK, analyzer, code, custom analyzer, dictionary entry, document pushing, entity extraction, entity recognition, entity type, indexing, intervention, intervention dictionary, language understanding, natural language, natural language processing, processing pipeline, programming, query analysis, query intervention, query processor, query result, search analysis, search index, search modification, search query processing, test query, text analysis, text processing, tokenization, user analyzer, user dictionary, 代码, 接口, 编程, 调用
---

# OpenSearch 查询处理 (Query Processing)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 测试查询处理器结果 (Test Query Processor Results) | 同步 | Tests the results of query analysis. This operation can be called only for existing applications of the Open Source-compatible Edition. |
| 移除查询处理器 (Remove Query Processor) | 同步 | Removes a query analysis rule from an OpenSearch application version. |
| 管理查询处理器 (Manage Query Processor) | 同步 | Creates, lists, describes, modifies, and removes query analysis rules for OpenSearch applications. |
| 列出实体类型优先级 (List Entity Type Priorities) | 同步 | Queries the recommended priority settings for entity types in Named Entity Recognition (NER). |
| 创建自定义分析器 (Create Custom Analyzer) | 同步 | Defines custom text analyzers based on built-in analyzers with user-defined dictionaries. |
| 管理用户词典 (Manage User Dictionary) | 同步 | Manages user-defined dictionaries used in custom analyzers for specialized text segmentation. |
| 管理干预条目 (Manage Intervention Entries) | 同步 | Handles entries in intervention dictionaries for query modifications like synonyms, corrections, and stopwords. |
| 管理干预词典 (Manage Intervention Dictionary) | 同步 | Creates and manages dictionaries that define types of query interventions (e.g., synonym, stopword). |

## API 调用模式

### 认证方式
The primary authentication method is **Bearer Token** via the `Authorization` header.

- Use the header: `Authorization: Bearer <your_api_key>`
- Store your credential in the environment variable: `ALIBABA_CLOUD_ACCESS_KEY_ID` (for Alibaba Cloud API key) or obtain a valid bearer token from the OpenSearch console.
- While other methods may exist, Bearer Token is the standard for all management APIs shown in the documentation.

### 服务端点 (Endpoint)
APIs use region-specific endpoints under the Alibaba Cloud API gateway:

- China regions: `https://api.aliyun.com/api/OpenSearch/2017-12-25/{Action}`
- International regions: `https://api.alibabacloud.com/api/OpenSearch/2017-12-25/{Action}`

Common regions include:
- `cn-hangzhou`
- `cn-shanghai`
- `cn-beijing`

Note: Some operations (e.g., data structure definitions) are not direct API calls but describe request/response formats used in other endpoints.

### 同步调用模式
All listed functions use **synchronous** HTTP requests:
- **Create / Modify**: Use `POST` or `PUT` with JSON body.
- **List / Retrieve**: Use `GET` with path and query parameters.
- **Delete**: Use `DELETE` with resource identifiers in the path.
- Responses return immediately with full results or error details.
- No polling or async handling is required.

Example flow for managing a query processor:
1. Call `CreateQueryProcessor` (`POST`) to define a new rule.
2. Optionally test it using `ListQueryProcessorAnalyzerResults` (`GET`).
3. Update with `ModifyQueryProcessor` (`PUT`) if needed.
4. Remove with `RemoveQueryProcessor` (`DELETE`) when obsolete.

## 参数参考

### 测试查询处理器结果 (Test Query Processor Results)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| appGroupIdentity | string | 是 | The name of the application group. |
| appId | string | 是 | The version number of the application. |
| name | string | 是 | The name of the rule. |
| text | string | 是 | The text to test. |

### 移除查询处理器 (Remove Query Processor)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| appGroupIdentity | string | 是 | The name of the application. |
| appId | integer | 是 | The version number. |
| name | string | 是 | The name of the rule. |

### 管理查询处理器 (Manage Query Processor)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| appGroupIdentity | string | 是 | The name of the application. |
| appId | integer | 是 | The version number of the application. |
| dryRun | boolean | 否 | Specifies whether to perform a dry run. |
| body | any | 否 | The request body containing processor configuration. |
| isActive | integer | 否 | For listing: 0=all, 1=default only, 2=non-default only. |

### 列出实体类型优先级 (List Entity Type Priorities)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| domain | string | 否 | The industry type. Example: ECOMMERCE |

### 创建自定义分析器 (Create Custom Analyzer)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | Integer | 是 | The ID of the custom analyzer. |
| name | String | 是 | The name of the custom analyzer. |
| business | String | 是 | The built-in analyzer on which the custom analyzer is based. |
| dicts | Object | 否 | The custom dictionaries for analysis. |
| available | Boolean | 是 | Specifies whether the custom analyzer is available. |
| created | Integer | 是 | The timestamp when the custom analyzer was created. Unit: seconds. |
| updated | Integer | 是 | The timestamp when the custom analyzer was last updated. Unit: seconds. |

### 管理干预条目 (Manage Intervention Entries)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| cmd | String | 是 | The operation to perform. Valid values: add, delete. |
| word | String | 是 | The intervention entry (the query term to match). |
| status | String | 否 | The state of the intervention entry. ACTIVE means the entry is in effect. |
| created | Integer | 否 | Unix timestamp when the entry was created. |
| updated | Integer | 否 | Unix timestamp when the entry was last updated. |
| key | String | 是 | (For UserAnalyzerEntry) The search query to segment. |
| value | String | 是 | (For UserAnalyzerEntry) The analysis result for the search query. |
| splitEnabled | Boolean | 否 | Specifies whether to further segment the tokens. |

## 代码示例

### Create Query Processor - Bash - China

```bash
curl -X POST 'https://api.aliyun.com/api/OpenSearch/2017-12-25/CreateQueryProcessor' -H 'Content-Type: application/json' -d '{"appGroupIdentity":"my_app_group_name","appId":110157886,"dryRun":true,"body":{}}'
```

### Modify Query Processor - Bash - China

```bash
PUT /v4/openapi/app-groups/{appGroupIdentity}/apps/{appId}/query-processors/{name} HTTP/1.1
Content-Type: application/json
Authorization: Bearer <token>

{
  "domain": "GENERAL",
  "category": "",
  "processors": [
    {
      "name": "synonym",
      "useSystemDictionary": true
    },
    {
      "name": "stop_word",
      "useSystemDictionary": true
    }
  ]
}
```

### Custom Analyzer Structure - JSON - All

```json
{
    "id": 1234,
    "name": "kevin_test2",
    "business": "chn_standard",
    "dicts": [{
        "id": 123,
        "type": "segment",
        "entriesLimit": 4,
        "entriesCount": -1,
        "available": false,
        "created": 1588054131,
        "updated": 1588054131
    }],
    "available": true,
    "created": 1588054131,
    "updated": 1588054131
}
```

### Synonym Intervention Entry - JSON - All

```json
{
    "cmd": "add",
    "word": "sofa",
    "created": 1536661485,
    "updated": 1537320187,
    "status": "ACTIVE",
    "alias": ["couch", "settee"],
    "antiAlias": []
}
```

### Query Correction Entry - JSON - All

```json
{
    "cmd": "add",
    "word": "iphone",
    "created": 1536661485,
    "updated": 1537320187,
    "status": "ACTIVE",
    "correction": "iPhone",
    "enabled": true
}
```

### Custom Segmentation Entry - JSON - All

```json
{
    "cmd": "add",
    "key": "kevintest",
    "value": "kevin test",
    "created": 1536690285,
    "updated": 1537348987,
    "status": "ACTIVE",
    "splitEnabled": true
}
```

### Stopword Entry - JSON - All

```json
{
    "cmd": "add",
    "word": "the",
    "created": 1536661485,
    "updated": 1537320187,
    "status": "ACTIVE",
    "stopword": true
}
```

### Term Weighting Entry - JSON - All

```json
{
    "cmd": "add",
    "word": "Tan Haoqiang C language program design",
    "created": 1536661485,
    "updated": 1537320187,
    "status": "ACTIVE",
    "tokens": [
        {"token": "Tan Haoqiang", "weight": 7},
        {"token": "C language", "weight": 7},
        {"token": "program", "weight": 1},
        {"token": "design", "weight": 1}
    ]
}
```

## 常见问题

Q: How do I authenticate API requests to OpenSearch Query Processing endpoints?
A: Use a Bearer Token in the `Authorization` header: `Authorization: Bearer <your_token>`. Obtain the token from your Alibaba Cloud account credentials or OpenSearch console.

Q: Are these APIs asynchronous or synchronous?
A: All Query Processing management APIs (create, list, modify, delete, test) are synchronous. They return results immediately without requiring polling.

Q: Can I test a query processor before deploying it?
A: Yes. Use the `ListQueryProcessorAnalyzerResults` endpoint with a sample text to test how your query processor analyzes input. You can also set `dryRun=true` when creating or modifying a processor to validate the configuration without applying it.

Q: What types of intervention dictionaries are supported?
A: Supported types include `synonym` (for aliases), `stopword`, `correction`, `segment` (custom tokenization), `rank` (boosting), and others. Each type uses different fields in the intervention entry JSON.

Q: Do I need to specify a region when calling these APIs?
A: Yes. Use `api.aliyun.com` for China regions (e.g., cn-hangzhou) and `api.alibabacloud.com` for international regions. The region affects latency and data residency.