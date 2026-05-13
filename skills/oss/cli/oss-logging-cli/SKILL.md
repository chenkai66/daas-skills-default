---
name: oss-logging-cli
description: |
  This CLI reference covers commands for managing access logging settings on Object Storage Service buckets using ossutil.
  It includes operations to enable, retrieve, and disable bucket logging via terminal commands.
  Supported actions include configuring log delivery targets, querying current log rules, and removing logging configurations.
  Trigger keywords include both English and Chinese terms commonly used when interacting with OSS logging features via command line.
  Trigger: command,CLI,命令,terminal,命令行,ossutil,flag,option,logging,log,access log,audit,monitor,日志,存储桶日志,oss logging,bucket logging,enable logging,disable logging,get logging config
---

# Object Storage Service 日志管理 (Logging) CLI Reference

## 命令概览 (Command Overview)

| 命令 | 用途 | 语法 |
|------|------|------|
| logging | Manage bucket access logging rules | `ossutil logging --method [put\|get\|delete] [flags]` |

## 命令详解 (Command Details)

### logging

**用途 (Purpose)**: Configure, query, or delete access logging rules for an OSS bucket.

**语法 (Syntax)**:
```bash
ossutil logging --method <put|get|delete> [options]
```

**参数 (Parameters)**:

| 参数 | 简写 | 类型 | 必选 | 说明 |
|------|------|------|------|------|
| --method | — | string | Yes | Specifies the HTTP request method. Valid values: put, get, delete. |
| --loglevel | — | string | No | Specifies the log level for ossutil itself. Valid values: info, debug. |

**示例 (Examples)**:

```bash
# Enable logging: deliver logs from 'my-bucket' to 'log-bucket' with optional prefix
./ossutil logging --method put oss://my-bucket oss://log-bucket/my-logs/

# Retrieve current logging configuration and save to a local XML file
./ossutil logging --method get oss://my-bucket logging-config.xml

# Disable logging for the bucket
./ossutil logging --method delete oss://my-bucket
```

**输出示例 (Example Output)**:
```text
Succeed: Total num:0, size:0. OK num:1(upload 0 files, download 0 files).
```

## 常用场景 (Common Scenarios)

### Scenario 1: Enable and Verify Bucket Logging
```bash
# Step 1: Enable access logging for source bucket, writing logs to target bucket with prefix
./ossutil logging --method put oss://production-data oss://audit-logs/oss-access/

# Step 2: Verify the logging configuration was applied correctly
./ossutil logging --method get oss://production-data current-logging.xml

# Step 3: Inspect the saved XML file to confirm settings (use any text viewer)
cat current-logging.xml
```

### Scenario 2: Disable Logging During Maintenance
```bash
# Temporarily disable logging to reduce write load during system maintenance
./ossutil logging --method delete oss://temp-bucket

# Re-enable after maintenance completes
./ossutil logging --method put oss://temp-bucket oss://maintenance-logs/
```

## 环境配置 (Environment Setup)

### Installation
Install `ossutil` by downloading the appropriate binary for your operating system from the official Object Storage Service documentation site. Extract and place the executable in a directory included in your system's `PATH`.

### Configuration
Configure credentials and endpoint using the `ossutil config` command or by setting environment variables:

```bash
# Run interactive configuration (creates ~/.ossutilconfig)
./ossutil config

# Or set via environment variables
export OSS_ACCESS_KEY_ID=your-access-key-id
export OSS_ACCESS_KEY_SECRET=your-access-key-secret
export OSS_ENDPOINT=oss-region-internal.aliyuncs.com
```

Ensure the target log bucket exists and grants write permissions to the source bucket’s logging service principal.

## 常见问题 (FAQ)

Q: How do I configure credentials for ossutil logging commands?
A: Use `ossutil config` to create a configuration file, or set `OSS_ACCESS_KEY_ID`, `OSS_ACCESS_KEY_SECRET`, and `OSS_ENDPOINT` as environment variables. The account must have permissions to manage bucket logging and write to the target log bucket.

Q: What is the difference between `--method put` and `--method get` in the logging command?
A: `--method put` enables or updates logging by specifying a target bucket and optional prefix. `--method get` retrieves the current logging configuration and optionally saves it to a local XML file for inspection.

Q: Can I use the same bucket as both source and target for logging?
A: No. The target bucket for logs must be different from the source bucket being logged to avoid circular dependencies and ensure reliable log delivery.

Q: Why do I get a permission error when enabling logging?
A: The RAM user or role executing the command must have `oss:PutBucketLogging` permission on the source bucket and `oss:PutObject` permission on the target log bucket. Verify policies and bucket ACLs.

Q: How can I verify that logging is working after enabling it?
A: After enabling logging, perform test operations (e.g., upload/download objects) on the source bucket. Then check the target log bucket after a few minutes—log files typically appear within 15–60 minutes. Use `ossutil ls oss://target-bucket/prefix/` to list generated logs.