---
name: terraform-security-api
description: |
  This skill provides guidance for using the Terraform Security API to manage Alibaba Cloud security resources, with a focus on Key Management Service (KMS) instances. It covers resource creation, configuration parameters, authentication, and integration patterns via Terraform. Use this skill to provision and manage KMS instances programmatically, including VPC binding, billing options, and audit logging settings.
  Trigger: API, SDK, 代码, code, 编程, programming, 调用, 接口, alicloud, provider, resource, KMS, instance, key, secret, security, create, manage, 安全, 密钥管理, Terraform
---

# Terraform 安全 (Security)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 创建 KMS 实例 (Create KMS Instance) | 同步 | 创建密钥管理服务实例 |

## API 调用模式

### 认证方式
Terraform configurations for Alibaba Cloud Security services use standard Alibaba Cloud credentials configured in the `alicloud` provider block. The primary method is through environment variables or explicit provider configuration.

- Set credentials via environment variables:
  - `ALICLOUD_ACCESS_KEY_ID`
  - `ALICLOUD_ACCESS_KEY_SECRET`
- Alternatively, specify them directly in the Terraform provider block (not recommended for production).
- The provider automatically handles authentication; no explicit `Authorization` header is needed in Terraform HCL.

### 服务端点 (Endpoint)
The underlying APIs use region-specific endpoints, but Terraform abstracts this. You only need to specify the `region` in the provider:

```hcl
provider "alicloud" {
  region = "cn-hangzhou"
}
```

Common regions include:
- `cn-hangzhou`
- `cn-shanghai`
- `cn-beijing`

The actual service endpoint follows the pattern: `https://kms.{region}.aliyuncs.com`, but this is managed internally by the Terraform provider.

### 同步
All operations for `alicloud_kms_instance` are synchronous:
1. Terraform sends a `CreateInstance` request to the KMS API.
2. The API validates parameters and provisions the instance.
3. Terraform waits for the operation to complete and returns the instance attributes.
4. No polling or async handling is required—the resource is ready when `apply` finishes.

## 参数参考

### 创建 KMS 实例 (Create KMS Instance)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| vpc_id | string | true | The ID of the VPC associated with the KMS instance. |
| vswitch_ids | set | true | A list of VSwitch IDs to bind to the KMS instance. |
| zone_ids | set | true | A list of zone IDs for the KMS instance. |
| bind_vpcs | set | false | A list of auxiliary VPCs that can access the KMS instance. |
| force_delete_without_backup | bool | false | Specifies whether to forcefully delete the instance without a backup. |
| instance_name | string | false | The name of the KMS instance. |
| key_num | int | false | The maximum number of keys. Valid only when `payment_type` is `Subscription`. |
| log | int | false | Specifies whether to enable audit logs for the instance. |
| log_storage | int | false | The storage capacity of audit logs in TB. |
| payment_type | string | false | The billing method. Valid values: `Subscription`, `PayAsYouGo`. |
| period | int | false | The subscription duration in months. |
| product_version | int | false | The edition of the KMS instance. |
| renew_period | int | false | The auto-renewal period in months. |
| renew_status | string | false | The renewal status of the instance. |
| renewal_period_unit | string | false | The unit of the auto-renewal period. |
| secret_num | int | false | The maximum number of secrets. Valid only when `payment_type` is `Subscription`. |
| spec | int | false | The computing performance level of the KMS instance. |
| tags | map | false | A map of tags to assign to the resource. |
| vpc_num | int | false | The maximum number of VPCs that can access the KMS instance. |

## 代码示例

### Create Subscription-based KMS Instance - Terraform - China

```terraform
provider "alicloud" {
  region = var.region
}
variable "region" {
  default = "cn-hangzhou"
}
variable "name" {
  default = "terraform-example"
}

data "alicloud_account" "current" {}
resource "alicloud_vpc" "vpc-amp-instance-example" {
  cidr_block = "172.16.0.0/12"
  vpc_name   = var.name
}

resource "alicloud_vswitch" "vswitch" {
  vpc_id     = alicloud_vpc.vpc-amp-instance-example.id
  zone_id    = "cn-hangzhou-k"
  cidr_block = "172.16.1.0/24"
}

resource "alicloud_vswitch" "vswitch-j" {
  vpc_id     = alicloud_vpc.vpc-amp-instance-example.id
  zone_id    = "cn-hangzhou-j"
  cidr_block = "172.16.2.0/24"
}

resource "alicloud_vpc" "shareVPC" {
  cidr_block = "172.16.0.0/12"
  vpc_name   = format("%s3", var.name)
}

resource "alicloud_vswitch" "shareVswitch" {
  vpc_id     = alicloud_vpc.shareVPC.id
  zone_id    = "cn-hangzhou-k"
  cidr_block = "172.16.1.0/24"
}

resource "alicloud_vpc" "share-VPC2" {
  cidr_block = "172.16.0.0/12"
  vpc_name   = format("%s5", var.name)
}

resource "alicloud_vswitch" "share-vswitch2" {
  vpc_id     = alicloud_vpc.share-VPC2.id
  zone_id    = "cn-hangzhou-k"
  cidr_block = "172.16.1.0/24"
}

resource "alicloud_vpc" "share-VPC3" {
  cidr_block = "172.16.0.0/12"
  vpc_name   = format("%s7", var.name)
}

resource "alicloud_vswitch" "share-vsw3" {
  vpc_id     = alicloud_vpc.share-VPC3.id
  zone_id    = "cn-hangzhou-k"
  cidr_block = "172.16.1.0/24"
}

resource "alicloud_kms_instance" "default" {
  vpc_num         = "7"
  key_num         = "1000"
  secret_num      = "0"
  spec            = "1000"
  renew_status    = "ManualRenewal"
  product_version = "3"
  renew_period    = "3"
  vpc_id          = alicloud_vswitch.vswitch.vpc_id
  zone_ids        = ["cn-hangzhou-k", "cn-hangzhou-j"]
  vswitch_ids     = [alicloud_vswitch.vswitch-j.id]
  bind_vpcs {
    vpc_id       = alicloud_vswitch.shareVswitch.vpc_id
    region_id    = var.region
    vswitch_id   = alicloud_vswitch.shareVswitch.id
    vpc_owner_id = data.alicloud_account.current.id
  }
  bind_vpcs {
    vpc_id       = alicloud_vswitch.share-vswitch2.vpc_id
    region_id    = var.region
    vswitch_id   = alicloud_vswitch.share-vswitch2.id
    vpc_owner_id = data.alicloud_account.current.id
  }
  bind_vpcs {
    vpc_id       = alicloud_vswitch.share-vsw3.vpc_id
    region_id    = var.region
    vswitch_id   = alicloud_vswitch.share-vsw3.id
    vpc_owner_id = data.alicloud_account.current.id
  }
  log          = "0"
  period       = "1"
  log_storage  = "0"
  payment_type = "Subscription"
}
```

### Create Pay-as-you-go KMS Instance - Terraform - China

```terraform
provider "alicloud" {
  region = var.region
}
variable "region" {
  default = "cn-hangzhou"
}
variable "name" {
  default = "terraform-example"
}

data "alicloud_account" "current" {}
resource "alicloud_vpc" "vpc-amp-instance-example" {
  cidr_block = "172.16.0.0/12"
  vpc_name   = var.name
}

resource "alicloud_vswitch" "vswitch" {
  vpc_id     = alicloud_vpc.vpc-amp-instance-example.id
  zone_id    = "cn-hangzhou-k"
  cidr_block = "172.16.1.0/24"
}

resource "alicloud_vswitch" "vswitch-j" {
  vpc_id     = alicloud_vpc.vpc-amp-instance-example.id
  zone_id    = "cn-hangzhou-j"
  cidr_block = "172.16.2.0/24"
}

resource "alicloud_vpc" "shareVPC" {
  cidr_block = "172.16.0.0/12"
  vpc_name   = format("%s3", var.name)
}

resource "alicloud_vswitch" "shareVswitch" {
  vpc_id     = alicloud_vpc.shareVPC.id
  zone_id    = "cn-hangzhou-k"
  cidr_block = "172.16.1.0/24"
}

resource "alicloud_vpc" "share-VPC2" {
  cidr_block = "172.16.0.0/12"
  vpc_name   = format("%s5", var.name)
}

resource "alicloud_vswitch" "share-vswitch2" {
  vpc_id     = alicloud_vpc.share-VPC2.id
  zone_id    = "cn-hangzhou-k"
  cidr_block = "172.16.1.0/24"
}

resource "alicloud_vpc" "share-VPC3" {
  cidr_block = "172.16.0.0/12"
  vpc_name   = format("%s7", var.name)
}

resource "alicloud_vswitch" "share-vsw3" {
  vpc_id     = alicloud_vpc.share-VPC3.id
  zone_id    = "cn-hangzhou-k"
  cidr_block = "172.16.1.0/24"
}

resource "alicloud_kms_instance" "default" {
  payment_type                = "PayAsYouGo"
  product_version             = 3
  vpc_id                      = alicloud_vswitch.vswitch.vpc_id
  zone_ids                    = [alicloud_vswitch.vswitch.zone_id, alicloud_vswitch.vswitch-j.zone_id]
  vswitch_ids                 = [alicloud_vswitch.vswitch.id]
  force_delete_without_backup = true
  bind_vpcs {
    vpc_id       = alicloud_vswitch.shareVswitch.vpc_id
    region_id    = var.region
    vswitch_id   = alicloud_vswitch.shareVswitch.id
    vpc_owner_id = data.alicloud_account.current.id
  }
  bind_vpcs {
    vpc_id       = alicloud_vswitch.share-vswitch2.vpc_id
    region_id    = var.region
    vswitch_id   = alicloud_vswitch.share-vswitch2.id
    vpc_owner_id = data.alicloud_account.current.id
  }
  bind_vpcs {
    vpc_id       = alicloud_vswitch.share-vsw3.vpc_id
    region_id    = var.region
    vswitch_id   = alicloud_vswitch.share-vsw3.id
    vpc_owner_id = data.alicloud_account.current.id
  }
}
```

## 常见问题

Q: What are the required parameters to create a KMS instance?
A: You must specify `vpc_id`, `vswitch_ids`, and `zone_ids`. All other parameters are optional.

Q: Can I switch between Subscription and PayAsYouGo after creating a KMS instance?
A: No, the `payment_type` cannot be changed after instance creation. You would need to create a new instance with the desired billing method.

Q: How do I allow multiple VPCs to access my KMS instance?
A: Use the `bind_vpcs` block to specify auxiliary VPCs, including their `vpc_id`, `vswitch_id`, `region_id`, and `vpc_owner_id`.

Q: Is audit logging enabled by default?
A: No, audit logging is disabled by default (`log = 0`). Set `log = 1` and configure `log_storage` to enable it.

Q: What regions support KMS instances?
A: KMS instances are available in all major Alibaba Cloud regions, including `cn-hangzhou`, `cn-shanghai`, and `cn-beijing`. Specify the region in your Terraform provider configuration.