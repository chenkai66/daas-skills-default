---
name: oss-sync-datasets
description: |
  This skill helps users choose the right path to Sync or transfer large datasets to/from OSS. It covers 2 alternative approaches: [通过 REST API 实现自定义同步逻辑, 通过 ossutil CLI 同步文件], comparing trade-offs in [最大处理规模, 开发成本, 传输效率, 容错能力]. Use this skill BEFORE diving into implementation details — it routes you to the appropriate detail skill based on your situation.
  Trigger: sync large dataset, transfer big data to OSS, 同步大量文件到OSS, download large files with resume, ossutil同步限制, sync between OSS buckets, 大规模数据同步, how to sync OSS, OSS断点续传, 批量上传OSS, 高效同步OSS, ossutil sync command, 自定义同步逻辑, REST API sync OSS, AppendObject, CompleteMultipartUpload, CopyObject, DeleteMultipleObjects, GetObject, HeadObject, ListObjectsV2, UploadPartCopy, sync 命令, transfer millions of files, incremental sync OSS, resume failed upload, OSS CLI vs API, 多文件同步OSS, OSS数据迁移, 大文件分片上传, move huge datasets to OSS, 批量同步OSS, 怎么同步大量数据到OSS, 如何用ossutil同步, can I transfer TBs to OSS, oss sync有上限吗, ListObjects, PutObject, ossutil cp, tranfer large files, 同步失败重试, 搞定OSS大批量传输, 弄好OSS数据同步, sync 我的数据到OSS, 用CLI同步OSS, OSS 大数据迁移怎么做, ossutil 同步大量文件报错, resumable upload OSS, transfer big data with OSS, 同步超时怎么办, oss sync 太慢, migrate petabytes to OSS, 用API自己写同步工具, 自己写同步工具靠谱吗, API同步工具, 自研同步工具, 用API同步数据, 自己开发同步工具, API写同步工具, 自定义API同步, 可靠API同步, 自己实现同步工具
---

# Object Storage Service 同步或传输大规模数据集 (Sync or transfer large datasets to/from OSS)

> 这是一个**路径选择 skill**：帮你在多种实现方式之间做选择。具体操作请跳转到下方推荐的 detail skill。  
> This is a **routing skill**: it helps you pick the right approach. Once you've picked a path, jump to the recommended detail skill for step-by-step instructions.

## 我想做什么 (What You Want to Do)

你希望将本地或另一个存储位置的大规模数据集（可能包含成千上万甚至百万级文件）高效、可靠地同步或传输到阿里云 OSS，或在 OSS 存储桶之间进行数据复制，并需要考虑断点续传、增量同步、容错等能力。

**典型用户问题 (Typical User Questions)**:
- 如何高效同步大量文件到OSS？
- How to download large files with resume capability?
- ossutil同步有数量限制吗？
- Can I sync between two OSS buckets?

## 决策树 (Decision Tree)

按你的情况选择最合适的路径：

- **如果** 数据集包含超过100万个对象 **或** 需要自定义增量同步逻辑（如基于元数据过滤、条件复制） → 使用 **使用 REST API 构建自定义同步逻辑** (跳转到 `skills/oss/api/oss-object/SKILL.md`)
- **如果** 数据量适中（<100万文件）且希望快速完成同步任务，无需复杂逻辑 → 使用 **使用 ossutil CLI 的 sync 命令同步文件** (跳转到 `skills/oss/api/oss-object/SKILL.md`)
- **否则 (default)** → 使用 **ossutil CLI 的 sync 命令**，因其开箱即用、支持断点续传，适合大多数常规同步场景。

## 路径对比 (Path Comparison)

| 路径 (Path) | 适合场景 (Best For) | 复杂度 (Complexity) | 需要写代码 (Code Required) | 自动化友好 (Automation) | 关键事实 (Key Fact) | 详细 Skill |
|------------|---------------------|---------------------|---------------------------|------------------------|---------------------|-----------|
| 使用 REST API 构建自定义同步逻辑 | 需要完全控制同步逻辑（如增量同步、过滤规则）并处理超大规模数据的开发者。 | high | Yes | Yes | 需手动实现分片上传完整流程（Initiate、UploadPart、CompleteMultipartUpload） | `oss/api/oss-object` |
| 使用 ossutil CLI 的 sync 命令同步文件 | 使用内置sync命令快速同步本地与OSS或OSS间数据的用户，支持断点续传。 | medium | No | Yes | 内置 sync 命令支持断点续传，但无法实现高度定制化逻辑 | `oss/api/oss-object` |

## 路径详解 (Path Details)

### 路径 1: 使用 REST API 构建自定义同步逻辑

**适合 (Best For)**: 需要完全控制同步逻辑（如增量同步、过滤规则）并处理超大规模数据的开发者。

**简要说明 (Brief Description)**: OSS REST API 提供底层 HTTP 接口，允许开发者直接调用如 `ListObjectsV2` 列出对象、`HeadObject` 检查元数据、`CopyObject` 或 `UploadPartCopy` 实现跨桶复制，并通过 `AppendObject` 或 `CompleteMultipartUpload` 管理大文件上传。所有同步逻辑（如增量判断、并发控制）需自行编码实现。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 认证方式 (Auth): Signature-based Authorization Header using AccessKey credentials (`Authorization: OSS <AccessKeyId>:<Signature>`)
- 支持区域 (Regions): cn-hangzhou, cn-shanghai, cn-beijing
- 先决条件 (Prerequisites): AccessKey credentials for authentication, Region-specific endpoint configuration

**何时选这条路 (When to Use)**:
- 需要完全控制同步逻辑（如自定义增量同步策略）
- 处理超大规模数据集需精细控制分片上传和并发
- 需要与非标准工作流集成（如特定元数据过滤或条件复制）

**何时不要选 (When NOT to Use)**:
- 仅需简单同步本地与 OSS 数据（应使用 ossutil CLI）
- 缺乏开发资源实现复杂同步逻辑
- 需要开箱即用的断点续传功能

**已知限制 (Known Limitations)**:
- 所有 API 调用必须手动构造符合 HTTP/1.1 标准的 GMT 格式 Date 头
- 需要开发者自行处理分片上传的完整流程（包括 Initiate、UploadPart、CompleteMultipartUpload）
- 批量删除对象时必须提供 Content-MD5 和 Content-Length 头部
- 不提供内置的断点续传机制，需自行实现

**→ 详细操作 (Detailed Steps)**: See `skills/oss/api/oss-object/SKILL.md`

### 路径 2: 使用 ossutil CLI 的 sync 命令同步文件

**适合 (Best For)**: 使用内置sync命令快速同步本地与OSS或OSS间数据的用户，支持断点续传。

**简要说明 (Brief Description)**: ossutil CLI 是阿里云官方命令行工具，提供 `sync 命令` 用于双向同步本地目录与 OSS Bucket，或两个 OSS Bucket 之间的数据。该命令自动跳过已存在且未修改的文件，并支持断点续传，避免因网络中断导致全量重传。

**关键事实 (Key Facts)** — pulled from fact_card.facts:  
*(No non-null facts provided — omitting unspecified fields)*

**何时选这条路 (When to Use)**:
- 需要快速同步本地与 OSS 或 OSS 间数据
- 希望使用内置 sync 命令简化操作
- 需要断点续传功能而无需自行实现

**何时不要选 (When NOT to Use)**:
- 需要完全控制同步逻辑（如自定义增量同步策略）
- 处理超大规模数据集需精细控制分片上传和并发
- 需要与非标准工作流集成（如特定元数据过滤或条件复制）

**已知限制 (Known Limitations)**:
- 文档未明确说明 ossutil CLI 的具体参数和功能细节
- 无法实现高度定制化的同步逻辑（如复杂过滤规则）
- 依赖 CLI 工具安装和配置，可能受限于执行环境

**→ 详细操作 (Detailed Steps)**: See `skills/oss/api/oss-object/SKILL.md`

## 路径对比维度说明 (Comparison Dimensions Explained)

- **最大处理规模**: 指单次同步任务可处理的对象数量或数据总量。REST API 无硬性上限，适合百万级以上；ossutil 未明确限制，但实践中受内存和 CLI 性能影响。
- **开发成本**: REST API 需编写完整同步逻辑（含错误重试、分片管理），成本高；ossutil 仅需一条命令，成本低。
- **传输效率**: REST API 可通过并发控制和分片优化吞吐；ossutil 效率固定，依赖工具内部实现。
- **容错能力**: ossutil 内置断点续传；REST API 需自行实现续传逻辑（如记录 `uploadId` 和已上传 `partNumber`）。

## 常见问题 (FAQ)

Q: 我应该用哪个路径开始？  
A: 如果你只是想把本地文件夹同步到 OSS 或在两个 Bucket 间复制数据，且文件数少于100万，优先用 **ossutil CLI 的 sync 命令**。只有当你需要自定义逻辑（如只同步特定标签的文件）或处理超大规模数据时，才选 REST API。

Q: 如果我的数据集有200万个文件，但用了 ossutil CLI，会怎样？  
A: ossutil 可能因内存不足或性能下降导致同步失败或极慢，且无法灵活跳过已处理文件。此时应改用 REST API，通过 `ListObjectsV2` 分页遍历并精细控制并发。

Q: 如果我需要断点续传但选择了 REST API 路径，会怎样？  
A: 你必须自行实现续传机制：记录每个大文件的 `uploadId` 和已成功上传的 `partNumber`，并在失败后调用 `ListParts` 恢复状态。否则中断后需重新上传整个文件。

Q: ossutil 的 sync 命令能同步两个不同区域的 OSS Bucket 吗？  
A: 可以，但需确保配置了正确的源和目标 Endpoint。不过若需跨区域高速复制，建议结合 `CopyObject` 或 `UploadPartCopy`（通过 REST API）以利用 OSS 内网带宽。

Q: 使用 REST API 时忘记设置 GMT 格式的 Date 头会怎样？  
A: OSS 会返回 `403 Forbidden` 错误，因为签名验证失败。所有请求必须包含符合 RFC 1123 的 Date 头（如 `Date: Tue, 10 Sep 2024 08:00:00 GMT`）。

Q: 我能否用 ossutil 实现“只同步今天修改的文件”？  
A: 不能。ossutil 的 `sync` 命令仅基于文件大小和最后修改时间做基础比对，不支持自定义过滤规则（如按标签、前缀或元数据）。这类需求必须用 REST API 调用 `ListObjectsV2` + `HeadObject` 自行判断。

Q: 如果我需要批量删除对象但选择了 REST API 路径，会怎样？  
A: 你必须手动提供 `Content-MD5` 和 `Content-Length` 请求头，否则删除请求会被拒绝。这是 REST API 的强制要求。

Q: 如果我希望快速同步但选择了 REST API 路径，会怎样？  
A: 你会承担较高的开发成本：需自行实现分片上传全流程（Initiate、UploadPart、CompleteMultipartUpload）、错误重试、并发控制等，而 ossutil CLI 已内置这些能力。

## 相关 Skill (Related Detail Skills)

- `skills/oss/api/oss-object/SKILL.md` — 使用 REST API 构建自定义同步逻辑
- `skills/oss/api/oss-object/SKILL.md` — 使用 ossutil CLI 的 sync 命令同步文件