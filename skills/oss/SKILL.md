---
name: oss
description: |
  Object Storage Service (OSS) provides scalable, secure, and durable cloud storage for objects, buckets, and metadata. It supports rich capabilities including object operations, bucket management, security policies, media processing, vector storage, batch jobs, replication, image processing, metadata indexing, network diagnostics, and more.

  This entry skill routes user queries to the appropriate domain-specific sub-skills based on intent and interaction type:
  - **API/SDK/code/编程** → `api` skills
  - **Console/UI/控制台/操作** → `guide` skills
  - **CLI/command/terminal/命令** → `cli` skills
  - **Errors/problems/FAQ/排查** → `troubleshooting` skills

  Domains include: Storage Bucket Management, Object Operations, Security & Access Control, Media Processing, Vector Storage, Batch Operations, Image Processing, Metadata Management, Replication, Network Connectivity, Logging, Resource QoS, Diagnostics, and more.

  Trigger: oss, 对象存储, object storage, bucket, object, 存储桶, 文件, upload, download, copy, delete, API, SDK, 代码, code, console, 控制台, CLI, 命令, command, troubleshooting, error, 问题, FAQ, media, vector, batch, image, metadata, replication, logging, security, CORS, ACL, policy, retention, lifecycle, encryption, inventory, website, accelerator, overwrite, requester pays, archive, versioning, access point, region, endpoint, network, connectivity, diagnostic, probe, sync, transfer, HLS, RTMP, streaming, DDoS, Anti-DDoS, QoS, resource pool, compliance, WORM, block public access, referer, 防盗链, 自定义域名, CNAME, 日志, 元数据, 向量, 批量作业, 媒体处理, 图片处理, 桶复制, 网络连通性, 故障排查
---

# Object Storage Service Skill

## 我想做什么 (Common User Intents)

- **管理存储对象（上传/下载/复制等） (Manage storage objects (upload, download, copy, etc.))** — Core file operations in OSS → `skills/oss/intent/oss-manage-objects/SKILL.md` (2 alternative paths)
- **配置存储桶安全策略 (Configure bucket-level security policies)** — Set ACLs, block public access, configure Referer → `skills/oss/intent/oss-configure-security/SKILL.md` (3 alternative paths)
- **管理向量数据与索引 (Manage vector data and indexes)** — Create indexes and perform similarity search → `skills/oss/intent/oss-manage-data/SKILL.md` (2 alternative paths)
- **管理服务质量（QoS）配置 (Manage Quality of Service (QoS) settings)** — Configure bandwidth, priority, and requester limits → `skills/oss/intent/oss-manage-settings/SKILL.md` (2 alternative paths)
- **处理媒体文件（如HLS流） (Process media files (e.g., HLS streaming))** — Create live channels and push streams → `skills/oss/intent/oss-process-files/SKILL.md` (2 alternative paths)
- **同步或传输大规模数据集 (Sync or transfer large datasets to/from OSS)** — Efficient bulk data movement with resume support → `skills/oss/intent/oss-sync-datasets/SKILL.md` (2 alternative paths)

## 平台概述

| 能力领域 | 类型 | 子 Skill | 说明 |
|----------|------|----------|------|
| 存储桶管理 (Bucket Management) | api | oss-storage | 创建/删除桶，配置权限、生命周期、加密、日志、CORS、防盗链、静态网站、WORM、传输加速等 |
| 存储桶管理 (Bucket Management) | guide | oss-storage-guide | 在控制台中管理公共访问阻止等桶级设置 |
| 对象操作 (Object Operations) | api | oss-object | 上传、下载、复制、删除、列出对象，管理元数据和符号链接 |
| 接入点管理 (Access Point Management) | api | oss-access | 管理接入点及其访问策略（ARN、VPC绑定等） |
| 元数据管理 (Metadata Management) | api | oss-meta | 启用和查询基于元数据的对象索引与搜索功能 |
| 图片处理 (Image Processing) | api | oss-image | 创建和管理图片样式（resize, crop, watermark 等） |
| 桶复制 (Bucket Replication) | api | oss-replication | 查询跨区域复制（CRR）的进度和位置信息 |
| 批量操作 (Batch Operations) | api | oss-batch | 创建、列出、更新批量作业及其优先级 |
| 媒体处理 (Media Processing) | api | oss-streaming | 创建直播通道、推RTMP流、获取点播播放列表 |
| 媒体处理 (Media Processing) | guide | oss-media | 在控制台创建HLS流等媒体处理操作 |
| 媒体处理 (Media Processing) | troubleshooting | oss-media_processing | 解决推流失败、播放异常等媒体问题 |
| 向量存储 (Vector Storage) | api | oss-vector_storage | 通过API管理向量索引和执行相似性搜索 |
| 向量存储 (Vector Storage) | cli | oss-vector | 使用命令行工具写入、查询、管理向量数据 |
| 日志管理 (Logging) | api | oss-logging | 管理用户自定义日志字段配置 |
| 日志管理 (Logging) | cli | oss-logging-cli | 通过CLI配置存储桶访问日志 |
| 网络安全 (Network Security) | api | oss-security | 配置Anti-DDoS防护和CORS规则 |
| 网络安全 (Network Security) | cli | oss-network_security | 使用CLI启用阻止公共访问等安全设置 |
| 资源池管理 (Resource Pool Management) | api | oss-resource | 管理资源池及其QoS（带宽、优先级）配置 |
| 对象保留策略 (Object Retention) | cli | oss-object-property | 设置对象级合规保留策略（WORM）和自定义属性 |
| 区域与终端节点 (Regions and Endpoints) | cli | oss-regions_and_endpoints | 查询OSS可用区域及对应终端节点 |
| 诊断与排错 (Diagnostics) | troubleshooting | oss-troubleshooting | 解决同步数量超限等常见使用问题 |
| 网络连通性 (Network Connectivity) | cli | oss-network | 测试客户端到OSS端点的网络连通性、延迟和带宽 |

## 意图路由指南

Use the following rules to route user queries to the correct sub-skill:

- **高层用户意图（如：怎么上传文件 / how to deploy model）** → **intent skills** (recommended starting point)
- **API/SDK/代码/编程/call/interface/code/programming** → **api** skills
- **控制台/console/操作/界面/管理台/dashboard/how to/步骤/guide/tutorial** → **guide** skills
- **CLI/command/命令/terminal/命令行/ossutil/flag/option** → **cli** skills
- **问题/error/错误/FAQ/排查/诊断/故障/报错/failure/troubleshoot/why/how to fix** → **troubleshooting** skills

Domain-specific trigger keywords:
- **存储桶管理**: bucket, 桶, ACL, policy, lifecycle, encryption, logging, cors, referer, website, worm, accelerator, overwrite, requester pays, archive, versioning, tags, resource group, block public access, custom domain
- **对象操作**: object, upload, download, copy, delete, list, metadata, symlink, restore, multipart, append, head
- **安全与网络**: security, Anti-DDoS, DDoS防护, access point, VPC, endpoint, public access, block, restrict
- **媒体处理**: media, HLS, RTMP, streaming, live, VOD, playlist, transcode, ingest
- **向量存储**: vector, embedding, index, similarity, ANN, HNSW, FAISS, AI search
- **批量操作**: batch, job, async, operation, priority
- **图片处理**: image, style, resize, crop, watermark, processing
- **元数据管理**: metadata, query, search, index, metadata management
- **桶复制**: replication, CRR, progress, location
- **日志管理**: logging, log fields, access log, audit
- **资源QoS**: QoS, resource pool, bandwidth, throughput, priority, requester
- **诊断排错**: sync limit, over max, 1000000, timeout, connection failed, quota exceeded

## 通用信息

### API 通用信息
- **Base URL**: OSS endpoints are region-specific (e.g., `oss-cn-hangzhou.aliyuncs.com`). Use the correct endpoint for your bucket’s region.
- **Authentication**: Requests require signature (Signature Version 4) using AccessKey ID and Secret.
- **SDK Installation**: Official SDKs available for Python, Java, Go, Node.js, .NET, etc. Install via package managers (e.g., `pip install aliyun-python-sdk-oss2`).
- **Environment Variables**: Set `ALIBABA_CLOUD_ACCESS_KEY_ID` and `ALIBABA_CLOUD_ACCESS_KEY_SECRET` for credential management.

### 控制台通用信息
- **Console URL**: https://oss.console.aliyun.com/
- **Login**: Use your Alibaba Cloud account. Ensure your RAM user has required permissions (e.g., `AliyunOSSFullAccess`).
- **Navigation**: Select region → choose bucket → use left-side menu for features (Permissions, Files, Settings, etc.).

## 常见问题

**Q1: 应该使用 API 还是控制台？**  
A: 使用控制台进行一次性配置或探索性操作；使用 API/SDK 实现自动化、集成或大规模操作。

**Q2: 如何获取 API 密钥？**  
A: 在 Alibaba Cloud 控制台 > AccessKey 页面创建或查看 AccessKey ID/Secret。建议为 RAM 用户分配最小权限。

**Q3: 控制台无法访问存储桶怎么办？**  
A: 检查：(1) 账号是否拥有 `oss:GetBucketAcl` 等权限；(2) 存储桶是否启用了“阻止公共访问”；(3) 是否选择了正确的区域。

**Q4: CLI 工具（如 ossutil）如何配置？**  
A: 运行 `ossutil config` 并输入 Endpoint、AccessKey ID、Secret 和区域。配置文件默认保存在 `~/.ossutilconfig`。

**Q5: 同步大量文件时报“over max sync numbers 1000000”错误？**  
A: 单次同步任务限制为100万对象。拆分任务或使用批量作业（Batch Operations）API 处理超大规模数据迁移。