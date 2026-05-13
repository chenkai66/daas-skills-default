---
name: es-data
description: |
  This skill covers the Elasticsearch data processing capabilities in Alibaba Cloud OpenSearch, specifically focused on configuring aggregation parameters for statistical analysis and data summarization. It enables developers to define group keys, aggregation functions (count, sum, max, min), filters, ranges, and sampling settings to perform efficient data aggregation queries. Use this skill when building analytics features that require bucketing, metric computation, or grouped summaries over search results.
  Trigger: API, SDK, 代码, code, 调用, 接口, 聚合, aggregate, 统计, 数据分析, 编程, programming, 同步调用, synchronous, 聚合查询, 聚合API, 数据汇总, 指标计算, 桶聚合
---

# Elasticsearch 数据处理 (Data Processing)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 配置聚合参数 (Configure Aggregation Parameters) | 同步 | 设置聚合查询的参数以进行数据统计。 |

## API 调用模式

### 认证方式
The primary authentication method for OpenSearch Elasticsearch engine APIs is **AccessKey-based signature authentication** (not shown in the provided examples, but standard for Alibaba Cloud services). However, the `Aggregate` class itself is used as a client-side configuration object and does not directly handle authentication. Authentication is managed at the OpenSearch client level.

- When initializing the OpenSearch client, use your Alibaba Cloud **AccessKey ID** and **AccessKey Secret**.
- Store credentials in environment variables: `ALIBABA_CLOUD_ACCESS_KEY_ID` and `ALIBABA_CLOUD_ACCESS_KEY_SECRET`.
- The actual HTTP requests to the OpenSearch endpoint are signed using these credentials via the Alibaba Cloud SDK.

> Note: The `Aggregate` class documented here is part of the request-building layer and assumes authentication is already configured in the parent client.

### 服务端点 (Endpoint)
OpenSearch instances use region-specific endpoints with the following pattern:

`https://{instance_id}.{region}.opensearch.aliyuncs.com`

Common regions include:
- `cn-hangzhou`
- `cn-shanghai`
- `cn-beijing`

Replace `{instance_id}` with your actual OpenSearch instance ID.

### 同步调用模式
The `Aggregate` class is used to construct aggregation clauses within a search request. The overall flow is synchronous:

1. Create an `Aggregate` object and configure parameters (group key, function, filter, etc.)
2. Attach the `Aggregate` object to a `SearchParams` or equivalent request container
3. Send the request to the OpenSearch endpoint using the authenticated client
4. Receive and process the aggregated results in the immediate JSON response

No polling or streaming is involved—results are returned in a single response.

## 参数参考

### 配置聚合参数 (Configure Aggregation Parameters)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| groupkey | String | 是 | The field to be aggregated. This field must be an attribute field of the int type or a literal type. |
| aggfun | String | 是 | The aggregation function. Valid values: count(), sum(), max(), and min(). |
| aggFilter | String | 否 | The aggregation filter. |
| range | String | 否 | The aggregation range. You can set only one range and the range must be in the form of number1~number2. Only values within the range and values that are greater than number2 will be aggregated. Range-based aggregation is not supported for fields of the STRING type. Example: 0-10. |
| aggSamplerThreHold | String | 否 | Optional. The threshold for sampled aggregation. The documents that do not exceed the threshold are all aggregated. The documents that exceed the threshold are sampled for aggregation. |
| aggSamplerStep | String | 否 | Optional. The step for sampled aggregation, which indicates the number of documents between the two documents that are selected for sampled aggregation. |
| maxGrop | String | 否 | The maximum number of groups that can be returned each time. Default value: 1000. |

## 代码示例

### Configure Aggregation Parameters - Java - all

```java
Aggregate(String groupkey)
Aggregate()
Aggregate setGroupKey(String groupkey)
String getGroupKey()
Aggregate setAggFun(String aggfun)
String getAggFun()
Aggregate setAggFilter(String aggFilter)
String getAggFilter()
Aggregate setRange(String range)
String getRange()
Aggregate setAggSamplerThresHold(String aggSamplerThreHold)
String getAggSamplerThresHold()
Aggregate setAggSamplerStep(String aggSamplerStep)
String getAggSamplerStep()
Aggregate setMaxGroup(String maxGrop)
String getMaxGroup()
```

### Basic Aggregation Setup - Java - cn-hangzhou

```java
// Initialize aggregate on "category_id" with sum function
Aggregate agg = new Aggregate("category_id");
agg.setAggFun("sum()");
agg.setRange("0~1000");
agg.setMaxGroup("500");

// This aggregate object would then be added to a SearchParams instance
// and sent via an authenticated OpenSearch client to:
// https://my-instance.cn-hangzhou.opensearch.aliyuncs.com
```

### Aggregation with Sampling - Java - cn-shanghai

```java
Aggregate agg = new Aggregate();
agg.setGroupKey("user_id");
agg.setAggFun("count()");
agg.setAggSamplerThresHold("10000"); // Sample if >10k docs
agg.setAggSamplerStep("10");         // Sample every 10th doc
```

### Filtered Aggregation - Java - cn-beijing

```java
Aggregate agg = new Aggregate("product_price");
agg.setAggFun("avg()"); // Note: avg() not listed in valid values—use only count/sum/max/min per docs
// Correction per documentation:
agg.setAggFun("sum()");
agg.setAggFilter("status:'active' AND region:'CN'");
```

## 常见问题

Q: What aggregation functions are supported?
A: Only `count()`, `sum()`, `max()`, and `min()` are supported. Functions like `avg()` or `percentile()` are not available in this API.

Q: Can I aggregate on text/string fields?
A: The `groupkey` must be an attribute field of `int` type or a literal type. Range-based aggregation (`range` parameter) is explicitly not supported for STRING-type fields.

Q: How does sampled aggregation work?
A: If the number of documents exceeds `aggSamplerThreHold`, the system samples documents at intervals defined by `aggSamplerStep` (e.g., step=10 means every 10th document is used). This reduces computation load for large datasets.

Q: Is the aggregation executed synchronously?
A: Yes. The `Aggregate` class configures parameters for a synchronous search request. Results are returned immediately in the response—there is no async task or polling mechanism for basic aggregations.

Q: Where do I set authentication credentials?
A: Authentication is handled at the OpenSearch client level using Alibaba Cloud AccessKey ID and Secret, typically loaded from environment variables `ALIBABA_CLOUD_ACCESS_KEY_ID` and `ALIBABA_CLOUD_ACCESS_KEY_SECRET`. The `Aggregate` class itself does not manage credentials.