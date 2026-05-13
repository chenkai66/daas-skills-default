---
name: pai-manage-data
description: |
  This skill helps users choose the right path to Manage training datasets. It covers 3 alternative approaches: [通用数据集管理, 数据科学预处理, 特征视图管理], comparing trade-offs in [数据类型支持, 是否支持实时特征, 编码需求, 与训练流程的集成度]. Use this skill BEFORE diving into implementation details — it routes you to the appropriate detail skill based on your situation.
  Trigger: manage training data, manage datasets, how to upload training data, 如何上传训练数据, dataset versioning, 数据集版本控制, label datasets, 给数据集打标签, LLM training data, 处理大模型训练数据, FeatureStore vs dataset, FeatureStore和普通数据集区别, PAI supported data formats, PAI支持哪些数据格式, 数据格式转换, 可视化组件, 透视, 统计分析, 数据清洗, CreateDataset, DatasetId, DataSourceType, OSS, NAS, Labels, VersionName, Bearer Token, Stream, Online store, deploy data pipeline, 数据管道部署, 数据标注, feature view management, organize training data, 整理训练数据, 怎么管理数据集, can I label my data, 数据集怎么上传, upload dataset to PAI, PAI数据格式支持, featuerstore区别, 数据集打标, train data manage, manage LLM data, 数据集版本管理, deply data pipeline, 训炼数据处理, 搞定训练数据, 弄好数据集, 用PAI管理数据, PAI or DSW, data labeling in PAI, 数据集上传失败, version control for datasets, 数据集怎么打标签, manage trainset, 数据集维护, FeatureView 推荐系统, FeatureView适合做推荐吗, 线上特征存储, 线上特征怎么存, FeatureView 适用场景, 特征存储方案, 推荐系统 特征管理, 在线特征存储, FeatureView 能做推荐吗, 如何存储线上特征
---

# Platform for AI (PAI) 管理训练数据集 (Manage training datasets)

> 这是一个**路径选择 skill**：帮你在多种实现方式之间做选择。具体操作请跳转到下方推荐的 detail skill。  
> This is a **routing skill**: it helps you pick the right approach. Once you've picked a path, jump to the recommended detail skill for step-by-step instructions.

## 我想做什么 (What You Want to Do)

你希望在 Platform for AI (PAI) 中上传、组织、版本化或预处理用于机器学习训练的数据，可能涉及结构化表格、图像、文本、音视频等类型，并考虑是否需要特征工程或实时服务能力。

**典型用户问题 (Typical User Questions)**:
- 如何上传和管理我的训练数据？
- How do I version my datasets in PAI?
- PAI支持哪些数据格式？
- 能否对数据集打标签？
- 如何处理LLM训练数据？
- FeatureStore和普通数据集有什么区别？

## 决策树 (Decision Tree)

按你的情况选择最合适的路径：

- **如果** 你需要通过代码管理数据集生命周期（如调用 `CreateDataset` API）、进行版本控制（`VersionName`）或打标签（`Labels`），且数据源位于 **OSS** 或 **NAS** → 使用 **通用数据集管理** (跳转到 `skills/pai/api/pai-data/SKILL.md`)
- **如果** 你希望通过 **可视化组件** 进行交互式 **数据格式转换**、**透视** 和 **统计分析**，且无需自动化脚本 → 使用 **数据科学预处理** (跳转到 `skills/pai/guide/pai-data/SKILL.md`)
- **如果** 你正在构建实时推荐系统，需要 **Stream** 类型特征写入和低延迟查询的 **Online store**，并且你的项目已配置了 **InstanceId** 和 **ProjectId** → 使用 **特征视图管理** (跳转到 `skills/pai/api/pai-feature/SKILL.md`)
- **否则 (default)** → 从 **通用数据集管理** 开始，它提供最通用的数据存储、版本和标签能力，适用于大多数 ML 场景。

## 路径对比 (Path Comparison)

| 路径 (Path) | 适合场景 (Best For) | 复杂度 (Complexity) | 需要写代码 (Code Required) | 自动化友好 (Automation) | 关键事实 (Key Fact) | 详细 Skill |
|------------|---------------------|---------------------|---------------------------|------------------------|---------------------|-----------|
| 通用数据集管理 | 创建、版本化和标注结构化/非结构化数据集，适用于大多数ML场景。 | medium | Yes | Yes | 支持数据源类型包括 OSS、NAS、MAXCOMPUTE；数据类型限于 COMMON、PIC、TEXT、VIDEO、AUDIO | `pai/api/pai-data` |
| 数据科学预处理 | 通过可视化组件进行数据格式转换、透视和统计分析，适合数据清洗阶段。 | medium | No | No | 不支持程序化调用或自动化流水线集成 | `pai/guide/pai-data` |
| 特征视图管理 | 管理用于在线/离线特征工程的FeatureView，适合实时推荐等场景。 | high | Yes | Yes | 仅支持 Batch（离线）和 Stream（实时）两种特征类型，需配合 Online store 使用 | `pai/api/pai-feature` |

## 路径详解 (Path Details)

### 路径 1: 通用数据集管理

**适合 (Best For)**: 创建、版本化和标注结构化/非结构化数据集，适用于大多数ML场景。

**简要说明 (Brief Description)**: 该路径基于 PAI 数据集管理 API，允许你通过 `CreateDataset` 创建数据集，指定 `DataSourceType`（如 OSS 或 NAS），并通过 `CreateDatasetVersion` 设置 `VersionName`。你还可以使用 `CreateDatasetLabels` 添加 `Labels`，并用 `CreateDatasetJob` 执行数据处理任务。所有操作需通过 `Bearer Token` 认证。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 认证方式 (Auth): Bearer Token
- 可用地域 (Regions): cn-hangzhou, cn-shanghai, cn-beijing
- 前置条件 (Prerequisites): Alibaba Cloud Access Token, Workspace ID

**何时选这条路 (When to Use)**:
- 需要通过代码或自动化脚本管理数据集生命周期
- 需要对数据集进行版本控制和标签管理
- 数据源位于 OSS 或 NAS 等阿里云存储服务
- 需要批量创建数据集文件元数据或执行数据处理作业

**何时不要选 (When NOT to Use)**:
- 用户希望使用可视化界面进行数据探索和预处理
- 不需要数据集版本控制或标签管理功能
- 数据源类型不在支持列表中（如本地文件系统）

**已知限制 (Known Limitations)**:
- 仅支持通过 API 管理数据集，无图形界面操作
- 数据集版本 v1 无法单独删除，必须随数据集一起删除
- 数据源类型限制为 OSS、NAS、EXTREMENAS、CPFS、BMCPFS、MAXCOMPUTE、URL
- 数据类型仅支持 COMMON、PIC、TEXT、VIDEO、AUDIO

**→ 详细操作 (Detailed Steps)**: See `skills/pai/api/pai-data/SKILL.md`

### 路径 2: 数据科学预处理

**适合 (Best For)**: 通过可视化组件进行数据格式转换、透视和统计分析，适合数据清洗阶段。

**简要说明 (Brief Description)**: 此路径依赖 PAI 提供的 **可视化组件**，允许用户在无代码环境中完成 **数据格式转换**、**透视** 表操作和基础 **统计分析**，特别适合探索性 **数据清洗**。整个过程无需编写代码，但无法通过 API 调用或集成到 CI/CD 流水线。

**关键事实 (Key Facts)** — pulled from fact_card.facts:  
*(No non-null facts provided — omit fields)*

**何时选这条路 (When to Use)**:
- 用户希望通过图形界面进行交互式数据探索
- 需要快速进行数据格式转换和统计分析
- 数据清洗任务较为简单，不需要复杂编程
- 团队成员不具备编程能力

**何时不要选 (When NOT to Use)**:
- 需要将数据预处理集成到自动化 ML pipeline 中
- 处理大规模数据集需要高性能计算
- 需要自定义数据转换逻辑超出可视化组件范围
- 要求可复现和可版本化的数据处理流程

**已知限制 (Known Limitations)**:
- 不支持自动化或脚本化操作
- 无法通过 API 进行程序化调用
- 不适合大规模数据集的批处理
- 功能局限于可视化组件提供的预处理能力

**→ 详细操作 (Detailed Steps)**: See `skills/pai/guide/pai-data/SKILL.md`

### 路径 3: 特征视图管理

**适合 (Best For)**: 管理用于在线/离线特征工程的FeatureView，适合实时推荐等场景。

**简要说明 (Brief Description)**: 该路径使用 PAI 的特征存储 API 来管理 **FeatureView**，支持 **Stream**（实时）和 Batch（离线）特征类型，并可写入 **Online store** 以支持低延迟查询。操作需指定 `InstanceId` 和 `ProjectId`，并通过 `Bearer Token` 认证。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 认证方式 (Auth): Bearer Token
- 前置条件 (Prerequisites): 未明确 (not specified)

**何时选这条路 (When to Use)**:
- 需要管理用于在线/离线特征工程的 FeatureView
- 构建实时推荐系统需要低延迟特征查询
- 需要将离线特征同步到在线存储
- 要求特征数据具有明确的血缘关系追踪

**何时不要选 (When NOT to Use)**:
- 仅需管理原始训练数据集而不需要特征工程
- 不需要在线特征存储功能
- 项目不涉及复杂的特征实体关联
- 没有特征视图的版本控制需求

**已知限制 (Known Limitations)**:
- 需要先创建 Feature Entity 才能创建 Feature View
- 必须指定 InstanceId 和 ProjectId 才能操作特征视图
- 仅支持 Batch（离线）和 Stream（实时）两种特征类型
- 写入方法仅限 ByReadyMadeTable（注册现有表）或 Custom（自定义表结构）

**→ 详细操作 (Detailed Steps)**: See `skills/pai/api/pai-feature/SKILL.md`

## 路径对比维度说明 (Comparison Dimensions Explained)

- **数据类型支持**：通用数据集管理支持 COMMON、PIC、TEXT、VIDEO、AUDIO，而特征视图管理仅处理结构化特征数据；数据科学预处理依赖组件能力，通常限于表格数据。
- **是否支持实时特征**：只有特征视图管理支持 **Stream** 类型特征和 **Online store** 查询，其他路径仅处理静态数据集。
- **编码需求**：通用数据集管理和特征视图管理均需代码（调用 API），而数据科学预处理完全无代码。
- **与训练流程的集成度**：通用数据集管理可通过 `CreateDatasetJob` 直接触发训练前处理，自动化友好；数据科学预处理无法集成到流水线；特征视图管理专为特征-模型协同设计，适合在线推理场景。

## 常见问题 (FAQ)

Q: 我应该用哪个路径开始？  
A: 如果你不确定，从 **通用数据集管理** 开始。它支持数据版本、标签、多种数据源（如 OSS、NAS），并通过 `CreateDataset` API 提供最大灵活性，适用于大多数训练场景。

Q: 如果我需要处理 LLM 的海量文本数据，但选了 **数据科学预处理**，会怎样？  
A: 你会遇到性能瓶颈和功能限制——**数据科学预处理** 不适合大规模数据集批处理，且无法通过脚本自动化，导致无法高效处理 TB 级文本语料。

Q: 如果我的数据源是本地硬盘文件，但用了 **通用数据集管理**，会怎样？  
A: 你会失败，因为该路径的 `DataSourceType` 仅支持 OSS、NAS、MAXCOMPUTE 等阿里云存储，**不支持本地文件系统**。你需先将数据上传至 OSS 或 NAS。

Q: 如果我构建实时推荐系统，但只用了 **通用数据集管理**，会怎样？  
A: 你将无法实现低延迟特征查询，因为普通数据集没有 **Online store** 或 **Stream** 写入能力，导致线上推理时特征获取延迟高、一致性差。

Q: **特征视图管理** 能替代普通数据集吗？  
A: 不能。FeatureView 用于特征工程后的结构化特征存储，而原始训练数据（如图像、日志、原始文本）应使用 **通用数据集管理**。两者用途不同，通常配合使用。

Q: 我能否在 **数据科学预处理** 中给数据打标签？  
A: 不能。该路径专注于 **数据格式转换**、**透视** 和 **统计分析**，不支持 `Labels` 管理。如需标注，应使用 **通用数据集管理** 的 `CreateDatasetLabels` API。

Q: 如果我需要自动化数据预处理流水线，但选了 **数据科学预处理**，会怎样？  
A: 你会受阻，因为该路径 **无法通过 API 进行程序化调用**，也不支持脚本化操作，难以集成到 CI/CD 或 ML pipeline 中。

Q: 如果我的项目没有定义 Feature Entity，但尝试使用 **特征视图管理**，会怎样？  
A: 你会失败，因为该路径 **需要先创建 Feature Entity 才能创建 Feature View** — 这是硬性前置条件。

## 相关 Skill (Related Detail Skills)

- `skills/pai/api/pai-data/SKILL.md` — 通用数据集管理
- `skills/pai/guide/pai-data/SKILL.md` — 数据科学预处理
- `skills/pai/api/pai-feature/SKILL.md` — 特征视图管理