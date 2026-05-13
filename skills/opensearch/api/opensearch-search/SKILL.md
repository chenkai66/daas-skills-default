---
name: opensearch-search
description: |
  This skill covers the OpenSearch Search API for managing and executing search operations on Alibaba Cloud. It includes capabilities for configuring search strategies, ranking, filtering, sorting, deduplication, snippet generation, and relevance scoring. Developers can use this skill to optimize query performance, customize result formatting, and implement advanced ranking logic using Cava scripts or built-in scoring functions.
  Trigger: search, query, ranking, relevance, filtering, sorting, deduplication, snippets, highlighting, search strategy, search policy, sort clause, filter clause, distinct clause, BM25, text relevance, field proximity, timeliness score, popularity, rough sort, second rank, custom sort script, Cava, OpenSearch, 搜索, 查询, 排序, 过滤, 去重, 片段, 高亮, 搜索策略, 业务规则, 相关性, 粗排, 精排, 自定义评分
---

# OpenSearch 搜索 (Search)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 描述查询处理器 (Describe Query Processor) | 同步 | Retrieve details of a specific query processor. |
| 列出排序表达式 (List Sort Expressions) | 同步 | Retrieve available sort expressions for search results. |
| 列出搜索策略 (List Search Strategies) | 同步 | Retrieve a list of configured search strategies. |
| 移除二次排序 (Remove Second Rank) | 同步 | Delete a second rank expression. |
| 获取域名 (Get Domain) | 同步 | Retrieve domain information for search. |
| 获取进行状态 (Get Proceeding Status) | 同步 | Check the status of ongoing search operations. |
| 列出后处理查询结果 (List Post Query Result) | 同步 | Retrieve search results after post-processing. |
| 列出查询结果 (List Query Result) | 同步 | Get raw search query results. |
| 列出REST查询结果 (List REST Query Result) | 同步 | Retrieve search results from REST API queries. |
| 管理搜索策略 (Manage Search Strategy) | 同步 | Create, get, update, and remove search strategies. |
| 优化搜索与解析结果 (Optimize Search and Parse Results) | 同步 | Optimize search process and parse query results using proper syntax. |
| 配置搜索策略 (Configure Search Strategy) | 同步 | Configure search policies and business rules. |
| 配置搜索片段 (Configure Search Snippets) | 同步 | Configure summary and highlight snippets in search results. |
| 配置搜索去重 (Configure Search Deduplication) | 同步 | Configure deduplication rules for search results. |
| 多样化搜索结果 (Diversify Search Results) | 同步 | Apply distinct clauses to ensure varied search results. |
| 过滤搜索结果 (Filter Search Results) | 同步 | Apply filter clauses to restrict search results to matching criteria. |
| 排序搜索结果 (Sort Search Results) | 同步 | Apply global sorting to search results using sort clauses. |
| 自定义排序脚本 (Custom Sort Script) | 同步 | Write custom sorting logic using Cava scripting language. |
| 配置排序表达式 (Configure Sort Expression) | 同步 | Set up first-phase ranking expressions for search results. |
| 配置搜索排序表达式 (Configure Search Sort Expression) | 同步 | Define second-phase ranking expressions for refined result sorting. |
| 计算BM25得分 (Calculate BM25 Score) | 同步 | Compute document relevance using the standard BM25 algorithm. |
| 类别得分计算 (Category Score Calculation) | 同步 | Calculate relevance scores based on document categories. |
| 计算字段邻近度 (Calculate Field Proximity) | 同步 | Measure how close query terms appear within document fields. |
| 计算搜索相关性比率 (Calculate Search Relevance Ratio) | 同步 | Determine relevance using minimum sliding window techniques. |
| 计算文本相关性得分 (Calculate Text Relevance Score) | 同步 | Evaluate text relevance between queries and documents. |
| 获取粗排得分 (Retrieve Rough Sort Score) | 同步 | Access first-phase ranking scores for initial result filtering. |
| 自定义搜索评分 (Custom Search Scoring) | 同步 | Implement popularity-based scoring for search results. |
| 计算时效性得分 (Calculate Timeliness Score) | 同步 | Score documents based on their recency or time-related factors. |
| 设置实体类型优先级 (Set Entity Type Priority) | 同步 | Configure priority settings for different entity types in ranking. |

## API 调用模式

### 认证方式
The primary authentication method is Bearer Token authentication.

- Use the header: `Authorization: Bearer <your_api_key>`
- Store your API key in the environment variable: `ALIBABA_CLOUD_ACCESS_KEY_ID` (or use the OpenSearch console to obtain an API key)
- All API requests must include this header for authorization

### 服务端点 (Endpoint)
OpenSearch APIs use region-specific endpoints with the following pattern:

`https://api.aliyun.com/api/OpenSearch/2017-12-25/{Action}` (China regions)  
`https://api.alibabacloud.com/api/OpenSearch/2017-12-25/{Action}` (International regions)

For HA3 query APIs (search execution), use:
`https://api.aliyun.com/openapi/ha3/instances/{instanceId}/query`  
`https://api.aliyun.com/openapi/ha3/instances/{instanceId}/rest-query`

Common regions include: cn-hangzhou, cn-shanghai, cn-beijing

### 同步调用模式
All OpenSearch Search APIs follow a synchronous request-response pattern:

1. Construct an HTTP request with the appropriate method (GET, POST, PUT, DELETE)
2. Include the `Authorization: Bearer <token>` header
3. For GET requests, pass parameters as URL path variables or query parameters
4. For POST/PUT requests, include a JSON body when required
5. Receive an immediate JSON response with results or status information
6. Handle errors using standard HTTP status codes (4xx for client errors, 5xx for server errors)

No polling or asynchronous handling is required since all operations complete synchronously.

## 参数参考

### 管理搜索策略 (Manage Search Strategy)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| appGroupIdentity | string | 是 | The name of the application. |
| appId | string | 是 | The version number. |
| strategyName | string | 是 | The name of the strategy (for get/remove/update). |
| body | SearchStrategy | 否 | The search strategy configuration object. |

### 配置搜索策略 (Configure Search Strategy)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| name | String | 是 | The name of the search policy. |
| description | String | 否 | The description of the search policy. |
| searchConfigs | Object[] | 是 | Details of the search policy including queryType, firstRankName, secondRankName, and mergeProportion. |
| mergeConfig | Object | 是 | Details of the merging policy containing rankName and docCount. |
| isDefault | Boolean | 否 | Indicates whether the search policy is the default one. |

### 配置搜索片段 (Configure Search Snippets)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| summary_field | String | 是 | The field from which summaries are extracted. |
| summary_len | int | 否 | The maximum length of each summary snippet, in bytes. |
| summary_element | String | 否 | The HTML element used to wrap matched keywords in summary snippets. |
| summary_ellipsis | String | 否 | The string used to indicate truncated content in summary snippets. |
| summary_snippet | int | 否 | The maximum number of summary snippets returned per query. |

### 配置搜索去重 (Configure Search Deduplication)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| key | String | 是 | The attribute field used for deduplication. Must be an attribute field. |
| distCount | int | 否 | The number of documents extracted each time. |
| distTimes | int | 否 | Number of times distinct extraction is applied. |
| reserved | boolean | 否 | Controls whether documents that exceed the distCount limit are kept or discarded. |
| updateTotalHit | boolean | 否 | Controls whether the count of discarded documents is subtracted from totalHits. |
| distFilter | String | 否 | A filter expression for documents excluded from extraction. |
| grade | double | 否 | The threshold value for distinct extraction. |

### 自定义排序脚本 (Custom Sort Script)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| params | OpsScorerInitParams | 是 | Initialization parameters for the scorer. |
| indexName | CString | 是 | The index name (must be a constant). |
| fieldName | CString | 是 | The field name within the index (must be a constant). |

### 计算BM25得分 (Calculate BM25 Score)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| params | OpsScorerInitParams | 是 | Initialization parameters. |
| indexName | CString | 是 | The index name (must be a constant). |
| fieldName | CString | 是 | The field name (must be TEXT or SHORT_TEXT type). |
| opName | CString | 是 | Aggregation method: sum (default) or max. |
| paramK | double | 是 | Value for the K parameter (default: 2.0). |
| paramB | double | 是 | Value for the B parameter (default: 0.1). |
| paramC | double | 是 | Value for the C parameter (default: 0.7). |
| avgFieldLength | double | 是 | Average length of the field (default: 20). |

## 代码示例

### 配置搜索片段 - Java - all

```java
Summary summary = new Summary("content")   // extract snippets from the "content" field
    .setSummary_len(200)                   // limit each snippet to 200 bytes
    .setSummary_snippet(3)                 // return up to 3 snippets per query
    .setSummary_element("em")             // wrap matched keywords in <em> tags
    .setSummary_ellipsis("...");           // append "..." when content is truncated
```

### 自定义排序脚本 - Java - all

```java
package users.scorer;
import cava.lang.CString;
import com.aliyun.opensearch.cava.framework.OpsScoreParams;
import com.aliyun.opensearch.cava.framework.OpsScorerInitParams;
import com.aliyun.opensearch.cava.framework.OpsRequest;
import com.aliyun.opensearch.cava.framework.OpsKvPairs;
import com.aliyun.opensearch.cava.framework.OpsDoc;
import com.aliyun.opensearch.cava.features.similarity.TextRelevance;

class BasicSimilarityScorer {
    TextRelevance _textRelevance; // Scoring feature declared as a member variable

    boolean init(OpsScorerInitParams params) {
        if (!params.getDoc().requireAttribute("shop_margin")) { // Declare attribute fields used in score()
            return false;
        }
        _textRelevance = TextRelevance.create(params, "default", "name"); // Initialize scoring feature once
        return true;
    }

    double score(OpsScoreParams params) {
        float shopMargin = params.getDoc().docFieldFloat("shop_margin"); // Read document field
        float textScore = _textRelevance.evaluate(params);               // Evaluate scoring feature
        double score = textScore * 30.0 + shopMargin;
        return score;
    }
}
```

### 计算BM25得分 - Java - all

```java
package users.scorer;
import com.aliyun.opensearch.cava.framework.OpsScoreParams;
import com.aliyun.opensearch.cava.framework.OpsScorerInitParams;
import com.aliyun.opensearch.cava.features.similarity.fieldmatch.BM25;

class BasicSimilarityScorer {
    BM25 _f1;
    boolean init(OpsScorerInitParams params) {
        _f1 = BM25.create(params, "text_index", "text");
        _f1.setParamK(3);
        _f1.setParamB(0.5);
        _f1.setParamC(1.2);
        _f1.setFieldAvgLength(30);
        return true;
    }

    double score(OpsScoreParams params) {
        return _f1.evaluate(params);
    }
};
```

### REST查询结果 - Python - all

```python
import requests

url = 'https://api.aliyun.com/openapi/ha3/instances/{instanceId}/rest-query'
headers = {'Content-Type': 'application/json'}
response = requests.post(url, headers=headers)
print(response.text)
```

### 过滤搜索结果 - JavaScript - all

```javascript
query=default:'Zheda' AND category_search:'2'   // An index field named category_search was created for the category field.
// or
 query=default:'Zheda'&&filter=category=2
```

### 排序搜索结果 - SQL - all

```sql
query=default:'Grandma's house'&&sort=+distance(lon,lat,"120.34256","30.56982")
```

### 多样化搜索结果 - JavaScript - all

```javascript
query=default:'Zhejiang University'&&filter=create_time>1402301230&&distinct=dist_key:company_id,dist_count:2,dist_times:10
```

### 计算时效性得分 - Java - all

```java
package users.scorer;
import com.aliyun.opensearch.cava.framework.OpsScoreParams;
import com.aliyun.opensearch.cava.framework.OpsScorerInitParams;
import com.aliyun.opensearch.cava.framework.OpsRequest;
import com.aliyun.opensearch.cava.framework.OpsDoc;
import com.aliyun.opensearch.cava.features.Time;

class BasicSimilarityScorer {
    boolean init(OpsScorerInitParams params) {
        return true;
    }

    double score(OpsScoreParams params) {
        long current = Time.now() - 1;
        double score = Time.timeliness(current);
        return score;
    }
}
```

## 常见问题

Q: How do I authenticate my OpenSearch API requests?
A: Use Bearer Token authentication by including the header `Authorization: Bearer <your_api_key>` in all requests. Your API key can be obtained from the Alibaba Cloud console.

Q: What's the difference between first-phase (rough sort) and second-phase (fine sort) ranking?
A: First-phase ranking (rough sort) performs initial document scoring and filtering for performance, while second-phase ranking (fine sort) applies more complex scoring logic to the top N results from the first phase for higher relevance quality.

Q: How can I implement custom scoring logic in OpenSearch?
A: You can write custom scoring logic using Cava scripts, which support various built-in features like BM25, TextRelevance, CategoryScore, Popularity models, and Time-based scoring. These scripts are deployed as fine sort expressions.

Q: What are the common query syntax patterns for filtering and sorting?
A: Use `filter=field=value` for exact matches, `filter=field>value` for range queries, and `sort=+field` (ascending) or `sort=-field` (descending) for sorting. Complex expressions support arithmetic operations and functions like distance().

Q: How do I configure result deduplication to show diverse results?
A: Use the distinct clause with parameters like `dist_key` (field to deduplicate on), `dist_count` (documents per group), and `dist_times` (sampling rounds). For example: `distinct=dist_key:company_id,dist_count:2,dist_times:10`.