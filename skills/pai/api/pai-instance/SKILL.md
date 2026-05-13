---
name: pai-instance
description: |
  Manage Platform for AI (PAI) instances including resource groups, machine groups, nodes, quotas, endpoints, web terminals, workloads, components, slots, experiments, snapshots, algorithms, training jobs, and layers/crowds/labs.
  Covers create, list, get, update, delete, bind, unbind, scale, check, validate operations.
  Supports synchronous API calls with Bearer token authentication.
  Works across Alibaba Cloud regions like cn-hangzhou, cn-shanghai, cn-beijing.
  Handles dataset acceleration, experiment plan templates, cluster resources, and snapshot management.
  Trigger: API, SDK, algorithm, backup, code, component, create, crowd, delete, endpoint, experiment, get, instance, laboratory, layer, list, machine group, node, programming, quota, resource group, restore, slot, snapshot, training job, update, web terminal, workload, 代码, 接口, 编程, 调用
---

# Platform for AI (PAI) 实例管理 (Instance Management)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 管理资源组 (Manage Resource Groups) | 同步 | Create, list, get, update, delete, and change resource groups for organizing AI resources. |
| 管理机器组 (Manage Machine Groups) | 同步 | Create, list, get, and delete machine groups within resource groups. |
| 管理节点 (Manage Nodes) | 同步 | List, get details, monitor metrics, and perform operations like cordon/drain on compute nodes. |
| 管理配额 (Manage Quotas) | 同步 | Create, list, get, update, delete, and scale resource quotas and view usage statistics. |
| 管理终端节点 (Manage Endpoints) | 同步 | Create, list, describe, delete, bind, and unbind endpoints for service access. |
| 管理Web终端 (Manage Web Terminal) | 同步 | Check availability and create web terminal connections to instances. |
| 管理工作负载 (Manage Workloads) | 同步 | List and get details about workloads running on the platform. |
| 管理组件 (Manage Components) | 同步 | List and describe platform components. |
| 管理插槽 (Manage Slots) | 同步 | Create slots for resource allocation. |
| 管理实验 (Manage Experiments) | 同步 | Get experiment details and retrieve experiment result data. |
| 管理实验计划模板 (Manage Experiment Plan Templates) | 同步 | Create, delete, get, list, and update experiment plan templates. |
| 管理资源 (Manage Resources) | 同步 | Create, get, and validate cluster resources. |
| 管理算法 (Manage Algorithms) | 同步 | Get algorithm details. |
| 管理训练作业 (Manage Training Jobs) | 同步 | Get training job details. |
| 管理层级/人群/实验室 (Manage Layers/Crowds/Labs) | 同步 | Delete layers, crowds, and laboratories. |
| 创建快照 (Create Snapshot) | 同步 | Create a point-in-time snapshot of an instance state. |
| 删除快照 (Delete Snapshot) | 同步 | Remove an existing snapshot from storage. |
| 获取快照详情 (Get Snapshot Details) | 同步 | Retrieve metadata and status information about a specific snapshot. |
| 更新快照 (Update Snapshot) | 同步 | Modify properties or tags associated with a snapshot. |

## API 调用模式

### 认证方式
Use Bearer Token authentication for all PAI Instance Management APIs.

- Include the header: `Authorization: Bearer <your_api_key>`
- Store your API key in the environment variable: `DASHSCOPE_API_KEY`
- This is the recommended and most commonly used authentication method across all PAI APIs

### 服务端点 (Endpoint)
PAI Instance Management APIs use product-specific base URLs with regional variations:

- General pattern: `https://api.aliyun.com/api/{Product}/{Version}/{Operation}` (China regions)
- International pattern: `https://api.alibabacloud.com/api/{Product}/{Version}/{Operation}` (International regions)
- Common regions: cn-hangzhou, cn-shanghai, cn-beijing

Different API operations belong to different products:
- PAI Studio APIs: `/api/PaiStudio/2022-01-12/`
- Dataset Acceleration APIs: `/api/PAIElasticDatasetAccelerator/2022-08-01/`
- CNP APIs: `/api/eflo-cnp/2023-08-28/`
- LangStudio APIs: `/api/PAILangStudio/2024-07-10/`

### 同步调用模式
All Instance Management APIs follow a synchronous request-response pattern:

1. Send an HTTP request (GET, POST, PUT, or DELETE) to the appropriate endpoint
2. Include required parameters either as query parameters (GET) or in the request body (POST/PUT)
3. Include the `Authorization: Bearer <token>` header
4. Receive an immediate JSON response with the requested data or operation result
5. Handle any errors indicated by HTTP status codes and error messages in the response

For GET requests, parameters are passed as URL query parameters. For POST and PUT requests, parameters are included in the JSON request body. DELETE requests typically include identifiers as path parameters or query parameters.

## 参数参考

### 管理资源组 (Manage Resource Groups)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| ResourceGroupID | string | false | The ID of the resource group. |
| Name | string | false | Resource group name. |
| Description | string | false | Resource group description. |
| UserVpc | UserVpc | false | VPC connectivity information for the resource group. |
| ResourceType | string | false | Resource type. Valid values: Ecs: general computing resources, Lingjun: Lingjun resources |
| ComputingResourceProvider | string | false | Compute resource type for the resource group. |
| Tag | array<object> | false | List of tags to add. Maximum 20 items. |
| Key | string | false | The tag key of the instance. N ranges from 1 to 20. |
| Value | string | false | Tag value for the resource group. N ranges from 1 to 20. |
| Version | string | false | Resource group version. This parameter takes effect only when the resource type is ECS. |

### 管理机器组 (Manage Machine Groups)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| MachineGroupID | string | true | The ID of the machine group. |
| ResourceGroupID | string | true | The resource group ID. |
| Name | string | false | The name of the machine group. |
| CreatorID | string | false | The ID of the user who created the machine group. |
| PaymentType | string | false | The payment type. |
| PaymentDurationUnit | string | false | The billing duration unit of the machine group. |
| PaymentDuration | string | false | The payment duration. If PaymentDurationUnit is set to Month, valid values are 1, 2, 3, 4, 5, 6, 7, 8, 9, 12, 24, 36, 48, and 60. |
| EcsSpec | string | false | The ECS instance type. |
| PageNumber | integer | false | The page number. |
| PageSize | integer | false | The number of entries per page. |
| Order | string | false | The sort order. Asc: Sorts the results in ascending order. Desc: Sorts the results in descending order. |
| SortBy | string | false | The field to sort by. |
| Status | string | false | The instance status. Creating: The instance is being created. Ready: The instance is running. Expiring: The instance is expiring. Expired: The instance has expired. Stopping: The instance is being stopped. Stopped: The instance is stopped. |

### 管理节点 (Manage Nodes)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| ResourceGroupIds | string | false | A comma-separated list of resource group IDs. You must specify either this parameter or QuotaId. |
| QuotaId | string | false | The ID of the resource quota that contains the nodes. |
| NodeTypes | string | false | A comma-separated list of node specifications. |
| AcceleratorType | string | false | The accelerator type. Valid values: CPU, GPU. |
| GPUType | string | false | The GPU type. Fuzzy matching is supported. |
| NodeStatuses | string | false | A comma-separated list of node statuses. |
| PageNumber | integer | false | The page number. The first page is 1. |
| PageSize | integer | false | The number of entries to return per page. |
| SortBy | string | false | The field by which to sort the results. |
| Order | string | false | The sort order. Valid values: desc (Descending), asc (Ascending). |
| Verbose | boolean | false | Specifies whether to return resource usage information. |
| NodeNames | string | false | A comma-separated list of node names. |

### 管理配额 (Manage Quotas)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| QuotaId | string | true | The ID of the resource quota. |
| QuotaName | string | false | The name of the quota. |
| ResourceType | string | false | The resource type of the quota. Valid values are Lingjun, ECS, and ACS. |
| ParentQuotaId | string | false | The ID of the parent quota. |
| ResourceGroupIds | array | false | The list of dedicated resource groups. |
| AllocateStrategy | string | false | The allocation policy for the quota. Currently, only ByNodeSpecs is supported. |
| Min | ResourceSpec | false | The configuration of the minimum quota. |
| Description | string | false | The description of the quota. |
| Labels | array | false | The labels of the quota. |
| QueueStrategy | string | false | Four queuing policies are supported for the quota. |
| Verbose | boolean | false | Specifies whether to return detailed information. |

### 管理终端节点 (Manage Endpoints)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| EndpointId | string | true | The ID of the dataset acceleration slot mount target. |
| SlotId | string | true | The ID of the dataset acceleration slot. |
| Name | string | false | The name of the mount target. |
| Type | string | false | The network type of the mount target. |
| VpcId | string | false | The ID of the VPC for the mount target. |
| VswitchId | string | false | The ID of the vSwitch for the mount target. |
| InstanceId | string | true | The ID of the acceleration instance. |

### 管理快照 (Manage Snapshots)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| SnapshotId | string | false | The snapshot ID. |
| WorkspaceId | string | false | The workspace ID. |
| Accessibility | string | false | Workspace visibility. Valid values: PRIVATE, PUBLIC. |
| CreationType | string | false | Snapshot creation type. Valid values: ManualCreated, DeploymentAutoCreated, EvaluationAutoCreated. |
| SnapshotName | string | false | Snapshot name. Requirements: Can contain only letters, digits, and underscores (_); Must start with a letter; Length must be 1 to 256 characters. |
| Description | string | false | Description of the snapshot. |
| WorkDir | string | false | OSS working directory for storing the snapshot. |
| SnapshotResourceType | string | false | Snapshot resource type. Valid values: Flow: pipeline. |
| SnapshotResourceId | string | false | Snapshot resource ID. |

## 代码示例

### Delete Resource Group - Python - China

```python
import requests

url = 'https://api.aliyun.com/api/PaiStudio/2022-01-12/DeleteResourceGroup'
params = {'ResourceGroupID': 'rgvl9d6utwcscukh'}
headers = {'Authorization': 'Bearer <token>'}

response = requests.delete(url, params=params, headers=headers)
print(response.text)
```

### List Resource Group Machine Groups - Python - China

```python
import requests

url = 'https://api.aliyun.com/api/PaiStudio/2022-01-12/ListResourceGroupMachineGroups'
params = {
    'ResourceGroupID': 'rgf0zhfqn1d4ity2',
    'PageNumber': 1,
    'PageSize': 10
}
headers = {
    'Authorization': 'Bearer <token>'
}

response = requests.get(url, params=params, headers=headers)
print(response.json())
```

### Get Node Metrics - Python - All Regions

```python
import requests

url = 'https://api.aliyun.com/api/PaiStudio/2022-01-12/GetNodeMetrics'
params = {
    'ResourceGroupID': 'rgf0zhfqn1d4ity2',
    'MetricType': 'CpuUsageRate'
}
headers = {
    'Authorization': 'Bearer <token>'
}

response = requests.get(url, params=params, headers=headers)
print(response.json())
```

### List Quota Workloads - Python - China

```python
import requests

url = "https://api.aliyun.com/api/PaiStudio/2022-01-12/ListQuotaWorkloads"
params = {
    "QuotaId": "quota1y9qarq****",
    "PageNumber": 1,
    "PageSize": 10
}
headers = {
    "Authorization": "Bearer <token>",
    "Content-Type": "application/json"
}

response = requests.get(url, params=params, headers=headers)
print(response.json())
```

### Describe Component - Python - All Regions

```python
import requests

url = "https://api.aliyun.com/api/PAIElasticDatasetAccelerator/2022-08-01/DescribeComponent"
headers = {
    "Content-Type": "application/json",
    "Authorization": "Bearer <your_access_token>"
}
params = {
    "ComponentId": "cmpt-my1tk3jggooi5uwks5",
    "RenderTemplate": True
}

response = requests.get(url, headers=headers, params=params)
print(response.json())
```

### Get Training Job - Python - China

```python
import requests

url = "https://api.aliyun.com/api/PaiStudio/2022-01-12/GetTrainingJob"
params = {
    "TrainingJobId": "train129f212o89d"
}
headers = {
    "Authorization": "Bearer <token>"
}

response = requests.get(url, params=params, headers=headers)
print(response.json())
```

### Delete Snapshot - Bash - All Regions

```bash
curl -X DELETE https://api.alibabacloud.com/api/v1/langstudio/snapshots/snap-asfg******123
```

### List Components - Python - International

```python
import requests

url = 'https://api.alibabacloud.com/api/PAIElasticDatasetAccelerator/2022-08-01/ListComponents'
headers = {
    'Authorization': 'Bearer <token>'
}

response = requests.get(url, headers=headers)
print(response.json())
```

## 常见问题

Q: How do I authenticate my API requests to PAI Instance Management services?
A: Use Bearer Token authentication by including the header `Authorization: Bearer <your_api_key>` in all requests. Store your API key in the `DASHSCOPE_API_KEY` environment variable for security.

Q: What regions are supported for PAI Instance Management APIs?
A: Commonly supported regions include cn-hangzhou, cn-shanghai, and cn-beijing. The APIs use region-specific endpoints with patterns like `https://api.aliyun.com` for China regions and `https://api.alibabacloud.com` for international regions.

Q: Are all Instance Management APIs synchronous?
A: Yes, all Instance Management APIs follow a synchronous request-response pattern, returning results immediately rather than requiring polling for completion status.

Q: How do I handle pagination when listing resources?
A: Most list operations support pagination through `PageNumber` and `PageSize` parameters. Set `PageNumber` to the desired page (starting from 1) and `PageSize` to control the number of items returned per page.

Q: What's the difference between resource groups and quotas in PAI?
A: Resource groups organize computing resources (ECS or Lingjun), while quotas define resource allocation policies within those groups, including minimum guaranteed resources, allocation strategies, and queuing policies for workloads.