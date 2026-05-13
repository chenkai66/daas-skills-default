---
name: rds-storage
description: |
  This guide covers step-by-step console operations for using the Storage Analysis feature in ApsaraDB RDS for PostgreSQL. It explains how to navigate to the storage analysis interface, interpret storage metrics, and identify space-consuming database objects such as tables and indexes. The feature helps monitor disk usage, detect table bloat, track growth trends, and prevent storage-related service disruptions.  
  Trigger: 控制台,console,操作,界面,管理台,dashboard,页面,存储分析,磁盘使用,空间分析,table size,index size,storage usage,disk space,database size,object size,storage breakdown,capacity planning,storage analysis,table bloat,space usage monitoring,storage exceptions,pg_repack extension
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [优化数据库性能](../../intent/rds-optimize-performance/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# ApsaraDB RDS 存储分析 (Storage Analysis) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 分析存储使用情况 (Analyze Storage Usage) | Console > RDS > Instances > [Instance ID] > Autonomy Service > Diagnostics > Storage Analysis | An ApsaraDB RDS for PostgreSQL instance running High-availability Edition | View storage consumption by tables, indexes, and databases; detect anomalies like table bloat |

## 操作步骤

### 分析存储使用情况 (Analyze Storage Usage)

**Navigation**: Console > RDS > Instances > [Instance ID] > Autonomy Service > Diagnostics > Storage Analysis

**Prerequisites**:
- An ApsaraDB RDS for PostgreSQL instance running High-availability Edition

**Steps**:

1. Go to the Instances page and select the region where your instance resides, then click the instance ID  
   - Element: **Instances** (link) — top navigation bar  
   - Notes: Ensure you are in the correct region before selecting the instance.

2. Navigate to the Autonomy Service > Diagnostics section in the left-side navigation pane  
   - Element: **Autonomy Service** (menu) — left-side navigation panel  

3. Click the Storage Analysis tab  
   - Element: **Storage Analysis** (tab) — main content area  

4. Review metrics on the Storage Overview and Data Space tabs  
   - Element: **Storage Overview** (tab) — main content area  
   - Notes: Move pointer over the icon to see details for each metric. The **Data Space** tab shows breakdowns by database and table.

**Form Fields**: None

## 常见问题

Q: Where can I access the Storage Analysis feature for my RDS PostgreSQL instance?
A: You can access it via Console > RDS > Instances > [Your Instance ID] > Autonomy Service > Diagnostics > Storage Analysis. The feature is only available for High-availability Edition RDS for PostgreSQL instances.

Q: What information does the Storage Overview tab display?
A: The Storage Overview tab shows total disk usage, data space, log space, and temporary file usage. Hover over the info icon next to each metric to see detailed definitions and potential alerts.

Q: Can I identify which tables are consuming the most space?
A: Yes. After opening Storage Analysis, switch to the **Data Space** tab to see a ranked list of databases and tables by size, including index and toast table contributions.

Q: Does this feature support automatic remediation of table bloat?
A: No, the Storage Analysis feature only provides diagnostics and visibility. To reclaim space from bloated tables, you may need to manually run `VACUUM FULL` or use the **pg_repack** extension, which must be enabled separately.

Q: Is there a delay in storage data updates?
A: Storage metrics are typically updated every few minutes. Real-time changes may not appear immediately after large data operations.