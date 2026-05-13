---
name: bailian-model_lifecycle
description: |
  本指南涵盖百炼平台模型生命周期管理的控制台操作，包括模型微调、LoRA模型导入、模型评估任务创建与执行、评估维度模板配置、批量推理任务创建、数据集管理、模型性能监控及使用情况查看等关键操作。
  支持的具体模型包括 qwen-plus、qwen-turbo、qwen-7b-chat、qwen-14b-chat、qwen-72b-chat、Qwen3-8B、wan2.7-t2v 等；支持的训练方法包括 SFT、CPT、DPO；支持 LoRA 和全参数训练；数据格式支持 JSONL、CSV；评估支持自动、人工和基线模式。
  Trigger: 控制台,console,操作,model lifecycle,模型生命周期,微调,fine-tune,LoRA,OSS,模型导入,模型评估,批量推理,batch inference,数据集,dataset,监控,monitoring,使用查看,usage,合规微调,zero-code
---

# 百炼 模型生命周期管理 (Model Lifecycle Management) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 微调模型 (Fine-tune Model) | Console > Model Training > Fine-tuning | 准备好训练数据集、拥有控制台权限、存在可微调的基础模型 | 创建并启动模型微调任务，支持SFT/CPT/DPO方法 |
| 从 OSS 导入 LoRA 模型 (Import LoRA Model from OSS) | Console > Model Studio > My Models > Import Model | OSS桶已创建且非归档类型、模型文件包含adapter_model.safetensors和adapter_config.json | 将外部LoRA微调模型导入平台进行部署或评估 |
| 创建模型评估任务 (Create Model Evaluation Task) | Console > 百炼 > 模型评估 > 创建评估任务 | 自定义模型已部署、评估集已准备 | 配置单模型或对比评估任务，选择评估方法和维度模板 |
| 创建评估维度模板 (Create Evaluation Dimension Template) | Console > Model Evaluation > Evaluation Dimensions > Create Template | 拥有模板管理权限 | 定义评估指标名称、描述、评分等级和分值 |
| 运行模型评估 (Run Model Evaluation) | Model Evaluation > Task List | 评估任务状态为“Annotating” | 手动执行评估任务，对模型输出进行打分并提交结果 |
| 为合规微调模型 (Fine-tune Model for Compliance) | Console > Model Studio > Data Management > Add dataset | 拥有高风险主题训练数据（JSONL/Excel格式） | 使用零代码方式对Qwen3-8B进行安全合规强化微调 |
| 模型性能监控 (Model Monitoring) | Console > Bailian > Model Monitoring | 账号已开通百炼服务、具备RAM监控权限 | 查看调用记录、性能指标、Token消耗，并配置告警规则 |
| 模型使用查看 (Model Usage) | Console > Model Studio > Model Usage | 已开通Model Studio服务 | 查看免费额度使用情况及按模型/时间段的用量统计 |
| 批量推理任务 (Batch Inference) | Console > 百炼 > 批量推理 > 创建批量推理任务 | Model Studio已激活、拥有有效支付方式 | 创建异步批量推理任务，处理大规模请求 |
| 数据集创建 (Training Sets and Evaluation Sets) | Console > Model Studio > Datasets | 拥有工作区权限、数据文件格式正确 | 创建训练集或评估集，支持本地上传或OSS导入 |

## 操作步骤

### 微调模型 (Fine-tune Model)

**Navigation**: Console > Model Training > Fine-tuning

**Prerequisites**:
- A dataset prepared in the required format
- Access to the Baillon console with appropriate permissions
- An existing model to fine-tune

**Steps**:

1. 在左侧导航面板中点击 **Fine-tuning** (menu)
   - Element: **Fine-tuning** (menu) — left navigation panel

2. 点击页面右上角的 **Create Fine-tuning Job** 按钮
   - Element: **Create Fine-tuning Job** (button) — top-right corner of the page

3. 在表单区域的 **Base Model** 下拉框中选择要微调的基础模型
   - Element: **Base Model** (dropdown) — form fields section
   - Notes: 可选模型包括 qwen-plus、wan2.7-t2v、wanx2.1-t2v-plus 等

4. 点击 **Upload Dataset** 按钮上传训练数据文件
   - Element: **Upload Dataset** (button) — form fields section
   - Notes: 支持 JSONL、CSV 格式，最大10GB

5. 在 **Training Parameters** 区域配置训练参数（如epochs、learning rate）
   - Element: **Training Parameters** (text_input) — form fields section
   - Notes: 默认值已提供，高级用户可修改

6. 点击页面底部的 **Submit** 按钮提交任务
   - Element: **Submit** (button) — bottom of form
   - Notes: 提交后可在任务列表中查看状态（PENDING/RUNNING/SUCCEEDED/FAILED）

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Base Model | dropdown | Yes | qwen-plus, wan2.7-t2v, wanx2.1-t2v-plus | The pre-trained model to use as the starting point for fine-tuning. |
| Dataset File | text_input | Yes | — | Path to the uploaded training dataset file in JSONL or CSV format. |
| Epochs | number_input | Yes | — | Number of times to iterate over the entire dataset during training. |
| Learning Rate | text_input | No | — | The step size used in optimization. Lower values may lead to more stable convergence. |

### 从 OSS 导入 LoRA 模型 (Import LoRA Model from OSS)

**Navigation**: Console > Model Studio > My Models > Import Model

**Prerequisites**:
- OSS bucket created with a tag
- Bucket storage class is not Archive, Cold Archive, or Deep Cold Archive
- Model files placed in a subdirectory of the OSS bucket (not root directory)
- Model folder contains adapter_model.safetensors and adapter_config.json files
- Rank value must be 8, 16, 32, or 64
- Vocabulary and chat template must match the foundation model's default configuration
- For VL models: VIT part must be frozen (no visual-related weight parameters)

**Steps**:

1. 在 **My Models** 页面右上角点击 **Import Model** 按钮
   - Element: **Import Model** (button) — top-right corner of the My Models page

2. 在弹出的表单中填写 **Model Name**
   - Element: **Model Name** (text_input) — main content area
   - Notes: 名称最多50个字符

3. 在 **Foundation Model** 下拉框中选择对应的基础模型
   - Element: **Foundation Model** (dropdown) — main content area
   - Notes: 必须与LoRA模型匹配，如 Qwen3-8B、Qwen2.5-7B-Instruct 等

4. 确认 **Import Source** 为 **Import from OSS**
   - Element: **Import Source** (dropdown) — main content area

5. 在 **Bucket** 下拉框中选择存储模型文件的OSS桶
   - Element: **Bucket** (dropdown) — main content area

6. 点击表单底部的 **OK** 按钮提交导入请求
   - Element: **OK** (button) — bottom of the form
   - Notes: 系统将验证文件格式和完整性后开始导入

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Model Name | text_input | Yes | — | Display name for the model (up to 50 characters) |
| Foundation Model | dropdown | Yes | Qwen3-32B, Qwen3-14B, Qwen3-8B, Qwen3-4B-Instruct-2507, Qwen3-VL-8B-Instruct, Qwen2.5-72B-Instruct, Qwen2.5-32B-Instruct, Qwen2.5-14B-Instruct, Qwen2.5-7B-Instruct, Qwen2.5-VL-72B-Instruct, Qwen2.5-VL-7B-Instruct | Select the base foundation model corresponding to this LoRA model |
| Import Source | dropdown | Yes | Import from OSS | Currently only 'Import from OSS' is supported |
| Bucket | dropdown | Yes | — | Select the OSS bucket where the model files are stored |

### 创建模型评估任务 (Create Model Evaluation Task)

**Navigation**: Console > 百炼 > 模型评估 > 创建评估任务

**Prerequisites**:
- Custom models must be deployed before they can be selected
- Evaluation sets must be available or created before starting an evaluation task

**Steps**:

1. 在模型评估页面顶部点击 **Create Evaluation Task** 按钮
   - Element: **Create Evaluation Task** (button) — top of the Model Evaluation page

2. 在 **Evaluation Type** 区域选择 **Single Evaluation** 或 **Comparative Evaluation**
   - Element: **Single Evaluation** (radio) — Evaluation Type section
   - Element: **Comparative Evaluation** (radio) — Evaluation Type section

3. 在 **Select Model** 下拉框中选择要评估的模型
   - Element: **Select Model** (dropdown) — Select Model section
   - Notes: 若自定义模型未列出，可能未部署

4. 在 **Select Evaluation Data** 下拉框中选择评估数据集
   - Element: **Select Evaluation Data** (dropdown) — Select Evaluation Data section
   - Notes: 若无可选数据集，点击 Manage Evaluation Sets 添加

5. 在 **Select Dimension Template** 下拉框中选择评估维度模板
   - Element: **Select Dimension Template** (dropdown) — Select Dimension Template section
   - Notes: 可点击 Manage Dimension Templates 创建自定义模板

6. 点击表单底部的 **Start Evaluation** 按钮启动评估
   - Element: **Start Evaluation** (button) — bottom of the form

7. （可选）在任务列表右侧点击 **Refresh** 查看最新状态
   - Element: **Refresh** (button) — right side of the evaluation task list

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Evaluation Method | dropdown | Yes | Manual Evaluation, Automatic Evaluation, Baseline Evaluation | Choose the method for evaluating model performance |
| Evaluation Type | dropdown | Yes | Single Evaluation, Comparative Evaluation, Scoring Mode, Comparison Mode | Define the type of evaluation based on use case |
| Select Model | dropdown | Yes | — | Choose one or more models to evaluate |
| Evaluation Data | dropdown | Yes | Online Inference, Offline Results, Mixed Mode | Specify how the model's output will be scored |
| Evaluation Metrics | dropdown | Yes | AI Evaluation, Automatic Metrics | Choose the metric used to score model outputs |
| AI Evaluator Configuration | dropdown | No | Themis-turbo, Qwen-max | Select the AI evaluator model for automatic scoring |
| Prompt Scoring Template | text_input | No | — | Set a template for scoring model outputs based on specific criteria |

### 创建评估维度模板 (Create Evaluation Dimension Template)

**Navigation**: Console > Model Evaluation > Evaluation Dimensions > Create Template

**Prerequisites**:
- Access to the BaiLian console
- Permission to create and manage evaluation dimension templates

**Steps**:

1. 在左侧导航面板中点击 **Evaluation Dimensions** 菜单项
   - Element: **Evaluation Dimensions** (menu) — left navigation panel

2. 点击页面右上角的 **Create Template** 按钮
   - Element: **Create Template** (button) — top-right corner

3. 在 **Template name** 字段中输入模板名称
   - Element: **Template name** (text_input) — main content area

4. 在 **Dimension name** 字段中输入维度名称，并可选填写描述
   - Element: **Dimension name** (text_input) — main content area
   - Notes: 描述将作为工具提示显示

5. 在 **Scaling** 字段中定义评分等级（如 Very Poor, Poor, Fair, Good, Excellent）
   - Element: **Scaling** (text_input) — main content area

6. 在 **Score** 字段中为每个等级分配分值（默认从1递增）
   - Element: **Score** (text_input) — main content area

7. 点击表单底部的 **Finish** 按钮保存模板
   - Element: **Finish** (button) — bottom of form

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Template name | text_input | Yes | — | The name of the evaluation dimension template. You can customize a name. |
| Dimension name | text_input | Yes | — | The name of the evaluation dimension. |
| Dimension description | text_input | No | — | The specific meaning of the evaluation dimension, which helps evaluators understand the evaluation dimension. This parameter is optional. |
| Scaling | text_input | Yes | — | The detailed text that evaluators see during evaluation to understand the scale of the evaluation dimension. |
| Score | text_input | Yes | — | The score for each scaling level of the evaluation dimension. Used for backend calculations. |

### 运行模型评估 (Run Model Evaluation)

**Navigation**: Model Evaluation > Task List

**Prerequisites**:
- 无

**Steps**:

1. 当评估任务状态为 **Annotating** 时，点击 **Annotate** 按钮
   - Element: **Annotate** (button) — main content area

2. 在左上面板查看 **Evaluation Set Results**
   - Element: **Evaluation Set Results** (tab) — top-left panel

3. 在主区域评估 **Model A** 的输出结果
   - Element: **Model A** (tab) — main content area
   - Notes: 建议由业务专家进行评估以获得有价值反馈

4. 点击右下角的 **Save And Next** 按钮
   - Element: **Save And Next** (button) — bottom-right corner
   - Notes: 若点击 **Skip**，该条目将标记为“Unlabeled”

5. 完成所有评估后，点击 **Complete Evaluation And Submit**
   - Element: **Complete Evaluation And Submit** (button) — bottom-right corner

6. 返回 **Task List** 页面，确认状态变为 **Completed**
   - Element: **Task List** (link) — left navigation panel

### 为合规微调模型 (Fine-tune Model for Compliance)

**Navigation**: Console > Model Studio > Data Management > Add dataset

**Prerequisites**:
- Access to Alibaba Cloud Model Studio
- A high-quality training dataset covering multiple security risk categories
- Dataset file in JSONL or Excel format

**Steps**:

1. 在左侧导航面板点击 **Data Management** 链接
   - Element: **Data Management** (link) — left navigation panel

2. 点击右上角的 **Add dataset** 按钮
   - Element: **Add dataset** (button) — top-right corner

3. 点击 **Upload** 按钮上传 security_compliance_training.jsonl 文件
   - Element: **Upload** (button) — file upload section

4. 等待数据集状态变为 **Publish successful**
   - Element: **Publish successful** (label) — dataset list

5. 在左侧导航面板点击 **Model Fine-Tuning** 链接
   - Element: **Model Fine-Tuning** (link) — left navigation panel

6. 点击右上角的 **Train new model** 按钮
   - Element: **Train new model** (button) — top-right corner

7. 在 **Training Method** 区域选择 **SFT fine-tuning**
   - Element: **SFT fine-tuning** (radio) — Training Method section

8. 在模型下拉框中选择 **Qwen3-8B**
   - Element: **Qwen3-8B** (dropdown) — Model selection dropdown

9. 在 **Training Mode** 区域选择 **Efficient training (LoRA)**
   - Element: **Efficient training (LoRA)** (radio) — Training Mode section

10. 在 **Training Dataset** 下拉框中选择已上传的数据集
    - Element: **Training Dataset** (dropdown) — Dataset selection

11. 在 **Validation Dataset** 区域选择 **Automatic split** 并设置15%验证数据
    - Element: **Automatic split** (radio) — Validation Dataset section

12. 保持其他参数为默认值，点击 **Start training**
    - Element: **Start training** (button) — bottom of form

13. 点击 **View log** 监控训练进度
    - Element: **View log** (link) — next to task

14. 等待任务状态显示 **Training successful**
    - Element: **Training successful** (label) — task list

15. 后续可进行模型部署和评估（步骤略）

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Training Method | radio | Yes | SFT fine-tuning, Full-parameter training (Full-Tuning) | Choose the method for model fine-tuning. |
| Model | dropdown | Yes | Qwen3-8B | Select the base model to fine-tune. |
| Training Mode | radio | Yes | Efficient training (LoRA), Full-parameter training (Full-Tuning) | Choose between efficient LoRA training or full-parameter training. |
| Training Dataset | dropdown | Yes | — | Select the dataset used for training. |
| Validation Dataset | radio | Yes | Automatic split, Custom dataset | Specify how validation data is selected. |

### 模型性能监控 (Model Monitoring)

**Navigation**: Console > Bailian > Model Monitoring

**Prerequisites**:
- Alibaba Cloud account with access to Bailian service
- Workspace membership (default or sub-workspace)
- RAM user with appropriate permissions for monitoring and logging
- AccessKey and AccessKeySecret for API integration

**Steps**:

1. 登录控制台，在顶部导航栏点击 **Monitoring (Beijing)** 链接
   - Element: **Monitoring (Beijing)** (link) — top navigation bar

2. 点击主区域的 **Model Monitoring Config** 按钮
   - Element: **Model Monitoring Config** (button) — main content area
   - Notes: 仅在启用高级监控后可见

3. 在 **Settings** 标签页勾选 **Enable audit & inference logs**
   - Element: **Enable audit & inference logs** (checkbox) — Settings tab
   - Notes: 日志可能需要几分钟才出现

4. 在 **Alerts** 页面点击 **Create Alert Rule** 按钮
   - Element: **Create Alert Rule** (button) — Alerts page

5. 在创建告警表单中选择通知方式和告警级别
   - Element: **Notification method** (dropdown) — Create Alert form
   - Notes: 支持短信、邮件、电话、钉钉、企微机器人、Webhook

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Notification method | dropdown | Yes | SMS, email, phone, DingTalk, WeCom Robot, Webhook | Specifies how alert notifications are delivered |
| Alert level | radio | Yes | Urgent, Error, Warning, General | Sets the severity threshold for triggering the alert |
| Model | dropdown | Yes | qwen3-max, qwen-max, qwen-plus, qwen-turbo, deepseek-v3.1, qwen3-235b-a22b, qwen3-30b-a3b, qwen3-next-80b-a3b-instruct, qwen3-coder-480b-a35b-instruct 等 | Selects the model to monitor |

### 模型使用查看 (Model Usage)

**Navigation**: Console > Model Studio > Model Usage

**Prerequisites**:
- Account with unconsumed free quota
- Access to the Model Studio console

**Steps**:

1. 进入 **Model Usage: Free Quota** 页面
   - Element: **Model Usage: Free Quota** (link) — main content area

2. 在“All Models”表格中切换 **stopsWhenFreeQuotaIsExhausted** 开关
   - Element: **stopsWhenFreeQuotaIsExhausted** (toggle) — All Models table
   - Notes: 此功能防止超出免费额度产生费用，但免费额度未耗尽前无法关闭

3. 进入 **Model Usage: Usage Statistics** 页面
   - Element: **Model Usage: Usage Statistics** (link) — main content area

4. 选择模型类型标签页（如 **largeLanguageModels**）和时间范围
   - Element: **largeLanguageModels** (tab) — top of the page
   - Notes: 大语言模型标签页支持按实时或批量推理过滤

5. 在页面右侧搜索框中输入模型名称（如 qwen-plus）
   - Element: **search box** (text_input) — right side of the page

### 批量推理任务 (Batch Inference)

**Navigation**: Console > 百炼 > 批量推理 > 创建批量推理任务

**Prerequisites**:
- Model Studio 已激活
- 拥有有效的支付方式（按需付费）

**Steps**:

1. 在 **Batch inference** 页面点击 **创建批量推理任务** 按钮
   - Element: **创建批量推理任务** (button) — Batch inference 页面

2. 在弹窗中填写 **任务名称**、描述，设置最大等待时间，并上传JSONL文件
   - Element: **任务名称** (text_input) — 对话框内
   - Notes: 可点击下载模板获取示例文件

3. 点击对话框底部的 **确认** 按钮提交任务
   - Element: **确认** (button) — 对话框底部

4. 在任务列表页面查看 **进度** 和状态
   - Element: **进度** (text_input) — 任务列表页面
   - Notes: 可按任务名、ID或工作区过滤

5. （可选）点击操作列中的取消按钮终止运行中任务
   - Element: **操作列中的取消按钮** (button) — 任务列表的操作列

6. （失败任务）悬停 **状态** 列查看错误摘要并下载错误文件
   - Element: **状态** (tooltip) — 任务列表的状态列

7. 在任务详情页点击 **查看结果** 下载结果文件
   - Element: **查看结果** (button) — 任务详情页

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| 任务名称 | text_input | Yes | — | 为任务指定一个唯一名称以便识别 |
| 描述 | text_input | No | — | 可选字段，用于添加任务说明 |
| 最大等待时间 | dropdown | Yes | 1天, 2天, ..., 14天 | 任务在队列中等待的最大时间，超过后将自动过期 |

### 数据集创建 (Training Sets and Evaluation Sets)

**Navigation**: Console > Model Studio > Datasets

**Prerequisites**:
- Access to Alibaba Cloud Model Studio console
- A workspace with sufficient permissions
- Data files in the correct format (e.g., JSONL, XLSX, ZIP)

**Steps**:

1. 在左侧导航面板点击 **Datasets** 链接
   - Element: **Datasets** (link) — left navigation panel

2. 点击 **Datasets** 页面右上角的 **Add Dataset** 按钮
   - Element: **Add Dataset** (button) — top-right corner of the Datasets page

3. 输入 **Dataset Name** 并选择类型（Training Set 或 Evaluation Set）
   - Element: **Dataset Name** (text_input) — main content area

4. 在 **Training Scenario** 下拉框中选择训练场景和方法
   - Element: **Training Scenario** (dropdown) — main content area

5. 选择存储位置为 **Platform OSS Storage**
   - Element: **Platform OSS Storage** (radio) — main content area

6. 选择导入方式：**Local Upload** 或 **Import From OSS**
   - Element: **Import From OSS** (radio) — main content area
   - Notes: 若选OSS导入，确保桶有标签 bailian-datahub-access=read

7. 点击上传图标 **Upload Files** 选择文件
   - Element: **Upload Files** (button) — main content area

8. 点击右上角 **Publish Now** 立即发布或保存为草稿
   - Element: **Publish Now** (button) — upper-right corner
   - Notes: CPT和图生视频训练集必须立即发布

9. 点击数据集行右侧的 **importStatus** 图标查看导入状态
   - Element: **importStatus** (button) — right side of the dataset row

10. 在数据集详情页点击 **New Version** 创建新版本
    - Element: **New Version** (button) — upper-right corner of dataset detail page

11. （可选）点击 **Delete** 删除数据集版本
    - Element: **Delete** (button) — upper-right corner of dataset detail page

12. 点击数据集名称右侧的 **Export** 导出数据集
    - Element: **Export** (button) — right side of dataset name

13. （草稿）点击 **Publish** 发布草稿数据集
    - Element: **Publish** (button) — upper-right corner of dataset detail page

14. （永久删除）点击数据集名称右侧的 **Delete** 按钮
    - Element: **Delete** (button) — right side of dataset name

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Dataset Name | text_input | Yes | — | The name of the dataset being created. |
| Dataset Type | dropdown | Yes | Training Set, Evaluation Set | Specifies whether the dataset is for model fine-tuning or evaluation. |
| Storage Location | dropdown | Yes | Platform OSS Storage | Where the dataset will be stored. Currently only Platform OSS Storage is supported. |
| Import Method | dropdown | Yes | Local Upload, Import From OSS | Method used to bring data into the dataset. |
| Publish Configuration | dropdown | Yes | Publish Now, Save As Draft | Determines whether the dataset is immediately available or saved for later editing. |

## 常见问题

Q: 微调任务提交后状态一直是 PENDING，怎么办？
A: PENDING 状态表示系统正在准备资源。请检查是否已申请Qwen模型定制API权限，并确认账户余额充足。若长时间（>30分钟）未变化，可联系技术支持。

Q: 导入LoRA模型时提示“文件格式不正确”，如何解决？
A: 请确保OSS中的模型文件夹包含 adapter_model.safetensors 和 adapter_config.json 两个文件，且 rank 参数为8/16/32/64之一。同时确认基础模型选择正确，且VIT部分已冻结（针对VL模型）。

Q: 评估任务中的“Automatic split”是什么意思？
A: “Automatic split”表示系统会自动从训练集中划分出指定比例（如15%）作为验证集，无需单独准备验证数据集。适用于训练集规模足够大的场景。

Q: 批量推理任务的最大等待时间有什么作用？
A: 最大等待时间（1-14天）指任务在队列中等待执行的最长期限。若在此时间内未开始执行，任务将自动过期（expired），需重新创建。

Q: 模型使用统计中的数据延迟多久？
A: 模型使用统计数据通常有约1小时的延迟，且控制台仅显示最近30天的数据。更历史的数据需通过账单或API获取。

## 计费说明

### 计费模式
- 模型微调：按实际使用的计算资源计费（per_request 或 per_instance_hour）
- 模型评估：按处理的token数量计费（per_request）
- 批量推理：按输入/输出token数量计费（per_request）
- 模型监控：基础监控免费，高级监控按Cloud Monitor CMS计费，推理日志按SLS计费
- 数据集管理：完全免费

### 价格参考
| 服务 | 输入价格 | 输出价格 | 其他说明 |
|------|---------|---------|--------|
| qwen-turbo 微调 | 0.002 元/千tokens | 0.003 元/千tokens | — |
| qwen-7b-chat 微调 | 0.004 元/千tokens | 0.006 元/千tokens | — |
| qwen-14b-chat 微调 | 0.008 元/千tokens | 0.012 元/千tokens | — |
| qwen-72b-chat 微调 | 0.016 元/千tokens | 0.024 元/千tokens | — |
| 模型评估 | 0.002 元/千tokens | 0.002 元/千tokens | — |
| 批量推理 (qwen-max) | 0.002 元/千tokens | 0.004 元/千tokens | — |
| 标准训练实例 | 0.05 元/小时 | — | — |
| 高性能训练实例 | 0.15 元/小时 | — | — |

### 免费额度
- 模型微调：每月100万tokens免费（Qwen系列）或10小时免费训练额度（标准实例）
- 模型评估：每月100万tokens免费
- 数据集存储：完全免费，无容量限制
- 基础监控：免费

### 计费注意事项
- 微调任务从开始时计费，即使失败也计入费用；但取消的任务不收费
- 批量推理任务超时过期后不计费，仅成功执行的部分计入账单
- 高级监控和推理日志功能启用后会产生额外费用，按实际写入量计费
- 免费额度按自然月重置，未使用部分不结转至下月