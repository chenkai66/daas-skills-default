---
name: eb-data_integration-guide
description: |
  This guide covers step-by-step console operations for EventBridge 数据集成 (Data Integration), including creating OSS sink connectors and backing up data to Elasticsearch, MaxCompute, and OSS. It provides navigation paths, prerequisites, UI element references, form field details, and automation hints for browser-based workflows.
  Trigger: 控制台, console, 操作, dashboard, 界面, 管理台, 页面, data integration console, CDC configuration UI, Elasticsearch, MaxCompute, OSS, OSS sink connector, PostgreSQL source setup, backup configuration, backup strategy, data archiving, data backup, data persistence, data protection, disaster recovery, 备份策略, 备份配置, 数据保护, 数据备份, 数据归档, 数据持久化, 灾难恢复
---

# EventBridge 数据集成 (Data Integration) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 创建OSS目标连接器 (Create OSS Sink Connector) | EventBridge > Streaming > Task List > Create Task | An OSS bucket must be created; OSS bucket should not be deleted during task runtime; OSS storage class must be Standard or IA | Create a connector to stream Kafka topic data to an OSS bucket with configurable batching, compression, and partitioning |
| 备份数据到Elasticsearch (Back up Data to Elasticsearch) | Console > EventBridge > Data Backup > Back up data to Elasticsearch | EventBridge activated with RAM permissions; Function Compute activated; Elasticsearch resources purchased | Synchronize event data to Elasticsearch for full-text search and message body retrieval |
| 备份数据到MaxCompute (Back up Data to MaxCompute) | Console > EventBridge > Data Backup > Back up data to MaxCompute | EventBridge activated with RAM permissions; Function Compute activated; MaxCompute activated | Back up message data to MaxCompute for cost-effective batch analysis and processing |
| 备份数据到OSS (Back up Data to OSS) | Console > EventBridge > Data Backup > Back Up Data to OSS | EventBridge activated with RAM permissions; Function Compute activated; OSS activated | Archive and store event data in OSS for long-term retention and low-cost storage |

## 操作步骤

### 创建OSS目标连接器 (Create OSS Sink Connector)

**Navigation**: EventBridge > Streaming > Task List > Create Task

**Prerequisites**:
- An OSS bucket must be created
- The specified OSS bucket should not be deleted while the task is running
- The OSS storage class should be Standard or IA

**Steps**:

1. Navigate to the **Task List** page  
   - Element: **Menu Cascade** (menu) — left navigation pane

2. Click **Create Task**  
   - Element: **Create Task** (button) — top of the Task List page

3. In the setup wizard, configure the OSS bucket  
   - Element: **OSS Bucket** (text_input) — first field in the wizard  
   - Notes: Ensure the bucket exists and will remain available during task execution

4. Set the **Save Path** for object organization  
   - Element: **Save Path** (text_input) — supports time variables (e.g., `YYYY/MM/dd/HH`) and JsonPath for custom partitioning

5. Configure **Batch Aggregation File Size**  
   - Element: **Batch Aggregation File Size** (text_input) — value must be between 1 and 1024 MB

6. Configure **Batch Aggregation Time Window**  
   - Element: **Batch Aggregation Time Window** (text_input) — value must be between 1 and 1440 minutes

7. Select **File Compression** method  
   - Element: **File Compression** (dropdown) — options include No compression, GZIP, Snappy, Zstd

8. Choose **File Content** delivery mode  
   - Element: **File Content** (dropdown) — options: Full data or Extract data

9. Click **Save** to create the task  
   - Element: **Save** (button) — bottom of the setup wizard

10. Start the task from the Task List  
    - Element: **Start Task** (button) — row action in the Task List table  
    - Notes: The task may take 30 to 60 seconds to transition to Running status

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| OSS Bucket | text_input | Yes | — | The created OSS bucket name |
| Save Path | text_input | Yes | — | Object path with support for time variables and JsonPath rules |
| Batch Aggregation File Size | number_input | Yes | 1–1024 | File size threshold (MB) before flush; default: 5 |
| Batch Aggregation Time Window | number_input | Yes | 1–1440 | Time window (minutes) before forced flush; default: 1 |
| File Compression | dropdown | Yes | No compression, GZIP, Snappy, Zstd | Compression algorithm for output files |
| File Content | dropdown | Yes | Full data, Extract data | Whether to deliver entire event or extracted fields |

### 备份数据到Elasticsearch (Back up Data to Elasticsearch)

**Navigation**: Console > EventBridge > Data Backup > Back up data to Elasticsearch

**Prerequisites**:
- EventBridge is activated and required permissions granted to a RAM user
- Function Compute is activated
- Elasticsearch resources are purchased

**Steps**:

1. Log in to the EventBridge console  
   - Element: **Resource Distribution** (section) — overview landing area

2. Navigate to **Data Backup**  
   - Element: **Data Backup** (menu) — under the EventBridge section in left navigation

3. Select **Back up data to Elasticsearch**  
   - Element: **Back up data to Elasticsearch** (link) — within the Data Backup page

4. Follow the guided workflow to configure the backup task  
   - Notes: The system uses Function Compute as an intermediary; ensure your RAM user has permissions for FC, EventBridge, and Elasticsearch

5. Review and confirm the backup configuration  
   - Element: **Confirm** (button) — final step in the setup flow

6. Monitor task status in the **Backup Tasks** list  
   - Notes: Initial sync may take several minutes; check Elasticsearch cluster for indexed documents

### 备份数据到MaxCompute (Back up Data to MaxCompute)

**Navigation**: Console > EventBridge > Data Backup > Back up data to MaxCompute

**Prerequisites**:
- EventBridge is activated and required permissions granted to a RAM user
- Function Compute is activated
- MaxCompute is activated

**Steps**:

1. Access the EventBridge console  
   - Element: **Console** (link) — via Alibaba Cloud homepage or direct URL

2. Go to **Data Backup** section  
   - Element: **Data Backup** (menu) — left-side navigation under EventBridge

3. Click **Back up data to MaxCompute**  
   - Element: **Back up data to MaxCompute** (link) — listed option on the Data Backup page

4. Complete the MaxCompute project and table configuration  
   - Notes: You must specify an existing MaxCompute project and target table schema

5. Authorize data transfer via Function Compute  
   - Notes: Ensure your account has `AliyunEventBridgeFullAccess`, `AliyunFCInvocationAccess`, and `AliyunODPSFullAccess`

6. Submit the backup job  
   - Element: **Submit** (button) — final confirmation step

7. Track job progress in the **Data Backup Tasks** view  
   - Notes: Data appears in MaxCompute after initial processing delay

### 备份数据到OSS (Back up Data to OSS)

**Navigation**: Console > EventBridge > Data Backup > Back Up Data to OSS

**Prerequisites**:
- EventBridge is activated and required permissions granted to a RAM user
- Function Compute is activated
- OSS is activated

**Steps**:

1. Open the EventBridge console  
   - URL: https://eventbridge.console.aliyun.com

2. Navigate to **Data Backup**  
   - Element: **Data Backup** (menu) — in the left navigation panel

3. Choose **Back Up Data to OSS**  
   - Element: **Back Up Data to OSS** (link) — visible option on the Data Backup page

4. Select or create an OSS bucket for archival  
   - Notes: Bucket must be in the same region as your EventBridge instance

5. Define the **Object Key Prefix** (optional)  
   - Supports time-based partitioning like `events/YYYY/MM/dd/`

6. Configure retention and lifecycle policies if needed  
   - Notes: Managed separately in OSS console after backup setup

7. Confirm and deploy the backup task  
   - Element: **Deploy** (button) — initiates the Function Compute-backed pipeline

8. Verify data delivery in the OSS console  
   - Notes: Objects appear as JSONL or compressed files based on configuration

## 常见问题

Q: Where can I find the OSS sink connector creation interface in the EventBridge console?
A: Navigate to EventBridge > Streaming > Task List, then click "Create Task". Select OSS as the destination type in the setup wizard.

Q: What happens if I delete the OSS bucket while an OSS sink connector is running?
A: The connector will fail and enter an error state. The documentation explicitly states that the OSS bucket must not be deleted during task runtime.

Q: Can I modify the Save Path or compression settings after creating an OSS sink connector?
A: Yes, you can edit most parameters by clicking the "Edit" action on the Task List page, but the task must be stopped first before making changes.

Q: Do I need to manually create Function Compute services for data backup to Elasticsearch/MaxCompute/OSS?
A: No, the EventBridge console automatically provisions and manages the required Function Compute resources when you configure a backup task through the guided UI.

Q: What permissions does my RAM user need to perform data integration operations?
A: Your RAM user needs permissions for EventBridge (AliyunEventBridgeFullAccess), Function Compute invocation (AliyunFCInvocationAccess), and full access to the target service (e.g., AliyunOSSFullAccess, AliyunElasticsearchFullAccess, or AliyunODPSFullAccess).