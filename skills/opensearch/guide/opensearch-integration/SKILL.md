---
name: opensearch-integration
description: |
  This guide covers step-by-step console operations for configuring data sources in OpenSearch Data Management, including sharded RDS/PolarDB databases, cross-region data connections via DTS, and MaxCompute integration. It provides navigation paths, UI element references, form parameters, and prerequisites for each operation.
  Trigger: 控制台, console, 操作, 界面, 管理台, dashboard, 页面, 数据源, RDS, PolarDB, MaxCompute, 跨区域, 分库分表, data source, sharding, cross-region, DTS, schema mapping, field configuration, application setup
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [管理数据源](../../intent/opensearch-manage-sources/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# OpenSearch 数据管理 (Data Management) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前置条件 | 说明 |
|------|-----------|---------|------|
| 配置分库分表数据源 (Configure Sharded Data Source) | Console > OpenSearch > Application > Configure Application | - OpenSearch High-performance Search Edition or Industry Algorithm Edition application<br>- Accessible ApsaraDB RDS or PolarDB instance<br>- RDS instance ID, database name, username, password | Configures a unified data source from multiple sharded tables in RDS or PolarDB |
| 连接跨区域数据源 (Connect Cross-Region Data Source) | Console > OpenSearch > Data Sources > Connect Data Source | - ApsaraDB RDS or PolarDB instance in the same region as OpenSearch<br>- DTS service activated<br>- Database account with DDL and DML permissions | Connects to RDS/PolarDB instances in different regions using DTS for data migration |
| 配置MaxCompute数据源 (Configure MaxCompute Data Source) | Console > OpenSearch > Applications > Configure Application > Use Data Source > Select Data Source > MaxCompute | - MaxCompute project under the same Alibaba Cloud account<br>- Valid AccessKey ID and Secret for the account or RAM user | Integrates MaxCompute tables as a data source for OpenSearch indexing |

## 操作步骤

### 配置分库分表数据源 (Configure Sharded Data Source)

**Navigation**: Console > OpenSearch > Application > Configure Application

**Prerequisites**:
- An OpenSearch High-performance Search Edition or OpenSearch Industry Algorithm Edition application
- An ApsaraDB RDS or PolarDB instance accessible from OpenSearch
- The RDS instance ID, database name, username, and password for the database connection

**Steps**:

1. On the Application page, click **Modify Offline Application** or **Configure Application**
   - Element: **Modify Offline Application** (button) — located on the Application page
   - Notes: This opens the application configuration workflow

2. In the Application Schema step, set the method to use a data source
   - Element: **Application Schema Creation Method** (dropdown) — in the Application Schema section
   - Notes: Select "Use Data Source" from the dropdown options

3. Choose your database type in the Connect to Database panel
   - Element: **Data Source Type** (dropdown) — in the Connect to Database panel
   - Notes: Options include "RDS" and "PolarDB"

4. Enter connection details and establish the database link
   - Element: **Connect** (button) — in the Connect to Database dialog
   - Notes: Provide RDS Instance ID, Database Name, Username, and Password before clicking

5. Select a representative table shard for initial schema mapping
   - Element: **Select Table** (dropdown) — under the Select Table parameter
   - Notes: This table defines the base schema for all shards

6. Adjust the schema and designate a primary key
   - Element: **Edit Schema** (button) — in the Schema adjustment section
   - Notes: Only INT or LITERAL fields can be used as primary keys

7. Configure search-related fields
   - Element: **Configure Fields** (button) — in the Field configuration section
   - Notes: Define index fields, attribute fields, and default display fields

8. Update the data source to include all table shards
   - Element: **Edit** (button) — in the Actions column of the data source list
   - Notes: This allows you to expand from a single table to multiple shards

9. Specify a wildcard pattern to capture all relevant tables
   - Element: **Select Data Source** (text_input) — in the Select Data Source panel
   - Notes: Use a prefix and wildcard character (e.g., `table_*`) and press Enter

10. Finalize and build the application version
    - Element: **Complete** (button) — in the Version build section
    - Notes: After clicking, the system builds the new version with the sharded data source

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Application Schema Creation Method | dropdown | Yes | Use Data Source, Create Schema Manually | Specifies how the application schema is created |
| Data Source Type | dropdown | Yes | RDS, PolarDB | Selects the type of data source to connect to |
| RDS Instance ID | text_input | Yes | — | The ID of the ApsaraDB RDS instance |
| Database Name | text_input | Yes | — | The name of the database to connect to |
| Username | text_input | Yes | — | The username for the database connection |
| Password | text_input | Yes | — | The password for the database connection |
| Select Table | dropdown | Yes | — | Selects a representative table shard for schema mapping |
| Primary Key | dropdown | Yes | — | Designates the primary key field for the table |

### 连接跨区域数据源 (Connect Cross-Region Data Source)

**Navigation**: Console > OpenSearch > Data Sources > Connect Data Source

**Prerequisites**:
- ApsaraDB RDS or PolarDB instance in the same region as OpenSearch
- DTS service activated
- Database account with DDL and DML permissions

**Steps**:

1. Purchase an RDS or PolarDB instance in the same region as your OpenSearch application
   - Element: **Purchase Instance** (button) — in the RDS/PolarDB console
   - Notes: Cross-region connectivity requires a local replica; ensure region alignment

2. Create a database and a privileged account
   - Element: **Create Database** (button) — in the RDS/PolarDB console
   - Notes: The account must have DDL (Data Definition Language) and DML (Data Manipulation Language) permissions

3. Activate and purchase a DTS (Data Transmission Service) instance
   - Element: **Purchase DTS** (button) — in the DTS console
   - Notes: First-time users must activate the DTS service before purchasing

4. Set up a data migration task from the remote source to the local replica
   - Element: **Configure Task** (button) — in the DTS console
   - Notes: Connect to the source instance through its public endpoint; configure full/incremental sync

5. Create or update your OpenSearch application using the local RDS/PolarDB instance
   - Element: **Create Application** (button) — in the OpenSearch console
   - Notes: Use the destination (local) RDS or PolarDB instance as the data source

**Form Fields**:  
— (This operation involves multiple consoles and does not use a single form in OpenSearch)

### 配置MaxCompute数据源 (Configure MaxCompute Data Source)

**Navigation**: Console > OpenSearch > Applications > Configure Application > Use Data Source > Select Data Source > MaxCompute

**Prerequisites**:
- A MaxCompute project created under the same Alibaba Cloud account used for OpenSearch
- An AccessKey pair (AccessKey ID and AccessKey Secret) for the Alibaba Cloud account or a RAM user with required permissions

**Steps**:

1. Begin schema creation using a data source
   - Element: **Use Data Source** (button) — in the Application Schema Creation Method section
   - Notes: Click this to proceed with external data source integration

2. Select MaxCompute as your data source type
   - Element: **MaxCompute** (checkbox) — in the Select Data Source panel
   - Notes: Check the box to enable MaxCompute configuration

3. Provide authentication credentials to connect to MaxCompute
   - Element: **Connect to Database** (button) — in the Configuration form
   - Notes: Fill in Project Name, AccessKey ID, and AccessKey Secret before clicking

4. Choose tables and map fields for indexing
   - Element: **Next** (button) — in the Table selection and mapping section
   - Notes: For each table, create a primary table and define a unique primary key field

5. Define the search index structure and text analysis settings
   - Element: **Next** (button) — in the Index schema configuration section
   - Notes: Select appropriate analyzers for text fields

6. Refine field mappings and configure partition filtering
   - Element: **Edit** (button) — in the Field mapping section
   - Notes: Click to apply a data source plug-in to a field or set partition filters (e.g., for incremental sync using DONE files)

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Project Name | text_input | Yes | — | The name of your MaxCompute project |
| AccessKey ID | text_input | Yes | — | Your Alibaba Cloud AccessKey ID or RAM user AccessKey ID |
| AccessKey Secret | text_input | Yes | — | Your Alibaba Cloud AccessKey Secret or RAM user AccessKey Secret |

## 常见问题

Q: Can I modify the table wildcard pattern after creating a sharded data source?
A: Yes. Go to the data source configuration, click **Edit** in the Actions column, update the **Select Data Source** text input with the new wildcard (e.g., `new_table_*`), and press Enter to refresh the included tables.

Q: Why do I need a local RDS/PolarDB instance when connecting to a cross-region data source?
A: OpenSearch cannot directly connect to databases in other regions for security and network isolation reasons. You must use DTS to replicate data to a local instance in the same region as your OpenSearch application, which then serves as the actual data source.

Q: What permissions does the RAM user need to connect MaxCompute to OpenSearch?
A: The RAM user must have permissions to read MaxCompute project metadata and table data. Typically, this includes `odps:Read` and `odps:List` actions on the project and tables. Using the Alibaba Cloud account’s AccessKey is simpler but less secure.

Q: Can I use a non-primary-key field as the primary key during schema configuration?
A: No. Only fields of type **INT** or **LITERAL** can be designated as the primary key. Other types (e.g., FLOAT, TEXT without LITERAL setting) are not allowed and will cause validation errors.

Q: Where do I find the “Configure Application” button if I already have an application?
A: Navigate to your OpenSearch application list, find your application, and look for **Modify Offline Application** or **Configure Application** on the application details page. This appears only for applications that support offline configuration (High-performance or Industry Algorithm editions).