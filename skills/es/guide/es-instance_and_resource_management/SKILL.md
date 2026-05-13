---
name: es-instance_and_resource_management
description: |
  This guide covers console-based operations for managing Elasticsearch instances and resources, including monitoring instance health, configuring advanced settings, enabling data compression, setting up retrieval engine instances, and creating SQL instances for development. It provides step-by-step navigation and UI interaction instructions for the Alibaba Cloud Elasticsearch console.
  Trigger: 控制台,console,操作,dashboard,management,instance health,健康,advanced settings,配置,引擎配置,实例配置,压缩配置,数据压缩,存储优化,性能影响,OpenSearch检索,检索引擎,SQL实例,SQL开发,SQL查询,SQL语句,监控,运维,管理台,界面,页面
---

# Elasticsearch 实例与资源管理 (Instance and Resource Management) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 监控实例健康 (Monitor Instance Health) | Console > Elasticsearch > Operation and Maintenance Center | An Elasticsearch instance must be created and running; User must have sufficient permissions to access the console | View health status and alerts for all managed Elasticsearch instances |
| 配置Elasticsearch高级设置 (Configure Elasticsearch Advanced Settings) | Console > Elasticsearch > Clusters > Advanced Configuration | Cluster must be in running state; User must have administrator permissions | Adjust JVM heap size, thread pool, and slow log settings |
| 配置数据压缩 (Configure Data Compression) | Console > Elasticsearch > Clusters > Configure Data Compression | A test cluster available for performance evaluation; Access to cluster configuration settings; Understanding of hot spot fields in the dataset | Enable compression for storage savings with performance trade-offs |
| 配置检索引擎实例 (Configure Retrieval Engine Instance) | Console > Elasticsearch > Retrieval Engines > Configure Instance | An active Elasticsearch service subscription; Valid RAM permissions to manage retrieval engines; Network access to the Elasticsearch service endpoint | Deploy a new OpenSearch retrieval engine instance with specified type and network |
| 创建 SQL 实例 (Create SQL Instance) | Console > OpenSearch Retrieval Engine Edition > Instances > Manage > Extended Features > SQL Development | An OpenSearch Retrieval Engine Edition instance must exist; Access to the OpenSearch console with appropriate permissions | Create an SQL instance for writing and testing SQL queries against index tables |

## 操作步骤

### 监控实例健康 (Monitor Instance Health)

**Navigation**: Console > Elasticsearch > Operation and Maintenance Center

**Prerequisites**:
- An Elasticsearch instance must be created and running
- User must have sufficient permissions to access the console

**Steps**:

1. Navigate to the Elasticsearch service page in the Alibaba Cloud console  
   - Element: **Elasticsearch** (link) — left navigation panel  
   - Notes: Ensure you are in the correct region where your instance is deployed

2. Click on the 'Operation and Maintenance Center' tab  
   - Element: **Operation and Maintenance Center** (tab) — main content area  

3. View the health status of all managed Elasticsearch instances  
   - Element: **Health Status** (table) — top-right corner  
   - Notes: Instances with issues are highlighted in red or yellow; click an instance name to view detailed metrics

### 配置Elasticsearch高级设置 (Configure Elasticsearch Advanced Settings)

**Navigation**: Console > Elasticsearch > Clusters > Advanced Configuration

**Prerequisites**:
- Cluster must be in running state
- User must have administrator permissions

**Steps**:

1. Navigate to the cluster list page  
   - Element: **Clusters** (link) — left navigation panel  

2. Click on the target cluster name  
   - Element: **Cluster Name** (link) — main content area  

3. Select the 'Advanced Configuration' tab  
   - Element: **Advanced Configuration** (tab) — top of cluster details panel  

4. Modify the configuration parameters as needed  
   - Element: **Edit Configuration** (button) — bottom of the configuration panel  
   - Notes: Changes require cluster restart to take effect; wait for confirmation after submission

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Heap Size | number_input | No | — | Set the JVM heap size in MB for the Elasticsearch nodes |
| Thread Pool Size | number_input | No | — | Define the number of threads used for indexing and search operations |
| Enable Slow Log | toggle | No | On, Off | Turn on logging of slow queries for performance analysis |

### 配置数据压缩 (Configure Data Compression)

**Navigation**: Console > Elasticsearch > Clusters > Configure Data Compression

**Prerequisites**:
- A test cluster available for performance evaluation
- Access to cluster configuration settings
- Understanding of hot spot fields in the dataset

**Steps**:

1. Navigate to the cluster configuration page  
   - Element: **Clusters** (menu) — left navigation panel  

2. Select the target cluster and open its configuration  
   - Element: **Configure** (button) — main content area  
   - Notes: Ensure the cluster is not in active use during configuration changes.

3. Enable data compression for indexes, fields, or attributes  
   - Element: **Enable Data Compression** (checkbox) — Data Management section  
   - Notes: Only enable for non-hot spot fields to minimize performance impact.

4. Configure index table loading policy to cache compressed data  
   - Element: **Load Strategy** (tab) — Advanced Settings  
   - Notes: Add 'cache_decompress_file': true in load_config under load_strategy_param.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Enable Data Compression | checkbox | No | — | Toggles data compression for indexes, fields, and attributes. |
| cache_decompress_file | toggle | No | true, false | Enables caching of decompressed data to reduce performance overhead after compression is enabled. |

### 配置检索引擎实例 (Configure Retrieval Engine Instance)

**Navigation**: Console > Elasticsearch > Retrieval Engines > Configure Instance

**Prerequisites**:
- An active Elasticsearch service subscription
- Valid RAM permissions to manage retrieval engines
- Network access to the Elasticsearch service endpoint

**Steps**:

1. Navigate to the Retrieval Engines section in the Elasticsearch console  
   - Element: **Retrieval Engines** (menu) — left navigation panel  

2. Click the 'Configure Instance' button to start the setup wizard  
   - Element: **Configure Instance** (button) — main content area  
   - Notes: The button is located under the list of existing retrieval engines.

3. Select the desired instance type from the dropdown menu  
   - Element: **Instance Type** (dropdown) — form fields section  
   - Notes: Options include Basic, Standard, and High-Performance types.

4. Enter the instance name in the text input field  
   - Element: **Instance Name** (text_input) — form fields section  
   - Notes: Must be unique within the region and contain only letters, numbers, and hyphens.

5. Set the network configuration by selecting a VPC and subnet  
   - Element: **VPC** (dropdown) — network settings section  
   - Notes: A valid VPC must already exist in the selected region.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Instance Name | text_input | Yes | — | The name of the retrieval engine instance. Must be unique within the region. |
| Instance Type | dropdown | Yes | Basic, Standard, High-Performance | Defines the compute and memory resources allocated to the instance. |
| VPC | dropdown | Yes | — | The virtual private cloud where the instance will be deployed. |
| Subnet | dropdown | Yes | — | The specific subnet within the selected VPC. |

### 创建 SQL 实例 (Create SQL Instance)

**Navigation**: Console > OpenSearch Retrieval Engine Edition > Instances > Manage > Extended Features > SQL Development

**Prerequisites**:
- An OpenSearch Retrieval Engine Edition instance must exist
- Access to the OpenSearch console with appropriate permissions

**Steps**:

1. Log on to the OpenSearch console and select OpenSearch Retrieval Engine Edition  
   - Element: **OpenSearch console** (link) — upper-left corner  

2. Click Manage for the target instance  
   - Element: **Manage** (button) — Actions column  

3. In the left-side navigation pane, choose Extended Features > SQL Development  
   - Element: **Extended Features > SQL Development** (menu) — left-side navigation pane  

4. Click the icon next to SQL Instances and then click Create SQL Instance  
   - Element: **Create SQL Instance** (button) — next to SQL Instances group  
   - Notes: A screenshot shows the UI layout with the create button visible.

5. Enter the name of the SQL instance and click OK  
   - Element: **OK** (button) — bottom of dialog  
   - Notes: The system automatically generates a script after creation.

6. Modify, format, and run SQL statements in the created script  
   - Element: **Compile the script** (button) — in the script editor area  
   - Notes: Results can be viewed on the Results tab; logs and query statements are available on their respective tabs.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Name | text_input | Yes | — | The name of the SQL instance to be created. |

## 常见问题

Q: Where can I monitor the real-time health of my Elasticsearch instances?
A: You can monitor instance health in the Operation and Maintenance Center, accessible via Console > Elasticsearch > Operation and Maintenance Center. The Health Status table displays current status with color-coded alerts.

Q: Do changes to advanced settings like Heap Size require a cluster restart?
A: Yes, any modification to advanced configuration parameters (e.g., Heap Size, Thread Pool Size) requires a cluster restart to take effect. The system will prompt you to confirm the restart.

Q: Can I enable data compression on frequently queried (hot spot) fields?
A: It is not recommended. Enabling data compression on hot spot fields negatively impacts query performance. Use a test cluster to evaluate performance before applying compression to production, and consider enabling cache_decompress_file to mitigate slowdowns.

Q: What permissions are required to configure a retrieval engine instance?
A: You need valid RAM (Resource Access Management) permissions that allow creating and managing retrieval engines, along with an active Elasticsearch service subscription and network access to the service endpoint.

Q: After creating an SQL instance, where can I view query results and execution logs?
A: After running a compiled SQL script, switch to the Results tab to view output data, and use the Logs and Query Statements tabs to inspect execution details and the actual queries sent to the engine.