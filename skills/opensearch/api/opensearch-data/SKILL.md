---
name: opensearch-data
description: |
  This skill covers OpenSearch Data Management APIs for managing data collections, data sources, database schemas, and document operations. It includes capabilities for listing databases and tables, retrieving schema metadata, pushing documents, batch exporting via scroll queries, and validating/synchronizing data sources. Use this for building data pipelines, ETL workflows, CDC, schema introspection, and bulk document ingestion or export.
  Trigger: API, CDC, ETL, SDK, SQL schema, batch export, batch processing, code, data collection, data ingestion, data pipeline, data processing, data replication, data source, data sync, data validation, database, database structure, document, export document, iterative query, metadata, programming, push document, schema, schema sync, scroll export, scroll query, synchronization, table field, table schema, upload document, 代码, 接口, 编程, 调用
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [管理数据源](../../intent/opensearch-manage-sources/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# OpenSearch 数据管理 (Data Management)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 管理数据集合 (Manage Data Collection) | 同步 | Describe, list, and remove data collections. |
| 管理数据源 (Manage Data Source) | 同步 | Create, get, list, validate, and modify data sources and their deployments. |
| 列出数据源表 (List Data Source Tables) | 同步 | Retrieve tables available in a data source. |
| 列出数据源表字段 (List Data Source Table Fields) | 同步 | Retrieve fields/columns of tables in a data source. |
| 获取数据库模式 (Get Database Schema) | 同步 | Retrieve the schema structure of a database. |
| 列出数据库 (List Databases) | 同步 | Get a list of available databases. |
| 推送文档 (Push Documents) | 同步 | Upload or push documents into an OpenSearch index. |
| 批量导出文档 (Batch Export Documents) | 同步 | Export large sets of documents using scroll-based methods. |
| 列出模式 (List Schemas) | 同步 | Retrieve available schemas for data synchronization. |
| 滚动查询 (Scroll Query) | 同步 | Implement iterative scroll queries for large dataset processing. |

## API 调用模式

### 认证方式
The primary authentication method is **Bearer Token** via the `Authorization` header.

- Use the header: `Authorization: Bearer <your_api_key>`
- Store your credential in the environment variable: `ALIBABA_CLOUD_ACCESS_KEY_ID` and `ALIBABA_CLOUD_ACCESS_KEY_SECRET` for SDK usage, or obtain a token for direct API calls.
- Some SDK-based document operations use AccessKey/Secret directly in client initialization instead of Bearer tokens; prefer SDK patterns when available.

### 服务端点 (Endpoint)
APIs use region-specific endpoints with two base domains:

- China regions: `https://api.aliyun.com`
- International regions: `https://api.alibabacloud.com`

Common regions include `cn-hangzhou`, `cn-shanghai`, and `cn-beijing`.

For document operations (push, scroll), use the regional OpenSearch endpoint directly (e.g., `https://opensearch.cn-hangzhou.aliyuncs.com`).

### 同步
All functions in this domain use synchronous calling patterns:
- Send a single HTTP request (GET, POST, PUT, or DELETE)
- Receive a complete JSON response immediately
- No polling or streaming is required
- For scroll-based exports and queries, multiple sequential requests are made using a `scroll_id`, but each individual request/response is synchronous

## 参数参考

### 管理数据集合 (Manage Data Collection)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| appGroupIdentity | string | true | The name of the application. |
| dataCollectionIdentity | string | true | The ID of the data collection. |
| pageNumber | integer | false | The page number. The default value is 1. |
| pageSize | integer | false | The number of entries to return on each page. The default value is 10. |

### 管理数据源 (Manage Data Source)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| instanceId | string | true | The instance ID. |
| dataSourceName | string | false | The name of the data source. |
| dryRun | boolean | false | Specifies whether to perform a dry run to check the request. Valid values: true and false. |
| deployName | string | true | The data center. |
| generationId | integer | false | The full index version. |
| body | object | false | The request body. |

### 列出数据源表 (List Data Source Tables)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| dataSourceType | string | true | The data source type. Supported values: rds, polardb, odps, mysql, drds. |
| params | string | true | The parameters for the data source. The value must be a URL-encoded JSON string. |

### 列出数据源表字段 (List Data Source Table Fields)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| dataSourceType | string | true | The type of the data source. |
| params | string | true | The parameters for the data source. The value must be a URL-encoded JSON string. |
| rawType | boolean | false | Specifies whether to return the original field types of the data source. |

### 获取数据库模式 (Get Database Schema)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| instanceId | string | true | The ID of the instance. |
| database | string | true | The name of the database. |
| tableName | string | true | The name of the table. |

### 列出数据库 (List Databases)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| instanceId | string | true | The instance ID. |

### 推送文档 (Push Documents)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| cmd | string | true | Operation to perform: ADD to create or update a document, DELETE to remove it |
| fields | map | true | Map of document fields. Must include the primary key field. Encode all document content in UTF-8. |
| timestamp | integer | false | Controls update order when multiple updates target the same primary key. If omitted, OpenSearch processes updates in the order it receives them. |
| appName | string | true | The name or ID of the application to which you want to upload the documents. |
| tableName | string | true | The name of the table to which you want to upload the documents. |

### 批量导出文档 (Batch Export Documents)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| scroll | STRING | true | Specifies the validity period for the next scroll request. Example: `1m` for 1 minute. Units: w/d/h/m/s. |
| search_type | STRING | true | Required for the first query. Use `scan` or similar as per documentation. |
| scroll_id | string | true | The scroll ID returned from the previous response. Required for subsequent requests. |
| fetch_fields | string | false | Specifies the application fields to retrieve. |

### 列出模式 (List Schemas)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| type | string | true | odps, swift, saro, oss, unknown |
| instanceId | string | true | The instance ID. |
| endpoint | string | false | The endpoint of the ODPS data source. |
| accessKey | string | false | The AccessKey ID of the ODPS data source. |
| accessSecret | string | false | The alias of an ODPS data source. |
| project | string | false | The name of the ODPS data source project. |
| partition | string | false | The data partition. |
| table | string | false | The name of the table in the Saro or ODPS data source. |
| namespace | string | false | The namespace of the Saro data source. |

### 滚动查询 (Scroll Query)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| appName | string | true | Name of your OpenSearch application |
| tableName | string | true | Name of the table to query |
| host | string | true | OpenSearch API endpoint for your region |
| accesskey | string | true | AccessKey ID for authentication |
| secret | string | true | AccessKey secret for authentication |
| config | object | true | Configuration for the search query |
| searchParams | object | true | Search parameters including query, filter, and sort |

## 代码示例

### List Data Collections - Bash - All Regions

```bash
curl -X GET 'https://api.aliyun.com/api/OpenSearch/2017-12-25/ListDataCollections?appGroupIdentity=my_app_group_name' -H 'Authorization: Bearer <token>'
```

### Create Data Source - JSON - China

```json
POST /openapi/ha3/instances/ha-cn-pl32rf0****/data-sources
{
  "name": "data_source_name",
  "type": "odps",
  "domain": "vpc_hz_domain_1",
  "config": {
    "endpoint": "http://service.cn-hangzhou.maxcompute.aliyun-inc.com/api",
    "accessKey": "L***p",
    "accessSecret": "5**9a6",
    "project": "kubenest",
    "partition": "ds=20220713",
    "table": "item",
    "namespace": "aegis-ops",
    "path": "test-hdfs-path ",
    "ossPath": "/opensearch/search",
    "bucket": "opensearch"
  },
  "saroConfig": {
    "namespace": "igraph-cn-x0r3e3abe02",
    "tableName": "index_hdfs"
  },
  "autoBuildIndex": true
}
```

### Push Documents - Go - All Regions

```go
// This file is auto-generated, don't edit it. Thanks.
package main

import (
	"fmt"
	"os"
	util "github.com/alibabacloud-go/tea-utils/service"
	"github.com/alibabacloud-go/tea/tea"
	opensearch "main/client"
)

func main() {
	// Initialize the client with your endpoint and credentials from environment variables.
	// endpoint: the OpenSearch API endpoint for your region.
	config := &opensearch.Config{
		Endpoint:        tea.String("<Endpoint>"),
		AccessKeyId:     tea.String(os.Getenv("ALIBABA_CLOUD_ACCESS_KEY_ID")),
		AccessKeySecret: tea.String(os.Getenv("ALIBABA_CLOUD_ACCESS_KEY_SECRET")),
	}

	client, _clientErr := opensearch.NewClient(config)
	if _clientErr != nil {
		fmt.Println(_clientErr)
		return
	}

	// Build the document list.
	// document1st uses ADD without a timestamp — OpenSearch processes it in arrival order.
	document1st := map[string]interface{}{
		"cmd": "ADD",
		"fields": map[string]interface{}{
			"id":       1,       // primary key field
			"describe": "123456",
		},
	}

	// document2nd includes a timestamp to control update ordering for the same primary key.
	document2nd := map[string]interface{}{
		"cmd":       "ADD",
		"timestamp": 1401342874778,
		"fields": map[string]interface{}{
			"id":       2,
			"describe": "123456",
		},
	}

	requestBody := []interface{}{document1st}
	requestBody = append(requestBody, document2nd)

	// Configure request and connection pool settings.
	runTime := &util.RuntimeOptions{
		ConnectTimeout: tea.Int(5000),
		ReadTimeout:    tea.Int(10000),
		Autoretry:      tea.Bool(false),
		IgnoreSSL:      tea.Bool(false),
		MaxIdleConns:   tea.Int(50),
	}

	// appName: the name or version of the application to push documents to.
	// tableName: the target table. View available tables in the OpenSearch console.
	appName := "<appName>"
	tableName := "<tableName>"

	response, _requestErr := client.Request(
		tea.String("POST"),
		tea.String("/v3/openapi/apps/"+appName+"/"+tableName+"/actions/bulk"),
		nil,
		nil,
		requestBody,
		runTime)

	if _requestErr != nil {
		fmt.Println(_requestErr)
		return
	}

	fmt.Println(response)
}
```

### Scroll Query Implementation - Java - All Regions

```java
package com.aliyun.opensearch;

import com.aliyun.opensearch.sdk.dependencies.com.google.common.collect.Lists;
import com.aliyun.opensearch.sdk.generated.OpenSearch;
import com.aliyun.opensearch.sdk.generated.search.*;
import com.aliyun.opensearch.search.DeepPageingIterator;
import java.nio.charset.Charset;

public class testScrollIterator {

    // Replace these values with your actual OpenSearch application details.
    private static String appName = "<your-app-name>";
    private static String tableName = "<your-table-name>";
    private static String host = "<your-opensearch-api-endpoint>";

    public static void main(String[] args) {

        // Read credentials from environment variables — never hardcode them.
        String accesskey = System.getenv("ALIBABA_CLOUD_ACCESS_KEY_ID");
        String secret = System.getenv("ALIBABA_CLOUD_ACCESS_KEY_SECRET");

        // Log the file encoding for debugging purposes.
        System.out.println(String.format("file.encoding: %s", System.getProperty("file.encoding")));
        System.out.println(String.format("defaultCharset: %s", Charset.defaultCharset().name()));

        // Initialize the client chain: OpenSearch → OpenSearchClient → SearcherClient.
        OpenSearch openSearch = new OpenSearch(accesskey, secret, host);
        OpenSearchClient serviceClient = new OpenSearchClient(openSearch);
        SearcherClient searcherClient = new SearcherClient(serviceClient);

        // Configure the config clause: application name, page size, response format, and fetch fields.
        Config config = new Config(Lists.newArrayList(appName));
        config.setStart(0);       // Has no effect in scroll queries; the default value 0 is always used.
        config.setHits(5);        // Number of documents per page.
        config.setSearchFormat(SearchFormat.FULLJSON);  // Supported formats: JSON and FULLJSON.
        config.setFetchFields(Lists.newArrayList("id", "name", "phone", "int_arr", "literal_arr", "float_arr", "cate_id"));

        // Build the search query. Specifying multiple index fields in separate setQuery calls
        // overwrites the previous query — include all index fields in a single setQuery call.
        SearchParams searchParams = new SearchParams(config);
        searchParams.setQuery("name:'opensearch'");

        // Optional: add a filter condition.
        // searchParams.setFilter("cate_id<=3");

        // Scroll queries support sorting on a single field only.
        Sort sorter = new Sort();
        sorter.addToSortFields(new SortField("id", Order.DECREASE));
        searchParams.setSort(sorter);

        // Enable deep paging.
        DeepPaging deep = new DeepPaging();
        searchParams.setDeepPaging(deep);

        // DeepPageingIterator manages scroll IDs automatically — no manual tracking needed.
        DeepPageingIterator pagesIterator = new DeepPageingIterator(searcherClient, searchParams);

        // Optional: set a custom iteration interval in milliseconds (default: 100 ms).
        // Increase this value to reduce pressure on the OpenSearch service.
        // pagesIterator.setPagingIntervals(80);

        // Check for errors using the error code and message, not the status field.
        try {
            System.out.println("Starting iterative scroll query...");
            while (pagesIterator.hasNext()) {
                System.out.println(pagesIterator.next());
            }
        } catch (Exception ex) {
            System.out.println("Error: " + ex.getMessage());
        }
    }
}
```

### List Databases - Python - China

```python
import requests
response = requests.get('https://api.aliyun.com/openapi/ha3/instances/ha-cn-pl32rf0****/sql-studio/databases', headers={'Authorization': 'Bearer <token>'})
print(response.json())
```

### Validate Data Sources - JSON - All Regions

```json
{
  "requestId": "8FA2B338-AFDC-46B4-A132-B5487820C2BF",
  "result": [
    {
      "code": "SUCCEED",
      "message": "Validation succeed",
      "dataSource": {
        "tableName": "user_activity_decision",
        "type": "rds",
        "parameters": {}
      }
    }
  ]
}
```

## 常见问题

Q: How do I authenticate API requests to OpenSearch Data Management endpoints?
A: Use a Bearer token in the `Authorization: Bearer <token>` header for most management APIs. For SDK-based document operations, initialize the client with `ALIBABA_CLOUD_ACCESS_KEY_ID` and `ALIBABA_CLOUD_ACCESS_KEY_SECRET` from environment variables.

Q: What is the correct way to perform large-scale document exports?
A: Use the scroll method: make an initial request with the `scroll` parameter to get a `scroll_id`, then repeatedly call the scroll endpoint with that ID until no more results are returned. Each request is synchronous, but the sequence enables efficient batch export.

Q: Why am I getting permission errors when pushing documents?
A: Ensure your RAM user has the necessary permissions for the OpenSearch application and table. Also verify that you're using the correct regional endpoint and that your AccessKey pair is active and correctly configured in the SDK or request headers.

Q: Can I list tables and fields for external data sources like RDS or MaxCompute?
A: Yes, use `ListDataSourceTables` and `ListDataSourceTableFields` APIs with the appropriate `dataSourceType` (e.g., `rds`, `odps`) and properly URL-encoded connection parameters in the `params` field.

Q: Are there rate limits on these APIs?
A: Yes, OpenSearch enforces rate limits per instance and account. For high-throughput scenarios like bulk document pushes or scroll exports, implement retry logic with exponential backoff and respect the `scroll` timeout duration to avoid session expiration.