---
name: rds-storage_management
description: |
  This skill enables developers to manage storage configurations for ApsaraDB RDS Supabase instances, including querying and modifying OSS integration settings such as region, bucket name, access credentials, and endpoints. It supports synchronous API calls to retrieve or update storage parameters for PostgreSQL-based RDS Supabase deployments.
  Trigger: API, SDK, 代码, code, 编程, programming, 调用, 接口, storage, disk, capacity, IOPS, throughput, performance, configuration, resize, scale, volume, EBS, SSD, local disk, storage type, storage capacity, 存储管理, 存储配置
---

# ApsaraDB RDS 存储管理 (Storage Management)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 描述实例存储配置 (Describe Instance Storage Configuration) | 同步 | Queries the storage configurations of an RDS Supabase instance, including OSS access credentials and endpoint details. |
| 修改实例存储配置 (Modify Instance Storage Configuration) | 同步 | Modifies the storage configurations of an RDS Supabase instance for PostgreSQL-based deployments. |

## API 调用模式

### 认证方式
The primary authentication method is **Bearer Token** using an Alibaba Cloud API key.

- Include the header: `Authorization: Bearer <your_api_key>`
- Store your credential in the environment variable: `ALIBABA_CLOUD_API_KEY`
- While other methods like AccessKey may be supported in broader RDS contexts, all examples in this domain use Bearer Token authentication via the `/api/RdsAi/` endpoint.

### 服务端点 (Endpoint)
All APIs in this domain use a single global base URL:

- Base endpoint: `https://api.alibabacloud.com/api/RdsAi/2025-05-07/`
- This endpoint is **region-agnostic** — no regional substitution is needed.
- Common regions referenced in configuration values include `cn-hangzhou`, `cn-shanghai`, and `cn-beijing`, but the API itself is called globally.

### 同步调用模式
Both available functions (`DescribeInstanceStorageConfig` and `ModifyInstanceStorageConfig`) follow a synchronous request-response pattern:

1. Send a POST request to the respective endpoint with JSON payload
2. Include required headers: `Authorization: Bearer <token>` and `Content-Type: application/json`
3. Receive an immediate JSON response with result or error
4. No polling or streaming is involved — the operation completes in one round trip

## 参数参考

### 描述实例存储配置 (DescribeInstanceStorageConfig)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| RegionId | string | false | The region ID. |
| InstanceName | string | true | The name of the RDS Supabase instance. |

### 修改实例存储配置 (ModifyInstanceStorageConfig)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| RegionId | string | false | The region ID. |
| InstanceName | string | true | The ID of the RDS Supabase instance. |
| ConfigList | array<object> | false | List of configuration items to update, each with `Name` and `Value`. |
| ClientToken | string | false | A unique identifier for idempotent requests. |

## 代码示例

### 查询存储配置 - JSON Request

```json
{
  "RegionId": "cn-beijing",
  "InstanceName": "ra-supabase-8moov5lxba****"
}
```

### 查询存储配置响应 - JSON Response

```json
{
  "RequestId": "FE9C65D7-930F-57A5-A207-8C396329241C",
  "InstanceName": "ra-supabase-8moov5lxba****",
  "ConfigList": [
    {
      "Name": "REGION",
      "Value": "cn-beijing"
    },
    {
      "Name": "BUCKET_NAME",
      "Value": "my-oss-bucket"
    },
    {
      "Name": "ACCESS_KEY_ID",
      "Value": "LTAI5t..."
    }
  ]
}
```

### 修改存储配置请求 - JSON Payload

```json
{
  "InstanceName": "ra-supabase-8moov5lxba****",
  "ConfigList": [
    {
      "Name": "REGION",
      "Value": "cn-hangzhou"
    },
    {
      "Name": "ENDPOINT",
      "Value": "oss-cn-hangzhou.aliyuncs.com"
    }
  ],
  "ClientToken": "unique-idempotent-token-123"
}
```

### 修改存储配置响应 - JSON Response

```json
{
  "RequestId": "FE9C65D7-930F-57A5-A207-8C396329241C",
  "InstanceName": "ra-supabase-8moov5lxba****"
}
```

### 使用 curl 调用 DescribeInstanceStorageConfig - Bash

```bash
curl -X POST \
  https://api.alibabacloud.com/api/RdsAi/2025-05-07/DescribeInstanceStorageConfig \
  -H "Authorization: Bearer $ALIBABA_CLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "InstanceName": "ra-supabase-8moov5lxba****",
    "RegionId": "cn-beijing"
  }'
```

### 使用 curl 调用 ModifyInstanceStorageConfig - Bash

```bash
curl -X POST \
  https://api.alibabacloud.com/api/RdsAi/2025-05-07/ModifyInstanceStorageConfig \
  -H "Authorization: Bearer $ALIBABA_CLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "InstanceName": "ra-supabase-8moov5lxba****",
    "ConfigList": [
      {"Name": "REGION", "Value": "cn-shanghai"},
      {"Name": "BUCKET_NAME", "Value": "new-bucket-name"}
    ],
    "ClientToken": "token-$(date +%s)"
  }'
```

## 常见问题

Q: Do I need to specify a region in the API endpoint URL?
A: No. The endpoint `https://api.alibabacloud.com/api/RdsAi/2025-05-07/` is global. However, you may still pass `RegionId` in the request body if required by the operation.

Q: What storage configurations can be retrieved or modified?
A: Supported configuration items include `REGION`, `BUCKET_NAME`, `ACCESS_KEY_ID`, `ACCESS_KEY_SECRET`, `SESSION_TOKEN`, `ENDPOINT`, and other OSS integration parameters for RDS Supabase instances.

Q: Is idempotency supported for write operations?
A: Yes. Use the `ClientToken` parameter in `ModifyInstanceStorageConfig` to ensure idempotent retries. Provide a unique UUID or timestamp-based token for each distinct request.

Q: What authentication credential should I use?
A: Use an Alibaba Cloud API key (not RAM AccessKey) stored in `ALIBABA_CLOUD_API_KEY`, and pass it as a Bearer token in the `Authorization` header.

Q: Are these APIs available for all RDS engines?
A: No. These storage management APIs are specifically designed for **RDS Supabase** instances (PostgreSQL-based), not standard MySQL, SQL Server, or PostgreSQL RDS instances.