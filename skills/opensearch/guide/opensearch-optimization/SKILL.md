---
name: opensearch-optimization
description: |
  This guide covers console-based operations for optimizing OpenSearch search performance, including configuring advanced settings for dedicated clusters, enabling feature extensions (such as result display, summaries, and slow query analysis), and performing query optimization. It provides step-by-step instructions for navigating the OpenSearch management console, interacting with UI elements, and setting key parameters like routing fields, inverted index sorting, timeout periods, and extension features.
  Trigger: 控制台, console, 操作, 界面, 管理台, dashboard, 页面, 查询优化, 专用集群, 扩展功能, 搜索设置, search optimization, dedicated cluster, feature extensions, query tuning, slow query analysis, routing field, inverted index sorting, timeout configuration, search result display, search summary, OpenSearch console, application schema, LCU consumption, performance tuning
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [优化搜索性能](../../intent/opensearch-optimize-performance/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# OpenSearch 搜索 (Search) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 配置专用集群高级功能 (Configure Dedicated Cluster Advanced Features) | Console > OpenSearch > Application Details > Modify Offline Application > Index Schema | Exclusive application or higher-specification application, Index schema access | Configure routing fields, inverted index document sorting, and query timeout to optimize search performance |
| 启用搜索扩展功能 (Enable Search Extensions) | Console > OpenSearch > [Your Instance] > Feature Extensions | OpenSearch instance created, Data uploaded to the instance | Enable and configure extensions like result display, summaries, search testing, and slow query analysis |
| 查询优化 (Query Optimization) | OpenSearch Industry Algorithm Edition > OpenSearch High-performance Search Edition > Feature Extensions > Slow Search Optimization | Access to the OpenSearch console, Application selected for slow query analysis | Enable and run slow query analysis to identify and optimize high-LCU queries |

## 操作步骤

### 配置专用集群高级功能 (Configure Dedicated Cluster Advanced Features)

**Navigation**: Console > OpenSearch > Application Details > Modify Offline Application > Index Schema

**Prerequisites**:
- Exclusive application or higher-specification application
- Index schema access

**Steps**:

1. Navigate to the application details page  
   - Element: **Online Application** (tab) — application details page

2. Modify the offline application  
   - Element: **Modify Offline Application** (button) — top navigation panel

3. Access index schema settings  
   - Element: **Index Schema** (menu) — left navigation panel

4. Configure routing field  
   - Element: **Routing Fields (Optional)** (section) — main content area

5. Select a field for routing  
   - Element: **field selection dropdown** (dropdown) — routing fields section

6. Configure inverted index sorting  
   - Element: **Document Sorting Method for Inverted Indexes** (button) — advanced settings section

7. Set sorting method  
   - Element: **Ascending/Descending** (radio) — sorting method column

8. Configure timeout period  
   - Element: **Timeout Period** (button) — advanced settings section  
   - Notes: Valid range: 500–1500 milliseconds

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Routing Fields (Optional) | dropdown | No | Select a field | Select a field to use as the routing field |
| Hot Spot Values | text_input | No | — | Specify hot spot values to balance load across partitions |
| Document Sorting Method for Inverted Indexes | dropdown | Yes | Ascending, Descending | Set the sorting method for inverted index documents |
| Timeout Period | number_input | Yes | — | Set the maximum query execution time in milliseconds |

### 启用搜索扩展功能 (Enable Search Extensions)

**Navigation**: Console > OpenSearch > [Your Instance] > Feature Extensions

**Prerequisites**:
- OpenSearch instance created
- Data uploaded to the instance

**Steps**:

1. Navigate to the Feature Extensions page  
   - Element: **Feature Extensions** (link) — Left navigation panel

2. Configure search result display settings  
   - Element: **Display Fields** (text_input) — Main content area  
   - Notes: Specify which fields to retrieve from the application schema

3. Configure search result summaries  
   - Element: **Summary Settings** (text_input) — Main content area  
   - Notes: Customize how search results are displayed with snippets

4. Access the Search Test page  
   - Element: **Search Test** (link) — Main content area  
   - Notes: Test your search queries with custom parameters

5. View slow query analysis  
   - Element: **Slow Query Analysis** (link) — Main content area  
   - Notes: Identify and optimize slow queries with high LCU costs

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Display Fields | text_input | No | — | Fields to retrieve from the application schema |
| Summary Settings | text_input | No | — | Settings for customizing search result summaries |

### 查询优化 (Query Optimization)

**Navigation**: OpenSearch Industry Algorithm Edition > OpenSearch High-performance Search Edition > Feature Extensions > Slow Search Optimization

**Prerequisites**:
- Access to the OpenSearch console
- Application selected for slow query analysis

**Steps**:

1. Navigate to the Slow Search Optimization page  
   - Element: **OpenSearch Industry Algorithm Edition** (menu) — left-side navigation pane

2. Select the application for which you want to enable slow query analysis  
   - Element: **OpenSearch High-performance Search Edition** (menu) — left-side navigation pane

3. Enable slow query analysis  
   - Element: **Enable Slow Query Analysis and Read Commitment for Use** (checkbox) — Slow Search Optimization page

4. Click Enable  
   - Element: **Enable** (button) — Slow Search Optimization page

5. Run an analysis  
   - Element: **Analyze** (button) — Slow Search Optimization page  
   - Notes: After clicking Analyze, wait for the system to process and display slow query reports

## 常见问题

Q: Where can I configure the query timeout for my dedicated OpenSearch cluster?
A: You can configure the timeout period in the Index Schema section under Modify Offline Application. Look for the "Timeout Period" button in the advanced settings section. The valid range is 500–1500 milliseconds.

Q: What happens if I don’t specify a routing field in a dedicated cluster?
A: Without a routing field, queries will be broadcast to all data partitions, which may reduce performance for large datasets. Specifying a routing field directs queries to specific partitions, improving efficiency.

Q: Can I modify the inverted index document sorting after the index is created?
A: No, the document sorting method for inverted indexes must be set during index schema configuration and cannot be changed afterward. You would need to recreate the index to modify this setting.

Q: Do I need to enable slow query analysis separately for each application?
A: Yes, slow query analysis must be enabled individually for each OpenSearch application through the Slow Search Optimization page under Feature Extensions.

Q: Are the Display Fields and Summary Settings applied to all search requests by default?
A: Yes, once configured in Feature Extensions, these settings apply to all standard search requests unless overridden by specific query parameters in the API call.