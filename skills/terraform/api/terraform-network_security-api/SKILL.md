---
name: terraform-network_security-api
description: |
  This skill covers Terraform resources for Alibaba Cloud Network Security services, including Cloud Firewall control policies and PrivateZone DNS management. It enables infrastructure-as-code provisioning of firewall rules, policy ordering, PrivateZone endpoints, forwarding rules, VPC attachments, zone authorizations, and CDN domain configurations. All operations are synchronous and use standard Alibaba Cloud authentication.
  Trigger: API, PrivateZone, SDK, alicloud, attachment, authorization, code, configure, configure_cdn_domain, control policy, create, delete, deploy, endpoint, firewall, manage, order, programming, provider, provision, record, resource, rule, update, zone, 代码, 接口, 编程, 调用
---

# Terraform 网络安全 (Network Security)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 创建防火墙控制策略 (Create Firewall Control Policy) | 同步 | Provides a Cloud Firewall control policy resource for managing network traffic access control policies. |
| 管理防火墙策略顺序 (Manage Firewall Policy Order) | 同步 | Provides a Cloud Firewall Control Policy Order resource for managing access control policies in Alibaba Cloud. |
| 配置 PrivateZone 端点 (Configure PrivateZone Endpoint) | 同步 | Provides a PrivateZone Endpoint resource for configuring DNS resolution within a VPC. |
| 配置转发规则 (Configure Forwarding Rule) | 同步 | Provides a Private Zone rule resource for configuring forwarding rules in Alibaba Cloud. |
| 将转发规则附加到 VPC (Attach Forwarding Rule to VPCs) | 同步 | Attaches a forwarding rule to one or more Virtual Private Clouds (VPCs). |
| 授权 VPC 访问 (Authorize VPC Access) | 同步 | Manages a Private Zone user VPC authorization using Terraform. |
| 创建私有区域 (Create Private Zone) | 同步 | Provides a Private Zone resource for Terraform, including configuration examples and attribute references. |
| 将 VPC 绑定到私有区域 (Bind VPC to Private Zone) | 同步 | Binds one or more Virtual Private Clouds (VPCs) to an Alibaba Cloud Private Zone using the Terraform provider. |
| 获取 PrivateZone 规则 (Get PrivateZone Rules) | 同步 | Retrieves a list of PrivateZone rules using a Terraform data source. |
| 获取私有区域记录 (Get Private Zone Records) | 同步 | Retrieves a list of Private Zone records using a Terraform data source. |
| 配置CDN域名 (Configure CDN Domains) | 同步 | Provides a CDN Domain Config resource for configuring domain settings in Alibaba Cloud. |

## API 调用模式

### 认证方式
The primary authentication method is through Alibaba Cloud credentials configured in the Terraform provider. Use the standard environment variables:
- `ALICLOUD_ACCESS_KEY` for the Access Key ID
- `ALICLOUD_SECRET_KEY` for the Access Key Secret

These credentials should be set in your environment or Terraform configuration. The provider automatically uses these for authentication without requiring explicit headers in resource definitions.

### 服务端点 (Endpoint)
APIs use region-specific endpoints following the pattern: `https://{product}.{region}.aliyuncs.com`

Common regions include:
- cn-hangzhou
- cn-shanghai  
- cn-beijing

However, since this skill uses Terraform resources, endpoint configuration is handled automatically by the Alibaba Cloud Terraform provider based on the configured region.

### 同步调用模式
All network security operations in this domain follow a synchronous pattern:
1. Define the resource or data source in your Terraform configuration
2. Run `terraform apply` to create/update resources or `terraform plan` to preview changes
3. The provider makes direct API calls to Alibaba Cloud and waits for completion
4. Resources are created/updated immediately with no polling required
5. For data sources, query results are returned directly in the same request

No asynchronous operations, streaming, or WebSocket patterns are used in this domain.

## 参数参考

### 创建防火墙控制策略 (Create Firewall Control Policy)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| direction | string | true | The direction of the traffic to which the access control policy applies. |
| description | string | true | The description of the access control policy. |
| acl_action | string | true | The action that Cloud Firewall performs on the traffic. |
| source | string | true | The source address in the access control policy. |
| source_type | string | true | The type of the source address in the access control policy. |
| destination | string | true | The destination address in the access control policy. |
| destination_type | string | true | The type of the destination address in the access control policy. |
| proto | string | true | The protocol type supported by the access control policy. |
| application_name | string | false | The application type supported by the access control policy. |

### 配置 PrivateZone 端点 (Configure PrivateZone Endpoint)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| endpoint_name | string | true | The name of the resource. |
| ip_configs | list | true | The IP configurations. At least 2 and up to 6 IP configurations are required for high availability. |
| security_group_id | string | true | The ID of the security group. |
| vpc_id | string | true | The ID of the VPC. |
| vpc_region_id | string | true | The region ID of the VPC. |

### 配置转发规则 (Configure Forwarding Rule)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| endpoint_id | string | true | The ID of the endpoint associated with the rule. |
| rule_name | string | true | The name of the rule. |
| type | string | false | The type of the rule. Valid value: OUTBOUND. |
| zone_name | string | true | The name of the forwarding zone. |
| forward_ips | object | true | Specifies the forwarding target. |

### 创建私有区域 (Create Private Zone)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| zone_name | string | true | The name of the private zone. |
| is_ptr | boolean | false | Indicates whether the Private Zone is a reverse lookup PTR zone. |
| lang | string | false | The language. Valid values: 'zh', 'en', and 'jp'. |
| resource_group_id | string | false | The ID of the resource group that the PrivateZone belongs to. |
| sync_status | string | false | Specifies the status of the host synchronization task. Valid values: 'ON' and 'OFF'. |
| user_info | object | false | Specifies the user information for the host synchronization task. |
| tags | map | false | The tags to assign to the PrivateZone. |

### 配置CDN域名 (Configure CDN Domains)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| domain_name | string | true | The name of the accelerated domain. |
| function_name | string | true | The name of the configuration function. |
| function_args | object | true | The arguments for the function. |

## 代码示例

### 创建防火墙控制策略 - terraform - all

```terraform
variable "name" {
  default = "terraform-example"
}

resource "alicloud_cloud_firewall_control_policy" "default" {
  direction        = "in"
  application_name = "ANY"
  description      = var.name
  acl_action       = "accept"
  source           = "127.0.0.1/32"
  source_type      = "net"
  destination      = "127.0.0.2/32"
  destination_type = "net"
  proto            = "ANY"
}
```

### 配置 PrivateZone 端点 - terraform - all

```terraform
variable "name" {
  default = "example_name"
}

data "alicloud_pvtz_resolver_zones" "default" {
  status = "NORMAL"
}

data "alicloud_regions" "default" {
  current = true
}

resource "alicloud_vpc" "default" {
  vpc_name   = var.name
  cidr_block = "172.16.0.0/12"
}

resource "alicloud_vswitch" "default" {
  count      = 2
  vpc_id     = alicloud_vpc.default.id
  cidr_block = cidrsubnet(alicloud_vpc.default.cidr_block, 8, count.index)
  zone_id    = data.alicloud_pvtz_resolver_zones.default.zones[count.index].zone_id
}

resource "alicloud_security_group" "default" {
  vpc_id = alicloud_vpc.default.id
  name   = var.name
}

resource "alicloud_pvtz_endpoint" "default" {
  endpoint_name     = var.name
  security_group_id = alicloud_security_group.default.id
  vpc_id            = alicloud_vpc.default.id
  vpc_region_id     = data.alicloud_regions.default.regions.0.id
  ip_configs {
    zone_id    = alicloud_vswitch.default[0].zone_id
    cidr_block = alicloud_vswitch.default[0].cidr_block
    vswitch_id = alicloud_vswitch.default[0].id
  }
  ip_configs {
    zone_id    = alicloud_vswitch.default[1].zone_id
    cidr_block = alicloud_vswitch.default[1].cidr_block
    vswitch_id = alicloud_vswitch.default[1].id
  }
}
```

### 配置转发规则并附加到 VPC - terraform - all

```terraform
variable "name" {
  default = "example_value"
}

resource "random_integer" "default" {
  min = 10000
  max = 99999
}

data "alicloud_pvtz_resolver_zones" "default" {
  status = "NORMAL"
}

data "alicloud_regions" "default" {
  current = true
}

resource "alicloud_vpc" "default" {
  count      = 3
  vpc_name   = var.name
  cidr_block = "172.16.0.0/12"
}

resource "alicloud_vswitch" "default" {
  count      = 2
  vpc_id     = alicloud_vpc.default[2].id
  cidr_block = cidrsubnet(alicloud_vpc.default[2].cidr_block, 8, count.index)
  zone_id    = data.alicloud_pvtz_resolver_zones.default.zones[count.index].zone_id
}

resource "alicloud_security_group" "default" {
  vpc_id = alicloud_vpc.default[2].id
  name   = var.name
}

resource "alicloud_pvtz_endpoint" "default" {
  endpoint_name     = "${var.name}-${random_integer.default.result}"
  security_group_id = alicloud_security_group.default.id
  vpc_id            = alicloud_vpc.default[2].id
  vpc_region_id     = data.alicloud_regions.default.regions.0.id
  ip_configs {
    zone_id    = alicloud_vswitch.default[0].zone_id
    cidr_block = alicloud_vswitch.default[0].cidr_block
    vswitch_id = alicloud_vswitch.default[0].id
  }
  ip_configs {
    zone_id    = alicloud_vswitch.default[1].zone_id
    cidr_block = alicloud_vswitch.default[1].cidr_block
    vswitch_id = alicloud_vswitch.default[1].id
  }
}

resource "alicloud_pvtz_rule" "default" {
  endpoint_id = alicloud_pvtz_endpoint.default.id
  rule_name   = "${var.name}-${random_integer.default.result}"
  type        = "OUTBOUND"
  zone_name   = var.name
  forward_ips {
    ip   = "114.114.114.114"
    port = 8080
  }
}

resource "alicloud_pvtz_rule_attachment" "default" {
  rule_id = alicloud_pvtz_rule.default.id
  vpcs {
    region_id = data.alicloud_regions.default.regions.0.id
    vpc_id    = alicloud_vpc.default[0].id
  }
  vpcs {
    region_id = data.alicloud_regions.default.regions.0.id
    vpc_id    = alicloud_vpc.default[1].id
  }
}
```

### 创建私有区域并绑定 VPC - terraform - all

```terraform
resource "alicloud_pvtz_zone" "zone" {
  zone_name = "foo.example.com"
}

resource "alicloud_vpc" "first" {
  vpc_name   = "the-first-vpc"
  cidr_block = "172.16.0.0/12"
}
resource "alicloud_vpc" "second" {
  vpc_name   = "the-second-vpc"
  cidr_block = "172.16.0.0/16"
}

resource "alicloud_pvtz_zone_attachment" "zone-attachment" {
  zone_id = alicloud_pvtz_zone.zone.id
  vpcs {
    vpc_id = alicloud_vpc.first.id
  }
  vpcs {
    vpc_id = alicloud_vpc.second.id
  }
}
```

### 配置CDN域名 - terraform - all

```terraform
resource "random_integer" "default" {
  min = 10000
  max = 99999
}

# Create a new Domain config.
resource "alicloud_cdn_domain_new" "domain" {
  domain_name = "mycdndomain-${random_integer.default.result}.alicloud-provider.cn"
  cdn_type    = "web"
  scope       = "overseas"
  sources {
    content  = "1.1.1.1"
    type     = "ipaddr"
    priority = "20"
    port     = 80
    weight   = "15"
  }
}

resource "alicloud_cdn_domain_config" "config" {
  domain_name   = alicloud_cdn_domain_new.domain.domain_name
  function_name = "ip_allow_list_set"
  function_args {
    arg_name  = "ip_list"
    arg_value = "110.110.110.110"
  }
}
```

### 获取 PrivateZone 规则 - terraform - all

```terraform
data "alicloud_pvtz_rules" "ids" {}

output "pvtz_rule_id_1" {
  value = data.alicloud_pvtz_rules.ids.rules.0.id
}

data "alicloud_pvtz_rules" "nameRegex" {
  name_regex = "^my-Rule"
}

output "pvtz_rule_id_2" {
  value = data.alicloud_pvtz_rules.nameRegex.rules.0.id
}
```

## 常见问题

Q: How do I authenticate Terraform with Alibaba Cloud for network security resources?
A: Set the environment variables ALICLOUD_ACCESS_KEY and ALICLOUD_SECRET_KEY with your Alibaba Cloud credentials, or configure them directly in your Terraform provider block. The provider handles authentication automatically for all network security resources.

Q: What regions are supported for PrivateZone and Cloud Firewall resources?
A: These services are available in all major Alibaba Cloud regions including cn-hangzhou, cn-shanghai, and cn-beijing. The specific available regions can be found in the Alibaba Cloud console or by using the alicloud_regions data source in Terraform.

Q: Do I need to manage asynchronous operations when creating firewall policies or PrivateZone resources?
A: No, all operations in this domain are synchronous. The Terraform provider waits for each operation to complete before proceeding, so you don't need to implement polling or status checking logic.

Q: How many IP configurations are required for a PrivateZone endpoint?
A: You must configure at least 2 and can configure up to 6 IP configurations for high availability when creating a PrivateZone endpoint. Each configuration requires a zone_id, cidr_block, and vswitch_id.

Q: Can I attach PrivateZone forwarding rules to VPCs in different regions?
A: Yes, you can attach forwarding rules to VPCs in different regions by specifying the region_id for each VPC in the vpcs block of the alicloud_pvtz_rule_attachment resource.