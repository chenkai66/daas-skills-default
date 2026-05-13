---
name: es-serialization
description: |
  This skill covers data serialization and deserialization capabilities in Alibaba Cloud Elasticsearch (OpenSearch Retrieval Engine Edition), enabling developers to parse and work with query results in multiple formats including JSON, XML, and Protocol Buffers (ProtoBuf). It provides guidance on result structure, field interpretation, and format selection for search responses. Developers can use this skill to correctly extract and process search results based on their application's needs.
  Trigger: API, SDK, 代码, code, 编程, programming, 调用, 接口, ProtoBuf, JSON格式, XML格式, 结果解析, 反序列化, 结果格式, 数据序列化, serialization, deserialization, query results, response format, PBResults, format parameter, hit parsing, aggregate results, error handling, trace info
---

# Elasticsearch 数据序列化 (Data Serialization)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 反序列化 ProtoBuf 结果 (Deserialize ProtoBuf Results) | 同步 | 解析 ProtoBuf 格式的查询结果 |
| 获取 JSON 格式搜索结果 (Get Search Results in JSON Format) | 同步 | 获取 JSON 格式的查询结果 |
| 查询 XML 格式结果 (Query Results in XML Format) | 同步 | 获取 XML 格式的查询结果 |

## API 调用模式

### 认证方式
The primary authentication method is **none** for result parsing — these are client-side deserialization capabilities, not direct API calls requiring credentials. However, when making the original search request to OpenSearch Retrieval Engine Edition, use standard Alibaba Cloud authentication:

- Include the header: `Authorization: Bearer <your_access_token>` or use signature-based auth via SDK
- Store credentials in environment variables such as `ALIBABA_CLOUD_ACCESS_KEY_ID` and `ALIBABA_CLOUD_ACCESS_KEY_SECRET`
- For result parsing itself (this skill’s focus), no authentication is needed — it operates on already-retrieved response bodies

### 服务端点 (Endpoint)
These serialization formats are returned from standard OpenSearch Retrieval Engine Edition search endpoints. The base URL pattern is:

`https://opensearch.{region}.aliyuncs.com`

Common regions include:
- cn-hangzhou
- cn-shanghai
- cn-beijing

To receive results in a specific format, include the `format` parameter in your search request (e.g., `format=json`, `format=protobuf`, or omit for default XML).

### 同步
All data serialization formats are delivered synchronously as part of the immediate HTTP response to a search query:
1. Send a search request to the OpenSearch endpoint with the desired `format` parameter
2. Receive a complete response body in the specified format (JSON, XML, or ProtoBuf binary)
3. Parse the response using appropriate libraries (e.g., `json.loads()` for JSON, DOM parser for XML, or generated ProtoBuf classes for binary data)
4. Extract fields such as `totalHits`, `items`, `attribute`, `property`, `facet`, and `errors` as needed

No polling or streaming is involved — the full result set is returned in one response.

## 参数参考

### 获取 JSON 格式搜索结果 (Get Search Results in JSON Format)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| format | string | 否 | Specifies the output format of the query result. Set to 'json' to return results in JSON format. |

## 代码示例

### JSON 格式搜索结果结构 - json - all

```json
{
    "result":{
        "searchtime":0.001,
        "totalHits":10,
        "numHits":10,
        "coveredPercent": 100.0,
        "items":[
            {
                "fields":{
                    "normal_key":"normal_value",
                    "multi_key":"valuetvalue1"
                },
                "property":{
                    "property_normal_key":"property_normal_value",
                    "property_multi_key":"valuetvalue1"
                },
                "attribute":{
                    "int_key":[
                        1,
                        2
                    ],
                    "double_key":[
                        1.1,
                        2.1
                    ],
                    "string_key":[
                        "1",
                        "2"
                    ],
                    "multi_key_attr":[
                        "valueu001Dvalue"
                    ]
                },
                "variableValue":{
                    "variable_int_key":[
                        1,
                        2
                    ],
                    "variable_double_key":[
                        1.1,
                        2.1
                    ],
                    "variable_string_key":[
                        "1",
                        "2"
                    ],
                    "variable_multi_key_attr":[
                        "valueu001Dvalue"
                    ]
                },
                "sortExprValues":[
                    "1.001",
                    "1.002"
                ],
                "tracerInfo":"tracer for hit"
            }
        ],
        "facet":[
            {
                "key":"expr1",
                "items":[
                    {
                        "value":"key1",
                        "sum":"4444",
                        "count":"123"
                    },
                    {
                        "value":"key2",
                        "sum":"5555",
                        "count":"345"
                    }
                ]
            }
        ]
    },
    "errors":[
        {
            "code":1,
            "message":"error"
        }
    ],
    "tracer":"trace infon"
}
```

### XML 格式标准查询结果 - xml - all

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Root>
<TotalTime>0.003</TotalTime>
<SortExprMeta><![CDATA[-RANK]]></SortExprMeta>
<hits numhits="1" totalhits="8" coveredPercent="100.00">
	<hit cluster_name="simple4" hash_id="0" docid="15">
		<fields></fields>
		<property></property>
		<attribute></attribute>
		<variableValue></variableValue>
		<sortExprValues>0.25</sortExprValues>
		<trace_info></trace_info>
	</hit>
	<metaHit metaHitKey=""></metaHit>
</hits>
<AggregateResults>
	<AggregateResult key='company_id'>
	</AggregateResult>
</AggregateResults>
<Error>
	<ErrorCode>0</ErrorCode>
	<ErrorDescription></ErrorDescription>
</Error>
<Request_Trace>
</Request_Trace>
<fromCache></fromCache>
</Root>
```

### XML 格式带主键的查询结果 - xml - all

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Root>
<TotalTime>0.002</TotalTime>
<SortExprMeta><![CDATA[-RANK]]></SortExprMeta>
<hits numhits="1" totalhits="8" coveredPercent="100.00">
	<hit cluster_name="simple4" hash_id="0" docid="15" gid="simple4_0_0_0_15" pk="00000000000000004d8a42e58ec9d95d">
		<fields></fields>
		<property></property>
		<attribute></attribute>
		<sortExprValues>0.25</sortExprValues>
		<trace_info></trace_info>
	</hit>
</hits>
<AggregateResults>
</AggregateResults>
<Error>
	<ErrorCode>0</ErrorCode>
	<ErrorDescription></ErrorDescription>
</Error>
<Request_Trace>
</Root>
```

### ProtoBuf 结果定义 (PBResult.proto) - protobuf - all

```protobuf
package isearch.common;
option cc_enable_arenas = true;

message PBAttrKVPair {
    optional string key = 1;
    repeated int64 int64Value = 2;
    repeated double doubleValue = 3;
    repeated bytes bytesValue = 4;
}

enum ValueType {
    ATTRIBUTE_TYPE = 0;
    VARIABLE_VALUE_TYPE = 1;
}

message PBInt64Attribute {
    optional string key = 1;
    optional ValueType type = 2;
    repeated int64 int64Value = 3;
    repeated uint32 offset = 4;
}

message PBDoubleAttribute {
    optional string key = 1;
    optional ValueType type = 2;
    repeated double doubleValue = 3;
    repeated uint32 offset = 4;
}

message PBBytesAttribute {
    optional string key = 1;
    optional ValueType type = 2;
    repeated bytes bytesValue = 3;
    repeated uint32 offset = 4;
}

message SortExprssionMeta {
    optional bool sortFlag = 1;
    optional string sortExprName = 2;
}

message PBSortValues {
    optional uint32 dimensionCount = 1;
    repeated double sortValues = 2;
    repeated SortExprssionMeta sortExprMetas = 3;
}

message PBKVPair {
    optional string key = 1;
    optional bytes value = 2;
}

message PBResult
{
    optional uint64 totalTime = 1;
    optional PBHits hits = 2;
    repeated PBAggregateResults aggResults = 3;
    repeated PBErrorResult errorResults = 4;
    optional bytes tracer = 5;
    optional bool fromCache = 6;
    optional PBMatchDocs matchDocs = 7;
    repeated PBMetaMap metaMap = 8;
}

message PBMatchDocs
{
    optional uint32 numMatchDocs = 1;
    optional uint32 totalMatchDocs = 2;
    repeated string clusterNames = 3;
    repeated uint32 clusterIds = 4;
    repeated uint32 hashids = 5;
    repeated uint32 docids = 6;
    repeated int32 fullIndexVersions = 7;
    repeated int32 indexVersions = 8;
    repeated uint64 pkHighers = 9;
    repeated uint64 pkLowers = 10;
    repeated uint32 searcherIps = 11;
    repeated bytes tracers = 12;
    repeated PBInt64Attribute int64AttrValues = 13;
    repeated PBDoubleAttribute doubleAttrValues = 14;
    repeated PBBytesAttribute bytesAttrValues = 15;
    optional PBSortValues sortValues = 16;
}

message PBHits
{
    optional uint32 numhits = 1;
    optional uint32 totalHits = 2;
    repeated PBHit hit = 3;
    repeated PBMetaHitMap metaHitMap = 4;
    optional double coveredPercent = 5;
    repeated SortExprssionMeta sortExprMetas = 6;
}

message PBHit {
    optional string clusterName = 1;
    optional uint32 hashid = 2;
    optional uint32 docid = 3;
    optional int32 fullIndexVersion = 4;
    optional int32 indexVersion = 5;
    optional uint64 pkHigher = 6;
    optional uint64 pkLower = 7;
    repeated PBAttrKVPair attributes = 8;
    repeated PBAttrKVPair variableValues = 9;
    repeated PBKVPair summary = 10;
    repeated PBKVPair property = 11;
    repeated string sortValues = 12;
    optional bytes tracer = 13;
    optional uint32 searcherIp = 14;
    optional string rawPk = 15;
    optional bytes summaryBytes = 16;
}

message PBMetaHitMap
{
    optional string metaHitKey = 1;
    repeated PBKVPair metaHitValue = 2;
}

message PBAggregateResults
{
    optional string aggregateKey = 1;
    repeated PBAggregateValue aggregateValue = 2;
}

message PBAggregateValue
{
    optional string groupValue = 1;
    repeated PBKVPair funNameResultPair = 2;
}

message PBErrorResult
{
    optional string partitionId = 1;
    optional string hostName = 2;
    optional uint32 errorCode = 3;
    optional string errorDescription = 4;
}

message PBMetaMap
{
    optional string metaKey = 1;
    repeated PBKVPair metaValue = 2;
}
```

### XML 聚合结果示例 - xml - all

```xml
<AggregateResults>
  <AggregateResult key='company_id'>
          <group value='1'><max>1</max><min>0</min></group>
          <group value='2'><max>3</max><min>1</min></group>
  </AggregateResult>
</AggregateResults>
```

## 常见问题

Q: How do I specify the response format for my OpenSearch query?
A: Include the `format` parameter in your search request URL or body. Valid values are `json`, `protobuf`, or omit it to get XML (default). For example: `GET /search?query=...&format=json`.

Q: What libraries should I use to parse ProtoBuf results from OpenSearch?
A: You must first compile the provided `PBResult.proto` file using the Protocol Buffers compiler (`protoc`) for your target language (e.g., Python, Java, C++). Then use the generated classes to deserialize the binary response body.

Q: Why are some fields like `attribute` and `variableValue` arrays in JSON results?
A: These fields support multi-valued attributes. Even single values are returned as arrays for consistency. The `multi_key_attr` uses a special delimiter (`\x1D`) to separate values within a single string element.

Q: Are there size limits for serialized results in different formats?
A: Yes, all formats are subject to the same OpenSearch engine limits on result size and document count. ProtoBuf is typically more compact than JSON or XML, which may help reduce bandwidth usage for large result sets.

Q: Can I mix formats in a single application?
A: Yes — you can request different formats for different queries based on your processing needs. For example, use JSON for debugging and ProtoBuf for production performance-critical paths.