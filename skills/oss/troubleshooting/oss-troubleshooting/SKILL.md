---
name: oss-troubleshooting
description: |
  This troubleshooting guide helps users diagnose and resolve common issues with Object Storage Service (OSS), including synchronization errors, permission problems, timeout failures, and quota limitations. It covers error messages like "over max sync numbers 1000000", connection timeouts, access denied responses, and file count restrictions during bulk operations. The guide provides step-by-step solutions for using ossutil, configuring permissions, splitting large tasks, and verifying fixes.  
  Trigger: 问题,troubleshoot,错误,error,FAQ,排查,诊断,fault,resolution,sync,synchronization,limit,maximum,over max,1000000,files,objects,count,exceed,quota,restriction,workaround,fix,solution,help,support,debug,log,trace,verbose,timeout,connection,network
---

# Object Storage Service 诊断与排错 (Diagnostics) Troubleshooting Guide

## 问题索引 (Problem Index)

| 问题 | 症状 | 严重程度 | 解决方案概要 |
|------|------|---------|------------|
| Synchronization exceeds file limit | Error: `over max sync numbers 1000000` when using `ossutil sync --delete` | High | Avoid `--delete` or split sync into batches under 1M files |
| Permission denied during OSS operations | Error: `403 Forbidden` or `AccessDenied` | High | Verify RAM policy includes required OSS actions and resource ARNs |
| Connection timeout during upload/download | Operation hangs or fails with `Connection timed out` | Medium | Increase timeout settings in ossutil config or retry with exponential backoff |

## 问题详解 (Problem Details)

### Problem 1: Synchronization exceeds file limit

**症状 (Symptoms)**
- Error message: `over max sync numbers 1000000`
- Behavior: `ossutil sync` command fails immediately when the source directory contains more than 1 million files and the `--delete` option is used
- Context: Occurs during large-scale local-to-OSS synchronization tasks using ossutil with the `--delete` flag enabled

**原因 (Root Cause)**
- The `ossutil sync` command enforces a hard limit of 1,000,000 files when the `--delete` option is specified to prevent accidental mass deletion or performance degradation
- This restriction is intentional and cannot be overridden via configuration

**解决方案 (Solution)**
1. **Option A: Remove the `--delete` flag** if you do not require automatic deletion of remote objects that are missing locally:
   ```bash
   ossutil sync /local/path oss://bucket-name/prefix/
   ```
2. **Option B: Split the synchronization task** into smaller batches, each containing fewer than 1,000,000 files:
   - Organize source files into subdirectories (e.g., `batch1/`, `batch2/`)
   - Run separate sync commands for each batch:
     ```bash
     ossutil sync /local/batch1 oss://bucket-name/prefix/batch1/ --delete
     ossutil sync /local/batch2 oss://bucket-name/prefix/batch2/ --delete
     ```

**验证 (Verification)**
- After applying the fix, the `ossutil sync` command should complete without the `over max sync numbers 1000000` error
- Confirm file counts per batch are below 1,000,000 using:
  ```bash
  find /local/batch1 -type f | wc -l
  ```

### Problem 2: Permission denied during OSS operations

**症状 (Symptoms)**
- Error message: `403 Forbidden` or `Error: AccessDenied`
- Behavior: API calls or ossutil commands fail even when credentials appear correct
- Context: Occurs when performing `PutObject`, `GetObject`, `ListObjects`, or `DeleteObject` operations

**原因 (Root Cause)**
- The RAM user or role lacks sufficient permissions in its policy to perform the requested OSS action on the target bucket or object
- Common missing permissions include `oss:GetObject`, `oss:PutObject`, or wildcard actions like `oss:*`

**解决方案 (Solution)**
1. Review the RAM policy attached to the user/role and ensure it includes the necessary OSS actions and resource ARNs:
   ```json
   {
     "Version": "1",
     "Statement": [
       {
         "Effect": "Allow",
         "Action": [
           "oss:GetObject",
           "oss:PutObject",
           "oss:DeleteObject"
         ],
         "Resource": [
           "acs:oss:*:*:bucket-name",
           "acs:oss:*:*:bucket-name/*"
         ]
       }
     ]
   }
   ```
2. If using temporary credentials (STS), verify the session token is included and not expired
3. For ossutil, confirm the correct profile is used via `--config-file` or default credential chain

**验证 (Verification)**
- Test access using a simple `ossutil ls` command:
  ```bash
  ossutil ls oss://bucket-name/
  ```
- Expected output: list of objects without error; failure indicates ongoing permission issues

### Problem 3: Connection timeout during upload/download

**症状 (Symptoms)**
- Error message: `Connection timed out` or `read tcp ... i/o timeout`
- Behavior: Long-running uploads/downloads stall or fail after several minutes
- Context: Common when transferring large files or operating over high-latency networks

**原因 (Root Cause)**
- Default timeout values in ossutil or SDKs are too low for large transfers or unstable network conditions
- Network interruptions or throttling may also contribute

**解决方案 (Solution)**
1. Increase timeout settings in the ossutil configuration file (`~/.ossutilconfig`):
   ```ini
   [Credentials]
   language=CH
   endpoint=oss-cn-hangzhou.aliyuncs.com
   timeout=600
   connect-timeout=60
   ```
   - `timeout`: total operation timeout in seconds (default: 60)
   - `connect-timeout`: TCP connection timeout in seconds (default: 10)
2. For programmatic use, configure timeout in SDK initialization (example in Python):
   ```python
   import oss2
   auth = oss2.Auth('<access-key-id>', '<access-key-secret>')
   bucket = oss2.Bucket(auth, 'http://oss-cn-hangzhou.aliyuncs.com', 'bucket-name', 
                        connect_timeout=60, 
                        app_name='troubleshoot-tool')
   ```

**验证 (Verification)**
- Re-run the failing operation; it should complete successfully within the new timeout window
- Monitor progress using verbose logging:
  ```bash
  ossutil cp large-file.zip oss://bucket-name/ --loglevel info
  ```

## 常见问题 (FAQ)

**Q: How do I check if my OSS bucket is accessible and healthy?**  
A: Use `ossutil ls oss://your-bucket-name/` to list objects. A successful response confirms basic connectivity and permissions. You can also check service status via CloudMonitor or the OSS console dashboard.

**Q: What permissions are required to use the `ossutil sync --delete` command?**  
A: The RAM user needs `oss:ListObjects`, `oss:GetObject`, `oss:PutObject`, and `oss:DeleteObject` permissions on both the bucket and all objects under the target prefix.

**Q: Can I bypass the 1,000,000 file limit in ossutil sync?**  
A: No, the limit is enforced when `--delete` is used and cannot be disabled. The recommended workaround is to split your data into multiple directories, each containing fewer than 1 million files, and sync them separately.

**Q: Where can I find detailed logs for ossutil operations?**  
A: Enable verbose logging by adding `--loglevel debug` to your command. Logs are printed to stdout/stderr. You can redirect them to a file: `ossutil sync ... --loglevel debug 2> ossutil-debug.log`.

**Q: Why does my sync operation succeed without `--delete` but fail with it?**  
A: The `--delete` option triggers additional validation that enforces the 1 million file limit to prevent unintended mass deletions. Without `--delete`, ossutil only uploads new or changed files and skips this check.