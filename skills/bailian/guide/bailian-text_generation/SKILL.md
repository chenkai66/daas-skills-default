---
name: bailian-text_generation
description: |
  本指南涵盖百炼平台中文本生成相关的控制台操作，包括创建API密钥、选择与部署模型、配置提示词、微调模型、使用自定义数据进行RAG、文档转视频等核心功能。适用于通过Web界面完成文本生成服务的初始化、配置与管理。
  Trigger: 文本生成, text generation, 控制台, console, 操作, API密钥, API key, 模型部署, model deployment, 提示词, prompt, 微调, fine-tune, RAG, 知识库, 文档转视频, 模型调用, model invocation, 配置, setup, dashboard, 管理台, 应用开发, application development, 指南, how-to, 教程
---

# 百炼 文本生成 (Text Generation) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 创建API密钥 (Create API Key) | Console > Model Studio > API Key | Alibaba Cloud账号或具备管理员权限的RAM用户；已开通Model Studio服务 | 获取用于调用文本生成模型的认证密钥 |
| 选择与部署模型 (Select and Deploy Model) | Console > Models > Hong Kong Region > Select Model | 已获取API密钥；具备模型访问权限 | 在指定区域选择并部署Qwen系列文本生成模型 |
| 创建高效提示词 (Create Effective Prompts) | Console > Bailian > Prompt | 已配置模型（如Qwen-Turbo） | 使用内置工具优化提示词以提升生成效果 |
| 微调文本生成模型 (Fine-tune Text Generation Model) | Console > 百炼 > 模型微调 > 创建微调任务 | 已实名认证；准备JSON格式训练数据；拥有API Key | 基于自有数据对qwen-plus等模型进行微调 |
| 使用自定义数据进行RAG (Using Data for RAG) | Console > Qwen > RAG > Use Data | 已上传PDF/TXT/CSV格式数据集；具备RAG功能权限 | 配置检索增强生成，使模型引用自定义知识库 |
| 文档转视频 (Convert Document to Video) | Console > 百炼 > 文档转视频 | 已配置API密钥环境变量；安装FFmpeg和Marp | 利用大模型将文本文档自动转换为带字幕的视频 |

## 操作步骤

### 创建API密钥 (Create API Key)

**Navigation**: Console > Model Studio > API Key

**Prerequisites**:
- Alibaba Cloud账号或具备`AliyunBailianFullAccess`策略的RAM用户
- 若使用中国（香港）区域，需联系客户经理开通权限
- 已在目标区域（如中国（香港））创建Workspace

**Steps**:

1. 访问Model Studio控制台，确认右上角显示 **International Edition**  
   - Element: **International Edition** (button) — upper-right corner

2. 点击右上角 **icon** 添加新工作空间  
   - Element: **icon** (button) — upper-right corner (plus sign icon)

3. 在Workspaces页面点击 **Add Workspace**  
   - Element: **Add Workspace** (button) — Workspaces page

4. 输入工作空间名称，并在 **Workspace Region** 下拉菜单中选择 **China (Hong Kong)**  
   - Element: **Workspace Region** (dropdown) — form fields

5. 点击 **OK** 创建工作空间  
   - Element: **OK** (button) — dialog box

6. 在左侧导航栏选择 **API-Key**，然后点击 **Create API Key**  
   - Element: **API-Key** (menu) — left navigation panel

7. 在弹出对话框中：  
   - 选择 **Owner Account**（Alibaba Cloud account 或 RAM user）  
   - 选择刚创建的 **Workspace**（必须为中国（香港）区域）  
   - 可选填写 **Description**  
   - 点击 **OK**  
   - Element: **Create API Key** (button) — dialog box

8. 点击API密钥旁的复制图标立即保存密钥（关闭后无法再次查看完整密钥）  
   - Element: **icon** (button) — next to API key

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Workspace Name | text_input | Yes | — | 要创建的工作空间名称 |
| Workspace Region | dropdown | Yes | China (Hong Kong) | 工作空间所在区域 |
| Owner Account | dropdown | Yes | Alibaba Cloud account, RAM user | API密钥所属账号类型 |
| Workspace | dropdown | Yes | — | 关联的工作空间（需提前创建） |
| Description | text_input | No | — | 用于标识API密钥用途的描述 |

### 选择与部署模型 (Select and Deploy Model)

**Navigation**: Console > Models > Hong Kong Region > Select Model

**Prerequisites**:
- 已登录Qwen控制台并具备相应权限
- 已从中国（香港）区域模型目录中选定目标模型

**Steps**:

1. 在左侧导航栏点击 **Models**  
   - Element: **Models** (menu) — left navigation panel

2. 在右上角区域下拉菜单中选择 **Hong Kong**  
   - Element: **Region** (dropdown) — top-right corner

3. 点击目标模型卡片上的 **View Details** 查看详细信息（含定价和支持特性）  
   - Element: **View Details** (button) — main content area

4. 点击右上角 **Deploy** 启动模型实例（部署可能需要数分钟）  
   - Element: **Deploy** (button) — top-right corner

### 创建高效提示词 (Create Effective Prompts)

**Navigation**: Console > Bailian > Prompt

**Prerequisites**:
- 已开通阿里云Model Studio服务
- 已配置Qwen-Turbo等文本生成模型

**Steps**:

1. 在左侧导航栏点击 **Prompt** 进入提示词管理页面  
   - Element: **Prompt** (link) — left navigation panel

2. 使用主内容区的 **one-click prompt optimization tool** 自动扩展和优化输入提示  
   - Element: **one-click prompt optimization tool** (button) — main content area  
   - Notes: 此操作会消耗tokens并按推理费用计费

### 微调文本生成模型 (Fine-tune Text Generation Model)

**Navigation**: Console > 百炼 > 模型微调 > 创建微调任务

**Prerequisites**:
- 已创建百炼账号并完成实名认证
- 已获取API Key
- 已准备JSON格式训练数据集（最大10GB）

**Steps**:

1. 进入百炼控制台，在左侧导航栏点击 **模型微调**  
   - Element: **模型微调** (link) — left navigation panel

2. 点击主内容区顶部的 **创建微调任务**  
   - Element: **创建微调任务** (button) — top of main content area

3. 在 **模型选择** 下拉菜单中选择基础模型（如qwen-plus）  
   - Element: **模型选择** (dropdown) — form area

4. 点击 **上传文件** 按钮上传JSON格式训练数据  
   - Element: **上传文件** (button) — data upload section

5. 在右侧配置面板设置训练参数（建议使用默认值）  
   - Element: **训练参数设置** (text_input) — right configuration panel

6. 确认配置无误后，点击底部 **提交** 开始训练  
   - Element: **提交** (button) — bottom action bar

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| 模型选择 | dropdown | Yes | qwen-plus, qwen-max, qwen-turbo | 用于微调的基础大语言模型 |
| 训练数据文件 | text_input | Yes | — | 包含输入输出对的JSON格式文件路径 |
| 学习率 | number_input | No | — | 默认1e-5，控制模型更新步长 |
| 训练轮数 | number_input | No | — | 默认3，整个数据集遍历次数 |

### 使用自定义数据进行RAG (Using Data for RAG)

**Navigation**: Console > Qwen > RAG > Use Data

**Prerequisites**:
- 已在Qwen控制台上传PDF/TXT/CSV格式数据集
- 具备RAG功能访问权限
- 已完成数据管理相关授权

**Steps**:

1. 在左侧导航栏点击 **RAG**  
   - Element: **RAG** (menu) — left navigation panel

2. 在主内容区点击 **Use Data** 开始配置数据集成  
   - Element: **Use Data** (button) — main content area

3. 在 **Dataset dropdown** 中选择已上传的数据集  
   - Element: **Dataset dropdown** (dropdown) — form field area

4. 配置检索参数：在 **Chunk Size** 输入512，在 **Overlap** 输入64（推荐值）  
   - Element: **Chunk Size** (text_input) — form field area

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Dataset | dropdown | Yes | My_Dataset_1, Project_Report_2024, Customer_Feedback_Survey | 用于RAG上下文检索的数据集 |
| Chunk Size | number_input | Yes | — | 默认512，文本分块大小（tokens） |
| Overlap | number_input | No | — | 默认64，相邻块重叠token数 |
| Enable Context Filtering | toggle | No | — | 基于相关性阈值过滤检索结果 |

### 文档转视频 (Convert Document to Video)

**Navigation**: Console > 百炼 > 文档转视频

**Prerequisites**:
- 已在环境变量中配置DASHSCOPE_API_KEY
- 已安装FFmpeg和Marp CLI
- 已安装Python及所需依赖库
- 已安装Chromium/Chrome/Edge浏览器

**Steps**:

1. 此操作主要通过命令行和脚本完成，控制台用于获取API密钥和监控任务状态  
   - Notes: 控制台本身不提供图形化文档转视频界面，需结合本地环境执行自动化流程

## 常见问题

Q: API密钥创建后还能再次查看完整密钥吗？
A: 不能。API密钥仅在创建成功后的弹窗中完整显示一次，关闭后无法再次查看，请务必立即复制保存。

Q: 微调任务支持哪些模型？
A: 支持qwen-plus、qwen-max、qwen-turbo等Qwen系列文本生成模型，具体可在“模型选择”下拉菜单中查看。

Q: RAG功能支持哪些文件格式？
A: 支持PDF、TXT、CSV等常见文本格式。图像类文件（如JPG/PNG）需先转换为文本或使用多模态模型处理。

Q: 文档转视频功能是否在控制台直接操作？
A: 不是。该功能需通过本地脚本调用API实现，控制台主要用于获取API密钥和查看模型定价信息。

Q: 提示词优化工具会收费吗？
A: 会。使用一键优化工具会调用大模型进行推理，按实际消耗的tokens计费，费用计入当月账单。

## 计费说明

### 计费模式
按实际请求的输入和输出tokens数量计费（per_token），部分操作（如微调）按处理总量计费。

### 价格参考

| 模型/服务 | 输入价格 | 输出价格 |
|----------|--------|--------|
| qwen-plus | 0.002 元/千tokens | 0.003 元/千tokens |
| qwen3-235b-a22b | 0.002 元/千tokens | 0.002 元/千tokens |
| qwen-flash | 0.0005 元/千tokens | 0.0005 元/千tokens |
| qwen3.6-plus | 0.002 元/千tokens | 0.002 元/千tokens |
| qwen-plus (文档转视频) | 0.004 元/千tokens | 0.012 元/千tokens |

### 免费额度
- 大多数文本生成模型提供每月100万tokens免费额度
- 新用户可领取90天免费额度（适用于qwen3.5-flash、QwQ等模型）

### 计费注意事项
- 多轮对话会包含历史记录，显著增加token消耗
- 微调任务按实际处理的token数量计费，训练完成后自动停止
- 超出免费额度或有效期后将按标准价格计费，建议开启“免费额度用尽时停止”避免意外费用
- 异步任务（如文档转视频）在完成后计费，长时任务可能有最低计费时长（如1小时）