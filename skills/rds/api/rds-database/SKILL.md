---
name: rds-database
description: |
  This skill covers advanced database operations on ApsaraDB RDS for PostgreSQL, including point-in-time database restoration, JSONB data manipulation using functions like jsonb_set, logical streaming replication via pglogical, and logical decoding of WAL logs into JSON format using wal2json. These capabilities enable developers to implement disaster recovery, schema evolution, real-time data synchronization, and change data capture (CDC) patterns.
  Trigger: API, CDC, GAD, JSON, JSONB, PostgreSQL, SDK, active-active, availability, code, consistency, database, disaster recovery, function, global cluster, jsonb_set, logical decoding, logical replication, logs, multi-region, pglogical, programming, recovery, replication, replication slot, restore, schema, streaming, sync, table, wal2json, 代码, 函数, 复制, 接口, 数据修改, 数据复制, 编程, 调用, 高级操作
---

# ApsaraDB RDS 数据库操作 (Database Operations)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 恢复数据库 (Restore Databases) | 同步 | Restore entire databases from backups to a new or existing RDS instance using the RecoveryDBInstance API. |
| 使用JSONB函数 (Use JSONB Functions) | 同步 | Modify JSONB-type data in RDS for PostgreSQL using built-in functions like jsonb_set after enabling required extensions. |
| 配置逻辑流式复制 (Configure Logical Streaming Replication) | 同步 | Set up logical streaming replication between PostgreSQL instances using the pglogical extension with a publish/subscribe pattern. |
| 输出逻辑日志为JSON (Output Logical Logs as JSON) | 同步 | Use the wal2json plugin to decode Write-Ahead Log (WAL) changes into structured JSON for change data capture (CDC). |

## API 调用模式

### 认证方式
For REST API operations (e.g., `RecoveryDBInstance`), use **Alibaba Cloud AccessKey authentication**:
- Include the standard Alibaba Cloud request signature in your HTTP request headers.
- Store your credentials in environment variables: `ALIBABA_CLOUD_ACCESS_KEY_ID` and `ALIBABA_CLOUD_ACCESS_KEY_SECRET`.
- Note: Direct SQL operations (e.g., `jsonb_set`, `pglogical`, `wal2json`) are executed within the database session and do not require API-level authentication—use your database username/password instead.

### 服务端点 (Endpoint)
- REST APIs (e.g., database restoration): `https://rds.aliyuncs.com`
  - This is a global endpoint; no region-specific variation is needed for the `RecoveryDBInstance` operation.
- SQL-based operations (JSONB, pglogical, wal2json): Connect directly to your RDS instance endpoint (visible in the Alibaba Cloud Console under **RDS > Instance Details > Endpoint & Port**).
  - Common regions: `cn-hangzhou`, `cn-shanghai`, `cn-beijing`

### 同步 API 调用（REST）
Used for database restoration (`RecoveryDBInstance`):
1. Construct a POST request to `https://rds.aliyuncs.com` with all required parameters (including common request parameters like `Version`, `Timestamp`, `Signature`, etc.).
2. Sign the request using your AccessKey pair following Alibaba Cloud’s [signature algorithm](https://help.aliyun.com/document_detail/25492.html).
3. Parse the synchronous JSON or XML response containing `DBInstanceId` and `OrderId`.

### 同步 SQL 执行
Used for JSONB functions, pglogical, and wal2json:
1. Connect to your RDS for PostgreSQL instance using a PostgreSQL client (e.g., `psql`, JDBC, psycopg2) with valid database credentials.
2. Execute SQL statements directly (e.g., `CREATE EXTENSION`, `SELECT jsonb_set(...)`, `pg_create_logical_replication_slot`).
3. Results are returned immediately in the database session—no polling or async handling required.

## 参数参考

### 恢复数据库 (Restore Databases)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| Action | String | 是 | The operation that you want to perform. Set the value to `RecoveryDBInstance`. |
| DbNames | String | 是 | Database name mapping. For new instances: `orig1,new1`. For existing instances: `{"orig1":"new1","orig2":"new2"}`. |
| DBInstanceId | String | 否 | The ID of the source instance. Required if `RestoreTime` is specified. |
| BackupId | String | 否 | The ID of the backup set. If provided, `DBInstanceId` is optional. |
| RestoreTime | String | 否 | Point-in-time for recovery in ISO 8601 format (e.g., `2011-06-11T16:00:00Z`). Required if `DBInstanceId` is given. |
| TargetDBInstanceId | String | 否 | The ID of the destination instance (for in-place restore). |
| DBInstanceClass | String | 否 | Instance type for the new instance (e.g., `rds.mysql.s2.large`). |
| DBInstanceStorage | Integer | 否 | Storage capacity in GB for the new instance. |
| PayType | String | 否 | Billing method: `Postpaid` or `Prepaid`. |
| VPCId | String | 否 | VPC ID for the new instance. |
| VSwitchId | String | 否 | vSwitch ID(s) for the new instance. |
| DBInstanceStorageType | String | 否 | Storage type: `local_ssd`, `cloud_ssd`, or `cloud_essd`. |

### 输出逻辑日志为JSON (Output Logical Logs as JSON)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| slot_name | string | 是 | Name of the logical replication slot (e.g., `'test_slot'`). |
| start_lsn | string | 否 | Starting Log Sequence Number (LSN). Use `NULL` to start from the earliest available. |
| end_lsn | string | 否 | Ending LSN. Use `NULL` to read all available changes. |
| pretty-print | string | 否 | Set to `'1'` for human-readable JSON formatting. |

### 配置逻辑流式复制 (Configure Logical Streaming Replication)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| node_name | string | 是 | Name of the pglogical node (e.g., `'provider'` or `'subscriber'`). |
| dsn | string | 是 | Connection string for the local node (includes host, port, dbname, user, password). |
| subscription_name | string | 是 | Name of the subscription on the subscriber node. |
| provider_dsn | string | 是 | Connection string to the publisher node, using its internal endpoint and port. |

## 代码示例

### Restore Database to New Instance - Bash - All Regions

```bash
https://rds.aliyuncs.com/?Action=RecoveryDBInstance
&DBInstanceClass=rds.mysql.s2.large
&DBInstanceStorage=5
&PayType=Postpaid
&InstanceNetworkType=VPC
&DBInstanceId=rm-xxxxxxxx1
&DbNames=test1,test2
&BackupId=29304****
&VPCId=vpc-xxxxxxxxxxx
&VSwitchId=vsw-xxxxxxxxxxx
&PrivateIpAddress=172.XXX.XXX.69
&DBInstanceStorageType=local_ssd
&<Common request parameters>
```

### Use jsonb_set Function - SQL - All Regions

```sql
-- Enable the required extension first
CREATE EXTENSION jsonbx;

-- Example usage of jsonb_set (available in PostgreSQL 9.5+)
SELECT jsonb_set('{"a": {"b": "value"}}'::jsonb, '{a,b}', '"new_value"'::jsonb);
```

### Configure pglogical Replication - SQL - All Regions

```sql
-- On the publisher node
CREATE EXTENSION pglogical;
SELECT pglogical.create_node(
    node_name := 'provider',
    dsn := 'host=127.0.0.1 port=5432 dbname=test user=provider_user password=provider_pass'
);
SELECT pglogical.replication_set_add_all_tables('default', ARRAY['public']);

-- On the subscriber node
CREATE EXTENSION pglogical;
SELECT pglogical.create_node(
    node_name := 'subscriber',
    dsn := 'host=127.0.0.1 port=5432 dbname=test user=subscriber_user password=subscriber_pass'
);
SELECT pglogical.create_subscription(
    subscription_name := 'subscription',
    provider_dsn := 'host=<Internal endpoint of provider> port=<Port> dbname=test user=provider_user password=provider_pass'
);
```

### Output WAL Changes as JSON - SQL - All Regions

```sql
-- Create tables and replication slot
CREATE TABLE table2_with_pk (a SERIAL, b VARCHAR(30), c TIMESTAMP NOT NULL, PRIMARY KEY(a, c));
SELECT 'init' FROM pg_create_logical_replication_slot('test_slot', 'wal2json');

-- Perform data changes
BEGIN;
INSERT INTO table2_with_pk (b, c) VALUES('Replication', now());
COMMIT;

-- Retrieve changes in JSON format
SELECT data FROM pg_logical_slot_get_changes('test_slot', NULL, NULL, 'pretty-print', '1');

-- Clean up
SELECT 'stop' FROM pg_drop_replication_slot('test_slot');
```

### Restore Database to Existing Instance - JSON Response - All Regions

```json
{
  "DBInstanceId": "rm-xxxxxxx",
  "RequestId": "EFB6083A-7699-489B-8278-C0CB4793A96E",
  "OrderId": "54325****"
}
```

## 常见问题

Q: How do I restore a single database from a backup in ApsaraDB RDS?
A: Use the `RecoveryDBInstance` API with the `DbNames` parameter to specify the source and target database names. You can restore to a new instance or an existing one by setting `TargetDBInstanceId`.

Q: Why can't I use jsonb_set in my RDS PostgreSQL 9.4 instance?
A: The `jsonb_set` function requires PostgreSQL 9.5 or later. Upgrade your RDS instance engine version to use this function, or use the `jsonbx` extension if available for your version.

Q: What are the prerequisites for using pglogical in RDS for PostgreSQL?
A: Your instance must run PostgreSQL 10 or later with a minor engine version of 20230830 (or 20241030 for PostgreSQL 17). Additionally, `pglogical` must be added to the `shared_preload_libraries` parameter, which requires an instance restart.

Q: How do I enable logical decoding with wal2json?
A: Ensure your RDS instance runs PostgreSQL 10+ and set the `wal_level` parameter to `logical`. Then create a logical replication slot using `pg_create_logical_replication_slot('slot_name', 'wal2json')`.

Q: Do SQL-based operations like pglogical or wal2json require API authentication?
A: No. These are executed as standard SQL commands within a database session. Authentication uses your PostgreSQL username and password, not Alibaba Cloud AccessKeys.