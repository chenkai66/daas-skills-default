---
name: pai
description: |
  Platform for AI (PAI) is a comprehensive machine learning and AI development platform that supports end-to-end workflows including data management, model training, evaluation, deployment, monitoring, and more. It offers both API/SDK-based programmatic access and console-based visual operations across multiple domains such as instance management, experiment orchestration, pipeline workflows, knowledge base management, media processing, text analysis, and security.

  Domains include:
  - Instance, Resource, Quota, and Node Management
  - Training, Experiment, and Pipeline Lifecycle
  - Model Deployment and Inference
  - Data, Dataset, and Feature Store Operations
  - Knowledge Base Creation and Retrieval (RAG)
  - Media and Text Processing (via console)
  - Security, Networking, and Monitoring
  - Marketing Automation, Billing, and Platform Capabilities

  Trigger keywords cover all functional areas in both Chinese and English.
Trigger: PAI, Platform for AI, AI平台, 实例, instance, 资源组, resource group, 配额, quota, 训练, training, 模型, model, 部署, deploy, 推理, inference, 数据集, dataset, 知识库, knowledge base, RAG, 管道, pipeline, 实验, experiment, 镜像, image, 安全, security, RAM, 权限, permission, 控制台, console, API, SDK, 代码, code, 编程, programming, 调用, 接口, 操作, 界面, dashboard, 页面, 管理台, guide, troubleshooting, error, FAQ, diagnostics, metrics, evaluation, visualization, media, text, NLP, video, marketing, billing, job, run, session, alerting, resilience, benchmark
---

# Platform for AI (PAI) Skill

## 我想做什么 (Common User Intents)

- **部署模型用于在线推理 (Deploy a model for online inference)** — Deploy trained models as scalable API endpoints or online services → `skills/pai/intent/pai-deploy-inference/SKILL.md` (3 alternative paths)
- **训练机器学习模型 (Train a machine learning model)** — Start new training jobs using notebooks, scripts, or AutoML → `skills/pai/intent/pai-train-model/SKILL.md` (4 alternative paths)
- **管理训练数据集 (Manage training datasets)** — Upload, version, label, and process datasets for training → `skills/pai/intent/pai-manage-data/SKILL.md` (3 alternative paths)
- **监控与调试AI作业 (Monitor and debug AI jobs)** — View logs, metrics, events, and diagnose failures → `skills/pai/intent/pai-monitor-jobs/SKILL.md` (3 alternative paths)
- **管理平台访问权限 (Manage platform access and permissions)** — Configure RAM roles and grant team access → `skills/pai/intent/pai-manage-permissions/SKILL.md` (2 alternative paths)

## 平台概述

| 能力领域 | 类型 | 子 Skill | 说明 |
|----------|------|----------|------|
| 场景管理 (Scene Management) | api | pai-scene | Manage AI application scenes and their configurations. |
| 训练指标 (Training Metrics) | api | pai-metrics | Define and manage metrics used to evaluate machine learning model training performance. |
| 镜像管理 (Image Management) | api | pai-image | 管理自定义镜像的标签和生命周期。 |
| API集成 (API Integration) | api | pai-integration | Reference documentation for API integration and operation listings. |
| 模型评估 (Model Evaluation) | api | pai-eval | Evaluate models using online evaluation tasks and trace-based metrics. |
| 数据可视化 (Data Visualization) | guide | pai-visualization | 提供可视化分析功能。 |
| 实例管理 (Instance Management) | api | pai-instance | Manage AI computing instances, nodes, resource groups, quotas, and related infrastructure components. |
| 实验管理 (Experiment Management) | api | pai-experiment | Create, manage, and monitor AI experiments and their associated plans and templates. |
| 训练管理 (Training Management) | api | pai-training | Manage the lifecycle of machine learning training jobs, including creation, monitoring, and debugging. |
| 算法管理 (Algorithm Management) | api | pai-algorithm | Manage algorithms and their versions used in AI model development and deployment. |
| 资源管理 (Resource Management) | api | pai-resource | Manage tagging, quotas, workspaces, and general resource operations across the platform. |
| 安全 (Security) | api/guide | pai-security / pai-account | 管理PAI平台的安全相关功能，包括身份角色和权限管理。 |
| 网络管理 (Networking) | api | pai-network | Configure network endpoints, VPC settings, and service connectivity for secure AI deployments. |
| 数据管理 (Data Management) | api | pai-data | 管理PAI平台上的通用数据实体，包括数据集、标签和关系数据。 |
| 模型生命周期管理 (Model Lifecycle Management) | api/guide | pai-model / pai-deployment | 提供模型打包、部署为在线服务等模型部署功能。 |
| 监控与可观测性 (Monitoring & Observability) | api | pai-monitoring | Monitor resource usage and performance metrics across the platform. |
| 管道与工作流 (Pipelines & Workflows) | api | pai-pipeline | Manage ML pipelines and pipeline runs in PAI. |
| 文本处理 (Text Processing) | api/guide | pai-nlp / pai-text | 提供句子分割、分词、停用词过滤等基础文本处理功能。 |
| 媒体处理 (Media Processing) | guide | pai-video | 提供视频数据过滤、标注和分析能力，包括水印检测、分辨率筛选、动作识别等功能。 |
| 数据科学 (Data Science) | api/guide | pai-analysis / pai-data_science | 提供数据格式转换、表格处理等数据预处理功能。 |
| 知识库管理 (Knowledge Base Management) | api | pai-knowledge | Create, update, and query knowledge bases with embedding and retrieval capabilities for AI applications. |
| 营销自动化 (Marketing Automation) | api | pai-marketing | Create and manage marketing reach plans and schedules. |
| 平台概览 (Platform Overview) | api | pai-platform | General API reference documentation for the Platform for AI (PAI). |
| API操作 (API Operations) | api | pai-identity | Handle identity verification operations through API functions. |
| 作业配置 (Job Configuration) | api | pai-job | Configure settings for various AI jobs and workloads. |
| 标签管理 (Label Management) | api | pai-metadata | Manage labels and other metadata for AI resources and experiments. |
| 用户上下文 (User Context) | api | pai-user | Retrieve user information and manage user-related configurations. |
| 执行管理 (Execution Management) | api | pai-run | 专门管理运行（Run）的删除操作。 |
| 源代码管理 (Source Code Management) | api | pai-code | 管理代码源的发布操作。 |
| 产品目录与计费 (Product Catalog & Billing) | api | pai-product | 查询可用产品和创建产品订单。 |
| 平台能力 (Platform Capabilities) | api | pai-feature | 查询平台支持的功能列表。 |
| 事件集成 (Event Integration) | api | pai-event | 处理来自DataWorks等外部系统的事件通知。 |
| 交互式会话 (Interactive Sessions) | api | pai-session | 管理交互式会话的生命周期。 |
| API治理 (API Governance) | api | pai-api | 管理PAI平台的API配额和流控信息。 |
| 性能基准测试 (Performance Benchmarking) | api | pai-benchmark | Retrieve detailed benchmark task reports and performance metrics. |
| 韧性测试 (Resilience Testing) | api | pai-fault | Create and manage fault injection tasks for testing service resilience. |
| 任务调度 (Task Scheduling) | api | pai-schedule | Manage scheduling configurations for automated tasks. |
| 告警通知 (Alerting) | guide | pai-alerting | 提供事件通知配置功能。 |

## 意图路由指南

Use the following guidelines to route user queries to the appropriate skill type:

- **高层用户意图（如：怎么部署模型 / how to deploy）** → intent skills (recommended starting point)
- **API/SDK/代码/编程/code/programming/调用/接口** → `api` skills
- **控制台/操作/console/界面/dashboard/页面/管理台** → `guide` skills
- **错误/问题/FAQ/诊断/diagnostics/troubleshooting** → `troubleshooting` skills (not listed separately; handled within domain skills)

Domain-specific routing keywords:

- **实例管理**: instance, node, resource group, quota, slot, web terminal, workload, machine group
- **训练管理**: training job, hyperparameter, HPO, metric, log, event, stop training, train
- **模型生命周期**: deploy, inference, online service, prediction, model service, pipeline model
- **数据管理**: dataset, label, feature view, feature entity, lineage, file, version, job
- **知识库**: knowledge base, RAG, embedding, retrieval, chunk, document, semantic search
- **安全**: RAM, permission, role, IAM, security, authorization, access control
- **媒体处理**: video, watermark, resolution, NSFW, motion, caption, GAN, object detection
- **文本处理**: word segmentation, stop word, Ngram, PMI, text summarization, MRC, Word2Vec
- **数据科学**: correlation, t-test, histogram, PageRank, K-core, time series, Prophet, MTable
- **实验与管道**: experiment, trial, A/B test, pipeline, workflow, run, node execution
- **监控**: metrics, logs, telemetry, X-Trace, health check, diagnostic, observability
- **营销自动化**: campaign, audience, message, template, signature, reach plan
- **平台基础**: user info, product catalog, API quota, feature list, event integration, session

## 通用信息

### API Access (for `api` skills)
- **Base URL**: All PAI APIs are accessed via Alibaba Cloud API endpoints. The exact endpoint depends on the region and service.
- **Authentication**: Use Alibaba Cloud AccessKey ID and Secret for signing requests. Temporary credentials via STS are also supported.
- **SDK Installation**: Install the official Alibaba Cloud SDK for your language (Python, Java, Go, etc.) from [Alibaba Cloud SDK](https://www.alibabacloud.com/help/en/sdk).
- **Environment Variables**: Set `ALIBABA_CLOUD_ACCESS_KEY_ID` and `ALIBABA_CLOUD_ACCESS_KEY_SECRET` for local development.

### Console Access (for `guide` skills)
- **Console URL**: Log in to the [PAI Console](https://pai.console.aliyun.com/) via Alibaba Cloud.
- **Login Requirements**: An Alibaba Cloud account with appropriate RAM permissions for PAI services.
- **Navigation**: Use the left-side menu to access modules like "Modeling," "Datasets," "Experiments," "Deployments," and "Monitoring."

## 常见问题

**Q1: 我应该使用 API 还是控制台？**  
A: Use the **console** for exploratory tasks, visual workflows (e.g., Designer), and one-off operations. Use **APIs/SDKs** for automation, integration into CI/CD, or managing large-scale resources programmatically.

**Q2: 如何获取 API 调用所需的权限？**  
A: Assign RAM policies that include required actions (e.g., `pai:CreateTrainingJob`). Refer to the `pai-security` skill for detailed policy templates. The `pai-account` guide shows how to grant permissions via console.

**Q3: 控制台操作和 API 功能是否完全一致？**  
A: Most core functionalities are available in both, but some advanced or bulk operations (e.g., batch dataset versioning) may only be exposed via API. Conversely, certain visual tools (e.g., drag-and-drop pipelines) are console-only.

**Q4: 遇到错误时如何排查？**  
A: For API errors, check HTTP status codes and error messages; use `pai-monitoring` to retrieve logs and traces. For console issues, verify permissions first (`pai-account`), then consult domain-specific troubleshooting guidance.

**Q5: 如何开始一个端到端的 AI 项目？**  
A: Start with an **intent skill** (e.g., “训练机器学习模型” or “部署模型用于在线推理”)—these provide guided pathways across multiple domains and skill types.