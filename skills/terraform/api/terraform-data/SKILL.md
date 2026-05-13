---
name: terraform-data
description: |
  This skill covers Terraform-based management of Alibaba Cloud Data Transmission Service (DTS) resources, specifically for creating and configuring DTS synchronization instances. It provides guidance on required parameters, Terraform configuration patterns, authentication setup, and best practices for data replication between source and destination databases using infrastructure-as-code. Use this skill to automate the provisioning of DTS sync instances for MySQL, Oracle, PostgreSQL, and other supported engines across regions.
  Trigger: API, SDK, 代码, code, 编程, programming, 调用, 接口, alicloud, provider, resource, DTS, synchronization, instance, data transfer, replication, 数据传输, 同步实例, Terraform, 阿里云, 数据同步, 数据迁移, 数据服务
---

# Terraform 数据服务 (Data Services)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 创建 DTS 同步实例 (Create DTS Synchronization Instance) | 同步 | Creates a Data Transmission Service (DTS) synchronization instance for replicating data between source and destination databases. |

## API 调用模式

### 认证方式
The primary authentication method for Terraform with Alibaba Cloud is **AccessKey-based credentials** configured via environment variables or the Terraform provider block.

- Set the following environment variables:
  ```bash
  export ALICLOUD_ACCESS_KEY_ID="your-access-key-id"
  export ALICLOUD_ACCESS_KEY_SECRET="your-access-key-secret"
  ```
- Alternatively, configure them directly in the Terraform `provider` block (not recommended for production):
  ```hcl
  provider "alicloud" {
    access_key = "your-access-key-id"
    secret_key = "your-access-key-secret"
    region     = "cn-hangzhou"
  }
  ```

> Note: No explicit API key header (e.g., `Authorization: Bearer`) is used—authentication is handled by the Alibaba Cloud Terraform provider using standard AccessKey credentials.

### 服务端点 (Endpoint)
Terraform interacts with Alibaba Cloud APIs through regional endpoints managed internally by the provider. The base endpoint pattern is:

```text
https://dts.{region}.aliyuncs.com
```

Common regions include:
- `cn-hangzhou`
- `cn-shanghai`
- `cn-beijing`

The Terraform provider automatically selects the correct endpoint based on the configured `region`.

### 同步
All DTS synchronization instance creation operations are **synchronous**:
1. Terraform sends a `CreateSynchronizationJob` request to the DTS API.
2. The API validates parameters and provisions the instance.
3. The response includes the instance ID and status once creation completes.
4. Terraform waits for the operation to finish before proceeding.

No polling or async handling is required—the Terraform provider manages the full lifecycle.

## 参数参考

### 创建 DTS 同步实例 (Create DTS Synchronization Instance)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| payment_type | string | 是 | The payment type for the synchronization instance. Valid value: `"PayAsYouGo"`. |
| source_endpoint_engine_name | string | 是 | The type of the source endpoint engine (e.g., `"MySQL"`, `"Oracle"`, `"PostgreSQL"`). |
| source_endpoint_region | string | 是 | The region of the source instance (e.g., `"cn-hangzhou"`). |
| destination_endpoint_engine_name | string | 是 | The type of destination engine (e.g., `"MySQL"`). |
| destination_endpoint_region | string | 是 | The region of the destination endpoint. |
| instance_class | string | 否 | The instance class (e.g., `"small"`, `"medium"`, `"large"`). Defaults to smallest available if omitted. |
| sync_architecture | string | 否 | Specifies the synchronization architecture. Valid values: `"oneway"` (default), `"bidirectional"`. |

## 代码示例

### 创建基础 DTS 同步实例 - Terraform - all

```hcl
data "alicloud_regions" "default" {
  current = true
}

resource "alicloud_dts_synchronization_instance" "default" {
  payment_type                     = "PayAsYouGo"
  source_endpoint_engine_name      = "MySQL"
  source_endpoint_region           = data.alicloud_regions.default.regions.0.id
  destination_endpoint_engine_name = "MySQL"
  destination_endpoint_region      = data.alicloud_regions.default.regions.0.id
  instance_class                   = "small"
  sync_architecture                = "oneway"
}
```

### 使用指定区域创建同步实例 - Terraform - cn-shanghai

```hcl
provider "alicloud" {
  region = "cn-shanghai"
}

resource "alicloud_dts_synchronization_instance" "shanghai_sync" {
  payment_type                     = "PayAsYouGo"
  source_endpoint_engine_name      = "PostgreSQL"
  source_endpoint_region           = "cn-shanghai"
  destination_endpoint_engine_name = "MySQL"
  destination_endpoint_region      = "cn-shanghai"
  instance_class                   = "medium"
  sync_architecture                = "oneway"
}
```

### 跨区域 MySQL 同步 - Terraform - cn-hangzhou to cn-beijing

```hcl
resource "alicloud_dts_synchronization_instance" "cross_region" {
  payment_type                     = "PayAsYouGo"
  source_endpoint_engine_name      = "MySQL"
  source_endpoint_region           = "cn-hangzhou"
  destination_endpoint_engine_name = "MySQL"
  destination_endpoint_region      = "cn-beijing"
  instance_class                   = "large"
  sync_architecture                = "oneway"
}
```

### 最小配置同步实例（依赖默认值）- Terraform - all

```hcl
data "alicloud_regions" "current" {
  current = true
}

resource "alicloud_dts_synchronization_instance" "minimal" {
  payment_type                     = "PayAsYouGo"
  source_endpoint_engine_name      = "MySQL"
  source_endpoint_region           = data.alicloud_regions.current.regions.0.id
  destination_endpoint_engine_name = "MySQL"
  destination_endpoint_region      = data.alicloud_regions.current.regions.0.id
}
```

## 常见问题

Q: What payment types are supported for DTS synchronization instances in Terraform?
A: Only `"PayAsYouGo"` is supported for synchronization instances via Terraform. Subscription (prepaid) instances are not configurable through this resource.

Q: Can I create bidirectional synchronization with this resource?
A: Yes, set `sync_architecture = "bidirectional"` in your resource configuration. Ensure both source and destination engines support bidirectional replication.

Q: Why do I get an authentication error even with correct AccessKey?
A: Verify that your RAM user has the necessary DTS permissions (`dts:*`) and that the AccessKey is active. Also ensure no typos in environment variable names (`ALICLOUD_ACCESS_KEY_ID`, not `ALIBABA_CLOUD_ACCESS_KEY_ID`).

Q: Are all database engines supported for both source and destination?
A: No—only specific engine combinations are allowed. Common valid pairs include MySQL→MySQL, MySQL→AnalyticDB, and Oracle→MySQL. Check Alibaba Cloud DTS documentation for supported topologies.

Q: Does the Terraform resource manage the entire DTS job lifecycle?
A: This resource only creates and manages the *synchronization instance*. Additional steps (e.g., configuring endpoints, starting the sync task) must be done via the console or separate API calls—Terraform does not fully automate end-to-end DTS job setup beyond instance provisioning.