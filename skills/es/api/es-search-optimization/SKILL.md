---
name: es-search-optimization
description: |
  This skill covers the Elasticsearch 搜索优化 (Search Optimization) APIs for managing intervention dictionaries and their entries in Alibaba Cloud OpenSearch. It enables developers to programmatically define dictionaries (e.g., synonyms, stop words, spelling corrections) and add/delete entries to fine-tune search relevance. Common use cases include boosting product visibility, filtering irrelevant results, and customizing tokenization behavior.
  Trigger: API, SDK, 代码, code, 编程, programming, 调用, 接口, intervention dictionary, search optimization, dictionary entry, Elasticsearch optimization, optimization API, dictionary SDK, search tuning, 干预词典, 搜索调优, 词典条目, 同义词配置, 停用词过滤, 拼写纠错, 类目预测, 实体识别, 下拉提示白名单, 热搜黑名单
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [优化搜索结果相关性](../../intent/es-optimize-results/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# Elasticsearch 搜索优化 (Search Optimization)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 管理干预词典条目 (Manage Intervention Dictionary Entry) | 同步 | Create and manage entries in intervention dictionaries for search optimization. |
| 定义干预词典 (Define Intervention Dictionary) | 同步 | Set up intervention dictionaries for search result optimization. |

## API 调用模式

### 认证方式
The primary authentication method is **OpenSearch application-level access control** using HTTP Basic Authentication or signed requests via the Alibaba Cloud SDKs. For direct REST API calls:

- Use the `Authorization` header with your OpenSearch instance credentials.
- Store credentials in environment variables: `OPENSEARCH_USERNAME` and `OPENSEARCH_PASSWORD`.
- When using Alibaba Cloud SDKs (e.g., Python, Java), pass credentials via `access_key_id` and `access_key_secret`, which are sourced from `ALIBABA_CLOUD_ACCESS_KEY_ID` and `ALIBABA_CLOUD_ACCESS_KEY_SECRET`.

> Note: Some OpenSearch APIs may not require explicit authentication if accessed within a VPC or through console-managed workflows, but programmatic access should always use authenticated requests.

### 服务端点 (Endpoint)
APIs use region-specific endpoints following this pattern:
```text
https://{instance_id}.{region}.opensearch.aliyuncs.com
```

Common regions include:
- `cn-hangzhou`
- `cn-shanghai`
- `cn-beijing`

Replace `{instance_id}` with your OpenSearch instance ID and `{region}` with your deployment region.

### 同步 (Synchronous)
All operations in this domain are synchronous:
1. Send a POST or PUT request to the appropriate endpoint (e.g., `/v3/openapi/intervention-dictionaries/{dict_id}/entries`).
2. Include the JSON payload with required parameters (`cmd`, `word`, etc.).
3. Receive an immediate JSON response indicating success or failure.
4. No polling or streaming is required—results are returned in the same request.

## 参数参考

### 管理干预词典条目 (Manage Intervention Dictionary Entry)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| cmd | String | 是 | The action. Valid values: add, delete. |
| word | String | 是 | The intervention entry. |
| status | String | 否 | The state of the intervention entry. A value of ACTIVE indicates that the intervention entry takes effect. |
| created | Integer | 否 | The timestamp when the intervention entry was created. |
| updated | Integer | 否 | The timestamp when the intervention entry was last updated. |

### 定义干预词典 (Define Intervention Dictionary)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | Integer | 否 | The ID of the dictionary. |
| name | String | 否 | Name |
| type | String | 否 | Type: stopword, synonym, correction, category_prediction, ner, term_weighting, suggest_allowlist, suggest_denylist, hot_allowlist, hot_denylist, hint_allowlist, hint_denylist |
| analyzer | String | 否 | Custom tokenization. |
| created | Integer | 否 | Creation time |
| updated | Integer | 否 | Last updated |

## 代码示例

### Add Synonym Entry - JSON - all

```json
{
    "cmd": "add",
    "word": "Yang Guo",
    "created": 1536661485,
    "updated": 1537320187,
    "status": "ACTIVE",
    "relevance": {
        "100": "0",
        "200": "2"
    }
}
```

### Term Weighting Configuration - JSON - all

```json
{
  "word": "Tan Haoqiang C language program design",
  "tokens": [
    {
      "token": "Tan Haoqiang",
      "weight": 7
    },
    {
      "token": "C language",
      "weight": 7
    },
    {
      "token": "program",
      "weight": 1
    },
    {
      "token": "design",
      "weight": 1
    }
  ]
}
```

### Category Prediction Entry - JSON - all

```json
{
    "cmd": "add",
    "word": "Doubendou soy milk",
    "created": 1593429234,
    "updated": 1593429242,
    "status": "ACTIVE",
    "tokens": [{
            "tag": "category",
            "tagLabel": "Category",
            "token": "Dou",
            "order": 1
        },
        {
            "tag": "category",
            "tagLabel": "Category",
            "token": "ben",
            "order": 2
        },
        {
            "tag": "common",
            "tagLabel": "Regular word",
            "token": "soy",
            "order": 3
        },
        {
            "tag": "category",
            "tagLabel": "Category",
            "token": "milk",
            "order": 4
        }
    ]
}
```

### Define Synonym Dictionary - JavaScript - all

```javascript
{
    "id": 1,
    "name": "tongyici",
    "type": "synonym",
    "analyzer": "",
    "created": 1539158313,
    "updated": 1539158313
}
```

## 常见问题

Q: How do I authenticate API calls to the OpenSearch 搜索优化 endpoints?
A: Use HTTP Basic Auth with your OpenSearch instance username and password, or use Alibaba Cloud SDKs with your AccessKey credentials stored in `ALIBABA_CLOUD_ACCESS_KEY_ID` and `ALIBABA_CLOUD_ACCESS_KEY_SECRET`.

Q: What dictionary types are supported for search optimization?
A: Supported types include: stopword, synonym, correction, category_prediction, ner (named entity recognition), term_weighting, suggest_allowlist, suggest_denylist, hot_allowlist, hot_denylist, hint_allowlist, and hint_denylist.

Q: Are these APIs asynchronous or synchronous?
A: All 搜索优化 APIs in this domain are synchronous—you send a request and receive the result immediately in the same HTTP response.

Q: Can I update an existing intervention entry?
A: Yes, by sending an `add` command with the same `word` value—the system will treat it as an update if the entry already exists, provided the dictionary supports mutable entries.

Q: Where can I find my OpenSearch instance endpoint?
A: The endpoint follows the format `https://{instance_id}.{region}.opensearch.aliyuncs.com`. Find your `instance_id` and `region` in the Alibaba Cloud OpenSearch console under instance details.