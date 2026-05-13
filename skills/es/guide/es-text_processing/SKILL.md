---
name: es-text_processing
description: |
  This guide covers step-by-step console operations for Elasticsearch text processing features, including configuring fuzzy queries with query analysis and setting up e-commerce-specific query analysis rules. It explains how to navigate the console, define index schemas with appropriate analyzers (e.g., Fuzzy Analysis, Chinese - General Analysis), map data source fields, configure synonym intervention dictionaries, and enable features like stop word filtering, spelling correction, term weight analysis, and named entity recognition (NER). Operations are performed through the Elasticsearch or OpenSearch management console GUI without using APIs.
  Trigger: 控制台,console,操作,界面,管理台,dashboard,页面,fuzzy query,query analysis,模糊查询,查询分析,电商搜索,Elasticsearch,OpenSearch,text processing,文本处理,analysis method,synonym,intervention dictionary,stop word filtering,spelling correction,term weight analysis,named entity recognition,NER
---

# Elasticsearch 文本处理 (Text Processing) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 配置带分析的模糊查询 (Configure Fuzzy Query with Analysis) | Console > Elasticsearch > Instance Management > Application Details > Offline Change | An application instance already created, Access to the instance management page, Data source field mapping available, Offline version built successfully | Set up fuzzy search combined with query analysis using multiple fields and analyzers |
| 电商场景查询分析 (E-commerce Query Analysis) | Search Algorithm Center > Retrieval Configuration | Access to OpenSearch console, Existing search index configuration | Configure e-commerce-specific query analysis rules with features like synonym expansion and NER |

## 操作步骤

### 配置带分析的模糊查询 (Configure Fuzzy Query with Analysis)

**Navigation**: Console > Elasticsearch > Instance Management > Application Details > Offline Change

**Prerequisites**:
- An application instance already created
- Access to the instance management page
- Data source field mapping available
- Offline version built successfully

**Steps**:

1. On the instance management page, find your target application and click **Details**, then click **Offline Change**
   - Element: **Details** (link) — in the application row
   - Notes: This opens the offline change workflow

2. Add two fields: `brand` as **SHORT_TEXT** and `brand_text` as **TEXT**
   - Element: **Next** (button) — bottom-right of the field configuration panel
   - Notes: Both fields will be mapped to the same source field later

3. On the **Configure Index Schema** page, set the analyzer for each field:
   - For index `brand`, select **Fuzzy Analysis**
   - For index `brand_text`, select **Chinese - General Analysis**
   - Element: **Fuzzy Analysis** (dropdown) — under the Analysis Method column
   - Notes: The dropdown shows available analyzers per field type

4. Proceed to **Configure Data Source** and click **Edit** to map both `brand` and `brand_text` to the same data source field (e.g., `brand`)
   - Element: **Edit** (button) — next to the data source mapping section
   - Notes: Ensure both fields point to the identical source column

5. Click **Finish** and wait for the offline version to build; verify the status changes to **Normal**
   - Element: **Finish** (button) — bottom of the data source page
   - Notes: Do not proceed until status is **Normal**

6. Navigate to query analysis settings and select the **Synonym** feature
   - Element: **Synonym** (radio) — in the Feature selection section
   - Notes: This enables synonym-based query expansion

7. Choose a **Synonym Intervention Dictionary** from the dropdown
   - Element: **Synonym Intervention Dictionary** (dropdown) — appears after selecting Synonym
   - Notes: Must have a pre-uploaded dictionary

8. In the test section, add a synonym intervention entry (e.g., "soso => qq") for testing
   - Element: **Add a synonym intervention entry** (text_input) — in the test panel
   - Notes: Used to validate real-time synonym behavior

9. Test the query using `brand_text:'soso' OR brand:'soso'` and click **Test the results**
   - Element: **Test the results** (button) — bottom of the page
   - Notes: Compare results with and without the `qp=your_rule_name` parameter to see analysis effect

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Analysis Method | dropdown | Yes | Fuzzy Analysis, Chinese - General Analysis | Specifies the text analysis method applied to the field during indexing and querying |
| Feature | radio | Yes | Synonym | Selects the query analysis feature to apply, such as synonym expansion |
| Synonym Intervention Dictionary | dropdown | Yes | — | Choose a predefined dictionary to apply synonym rules for query expansion |

### 电商场景查询分析 (E-commerce Query Analysis)

**Navigation**: Search Algorithm Center > Retrieval Configuration

**Prerequisites**:
- Access to OpenSearch console
- Existing search index configuration

**Steps**:

1. Log on to the OpenSearch console
   - Element: **Log on to the OpenSearch console** (link) — top-right corner of the landing page
   - Notes: Requires valid Alibaba Cloud credentials

2. In the left-side navigation pane, go to **Search Algorithm Center > Retrieval Configuration**
   - Element: **Search Algorithm Center > Retrieval Configuration** (menu) — under Algorithm Management
   - Notes: This opens the retrieval configuration dashboard

3. Click **Query Analysis Rule Configuration** in the left-side pane
   - Element: **Query Analysis Rule Configuration** (link) — nested under Retrieval Configuration
   - Notes: Displays existing rules if any

4. Click **Create** to start defining a new rule
   - Element: **Create** (button) — top-right of the rule list
   - Notes: Opens the **Add Rule panel**

5. In the **Add Rule panel**, configure the following:
   - Set **Rule Name** (e.g., `ecommerce_qa_rule`)
   - Define **Index Range** (e.g., `product_index_*`)
   - Select **Industry Type** as **E-commerce**
   - Enable desired **Enabled Features** via checkboxes
   - Element: **Add Rule panel** (panel) — center of the page
   - Notes: All fields marked required must be filled

6. After saving, perform a **search test** to validate behavior
   - Element: **search test** (button) — appears after rule creation
   - Notes: Enter sample queries like "iphnoe" to test spelling correction

7. To apply the rule online, go back to the rule list, open **Index Orientation** menu, and set this rule as the default
   - Element: **Index Orientation** (menu) — in the rule action column
   - Notes: Only the default rule affects live queries

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Rule Name | text_input | Yes | — | Name of the query analysis rule |
| Index Range | text_input | Yes | — | Range of indexes to which the rule applies |
| Industry Type | dropdown | Yes | E-commerce, Other | Type of industry for which the rule is configured |
| Enabled Features | checkbox | Yes | Stop word filtering, Spelling correction, Term weight analysis, Synonym configuration, Named entity recognition (NER) | Features to enable for query analysis |

## 常见问题

Q: Where can I configure fuzzy search with synonym expansion in the Elasticsearch console?
A: Navigate to Console > Elasticsearch > Instance Management > Application Details > Offline Change. After setting up fields with Fuzzy Analysis and Chinese - General Analysis, enable the Synonym feature and select a synonym intervention dictionary.

Q: What happens if I don’t map both `brand` and `brand_text` to the same data source field?
A: The fuzzy and analyzed queries will operate on different data, leading to inconsistent or incomplete search results. Both fields must point to the same source column to ensure unified document representation.

Q: Can I modify a query analysis rule after it’s been created and set as default?
A: Yes, you can edit the rule parameters at any time. However, changes take effect immediately for online queries once saved, so test thoroughly in the sandbox before applying to production.

Q: What permissions are required to access Query Analysis Rule Configuration in OpenSearch?
A: You need the `AliyunOpenSearchFullAccess` policy or a custom policy granting `opensearch:UpdateApp`, `opensearch:DescribeApp`, and `opensearch:ListApps` permissions for the relevant instances.

Q: Why isn’t my synonym intervention working during testing?
A: Ensure (1) the synonym dictionary is uploaded and selected, (2) the query includes the `qp=rule_name` parameter (or the rule is set as default), and (3) the test query matches the dictionary format (e.g., "soso" should expand to "qq" if defined).