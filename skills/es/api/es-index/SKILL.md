---
name: es-index
description: |
  This skill covers Elasticsearch index and data management operations on Alibaba Cloud OpenSearch, including managing index versions, data sources, data collections, database schemas, and document operations (upload, push, batch export). It provides APIs for listing, creating, modifying, and deleting indexes, data sources, and documents, as well as retrieving schema structures and deployment configurations. Use this for programmatic control of OpenSearch data pipelines and index lifecycle.
  Trigger: API, Elasticsearch collection, Elasticsearch document, Elasticsearch schema, Elasticsearch source, SDK, batch document, code, collection, collection API, collection SDK, collection structure, data collection, data connection, data gathering, data import, data ingestion, data schema, data source, data structure, database, define schema, document, document API, document SDK, document management, document operation, field, generation, index, list, manage document, programming, push data, push document, recovery, schema, schema API, schema SDK, source API, source SDK, source configuration, table, upload document, version, 代码, 接口, 数据导入, 数据推送, 编程, 调用
---

# Elasticsearch 索引与数据管理 (Index and Data Management)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 列出索引恢复记录 (List Index Recover Records) | 同步 | Lists data recovery records for an index in OpenSearch. |
| 获取索引版本状态 (Get Index Version Status) | 同步 | Queries the status of an index version based on the ID of the full index version in an Elasticsearch instance. |
| 列出索引版本 (List Index Versions) | 同步 | Queries a list of index versions for a specified table in an Elasticsearch instance. |
| 删除索引版本 (Delete Index Version) | 同步 | Deletes the version of an index in OpenSearch. |
| 列出数据源表字段 (List Data Source Table Fields) | 同步 | This internal API retrieves all fields from a specified data table. |
| 列出数据源表 (List Data Source Tables) | 同步 | Retrieves all data from a specified data source. |
| 描述数据采集 (Describe Data Collection) | 同步 | Retrieves the details of a data collection for a specified application. |
| 列出数据采集 (List Data Collections) | 同步 | Lists the data collections for an OpenSearch application. |
| 移除数据采集 (Remove Data Collection) | 同步 | Disables data collection by deleting a data collection resource. |
| 创建数据源 (Create Data Source) | 同步 | This document describes the CreateDataSource API for OpenSearch, which is used to create a data source. |
| 获取数据源部署 (Get Data Source Deploy) | 同步 | Retrieves the deployment information for a data source. |
| 列出数据源模式 (List Data Source Schemas) | 同步 | Queries the schema information about a data source. |
| 修改数据源部署 (Modify Data Source Deploy) | 同步 | Modifies the deployment information of a data source. |
| 获取数据库模式 (Get Database Schema) | 同步 | Retrieves the schema of a database. |
| 列出数据库 (List Databases) | 同步 | This document describes the ListDatabases API, which is used to list existing databases in the OpenSearch service. |
| 定义数据模式 (Define Data Schema) | 同步 | This document describes the data structure schema for OpenSearch applications, including table, field, index, and search field configurations. |
| 获取数据收集结构 (Get Data Collection Structure) | 同步 | This document describes the data structure of the DataCollection feature in an OpenSearch application. |
| 配置数据源 (Configure Data Source) | 同步 | This document describes the data structure and configuration parameters for a DataSource in Elasticsearch. |
| 推送数据到 OpenSearch (Push Data to OpenSearch) | 同步 | This document explains how to import data into OpenSearch Industry Algorithm Edition using APIs or SDKs. |
| 管理文档 (Manage Documents) | 同步 | This document describes the DocumentClient class used to manage documents in an application. |
| 上传文档 (Upload Documents) | 同步 | This document describes the DocumentClient class used for uploading documents to OpenSearch. |
| 推送文档 (Push Documents) | 同步 | This document provides code examples for pushing documents to an OpenSearch application using bulk action API. |
| 批量导出文档 (Batch Export Documents) | 同步 | This document describes the parameters, scenarios, and sample results for using the scroll method to batch export documents. |

## API 调用模式

### 认证方式
The primary authentication method is Bearer Token authentication.
- Use the header: `Authorization: Bearer <your_api_key>`
- Store your credential in the environment variable: `ALIBABA_CLOUD_ACCESS_KEY_ID` and `ALIBABA_CLOUD_ACCESS_KEY_SECRET` for SDK usage, or use a direct token for REST API calls.

### 服务端点 (Endpoint)
APIs use region-specific endpoints with the pattern:
- China regions: `https://api.aliyun.com/...`
- International regions: `https://api.alibabacloud.com/...`

Common regions include:
- cn-hangzhou
- cn-shanghai  
- cn-beijing

For document push operations, use the regional OpenSearch endpoint directly:
- `http://opensearch-cn-hangzhou.aliyuncs.com/v3/openapi/apps/{app_name}/{table_name}/actions/bulk`

### 同步调用模式
All operations in this domain follow a synchronous request-response pattern:
1. Send an HTTP request (GET, POST, PUT, or DELETE) to the appropriate endpoint
2. Include required authentication headers (`Authorization: Bearer <token>`)
3. For POST/PUT requests, include JSON payload in the request body when required
4. Receive immediate JSON response with operation result
5. Handle success/failure based on response status and content

No polling or async task handling is required as all operations complete synchronously.

## 参数参考

### 列出索引恢复记录 (List Index Recover Records)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| indexName | string | true | The index name. |
| instanceId | string | false | The instance ID. |

### 获取索引版本状态 (Get Index Version Status)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| instanceId | string | true | The instance ID. |
| tableName | string | true | The name of the table. |
| generationId | integer | true | The ID of the full index version. |

### 列出数据源表字段 (List Data Source Table Fields)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| dataSourceType | string | true | The type of the data source. |
| params | string | true | The parameters for the data source. The value must be a URL-encoded JSON string. |
| rawType | boolean | false | Specifies whether to return the original field types of the data source. |

### 创建数据源 (Create Data Source)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| instanceId | string | true | The instance ID. |
| dryRun | boolean | false | Specifies whether to perform a dry run to check the request. Valid values: true and false. |
| body | object | false | The request body. |

### 推送文档 (Push Documents)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| cmd | string | true | The operation to perform on the document, such as ADD or DELETE. |
| fields | object | true | The fields of the document, including the primary key field. |
| timestamp | integer | false | Optional timestamp to control the order of document updates when multiple updates exist for the same primary key. |
| appName | string | true | The name or version of the OpenSearch application to which documents are pushed. |
| tableName | string | true | The name of the table within the application where documents are pushed. |

### 批量导出文档 (Batch Export Documents)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| scroll | STRING | true | Specifies the validity period for the next scroll request. Example: `1m` for 1 minute. |
| search_type | STRING | true | Required for the first query. |
| scroll_id | string | true | The scroll ID returned from the previous response for subsequent queries. |
| fetch_fields | string | false | Specifies the application fields to retrieve. |

## 代码示例

### 列出数据源表 - Python - china

```python
import requests

url = 'https://api.aliyun.com/api/OpenSearch/2017-12-25/ListDataSourceTables'
params = {'dataSourceType': 'rds'}
headers = {'Authorization': 'Bearer <token>'}

response = requests.get(url, params=params, headers=headers)
print(response.json())
```

### 删除索引版本 - Bash - all

```bash
curl -X DELETE 'https://api.aliyun.com/openapi/ha3/instances/ose-test1/indexes/my_index/versions/version1' \
-H 'Authorization: Bearer <token>'
```

### 推送文档 - Python - all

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
        self.header = {}
    def docBulk(self, app_name: str, table_name: str, doc_content: list) -> Dict[str, Any]:
        try:
            response = self.Clients._request(method="POST",
                                             pathname=f'/v3/openapi/apps/{app_name}/{table_name}/actions/bulk',query={},headers = self.header,
                                             body=doc_content, runtime=self.runtime)
            return response
        except Exception as e:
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
    app_name = "app_name"
    table_name = "table_name"
    
  # --------------- Push documents ---------------
    
    # You can specify the timestamp field to customize the order of document updates. OpenSearch uses the values of this field to update documents with the same primary key field in the specified order.
    # If this field is not specified, OpenSearch updates documents based on the order in which OpenSearch receives the documents. 
    document1 = {"cmd": "ADD", "timestamp": int(time.time() * 1000), "fields": {"id": "1", "title": "opensearch"}}
    document2 = {"cmd": "ADD", "fields": {"id": 2, "describe": "123456"}}
    # Delete documents.
    deletedoc={"cmd": "DELETE", "fields": {"id": 2}}
    # Update documents.
    updatedoc={"cmd": "UPDATE", "fields": {"id": 2, "describe": "6666","title": "OpenSearch"}}
    documents = [document1,document2]
    res5 = ops.docBulk(app_name=app_name, table_name=table_name, doc_content=documents)
    print(res5)
```

### 管理文档 - PHP - all

```php
<?php
// Import the header file.
require_once("Config.inc.php");
use OpenSearch\Client\DocumentClient;
// Specify the table to which data is to be uploaded.
$tableName = 'The table to which data is to be uploaded';
// Create a DocumentClient object.
$documentClient = new DocumentClient($client);

// Add a document.
//$json = json_encode(array(array("cmd" => "add", "fields" => array("id" => 1, "name" => "php opensearch")));

// Use a loop to add multiple test documents.
$docs_to_upload = array();
for ($i = 0; $i < 10; $i++){
    $item = array();
    $item['cmd'] = 'ADD';
    $item["fields"] = array(
        "id" => $i + 1,
        "name" => "Search".$i
        );
    $docs_to_upload[] = $item;
}

// Encode the data to be uploaded into a JSON string.
$json = json_encode($docs_to_upload);

// Upload the documents to the specified application.
$ret = $documentClient->push($json, $appName, $tableName);
// Display the return results.
print_r(json_decode($ret->result, true));
// Display the debugging information.
echo $ret->traceInfo->tracer;
```

### 推送文档 - Go - all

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
    // Create a client instance for sending requests.
    // Endpoint: the endpoint of the OpenSearch API in your region.
    // AccessKeyId and AccessKeySecret: the AccessKey pair that is used for authentication.
    config := &opensearch.Config{
        Endpoint:         tea.String( "<Endpoint>"),
        // Specify your AccessKey pair.
        // Obtain the AccessKey ID and AccessKey secret from environment variables. 
        // You must configure environment variables before you run this code. For more information, see the "Configure environment variables" section of this topic.
        // Specify the AccessKey ID and AccessKey secret.
        AccessKeyId:     tea.String(os.Getenv("ALIBABA_CLOUD_ACCESS_KEY_ID")),
        AccessKeySecret: tea.String(os.Getenv("ALIBABA_CLOUD_ACCESS_KEY_SECRET")),
    }

    // Create a client for sending requests.
    client, _clientErr := opensearch.NewClient(config)

    // If an exception occurs when the system creates the client, _clientErr is not nil. In this case, display the error information.
    if _clientErr != nil {
        fmt.Println(_clientErr)
        return
    }

    // Create the documents to be pushed.
    // Make sure that a document contains a primary key field. This table will be used as the primary key field of the table to which the document is pushed. If you do not specify a primary key field, you cannot update the document.
    // To update a document, specify the fields to be updated and their values. Use UTF-8 to encode the document.
    // OpenSearch allows you to create or delete a document by using the ADD or DELETE command.
    
    document1st := map[string]interface{}{
        "cmd": "ADD",
        "fields": map[string]interface{}{
            "id":       1, // The primary key field of the document.
            "describe": "123456", // A regular field in the document.
        },
    }

    // You can specify the timestamp field to customize the order of document updates. OpenSearch uses the values of this field to update documents with the same primary key field in the specified order.
    // If this parameter is not specified, OpenSearch updates documents based on the order in which OpenSearch receives the documents. 
    document2nd := map[string]interface{}{
        "cmd": "ADD",
        "timestamp": 1401342874778,
        "fields": map[string]interface{}{
            "id":       2,
            "describe": "123456",
        },
    }

    // Add the documents to an array. Each document contains the operation to be performed on the document.
    requestBody := []interface{}{document1st}

    // You can call the append method to add more documents.
    requestBody = append(requestBody, document2nd)

    // Specify the parameters that are used to configure the request and connection pool.
    runTime := &util.RuntimeOptions{
        ConnectTimeout: tea.Int(5000),
        ReadTimeout:    tea.Int(10000),
        Autoretry:      tea.Bool(false),
        IgnoreSSL:      tea.Bool(false),
        MaxIdleConns:   tea.Int(50),
    }

    // To push documents, you must specify the appName and tableName parameters.
    // appName: the name or version of the application to which you want to push documents.
    // tableName: the name of the table to which you want to push documents. You can view the tables of an application in the OpenSearch console.
    appName := "<appName>"
    tableName := "<tableName>"

    // Call the method for sending a request.
    response, _requestErr := client.Request(
        tea.String("POST"),
        tea.String("/v3/openapi/apps/"+appName+"/"+tableName+"/actions/bulk"),
        nil,
        nil,
        requestBody,
        runTime)

    // If an exception occurs when the system sends the request, _requestErr is not nil. In this case, display the error information.
    if _requestErr != nil {
        fmt.Println(_requestErr)
        return
    }

    // Display the response if no exception occurs.
    fmt.Println(response)
}
```

### 数据模式定义 - JSON - all

```json
{
    "tables": {
        "main": {
            "primaryTable": true,
            "name": "main",
            "fields": {
                "id": {
                    "name": "id",
                    "type": "LITERAL",
                    "primaryKey": true
                },
                "title": {
                    "name": "title",
                    "type": "TEXT",
                    "primaryKey": false
                },
                "buy": {
                    "name": "buy",
                    "type": "INT",
                    "primaryKey": false
                },
                "cate_id": {
                    "name": "cate_id",
                    "type": "INT",
                    "primaryKey": false
                },
                "cate_name": {
                    "name": "cate_name",
                    "type": "LITERAL",
                    "primaryKey": false
                }
            }
        }
    },
    "indexes": {
        "searchFields": {
            "id": {
                "fields": [
                    "id"
                ]
            },
            "default": {
                "fields": [
                    "title"
                ],
                "analyzer": "chn_standard"
            },
            "cate_name": {
                "fields": [
                    "cate_name"
                ]
            }
        },
        "filterFields": [
            "id",
            "buy",
            "cate_id",
            "cate_name"
        ]
    }
}
```

## 常见问题

Q: How do I authenticate API requests to OpenSearch?
A: Use Bearer Token authentication with the header `Authorization: Bearer <your_api_key>`. For SDK usage, configure environment variables `ALIBABA_CLOUD_ACCESS_KEY_ID` and `ALIBABA_CLOUD_ACCESS_KEY_SECRET`.

Q: What's the difference between ADD and UPDATE commands when pushing documents?
A: The Standard Edition only supports ADD command for both adding new documents and updating existing ones (based on primary key). The Premium/Advanced Edition supports UPDATE command for partial field updates without replacing the entire document.

Q: How do I handle large document exports efficiently?
A: Use the scroll method with the `scroll` parameter to maintain a cursor for batch exports. The first request returns a `scroll_id`, which you use in subsequent requests to fetch the next batch of documents until all data is retrieved.

Q: What data source types are supported for automatic data synchronization?
A: Supported data source types include RDS, PolarDB, MaxCompute (ODPS), MySQL, and DRDS. Each requires specific connection parameters like instance ID, database name, table name, and credentials.

Q: How do I specify custom analyzers for text fields in my schema?
A: In your schema definition, include an `analyzer` field in the `searchFields` configuration. Built-in analyzers like `chn_standard` are available for Chinese text processing, or you can configure custom analyzer settings.