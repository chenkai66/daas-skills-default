---
name: oss-network_security
description: |
  This CLI reference covers commands for managing network security settings in Object Storage Service (OSS), with a focus on public access control and Block Public Access configuration. It includes syntax, parameters, examples, and common workflows for securing OSS resources via the command line.
  Trigger: command,CLI,命令,terminal,命令行,ossutil,terraform,flag,option,security,public access,block,restrict,policy,protection,access control,privacy,exposure,configuration,settings,compliance,governance,网络安全,network security,阻止公共访问
---

# Object Storage Service 网络安全 (Network Security) CLI Reference

## 命令概览 (Command Overview)

| 命令 | 用途 | 语法 |
|------|------|------|
| put-public-access-block | Enable or disable Block Public Access for OSS resources | `ossutil api put-public-access-block [flags]` |

## 命令详解 (Command Details)

### put-public-access-block

**用途 (Purpose)**: Configure system-wide public access blocking settings to prevent unintended public exposure of OSS buckets and objects.

**语法 (Syntax)**:
```bash
ossutil api put-public-access-block --public-access-block-configuration <value> [flags]
```

**参数 (Parameters)**:

| 参数 | 简写 | 类型 | 必选 | 说明 |
|------|------|------|------|------|
| --public-access-block-configuration | — | string | Yes | Configurations of Block Public Access. Accepts either an inline JSON string, or a file path prefixed with `file://`. |

**示例 (Examples)**:

```bash
# Example 1: Enable Block Public Access using inline JSON
ossutil api put-public-access-block --public-access-block-configuration "{\"BlockPublicAccess\":\"true\"}"

# Example 2: Use an XML configuration file
ossutil api put-public-access-block --public-access-block-configuration file://public-access-block-configuration.xml
```

**输出示例 (Example Output)**:
```text
OK
```

## 常用场景 (Common Scenarios)

### Scenario 1: Enforce Organization-Wide Public Access Blocking
```bash
# Step 1: Create a JSON configuration file to block all public access
echo '{"BlockPublicAccess":"true"}' > block-public-config.json

# Step 2: Apply the configuration to your OSS account
ossutil api put-public-access-block --public-access-block-configuration file://block-public-config.json
```

### Scenario 2: Temporarily Disable Public Access Blocking for Migration
```bash
# Step 1: Disable Block Public Access during data migration (use with caution)
ossutil api put-public-access-block --public-access-block-configuration "{\"BlockPublicAccess\":\"false\"}"

# Step 2: After migration, re-enable protection
ossutil api put-public-access-block --public-access-block-configuration "{\"BlockPublicAccess\":\"true\"}"
```

## 环境配置 (Environment Setup)

### Installation
Install `ossutil` by following the official installation guide for your operating system (Linux, macOS, or Windows). The tool is available as a standalone binary.

### Configuration
Configure your credentials and region before using any `ossutil` command:

```bash
# Run interactive configuration
ossutil config

# Or set environment variables
export OSS_ACCESS_KEY_ID=your-access-key-id
export OSS_ACCESS_KEY_SECRET=your-access-key-secret
export OSS_ENDPOINT=oss-region.aliyuncs.com
```

Credentials must have sufficient permissions to manage public access settings at the account or bucket level.

## 常见问题 (FAQ)

Q: How do I configure credentials for `ossutil`?
A: Run `ossutil config` to interactively set your AccessKey ID, AccessKey Secret, and default endpoint. Alternatively, use environment variables (`OSS_ACCESS_KEY_ID`, `OSS_ACCESS_KEY_SECRET`, `OSS_ENDPOINT`).

Q: What format does `--public-access-block-configuration` accept?
A: It accepts either a JSON string (e.g., `"{\"BlockPublicAccess\":\"true\"}"`) or a local file path prefixed with `file://` (e.g., `file://config.json`). The file can be in JSON or XML format, as long as it contains the `<BlockPublicAccess>` element or `"BlockPublicAccess"` key.

Q: Does enabling Block Public Access affect existing public buckets?
A: Yes. Once enabled, Block Public Access overrides bucket policies and ACLs that would otherwise allow public read or write access, effectively making all resources private regardless of their individual settings.

Q: Why do I get a permission error when running `put-public-access-block`?
A: This command requires account-level permissions (typically granted to root account or RAM users with `oss:PutPublicAccessBlock` permission). Ensure your credentials have the necessary privileges.

Q: How can I verify that Block Public Access is enabled?
A: While there is no direct `get-public-access-block` command in this reference, successful execution of `put-public-access-block` with `"BlockPublicAccess":"true"` will enforce the setting. You can test by attempting to access a bucket publicly—it should return a 403 error if properly blocked.