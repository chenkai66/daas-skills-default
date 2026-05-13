---
name: pai-train-model
description: |
  This skill helps users choose the right path to Train a machine learning model. It covers 4 alternative approaches: [DLC Slurm训练作业, 实验管理框架训练, DSW Notebook交互式训练, 算法版本化训练], comparing trade-offs in [训练规模, 交互性, 自动化程度, 实验管理能力, 是否支持超参调优]. Use this skill BEFORE diving into implementation details — it routes you to the appropriate detail skill based on your situation.
  Trigger: how to train model, 训练机器学习模型, train ML model, 模型训练, model training, 怎么训练模型, 如何在PAI上训练一个新模型, 可以用Notebook训练模型吗, Designer支持自定义模型训练吗, 如何提交分布式训练任务, 训练大模型有哪些选项, 能否用ArtLab微调图像生成模型, PAI训练, DLC训练, DSW训练, 实验训练, 算法训练, train with notebook, distributed training PAI, hyperparameter tuning PAI, PAI大模型训练, 模型微调, fine-tune model, PAI Studio训练, deploy training job, train custom model, build ML model, 开发模型, 训练AI模型, how do I train a model, 怎么开始训练, 如何用PAI做模型训练, 可以微调模型吗, CreateExperiment, hyperparameter tuning, PAI Studio, AlgorithmSpec, modle training, 训陈模型, tranin model, 搞懂模型训练, 把模型跑起来, 弄好训练流程, train 我的模型, 用DSW训练, PAI or DSW, fine-tune with ArtLab, submit training job, start model training, 在线服务和训练, 在线服务与训练, 训练和在线服务, 训练与在线服务, 在线服务 训练 区别, 训练 在线服务 区别, 在线服务跟训练有什么区别, 训练跟在线服务有什么区别, 在线服务和模型训练, 模型训练和在线服务, 在notebook里训, 训个bert, trian a resnet, on dsw, 用Designer做训练, notebook里训练, Designer做训练, 训个, trian resnet, 在notebook训练
---

# Platform for AI (PAI) 训练机器学习模型 (Train a machine learning model)

> 这是一个**路径选择 skill**：帮你在多种实现方式之间做选择。具体操作请跳转到下方推荐的 detail skill。  
> This is a **routing skill**: it helps you pick the right approach. Once you've picked a path, jump to the recommended detail skill for step-by-step instructions.

## 我想做什么 (What You Want to Do)

你在阿里云 PAI 平台上希望启动一个机器学习模型的训练任务，但不确定应使用哪种机制——是交互式开发、大规模分布式作业、结构化实验，还是基于版本化算法的训练流程。

**典型用户问题 (Typical User Questions)**:
- 如何在PAI上训练一个新模型？
- 可以用Notebook训练模型吗？
- 如何提交分布式训练任务？
- 训练大模型有哪些选项？

## 决策树 (Decision Tree)

按你的情况选择最合适的路径：

- **如果** 你需要使用 `CreateExperiment` 和 `CreateExperimentPlan` API 组织 A/B test 或超参调优 → 使用 实验管理框架训练 (跳转到 `skills/pai/api/pai-experiment/SKILL.md`)
- **如果** 你正在 Data Science Workshop (DSW) 中进行交互式开发，并使用 `PublishCodeSource` 和 `Code Configuration` → 使用 DSW Notebook交互式训练 (跳转到 `skills/pai/api/pai-code/SKILL.md`)
- **如果** 你已将算法注册到 PAI Studio 并通过 `AlgorithmId` 和 `AlgorithmVersion` 进行管理 → 使用 算法版本化训练 (跳转到 `skills/pai/api/pai-algorithm/SKILL.md`)
- **否则 (default)** → 使用 DLC Slurm训练作业（适合需要程序化控制训练生命周期和监控指标的大规模任务）

## 路径对比 (Path Comparison)

| 路径 (Path) | 适合场景 (Best For) | 复杂度 (Complexity) | 需要写代码 (Code Required) | 自动化友好 (Automation) | 关键事实 (Key Fact) | 详细 Skill |
|------------|---------------------|---------------------|---------------------------|------------------------|---------------------|-----------|
| DLC Slurm训练作业 | 提交大规模分布式深度学习训练任务，适合高性能计算场景。 | high | Yes | Yes | Requires Bearer Token auth; supports hyperparameter optimization via grid/Bayesian search | `pai/api/pai-training` |
| 实验管理框架训练 | 通过实验计划模板组织和复现训练流程，支持超参搜索和版本追踪。 | medium | Yes | Yes | Supports A/B test, hyperparameter tuning, and MLOps workflows via eflo-cnp | `pai/api/pai-experiment` |
| DSW Notebook交互式训练 | 在交互式Notebook环境中开发和调试模型，适合探索性实验。 | medium | Yes | No | Requires AI WorkSpace setup and CodeSourceId management | `pai/api/pai-code` |
| 算法版本化训练 | 基于已注册的算法版本启动训练，便于团队协作和模型治理。 | medium | Yes | Yes | Enables model governance through algorithm versioning and AlgorithmSpec metadata | `pai/api/pai-algorithm` |

## 路径详解 (Path Details)

### 路径 1: DLC Slurm训练作业

**适合 (Best For)**: 提交大规模分布式深度学习训练任务，适合高性能计算场景。

**简要说明 (Brief Description)**: 使用 PAI Training Management APIs 创建和管理大规模分布式深度学习训练作业，支持监控指标、日志、事件及超参优化。该路径提供对训练作业生命周期的程序化控制，适用于自动化流水线。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 认证方式 (Auth): Bearer Token

**何时选这条路 (When to Use)**:
- Need programmatic control over training job lifecycle and monitoring
- Implementing hyperparameter optimization with grid search, random search, or Bayesian methods

**何时不要选 (When NOT to Use)**:
- Requiring interactive model development and debugging
- Working on exploratory experiments without predefined training configuration

**已知限制 (Known Limitations)**:
- Requires explicit API calls for job management rather than interactive development

**→ 详细操作 (Detailed Steps)**: See `skills/pai/api/pai-training/SKILL.md`

### 路径 2: 实验管理框架训练

**适合 (Best For)**: 通过实验计划模板组织和复现训练流程，支持超参搜索和版本追踪。

**简要说明 (Brief Description)**: 基于 PAI Experiment Management APIs（如 `CreateExperiment`、`CreateExperimentPlan`）构建结构化实验流程，支持 A/B test、超参调优和 workload 编排。该框架面向 MLOps 场景，强调可复现性和实验治理。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 认证方式 (Auth): Bearer Token
- 支持 A/B 测试: Yes
- 可用区域: cn-hangzhou, cn-shanghai, cn-beijing

**何时选这条路 (When to Use)**:
- Organizing A/B testing experiments with structured plans and templates
- Implementing hyperparameter tuning across multiple training runs
- Need version tracking and reproducibility for training workflows

**何时不要选 (When NOT to Use)**:
- Direct model training without experiment framework requirements
- Simple one-off training jobs that don't require experiment organization
- Interactive development where immediate feedback is needed

**已知限制 (Known Limitations)**:
- Focused on experiment orchestration rather than direct model training implementation
- Requires understanding of experiment plan template and workload configurations
- Limited to MLOps workflow management without direct training code execution details

**→ 详细操作 (Detailed Steps)**: See `skills/pai/api/pai-experiment/SKILL.md`

### 路径 3: DSW Notebook交互式训练

**适合 (Best For)**: 在交互式Notebook环境中开发和调试模型，适合探索性实验。

**简要说明 (Brief Description)**: 通过 PAI Source Code Management API（如 `PublishCodeSource`、`Code Configuration`）在 Data Science Workshop (DSW) 中管理代码资产。该路径依赖 AI WorkSpace 环境，适合快速迭代和使用 Lingma AI 助手进行编码。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 认证方式 (Auth): Bearer Token
- 前置条件: Alibaba Cloud account with full access, RAM user added as workspace member, DSW instance started, Model Studio API key obtained
- 可用区域: cn-hangzhou, cn-shanghai, cn-beijing

**何时选这条路 (When to Use)**:
- Interactive model development and debugging in notebook environments
- Exploratory experiments requiring immediate code execution feedback
- Using Lingma AI coding assistant for code generation and optimization

**何时不要选 (When NOT to Use)**:
- Production training workflows requiring automation
- Large-scale distributed training scenarios
- When programmatic experiment management is needed instead of interactive development

**已知限制 (Known Limitations)**:
- Not automation-friendly as indicated in path definition
- Focused on code source management rather than direct training execution
- Requires DSW instance setup and interactive environment configuration
- Limited to code publishing functionality with minimal training-specific features

**→ 详细操作 (Detailed Steps)**: See `skills/pai/api/pai-code/SKILL.md`

### 路径 4: 算法版本化训练

**适合 (Best For)**: 基于已注册的算法版本启动训练，便于团队协作和模型治理。

**简要说明 (Brief Description)**: 使用 PAI Algorithm Management APIs（如 `ListAlgorithms`、`GetAlgorithmVersion`、`ListAlgorithmVersions`）创建和管理带版本的自定义算法。通过 `AlgorithmSpec` 定义配置，支持 `model governance` 和团队协作。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 认证方式 (Auth): Bearer Token
- 可用区域: cn-hangzhou, cn-shanghai, cn-beijing

**何时选这条路 (When to Use)**:
- Team collaboration requiring versioned algorithm definitions
- Model governance and reproducibility through algorithm versioning
- Organizing custom algorithms with consistent metadata and configurations

**何时不要选 (When NOT to Use)**:
- Direct training execution without algorithm registration requirements
- Using pre-built algorithms without version management needs
- Interactive development where algorithm versioning adds unnecessary overhead

**已知限制 (Known Limitations)**:
- Focused on algorithm metadata management rather than direct training execution
- Requires separate training job creation to actually run the algorithm
- Limited to algorithm versioning without built-in training orchestration
- No explicit framework support mentioned in documentation

**→ 详细操作 (Detailed Steps)**: See `skills/pai/api/pai-algorithm/SKILL.md`

## 路径对比维度说明 (Comparison Dimensions Explained)

- **训练规模**: 指是否支持大规模分布式训练。DLC Slurm训练作业专为高性能计算设计，而 DSW Notebook 仅适合单机探索。
- **交互性**: 指是否支持即时反馈和调试。DSW Notebook 提供最高交互性；其他路径均为非交互式 API 调用。
- **自动化程度**: 指是否适合 CI/CD 或无人值守运行。除 DSW Notebook 外，其余路径均自动化友好。
- **实验管理能力**: 指是否支持实验组织、版本追踪和工作流编排。实验管理框架训练通过 `experiment plan template` 和 `MLOps` 提供最强支持。
- **是否支持超参调优**: 实验管理框架训练明确支持 `hyperparameter tuning`；DLC Slurm训练作业也支持，但需手动配置优化策略。

## 常见问题 (FAQ)

Q: 我应该用哪个路径开始？  
A: 如果你是初次探索模型，从 **DSW Notebook交互式训练** 开始；如果你已有明确训练配置并需自动化，从 **DLC Slurm训练作业** 开始。

Q: 如果我需要做 A/B test 但用了 DSW Notebook，会怎样？  
A: 你会缺乏结构化的 `experiment plan template` 和 `workload` 编排能力，难以系统化对比多个模型变体，也无法利用 `CreateExperiment` API 实现 MLOps 流程。

Q: 如果我需要大规模分布式训练但选了算法版本化训练，会怎样？  
A: `算法版本化训练` 仅管理 `AlgorithmId` 和 `AlgorithmVersion` 的元数据，不直接执行训练。你仍需额外提交训练作业，且无法利用分布式调度能力，导致无法扩展。

Q: 所有路径都使用 Bearer Token 认证吗？  
A: 是的，所有四条路径均要求使用 `Bearer Token` 进行 API 调用认证。

Q: 我能否在实验管理框架中使用自定义代码？  
A: 可以，但需通过 `workload` 配置引用外部训练脚本或容器，框架本身聚焦于实验编排而非代码执行细节。

Q: 算法版本化训练是否自动触发训练？  
A: 否。它只管理 `algorithm versioning` 和 `AlgorithmSpec`，实际训练需通过其他路径（如 DLC 或实验框架）调用该算法版本。

## 相关 Skill (Related Detail Skills)

- `skills/pai/api/pai-training/SKILL.md` — DLC Slurm训练作业
- `skills/pai/api/pai-experiment/SKILL.md` — 实验管理框架训练
- `skills/pai/api/pai-code/SKILL.md` — DSW Notebook交互式训练
- `skills/pai/api/pai-algorithm/SKILL.md` — 算法版本化训练