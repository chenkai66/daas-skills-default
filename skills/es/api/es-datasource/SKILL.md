---
name: es-datasource
description: |
  This skill covers the Elasticsearch data source management APIs in Alibaba Cloud OpenSearch and Search Engine services. It enables developers to validate, list, retrieve information about, and explore schemas of configured data sources such as RDS, ODPS, OSS, and Saro. These synchronous RESTful APIs support operations like checking connectivity, fetching metadata, and preparing for data synchronization workflows.
  Trigger: API, SDK, code, data source, info, programming, schema, sync, synchronization, validate, 代码, 接口, 编程, 调用
---

# Elasticsearch 数据源 (Data Sources)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 验证数据源 (Validate Data Source) | 同步 | Validates data sources in the OpenSearch service. This API checks the configuration and connectivity of data sources such as RDS instances, returning validation results including status codes and messages. |
| 获取数据源信息 (Get Data Source Info) | 同步 | Retrieves information about a specified data source in an Elasticsearch instance. This API allows users to obtain details such as the data source name, type, status, and associated indexes. |
| 列出数据源 (List Data Sources) | 同步 | Retrieves a list of data sources associated with a specific Elasticsearch instance. The API supports retrieving metadata such as data source name, type, domain, indexes, status, and last full sync time. |
| 列出模式 (List Schemas) | 同步 | Retrieves a list of schemas based on a data synchronization configuration. |

## API 调用模式

### 认证方式
The primary authentication method is **Bearer Token** via the `Authorization` header.

- Use the header: `Authorization: Bearer <your-access-token>`
- Store your token in the environment variable: `ALIBABA_CLOUD_ACCESS_TOKEN`
- While other methods like AccessKey may be supported in broader Alibaba Cloud contexts, all provided examples for these data source APIs use Bearer Token authentication.

### 服务端点 (Endpoint)
These APIs use multiple endpoint patterns depending on the function:

- **OpenSearch ValidateDataSources**:  
  `https://api.aliyun.com/api/OpenSearch/2017-12-25/ValidateDataSources` (POST)

- **Search Engine GetDataSource / ListSchemas**:  
  `https://api.aliyun.com/api/searchengine/2021-10-25/{Action}` (GET) — for China regions  
  `https://api.alibabacloud.com/api/searchengine/2021-10-25/{Action}` (GET) — for international regions

- **HA3 Instance Data Sources**:  
  `https://api.aliyun.com/openapi/ha3/instances/{instanceId}/data-sources` (GET)

Common regions include `cn-hangzhou`, `cn-shanghai`, and `ap-southeast-1`. Always use the appropriate regional endpoint based on your instance location.

### 同步调用模式
All functions in this domain use **synchronous** HTTP requests:
1. Send a GET or POST request to the appropriate endpoint with required parameters.
2. Include the `Authorization: Bearer <token>` header.
3. Receive an immediate JSON response containing `requestId` and `result`.
4. Parse the result for success/failure status, data source details, or schema lists.
5. Handle standard HTTP error codes (e.g., 400, 401, 404) and API-specific error messages in the response body.

No polling or streaming is required—responses are returned directly.

## 参数参考

### 验证数据源 (Validate Data Source)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| body | DataSource | false | The request parameters. For more information, see DataSource. |

### 获取数据源信息 (Get Data Source Info)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| instanceId | string | false | The instance ID. |
| dataSourceName | string | false | The name of the data source. |

### 列出数据源 (List Data Sources)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| instanceId | string | true | The instance ID. |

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

## 代码示例

### 列出数据源 - curl - all

```bash
curl -X GET 'https://api.aliyun.com/openapi/ha3/instances/ha3_instances_id/data-sources' \
-H 'Authorization: Bearer <your-access-token>' \
-H 'Content-Type: application/json'
```

### 列出数据源 - Python - all

```python
import requests

url = "https://api.aliyun.com/openapi/ha3/instances/ha3_instances_id/data-sources"
headers = {
    "Authorization": "Bearer <your-access-token>",
    "Content-Type": "application/json"
}

response = requests.get(url, headers=headers)
print(response.json())
```

### 列出模式 - bash - china

```bash
curl -X GET 'https://api.aliyun.com/api/searchengine/2021-10-25/ListSchemas' -H 'Authorization: Bearer <token>' -H 'Content-Type: application/json'
```

### 列出模式 - Python - china

```python
import requests

url = 'https://api.aliyun.com/api/searchengine/2021-10-25/ListSchemas'
headers = {
    'Authorization': 'Bearer <token>',
    'Content-Type': 'application/json'
}

response = requests.get(url, headers=headers)
print(response.json())
```

### 获取数据源信息 - HTTP Request - all

```http
GET /openapi/ha3/instances/ha3_instances_id/data-sources/my_data_source HTTP/1.1
```

### 验证数据源响应示例 - JSON - all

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

### 获取数据源信息响应示例 - JSON - all

```json
{
  "requestId": "FE03180A-0E29-5474-8A86-33F0683294A4",
  "result": {
    "name": "ha-cn-pl32rf0****_test_api",
    "type": "odps",
    "domain": "vpc_hz_domain_1",
    "indexes": [
      "index1"
    ],
    "lastFulTime": 1718787219,
    "status": "new"
  }
}
```

## 常见问题

Q: What authentication token should I use for these APIs?
A: Use a valid Alibaba Cloud access token issued for your account. Set it in the `Authorization: Bearer <token>` header. Do not use AccessKey ID/Secret directly in these endpoints—the examples consistently use Bearer tokens.

Q: Why am I getting a 404 error when calling GetDataSource?
A: Ensure that both the `instanceId` and `dataSourceName` are correct and that the data source exists in the specified Elasticsearch instance. Also verify you're using the correct regional endpoint (China vs. international).

Q: Can I validate non-RDS data sources like ODPS or OSS?
A: Yes, the ValidateDataSources API supports multiple types including RDS, ODPS, OSS, and Saro. The validation logic adapts based on the data source type provided in the request body.

Q: Are these APIs asynchronous?
A: No. All listed functions (validate, get, list, list schemas) are synchronous—they return results immediately in the HTTP response without requiring task polling.

Q: Where can I find my instanceId?
A: The `instanceId` can be found in the Alibaba Cloud OpenSearch or Elasticsearch console under your instance details. It typically starts with prefixes like `ha-cn-` or `es-cn-`.