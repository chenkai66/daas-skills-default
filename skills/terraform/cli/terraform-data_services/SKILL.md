---
name: terraform-data_services
description: |
  This reference covers Terraform CLI commands for managing Data Services resources, specifically focusing on creating and managing DTS (Data Transmission Service) synchronization instances via infrastructure-as-code workflows. It includes command syntax, flags, examples, and common operational scenarios using the standard Terraform CLI toolchain.
  Trigger: command,CLI,命令,terminal,命令行,flag,option,ossutil,terraform,DTS,synchronization,instance,data transfer,create,数据传输,同步实例,基础设施即代码,Terraform apply,Terraform init,资源配置,命令行工具,云资源管理
---

# Terraform 数据服务 (Data Services) CLI Reference

## 命令概览 (Command Overview)

| 命令 | 用途 | 语法 |
|------|------|------|
| terraform init | 初始化 Terraform 工作目录 | `terraform init [flags]` |
| terraform apply | 应用配置并创建/更新资源 | `terraform apply [flags]` |
| terraform show | 显示当前状态或计划中的资源 | `terraform show [flags]` |
| terraform destroy | 销毁由 Terraform 管理的资源 | `terraform destroy [flags]` |

## 命令详解 (Command Details)

### terraform init

**用途 (Purpose)**: 初始化包含 Terraform 配置文件的工作目录，下载所需 provider 插件。

**语法 (Syntax)**:
```bash
terraform init [options]
```

**参数 (Parameters)**:

| 参数 | 简写 | 类型 | 必选 | 说明 |
|------|------|------|------|------|
| --backend-config | — | string | No | 指定后端配置文件或键值对 |
| --upgrade | — | boolean | No | 升级已安装的 provider 插件 |
| --reconfigure | — | boolean | No | 忽略已存在的后端配置并重新初始化 |

**示例 (Examples)**:

```bash
# 初始化当前目录的 Terraform 配置
terraform init

# 初始化并升级 provider 插件
terraform init -upgrade
```

**输出示例 (Example Output)**:
```text
Initializing the backend...
Initializing provider plugins...
- Finding latest version of alicloud...
- Installing alicloud v1.xx.x...
Terraform has been successfully initialized!
```

### terraform apply

**用途 (Purpose)**: 执行 Terraform 配置，创建或更新云资源（如 DTS 同步实例）。

**语法 (Syntax)**:
```bash
terraform apply [options] [plan-file]
```

**参数 (Parameters)**:

| 参数 | 简写 | 类型 | 必选 | 说明 |
|------|------|------|------|------|
| --auto-approve | — | boolean | No | 跳过交互式确认提示 |
| --var | -var | string | No | 设置单个变量值 |
| --var-file | — | path | No | 指定变量定义文件 |

**示例 (Examples)**:

```bash
# 交互式执行配置（需手动输入 yes）
terraform apply

# 自动批准并应用配置
terraform apply -auto-approve
```

**输出示例 (Example Output)**:
```text
Terraform will perform the following actions:
  + alicloud_dts_synchronization_instance.default
      id:                           <computed>
      payment_type:                 "PayAsYouGo"
      source_endpoint_engine_name:  "MySQL"
      ...

Plan: 1 to add, 0 to change, 0 to destroy.
alicloud_dts_synchronization_instance.default: Creation complete after 2m10s [id=dts-xxxxxx]
Apply complete! Resources: 1 added, 0 changed, 0 destroyed.
```

### terraform show

**用途 (Purpose)**: 显示当前状态文件中记录的资源详情，用于验证资源是否成功创建。

**语法 (Syntax)**:
```bash
terraform show [options] [path]
```

**参数 (Parameters)**:

| 参数 | 简写 | 类型 | 必选 | 说明 |
|------|------|------|------|------|
| — | — | — | — | 此命令通常无需额外参数 |

**示例 (Examples)**:

```bash
# 显示当前工作区的资源状态
terraform show
```

**输出示例 (Example Output)**:
```text
# alicloud_dts_synchronization_instance.default:
resource "alicloud_dts_synchronization_instance" "default" {
    id                              = "dts-xxxxxx"
    payment_type                    = "PayAsYouGo"
    source_endpoint_engine_name     = "MySQL"
    destination_endpoint_engine_name= "MySQL"
    instance_class                  = "small"
    sync_architecture               = "oneway"
}
```

### terraform destroy

**用途 (Purpose)**: 销毁由 Terraform 管理的所有资源，包括 DTS 同步实例。

**语法 (Syntax)**:
```bash
terraform destroy [options]
```

**参数 (Parameters)**:

| 参数 | 简写 | 类型 | 必选 | 说明 |
|------|------|------|------|------|
| --auto-approve | — | boolean | No | 跳过确认提示直接销毁 |

**示例 (Examples)**:

```bash
# 交互式销毁资源
terraform destroy

# 自动销毁所有资源
terraform destroy -auto-approve
```

**输出示例 (Example Output)**:
```text
Terraform will destroy all managed infrastructure.
  - alicloud_dts_synchronization_instance.default

Plan: 0 to add, 0 to change, 1 to destroy.
alicloud_dts_synchronization_instance.default: Destroying... [id=dts-xxxxxx]
alicloud_dts_synchronization_instance.default: Destruction complete after 30s
Destroy complete! Resources: 0 added, 0 changed, 1 destroyed.
```

## 常用场景 (Common Scenarios)

### Scenario 1: 创建 DTS 同步实例并验证

```bash
# Step 1: 初始化 Terraform 工作目录（假设 main.tf 已配置）
terraform init

# Step 2: 应用配置以创建 DTS 同步实例
terraform apply -auto-approve

# Step 3: 查看已创建的资源详情
terraform show
```

### Scenario 2: 清理测试环境中的 DTS 实例

```bash
# Step 1: 销毁所有由 Terraform 管理的资源
terraform destroy -auto-approve

# Step 2: （可选）删除本地状态文件和插件缓存
rm -rf .terraform terraform.tfstate*
```

## 环境配置 (Environment Setup)

### Installation
Install Terraform from the official website (https://www.terraform.io/downloads). Ensure the `terraform` binary is in your system PATH.

### Configuration
Configure authentication using one of the following methods:
- Set environment variables: `ALICLOUD_ACCESS_KEY` and `ALICLOUD_SECRET_KEY`
- Use a credentials file at `~/.aliyun/config.json`
- Assign RAM roles when running in Cloud Shell or ECS instances

Region can be specified in the provider block in `main.tf`:
```hcl
provider "alicloud" {
  region = "cn-beijing"
}
```

## 常见问题 (FAQ)

Q: How do I configure credentials for Terraform to manage Data Services resources?
A: You can authenticate via environment variables (`ALICLOUD_ACCESS_KEY`, `ALICLOUD_SECRET_KEY`), a shared credentials file, or instance RAM roles. The least privilege principle is recommended—use a RAM user with only the necessary permissions for DTS operations.

Q: What is the difference between `terraform apply` and `terraform apply -auto-approve`?
A: Without `-auto-approve`, Terraform shows a plan and waits for manual confirmation ("yes") before making changes. With `-auto-approve`, it skips the prompt and applies immediately—useful in automation but requires caution.

Q: How do I verify that my DTS synchronization instance was created successfully?
A: Run `terraform show` to inspect the local state, or log into the web console at https://dtsnew.console.aliyun.com/sync/[region]. The instance ID in the output should match the one shown in the console.

Q: Can I use Terraform to manage existing DTS instances not created by Terraform?
A: Yes, using `terraform import`. However, this reference focuses on creation via `terraform apply`. Import requires matching the resource configuration exactly.

Q: What should I do if `terraform apply` fails due to insufficient permissions?
A: Ensure your RAM user has the required policies attached, such as `AliyunDTSFullAccess` or a custom policy granting `dts:CreateSynchronizationJob` and related actions. Always follow the principle of least privilege.