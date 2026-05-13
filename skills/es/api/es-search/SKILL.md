---
name: es-search
description: |
  This skill covers Elasticsearch and OpenSearch search functionality on Alibaba Cloud, including executing basic and scroll searches, configuring pagination, filtering, sorting, aggregation, result diversification, and dynamic summaries. It supports various query types (standard, suggestion, vector), ranking configurations (rough/fine sort), and advanced features like BM25 scoring, field match ratio calculation, and tag-based weighting. The skill includes SDK usage for multiple languages and REST API patterns.
  Trigger: API, BM25, Config, Elasticsearch diversification, Elasticsearch filtering, Elasticsearch query, Elasticsearch search, Elasticsearch sorting, Elasticsearch summary, PACK索引, SDK, algorithm API, category score, code, distinct API, distinct SDK, distinct clause, diverse results, diversification, dynamic parameters, dynamic query, ensure diversity, execute search, execution API, execution SDK, field match, filter API, filter SDK, filter clause, filtering, first rank, ha3engine, indexing, indexing SDK, kvpairs clause, parameterized query, perform search, post query, processor API, processor SDK, programming, query, query API, query SDK, query clause, query configuration, query execution, query processing, query processor, rank, ranking, relevance score, rest query, result customization, result diversification, result filtering, result formatting, search, search API, search SDK, search algorithm, search configuration, search documents, search filter, search functionality, search operation, search processing, search query, search setup, search sorting, search strategy, search summary, second rank, sort, sort API, sort SDK, sort clause, sorting, summary, summary API, summary SDK, synchronous, vector, 代码, 初始化配置, 动态摘要, 参数配置, 同步调用, 字段匹配, 接口, 搜索设置, 搜索语法, 搜索配置, 文档搜索, 查询DSL, 相关性排序, 相关性评分, 类别得分, 结果格式, 编程, 调用, 配置API, 配置对象, 配置类
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [优化搜索结果相关性](../../intent/es-optimize-results/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# Elasticsearch 搜索 (Search)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 执行搜索 (Execute Search) | 同步 | Perform a search query against Elasticsearch indexes. |
| 滚动搜索 (Scroll Search) | 同步 | Perform deep pagination through large result sets using scroll queries. |
| 获取搜索统计 (Get Search Statistics) | 同步 | Retrieve aggregated statistics from search results. |
| 与OpenSearch服务器交互 (Interact with OpenSearch Servers) | 同步 | Establish connections and communicate with OpenSearch servers. |
| 执行建议查询 (Execute Suggestion Query) | 同步 | Perform auto-complete or suggestion queries for search terms. |
| 配置分页 (Configure Paging) | 同步 | Set up pagination parameters for search results. |
| 构建搜索参数 (Construct Search Parameters) | 同步 | Build complex search parameter objects for queries. |
| 执行搜索查询 (Execute Search Query) | 同步 | Run a complete search query with specified parameters. |
| 搜索文档 (Search Documents) | 同步 | Search for specific documents within Elasticsearch indexes. |
| 实现迭代滚动查询 (Implement Iterative Scroll Query) | 同步 | Execute iterative scroll queries for processing large datasets. |
| 滚动查询 (Scroll Query) | 同步 | Perform scroll-based queries for batch document processing. |
| 实现搜索功能 (Implement Search Features) | 同步 | Implement comprehensive search functionality with various features. |
| 执行搜索操作 (Perform Search Operation) | 同步 | Execute a complete search operation with all necessary configurations. |
| 文档搜索 (Document Search) | 同步 | Search specifically for documents within the Elasticsearch system. |
| 搜索数据 (Search Data) | 同步 | 使用各种方式搜索 Elasticsearch 中的数据 |
| 按文本相关性排序文档 (Sort Documents by Text Relevance) | 同步 | 使用 PACK 索引根据文本相关性分数对文档进行排序 |
| 配置搜索摘要 (Configure Search Summary) | 同步 | 配置搜索结果的动态摘要显示 |
| 获取搜索结果 (Get Search Results) | 同步 | 获取搜索查询的结果 |
| 自定义文档评分 (Customize Document Scoring) | 同步 | 使用 rank 子句自定义文档的评分逻辑 |
| 移除搜索策略 (Remove Search Strategy) | 同步 | Remove a configured search strategy. |
| 更新搜索策略 (Update Search Strategy) | 同步 | Update an existing search strategy. |
| 列出排序表达式 (List Sort Expressions) | 同步 | List available sort expressions for search. |
| 描述粗排 (Describe First Rank) | 同步 | Get details of a first rank configuration. |
| 获取域名 (Get Domain) | 同步 | Retrieve domain information for search. |
| 列出查询结果 (List Query Result) | 同步 | List results from standard search queries. |
| 列出后处理查询结果 (List Post Query Result) | 同步 | List results from post-processed search queries. |
| 列出REST查询结果 (List REST Query Result) | 同步 | List results from REST API search queries. |
| 列出向量查询结果 (List Vector Query Result) | 同步 | List results from vector-based search queries. |
| 过滤文档 (Filter Documents) | 同步 | Apply filter clauses to narrow down search results. |
| 传递字段值到排序表达式 (Pass Field Values to Sort Expression) | 同步 | Use kvpairs clause to pass field values for sorting expressions. |
| 排序搜索结果 (Sort Search Results) | 同步 | Apply global sorting to search results using sort clauses. |
| 配置粗排 (Configure Rough Sort) | 同步 | Set up first-stage ranking (rough sort) for search results. |
| 配置搜索排序表达式 (Configure Search Sort Expression) | 同步 | Define second-stage ranking (fine sort) expressions for search results. |
| 过滤搜索结果 (Filter Search Results) | 同步 | Apply filter clauses to exclude unwanted results from search output. |
| 多样化搜索结果 (Diversify Search Results) | 同步 | Apply result diversification to ensure varied search output. |
| 确保结果多样化 (Ensure Diverse Results) | 同步 | Use distinct clauses to guarantee diverse search results. |
| 计算 BM25 得分 (Calculate BM25 Score) | 同步 | 使用 BM25 算法计算文档与查询的相关性得分。 |
| 计算字段匹配率 (Calculate Field Match Ratio) | 同步 | 计算查询词在文档字段中的匹配比例。 |
| 应用标签加权 (Apply Tag Weighting) | 同步 | 根据标签信息对搜索结果进行加权排序。 |
| 获取粗粒度得分 (Get Coarse-Grained Score) | 同步 | 获取搜索第一阶段的粗略相关性得分。 |
| 配置搜索参数 (Configure Search Parameters) | 同步 | 通过 Config 类设置搜索相关参数。 |
| 配置查询处理器 (Configure Query Processor) | 同步 | Set up query processors for advanced search operations. |
| 使用动态参数执行查询 (Execute Query with Dynamic Parameters) | 同步 | Run queries with dynamically configured parameters. |

## API 调用模式

### 认证方式
The primary authentication method is AccessKey-based authentication using environment variables.

- Header format: `Authorization: Bearer <access_key_secret>` (implicit in SDKs)
- Environment variable for AccessKey ID: `ALIBABA_CLOUD_ACCESS_KEY_ID`
- Environment variable for AccessKey secret: `ALIBABA_CLOUD_ACCESS_KEY_SECRET`

### 服务端点 (Endpoint)
The APIs use region-specific endpoints with the pattern: `https://{product}.{region}.aliyuncs.com`

Common regions include:
- cn-hangzhou
- cn-shanghai  
- cn-beijing

For OpenSearch applications, the endpoint is typically found on the application's details page in the OpenSearch console.

### 同步调用模式
All search operations in this domain follow a synchronous calling pattern:

1. **Initialize client**: Create an OpenSearch client with AccessKey credentials and endpoint
2. **Build parameters**: Construct search parameters using Config, SearchParams, or direct query strings
3. **Execute query**: Call the execute method with parameters to get immediate JSON/XML response
4. **Process results**: Handle the returned search results, statistics, or error messages

For SDK usage, the client handles authentication automatically when provided with AccessKey credentials. For REST API calls, authentication headers must be included manually.

## 参数参考

### 执行搜索 (Execute Search)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| appName | string | true | The name of the OpenSearch application. |
| host | string | true | The API endpoint of the OpenSearch application. |
| accesskey | string | true | The AccessKey ID read from the ALIBABA_CLOUD_ACCESS_KEY_ID environment variable. |
| secret | string | true | The AccessKey secret read from the ALIBABA_CLOUD_ACCESS_KEY_SECRET environment variable. |
| config | object | true | Configuration object for setting paging, data return format, and application name. |
| searchParams | object | true | Search parameter object containing query, filter, sort, aggregation, distinct, and other clauses. |

### 滚动搜索 (Scroll Search)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| scroll | STRING | true | The validity period of the scroll ID to be returned for the first execution of the scroll search, in units of weeks (w), days (d), hours (h), minutes (m), or seconds (s). Example: 1m. |
| search_type | STRING | true | The type of the scroll search. You need to specify this parameter only for the first execution of the scroll search. |
| scroll_id | STRING | true | The scroll ID that is returned for the scroll search. When you execute a scroll search for the first time, only a scroll ID is returned. |
| fetch_fields | STRING | false | The fields to be returned in search results. |

### 获取搜索统计 (Get Search Statistics)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| group_key | field: an attribute field | true | Specifies the name of the field for which you want to collect statistics. |
| agg_fun | built-in functions | true | Built-in function such as count(), sum(id), max(id), min(id), or distinct_count(id). |
| range | number1~number2 | false | Generates statistics based on value ranges. |
| agg_filter | filter_clause | false | Retrieves documents that meet the specified conditions. |
| max_group | INT | false | Specifies the maximum number of key-items pairs that can be returned. |

### 搜索数据 (Search Data)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| Endpoint | string | true | The domain name of the service instance in the region you want to access. |
| InstanceId | string | true | The ID of the service instance. |
| AccessUserName | string | true | The username used to construct authentication information. |
| AccessPassWord | string | true | The password used to construct authentication information. |
| Query | string | true | The search query string. |
| Cluster | string | false | The cluster identifier for the search. |
| Format | string | false | The format of the search results. |
| Hit | string | false | The number of search results to return. |
| Start | string | false | The starting index of the search results. |

## 代码示例

### Basic Search Implementation - Java - all

```java
package com.aliyun.opensearch;
import com.aliyun.opensearch.sdk.dependencies.com.google.common.collect.Lists;
import com.aliyun.opensearch.sdk.dependencies.org.json.JSONObject;
import com.aliyun.opensearch.sdk.generated.OpenSearch;
import com.aliyun.opensearch.sdk.generated.commons.OpenSearchClientException;
import com.aliyun.opensearch.sdk.generated.commons.OpenSearchException;
import com.aliyun.opensearch.sdk.generated.search.*;
import com.aliyun.opensearch.sdk.generated.search.general.SearchResult;
import com.aliyun.opensearch.search.SearchParamsBuilder;
import com.aliyun.opensearch.search.SearchResultDebug;
import java.nio.charset.Charset;
public class testSearch {
    private static String appName = "Replace with your OpenSearch application name";
    private static String host = "Replace with the API endpoint of your application";
    public static void main(String[] args) {
            // User identity information.
            // Read the AccessKey ID and AccessKey secret from environment variables. You must configure the environment variables before you run this sample code.
            String accesskey = System.getenv("ALIBABA_CLOUD_ACCESS_KEY_ID");
            String secret = System.getenv("ALIBABA_CLOUD_ACCESS_KEY_SECRET");
            
            // View the file and the default encoding format.
            System.out.println(String.format("file.encoding: %s", System.getProperty("file.encoding")));
            System.out.println(String.format("defaultCharset: %s", Charset.defaultCharset().name()));
            // Create and construct an OpenSearch object.
            OpenSearch openSearch = new OpenSearch(accesskey, secret, host);
            // Create an OpenSearchClient object and use the OpenSearch object as a constructor parameter.
            OpenSearchClient serviceClient = new OpenSearchClient(openSearch);
            // Create a SearcherClient object and use the OpenSearchClient object as a constructor parameter.
            SearcherClient searcherClient = new SearcherClient(serviceClient);
            // Define a Config object to set parameters for the config clause, such as paging, data return format, and application name.
            Config config = new Config(Lists.newArrayList(appName));
            config.setStart(0);
            config.setHits(5);
            // Set the return format to FULLJSON. Supported formats include XML, JSON, and FULLJSON.
            config.setSearchFormat(SearchFormat.FULLJSON);
            // Specify the fields to return in the search results.
            config.setFetchFields(Lists.newArrayList("id", "name", "phone", "int_arr", "literal_arr", "float_arr", "cate_id"));
            // Note: The rerank_size parameter in the config clause is set in the Rank class object.
            // Set the parameters for the kvpairs clause. In this example, the uniq plugin is added to the distinct clause to resolve the issue of inaccurate total and viewtotal values when reserved is set to false.
            //config.setKvpairs("duniqfield:cate_id");
            // Create a parameter object.
            SearchParams searchParams = new SearchParams(config);
            // Set the query clause. To combine multiple indexes for a query, merge them in setQuery. Otherwise, subsequent setQuery calls will overwrite previous ones.
            searchParams.setQuery("name:'opensearch'");
            // Set the aggregation and distinct clause.
            Distinct dist = new Distinct();
            dist.setKey("cate_id"); // Set dist_key.
            dist.setDistCount(1); // Set dist_count.
            dist.setDistTimes(1); // Set dist_times.
            dist.setReserved(false); // Set reserved.
            dist.setUpdateTotalHit(false); // Set update_total_hit.
            dist.setDistFilter("cate_id<=3"); // Set the filter condition.
            dist.setGrade("1.2"); // Set the grade.
            // The duniqfield parameter is added by specifying the kvpairs clause in the config clause.
            // Add the Distinct object parameter.
            searchParams.addToDistincts(dist);
            // Set the aggregation clause.
            Aggregate agg = new Aggregate();
            agg.setGroupKey("cate_id"); // Set group_key.
            agg.setAggFun("count()"); // Set agg_fun.
            agg.setAggFilter("cate_id=1"); // Set agg_filter.
            agg.setRange("0~10"); // Set segmented statistics.
            agg.setAggSamplerThresHold("5"); // Set the sampling threshold.
            agg.setAggSamplerStep("5"); // Set the sampling step size.
            agg.setMaxGroup("5"); // Set the maximum number of groups to return.
            // Add the Aggregate object parameter.
            //searchParams.addToAggregates(agg);
            // Example of setting multiple aggregation fields.
            Set<Aggregate> Aggregates = new HashSet();
            Aggregate aggregate1 = new Aggregate();
            aggregate1.setGroupKey("cate_id");
            aggregate1.setAggFun("count()");
            Aggregates.add(aggregate1);

            Aggregate aggregate2 = new Aggregate();
            aggregate2.setGroupKey("cate_id_1");
            aggregate2.setAggFun("count()");
            Aggregates.add(aggregate2);

            searchParams.setAggregates(Aggregates);
            // Set the biz parameter.
            Map hashMap = new HashMap();
            hashMap.put("biz","type:web");
            searchParams.setCustomParam(hashMap);
            // Set the query filter condition.
            // searchParams.setFilter("id > "0""); // You can also use the following ParamsBuilder to add a filter condition.
            // Set the sort condition.
            Sort sorter = new Sort();
            sorter.addToSortFields(new SortField("id", Order.DECREASE)); // Sort by the id field in descending order.
            sorter.addToSortFields(new SortField("RANK", Order.INCREASE)); // If the IDs are the same, sort by RANK in ascending order.
            // Example of using tag_match in sort: (The Kvpairs must be set in the config clause.)
            //sorter.addToSortFields(new SortField("tag_match("kk1",int_array,10,"max","false","false")", Order.INCREASE));
            //config.setKvpairs("kk1:10"); 

            // Add the Sort object parameter.
            searchParams.setSort(sorter);
            // Set the coarse and fine sort expressions. In this example, they are set to the default values.
            Rank rank = new Rank();
            rank.setFirstRankName("default");
            rank.setSecondRankName("default");
            rank.setReRankSize(5);// Set the number of documents for fine sorting.
            // Add the Rank object parameter.
            searchParams.setRank(rank);
            // Set the re_search parameter for re-searching.
            // strategy:threshold,params:total_hits#10 => Here, strategy:threshold indicates the policy. Only one policy is currently supported.
            // The parameter for threshold is total_hits. This means that a re-search is triggered if the total_hits of the first request is less than this value.
            Map<String, String> reSearchParams = new HashMap<String, String>();
            reSearchParams.put("re_search", "strategy:threshold,params:total_hits#10");
            // Set from_request_id for the associated search request.
            reSearchParams.put("from_request_id", "159851481919726888064081");
            //searchParams.setCustomParam(reSearchParams);
            // Set the search result summary. In this example, the SearchParamsBuilder object is used to add the summary, which is more convenient.
            Summary summ = new Summary("name");
            summ.setSummary_field("name");// The field to which the summary applies. This field must be a text field that can be tokenized.
            summ.setSummary_len("50");// The length of the snippet.
            summ.setSummary_element("em"); // The HTML tag for highlight.
            summ.setSummary_ellipsis("...");// The ellipsis for the snippet.
            summ.setSummary_snippet("1");// The number of snippets.
            // Add the Summary object parameter.
            //searchParams.addToSummaries(summ);
            
            // Add the raw_query parameter. The value must be the same as the search query.
            searchParams.setRawQuery("opensearch");
            // A utility class for SearchParams that provides more convenient operations.
            SearchParamsBuilder paramsBuilder = SearchParamsBuilder.create(searchParams);
            // Use the SearchParamsBuilder object to add a search result summary.
            paramsBuilder.addSummary("name", 50, "em", "...", 1);
            // Set the query filter condition.
            paramsBuilder.addFilter("id>=0", "AND");

            // Set the disable parameter to disable the re-search feature:
            //searchParams.putToCustomParam("disable", "re_search");
            try {
                // Execute the query and return the result. Check for exceptions based on the code and message. For information about error codes, see the Error codes document.
                SearchResult searchResult = searcherClient.execute(paramsBuilder);
                String result = searchResult.getResult();
                JSONObject obj = new JSONObject(result);
                // Print the query result.
                System.out.println(obj.toString());
                // Some users may need to debug the request URL information.
                SearchResultDebug searchdebugrst = searcherClient.executeDebug(searchParams);
                // Print the information of the last query request string.
                System.out.println(searchdebugrst.getRequestUrl());
            } catch (OpenSearchException e) {
                e.printStackTrace();
            } catch (OpenSearchClientException e) {
                e.printStackTrace();
            }
        }
}
```

### Basic Search Implementation - Python - all

```python
# -*- coding: utf-8 -*-

import time,os
from typing import Dict, Any

from Tea.exceptions import TeaException
from Tea.request import TeaRequest
from alibabacloud_tea_util import models as util_models

from BaseRequest import Config, Client


class opensearch:
    def __init__(self, config: Config):
        self.Clients = Client(config=config)
        self.runtime = util_models.RuntimeOptions(
            connect_timeout=10000,
            read_timeout=10000,
            autoretry=False,
            ignore_ssl=False,
            max_idle_conns=50,
            max_attempts=3
        )
        self.header={}

    def searchDoc(self, app_name: str, query_params: dict) -> Dict[str, Any]:
        try:
            response = self.Clients._request(method="GET", pathname=f'/v3/openapi/apps/{app_name}/search',
                                             query=query_params, headers = self.header, body=None, runtime=self.runtime)
            return response
        except TeaException as e:
            print(e)


if __name__ == "__main__":
    # Specify the endpoint of the OpenSearch API. The value does not contain the http:// prefix.
    endpoint = "<endpoint>"

    # Specify the request protocol. Valid values: HTTPS and HTTP.
    endpoint_protocol = "HTTP"

    # Specify your AccessKey pair.
    # Obtain the AccessKey ID and AccessKey secret from environment variables. 
    # You must configure environment variables before you run this code. For more information, see the "Configure environment variables" section of this topic.
    access_key_id = os.environ.get("ALIBABA_CLOUD_ACCESS_KEY_ID")
    access_key_secret = os.environ.get("ALIBABA_CLOUD_ACCESS_KEY_SECRET")

    # Specify the authentication method. Default value: access_key. A value of sts indicates authentication based on Resource Access Management (RAM) and Security Token Service (STS).
    # Valid values: sts and access_key.
    auth_type = "sts"

    # If you use authentication based on RAM and STS, you must specify the security_token parameter. You can call the AssumeRole operation of Alibaba Cloud RAM to obtain an STS token.
    security_token = "<security_token>"


    # Specify common request parameters.
    # Note: The security_token and type parameters are required only if you use the SDK as a RAM user.
    Configs = Config(endpoint=endpoint, access_key_id=access_key_id, access_key_secret=access_key_secret,
                     security_token=security_token, type=auth_type, protocol=endpoint_protocol)


    # Create an OpenSearch instance.
    ops = opensearch(Configs)
    app_name = "appname"

    # --------------- Search for documents ---------------
    
    docQuery = {
        "query": "config=start:0,hit:10,format:fulljson&&query=(default:'opensearch' AND default:'OpenSearch') OR (default:'Full-text search' AND default:'Text parsing')",
        "second_rank_name": "rank_name",
        "first_rank_name": "rank_name",
        "fetch": "qp:profile",
        "fetch_fields": "title",
    }

    res1 = ops.searchDoc(app_name=app_name, query_params=docQuery)
    print(res1)
```

### Scroll Query Implementation - PHP - all

```php
<?php
header("Content-Type:text/html;charset=utf-8");
// Import the header file.
require_once("Config.inc.php");
use OpenSearch\Client\SearchClient;
use OpenSearch\Util\SearchParamsBuilder;

$searchClient = new SearchClient($client);
// Create a SearchParamsBuilder object and specify the parameters.
$params = new SearchParamsBuilder();
// Specify the number of documents to be returned for each scroll query. You do not need to specify an offset for returned results.
$params->setHits(1);
// Specify the application name.
$params->setAppName('The application name');
// Specify a search query.
$params->setQuery("name:'Search'");
// Specify the data format of returned results. Supported formats are JSON and FULLJSON. In this example, the data format is set to FULLJSON.
$params->setFormat("fulljson");

// In OpenSearch SDK for PHP V3, scroll queries support sorting only based on a single field. The field must be of the INT type. We recommend that you configure sorting based on the primary key field. This prevents repeated document retrieval that is caused by data updates during queries.
$params->addSort('id', SearchParamsBuilder::SORT_INCREASE);

// Specify a filter condition.
$params->setFilter('id>0');

// Specify the fields to be returned.
$params->setFetchFields(array('id','name','phone','int_arr','literal_arr','float_arr','cate_id'));

// Specify a validity period for the scroll ID to be used by the next scroll query, in minutes. In this example, the value is set to 3m. You do not need to specify a scroll ID for the first scroll query. The first scroll query returns a scroll ID that can be used by the next scroll query.
 $params->setScrollExpire('3m');
// Run the query and return the results.
$ret = $searchClient->execute($params->build())->result;

for($i=0;$i<json_decode($ret)->result->viewtotal;$i++){
    // Use the scroll ID of the first scroll query as a query parameter.
    $params->setScrollId(json_decode($ret)->result->scroll_id);
    // Run the query again and return the results.
    $ret = $searchClient->execute($params->build())->result;
    // Display the returned results.
    print_r($ret.'<br/><br/>');
}
```

### Iterative Scroll Query - Java - all

```java
package com.aliyun.opensearch;

import com.aliyun.opensearch.sdk.dependencies.com.google.common.collect.Lists;
import com.aliyun.opensearch.sdk.generated.OpenSearch;
import com.aliyun.opensearch.sdk.generated.search.*;
import com.aliyun.opensearch.search.DeepPageingIterator;
import java.nio.charset.Charset;

public class testScrollIterator {

    // Scroll queries do not support the aggregate, distinct, or rank clause, but support sorting based on a single field.
    private static String appName = "The name of the OpenSearch application for which you want to implement iterative scroll queries";
    private static String tableName = "The name of the table that you want to query";
    private static String host = "The endpoint of the OpenSearch API in your region";


    public static void main(String[] args) {
        // Specify your AccessKey pair.
		// Obtain the AccessKey ID and AccessKey secret from environment variables. You must configure environment variables before you run this code.
       String accesskey = System.getenv("ALIBABA_CLOUD_ACCESS_KEY_ID");
        String secret = System.getenv("ALIBABA_CLOUD_ACCESS_KEY_SECRET");

        // View documents and the default encoding format.
        System.out.println(String.format("file.encoding: %s", System.getProperty("file.encoding")));
        System.out.println(String.format("defaultCharset: %s", Charset.defaultCharset().name()));


        // Create an OpenSearch object.
        OpenSearch openSearch = new OpenSearch(accesskey, secret, host);

        // Use the OpenSearch object as a parameter to create an OpenSearchClient object.
        OpenSearchClient serviceClient = new OpenSearchClient(openSearch);

        // Use the OpenSearchClient object as a parameter to create a SearcherClient object.
        SearcherClient searcherClient = new SearcherClient(serviceClient);

        // Create a Config object to configure the parameters of the config clause, such as the paging-related parameters, data format of returned results, and application name.
        Config config = new Config(Lists.newArrayList(appName));

        config.setStart(start); // The start parameter that you specify in the config clause does not take effect for scroll queries. The default value 0 is used.
        config.setHits(5); // Specify the number of documents to be displayed on each page. In this example, the number is set to 5.

        // Specify the data format of returned results. Supported formats are JSON and FULLJSON. In this example, the data format is set to FULLJSON.
        config.setSearchFormat(SearchFormat.FULLJSON);

        // Specify the fields to be returned.
        config.setFetchFields(Lists.newArrayList("id", "name", "phone", "int_arr", "literal_arr", "float_arr", "cate_id"));
        // Note: The rerank_size parameter of the config clause is specified by using the setReRankSize method of the Rank class.

        // Create a SearchParams object.
        SearchParams searchParams = new SearchParams(config);

        // Specify the search queries. You can specify multiple search queries to perform a query based on multiple index fields. In this case, you must specify the index fields in one setQuery call. If you specify each index field in a separate setQuery call, the last search query overwrites the preceding search queries.
        searchParams.setQuery("name:'opensearch'");

        // Specify a filter condition.
        // searchParams.setFilter("cate_id<=3"); // You can also set a filter condition by using the SearchParamsBuilder class.

		// Specify a sorting condition.
        Sort sorter = new Sort();
        sorter.addToSortFields(new SortField("id", Order.DECREASE)); // Specify a field based on which documents are sorted, and a sorting method. In this example, documents are sorted based on the id field in descending order.
 
         // Add the Sort object as a query parameter.
        searchParams.setSort(sorter);     

        // Create a DeepPaging object to implement iterative scroll queries.
        DeepPaging deep =new DeepPaging();

        // Add the DeepPaging object as a query parameter.
        searchParams.setDeepPaging(deep);

        // Use the DeepPageingIterator class to implement iterative scroll queries. This way, you do not need to specify scroll IDs.
        DeepPageingIterator pagesIterator = new DeepPageingIterator(searcherClient, searchParams);

        // Set an iteration interval, in milliseconds. The default interval is 100 milliseconds. This ensures that the paging speed is appropriate and does not place much pressure on the OpenSearch service. You can set an iteration interval based on your needs.
        // pagesIterator.setPagingIntervals(80); // The iteration interval, in milliseconds.

        // Determine whether an error has occurred based on the error code and message instead of the status information. For more information about errors, see the "Error codes" topic. 
        try{

            System.out.println("test");
            while (pagesIterator.hasNext()) {
                System.out.println("Debugging information: " + pagesIterator.next());
            }

        }catch(Exception ex){
            System.out.println("Error message: " + ex.getMessage());
        }

    }
}
```

### RESTful API Search - bash - all

```bash
curl -X POST "http://{endpoint}/{table_name}/search" -H 'Content-Type: application/json' -d'{
    "query": "",
    "filter": "",
    "config": {},
    "cluster": {},
    "aggs": [],
    "distinct": {},
    "sort": [],
    "layer": [],
    "analyzer": {},
    "cache": {},
    "summary": {},
    "rank": {},
    "kvpairs": {}
}'
```

### Document Search with Go SDK - go - all

```go
package main

import (
	"fmt"
	util "github.com/alibabacloud-go/tea-utils/service"
	"github.com/alibabacloud-go/tea/tea"
	ha3engine "github.com/aliyun/alibabacloud-ha3-go-sdk/client"
)

func main() {
	// Create a client instance to send requests.
	// The Endpoint is the domain name of the service instance in the region you want to access.
	// AccessUserName and AccessPassWord are used to construct authentication information.

	config := &ha3engine.Config{
		Endpoint:       tea.String("<Endpoint>"),
		InstanceId:     tea.String("<InstanceId>"),
		AccessUserName: tea.String("<AccessUserName>"),
		AccessPassWord: tea.String("<AccessPassWord>"),
	}

	// Create a new client to send requests.
	client, _clientErr := ha3engine.NewClient(config)

	// If an exception occurs during the NewClient process, _clientErr is returned and the error message is printed.
	if _clientErr != nil {
		fmt.Println(_clientErr)
		return
	}
	runtime := &util.RuntimeOptions{
		ConnectTimeout: tea.Int(5000),
		ReadTimeout:    tea.Int(10000),
		Autoretry:      tea.Bool(false),
		IgnoreSSL:      tea.Bool(false),
		MaxIdleConns:   tea.Int(50),
		HttpProxy:      tea.String("http://116.*.*.187:8088"),
	}

	HastringQuerySearch(client)
	HastringQuerySearchWithOptions(client, runtime)
	HaStructQuerySearch(client)
	HaStructQuerySearchWithOptions(client, runtime)
	SQLstringQuerySearch(client)
	SQLstringQuerySearchWithOptions(client, runtime)
	SQLStructQuerySearch(client)
	SQLStructQuerySearchWithOptions(client, runtime)
}
```

### BM25 Scoring Implementation - java - all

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

## 常见问题

Q: How do I handle authentication for OpenSearch API calls?
A: Use AccessKey ID and AccessKey secret from your Alibaba Cloud account. Set them as environment variables `ALIBABA_CLOUD_ACCESS_KEY_ID` and `ALIBABA_CLOUD_ACCESS_KEY_SECRET`, then pass them to the OpenSearch client constructor. The SDK handles authentication automatically.

Q: What's the difference between scroll search and regular search?
A: Regular search is limited to 5,000 results maximum, while scroll search allows deep pagination through large datasets by using a scroll ID that remains valid for a specified time period. Scroll search is ideal for batch processing or exporting large result sets.

Q: How can I ensure diverse search results?
A: Use the distinct clause with parameters like `dist_key`, `dist_count`, and `dist_times` to scatter results based on a specific field. You can also use the `distinct uniq` plugin by setting `kvpairs=duniqfield:your_field` to ensure accurate total hit counts when using distinct operations.

Q: What are the supported result formats?
A: OpenSearch supports multiple result formats including XML, JSON, and FULLJSON. FULLJSON provides additional fields like `variableValue` compared to standard JSON. Set the format using the `config` clause with `format:fulljson` or through the SDK's `setSearchFormat()` method.

Q: How do I implement custom scoring logic?
A: Use the rank clause to define custom scoring expressions for rough sort (first stage) and fine sort (second stage). You can implement complex scoring using functions like BM25, FieldMatchRatio, TagMatch, or custom Cava plugins that calculate scores based on your specific business logic.