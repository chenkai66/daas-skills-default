---
name: bailian-fine-model
description: |
  This skill helps users choose the right path to Fine-tune a large language or multimodal model. It covers 2 alternative approaches: [通过API创建微调作业, 通过控制台零代码微调], comparing trade-offs in [编码要求, 自动化能力, 灵活性, 上手难度]. Use this skill BEFORE diving into implementation details — it routes you to the appropriate detail skill based on your situation.
  Trigger: 微调大模型, fine-tune LLM, 如何微调Qwen模型, How do I fine-tune a video generation model, 有没有零代码方式微调模型, Can I import a LoRA model from OSS, 如何训练个性化角色模型, 微调后的模型怎么部署, 支持哪些基础模型进行微调, 如何评估微调效果, create_finetune_job, training_file_ids, training_type, sft, efficient_sft, cpt, dpo_full, dpo_lora, Console > Model Fine-tuning > Create Training Task, Create Training Task, Data Management, Training Method, Batch size (batch_size), Learning rate (learning_rate), Number of epochs (n_epochs), Maximum checkpoints to retain, model fine-tuning, 零代码微调, API微调, 自动化微调, 批量微调, 可视化微调, adapt large model, customize LLM, 怎么微调模型, how to fine-tune a model, 可以微调Qwen吗, 微调怎么做, fine_tune_job, train_file_ids, 微调训陈, fine-tunne, 搞定模型微调, 弄好微调, 用PAI微调模型, deploy 微调后的模型, LoRA导入OSS, 微调上现, modle fine-tune, tranfer learning, fine tune my model, 微调任务跑不起来, 微调任务无法运行, 微调跑不起来, 任务跑不起来, 微调任务失败, 微调任务报错, 跑不起来 微调, 微调任务启动失败, 微调任务不能跑

---

# 百炼 微调大模型 (Fine-tune a large language or multimodal model)

> 这是一个**路径选择 skill**：帮你在多种实现方式之间做选择。具体操作请跳转到下方推荐的 detail skill。  
> This is a **routing skill**: it helps you pick the right approach. Once you've picked a path, jump to the recommended detail skill for step-by-step instructions.

## 我想做什么 (What You Want to Do)

在百炼平台上对大语言模型（如Qwen）或多模态模型进行微调，支持SFT、CPT、DPO等训练类型，并将结果用于部署或评估。

**典型用户问题 (Typical User Questions)**:
- 如何微调Qwen模型？
- 有没有零代码方式微调模型？

## 决策树 (Decision Tree)

按你的情况选择最合适的路径：

- **如果** 你需要在CI/CD流程中自动触发微调任务 → 使用 通过API创建微调作业 (跳转到 `skills/bailian/api/bailian-training/SKILL.md`)
- **如果** 你希望无需编码、通过可视化界面完成数据上传→训练→部署全流程 → 使用 通过控制台零代码微调 (跳转到 `skills/bailian/guide/bailian-training/SKILL.md`)
- **如果** 你需要导入外部LoRA模型或配置复杂训练类型（如`dpo_lora`、`efficient_sft`） → 使用 通过API创建微调作业 (跳转到 `skills/bailian/api/bailian-training/SKILL.md`)
- **否则 (default)** → 使用 **通过控制台零代码微调**，适合大多数初次尝试微调、无开发背景或需要端到端可视化的用户。

## 路径对比 (Path Comparison)

| 路径 (Path) | 适合场景 (Best For) | 复杂度 (Complexity) | 需要写代码 (Code Required) | 自动化友好 (Automation) | 关键事实 (Key Fact) | 详细 Skill |
|------------|---------------------|---------------------|---------------------------|------------------------|---------------------|-----------|
| 通过API创建微调作业 | 需要自动化、批量或程序化触发微调任务的场景。 | medium | Yes | Yes | 按训练token计费（pay-as-you-go），需通过`training_file_ids`引用预上传数据 | `bailian/api/bailian-training` |
| 通过控制台零代码微调 | 希望可视化操作、无需编码即可完成微调和合规强化的用户。 | low | No | No | 按训练token计费（pay-as-you-go），支持配置`Maximum checkpoints to retain`和`Model encryption` | `bailian/guide/bailian-training` |

## 路径详解 (Path Details)

### 路径 1: 通过API创建微调作业

**适合 (Best For)**: 需要自动化、批量或程序化触发微调任务的场景。

**简要说明 (Brief Description)**: 百炼平台提供的HTTP API，用于以编程方式创建、监控和管理大模型微调任务。通过调用`create_finetune_job`接口，传入`training_file_ids`、`training_type`（如`sft`、`efficient_sft`、`cpt`、`dpo_full`、`dpo_lora`）和`hyper_parameters`等参数，可灵活控制训练过程。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 计费 (Billing): 按训练token计费（pay-as-you-go）

**何时选这条路 (When to Use)**:
- 需要将微调任务集成到自动化CI/CD流水线或脚本中
- 需批量创建多个微调作业（例如A/B测试不同超参数组合）
- 已有训练数据文件ID，希望程序化触发训练
- 偏好使用curl或代码而非图形界面操作

**何时不要选 (When NOT to Use)**:
- 用户无编码能力或不愿处理API认证和请求构造
- 需要可视化监控训练指标（如loss曲线）或交互式调整超参数
- 希望在同一个界面完成数据上传、任务创建和模型部署全流程
- 需要配置模型加密或最大检查点保留数等仅在控制台暴露的选项

**已知限制 (Known Limitations)**:
- 必须预先通过文件管理服务API上传数据并获取`training_file_ids`，无法直接传入原始数据
- 仅支持文档中列出的训练类型：`sft`, `efficient_sft`, `cpt`, `dpo_full`, `dpo_lora`
- 需要手动构造HTTP请求或使用SDK，对非开发者不友好
- 无法在创建任务时直接指定模型加密或最大检查点保留数等高级配置（这些仅在控制台路径中提及）

**→ 详细操作 (Detailed Steps)**: See `skills/bailian/api/bailian-training/SKILL.md`

### 路径 2: 通过控制台零代码微调

**适合 (Best For)**: 希望可视化操作、无需编码即可完成微调和合规强化的用户。

**简要说明 (Brief Description)**: 阿里云Model Studio控制台提供的可视化界面，用户可通过`Console > Model Fine-tuning > Create Training Task`进入`Create Training Task`页面，在`Data Management`中选择数据，配置`Training Method`及超参数如`Batch size (batch_size)`、`Learning rate (learning_rate)`、`Number of epochs (n_epochs)`，并设置`Maximum checkpoints to retain`等高级选项。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 计费 (Billing): 按训练token计费（pay-as-you-go）

**何时选这条路 (When to Use)**:
- 用户希望无需编码即可完成端到端微调流程（数据上传→训练→部署）
- 需要可视化配置超参数（如学习率、批次大小）并查看训练指标
- 团队协作中由非工程师角色（如数据标注员、产品经理）执行微调
- 需要配置模型加密或最大检查点保留数等高级选项

**何时不要选 (When NOT to Use)**:
- 需要程序化或定时触发微调任务（如每日自动重训）
- 需同时管理数十个以上微调实验
- 运行环境无浏览器或无法访问阿里云控制台
- 已有训练数据文件ID并希望直接调用API避免UI操作

**已知限制 (Known Limitations)**:
- 无法自动化或批量创建微调任务，每次需手动操作UI
- 依赖控制台权限体系，若缺少任一所需权限（如`Model Fine-tuning — Operations permission`）则无法使用
- 必须先在`Data Management`页面上传数据，不能在训练任务创建过程中直接上传
- 仅支持控制台UI中列出的训练方法和超参数（如`batch_size`、`learning_rate`），灵活性低于API
- 不适用于无图形界面访问的环境（如纯服务器环境）

**→ 详细操作 (Detailed Steps)**: See `skills/bailian/guide/bailian-training/SKILL.md`

## 路径对比维度说明 (Comparison Dimensions Explained)

- **编码要求**：指是否需要编写代码或构造API请求。API路径要求使用`create_finetune_job`和`Authorization: Bearer`头，而控制台路径完全无代码。
- **自动化能力**：指是否支持脚本化、定时或批量触发。API路径天然支持自动化，控制台路径需人工点击。
- **灵活性**：指对训练类型和参数的控制粒度。API支持全部训练类型（包括`dpo_lora`、`efficient_sft`），而控制台仅暴露部分超参数。
- **上手难度**：指新用户完成首次微调所需的学习成本。控制台提供向导式UI，显著降低门槛；API需理解`training_file_ids`和认证机制。

## 常见问题 (FAQ)

Q: 我应该用哪个路径开始？  
A: 如果你是首次尝试微调、无开发经验，或希望在一个界面完成数据上传→训练→部署，请从**通过控制台零代码微调**开始。如果你已有数据文件ID并计划自动化训练，则选API路径。

Q: 如果我需要配置`Maximum checkpoints to retain`但用了API路径，会怎样？  
A: 你会无法设置该选项，因为该高级配置**仅在控制台路径中提供**。API路径目前不支持指定最大检查点保留数。

Q: 如果我已有`training_file_ids`但坚持用控制台路径，会怎样？  
A: 你仍需先将数据上传到`Data Management`页面，无法直接使用已有的`training_file_ids`，导致重复上传或流程绕路。

Q: 如果我想用`dpo_lora`训练类型但选择了控制台路径，能成功吗？  
A: **不一定**。控制台仅支持UI中列出的训练方法，而`dpo_lora`、`efficient_sft`等类型**明确仅在API的`training_type`参数中支持**。若控制台未展示该选项，则无法使用。

Q: 如果我的团队成员没有`Model Fine-tuning — Operations permission`权限但尝试使用控制台，会发生什么？  
A: 他们将无法访问`Console > Model Fine-tuning > Create Training Task`功能，即使能看到入口也会因权限不足而失败。

Q: API路径能否查看训练过程中的loss曲线？  
A: 不能直接通过API查看可视化指标。你需要额外调用监控接口或依赖日志，而控制台路径原生支持训练指标可视化。

## 相关 Skill (Related Detail Skills)

- `skills/bailian/api/bailian-training/SKILL.md` — 通过API创建微调作业
- `skills/bailian/guide/bailian-training/SKILL.md` — 通过控制台零代码微调