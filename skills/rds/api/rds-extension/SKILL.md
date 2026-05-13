---
name: rds-extension
description: |
  This skill covers the ApsaraDB RDS Database Extensions API for managing PostgreSQL extensions in Alibaba Cloud RDS instances. It enables developers to create, delete, update, and query PostgreSQL database extensions programmatically via RESTful APIs. Supported operations include installing multiple extensions, synchronizing from a source database, upgrading extension versions, and listing installed/uninstalled extensions with metadata. All APIs are synchronous and require standard Alibaba Cloud authentication.
  Trigger: API, SDK, 代码, code, 编程, programming, 调用, 接口, PostgreSQL extension, database extension, extension API, create extension, delete extension, update extension, describe extension, extension management, pg extension, RDS PostgreSQL extension, extension plugin, extension version, extension operations
---

# ApsaraDB RDS 数据库扩展 (Database Extensions)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 管理PostgreSQL扩展 (Manage PostgreSQL Extensions) | 同步 | 创建、删除、更新和查询PostgreSQL数据库的扩展插件。 |

## API 调用模式

### 认证方式
Use **Bearer Token** authentication with your Alibaba Cloud AccessKey pair.

- Include the header: `Authorization: Bearer <your_access_key_id>:<your_access_key_secret>`
- Store credentials in environment variables: `ALIBABA_CLOUD_ACCESS_KEY_ID` and `ALIBABA_CLOUD_ACCESS_KEY_SECRET`
- While other methods like STS tokens exist, Bearer Token with AccessKey is the primary method shown in all code examples and is recommended for simplicity.

### 服务端点 (Endpoint)
The base endpoint for all Database Extensions APIs is:

- `https://rds.aliyuncs.com/`

This is a global endpoint and does not require region-specific URLs. Common regions where RDS instances are deployed include `cn-hangzhou`, `cn-shanghai`, and `cn-beijing`, but the API endpoint remains the same regardless of instance region.

### 同步 (Synchronous)
All Database Extensions APIs follow a synchronous request-response pattern:

1. Send a POST request to `https://rds.aliyuncs.com/` with form-encoded parameters
2. Include required headers: `Authorization` and `Content-Type: application/x-www-form-urlencoded`
3. The server processes the request immediately and returns a JSON response
4. On success, the response includes a `RequestId`; on error, it returns an error code and message
5. No polling or async handling is needed — the operation completes before the response is sent

## 参数参考

### 管理PostgreSQL扩展 (Manage PostgreSQL Extensions)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| DBInstanceId | string | true | The instance ID. You can call the DescribeDBInstances operation to query the instance ID. |
| DBNames / DBName | string | true | The database name(s). For Create/Delete/Update, use `DBNames`; for Describe, use `DBName`. |
| AccountName | string | true (Create only) | The account of the user who owns the extension. Only privileged accounts are supported. |
| Extensions | string | conditional | The extension(s) to install/update/delete. Separate multiple with commas (,). Required unless `SourceDatabase` is provided (Create only). |
| SourceDatabase | string | conditional | The source database from which to synchronize the extension. Required if `Extensions` is not specified (Create only). |
| RiskConfirmed | boolean | false | Acknowledge security risks when installing extensions on outdated minor engine versions. Valid values: true, false |
| ClientToken | string | false | The client token for idempotence. Must be unique per request and ≤64 ASCII characters. |
| ResourceGroupId | string | false | The ID of the resource group. |

## 代码示例

### Query Installed Extensions - Python - all

```python
import json
import requests

# Set up the API endpoint
url = "https://rds.aliyuncs.com/"  # Base URL for ApsaraDB RDS API

# Define the parameters
params = {
    "Action": "DescribePostgresExtensions",
    "Version": "2014-08-15",
    "DBInstanceId": "pgm-bp156o9ti493****",
    "DBName": "test_db",
    "ClientToken": "ETnLKlblzczshOTUbOCz****",
    "ResourceGroupId": "rg-acfmy****"
}

# Add authentication headers (example with AccessKey)
headers = {
    "Authorization": "Bearer YOUR_ACCESS_KEY",
    "Content-Type": "application/x-www-form-urlencoded"
}

# Make the request
response = requests.post(url, data=params, headers=headers)

# Parse and print the response
if response.status_code == 200:
    result = response.json()
    print(json.dumps(result, indent=2))
else:
    print(f"Error: {response.status_code} - {response.text}")
```

### Query Installed Extensions - Bash - all

```bash
curl -X POST https://rds.aliyuncs.com/ \
  -H "Authorization: Bearer YOUR_ACCESS_KEY" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "Action=DescribePostgresExtensions&Version=2014-08-15&DBInstanceId=pgm-bp156o9ti493****&DBName=test_db&ClientToken=ETnLKlblzczshOTUbOCz****&ResourceGroupId=rg-acfmy****"
```

### Create PostgreSQL Extension - JSON Request Body Example - all

```json
{
  "RequestId": "7E4448A6-9FE6-4474-A0C1-AA7CFC772CAC"
}
```

### Delete PostgreSQL Extension - JSON Response Example - all

```json
{
  "RequestId": "7E4448A6-9FE6-4474-A0C1-AA7CFC772CAC"
}
```

### Update PostgreSQL Extension - JSON Response Example - all

```json
{
  "RequestId": "7E4448A6-9FE6-4474-A0C1-AA7CFC772CAC"
}
```

## 常见问题

Q: What authentication method should I use for the RDS Database Extensions API?
A: Use Bearer Token authentication with your Alibaba Cloud AccessKey ID and Secret. Format the header as `Authorization: Bearer <AccessKeyID>:<AccessKeySecret>` and set `Content-Type: application/x-www-form-urlencoded`.

Q: Do I need to specify both Extensions and SourceDatabase when creating an extension?
A: No — you must specify exactly one of them. If you provide `Extensions`, you list the extension names to install. If you omit `Extensions`, you must provide `SourceDatabase` to synchronize extensions from that database.

Q: Why am I getting a permission error when calling these APIs?
A: Ensure your RAM user or role has the required permissions (e.g., `rds:CreatePostgresExtensions`, `rds:DeletePostgresExtensions`). Also verify you're using a privileged database account (not a regular account) for operations requiring `AccountName`.

Q: Are these APIs region-specific?
A: No. All Database Extensions APIs use the global endpoint `https://rds.aliyuncs.com/` regardless of the region where your RDS instance is deployed.

Q: How do I ensure my API requests are idempotent?
A: Include a unique `ClientToken` (≤64 ASCII characters) in your request. This prevents duplicate execution if the request is retried due to network issues.