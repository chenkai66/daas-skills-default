---
name: eb-data_integration
description: |
  This skill covers the EventBridge Data Integration API for configuring event sources, specifically PostgreSQL Change Data Capture (CDC) sources. It enables developers to programmatically set up database integration with EventBridge by specifying connection parameters, network settings, and CDC options. Use this skill to integrate PostgreSQL databases as real-time event sources in Alibaba Cloud EventBridge.
  Trigger: API, SDK, 代码, code, 编程, programming, 调用, 接口, PostgreSQL source, CDC source, data integration, source configuration, PostgreSQL CDC, event source API, database integration, 数据集成, 事件源, CDC配置, PostgreSQL连接, VPC网络, 复制权限, 快照模式, 表过滤, 模式监控
---

# EventBridge 数据集成 (Data Integration)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 配置PostgreSQL CDC源 (Configure PostgreSQL CDC Source) | 同步 | Configure PostgreSQL parameters for change data capture event sources. |

## API 调用模式

### 认证方式
EventBridge Data Integration APIs use Alibaba Cloud **AccessKey-based authentication** via the standard Alibaba Cloud SDKs.

- Include the `Authorization` header automatically handled by the SDK using your AccessKey ID and Secret.
- Set credentials via environment variables:
  - `ALIBABA_CLOUD_ACCESS_KEY_ID`
  - `ALIBABA_CLOUD_ACCESS_KEY_SECRET`
- While RAM roles and STS tokens are supported for advanced scenarios, **AccessKey authentication is recommended** for most programmatic integrations.

### 服务端点 (Endpoint)
EventBridge APIs use region-specific endpoints following the pattern:

`https://eventbridge.{region}.aliyuncs.com`

Common regions include:
- `cn-hangzhou`
- `cn-shanghai`
- `cn-beijing`

### 同步调用模式
The Data Integration API uses a **synchronous request-response pattern**:

1. Construct a request with all required PostgreSQL CDC parameters.
2. Send an HTTP POST request to the EventBridge endpoint for your region.
3. The API validates parameters and immediately returns a success or error response.
4. No polling or result fetching is needed — the operation completes in a single call.

Key headers (handled automatically by SDK):
- `Content-Type: application/json`
- `x-acs-version: <API version>`
- Authentication headers injected by SDK

## 参数参考

### 配置PostgreSQL CDC源 (Configure PostgreSQL CDC Source)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| RegionId | string | 是 | The ID of the region where the PostgreSQL instance resides. |
| HostName | string | 是 | The hostname or IP address of the PostgreSQL database server. |
| Port | integer | 是 | The port number of the PostgreSQL database server. The default PostgreSQL port is 5432. |
| User | string | 是 | The username for connecting to the PostgreSQL database. The user must have the replication privilege to support CDC. |
| Password | string | 是 | The password for the PostgreSQL database user specified in User. |
| DatabaseName | string | 是 | The name of the PostgreSQL database to capture change events from. |
| SchemaName | string | 否 | The PostgreSQL schema to monitor for change events. |
| TableNames | string | 否 | The table or tables to monitor for change events. |
| SnapshotMode | string | 否 | The snapshot strategy to use when the connector starts. Controls whether and how the connector creates an initial snapshot of the existing data before streaming changes. |
| NetworkType | string | 否 | The network type for connecting to the PostgreSQL instance. When set to a Virtual Private Cloud (VPC) type, you must also specify VpcId, VSwitchIds, and SecurityGroupId. |
| VpcId | string | 否 | The ID of the VPC where the PostgreSQL instance resides. Required when NetworkType is set to a VPC-based type. |
| VSwitchIds | string | 否 | The ID of the vSwitch in the VPC. Required when NetworkType is set to a VPC-based type. |
| SecurityGroupId | string | 否 | The ID of the security group associated with the VPC. Required when NetworkType is set to a VPC-based type. |

## 代码示例

> **Note**: The EventBridge Data Integration API is typically invoked through the **Alibaba Cloud EventBridge SDK**. Below are representative usage patterns.

### Configure PostgreSQL CDC Source - Python - cn-hangzhou

```python
from alibabacloud_eventbridge20200401.client import Client as EventBridgeClient
from alibabacloud_tea_openapi import models as open_api_models
from alibabacloud_eventbridge20200401 import models as event_bridge_models

def create_client():
    config = open_api_models.Config(
        access_key_id=os.getenv('ALIBABA_CLOUD_ACCESS_KEY_ID'),
        access_key_secret=os.getenv('ALIBABA_CLOUD_ACCESS_KEY_SECRET'),
        region_id='cn-hangzhou'
    )
    return EventBridgeClient(config)

def configure_postgresql_cdc():
    client = create_client()
    source_params = event_bridge_models.SourcePostgreSQLParameters(
        region_id='cn-hangzhou',
        host_name='pg.example.com',
        port=5432,
        user='cdc_user',
        password='secure_password',
        database_name='mydb',
        schema_name='public',
        table_names='orders,customers',
        snapshot_mode='initial',
        network_type='vpc',
        vpc_id='vpc-xxxxx',
        v_switch_ids='vsw-xxxxx',
        security_group_id='sg-xxxxx'
    )
    # Note: Actual API call depends on higher-level resource creation (e.g., event source)
    # This illustrates parameter structuring per SourcePostgreSQLParameters spec
    print("PostgreSQL CDC source parameters configured")
```

### Create Event Source with PostgreSQL CDC - Java - cn-shanghai

```java
import com.aliyun.eventbridge20200401.Client;
import com.aliyun.teaopenapi.models.Config;
import com.aliyun.eventbridge20200401.models.SourcePostgreSQLParameters;

public class PostgreSQLCDCExample {
    public static void main(String[] args) throws Exception {
        Config config = new Config()
            .setAccessKeyId(System.getenv("ALIBABA_CLOUD_ACCESS_KEY_ID"))
            .setAccessKeySecret(System.getenv("ALIBABA_CLOUD_ACCESS_KEY_SECRET"))
            .setRegionId("cn-shanghai");
        
        Client client = new Client(config);
        
        SourcePostgreSQLParameters params = new SourcePostgreSQLParameters()
            .setRegionId("cn-shanghai")
            .setHostName("192.168.1.100")
            .setPort(5432)
            .setUser("replicator")
            .setPassword("mypassword")
            .setDatabaseName("inventory")
            .setSchemaName("public")
            .setTableNames("products,warehouses")
            .setSnapshotMode("when_needed")
            .setNetworkType("vpc")
            .setVpcId("vpc-abc123")
            .setVSwitchIds("vsw-def456")
            .setSecurityGroupId("sg-ghi789");
            
        System.out.println("PostgreSQL CDC parameters ready for event source creation");
    }
}
```

### Validate PostgreSQL CDC Prerequisites - Bash

```bash
#!/bin/bash
# Check if PostgreSQL user has replication privilege (run on DB server)
PGUSER="cdc_user"
PGDATABASE="mydb"

HAS_REPLICATION=$(psql -t -c "SELECT rolreplication FROM pg_roles WHERE rolname = '$PGUSER';" "$PGDATABASE")

if [ "$HAS_REPLICATION" = " t" ]; then
    echo "✅ User $PGUSER has replication privilege"
else
    echo "❌ User $PGUSER lacks replication privilege - required for CDC"
    exit 1
fi

# Ensure pgoutput plugin is available (for logical replication)
PLUGIN_AVAILABLE=$(psql -t -c "SELECT * FROM pg_available_extensions WHERE name = 'pgoutput';" "$PGDATABASE")
if [ -z "$PLUGIN_AVAILABLE" ]; then
    echo "⚠️  pgoutput extension not available - may affect CDC compatibility"
fi
```

### EventBridge Source Configuration Template - JSON

```json
{
  "SourcePostgreSQLParameters": {
    "RegionId": "cn-beijing",
    "HostName": "pg-prod.internal",
    "Port": 5432,
    "User": "eventbridge_cdc",
    "Password": "{{SECRET}}",
    "DatabaseName": "sales_db",
    "SchemaName": "transactions",
    "TableNames": "payments,refunds",
    "SnapshotMode": "never",
    "NetworkType": "vpc",
    "VpcId": "vpc-bp1v8...",
    "VSwitchIds": "vsw-bp1x...",
    "SecurityGroupId": "sg-bp1y..."
  }
}
```

## 常见问题

Q: What PostgreSQL privileges are required for CDC?
A: The database user must have the **REPLICATION** privilege. You can grant it with: `ALTER USER <username> WITH REPLICATION;`. Additionally, the user needs SELECT privileges on the tables being monitored.

Q: Can I connect to a PostgreSQL instance in a VPC?
A: Yes. Set `NetworkType` to `"vpc"` and provide `VpcId`, `VSwitchIds`, and `SecurityGroupId`. Ensure the security group allows inbound traffic from EventBridge on the PostgreSQL port (default 5432).

Q: What values are supported for SnapshotMode?
A: Common values include `"initial"` (take snapshot then stream changes), `"never"` (stream only new changes), and `"when_needed"` (snapshot only if no prior offset exists). Refer to Debezium PostgreSQL connector documentation for full semantics.

Q: How do I specify multiple tables in TableNames?
A: Provide a comma-separated list without spaces, e.g., `"orders,customers,products"`. Wildcards like `"public.*"` may be supported depending on the underlying connector implementation.

Q: Is SSL/TLS supported for PostgreSQL connections?
A: Yes, but it is typically configured at the PostgreSQL server level. Ensure your `HostName` resolves correctly and the server certificate is trusted. The EventBridge CDC connector uses standard PostgreSQL JDBC/connector behavior for SSL.