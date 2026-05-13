---
name: oss-network
description: |
  This CLI reference covers the `ossutil probe` command for testing network connectivity between your local client and Object Storage Service (OSS) endpoints. It enables you to measure upload and download bandwidth, verify endpoint reachability, and inspect symbolic link status in local directories. Use this guide to diagnose latency, throughput issues, or connection failures when interacting with OSS.
  Trigger: command,CLI,命令,terminal,命令行,ossutil,terraform,flag,option,network,connectivity,probe,test,ping,diagnostic,connection,latency,bandwidth,throughput,endpoint,availability,reachability,troubleshoot
---

# Object Storage Service 网络连通性 (Network Connectivity) CLI Reference

## 命令概览 (Command Overview)

| 命令 | 用途 | 语法 |
|------|------|------|
| probe | Test network connectivity, bandwidth, and symbolic links | `ossutil probe [flags]` |

## 命令详解 (Command Details)

### probe

**用途 (Purpose)**: Test connectivity between the local client and OSS endpoints, measure upload/download bandwidth, and check the status of local symbolic links.

**语法 (Syntax)**:
```bash
ossutil probe [flags]
```

**参数 (Parameters)**:

| 参数 | 简写 | 类型 | 必选 | 说明 |
|------|------|------|------|------|
| --upload | — | string | No | Specifies the local file path to upload for bandwidth testing. Must be used with `--bucketname`. |
| --bucketname | — | string | Conditional | The name of the OSS bucket to use for upload tests. Required if `--upload` is specified. |
| --download | — | boolean | No | Enables download bandwidth testing. Must be used with `--url` and a local output path. |
| --url | — | string | Conditional | The full OSS object URL (e.g., `https://bucket.region.aliyuncs.com/object`) for download testing. Required if `--download` is used. |
| --probe-item | — | string | No | Specifies the diagnostic item to run. Currently supports `cycle-symlink` to detect cyclic symbolic links in a directory. |
| — | — | path | Conditional | When `--probe-item cycle-symlink` is used, this positional argument specifies the local directory path to scan. |

> Note: Only one mode (`--upload`, `--download`, or `--probe-item`) can be used per invocation.

**示例 (Examples)**:

```bash
# Example 1: Test upload bandwidth by uploading 'example.txt' to 'examplebucket'
ossutil probe --upload example.txt --bucketname examplebucket

# Example 2: Test download bandwidth from a public OSS URL to a local file
ossutil probe --download --url https://examplebucket.oss-cn-beijing.aliyuncs.com/example.txt /localfile/test.txt

# Example 3: Check for cyclic symbolic links in the '/root/localfolder' directory
ossutil probe --probe-item cycle-symlink /root/localfolder
```

**输出示例 (Example Output)**:
```text
Upload speed: 45.2 MB/s
Download speed: 68.7 MB/s
No cyclic symbolic links found in /root/localfolder.
```

## 常用场景 (Common Scenarios)

### Scenario 1: Diagnose Slow Upload Performance
```bash
# Step 1: Upload a representative file to measure actual upload bandwidth
ossutil probe --upload large_file.zip --bucketname my-data-bucket

# Step 2: Compare result with expected network capacity to identify bottlenecks
```

### Scenario 2: Verify OSS Endpoint Reachability and Download Speed
```bash
# Step 1: Download a known object from OSS using its public URL
ossutil probe --download --url https://production-bucket.oss-cn-shanghai.aliyuncs.com/health-check.dat ./temp.dat

# Step 2: Confirm successful download and note throughput for baseline monitoring
```

### Scenario 3: Detect Filesystem Issues Before Sync Operations
```bash
# Step 1: Scan local sync directory for cyclic symbolic links that could break recursive uploads
ossutil probe --probe-item cycle-symlink /data/to/upload

# Step 2: Resolve any reported cycles before running `ossutil cp` or `ossutil sync`
```

## 环境配置 (Environment Setup)

### Installation
Install `ossutil` by downloading the appropriate binary for your operating system from the official Object Storage Service developer tools page. Follow the installation instructions provided in the package.

### Configuration
Configure your credentials and default region using the `ossutil config` command or by setting environment variables:

```bash
# Interactive configuration (creates ~/.ossutilconfig)
ossutil config

# Or set via environment variables
export OSS_ACCESS_KEY_ID=yourAccessKeyId
export OSS_ACCESS_KEY_SECRET=yourAccessKeySecret
export OSS_ENDPOINT=oss-cn-beijing.aliyuncs.com
```

Ensure your configured endpoint matches the region of your target bucket for accurate connectivity testing.

## 常见问题 (FAQ)

Q: How do I authenticate when using `ossutil probe`?
A: Authentication is handled automatically using credentials from `~/.ossutilconfig`, environment variables (`OSS_ACCESS_KEY_ID`, `OSS_ACCESS_KEY_SECRET`), or RAM role metadata if running on an ECS instance with assigned permissions.

Q: Can I test connectivity to a private bucket?
A: Yes. For upload tests (`--upload`), you must have write permissions to the specified bucket. For download tests (`--url`), the object must be publicly readable or your credentials must grant read access to it.

Q: What does "cyclic symbolic link" mean and why does it matter?
A: A cyclic symbolic link occurs when a symlink chain eventually points back to a parent directory, causing infinite loops during recursive operations. The `cycle-symlink` probe helps prevent hangs during `cp` or `sync` commands.

Q: Why am I getting "InvalidArgument" when using `--download`?
A: Ensure the `--url` uses a valid OSS endpoint format (e.g., `https://bucket.region.aliyuncs.com/object`) and that the local output path is writable. Also, do not combine `--download` with `--upload` or `--probe-item`.

Q: Does `ossutil probe` consume billable storage or traffic?
A: Upload tests temporarily store the file in the target bucket but delete it immediately after measurement. Download tests retrieve existing objects. Both generate minimal, short-lived usage that may appear in billing metrics but are typically negligible for diagnostics.