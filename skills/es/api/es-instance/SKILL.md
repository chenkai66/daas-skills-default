---
name: es-instance
description: |
  Manage Elasticsearch clusters, instances, and resources through APIs. This skill covers cluster lifecycle operations, scheduled tasks, index management, SQL instance handling, model configuration, advanced configurations, data sources, quota management, and resource tagging. It includes capabilities for creating, listing, modifying, and deleting various Elasticsearch resources programmatically.
  Trigger: API, Elasticsearch quota, Elasticsearch tasks, SDK, SQL instance, alias, approve, automation, cluster, code, config, configuration, credentials, cron schedule, folder, index, instance, log, model, node, pause policy, proceeding, programming, quota, quota API, quota SDK, quota management, region, resource, review, scheduled task, storage limits, storage quota, table, tag, task, task API, task SDK, task scheduling, 代码, 接口, 编程, 调用
---

# Elasticsearch 实例与资源管理 (Instance and Resource Management)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 管理集群 (Manage Cluster) | 同步 | Create, list, describe, modify, or delete Elasticsearch clusters. |
| 管理定时任务 (Manage Scheduled Task) | 同步 | Create, list, describe, modify, or remove scheduled tasks for Elasticsearch instances. |
| 管理粗排表达式 (Manage First Rank) | 同步 | Create, list, describe, modify, or remove first rank (rough sort) expressions. |
| 管理排序脚本 (Manage Sort Script) | 同步 | Create, compile, update, release, delete, or retrieve sort scripts and their files. |
| 管理应用分组 (Manage App Group) | 同步 | Describe app groups and manage their commodity codes or credentials. |
| 管理SQL实例 (Manage SQL Instance) | 同步 | Create, clone, execute, update, or delete SQL instances and folders. |
| 管理模型 (Manage Model) | 同步 | Create, list, get, modify, or delete embedding and analysis models. |
| 管理索引表 (Manage Index Table) | 同步 | Create, list, get, modify, delete, or reindex tables. |
| 管理别名 (Manage Alias) | 同步 | Create, list, modify, or delete index aliases. |
| 管理高级配置 (Manage Advanced Config) | 同步 | Create, list, modify, publish, or delete advanced configuration files and directories. |
| 管理数据源 (Manage Data Source) | 同步 | Delete data sources or manage their generations. |
| 管理索引 (Manage Index) | 同步 | Create or rebuild indexes. |
| 管理配额审核任务 (Manage Quota Review Tasks) | 同步 | List quota review tasks. |
| 管理进行中任务 (Manage Proceedings) | 同步 | List proceedings or get proceeding status. |
| 管理集群任务 (Manage Cluster Tasks) | 同步 | List cluster tasks, data source tasks, or general tasks; stop FSM tasks. |
| 管理部署图 (Manage Deploy Graph) | 同步 | Get deployment graph information. |
| 管理节点配置 (Manage Node Config) | 同步 | Get or modify node configurations. |
| 管理实例日志 (Manage Instance Logs) | 同步 | List instance logs. |
| 管理暂停策略 (Manage Pause Policy) | 同步 | List or modify pause policies. |
| 管理摘要 (Manage Summaries) | 同步 | Update summary configurations. |
| 管理获取字段 (Manage Fetch Fields) | 同步 | Update fetch fields configurations. |
| 管理函数资源 (Manage Function Resource) | 同步 | Delete function resources. |
| 管理合并表 (Manage Merged Table) | 同步 | Query merged table information. |
| 管理区域端点 (Manage Region Endpoints) | 同步 | Get region endpoint information. |
| 强制切换实例 (Force Switch Instance) | 同步 | Force switch an Elasticsearch instance. |
| 审批配额请求 (Approve Quota Request) | 同步 | Manage and approve quota review tasks. |
| 列出标签资源 (List Tag Resources) | 同步 | List resources associated with specific tags. |
| 标记资源 (Tag Resources) | 同步 | Apply tags to resources. |
| 取消标记资源 (Untag Resources) | 同步 | Remove tags from resources. |
| 获取配额审核任务详情 (Get Quota Review Task Details) | 同步 | Retrieve details about quota review tasks. |
| 配置配额 (Configure Quota) | 同步 | Set up storage quotas for Elasticsearch resources. |
| 设置Cron调度 (Set Cron Schedule) | 同步 | Configure cron-based scheduling rules for scheduled tasks. |

## API 调用模式

### 认证方式
The primary authentication method is Bearer Token authentication.

- Use the header: `Authorization: Bearer <your_access_token>`
- Store your access token in the environment variable: `ALIBABA_CLOUD_ACCESS_TOKEN`

### 服务端点 (Endpoint)
APIs use region-specific endpoints with the following pattern:

`https://api.aliyun.com/api/searchengine/2021-10-25/{operation}` (China regions)
`https://api.alibabacloud.com/api/searchengine/2021-10-25/{operation}` (International regions)

Common regions include:
- cn-hangzhou (China Hangzhou)
- cn-shanghai (China Shanghai) 
- cn-beijing (China Beijing)

For OpenSearch-specific operations, endpoints follow this pattern:
`https://api.aliyun.com/v4/openapi/{resource-path}` (China)
`https://api.alibabacloud.com/v4/openapi/{resource-path}` (International)

## 参数参考

### 管理集群 (Manage Cluster)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| instanceId | string | true | The instance ID. |
| name | string | false | The cluster name. |
| description | string | false | The description of the cluster. |
| queryNode.number | integer | false | The number of QRS workers. |
| dataNode.number | integer | false | The number of Searcher workers. |
| dataNode.partition | string | false | The number of shards. |
| autoLoad | boolean | false | Specifies whether to enable automatic connection. |
| clusterName | string | false | The name of the cluster |

### 管理模型 (Manage Model)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| instanceId | string | true | The instance ID. |
| modelName | string | true | The name of the model. |
| modelType | string | false | The model type. Supported types: text_embedding, text_sparse_embedding, image_embedding, image_analyze. |
| dimension | integer | false | The dimension of the model. This parameter is required if `modelType` is `text_embedding` or `image_embedding`. |
| url | string | false | The endpoint of the model service. |
| method | string | false | The HTTP method to access the model service. Supported methods: PUT and POST. |
| Authorization | string | false | The authentication information. Format: Bearer access_token |
| Content-Type | string | false | The content type of the HTTP request. |

### 管理SQL实例 (Manage SQL Instance)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| instanceId | string | true | The instance ID. |
| database | string | true | The name of the database. |
| sqlInstanceId | integer | true | The ID of the SQL instance. |
| name | string | true | The name of the SQL instance. |
| parent | integer | true | The unique ID of the parent task. |
| targetFolderId | integer | true | The ID of the target SQL instance. |
| content | string | true | The SQL content. |

### 管理索引表 (Manage Index Table)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| instanceId | string | true | The instance ID. |
| tableName | string | true | The name of the index table. |
| dryRun | boolean | false | Specifies whether to perform a dry run to check the validity of the data source. |
| partitionCount | integer | false | The number of partitions. |
| dataTimeSec | integer | false | The timestamp in seconds. Required for API data sources. |
| partition | string | false | The partition in the MaxCompute table. Required for odps type. |

## 代码示例

### CreateCluster - Python - all

```python
import requests

url = "https://api.alibabacloud.com/api/searchengine/2021-10-25/CreateCluster"
headers = {
    "Authorization": "Bearer <your-access-token>",
    "Content-Type": "application/json"
}

payload = {
    "name": "cluster1",
    "queryNode": {
        "number": 1
    },
    "dataNode": {
        "number": 2
    },
    "description": "The description of the cluster",
    "autoLoad": True
}

response = requests.post(url, headers=headers, json=payload)
print(response.json())
```

### RemoveScheduledTask - Python - all

```python
import requests

url = 'https://api.aliyun.com/v4/openapi/app-groups/{appGroupIdentity}/scheduled-tasks/{taskId}'
headers = {
    'Authorization': 'Bearer <token>'
}

response = requests.delete(url, headers=headers)
print(response.text)
```

### DeleteSortScript - Python - china

```python
import requests

url = "https://api.aliyun.com/v4/openapi/app-groups/{appGroupIdentity}/apps/{appVersionId}/sort-scripts/{scriptName}"
headers = {
    "Content-Type": "application/json",
    "Authorization": "Bearer <your_access_token>"
}

response = requests.delete(url, headers=headers)
print(response.status_code)
print(response.json())
```

### CreateModel - Python - china

```python
import requests

url = "https://api.aliyun.com/api/searchengine/2021-10-25/CreateModel"
headers = {
    "Authorization": "Bearer OS-v0********6vvs",
    "Content-Type": "application/json"
}
body = {
    "name": "test",
    "modelType": "text_embedding",
    "dimension": 128,
    "url": "http://***.platform-cn-shanghai.opensearch.aliyuncs.com/v3/openapi/workspaces/default/text-embedding/ops-text-embedding-001",
    "method": "POST",
    "request": {
        "header": {
            "Authorization": "Bearer OS-v0********6vvs",
            "Content-Type": "application/json"
        },
        "urlParams": {
            "build": "key: value",
            "search": "key: value"
        },
        "parameters": {
            "build": {
                "input_type": "query"
            },
            "search": {
                "input_type": "document"
            }
        },
        "requestBody": "{\"input\": [\"%{input}\"], \"input_type\": \"%{input_type}\"}"
    }
}

response = requests.post(url, headers=headers, json=body)
print(response.status_code)
print(response.json())
```

### CreateSqlInstance - Python - international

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

### GetTable - Python - all

```python
import requests

url = "https://api.aliyun.com/openapi/ha3/instances/ha-cn-pl32rf0****/tables/test_summary"
headers = {
    "Authorization": "Bearer <your-access-token>",
    "Content-Type": "application/json"
}

response = requests.get(url, headers=headers)
print(response.json())
```

### ListLogs - Python - china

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

### TagResources - Python - all

```python
import requests

url = 'https://api.aliyun.com/api/OpenSearch/2017-12-25/ListTagResources'
headers = {
    'Authorization': 'Bearer <token>',
    'Content-Type': 'application/json'
}

response = requests.get(url, headers=headers)
print(response.json())
```

## 常见问题

Q: What authentication method should I use for Elasticsearch instance management APIs?
A: Use Bearer Token authentication with the header `Authorization: Bearer <your_access_token>`. Store your access token in the `ALIBABA_CLOUD_ACCESS_TOKEN` environment variable.

Q: How do I handle region-specific endpoints for my Elasticsearch operations?
A: Use `api.aliyun.com` for China regions (cn-hangzhou, cn-shanghai, cn-beijing) and `api.alibabacloud.com` for international regions. The base path remains consistent across regions.

Q: What's the difference between managing clusters and managing SQL instances in Elasticsearch?
A: Cluster management handles the overall Elasticsearch cluster infrastructure (nodes, shards, configuration), while SQL instance management deals with SQL development resources within the cluster, including queries, folders, and execution environments.

Q: How can I configure storage quotas for my Elasticsearch resources?
A: Use the quota configuration parameters including `docSize` (storage capacity in GB), `computeResource` (logical compute units), and `spec` (application specifications like opensearch.share.common).

Q: What are the supported model types for embedding and analysis in Elasticsearch?
A: Supported model types include `text_embedding`, `text_sparse_embedding`, `image_embedding`, and `image_analyze`. Each requires specific parameters like dimension for embedding models.