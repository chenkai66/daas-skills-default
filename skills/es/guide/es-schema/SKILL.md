---
name: es-schema
description: |
  This guide covers Elasticsearch console operations for index and data management, including creating application schemas from files or templates, configuring online tables, setting entity type priorities, and performing reindexing tasks to import or rebuild data. It provides step-by-step instructions for navigating the Alibaba Cloud Elasticsearch and OpenSearch consoles to manage schema structures, table properties, data ingestion modes, and reindexing workflows using sources like MaxCompute, Apsara RDS, DTS, and API-pushed data.
  Trigger: Elasticsearch console, configure table, console, console operation, dashboard, data import, entity, entity configuration, entity management, entity type, index structure, online configuration, online table, priority settings, reindex, schema, table configuration, table management, table setup, type priority, upload file, 上传文件, 应用结构, 控制台, 操作, 数据导入, 数据迁移, 数据重建, 界面, 管理台, 索引重建, 重建索引, 重索引, 页面
---

# Elasticsearch 索引与数据管理 (Index and Data Management) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 通过文件创建应用结构 (Create Application Schema from File) | Console > Elasticsearch > Application Schemas > Create Schema > Use File | A file with properly configured field names and types must be prepared; Access to the Elasticsearch console | Upload a JSON file to define an OpenSearch application schema quickly |
| 创建应用结构 (Create Application Schema) | Console > OpenSearch > Applications > Create Application | AccessKey ID and Secret configured; Region endpoint identified; PHP SDK downloaded | Create a basic application schema using a template in the OpenSearch console |
| 配置在线表 (Configure Online Table) | Console > Elasticsearch > Online Tables > Configure Table | Elasticsearch instance already created; Access permissions for online table management | Set up a real-time or batch online table with defined schema and retention policy |
| 设置实体类型优先级 (Set Entity Type Priority) | Console > OpenSearch > Entity Management > Priority Settings | None | Configure priority levels (HIGH/MIDDLE/LOW) and sort order for entity types |
| 通过重建索引导入数据 (Import Data by Reindexing) | Console > Elasticsearch > Industry Algorithm Edition > Reindexing | Industry Algorithm Edition instance created; Data sources (Apsara RDS, DTS, MaxCompute, API) configured | Import data into target index via reindexing from various data sources |
| 执行重索引 (Perform Reindexing) | O&M Center > Change History | MaxCompute or API data source configured; Index tables associated | Trigger reindexing with options to restore from index version or incremental data |

## 操作步骤

### 通过文件创建应用结构 (Create Application Schema from File)

**Navigation**: Console > Elasticsearch > Application Schemas > Create Schema > Use File

**Prerequisites**:
- A file with properly configured field names and types must be prepared
- Access to the Elasticsearch console

**Steps**:

1. Select the **Use File** option  
   - Element: **Use File** (button) — main content area

2. Upload the configured file in the panel that appears  
   - Element: **Upload file** (file_input) — upload panel  
   - Notes: The file should contain valid JSON with field definitions as shown in the example.

3. Review the uploaded schema and identify fields framed in red  
   - Element: (visual_indicator) — schema preview area  
   - Notes: Fields framed in red indicate potential incorrect type mappings due to ambiguous values. Adjust their types manually based on business logic.

### 创建应用结构 (Create Application Schema)

**Navigation**: Console > OpenSearch > Applications > Create Application

**Prerequisites**:
- AccessKey ID and AccessKey Secret configured as environment variables
- Region endpoint identified from the console
- Application name and suggestion name defined
- PHP SDK downloaded and extracted

**Steps**:

1. Log on to the console and navigate to the OpenSearch section  
   - Element: **OpenSearch** (link) — left navigation panel

2. Click on **Create Application** to start the setup process  
   - Element: **Create Application** (button) — main content area

3. Select **Create application schema from template** and click Next  
   - Element: **Create application schema from template** (radio) — top-left corner of the form

4. Click **Import template** and upload the downloaded application schema template  
   - Element: **Import template** (button) — upper-left corner  
   - Notes: The template file is available for download from the provided link.

5. Navigate to the **Related downloads** page and download the v3 PHP SDK package  
   - Element: **Related downloads** (link) — left navigation pane

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| AccessKey ID | text_input | Yes | — | Your Alibaba Cloud AccessKey ID used for authentication. |
| AccessKey Secret | text_input | Yes | — | Your Alibaba Cloud AccessKey Secret used for authentication. |
| Endpoint | text_input | Yes | — | The region-specific endpoint for your OpenSearch application. |
| Application Name | text_input | Yes | — | The name of the OpenSearch application you are creating. |
| Suggestion Name | text_input | No | — | Optional name for the auto-suggest feature in the application. |
| Debug Mode | checkbox | No | Enabled, Disabled | Enables detailed debug information for troubleshooting. |

### 配置在线表 (Configure Online Table)

**Navigation**: Console > Elasticsearch > Online Tables > Configure Table

**Prerequisites**:
- Elasticsearch instance already created
- Access permissions for online table management
- Basic understanding of data schema design

**Steps**:

1. Navigate to the **Online Tables** section in the Elasticsearch console  
   - Element: **Online Tables** (link) — left navigation panel

2. Click on **Create New Table** to start configuration  
   - Element: **Create New Table** (button) — top-right corner  
   - Notes: Ensure you are in the correct region before proceeding.

3. Enter the table name and select the data retention period  
   - Element: **Table Name** (text_input) — main content area  
   - Notes: Table names must be unique within the instance.

4. Define the schema by adding fields with their data types  
   - Element: **Add Field** (button) — form section  
   - Notes: Supported types include string, integer, float, date, and boolean.

5. Set the data ingestion mode to real-time or batch  
   - Element: **Data Ingestion Mode** (dropdown) — form section  
   - Notes: Real-time mode enables immediate query availability.

6. Review settings and click **Confirm** to finalize configuration  
   - Element: **Confirm** (button) — bottom of form  
   - Notes: A confirmation dialog will appear before creation.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Table Name | text_input | Yes | — | Unique identifier for the online table. Must follow naming conventions. |
| Data Retention Period | dropdown | Yes | 7 days, 30 days, 90 days, Custom | Number of days to retain data before automatic deletion. |
| Data Ingestion Mode | radio | Yes | Real-time, Batch | Determines how data is processed and made available for queries. |
| Schema Definition | form_field | Yes | — | Define the structure of the table with field names and types. |

### 设置实体类型优先级 (Set Entity Type Priority)

**Navigation**: Console > OpenSearch > Entity Management > Priority Settings

**Prerequisites**:
- 无

**Steps**:

1. Locate the entity type configuration section in the console  
   - Element: **Entity Management** (menu) — left navigation panel

2. Edit or add a new entity type entry  
   - Element: **Add Entity Type** (button) — top of entity list

3. Fill in the required fields for tag, label, priority, and optional order number  
   - Element: **tag**, **label**, **priority**, **order** (text_input / dropdown / number_input) — entity form

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| tag | text_input | Yes | — | The internal English name of the entity type. |
| priority | dropdown | Yes | HIGH, MIDDLE, LOW | The priority level. Valid values: HIGH, MIDDLE, and LOW. |
| order | number_input | No | — | Items with the same priority are sorted in ascending order by number. The default priority is 0. |
| label | text_input | Yes | — | The name of the entity type. |

### 通过重建索引导入数据 (Import Data by Reindexing)

**Navigation**: Console > Elasticsearch > Industry Algorithm Edition > Reindexing

**Prerequisites**:
- An instance of Industry Algorithm Edition must be created
- Data sources such as Apsara RDS, DTS, MaxCompute, or OpenSearch must be configured
- API access permissions for pushing data

**Steps**:

1. Navigate to the **Industry Algorithm Edition** section in the console  
   - Element: **Industry Algorithm Edition** (menu) — left navigation panel

2. Click on **Reindexing** to open the reindexing management page  
   - Element: **Reindexing** (link) — main content area

3. Select the type of reindexing action (manual or scheduled) from the dropdown  
   - Element: **Action Type** (dropdown) — top-right corner  
   - Notes: Available options: Manual Reindexing, Scheduled Reindexing, Manual Document Clearing, Offline Changes

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Application Type | dropdown | Yes | Industry Algorithm Edition | Specifies the application context for the reindexing task. |
| Data Source | dropdown | Yes | Incremental data from Apsara RDS and incremental data from DTS, Data from the Apsara RDS data source and data pushed by API, Data from the Apsara RDS data source, incremental data from DTS, and data pushed by API, Full data from MaxCompute and incremental data pushed by API, No data source (data being pushed by API) | Defines the source of data used during reindexing. |
| Reindexing Mode | radio | Yes | Reindexing only, Re-importing data and reindexing | Determines whether only indexing is performed or full data re-import is included. |

### 执行重索引 (Perform Reindexing)

**Navigation**: O&M Center > Change History

**Prerequisites**:
- A MaxCompute data source configured
- An API data source available
- Index tables associated with the selected data source

**Steps**:

1. Select a partition for a MaxCompute data source  
   - Element: **partition** (dropdown) — in the reindexing configuration panel

2. Set the **Data Source** parameter based on business requirements  
   - Element: **Data Source** (dropdown) — in the reindexing configuration panel  
   - Notes: Options include 'No data found' and 'Restore Data from Index'

3. Specify the timestamp for incremental data time range when Data Source is set to No data found  
   - Element: **timestamp** (text_input) — in the incremental data settings section  
   - Notes: Maximum of three days of incremental data can be restored

4. Select an index version to restore data from when Data Source is set to Restore Data from Index  
   - Element: **index version** (dropdown) — in the restore data section  
   - Notes: Refer to external documentation for details on available versions

5. Trigger reindexing  
   - Element: **Start Reindexing** (button) — bottom of the configuration form

6. View reindexing progress in the O&M Center  
   - Element: **O&M Center > Change History** (link) — left-side navigation pane  
   - Notes: Displays real-time status and logs of ongoing reindexing tasks

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Data Source | dropdown | Yes | No data found, Restore Data from Index | Specifies the source of data for reindexing. Choose based on whether you want to restore incremental data or use an existing index version. |
| Partition | dropdown | No | — | Select a specific partition from the MaxCompute data source for reindexing. |
| Timestamp | text_input | No | — | Define the start time for incremental data restoration. Only data from the previous three days is supported. |
| Index Version | dropdown | No | — | Choose the version of the index from which to restore data. Available versions depend on prior indexing operations. |

## 常见问题

Q: Where do I find the option to upload a schema file?
A: Navigate to Console > Elasticsearch > Application Schemas > Create Schema, then click the **Use File** button in the main content area.

Q: What happens if I leave the Suggestion Name field empty when creating an application?
A: The auto-suggest feature will not be enabled for the application, but the core search functionality will still work normally.

Q: Can I change the Data Retention Period after creating an online table?
A: No, the data retention period is fixed at creation time and cannot be modified afterward. You would need to create a new table with the desired retention setting.

Q: Why are some fields highlighted in red after uploading a schema file?
A: Red-framed fields indicate ambiguous type mappings—typically because sample values could correspond to multiple data types (e.g., "123" could be string or integer). You must manually confirm the correct type based on your business logic.

Q: What data sources are supported for reindexing in the Industry Algorithm Edition?
A: Supported sources include Apsara RDS, DTS (incremental), MaxCompute (full), OpenSearch, and API-pushed data. The exact combination depends on your application configuration and triggering action (manual vs. scheduled).