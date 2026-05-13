---
name: pai-data
description: |
  This skill covers the Platform for AI (PAI) Data Management APIs for managing datasets, dataset versions, files, labels, jobs, feature views, feature entities, label tables, data lineage, and metadata. It supports operations like create, read, update, delete, publish, list, and versioning across PAI's data infrastructure. Use this for dataset lifecycle management, feature store operations, multimodal file metadata handling, and data provenance tracking.
  Trigger: API, SDK, audit, code, create, data, dataset, delete, dependency, entity, feature entity, feature view, file, get, job, label, label table, lineage, list, management, metadata, programming, provenance, publish, relation, relationship, structure, tracking, version, 代码, 作业, 依赖, 元数据, 关系, 实体, 审计, 接口, 数据, 数据集, 文件元数据, 标注, 标签, 标签表, 溯源, 版本, 特征实体, 特征视图, 管理, 结构, 统计, 编程, 血缘, 调用, 追踪
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [管理训练数据集](../../intent/pai-manage-data/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# Platform for AI (PAI) 数据管理 (Data Management)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 管理数据集 (Manage Datasets) | 同步 | 创建、更新、删除、发布和查询数据集及其标签。 |
| 管理数据集版本 (Manage Dataset Versions) | 同步 | 创建、更新、删除和查询数据集的特定版本及标签。 |
| 管理数据集文件 (Manage Dataset Files) | 同步 | 操作数据集中的文件元数据，包括创建、查询、更新和统计。 |
| 管理数据集作业 (Manage Dataset Jobs) | 同步 | 创建、配置、启动、停止和查询数据集处理作业。 |
| 管理特征视图 (Manage Feature Views) | 同步 | Create, get, list, delete, publish, or write to feature views. |
| 管理特征实体 (Manage Feature Entities) | 同步 | Create, get, list, or delete feature entities. |
| 管理标签表 (Manage Label Tables) | 同步 | Get, list, or update label tables in the feature store. |
| 检查模型特征配置 (Check Model Feature Configuration) | 同步 | Verify model feature configuration against feature store settings. |
| 列出可用特征 (List Available Features) | 同步 | Retrieve available features for model feature creation. |
| 管理项目特征 (Manage Project Features) | 同步 | Get project feature entities or list project feature views. |
| 管理数据血缘 (Manage Data Lineage) | 同步 | 管理数据血缘实体和关系 |
| 管理数据集标签 (Manage Dataset Labels) | 同步 | 管理数据集的标签 |
| 管理通用数据集 (Manage Dataset) | 同步 | 管理通用数据集 |
| 管理关系数据 (Manage Relationship Data) | 同步 | 管理数据之间的关系 |

## API 调用模式

### 认证方式
The primary authentication method is Bearer Token authentication.

- Use the header: `Authorization: Bearer <your_api_key>`
- Store your token in the environment variable: `ALIBABA_CLOUD_ACCESS_TOKEN`
- All API requests must include this header for authorization

### 服务端点 (Endpoint)
The APIs use region-specific endpoints with the following pattern:

`https://api.aliyun.com/api/{service}/{version}` (China regions)  
`https://api.alibabacloud.com/api/{service}/{version}` (International regions)

Common regions include:
- `cn-hangzhou`
- `cn-shanghai`
- `cn-beijing`

Service names include `AIWorkSpace` (for dataset management) and `PaiFeatureStore` (for feature store operations).

### 同步
All operations in the Data Management domain follow a synchronous request-response pattern:

1. Send an HTTP request (GET, POST, PUT, or DELETE) to the appropriate endpoint
2. Include required parameters in the URL query string (for GET/DELETE) or request body (for POST/PUT)
3. Include the `Authorization: Bearer <token>` header
4. Receive an immediate JSON response with the operation result
5. Handle success (HTTP 200) or error (HTTP 4xx/5xx) responses accordingly

For paginated operations (like ListDatasets), use `PageNumber` and `PageSize` parameters to control results.

## 参数参考

### 管理数据集 (Manage Datasets)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| Name | string | true | The name of the dataset. The name must meet the following requirements: Starts with a lowercase letter, an uppercase letter, a number, or a Chinese character. Can contain underscores (_) and hyphens (-). Must be 1 to 127 characters long. |
| Property | string | true | The property of the dataset. Valid values: FILE, DIRECTORY. |
| DataSourceType | string | true | The type of the data source. Valid values: OSS, NAS, EXTREMENAS, CPFS, BMCPFS, MAXCOMPUTE, URL. |
| Uri | string | true | The URI of the data. The URI format varies based on the DataSourceType value. |
| DataType | string | false | The data type of the dataset. The default value is COMMON. Valid values: COMMON, PIC, TEXT, VIDEO, AUDIO. |
| Labels | array | false | A list of labels. |
| WorkspaceId | string | false | The ID of the workspace to which the dataset belongs. |
| Accessibility | string | false | The visibility of the dataset in the workspace. Valid values: PRIVATE (default), PUBLIC, ROLE_PUBLIC. |
| DatasetId | string | true | The ID of the dataset. For more information, see ListDatasets. |

### 管理数据集版本 (Manage Dataset Versions)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| DatasetId | string | true | The dataset ID. For more information about how to obtain the dataset ID, see ListDatasets. |
| VersionName | string | true | The dataset version. The version must be later than v1. Version v1 is deleted when the dataset is deleted. |
| Property | string | true | The property of the dataset. Valid values: FILE, DIRECTORY. |
| DataSourceType | string | true | The type of the data source. If you specify multiple types, separate them with commas (,). Valid values: NAS, OSS, CPFS. |
| Uri | string | true | The URI for the dataset. |
| Description | string | false | A custom description for the dataset version. This helps distinguish different dataset versions. |
| Labels | array | false | A list of tags for the dataset version. |

### 管理数据集文件 (Manage Dataset Files)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| DatasetId | string | true | The dataset ID. For more information, see ListDatasets. |
| DatasetVersion | string | true | The name of the dataset version. |
| WorkspaceId | string | true | The ID of the workspace where the dataset is located. For more information, see ListWorkspaces. |
| DatasetFileMetaId | string | true | The ID of the dataset file metadata. |
| QueryType | string | false | The search type. Valid values: MIX, TAG, VECTOR. |
| QueryText | string | false | The text to search for. |
| AggregateBy | string | false | The metadata field used for statistical aggregation. Valid values: filedir, filetype, tags.user, tags.user-delete-ai-tags, tags.ai, tags.all. |

### 管理数据集作业 (Manage Dataset Jobs)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| DatasetId | string | true | The dataset ID. For more information about how to obtain the dataset ID, see ListDatasets. |
| WorkspaceId | string | true | The workspace ID. For more information about how to obtain the workspace ID, see ListWorkspaces. |
| JobAction | string | true | The task operation. Supported values: SemanticIndex, IntelligentTag, FileMetaExport, FileMetaBuild, IntelligentTagRevert, FileMetaImport. |
| JobMode | string | false | The task type. Supported values: Full (default), Increment. |
| JobSpec | string | true | The task details. |
| DatasetJobId | string | true | Dataset task ID |

### 管理特征视图 (Manage Feature Views)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| InstanceId | string | true | Instance ID. Get this ID using the ListInstances API. |
| ProjectId | string | true | Project ID. |
| Name | string | true | Feature view name. |
| Type | string | true | Type. Batch: offline feature, Stream: real-time feature |
| WriteMethod | string | true | Write method. ByReadyMadeTable: Register using an existing table, Custom: Customize table schema |
| SyncOnlineTable | boolean | true | Sync online feature table. Values: true: Yes, false: No |
| FeatureViewId | string | true | The ID of the feature view. You can obtain the ID by calling the ListFeatureViews operation. |
| JoinIds | array | true | List of Join IDs to query. |

### 管理特征实体 (Manage Feature Entities)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| InstanceId | string | true | The instance ID. Get it from the ListInstances API. |
| ProjectId | string | true | The project ID. Get it from the ListInstances API. |
| JoinId | string | true | The Join ID used to associate feature views. |
| Name | string | true | The feature entity name. |
| FeatureEntityId | string | true | The feature entity ID. Obtain it from the ListFeatureEntities API. |

### DatasetLabel

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| Key | string | true | Key |
| Value | string | true | Value |

### Dataset

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| DatasetId | string | true | The ID of the dataset. |
| Name | string | true | The name of the dataset. |
| DataSourceType | string | true | The type of the data source. |
| Uri | string | true | URI examples: OSS data source, General-purpose NAS data source, CPFS 1.0 data source, CPFS 2.0 data source. |
| DataType | string | true | The data type of the dataset. Valid values: COMMON, PIC, TEXT, VIDEO, AUDIO. |
| Property | string | true | Indicates whether the dataset corresponds to a single file or a directory. Valid values: FILE, DIRECTORY. |
| WorkspaceId | string | true | The ID of the workspace where the dataset is located. |
| Accessibility | string | true | The visibility of the dataset in the workspace. Valid values: PRIVATE, PUBLIC, ROLE_PUBLIC. |

### Relationship

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| Attributes | object | false | Attributes |
| DataChannel | string | false | DataChannel |
| RelationshipGuid | string | false | RelationshipGuid |
| RelationshipType | string | false | RelationshipType |

### LineageEntity

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| Attributes | object | false | Attributes |
| EntityType | string | false | EntityType |
| Name | string | false | Name |
| QualifiedName | string | false | QualifiedName |

### LineageRelation

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| DestEntityQualifiedName | string | false | DestEntityQualifiedName |
| RelationshipGuid | string | false | RelationshipGuid |
| SrcEntityQualifiedName | string | false | SrcEntityQualifiedName |

## 代码示例

### 创建数据集 - Python - China

```python
import requests

url = "https://api.aliyun.com/api/AIWorkSpace/2021-02-04/CreateDataset"
headers = {
    "Content-Type": "application/json",
    "Authorization": "Bearer <token>"
}

data = {
    "Name": "myName",
    "Property": "DIRECTORY",
    "DataSourceType": "NAS",
    "Uri": "nas://09f****f2.cn-hangzhou/",
    "DataType": "COMMON",
    "Description": "This is a description of the dataset."
}

response = requests.post(url, headers=headers, json=data)
print(response.json())
```

### 列出数据集 - Bash - China

```bash
curl -X GET "https://api.aliyun.com/api/AIWorkSpace/2021-02-04/ListDatasets?PageNumber=1&PageSize=10&Order=ASC&Name=myName&Properties=FILE&DataSourceTypes=OSS&DataTypes=COMMON,TEXT&SourceId=d-rbvg5wzljzjhc9ks92&SourceTypes=USER,ITAG&WorkspaceId=324**&Label=test&Provider=pai&SourceDatasetId=d-rcdg3wxxxxxhc5jk87&SortBy=GmtCreateTime&ShareScope=BY_ME&Edition=BASIC&Accessibility=PRIVATE&DatasetIds=d-rcdg3wxxxxxhc5jk87" \
-H "Authorization: Bearer <token>" \
-H "Content-Type: application/json"
```

### 创建数据集版本 - Python - China

```python
import requests

url = "https://api.aliyun.com/api/AIWorkSpace/2021-02-04/CreateDatasetVersion"
headers = {
    "Content-Type": "application/json",
    "Authorization": "Bearer <your_access_token>"
}

data = {
    "DatasetId": "d-rbvg5*****jhc9ks92",
    "body": {
        "Property": "DIRECTORY",
        "DataSourceType": "OSS",
        "Uri": "oss://mybucket.oss-cn-beijing.aliyuncs.com/mypath/",
        "Labels": ["tag1", "tag2"],
        "SourceType": "USER",
        "SourceId": "d-a0xbe5n03bhqof46ce",
        "Options": "{ \"mountPath\": /mnt/data/ }",
        "Description": "This is a description of the dataset version.",
        "DataSize": 19000,
        "DataCount": 300,
        "ImportInfo": "{ \"region\": \"cn-wulanchabu\", \"fileSystemId\": \"bmcpfs-xxxxxxxxxxx\", \"path\": \"/mnt\", \"mountTarget\": \"cpfs-xxxxxxxxxxxx-vpc-gacs9f.cn-wulanchabu.cpfs.aliyuncs.com\", \"isVpcMount\": true }"
    }
}

response = requests.post(url, headers=headers, json=data)
print(response.status_code)
print(response.json())
```

### 创建特征视图 - Python - China

```python
import requests

url = "https://api.aliyun.com/api/PaiFeatureStore/2023-06-21/CreateFeatureView"
headers = {
    "Content-Type": "application/json",
    "Authorization": "Bearer <your_access_token>"
}

payload = {
    "InstanceId": "fs-cn-********",
    "ProjectId": "3",
    "Name": "FeatureView1",
    "Type": "Batch",
    "WriteMethod": "Custom",
    "SyncOnlineTable": True,
    "Fields": [
        {
            "Name": "age",
            "Type": "INT32",
            "Attributes": ["Partition"]
        }
    ]
}

response = requests.post(url, headers=headers, json=payload)
print(response.status_code)
print(response.json())
```

### 删除数据集标签 - Python - All

```python
import requests

url = 'https://api.aliyun.com/api/AIWorkSpace/2021-02-04/DeleteDatasetLabels'
params = {
    'DatasetId': 'd-rbvg5****jhc9ks92',
    'LabelKeys': 'key1,key2'
}
headers = {
    'Authorization': 'Bearer <token>'
}

response = requests.delete(url, params=params, headers=headers)
print(response.text)
```

### 获取数据集文件元数据统计 - Python - China

```python
import requests

url = 'https://api.aliyun.com/api/AIWorkSpace/2021-02-04/GetDatasetFileMetasStatistics'
params = {
    'DatasetId': 'd-rbvg5wz****c9ks92',
    'DatasetVersion': 'v1',
    'WorkspaceId': '145883',
    'AggregateBy': 'filedir',
    'MaxResults': '10'
}
headers = {
    'Authorization': 'Bearer <token>'
}

response = requests.get(url, params=params, headers=headers)
print(response.json())
```

### 列出特征实体 - Python - China

```python
import requests

url = 'https://api.aliyun.com/api/PaiFeatureStore/2023-06-21/ListFeatureEntities'
params = {
    'InstanceId': 'fs-cn-********',
    'ProjectId': '3',
    'Name': 'feature_entity_1',
    'PageNumber': '1',
    'PageSize': '10',
    'Owner': '1231432*****',
    'SortBy': 'GmtModifiedTime',
    'Order': 'Desc',
    'FeatureEntityIds': '4',
    'ParentFeatureEntityId': '1'
}
headers = {
    'Authorization': 'Bearer <token>'
}

response = requests.get(url, params=params, headers=headers)
print(response.json())
```

### 发布特征视图表 - Python - International

```python
import requests

url = "https://api.alibabacloud.com/api/PaiFeatureStore/2023-06-21/PublishFeatureViewTable"
headers = {
    "Content-Type": "application/json",
    "Authorization": "Bearer <token>"
}
data = {
    "InstanceId": "fs-cn-********",
    "FeatureViewId": "3",
    "Mode": "Overwrite",
    "OfflineToOnline": True
}

response = requests.post(url, headers=headers, json=data)
print(response.text)
```

## 常见问题

Q: How do I authenticate my API requests to the PAI Data Management services?
A: Use Bearer Token authentication by including the header `Authorization: Bearer <your_access_token>` in all your requests. Store your token securely in the environment variable `ALIBABA_CLOUD_ACCESS_TOKEN`.

Q: What's the difference between AIWorkSpace and PaiFeatureStore API endpoints?
A: AIWorkSpace endpoints (under `/api/AIWorkSpace/`) handle general dataset management operations like creating datasets, versions, and files. PaiFeatureStore endpoints (under `/api/PaiFeatureStore/`) are specifically for feature store operations like managing feature views, entities, and label tables.

Q: How do I handle pagination when listing large numbers of datasets or feature views?
A: Use the `PageNumber` and `PageSize` parameters in your list requests. Start with `PageNumber=1` and increment it until you receive fewer results than your `PageSize`. Typical page sizes range from 10-100 items per page.

Q: Can I delete the first version (v1) of a dataset separately?
A: No, version v1 cannot be deleted separately. It is automatically deleted when you delete the entire dataset using the DeleteDataset operation. Only versions later than v1 can be deleted individually using DeleteDatasetVersion.

Q: What data sources are supported for datasets?
A: Supported data source types include OSS, NAS, EXTREMENAS, CPFS, BMCPFS, MAXCOMPUTE, and URL. Each has specific URI formatting requirements documented in the API reference.