---
name: opensearch-query
description: |
  This skill covers the OpenSearch Query Management API, specifically focusing on configuring query pagination and result formatting using the config clause. It enables developers to control the offset, number of results, output format, and ranking behavior in search queries. Common use cases include implementing paginated search UIs, optimizing ranking performance, and customizing result payloads.
  Trigger: API, SDK, 代码, code, 编程, programming, 调用, 接口, query management, pagination, result management, config clause, 分页, 查询分页, 搜索分页, hit, start, format, rerank_size, total_rank_size, OpenSearch config, 查询配置, 结果格式化, 粗排, 精排
---

# OpenSearch 查询管理 (Query Management)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 查询分页 (Query Pagination) | 同步 | Configure pagination settings for query results using config clauses. |

## API 调用模式

### 认证方式
OpenSearch 查询管理 APIs are typically invoked as part of a search request sent directly to an OpenSearch instance endpoint. Authentication is handled at the instance level and depends on how the OpenSearch instance is configured:

- For **public network access**, requests often require no explicit authentication header if the instance allows open access (not recommended for production).
- For **secure access**, Alibaba Cloud OpenSearch instances usually rely on **instance-level access control** (e.g., VPC isolation, IP whitelisting) rather than per-request API keys.
- If your OpenSearch instance is integrated with Alibaba Cloud’s security mechanisms (e.g., through API Gateway or custom middleware), follow that layer’s auth scheme.

> **Recommendation**: Most direct query examples do not include an `Authorization` header. Ensure your client is allowed by the instance’s network and access policies. Store instance endpoints securely (e.g., in environment variables like `OPENSEARCH_ENDPOINT`).

### 服务端点 (Endpoint)
The base URL follows the pattern:
```text
http(s)://{instance_id}.{region}.opensearch.aliyuncs.com
```

Common regions include:
- `cn-hangzhou`
- `cn-shanghai`
- `cn-beijing`

Replace `{instance_id}` with your actual OpenSearch instance ID.

### 同步
All query management operations (e.g., pagination via `config` clause) are performed synchronously as part of a standard HTTP POST or GET search request:

1. Construct a search query including a `config` clause with desired parameters (`start`, `hit`, etc.)
2. Send the request to the OpenSearch search endpoint (e.g., `/search`)
3. Receive the full result set in the response body immediately
4. Parse and render results in your application

No polling or streaming is involved—results are returned in a single response.

## 参数参考

### 查询分页 (Query Pagination)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| start | int | false | Specifies the offset of the first document to return. |
| hit | int | false | Specifies the maximum number of documents to return. |
| format | string | false | Specifies the format of the returned documents. The fulljson format includes extra nodes that are not in the json format, such as variableValue and sortExprValues. |
| rerank_size | int | false | You can specify the number of documents to retrieve from a single list for fine-grained ranking. |
| total_rank_size | int | false | Sets the number of documents that participate in coarse sorting. |
| default_operator | string | false | Specifies the default query operator for the current query. This parameter is supported only for dedicated instances. |

## 代码示例

### Basic Pagination - curl - all

```bash
curl -X GET "https://your-instance.cn-hangzhou.opensearch.aliyuncs.com/search" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "query=query=your_search_term&&config=start:0,hit:20,format:xml"
```

### First and Second Page - text - all

```text
# First page
config=start:0, hit:20, format:xml
# Second page
config=start:20, hit:20, format:xml
```

### Fine-Grained Reranking - text - all

```text
config=start:0, hit:20, rerank_size:1000
```

### Coarse Sorting Limit - text - all

```text
config=start:0, hit:20, total_rank_size:100
```

## 常见问题

Q: How do I implement pagination in OpenSearch?
A: Use the `start` and `hit` parameters in the `config` clause. Set `start` to `(page_number - 1) * items_per_page` and `hit` to the number of items per page.

Q: What is the difference between `rerank_size` and `total_rank_size`?
A: `total_rank_size` controls how many documents are considered during initial (coarse) ranking, while `rerank_size` specifies how many of those are passed to the fine-grained (second-stage) ranking model.

Q: Which output formats are supported?
A: Common formats include `json`, `xml`, and `fulljson`. The `fulljson` format includes additional metadata like `variableValue` and `sortExprValues` useful for debugging or advanced UI rendering.

Q: Are these parameters available in all OpenSearch instances?
A: Most parameters work on standard instances, but `default_operator` is only supported on dedicated (custom) OpenSearch instances.

Q: Do I need an API key to call the search endpoint?
A: Not typically. Access is controlled by network configuration (VPC, public IP whitelist) rather than per-request credentials. Ensure your client IP or VPC is authorized in the OpenSearch console.