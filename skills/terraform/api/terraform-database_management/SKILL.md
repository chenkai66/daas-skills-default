---
name: terraform-database_management
description: |
  This skill covers Terraform-based management of Alibaba Cloud ApsaraDB RDS resources, including creating and configuring RDS instances, databases, accounts, privileges, backup policies, read-write splitting connections, instance cloning, and cross-region backup policies. It provides guidance on using official Terraform resources such as alicloud_db_instance, alicloud_db_database, alicloud_db_account, and related modules for infrastructure-as-code database provisioning and lifecycle management.
  Trigger: API, SDK, account, alicloud, backup, clone, code, configure, connection, create, custom, database, delete, deploy, manage, manage_cross_region_backup_policy, privilege, programming, provider, provision, readonly, resource, update, 代码, 接口, 编程, 调用
---

# Terraform 数据库管理 (Database Management)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 创建 RDS 实例 (Create RDS Instance) | 同步 | Creates an ApsaraDB RDS instance with specified engine, version, storage, and network configuration. |
| 创建数据库 (Create Database) | 同步 | Creates a database within an existing RDS instance with character set and description. |
| 创建 RDS 账户 (Create RDS Account) | 同步 | Creates a database account with password and privilege type for an RDS instance. |
| 授予数据库权限 (Grant Database Privileges) | 同步 | Grants specific privileges (e.g., ReadOnly) on one or more databases to an RDS account. |
| 配置备份策略 (Configure Backup Policy) | 同步 | Configures backup schedule, retention period, log backup settings, and compression for an RDS instance. |
| 分配读写分离连接 (Allocate Read Write Splitting Connection) | 同步 | Allocates a read-write splitting connection string with custom prefix and latency threshold. |
| 克隆 RDS 实例 (Clone RDS Instance) | 同步 | Clones an existing RDS instance from a backup or point-in-time recovery. |
| 供应 RDS 自定义实例 (Provision RDS Custom Instance) | 同步 | Provisions RDS Custom dedicated host instances with advanced networking and disk configurations. |
| 管理备份策略 (Manage Backup Policies) | 同步 | Manages cross-region backup policies by specifying the target backup region. |

## API 调用模式

### 认证方式
Terraform resources for Alibaba Cloud use standard Alibaba Cloud credentials configured via environment variables or the provider block.

- Use the `ALICLOUD_ACCESS_KEY` and `ALICLOUD_SECRET_KEY` environment variables
- Alternatively, configure credentials in the Terraform provider block:
  ```hcl
  provider "alicloud" {
    access_key = var.alicloud_access_key
    secret_key = var.alicloud_secret_key
    region     = "cn-hangzhou"
  }
  ```
- The primary recommended method is setting `ALICLOUD_ACCESS_KEY` and `ALICLOUD_SECRET_KEY` as environment variables.

### 服务端点 (Endpoint)
All operations are performed through the Terraform provider, which communicates with regional Alibaba Cloud RDS endpoints.

- Base endpoint pattern: `https://rds.{region}.aliyuncs.com`
- Common regions: `cn-hangzhou`, `cn-shanghai`, `cn-beijing`

### 同步
All database management operations in this domain are synchronous Terraform resource actions:
1. Define the desired state in HCL (HashiCorp Configuration Language)
2. Run `terraform apply`
3. The provider sends API requests to Alibaba Cloud and waits for completion
4. Resources are created/updated/deleted atomically as part of the Terraform state

No polling or async handling is required — Terraform manages the full lifecycle.

## 参数参考

### 创建 RDS 实例 (Create RDS Instance)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| engine | string | 是 | The database engine. Valid values: MySQL, SQLServer, PostgreSQL, and MariaDB. |
| engine_version | string | 是 | The database engine version. |
| instance_type | string | 是 | The instance type of the RDS instance. |
| instance_storage | integer | 是 | The storage capacity of the instance. Unit: GB. |
| db_instance_storage_type | string | 否 | The storage type of the instance. |
| instance_charge_type | string | 否 | The billing method of the instance. |
| vswitch_id | string | 否 | The ID of the vSwitch. |
| security_group_ids | list(string) | 否 | A list of security group IDs to associate with the instance. |
| parameters | map | 否 | A set of parameters to be configured after the RDS instance is created. |
| serverless_config | object | 否 | Configuration for serverless instances. |

### 创建数据库 (Create Database)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| instance_id | string | 是 | The ID of the RDS instance. |
| data_base_name | string | 否 | The name of the database. |
| character_set | string | 否 | The character set of the database. |
| description | string | 否 | The description of the database. |
| name | string | 否 | This attribute is deprecated. Use data_base_name instead. |

### 创建 RDS 账户 (Create RDS Account)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| instance_id / db_instance_id | string | 是 | The ID of the ApsaraDB RDS instance to which the account belongs. |
| name / account_name | string | 是 | The name of the account, which must be unique for the instance. |
| password / account_password | string | 否 | The password for the account. |
| kms_encrypted_password | string | 否 | The password, encrypted using Key Management Service (KMS). |
| kms_encryption_context | map / map[string]string | 否 | The KMS encryption context used to decrypt the kms_encrypted_password. |
| description / account_description | string | 否 | The description of the account. |
| type / account_type | string | 否 | The privilege type of the account. |

### 授予数据库权限 (Grant Database Privileges)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| instance_id | string | 是 | The ID of the RDS instance where the account is located. |
| account_name | string | 是 | The name of the account. |
| privilege | string | 是 | The privilege type for the account. |
| db_names | list | 是 | A list of database names to which the privileges are granted. |

### 配置备份策略 (Configure Backup Policy)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| instance_id | string | 是 | The ID of the ApsaraDB RDS instance. |
| preferred_backup_period | string | 否 | The days of the week to perform a backup. Specify at least two days. |
| preferred_backup_time | string | 否 | The time window to perform a backup in `HH:mmZ-HH:mmZ` UTC format. |
| backup_retention_period | integer | 否 | The number of days to retain data backups. |
| enable_backup_log | boolean | 否 | Specifies whether to enable log backups. |
| log_backup_retention_period | integer | 否 | The number of days to retain log backups. |
| local_log_retention_hours | integer | 否 | The number of hours to retain log backups on the instance. |
| compress_type | string | 否 | The compression type for the backup. |
| archive_backup_retention_period | integer | 否 | The number of days to retain archived backups. |
| backup_method | string | 否 | The backup method. |

### 分配读写分离连接 (Allocate Read Write Splitting Connection)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| instance_id | string | 是 | The ID of the primary RDS instance. |
| distribution_type | string | 是 | Read weight distribution mode: Standard or Custom. |
| connection_prefix | string | 否 | Prefix of the internal connection string (lowercase letters, numbers, underscores). |
| port | integer | 否 | Internal connection port (3001–3999). Default: 3306. |
| max_delay_time | integer | 否 | Latency threshold in seconds (0–7200). Default: 30. |

### 克隆 RDS 实例 (Clone RDS Instance)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| source_db_instance_id | string | 是 | The ID of the source RDS instance. |
| db_instance_storage_type | string | 是 | The storage type of the new instance. |
| payment_type | string | 是 | The billing method of the new instance. |
| backup_id | string | 否 | The ID of the data backup file to use. |
| restore_time | string | 否 | The point in time to restore data from the source instance. |

### 供应 RDS 自定义实例 (Provision RDS Custom Instance)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| amount | int | 否 | The number of instances to create. |
| auto_pay | bool | 否 | Specifies whether to enable automatic payment. |
| auto_renew | bool | 否 | Specifies whether to enable auto-renewal. |
| period | int | 否 | The prepaid renewal period, in months or years. |
| instance_type | string | 是 | Specifies the type of the RDS Custom dedicated host instance. |
| vswitch_id | string | 是 | The ID of the vSwitch, which must be in the zone specified by ZoneId. |
| zone_id | string | 否 | The ID of the zone for the resource. |
| security_group_ids | list | 否 | A list of security group IDs. |
| data_disk | list | 否 | A data disk configuration. |

### 管理备份策略 (Manage Backup Policies)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| instance_id | string | 是 | The ID of the RDS instance. |
| cross_backup_region | string | 是 | The region for cross-region backup. |

## 代码示例

### 创建 RDS 实例和数据库 - Terraform - all

```terraform
variable "name" {
  default = "tf-example"
}

data "alicloud_db_zones" "default" {
  engine                   = "MySQL"
  engine_version           = "8.0"
  instance_charge_type     = "PostPaid"
  category                 = "HighAvailability"
  db_instance_storage_type = "cloud_essd"
}

data "alicloud_db_instance_classes" "default" {
  zone_id                  = data.alicloud_db_zones.default.zones.0.id
  engine                   = "MySQL"
  engine_version           = "8.0"
  category                 = "HighAvailability"
  db_instance_storage_type = "cloud_essd"
  instance_charge_type     = "PostPaid"
}

resource "alicloud_vpc" "default" {
  vpc_name   = var.name
  cidr_block = "172.16.0.0/16"
}

resource "alicloud_vswitch" "default" {
  vpc_id       = alicloud_vpc.default.id
  cidr_block   = "172.16.0.0/24"
  zone_id      = data.alicloud_db_zones.default.zones.0.id
  vswitch_name = var.name
}

resource "alicloud_db_instance" "default" {
  engine                   = "MySQL"
  engine_version           = "8.0"
  db_instance_storage_type = "cloud_essd"
  instance_type            = data.alicloud_db_instance_classes.default.instance_classes.0.instance_class
  instance_storage         = data.alicloud_db_instance_classes.default.instance_classes.0.storage_range.min
  vswitch_id               = alicloud_vswitch.default.id
  instance_name            = var.name
  instance_charge_type     = "Postpaid"
}

resource "alicloud_db_database" "default" {
  instance_id    = alicloud_db_instance.default.id
  data_base_name = var.name
  character_set  = "utf8"
}
```

### 创建账户并授予权限 - Terraform - all

```terraform
variable "name" {
  default = "tf_example"
}

data "alicloud_db_zones" "default" {
  engine         = "MySQL"
  engine_version = "5.6"
}

resource "alicloud_vpc" "default" {
  vpc_name   = var.name
  cidr_block = "172.16.0.0/16"
}

resource "alicloud_vswitch" "default" {
  vpc_id       = alicloud_vpc.default.id
  cidr_block   = "172.16.0.0/24"
  zone_id      = data.alicloud_db_zones.default.zones.0.id
  vswitch_name = var.name
}

resource "alicloud_db_instance" "instance" {
  engine           = "MySQL"
  engine_version   = "5.6"
  instance_type    = "rds.mysql.s1.small"
  instance_storage = "10"
  vswitch_id       = alicloud_vswitch.default.id
  instance_name    = var.name
}

resource "alicloud_db_database" "db" {
  count       = 2
  instance_id = alicloud_db_instance.instance.id
  name        = "${var.name}_${count.index}"
  description = "from terraform"
}

resource "alicloud_db_account" "account" {
  db_instance_id      = alicloud_db_instance.instance.id
  account_name        = "tfexample"
  account_password    = "Example12345"
  account_description = "from terraform"
}

resource "alicloud_db_account_privilege" "privilege" {
  instance_id  = alicloud_db_instance.instance.id
  account_name = alicloud_db_account.account.account_name
  privilege    = "ReadOnly"
  db_names     = alicloud_db_database.db.*.name
}
```

### 配置备份策略 - Terraform - all

```terraform
variable "name" {
  default = "tf-example"
}

data "alicloud_db_zones" "default" {
  engine         = "MySQL"
  engine_version = "5.6"
}

resource "alicloud_vpc" "default" {
  vpc_name   = var.name
  cidr_block = "172.16.0.0/16"
}

resource "alicloud_vswitch" "default" {
  vpc_id       = alicloud_vpc.default.id
  cidr_block   = "172.16.0.0/24"
  zone_id      = data.alicloud_db_zones.default.zones.0.id
  vswitch_name = var.name
}

resource "alicloud_db_instance" "instance" {
  engine           = "MySQL"
  engine_version   = "5.6"
  instance_type    = "rds.mysql.s1.small"
  instance_storage = "10"
  vswitch_id       = alicloud_vswitch.default.id
  instance_name    = var.name
}

resource "alicloud_db_backup_policy" "policy" {
  instance_id = alicloud_db_instance.instance.id
}
```

### 设置跨区域备份策略 - Terraform - china

```terraform
provider "alicloud" {
  region = "cn-hangzhou"
}

variable "name" {
  default = "tf-example"
}

data "alicloud_db_zones" "default" {
  engine                   = "MySQL"
  engine_version           = "8.0"
  db_instance_storage_type = "local_ssd"
  category                 = "HighAvailability"
}

data "alicloud_db_instance_classes" "default" {
  zone_id                  = data.alicloud_db_zones.default.ids.0
  engine                   = "MySQL"
  engine_version           = "8.0"
  db_instance_storage_type = "local_ssd"
  category                 = "HighAvailability"
}

data "alicloud_rds_cross_regions" "regions" {
}

resource "alicloud_vpc" "default" {
  vpc_name   = var.name
  cidr_block = "172.16.0.0/16"
}

resource "alicloud_vswitch" "default" {
  vpc_id       = alicloud_vpc.default.id
  cidr_block   = "172.16.0.0/24"
  zone_id      = data.alicloud_db_zones.default.ids.0
  vswitch_name = var.name
}

resource "alicloud_db_instance" "default" {
  engine                   = "MySQL"
  engine_version           = "8.0"
  instance_type            = data.alicloud_db_instance_classes.default.instance_classes.0.instance_class
  instance_storage         = data.alicloud_db_instance_classes.default.instance_classes.0.storage_range.min
  instance_charge_type     = "Postpaid"
  category                 = "HighAvailability"
  instance_name            = var.name
  vswitch_id               = alicloud_vswitch.default.id
  db_instance_storage_type = "local_ssd"
}

resource "alicloud_rds_instance_cross_backup_policy" "default" {
  instance_id         = alicloud_db_instance.default.id
  cross_backup_region = data.alicloud_rds_cross_regions.regions.ids.0
}
```

### 克隆 RDS 实例 - Terraform - all

```terraform
resource "alicloud_rds_clone_db_instance" "example" {
  source_db_instance_id    = alicloud_db_instance.example.id
  db_instance_storage_type = "cloud_essd"
  payment_type             = "PayAsYouGo"
  backup_id                = alicloud_rds_backup.example.backup_id
}
```

### 分配读写分离连接 - Terraform - all

```terraform
variable "name" {
  default = "tf-example"
}

data "alicloud_db_zones" "example" {
  engine         = "MySQL"
  engine_version = "5.6"
}

data "alicloud_db_instance_classes" "example" {
  zone_id        = data.alicloud_db_zones.example.ids.0
  engine         = "MySQL"
  engine_version = "5.6"
}

resource "alicloud_vpc" "example" {
  vpc_name   = var.name
  cidr_block = "172.16.0.0/16"
}

resource "alicloud_vswitch" "example" {
  vpc_id       = alicloud_vpc.example.id
  cidr_block   = "172.16.0.0/24"
  zone_id      = data.alicloud_db_zones.example.zones.0.id
  vswitch_name = var.name
}

resource "alicloud_security_group" "example" {
  name   = var.name
  vpc_id = alicloud_vpc.example.id
}

resource "alicloud_db_instance" "example" {
  engine               = "MySQL"
  engine_version       = "5.6"
  category             = "HighAvailability"
  instance_type        = data.alicloud_db_instance_classes.example.instance_classes.1.instance_class
  instance_storage     = "20"
  instance_charge_type = "Postpaid"
  instance_name        = var.name
  vswitch_id           = alicloud_vswitch.example.id
  security_ips         = ["10.168.1.12", "100.69.7.112"]
}

resource "alicloud_db_readonly_instance" "example" {
  zone_id               = alicloud_db_instance.example.zone_id
  master_db_instance_id = alicloud_db_instance.example.id
  engine_version        = alicloud_db_instance.example.engine_version
  instance_storage      = alicloud_db_instance.example.instance_storage
  instance_type         = alicloud_db_instance.example.instance_type
  instance_name         = "${var.name}readonly"
  vswitch_id            = alicloud_vswitch.example.id
}

resource "random_integer" "default" {
  min = 10000
  max = 99999
}

resource "alicloud_db_read_write_splitting_connection" "example" {
  instance_id       = alicloud_db_readonly_instance.example.master_db_instance_id
  connection_prefix = "example-con-${random_integer.default.result}"
  distribution_type = "Standard"
}
```

## 常见问题

Q: How do I authenticate Terraform with Alibaba Cloud for RDS operations?
A: Set the `ALICLOUD_ACCESS_KEY` and `ALICLOUD_SECRET_KEY` environment variables, or configure them in the Terraform provider block. Ensure the credentials have permissions for RDS, VPC, and related services.

Q: Can I manage existing RDS instances with Terraform without recreating them?
A: Yes, use `terraform import` to bring existing RDS resources under Terraform management. For example: `terraform import alicloud_db_instance.example rds-instance-id`.

Q: What regions support cross-region backup for RDS?
A: Cross-region backup availability depends on the source region. Use the `alicloud_rds_cross_regions` data source in Terraform to retrieve valid target regions programmatically.

Q: Are passwords stored in plain text in Terraform state?
A: Yes, sensitive values like passwords are stored in the Terraform state file. Use remote state with encryption (e.g., OSS backend with KMS) and avoid committing state files to version control. Consider using `kms_encrypted_password` for enhanced security.

Q: How do I handle dependencies between RDS resources (e.g., instance before database)?
A: Terraform automatically infers dependencies when you reference attributes (e.g., `instance_id = alicloud_db_instance.example.id`). Explicit `depends_on` is rarely needed for standard RDS workflows.