---
name: rds-performance_monitoring-troubleshooting
description: |
  This troubleshooting guide helps users diagnose and resolve common performance monitoring issues in ApsaraDB RDS for SQL Server, including high CPU utilization and high I/O throughput. It covers how to use the RDS console, CloudDBA Perf, and Performance Insight features to analyze metrics like QPS, Page_Lookups/sec, IO_Throughput, and average active sessions (AAS), identify inefficient queries, and apply database-level optimizations such as MAXDOP tuning. The guide includes step-by-step procedures for navigating monitoring interfaces, interpreting key performance indicators, and validating fixes.
  Trigger: 问题,troubleshoot,错误,error,FAQ,排查,诊断,fault,resolve,issue,problem,debug,fix,failure,exception,warning,alert,symptom,root cause,analysis,investigation,remediation,workaround,solution,错误排查
---

# ApsaraDB RDS 性能监控 (Performance Monitoring) Troubleshooting Guide

## 问题索引 (Problem Index)

| 问题 | 症状 | 严重程度 | 解决方案概要 |
|------|------|---------|------------|
| High CPU utilization on RDS SQL Server instance | CPU usage consistently >80%, slow query response, high `Scheduler Busy%` | High | Use CloudDBA Perf to analyze AAS and execution plans; optimize queries or adjust MAXDOP |
| High I/O throughput causing performance degradation | Elevated `IO_Throughput_Read_Kb` or `IO_Throughput_Write_kb`, low Page Life Expectancy (PLE) | High | Identify I/O sources via Performance Insight; reschedule backups or optimize data access patterns |
| Missing performance metrics in monitoring dashboard | Key metrics like `Page_Reads` or `Sqlcompilations` not visible in Standard Monitoring | Medium | Enable Autonomy Service and use Custom Metrics to add required counters |

## 问题详解 (Problem Details)

### Problem 1: High CPU Utilization on RDS SQL Server Instance

**症状 (Symptoms)**
- Error message: Not a specific error code, but observable via monitoring: `CPU utilization > 80% for sustained periods`
- Behavior: Queries run slowly, application timeouts increase, high `Scheduler Busy%` in performance charts
- Context: Typically occurs during peak load or after deployment of new queries; often accompanied by high `QPS`, `Page_Lookups/sec`, or `Sqlcompilations`

**原因 (Root Cause)**
- Inefficient SQL queries causing excessive logical reads or recompilations
- Suboptimal execution plans due to parameter sniffing or outdated statistics
- Excessive parallelism leading to `CXPACKET` wait types when `MAXDOP` is too high
- Cache pressure reducing plan reuse, increasing CPU overhead for query compilation

**解决方案 (Solution)**
1. Navigate to the RDS Console > Instance Management > Monitoring & Alerts > Standard Monitoring.
2. In the left navigation pane, go to **Autonomy Service > CloudDBA Perf**.
3. Click the **perInsights** tab. If needed, click **Custom Metrics** (upper-right) to display `CPU Utilization`, `QPS`, `Page_Lookups/sec`, and `Sqlcompilations`.
4. Identify top SQL statements by clicking the hyperlink in the **SQL Hash** column to view **Average Active Sessions (AAS)** statistics.
5. In the same row, click **Analyze** in the **Execution Plan** column to view optimization suggestions in the pop-up panel.
6. Based on findings:
   - Rewrite inefficient queries (e.g., avoid `SELECT *`, add missing indexes)
   - Update table statistics using `UPDATE STATISTICS [table_name]`
   - Adjust the **max degree of parallelism (MAXDOP)** setting:
     ```sql
     EXEC sp_configure 'show advanced options', 1;
     RECONFIGURE;
     EXEC sp_configure 'max degree of parallelism', 4; -- Example: set to 4
     RECONFIGURE;
     ```

**验证 (Verification)**
- Return to the **perInsights** tab and observe reduced CPU utilization (<70%) over 15–30 minutes
- Confirm `Sqlcompilations` and `Page_Lookups/sec` have decreased
- Application response times should improve; no new `CXPACKET` waits in wait statistics

### Problem 2: High I/O Throughput Causing Performance Degradation

**症状 (Symptoms)**
- Error message: No explicit error, but monitoring shows `IO_Throughput_Total_Kb > 80% of instance limit`
- Behavior: Slow data reads/writes, increased latency, low **Page Life Expectancy (PLE)**
- Context: Often coincides with large data imports, index rebuilds, or scheduled backups

**原因 (Root Cause)**
- Heavy read operations (`Page_Reads`) due to full table scans or missing indexes
- Frequent log flushes (`Log_Bytes_Flushed/sec`) from high transaction volume
- Backup processes consuming I/O bandwidth (`Backup_Restore_Throughput/sec`)
- Insufficient buffer pool size relative to workload, causing cache pressure and repeated disk reads

**解决方案 (Solution)**
1. Go to **Instances** in the RDS console and select your region.
2. Click your **instance ID** to open its details page.
3. In the left navigation pane, choose **Autonomy Services > Performance Optimization**.
4. Click the **Performance Insight** tab.
5. Click **Custom metric** (upper-right) and select **I/O Throughput** to display `IO_Throughput_Read_Kb`, `IO_Throughput_Write_kb`, and `IO_Throughput_Total_Kb`.
6. Click **Custom metric** again and add specific counters like `Page_Reads`, `Page_Writes`, and `Log_Bytes_Flushed/sec`.
7. Analyze time correlation:
   - If high I/O aligns with backup windows, reschedule backups to off-peak hours via **Backup Settings**
   - If `Page_Reads` dominates, identify queries causing full scans using **CloudDBA Perf** (as in Problem 1) and add appropriate indexes
   - For high log flushes, consider batching transactions or optimizing commit frequency

**验证 (Verification)**
- After changes, `IO_Throughput_Total_Kb` should drop below 70% of instance capacity
- **Page Life Expectancy (PLE)** should stabilize above 300 seconds
- Application I/O latency metrics (if available) should show improvement

### Problem 3: Missing Performance Metrics in Monitoring Dashboard

**症状 (Symptoms)**
- Error message: N/A
- Behavior: Key performance counters like `Sqlcompilations`, `Page_Reads`, or `Scheduler Busy%` do not appear in the Standard Monitoring or Performance Insight charts
- Context: Occurs when Autonomy Service is disabled or custom metrics are not selected

**原因 (Root Cause)**
- **Autonomy Service** is not enabled on the RDS instance (required for CloudDBA Perf and detailed metrics)
- User has not explicitly added desired metrics via the **Custom Metrics** option
- Instance runs an unsupported version (e.g., SQL Server 2008 R2 with cloud disks does not support Performance Insight)

**解决方案 (Solution)**
1. Ensure the instance meets prerequisites:
   - Must be running **SQL Server 2012 or later**
   - Must **not** be SQL Server 2008 R2 with cloud disks
2. Enable **Autonomy Service**:
   - In the RDS console, go to your instance’s **Basic Information** page
   - If Autonomy Service is disabled, click **Enable** (may require restart)
3. Access monitoring:
   - For CPU-related metrics: Use **CloudDBA Perf > perInsights**
   - For I/O metrics: Use **Performance Insight**
4. Click **Custom Metrics** in the upper-right corner of the monitoring chart
5. Select the missing metrics from the list (e.g., `Sqlcompilations`, `Page_Reads`, `Scheduler Busy%`)

**验证 (Verification)**
- Selected metrics now appear in the monitoring chart
- Data points populate within 1–2 minutes
- Historical data is available for analysis

## 常见问题 (FAQ)

**Q: How do I check if my RDS SQL Server instance supports Performance Insight?**  
A: Performance Insight requires SQL Server 2012 or later. Instances running SQL Server 2008 R2 with cloud disks do not support this feature. Check your engine version in the RDS console under **Basic Information**.

**Q: What permissions are required to access CloudDBA Perf and Performance Insight?**  
A: You need the `AliyunRDSReadOnlyAccess` policy or higher (e.g., `AliyunRDSFullAccess`) attached to your RAM user. Additionally, the instance must have Autonomy Service enabled.

**Q: Why is my Page Life Expectancy (PLE) low, and how can I fix it?**  
A: Low PLE (<300 seconds) indicates memory pressure, often due to insufficient buffer pool or inefficient queries causing excessive physical reads. Optimize queries to reduce full scans, add covering indexes, or consider upgrading to an instance type with more memory.

**Q: Can I automate the detection of high CPU or I/O issues?**  
A: Yes. Set up **Alert Rules** in the RDS console under **Monitoring & Alerts > Alert Rules**. Create rules based on metrics like `CPUUtilization > 80%` or `IO_Throughput_Total_Kb > threshold` to receive notifications via SMS, email, or webhook.

**Q: How do I interpret Average Active Sessions (AAS) in CloudDBA Perf?**  
A: AAS represents the average number of sessions actively consuming database resources (CPU, I/O, waits) over time. An AAS value close to or exceeding the number of vCPUs suggests resource saturation. Drill into top SQL hashes to identify the dominant queries.