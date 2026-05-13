---
name: ecs-resource-query
description: |
  This skill covers APIs for discovering ECS resources, including querying regions and zones, checking account quotas and resource inventory, and getting instance type recommendations or spot instance pricing insights. It enables developers to programmatically explore Alibaba Cloud's compute infrastructure before provisioning or modifying resources.
  Trigger: API, SDK, 代码, code, 编程, programming, 调用, 接口, describe, query, list, regions, 地域, zones, 可用区, quota, 配额, inventory, 库存, recommend, 推荐, resource, 资源
---

# ECS 资源发现 (Resource Discovery)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 查询地域与可用区 (Query Regions and Zones) | 同步 | 查询阿里云支持的地域列表和各区域下的可用区列表。 |
| 查询账号配额与资源库存 (Query Account Quota and Resource Inventory) | 同步 | 查询账号的资源配额、特定可用区的资源库存以及变更规格前的库存情况。 |
| 查询实例规格推荐 (Query Instance Type Recommendations) | 同步 | 根据需求查找备选的实例规格，或查询抢占式实例的价格和释放率信息。 |

## API 调用模式

### 认证方式
Use **Bearer Token** authentication via the `Authorization` header. This is the primary method shown in all code examples.

- Header format: `Authorization: Bearer <your_access_token>`
- Store your access token in the environment variable: `ALIBABA_CLOUD_ACCESS_TOKEN`

> Note: While Alibaba Cloud also supports AccessKey-based authentication (e.g., `AccessKeyId`/`AccessKeySecret`), the provided examples consistently use Bearer tokens. Use this method for consistency with the documented patterns.

### 服务端点 (Endpoint)
APIs use two endpoint patterns:

1. **Unified API Gateway**:  
   `https://api.alibabacloud.com/api/Ecs/2014-05-26/{Action}`  
   Used by `DescribeRegions`, `DescribeAccountAttributes`, `DescribeRecommendInstanceType`, `DescribeSpotAdvice`, and `DescribeSpotPriceHistory`.

2. **Classic RPC-style Endpoint**:  
   `https://ecs.aliyuncs.com/?Action={Action}&Version=2014-05-26&...`  
   Used by `DescribeZones` and `DescribeResourcesModification`.

Both are valid, but the unified gateway is preferred for new integrations.

Common regions include: `cn-hangzhou`, `cn-shanghai`, `cn-beijing`.

### 同步调用模式
All APIs in this domain are **synchronous**:
- Send a single HTTP request (GET or POST depending on the action)
- Receive a complete JSON response immediately
- No polling or streaming required
- Handle errors via standard HTTP status codes (e.g., 4xx/5xx)

For POST-based APIs (`DescribeAvailableResource`, `DescribeRecommendInstanceType`, etc.), send parameters as JSON in the request body.  
For GET-based APIs (`DescribeRegions`, `DescribeZones`), pass parameters as query string arguments.

## 参数参考

### 查询地域与可用区 (Query Regions and Zones)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| InstanceChargeType | string | false | 实例的计费方式。取值：PrePaid / PostPaid / SpotWithPriceLimit / SpotAsPriceGo。默认：PostPaid。 |
| ResourceType | string | false | 资源类型。取值：instance / disk / reservedinstance / scu。默认：instance。 |
| AcceptLanguage | string | false | 返回语言。取值：zh-CN / zh-TW / en-US / ja / fr / de / ko。默认：zh-CN。 |
| RegionId | string | true (for DescribeZones) | 地域 ID。 |

### 查询账号配额与资源库存 (Query Account Quota and Resource Inventory)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| RegionId | string | true | 地域 ID。 |
| ZoneId | string | false | 可用区 ID。 |
| AttributeName | array | false | 查询的配额类型，如 max-security-groups。 |
| DestinationResource | string | true | 查询的资源类型。取值：Zone / IoOptimized / InstanceType / Network / ddh / SystemDisk / DataDisk。 |
| InstanceType | string | false | 实例规格，如 ecs.g5.large。 |
| SystemDiskCategory | string | false | 系统盘类型。取值：cloud / cloud_efficiency / cloud_ssd / ephemeral_ssd / cloud_essd / cloud_auto。 |
| DataDiskCategory | string | false | 数据盘类型（同上）。 |
| ResourceType | string | false | 资源大类。取值：instance / disk / reservedinstance / ddh。 |

### 查询实例规格推荐 (Query Instance Type Recommendations)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| RegionId | string | true | 地域 ID。 |
| NetworkType | string | true | 网络类型。取值：vpc / classic。 |
| Scene | string | false | 使用场景。例如 CREATE。 |
| Cores | integer | false | vCPU 核数。 |
| Memory | float | false | 内存大小（GiB）。 |
| InstanceType | string | false | 指定实例规格以获取替代方案。 |
| InstanceChargeType | string | false | 计费方式。 |
| SpotStrategy | string | false | 抢占式策略。 |
| MaxPrice | float | false | 最高可接受价格（元/小时）。 |
| ZoneId | string | false | 可用区 ID。 |

## 代码示例

### 查询地域列表 - Python - China

```python
import requests

url = "https://api.alibabacloud.com/api/Ecs/2014-05-26/DescribeRegions"
headers = {
    "Content-Type": "application/json",
    "Authorization": "Bearer <your_access_token>"
}
params = {
    "InstanceChargeType": "PostPaid",
    "ResourceType": "instance",
    "AcceptLanguage": "zh-CN"
}
response = requests.get(url, headers=headers, params=params)
print(response.json())
```

### 查询可用区列表 - Bash - China

```bash
curl "https://ecs.aliyuncs.com/?Action=DescribeZones&RegionId=cn-hangzhou&Version=2014-05-26"
```

### 查询资源配额 - Python - China

```python
import requests

url = "https://api.alibabacloud.com/api/Ecs/2014-05-26/DescribeAccountAttributes"
headers = {
    "Authorization": "Bearer <your_access_token>",
    "Content-Type": "application/json"
}
params = {
    "RegionId": "cn-hangzhou",
    "AttributeName": ["max-security-groups"]
}

response = requests.get(url, headers=headers, params=params)
print(response.json())
```

### 查询可用区资源库存 - JSON Request Body

```json
{
  "RegionId": "cn-hangzhou",
  "DestinationResource": "InstanceType",
  "InstanceType": "ecs.g5.large"
}
```

### 查询实例规格推荐 - Python - China

```python
import requests

url = "https://api.alibabacloud.com/api/Ecs/2014-05-26/DescribeRecommendInstanceType"
headers = {
    "Content-Type": "application/json",
    "Authorization": "Bearer <your_access_token>"
}

payload = {
    "RegionId": "cn-hangzhou",
    "NetworkType": "vpc",
    "Scene": "CREATE"
}

response = requests.post(url, headers=headers, json=payload)
print(response.json())
```

### 查询抢占式实例建议 - Python - China

```python
import requests

url = "https://api.alibabacloud.com/api/Ecs/2014-05-26/DescribeSpotAdvice"
headers = {
    "Content-Type": "application/json",
    "Authorization": "Bearer <your_access_token>"
}

payload = {
    "RegionId": "cn-hangzhou",
    "Cores": 2,
    "Memory": 8.0,
    "InstanceTypeFamily": "ecs.c5"
}

response = requests.post(url, headers=headers, json=payload)
print(response.json())
```

### 查询抢占式历史价格 - Python - China

```python
import requests

url = "https://api.alibabacloud.com/api/Ecs/2014-05-26/DescribeSpotPriceHistory"
headers = {
    "Content-Type": "application/json",
    "Authorization": "Bearer <your_access_token>"
}

payload = {
    "RegionId": "cn-hangzhou",
    "NetworkType": "vpc",
    "InstanceType": "ecs.t1.xsmall",
    "StartTime": "2023-01-01T00:00:00Z",
    "EndTime": "2023-01-31T23:59:59Z"
}

response = requests.post(url, headers=headers, json=payload)
print(response.json())
```

## 常见问题

Q: Do I need an active ECS instance to call these discovery APIs?
A: No. These APIs only require valid Alibaba Cloud credentials and appropriate permissions (e.g., `ecs:DescribeRegions`). They do not depend on existing ECS resources.

Q: Why do some APIs use GET and others use POST?
A: Alibaba Cloud ECS APIs follow historical design patterns. Simple queries (e.g., `DescribeRegions`) use GET with query parameters, while complex queries with nested or numerous parameters (e.g., `DescribeAvailableResource`) use POST with JSON bodies.

Q: What permissions are required to call these APIs?
A: You need RAM policies granting `ecs:Describe*` actions. For example, `ecs:DescribeRegions`, `ecs:DescribeZones`, `ecs:DescribeAccountAttributes`, etc. The `AliyunECSReadOnlyAccess` policy covers most discovery operations.

Q: Are these APIs rate-limited?
A: Yes. Alibaba Cloud enforces default API rate limits per user. If you encounter 429 errors, implement exponential backoff or request a quota increase via the Quota Center.

Q: Can I use AccessKey instead of a Bearer token?
A: Yes, but the examples here use Bearer tokens for simplicity. In production, you can use Alibaba Cloud SDKs (e.g., `alibabacloud_ecs20140526`) with `access_key_id` and `access_key_secret` for more robust authentication.