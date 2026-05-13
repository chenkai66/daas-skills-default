---
name: terraform-event
description: |
  This skill covers Terraform-based management of Alibaba Cloud event management resources, including EventBridge (事件总线) for event routing and ActionTrail (操作审计) for audit logging. It enables developers to define infrastructure as code for event sources, API destinations, connections, event rules, and audit trails using the alicloud Terraform provider. Key capabilities include creating EventBridge connections with authentication (basic, API key, OAuth), defining event sources from external systems (MNS, RocketMQ, RabbitMQ), setting up event rules with JSON filter patterns and targets (MNS, FNF), and configuring ActionTrail trails to deliver logs to SLS, OSS, or MaxCompute. All operations are synchronous and use standard Alibaba Cloud credentials.
  Trigger: API, ActionTrail, SDK, alicloud, audit, code, create_api_destination, create_event_bridge_connection, create_event_rule, create_event_source, event, logging, programming, provider, resource, trail, 代码, 接口, 编程, 调用
---

# Terraform 事件管理 (Event Management)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 管理事件源 (Manage Event Sources) | 同步 | 创建API目标、连接、事件源等EventBridge资源 |
| 创建事件规则 (Create Event Rules) | 同步 | 创建EventBridge事件规则 |
| 创建 ActionTrail 跟踪 (Create ActionTrail Trail) | 同步 | 创建 ActionTrail 跟踪 |

## API 调用模式

### 认证方式
The primary authentication method is **Alibaba Cloud AccessKey credentials** configured in the Terraform provider block or via environment variables.

- Use the `alicloud` provider with `access_key` and `secret_key`, or rely on default credential chains (e.g., environment variables, instance RAM roles).
- Set credentials via environment variables:
  - `ALICLOUD_ACCESS_KEY`
  - `ALICLOUD_SECRET_KEY`
- Region can be set via `ALICLOUD_REGION` or explicitly in the provider.

### 服务端点 (Endpoint)
Terraform resources abstract direct API endpoints. However, underlying services follow regional patterns:

- EventBridge: `https://eventbridge.{region}.aliyuncs.com`
- ActionTrail: `https://actiontrail.{region}.aliyuncs.com`

Common regions include `cn-hangzhou`, `cn-shanghai`, and `cn-beijing`. The Terraform provider automatically uses the correct regional endpoint based on the configured region.

### 同步
All Terraform resources in this domain use **synchronous** execution:
1. Define the resource in HCL (HashiCorp Configuration Language).
2. Run `terraform apply`.
3. The provider sends a synchronous API request to Alibaba Cloud.
4. The operation completes before Terraform proceeds; no polling or async handling is needed in user code.

## 参数参考

### 管理事件源 (Manage Event Sources)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| connection_name | string | true | The name of the connection. |
| api_destination_name | string | true | The name of the API destination. |
| description | string | false | The description of the API destination. |
| http_api_parameters | object | true | The parameters for the API destination. |
| network_parameters | object | true | The network parameters for the connection. |
| auth_parameters | object | false | The authentication parameters for the connection. |
| event_bus_name | string | true | The name of the event bus to which the event source is attached. |
| event_source_name | string | true | The name of the event source. |
| external_source_type | string | false | The type of the external data source. Valid values: RabbitMQ, RocketMQ, and MNS. |
| external_source_config | map | false | The configuration for the external data source. |
| linked_external_source | bool | false | Specifies whether to connect to an external data source. |

### 创建事件规则 (Create Event Rules)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| event_bus_name | string | true | The name of the event bus. |
| rule_name | string | true | The name of the event rule. |
| description | string | false | The event rule's description. |
| filter_pattern | string | true | The event filter pattern in JSON format. |
| targets | list | true | The targets of the rule. |

### 创建 ActionTrail 跟踪 (Create ActionTrail Trail)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| trail_name | string | false | The name of the trail. |
| sls_project_arn | string | false | The ARN of the Log Service project to which the trail delivers logs. |
| sls_write_role_arn | string | false | The ARN of the RAM role that ActionTrail assumes to deliver events to the Log Service project. |
| oss_bucket_name | string | false | The name of the Object Storage Service (OSS) bucket to which the trail delivers logs. |
| oss_write_role_arn | string | false | The ARN of the RAM role that grants ActionTrail permissions to write to the OSS bucket. |
| max_compute_project_arn | string | false | The Alibaba Cloud Resource Name (ARN) of the MaxCompute project to which events are delivered. |
| max_compute_write_role_arn | string | false | The ARN of the Resource Access Management (RAM) role that ActionTrail assumes to deliver events to the MaxCompute project. |
| status | string | false | The status of the trail. |
| trail_region | string | false | The region of the trail. |
| data_event_trail_region | string | false | The regions where the trail tracks data events. The value is a comma-separated list of region IDs. |
| event_rw | string | false | The read/write type of the events to be delivered. |
| event_selectors | json_array | false | The configuration of the data event selector. This parameter is a JSON array that can contain a maximum of 20 elements. |
| is_organization_trail | boolean | false | Specifies whether to create a multi-account trail. |

## 代码示例

### Create EventBridge Connection with Authentication - Terraform - all

```terraform
provider "alicloud" {
  region = var.region
}

variable "region" {
  default = "cn-chengdu"
}

variable "name" {
  default = "terraform-example"
}

data "alicloud_zones" "default" {
}

resource "alicloud_vpc" "default" {
  vpc_name   = var.name
  cidr_block = "172.16.0.0/16"
}

resource "alicloud_vswitch" "default" {
  vpc_id       = alicloud_vpc.default.id
  cidr_block   = "172.16.0.0/24"
  zone_id      = data.alicloud_zones.default.zones[0].id
  vswitch_name = var.name
}

resource "alicloud_security_group" "default" {
  name   = var.name
  vpc_id = alicloud_vswitch.default.vpc_id
}

resource "alicloud_event_bridge_connection" "default" {
  connection_name = var.name
  description     = "test-connection-basic-pre"
  network_parameters {
    network_type      = "PublicNetwork"
    vpc_id            = alicloud_vpc.default.id
    vswitche_id       = alicloud_vswitch.default.id
    security_group_id = alicloud_security_group.default.id
  }
  auth_parameters {
    authorization_type = "BASIC_AUTH"
    api_key_auth_parameters {
      api_key_name  = "Token"
      api_key_value = "Token-value"
    }
    basic_auth_parameters {
      username = "admin"
      password = "admin"
    }
    oauth_parameters {
      authorization_endpoint = "http://127.0.0.1:8080"
      http_method            = "POST"
      client_parameters {
        client_id     = "ClientId"
        client_secret = "ClientSecret"
      }
      oauth_http_parameters {
        header_parameters {
          key             = "name"
          value           = "name"
          is_value_secret = "true"
        }
        body_parameters {
          key             = "name"
          value           = "name"
          is_value_secret = "true"
        }
        query_string_parameters {
          key             = "name"
          value           = "name"
          is_value_secret = "true"
        }
      }
    }
  }
}
```

### Create EventBridge API Destination - Terraform - all

```terraform
provider "alicloud" {
  region = var.region
}

variable "region" {
  default = "cn-chengdu"
}

variable "name" {
  default = "terraform-example"
}

resource "alicloud_event_bridge_connection" "default" {
  connection_name = var.name
  network_parameters {
    network_type = "PublicNetwork"
  }
}

resource "alicloud_event_bridge_api_destination" "default" {
  connection_name      = alicloud_event_bridge_connection.default.connection_name
  api_destination_name = var.name
  description          = "test-api-destination-connection"
  http_api_parameters {
    endpoint = "http://127.0.0.1:8001"
    method   = "POST"
  }
}
```

### Create Event Source from MNS Queue - Terraform - all

```terraform
variable "name" {
  default = "terraform-example"
}

resource "random_integer" "default" {
  min = 10000
  max = 99999
}

resource "alicloud_mns_queue" "default" {
  name = "${var.name}-${random_integer.default.result}"
}

resource "alicloud_event_bridge_event_bus" "default" {
  event_bus_name = "${var.name}-${random_integer.default.result}"
}

resource "alicloud_event_bridge_event_source" "default" {
  event_bus_name         = alicloud_event_bridge_event_bus.default.event_bus_name
  event_source_name      = "${var.name}-${random_integer.default.result}"
  description            = var.name
  linked_external_source = true
  external_source_type   = "MNS"
  external_source_config = {
    QueueName = alicloud_mns_queue.default.name
  }
}
```

### Create Event Rule with MNS Target - Terraform - cn-hangzhou

```terraform
provider "alicloud" {
  region = "cn-hangzhou"
}
variable "name" {
  default = "tf-example"
}

data "alicloud_account" "default" {
}

resource "alicloud_event_bridge_event_bus" "default" {
  event_bus_name = var.name
}

resource "alicloud_mns_queue" "queue1" {
  name = var.name
}

locals {
  mns_endpoint_a = format("acs:mns:cn-hangzhou:%s:queues/%s", data.alicloud_account.default.id, alicloud_mns_queue.queue1.name)
  fnf_endpoint   = format("acs:fnf:cn-hangzhou:%s:flow/$${flow}", data.alicloud_account.default.id)
}
resource "alicloud_event_bridge_rule" "example" {
  event_bus_name = alicloud_event_bridge_event_bus.default.event_bus_name
  rule_name      = var.name
  description    = "example"
  filter_pattern = "{\"source\":[\"crmabc.newsletter\"],\"type\":[\"UserSignUp\", \"UserLogin\"]}"
  targets {
    target_id = "tf-example1"
    endpoint  = local.mns_endpoint_a
    type      = "acs.mns.queue"
    param_list {
      resource_key = "queue"
      form         = "CONSTANT"
      value        = "tf-testaccEbRule"
    }
    param_list {
      resource_key = "Body"
      form         = "ORIGINAL"
    }
    param_list {
      form         = "CONSTANT"
      resource_key = "IsBase64Encode"
      value        = "true"

    }
  }
}
```

### Create ActionTrail Trail with SLS - Terraform - all

```terraform
variable "name" {
  default = "terraform-example"
}

data "alicloud_regions" "default" {
  current = true
}

data "alicloud_account" "default" {
}

resource "random_integer" "default" {
  min = 10000
  max = 99999
}

resource "alicloud_log_project" "default" {
  project_name = "${var.name}-${random_integer.default.result}"
  description  = "tf actiontrail example"
}

data "alicloud_ram_roles" "default" {
  name_regex = "AliyunServiceRoleForActionTrail"
}

resource "alicloud_actiontrail_trail" "default" {
  trail_name         = var.name
  sls_write_role_arn = data.alicloud_ram_roles.default.roles.0.arn
  sls_project_arn    = "acs:log:${data.alicloud_regions.default.regions.0.id}:${data.alicloud_account.default.id}:project/${alicloud_log_project.default.project_name}"
}
```

## 常见问题

Q: How do I authenticate the alicloud Terraform provider for event management resources?
A: Use Alibaba Cloud AccessKey ID and Secret Key via environment variables (`ALICLOUD_ACCESS_KEY`, `ALICLOUD_SECRET_KEY`) or directly in the provider block. Ensure the account has appropriate RAM permissions for EventBridge and ActionTrail.

Q: Can I deploy EventBridge resources across multiple regions using Terraform?
A: Yes, specify the `region` attribute in the provider block or use multiple provider configurations with aliases to manage resources in different regions like `cn-hangzhou` or `cn-shanghai`.

Q: What external event sources are supported by EventBridge event sources?
A: Supported external source types include MNS (Message Service), RocketMQ, and RabbitMQ. You must configure the `external_source_type` and provide corresponding `external_source_config`.

Q: How do I define complex event filtering in EventBridge rules?
A: Use the `filter_pattern` parameter with a JSON-formatted string that specifies conditions on event fields such as `source` and `type`. Example: `{"source":["myapp"],"type":["order.created"]}`.

Q: Where can ActionTrail trails deliver audit logs?
A: ActionTrail supports delivery to Alibaba Cloud Log Service (SLS), Object Storage Service (OSS), and MaxCompute. You must provide the respective ARN and a RAM role with write permissions.