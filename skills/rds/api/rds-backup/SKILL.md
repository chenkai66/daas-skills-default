---
name: rds-backup
description: |
  This skill covers ApsaraDB RDS backup and recovery operations including creating backups, managing backup policies, deleting backup sets, querying backup tasks, viewing backup sets, configuring cross-region backup settings, restoring data across regions, and querying restorable data. It provides API access to all core backup lifecycle management functions for RDS instances running MySQL, PostgreSQL, SQL Server, and MariaDB.
  Trigger: API, PITR, SDK, archive, backup, backup file, backup history, backup policy, backup set, backup settings, backup task, binlog, code, cross-region, cross-region backup, data backup, database, delete, describe, file, full, granular, log, log backup, modify, partial, point-in-time, policy, programming, query, recovery, restore, retention, selective, snapshot, table, time range, 代码, 恢复, 接口, 编程, 调用
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [备份与恢复数据库](../../intent/rds-backup-database/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# ApsaraDB RDS 备份与恢复 (Backup and Recovery)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 创建备份 (Create Backup) | 同步 | Initiate a manual backup operation for an RDS instance. |
| 删除备份集 (Delete Backup Set) | 同步 | Remove backup sets from storage to free up space. |
| 修改备份策略 (Modify Backup Policy) | 同步 | Update automatic backup settings including schedule and retention period. |
| 查询备份任务 (Query Backup Tasks) | 同步 | Monitor the status and progress of backup operations. |
| 查看备份集 (View Backup Sets) | 同步 | List available backup sets for an RDS instance. |
| 查询跨地域备份设置 (Query Cross-Region Backup Settings) | 同步 | Retrieve configuration details for cross-region backup functionality. |
| 修改跨地域备份设置 (Modify Cross-Region Backup Settings) | 同步 | Update cross-region backup configuration including destination regions. |
| 查询跨地域备份实例 (Query Cross-Region Backup Instances) | 同步 | List instances that have cross-region backup enabled. |
| 跨地域恢复数据 (Restore Data Across Regions) | 同步 | Restore data from cross-region backup files to new or existing instances. |
| 查询可恢复数据 (Query Restorable Data) | 同步 | Query backup files and time ranges available for restoration. |

## API 调用模式

### 认证方式
The primary authentication method is bearer token authentication using Alibaba Cloud AccessKey credentials.

- Header format: `Authorization: Bearer <your_access_key>`
- Environment variable: `ALIBABA_CLOUD_ACCESS_KEY_ID` (for AccessKey ID) and `ALIBABA_CLOUD_ACCESS_KEY_SECRET` (for AccessKey Secret)
- While other authentication methods may exist, bearer token authentication with AccessKey credentials is the recommended approach for API calls.

### 服务端点 (Endpoint)
The APIs use a region-specific endpoint pattern:

- Endpoint pattern: `https://rds.{region}.aliyuncs.com`
- Common regions: cn-hangzhou, cn-shanghai, cn-beijing

Note that some API references show `https://rds.aliyuncs.com/` as a generic endpoint, but in practice, you should use the region-specific endpoint corresponding to your RDS instance's region.

### 同步调用模式
All backup and recovery APIs in this domain follow a synchronous request-response pattern:

1. **Send HTTP request**: Make a GET or POST request to the appropriate endpoint with required parameters
2. **Include authentication**: Add the Authorization header with your AccessKey credentials
3. **Receive immediate response**: The API returns a JSON or XML response with the operation result
4. **Handle response**: Parse the response to extract relevant information (e.g., BackupJobId, RequestId, backup metadata)

For operations that initiate long-running tasks (like CreateBackup), the API returns immediately with a job identifier, but the actual backup process continues asynchronously on the server side. You can monitor progress using Query Backup Tasks.

## 参数参考

### 创建备份 (Create Backup)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| Action | String | true | The operation that you want to perform. Set the value to CreateBackup. |
| DBInstanceId | String | true | The ID of the instance. |
| DBName | String | false | The names of the databases whose data you want to back up. Separate the names of the databases with commas (,). |
| BackupStrategy | String | false | The policy that you want to use for the backup file. Valid values: db (database-level backup), instance (instance-level backup). |
| BackupMethod | String | false | The type of backup that you want to perform. Valid values: Logical, Physical, Snapshot. Default value: Physical. |
| BackupType | String | false | The backup method. Valid values: Auto (system determines full or incremental), FullBackup (full backup). Default value: Auto. |

### 删除备份集 (Delete Backup Set)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| Action | String | true | The operation that you want to perform. Set the value to DeleteBackup. |
| BackupId | String | true | The ID of the backup set. You can call DescribeBackups operation to query backup set IDs. Up to 100 IDs can be specified in a single request. Separate multiple IDs with commas (,). Only the backup sets whose StoreStatus is Enabled when you call the DescribeBackups operation can be deleted. |
| DBInstanceId | String | true | The ID of the instance. |

### 修改备份策略 (Modify Backup Policy)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| Action | String | true | The operation that you want to perform. Set the value to ModifyBackupPolicy. |
| DBInstanceId | String | true | The ID of the instance. You can call the DescribeDBInstances operation to query the IDs of instances. |
| BackupPolicyMode | String | false | The type of the backup that you want to perform. Valid values: DataBackupPolicy (data backup) and LogBackupPolicy (log backup). |
| PreferredBackupTime | String | false | The time at which you want to perform a backup. Specify the time in the ISO 8601 standard in the HH:mmZ-HH:mmZ format. The time must be in UTC. |
| PreferredBackupPeriod | String | false | The backup cycle. Specify at least two days of the week and separate the days with commas (,). Valid values: Monday, Tuesday, Wednesday, Thursday, Friday, Saturday, Sunday. |
| BackupRetentionPeriod | String | false | The number of days for which you want to retain data backup files. Valid values: 7 to 730. |
| EnableBackupLog | String | false | Specifies whether to enable the log backup feature. Valid values: True or 1 (enabled), False or 0 (disabled). |
| LogBackupRetentionPeriod | String | false | The number of days for which you want to retain log backup files. Valid values: 7 to 730. The log backup retention period cannot be longer than the data backup retention period. |
| ArchiveBackupRetentionPeriod | String | false | The number of days for which you want to retain archived backup files. Default value 0 means the backup archiving feature is not enabled. Valid values: 30 to 1095. |

### 跨地域恢复数据 (Restore Data Across Regions)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| Action | String | true | The operation that you want to perform. Set the value to CreateDdrInstance or RestoreDdrTable. |
| RegionId | String | true | The region ID of the destination instance. |
| Engine | String | true | The database engine of the destination instance. Valid values: MySQL, SQLServer, PostgreSQL. |
| DBInstanceId | String | true | The ID of the source instance. |
| RestoreType | String | true | The method used to restore data. Valid values: BackupSet (restores from a backup set), BackupTime (restores to a point in time). |
| BackupSetId | String | false | The ID of the backup set used for restoration. Required if RestoreType is BackupSet. |
| RestoreTime | String | false | The point in time to which you want to restore data. Must be earlier than current time and specified in ISO 8601 format (yyyy-MM-ddTHH:mm:ssZ). Required if RestoreType is BackupTime. |
| TableMeta | String | true | The names of the databases and tables that you want to restore for the source instance. Required for RestoreDdrTable. |

## 代码示例

### View backup sets - Python - all regions

```python
import requests
import json

# Set up the API endpoint
url = "https://rds.aliyuncs.com/"

# Set up the request parameters
params = {
    "Action": "DescribeBackups",
    "Version": "2014-08-15",
    "DBInstanceId": "rm-uf6wjk5xxxxxxx",
    "StartTime": "2011-06-01T16:00Z",
    "EndTime": "2011-06-15T16:00Z",
    "PageSize": 30,
    "PageNumber": 1
}

# Set up the headers with your access key
headers = {
    "Authorization": "Bearer YOUR_ACCESS_TOKEN",
    "Content-Type": "application/json"
}

# Make the request
response = requests.get(url, params=params, headers=headers)

# Print the response
print(json.dumps(response.json(), indent=2))
```

### Modify backup policy - Bash - all regions

```bash
curl -X POST https://rds.aliyuncs.com/ \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "Action=ModifyBackupPolicy" \
  -d "Version=2014-08-15" \
  -d "DBInstanceId=rm-uf6wjk5xxxxxxx" \
  -d "BackupPolicyMode=DataBackupPolicy" \
  -d "PreferredBackupTime=00:00Z-01:00Z" \
  -d "PreferredBackupPeriod=Monday" \
  -d "BackupRetentionPeriod=7" \
  -d "BackupLog=Enable" \
  -d "LogBackupRetentionPeriod=7" \
  -d "EnableBackupLog=1" \
  -d "LocalLogRetentionHours=18" \
  -d "LocalLogRetentionSpace=30" \
  -d "HighSpaceUsageProtection=Enable" \
  -d "LogBackupFrequency=LogInterval" \
  -d "CompressType=4" \
  -d "ArchiveBackupRetentionPeriod=365" \
  -d "ArchiveBackupKeepPolicy=ByMonth" \
  -d "ArchiveBackupKeepCount=1" \
  -d "ReleasedKeepPolicy=Lastest"
```

### Query cross-region backup instances - Python - all regions

```python
import requests

def describe_cross_region_backup(region_id, db_instance_id=None, page_size=30, page_number=1):
    url = "https://rds.aliyuncs.com/"
    headers = {
        "Content-Type": "application/x-www-form-urlencoded",
        "Authorization": "Bearer YOUR_ACCESS_TOKEN"
    }
    params = {
        "Action": "DescribeCrossRegionBackupDBInstance",
        "Version": "2014-08-15",
        "RegionId": region_id,
        "PageSize": page_size,
        "PageNumber": page_number
    }
    if db_instance_id:
        params["DBInstanceId"] = db_instance_id
    
    response = requests.post(url, headers=headers, data=params)
    return response.json()

# Example usage
result = describe_cross_region_backup("cn-hangzhou", "rm-uf6wjk5xxxxxxxxxx")
print(result)
```

### Create backup - Bash - all regions

```bash
curl -X GET 'https://rds.aliyuncs.com/?Action=CreateBackup&DBInstanceId=rm-uf6wjk5****' \
-H 'Authorization: Bearer YOUR_ACCESS_TOKEN' \
-H 'Content-Type: application/json'
```

### Query restorable time range - Bash - all regions

```bash
curl -X GET 'https://rds.aliyuncs.com/?Action=DescribeLocalAvailableRecoveryTime&DBInstanceId=rm-uf6wjk5xxxxxxx' \
-H 'Authorization: Bearer YOUR_ACCESS_TOKEN' \
-H 'Content-Type: application/json'
```

### Restore data across regions - Bash - all regions

```bash
curl -X POST https://rds.aliyuncs.com/ \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
  -d "Action=RestoreDdrTable" \
  -d "DBInstanceId=rm-bpxxxxx" \
  -d "RestoreType=0" \
  -d "BackupId=279563" \
  -d "TableMeta=[{\"type\":\"db\",\"name\":\"testdb1\",\"newname\":\"testdb1\",\"tables\":[{\"type\":\"table\",\"name\":\"test1\",\"newname\":\"test1_backup\"},{\"type\":\"table\",\"name\":\"test2\",\"newname\":\"test2_backup\"}]}]"
```

### Query cross-region backups - Python - all regions

```python
import requests
import json

# Set up the API endpoint and headers
url = "https://rds.aliyuncs.com/" 
headers = {
    "Content-Type": "application/x-www-form-urlencoded",
    "Authorization": "Bearer YOUR_ACCESS_TOKEN"
}

# Define the request parameters
params = {
    "Action": "DescribeCrossRegionBackups",
    "Version": "2014-08-15",
    "DBInstanceId": "rm-uf6wjk5xxxxxxxxxx",
    "RegionId": "cn-hangzhou",
    "CrossBackupRegion": "cn-shanghai",
    "CrossBackupId": 14562,
    "StartTime": "2019-05-30T12:10:00Z",
    "EndTime": "2019-06-15T12:10:00Z",
    "PageSize": 30,
    "PageNumber": 1
}

# Make the API call
response = requests.post(url, headers=headers, data=params)

# Parse and print the response
if response.status_code == 200:
    result = response.json()
    print(json.dumps(result, indent=2))
else:
    print(f"Error: {response.status_code} - {response.text}")
```

## 常见问题

Q: How do I authenticate API requests for RDS backup operations?
A: Use bearer token authentication with your Alibaba Cloud AccessKey credentials. Include the header `Authorization: Bearer <your_access_key>` in your requests, where the access key consists of your AccessKey ID and Secret.

Q: What's the difference between CreateDdrInstance and RestoreDdrTable for cross-region restoration?
A: CreateDdrInstance creates a new RDS instance in the destination region and restores data to it, while RestoreDdrTable restores data to an existing instance in the destination region, allowing you to specify which databases and tables to restore.

Q: How can I check if my RDS instance supports cross-region backup?
A: First, verify your instance engine (MySQL, PostgreSQL, or SQL Server are supported). Then use DescribeAvailableCrossRegion API with your source region ID to see which destination regions are available for cross-region backup.

Q: What happens if I delete a backup set that's needed for point-in-time recovery?
A: If log backups are disabled, you can only delete data backup sets retained for more than 7 days. If log backups are enabled, you can only delete data backup sets that exceed the log backup retention period, ensuring point-in-time recovery remains possible within the configured window.

Q: How do I extend the retention period of a manual backup?
A: For SQL Server instances, you can use the ModifyBackupSetExpireTime API to extend the expiration time of manually created backup sets. The backup must be a physical full backup with 'Success' status, and the new expiration time must be later than the current expiration time.