---
name: terraform-catalog
description: |
  This skill covers Terraform-based management of Alibaba Cloud Enterprise Governance capabilities, including Service Catalog portfolios and products, Cloud Config delivery channels, and DMS Enterprise user/authority/proxy configurations. It provides API references, parameter details, and runnable Terraform examples for provisioning and querying governance resources.
  Trigger: API, SDK, code, configure_config_delivery_channel, create_authority_template, create_proxy_access, create_service_catalog_portfolio, list_dms_user_tenants, list_launch_options, list_product_versions, programming, provision_service_catalog_product, register_dms_enterprise_user, retrieve_portfolio_info, 代码, 接口, 编程, 调用
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [管理身份与访问权限（RAM、SSO、DMS）](../../intent/terraform-manage-access/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# Terraform 企业治理 (Enterprise Governance)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 管理服务组合 (Manage Service Portfolios) | 同步 | 创建和检索服务目录产品组合信息 |
| 管理服务产品 (Manage Service Products) | 同步 | 置备产品、列出启动选项和产品版本 |
| 配置投递通道 (Configure Delivery Channels) | 同步 | 配置云配置投递通道 |
| 创建权限模板 (Create Authority Templates) | 同步 | 创建DMS企业版权限模板 |
| 创建代理访问 (Create Proxy Access) | 同步 | 创建DMS企业版代理访问 |
| 管理DMS用户 (Manage DMS Users) | 同步 | 注册DMS企业版用户和列出用户租户 |

## API 调用模式

### 认证方式
The primary authentication method is **Alibaba Cloud AccessKey-based authentication** via the Terraform provider configuration.  
- No explicit `Authorization` header is required in Terraform code; credentials are configured in the provider block or via environment variables.
- Set the environment variable `ALICLOUD_ACCESS_KEY` and `ALICLOUD_SECRET_KEY` (or use `ALIBABA_CLOUD_ACCESS_KEY_ID` and `ALIBABA_CLOUD_ACCESS_KEY_SECRET`).
- Alternatively, configure credentials directly in the Terraform `provider "alicloud"` block.

### 服务端点 (Endpoint)
APIs are accessed through region-specific endpoints managed internally by the Alibaba Cloud Terraform provider.  
- Base pattern: `https://{service}.{region}.aliyuncs.com`
- Common regions: `cn-hangzhou`, `cn-shanghai`, `cn-beijing`

### 同步调用模式
All operations in this domain use **synchronous** API calls:
- A single Terraform `apply` triggers an immediate API request to Alibaba Cloud.
- The Terraform resource/data source waits for the operation to complete before proceeding.
- No polling or async result retrieval is needed—responses are returned directly.
- Errors (e.g., invalid parameters, permission issues) are reported immediately during `terraform apply`.

## 参数参考

### 管理服务组合 (Manage Service Portfolios)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| portfolio_name | string | true | The name of the portfolio. |
| provider_name | string | true | The provider name of the portfolio. |
| description | string | false | The description of the portfolio. |

### 管理服务产品 (Manage Service Products)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| provisioned_product_name | string | true | The name of the provisioned product. |
| stack_region_id | string | true | The region ID of the Resource Orchestration Service (ROS) stack. |
| product_version_id | string | true | The ID of the product version. |
| product_id | string | true | The ID of the product. |
| portfolio_id | string | false | The ID of the portfolio. |
| tags | map[string]string | false | A mapping of tags to assign to the resource. |
| parameters | list of objects | false | The parameters for the template. |

### 配置投递通道 (Configure Delivery Channels)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| delivery_channel_target_arn | string | true | The ARN of the delivery destination. |
| delivery_channel_type | string | true | The type of the delivery channel. |
| configuration_item_change_notification | boolean | false | Specifies whether to deliver resource change logs to the destination. |
| configuration_snapshot | boolean | false | Specifies whether to deliver scheduled resource snapshots to the destination. |
| delivery_channel_condition | string | false | The rule attached to the delivery channel. |
| delivery_channel_name | string | false | The name of the delivery channel. |
| description | string | false | The description of the delivery channel. |
| non_compliant_notification | boolean | false | Specifies whether to deliver resource non-compliance events to the destination. |
| oversized_data_oss_target_arn | string | false | The ARN of the OSS bucket to which data is transferred when the data size exceeds the limit. |
| status | string | false | The status of the delivery channel. |

### 创建权限模板 (Create Authority Templates)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| authority_template_name | string | true | The name of the authority template. |
| tid | string | true | The ID of the tenant. |
| description | string | false | The description of the authority template. |

### 创建代理访问 (Create Proxy Access)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| proxy_id | string | true | The ID of the proxy. |
| user_id | string | true | The ID of the user. |

### 管理DMS用户 (Manage DMS Users)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| uid | string | true | The Alibaba Cloud unique ID (UID) of the user to add. |
| tid | string | false | The tenant ID. |
| status | string | false | The status of the DMS Enterprise user. Valid values are NORMAL and DISABLE. |
| role_names | list | false | The roles assigned to the user. |
| user_name | string | false | The nickname of the user. |
| mobile | string | false | The DingTalk number or mobile number of the user. |
| max_result_count | integer | false | The maximum number of rows that a query can return per day. |
| max_execute_count | integer | false | The maximum number of queries allowed per day. |

## 代码示例

### 创建服务目录产品组合 - Terraform - all

```terraform
provider "alicloud" {
  region = "cn-hangzhou"
}

variable "name" {
  default = "tf_example"
}
resource "alicloud_service_catalog_portfolio" "default" {
  portfolio_name = var.name
  provider_name  = var.name
}
```

### 查询产品组合信息 - Terraform - all

```terraform
data "alicloud_service_catalog_portfolios" "default" {
  ids        = ["${alicloud_service_catalog_portfolio.default.id}"]
  name_regex = alicloud_service_catalog_portfolio.default.name
}

output "alicloud_service_catalog_portfolio_example_id" {
  value = data.alicloud_service_catalog_portfolios.default.portfolios.0.id
}
```

### 置备服务目录产品 - Terraform - all

```terraform
variable "name" {
  default = "tf-testAccServiceCatalogProvisionedProduct"
}

resource "alicloud_service_catalog_provisioned_product" "default" {
  provisioned_product_name = var.name
  stack_region_id          = "cn-hangzhou"
  product_version_id       = "pv-bp1d7dxy2pcc1g"
  product_id               = "prod-bp1u3dkc282cwd"
  portfolio_id             = "port-bp119dvn27jccw"
  tags = {
    "v1" = "tf-test"
  }
  parameters {
    parameter_key   = "role_name"
    parameter_value = var.name
  }
}
```

### 配置Cloud Config投递通道到SLS - Terraform - all

```terraform
variable "name" {
  default = "tf-example-sls"
}

data "alicloud_account" "this" {}

data "alicloud_regions" "this" {
  current = true
}

resource "alicloud_log_project" "default" {
  project_name = var.name
}

resource "alicloud_log_store" "default" {
  logstore_name = var.name
  project_name  = alicloud_log_project.default.project_name
}

resource "alicloud_config_delivery" "default" {
  configuration_item_change_notification = true
  non_compliant_notification             = true
  delivery_channel_name                  = var.name
  delivery_channel_target_arn            = "acs:log:${data.alicloud_regions.this.ids.0}:${data.alicloud_account.this.id}:project/${alicloud_log_project.default.project_name}/logstore/${alicloud_log_store.default.logstore_name}"
  delivery_channel_type                  = "SLS"
  description                            = var.name
}
```

### 创建DMS权限模板 - Terraform - all

```terraform
variable "name" {
  default = "terraform-example"
}

provider "alicloud" {
  region = "cn-hangzhou"
}

data "alicloud_dms_user_tenants" "default" {
  status = "ACTIVE"
}

resource "alicloud_dms_enterprise_authority_template" "default" {
  tid                     = data.alicloud_dms_user_tenants.default.ids.0
  authority_template_name = var.name
  description             = var.name
}
```

### 注册DMS企业用户 - Terraform - all

```terraform
variable "name" {
  default = "tfexamplename"
}
resource "alicloud_ram_user" "default" {
  name         = var.name
  display_name = var.name
  mobile       = "86-18688888888"
  email        = "hello.uuu@aaa.com"
  comments     = "example"
}

resource "alicloud_dms_enterprise_user" "default" {
  uid        = alicloud_ram_user.default.id
  user_name  = var.name
  role_names = ["DBA"]
  mobile     = "86-18688888888"
}
```

### 列出DMS用户租户 - Terraform - all

```terraform
# Declare the data source
data "alicloud_dms_user_tenants" "default" {
  status = "ACTIVE"
}

output "tid" {
  value = data.alicloud_dms_user_tenants.default.ids.0
}
```

### 导入DMS代理访问资源 - Shell - all

```bash
$ terraform import alicloud_dms_enterprise_proxy_access.example <id>
```

## 常见问题

Q: How do I authenticate Terraform with Alibaba Cloud for enterprise governance resources?
A: Use the `alicloud` provider with AccessKey credentials via environment variables (`ALICLOUD_ACCESS_KEY` and `ALICLOUD_SECRET_KEY`) or configure them directly in the provider block. RAM users must have appropriate permissions for Service Catalog, Cloud Config, or DMS APIs.

Q: Can I use the same Terraform configuration across multiple regions?
A: Yes, but you must specify the correct `region` in the provider or resource blocks. Some resources (e.g., `stack_region_id` in provisioned products) require explicit region IDs matching the target service location.

Q: What delivery channel types are supported for Cloud Config?
A: Supported types include `OSS` (Object Storage Service), `MNS` (Message Notification Service), and `SLS` (Log Service). The `delivery_channel_type` must match the ARN format of the target service.

Q: Why does my DMS resource creation fail with "invalid tenant ID"?
A: Ensure the `tid` (tenant ID) comes from an active DMS enterprise tenant. Use the `alicloud_dms_user_tenants` data source with `status = "ACTIVE"` to retrieve valid tenant IDs.

Q: Are there rate limits for these Terraform-managed APIs?
A: Yes, Alibaba Cloud enforces default API rate limits per service (e.g., Service Catalog, DMS). For bulk operations, consider adding delays or using Terraform’s `-parallelism` flag to control concurrency.