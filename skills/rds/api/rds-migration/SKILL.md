---
name: rds-migration
description: |
  This skill covers the ApsaraDB RDS Database Migration API for managing cloud migration tasks, including creating migration and assessment tasks, querying task details, switching workloads, canceling tasks, and migrating data between instances. It supports PostgreSQL and SQL Server RDS instances and provides synchronous API operations for end-to-end migration workflows.
  Trigger: API, SDK, 代码, code, 编程, programming, 调用, 接口, migration, cloud migration, database migration, migrate data, migration task, assessment task, switch workloads, cancel migration, migration details, migration report, 数据库迁移, 云迁移, 迁移评估, 切换流量, 取消迁移, 跨实例迁移
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [迁移数据库数据](../../intent/rds-migrate-data/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# ApsaraDB RDS 数据库迁移 (Database Migration)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 创建云迁移任务 (Create Cloud Migration Task) | 同步 | Initiate a database migration task to move data to RDS. |
| 创建云迁移评估任务 (Create Cloud Migration Assessment Task) | 同步 | Run an assessment to evaluate database compatibility before migration. |
| 查询云迁移任务详情 (Query Cloud Migration Task Details) | 同步 | Get detailed information about a specific migration task. |
| 切换工作负载到目标实例 (Switch Workloads to Destination Instance) | 同步 | Complete the migration by switching application traffic to the target RDS instance. |
| 取消迁移任务 (Cancel Migration Task) | 同步 | Abort an ongoing database migration task. |
| 跨实例迁移数据 (Migrate Data Between Instances) | 同步 | Transfer data between different RDS instances. |

## API 调用模式

### 认证方式
The primary authentication method is **AccessKey-based signature authentication**, which is standard across Alibaba Cloud APIs.

- Include the following headers in your request:
  - `Authorization`: Not used directly; instead, sign requests using your AccessKey ID and Secret.
- Set environment variables for credentials:
  - `ALIBABA_CLOUD_ACCESS_KEY_ID`
  - `ALIBABA_CLOUD_ACCESS_KEY_SECRET`
- While bearer token (`Authorization: Bearer <token>`) appears in some examples, **AccessKey signing is the recommended and officially supported method** for RDS APIs.

### 服务端点 (Endpoint)
All Database Migration APIs use the same global endpoint:

- Base URL: `https://rds.aliyuncs.com`
- This endpoint is **region-agnostic** — no region-specific subdomains are required.
- Common regions where RDS instances reside include: `cn-hangzhou`, `cn-shanghai`, `cn-beijing`.

### 同步调用模式
All functions in this domain follow a **synchronous request-response pattern**:

1. Send an HTTP GET or POST request to `https://rds.aliyuncs.com` with:
   - Required action parameter (e.g., `Action=CreateCloudMigrationTask`)
   - Instance identifiers and migration configuration
   - Common request parameters (e.g., `Version`, `Timestamp`, `Signature`, etc.)
2. The API immediately returns a response in XML or JSON format.
3. No polling or async handling is needed — the operation result is returned directly.
4. For operations like `DescribeCloudMigrationResult`, pagination is supported via `PageNumber` and `PageSize`.

Note: Although some examples show POST and others GET, both methods are accepted. Use GET for simplicity unless request size exceeds URL limits.

## 参数参考

### 创建云迁移任务 (Create Cloud Migration Task)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| Action | String | true | The operation that you want to perform. Set the value to CreateCloudMigrationTask. |
| DBInstanceName | String | true | The ID of the ApsaraDB RDS for PostgreSQL instance. |
| SourceIpAddress | String | true | The private or public IP address that is used to connect to the self-managed PostgreSQL instance. |
| SourcePort | Long | true | The port number that is used to connect to the self-managed PostgreSQL instance. |
| SourceAccount | String | true | The username of the account that is used for cloud migration. |
| SourcePassword | String | true | The password of the preceding account. |
| TaskName | String | false | The name of the task. If not specified, ApsaraDB RDS generates one automatically. |
| SourceCategory | String | true | The environment of the source instance. Valid values: idcOnVpc, ecsOnVpc, internet. |

### 创建云迁移评估任务 (Create Cloud Migration Assessment Task)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| Action | String | true | Set the value to CreateCloudMigrationPrecheckTask. |
| DBInstanceName | String | true | The ID of the ApsaraDB RDS for PostgreSQL instance. |
| SourceIpAddress | String | true | The private IP address of the self-managed PostgreSQL instance. |
| SourcePort | Long | true | The port used to connect to the source instance. |
| SourceAccount | String | true | Username for the migration account. |
| SourcePassword | String | true | Password for the migration account. |
| TaskName | String | false | Custom task name (optional). |
| SourceCategory | String | true | Environment type: ecsOnVpc, idcOnVpc, or internet. |

### 查询云迁移任务详情 (Query Cloud Migration Task Details)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| Action | String | true | Set the value to DescribeCloudMigrationResult. |
| DBInstanceName | String | true | The RDS instance ID. |
| TaskId | Long | false | The ID of the migration task. |
| TaskName | String | false | The name of the migration task. |
| SourceIpAddress | String | false | Source IP address. |
| SourcePort | Long | false | Source port. |
| PageNumber | Long | true | Page number for pagination. |
| PageSize | Long | true | Number of entries per page. |

### 切换工作负载到目标实例 (Switch Workloads to Destination Instance)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| Action | String | true | Set the value to ActivateMigrationTargetInstance. |
| DBInstanceName | String | true | The RDS instance ID. |
| SwitchTime | String | false | Reserved parameter (no effect). |
| SwitchTimeMode | String | false | Set to "0" for immediate switchover. |
| ForceSwitch | String | false | Set to "1" to force switchover. |

### 取消迁移任务 (Cancel Migration Task)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| Action | String | true | Set the value to CancelImport. |
| DBInstanceId | String | true | The ID of the RDS instance (SQL Server). |
| ImportId | Integer | true | The ID of the migration task to cancel. |

### 跨实例迁移数据 (Migrate Data Between Instances)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| Action | String | true | Set the value to ImportDatabaseBetweenInstances. |
| DBInfo | String | true | JSON string specifying source and destination database names (e.g., `{"DBNames":["mydb","mydb2"]}`). |
| DBInstanceId | String | true | The ID of the destination RDS instance. |
| SourceDBInstanceId | String | true | The ID of the source RDS instance (must differ from destination). |

## 代码示例

### 创建云迁移任务 - curl - all

```bash
curl -X GET "https://rds.aliyuncs.com/?Action=CreateCloudMigrationTask&DBInstanceName=pgm-bp102g323jd4****&SourceIpAddress=172.16.XX.XX&SourcePort=5432&SourceAccount=migratetest&SourcePassword=123456&TaskName=362c6c7a-4d20-4eac-898c-1495ceab374c&SourceCategory=ecsOnVpc&<Common request parameters>"
```

### 创建迁移评估任务 - curl - all

```bash
curl -X GET "https://rds.aliyuncs.com/?Action=CreateCloudMigrationPrecheckTask&DBInstanceName=pgm-bp102g323jd4****&SourceIpAddress=172.2.XX.XX&SourcePort=5432&SourceAccount=migratetest&SourcePassword=123456&TaskName=slf7w7wj3g&SourceCategory=ecsOnVpc&Common request parameters"
```

### 查询迁移任务详情 - bash - all

```bash
curl -X POST "https://rds.aliyuncs.com/" \
  --data-urlencode "Action=DescribeCloudMigrationResult" \
  --data-urlencode "DBInstanceName=pgm-bp102g323jd4****" \
  --data-urlencode "TaskId=440437220" \
  --data-urlencode "TaskName=362c6c7a-4d20-4eac-898c-1495ceab374c" \
  --data-urlencode "SourceIpAddress=172.16.XX.XX" \
  --data-urlencode "SourcePort=5432" \
  --data-urlencode "PageNumber=10" \
  --data-urlencode "PageSize=1" \
  --data-urlencode "<Common request parameters>"
```

### 切换工作负载到目标实例 - curl - all

```bash
curl -X GET "https://rds.aliyuncs.com/?Action=ActivateMigrationTargetInstance&DBInstanceName=pgm-bp102g323jd4****&SwitchTime=2022-02-25T06:57:41Z&SwitchTimeMode=0&ForceSwitch=1&<Common request parameters>"
```

### 取消迁移任务 - plaintext (HTTP request) - all

```http
POST /?Action=CancelImport&DBInstanceId=rm-uf6wjk5xxxxxxx&ImportId=8562584&<Common request parameters> HTTP/1.1
Host: rds.aliyuncs.com
```

### 跨实例迁移数据 - plaintext (HTTP request) - all

```http
POST /?Action=ImportDatabaseBetweenInstances&DBInstanceId=rm-uf6wjk5xxxxxxx&SourceDBInstanceId=rm-g4a1jk8xxxxxxx&DBInfo={"DBNames":["mydb","mydb2"]}&<Common request parameters> HTTP/1.1
Host: rds.aliyuncs.com
```

### 查询任务详情响应示例 - json - all

```json
{
  "TotalSize": 1,
  "RequestId": "1B983C48-9793-5EAA-8F7F-00EAEC517675",
  "Items": {
    "GmtCreated": "2022-02-25T08:53:13Z",
    "GmtModified": "2022-03-01T06:39:51Z",
    "TaskId": 440437220,
    "TaskName": "362c6c7a-4d20-4eac-898c-1495ceab374c",
    "MigrateStage": "increment",
    "SourceCategory": "ecsonvpc",
    "SourceIpAddress": "172.16.XX.XX",
    "SourcePort": 5432,
    "SourceAccount": "migratetest",
    "SourcePassword": "123456",
    "TargetEip": "null",
    "TargetInstanceName": "pgm-bp102g323jd4****",
    "ReplicationState": "streaming",
    "ReplicationInfo": "{\"Status\":\"streaming\",\"ReceiveStartLsn\":\"0/3000000\",\"ReceivedTli\":\"1\",\"LatestEndTime\":\"2022-02-25 17:03:59.3344+08\",\"Synced\":\"true\",\"IsSlave\":\"true\",\"ReplayTimestamp\":\"null\",\"LastMsgSendTime\":\"2022-03-01 14:42:57.967537+08\",\"Conninfo\":\"user=migratetest password=******** channel_binding=prefer dbname=replication host=172.16.254.203 port=5432 application_name=rds_db_instance fallback_application_name=walreceiver sslmode=prefer sslcompression=1 sslsni=1 ssl_min_protocol_version=TLSv1.2 gssencmode=prefer krbsrvname=postgres target_session_attrs=any\",\"LastMsgReceiptTime\":\"2022-03-01 14:42:57.96727+08\",\"LatestEndLsn\":\"0/3000148\",\"ReceivedLsn\":\"0/3000148\",\"ReplayLsn\":\"0/3000148\",\"ReceiveStartTli\":\"1\",\"ReplayLag\":\"0\"}",
    "Detail": "[Check rds empty]\nCheck rds databases: success\n[Check source connectivity]\nCheck ip connectable: success\nCheck port connectable: success\nCheck database connectable: success\nCheck account replication privilege: success\nCheck account createrole privilege: success\nCheck account monitor privilege: success\n[Check source version]\nCheck major version consistent: success\n[Check source glibc version]\nCheck source glibc version compatible: warning(warning:source glibc version is not compatible with rds pg)\n[Check disk size]\nCheck disk size enough: success\n[Check wal keep size]\nCheck wal keep size large enough: success\n[Check spec params]\nCheck if spec params too large: success\n[Start RDS instance]\n2022-02-25 17:00:29 --- Start RDS instance as slave for data replication\n[Synchronize data]\n2022-02-25 17:01:05 --- Synchronize data from source to RDS by streaming replication \n",
    "SwitchTime": "2022-03-01T06:40:51Z"
  },
  "PageNumber": 1,
  "PageSize": 10
}
```

### 切换任务响应示例 - xml - all

```xml
<ActivateMigrationTargetInstanceResponse>
    <DBInstanceName>pgm-bp102g323jd4****</DBInstanceName>
    <RequestId>76364A52-E0AB-5CC8-9818-CF1DC482C092</RequestId>
    <TaskId>440913675</TaskId>
    <SourceIpAddress>172.16.XX.XX</SourceIpAddress>
    <SourcePort>5432</SourcePort>
</ActivateMigrationTargetInstanceResponse>
```

## 常见问题

Q: What authentication method should I use for RDS migration APIs?
A: Use AccessKey-based request signing with `ALIBABA_CLOUD_ACCESS_KEY_ID` and `ALIBABA_CLOUD_ACCESS_KEY_SECRET`. Although some examples mention bearer tokens, AccessKey signing is the standard and recommended approach for all Alibaba Cloud RDS APIs.

Q: Are these APIs region-specific?
A: No. All Database Migration APIs use the global endpoint `https://rds.aliyuncs.com` regardless of the region where your RDS instance is located.

Q: Can I migrate between different database engines (e.g., PostgreSQL to SQL Server)?
A: No. The migration APIs are engine-specific. The `CreateCloudMigrationTask` and related functions support only PostgreSQL self-managed to RDS PostgreSQL. The `ImportDatabaseBetweenInstances` and `CancelImport` functions apply only to SQL Server instances.

Q: How do I handle large responses when querying migration task details?
A: Use pagination via the `PageNumber` and `PageSize` parameters in the `DescribeCloudMigrationResult` operation. Set `PageSize` to a reasonable value (e.g., 10 or 20) and iterate through pages as needed.

Q: What does the `SourceCategory` parameter mean?
A: It indicates the network environment of your self-managed source database: `ecsOnVpc` (ECS in VPC), `idcOnVpc` (on-premises data center connected via Express Connect), or `internet` (publicly accessible over the internet). Choose the correct value based on your deployment topology.