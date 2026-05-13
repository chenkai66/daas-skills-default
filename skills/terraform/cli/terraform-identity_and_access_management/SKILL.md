---
name: terraform-identity_and_access_management
description: |
  This CLI reference covers Terraform commands for managing Identity and Access Management (IAM) resources, specifically service-linked roles in ApsaraDB RDS for PostgreSQL.
  It includes commands to create, query, and manage RAM-based service-linked roles using Terraform configuration and standard Terraform CLI workflows.
  Trigger: command,CLI,命令,terminal,命令行,flag,option,ossutil,terraform,service-linked role,RAM,identity,access management,create,role,服务关联角色,身份管理,访问控制,Terraform命令,命令行工具,CLI操作,权限配置
---

# Terraform 身份和访问管理 (Identity and Access Management) CLI Reference

## 命令概览 (Command Overview)

| 命令 | 用途 | 语法 |
|------|------|------|
| terraform init | 初始化 Terraform 工作目录 | `terraform init` |
| terraform plan | 预览将要执行的更改 | `terraform plan` |
| terraform apply | 应用配置并创建资源 | `terraform apply` |
| terraform destroy | 删除已创建的资源 | `terraform destroy` |

## 命令详解 (Command Details)

### terraform init

**用途 (Purpose)**: 初始化包含 Terraform 配置文件的目录，下载所需 provider 插件（如 alicloud）。

**语法 (Syntax)**:
```bash
terraform init [options]
```

**参数 (Parameters)**:

| 参数 | 简写 | 类型 | 必选 | 说明 |
|------|------|------|------|------|
| --backend | -b | boolean | No | 是否配置后端状态存储（默认 true） |
| --upgrade | — | boolean | No | 升级已安装的 provider 插件 |
| --get-plugins | — | boolean | No | 是否下载插件（默认 true） |

**示例 (Examples)**:

```bash
# 初始化当前目录的 Terraform 配置
terraform init

# 初始化并升级 provider 插件
terraform init --upgrade
```

**输出示例 (Example Output)**:
```text
Initializing the backend...

Initializing provider plugins...
- Finding latest version of alicloud...
- Installing alicloud v1.200.0...
Terraform has been successfully initialized!
```

### terraform plan

**用途 (Purpose)**: 创建执行计划，显示将要创建、修改或销毁的资源，但不实际执行变更。

**语法 (Syntax)**:
```bash
terraform plan [options]
```

**参数 (Parameters)**:

| 参数 | 简写 | 类型 | 必选 | 说明 |
|------|------|------|------|------|
| --out | -o | path | No | 将计划保存到指定文件 |
| --var | -var | string | No | 设置变量值（如 `--var 'region=cn-hangzhou'`） |
| --var-file | — | path | No | 从文件加载变量 |

**示例 (Examples)**:

```bash
# 生成执行计划
terraform plan

# 使用变量文件生成计划
terraform plan -var-file="prod.tfvars"
```

**输出示例 (Example Output)**:
```text
Terraform will perform the following actions:

  # alicloud_rds_service_linked_role.default will be created
  + resource "alicloud_rds_service_linked_role" "default" {
      + id            = (known after apply)
      + service_name  = "AliyunServiceRoleForRdsPgsqlOnEcs"
    }

Plan: 1 to add, 0 to change, 0 to destroy.
```

### terraform apply

**用途 (Purpose)**: 执行计划，实际创建或修改基础设施资源（如服务关联角色）。

**语法 (Syntax)**:
```bash
terraform apply [options] [PLAN_FILE]
```

**参数 (Parameters)**:

| 参数 | 简写 | 类型 | 必选 | 说明 |
|------|------|------|------|------|
| --auto-approve | — | boolean | No | 自动批准，跳过交互确认 |
| --var | -var | string | No | 设置变量值 |
| --var-file | — | path | No | 从文件加载变量 |

**示例 (Examples)**:

```bash
# 交互式应用配置（需手动确认）
terraform apply

# 自动应用配置，无需确认
terraform apply --auto-approve
```

**输出示例 (Example Output)**:
```text
alicloud_rds_service_linked_role.default: Creating...
alicloud_rds_service_linked_role.default: Creation complete after 8s [id=AliyunServiceRoleForRdsPgsqlOnEcs]

Apply complete! Resources: 1 added, 0 changed, 0 destroyed.
```

### terraform destroy

**用途 (Purpose)**: 销毁由 Terraform 管理的所有资源（如删除服务关联角色）。

**语法 (Syntax)**:
```bash
terraform destroy [options]
```

**参数 (Parameters)**:

| 参数 | 简写 | 类型 | 必选 | 说明 |
|------|------|------|------|------|
| --auto-approve | — | boolean | No | 自动确认销毁操作 |
| --var | -var | string | No | 设置变量值 |
| --target | -target | string | No | 仅销毁指定资源 |

**示例 (Examples)**:

```bash
# 交互式销毁资源
terraform destroy

# 自动销毁所有资源
terraform destroy --auto-approve
```

**输出示例 (Example Output)**:
```text
alicloud_rds_service_linked_role.default: Destroying... [id=AliyunServiceRoleForRdsPgsqlOnEcs]
alicloud_rds_service_linked_role.default: Destruction complete after 5s

Destroy complete! Resources: 1 destroyed.
```

## 常用场景 (Common Scenarios)

### Scenario 1: 创建 RDS PostgreSQL 的服务关联角色
```bash
# Step 1: 编写 Terraform 配置文件 main.tf（内容见文档）
# Step 2: 初始化 Terraform
terraform init

# Step 3: 预览将创建的服务关联角色
terraform plan

# Step 4: 应用配置以创建角色
terraform apply --auto-approve
```

### Scenario 2: 清理测试环境中的服务关联角色
```bash
# Step 1: 确认当前状态
terraform plan

# Step 2: 安全销毁所有 Terraform 管理的资源
terraform destroy --auto-approve
```

## 环境配置 (Environment Setup)

### Installation
Install Terraform from the official website: https://www.terraform.io/downloads  
Ensure the `terraform` binary is in your system PATH.

### Configuration
Configure authentication using Alibaba Cloud credentials:

```bash
# Set environment variables (recommended for CI/CD)
export ALICLOUD_ACCESS_KEY="your-access-key-id"
export ALICLOUD_SECRET_KEY="your-access-key-secret"
export ALICLOUD_REGION="cn-hangzhou"
```

Alternatively, configure via Terraform provider block:
```hcl
provider "alicloud" {
  region     = "cn-hangzhou"
  access_key = "your-access-key-id"
  secret_key = "your-access-key-secret"
}
```

Prerequisites:
- A RAM user with an AccessKey pair
- Required RAM permissions to create service-linked roles (e.g., `ram:CreateServiceLinkedRole`)
- Terraform v1.0+ installed

## 常见问题 (FAQ)

Q: How do I configure credentials for Terraform to manage IAM resources?
A: Use environment variables (`ALICLOUD_ACCESS_KEY`, `ALICLOUD_SECRET_KEY`) or specify them in the provider block. Ensure the RAM user has permissions like `ram:CreateServiceLinkedRole`.

Q: What is the difference between `terraform plan` and `terraform apply`?
A: `terraform plan` only previews changes without modifying infrastructure. `terraform apply` executes the planned changes and creates/modifies/deletes real resources.

Q: Can I create multiple service-linked roles with one Terraform configuration?
A: Yes. Define multiple `alicloud_rds_service_linked_role` resources with unique names, each specifying a different `service_name` if supported.

Q: Why does `terraform apply` fail with a permission error?
A: The RAM user lacks required permissions. Attach a policy granting `ram:CreateServiceLinkedRole` and related actions to the user or role used for authentication.

Q: How do I verify that a service-linked role was created successfully?
A: Check the output of `terraform apply` for success messages. You can also query roles using a data source like `alicloud_resource_manager_roles` in your Terraform config.