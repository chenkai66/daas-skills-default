---
name: opensearch
description: |
  OpenSearch is a powerful search and analytics suite that supports full-text search, vector search, geospatial queries, data ingestion, model management, and more. This product includes multiple capability domains:
  - **Instance Management**: Create and manage clusters, indexes, tables, and configurations.
  - **Data Management**: Ingest, sync, and manage data from sources like RDS, PolarDB, and MaxCompute.
  - **Search**: Configure and execute search operations with ranking, filtering, deduplication, and snippets.
  - **Query Processing**: Customize analyzers, dictionaries, and NLP-based query interventions.
  - **Model Management**: Deploy and debug embedding, ranking, and AI models (e.g., Qwen, CosyVoice).
  - **Query Optimization**: Analyze and improve slow query performance.
  - **Vector & Geospatial Search**: Perform similarity and location-based searches.
  - **Application & Task Management**: Manage app groups, scheduled tasks, and A/B tests.
  - **Logging & Monitoring**: Access statistical logs and integrate with CloudMonitor.
  - **Security & SDK Integration**: Handle authentication, RBAC, and SDK setup.
  
  Trigger: OpenSearch, opensearch, 搜索, search, 实例, instance, 集群, cluster, 数据源, data source, RDS, PolarDB, MaxCompute, 向量搜索, vector search, 地理位置, geospatial, LBS, 附近的人, nearby, 慢查询, slow query, 查询优化, query optimization, A/B测试, AB test, 日志, log, 监控, monitoring, 控制台, console, API, SDK, 代码, code, 接口, 调用, 编程, programming, 操作, 管理台, dashboard, 页面, 界面
---

# OpenSearch Skill

## 我想做什么 (Common User Intents)

- **优化搜索性能 (Optimize search performance)** — Improve query speed and reduce latency → `skills/opensearch/intent/opensearch-optimize-performance/SKILL.md` (2 alternative paths)
- **管理数据源 (Manage data sources)** — Connect external databases like RDS or MaxCompute → `skills/opensearch/intent/opensearch-manage-sources/SKILL.md` (2 alternative paths)
- **监控与分析日志 (Monitor and analyze operational logs)** — View stats, reports, and integrate CloudMonitor → `skills/opensearch/intent/opensearch-monitor-logs/SKILL.md` (2 alternative paths)
- **配置地理空间搜索 (Configure geospatial search)** — Implement “nearby people” or polygon-based location search → `skills/opensearch/intent/opensearch-configure-search/SKILL.md` (2 alternative paths)

## 平台概述

| 能力领域 | 类型 | 子 Skill | 说明 |
|----------|------|----------|------|
| 实例管理 (Instance Management) | api | opensearch-instance | Manage clusters, indexes, tables, aliases, quotas, and configurations |
| 数据管理 (Data Management) | api | opensearch-data | Ingest and sync data from databases and files |
| 数据管理 (Data Management) | guide | opensearch-integration | Connect RDS, PolarDB, MaxCompute via console |
| 搜索 (Search) | api | opensearch-search | Configure and execute search with ranking, filtering, deduplication |
| 搜索 (Search) | guide | opensearch-optimization | Configure advanced search settings in dedicated clusters |
| 查询处理 (Query Processing) | api | opensearch-query_processing | Manage analyzers, dictionaries, and NLP query processors |
| 模型管理 (Model Management) | api | opensearch-model | Create, debug, and configure AI/ML models |
| 查询优化 (Query Optimization) | api | opensearch-query_optimization | Analyze and optimize slow queries |
| 向量与地理空间搜索 (Vector and Geospatial Search) | api | opensearch-vector | Perform vector similarity and geospatial queries |
| 向量与地理空间搜索 (Vector and Geospatial Search) | guide | opensearch-geo | Use console for “nearby people” and location-based search |
| 应用管理 (Application Management) | api | opensearch-application | Manage app groups, sort scripts, and index versions |
| 任务管理 (Task Management) | api | opensearch-task | Schedule and manage periodic tasks |
| A/B测试 (A/B Testing) | api | opensearch-ab_testing | Create and manage A/B test experiments |
| 日志与监控 (Logging and Monitoring) | api | opensearch-log | Query statistical logs and reports |
| 日志与监控 (Logging and Monitoring) | guide | opensearch-logging | Configure SDK logging and view business reports |
| 安全与认证 (Security and Authentication) | api | opensearch-security | Manage RAM/RBAC permissions and API access |
| SDK与集成 (SDK and Integration) | api | opensearch-sdk_and_integration | Build SDK requests and push behavioral data |
| SDK与集成 (SDK and Integration) | guide | opensearch-development | Integrate OpenSearch features via Download Hub |
| 计费 (Billing) | api | opensearch-billing | Manage subscription orders and billing info |
| 查询管理 (Query Management) | api | opensearch-query | Configure pagination and result management |

## 意图路由指南

Use the following guidelines to route user queries to the correct skill:

- **高层用户意图（如：怎么部署模型 / how to deploy）** → intent skills (recommended starting point)
- **API/SDK/代码/编程/code/programming/调用/接口** → `api` skills
- **控制台/操作/console/界面/管理台/dashboard/页面** → `guide` skills

Domain-specific trigger keywords:

- **实例管理**: cluster, instance, 集群, 实例, config, configuration, quota, region, node, replica, alias, table, index
- **数据管理**: data source, RDS, PolarDB, MaxCompute, 分库分表, 跨区域, schema, document, push, batch export, scroll
- **搜索**: search, query, ranking, relevance, filter, sort, deduplication, snippet, highlight, strategy, pagination
- **查询处理**: analyzer, tokenizer, NER, NLP, dictionary, intervention, query processor, text analysis
- **模型管理**: model, embedding, AI, Qwen, CosyVoice, debug, feature, custom rank, pop model, cp model
- **查询优化**: slow query, latency, performance, troubleshoot query, query analysis, category
- **向量与地理空间搜索**: vector, ANN, similarity, geo, polygon, distance, LBS, 附近的人, coordinates
- **应用管理**: app group, sort script, index version, commodity code, deployment
- **任务管理**: scheduled task, cron, automation, background job
- **A/B测试**: A/B test, experiment, variant, traffic split, scenario
- **日志与监控**: log, statistic, metrics, CloudMonitor, report, audit, operation log
- **安全与认证**: RAM, RBAC, permission, authentication, endpoint, security
- **SDK与集成**: SDK, request, Go, C#, behavioral data, click, impression, integration
- **计费**: billing, subscription, order, payment, invoice, cost, pricing
- **查询管理**: pagination, config clause, result management

## 通用信息

### API Information
- **Base URL**: API endpoints vary by region; use the OpenSearch management SDK or CommonRequest pattern.
- **Authentication**: Use AccessKey ID and Secret with RAM roles for authorization.
- **SDK Installation**: Available for Java, Python, Go, C#, etc. Install via package managers (e.g., `pip install aliyun-python-sdk-opensearch`).
- **Environment Variables**: Set `ALIBABA_CLOUD_ACCESS_KEY_ID` and `ALIBABA_CLOUD_ACCESS_KEY_SECRET`.

### Console Information
- **Console URL**: Log in to the [Alibaba Cloud OpenSearch Console](https://opensearch.console.aliyun.com/)
- **Login**: Requires Alibaba Cloud account with appropriate RAM permissions.
- **Navigation**: Use left-side menu to access instances, data sources, search policies, logs, and monitoring dashboards.

## 常见问题

**Q1: 我应该使用 API 还是控制台？**  
A: Use the **console (guide skills)** for initial setup, visual configuration, and one-off operations. Use **APIs (api skills)** for automation, integration into applications, or bulk operations.

**Q2: 如何开始优化慢查询？**  
A: Start with the intent skill **“优化搜索性能”**, which routes to both query optimization APIs and console-based analysis tools.

**Q3: 如何连接外部数据库到 OpenSearch？**  
A: For RDS/PolarDB/MaxCompute, use the **“管理数据源”** intent. You can configure via console (`guide`) or programmatically via `data_management` API.

**Q4: 是否支持向量搜索和“附近的人”功能？**  
A: Yes. Use `vector_and_geospatial_search` API for vector similarity and geospatial queries. The `opensearch-geo` guide skill shows how to implement “nearby people” in the console.

**Q5: 如何监控 OpenSearch 的使用情况？**  
A: Use `log_and_monitoring` APIs to fetch statistical logs, or the `opensearch-logging` guide to view business reports and set up CloudMonitor integration.