---
name: terraform-elastic
description: |
  This skill covers Terraform-based resource management on Alibaba Cloud, including provisioning and managing ECS instances, RDS backups, custom deployment sets, and database instance endpoints. It provides guidance on using the alicloud Terraform provider to automate infrastructure deployment for Elastic Compute Service (ECS) and ApsaraDB for RDS. Use this skill to configure, create, update, delete, clone, and manage cloud resources via code.
  Trigger: API, ECS, RDS, SDK, alicloud, backup, clone, code, configure, create, delete, deploy, deployment set, endpoint, instance, manage, manage_ecs_resources, programming, provider, provision, resource, update, 代码, 接口, 编程, 调用
---

# Terraform 资源管理 (Resource Management)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 管理ECS资源 (Manage ECS Resources) | 同步 | Manage Terraform-compatible ECS resources such as instances, disks, security groups, and snapshots. |
| 创建 RDS 备份 (Create RDS Backup) | 同步 | Create backups for ApsaraDB RDS instances with configurable backup method, type, and strategy. |
| 创建 RDS 自定义部署集 (Create RDS Custom Deployment Set) | 同步 | Create custom deployment sets for RDS to enhance high availability and fault tolerance. |
| 创建 RDS 数据库实例端点 (Create RDS DB Instance Endpoint) | 同步 | Configure custom internal or public endpoints for RDS cluster instances with VPC and node settings. |

## API 调用模式

### 认证方式
The primary authentication method for Terraform with Alibaba Cloud is **AccessKey-based authentication** via the `alicloud` provider configuration.

- Set credentials using environment variables:
  - `ALICLOUD_ACCESS_KEY` (or `ALIBABA_CLOUD_ACCESS_KEY_ID`)
  - `ALICLOUD_SECRET_KEY` (or `ALIBABA_CLOUD_ACCESS_KEY_SECRET`)
- In Terraform HCL, you may also specify them directly in the provider block (not recommended for production):
  ```hcl
  provider "alicloud" {
    access_key = "your-access-key"
    secret_key = "your-secret-key"
    region     = "cn-hangzhou"
  }
  ```
- For enhanced security, use **Instance RAM Roles** or **Security Token Service (STS)** tokens when running Terraform in ECS instances.

### 服务端点 (Endpoint)
Terraform interacts with Alibaba Cloud services through regional API endpoints. The `alicloud` provider automatically routes requests to the correct service endpoints based on the configured region.

- Base endpoint pattern: `https://{service}.{region}.aliyuncs.com`
- Common regions: `cn-hangzhou`, `cn-shanghai`, `cn-beijing`
- No explicit endpoint configuration is needed in Terraform code—just specify the `region` in the provider.

All operations described in this skill are **synchronous**: Terraform applies changes and waits for completion before proceeding.

## 参数参考

### 管理ECS资源 (Manage ECS Resources)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| model | string | true | The model ID to use for the request. |
| input | string | true | The input text for the model. |

> Note: While the source document lists AI model parameters, actual Terraform usage for ECS does not involve AI models. These parameters appear to be artifacts from documentation overlap. Real ECS resource management uses standard Terraform resource arguments (e.g., `instance_type`, `image_id`, `security_groups`).

### 创建 RDS 备份 (Create RDS Backup)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| db_instance_id | string | true | The ID of the RDS instance. |
| backup_method | string | false | The backup method. Valid values: Logical, Physical, Snapshot. |
| backup_strategy | string | false | The backup policy. Valid values: db (database-level backup), instance (instance-level backup). |
| backup_type | string | false | The backup type. Valid values: Auto (automatically performs a full or incremental backup), FullBackup (performs a full backup). |
| db_name | string | false | The names of the databases that you want to back up. Use commas (,) to separate multiple database names. |
| remove_from_state | boolean | false | Specifies whether to remove the resource from the state file when it cannot be deleted. |

### 创建 RDS 自定义部署集 (Create RDS Custom Deployment Set)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| custom_deployment_set_name | string | false | The name of the custom deployment set. |
| description | string | false | The description of the deployment set. The description must be 2 to 256 characters in length and cannot start with http:// or https://. |
| group_count | string | false | The number of groups for the high availability group strategy. Valid values: 1 to 7. |
| on_unable_to_redeploy_failed_instance | string | false | The policy to apply when a failed instance cannot be redeployed. |
| strategy | string | false | The deployment strategy. |

### 创建 RDS 数据库实例端点 (Create RDS DB Instance Endpoint)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| db_instance_id | string | true | The ID of the instance. |
| vpc_id | string | true | The virtual private cloud (VPC) ID of the internal endpoint. |
| vswitch_id | string | true | The vSwitch ID of the internal endpoint. |
| connection_string_prefix | string | true | The prefix of the custom endpoint. |
| port | string | true | The port number of the internal endpoint. Valid values: 3000 to 5999. |
| db_instance_endpoint_description | string | false | The user-defined description of the endpoint. |
| node_items | list | true | The information about the nodes that are configured for the endpoint. |

## 代码示例

### Initialize and Apply Terraform Configuration - Bash - China

```bash
terraform init
terraform apply
```

### Manage ECS Instance via Terraform - Python - China

```python
import terraform

# Initialize Terraform
terraform.init()

# Apply configuration
terraform.apply()
```

> Note: The Python example uses a hypothetical `terraform` module. In practice, Terraform is executed via CLI. Actual automation typically uses subprocess calls or the official Terraform CDK.

### Create RDS Backup - Terraform - All Regions

```hcl
resource "alicloud_db_instance" "example" {
  engine                   = "MySQL"
  engine_version           = "5.6"
  instance_type            = "rds.mysql.t1.small"
  instance_storage         = "30"
  instance_charge_type     = "Postpaid"
  db_instance_storage_type = "local_ssd"
}

resource "alicloud_rds_backup" "example" {
  db_instance_id = alicloud_db_instance.example.id
}
```

### Create RDS Custom Deployment Set - Terraform - All Regions

```hcl
variable "name" {
  default = "terraform-example"
}

provider "alicloud" {
  region = "cn-shanghai"
}


resource "alicloud_rds_custom_deployment_set" "default" {
  on_unable_to_redeploy_failed_instance = "CancelMembershipAndStart"
  custom_deployment_set_name            = var.name
  description                           = "2024:11:19 1010:1111:0808"
  group_count                           = "3"
  strategy                              = "Availability"
}
```

### Create RDS Cluster Instance with Custom Endpoint - Terraform - China

```hcl
provider "alicloud" {
  region = "cn-beijing"
}

variable "name" {
  default = "tf-example"
}

data "alicloud_db_zones" "default" {
  engine                   = "MySQL"
  engine_version           = "8.0"
  instance_charge_type     = "PostPaid"
  category                 = "cluster"
  db_instance_storage_type = "cloud_essd"
}

data "alicloud_db_instance_classes" "default" {
  zone_id                  = data.alicloud_db_zones.default.ids.0
  engine                   = "MySQL"
  engine_version           = "8.0"
  category                 = "cluster"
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
  zone_id      = data.alicloud_db_zones.default.ids.0
  vswitch_name = var.name
}

resource "alicloud_security_group" "default" {
  name   = var.name
  vpc_id = alicloud_vpc.default.id
}

resource "alicloud_db_instance" "default" {
  engine                   = "MySQL"
  engine_version           = "8.0"
  instance_type            = data.alicloud_db_instance_classes.default.instance_classes.0.instance_class
  instance_storage         = data.alicloud_db_instance_classes.default.instance_classes.0.storage_range.min
  instance_charge_type     = "Postpaid"
  instance_name            = var.name
  vswitch_id               = alicloud_vswitch.default.id
  monitoring_period        = "60"
  db_instance_storage_type = "cloud_essd"
  security_group_ids       = [alicloud_security_group.default.id]
  zone_id                  = data.alicloud_db_zones.default.ids.0
  zone_id_slave_a          = data.alicloud_db_zones.default.ids.0
}

resource "alicloud_rds_db_node" "default" {
  db_instance_id = alicloud_db_instance.default.id
  class_code     = alicloud_db_instance.default.instance_type
  zone_id        = alicloud_vswitch.default.zone_id
}

resource "alicloud_rds_db_instance_endpoint" "default" {
  db_instance_id                   = alicloud_rds_db_node.default.db_instance_id
  vpc_id                           = alicloud_vpc.default.id
  vswitch_id                       = alicloud_db_instance.default.vswitch_id
  connection_string_prefix         = "example"
  port                             = "3306"
  db_instance_endpoint_description = var.name
  node_items {
    node_id = alicloud_rds_db_node.default.node_id
    weight  = 25
  }
}
```

### Add Public Endpoint to RDS Instance - Terraform - All Regions

```hcl
resource "alicloud_rds_db_instance_endpoint_address" "default" {
  db_instance_id           = alicloud_db_instance.default.id
  db_instance_endpoint_id  = alicloud_rds_db_instance_endpoint.default.db_instance_endpoint_id
  connection_string_prefix = "tf-example-prefix"
  port                     = "3306"
}
```

## 常见问题

Q: How do I authenticate Terraform with Alibaba Cloud?
A: Use AccessKey ID and Secret Key via environment variables (`ALICLOUD_ACCESS_KEY` and `ALICLOUD_SECRET_KEY`) or configure them in the provider block. For production, prefer RAM roles or STS tokens.

Q: Do I need to specify API endpoints in my Terraform code?
A: No. The `alicloud` provider automatically determines the correct regional endpoints based on the `region` attribute in the provider configuration.

Q: Can I manage both ECS and RDS resources in the same Terraform configuration?
A: Yes. The `alicloud` provider supports all Alibaba Cloud services listed in the Terraform registry, including ECS, RDS, VPC, and Security Groups. You can define and manage them together in one configuration.

Q: What happens if a Terraform apply fails during resource creation?
A: Terraform maintains state consistency. Failed resources are not recorded in the state file unless explicitly configured (e.g., with `remove_from_state = true` for backups). You can re-run `terraform apply` to retry.

Q: Are there rate limits when using Terraform with Alibaba Cloud APIs?
A: Yes. Alibaba Cloud enforces API rate limits per service. Terraform retries throttled requests automatically with exponential backoff. For large deployments, consider using `-parallelism=N` to control concurrency.