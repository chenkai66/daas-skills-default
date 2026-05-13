---
name: opensearch-instance
description: |
  OpenSearch instance management APIs for Alibaba Cloud. Covers cluster operations, SQL instance management, folder organization, table/index/alias management, advanced configuration, data source handling, model management, task monitoring, log retrieval, region information, replica settings, document pushing, quota management, scheduled tasks, second-rank expressions, credentials, function resources, merged tables, commodity codes, fetch fields, summaries, force switching, deployment graphs, node configurations, pause policies, and resource tagging.
  Trigger: API, CommonRequest, SDK, SQL instance, admin operations, administrative operations, alias, cluster, cluster config, cluster settings, cluster tuning, code, config, configuration, control SDK, control operations, control panel, cost allocation, data source, document, folder, index, instance, label, log, management API, management SDK, management control, metadata, model, node configuration, offline config, online config, organization, programming, quota change, quota configuration, quota limits, quota management, quota request, quota review, region, replica, resource allocation, resource grouping, resource limits, resource tagging, schema, system control, system management, table, tag, task, 代码, 接口, 编程, 调用
---

# OpenSearch 实例管理 (Instance Management)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 管理集群 (Manage Cluster) | 同步 | Create, delete, modify, and retrieve information about OpenSearch clusters. |
| 管理SQL实例 (Manage SQL Instance) | 同步 | Create, delete, execute, and update SQL instances and their content. |
| 管理文件夹 (Manage Folder) | 同步 | Create, delete, and rename folders for organizing resources. |
| 管理表 (Manage Table) | 同步 | Create, delete, modify, and retrieve information about index tables. |
| 管理别名 (Manage Alias) | 同步 | Create, delete, modify, and list aliases for indexes or tables. |
| 管理高级配置 (Manage Advanced Configuration) | 同步 | Create, delete, modify, and publish advanced configuration files and directories. |
| 管理数据源 (Manage Data Source) | 同步 | Delete data sources and manage their generations. |
| 管理索引 (Manage Index) | 同步 | Create, delete, modify, and rebuild indexes. |
| 管理模型 (Manage Model) | 同步 | Delete and modify models used in the instance. |
| 管理任务 (Manage Task) | 同步 | List and stop various types of tasks running on the instance. |
| 管理日志 (Manage Log) | 同步 | Retrieve logs from the OpenSearch instance. |
| 管理区域 (Manage Region) | 同步 | Retrieve available regions for deployment. |
| 管理副本 (Manage Replica) | 同步 | Modify the number of replicas for searchers. |
| 管理文档 (Manage Document) | 同步 | Push documents to the OpenSearch instance. |
| 管理配额 (Manage Quota) | 同步 | List quota review tasks. |
| 管理定时任务 (Manage Scheduled Task) | 同步 | Create, describe, list, and remove scheduled tasks. |
| 管理二次排序 (Manage Second Rank) | 同步 | Describe, list, and modify second rank expressions. |
| 管理凭证 (Manage Credentials) | 同步 | Create application group credentials. |
| 管理函数资源 (Manage Function Resource) | 同步 | Delete function resources. |
| 管理合并表 (Manage Merged Table) | 同步 | Query merged table information. |
| 管理商品码 (Manage Commodity Code) | 同步 | Replace application group commodity code. |
| 管理获取字段 (Manage Fetch Fields) | 同步 | Update fields to be fetched during search. |
| 管理摘要 (Manage Summary) | 同步 | Update summary configurations. |
| 强制切换 (Force Switch) | 同步 | Force switch the instance state. |
| 获取部署图 (Get Deploy Graph) | 同步 | Retrieve the deployment graph of the cluster. |
| 管理节点配置 (Manage Node Config) | 同步 | Get and modify node configurations. |
| 管理暂停策略 (Manage Pause Policy) | 同步 | List and modify pause policies. |
| 修改集群配置 (Modify Cluster Configuration) | 同步 | Update offline configuration settings for the cluster. |
| 管理资源标签 (Manage Resource Tags) | 同步 | List, add, and remove tags from OpenSearch resources. |
| 提交配额变更请求 (Submit Quota Change Request) | 同步 | 提交配额变更的审核任务 |
| 通用请求 (Common Request) | 同步 | Use CommonRequest pattern for management SDK operations. |
| SDK使用 (SDK Usage) | 同步 | 使用管理控制SDK进行操作 |

## API 调用模式

### 认证方式
The primary authentication method is Bearer Token authentication.

- Header format: `Authorization: Bearer <your_api_key>`
- Environment variable: `ALIBABA_CLOUD_ACCESS_KEY_ID` and `ALIBABA_CLOUD_ACCESS_KEY_SECRET` for SDK usage, or directly use the token in the Authorization header for direct API calls.

### 服务端点 (Endpoint)
OpenSearch Instance Management APIs use region-specific endpoints with the following pattern:

`https://api.aliyun.com/api/searchengine/2021-10-25/{API_NAME}` for China regions  
`https://api.alibabacloud.com/api/searchengine/2021-10-25/{API_NAME}` for international regions

Common regions include:
- cn-hangzhou
- cn-shanghai  
- cn-beijing

Some APIs also use the path-based pattern: `/openapi/ha3/instances/{instanceId}/...`

### 同步调用模式
All APIs in the OpenSearch Instance Management domain follow a synchronous calling pattern. This means:

1. Client sends an HTTP request to the API endpoint with required parameters
2. Server processes the request immediately
3. Server returns a JSON response with the operation result or error details
4. No polling or async task tracking is required

For POST/PUT operations that modify resources, the response typically includes a `requestId` field for tracking purposes. For GET operations, the response contains the requested resource data in the `result` field.

## 参数参考

### 管理集群 (Manage Cluster)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| instanceId | string | true | The instance ID. |
| name | string | false | The cluster name. |
| description | string | false | The description of the cluster. |
| queryNode | object | false | The details of the Query Result Searcher (QRS) workers. |
| dataNode | object | false | The details of the Searcher workers. |
| autoLoad | boolean | false | Specifies whether to enable automatic connection. |
| clusterName | string | false | The name of the cluster |

### 管理SQL实例 (Manage SQL Instance)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| instanceId | string | true | The instance ID. |
| database | string | true | The database name. |
| sqlInstanceId | integer | true | The SQL instance ID. |
| name | string | true | The name of the SQL instance. |
| parent | integer | true | The unique ID of the parent task. |
| content | string | true | The SQL content. |
| version | integer | false | The instance version. |

### 管理表 (Manage Table)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| instanceId | string | true | The instance ID. |
| tableName | string | true | The name of the table. |
| dryRun | boolean | false | Specifies whether to perform a dry run to check the validity of the data source. Valid values: `true` and `false`. |
| newMode | boolean | false | Specifies whether the OpenSearch Vector Search Edition instance is of the new version. |
| generationId | integer | true | The ID of the full index version. |

### 管理索引 (Manage Index)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| instanceId | string | true | The instance ID. |
| name | string | false | The name of the index. |
| dataSource | string | false | The name of the data source. |
| domain | string | false | The data center of the data source. |
| content | string | false | The index schema. |
| partition | integer | false | The number of data shards. |
| dataTimeSec | integer | false | The UNIX timestamp for incremental data. |
| indexName | string | true | The index name. |

### 管理模型 (Manage Model)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| instanceId | string | true | The instance ID. |
| modelName | string | true | The model name. |
| dryRun | string | false | Specifies whether to perform only a check. The default value is false. |
| method | string | false | The HTTP method to access the model service. Valid values are PUT and POST. |
| modelType | string | false | The model type. |
| dimension | integer | false | The dimension of the model. |
| input_type | string | false | The input type. |

### 管理日志 (Manage Log)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| instanceId | string | true | The instance ID. |
| type | string | false | The log type. Valid values: `select` (query logs) and `push` (write logs). |
| pageNum | string | false | The page number. The default value is 1. |
| pageSize | string | false | The number of entries to return on each page. The default value is 10. |
| startTime | string | false | The start of the time range to query. This is a UNIX timestamp in seconds. |
| endTime | string | false | The end of the time range to query. This is a UNIX timestamp in seconds. |
| query | string | false | The search statement. |

### 管理资源标签 (Manage Resource Tags)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| resourceType | string | true | The resource type. |
| resourceId | array | false | The resource IDs. You can specify a maximum of 50 resource IDs. |
| tag | array<object> | false | The tags to query. The list can contain a maximum of 20 tags. |
| nextToken | string | false | The token to start the next query. |
| all | boolean | false | Specifies whether to remove all tags from the resources. This parameter takes effect only if you do not specify `tagKey`. Valid values: `true` and `false`. Default value: `false`. |

## 代码示例

### Create SQL Instance - Python - International

```python
import requests

url = "https://api.alibabacloud.com/api/searchengine/2021-10-25/CreateSqlInstance"
headers = {
    "Content-Type": "application/json",
    "Authorization": "Bearer <token>"
}
data = {
    "instanceId": "ha-cn-pl32rf0****",
    "database": "general",
    "body": {
        "name": "test",
        "parent": -1
    }
}

response = requests.post(url, headers=headers, json=data)
print(response.text)
```

### Update SQL Instance Content - Python - International

```python
import requests

url = "https://api.alibabacloud.com/api/searchengine/2021-10-25/UpdateSqlInstanceContent"
headers = {
    "Authorization": "Bearer <token>",
    "Content-Type": "application/json"
}
data = {
    "instanceId": "ha-cn-pl32rf0****",
    "database": "general",
    "sqlInstanceId": 5975,
    "content": "select * from test"
}

response = requests.put(url, headers=headers, json=data)
print(response.text)
```

### Create Index with Data Source - Python - China

```python
import requests

url = "https://api.aliyun.com/api/searchengine/2021-10-25/CreateIndex"
headers = {
    "Content-Type": "application/json",
    "Authorization": "Bearer <your_access_token>"
}

payload = {
    "instanceId": "ha-cn-2r42ppr****",
    "body": {
        "name": "index_1",
        "dataSource": "ha-cn-35t3n1y****_index_1",
        "domain": "vpc_hz_domain_1",
        "content": "{\"summarys\":{\"summary_fields\":[\"id\"]},\"indexs\":[{\"index_name\":\"index_id\",\"index_type\":\"PRIMARYKEY64\",\"index_fields\":\"id\",\"has_primary_key_attribute\":true,\"is_primary_key_sorted\":false}],\"attributes\":[\"id\"],\"fields\":[{\"field_name\":\"id\",\"field_type\":\"UINT16\"}],\"table_name\":\"index_2\"}",
        "partition": 2,
        "dataSourceInfo": {
            "dataTimeSec": 1709715164,
            "processPartitionCount": 4,
            "name": "ha-cn-35t3n1y****_index_1",
            "type": "odps",
            "domain": "vpc_hz_domain_1",
            "config": {
                "endpoint": "https://oss-cn-hangzhou.aliyuncs.com",
                "accessKey": "L***p",
                "accessSecret": "5**9a6",
                "project": "bbt_algo_pai",
                "partition": "ds=20230114",
                "table": "bbt_rec_swing_u2i2i_score_be_v1",
                "namespace": "test-namespace",
                "path": "test-hdfs-path",
                "ossPath": "/opensearch/oss.json",
                "bucket": "test-bucket"
            }
        }
    }
}

response = requests.post(url, headers=headers, json=payload)
print(response.text)
```

### Query Logs with Filters - Python - China

```python
import requests

url = 'https://api.aliyun.com/api/searchengine/2021-10-25/ListLogs'
params = {
    'instanceId': 'ha-cn-i7m2roiy504',
    'type': 'push',
    'pageNum': '1',
    'pageSize': '10',
    'startTime': '1706340600',
    'endTime': '1710432000',
    'query': 'status: 200 AND totalTime > 0.01'
}
headers = {
    'Authorization': 'Bearer <token>'
}

response = requests.get(url, params=params, headers=headers)
print(response.json())
```

### Create Application Group Credentials - Python - International

```python
import requests

url = "https://api.alibabacloud.com/api/OpenSearch/2017-12-25/CreateAppGroupCredentials"
headers = {
    "Content-Type": "application/json",
    "Authorization": "Bearer <token>"
}
data = {
    "appGroupIdentity": "app_group_123",
    "dryRun": False,
    "body": {
        "type": "api-token"
    }
}

response = requests.post(url, headers=headers, json=data)
print(response.text)
```

### Replace Application Group Commodity Code - Python - China

```python
import requests

url = "https://api.aliyun.com/api/OpenSearch/2017-12-25/ReplaceAppGroupCommodityCode"
headers = {
    "Content-Type": "application/json",
    "Authorization": "Bearer <your_access_token>"
}

data = {
    "appGroupIdentity": "my_app"
}

response = requests.post(url, headers=headers, json=data)
print(response.status_code)
print(response.json())
```

### CommonRequest Pattern - C# - All

```csharp
using System;
using System.Collections.Generic;
using System.Text;
using Aliyun.Acs.Core;
using Aliyun.Acs.Core.Profile;
using Aliyun.Acs.Core.Exceptions;
using Aliyun.Acs.Core.Http;
using Aliyun.Acs.Core.Auth;

namespace CommonRequestDemo
{
    class Program
    {
        static void Main(string[] args)
        {
           // User identity information.
            // Read the AccessKey ID and AccessKey secret from environment variables.
            // Before you run the sample code, you must configure environment variables. For more information, see the "Configure environment variables" section in this topic.
            Environment.GetEnvironmentVariable("ALIBABA_CLOUD_ACCESS_KEY_ID"), 
            Environment.GetEnvironmentVariable("ALIBABA_CLOUD_ACCESS_KEY_SECRET"));
            /* use STS Token
            AlibabaCloudCredentialsProvider provider = new StsCredentialProvider("<your-access-key-id>", "<your-access-key-secret>", "<your-sts-token>");
            */
            IClientProfile profile = DefaultProfile.GetProfile("cn-qingdao");
            DefaultAcsClient client = new DefaultAcsClient(profile, provider);
            CommonRequest request = new CommonRequest();
            request.Method = MethodType.POST;
            request.Domain = "opensearch.cn-qingdao.aliyuncs.com";
            request.Version = "2017-12-25";
            request.UriPattern = "/v4/openapi/intervention-dictionaries/huan/entries/actions/bulk";
            // request.Protocol = ProtocolType.HTTP;

            request.AddHeadParameters("Content-Type", "application/json");
            String requestBody = "[{\"word\":\"asdf\",\"cmd\":\"add\",\"tokens\":[{\"weight\":7,\"token\":\"asdf\"}]}]";
            request.SetContent(Encoding.UTF8.GetBytes(requestBody), "utf-8", FormatType.JSON);

            try {
                CommonResponse response = client.GetCommonResponse(request);
                Console.WriteLine(response.Data);
            }
            catch (ServerException e)
            {
                Console.WriteLine(e);
            }
            catch (ClientException e)
            {
                Console.WriteLine(e);
            }
        }
    }
}
```

## 常见问题

Q: What authentication method should I use for OpenSearch Instance Management APIs?
A: Use Bearer Token authentication with the `Authorization: Bearer <your_api_key>` header. For SDK usage, configure the `ALIBABA_CLOUD_ACCESS_KEY_ID` and `ALIBABA_CLOUD_ACCESS_KEY_SECRET` environment variables.

Q: Are these APIs synchronous or asynchronous?
A: All OpenSearch Instance Management APIs are synchronous. The server processes requests immediately and returns results in the same response without requiring polling or async task tracking.

Q: What regions are supported for OpenSearch Instance Management?
A: Common regions include cn-hangzhou, cn-shanghai, and cn-beijing. Use `https://api.aliyun.com` for China regions and `https://api.alibabacloud.com` for international regions.

Q: How do I handle errors when calling these APIs?
A: Check the HTTP status code and response body. Successful requests return 2xx status codes with a JSON response containing `requestId` and `result` fields. Error responses include error codes and messages in the response body.

Q: Can I use the CommonRequest pattern with other programming languages?
A: Yes, the CommonRequest pattern is available in multiple Alibaba Cloud SDKs including Java, Python, Go, and C#. The C# example shows the general approach which can be adapted to other languages using their respective SDK documentation.