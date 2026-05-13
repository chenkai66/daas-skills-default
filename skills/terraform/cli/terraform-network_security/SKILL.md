---
name: terraform-network_security
description: |
  This CLI reference covers Terraform commands for managing network security resources, including activating Cloud Firewall instances and configuring internet/VPC firewall access control policies. It provides syntax, flags, parameters, and practical examples for infrastructure-as-code operations in network security contexts.
  Trigger: command,CLI,命令,terminal,命令行,flag,option,ossutil,terraform,firewall,activate,policy,control,access,VPC,CEN,TR,PrivateZone,网络安全,network security,cloud firewall,access control,Terraform CLI
---

# Terraform 网络安全 (Network Security) CLI Reference

## 命令概览 (Command Overview)

| 命令 | 用途 | 语法 |
|------|------|------|
| terraform init | 初始化 Terraform 工作目录 | `terraform init` |
| terraform plan | 预览将要执行的变更 | `terraform plan` |
| terraform apply | 应用配置并创建/更新资源 | `terraform apply` |
| terraform show | 显示当前状态中的资源详情 | `terraform show` |
| terraform destroy | 销毁由 Terraform 管理的资源 | `terraform destroy` |

## 命令详解 (Command Details)

### terraform init

**用途 (Purpose)**: 初始化包含 Terraform 配置文件的工作目录，下载所需的 provider 插件。

**语法 (Syntax)**:
```bash
terraform init [options]
```

**参数 (Parameters)**:

| 参数 | 简写 | 类型 | 必选 | 说明 |
|------|------|------|------|------|
| --backend | - | boolean | No | 是否配置后端（默认 true） |
| --backend-config | - | string | No | 后端配置选项（可多次使用） |
| --get-plugins | - | boolean | No | 是否自动下载插件（默认 true） |
| --upgrade | - | boolean | No | 升级已安装的 provider 插件 |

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
- Installing alicloud v1.209.1...
- Installed alicloud v1.209.1 (signed by HashiCorp)

Terraform has created a lock file .terraform.lock.hcl to record the provider
selections it made above.
```

### terraform plan

**用途 (Purpose)**: 创建执行计划，预览 Terraform 将对基础设施进行的更改。

**语法 (Syntax)**:
```bash
terraform plan [options]
```

**参数 (Parameters)**:

| 参数 | 简写 | 类型 | 必选 | 说明 |
|------|------|------|------|------|
| --out | -o | path | No | 将计划保存到指定文件 |
| --var | - | string | No | 设置变量值（可多次使用） |
| --var-file | - | path | No | 从文件加载变量 |

**示例 (Examples)**:

```bash
# 生成执行计划并显示变更摘要
terraform plan

# 使用变量文件生成计划
terraform plan -var-file="prod.tfvars"
```

**输出示例 (Example Output)**:
```text
Terraform will perform the following actions:

  # alicloud_cloud_firewall_instance.example will be created
  + resource "alicloud_cloud_firewall_instance" "example" {
      + band_width      = 10
      + cfw_log         = false
      + id              = (known after apply)
      + ip_number       = 20
      + payment_type    = "Subscription"
      + period          = 1
      + spec            = "premium_version"
    }

Plan: 1 to add, 0 to change, 0 to destroy.
```

### terraform apply

**用途 (Purpose)**: 执行计划以创建、更新或删除基础设施资源。

**语法 (Syntax)**:
```bash
terraform apply [options] [PLAN_FILE]
```

**参数 (Parameters)**:

| 参数 | 简写 | 类型 | 必选 | 说明 |
|------|------|------|------|------|
| --auto-approve | - | boolean | No | 跳过交互式确认（默认 false） |
| --var | - | string | No | 设置变量值 |
| --var-file | - | path | No | 从文件加载变量 |

**示例 (Examples)**:

```bash
# 交互式应用配置（需手动确认）
terraform apply

# 自动应用配置，无需确认
terraform apply -auto-approve
```

**输出示例 (Example Output)**:
```text
alicloud_cloud_firewall_instance.example: Creating...
alicloud_cloud_firewall_instance.example: Creation complete after 45s [id=cfw-xxx]

Apply complete! Resources: 1 added, 0 changed, 0 destroyed.
```

### terraform show

**用途 (Purpose)**: 显示当前状态或计划文件中资源的详细信息。

**语法 (Syntax)**:
```bash
terraform show [options] [PATH]
```

**参数 (Parameters)**:

| 参数 | 简写 | 类型 | 必选 | 说明 |
|------|------|------|------|------|
| --json | - | boolean | No | 以 JSON 格式输出 |

**示例 (Examples)**:

```bash
# 显示当前状态中的资源详情
terraform show

# 以 JSON 格式输出状态
terraform show -json
```

**输出示例 (Example Output)**:
```text
# alicloud_cloud_firewall_control_policy.example:
resource "alicloud_cloud_firewall_control_policy" "example" {
    acl_action       = "accept"
    application_name = "ANY"
    description      = "Created_by_terraform"
    destination      = "100.1.1.0/24"
    destination_type = "net"
    direction        = "out"
    id               = "policy-xxx"
    proto            = "ANY"
    source           = "1.2.3.0/24"
    source_type      = "net"
}
```

### terraform destroy

**用途 (Purpose)**: 销毁由 Terraform 管理的所有基础设施资源。

**语法 (Syntax)**:
```bash
terraform destroy [options]
```

**参数 (Parameters)**:

| 参数 | 简写 | 类型 | 必选 | 说明 |
|------|------|------|------|------|
| --auto-approve | - | boolean | No | 跳过交互式确认 |
| --var | - | string | No | 设置变量值 |

**示例 (Examples)**:

```bash
# 交互式销毁资源（需手动确认）
terraform destroy

# 自动销毁资源，无需确认
terraform destroy -auto-approve
```

**输出示例 (Example Output)**:
```text
alicloud_cloud_firewall_instance.example: Destroying... [id=cfw-xxx]
alicloud_cloud_firewall_instance.example: Destruction complete after 30s

Destroy complete! Resources: 1 destroyed.
```

## 常用场景 (Common Scenarios)

### Scenario 1: 激活云防火墙服务
```bash
# Step 1: 创建包含 Cloud Firewall 实例配置的 main.tf 文件
# (配置内容参考文档中的 Terraform 示例)

# Step 2: 初始化 Terraform 工作目录
terraform init

# Step 3: 预览将要创建的资源
terraform plan

# Step 4: 应用配置以激活云防火墙
terraform apply -auto-approve

# Step 5: 验证已创建的资源
terraform show
```

### Scenario 2: 配置互联网防火墙访问控制策略
```bash
# Step 1: 创建包含防火墙策略配置的 main.tf 文件
# (配置内容参考文档中的 Terraform 示例)

# Step 2: 初始化并应用配置
terraform init
terraform apply -auto-approve

# Step 3: 查看已创建的策略详情
terraform show

# Step 4: 如需清理资源，执行销毁命令
terraform destroy -auto-approve
```

### Scenario 3: 创建 VPC 防火墙访问控制策略
```bash
# Step 1: 创建包含 VPC、对等连接和防火墙策略的完整配置
# (配置内容参考文档中的复杂 Terraform 示例)

# Step 2: 初始化并应用配置（注意：此操作可能耗时较长）
terraform init
terraform apply -auto-approve

# Step 3: 验证 VPC 防火墙策略是否已正确创建
terraform show
```

## 环境配置 (Environment Setup)

### Installation
Install Terraform 0.12.28 or later from the official website: https://www.terraform.io/downloads.html

### Configuration
Configure Alibaba Cloud credentials using one of the following methods:

1. **Environment Variables**:
```bash
export ALICLOUD_ACCESS_KEY="your-access-key-id"
export ALICLOUD_SECRET_KEY="your-access-key-secret"
export ALICLOUD_REGION="cn-heyuan"
```

2. **Provider Block in Terraform Configuration**:
```hcl
provider "alicloud" {
  access_key = "your-access-key-id"
  secret_key = "your-access-key-secret"
  region     = "cn-heyuan"
}
```

Ensure your account has the necessary permissions:
- AliyunBSSFullAccess policy for activating Cloud Firewall
- Appropriate RAM permissions for managing network security resources

## 常见问题 (FAQ)

Q: How do I configure credentials for Terraform to manage Cloud Firewall resources?
A: You can configure credentials via environment variables (ALICLOUD_ACCESS_KEY and ALICLOUD_SECRET_KEY), or directly in the provider block of your Terraform configuration. Ensure your account has the required permissions like AliyunBSSFullAccess for subscription operations.

Q: What is the difference between internet firewall policies and VPC firewall policies?
A: Internet firewall policies control traffic between your assets and the public internet, while VPC firewall policies manage traffic between different VPCs or across VPC peering connections. They use different Terraform resource types: `alicloud_cloud_firewall_control_policy` vs `alicloud_cloud_firewall_vpc_firewall_control_policy`.

Q: How do I handle long-running operations like VPC firewall creation?
A: For complex setups involving VPC peering and firewall creation, include wait resources like `time_sleep` and `null_resource` with local-exec provisioners to ensure dependencies are ready before proceeding. Also, increase timeout values in resource configurations as needed.

Q: What should I do if `terraform apply` fails during Cloud Firewall activation?
A: Check that your account has sufficient balance for subscription billing, verify that the specified IP number and bandwidth values are within valid ranges (IP: 20-4000, Bandwidth: 10-15000 Mbit/s), and confirm that you have the AliyunBSSFullAccess policy attached to your RAM user.

Q: How can I verify that my firewall policy was successfully created?
A: Use `terraform show` to display the created resource details, then log on to the Cloud Firewall console (https://yundun.console.aliyun.com/?p=cfwnext) and navigate to Access Control Policies to visually confirm the policy exists with the correct configuration.