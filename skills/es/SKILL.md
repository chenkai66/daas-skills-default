---
name: es
description: |
  Elasticsearch is a distributed search and analytics engine that supports full-text search, vector search, geospatial queries, data aggregation, and more. This skill covers all domains including billing, vector search, error handling, search optimization, API response handling, data aggregation, geospatial search, behavioral data collection, data validation, data serialization, data processing, core search operations, index and data management, data sources, query optimization, A/B testing, model and algorithm management, text processing, instance and resource management, security and access control, analytics and monitoring, and application management.

  Domains include:
  - **Billing**: Manage subscription orders and billing.
  - **Vector Search**: Perform similarity searches using embeddings.
  - **Error Handling**: Diagnose and resolve API errors.
  - **Search Optimization**: Configure intervention dictionaries.
  - **API Response Handling**: Parse OpenAPI responses.
  - **Data Aggregation**: Use GROUP BY for analytics.
  - **Geospatial Search**: Search by location (e.g., "nearby people").
  - **Behavioral Data Collection**: Upload user behavior logs.
  - **Data Validation**: Troubleshoot console validation errors.
  - **Data Serialization**: Handle ProtoBuf, JSON, XML results.
  - **Data Processing**: Aggregate and analyze search results.
  - **Search**: Execute queries, pagination, filtering, sorting.
  - **Index and Data Management**: Manage schemas, documents, versions.
  - **Data Sources**: Validate and list data source configurations.
  - **Query Optimization**: Analyze slow queries and enable caching.
  - **A/B Testing**: Run experiments on search algorithms.
  - **Model and Algorithm Management**: Deploy and debug AI models.
  - **Text Processing**: Customize analyzers and tokenizers.
  - **Instance and Resource Management**: Manage clusters, quotas, tasks.
  - **Security and Access Control**: Configure RAM, RBAC, VPC, MFA.
  - **Analytics and Monitoring**: View reports on top searches, logs.
  - **Application Management**: Manage sort scripts and deployments.

  Trigger keywords span API/code, console/UI, and troubleshooting scenarios across all domains.
Trigger: Elasticsearch, ES, OpenSearch, elastic, 搜索, search, 向量搜索, vector search, 地理位置, geospatial, 聚合, aggregation, 索引, index, 文档, document, 查询, query, API, SDK, 代码, code, 编程, programming, 调用, 接口, 控制台, console, 操作, 管理台, 界面, dashboard, 页面, 问题, 错误, error, 报错, 故障, 排查, 诊断, troubleshoot, FAQ, billing, 计费, subscription, order, prepay, embedding, similarity, intervention dictionary, search optimization, API response, OpenAPI, GROUP BY, data aggregation, nearby, 距离, distance, geo point, 行为数据, behavioral data, validation, 日志, ProtoBuf, JSON, XML, 反序列化, result format, statistics, analytics, scroll, 分页, filtering, sorting, schema, 数据源, data source, slow query, cache, A/B test, AB测试, experiment, model, algorithm, analyzer, tokenizer, cluster, instance, quota, RAM, RBAC, VPC, PrivateLink, MFA, AccessKey, API密钥, top search, 热门搜索, 下拉提示, dropdown suggestion, monitor, 告警, alert
---

# Elasticsearch Skill

## 我想做什么 (Common User Intents)

- **优化搜索结果相关性 (Optimize search result relevance)** — Improve relevance using synonyms, stop words, and ranking → `skills/es/intent/es-optimize-results/SKILL.md` (3 alternative paths)
- **对搜索算法进行 A/B 测试 (Run A/B tests for search algorithms)** — Compare retrieval models or ranking strategies via experiments → `skills/es/intent/es-run-search/SKILL.md` (2 alternative paths)
- **管理 Elasticsearch 访问权限与安全 (Manage access control and security settings)** — Configure RAM policies, MFA, or PrivateLink → `skills/es/intent/es-manage-access/SKILL.md` (2 alternative paths)
- **分析搜索性能与用户行为 (Analyze search performance and user behavior)** — View top searches, slow queries, or health metrics → `skills/es/intent/es-analyze-performance/SKILL.md` (3 alternative paths)

## 平台概述

| 能力领域 | 类型 | 子 Skill | 说明 |
|----------|------|----------|------|
| 计费 (Billing) | api | es-billing | Manage subscription orders and billing information. |
| 向量搜索 (Vector Search) | api | es-vector | Perform and manage vector-based search queries. |
| 错误处理 (Error Handling) | troubleshooting | es-error-handling | Diagnose and resolve API errors and error codes. |
| 搜索优化 (Search Optimization) | api | es-search-optimization | Manage intervention dictionaries and search optimization settings. |
| API响应处理 (API Response Handling) | api | es-api-response | Parse and handle OpenAPI response structures. |
| 数据聚合 (Data Aggregation) | api | es-aggregation | Perform data aggregation operations using GROUP BY clauses. |
| 地理空间搜索 (Geospatial Search) | api | es-geospatial | Calculate distances and extract geopoint coordinates. |
| 地理空间搜索 (Geospatial Search) | guide | es-geospatial_search | Configure "search nearby" features in the console. |
| 行为数据采集 (Behavioral Data Collection) | api | es-behavior | Upload user behavior data for search optimization. |
| 数据校验 (Data Validation) | troubleshooting | es-validation | Diagnose console error logs related to data validation. |
| 数据序列化 (Data Serialization) | api | es-serialization | Handle query results in ProtoBuf, JSON, and XML formats. |
| 数据处理 (Data Processing) | api | es-data | Perform statistical aggregation on search results. |
| 搜索 (Search) | api | es-search | Execute search queries with filtering, sorting, pagination. |
| 搜索 (Search) | guide | es-search-guide | Configure search strategies, NER, synonyms in console. |
| 搜索 (Search) | troubleshooting | es-docsearch | Optimize document search query performance. |
| 索引与数据管理 (Index and Data Management) | api | es-index | Manage indexes, documents, data collections, and versions. |
| 索引与数据管理 (Index and Data Management) | guide | es-schema | Create schemas, configure tables, and reindex via console. |
| 数据源 (Data Sources) | api | es-datasource | Validate and retrieve data source information. |
| 查询优化 (Query Optimization) | api | es-query | Analyze slow queries and configure result caching. |
| A/B 测试 (A/B Testing) | api | es-abtest | Manage A/B test groups and scenarios programmatically. |
| A/B 测试 (A/B Testing) | guide | es-ab_testing-guide | Configure experiments and view reports in console. |
| A/B 测试 (A/B Testing) | troubleshooting | es-ab_testing | Troubleshoot A/B test configuration and traffic issues. |
| 模型与算法管理 (Model and Algorithm Management) | api | es-model | View and debug deployed AI models (e.g., Qwen, CosyVoice). |
| 模型与算法管理 (Model and Algorithm Management) | guide | es-sorting | Create custom sorting models and Cava scripts in console. |
| 文本处理 (Text Processing) | api | es-text-analysis | Define custom analyzers, tokenizers, and dictionaries. |
| 文本处理 (Text Processing) | guide | es-text_processing | Configure fuzzy query and e-commerce query analysis. |
| 实例与资源管理 (Instance and Resource Management) | api | es-instance | Manage clusters, instances, quotas, tasks, and configs. |
| 实例与资源管理 (Instance and Resource Management) | guide | es-instance_and_resource_management | Monitor health, configure compression, and SQL instances. |
| 安全与访问控制 (Security and Access Control) | api | es-security | Configure RAM policies and RBAC via API. |
| 安全与访问控制 (Security and Access Control) | guide | es-security_and_access | Set up MFA, VPC endpoints, and API keys in console. |
| 分析与监控 (Analytics and Monitoring) | api | es-log | Query log statistics and analytic reports. |
| 分析与监控 (Analytics and Monitoring) | guide | es-analytics | View top search reports and configure Cloud Monitor alerts. |
| 应用管理 (Application Management) | api | es-application | Manage sort scripts and general application resources. |
| 应用管理 (Application Management) | guide | es-deployment | Deploy Django applications with Nginx/uWSGI. |

## 意图路由指南

Use the following guidelines to route user queries to the correct skill type:

- **高层用户意图（如：怎么部署模型 / how to deploy）** → intent skills (recommended starting point)
- **API/SDK/代码/编程/code/programming/调用/接口** → `api` skills
- **控制台/console/操作/界面/dashboard/管理台/页面** → `guide` skills
- **问题/错误/error/报错/故障/排查/诊断/FAQ/troubleshoot/debug** → `troubleshooting` skills

Domain-specific routing keywords:

- **Billing**: billing, 计费, subscription, order, prepay
- **Vector Search**: vector search, embedding, similarity, 向量搜索
- **Error Handling**: error code, resolve errors, diagnose issues, 错误处理
- **Search Optimization**: intervention dictionary, search tuning, 搜索优化
- **API Response Handling**: response parsing, OpenAPI response, API响应处理
- **Data Aggregation**: GROUP BY, aggregation, data aggregation, 数据聚合
- **Geospatial Search**: geospatial, distance, geo point, 附近搜索, 地理空间
- **Behavioral Data Collection**: behavioral data, data collection, 行为数据, 数据采集
- **Data Validation**: console error, validation, 控制台错误, 数据校验
- **Data Serialization**: ProtoBuf, JSON, XML, 反序列化, 结果格式
- **Data Processing**: statistics, aggregate, 统计, 数据处理
- **Search**: query, filter, sort, scroll, BM25, 搜索, 查询, 排序, 分页
- **Index and Data Management**: index, document, schema, version, 索引, 文档, 模式
- **Data Sources**: data source, sync, validate, 数据源
- **Query Optimization**: slow query, cache, performance tuning, 查询优化
- **A/B Testing**: A/B test, AB测试, experiment, scenario, 测试报告
- **Model and Algorithm Management**: model, algorithm, debug, Qwen, 模型, 算法
- **Text Processing**: analyzer, tokenizer, synonym, stop word, 文本处理, 分词
- **Instance and Resource Management**: cluster, instance, quota, task, 实例, 集群, 配额
- **Security and Access Control**: RAM, RBAC, VPC, MFA, API密钥, 安全, 权限
- **Analytics and Monitoring**: top search, log, alert, report, 监控, 报表, 热门搜索
- **Application Management**: sort script, application, deployment, 应用, 脚本

## 通用信息

### API 通用信息
- **Base URL**: API endpoints follow the pattern `https://<region>.aliyuncs.com` (region-specific).
- **Authentication**: Use Alibaba Cloud AccessKey ID and Secret for signing requests (via SDK or manual signature).
- **SDK Installation**: Install the official Alibaba Cloud SDK for your language (e.g., `pip install alibabacloud_opensearch20171225` for Python).
- **Environment Variables**: Store credentials securely using `ALIBABA_CLOUD_ACCESS_KEY_ID` and `ALIBABA_CLOUD_ACCESS_KEY_SECRET`.

### 控制台通用信息
- **Console URL**: Access the OpenSearch console at [https://opensearch.console.aliyun.com](https://opensearch.console.aliyun.com).
- **Login**: Use your Alibaba Cloud account. Sub-accounts require proper RAM permissions.
- **Navigation**: Use the left-side menu to switch between domains (e.g., Search, Index, Analytics).
- **Permissions**: Ensure your account has the necessary RAM roles (e.g., `AliyunOpenSearchFullAccess`) to perform operations.

## 常见问题

**Q1: 我应该使用 API 还是控制台？**  
A: Use the **console** for initial setup, testing, and visual configuration (e.g., creating schemas, running A/B tests). Use the **API/SDK** for automation, integration into applications, or high-frequency operations (e.g., uploading documents, executing searches).

**Q2: 如何获取 API 密钥？**  
A: Go to the **Security and Access Control** section in the console to create and manage API keys. For programmatic access, use Alibaba Cloud AccessKey pairs (found in the RAM console).

**Q3: 遇到错误时该查看哪个技能？**  
A: If you see an **error code** or unexpected API behavior, use the **Error Handling** troubleshooting skill. For **console validation errors** (e.g., during schema upload), use the **Data Validation** troubleshooting skill.

**Q4: 如何开始优化搜索效果？**  
A: Start with the **intent skill** for optimizing relevance. It will guide you through configuring synonyms, stop words, and ranking—using either the **Search Guide** (console) or **Search Optimization API**.

**Q5: 是否支持向量搜索和地理搜索？**  
A: Yes. Use the **Vector Search API** for embedding-based similarity, and **Geospatial Search** (available in both API and console) for location-based queries like “find nearby users.”