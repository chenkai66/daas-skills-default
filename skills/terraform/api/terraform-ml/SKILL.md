---
name: terraform-ml
description: |
  This skill covers Terraform-based provisioning of Alibaba Cloud Machine Learning (PAI) resources, including creating experiments, datasets, and PAI-EAS model services. It provides configuration examples, parameter references, and best practices for infrastructure-as-code management of PAI workspaces. Use this skill to automate setup of machine learning environments using Terraform.
  Trigger: API, SDK, code, create_dataset, create_experiment, programming, provision_pai_service, 代码, 接口, 编程, 调用, PAI, Terraform, machine learning, ML, experiment, dataset, model service, EAS, workspace, AI, 机器学习, 模型服务, 数据集, 实验, 工作区
---

# Terraform 机器学习 (Machine Learning)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 创建实验 (Create Experiments) | 同步 | Creates a PAI Workspace Experiment resource with specified artifact URI and accessibility. |
| 创建数据集 (Create Datasets) | 同步 | Creates a PAI Workspace Dataset from OSS or NAS sources with configurable data type and properties. |
| 置备PAI服务 (Provision PAI Services) | 同步 | Provisions a PAI-EAS (Elastic Algorithm Service) model service instance with custom service configuration. |

## API 调用模式

### 认证方式
The primary authentication method is **Alibaba Cloud AccessKey-based authentication** via the Terraform provider configuration.  
- No explicit `Authorization` header is used in Terraform HCL; credentials are configured in the provider block or environment variables.  
- Set the environment variables: `ALICLOUD_ACCESS_KEY` and `ALICLOUD_SECRET_KEY` (or use `ALIBABA_CLOUD_ACCESS_KEY_ID` and `ALIBABA_CLOUD_ACCESS_KEY_SECRET`).  
- Alternatively, configure credentials directly in the Terraform `provider "alicloud"` block.

### 服务端点 (Endpoint)
APIs are region-specific and follow the pattern: `https://pai-workspace.{region}.aliyuncs.com` or internal service endpoints managed by the Terraform provider.  
Common regions include: `cn-hangzhou`, `cn-shanghai`, `cn-beijing`.

### 同步
All supported functions use synchronous API calls:
1. Terraform sends a POST request to create the resource (experiment, dataset, or service).
2. The API validates parameters and immediately returns a success response with resource ID upon creation.
3. No polling or async handling is required — the operation completes within the HTTP request lifecycle.
4. Errors (e.g., invalid workspace ID, duplicate name) are returned as HTTP 4xx/5xx responses and cause Terraform apply failures.

## 参数参考

### 创建实验 (Create Experiments)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| accessibility | string | true | The accessibility level of the experiment. |
| artifact_uri | string | true | The URI of the artifact for the experiment. |
| experiment_name | string | true | The name of the experiment. The name must be unique within the namespace. |
| workspace_id | string | true | The ID of the workspace for the experiment. |

### 创建数据集 (Create Datasets)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| accessibility | string | false | The visibility of the dataset. Valid values: PRIVATE (default), PUBLIC. |
| data_source_type | string | true | The type of the data source. Valid values: OSS, NAS. |
| data_type | string | false | The type of the dataset. Default value: COMMON. Valid values: COMMON, PIC, TEXT, VIDEO, AUDIO. |
| dataset_name | string | true | The name of the dataset. |
| description | string | false | The description of the dataset. |
| options | string | false | The extended field, which is a JSON string. |
| property | string | true | The property of the dataset. Valid values: FILE, DIRECTORY. |
| source_id | string | false | The ID of the data source. |
| source_type | string | false | The type of the data source. Default value: USER. Valid values: PAI-PUBLIC-DATASET, ITAG, USER. |
| uri | string | true | The URI of the dataset. |
| user_id | string | false | The ID of the user who owns the dataset. |
| workspace_id | string | true | The ID of the workspace where the dataset is located. |

### 置备PAI服务 (Provision PAI Services)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| develop | boolean | false | Specifies whether to enable development mode. |
| service_config | string | true | The service configuration, specified as a JSON string. |
| status | string | false | The current status of the service. |
| tags | map | false | A map of tags to assign to the resource. |
| workspace_id | string | false | The ID of the workspace. |

## 代码示例

### Create PAI Workspace Experiment - Terraform - all

```terraform
variable "name" {
  default = "terraform_example"
}

provider "alicloud" {
  region = "cn-hangzhou"
}

resource "alicloud_pai_workspace_workspace" "defaultDI9fsL" {
  description    = var.name
  display_name   = var.name
  workspace_name = var.name
  env_types      = ["prod"]
}


resource "alicloud_pai_workspace_experiment" "default" {
  accessibility   = "PRIVATE"
  artifact_uri    = "oss://yyt-409262.oss-cn-hangzhou.aliyuncs.com/example/"
  experiment_name = var.name
  workspace_id    = alicloud_pai_workspace_workspace.defaultDI9fsL.id
}
```

### Create PAI Workspace Dataset - Terraform - all

```terraform
provider "alicloud" {
  region = "cn-hangzhou"
}

variable "name" {
  default = "terraform_example"
}

resource "alicloud_pai_workspace_workspace" "defaultWorkspace" {
  description    = var.name
  display_name   = var.name
  workspace_name = var.name
  env_types      = ["prod"]
}


resource "alicloud_pai_workspace_dataset" "default" {
  options          = jsonencode({ "mountPath" : "/mnt/data/" })
  description      = var.name
  accessibility    = "PRIVATE"
  dataset_name     = var.name
  data_source_type = "NAS"
  source_type      = "ITAG"
  workspace_id     = alicloud_pai_workspace_workspace.defaultWorkspace.id
  data_type        = "PIC"
  property         = "DIRECTORY"
  uri              = "nas://086b649545.cn-hangzhou/"
  source_id        = "d-xxxxx_v1"
  user_id          = "1511928242963727"
}
```

### Provision PAI-EAS Service - Terraform - all

```terraform
variable "name" {
  default = "terraform-example"
}

provider "alicloud" {
  region = "cn-hangzhou"
}

resource "alicloud_pai_service" "default" {
  develop        = "false"
  service_config = jsonencode({ "metadata" : { "cpu" : 1, "gpu" : 0, "instance" : 1, "memory" : 2000, "name" : "tfexample", "rpc" : { "keepalive" : 70000 } }, "model_path" : "http://eas-data.oss-cn-shanghai.aliyuncs.com/processors/echo_processor_release.tar.gz", "processor_entry" : "libecho.so", "processor_path" : "http://eas-data.oss-cn-shanghai.aliyuncs.com/processors/echo_processor_release.tar.gz", "processor_type" : "cpp" })
}
```

### Import Existing Experiment - Shell - all

```bash
$ terraform import alicloud_pai_workspace_experiment.example <id>
```

## 常见问题

Q: How do I authenticate the Alibaba Cloud Terraform provider for PAI resources?
A: Set environment variables `ALICLOUD_ACCESS_KEY` and `ALICLOUD_SECRET_KEY`, or configure them in the `provider "alicloud"` block. Ensure the account has permissions for `pai:CreateExperiment`, `pai:CreateDataset`, and `eas:CreateService`.

Q: Can I use OSS URIs for datasets?
A: Yes. Set `data_source_type = "OSS"` and provide a valid `uri` like `oss://bucket-name/path/`. Ensure the PAI workspace has read access to the OSS bucket.

Q: What is the format of `service_config` for PAI-EAS?
A: It must be a JSON string containing metadata (CPU, memory, instance count), model_path, processor_type (e.g., cpp, python), and processor_entry. See the code example for a complete structure.

Q: Are experiment names globally unique?
A: No. Experiment names must be unique only within the same workspace (`workspace_id`). You can reuse names across different workspaces.

Q: How do I specify GPU instances in PAI-EAS service_config?
A: In the `metadata` section of `service_config`, set `"gpu": N` where N is the number of GPUs (e.g., 1). Also ensure the instance type supports GPUs (e.g., ecs.gn7i).