---
name: terraform-oos
description: |
  This skill covers Terraform resources for Alibaba Cloud Operation Orchestration Service (OOS), enabling infrastructure-as-code management of OOS templates, applications, and executions. It supports defining automation workflows for cloud resource operations such as ECS instance management, batch configuration changes, and scheduled tasks using declarative HCL. Use this skill to create, update, and manage OOS entities via Terraform without manual console interaction.
  Trigger: API, OOS, SDK, alicloud, application, automation, code, execution, orchestration, programming, provider, resource, template, 代码, 接口, 编程, 调用
---

# Terraform 运维编排 (Operation Orchestration)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 创建 OOS 应用 (Create OOS Application) | 同步 | Creates an Operation Orchestration Service (OOS) Application resource with specified name, description, and tags. |
| 创建 OOS 执行 (Create OOS Execution) | 同步 | Launches an execution of an OOS template with provided parameters, mode, and safety settings. |
| 创建 OOS 模板 (Create OOS Template) | 同步 | Defines a reusable OOS template in JSON or YAML format for orchestrating cloud operations. |

## API 调用模式

### 认证方式
The primary authentication method is through the **Alibaba Cloud Provider configuration in Terraform**, which uses standard Alibaba Cloud credentials.

- Credentials are typically set via environment variables:
  - `ALIBABA_CLOUD_ACCESS_KEY_ID`
  - `ALIBABA_CLOUD_ACCESS_KEY_SECRET`
- The Terraform provider automatically handles authentication; no explicit headers are needed in HCL code.
- Alternative methods include RAM roles for ECS instances or shared credentials files, but environment variables are recommended for local development.

### 服务端点 (Endpoint)
OOS APIs are accessed through region-specific endpoints via the Terraform provider:

- Endpoint pattern: `https://oos.{region}.aliyuncs.com`
- Common regions: `cn-hangzhou`, `cn-shanghai`, `cn-beijing`

The Terraform provider abstracts endpoint configuration—users only need to specify the `region` in the provider block.

### 同步
All OOS Terraform resources (`alicloud_oos_application`, `alicloud_oos_execution`, `alicloud_oos_template`) use **synchronous** API calls:
1. Terraform sends a `Create*` request to the OOS service.
2. The service processes the request immediately.
3. Upon success, the resource is created and its attributes (e.g., ID, status) are returned and stored in the Terraform state.
4. No polling or async handling is required—the operation completes before Terraform proceeds.

## 参数参考

### 创建 OOS 应用 (Create OOS Application)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| application_name | string | 是 | The name of the application. |
| description | string | 否 | The description of the application. |
| resource_group_id | string | 否 | The ID of the resource group. |
| tags | map | 否 | The tags for the resource. |

### 创建 OOS 执行 (Create OOS Execution)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| template_name | string | 是 | The name of the execution template. |
| description | string | 否 | The description of the OOS execution. |
| loop_mode | string | 否 | The loop mode of the OOS execution. |
| mode | string | 否 | The mode of the OOS execution. Valid values: `Automatic` and `Debug`. The default value is `Automatic`. |
| parameters | string | 否 | The parameters that the template requires. The default value is `{}`. |
| parent_execution_id | string | 否 | The ID of the parent execution. |
| safety_check | string | 否 | The safety check mode. |
| template_version | string | 否 | The version of the execution template. |
| template_content | string | 否 | The content of the template. This parameter is not required if you use an existing template to create and run an execution. |

### 创建 OOS 模板 (Create OOS Template)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| content | string | 是 | The content of the template. The template must be in JSON or YAML format. The maximum size is 64 KB. |
| template_name | string | 是 | The name of the template. The name can be up to 200 characters long and can contain letters, digits, hyphens (-), and underscores (_). It cannot start with ALIYUN, ACS, ALIBABA, or ALICLOUD. |
| auto_delete_executions | boolean | 否 | Specifies whether to delete related executions when the template is deleted. The default value is false. |
| version_name | string | 否 | The name of the template version. |
| resource_group_id | string | 否 | The ID of the resource group to which the template belongs. |
| tags | map[string]string | 否 | A map of tags to assign to the resource. |

## 代码示例

### Create OOS Template - Terraform - all

```terraform
resource "random_integer" "default" {
  min = 10000
  max = 99999
}

resource "alicloud_oos_template" "example" {
  content       = <<EOF
  {
    "FormatVersion": "OOS-2019-06-01",
    "Description": "Update Describe instances of given status",
    "Parameters":{
      "Status":{
        "Type": "String",
        "Description": "(Required) The status of the ECS instance."
      }
    },
    "Tasks": [
      {
        "Properties" :{
          "Parameters":{
            "Status": "{{ Status }}"
          },
          "API": "DescribeInstances",
          "Service": "ECS"
        },
        "Name": "foo",
        "Action": "ACS::ExecuteApi"
      }]
  }
  EOF
  template_name = "tf-example-name-${random_integer.default.result}"
  version_name  = "example"
  tags = {
    "Created" = "TF",
    "For"     = "acceptance test"
  }
}
```

### Create OOS Execution - Terraform - all

```terraform
resource "random_integer" "default" {
  min = 10000
  max = 99999
}

resource "alicloud_oos_template" "default" {
  content       = <<EOF
  {
    "FormatVersion": "OOS-2019-06-01",
    "Description": "Updates the information of ECS instances that are in a specified state.",
    "Parameters":{
      "Status":{
        "Type": "String",
        "Description": "(Required) The status of the ECS instance."
      }
    },
    "Tasks": [
      {
        "Properties" :{
          "Parameters":{
            "Status": "{{ Status }}"
          },
          "API": "DescribeInstances",
          "Service": "ECS"
        },
        "Name": "foo",
        "Action": "ACS::ExecuteApi"
      }]
  }
  EOF
  template_name = "tf-example-name-${random_integer.default.result}"
  version_name  = "example"
  tags = {
    "Created" = "TF",
    "For"     = "Acceptance Test"
  }
}

resource "alicloud_oos_execution" "example" {
  template_name = alicloud_oos_template.default.template_name
  description   = "From Terraform Test"
  parameters    = <<EOF
	{"Status":"Running"}
  EOF
}
```

### Create OOS Application - Terraform - all

```terraform
provider "alicloud" {
  region = "cn-hangzhou"
}

variable "name" {
  default = "terraform-example"
}

resource "random_integer" "default" {
  min = 10000
  max = 99999
}

data "alicloud_resource_manager_resource_groups" "default" {}

resource "alicloud_oos_application" "default" {
  resource_group_id = data.alicloud_resource_manager_resource_groups.default.groups.0.id
  application_name  = "${var.name}-${random_integer.default.result}"
  description       = var.name
  tags = {
    Created = "TF"
  }
}
```

### Minimal OOS Template with YAML Content - Terraform - all

```terraform
resource "alicloud_oos_template" "yaml_example" {
  template_name = "tf-yaml-template"
  content = <<-EOF
    FormatVersion: OOS-2019-06-01
    Description: A simple YAML-based OOS template
    Parameters:
      InstanceId:
        Type: String
        Description: The ID of the ECS instance
    Tasks:
      - Name: stop_instance
        Action: ACS::ECS::StopInstance
        Properties:
          instanceId: "{{ InstanceId }}"
  EOF
  tags = {
    Environment = "test"
  }
}
```

## 常见问题

Q: How do I authenticate the Alibaba Cloud Terraform provider for OOS?
A: Set the `ALIBABA_CLOUD_ACCESS_KEY_ID` and `ALIBABA_CLOUD_ACCESS_KEY_SECRET` environment variables. The provider will automatically use them. Alternatively, configure credentials in the provider block or use RAM roles if running on ECS.

Q: Can I use existing OOS templates from the console in Terraform?
A: Yes. Reference an existing template by specifying its `template_name` in `alicloud_oos_execution`. You don’t need to recreate it unless you want to manage it via Terraform.

Q: What happens if an OOS execution fails during `terraform apply`?
A: Terraform treats it as a resource creation failure and rolls back the execution (if possible). The execution remains in the OOS console with a failed status, but it won’t be tracked in Terraform state.

Q: Are OOS templates versioned automatically?
A: No. You must explicitly specify `version_name` to create a new version. If omitted, the template is created without versioning. Managing versions is the user’s responsibility.

Q: Can I delete an OOS template that has active executions?
A: By default, deletion fails if executions exist. Set `auto_delete_executions = true` in the `alicloud_oos_template` resource to automatically delete associated executions upon template destruction.