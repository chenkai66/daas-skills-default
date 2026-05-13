---
name: bailian-kb
description: |
  本指南介绍如何在百炼控制台中通过文档创建知识库，支持使用 LlamaIndex 构建 RAG（检索增强生成）应用。涵盖从文档上传、知识库构建到向量检索的完整控制台操作流程。
  Trigger: 控制台,console,操作,界面,管理台,dashboard,页面,用户指南,知识库,RAG,LlamaIndex,文档问答,向量检索,embeddings,Unstructured Data,Knowledge Base,DashScopeParse,Workspace ID,API key,Query engine
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [构建基于知识库的问答系统](../../intent/bailian-build-system/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# 百炼 嵌入与检索 (Embedding and Retrieval) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 从文档创建知识库 (Create Knowledge Base from Documents) | Console > Data Center > Unstructured Data | - 已配置 API key<br>- 已设置 Workspace ID（如适用）<br>- 已通过代码完成文档上传与解析 | 使用 LlamaIndex 和 DashScope 服务构建 RAG 应用的知识库 |

## 操作步骤

### 从文档创建知识库 (Create Knowledge Base from Documents)

**Navigation**: Console > Data Center > Unstructured Data

**Prerequisites**:
- 已获取并配置 DashScope API key
- 已将 API key 设置为环境变量
- 如使用特定工作区，已获取 Workspace ID
- 已通过 SDK 完成文档解析与知识库创建（控制台仅用于查看和管理）

**Steps**:

1. 登录百炼控制台后，进入 **Data Center** 页面  
   - Element: **Unstructured Data** (link) — 位于顶部导航面板  
   - Notes: 此页面展示通过代码（如 LlamaIndex + DashScopeParse）上传并解析的非结构化文档

2. 查看已创建的知识库索引  
   - Element: **Knowledge Base** (link) — 位于顶部导航面板  
   - Notes: 点击后进入知识库管理页面，可查看索引状态、文档数量及检索配置

3. 在 **Knowledge Base** 页面中，确认知识库条目已成功创建  
   - Element: **Knowledge Base** (table_row) — 位于主内容区域表格中  
   - Notes: 若未显示，请确保已在本地代码中调用 `DashScopeVectorStore` 并完成文档嵌入

**Form Fields**:  
无（本操作主要依赖 SDK 创建，控制台仅提供查看功能）

## 常见问题

Q: 控制台能否直接上传文档创建知识库？  
A: 当前版本需通过 LlamaIndex SDK 调用 DashScopeParse 解析文档并创建知识库，控制台仅用于查看和管理已创建的知识库。

Q: 为什么在 Unstructured Data 页面看不到我的文档？  
A: 请确认是否已通过代码正确调用文档解析接口，并确保使用的 API key 和 Workspace ID 与控制台登录账号一致。

Q: 知识库创建后能否在控制台修改嵌入模型或检索参数？  
A: 目前不支持在控制台直接修改；相关配置需在代码中调整并重新构建知识库。

Q: 需要什么权限才能查看知识库？  
A: 需拥有对应阿里云账号的百炼服务访问权限，且 API key 所属账号与控制台登录账号一致。

Q: 文档解析失败如何排查？  
A: 请检查本地代码中的错误日志，确认文档格式（支持 PDF、Word、TXT 等）、API key 有效性及网络连通性。

## 计费说明

### 计费模式
按请求计费（per_request），基于输入和输出的 tokens 数量收费。

### 价格参考

| 计费层级 | 输入价格 | 输出价格 |
|----------|----------|----------|
| default | 0.002 元/千tokens | 0.004 元/千tokens |

### 免费额度
每月 100 万 tokens 免费。

### 计费注意事项
- 异步任务在完成后计费
- 长时间运行的操作最低按 1 小时计费
- 单次请求最大支持 8K tokens