---
name: oss-manage-data
description: |
  This skill helps users choose the right path to manage vector data and indexes in OSS. It covers 2 alternative approaches: [通过 REST API 管理向量数据, 通过 ossutil CLI 管理向量数据], comparing trade-offs in [开发集成难度, 实时查询性能, 操作灵活性, 学习成本]. Use this skill BEFORE diving into implementation details — it routes you to the appropriate detail skill based on your situation.
  Trigger: manage vector data, manage vector indexes, 向量索引管理, vector index creation, create vector index in OSS, how to perform vector similarity search in OSS, 怎样写入和查询向量数据, Can I manage vector indexes via CLI?, OSS支持哪些向量操作？, vector search OSS, OSS vector operations, 向量相似性搜索, PutVectorIndex, QueryVectors, ossutil vectors-api, put-vector-index, query-vectors, --bucket, --index-name, --dimension, --distance-metric, --vectors, float32 vector, euclidean distance vector, nonFilterableMetadataKeys, topK vector search, dimension limit vector, distanceMetric OSS, build vector index, setup vector storage, configure vector index, 向量数据管理, 怎么创建向量索引, 如何查询向量, can OSS do vector search, vector index CLI, ossutil vector命令, PutVetorIndex, QuerVectors, vecotr search, 向量搜素, get vector search working, 搞定OSS向量功能, 用OSS做向量检索, manage my vectors in OSS, OSS vector怎么用, deploy vector index, 向量索引上线, vactor indexing, vector indexing not working, fix vector indexing, troubleshoot vector index, vector index issue, why is vector indexing failing, vector indexing problem, debug vector indexing, vactor index not working
---

# Object Storage Service 管理向量数据与索引 (Manage vector data and indexes)

> 这是一个**路径选择 skill**：帮你在多种实现方式之间做选择。具体操作请跳转到下方推荐的 detail skill。
> This is a **routing skill**: it helps you pick the right approach. Once you've picked a path, jump to the recommended detail skill for step-by-step instructions.

## 我想做什么 (What You Want to Do)

You want to create, write, query, list, or delete vector indexes and vector data stored in Alibaba Cloud OSS, using either programmatic APIs or command-line tools.

**典型用户问题 (Typical User Questions)**:
- 如何在OSS中创建向量索引？
- How to perform vector similarity search in OSS?

## 决策树 (Decision Tree)

按你的情况选择最合适的路径：

- **如果** 你的应用需要直接调用 `PutVectorIndex` 或 `QueryVectors` API 实现向量写入或实时相似性搜索 → 使用 通过 REST API 管理向量数据 (跳转到 `skills/oss/api/oss-vector/SKILL.md`)
- **如果** 你希望通过终端执行一次性操作（如列出索引、调试查询），且已配置 `ossutil` → 使用 通过 ossutil CLI 管理向量数据 (跳转到 `skills/oss/cli/oss-vector/SKILL.md`)
- **如果** 你需要在 shell 脚本中自动化向量操作但不想编写完整程序 → 使用 通过 ossutil CLI 管理向量数据 (跳转到 `skills/oss/cli/oss-vector/SKILL.md`)
- **否则 (default)** → 使用 通过 REST API 管理向量数据，因为它是构建 AI 应用集成向量搜索功能的标准方式。

## 路径对比 (Path Comparison)

| 路径 (Path) | 适合场景 (Best For) | 复杂度 (Complexity) | 需要写代码 (Code Required) | 自动化友好 (Automation) | 关键事实 (Key Fact) | 详细 Skill |
|------------|---------------------|---------------------|---------------------------|------------------------|---------------------|-----------|
| 通过 REST API 管理向量数据 | 需要在应用中直接调用API进行向量索引创建、写入、查询和删除的开发者。 | high | Yes | Yes | 支持并行调用 ListVectors（通过 segmentCount 和 segmentIndex 参数） | `oss/api/oss-vector` |
| 通过 ossutil CLI 管理向量数据 | 通过命令行执行向量索引和数据的列表、查询、删除等操作的工程师。 | medium | No | Yes | 所有操作必须通过 `ossutil vectors-api` 命令前缀调用 | `oss/cli/oss-vector` |

## 路径详解 (Path Details)

### 路径 1: 通过 REST API 管理向量数据

**适合 (Best For)**: 需要在应用中直接调用API进行向量索引创建、写入、查询和删除的开发者。

**简要说明 (Brief Description)**: OSS 向量存储提供一组 RESTful API，包括 `PutVectorIndex`、`QueryVectors`、`PutVectors` 等，用于管理向量索引和数据。支持基于元数据的相似性搜索，使用 `euclidean` 作为 `distanceMetric`，向量数据类型固定为 `float32`，维度（`dimension`）范围为1–4096。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 授权方式 (Auth method): OSS4-HMAC-SHA256 Credential in Authorization header
- 可用地域 (Regions available): cn-hangzhou

**何时选这条路 (When to Use)**:
- 需要在应用程序中直接集成向量操作（如写入、查询、删除）
- 需要精细控制 HTTP 请求头和授权流程
- 构建自动化脚本或服务端逻辑，不依赖 CLI 工具
- 需要并行调用 ListVectors（通过 segmentCount 和 segmentIndex 参数）

**何时不要选 (When NOT to Use)**:
- 用户希望使用命令行快速执行一次性操作而无需编写代码
- 操作环境无法方便地构造带签名的 HTTP 请求
- 需要交互式调试而无现成 SDK 支持

**已知限制 (Known Limitations)**:
- 向量维度必须在1到4096之间，且写入时必须与索引配置一致
- 单次 PutVectors 请求最多写入500个向量
- GetVectors 单次请求最多查询100个主键
- QueryVectors 的 topK 范围限制为1到30
- metadata 总大小不得超过40 KB，其中可过滤部分不超过2 KB
- 仅支持 float32 数据类型，且不可配置
- 仅支持非可过滤元数据（nonFilterableMetadataKeys）用于索引创建

**→ 详细操作 (Detailed Steps)**: See `skills/oss/api/oss-vector/SKILL.md`

### 路径 2: 通过 ossutil CLI 管理向量数据

**适合 (Best For)**: 通过命令行执行向量索引和数据的列表、查询、删除等操作的工程师。

**简要说明 (Brief Description)**: `ossutil vectors-api` 提供完整的子命令集，如 `put-vector-index`、`query-vectors`，用于管理 OSS 向量数据。命令需指定 `--bucket`、`--index-name`、`--dimension`、`--distance-metric` 等参数，向量数据可通过 `--vectors` 传入 JSON 字符串或 `file://` 文件路径，底层仍使用 `float32` 和 `euclidean` 距离，并依赖 `nonFilterableMetadataKeys` 配置。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 前置条件 (Prerequisites): 已安装 ossutil 工具, 已配置 OSS 访问凭证（AccessKey）

**何时选这条路 (When to Use)**:
- 工程师希望通过终端快速执行向量索引或数据的管理操作
- 需要在 shell 脚本中自动化向量操作而无需编写完整程序
- 调试或验证向量存储功能时偏好命令行交互
- 已有 ossutil 配置且熟悉其使用方式

**何时不要选 (When NOT to Use)**:
- 应用需深度集成向量操作（如实时写入/查询），CLI 调用开销过大
- 运行环境无法安装或调用 ossutil（如受限容器）
- 需要细粒度错误处理或异步调用，CLI 返回码机制有限

**已知限制 (Known Limitations)**:
- 所有操作必须通过 ossutil vectors-api 命令前缀调用
- put-vectors 需要提供 JSON 字符串或 file:// 开头的文件路径
- CLI 参数映射自底层 API，但文档未明确说明是否支持所有 API 功能（如 segmentCount 并行查询）
- 依赖本地环境配置 AccessKey，不适合无状态自动化环境（除非额外配置）

**→ 详细操作 (Detailed Steps)**: See `skills/oss/cli/oss-vector/SKILL.md`

## 路径对比维度说明 (Comparison Dimensions Explained)

- **开发集成难度**：REST API 需要手动构造带签名的 HTTP 请求，适合已有服务端架构；CLI 无需编码，但难以嵌入应用逻辑。
- **实时查询性能**：API 支持直接调用 `QueryVectors` 并控制 `topK`（1–30），延迟更低；CLI 有进程启动开销，不适合高频查询。
- **操作灵活性**：API 支持并行分段查询（`segmentCount`/`segmentIndex`），CLI 是否支持该功能未明确。
- **学习成本**：CLI 对熟悉 `ossutil` 的用户更友好；API 需理解 `distanceMetric`、`nonFilterableMetadataKeys` 等参数语义。

## 常见问题 (FAQ)

Q: 我应该用哪个路径开始？
A: 如果你在开发 AI 应用（如 RAG 系统），默认选 REST API；如果只是调试或运维已有索引，选 ossutil CLI。

Q: 如果我的向量维度是5000，但用了 REST API，会怎样？
A: 会失败，因为 REST API 要求 `dimension` 必须在1到4096之间，超出范围的请求会被拒绝。

Q: 如果我需要在 Kubernetes Job 中自动清理向量索引，但选了 ossutil CLI，会怎样？
A: 你会遇到凭证管理问题，因为 CLI 依赖本地配置的 AccessKey，在无状态容器中难以安全注入，而 REST API 可通过 RAM 角色或临时 Token 更安全地授权。

Q: `QueryVectors` 的 `topK=50` 是否可行？
A: 不可行。无论使用 API 还是 CLI，`topK` 被硬性限制在1到30之间，超过会报错。

Q: 我能否用 CLI 设置可过滤的元数据字段？
A: 不能。两个路径都只支持通过 `nonFilterableMetadataKeys` 配置非可过滤元数据，可过滤元数据目前不被支持。

Q: 如果我用 CLI 执行 `put-vectors` 但向量不是 `float32`，会发生什么？
A: 请求会失败，因为 OSS 向量存储强制要求数据类型为 `float32`，且不可配置。

## 相关 Skill (Related Detail Skills)

- `skills/oss/api/oss-vector/SKILL.md` — 通过 REST API 管理向量数据
- `skills/oss/cli/oss-vector/SKILL.md` — 通过 ossutil CLI 管理向量数据