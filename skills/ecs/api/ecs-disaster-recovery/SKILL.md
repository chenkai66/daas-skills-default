---
name: ecs-disaster-recovery
description: |
  This skill covers Alibaba Cloud ECS Disaster Recovery (容灾复制) APIs for managing asynchronous disk replication pairs and consistency replica groups. It includes operations for creating, modifying, deleting, starting, stopping, failover, reprotect, and drill execution for both individual disk pairs and grouped consistency sets. The APIs support cross-region disaster recovery with configurable RPO, bandwidth, and replication time control (RTC). Use this skill to implement robust data protection, business continuity, and disaster recovery workflows for cloud disks in ECS environments.
  Trigger: API, SDK, 代码, code, 编程, programming, 调用, 接口, 容灾, disaster recovery, 复制, replication, 异步复制, async replication, 故障切换, failover, 演练, drill, 一致性组, consistency group, RPO, RTO, 备份, backup, 恢复, restore, 从盘, secondary disk, 反向复制, reprotect
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [配置ECS数据保护策略](../../intent/ecs-configure-protection/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# ECS 容灾复制 (Disaster Recovery)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 管理云盘复制对 (Manage Disk Replica Pairs) | 同步 | 创建、删除、启动、停止、修改云盘异步复制关系，并执行故障切换和反向复制。 |
| 管理复制组 (Manage Replica Groups) | 同步 | 创建、删除、启动、停止复制组，执行组级别容灾演练和故障切换。 |

## API 调用模式

### 认证方式
The primary authentication method is Bearer Token authentication using an Alibaba Cloud access token.

- Include the header: `Authorization: Bearer <your_access_token>`
- Store your credential in the environment variable: `ALIBABA_CLOUD_ACCESS_TOKEN`
- While other auth methods may exist, Bearer Token is recommended for all EBS disaster recovery APIs based on documentation examples.

### 服务端点 (Endpoint)
The APIs use region-specific endpoints with the following pattern:

`https://api.aliyun.com/api/ebs/2021-07-30/{Action}` (for China regions)  
`https://api.alibabacloud.com/api/ebs/2021-07-30/{Action}` (for international regions)

Common regions include:
- cn-hangzhou
- cn-shanghai  
- cn-beijing

### 同步调用模式
All disaster recovery APIs follow a synchronous request-response pattern:

1. Send an HTTP POST or GET request to the appropriate endpoint with required parameters
2. Include the `Authorization: Bearer <token>` header
3. For POST requests, send parameters as JSON in the request body
4. For GET requests, pass parameters as query string parameters
5. Receive an immediate JSON response containing either:
   - Success data (e.g., `ReplicaPairId`, `ReplicaGroupId`, `DrillId`, `RequestId`)
   - Error information if the operation fails
6. No polling is required as all operations complete synchronously

## 参数参考

### 管理云盘复制对 (Manage Disk Replica Pairs)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| RegionId | string | true | 异步复制关系所属的地域 ID。 |
| ReplicaPairId | string | true | 异步复制关系的 ID。 |
| SourceZoneId | string | true | 源云盘（主盘）所属的可用区 ID。 |
| DiskId | string | true | 源云盘（主盘）的云盘 ID。 |
| DestinationRegionId | string | true | 目标云盘（从盘）所属的地域 ID。 |
| DestinationDiskId | string | true | 目标云盘（从盘）的云盘 ID。 |
| DestinationZoneId | string | true | 目标云盘（从盘）所属的可用区 ID。 |
| PairName | string | false | 异步复制关系的名称。长度为 2~128 个字符。 |
| Description | string | false | 异步复制关系的描述信息。长度为 2~256 个字符。 |
| ChargeType | string | false | 付费方式：PREPAY（包年包月）、POSTPAY（按量付费）。默认值：POSTPAY。 |
| RPO | integer | false | RPO 值，单位：秒。当前仅支持 900 秒。 |
| Bandwidth | integer | false | 带宽值，单位 Kbps。取值范围：10240、20480、51200、102400。 |
| EnableRtc | boolean | false | 是否开启复制时间控制（RTC）。默认值：false。 |
| ClientToken | string | false | 保证请求幂等性。只支持 ASCII 字符，不超过 64 个字符。 |

### 管理复制组 (Manage Replica Groups)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| RegionId | string | true | 一致性复制组所属的地域 ID。 |
| ReplicaGroupId | string | true | 一致性复制组 ID。 |
| SourceZoneId | string | true | 生产站点所属的可用区 ID。 |
| DestinationRegionId | string | true | 灾备站点所属的地域 ID。 |
| DestinationZoneId | string | true | 灾备站点所属的可用区 ID。 |
| GroupName | string | false | 一致性复制组的名称。长度为 2~128 个字符。 |
| Description | string | false | 一致性组的描述信息。长度为 2~256 个字符。 |
| RPO | integer | false | RPO 值，单位：秒。当前仅支持 900 秒。 |
| EnableRtc | boolean | false | 是否开启复制时间控制（RTC）。默认值：false。 |
| ClientToken | string | false | 保证请求幂等性。只支持 ASCII 字符，不超过 64 个字符。 |
| DrillId | string | true | 演练 ID（用于清理演练操作）。 |

## 代码示例

### 查询异步复制关系 - Python - China

```python
import requests

url = "https://api.aliyun.com/api/ebs/2021-07-30/DescribeDiskReplicaPairs"
headers = {
    "Authorization": "Bearer <token>",
    "Content-Type": "application/json"
}
params = {
    "RegionId": "cn-beijing",
    "MaxResults": 10
}

response = requests.get(url, headers=headers, params=params)
print(response.json())
```

### 查询复制组信息 - Python - China

```python
import requests

url = "https://api.aliyun.com/api/ebs/2021-07-30/DescribeDiskReplicaGroups"
headers = {
    "Authorization": "Bearer <your_access_token>",
    "Content-Type": "application/json"
}

payload = {
    "RegionId": "cn-beijing",
    "MaxResults": 10,
    "NextToken": "AAAAAdDWBF2****",
    "GroupIds": "AAAAAdDWBF2****",
    "Site": "production",
    "PageNumber": 1,
    "PageSize": 10,
    "ResourceGroupId": "rg-aekz*****",
    "Name": "pg-name***",
    "Tag": [{"Key": "tag-key", "Value": "tag-value"}]
}

response = requests.post(url, headers=headers, json=payload)
print(response.json())
```

### 查询异步复制关系 - Bash - China

```bash
curl -X GET "https://api.aliyun.com/api/ebs/2021-07-30/DescribeDiskReplicaPairs?RegionId=cn-beijing&MaxResults=10" \
-H "Authorization: Bearer <token>" \
-H "Content-Type: application/json"
```

### 查询复制组信息 - Bash - China

```bash
curl -X POST https://api.aliyun.com/api/ebs/2021-07-30/DescribeDiskReplicaGroups \
-H "Authorization: Bearer <your_access_token>" \
-H "Content-Type: application/json" \
-d '{"RegionId": "cn-beijing", "MaxResults": 10, "NextToken": "AAAAAdDWBF2****", "GroupIds": "AAAAAdDWBF2****", "Site": "production", "PageNumber": 1, "PageSize": 10, "ResourceGroupId": "rg-aekz*****", "Name": "pg-name***", "Tag": [{"Key": "tag-key", "Value": "tag-value"}]}'
```

### 创建云盘异步复制关系 - JSON Response - China

```json
{
  "RequestId": "C123F94F-4E38-19AE-942A-A8D6F44F****",
  "ReplicaPairId": "pair-cn-dsa****",
  "OrderId": "123456****"
}
```

### 创建异步复制组 - JSON Response - China

```json
{
  "RequestId": "C123F94F-4E38-19AE-942A-A8D6F44F****",
  "ReplicaGroupId": "pg-xxxxxxx"
}
```

### 启动容灾演练 - JSON Response - All Regions

```json
{
  "DrillId": "pg-drill-xxxx",
  "RequestId": "C123F94F-4E38-19AE-942A-A8D6F44F****"
}
```

### 查询容灾演练详情 - JSON Response - All Regions

```json
{
  "Drills": [
    {
      "DrillId": "pg-drill-xxx",
      "GroupId": "pg-xxx",
      "Status": "executed",
      "PairsInfo": [
        {
          "PairId": "pair-xxx",
          "DrillDiskId": "d-xxx",
          "DrillDiskStatus": "created"
        }
      ],
      "StartAt": 1649750977,
      "RecoverPoint": 1691114995,
      "StatusMessage": "GROUP_SYNCPOINT_NOT_FOUND"
    }
  ],
  "NextToken": "AAAAAdDWBF2****\n",
  "PageNumber": 1,
  "PageSize": 10,
  "TotalCount": 1,
  "RequestId": "C123F94F-4E38-19AE-942A-A8D6F44F****"
}
```

## 常见问题

Q: What authentication method should I use for ECS disaster recovery APIs?
A: Use Bearer Token authentication with the header `Authorization: Bearer <your_access_token>`. Store your token in the `ALIBABA_CLOUD_ACCESS_TOKEN` environment variable.

Q: Are the disaster recovery APIs synchronous or asynchronous?
A: All ECS disaster recovery APIs are synchronous. You receive the complete response immediately after making the request, with no need for polling or checking job status.

Q: What regions support disaster recovery functionality?
A: Common supported regions include cn-hangzhou, cn-shanghai, and cn-beijing. Use different base URLs for China (`api.aliyun.com`) versus international (`api.alibabacloud.com`) regions.

Q: What is the supported RPO value for replication?
A: Currently, only 900 seconds (15 minutes) is supported as the RPO value for both individual disk replica pairs and consistency replica groups.

Q: How do I ensure my API requests are idempotent?
A: Include a `ClientToken` parameter in your requests. Generate a unique ASCII string (up to 64 characters) from your client to ensure the same request can be safely retried without creating duplicate resources.