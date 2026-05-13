---
name: bailian
description: |
  百炼（Bailian）是阿里云提供的大模型服务平台，支持文本生成、图像生成与编辑、视频生成、语音处理、翻译、多模态AI、嵌入检索、文件处理、模型微调、安全运维等全方位AI能力。
  
  平台覆盖以下核心领域：
  - 文本生成：对话、内容创作、结构化输出、深度研究等
  - 图像生成与编辑：文生图、海报、虚拟模特、图像修复、擦除、扩展等
  - 视频生成：文本/图像/参考视频生成动态视频、唇形同步、角色替换等
  - 语音处理：实时/离线语音识别、文本转语音、音色克隆等
  - 翻译：文本、语音、图像、音视频的多语言翻译
  - 多模态AI：图文理解、实时多模态交互、视觉推理等
  - 嵌入与检索：文本/图像向量化、语义搜索、RAG知识库构建
  - 文件与数据处理：文件上传、OCR、PDF解析、数据提取
  - 模型生命周期管理：微调、训练、部署、评估
  - 编码与工具集成：IDE插件、代码生成、工具调用
  - 安全与运维：API密钥管理、VPC访问、内容审核
  - 专业应用：法律文档生成、虚拟试穿、意图识别等

  支持三种技能类型：
  - **api**：适用于API/SDK/代码调用场景
  - **guide**：适用于控制台/UI操作指南
  - **troubleshooting**：适用于错误排查、FAQ、诊断问题

  Trigger: 百炼, bailian, AI, 大模型, LLM, API, SDK, 代码, code, 控制台, console, 操作, 管理, 错误, 报错, 故障, 排查, 诊断, FAQ, 文本生成, 图像生成, 视频生成, 语音识别, 翻译, 多模态, 嵌入, 文件处理, 模型微调, 安全, 虚拟试穿, 异步任务, 人脸检测, 图像分割, 合规检查, 实时语音, 文生图, 文生视频, 语音合成, 内容审核, 知识库, RAG
---

# 百炼 Skill

## 我想做什么 (Common User Intents)

- **微调大模型 (Fine-tune a large language or multimodal model)** — 微调Qwen、视频模型或使用零代码方式定制模型 → `skills/bailian/intent/bailian-fine-model/SKILL.md` (2 alternative paths)
- **管理API密钥与认证 (Manage API keys and authentication securely)** — 创建、导出或生成临时API密钥 → `skills/bailian/intent/bailian-manage-authentication/SKILL.md` (3 alternative paths)
- **配置语音识别与合成服务 (Configure speech recognition and synthesis services)** — 实现实时语音转文字、音频转录或自定义热词 → `skills/bailian/intent/bailian-configure-services/SKILL.md` (2 alternative paths)
- **将模型集成到应用或开发工具中 (Integrate AI models into applications or dev tools)** — 在VS Code、Cursor等工具中接入百炼模型 → `skills/bailian/intent/bailian-integrate-apps/SKILL.md` (3 alternative paths)
- **处理和编辑图像或视频内容 (Process and edit images or video content)** — 擦除物体、扩展画布、生成舞蹈视频等 → `skills/bailian/intent/bailian-process-media/SKILL.md` (4 alternative paths)
- **构建基于知识库的问答系统 (Build a RAG-based knowledge Q&A system)** — 从文档创建知识库、实现语义搜索或跨模态检索 → `skills/bailian/intent/bailian-build-system/SKILL.md` (2 alternative paths)

## 平台概述

| 能力领域 | 类型 | 子 Skill | 说明 |
|----------|------|----------|------|
| 异步任务管理 (Async Task Management) | api | bailian-async | 提供异步任务的回调配置和状态查询能力。 |
| 图像检测 (Image Detection) | api | bailian-detect | 提供人脸检测等图像分析能力。 |
| 图像分割 (Image Segmentation) | api | bailian-segment | 提供人体实例分割等图像分割能力。 |
| 视频生成 (Video Generation) | api | bailian-video | 基于文本、图像或参考视频生成高质量动态视频内容。 |
| 文本生成 (Text Generation) | api | bailian-text | 提供各类大语言模型的文本生成能力，包括通用对话、深度研究、思考模式等。 |
| 文本生成 (Text Generation) | guide | bailian-text_generation | 控制台操作指南：模型部署、提示词编写、应用开发等。 |
| 文本生成 (Text Generation) | troubleshooting | bailian-text_generation-troubleshooting | 解决API调用失败、限流、响应错误等问题。 |
| 图像生成 (Image Generation) | api | bailian-image | 提供文本到图像、草图到图像、海报生成等多种图像生成能力。 |
| 图像生成 (Image Generation) | troubleshooting | bailian-image_generation | 排查图像生成失败、质量差、超时等问题。 |
| 图像编辑 (Image Editing) | api | bailian-image-edit | 提供图像编辑、修复、扩展、擦除等多种图像处理能力。 |
| 图像编辑 (Image Editing) | guide | bailian-image_editing | 控制台可视化图像编辑操作指南。 |
| 语音处理 (Speech Processing) | api | bailian-speech | 提供实时和离线语音识别、音频文件转录等语音转文本能力。 |
| 语音处理 (Speech Processing) | guide | bailian-speech_processing | 移动端SDK集成、录音指南、控制台操作等。 |
| 语音处理 (Speech Processing) | troubleshooting | bailian-speech_processing-troubleshooting | 诊断语音识别错误、延迟、音频质量问题。 |
| 翻译 (Translation) | api | bailian-translation | 提供高质量的文本翻译能力，支持多种语言对。 |
| 模型生命周期管理 (Model Lifecycle Management) | api | bailian-training | 提供模型微调和定制训练的能力，支持多种基础模型。 |
| 模型生命周期管理 (Model Lifecycle Management) | guide | bailian-model_lifecycle | 微调指南、评估任务、批量推理、监控等控制台操作。 |
| 模型生命周期管理 (Model Lifecycle Management) | troubleshooting | bailian-model-training | 排查模型训练失败、API错误、日志异常等问题。 |
| 多模态AI (Multimodal AI) | api | bailian-embedding | 提供文本和图像的多模态嵌入向量生成能力。 |
| 多模态AI (Multimodal AI) | guide | bailian-vision | 启用图像分析、多模态应用集成指南。 |
| 嵌入与检索 (Embedding and Retrieval) | api | bailian-embedding_and_retrieval | 将文本转换为高维向量表示，用于语义搜索、聚类和相似度计算。 |
| 嵌入与检索 (Embedding and Retrieval) | guide | bailian-kb | 从文档创建知识库、构建RAG应用。 |
| 文件与数据处理 (File and Data Processing) | api | bailian-file | 提供文件上传、管理、获取临时URL等文件操作能力。 |
| 文件与数据处理 (File and Data Processing) | guide | bailian-data-processing | 数据清洗、增强、流式处理等操作指南。 |
| 编码与工具集成 (Coding and Tool Integration) | api | bailian-coding_and_tool_integration | 在IDE中集成大模型实现智能代码辅助。 |
| 编码与工具集成 (Coding and Tool Integration) | guide | bailian-code | VS Code、Cursor、Dify等工具集成指南。 |
| 编码与工具集成 (Coding and Tool Integration) | troubleshooting | bailian-coding | 解决编码计划、插件错误等问题。 |
| 安全与运维 (Security and Operations) | api | bailian-security | 提供API密钥管理和安全配置能力。 |
| 安全与运维 (Security and Operations) | guide | bailian-security_and_operations | VPC访问、私有链接、内容审核、权限管理等安全配置。 |
| 专业应用 (Specialized Applications) | api | bailian-legal | 提供法律文档生成等专业领域AI能力。 |
| 专业应用 (Specialized Applications) | guide | bailian-search | 启用网络搜索MCP插件，获取实时信息。 |

## 意图路由指南

- **高层用户意图（如：怎么部署模型 / how to deploy）** → intent skills (recommended starting point)
- **API/SDK/代码/编程/code/programming/调用/接口** → api skills
- **控制台/console/操作/界面/管理台/dashboard/页面/指南/教程** → guide skills
- **错误/报错/故障/排查/诊断/FAQ/失败/超时/限流** → troubleshooting skills

各领域关键词路由：

- **文本生成 (Text Generation)**  
  - api: 文本生成, 对话, Qwen, LLM, 流式输出, 结构化JSON, 深度思考, 工具调用, web搜索  
  - guide: 控制台, 提示词, 模型部署, 应用开发, Dify, Chatbox, API密钥, SDK安装  
  - troubleshooting: API调用失败, 限流, 响应慢, 模型不可用  

- **图像生成 (Image Generation)**  
  - api: 文生图, 海报生成, 虚拟模特, 鞋模, 创意文字, 背景生成, Wan, FLUX  
  - troubleshooting: 生成失败, 图像质量, 分辨率低, 超时  

- **视频生成 (Video Generation)**  
  - api: 文生视频, 图生视频, 舞蹈视频, 动态肖像, LivePortrait, AnimateAnyone, EMO, Wan  

- **语音处理 (Speech Processing)**  
  - api: 语音识别, 实时ASR, 音频转写, TTS, 音色克隆, 自定义热词  
  - guide: Android SDK, iOS SDK, 录音指南, 控制台操作  
  - troubleshooting: 识别错误, 延迟高, 音频质量差  

- **模型生命周期管理 (Model Lifecycle Management)**  
  - api: 微调, 训练, 部署, LoRA, 数字人像, 角色定制  
  - guide: 训练集, 评估任务, 批量推理, 监控面板, 零代码微调  

- **嵌入与检索 (Embedding and Retrieval)**  
  - api: 向量, 嵌入, 语义搜索, RAG, 文本检索, 图像搜索  
  - guide: 知识库, 文档问答, LlamaIndex  

- **编码与工具集成 (Coding and Tool Integration)**  
  - api: 代码生成, 代码解释器, GUI交互, MCP  
  - guide: VS Code, Cursor, Cline, Lingma, Cherry Studio, LangChain  

- **安全与运维 (Security and Operations)**  
  - api: API密钥, RSA公钥, 临时密钥, 加密  
  - guide: VPC访问, 私有链接, 内容审核, 权限管理, 环境变量  

- **专业应用 (Specialized Applications)**  
  - api: 法律文档, 虚拟试穿, 意图识别, 对话分析  

## 通用信息

### API 通用信息
- **Base URL**: `https://dashscope.aliyuncs.com/api/v1`
- **认证方式**: Bearer Token，使用API密钥作为凭证
- **API密钥获取**: 在[百炼控制台](https://bailian.console.aliyun.com/) > API密钥管理中创建
- **SDK安装**:
  ```bash
  pip install dashscope
  ```
- **环境变量配置**:
  ```bash
  export DASHSCOPE_API_KEY=your_api_key_here
  ```

### 控制台通用信息
- **控制台地址**: [https://bailian.console.aliyun.com/](https://bailian.console.aliyun.com/)
- **登录要求**: 阿里云账号，需开通百炼服务
- **常见导航路径**:
  - 模型调用 → 模型广场 → 选择模型 → 部署/调用
  - 应用开发 → 创建应用 → 配置模型与提示词
  - 数据管理 → 上传文档 → 构建知识库
  - 运维监控 → 查看用量、性能指标、日志

## 常见问题

**Q1: 我该用API还是控制台？**  
A: 如果您是开发者并希望集成到代码中，请使用API；如果您希望通过可视化界面快速尝试或管理资源，请使用控制台。

**Q2: 如何获取API密钥？**  
A: 登录[百炼控制台](https://bailian.console.aliyun.com/)，进入“API密钥管理”页面，点击“创建API密钥”即可。建议将密钥保存为环境变量以确保安全。

**Q3: API调用返回错误怎么办？**  
A: 首先检查API密钥是否正确、请求格式是否符合文档要求。若仍失败，请查看具体错误码，并参考对应领域的 troubleshooting skill（如文本生成错误 → `bailian-text_generation-troubleshooting`）。

**Q4: 控制台看不到某些模型或功能？**  
A: 部分高级模型或功能可能需要申请权限或满足特定条件（如实名认证、服务开通）。请查看对应guide skill中的“权限要求”部分。

**Q5: 异步任务如何查询结果？**  
A: 调用异步API后会返回任务ID，使用`manage_async_tasks`接口（属于`bailian-async` skill）通过任务ID查询状态和结果。