---
name: terraform-storage
description: |
  This CLI reference covers Terraform commands for managing OSS storage resources, including creating buckets, configuring ACLs, static website hosting, logging, lifecycle rules, and referer-based hotlink protection. It provides syntax, flags, examples, and workflows for infrastructure-as-code operations on object storage.
  Trigger: command,CLI,命令,terminal,命令行,flag,option,ossutil,terraform,bucket,OSS,create,manage,storage,resource,configuration,lifecycle,logging,website,acl
---

# Terraform 资源管理 (Resource Management) CLI Reference

## 命令概览 (Command Overview)

| 命令 | 用途 | 语法 |
|------|------|------|
| terraform init | 初始化工作目录 | `terraform init [options]` |
| terraform plan | 预览将要执行的更改 | `terraform plan [options]` |
| terraform apply | 应用配置以创建/更新资源 | `terraform apply [options]` |
| terraform destroy | 销毁已管理的资源 | `terraform destroy [options]` |

## 命令详解 (Command Details)

### terraform init

**用途 (Purpose)**: Initializes a Terraform working directory by downloading required providers and modules.

**语法 (Syntax)**:
```bash
terraform init [options]
```

**参数 (Parameters)**:

| 参数 | 简写 | 类型 | 必选 | 说明 |
|------|------|------|------|------|
| --backend | — | boolean | No | Configure backend (default: true) |
| --upgrade | — | boolean | No | Upgrade modules and plugins during initialization |
| --reconfigure | — | boolean | No | Reconfigure the backend, ignoring any saved configuration |

**示例 (Examples)**:

```bash
# Initialize with default settings
terraform init

# Upgrade providers during init
terraform init --upgrade
```

**输出示例 (Example Output)**:
```text
Initializing the backend...
Initializing provider plugins...
- Finding latest version of hashicorp/alicloud...
- Installing hashicorp/alicloud v1.208.0...
Terraform has been successfully initialized!
```

### terraform plan

**用途 (Purpose)**: Creates an execution plan showing what actions Terraform will take to reach the desired state.

**语法 (Syntax)**:
```bash
terraform plan [options]
```

**参数 (Parameters)**:

| 参数 | 简写 | 类型 | 必选 | 说明 |
|------|------|------|------|------|
| --out | -o | path | No | Save plan to a file for later use |
| --var | — | string | No | Set variable value (e.g., --var='region=cn-beijing') |
| --var-file | — | path | No | Load variable values from a file |

**示例 (Examples)**:

```bash
# Generate a basic execution plan
terraform plan

# Save plan to file for safe apply
terraform plan -out=tfplan
```

**输出示例 (Example Output)**:
```text
Terraform will perform the following actions:
  + alicloud_oss_bucket.bucket-new
      id:               <computed>
      bucket:           "bucket-auto-2024..."
      storage_class:    "Standard"

Plan: 1 to add, 0 to change, 0 to destroy.
```

### terraform apply

**用途 (Purpose)**: Applies the changes required to reach the desired state defined in configuration files.

**语法 (Syntax)**:
```bash
terraform apply [options] [PLAN_FILE]
```

**参数 (Parameters)**:

| 参数 | 简写 | 类型 | 必选 | 说明 |
|------|------|------|------|------|
| --auto-approve | — | boolean | No | Skip interactive approval prompt |
| --var | — | string | No | Set variable value |
| --var-file | — | path | No | Load variables from file |

**示例 (Examples)**:

```bash
# Apply with manual confirmation
terraform apply

# Apply without confirmation using saved plan
terraform apply -auto-approve tfplan
```

**输出示例 (Example Output)**:
```text
alicloud_oss_bucket.bucket-new: Creating...
alicloud_oss_bucket.bucket-new: Creation complete after 2s [id=bucket-auto-2024...]
Apply complete! Resources: 1 added, 0 changed, 0 destroyed.
Outputs:
buckname = "bucket-auto-2024..."
```

### terraform destroy

**用途 (Purpose)**: Destroys all managed infrastructure resources.

**语法 (Syntax)**:
```bash
terraform destroy [options]
```

**参数 (Parameters)**:

| 参数 | 简写 | 类型 | 必选 | 说明 |
|------|------|------|------|------|
| --auto-approve | — | boolean | No | Skip confirmation prompt |
| --var | — | string | No | Set variable value |
| --var-file | — | path | No | Load variables from file |

**示例 (Examples)**:

```bash
# Destroy resources with confirmation
terraform destroy

# Force destroy without prompt
terraform destroy -auto-approve
```

**输出示例 (Example Output)**:
```text
alicloud_oss_bucket.bucket-new: Destroying...
alicloud_oss_bucket.bucket-new: Destruction complete
Destroy complete! Resources: 0 added, 0 changed, 1 destroyed.
```

## 常用场景 (Common Scenarios)

### Scenario 1: 创建并配置 OSS 存储桶
```bash
# Step 1: Initialize Terraform with Alibaba Cloud provider
terraform init

# Step 2: Preview bucket creation and configuration
terraform plan

# Step 3: Apply the configuration to create bucket with ACL, logging, lifecycle, and website settings
terraform apply -auto-approve
```

### Scenario 2: 安全销毁测试环境存储资源
```bash
# Step 1: Review what will be destroyed
terraform plan -destroy

# Step 2: Execute destruction without interactive prompt
terraform destroy -auto-approve
```

## 环境配置 (Environment Setup)

### Installation
Install Terraform from the official HashiCorp releases page: https://developer.hashicorp.com/terraform/downloads. Ensure the binary is in your system PATH.

### Configuration
Configure Alibaba Cloud credentials using environment variables or provider blocks:

```bash
export ALICLOUD_ACCESS_KEY="your-access-key"
export ALICLOUD_SECRET_KEY="your-secret-key"
export ALICLOUD_REGION="cn-beijing"
```

Alternatively, define credentials directly in the Terraform configuration file using the `provider` block as shown in the code examples.

## 常见问题 (FAQ)

Q: How do I configure authentication for Terraform to manage OSS resources?
A: You can authenticate via environment variables (`ALICLOUD_ACCESS_KEY`, `ALICLOUD_SECRET_KEY`), shared credentials file, or directly in the provider block. The provider automatically detects region from `ALICLOUD_REGION` or the provider configuration.

Q: What is the difference between `terraform plan` and `terraform apply`?
A: `terraform plan` only shows what changes will be made without modifying infrastructure. `terraform apply` actually executes those changes to create, update, or delete resources.

Q: How can I verify that my OSS bucket was created successfully?
A: After `terraform apply`, check the output values (e.g., `buckname`). You can also run `terraform show` to view current state, or list buckets via Alibaba Cloud console or API.

Q: Can I manage existing OSS buckets with Terraform?
A: Yes, but you must first import them into Terraform state using `terraform import alicloud_oss_bucket.<name> <bucket-name>`. Otherwise, Terraform will attempt to create a new bucket and fail if it already exists.

Q: How do I handle bucket names that must be globally unique?
A: Use dynamic naming with `random_uuid` or similar resources to ensure uniqueness, as shown in the examples: `"bucket-auto-2024${random_uuid.default.id}"`.