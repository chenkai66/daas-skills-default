---
name: bailian-build-system
description: |
  This skill helps users choose the right path to build a RAG-based knowledge Q&A system. It covers 2 alternative approaches: [使用LlamaIndex构建RAG应用, 直接调用嵌入与检索API], comparing trade-offs in [开发速度, 系统控制粒度, 依赖框架, 定制灵活性]. Use this skill BEFORE diving into implementation details — it routes you to the appropriate detail skill based on your situation.
  Trigger: 构建知识库问答系统, build RAG system, RAG问答, 知识库检索, semantic search over PDFs, 文本图像检索, re-ranking support, LlamaIndex集成, how to create KB from docs, Can I do semantic search, 实现文档问答, 多模态检索, embedding API, 向量检索, 控制台管理知识库, 自定义检索逻辑, 使用LlamaIndex, 调用嵌入API, multimodal embedding, qwen3-vl-embedding, DashScopeParse, Knowledge Base, Unstructured Data, Workspace ID, API key, 控制台, deploy RAG, RAG deployment, rag system setup, kb from pdf, document qa system, 搭建知识问答系统, set up RAG, 怎么构建知识库, 如何做文档问答, can I use LlamaIndex, 支持重排序吗, DashScopeVectorStore, multimodal-embedding-v1, deply RAG, 知识库搞不定, get RAG running, 用DashScopeParse处理PDF, RAG弄好没, deploy 我的知识库, 怎么接入qwen3-vl, semantic search on docs, 实现基于KB的问答, make RAG work, 训炼知识库, 上现RAG系统, plug vector DB, bailian支持rerank, 现成RAG pipeline, EAS部署检索模型, bailian接Milvus, add reranker, DSW跑RAG, 换embedding model, retrieval not accurate, 自定义vector DB, RAG流程部署, rerank支持, 更换embeding模型

---

# 百炼 构建基于知识库的问答系统 (Build a RAG-based knowledge Q&A system)

> 这是一个**路径选择 skill**：帮你在多种实现方式之间做选择。具体操作请跳转到下方推荐的 detail skill。
> This is a **routing skill**: it helps you pick the right approach. Once you've picked a path, jump to the recommended detail skill for step-by-step instructions.

## 我想做什么 (What You Want to Do)

你想基于自有文档（如PDF、Word）构建一个能回答用户问题的知识库系统，支持语义检索、多模态内容（如图文）或与现有向量数据库集成。

**典型用户问题 (Typical User Questions)**:
- 如何从文档创建知识库？
- Can I do semantic search over my PDFs?
- 怎样实现文本到图像的检索？
- 支持重排序提高检索相关性吗？
- 如何集成LlamaIndex？

## 决策树 (Decision Tree)

按你的情况选择最合适的路径：

- **如果** 你希望快速搭建端到端知识库问答系统，且愿意使用 **LlamaIndex** 框架处理文档解析和存储 → 使用 **使用LlamaIndex构建RAG应用** (跳转到 `skills/bailian/guide/bailian-kb/SKILL.md`)
- **如果** 你已有向量数据库（如Milvus、FAISS）或自定义检索逻辑，只需调用嵌入模型生成向量 → 使用 **直接调用嵌入与检索API** (跳转到 `skills/bailian/api/bailian-embedding/SKILL.md`)
- **如果** 你需要处理图像、视频等多模态内容，并使用 **qwen3-vl-embedding** 或 **multimodal-embedding-v1** 模型 → 使用 **直接调用嵌入与检索API** (跳转到 `skills/bailian/api/bailian-embedding/SKILL.md`)
- **否则 (default)** → **使用LlamaIndex构建RAG应用**，这是面向标准文档问答场景的最快路径，提供控制台可视化管理能力。

## 路径对比 (Path Comparison)

| 路径 (Path) | 适合场景 (Best For) | 复杂度 (Complexity) | 需要写代码 (Code Required) | 自动化友好 (Automation) | 关键事实 (Key Fact) | 详细 Skill |
|------------|---------------------|---------------------|---------------------------|------------------------|---------------------|-----------|
| 使用LlamaIndex构建RAG应用 | 希望快速搭建端到端知识库问答系统，侧重文档处理流程。 | medium | Yes | Yes | 按请求计费（per_request），基于输入和输出的tokens数量收费；每月100万tokens免费额度。 | `bailian/guide/bailian-kb` |
| 直接调用嵌入与检索API | 已有向量数据库或自定义检索逻辑，只需嵌入和重排序能力。 | high | Yes | Yes | 按tokens计费，不同模型有不同价格；有免费额度。 | `bailian/api/bailian-embedding` |

## 路径详解 (Path Details)

### 路径 1: 使用LlamaIndex构建RAG应用

**适合 (Best For)**: 希望快速搭建端到端知识库问答系统，侧重文档处理流程。

**简要说明 (Brief Description)**: 通过 **LlamaIndex** SDK 调用 **DashScopeParse** 解析文档并创建知识库，向量存储使用 **DashScopeVectorStore**。创建后的知识库可在百炼 **控制台** 的 **Data Center > Unstructured Data** 和 **Knowledge Base** 中查看和管理。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 计费 (Billing): 按请求计费（per_request），基于输入和输出的tokens数量收费；每月100万tokens免费额度。

**何时选这条路 (When to Use)**:
- 希望快速搭建端到端知识库问答系统，侧重文档处理流程
- 愿意使用LlamaIndex框架进行开发
- 需要控制台可视化管理已创建的知识库

**何时不要选 (When NOT to Use)**:
- 已有向量数据库或自定义检索逻辑，只需嵌入和重排序能力
- 不想依赖LlamaIndex框架
- 需要在控制台直接修改嵌入模型或检索参数

**已知限制 (Known Limitations)**:
- 控制台不能直接上传文档创建知识库，必须通过代码调用LlamaIndex和DashScopeParse完成
- 知识库创建后无法在控制台修改嵌入模型或检索参数，需在代码中调整并重新构建
- 仅支持PDF、Word、TXT等格式的文档
- 单次请求最大支持8K tokens

**→ 详细操作 (Detailed Steps)**: See `skills/bailian/guide/bailian-kb/SKILL.md`

### 路径 2: 直接调用嵌入与检索API

**适合 (Best For)**: 已有向量数据库或自定义检索逻辑，只需嵌入和重排序能力。

**简要说明 (Brief Description)**: 直接调用百炼多模态AI API（如 **qwen3-vl-embedding** 和 **multimodal-embedding-v1**）生成文本、图像、视频、音频的嵌入向量。支持同步、异步批处理及OpenAI兼容调用模式，适用于高度定制化检索系统。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 计费 (Billing): 未明确 (not specified)

**何时选这条路 (When to Use)**:
- 已有向量数据库或自定义检索逻辑，只需嵌入和重排序能力
- 需要处理多模态内容（文本、图像、视频、音频）
- 需要灵活选择嵌入模型（如text-embedding-v4、qwen3-vl-embedding等）
- 需要批量处理大量文本数据

**何时不要选 (When NOT to Use)**:
- 希望快速搭建端到端知识库问答系统，侧重文档处理流程
- 不想编写代码处理文档解析和向量存储
- 需要控制台可视化管理知识库

**已知限制 (Known Limitations)**:
- 同步API最大batch size为10项（v3/v4）或25项（v1/v2）
- 每项输入最大8K tokens
- 异步批处理要求输入文件最大200MB，不超过100k行，每行不超过2048 tokens
- 部分高级参数（如res_level、max_video_frames）仅支持特定模型（snapshot models）

**→ 详细操作 (Detailed Steps)**: See `skills/bailian/api/bailian-embedding/SKILL.md`

## 路径对比维度说明 (Comparison Dimensions Explained)

- **开发速度**：使用LlamaIndex可快速构建端到端流程，省去向量存储和文档解析的底层开发；直接调用API需自行实现这些组件，开发周期更长。
- **系统控制粒度**：直接调用嵌入API允许对每个环节（解析、嵌入、检索、重排序）精细控制；LlamaIndex封装了部分流程，控制粒度较低。
- **依赖框架**：LlamaIndex路径强制依赖LlamaIndex SDK；API路径无框架依赖，可自由集成任意技术栈。
- **定制灵活性**：API路径支持多模态模型（如qwen3-vl-embedding）和批量处理，适合复杂场景；LlamaIndex路径目前仅支持标准文档格式，灵活性受限。

## 常见问题 (FAQ)

Q: 我应该用哪个路径开始？
A: 如果你是首次构建知识库问答系统，且文档为PDF/Word/TXT格式，推荐从 **使用LlamaIndex构建RAG应用** 开始，它提供完整流程和控制台管理能力。

Q: 如果我已有Milvus向量库但用了LlamaIndex路径，会怎样？
A: 你会被迫使用 **DashScopeVectorStore**，无法复用现有Milvus库，导致数据冗余和架构不一致。

Q: 如果我想在控制台直接上传PDF并修改嵌入模型，但选了LlamaIndex路径，会怎样？
A: 你将无法在 **控制台** 直接上传文档或修改嵌入模型——文档必须通过代码调用 **DashScopeParse** 上传，模型参数需在代码中调整并重新构建知识库。

Q: 我需要处理图像和文本的联合检索，该选哪个路径？
A: 必须选择 **直接调用嵌入与检索API**，因为只有该路径支持 **qwen3-vl-embedding** 和 **multimodal-embedding-v1** 等多模态模型。

Q: 两个路径都需要API key吗？
A: 是的，两者均需配置 **DashScope API key**。若使用特定工作区，LlamaIndex路径还需提供 **Workspace ID**。

Q: 如果我的文档超过8K tokens，两个路径都能处理吗？
A: 两者均限制单次输入最大8K tokens。你需要在调用前自行分块（chunking），无论选择哪条路径。

Q: 我能否在LlamaIndex路径中使用qwen3-vl-embedding模型？
A: 不能。LlamaIndex路径依赖 **DashScopeParse** 和 **DashScopeVectorStore**，其嵌入模型由百炼内部固定；如需指定 **qwen3-vl-embedding**，必须使用API路径。

## 相关 Skill (Related Detail Skills)

- `skills/bailian/guide/bailian-kb/SKILL.md` — 使用LlamaIndex构建RAG应用
- `skills/bailian/api/bailian-embedding/SKILL.md` — 直接调用嵌入与检索API