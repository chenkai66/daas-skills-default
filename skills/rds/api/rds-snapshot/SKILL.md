---
name: rds-snapshot
description: |
  This skill covers the ApsaraDB RDS Snapshot API for managing cloud disk snapshots in Alibaba Cloud RDS dedicated clusters.
  It includes operations to create, delete, and describe snapshots, with support for specifying retention periods,
  force deletion, and querying snapshot metadata such as status, progress, and source disk information.
  Use this skill when working with RDS backup strategies, disaster recovery, or point-in-time data restoration.
  Trigger: snapshot, backup snapshot, create snapshot, delete snapshot, snapshot management, RDS snapshot, database snapshot, instance snapshot, snapshot API, snapshot operations, 快照, 备份快照, 创建快照, 删除快照, 快照管理, RDS快照, 数据库快照, 实例快照, 快照接口, 快照操作, API, SDK, code, programming, 调用, 接口, 编程, 代码
Trigger: snapshot, backup snapshot, create snapshot, delete snapshot, snapshot management, RDS snapshot, database snapshot, instance snapshot, snapshot API, snapshot operations, 快照, 备份快照, 创建快照, 删除快照, 快照管理, RDS快照, 数据库快照, 实例快照, 快照接口, 快照操作, API, SDK, code, programming, 调用, 接口, 编程, 代码
---

# ApsaraDB RDS 快照 (Snapshot)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| CreateRCSnapshot | 同步 | Creates a manual snapshot for an RDS cloud disk with optional retention period. |
| DeleteRCSnapshot | 同步 | Deletes a cloud disk snapshot; supports forced deletion if used to create disks. |
| DescribeRCSnapshots | 同步 | Queries details of one or more snapshots including status, progress, and metadata. |

## API 调用模式

### 认证方式
The primary authentication method is **AccessKey-based signature authentication** using Alibaba Cloud credentials.

- Include `AccessKeyId` and a signed `Signature` in the request query parameters (for GET) or body (for POST).
- The signature is computed using HMAC-SHA1 over the canonicalized request string.
- Store your credentials in environment variables:
  - `ALIBABA_CLOUD_ACCESS_KEY_ID`
  - `ALIBABA_CLOUD_ACCESS_KEY_SECRET`
- While bearer token (`Authorization: Bearer <token>`) appears in some internal endpoints, **AccessKey signature is the standard and recommended method** for public RDS APIs.

### 服务端点 (Endpoint)
APIs use region-specific endpoints with the pattern:  
`https://rds.{region}.aliyuncs.com`

Common regions include:
- `cn-hangzhou`
- `cn-shanghai`
- `cn-beijing`

Note: Some documentation references `https://api.alibabacloud.com/api/Rds/...` for POST operations, but the canonical and widely supported endpoint is the region-specific `rds.{region}.aliyuncs.com`.

### 同步调用模式
All snapshot operations (Create, Delete, Describe) are **synchronous**:
1. Construct a request with required parameters (e.g., `RegionId`, `DiskId`, `SnapshotId`)
2. Sign the request using your AccessKey pair and HMAC-SHA1
3. Send the request via GET (for `DescribeRCSnapshots`) or POST (for `CreateRCSnapshot`/`DeleteRCSnapshot`)
4. Receive an immediate JSON response with result or error
5. No polling or async handling is needed — the operation completes before the response is returned

For `CreateRCSnapshot` and `DeleteRCSnapshot`, the response includes a `RequestId`. For `DescribeRCSnapshots`, the response includes a list of snapshot details.

## 参数参考

### CreateRCSnapshot

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| RegionId | string | 是 | The region ID. |
| DiskId | string | 否 | The cloud disk ID. |
| Description | string | 否 | The snapshot description (2–256 chars; cannot start with http:// or https://). |
| RetentionDays | integer | 否 | Retention period in days (1–65536). If empty, snapshot is not auto-released. |
| ZoneId | string | 否 | Deprecated. |
| InstantAccess | boolean | 否 | Deprecated. |
| InstantAccessRetentionDays | integer | 否 | Deprecated. |

### DeleteRCSnapshot

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| SnapshotId | string | 是 | The snapshot ID. |
| RegionId | string | 是 | The region ID. |
| Force | boolean | 否 | Force delete if snapshot is used to create cloud disks (true/false; default: false). |

### DescribeRCSnapshots

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| RegionId | string | 是 | The region ID. |
| DiskId | string | 否 | The cloud disk ID. |
| SnapshotIds | string | 否 | Comma-separated list of up to 100 snapshot IDs. |
| PageNumber | long | 否 | The page number (for pagination). |
| PageSize | long | 否 | Entries per page (30–100; default: 30). |

## 代码示例

### Describe Snapshots - Python - cn-hangzhou

```python
import requests
import json

# Set up the API endpoint and parameters
url = "https://rds.aliyuncs.com/"
params = {
    "Action": "DescribeRCSnapshots",
    "Version": "2014-08-15",
    "RegionId": "cn-hangzhou",
    "DiskId": "rcd-wz9c8isqly8637zw****",
    "SignatureMethod": "HMAC-SHA1",
    "SignatureVersion": "1.0",
    "AccessKeyId": "your-access-key-id",
    "AccessKeySecret": "your-access-key-secret",
    "Timestamp": "2024-10-18T09:37:14Z",
    "SignatureNonce": "1234567890"
}

# Make the request
response = requests.get(url, params=params)

# Print the response
print(response.json())
```

### Describe Snapshots - Bash - All Regions

```bash
curl -v "https://rds.aliyuncs.com/?Action=DescribeRCSnapshots&Version=2014-08-15&RegionId=cn-hangzhou&DiskId=rcd-wz9c8isqly8637zw****&AccessKeyId=your-access-key-id&AccessKeySecret=your-access-key-secret&SignatureMethod=HMAC-SHA1&SignatureVersion=1.0&Timestamp=2024-10-18T09:37:14Z&SignatureNonce=1234567890"
```

### Create Snapshot Response - JSON - All Regions

```json
{
  "RequestId": "CE93CC0D-B65D-5723-AAB1-08CB8BBABAB9",
  "SnapshotId": "rcds-7mbefjzkqccvdev****"
}
```

### Delete Snapshot Response - JSON - All Regions

```json
{
  "RequestId": "8BE834C8-3C25-5AF8-BE3E-C8A690602A7F"
}
```

## 常见问题

Q: What permissions are required to call these snapshot APIs?
A: Your RAM user must have the corresponding RDS actions allowed in its policy, such as `rds:CreateRCSnapshot`, `rds:DeleteRCSnapshot`, and `rds:DescribeRCSnapshots`.

Q: Can I delete a snapshot that is being used to create a cloud disk?
A: Yes, but only if you set the `Force` parameter to `true` in the `DeleteRCSnapshot` request. Note that after forced deletion, any cloud disks created from that snapshot cannot be re-initialized.

Q: How do I handle API authentication securely?
A: Never hardcode AccessKey credentials in source code. Use environment variables (`ALIBABA_CLOUD_ACCESS_KEY_ID`, `ALIBABA_CLOUD_ACCESS_KEY_SECRET`) or Alibaba Cloud’s credential providers (e.g., Instance RAM Role, STS tokens).

Q: Are there limits on the number of snapshots I can create?
A: Yes, each region has quotas on the number of manual snapshots per disk and total snapshots per account. Check the RDS limits documentation or call `DescribeQuotas` for current limits.

Q: Why does my CreateRCSnapshot request fail with "InvalidInstanceStatus"?
A: The source RDS instance must be in a running state (e.g., Running) to create a snapshot. Ensure the instance is not in a transitional state like Starting, Stopping, or Rebooting.