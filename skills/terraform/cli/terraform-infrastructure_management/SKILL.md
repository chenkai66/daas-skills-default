---
name: terraform-infrastructure_management
description: |
  This reference covers essential Terraform CLI commands for infrastructure management, including initializing configurations, generating execution plans, applying changes, destroying resources, validating syntax, formatting code, managing state, and working with workspaces. It provides detailed syntax, flags, examples, and common workflows for terminal-based infrastructure operations.
  Trigger: command,CLI,命令,terminal,命令行,flag,option,terraform,common commands,init,plan,apply,destroy,validate,fmt,taint,import,state,workspace,console,graph,force-unlock,providers,refresh
---

# Terraform 基础设施管理 (Infrastructure Management) CLI Reference

## 命令概览 (Command Overview)

| 命令 | 用途 | 语法 |
|------|------|------|
| init | 初始化工作目录，下载提供程序插件并设置后端 | `terraform init [options]` |
| plan | 创建执行计划，预览将要进行的更改 | `terraform plan [options]` |
| apply | 应用执行计划以创建或更新基础设施 | `terraform apply [options] [PLAN_FILE]` |
| destroy | 销毁由 Terraform 管理的所有基础设施资源 | `terraform destroy [options]` |
| validate | 验证配置文件的语法和内部一致性 | `terraform validate [options]` |
| fmt | 格式化配置文件以符合标准样式 | `terraform fmt [options]` |
| taint | 手动标记资源为“已污染”，使其在下次应用时被替换 | `terraform taint [options] ADDRESS` |
| import | 将现有基础设施导入到 Terraform 状态中 | `terraform import [options] ADDRESS ID` |
| state | 管理 Terraform 状态（如列出、拉取、推送、删除等） | `terraform state [subcommand] [options]` |
| workspace | 管理工作区（如新建、选择、列出、删除等） | `terraform workspace [subcommand] [options]` |
| console | 启动交互式控制台用于表达式求值 | `terraform console [options]` |
| graph | 生成资源依赖关系图（DOT 格式） | `terraform graph [options]` |
| force-unlock | 强制解锁当前状态（需手动干预） | `terraform force-unlock [options] LOCK_ID` |
| providers | 显示或管理配置中使用的提供程序 | `terraform providers [options]` |
| refresh | 更新状态文件以匹配远程基础设施（已弃用，建议使用 `apply -refresh-only`） | `terraform refresh [options]` |

## 命令详解 (Command Details)

### init

**用途 (Purpose)**: 初始化包含 Terraform 配置的工作目录，包括设置后端、安装提供程序插件和子模块。

**语法 (Syntax)**:
```bash
terraform init [options]
```

**参数 (Parameters)**:

| 参数 | 简写 | 类型 | 必选 | 说明 |
|------|------|------|------|------|
| --backend | — | boolean | No | 是否配置后端（默认 true） |
| --backend-config | — | string | No | 后端配置文件或键值对（可多次使用） |
| --get | — | boolean | No | 是否下载子模块（默认 true） |
| --upgrade | — | boolean | No | 升级提供程序插件到最新允许版本 |
| --reconfigure | — | boolean | No | 忽略已存在的后端配置并重新初始化 |

**示例 (Examples)**:

```bash
# 初始化当前目录（最常见用法）
terraform init

# 初始化并升级提供程序插件
terraform init -upgrade

# 使用自定义后端配置文件
terraform init --backend-config=backend.hcl
```

**输出示例 (Example Output)**:
```text
Initializing the backend...

Initializing provider plugins...
- Finding aliyun/alicloud versions matching "1.225.0"...
- Installing aliyun/alicloud v1.225.0...
- Installed aliyun/alicloud v1.225.0 (verified checksum)

Terraform has been successfully initialized!
```

### plan

**用途 (Purpose)**: 创建执行计划，显示将要创建、更新或销毁的资源，但不实际执行更改。

**语法 (Syntax)**:
```bash
terraform plan [options]
```

**参数 (Parameters)**:

| 参数 | 简写 | 类型 | 必选 | 说明 |
|------|------|------|------|------|
| --out | — | string | No | 将计划保存到指定文件（供 apply 使用） |
| --destroy | — | boolean | No | 生成销毁所有资源的计划 |
| --var | — | string | No | 设置变量值（格式：key=value） |
| --var-file | — | string | No | 指定变量文件路径 |
| --refresh | — | boolean | No | 在计划前刷新状态（默认 true） |

**示例 (Examples)**:

```bash
# 生成执行计划并保存到文件
terraform plan -out=tf.tfplan

# 生成销毁计划
terraform plan -destroy -out=tf.tfplan

# 使用变量文件生成计划
terraform plan -var-file="prod.tfvars"
```

### apply

**用途 (Purpose)**: 应用执行计划以实际创建、更新或销毁基础设施资源。

**语法 (Syntax)**:
```bash
terraform apply [options] [PLAN_FILE]
```

**参数 (Parameters)**:

| 参数 | 简写 | 类型 | 必选 | 说明 |
|------|------|------|------|------|
| --auto-approve | — | boolean | No | 跳过确认提示（适用于自动化） |
| --var | — | string | No | 设置变量值 |
| --var-file | — | string | No | 指定变量文件 |
| --backup | — | string | No | 备份状态文件的路径 |

**示例 (Examples)**:

```bash
# 应用之前保存的计划文件
terraform apply tf.tfplan

# 自动批准并应用（无交互）
terraform apply -auto-approve tf.tfplan

# 直接应用（会先生成计划并提示确认）
terraform apply
```

### destroy

**用途 (Purpose)**: 销毁由 Terraform 管理的所有基础设施资源。

**语法 (Syntax)**:
```bash
terraform destroy [options]
```

**参数 (Parameters)**:

| 参数 | 简写 | 类型 | 必选 | 说明 |
|------|------|------|------|------|
| --auto-approve | — | boolean | No | 跳过确认提示 |
| --var | — | string | No | 设置变量值 |
| --var-file | — | string | No | 指定变量文件 |

**示例 (Examples)**:

```bash
# 销毁所有资源（交互式确认）
terraform destroy

# 自动销毁（无确认）
terraform destroy -auto-approve
```

### validate

**用途 (Purpose)**: 验证 Terraform 配置文件的语法和内部一致性，不访问远程服务。

**语法 (Syntax)**:
```bash
terraform validate [options]
```

**参数 (Parameters)**:

| 参数 | 简写 | 类型 | 必选 | 说明 |
|------|------|------|------|------|
| — | — | — | — | 无参数（仅检查本地配置） |

**示例 (Examples)**:

```bash
# 验证当前目录的配置
terraform validate
```

**输出示例 (Example Output)**:
```text
Success! The configuration is valid.
```

### fmt

**用途 (Purpose)**: 格式化 Terraform 配置文件（.tf 和 .tfvars）以符合标准代码风格。

**语法 (Syntax)**:
```bash
terraform fmt [options]
```

**参数 (Parameters)**:

| 参数 | 简写 | 类型 | 必选 | 说明 |
|------|------|------|------|------|
| -list | — | boolean | No | 列出需要格式化的文件（默认 true） |
| -write | — | boolean | No | 是否覆盖原文件（默认 true） |
| -diff | — | boolean | No | 显示差异而非直接修改 |
| -recursive | — | boolean | No | 递归处理子目录 |

**示例 (Examples)**:

```bash
# 格式化当前目录及子目录中的所有配置文件
terraform fmt -recursive

# 仅显示需要修改的文件列表
terraform fmt -list=true -write=false
```

## 常用场景 (Common Scenarios)

### Scenario 1: 初始化并部署新基础设施
```bash
# Step 1: 初始化工作目录（下载插件、配置后端）
terraform init

# Step 2: 生成执行计划并保存
terraform plan -out=tf.tfplan

# Step 3: 应用计划（自动批准）
terraform apply -auto-approve tf.tfplan
```

### Scenario 2: 安全销毁整个环境
```bash
# Step 1: 生成销毁计划以预览影响
terraform plan -destroy -out=destroy.tfplan

# Step 2: 应用销毁计划（自动批准）
terraform apply -auto-approve destroy.tfplan
```

### Scenario 3: 验证与格式化配置（CI/CD 流程）
```bash
# Step 1: 验证配置语法是否正确
terraform validate

# Step 2: 格式化所有配置文件（递归）
terraform fmt -recursive

# Step 3: 如果格式有变更，CI 可失败（通过 -write=false -diff）
terraform fmt -write=false -diff -recursive
```

## 环境配置 (Environment Setup)

### Installation
Install Terraform by downloading the appropriate binary from the official website (https://www.terraform.io/downloads) and adding it to your system PATH. Verify installation with:
```bash
terraform version
```

### Configuration
- **Credentials**: Configure provider credentials via environment variables (e.g., `ALICLOUD_ACCESS_KEY`, `ALICLOUD_SECRET_KEY`) or provider-specific configuration blocks in `.tf` files.
- **Backend**: Define a backend block in your configuration to specify where state is stored (e.g., OSS, local file).
- **Variables**: Use `-var`, `-var-file`, or `TF_VAR_name` environment variables to pass values.

Example backend configuration (`backend.hcl`):
```hcl
terraform {
  backend "oss" {
    bucket = "my-terraform-state"
    key    = "prod/terraform.tfstate"
    region = "cn-hangzhou"
  }
}
```

## 常见问题 (FAQ)

Q: How do I configure authentication for Terraform providers?
A: Authentication is typically configured via environment variables (e.g., `ALICLOUD_ACCESS_KEY`) or directly in the provider block within your `.tf` configuration files. Refer to your provider’s documentation for supported methods.

Q: What is the difference between `terraform apply` and `terraform apply <plan-file>`?
A: Running `terraform apply` without a plan file will first generate a new plan and prompt for confirmation. Using a saved plan file (`tf.tfplan`) ensures that only the exact changes in that plan are applied, which is safer for automation and CI/CD pipelines.

Q: Why does `terraform init` need to be run every time I clone a repository?
A: `terraform init` sets up the working directory by installing required provider plugins and configuring the backend. Since plugin binaries are not stored in version control, this step is necessary on any new system or fresh clone.

Q: How can I verify that my Terraform configuration is syntactically correct before applying?
A: Use `terraform validate` to check syntax and internal consistency without accessing remote APIs. Additionally, `terraform fmt` ensures consistent code style, and `terraform plan` previews actual changes.

Q: What should I do if Terraform state is locked and I need to unlock it manually?
A: Use `terraform force-unlock <LOCK_ID>` to remove the lock. Obtain the `LOCK_ID` from the error message. Use this command with caution—only when you are certain no other operation is running.