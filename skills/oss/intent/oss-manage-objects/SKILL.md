---
name: oss-manage-objects
description: |
  This skill helps users choose the right path to Manage storage objects (upload, download, copy, etc.). It covers 2 alternative approaches: [通过 REST API 管理对象, 通过 ossutil CLI 管理对象], comparing trade-offs in [编程灵活性, 学习曲线, 批量处理效率, 自动化支持]. Use this skill BEFORE diving into implementation details — it routes you to the appropriate detail skill based on your situation.
  Trigger: manage objects, upload to OSS, download from OSS, copy OSS objects, delete OSS files, restore archived object, list bucket contents, resumable upload, 分片上传, 归档恢复, 批量删除, 列出文件, ossutil upload, ossutil download, REST API upload, Authorization: OSS <AccessKeyId>:<Signature>, x-oss-copy-source, Content-MD5, AppendObject, multipart upload, x-oss-storage-class, HeadObject, Range, CLI, how to upload file to OSS, 怎么上传文件到OSS, oss copy between buckets, can I resume upload, deply oss object, modle storage, move files in OSS, sync OSS buckets, recover cold storage, 如何下载OSS文件, OSS上传怎么弄, 可以跨bucket复制吗, oss cp command, ossutil copy, PutObject, GetObject, DeleteObjects, InitiateMultipartUpload, uplaod to oss, downlod oss, coppy oss object, delte oss files, restor archived file, 搞定OSS上传, 弄好文件下载, make OSS work, get files from OSS, upload 我的文件到OSS, 用CLI管理OSS, OSS or S3, transfer to OSS, batch del OSS, resume broken upload, multipart upload OSS, OSS 分片上传怎么做, 怎么恢复归档数据, list OSS objects, ossutil delete, OSS支持断点续传, CLI工具操作OSS, OSS对象存储怎么玩, 断点续传 OSS, 怎么操作OSS对象, OSS对象存储, 使用CLI操作OSS, OSS 断点续传
---

# Object Storage Service 管理存储对象（上传/下载/复制等） (Manage storage objects (upload, download, copy, etc.))

> 这是一个**路径选择 skill**：帮你在多种实现方式之间做选择。具体操作请跳转到下方推荐的 detail skill。
> This is a **routing skill**: it helps you pick the right approach. Once you've picked a path, jump to the recommended detail skill for step-by-step instructions.

## 我想做什么 (What You Want to Do)

You want to perform operations on objects stored in Alibaba Cloud OSS—such as uploading, downloading, copying, deleting, listing, or restoring archived objects—and need to decide whether to use programmatic REST APIs or the command-line tool `ossutil`.

**典型用户问题 (Typical User Questions)**:
- 如何上传文件到OSS？
- How to download objects from OSS?
- 怎样批量删除OSS中的文件？
- Can I copy objects between buckets?

## 决策树 (Decision Tree)

按你的情况选择最合适的路径：

- **如果** 你需要在应用程序中实现条件性操作（如基于 `If-Modified-Since` 或 `ETag` 的请求）、分片上传（`multipart upload`）或追加写（`AppendObject`） → 使用 通过 REST API 管理对象 (跳转到 `skills/oss/api/oss-object/SKILL.md`)
- **如果** 你希望通过命令行执行一次性批量任务（如上传整个目录、批量删除）且不希望编写代码 → 使用 通过 ossutil CLI 管理对象 (跳转到 `skills/oss/api/oss-object/SKILL.md`)
- **如果** 你需要设置自定义请求头（如 `Range` 下载部分对象、`x-oss-storage-class` 指定存储类型）或使用 `x-oss-copy-source` 进行跨桶复制 → 使用 通过 REST API 管理对象 (跳转到 `skills/oss/api/oss-object/SKILL.md`)
- **否则 (default)** → 使用 通过 ossutil CLI 管理对象，适合大多数 DevOps 或系统管理员的日常批量维护任务。

## 路径对比 (Path Comparison)

| 路径 (Path) | 适合场景 (Best For) | 复杂度 (Complexity) | 需要写代码 (Code Required) | 自动化友好 (Automation) | 关键事实 (Key Fact) | 详细 Skill |
|------------|---------------------|---------------------|---------------------------|------------------------|---------------------|-----------|
| 通过 REST API 管理对象 | 需要在应用程序中精细控制上传、下载、复制、元数据等操作的开发者。 | medium | Yes | Yes | 所有非匿名请求必须包含 `Authorization: OSS <AccessKeyId>:<Signature>` 签名头 | `oss/api/oss-object` |
| 通过 ossutil CLI 管理对象 | 通过命令行执行批量对象操作（如上传、下载、复制、删除）的系统管理员或 DevOps 工程师。 | low | No | Yes | 无需编码，但无法使用 `HeadObject` 或 `Range` 等细粒度控制功能 | `oss/api/oss-object` |

## 路径详解 (Path Details)

### 路径 1: 通过 REST API 管理对象

**适合 (Best For)**: 需要在应用程序中精细控制上传、下载、复制、元数据等操作的开发者。

**简要说明 (Brief Description)**: OSS REST API 是一组基于 HTTP/1.1 的同步接口，支持 `AppendObject`、`CompleteMultipartUpload`、`CopyObject`、`RestoreObject` 和 `ListObjectsV2` 等操作。请求需发送至区域特定端点（如 `cn-hangzhou`），并使用签名认证。关键操作如复制依赖 `x-oss-copy-source` 请求头，而分片上传需调用 `UploadPartCopy` 和 `CompleteMultipartUpload`。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 计费 (Billing): 未明确
- 冷启动 (Cold start): 未明确
- 支持运行时 (Runtimes): 未明确
- 自定义 Docker (Custom Docker): 未明确
- 自动伸缩 (Auto-scaling): 未明确

**何时选这条路 (When to Use)**:
- 需要在应用程序中精细控制上传、下载、复制、元数据等操作
- 需要实现条件性操作（如基于 ETag 或修改时间的 If-Match/If-Modified-Since）
- 需要处理分片上传（multipart upload）或追加写（appendable object）场景
- 需要直接集成到无 SDK 环境或自定义 HTTP 客户端

**何时不要选 (When NOT to Use)**:
- 仅需执行简单批量操作（如一次性上传多个文件）而无需编程
- 用户不熟悉 HTTP 签名计算和 GMT 时间格式要求
- 希望避免手动构造 XML 请求体（如 DeleteMultipleObjects）

**已知限制 (Known Limitations)**:
- 所有非匿名请求必须使用签名认证，增加了实现复杂度
- DATE 请求头必须严格符合 HTTP/1.1 规定的三种 GMT 格式之一
- DeleteMultipleObjects 操作必须提供 Content-MD5 和 Content-Length 头部
- 不支持直接通过 API 设置自定义域证书（需额外 PutCname 配置）

**→ 详细操作 (Detailed Steps)**: See `skills/oss/api/oss-object/SKILL.md`

### 路径 2: 通过 ossutil CLI 管理对象

**适合 (Best For)**: 通过命令行执行批量对象操作（如上传、下载、复制、删除）的系统管理员或 DevOps 工程师。

**简要说明 (Brief Description)**: `ossutil` 是一个命令行工具（CLI），用于执行 OSS 对象的批量操作，无需编写代码。它适合脚本化日常任务，但不支持 REST API 提供的细粒度功能，如 `HeadObject` 元数据查询、`Range` 范围下载或基于 `x-oss-storage-class` 的存储类型指定。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
*(No non-null facts provided in fact_card)*

**何时选这条路 (When to Use)**:
- 通过命令行执行批量对象操作（如上传、下载、复制、删除）
- 系统管理员或 DevOps 工程师需要脚本化或自动化日常维护任务
- 用户希望避免编写和维护 code

**何时不要选 (When NOT to Use)**:
- 需要精细控制对象操作（如设置缓存控制、内容处置、条件请求）
- 应用场景要求与应用程序深度集成（而非独立 CLI 调用）
- 操作涉及复杂元数据查询或符号链接管理

**已知限制 (Known Limitations)**:
- 文档未提供 ossutil 具体命令示例或参数说明
- 无法实现 REST API 支持的细粒度控制（如条件复制、范围下载）
- 不适用于需要嵌入应用程序逻辑的场景

**→ 详细操作 (Detailed Steps)**: See `skills/oss/api/oss-object/SKILL.md`

## 路径对比维度说明 (Comparison Dimensions Explained)

- **编程灵活性**: REST API 允许设置 `Range`、`If-Modified-Since`、`x-oss-storage-class` 等头部，实现条件请求和部分下载；CLI 无法做到。
- **学习曲线**: CLI 更低，只需掌握命令语法；REST API 要求理解 HTTP 签名（如 `Authorization: OSS <AccessKeyId>:<Signature>`）、GMT 时间格式和 XML 构造。
- **批量处理效率**: CLI 专为批量设计（如递归上传目录），而 REST API 需自行实现并发逻辑。
- **自动化支持**: 两者都支持自动化，但 REST API 更适合嵌入应用流程，CLI 更适合 shell 脚本。

## 常见问题 (FAQ)

Q: 我应该用哪个路径开始？  
A: 如果你是开发者且需要程序控制（如分片上传、条件下载），选 REST API；如果是运维人员执行一次性批量任务（如迁移文件），选 ossutil CLI。

Q: 如果我需要恢复归档存储的对象但用了 ossutil CLI，会怎样？  
A: 虽然 `ossutil` 可能支持基础恢复，但无法指定 `x-oss-storage-class` 或设置恢复天数等参数——这些需通过 REST API 的 `RestoreObject` 请求精确控制。

Q: 如果我想用 `Range` 头部下载大文件的一部分，但选了 ossutil CLI，会怎样？  
A: 你会无法实现部分下载，因为 CLI 不支持设置 `Range` 请求头，而 REST API 的 `GetObject` 明确支持该功能。

Q: 如果我需要批量删除上千个对象，但坚持用 REST API 手动构造请求，会遇到什么问题？  
A: 你必须手动计算 `Content-MD5` 并构造 XML 请求体，且必须提供 `Content-Length`，容易出错；而 CLI 可一键完成。

Q: 我能否在 REST API 中不使用 `Authorization: OSS <AccessKeyId>:<Signature>`？  
A: 不能——所有非匿名请求都必须包含此签名头，这是 OSS REST API 的强制认证机制。

Q: ossutil CLI 能否用于跨区域复制对象？  
A: 可以执行复制，但无法像 REST API 那样通过 `x-oss-copy-source` 精确控制源对象版本、元数据或条件复制逻辑。

## 相关 Skill (Related Detail Skills)

- `skills/oss/api/oss-object/SKILL.md` — 通过 REST API 管理对象
- `skills/oss/api/oss-object/SKILL.md` — 通过 ossutil CLI 管理对象