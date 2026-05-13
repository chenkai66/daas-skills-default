---
name: es-behavior
description: |
  This skill covers the Elasticsearch 行为数据采集 (Behavioral Data Collection) API in Alibaba Cloud OpenSearch, enabling developers to upload user behavioral data such as clicks, dwell time, exposures, and purchases. It includes required and optional fields for data reporting, SDK usage (PHP/Java), and integration with OpenSearch applications to improve search relevance and train ranking models. Data is submitted synchronously via SDK 2.0 using either direct push or buffered commit methods.
  Trigger: API, SDK, 代码, code, 编程, programming, 调用, 接口, behavioral data, data collection, 行为数据, 数据采集, SDK 2.0, upload behavior, user behavior, click tracking, dwell time, expose event, OpenSearch SDK, data reporting, biz_id, trace_id, rn, item_id, bhv_type
---

# Elasticsearch 行为数据采集 (Behavioral Data Collection)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 上传行为数据 (Upload Behavioral Data) | 同步 | Upload user behavioral data (e.g., clicks, dwell, expose) to OpenSearch using SDK 2.0 for search relevance optimization. |

## API 调用模式

### 认证方式
The primary authentication method uses **AccessKey ID and AccessKey Secret** configured in the OpenSearch client SDK.

- Set credentials when initializing the `OpenSearch` object (Java) or `OpenSearchClient` (PHP)
- Environment variables are not directly used; credentials must be passed programmatically
- Example (Java): `new OpenSearch("your_accesskey", "your_secret", "your_host")`
- Example (PHP): Configure `$client` with credentials before passing to `DataCollectionClient`

### 服务端点 (Endpoint)
API requests are sent to your OpenSearch cluster endpoint, which follows the pattern:
`http://{instance_id}.{region}.opensearch.aliyuncs.com`

Common regions include:
- cn-hangzhou
- cn-shanghai
- cn-beijing

The exact host is provided in the OpenSearch console under your application details.

### 同步调用模式
Behavioral data is uploaded synchronously using the **Data Collection SDK 2.0**:

1. Initialize an `OpenSearchClient` with your AccessKey credentials and host endpoint
2. Create a `DataCollectionClient` using the `OpenSearchClient`
3. Prepare behavioral data as a JSON array of documents with required fields (`biz_id`, `trace_id`, `rn`, `item_id`, `item_type`, `bhv_type`, `bhv_time`, `reach_time`)
4. Submit data using one of two methods:
   - **Direct push**: Call `push(docJson, searchAppName, dataCollectionName, "BEHAVIOR")` with a JSON string
   - **Buffered commit**: Call `add(fields)` one or more times, then call `commit(searchAppName, dataCollectionName, "BEHAVIOR")` to send all buffered documents
5. The server returns a synchronous response indicating success or failure

No asynchronous polling or streaming is used—each call blocks until the server acknowledges receipt.

## 参数参考

### 上传行为数据 (Upload Behavioral Data)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| biz_id | STRING | 是 | A numeric ID that distinguishes different search services; corresponds to an OpenSearch application |
| trace_id | STRING | 是 | The provider of the search service (e.g., "Alibaba" for OpenSearch results) |
| rn | STRING | 是 | Identifies a PV; value of `request_id` from OpenSearch search results |
| item_id | STRING | 是 | Primary key value of the document in the OpenSearch application |
| item_type | STRING | 是 | Business type of the document (e.g., "goods", "article") |
| bhv_type | STRING | 是 | Behavior type: expose, dwell, browse, click, add to favorites, download, etc. |
| bhv_time | STRING | 是 | UNIX timestamp (in seconds) when the behavior occurred |
| reach_time | BIGINT | 是 | UNIX timestamp (in seconds) when the server received the data |
| user_id | STRING | 否 | Unique user identifier |
| imei | STRING | 否 | Device ID (imei, device_id, or idfa) |
| trace_info | STRING | 否 | Value of `ops_request_misc` from OpenSearch search results, passed as-is |
| bhv_value | STRING | 否 | Metric value for the behavior (e.g., dwell time in seconds, purchase quantity) |
| ip | STRING | 否 | IP address of the user device |
| sdk_type | STRING | 否 | SDK type used for upload (e.g., mobile or server SDK) |
| app_version | STRING | 否 | Version of the website or mobile app collecting data |
| login | STRING | 否 | Indicates whether the user was logged in ("true" / "false") |
| report_src | STRING | 否 | Method used to upload data |
| reserve2 | STRING | 否 | Required if `report_src` is "patch_data"; must contain raw_query value |
| longitude | STRING | 否 | Longitude of behavior location |
| latitude | STRING | 否 | Latitude of behavior location |
| session_id | STRING | 否 | User session identifier |
| spm | STRING | 否 | Page module tracker |
| mac | STRING | 否 | MAC address of the device |
| brand | STRING | 否 | Device brand |
| device_model | STRING | 否 | Device model |
| resolution | STRING | 否 | Screen resolution |
| carrier | STRING | 否 | Network carrier |
| access | STRING | 否 | Network type (e.g., wifi, 4g) |
| access_subtype | STRING | 否 | Subtype of network connection |
| os | STRING | 否 | Operating system |
| os_version | STRING | 否 | OS version |
| language | STRING | 否 | Device language setting |
| phone_md5 | STRING | 否 | MD5 hash of phone number |
| reserve1 | STRING | 否 | Reserved field |

## 代码示例

### Direct Push Behavioral Data - PHP - all

```php
<?php
require_once("Config.inc.php");
use OpenSearch\Client\DataCollectionClient;
use OpenSearch\Generated\DataCollection\Command;
$searchAppName = "opensearch_app_name";
$dataCollectionName = "opened_data_collection_name";
$dataCollectionType = "BEHAVIOR";
$docs = json_encode(array(
    [
        "cmd" => Command::$__names[Command::ADD],
        "fields" => [
            // Unique user ID.
            "user_id" => "1120021255", 
            // A numeric ID used on the business side to distinguish different services. It corresponds to an OpenSearch application.
            "biz_id" => 1365378,
            // The value of request_id returned in the search results. Return it as is.
            "rn" => "156516585419723283227314",
            // If the result is from OpenSearch, set this field to Alibaba.
            "trace_id" => "Alibaba",
            // The value of ops_request_misc returned in the search results. Return it as is.
            "trace_info" => "%7B%22request%5Fid%22%3A%22156516585419723283227314%22%2C%22scm%22%3A%2220140713.120006678..%22%7D",
            // The primary key value of the primary table in the OpenSearch application.
            "item_id" => "2223",
            // The item type, such as an item or a product.
            "item_type" => "goods",
            // Click-through behavioral data.
            "bhv_type" => "click",
            // The UNIX timestamp in seconds when the behavior occurred.
            "bhv_time" => "1566475047"
        ]
    ]
));
// Create a DataCollectionClient object with an OpenSearchClient object as the constructor parameter.
$dataCollectionClient = new DataCollectionClient($client);
$ret = $dataCollectionClient->push($docs, $searchAppName, $dataCollectionName, $dataCollectionType);
print_r(json_decode($ret->result, true));
```

### Buffered Commit Behavioral Data - PHP - all

```php
<?php
require_once("Config.inc.php");
use OpenSearch\Client\DataCollectionClient;
use OpenSearch\Generated\DataCollection\Command;
$searchAppName = "opensearch_app_name";
$dataCollectionName = "opened_data_collection_name";
$dataCollectionType = "BEHAVIOR";
// Create a DataCollectionClient object with an OpenSearchClient object as the constructor parameter.
$dataCollectionClient = new DataCollectionClient($client);
// Add a document.
// This document is only added to the SDK client buffer. It is not committed to the server-side. The document is committed to the server-side only when you call the commit method.
// Call add multiple times and then call commit() to submit all documents at once.
$dataCollectionClient->add([
    // Unique user ID.
    "user_id" => "1120021255", 
    // A numeric ID used on the business side to distinguish different services. It corresponds to an OpenSearch application.
    "biz_id" => 1365378,
    // The value of request_id returned in the search results. Return it as is.
    "rn" => "156516585419723283227314",
    // If the result is from OpenSearch, set this field to Alibaba.
    "trace_id" => "Alibaba",
    // The value of ops_request_misc returned in the search results. Return it as is.
    "trace_info" => "%7B%22request%5Fid%22%3A%22156516585419723283227314%22%2C%22scm%22%3A%2220140713.120006678..%22%7D",
    // The primary key value of the primary table in the OpenSearch application.
    "item_id" => "2223",
    // The item type, such as an item or a product.
    "item_type" => "goods",
    // Click-through behavioral data.
    "bhv_type" => "click",
    // The UNIX timestamp in seconds when the behavior occurred.
    "bhv_time" => "1566475047"
]);
$ret = $dataCollectionClient->commit($searchAppName, $dataCollectionName, $dataCollectionType);
print_r(json_decode($ret->result, true));
```

### Direct Push Behavioral Data - Java - all

```java
package com.aliyun.opensearch.demo;
import com.aliyun.opensearch.DataCollectionClient;
import com.aliyun.opensearch.OpenSearchClient;
import com.aliyun.opensearch.sdk.generated.OpenSearch;
import com.aliyun.opensearch.sdk.generated.commons.OpenSearchResult;
public class PushDataCollectionDoc {
    private static String accesskey = "your ak";
    private static String secret = "your secret";
    private static String host = "your host";
    private static String searchAppName = "opensearch_app_name";
    private static String dataCollectionName = "opened_data_collection_name";
    private static String dataCollectionType = "BEHAVIOR";
    public static void main(String[] args) {
        // Create and construct an OpenSearch object.
        OpenSearch opensearch = new OpenSearch(accesskey, secret, host);
        // Create an OpenSearchClient object with the OpenSearch object as the constructor parameter.
        OpenSearchClient client = new OpenSearchClient(opensearch);
        // Create a DataCollectionClient object with the OpenSearchClient object as the constructor parameter.
        DataCollectionClient dataCollectionClient = new DataCollectionClient(client);
        // Push the document directly.
        String docJson = "[{\"cmd\":\"ADD\",\"fields\":{\"user_id\":\"1120021255\",\"biz_id\":1365378,\"rn\":\"156516585419723283227314\",\"trace_id\":\"Alibaba\",\"trace_info\":\"%7B%22request%5Fid%22%3A%22156516585419723283227314%22%2C%22scm%22%3A%2220140713.120006678..%22%7D\",\"item_id\":\"2223\",\"item_type\":\"goods\",\"bhv_type\":\"click\",\"bhv_time\":\"1566475047\"}}]";
        OpenSearchResult result = dataCollectionClient.push(docJson, searchAppName, dataCollectionName, dataCollectionType);
        System.out.println(result.getResult());
    }
}
```

### Minimal Behavioral Data Upload - curl - all

```bash
# Note: While SDKs are recommended, raw HTTP POST is possible to the OpenSearch ingestion endpoint
# Replace {host}, {searchAppName}, {dataCollectionName} with actual values
# Authentication is handled via signature in headers (complex); SDK usage is strongly preferred

curl -X POST "http://{host}/v2/openapi/datacollections/{searchAppName}/{dataCollectionName}/actions/bulk" \
  -H "Content-Type: application/json" \
  -H "Authorization: OPENSEARCH {signature}" \
  -d '[
    {
      "cmd": "ADD",
      "fields": {
        "biz_id": "1365378",
        "trace_id": "Alibaba",
        "rn": "156516585419723283227314",
        "item_id": "2223",
        "item_type": "goods",
        "bhv_type": "expose",
        "bhv_time": "1566475040",
        "reach_time": 1566475045
      }
    }
  ]'
```

## 常见问题

Q: What are the required fields for uploading behavioral data?
A: The required fields are: `biz_id`, `trace_id`, `rn`, `item_id`, `item_type`, `bhv_type`, `bhv_time`, and `reach_time`. All other fields are optional but recommended for richer analytics.

Q: How do I obtain the `rn` and `trace_info` values?
A: These values are returned by OpenSearch in the search response. `rn` corresponds to the `request_id` field, and `trace_info` corresponds to the `ops_request_misc` field. You must pass them back unchanged when reporting behavioral data related to that search result.

Q: What behavior types (`bhv_type`) are supported?
A: Common values include "expose" (impression), "dwell" (time spent), "browse", "click", "add to favorites", "download", and "purchase". Use consistent values across your application.

Q: Why is my data marked as "Abnormal" in the OpenSearch console?
A: Data may be flagged as abnormal due to missing required fields, incorrect data types, timestamps too far in the past/future, or mismatched `biz_id`. Check the Data Verification page in the OpenSearch console for quality check details performed hourly.

Q: Can I batch upload multiple behavioral events in one request?
A: Yes. Both the `push()` method (with a JSON array) and the `add()` + `commit()` pattern support batching multiple documents in a single API call, which improves efficiency and reduces overhead.