---
name: es-text-analysis
description: |
  This skill covers Elasticsearch text processing capabilities in Alibaba Cloud OpenSearch, including creating custom analyzers, managing custom dictionaries, and defining tokenizer entries. It provides API structures and data models for fine-grained control over text analysis pipelines used in search applications. Developers can customize segmentation, tokenization, and dictionary-based enhancements for Chinese, English, Thai, Vietnamese, and e-commerce-specific text processing.
  Trigger: API, Elasticsearch dictionary, Elasticsearch text analysis, SDK, analyzer, analyzer API, analyzer SDK, code, custom analyzer, custom dictionary, dictionary API, dictionary SDK, programming, text analysis, text customization, text processing, tokenizer, user analyzer, user dict, 代码, 接口, 编程, 调用
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [优化搜索结果相关性](../../intent/es-optimize-results/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# Elasticsearch 文本处理 (Text Processing)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 创建自定义分析器 (Create Custom Analyzer) | 同步 | Define and create custom text analyzers for Elasticsearch. |
| 定义自定义分词器条目 (Define Custom Tokenizer Entry) | 同步 | Create entries for custom tokenizers in text analysis. |
| 管理自定义词典 (Manage Custom Dictionary) | 同步 | Create and manage custom dictionaries for text processing. |

## API 调用模式

### 认证方式
The primary authentication method for OpenSearch text processing APIs is **instance-level access control via HTTP Basic Authentication or instance-specific tokens**, typically managed through the Alibaba Cloud console. However, the documented API examples for `UserAnalyzer`, `UserDict`, and `UserAnalyzerEntry` do not require explicit API keys or bearer tokens in requests—they are usually invoked through internal control APIs of an OpenSearch instance.

- No standard `Authorization` header (e.g., Bearer token) is used in the provided examples.
- Credentials are implicitly handled by the OpenSearch instance endpoint, which requires network access (VPC or public IP allowlist).
- For programmatic access, ensure your client is authorized to call the OpenSearch instance’s control API endpoints (configured in the Alibaba Cloud console).

> **Recommendation**: Use HTTP calls directly to your OpenSearch instance’s control API endpoint with proper network and RAM permissions. No environment variable like `ALIBABA_CLOUD_ACCESS_KEY_ID` is needed for these specific text analysis data structure APIs.

### 服务端点 (Endpoint)
These text processing APIs are part of the **OpenSearch instance control plane** and do not use a global Alibaba Cloud endpoint. Instead, they are accessed via your **instance-specific URL**:

- Base pattern: `http://<instance-id>.<region>.opensearch.aliyuncs.com`
- Common regions: `cn-hangzhou`, `cn-shanghai`, `cn-beijing`

> Replace `<instance-id>` with your actual OpenSearch instance ID. The exact path depends on the operation (e.g., `/v3/openapi/analyses/word` for dictionary management).

### 同步 (Synchronous)
All text processing operations in this domain follow a **synchronous request-response pattern**:
1. Send a POST or PUT request with a JSON body containing the analyzer, dictionary, or entry definition.
2. The server validates and applies the configuration immediately.
3. A JSON response confirms success or returns an error.
4. No polling or async task ID is involved—changes take effect once the HTTP response is received (though activation may be pending depending on `status` field).

Key headers:
- `Content-Type: application/json`
- No special async headers (e.g., `X-DashScope-Async`) are used.

## 参数参考

### 创建自定义分析器 (Create Custom Analyzer)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | Integer | false | The ID of the custom analyzer. |
| name | String | false | Name |
| business | String | false | Basic tokenizer types: chn_standard, chn_scene_name, china_ecommerce, IT content analysis, en_min, th_standard, th_ecommerce, vn_standard, chn_community_it, General E-commerce Industry Analysis, Esports Industry: General Game Analysis, chn_edu_question. |
| dicts[] | Object | false | The custom dictionaries. For more information, see UserDict. |
| available | Boolean | false | Specifies whether the analyzer is active. |
| created | Integer | false | The timestamp when the resource was created, in seconds. |
| updated | Integer | false | The timestamp of the update. Unit: seconds. |

### 定义自定义分词器条目 (Define Custom Tokenizer Entry)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| cmd | string | true | 对条目的操作。有效值：add 和 delete。 |
| key | string | true | 条目的键。 |
| value | string | true | 分词结果。 |
| status | string | false | 状态，可以是 ACTIVE（生效中）或 PENDING_ACTIVE（待激活）。 |
| splitEnabled | boolean | false | 是否启用细粒度切块。 |
| created | integer | false | 创建时间戳。 |
| updated | integer | false | 更新时间戳。 |

### 管理自定义词典 (Manage Custom Dictionary)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | Integer | false | The dictionary ID. |
| type | String | false | Type: Segment splitting. |
| entriesLimit | Integer | false | The maximum number of entries. |
| entriesCount | Integer | false | The number of entries. |
| available | Boolean | false | Indicates whether the dictionary is active. |
| created | Integer | false | Generate a timestamp. |
| updated | Integer | false | Update timestamp. |

## 代码示例

### 创建自定义分析器 - JSON - all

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

### 定义分词器条目（添加） - JSON - all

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

### 删除分词器条目 - JSON - all

```json
{
    "cmd": "delete",
    "key": "obsolete_term",
    "value": "",
    "status": "PENDING_ACTIVE"
}
```

### 自定义词典结构示例 - JSON - all

```json
{
    "id": 123,
    "type": "segment",
    "entriesLimit": 4,
    "entriesCount": -1,
    "available": false,
    "created": 1588054131,
    "updated": 1588054131
}
```

### 使用 curl 提交自定义分析器 - Bash - cn-hangzhou

```bash
curl -X POST \
  http://your-instance.cn-hangzhou.opensearch.aliyuncs.com/v3/openapi/analyses/word \
  -H 'Content-Type: application/json' \
  -d '{
    "id": 5678,
    "name": "ecommerce_custom",
    "business": "china_ecommerce",
    "available": true
}'
```

### Python 示例：更新分词条目 - Python - all

```python
import requests
import json

url = "http://your-instance.cn-shanghai.opensearch.aliyuncs.com/v3/openapi/dictionaries/123/entries"
payload = {
    "cmd": "add",
    "key": "new_product",
    "value": "new product launch",
    "splitEnabled": True,
    "status": "ACTIVE"
}

response = requests.post(url, json=payload)
print(response.json())
```

## 常见问题

Q: Do I need an API key to call the Elasticsearch text analysis APIs in OpenSearch?
A: No. These APIs are instance-specific control plane endpoints. Authentication is handled via network access control (VPC or IP allowlist) and RAM permissions, not API keys or tokens.

Q: How do I activate a custom analyzer after creating it?
A: Set the `available` field to `true` in the analyzer definition. If using custom dictionary entries, ensure their `status` is `ACTIVE`. Some changes may require a brief propagation time.

Q: What tokenizer types are supported for Chinese text?
A: Supported business types include `chn_standard`, `chn_scene_name`, `china_ecommerce`, `chn_community_it`, `chn_edu_question`, and `General E-commerce Industry Analysis`.

Q: Can I use these APIs with standard Elasticsearch?
A: No. These APIs are specific to **Alibaba Cloud OpenSearch**, which extends Elasticsearch with proprietary text analysis features like `UserAnalyzer` and `UserDict`.

Q: Why is `entriesCount` sometimes -1 in the dictionary response?
A: A value of `-1` typically indicates that the entry count has not been computed or is unknown. Actual counts are populated after dictionary synchronization or refresh.