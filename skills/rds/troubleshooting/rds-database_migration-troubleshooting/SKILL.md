---
name: rds-database_migration-troubleshooting
description: |
  This troubleshooting guide helps users diagnose and resolve common issues encountered during ApsaraDB RDS database migration using Data Transmission Service (DTS). It covers discrepancies in migration row counts, change tracking errors, and related diagnostic scenarios. The guide explains root causes, provides step-by-step solutions, and answers frequently asked questions about migration behavior and log messages.
  Trigger: 问题,troubleshoot,error,错误,排查,FAQ,诊断,故障,报错,失败,DTS migration,completed count,change tracking,client partition,迁移差异,行数不一致,变更跟踪,空分区,灾备切换,数据同步,迁移完成计数,总数估算,MySQL estimate,active client,partition balance
---

# ApsaraDB RDS 数据库迁移 (Database Migration) Troubleshooting Guide

## 问题索引 (Problem Index)

| 问题 | 症状 | 严重程度 | 解决方案概要 |
|------|------|---------|------------|
| DTS 迁移完成行数超过总数 | `The number of completed rows in the migration details exceeds the total count` | Low | Understand that the total count is an initial MySQL estimate later updated to actual value |
| 变更跟踪日志显示 client partition is empty | `client partition is empty, wait partition balance` in DTS logs | Low | Recognize this as expected behavior during automatic client failover |
| 多客户端使用相同变更跟踪 ID 导致分区冲突 | Unexpected data switching or log warnings during change tracking | Medium | Ensure only one active client uses a given change tracking ID at a time |

## 问题详解 (Problem Details)

### Problem 1: DTS 迁移完成行数超过总数 (Completed Row Count Exceeds Total Count)

**症状 (Symptoms)**
- Error message: `The number of completed rows in the migration details exceeds the total count`
- Behavior: In the DTS migration task details page, the "Completed" row count is greater than the "Total" row count
- Context: Typically observed after a full data migration from a MySQL-based RDS instance completes

**原因 (Root Cause)**
- The "Total" count displayed during migration is an initial estimate provided by MySQL’s `INFORMATION_SCHEMA.TABLES` or similar metadata queries.
- After migration finishes, DTS updates the total count to reflect the actual number of rows processed, which may be higher than the original estimate due to concurrent writes or inaccurate table statistics.

**解决方案 (Solution)**
1. No action is required—this behavior is normal and does not indicate data loss or corruption.
2. To verify data integrity, compare source and target databases using checksum tools or row-count validation on individual tables:
   ```bash
   # Example: Compare row counts for a specific table
   mysql -h <source_host> -u <user> -p -e "SELECT COUNT(*) FROM your_db.your_table;"
   mysql -h <target_host> -u <user> -p -e "SELECT COUNT(*) FROM your_db.your_table;"
   ```
3. For critical migrations, enable data verification in DTS settings before starting the task (if supported by your DTS version).

**验证 (Verification)**
- Confirm that both source and target databases contain identical data.
- The discrepancy in counts should disappear once the migration is fully complete and DTS refreshes the total to the actual value.
- Expected behavior: Final completed count equals actual row count; initial "total" was just an estimate.

### Problem 2: 变更跟踪日志显示 client partition is empty (Client Partition Is Empty in Change Tracking Logs)

**症状 (Symptoms)**
- Error message: `client partition is empty, wait partition balance`
- Behavior: This message appears repeatedly in DTS change tracking logs; data consumption may pause temporarily
- Context: Occurs during ongoing change tracking when multiple clients connect using the same change tracking ID

**原因 (Root Cause)**
- DTS change tracking supports high availability through built-in disaster recovery.
- When multiple clients use the same change tracking ID, DTS designates one as the active client.
- If the active client becomes unresponsive, DTS automatically switches data delivery to another available client.
- During this switchover, the new client may temporarily report `client partition is empty` while waiting for partition rebalancing.

**解决方案 (Solution)**
1. Understand that this message is **by design** and does not indicate a failure.
2. Ensure that only one application instance actively consumes data using a given change tracking ID at any time to avoid unnecessary failovers.
3. If you intentionally run multiple consumers (e.g., for redundancy), implement proper coordination so only one processes data at a time.
4. Monitor the DTS console for task status—no manual intervention is needed if the task remains in "Running" state.

**验证 (Verification)**
- Check that the DTS change tracking task status remains "Running" in the ApsaraDB RDS or DTS console.
- Confirm that downstream applications eventually receive all change records without gaps.
- Expected behavior: The log message appears briefly during failover but stops once a new active client is established.

### Problem 3: 多客户端使用相同变更跟踪 ID 导致分区冲突 (Partition Conflicts from Duplicate Change Tracking IDs)

**症状 (Symptoms)**
- Unpredictable data delivery: some changes appear duplicated or missed
- Frequent `client partition is empty` messages in logs
- Behavior: Applications using change tracking show inconsistent or delayed data

**原因 (Root Cause)**
- Each DTS change tracking task assigns data partitions to connected clients.
- Using the same change tracking ID across multiple clients triggers DTS’s disaster recovery logic, causing automatic client switching.
- This leads to unstable partition assignment and potential data processing anomalies.

**解决方案 (Solution)**
1. Assign a unique change tracking ID to each independent consumer application.
2. If high availability is required, implement application-level leader election (e.g., using ZooKeeper or etcd) so only one instance acts as the active consumer.
3. Review your application deployment configuration to ensure no accidental duplication of change tracking credentials.
4. In the DTS console, check the "Consumer Group" or client connection list (if available) to identify duplicate connections.

**验证 (Verification)**
- Run only one consumer with a given change tracking ID and confirm stable log output without `partition is empty` messages.
- Validate end-to-end data flow by inserting test records and verifying they appear exactly once in the target system.
- Expected behavior: Consistent, gap-free change stream with no unexpected client switches.

## 常见问题 (FAQ)

**Q: Why does the total row count in DTS migration change after completion?**  
A: The initial "total" count is an estimate from MySQL metadata. After migration finishes, DTS updates it to the actual number of rows processed, which may be higher due to concurrent writes or outdated table statistics. This is normal and does not affect data accuracy.

**Q: Is the 'client partition is empty' error harmful to my data pipeline?**  
A: No. This message indicates DTS is performing automatic failover between clients using the same change tracking ID. It is part of the built-in disaster recovery mechanism and does not cause data loss. However, it’s best practice to use one active client per change tracking ID.

**Q: How can I prevent unexpected client switching in DTS change tracking?**  
A: Ensure only one application instance actively consumes data using a specific change tracking ID at any time. If you need redundancy, implement application-level coordination to designate a single active consumer.

**Q: How do I verify data consistency after a DTS migration?**  
A: Use SQL queries to compare row counts and checksums between source and target databases. For critical tables, consider using third-party tools like `pt-table-checksum` (for MySQL) or enable DTS’s built-in data verification feature if available in your region and version.

**Q: What permissions are required to view DTS migration details and logs?**  
A: Your Alibaba Cloud account must have the `AliyunDTSReadOnlyAccess` or equivalent custom policy granting read access to DTS tasks, including `dts:DescribeMigrationJobs` and `dts:DescribeSynchronizationJobs`. Full troubleshooting may require `AliyunDTSFullAccess`.