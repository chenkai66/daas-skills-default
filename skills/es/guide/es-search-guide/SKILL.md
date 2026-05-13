---
name: es-search-guide
description: |
  This guide covers Elasticsearch and OpenSearch console operations for search functionality including query testing, search strategy management, result summarization, industry template conversion, query analysis (NER, spelling correction, term weight), stop word filtering, synonym configuration, and tailored retrieval model creation.
  Trigger: NER, console, dashboard, industry template, result summary, search quality, search strategy, snippet, spelling correction, stop word, synonym, term weight, 停用词, 同义词, 命名实体识别, 拼写纠错, 控制台, 搜索优化, 搜索增强, 搜索摘要, 搜索测试, 搜索算法, 搜索质量, 操作, 文本预处理, 查询优化, 查询分析, 查询测试, 检索测试, 电商版, 界面, 策略管理, 算法配置, 管理台, 结果摘要, 行业模板, 词权重, 语义理解, 页面
---

# Elasticsearch 搜索 (Search) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 测试搜索查询 (Test Search Queries) | Instance Management > Management > Query Test | Successful cluster deployment | Test different types of search queries in the console |
| 管理搜索策略 (Manage Search Strategy) | Console > Elasticsearch > Search Strategy Management | An Elasticsearch instance is already created, User has sufficient permissions to manage search strategies | Configure throttling policies and performance settings for search queries |
| 配置搜索结果摘要 (Configure Search Result Summary) | Console > Feature Extensions > Search Result Display | An index must be created for the field used to highlight query terms, The field must be of TEXT type and analyzable, Proper analysis rules configured for the field | Set up how text snippets are generated and displayed in search results |
| 转换为行业模板 (Convert to Industry Template) | Console > Elasticsearch > Instance Management > Convert to Industry-specific Enhanced Edition | Dedicated application type, Application must be upgraded to Dedicated type if it is currently Shared, Field names corresponding to field tags must be added in the application schema, Index names corresponding to index tags must be added in the index schema | Upgrade general-purpose applications to e-commerce enhanced templates |
| 查询分析 (Query Analysis) | Search Algorithm Center > Retrieval Configuration > Query Analysis Rule Management | Access to OpenSearch console, Application name selection, Online or offline version selection | Configure NER, spelling correction, term weight, stop words, and synonyms |
| 配置停用词过滤 (Configure Stop Word Filtering) | Search Algorithm Center > Retrieval Configuration > Query Analysis Rule Management | Access to OpenSearch console, Application name and version selected | Filter meaningless words from search queries using built-in or custom dictionaries |
| 配置同义词 (Configure Synonym) | Search Algorithm Center > Retrieval Configuration > Query Analysis Rule Management | Access to OpenSearch console, Application name and version selection | Define synonym mappings to expand search coverage |
| 创建定制检索模型 (Create Tailored Retrieval Model) | Console > Search Algorithm Center > Retrieval Configuration > Tailored Retrieval Models | Application must be of Advanced Edition, Dedicated application environment, Elasticsearch engine instance not supported | Build business-specific retrieval models for improved search relevance |

## 操作步骤

### 测试搜索查询 (Test Search Queries)

**Navigation**: Instance Management > Management > Query Test

**Prerequisites**:
- Successful cluster deployment

**Steps**:

1. Navigate to **Instance Management** (menu) — left navigation panel
2. Select a clause type from the **dropdown list** (dropdown) — main content area  
   - Notes: Select from options like SQL Query, HA3 Query, or RESTAPI Query
3. Enter query statement in the required field and click **Search** (button) — top-right corner

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| query | text_input | Yes | — | Field for entering the query statement |
| kvpair | text_input | No | — | Optional field for adding additional clauses |

### 管理搜索策略 (Manage Search Strategy)

**Navigation**: Console > Elasticsearch > Search Strategy Management

**Prerequisites**:
- An Elasticsearch instance is already created
- User has sufficient permissions to manage search strategies

**Steps**:

1. Navigate to the **Search Strategy Management** (link) — left navigation panel
2. Click the **Create New Strategy** (button) — top-right corner  
   - Notes: Available only if the user has write permissions
3. Select a throttling policy from the **Throttling Policy** (dropdown) — main content area  
   - Notes: The list includes predefined policies such as 'High Performance', 'Balanced', and 'Low Latency'

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Strategy Name | text_input | Yes | — | Enter a unique name for the search strategy |
| Description | text_input | No | — | Optional description to explain the purpose of this strategy |
| Throttling Policy | dropdown | Yes | High Performance, Balanced, Low Latency | Defines the resource allocation and query execution limits |

### 配置搜索结果摘要 (Configure Search Result Summary)

**Navigation**: Console > Feature Extensions > Search Result Display

**Prerequisites**:
- An index must be created for the field used to highlight query terms
- The field must be of TEXT type and analyzable
- Proper analysis rules configured for the field

**Steps**:

1. Log on to the OpenSearch console via **Log on to the OpenSearch console** (link) — top navigation
2. Navigate to **Feature Extensions &gt; Search Result Display** (menu) — left-side navigation pane
3. Click **configure the search result summary** (button) — main content area  
   - Notes: Screenshot shows HTML tag configuration for the title field with em tag set

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Field | text_input | Yes | — | The fields for which you want to configure a summary. Must be TEXT type and analyzable. |
| Segment Length | number_input | Yes | — | The maximum length of a segment in characters. |
| HTML Tag for Highlight | text_input | Yes | — | The HTML tag used to highlight query terms in red (e.g., em, strong). Must include both opening and closing tags. |
| Segment Connector | text_input | Yes | — | The connector used to join multiple segments in the summary. |
| Number of Segments | number_input | Yes | — | The number of segments to display in the search result summary. |

### 转换为行业模板 (Convert to Industry Template)

**Navigation**: Console > Elasticsearch > Instance Management > Convert to Industry-specific Enhanced Edition

**Prerequisites**:
- Dedicated application type
- Application must be upgraded to Dedicated type if it is currently Shared
- Field names corresponding to field tags must be added in the application schema
- Index names corresponding to index tags must be added in the index schema

**Steps**:

1. Select a General-purpose Edition application on the Instance Management page, then right-click and choose **More** (menu) — right-click context menu of the application row
2. Click **Convert to Industry-specific Enhanced Edition** (link) — dropdown menu under 'More'  
   - Notes: User is redirected to the purchase page after selection
3. After upgrade, go to the instance details page by clicking **Details** (button) — instance card actions panel
4. Click **Adapt Industry Template** (button) — main content area
5. Go to the **Feature Selection** (tab) — top navigation panel  
   - Notes: Includes Query Analysis, Sort Policy, and Other Services
6. Click **Generate Application Schema** (button) — Application Schema section  
   - Notes: Field tags are used to auto-generate schema; required fields must be manually added
7. Switch to **Index Schema** (tab) — top navigation panel  
   - Notes: Index tags are used to auto-generate query analysis rules and sort policies
8. Switch to **Data Source** (tab) — top navigation panel  
   - Notes: Example uses RDS as data source
9. In the **Modify Query and Analysis** (section) — main content area, change index type to 'E-commerce Enhanced'; update analyzer type for intervention dictionaries to 'Industry - E-commerce General Analysis'
10. Choose sync options: check or uncheck **Sync Incremental Data** (checkbox) — bottom of configuration form  
    - Notes: If 'Do not sync' selected, incremental data during version build is not synced
11. If automatic publishing is disabled, perform manual publish by clicking **Publish** (button) — offline application's details page
12. Complete configuration and perform test by clicking **Test** (button) — bottom of configuration form

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Sync Incremental Data | checkbox | No | — | Determines whether incremental data entering the application during version building is synced to the new version |
| Automatic Publishing | radio | No | Yes, No | Controls whether the offline version is automatically published after changes are applied |

### 查询分析 (Query Analysis)

**Navigation**: Search Algorithm Center > Retrieval Configuration > Query Analysis Rule Management

**Prerequisites**:
- Access to OpenSearch console
- Application name selection
- Online or offline version selection

**Steps**:

1. Log on to the OpenSearch console via **Log on** (button) — top-right corner
2. Navigate to **Search Algorithm Center** (menu) — left-side navigation pane
3. Click **Query Analysis Rule Management** (link) — left-side pane
4. Select an application name and version from **Application name** (dropdown) — top of the page
5. Click **Create** (button) — top of the page
6. Enter a rule name in **Rule name** (text_input) — Add Rule panel
7. Set **Industry Type** (dropdown) to E-commerce — Add Rule panel
8. Select desired analysis features: **Entity Recognition**, **Spelling Correction**, **Word Weight**, **Stop Word**, or **Synonym** (checkbox) — Add Rule panel
9. Click **OK** (button) — Add Rule panel
10. Run a search test by clicking **Run** (button) — top of the page
11. Click **Index Orientation** (link) — Query Analysis Rule Management page
12. Specify the created query analysis rule as default via **Default query analysis rule** (dropdown) — Index Orientation section

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Rule name | text_input | Yes | — | Name of the query analysis rule |
| Indexes | dropdown | Yes | — | Select indexes for the rule |
| Industry Type | dropdown | Yes | E-commerce | Select the industry type for the rule |
| Entity Recognition | checkbox | Yes | — | Enable entity recognition for the rule |
| Spelling Correction | checkbox | No | — | Enable spelling correction for the query analysis rule |
| Word Weight | checkbox | Yes | — | Enable word weight analysis for the query |
| Stop Word | checkbox | Yes | — | Enable stop word filtering |
| Synonym | checkbox | Yes | — | Enable synonym expansion |

### 配置停用词过滤 (Configure Stop Word Filtering)

**Navigation**: Search Algorithm Center > Retrieval Configuration > Query Analysis Rule Management

**Prerequisites**:
- Access to OpenSearch console
- Application name and version selected

**Steps**:

1. Log on to the OpenSearch console via **Log on to the OpenSearch console** (link) — top navigation pane
2. Navigate to **Search Algorithm Center > Retrieval Configuration** (menu) — left-side navigation pane
3. Click **Query Analysis Rule Management** (link) — left-side pane
4. Select an application name and version from **Application name and version** (dropdown) — Query Analysis Rule Management page
5. Click **Create** (button) — Query Analysis Rule Management page
6. Set **Rule Name**, **Index Range**, and **Industry Type** parameters in the Add Rule panel
7. Select **Stop Word** (checkbox) — Add Rule panel
8. Click **OK** (button) — Add Rule panel
9. Run a search test via **Run a search test** (button) — Query Analysis Rule Management page
10. Switch to **Index Orientation** (tab) — Query Analysis Rule Management page
11. Set the created rule as default via **Set as default** (button)
12. Verify via **Check the default query analysis rule** (button)

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Rule Name | text_input | Yes | — | Name of the query analysis rule |
| Index Range | text_input | Yes | — | Range of indexes to apply the rule |
| Industry Type | dropdown | Yes | E-commerce, Media, Finance, Other | Type of industry for which the rule is applicable |

### 配置同义词 (Configure Synonym)

**Navigation**: Search Algorithm Center > Retrieval Configuration > Query Analysis Rule Management

**Prerequisites**:
- Access to OpenSearch console
- Application name and version selection

**Steps**:

1. Log on via **Log on** (button) — top-right corner
2. Navigate to **Search Algorithm Center > Retrieval Configuration** (menu) — left-side navigation pane
3. Click **Query Analysis Rule Management** (link) — left-side pane
4. Select an application name and version from **Application name and version dropdown** (dropdown) — top of the page
5. Click **Create** (button) — top of the page
6. Enter rule name and select indexes in the **Add Rule panel** (text_input) — center of the page
7. Select **Synonym** (checkbox) — Add Rule panel
8. Click **OK** (button) — bottom of the Add Rule panel
9. Run a search test via **Run a search test** (button) — top of the page
10. Switch to **Index Orientation** (tab) — top of the page
11. Set as default via **Set as default** (button) — top of the page

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Rule Name | text_input | Yes | — | Enter a name for the query analysis rule |
| Indexes | dropdown | Yes | Index 1, Index 2, Index 3 | Select the indexes to apply the rule to |

### 创建定制检索模型 (Create Tailored Retrieval Model)

**Navigation**: Console > Search Algorithm Center > Retrieval Configuration > Tailored Retrieval Models

**Prerequisites**:
- Application must be of Advanced Edition
- Dedicated application environment
- Elasticsearch engine instance not supported

**Steps**:

1. Navigate to **Search Algorithm Center** (menu) — left-side navigation panel
2. Click **Tailored Retrieval Models** (link) — left-side pane of Retrieval Configuration page
3. Select an application and click **Create** (button) — top-right corner
4. Configure **Model Name**, **Model Type**, and **Training Fields**, then click **OK** (button) — bottom of form  
   - Notes: Model Type can be Text Analyzer or Term Weight Analysis Model; Training Fields are auto-selected from current application text.
5. Click **Train** (button) — Actions column to start model training
6. In Query Analysis configuration, select a tailored retrieval model via **Select a model** (dropdown) — query analysis rule creation form  
   - Notes: Must specify model name and version if using a tailored retrieval model.
7. Go to **Dictionary Management** (link) — left-side pane of Retrieval Configuration page
8. Click **Add Intervention Entry** (button) — top of Dictionary Management page, then fill in parameters
9. Click **Details** (button) — Actions column to view model details
10. Click **View** (button) — Reference Rule column in Training History section to see referenced query analysis rules
11. Test model effect by entering a test query in **Test Text** (text_input) — Test Effect section
12. Click **Effect Comparison** (button) — top of details page to compare model performance

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Model Name | text_input | Yes | — | Enter a name based on naming requirements, such as ly_tets. |
| Model Type | dropdown | Yes | Text Analyzer, Term Weight Analysis Model, Custom Analyzer | Determines the behavior and content displayed below; affects model functionality. |
| Training Fields | dropdown | Yes | SHORT TEXT, TEXT | Select the fields to be used for training the model. |
| Basic Analyzer | dropdown | Yes | Chinese - General Analyzer, Chinese - E-commerce Analyzer, IT - Content Analyzer, Industry - General Analyzer for Gaming, Industry - Educational Q&A Search, Industry - IT Content Analysis, Industry - General Analyzer for E-commerce | Select the basic analyzer for the tailored retrieval model. |
| Normalization | dropdown | No | Uppercase to Lowercase, Traditional to Simplified Chinese, Full-width to Half-width Characters | Select normalization settings for the model. |
| Query | text_input | Yes | — | The query to be analyzed with the intervention dictionary. |
| Analyzer | dropdown | Yes | — | Specifies the analyzer used for processing the query. |
| Tailored Retrieval Model | dropdown | Yes | — | Selects the tailored retrieval model to apply in the intervention rule. |

## 常见问题

Q: Where can I test my search queries before deploying them?
A: Use the Query Test feature under Instance Management > Management > Query Test in the OpenSearch console.

Q: Can I modify a search strategy after it has been created?
A: Yes, you can edit existing search strategies through the Search Strategy Management page, provided you have the necessary permissions.

Q: What happens if I leave the HTML Tag for Highlight field empty in search result summary configuration?
A: The system requires a valid HTML tag (like "em" or "strong") to highlight query terms; leaving it empty will result in a validation error.

Q: Do I need to republish my application after converting to an industry template?
A: Yes, after adapting the industry template and configuring schemas and data sources, you must either enable automatic publishing or manually click Publish to deploy changes.

Q: Are TensorFlow or PyTorch models supported in tailored retrieval models?
A: The tailored retrieval models use proprietary training based on application data and do not directly support external ML frameworks like TensorFlow or PyTorch; they operate within the OpenSearch algorithm ecosystem.