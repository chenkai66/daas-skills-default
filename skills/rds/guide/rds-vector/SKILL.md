---
name: rds-vector
description: |
  This guide covers console operations for ApsaraDB RDS AI and Vector features, including enabling pgvector and MADlib plugins, running vector search performance benchmarks with HNSW and IVF indexes, creating RAG and AI Q&A applications using Dify or PAI EAS, deploying chatbots from knowledge bases, and enabling AP/HTAP acceleration engines like rds_duckdb. It provides step-by-step navigation, UI element identification, form parameters, and prerequisites for each operation.
  Trigger: AI application, AI 应用, AP acceleration, Dify, HNSW, HTAP, IVF, LLM, MADlib, RAG, Supabase, chatbot, console, dashboard, free trial, knowledge base, machine learning, performance test, pgvector, plugin, rds_duckdb, vector search, 免费试用, 分析加速, 向量搜索, 大模型, 性能测试, 控制台, 插件, 操作, 机器学习, 混合负载, 界面, 知识库, 知识库问答, 管理台, 页面
---

# ApsaraDB RDS AI与向量 (AI and Vector) Console Guide

## 操作概览 (Operations Overview)

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 存储和查询向量 (Store and Query Vectors) | Console > RDS > Instances > [Instance ID] > Plug-ins | RDS instance runs PostgreSQL 14+ with minor engine version 20230430+ (or 20241030+ for PG17); privileged account exists | Install the pgvector extension to enable vector storage and similarity search |
| 基准测试向量搜索性能 (Benchmark Vector Search Performance) | Console > RDS > Instances > Manage Extensions | RDS instance with pgvector installed; ECS instance with Docker | Use ANN-Benchmarks on ECS to test HNSW index performance |
| 测试 IVF 索引性能 (Test IVF Index Performance) | Console > ApsaraDB RDS > Instances > Connect to Instance | RDS instance with pgvector installed; database connection | Run SQL-based benchmarks for IVFFlat indexes using pgbench |
| 创建 RAG 应用 (Create RAG Application) | Console > RDS > Instances > Create Instance | RDS instance; NAT gateway; Model Studio API key | Build a multi-path recall RAG app using pg_jieba, RUM, and HNSW |
| 启用 MADlib 插件 (Enable MADlib Plugin) | Console > ApsaraDB RDS > Instances > Select Instance > Database Management > Extensions | RDS instance runs PostgreSQL 11 or 12; privileged account | Enable the MADlib plugin for built-in machine learning functions |
| 启用 AP 加速 (Enable AP Acceleration) | ApsaraDB RDS for PostgreSQL > Columnstore Index/Table - Accelerate Complex TP SQL Queries | 无 | Start a free trial of the rds_duckdb AP acceleration engine |
| 启用 HTAP 加速 (Enable HTAP Acceleration) | Console > RDS > Instances > [Instance ID] > HTAP Acceleration Settings | Primary instance is Basic/High-availability series; no analytical read-only instances attached | Enable HTAP acceleration using DuckDB-based columnar storage |
| 部署 RAG 聊天机器人 (Deploy RAG Chatbot) | Platform for AI (PAI) > Workspaces > Model Deployment > Elastic Algorithm Service (EAS) | VPC/vSwitch/security group; RDS instance in same region; privileged account | Deploy a RAG chatbot via PAI EAS using RDS PostgreSQL as vector database |

## 操作步骤 (Step-by-Step Instructions)

### 存储和查询向量 (Store and Query Vectors)

**Navigation**: Console > RDS > Instances > [Instance ID] > Plug-ins

**Prerequisites**:
- RDS instance runs PostgreSQL 14 or later with minor engine version 20230430 or later; for PostgreSQL 17, minor engine version must be 20241030 or later
- A privileged account exists for the RDS instance

**Steps**:

1. Go to the Instances page and select the region where your RDS instance resides. Click the instance ID.
   - Element: **Instances** (link) — top navigation bar
   - Notes: 

2. Click on Plug-ins in the left-side navigation pane.
   - Element: **Plug-ins** (menu) — left-side navigation panel
   - Notes: 

3. On the Extension Marketplace tab, find the vector extension and click Install. Alternatively, switch to the Extension Management tab, search for the vector extension, and click Install in the Actions column.
   - Element: **Install** (button) — main content area
   - Notes: Screenshot shows the Extension Marketplace tab with the vector extension listed.

4. In the dialog box, set Database Name and Database Account, then click Install.
   - Element: **Install** (button) — dialog box
   - Notes: 

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Database Name | text_input | Yes | — | The name of the database where the pgvector extension will be installed. |
| Database Account | text_input | Yes | — | The database account with privileges to install the extension. |

### 基准测试向量搜索性能 (Benchmark Vector Search Performance)

**Navigation**: Console > RDS > Instances > Manage Extensions

**Prerequisites**:
- An RDS for PostgreSQL instance with a privileged account named ann_testuser and a database named ann_testdb
- The pgvector extension installed in ann_testdb
- Docker installed on the ECS instance

**Steps**:

1. Download ANN-Benchmarks from GitHub
   - Element: **git clone https://github.com/erikbern/ann-benchmarks.git** (text_input) — ECS instance terminal
   - Notes: 

2. Install Conda and create a Python environment
   - Element: **conda create -n ann_test python=3.10.6** (text_input) — ECS instance terminal
   - Notes: 

3. Install dependencies using pip
   - Element: **pip install -r requirements.txt** (text_input) — ECS instance terminal
   - Notes: 

4. Configure RDS connection settings in module.py
   - Element: **Edit ~/ann-benchmarks/ann_benchmarks/algorithms/pgvector/module.py** (text_input) — ECS instance file system
   - Notes: Replace placeholder values with actual RDS connection details

5. Configure HNSW test parameters in config.yml
   - Element: **Edit ~/ann-benchmarks/ann_benchmarks/algorithms/pgvector/config.yml** (text_input) — ECS instance file system
   - Notes: Define parameter combinations: M-16(100), M-16(200), M-24(200)

6. Build the test Docker image
   - Element: **python install.py --algorithm pgvector** (text_input) — ECS instance terminal
   - Notes: Optional: Modify Dockerfile to skip built-in PostgreSQL setup

7. Run the benchmark script
   - Element: **nohup python run.py --dataset nytimes-256-angular -k 10 --algorithm pgvector --runs 1 > ann_benchmark_test.log 2>&1 &** (text_input) — ECS instance terminal
   - Notes: Monitor output with tail -f ann_benchmark_test.log

8. Generate result plots
   - Element: **python plot.py --dataset nytimes-256-angular --recompute** (text_input) — ECS instance terminal
   - Notes: 

9. Export detailed results to CSV
   - Element: **python data_export.py --out res.csv** (text_input) — ECS instance terminal
   - Notes: (Optional)

### 测试 IVF 索引性能 (Test IVF Index Performance)

**Navigation**: Console > ApsaraDB RDS > Instances > Connect to Instance

**Prerequisites**:
- A privileged account named testuser and a database named testdb
- The pgvector extension installed in testdb
- A connection to the RDS instance

**Steps**:

1. Connect to your RDS instance using a PostgreSQL client
   - Element: **Connect to your RDS instance** (link) — main content area
   - Notes: 

2. Execute SQL to create a random array function
   - Element: **CREATE OR REPLACE FUNCTION random_array(dim integer)...** (text_input) — SQL console
   - Notes: 

3. Create a test table with a VECTOR column
   - Element: **CREATE TABLE vtest(id BIGINT, v VECTOR(1536));** (text_input) — SQL console
   - Notes: 

4. Insert synthetic vector data
   - Element: **INSERT INTO vtest SELECT i, random_array(1536)::VECTOR(1536) FROM generate_series(1, 100000) AS i;** (text_input) — SQL console
   - Notes: 

5. Create an IVFFlat index
   - Element: **CREATE INDEX ON vtest USING ivfflat(v vector_cosine_ops) WITH(lists = 100);** (text_input) — SQL console
   - Notes: 

6. Run similarity search queries
   - Element: **WITH tmp AS (...) SELECT id FROM vtest ORDER BY v <=> (SELECT vec FROM tmp) LIMIT FLOOR(RANDOM() * 50);** (text_input) — SQL console
   - Notes: 

7. Execute performance test using pgbench
   - Element: **pgbench -f ./test.sql -c6 -T60 -P5 -U testuser -h pgm-bp****.pg.rds.aliyuncs.com -p 5432 -d testdb** (text_input) — terminal
   - Notes: 

### 创建 RAG 应用 (Create RAG Application)

**Navigation**: Console > RDS > Instances > Create Instance

**Prerequisites**:
- An ApsaraDB RDS for PostgreSQL instance
- A privileged database account to install extensions
- An Alibaba Cloud Model Studio account and API key
- A NAT gateway configured for the VPC where the RDS instance resides

**Steps**:

1. Install required extensions using a privileged account
   - Element: **CREATE EXTENSION IF NOT EXISTS pg_jieba;** (text_input) — SQL console
   - Notes: Before installing pg_jieba, add pg_jieba to the value of the shared_preload_libraries parameter.

2. Create a NAT gateway for the VPC in which the RDS instance resides
   - Element: **Create NAT Gateway** (button) — VPC console > NAT Gateway
   - Notes: Required for the RDS instance to access external models like the text embedding model from Alibaba Cloud Model Studio.

3. Execute SQL statements to create test tables and indexes
   - Element: **Run SQL** (button) — Database console > SQL Console
   - Notes: Includes creating doc and embed tables, GIN and HNSW indexes, and triggers for automatic tsvector updates.

### 启用 MADlib 插件 (Enable MADlib Plugin)

**Navigation**: Console > ApsaraDB RDS > Instances > Select Instance > Database Management > Extensions

**Prerequisites**:
- Your ApsaraDB RDS for PostgreSQL instance runs PostgreSQL 11 or PostgreSQL 12
- A privileged account is used to connect to your RDS instance

**Steps**:

1. Navigate to the database management section of your RDS instance
   - Element: **Database Management** (tab) — main content area
   - Notes: 

2. Look for the Extensions section
   - Element: **Extensions** (tab) — left navigation panel
   - Notes: 

3. Check if MADlib is listed and enabled
   - Element: **MADlib** (checkbox) — extensions list
   - Notes: If not available, you may need to manually install it via SQL commands

### 启用 AP 加速 (Enable AP Acceleration)

**Navigation**: ApsaraDB RDS for PostgreSQL > Columnstore Index/Table - Accelerate Complex TP SQL Queries

**Prerequisites**: 无

**Steps**:

1. Go to the trial page
   - Element: **ApsaraDB RDS for PostgreSQL Columnstore Index/Table - Accelerate Complex TP SQL Queries trial page** (link) — top of the experience center
   - Notes: 

2. Click the Create Free Trial Task button
   - Element: **Create Free Trial Task** (button) — bottom of the page
   - Notes: 

3. Confirm the creation of the trial task
   - Element: **OK** (button) — dialog box
   - Notes: 

4. View details of the created trial task
   - Element: **View Details** (button) — trial task list
   - Notes: Follow on-screen instructions to begin the trial. The trial page includes interactive buttons to run SQL statements.

5. Run SQL queries to compare performance
   - Element: **Single-table statistics: Normal query** (button) — trial interface
   - Notes: Click to manually run the SQL statement. If not clicked, it runs automatically before countdown ends.

6. Run accelerated query
   - Element: **Single-table statistics: Accelerated query** (button) — trial interface
   - Notes: Observe CPU utilization and query duration in real time.

7. Run multi-table join query
   - Element: **Multi-table join: Normal query** (button) — trial interface
   - Notes: 

8. Run accelerated multi-table join query
   - Element: **Multi-table join: Accelerated query** (button) — trial interface
   - Notes: 

9. View trial results (optional)
   - Element: **Trial Records** (button) — trial task page
   - Notes: Click to view all tasks or my tasks for detailed results.

### 启用 HTAP 加速 (Enable HTAP Acceleration)

**Navigation**: Console > RDS > Instances > [Instance ID] > HTAP Acceleration Settings

**Prerequisites**:
- The primary instance must be of the Basic or High-availability series
- No DuckDB-based analytical read-only instances attached
- Sufficient disk space available
- Application should support automatic reconnection

**Steps**:

1. Log on to the ApsaraDB RDS console
   - Element: **ApsaraDB RDS console** (link) — top navigation bar
   - Notes: 

2. Navigate to the Instances page and select the region
   - Element: **Instances** (menu) — left navigation panel
   - Notes: 

3. Click the instance ID to open the instance details page
   - Element: **[Instance ID]** (link) — main content area
   - Notes: 

4. Go to the HTAP acceleration page using one of two methods
   - Element: **HTAP Acceleration** (button) — top of instance details page
   - Notes: Method 1: Click the HTAP Acceleration button. Method 2: In Configuration Information section, click Settings next to the HTAP Acceleration configuration item.

5. Review prerequisite check results in the dialog box
   - Element: **Settings** (button) — dialog box
   - Notes: If checks fail, handle issues manually or automatically: auto-fix minor version and parameter settings; manually upgrade major version or change instance specifications.

6. Wait for HTAP acceleration to be enabled
   - Element: **Enabled** (status indicator) — Configuration Information section
   - Notes: Status changes from 'Disabled' to 'Enabled' after completion. A screenshot shows the updated status.

### 部署 RAG 聊天机器人 (Deploy RAG Chatbot)

**Navigation**: Platform for AI (PAI) > Workspaces > Model Deployment > Elastic Algorithm Service (EAS)

**Prerequisites**:
- A Virtual Private Cloud (VPC), vSwitch, and security group
- An ApsaraDB RDS for PostgreSQL instance in the same region as the EAS deployment
- A privileged account and database created in the RDS instance
- (Optional) An Object Storage Service (OSS) bucket or Apsara File Storage NAS (NAS) file system if using a custom fine-tuned model

**Steps**:

1. Log on to the Platform for AI (PAI) console
   - Element: **Platform for AI (PAI)** (link) — top navigation bar
   - Notes: 

2. Click on the workspace name
   - Element: **Workspaces** (menu) — left-side navigation pane
   - Notes: 

3. Navigate to Model Deployment > Elastic Algorithm Service (EAS)
   - Element: **Model Deployment** (menu) — left-side navigation pane
   - Notes: 

4. Click Deploy Service
   - Element: **Deploy Service** (button) — top-right corner
   - Notes: 

5. Select RAG-based Smart Dialogue Deployment
   - Element: **RAG-based Smart Dialogue Deployment** (button) — Scenario-based Model Deployment section
   - Notes: 

6. Configure basic information including service name, model source, model type, and model settings
   - Element: **Service Name** (text_input) — Basic information section
   - Notes: 

7. Set resource configuration based on model source
   - Element: **Resource Configuration** (dropdown) — Resource configuration section
   - Notes: 

8. Select RDS PostgreSQL as the vector database type
   - Element: **Vector Database Type** (dropdown) — Vector database settings section
   - Notes: 

9. Enter host address, port, database name, table name, account, and password for the RDS instance
   - Element: **Host Address** (text_input) — Vector database settings section
   - Notes: 

10. Configure VPC and vSwitch if using internal endpoint
    - Element: **VPC** (dropdown) — VPC configuration section
    - Notes: 

11. Select a security group
    - Element: **Security Group Name** (dropdown) — VPC configuration section
    - Notes: Do not use the security group named created_by_rds

12. Click Deploy to start the deployment
    - Element: **Deploy** (button) — bottom of the form
    - Notes: 

13. Click View Web App to access the web UI
    - Element: **View Web App** (button) — Service Type column
    - Notes: 

14. Set embedding model and dimension
    - Element: **Embedding Model Name** (dropdown) — Configure the chatbot section
    - Notes: 

15. Click Connect PostgreSQL to verify the connection
    - Element: **Connect PostgreSQL** (button) — Configure the chatbot section
    - Notes: 

16. Upload knowledge base files on the Upload tab
    - Element: **Upload** (tab) — top navigation panel
    - Notes: 

17. Configure chunking parameters such as chunk size and overlap
    - Element: **Chunk Size** (number) — Chunking parameters section
    - Notes: 

18. Upload files or directories on the Files or Directory tab
    - Element: **Files** (tab) — top navigation panel
    - Notes: 

19. Configure retrieval and generation parameters on the Chat tab
    - Element: **Chat** (tab) — top navigation panel
    - Notes: 

20. Select query mode: Retrieval, LLM, or RAG
    - Element: **Retrieval** (radio) — Query modes section
    - Notes: 

21. Run queries to test the chatbot
    - Element: **Run Queries** (button) — bottom of the page
    - Notes: 

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Service Name | text | Yes | — | The name of the service. |
| Model Source | dropdown | Yes | Open Source Model, Custom Fine-tuned Model | The model source. |
| Model Type | dropdown | No | — | The model type. Select based on your requirements. If Model Source is Custom Fine-tuned Model, also configure the parameter quantity and precision. |
| Model Settings | dropdown | No | Mount OSS, Mount NAS | Required when Model Source is Custom Fine-tuned Model. Specify where the fine-tuned model file is stored. The model file format must be compatible with Hugging Face Transformers. |
| Resource Configuration | dropdown | Yes | — | If Model Source is Open Source Model, the system selects an instance type automatically. If Model Source is Custom Fine-tuned Model, select an instance type that matches your model. |
| Inference Acceleration | dropdown | No | BladeLLM Inference Acceleration, Open-source vLLM Inference Acceleration | Available for the Qwen, Llama2, ChatGLM, or Baichuan2 model on A10 or GU30 instances. |
| Vector Database Type | dropdown | Yes | RDS PostgreSQL | Select RDS PostgreSQL. |
| Host Address | text | Yes | — | The internal or public endpoint of the RDS instance. Use the internal endpoint when the RAG application and the database are in the same region. If they are in different regions, use the public endpoint. |
| Port | number | Yes | — | Default: 5432. |
| Database | text | Yes | — | The name of the database you created in Step 1. |
| Table Name | text | Yes | — | A new or existing table name. If you use an existing table, its schema must be compatible with the RAG-based LLM chatbot format. |
| Account | text | Yes | — | The privileged account of the RDS instance. |
| Password | text | Yes | — | The password of the privileged account. |
| VPC | dropdown | Yes | — | If Host Address is an internal endpoint, select the VPC of the RDS instance. If Host Address is a public endpoint, configure a VPC and vSwitch, then create a NAT gateway and an elastic IP address (EIP) for internet access. |
| vSwitch | dropdown | Yes | — | If Host Address is an internal endpoint, select the vSwitch of the RDS instance. If Host Address is a public endpoint, configure a VPC and vSwitch, then create a NAT gateway and an elastic IP address (EIP) for internet access. |
| Security Group Name | dropdown | Yes | — | The security group. Do not use the security group named created_by_rds — it is reserved for system access control. |
| Embedding Model Name | dropdown | Yes | — | Four models are available. The optimal model is selected by default. |
| Embedding Dimension | text | Yes | — | Auto-configured after you select an Embedding Model Name. |
| Streaming Output | checkbox | No | — | Return results in streaming mode. |
| Retrieval Model | dropdown | Yes | Embedding Only, Keyword Only, Hybrid | The retrieval method. Embedding Only: vector database-based retrieval. Keyword Only: keyword-based retrieval. Hybrid: combines both methods. |
| Reranker Type | dropdown | No | simple-weighted-reranker, model-based-reranker | Apply a second-pass ranking model to improve result precision. |
| Top K | number | Yes | — | The number of top results to retrieve from the vector database. |
| Similarity Score Threshold | number | Yes | — | The minimum similarity score for a result to be returned. A higher value returns fewer but more relevant results. |

## 常见问题 (Frequently Asked Questions)

Q: Where can I find the pgvector extension in the RDS console?
A: Navigate to Console > RDS > Instances > [Your Instance ID] > Plug-ins. You can find it under the Extension Marketplace tab or search for it in the Extension Management tab.

Q: What PostgreSQL versions support the pgvector extension?
A: pgvector is supported on RDS for PostgreSQL 14 or later with minor engine version 20230430 or later. For PostgreSQL 17, the minor engine version must be 20241030 or later.

Q: Can I modify the MADlib plugin settings after enabling it?
A: MADlib is enabled at the database level via CREATE EXTENSION. Once enabled, you cannot modify its core settings through the console; configuration is done via SQL functions and parameters within your database session.

Q: Why do I need a NAT gateway when building a RAG application?
A: The NAT gateway allows your RDS instance in a private VPC to access external services like Alibaba Cloud Model Studio for text embedding generation, which is required for RAG workflows.

Q: What happens if I leave the "Similarity Score Threshold" field empty when deploying a RAG chatbot via PAI EAS?
A: The field is required. Leaving it empty will prevent successful deployment. You must specify a numeric threshold (e.g., 0.5) to filter retrieved results by relevance.