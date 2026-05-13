---
name: idaas-instance
description: |
  This skill covers the IDaaS Instance and Resource Management API for managing Identity as a Service (IDaaS) Enterprise Identity and Access Management (EIAM) instances. It includes capabilities for creating, deleting, updating, and retrieving instance information, managing licenses and configurations, checking instance status, handling quotas, and managing network access endpoints and security zones. Developers can use this API to programmatically control IDaaS resources, configure network connectivity through VPC endpoints, define network zones with CIDR blocks, and monitor resource usage limits.
  Trigger: API, SDK, VPC endpoint, access control, code, configuration, control, create, create endpoint, delete, delete endpoint, endpoint, get, globalization, instance, license, list, list zones, module, network, network access, network endpoint API, network zone API, private link, programming, quota, security zone API, trial, update, update zone, zone, 代码, 接口, 编程, 调用
---

# IDaaS 实例与资源管理 (Instance and Resource Management)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 管理实例 (Manage Instance) | 同步 | 创建、删除、获取、列出和更新实例的基本信息和描述。 |
| 管理实例许可证 (Manage Instance License) | 同步 | 获取实例许可证信息、创建试用许可证和续订免费许可证。 |
| 管理实例配置 (Manage Instance Configuration) | 同步 | 获取和设置实例的控制配置、全球化配置（语言/时区）和模块信息。 |
| 检查实例状态 (Check Instance Status) | 同步 | 检查实例的可删除性、模块状态和试用状态。 |
| 获取实例配额 (Get Instance Quota) | 同步 | 查询实例和服务的配额限制。 |
| 管理网络访问端点 (Manage Network Access Endpoints) | 同步 | Create, delete, get, list, and update network access endpoints for secure connectivity. |
| 管理网络区域 (Manage Network Zones) | 同步 | Create, delete, get, list, and update network security zones and their properties. |
| 查询网络区域和可用区 (Query Network Regions and Zones) | 同步 | List available regions and zones for network access endpoints. |
| 列出网络接入端点的应用 (List Applications for Network Access Endpoint) | 同步 | Retrieve applications associated with specific network access endpoints. |

## API 调用模式

### 认证方式
The primary authentication method is Bearer Token authentication using an Alibaba Cloud AccessKey.

- Include the header: `Authorization: Bearer <your_access_key_id>:<your_access_key_secret>`
- Store credentials in environment variables: `ALIBABA_CLOUD_ACCESS_KEY_ID` and `ALIBABA_CLOUD_ACCESS_KEY_SECRET`
- Some APIs (particularly read-only configuration/status endpoints) may not require authentication, but Bearer Token is recommended for all operations

### 服务端点 (Endpoint)
The APIs use region-specific endpoints following this pattern:

`https://api.aliyun.com/api/Eiam/2021-12-01/{Action}` (China regions)
`https://api.alibabacloud.com/api/Eiam/2021-12-01/{Action}` (International regions)

Common regions include:
- cn-hangzhou (China Hangzhou)
- cn-shanghai (China Shanghai) 
- cn-beijing (China Beijing)

### 同步调用模式
All APIs in this domain follow a synchronous request-response pattern:

1. Send an HTTP request (GET or POST) to the appropriate endpoint with required parameters
2. Include authentication headers when required
3. Receive an immediate JSON response with results or error information
4. Handle the response data directly - no polling or async handling needed

For POST requests, parameters are typically sent in the request body as JSON. For GET requests, parameters are sent as query string parameters.

## 参数参考

### 管理实例 (Manage Instance)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| InstanceId | string | true | The ID of the instance. |
| Description | string | false | The description of the instance. The description can be up to 128 characters in length. |
| PageNumber | integer | false | The page number. |
| PageSize | integer | false | The number of entries per page. |
| InstanceIds | array | false | A list of instance IDs. |
| Status | string | false | The instance status. Valid values: creating, running. |

### 管理实例许可证 (Manage Instance License)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| InstanceId | string | true | The instance ID. |

### 管理实例配置 (Manage Instance Configuration)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| InstanceId | string | true | The instance ID. |
| ModuleKey | string | true | The identifier of the primary module. |
| Language | string | true | The language. |
| TimeZone | string | true | The time zone. |
| ControlElements | array<object> | false | The control items for the instance. |
| ElementName | string | false | The name of the control item. |
| Status | string | false | The status of the control item. |
| HumanVerificationConfig | object | false | The CAPTCHA configuration. |
| HumanVerificationType | string | false | The CAPTCHA type. |

### 检查实例状态 (Check Instance Status)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| InstanceId | string | true | The instance ID. |
| ModuleKey | string | true | The identifier for the primary module. |
| FeatureKey | string | false | The identifier for the secondary module. |
| SubFeatureKey | string | false | The identifier for the tertiary module. |

### 获取实例配额 (Get Instance Quota)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| InstanceId | string | true | The instance ID. |
| QuotaKey | string | true | The quota type. |
| QuotaType | string | true | The unique identifier of the quota. |

### 管理网络访问端点 (Manage Network Access Endpoints)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| InstanceId | string | true | The instance ID. |
| NetworkAccessEndpointId | string | true | Network Access Endpoint ID. |
| NetworkAccessEndpointName | string | true | Private network endpoint name. |
| VpcId | string | true | The ID of the VPC. |
| VpcRegionId | string | true | The region ID of the outbound VPC. |
| VSwitchIds | array | false | The IDs of vSwitches. |
| ClientToken | string | false | Idempotent token. |
| NextToken | string | false | The token used for the next query. Set this parameter to the NextToken value returned from the previous API call. Leave this parameter empty for the first query. |
| MaxResults | integer | false | The number of entries to return on each page. The maximum value is 100. |
| NetworkAccessEndpointType | string | false | The type of the network endpoint. Valid values: shared (a shared network endpoint), private (a private network endpoint). The default value is private. |
| NetworkAccessEndpointStatus | string | false | The status of the network endpoint. Valid values: pending (The endpoint is pending initialization), creating (The endpoint is being created), running (The endpoint is running), deleting (The endpoint is being deleted). This parameter does not take effect when NetworkAccessEndpointType is set to shared. |

### 管理网络区域 (Manage Network Zones)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| InstanceId | string | true | The instance ID. |
| NetworkZoneId | string | true | The network zone ID. |
| NetworkZoneName | string | true | The name of the network zone. |
| Description | string | false | The description of the network zone. |
| NetworkZoneType | string | true | The type of the network zone. Enum values: arn:alibaba:idaas:network:zone:classic (Classic network), arn:alibaba:idaas:network:zone:vpc (Virtual Private Cloud (VPC)) |
| Ipv4Cidrs | array | false | The IPv4 CIDR blocks of the network zone. |
| Ipv6Cidrs | array | false | The IPv6 CIDR blocks of the network zone. |
| VpcId | string | false | The ID of the VPC. |
| PreviousToken | string | false | The token that is used to retrieve the previous page of results. |
| NetworkZoneIds | array | false | A collection of network IDs. |

### 查询网络区域和可用区 (Query Network Regions and Zones)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| NaeRegionId | string | true | The ID of the region that supports exclusive network endpoints. |

### 列出网络接入端点的应用 (List Applications for Network Access Endpoint)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| InstanceId | string | true | The instance ID. |
| NetworkAccessEndpointId | string | true | The network access endpoint ID. |

## 代码示例

### Create Instance - JSON Response

```json
{
  "RequestId": "0441BD79-92F3-53AA-8657-F8CE4A2B912A",
  "InstanceId": "idaas_wj5htncdvoc4q5xxxxxxxxx"
}
```

### Get Instance Details - JSON Response

```json
{
  "RequestId": "0441BD79-92F3-53AA-8657-F8CE4A2B912A",
  "Instance": {
    "InstanceId": "idaas_abt3pfwojojcq323si6g5xxxxx",
    "CreateTime": 1550115455000,
    "Status": "running",
    "Description": "线上环境使用",
    "DefaultEndpoint": {
      "Endpoint": "example-xxx.aliyunidaas.com\n",
      "Status": "resolved"
    },
    "EgressAddresses": [
      "出口公网地址，具体以接口实际返回为准。\n示例：203.0.XX.XX/27"
    ],
    "DomainConfig": {
      "InitDomainAutoRedirectStatus": "disabled",
      "DefaultDomain": "login.example.com",
      "InitDomain": "rx72nxxx.example.com"
    },
    "ServiceManaged": false,
    "ManagedServiceCode": "sase"
  }
}
```

### List Network Access Endpoints - JSON Response

```json
{
  "RequestId": "0441BD79-92F3-53AA-8657-F8CE4A2B912A",
  "TotalCount": 100,
  "NextToken": "NTxxxexample",
  "NetworkAccessEndpoints": [
    {
      "InstanceId": "idaas_ue2jvisn35ea5lmthk267xxxxx",
      "NetworkAccessEndpointId": "nae_examplexxx",
      "NetworkAccessEndpointName": "xx业务VPC访问端点",
      "VpcId": "vpc-examplexxx",
      "VpcRegionId": "cn-hangzhou",
      "VSwitchIds": [
        "vsw-2vc8z0f90z4k6xxxxx"
      ],
      "SecurityGroupId": "sg-examplexxx",
      "Status": "running",
      "NetworkAccessEndpointType": "private",
      "CreateTime": 1649830226000,
      "UpdateTime": 1649830226000
    }
  ]
}
```

### Get Network Zone - JSON Response

```json
{
  "RequestId": "0441BD79-92F3-53AA-8657-F8CE4A2B912A",
  "NetworkZone": {
    "InstanceId": "idaas_ue2jvisn35ea5lmthk267xxxxx",
    "NetworkZoneId": "network_m6fbr2bcbcadu3bcdpgzcxxxxx",
    "NetworkZoneName": "test4_name",
    "Description": "test_description",
    "NetworkZoneType": "arn:alibaba:idaas:network:zone:classic",
    "VpcId": "vpc-25w8wxxxx",
    "Ipv4Cidrs": [
      "106.xxx.34.xx"
    ],
    "Ipv6Cidrs": [
      "2001:xxxx:4801:xx::40"
    ]
  }
}
```

### Get Instance License - JSON Response

```json
{
  "RequestId": "0441BD79-92F3-53AA-8657-F8CE4A2B912A",
  "License": {
    "LicenseId": "license_1234xxxx",
    "LicenseStatus": "valid",
    "LicenseChargeType": "prepay",
    "LicenseConfigJson": "{\"modules\":[{\"features\":[{\"name\":\"urn:alibaba:idaas:license:module:ud:customField\",\"status\":\"enabled\"}]……{\"name\":\"urn:alibaba:idaas:license:tag:enterprise\",\"status\":\"enabled\"}],\"version\":\"1.0\"}",
    "LicenseCreateTime": 1720509699000,
    "PurchaseChannel": "alibaba_cloud",
    "PurchaseInstanceId": "eiam-cn-xxxxx",
    "Edition": "free",
    "UserQuota": 100,
    "StartTime": 1720509699000,
    "EndTime": 1723996800000
  }
}
```

### List Applications for Network Access Endpoint - JSON Response

```json
{
  "RequestId": "0441BD79-92F3-53AA-8657-F8CE4A2B912A",
  "TotalCount": 100,
  "NextToken": "NTxxxexample",
  "ApplicationsForNetworkAccessEndpoint": [
    {
      "InstanceId": "idaas_6ed5syotlwdrgmbzn7qn5xxxxx",
      "ApplicationId": "app_m5nzr3kk4njkco2nnc4wjxxxxx",
      "ApplicationName": "cloudSSO"
    }
  ]
}
```

## 常见问题

Q: What authentication method should I use for IDaaS Instance Management APIs?
A: Use Bearer Token authentication with your Alibaba Cloud AccessKey ID and Secret. Include the header `Authorization: Bearer <access_key_id>:<access_key_secret>` in your requests. Some read-only APIs may work without authentication, but it's recommended to authenticate all requests.

Q: How do I handle pagination when listing instances or network endpoints?
A: Use the `NextToken` parameter for pagination. In your initial request, omit `NextToken`. In subsequent requests, use the `NextToken` value returned in the previous response. For network zones, you can also use `PreviousToken` to navigate backward through pages.

Q: What regions are available for creating network access endpoints?
A: Use the `ListNetworkAccessEndpointAvailableRegions` API to get the current list of supported regions. Common regions include cn-hangzhou, cn-shanghai, and cn-beijing, but availability may vary based on your account and service configuration.

Q: Can I delete an instance immediately after creation?
A: Before deleting an instance, use the `CheckInstanceForDelete` API to verify if deletion is allowed. The API will return whether the instance can be deleted and any restrictions preventing deletion, such as dependencies on other cloud products.

Q: What's the difference between shared and private network access endpoints?
A: Private network endpoints connect to your specific VPC and vSwitches for secure private network access, while shared endpoints are managed by the service provider. Use private endpoints when you need to control network connectivity through your own VPC infrastructure.