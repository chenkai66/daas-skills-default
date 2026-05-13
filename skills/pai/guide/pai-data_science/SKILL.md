---
name: pai-data_science
description: |
  This guide covers step-by-step console operations for Platform for AI (PAI) Data Science tasks, including data processing, statistical analysis, feature engineering, time series forecasting, recommendation systems, graph analysis, network analysis, and vector processing. It provides navigation paths, prerequisites, UI element names, form field details, and automation hints for each supported operation in the PAI Machine Learning Designer and related consoles.
  Trigger: console, 控制台, dashboard, 管理台, interface, 页面, UI, operation, 操作, workflow, pipeline, component, configuration, setup, guide, tutorial, how-to, walkthrough, navigation, click, select, configure, run, execute, K-core, KV, LLM, MTable, PageRank, Prophet, Swing, clustering coefficient, correlation coefficient, data analysis, data pivoting, data preprocessing, data processing, distance, feature engineering, graph analysis, graph clustering, graph processing, group, histogram, item recall, label propagation, matrix, maximum connected subgraph, modularity, network analysis, normality test, one-sample t-test, recommendation, semantic vector, shortest path, statistical analysis, statistics, t-test, time series forecasting, tree depth, triangle counting, triple, vector processing, 向量处理, 图分析, 图处理, 图聚类, 推荐, 数据分析, 数据处理, 数据预处理, 时间序列预测, 特征工程, 统计分析, 网络分析
---

# Platform for AI (PAI) 数据科学 (Data Science) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前置条件 | 说明 |
|------|-----------|---------|------|
| 转换三元组为键值对 (Convert Triple to KV) | Machine Learning Designer > Pipeline Canvas > Component Settings | Access to Machine Learning Designer, Existing trituple table in the data source | 将三元组数据格式转换为键值对格式 |
| 组装MTable (Group Table Columns) | Console > PAI > Components > MTable Assembler | Access to PAI console, Understanding of data processing concepts | 将表格列组装成MTable格式 |
| 展开MTable列 (Expand MTable Column) | PAI Console > User Guide > MTable Expander | Understanding of MTable format, Access to PAI console | 展开MTable中的列数据 |
| 创建LLM数据处理组 (Create LLM Data Processing Group) | Machine Learning Designer > Canvas > Group Components | Access to Machine Learning Designer, Existing LLM-DLC components on the canvas | 将LLM数据处理组件分组以减少I/O开销 |
| 数据透视 (Data Pivoting) | Console > PAI Machine Learning Designer > Pipeline | A PAI Machine Learning Designer pipeline, Input table with columns to encode or discretize | 对数据进行透视操作以可视化结构和分布 |
| 创建概率密度图 (Create Probability Density Chart) | Console > PAI > Pipeline > Add Component > Empirical Probability Density Chart | A dataset with BIGINT or DOUBLE columns, Access to PAI pipeline environment | 生成经验概率密度图表用于探索性数据分析 |
| 配置直方图组件 (Configure Histogram Component) | Designer > Pipeline > Add Component > Histogram (Multiple Columns) | Access to PAI console, Existing data table with appropriate columns | 设置直方图参数以分析数据分布 |
| 运行正态性检验 (Run Normality Test) | Console > PAI > Pipeline > Add Component | A dataset to analyze, Understanding of statistical methods that assume normality | 对数据进行正态性检验（Anderson-Darling, Kolmogorov-Smirnov, Q-Q plot） |
| 执行双样本t检验 (Perform Two-sample T-test) | Console > PAI > Machine Learning Designer > Pipeline Page | Access to PAI platform, Basic understanding of statistical testing, Prepared input data tables | 对两组数据进行独立或配对t检验 |
| 执行全表统计 (Perform Whole Table Statistics) | Machine Learning Designer > Pipeline Details > Add Component | Access to Machine Learning Designer, Understanding of data pipeline concepts | 对整个数据表计算均值、中位数、标准差等统计指标 |
| 执行单样本t检验 (Perform One-sample T-test) | Machine Learning Designer > Pipeline > Add Component > One Sample T Test | A dataset containing the sample data, Understanding of statistical testing concepts | 对单组数据进行t检验以判断均值是否显著不同 |
| 计算相关系数矩阵 (Compute Correlation Matrix) | Machine Learning Designer > Pipeline > Add Component > Correlation Coefficient Matrix | A dataset with multiple numerical features, Access to Machine Learning Designer | 计算特征间的Pearson相关系数矩阵以检测多重共线性 |
| 预测时间序列 (Forecast Time Series) | Console > PAI > Machine Learning Designer > Prophet Component | Understanding of time series data, Access to PAI console, Familiarity with MTable format | 使用Prophet算法预测时间序列（趋势、季节性、节假日） |
| 配置推荐组件 (Configure Recommendation Component) | Machine Learning Designer > Pipeline > Swing Recommendation Component | A trained model from Swing Train component, Test dataset available | 设置Swing推荐算法的预测参数（top-K推荐） |
| 配置物品召回算法 (Configure Item Recall Algorithm) | Console > Machine Learning > Pipeline Designer > Swing Train Component Configuration | A training dataset and test dataset, MaxCompute tables with appropriate fields | 设置Swing物品召回算法的训练参数（user-item-user原理） |
| 计算边聚类系数 (Calculate Edge Clustering Coefficient) | Machine Learning Designer > Pipeline Details > Add Component | A pipeline must be created in Machine Learning Designer, The input edge table must be prepared | 计算网络中边的聚类系数以衡量三角闭包程度 |
| 计算模块度分数 (Compute Modularity Score) | Visualized Modeling (Designer) | An active PAI workspace with access to Machine Learning Designer, Input edge table with source/target vertex and group columns | 计算网络社区划分的模块度分数以评估社区结构强度 |
| 配置PageRank组件 (Configure PageRank Component) | Console > PAI > Designer > Workflow | A workflow in the Designer interface, Access to the PAI platform | 设置PageRank算法参数以衡量网页重要性 |
| 计算顶点聚类系数 (Calculate Vertex Clustering Coefficient) | Pipeline page (via SQL Script) | — | 计算网络中顶点的聚类系数以衡量邻居连接紧密度 |
| 查找K核 (Find K-core) | Platform for AI (PAI) > Machine Learning Designer > Pipeline Canvas | An edge table with vertex columns, Understanding of graph theory concepts | 在图中查找K核子图（每个顶点至少有K个邻居） |
| 最大连通子图 (Maximum Connected Subgraph) | PAI Console > Machine Learning Designer > Pipeline Page | An edge table with node connections, Access to the PAI console | 找出图中的最大连通子图（使用DFS/BFS） |
| 三角计数 (Triangle Counting) | Machine Learning Designer > Pipeline > Add Component > SQL Script | A graph dataset with edge information, Access to Machine Learning Designer | 计算图中三角形的数量以衡量图凝聚性 |
| 标签传播聚类 (Label Propagation Clustering) | PAI Console > Pipeline Editor > Add Component > Label Propagation Clustering | A graph dataset with vertex and edge tables, Understanding of graph clustering concepts | 使用标签传播算法进行图聚类（社区发现） |
| 单源最短路径 (Single-source Shortest Path) | Machine Learning Designer > Pipeline > Add Component > SQL Script | A valid input edge table with appropriate columns, Understanding of graph theory concepts | 计算图中从单一源点到其他所有点的最短路径（Dijkstra算法） |
| 计算树深度 (Calculate Tree Depth) | Machine Learning Designer > Pipeline Canvas > Add Component > Tree Depth | A directed edge table with start and end nodes, Understanding of graph structures | 计算树结构中每个节点的深度（根到最远叶节点的边数） |
| 计算向量距离 (Compute Vector Distances) | Console > PAI > Pipeline > Add Component | A table with vector data, Understanding of vector similarity metrics | 计算语义向量之间的距离（欧氏、余弦、曼哈顿） |

## 操作步骤

### 转换三元组为键值对 (Convert Triple to KV)

**Navigation**: Machine Learning Designer > Pipeline Canvas > Component Settings

**Prerequisites**:
- Access to Machine Learning Designer
- Existing trituple table in the data source

**Steps**:

1. Click the component on the pipeline canvas
   - Element: **Component** (button) — Pipeline canvas
   - Notes: Open the component's settings panel

2. Configure the parameters in the Fields Setting tab
   - Element: **Fields Setting tab** (tab) — Settings panel
   - Notes: Set the row identifier, key column, and value column

3. Configure the delimiters in the Fields Setting tab
   - Element: **KV delimiter** (text_input) — Settings panel
   - Notes: Set the delimiter between key and value

4. Configure the compute resources in the Tuning tab
   - Element: **Tuning tab** (tab) — Settings panel
   - Notes: Set the number of instances and memory size

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Columns reserved during KV conversion | dropdown | Yes | id | The column that remains unchanged after conversion (the row identifier). |
| Output keys | dropdown | Yes | word | The column whose values become keys in the key-value table. |
| Output values | dropdown | Yes | count | The column whose values become values in the key-value table. |
| KV delimiter | text_input | No | :, ;, , | The delimiter between a key and its value. |
| KV pair delimiter | text_input | No | ,, ;, \| | The delimiter between key-value pairs. |

### 组装MTable (Group Table Columns)

**Navigation**: Console > PAI > Components > MTable Assembler

**Prerequisites**:
- Access to PAI console
- Understanding of data processing concepts

**Steps**:

1. Navigate to the MTable Assembler component
   - Element: **MTable Assembler** (link) — Left navigation panel
   - Notes: 

2. Configure input ports
   - Element: **Input ports** (section) — Main content area
   - Notes: Select the appropriate upstream components for data input

3. Set component parameters
   - Element: **Field Setting** (section) — Main content area
   - Notes: Configure selectedCols, groupCols, and outputCol parameters

4. Adjust execution tuning settings
   - Element: **Execution Tuning** (section) — Main content area
   - Notes: Set the number of workers and memory per worker

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| selectedCols | text_input | Yes | — | A list of names of computed columns. |
| groupCols | text_input | No | — | The names of columns you want to group. This parameter is optional. |
| outputCol | text_input | Yes | — | The name of the output result column. |
| Number of Workers | number_input | Yes | — | The number of workers. This parameter must be used together with the Memory per worker, unit MB parameter. |
| Memory per worker, unit MB | number_input | Yes | — | The memory size of each worker. |

### 展开MTable列 (Expand MTable Column)

**Navigation**: PAI Console > User Guide > MTable Expander

**Prerequisites**:
- Understanding of MTable format
- Access to PAI console

**Steps**:

1. Navigate to the MTable Expander component
   - Element: **MTable Expander** (link) — Left navigation panel
   - Notes: 

2. Configure input ports
   - Element: **Input Ports** (section) — Main content area
   - Notes: Select the appropriate upstream component like Read Table or Prophet.

3. Set parameters for MTable expansion
   - Element: **Field Setting** (section) — Main content area
   - Notes: Specify the MTable column to expand and any reserved columns.

4. Configure execution mode
   - Element: **Running Mode** (dropdown) — Main content area
   - Notes: Choose between MaxCompute, Flink, or DLC based on your computing needs.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| selectedCol | text_input | Yes | — | The MTable column to expand. The column must be STRING in the MTABLE format. |
| reservedCols | text_input | No | — | The columns to pass through to the output unchanged. |
| Schema | text_input | Yes | — | The names and types of the expanded columns, in the format colname coltype[, colname2 coltype2[, ...]]. |
| handleInvalidMethod | dropdown | No | error, skip | How to handle rows where the MTable value cannot be parsed. |

### 创建LLM数据处理组 (Create LLM Data Processing Group)

**Navigation**: Machine Learning Designer > Canvas > Group Components

**Prerequisites**:
- Access to Machine Learning Designer
- Existing LLM-DLC components on the canvas

**Steps**:

1. Click the intelligent aggregation button
   - Element: **img (aggregation icon)** (icon) — top-right corner of the canvas
   - Notes: This button is automatically detected for nodes that can be grouped.

2. Configure resources for the group
   - Element: **img (resource configuration icon)** (icon) — within the group
   - Notes: This allows setting computing resources and data output paths.

3. Select multiple components using Shift+left-click
   - Element: **Shift+left-click** (link) — canvas area
   - Notes: Right-click in an empty area to access the 'Group Selected Nodes' option.

4. Right-click and choose 'Group Selected Nodes'
   - Element: **Group Selected Nodes** (menu) — right-click context menu
   - Notes: This creates a group containing the selected components.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Text fields | text_input | No | — | Used for inputting text data into the group. |
| Image fields | text_input | No | — | Used for inputting image data into the group. |
| Video fields | text_input | No | — | Used for inputting video data into the group. |
| Computing resources | dropdown | Yes | Small, Medium, Large | Specifies the computing resources allocated to the group. |
| Data output paths | text_input | Yes | /output/data | Defines where the group's output will be stored. |

### 数据透视 (Data Pivoting)

**Navigation**: Console > PAI Machine Learning Designer > Pipeline

**Prerequisites**:
- A PAI Machine Learning Designer pipeline
- An input table with the columns you want to encode or discretize
- The Read Table component added to the pipeline and connected to Data Pivoting

**Steps**:

1. Add the Data Pivoting component to the pipeline
   - Element: **Data Pivoting** (button) — pipeline details page
   - Notes: 

2. Configure parameters in the Fields Setting tab
   - Element: **Fields Setting** (tab) — component configuration panel
   - Notes: 

3. Set the Target Column parameter
   - Element: **Target Column** (button) — Fields Setting tab
   - Notes: 

4. Add feature columns to the Feature Columns list
   - Element: **Feature Columns** (button) — Fields Setting tab
   - Notes: 

5. Configure the Continuous Feature Discretization Intervals parameter
   - Element: **Continuous Feature Discretization Intervals** (button) — Parameters Setting tab
   - Notes: 

6. Run the pipeline
   - Element: **Run** (button) — toolbar
   - Notes: 

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Feature Columns | text_input | Yes | — | The feature columns to be visualized or analyzed. |
| Target Column | text_input | No | — | The column that you want to use for prediction or analysis. |
| Enumeration Features | text_input | No | — | The features that you want to use as enumeration features. |
| Sparse Format (K:V,K:V) | text_input | No | — | Specifies whether data in the sparse format is used. |
| Continuous Feature Discretization Intervals | number_input | Yes | — | The maximum number of discrete intervals into which continuous features are divided. |
| Cores | number_input | No | — | Number of CPU cores for computation. Must be a positive integer. |
| Memory Size per Core | number_input | No | — | Memory per core, in MB. Valid values: 1 to 65536. |

### 创建概率密度图 (Create Probability Density Chart)

**Navigation**: Console > PAI > Pipeline > Add Component > Empirical Probability Density Chart

**Prerequisites**:
- A dataset with BIGINT or DOUBLE columns
- Access to PAI pipeline environment

**Steps**:

1. Add the Empirical Probability Density Chart component to the pipeline
   - Element: **Empirical Probability Density Chart** (button) — Pipeline page
   - Notes: Select the component from the available list in the pipeline editor.

2. Configure input parameters
   - Element: **Input Columns** (text_input) — Component configuration panel
   - Notes: Enter the names of the input columns, which must be of type BIGINT or DOUBLE.

3. Set the number of calculation intervals
   - Element: **Number of Calculation Intervals** (text_input) — Component configuration panel
   - Notes: Specify the number of evenly spaced points at which the density is evaluated.

4. Configure core number and memory size
   - Element: **Core Number** (text_input) — Component configuration panel
   - Notes: Set the number of cores and memory size per core for the computation.

5. Run the pipeline
   - Element: **Run** (button) — Upper left corner of the pipeline editor
   - Notes: Click the Run icon to execute the pipeline and generate the probability density chart.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Input Columns | text_input | Yes | — | The input columns. Only BIGINT and DOUBLE columns are supported. |
| Label Column | text_input | No | — | (Optional) The label column. When set, results are grouped by label value. |
| Number of Calculation Intervals | number_input | Yes | — | The number of evenly spaced points at which the density is evaluated. |
| Core Number | number_input | Yes | — | The number of cores to use. Must be a positive integer. |
| Memory Size | number_input | Yes | — | The memory allocated to each core. Valid values: 1–65536. Unit: MB. |

### 配置直方图组件 (Configure Histogram Component)

**Navigation**: Designer > Pipeline > Add Component > Histogram (Multiple Columns)

**Prerequisites**:
- Access to PAI console
- Existing data table with appropriate columns

**Steps**:

1. Search for the Histogram (Multiple Columns) component
   - Element: **Histogram (Multiple Columns)** (button) — left-side pane
   - Notes: 

2. Drag the component into the canvas
   - Element: **Histogram (Multiple Columns)** (button) — left-side pane
   - Notes: 

3. Connect the component to upstream nodes
   - Element: **Connect** (button) — canvas
   - Notes: 

4. Click the component to configure parameters
   - Element: **Configure** (button) — component
   - Notes: 

5. Search for SQL Script component
   - Element: **SQL Script** (button) — left-side pane
   - Notes: 

6. Drag the SQL Script component into the canvas
   - Element: **SQL Script** (button) — left-side pane
   - Notes: 

7. Connect it to upstream nodes
   - Element: **Connect** (button) — canvas
   - Notes: 

8. Configure PAI command for the SQL script node
   - Element: **Configure** (button) — SQL Script node
   - Notes: 

9. Right-click the SQL script node
   - Element: **Run Current Node** (menu) — node context menu
   - Notes: If upstream nodes are not run, run them first to read the data.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Select Column | dropdown | Yes | col0, col1 | Select the columns to be analyzed. Only the DOUBLE and BIGINT types are supported. |
| Intervals | number_input | No | 100 | The number of intervals into which the data is divided. |
| Cores | number_input | No | Automatically selected by the system | The number of cores that are used in computing. |
| Memory Size per Core | number_input | No | Automatically selected by the system | The memory size of each core. |

### 运行正态性检验 (Run Normality Test)

**Navigation**: Console > PAI > Pipeline > Add Component

**Prerequisites**:
- A dataset to analyze
- Understanding of statistical methods that assume normality

**Steps**:

1. Add a Normality Test component to your pipeline
   - Element: **Normality Test** (button) — Pipeline editor
   - Notes: Select the component from the available tools in the pipeline editor.

2. Set the parameters for the normality test
   - Element: **Columns** (text_input) — Parameters Setting section
   - Notes: Specify the column to run the normality test on.

3. Enable the desired tests (Anderson-Darling, Kolmogorov-Smirnov, Q-Q plot)
   - Element: **Anderson-Darling Test** (checkbox) — Parameters Setting section
   - Notes: Check the boxes to enable the respective tests.

4. Configure computing resources
   - Element: **Computing Cores** (text_input) — Tuning section
   - Notes: Set the number of cores to use for the computation.

5. Run the pipeline
   - Element: **Run icon** (button) — Upper left corner
   - Notes: Click the Run icon to execute the pipeline.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Columns | text_input | Yes | — | The column to run the normality test on |
| Anderson-Darling Test | checkbox | No | — | Whether to run the Anderson-Darling test |
| Kolmogorov-Smirnov Test | checkbox | No | — | Whether to run the Kolmogorov-Smirnov test |
| Use QQ Plot | checkbox | No | — | Whether to run the Q-Q plot test |
| Computing Cores | number_input | Yes | 1 | The number of cores to use. Must be a positive integer |
| Memory Size per Core (Unit: MB) | number_input | Yes | 1024 | The memory allocated to each core |

### 执行双样本t检验 (Perform Two-sample T-test)

**Navigation**: Console > PAI > Machine Learning Designer > Pipeline Page

**Prerequisites**:
- Access to PAI platform
- Basic understanding of statistical testing
- Prepared input data tables

**Steps**:

1. Navigate to the Machine Learning Designer pipeline page
   - Element: **Machine Learning Designer** (link) — top navigation panel
   - Notes: 

2. Select the Two Sample T Test component
   - Element: **Two Sample T Test** (button) — components library
   - Notes: 

3. Configure parameters in the Fields setting tab
   - Element: **Fields setting** (tab) — left navigation panel
   - Notes: 

4. Select Sample 1 Column and Sample 2 Column
   - Element: **Sample 1 Column** (dropdown) — Fields setting section
   - Notes: Choose columns containing the two samples

5. Configure parameters in the Parameters setting tab
   - Element: **Parameters setting** (tab) — left navigation panel
   - Notes: 

6. Select T Test Type (Independent or Paired)
   - Element: **T Test Type** (dropdown) — Parameters setting section
   - Notes: Choose based on sample relationship

7. Set Alternative Hypothesis Type
   - Element: **Alternative Hypothesis Type** (dropdown) — Parameters setting section
   - Notes: Choose from two.sided, less, or greater

8. Configure confidence level and other parameters
   - Element: **Confidence Level** (dropdown) — Parameters setting section
   - Notes: Select appropriate confidence level

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Sample 1 Column | dropdown | Yes | — | The column that contains Sample 1. |
| Sample 2 Column | dropdown | Yes | — | The column that contains Sample 2. |
| T Test Type | dropdown | Yes | Independent T Test, Paired T Test | The type of t-test to run. |
| Alternative Hypothesis Type | dropdown | No | two.sided, less, greater | The direction of the alternative hypothesis. |
| Confidence Level | dropdown | No | 0.8, 0.9, 0.95, 0.99, 0.995, 0.999 | The confidence level for the result interval. |
| Hypothesized Mean | text_input | No | 0 | The hypothesized mean. |
| Variances of Two Populations Are Equal | checkbox | No | true, false | Whether to assume equal variances. |
| Cores | number_input | No | — | Number of CPU cores. |
| Memory Size Per Core | number_input | No | — | Memory per core in MB. |

### 执行全表统计 (Perform Whole Table Statistics)

**Navigation**: Machine Learning Designer > Pipeline Details > Add Component

**Prerequisites**:
- Access to Machine Learning Designer
- Understanding of data pipeline concepts

**Steps**:

1. Add the Whole Table Statistics component to the pipeline
   - Element: **Whole Table Statistics** (button) — Pipeline details page
   - Notes: 

2. Configure parameters in the Fields Setting tab
   - Element: **Fields Setting** (tab) — Component configuration panel
   - Notes: Select input columns for statistical analysis

3. Adjust tuning parameters like Cores and Memory Size
   - Element: **Tuning** (tab) — Component configuration panel
   - Notes: 

4. Run the pipeline
   - Element: **Run** (button) — Upper-left corner of the canvas
   - Notes: Click the run button to execute the pipeline

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Input Columns (All Columns by Default) | dropdown | No | All Columns, Selected Columns | Select input columns for statistical analysis |
| Cores | number_input | No | — | The number of cores |
| Memory Size | number_input | No | — | The memory size of each core |

### 执行单样本t检验 (Perform One-sample T-test)

**Navigation**: Machine Learning Designer > Pipeline > Add Component > One Sample T Test

**Prerequisites**:
- A dataset containing the sample data
- Understanding of statistical testing concepts

**Steps**:

1. Add the One Sample T Test component to the pipeline
   - Element: **One Sample T Test** (button) — Pipeline page
   - Notes: This component is used to perform the statistical test on the selected data.

2. Configure the parameters for the test
   - Element: **Fields setting** (section) — Component configuration panel
   - Notes: Select the column that contains the sample data and set other parameters as needed.

3. Set the alternative hypothesis type
   - Element: **Alternative Hypothesis Type** (dropdown) — Parameters setting section
   - Notes: Choose from 'two.sided', 'less', or 'greater' based on the expected direction of the test.

4. Set the confidence level
   - Element: **Confidence Level** (dropdown) — Parameters setting section
   - Notes: Select the desired confidence level from the available options.

5. Set the hypothesized mean
   - Element: **Hypothesized Mean** (text_input) — Parameters setting section
   - Notes: Enter the value of the population mean you want to test against.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Sample 1 Column | dropdown | Yes | col1_double, col2_float, col3_int | The column that contains the sample data. |
| Alternative Hypothesis Type | dropdown | No | two.sided, less, greater | The direction of the alternative hypothesis. |
| Confidence Level | dropdown | No | 0.8, 0.9, 0.95, 0.99, 0.995, 0.999 | The confidence level of the test. |
| Hypothesized Mean | text_input | No | 0 | The population mean to test against. |
| Core number | number_input | No | — | The number of cores. Must be a positive integer. |
| Memory Size per Core | number_input | No | — | The memory size per core. Valid values: 1–65536. Unit: MB. |

### 计算相关系数矩阵 (Compute Correlation Matrix)

**Navigation**: Machine Learning Designer > Pipeline > Add Component > Correlation Coefficient Matrix

**Prerequisites**:
- A dataset with multiple numerical features
- Access to Machine Learning Designer

**Steps**:

1. Add the Correlation Coefficient Matrix component to your pipeline
   - Element: **Correlation Coefficient Matrix** (button) — Pipeline page
   - Notes: This can be done through the Designer UI or by using PAI commands

2. Configure the component parameters
   - Element: **Fields Setting** (tab) — Component settings panel
   - Notes: Set the feature columns to include in the calculation

3. Set the number of cores and memory size
   - Element: **Cores** (text_input) — Tuning section of the settings panel
   - Notes: Must be set together with Memory Size

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| All Selected by Default | checkbox | No | Yes, No | Feature columns included in the calculation. By default, all feature columns are selected. |
| Cores | number_input | Yes | 1 | Number of cores. Must be set together with Memory Size. |
| Memory Size | number_input | Yes | 110 | Memory allocated per core. Must be set together with Cores. |

### 预测时间序列 (Forecast Time Series)

**Navigation**: Console > PAI > Machine Learning Designer > Prophet Component

**Prerequisites**:
- Understanding of time series data
- Access to PAI console
- Familiarity with MTable format

**Steps**:

1. Navigate to the PAI console
   - Element: **PAI Console** (link) — Top navigation bar
   - Notes: 

2. Select the Machine Learning Designer
   - Element: **Machine Learning Designer** (menu) — Left navigation panel
   - Notes: 

3. Locate the Prophet component
   - Element: **Prophet** (button) — Component library
   - Notes: 

4. Configure input ports
   - Element: **Input Data** (dropdown) — Input ports section
   - Notes: Select the appropriate upstream component

5. Set field parameters
   - Element: **valueCol** (text_input) — Field setting section
   - Notes: Enter the MTable column containing the time series

6. Adjust forecasting parameters
   - Element: **setPredictNum** (text_input) — Parameter setting section
   - Notes: Specify the number of future periods to forecast

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| valueCol | text_input | Yes | — | The MTable column that contains the time series. |
| reservedCols | text_input | No | — | Columns from the input data to carry through to the output. |
| growth | dropdown | No | LINEAR, Logistic, Flat | The type of growth trend. |
| cap | text_input | No | — | The upper saturation limit. |
| floor | text_input | No | — | The lower saturation limit. |
| predictNum | text_input | No | 12 | The number of future periods to forecast. |
| interval_width | text_input | No | 0.8 | The width of the uncertainty interval. |

### 配置推荐组件 (Configure Recommendation Component)

**Navigation**: Machine Learning Designer > Pipeline > Swing Recommendation Component

**Prerequisites**:
- A trained model from Swing Train component
- Test dataset available

**Steps**:

1. Navigate to the pipeline page in Machine Learning Designer
   - Element: **Machine Learning Designer** (link) — console home page
   - Notes: 

2. Select the Swing Recommendation component
   - Element: **Swing Recommendation** (panel) — pipeline editor
   - Notes: 

3. Configure parameters in the Fields Setting tab
   - Element: **Fields Setting** (tab) — component properties panel
   - Notes: 

4. Configure parameters in the Parameters Setting tab
   - Element: **Parameters Setting** (tab) — component properties panel
   - Notes: 

5. Configure parameters in the Execute Tuning tab
   - Element: **Execute Tuning** (tab) — component properties panel
   - Notes: 

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| itemCol | text_input | Yes | — | The name of the item column. |
| initRecommCol | text_input | No | — | The name of the initially recommended item column. |
| reservedCols | text_input | No | — | The names of the reserved columns of the algorithm. |
| recommCol | text_input | Yes | — | The name of the recommendation result column. |
| k | number_input | No | 10 | The number of top recommended items. |
| numThreads | number_input | No | 1 | The number of threads of the component. |
| Number of Workers | number_input | Yes | — | The number of worker nodes. |
| Memory per worker | number_input | Yes | — | The memory size of each worker node. Unit: MB. |

### 配置物品召回算法 (Configure Item Recall Algorithm)

**Navigation**: Console > Machine Learning > Pipeline Designer > Swing Train Component Configuration

**Prerequisites**:
- A training dataset and test dataset
- MaxCompute tables with appropriate fields
- MaxCompute client installed and configured

**Steps**:

1. Open Machine Learning Designer
   - Element: **Machine Learning Designer** (link) — Console home page
   - Notes: 

2. Select the Swing Train component
   - Element: **Swing Train** (panel) — Pipeline configuration tab
   - Notes: 

3. Configure parameters in the Field Setting tab
   - Element: **Field Setting** (tab) — Pipeline configuration tab
   - Notes: 

4. Set item column name
   - Element: **itemCol** (text_input) — Field Setting tab
   - Notes: 

5. Set user column name
   - Element: **userCol** (text_input) — Field Setting tab
   - Notes: 

6. Configure parameters in the Parameter Setting tab
   - Element: **Parameter Setting** (tab) — Pipeline configuration tab
   - Notes: 

7. Set alpha parameter
   - Element: **alpha** (text_input) — Parameter Setting tab
   - Notes: Default value: 1.0

8. Set maxItemNumber parameter
   - Element: **maxItemNumber** (text_input) — Parameter Setting tab
   - Notes: Default value: 1000

9. Set minUserItems parameter
   - Element: **minUserItems** (text_input) — Parameter Setting tab
   - Notes: Default value: 10

10. Configure execution tuning parameters
    - Element: **Execution Tuning** (tab) — Pipeline configuration tab
    - Notes: 

11. Set number of workers
    - Element: **Number of Workers** (text_input) — Execution Tuning tab
    - Notes: Valid values: 1 to 9999

12. Set memory per worker
    - Element: **Memory per worker, unit MB** (text_input) — Execution Tuning tab
    - Notes: Valid values: 1024 to 65536

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| itemCol | text_input | Yes | None | The name of the item column. |
| userCol | text_input | Yes | None | The name of the user column. |
| alpha | text_input | No | 1.0 | The alpha parameter, which is a smoothing factor. |
| userAlpha | text_input | No | 5.0 | The alpha parameter for users. |
| userBeta | text_input | No | -0.35 | The beta parameter for users. |
| resultNormalize | checkbox | No | true, false | Specifies whether to normalize the results. |
| maxItemNumber | text_input | No | 1000 | The maximum number of users who use an item for the calculation. |
| minUserItems | text_input | No | 10 | The minimum number of items used by a user for the calculation. |
| maxUserItems | text_input | No | 1000 | The maximum number of items used by a user for the calculation. |
| Number of Workers | text_input | Yes | 1 | The number of nodes. Valid values: 1 to 9999. |
| Memory per worker, unit MB | text_input | Yes | 1024 | The memory size of each node. Unit: MB. Valid values: 1024 to 65536. |

### 计算边聚类系数 (Calculate Edge Clustering Coefficient)

**Navigation**: Machine Learning Designer > Pipeline Details > Add Component

**Prerequisites**:
- A pipeline must be created in Machine Learning Designer
- The input edge table must be prepared

**Steps**:

1. Add the Edge Clustering Coefficient component to the pipeline
   - Element: **Edge Clustering Coefficient** (button) — Pipeline details page
   - Notes: This component is used for network analysis tasks.

2. Configure the parameters on the Fields Setting tab
   - Element: **Fields Setting** (tab) — Component configuration panel
   - Notes: Select the start and end vertex columns from the edge table.

3. Set the number of workers for parallel job execution
   - Element: **Workers** (button) — Tuning tab
   - Notes: Adjust this parameter based on the data size and system resources.

4. Run the pipeline
   - Element: **Run** (button) — Upper-left corner of the canvas
   - Notes: Click the run button to execute the pipeline and generate results.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Start Vertex | dropdown | Yes | flow_out_id, flow_in_id | Select the start vertex column from the edge table. |
| End Vertex | dropdown | Yes | flow_out_id, flow_in_id | Select the end vertex column from the edge table. |
| Workers | number_input | No | 4096 | Set the number of workers for parallel job execution. |
| Memory Size per Worker (MB) | number_input | No | 4096 | Set the maximum memory size per worker in MB. |
| Data Split Size (MB) | number_input | No | 64 | Set the data split size in MB for processing. |

### 计算模块度分数 (Compute Modularity Score)

**Navigation**: Visualized Modeling (Designer)

**Prerequisites**:
- An active PAI workspace with access to Machine Learning Designer
- An input edge table with source vertex, source group, target vertex, and target group columns

**Steps**:

1. Log on to the PAI console
   - Element: **PAI console** (link) — homepage
   - Notes: 

2. Navigate to Visualized Modeling (Designer)
   - Element: **Visualized Modeling (Designer)** (menu) — left navigation panel
   - Notes: 

3. Drag the Modularity component onto the canvas
   - Element: **Modularity** (button) — component palette
   - Notes: 

4. Configure parameters in the right-side pane
   - Element: **Fields setting** (section) — right-side pane
   - Notes: 

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Source Vertex Column | dropdown | Yes | flow_out_id | The column containing source vertices in the edge list |
| Initial Vertex Label Column | dropdown | Yes | group_out_id | The group each source vertex belongs to |
| Target Vertex Column | dropdown | Yes | flow_in_id | The column containing target vertices in the edge list |
| Target Vertex Label Column | dropdown | Yes | group_in_id | The group each target vertex belongs to |
| Number of Workers | text_input | No | — | The number of workers to run in parallel. Higher values increase communication overhead. |
| Worker Memory (MB) | number_input | No | 4096 | Maximum memory per worker, in MB. Exceeding this limit throws an OutOfMemory exception. |

### 配置PageRank组件 (Configure PageRank Component)

**Navigation**: Console > PAI > Designer > Workflow

**Prerequisites**:
- A workflow in the Designer interface
- Access to the PAI platform

**Steps**:

1. Add the PageRank component
   - Element: **PageRank** (button) — right side of the interface
   - Notes: This is done within the Designer workflow.

2. Configure parameters
   - Element: **Source vertex column** (text_input) — right side of the interface
   - Notes: Select the column containing source vertices of the edge list.

3. Configure parameters
   - Element: **Destination vertex column** (text_input) — right side of the interface
   - Notes: Select the column containing destination vertices of the edge list.

4. Configure parameters
   - Element: **Edge weight column** (text_input) — right side of the interface
   - Notes: Select the column containing edge weights.

5. Configure parameters
   - Element: **Maximum iterations** (text_input) — right side of the interface
   - Notes: Set the maximum number of iterations for the algorithm.

6. Configure parameters
   - Element: **Damping factor** (text_input) — right side of the interface
   - Notes: Set the damping factor for the algorithm.

7. Configure parameters
   - Element: **Number of processes** (text_input) — right side of the interface
   - Notes: Set the number of nodes for parallel job execution.

8. Configure parameters
   - Element: **Memory size per worker** (text_input) — right side of the interface
   - Notes: Set the maximum memory size for a single job.

9. Run the workflow
   - Element: **Run** (button) — upper-left corner
   - Notes: Click the Run button to execute the workflow.

10. View the output
    - Element: **View Data > Output of SQL Script** (menu) — right-click component
    - Notes: Right-click the component and select View Data > Output of SQL Script to see the results.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Source vertex column | dropdown | Yes | flow_out_id | The column that contains the source vertices of the edge list. |
| Destination vertex column | dropdown | Yes | flow_in_id | The column that contains the destination vertices of the edge list. |
| Edge weight column | dropdown | No | weight | The column that contains the edge weights. |
| Maximum iterations | number_input | No | 30 | The algorithm stops iterating when it converges. |
| Damping factor | text_input | No | None | The probability that a user continues browsing after reaching a webpage. |
| Number of processes | number_input | No | Not set | The number of nodes for parallel job execution. |
| Memory size per worker | number_input | No | 4096 | The maximum memory size for a single job. Unit: MB. |

### 计算顶点聚类系数 (Calculate Vertex Clustering Coefficient)

**Navigation**: Pipeline page (via SQL Script)

**Prerequisites**:
- —

**Steps**:

1. Add a SQL Script component
   - Element: **SQL Script component** (button) — Pipeline page
   - Notes: Deselect 'Use Script Mode' and 'Whether the system adds a create table statement'.

2. Enter SQL statements to create input and output tables
   - Element: **SQL Script component** (text_input) — SQL Script component
   - Notes: Create the input edge table and output table with the specified structure.

3. Add another SQL Script component
   - Element: **SQL Script component** (button) — Pipeline page
   - Notes: Deselect 'Use Script Mode' and 'Whether the system adds a create table statement'.

4. Enter PAI commands to run the algorithm
   - Element: **SQL Script component** (text_input) — SQL Script component
   - Notes: Connect the two SQL Script components and enter the PAI command with the required parameters.

5. Run the pipeline
   - Element: **Run button** (button) — Upper-left corner
   - Notes: Click the Run button to execute the pipeline.

6. View the results
   - Element: **View Data > SQL Script Output** (link) — Right-click menu
   - Notes: Right-click the SQL Script component and choose 'View Data > SQL Script Output' to see the results.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Start Vertex | text_input | Yes | — | The start vertex column in the edge table. |
| End Vertex | text_input | Yes | — | The end vertex column in the edge table. |
| Largest Vertex Degree | number_input | No | 500 | Nodes with a vertex degree larger than this value are sampled instead of fully computed. |
| Workers | number_input | No | — | Number of workers for parallel execution. Higher values increase parallelism but also increase framework communication overhead. |
| Memory Size per Worker (MB) | number_input | No | 4096 | Maximum memory per worker. If memory usage exceeds this value, an OutOfMemory error is reported. |
| Data Split Size (MB) | number_input | No | 64 | Size of each data split. |

### 查找K核 (Find K-core)

**Navigation**: Platform for AI (PAI) > Machine Learning Designer > Pipeline Canvas

**Prerequisites**:
- An edge table with vertex columns
- Understanding of graph theory concepts

**Steps**:

1. Add the K-Core component to the pipeline canvas
   - Element: **K-Core** (button) — Pipeline canvas in Machine Learning Designer
   - Notes: 

2. Configure parameters in the Fields Setting tab
   - Element: **Fields Setting** (tab) — Component configuration panel
   - Notes: 

3. Select source and target vertex columns
   - Element: **Source Vertex Column** (dropdown) — Fields Setting tab
   - Notes: Choose from available columns in the edge table

4. Set the k value for coreness
   - Element: **k** (text_input) — Parameters Setting tab
   - Notes: Default value is 1

5. Configure workers and memory settings
   - Element: **Workers** (text_input) — Tuning tab
   - Notes: Adjust based on computational requirements

6. Run the PAI command in an SQL Script component
   - Element: **Run** (button) — SQL Script component
   - Notes: Ensure the command syntax is correct

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Source Vertex Column | dropdown | Yes | flow_out_id, other_column | The start vertex column in the edge table. |
| Target Vertex Column | dropdown | Yes | flow_in_id, other_column | The end vertex column in the edge table. |
| k | number_input | Yes | 1 | The coreness of a vertex. |
| Workers | number_input | No | Not specified | The number of vertices for parallel job execution. |
| Memory Size per Worker | number_input | No | 4096 | The maximum memory per job. Unit: MB. |

### 最大连通子图 (Maximum Connected Subgraph)

**Navigation**: PAI Console > Machine Learning Designer > Pipeline Page

**Prerequisites**:
- An edge table with node connections
- Access to the PAI console

**Steps**:

1. Add a SQL Script component to the canvas
   - Element: **Add Component** (button) — Canvas area
   - Notes: This step is required to create the input edge table.

2. Run SQL statements to create the input edge table
   - Element: **SQL Script** (text_input) — Component properties panel
   - Notes: Ensure the SQL script includes the necessary data for the graph.

3. Add another SQL Script component to the canvas
   - Element: **Add Component** (button) — Canvas area
   - Notes: This step is required to execute the algorithm.

4. Run PAI commands to execute the algorithm
   - Element: **SQL Script** (text_input) — Component properties panel
   - Notes: Use the provided PAI command template with appropriate parameters.

5. View the results of the algorithm execution
   - Element: **View Data > SQL Script Output** (menu) — Component context menu
   - Notes: This action displays the output table with node groupings.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Start Vertex | text_input | Yes | — | The start vertex column in the edge table. |
| End Node | text_input | Yes | — | The end vertex column in the edge table. |
| Workers | number_input | No | — | The number of worker nodes for parallel job execution. |
| Memory Size per Worker (MB) | number_input | No | 4096 | The maximum memory per worker, in MB. |
| Data Split Size (MB) | number_input | No | 64 | The size of each data split, in MB. |
| inputEdgeTableName | text_input | Yes | — | The name of the input edge table. |
| fromVertexCol | text_input | Yes | — | The start vertex column in the input edge table. |
| toVertexCol | text_input | Yes | — | The end vertex column in the input edge table. |
| outputTableName | text_input | Yes | — | The name of the output table. |

### 三角计数 (Triangle Counting)

**Navigation**: Machine Learning Designer > Pipeline > Add Component > SQL Script

**Prerequisites**:
- A graph dataset with edge information
- Access to Machine Learning Designer

**Steps**:

1. Add the SQL Script component to the pipeline
   - Element: **SQL Script** (button) — Pipeline editor
   - Notes: Select the component from the available tools in the palette.

2. Configure parameters in the Parameters Setting tab
   - Element: **Parameters Setting** (tab) — Component properties panel
   - Notes: Clear 'Use Script Mode' and 'Whether the system adds a create table statement' checkboxes.

3. Enter SQL statements in the SQL Script editor
   - Element: **SQL Script** (text_input) — Component properties panel
   - Notes: Input the required SQL code for creating tables and executing the triangle counting algorithm.

4. Run the pipeline
   - Element: **Run** (button) — Upper-left corner of the canvas
   - Notes: Click the run button to execute the pipeline.

5. View the output data
   - Element: **View data** (link) — Component context menu
   - Notes: Select 'SQL Script Output' to see the results of the triangle counting algorithm.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Start Vertex | text_input | Yes | — | The start vertex column in the edge table. |
| End Vertex | text_input | Yes | — | The end vertex column in the edge table. |
| Largest Vertex Degree | number_input | No | 500 | The vertex degree threshold above which sampling is applied. |
| Workers | number_input | No | — | The number of vertices for parallel job execution. |
| Memory Size per Worker (MB) | number_input | No | 4096 | The maximum memory available to a single job. Unit: MB. |
| Data Split Size (MB) | number_input | No | 64 | The data split size. Unit: MB. |

### 标签传播聚类 (Label Propagation Clustering)

**Navigation**: PAI Console > Pipeline Editor > Add Component > Label Propagation Clustering

**Prerequisites**:
- A graph dataset with vertex and edge tables
- Understanding of graph clustering concepts

**Steps**:

1. Add the Label Propagation Clustering component to the pipeline canvas
   - Element: **Label Propagation Clustering** (button) — Pipeline canvas
   - Notes: This is typically found in the components palette under the 'Clustering' category.

2. Configure the vertex and edge table parameters
   - Element: **Vertex Table: Vertex Column** (text_input) — Fields Setting tab
   - Notes: Enter the name of the column that contains vertex identifiers in the vertex table.

3. Set the maximum number of iterations
   - Element: **Maximum Iterations** (text_input) — Parameters Setting tab
   - Notes: This determines how many times the algorithm will iterate through the graph.

4. Specify the number of workers for parallel execution
   - Element: **Workers** (text_input) — Tuning tab
   - Notes: Adjust this value based on your system's capabilities and the size of your dataset.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Vertex Table: Vertex Column | text_input | Yes | — | Vertex column name in the vertex table. |
| Vertex Table: Weight Column | text_input | No | — | Weight column name in the vertex table. |
| Edge Table: Source Vertex Column | text_input | Yes | — | Source vertex column name in the edge table. |
| Edge Table: Target Vertex Column | text_input | Yes | — | Target vertex column name in the edge table. |
| Edge Table: Weight Column | text_input | No | — | Weight column name in the edge table. |
| Maximum Iterations | number_input | Yes | 30 | Maximum number of iterations. Default: 30. |
| Workers | number_input | No | — | Number of workers for parallel execution. Higher values increase parallelism but also communication costs. |
| Memory Size per Worker (MB) | number_input | No | 4096 | Maximum memory per worker in MB. Default: 4096. If memory usage exceeds this value, an OutOfMemory error occurs. |

### 单源最短路径 (Single-source Shortest Path)

**Navigation**: Machine Learning Designer > Pipeline > Add Component > SQL Script

**Prerequisites**:
- A valid input edge table with appropriate columns
- Understanding of graph theory concepts

**Steps**:

1. Add the SQL Script component to the pipeline
   - Element: **SQL Script** (button) — Pipeline canvas
   - Notes: Ensure the component is properly connected to other components in the pipeline.

2. Configure parameters on the Parameters Setting tab
   - Element: **Parameters Setting** (tab) — Component properties panel
   - Notes: Clear 'Use Script Mode' and 'Whether the system adds a create table statement' if necessary.

3. Enter the SQL script in the SQL Script editor
   - Element: **SQL Script** (text_input) — Component properties panel
   - Notes: Ensure the script includes the PAI command for SSSP.

4. Click the run button to execute the pipeline
   - Element: **Run button** (button) — Upper-left corner of the canvas
   - Notes: Monitor the pipeline execution status in the console.

5. View the output data from the SQL Script component
   - Element: **View Data > SQL Script Output** (menu) — Component context menu
   - Notes: This will display the results of the single-source shortest path calculation.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Source Vertex Column | dropdown | Yes | flow_out_id, other_column | The column in the edge table that represents the start vertex of each edge. |
| Target Vertex Column | dropdown | Yes | flow_in_id, other_column | The column in the edge table that represents the end vertex of each edge. |
| Edge Weight Column | dropdown | No | edge_weight, other_column | The column in the edge table that contains the edge weight. |
| Initial Node ID | text_input | Yes | a | The source vertex from which shortest paths are calculated. |
| Number of Workers | number_input | No | — | The number of workers for parallel execution. Higher values increase parallelism but also increase framework communication overhead. |
| Worker Memory (MB) | number_input | No | 4096 | The maximum memory each worker can use, in MB. Default: 4096. If a worker exceeds this limit, an OutOfMemory error is reported. |

### 计算树深度 (Calculate Tree Depth)

**Navigation**: Machine Learning Designer > Pipeline Canvas > Add Component > Tree Depth

**Prerequisites**:
- A directed edge table with start and end nodes
- Understanding of graph structures

**Steps**:

1. Add the Tree Depth component to your pipeline
   - Element: **Tree Depth** (button) — Pipeline canvas
   - Notes: Select the component from the available algorithms.

2. Configure the Fields setting tab
   - Element: **Edge Table: Start vertex column** (dropdown) — Fields setting tab
   - Notes: Select the column containing the start node of each edge.

3. Configure the Fields setting tab
   - Element: **Edge Table: End vertex column** (dropdown) — Fields setting tab
   - Notes: Select the column containing the end node of each edge.

4. Configure the Tuning tab
   - Element: **Workers** (text_input) — Tuning tab
   - Notes: Set the number of parallel workers for processing.

5. Run the pipeline
   - Element: **Run** (button) — Upper-left corner of the canvas
   - Notes: Click the Run button to execute the pipeline.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Edge Table: Start vertex column | dropdown | Yes | flow_out_id | The column in the edge table that contains the start node of each edge. |
| Edge Table: End vertex column | dropdown | Yes | flow_in_id | The column in the edge table that contains the end node of each edge. |
| Workers | number_input | No | System default | The number of parallel workers. Higher values increase parallelism but also increase inter-worker communication overhead. |
| Memory size per worker | number_input | No | 4096 | The maximum memory allocated to each worker, in MB. Default: 4096. If a worker exceeds this limit, an OutOfMemory error is reported. |
| Data split size (MB) | number_input | No | 64 | The size of each data partition, in MB. Default: 64. Decrease this value to create more, smaller partitions for better load balancing on uneven graphs. |

### 计算向量距离 (Compute Vector Distances)

**Navigation**: Console > PAI > Pipeline > Add Component

**Prerequisites**:
- A table with vector data
- Understanding of vector similarity metrics

**Steps**:

1. Add the Semantic Vector Distance component to the pipeline
   - Element: **Semantic Vector Distance** (button) — Pipeline page
   - Notes: Select this component from the available tools in the pipeline builder.

2. Configure the component parameters
   - Element: **Fields setting** (tab) — Component configuration panel
   - Notes: Set the ID column and vector columns for the input data.

3. Set the number of closest vectors to output
   - Element: **Number of closest vectors to output** (text_input) — Parameters setting section
   - Notes: Enter the desired number of nearest vectors to return.

4. Choose the distance calculation mode
   - Element: **Distance calculation mode** (dropdown) — Parameters setting section
   - Notes: Select from Euclidean, Cosine, or Manhattan distance methods.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| ID column | text_input | Yes | — | The name of the ID column. Leave blank to use all vectors in the input table for calculation. |
| Vector columns | text_input | Yes | — | The names of columns that contain vectors. |
| Number of closest vectors to output | number_input | No | 5 | The number of nearest vectors returned per query vector. |
| Distance calculation mode | dropdown | No | euclidean, cosine, manhattan | The method used to compute the distance between vectors. |
| Distance threshold | number_input | No | +∞ | Filters the output to include only vector pairs whose distance is within this value. |

## 常见问题

Q: Where can I find the MTable Assembler component in the PAI console?
A: You can find the MTable Assembler component by navigating to Console > PAI > Components > MTable Assembler in the left navigation panel.

Q: What happens if I leave the "Hypothesized Mean" field empty in the One-sample T-test component?
A: If you leave the "Hypothesized Mean" field empty, it defaults to 0, which means the test will check if the sample mean is significantly different from zero.

Q: Can I modify the number of workers after creating a Label Propagation Clustering component?
A: Yes, you can modify the number of workers by editing the component configuration in the Tuning tab before running the pipeline.

Q: What permissions do I need to run the Prophet time series forecasting component?
A: You need access to the PAI console, Machine Learning Designer, and appropriate permissions to read the input data tables and write to the output location.

Q: How do I handle missing values in the Whole Table Statistics component?
A: The Whole Table Statistics component automatically calculates the number of missing values for each column as part of its standard output metrics.