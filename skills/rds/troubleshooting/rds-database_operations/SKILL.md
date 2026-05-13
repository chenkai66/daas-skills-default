---
name: rds-database_operations
description: |
  This troubleshooting guide helps users diagnose and resolve common issues related to ApsaraDB RDS database operations, including server errors (e.g., 500 InternalError, ServiceUnavailable), read/write splitting verification failures, connection problems, permission denied errors, timeouts, and SQL audit discrepancies. It covers error code interpretation, validation of routing behavior in read/write splitting setups, and diagnostic procedures using internal SQL statements and audit logs.
  Trigger: error,错误,problem,问题,troubleshoot,排查,diagnose,诊断,FAQ,失败,failure,报错,connection refused,timeout,permission denied,rate limit,throttling,invalid request,resource not found,404,500,server error,authentication failed,SQL审计,主从同步,只读实例,延迟问题,性能问题,读写分离验证,权重分布,效果验证
---

# ApsaraDB RDS 数据库操作 (Database Operations) Troubleshooting Guide

## 问题索引 (Problem Index)

| 问题 | 症状 | 严重程度 | 解决方案概要 |
|------|------|---------|------------|
| Server returns 500 InternalError or ServiceUnavailable | HTTP status 500 with `InternalError` or `ServiceUnavailable` | High | Check service health and retry; contact support if persistent |
| Read/write splitting not working as expected | All queries routed to master despite read-only instances | Medium | Use SQL audit logs or `/*PROXY_INTERNAL*/show last route;` to verify routing |
| Connection refused or timeout during database access | `connection refused`, `timeout`, or hanging queries | Medium | Validate network connectivity, security group rules, and endpoint configuration |

## 问题详解 (Problem Details)

### Problem 1: Server Returns 500 InternalError or ServiceUnavailable

**症状 (Symptoms)**
- Error message: `InternalError` or `ServiceUnavailable`
- Behavior: API or console operation fails with HTTP status code 500
- Context: Occurs during instance management, backup, or configuration changes

**原因 (Root Cause)**
- Temporary backend service failure or resource unavailability in the ApsaraDB RDS control plane
- High system load or internal component malfunction

**解决方案 (Solution)**
1. Wait a few minutes and retry the operation.
2. If the issue persists beyond 10 minutes, check the [ApsaraDB RDS service health dashboard](https://status.aliyun.com/) for ongoing incidents.
3. Contact Alibaba Cloud Support with the request ID and timestamp for further diagnosis.

**验证 (Verification)**
- Retry the same operation successfully
- Confirm HTTP response status is 2xx instead of 500

### Problem 2: Read/Write Splitting Not Working as Expected

**症状 (Symptoms)**
- Error message: None (silent misrouting)
- Behavior: Read queries are executed on the master instance instead of read-only instances
- Context: After enabling read/write splitting, performance does not improve or read-only instances show no traffic

**原因 (Root Cause)**
- Client connected directly to the master endpoint instead of the read/write splitting VIP
- Transactional context forcing all statements to master (e.g., within a transaction)
- Misconfigured weight distribution for read-only instances

**解决方案 (Solution)**
1. Ensure your application connects to the **read/write splitting endpoint** (not the primary instance endpoint).
2. Use SQL audit logs to compare execution counts:
   - Navigate to **RDS Console > SQL Audit > Query Logs**
   - Filter by time range and compare `SELECT` statement counts between master and read-only instances
3. Alternatively, use the internal SQL statement to inspect routing:
   ```sql
   /*PROXY_INTERNAL*/show last route;
   ```
   Execute this immediately after a `SELECT` query via the read/write splitting VIP.
4. Verify that read-only instances have non-zero weights in the read/write splitting configuration.

**验证 (Verification)**
- In SQL audit logs, observe `SELECT` queries appearing on read-only instance IDs
- Running `/*PROXY_INTERNAL*/show last route;` after a `SELECT` returns a read-only instance ID (e.g., `rr-xxx`)
- Example output:
  ```text
  +-------------------+-----------+
  | Instance          | Type      |
  +-------------------+-----------+
  | rr-bp1w3j8x9k123  | ReadOnly  |
  +-------------------+-----------+
  ```

### Problem 3: Connection Refused or Timeout During Database Access

**症状 (Symptoms)**
- Error message: `connection refused`, `timeout`, or `Can't connect to MySQL server`
- Behavior: Application fails to establish a database connection
- Context: After instance creation, IP whitelist update, or network change

**原因 (Root Cause)**
- Security group or IP whitelist does not include the client’s IP address
- Incorrect endpoint or port used in connection string
- Network ACLs or VPC routing misconfiguration

**解决方案 (Solution)**
1. Confirm you are using the correct **public or private endpoint** from the RDS console under **Database Connection**.
2. Add your client’s public IP (or VPC CIDR for internal access) to the RDS **IP whitelist**:
   - Go to **RDS Console > Data Security > IP Whitelist**
   - Edit the default or custom whitelist group to include your IP/CIDR
3. For VPC-connected clients, ensure the ECS instance and RDS instance are in the same region and VPC.
4. Test connectivity using `telnet` or `mysql` client:
   ```bash
   telnet <rds-endpoint> 3306
   ```
   or
   ```bash
   mysql -h <rds-endpoint> -u <username> -p --port=3306
   ```

**验证 (Verification)**
- `telnet` succeeds with a connected session
- `mysql` client connects without error and shows the MySQL prompt
- Application logs show successful database handshake

## 常见问题 (FAQ)

**Q: How do I verify that read/write splitting is correctly routing queries?**
A: Use either SQL audit logs to compare query distribution across instances, or execute `/*PROXY_INTERNAL*/show last route;` immediately after a SELECT statement when connected via the read/write splitting VIP. The output will show which instance handled the last query.

**Q: What permissions are required to view SQL audit logs or manage read/write splitting?**
A: You need the `AliyunRDSReadOnlyAccess` or `AliyunRDSFullAccess` policy attached to your RAM user. Custom policies must include `rds:DescribeSQLLogRecords` and `rds:ModifyReadWriteSplittingConnection`.

**Q: Why do all my queries go to the master even with read/write splitting enabled?**
A: This typically occurs if you're connected to the primary instance endpoint instead of the read/write splitting endpoint. Additionally, transactions, prepared statements, or certain SQL patterns (e.g., `SELECT ... FOR UPDATE`) force routing to the master.

**Q: How can I troubleshoot a 500 InternalError from the RDS API?**
A: First retry the request after a short delay. If it persists, check the Alibaba Cloud service health status page. Collect the request ID from the error response and provide it to Alibaba Cloud Support for backend log analysis.

**Q: Where can I find detailed error codes for RDS server errors?**
A: Refer to the official "Server error code table" in the ApsaraDB RDS API Reference documentation, which maps error codes like `InternalError` and `ServiceUnavailable` to HTTP status codes and root causes.