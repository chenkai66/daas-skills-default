---
name: rds-troubleshooting
description: |
  This troubleshooting guide helps users diagnose and resolve common client-side API errors when using ApsaraDB RDS. It covers error codes, HTTP status mappings, root causes such as authentication failures, parameter validation issues, quota limits, instance not found errors, network type mismatches, and connection string conflicts. Use this guide to interpret error messages, validate requests, and apply corrective actions.
  Trigger: 问题,troubleshoot,错误,error,FAQ,排查,诊断,故障,报错,失败,client error,API error,error codes,error diagnosis,troubleshooting guide,common errors,error resolution,debugging,error handling,error messages
---

# ApsaraDB RDS 故障排查 (Troubleshooting) Troubleshooting Guide

## 问题索引 (Problem Index)

| 问题 | 症状 | 严重程度 | 解决方案概要 |
|------|------|---------|------------|
| Authentication Failure | Error message: `InvalidAccessKeyId.NotFound` or HTTP 403 | High | Verify AccessKey ID and secret; ensure RAM user has required permissions |
| Invalid Parameter Value | Error message: `InvalidParameter` or HTTP 400 | Medium | Correct malformed or out-of-range parameter values per API specification |
| Instance Not Found | Error message: `InvalidDBInstanceId.NotFound` or HTTP 404 | High | Confirm DB instance ID exists and is in the correct region |
| Quota Exceeded | Error message: `QuotaExceeded` or HTTP 403 | Medium | Request quota increase or delete unused resources to free capacity |
| Network Type Mismatch | Error message: `OperationDenied.NetworkTypeConflict` | Medium | Ensure VPC and classic network configurations align with operation requirements |

## 问题详解 (Problem Details)

### Problem 1: Authentication Failure

**症状 (Symptoms)**
- Error message: `InvalidAccessKeyId.NotFound`
- Behavior: API request returns HTTP 403 Forbidden
- Context: Occurs during any authenticated API call (e.g., DescribeDBInstances, CreateBackup)

**原因 (Root Cause)**
- The provided AccessKey ID does not exist or is disabled.
- The RAM user lacks necessary permissions for the requested RDS action.
- The request signature is invalid due to incorrect secret key or timestamp skew.

**解决方案 (Solution)**
1. Verify the AccessKey ID and secret are correct and active in the [Alibaba Cloud Console > User Center > Security Management](https://usercenter.console.aliyun.com/).
2. Ensure the RAM user has at least the following policy attached:
   ```json
   {
     "Version": "1",
     "Statement": [
       {
         "Action": "rds:*",
         "Resource": "*",
         "Effect": "Allow"
       }
     ]
   }
   ```
3. If using SDKs, synchronize system time to avoid signature expiration (within 15 minutes of server time).

**验证 (Verification)**
- Run a simple read-only API call like `DescribeRegions`:
  ```bash
  aliyun rds DescribeRegions --output cols=RegionId
  ```
- Expected output: list of region IDs without error.

### Problem 2: Invalid Parameter Value

**症状 (Symptoms)**
- Error message: `InvalidParameter`
- Behavior: API returns HTTP 400 Bad Request
- Context: Common when creating instances, modifying parameters, or setting backup policies

**原因 (Root Cause)**
- A request parameter violates format, range, or dependency rules (e.g., invalid engine version, unsupported zone, or illegal character in instance name).
- Parameters conflict with each other (e.g., specifying both VPC ID and classic network settings).

**解决方案 (Solution)**
1. Consult the specific API documentation for valid parameter constraints (e.g., `DBInstanceClass`, `EngineVersion`).
2. Validate input against regex patterns or allowed value lists. For example, instance names must be 2–64 characters, starting with a letter, and can contain letters, digits, underscores, and hyphens.
3. Remove or correct conflicting parameters. If deploying in VPC, omit classic network fields like `ConnectionMode`.

**验证 (Verification)**
- Resubmit the corrected request.
- Expected behavior: successful response with `RequestId` and relevant data (e.g., instance ID).

### Problem 3: Instance Not Found

**症状 (Symptoms)**
- Error message: `InvalidDBInstanceId.NotFound`
- Behavior: API returns HTTP 404 Not Found
- Context: Occurs when describing, modifying, or deleting an RDS instance

**原因 (Root Cause)**
- The specified `DBInstanceId` does not exist in the target region.
- The instance was recently deleted or never created successfully.
- The request targets the wrong region (e.g., querying cn-hangzhou instance from cn-shanghai endpoint).

**解决方案 (Solution)**
1. List all instances in the intended region to confirm existence:
   ```bash
   aliyun rds DescribeDBInstances --RegionId cn-hangzhou
   ```
2. Double-check the `DBInstanceId` for typos or case sensitivity.
3. Ensure the API endpoint matches the instance region (e.g., use `rds.cn-hangzhou.aliyuncs.com` for Hangzhou instances).

**验证 (Verification)**
- After correction, the `DescribeDBInstances` call with the exact `DBInstanceId` returns instance details.
- Expected field: `"DBInstanceId": "rm-xxxxx"` in response JSON.

### Problem 4: Quota Exceeded

**症状 (Symptoms)**
- Error message: `QuotaExceeded`
- Behavior: API returns HTTP 403 Forbidden during resource creation (e.g., new instance, read-only replica)
- Context: Attempting to exceed account-level or region-level resource limits

**原因 (Root Cause)**
- The account has reached its quota for RDS instances, storage, or backups in the specified region.
- Default quotas are applied if no custom limit has been approved.

**解决方案 (Solution)**
1. Check current usage and quota via:
   ```bash
   aliyun rds DescribeResourceUsage --DBInstanceId rm-xxxxx
   ```
2. Navigate to [Alibaba Cloud Console > RDS > Quotas](https://quotas.console.aliyun.com/rds) to view limits.
3. Submit a quota increase request through the console if needed, or delete unused instances/backups to free capacity.

**验证 (Verification)**
- After freeing resources or quota approval, retry the operation.
- Expected result: successful creation/modification with `200 OK` HTTP status.

### Problem 5: Network Type Mismatch

**症状 (Symptoms)**
- Error message: `OperationDenied.NetworkTypeConflict`
- Behavior: Operation fails when switching network types or connecting across networks
- Context: Common during migration from classic network to VPC or cross-network access attempts

**原因 (Root Cause)**
- The operation requires consistent network types (e.g., VPC-to-VPC), but source and target use different network modes.
- Classic network instances cannot directly connect to VPC resources without proper tunneling.

**解决方案 (Solution)**
1. Confirm network type of the instance:
   ```bash
   aliyun rds DescribeDBInstanceAttribute --DBInstanceId rm-xxxxx --output cols=NetworkType
   ```
2. If migrating, follow the official VPC migration procedure: first switch to VPC using the console or `ModifyDBInstanceNetworkType` API.
3. Avoid mixing classic and VPC parameters in the same request (e.g., do not specify `VPCId` for a classic instance).

**验证 (Verification)**
- After network alignment, the operation (e.g., adding a read-only instance) succeeds.
- Expected network type consistency in `DescribeDBInstanceAttribute` output.

## 常见问题 (FAQ)

**Q: How do I check if my RDS instance is healthy?**  
A: Use the `DescribeDBInstanceAttribute` API and check the `DBInstanceStatus` field. Healthy instances show `Running`. You can also monitor metrics like CPU utilization, IOPS, and connection count in the CloudMonitor console.

**Q: What permissions are required to troubleshoot RDS API errors?**  
A: At minimum, the RAM user needs `rds:Describe*` permissions for diagnostics. For full troubleshooting (including modifications), attach the `AliyunRDSFullAccess` managed policy or a custom policy granting `rds:*` actions.

**Q: How do I enable detailed logging for RDS API requests?**  
A: Enable SDK-level debug logging by setting environment variables (e.g., `ALIBABA_CLOUD_DEBUG=true`) or configuring the logger in your code. RDS itself does not expose raw API logs, but you can view operation records in ActionTrail.

**Q: Why do I get a 403 error even with correct credentials?**  
A: A 403 error often indicates insufficient permissions rather than invalid credentials. Verify that the RAM user’s policy explicitly allows the specific RDS action (e.g., `rds:CreateBackup`) on the target resource.

**Q: Can I retry a failed API request immediately?**  
A: For idempotent operations (e.g., `Describe*`), yes. For non-idempotent ones (e.g., `CreateDBInstance`), include a unique `ClientToken` to safely retry without duplication. Always respect rate limits to avoid throttling.