---
name: bailian-text
description: |
  百炼文本生成 API 技能包，涵盖 Qwen 系列大模型的文本生成、对话、流式输出、深度思考、结构化输出、多模态输入、工具调用、网络搜索、加密推理等核心能力。支持 OpenAI 兼容接口和 DashScope 原生 API，适用于内容创作、代码生成、智能客服、数据分析等场景。
  Trigger: API, Anthropic, DashScope, DeepSeek, GLM, Kimi, LLM, MCP, MiniMax, OpenAI compatible, Qwen, SDK, chat, code, completion, generate text, programming, qwen, qwen-flash, qwen-max, qwen-plus, qwen-turbo, qwen3, streaming, structured output, text generation, web提取, web搜索, 上下文缓存, 代码, 代码解释器, 内容生成, 加密推理, 多轮对话, 大模型, 对话, 工具调用, 接口, 数学计算, 文本创作, 文本生成, 流式输出, 深度思考, 知识检索, 结构化输出, 编程, 角色扮演, 调用, 长上下文, 长文本
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是以下路径选择 skill 的一种实现路径。如果你不确定该用哪条路径，先查看对应的 routing skill：

> - [将模型集成到应用或开发工具中](../../intent/bailian-integrate-apps/SKILL.md)
> - [管理API密钥与认证](../../intent/bailian-manage-authentication/SKILL.md)


# 百炼 文本生成 (Text Generation)

## 能力概述

| 子能力 | 模型 | 调用模式 | 说明 |
|--------|------|----------|------|
| 生成文本 (Generate Text) | qwen-plus, qwen-vl-plus, qwen-vl-max 等 100+ 个 | OpenAI 兼容 | 使用通用大语言模型生成文本内容 |
| 带思考模式的文本生成 (Generate Text with Thinking) | deepseek-v3.2, glm-5.1, kimi/kimi-k2.5 等 20+ 个 | OpenAI 兼容（流式） | 使用支持思考/推理模式的大语言模型生成更高质量的文本 |
| 多模态输入响应生成 (Generate Response with Multimodal Input) | kimi-k2.5, kimi-k2-thinking, Moonshot-Kimi-K2-Instruct | OpenAI 兼容（流式） | 基于文本和图像等多模态输入生成响应 |
| 与Qwen模型对话 (Chat with Qwen Model) | qwen-plus, qwen-omni-turbo, qwen-long 等 60+ 个 | OpenAI 兼容（流式） | 使用OpenAI兼容的Chat API与Qwen系列模型进行对话 |
| 生成响应 (Generate Response) | qwen3-max, qwen3.6-plus, qwen3-coder-plus 等 15+ 个 | OpenAI 兼容（流式） | 使用最新Qwen模型生成响应内容 |
| 生成深度研究报告 (Generate Deep Research Report) | qwen-deep-research | 流式 | 使用专门的深度研究模型生成详细的研究报告 |
| 在子工作区中调用模型 (Call Model in Sub Workspace) | qwen-plus | OpenAI 兼容（流式） | 在特定子工作区环境中调用模型 |
| 配置实时会话 (Configure Real-time Session) | qwen3.5-omni-realtime, qwen3-omni-flash-realtime, qwen-omni-turbo-realtime | WebSocket | 配置Qwen-Omni-Realtime API的客户端事件和会话参数 |
| 文本补全 (Text Completion) | qwen2.5-coder-7b-instruct, qwen-coder-turbo 等 6 个 | OpenAI 兼容 | 基于已有文本前缀生成后续内容，适用于代码补全等场景。 |
| 生成结构化 JSON (Generate Structured JSON) | qwen-max, qwen-plus, qwen-flash 等 30+ 个 | OpenAI 兼容 | 按指定 Schema 输出结构化的 JSON 数据。 |
| 启用深度思考模式 (Enable Deep Thinking Mode) | qwen-plus-2025-07-28, qwen-flash 等 40+ 个 | OpenAI 兼容（流式） | 激活模型的推理链能力，提升复杂问题解答质量。 |
| 多轮对话 (Multi-turn Conversation) | qwen-plus, qwen-max, qwen3-vl-plus | 同步 / OpenAI 兼容（流式） | 维护上下文状态，支持连续多轮交互对话。 |
| 文本续写 (Text Continuation) | qwen-max, qwen-plus, qwen-flash | OpenAI 兼容 | 在部分模式下继续生成文本，适用于长文本分段处理。 |
| 流式文本生成 (Streaming Text Generation) | qwen-plus | OpenAI 兼容（流式） | 以流式方式逐步返回生成结果，降低延迟感知。 |
| 迁移 Anthropic 应用 (Migrate Anthropic App) | qwen3-max, qwen3.6-plus, qwen3.5-plus 等 30+ 个 | OpenAI 兼容（流式） | 将 Anthropic API 调用迁移到兼容的百炼模型接口。 |
| 批量聊天 (Batch Chat) | qwen-plus | 同步 | 通过批量 API 处理多个对话请求，提升吞吐效率。 |
| 调用 Qwen 模型 (Call Qwen Model) | qwen-plus | OpenAI 兼容 | 首次调用 Qwen 系列大模型的入门指南。 |
| 上下文缓存 (Context Cache) | qwen3-max, qwen3.5-plus, deepseek-v3.2 等 15+ 个 | 同步 | 缓存输入前缀以提高效率 |
| 深度研究 (Deep Research) | qwen-deep-research, qwen-deep-research-2025-12-15 | 流式 | 执行深度研究任务 |
| 长文档处理 (Long Context) | qwen-long, qwen-long-2025-01-25 | OpenAI 兼容（流式） | 处理超长上下文文档 |
| 数学计算 (Mathematical Capabilities) | qwen-math-plus, qwen-math-turbo, qwen2.5-math-72b-instruct | OpenAI 兼容 | 解决数学问题 |
| 角色扮演 (Role-playing) | qwen-plus-character, qwen-flash-character 等 4 个 | OpenAI 兼容 | 创建角色扮演对话 |
| 流式输出 (Streaming Output) | qwen-plus, qwen3-vl-plus, qwen3-235b-a22b-thinking-2507 | OpenAI 兼容（流式） | 以流式方式生成文本 |
| 工具调用 (Tool Calling) | qwen-plus, qwen-max, qwen-turbo | 同步 | 调用外部工具 |
| 网页提取 (Web Extractor) | qwen3-max, qwen3.6-plus, qwen3.5-plus 等 12 个 | OpenAI 兼容（流式） | 从网页提取信息 |
| 网络搜索 (Web Search) | qwen-plus, qwen3-max, qwen3.5-plus 等 30+ 个 | 同步 | 启用网络搜索功能 |
| 加密推理 (Encrypted Inference) | qwen-plus, qwen-max | 同步 | 使用加密访问模型推理功能 |

## 模型选择指南

### 生成文本 (Generate Text)

| 模型 ID | 调用模式 |
|---------|----------|
| qwen-plus | OpenAI 兼容 |
| qwen-vl-plus | OpenAI 兼容 |
| qwen-vl-max | OpenAI 兼容 |
| qwen-max | OpenAI 兼容 |
| qwen-turbo | OpenAI 兼容 |
| qwen3-max | OpenAI 兼容 |
| qwen3.6-plus | OpenAI 兼容 |
| qwen3.5-plus | OpenAI 兼容 |
| qwen3.5-flash | OpenAI 兼容 |
| qwen-coder-plus | OpenAI 兼容 |
| qwen-coder-flash | OpenAI 兼容 |
| qwen-long | OpenAI 兼容 |
| qwen-math-plus | OpenAI 兼容 |
| qwen-math-turbo | OpenAI 兼容 |
| qwq-32b | OpenAI 兼容 |
| qwen2.5-14b-instruct-1m | OpenAI 兼容 |
| qwen2.5-7b-instruct-1m | OpenAI 兼容 |
| qwen2.5-72b-instruct | OpenAI 兼容 |
| qwen2.5-32b-instruct | OpenAI 兼容 |
| qwen2.5-14b-instruct | OpenAI 兼容 |
| qwen2.5-7b-instruct | OpenAI 兼容 |
| qwen2.5-math-72b-instruct | OpenAI 兼容 |
| qwen2.5-math-7b-instruct | OpenAI 兼容 |
| qwen2.5-math-1.5b-instruct | OpenAI 兼容 |
| qwen2.5-coder-32b-instruct | OpenAI 兼容 |
| qwen2.5-coder-14b-instruct | OpenAI 兼容 |
| qwen2.5-coder-7b-instruct | OpenAI 兼容 |
| qwen2.5-coder-3b-instruct | OpenAI 兼容 |
| qwen2.5-coder-1.5b-instruct | OpenAI 兼容 |
| qwen2.5-coder-0.5b-instruct | OpenAI 兼容 |
| qwen2-72b-instruct | OpenAI 兼容 |
| qwen2-7b-instruct | OpenAI 兼容 |
| qwen2-1.5b-instruct | OpenAI 兼容 |
| qwen2-0.5b-instruct | OpenAI 兼容 |
| qwen1.5-110b-chat | OpenAI 兼容 |
| qwen1.5-72b-chat | OpenAI 兼容 |
| qwen1.5-32b-chat | OpenAI 兼容 |
| qwen1.5-14b-chat | OpenAI 兼容 |
| qwen1.5-7b-chat | OpenAI 兼容 |
| qwen1.5-1.8b-chat | OpenAI 兼容 |
| qwen1.5-0.5b-chat | OpenAI 兼容 |
| codeqwen1.5-7b-chat | OpenAI 兼容 |
| qwen-plus-us | OpenAI 兼容 |
| qwen-plus-2025-12-01-us+ | OpenAI 兼容 |
| qwen-flash-us | OpenAI 兼容 |
| qwen-flash-2025-07-28-us | OpenAI 兼容 |
| qwen2.5-0.5b-instruct | OpenAI 兼容 |
| qwen2.5-1.5b-instruct | OpenAI 兼容 |
| qwen2.5-3b-instruct | OpenAI 兼容 |
| qwen3-coder-flash-2025-07-28 | OpenAI 兼容 |
| qwen3-coder-plus-2025-07-22 | OpenAI 兼容 |
| qwen3-max-2025-09-23 | OpenAI 兼容 |
| qwen3-max-2026-01-23 | OpenAI 兼容 |
| qwen3.5-flash-2026-02-23 | OpenAI 兼容 |

### 带思考模式的文本生成 (Generate Text with Thinking)

| 模型 ID | 调用模式 |
|---------|----------|
| deepseek-v3.2 | OpenAI 兼容（流式） |
| deepseek-v3.2-exp | OpenAI 兼容（流式） |
| deepseek-v3.1 | OpenAI 兼容（流式） |
| deepseek-r1 | OpenAI 兼容（流式） |
| deepseek-r1-0528 | OpenAI 兼容（流式） |
| deepseek-v3 | OpenAI 兼容（流式） |
| glm-5.1 | OpenAI 兼容（流式） |
| glm-5 | OpenAI 兼容（流式） |
| glm-4.7 | OpenAI 兼容（流式） |
| glm-4.6 | OpenAI 兼容（流式） |
| glm-4.5 | OpenAI 兼容（流式） |
| glm-4.5-air | OpenAI 兼容（流式） |
| kimi/kimi-k2.5 | OpenAI 兼容 |
| kimi-k2.5 | OpenAI 兼容（流式） |
| kimi-k2-thinking | OpenAI 兼容（流式） |
| Moonshot-Kimi-K2-Instruct | OpenAI 兼容（流式） |
| MiniMax-M2.5 | OpenAI 兼容（流式） |
| MiniMax-M2.1 | OpenAI 兼容（流式） |
| minimax-api | OpenAI 兼容（流式） |

### 多模态输入响应生成 (Generate Response with Multimodal Input)

| 模型 ID | 调用模式 |
|---------|----------|
| kimi-k2.5 | OpenAI 兼容（流式） |
| kimi-k2-thinking | OpenAI 兼容（流式） |
| Moonshot-Kimi-K2-Instruct | OpenAI 兼容（流式） |

### 与Qwen模型对话 (Chat with Qwen Model)

| 模型 ID | 调用模式 |
|---------|----------|
| qwen-plus | OpenAI 兼容（流式） |
| qwen-omni-turbo | OpenAI 兼容（流式） |
| qwen-long | OpenAI 兼容（流式） |
| qwen-vl-plus | OpenAI 兼容（流式） |
| qwen-vl-max | OpenAI 兼容（流式） |
| qwen-vl-max-latest | OpenAI 兼容（流式） |
| qwen2-0.5b-instruct | OpenAI 兼容（流式） |
| qwen2-1.5b-instruct | OpenAI 兼容（流式） |
| qwen2-audio-instruct | OpenAI 兼容（流式） |
| qwen2-vl-2b-instruct | OpenAI 兼容（流式） |
| qwen2-vl-72b-instruct | OpenAI 兼容（流式） |
| qwen2-vl-7b-instruct | OpenAI 兼容（流式） |
| qwen2.5-0.5b-instruct | OpenAI 兼容（流式） |
| qwen2.5-1.5b-instruct | OpenAI 兼容（流式） |
| qwen2.5-omni-7b | OpenAI 兼容（流式） |
| qwen2.5-vl | OpenAI 兼容（流式） |
| qwen2.5-vl-32b-instruct | OpenAI 兼容（流式） |
| qwen2.5-vl-3b-instruct | OpenAI 兼容（流式） |
| qwen2.5-vl-72b-instruct | OpenAI 兼容（流式） |
| qwen2.5-vl-7b-instruct | OpenAI 兼容（流式） |
| qwen3-max | OpenAI 兼容（流式） |
| qwen3-max-2025-09-23 | OpenAI 兼容（流式） |
| qwen3-max-2026-01-23 | OpenAI 兼容（流式） |
| qwen3-max-preview | OpenAI 兼容（流式） |
| qwen3-omni-flash | OpenAI 兼容（流式） |
| qwen3-vl-235b-a22b-instruct | OpenAI 兼容（流式） |
| qwen3-vl-235b-a22b-thinking | OpenAI 兼容（流式） |
| qwen3-vl-flash | OpenAI 兼容（流式） |
| qwen3-vl-plus | OpenAI 兼容（流式） |

### 生成响应 (Generate Response)

| 模型 ID | 调用模式 |
|---------|----------|
| qwen3-max | OpenAI 兼容（流式） |
| qwen3-max-2026-01-23 | OpenAI 兼容（流式） |
| qwen3.5-plus | OpenAI 兼容（流式） |
| qwen3.5-plus-2026-02-15 | OpenAI 兼容（流式） |
| qwen3.5-flash | OpenAI 兼容（流式） |
| qwen3.5-flash-2026-02-23 | OpenAI 兼容（流式） |
| qwen3.5-397b-a17b | OpenAI 兼容（流式） |
| qwen3.5-122b-a10b | OpenAI 兼容（流式） |
| qwen3.5-27b | OpenAI 兼容（流式） |
| qwen3.5-35b-a3b | OpenAI 兼容（流式） |
| qwen-plus | OpenAI 兼容（流式） |
| qwen-flash | OpenAI 兼容（流式） |
| qwen3-coder-plus | OpenAI 兼容（流式） |
| qwen3-coder-flash | OpenAI 兼容（流式） |
| qwen3.6-plus | OpenAI 兼容（流式） |
| qwen3.6-plus-2026-04-02 | OpenAI 兼容（流式） |

### 生成深度研究报告 (Generate Deep Research Report)

| 模型 ID | 调用模式 |
|---------|----------|
| qwen-deep-research | 流式 |

### 在子工作区中调用模型 (Call Model in Sub Workspace)

| 模型 ID | 调用模式 |
|---------|----------|
| qwen-plus | OpenAI 兼容（流式） |

### 配置实时会话 (Configure Real-time Session)

| 模型 ID | 调用模式 |
|---------|----------|
| qwen3.5-omni-realtime | WebSocket |
| qwen3-omni-flash-realtime | WebSocket |
| qwen-omni-turbo-realtime | WebSocket |

### 文本补全 (Text Completion)

| 模型 ID | 调用模式 |
|---------|----------|
| qwen2.5-coder-7b-instruct | OpenAI 兼容 |
| qwen2.5-coder-14b-instruct | OpenAI 兼容 |
| qwen2.5-coder-32b-instruct | OpenAI 兼容 |
| qwen-coder-turbo-0919 | OpenAI 兼容 |
| qwen-coder-turbo-latest | OpenAI 兼容 |
| qwen-coder-turbo | OpenAI 兼容 |

### 生成结构化 JSON (Generate Structured JSON)

| 模型 ID | 调用模式 |
|---------|----------|
| qwen-max | OpenAI 兼容 |
| qwen-max-2025-01-25 | OpenAI 兼容 |
| qwen-plus | OpenAI 兼容 |
| qwen-plus-latest | OpenAI 兼容 |
| qwen-plus-2025-07-28 | OpenAI 兼容 |
| qwen-flash | OpenAI 兼容 |
| qwen-flash-2025-07-28 | OpenAI 兼容 |
| qwen-turbo | OpenAI 兼容 |
| qwen-coder | OpenAI 兼容 |
| qwen-long | OpenAI 兼容 |
| qwen3.5-open-source | OpenAI 兼容 |
| qwen3-open-source | OpenAI 兼容 |
| qwen3-coder-open-source | OpenAI 兼容 |
| qwen2.5-open-source | OpenAI 兼容 |
| qwen-vl-plus | OpenAI 兼容 |
| qwen-vl-flash | OpenAI 兼容 |
| qwen-vl-max | OpenAI 兼容 |
| qwen-omni-plus | OpenAI 兼容 |
| qwen-omni-flash | OpenAI 兼容 |
| qwen3-vl-open-source | OpenAI 兼容 |
| kimi-k2-thinking | OpenAI 兼容 |
| kimi/kimi-k2.5 | OpenAI 兼容 |
| vanchin/deepseek-v3.2-think | OpenAI 兼容 |
| vanchin/deepseek-v3 | OpenAI 兼容 |
| vanchin/deepseek-ocr | OpenAI 兼容 |
| glm-5.1 | OpenAI 兼容 |
| glm-5 | OpenAI 兼容 |
| glm-4.7 | OpenAI 兼容 |
| glm-4.6 | OpenAI 兼容 |
| glm-4.5 | OpenAI 兼容 |
| glm-4.5-air | OpenAI 兼容 |
| qwen3-vl-plus | OpenAI 兼容 |

### 启用深度思考模式 (Enable Deep Thinking Mode)

| 模型 ID | 调用模式 |
|---------|----------|
| qwen-plus-2025-07-28 | OpenAI 兼容（流式） |
| qwen-flash | OpenAI 兼容（流式） |
| qwen-flash-2025-07-28 | OpenAI 兼容（流式） |
| qwen-plus-2025-04-28 | OpenAI 兼容（流式） |
| qwen3.6-max-preview | OpenAI 兼容（流式） |
| qwen3.6-plus | OpenAI 兼容（流式） |
| qwen3.6-plus-2026-04-02 | OpenAI 兼容（流式） |
| qwen3.5-plus | OpenAI 兼容（流式） |
| qwen3.5-plus-2026-02-15 | OpenAI 兼容（流式） |
| qwen3.5-flash | OpenAI 兼容（流式） |
| qwen3.5-flash-2026-02-23 | OpenAI 兼容（流式） |
| qwen3.5-397b-a17b | OpenAI 兼容（流式） |
| qwen3.5-122b-a10b | OpenAI 兼容（流式） |
| qwen3.5-27b | OpenAI 兼容（流式） |
| qwen3.5-35b-a3b | OpenAI 兼容（流式） |
| qwen3-235b-a22b | OpenAI 兼容（流式） |
| qwen3-32b | OpenAI 兼容（流式） |
| qwen3-30b-a3b | OpenAI 兼容（流式） |
| qwen3-14b | OpenAI 兼容（流式） |
| qwen3-8b | OpenAI 兼容（流式） |
| qwen3-4b | OpenAI 兼容（流式） |
| qwen3-1.7b | OpenAI 兼容（流式） |
| qwen3-0.6b | OpenAI 兼容（流式） |
| qwen3-next-80b-a3b-thinking | OpenAI 兼容（流式） |
| qwen3-235b-a22b-thinking-2507 | OpenAI 兼容（流式） |
| qwen3-30b-a3b-thinking-2507 | OpenAI 兼容（流式） |
| qwq-plus | OpenAI 兼容（流式） |
| qwq-plus-latest | OpenAI 兼容（流式） |
| qwq-plus-2025-03-05 | OpenAI 兼容（流式） |
| qwq-32b | OpenAI 兼容（流式） |
| deepseek-v3.2 | OpenAI 兼容（流式） |
| deepseek-v3.2-exp | OpenAI 兼容（流式） |
| deepseek-v3.1 | OpenAI 兼容（流式） |
| deepseek-r1 | OpenAI 兼容（流式） |
| deepseek-r1-0528 | OpenAI 兼容（流式） |
| siliconflow/deepseek-v3.2 | OpenAI 兼容（流式） |
| siliconflow/deepseek-v3.1-terminus | OpenAI 兼容（流式） |
| siliconflow/deepseek-r1-0528 | OpenAI 兼容（流式） |
| vanchin/deepseek-v3.2-think | OpenAI 兼容（流式） |
| vanchin/deepseek-v3.1-terminus | OpenAI 兼容（流式） |
| vanchin/deepseek-r1 | OpenAI 兼容（流式） |
| glm-5.1 | OpenAI 兼容（流式） |
| glm-5 | OpenAI 兼容（流式） |
| glm-4.7 | OpenAI 兼容（流式） |
| glm-4.6 | OpenAI 兼容（流式） |
| glm-4.5 | OpenAI 兼容（流式） |
| glm-4.5-air | OpenAI 兼容（流式） |
| kimi-k2.5 | OpenAI 兼容（流式） |
| kimi-k2-thinking | OpenAI 兼容（流式） |
| kimi/kimi-k2.5 | OpenAI 兼容（流式） |
| MiniMax-M2.5 | OpenAI 兼容（流式） |
| MiniMax-M2.1 | OpenAI 兼容（流式） |
| MiniMax/MiniMax-M2.7 | OpenAI 兼容（流式） |
| MiniMax/MiniMax-M2.5 | OpenAI 兼容（流式） |
| MiniMax/MiniMax-M2.1 | OpenAI 兼容（流式） |
| qwen3-max | OpenAI 兼容（流式） |
| qwen3-max-2026-01-23 | OpenAI 兼容（流式） |
| qwen3-max-preview | OpenAI 兼容（流式） |

### 多轮对话 (Multi-turn Conversation)

| 模型 ID | 调用模式 |
|---------|----------|
| qwen-plus | 同步 / OpenAI 兼容（流式） |
| qwen-max | 同步 / OpenAI 兼容（流式） |
| qwen3-vl-plus | OpenAI 兼容（流式） |

### 文本续写 (Text Continuation)

| 模型 ID | 调用模式 |
|---------|----------|
| qwen-max | OpenAI 兼容 |
| qwen-max-2025-01-25 | OpenAI 兼容 |
| qwen-plus | OpenAI 兼容 |
| qwen-plus-2025-07-28 | OpenAI 兼容 |
| qwen-flash | OpenAI 兼容 |
| qwen-flash-2025-07-28 | OpenAI 兼容 |

### 流式文本生成 (Streaming Text Generation)

| 模型 ID | 调用模式 |
|---------|----------|
| qwen-plus | OpenAI 兼容（流式） |

### 迁移 Anthropic 应用 (Migrate Anthropic App)

| 模型 ID | 调用模式 |
|---------|----------|
| qwen3-max | OpenAI 兼容（流式） |
| qwen3-max-2026-01-23 | OpenAI 兼容（流式） |
| qwen3-max-preview | OpenAI 兼容（流式） |
| qwen3.6-plus | OpenAI 兼容（流式） |
| qwen3.6-plus-2026-04-02 | OpenAI 兼容（流式） |
| qwen3.5-plus | OpenAI 兼容（流式） |
| qwen3.5-plus-2026-02-15 | OpenAI 兼容（流式） |
| qwen-plus | OpenAI 兼容（流式） |
| qwen-plus-latest | OpenAI 兼容（流式） |
| qwen-plus-2025-09-11 | OpenAI 兼容（流式） |
| qwen3.5-flash | OpenAI 兼容（流式） |
| qwen3.5-flash-2026-02-23 | OpenAI 兼容（流式） |
| qwen-flash | OpenAI 兼容（流式） |
| qwen-flash-2025-07-28 | OpenAI 兼容（流式） |
| qwen-turbo | OpenAI 兼容（流式） |
| qwen-turbo-latest | OpenAI 兼容（流式） |
| qwen3-coder-next | OpenAI 兼容（流式） |
| qwen3-coder-plus | OpenAI 兼容（流式） |
| qwen3-coder-plus-2025-09-23 | OpenAI 兼容（流式） |
| qwen3-coder-flash | OpenAI 兼容（流式） |
| qwen3-vl-plus | OpenAI 兼容（流式） |
| qwen3-vl-flash | OpenAI 兼容（流式） |
| qwen-vl-max | OpenAI 兼容（流式） |
| qwen-vl-plus | OpenAI 兼容（流式） |
| qwen3.5-397b-a17b | OpenAI 兼容（流式） |
| qwen3.5-120b-a10b | OpenAI 兼容（流式） |
| qwen3.5-27b | OpenAI 兼容（流式） |
| qwen3.5-35b-a3b | OpenAI 兼容（流式） |
| kimi-k2.5 | OpenAI 兼容（流式） |
| kimi-k2-thinking | OpenAI 兼容（流式） |
| glm-5.1 | OpenAI 兼容（流式） |
| glm-5 | OpenAI 兼容（流式） |
| glm-4.7 | OpenAI 兼容（流式） |
| glm-4.6 | OpenAI 兼容（流式） |
| MiniMax-M2.5 | OpenAI 兼容（流式） |
| MiniMax-M2.1 | OpenAI 兼容（流式） |

### 批量聊天 (Batch Chat)

| 模型 ID | 调用模式 |
|---------|----------|
| qwen-plus | 同步 |
| batch-test-model | 同步 |
| qwen-turbo | 同步 |
| qwen-vl-plus | 同步 |

### 调用 Qwen 模型 (Call Qwen Model)

| 模型 ID | 调用模式 |
|---------|----------|
| qwen-plus | OpenAI 兼容 |

### 上下文缓存 (Context Cache)

| 模型 ID | 调用模式 |
|---------|----------|
| qwen3-max | 同步 |
| qwen3.6-max-preview | 同步 |
| qwen3.5-plus | 同步 |
| qwen3.6-plus | 同步 |
| qwen3.5-flash | 同步 |
| qwen3.5-coder-plus | 同步 |
| qwen3.5-coder-flash | 同步 |
| qwen3-vl-plus | 同步 |
| qwen3-vl-flash | 同步 |
| deepseek-v3.2 | 同步 |
| kimi-k2.5 | 同步 |
| glm-5.1 | 同步 |
| qwen-plus | 同步 |
| qwen-vl-max | 同步 |
| qwen3-coder-flash | 同步 |
| qwen3-coder-plus | 同步 |
| qwen3-max-preview | 同步 |
| qwen3-vl-flash-us | 同步 |

### 深度研究 (Deep Research)

| 模型 ID | 调用模式 |
|---------|----------|
| qwen-deep-research | 流式 |
| qwen-deep-research-2025-12-15 | 流式 |

### 长文档处理 (Long Context)

| 模型 ID | 调用模式 |
|---------|----------|
| qwen-long | OpenAI 兼容（流式） |
| qwen-long-2025-01-25 | OpenAI 兼容（流式） |

### 数学计算 (Mathematical Capabilities)

| 模型 ID | 调用模式 |
|---------|----------|
| qwen-math-plus | OpenAI 兼容 |
| qwen-math-turbo | OpenAI 兼容 |
| qwen2.5-math-72b-instruct | OpenAI 兼容 |
| qwen2.5-math-7b-instruct | OpenAI 兼容 |

### 角色扮演 (Role-playing)

| 模型 ID | 调用模式 |
|---------|----------|
| qwen-plus-character | OpenAI 兼容 |
| qwen-flash-character | OpenAI 兼容 |
| qwen-flash-character-2026-02-26 | OpenAI 兼容 |
| qwen-plus-character-ja | OpenAI 兼容 |

### 流式输出 (Streaming Output)

| 模型 ID | 调用模式 |
|---------|----------|
| qwen-plus | OpenAI 兼容（流式） |
| qwen3-vl-plus | OpenAI 兼容（流式） |
| qwen3-235b-a22b-thinking-2507 | OpenAI 兼容（流式） |
| qwen3-30b-a3b-thinking-2507 | OpenAI 兼容（流式） |

### 工具调用 (Tool Calling)

| 模型 ID | 调用模式 |
|---------|----------|
| qwen-plus | 同步 |
| qwen-max | 同步 |
| qwen-turbo | 同步 |

### 网页提取 (Web Extractor)

| 模型 ID | 调用模式 |
|---------|----------|
| qwen3-max | OpenAI 兼容（流式） |
| qwen3-max-2026-01-23 | OpenAI 兼容（流式） |
| qwen3.6-plus | OpenAI 兼容（流式） |
| qwen3.6-plus-2026-04-02 | OpenAI 兼容（流式） |
| qwen3.5-plus | OpenAI 兼容（流式） |
| qwen3.5-plus-2026-02-15 | OpenAI 兼容（流式） |
| qwen3.5-flash | OpenAI 兼容（流式） |
| qwen3.5-flash-2026-02-23 | OpenAI 兼容（流式） |
| qwen3-coder-next | OpenAI 兼容（流式） |
| qwen3.5-397b-a17b | OpenAI 兼容（流式） |
| qwen3.5-122b-a10b | OpenAI 兼容（流式） |
| qwen3.5-27b | OpenAI 兼容（流式） |
| qwen3.5-35b-a3b | OpenAI 兼容（流式） |

### 网络搜索 (Web Search)

| 模型 ID | 调用模式 |
|---------|----------|
| qwen-plus | 同步 |
| qwen3-max | 同步 |
| qwen3-max-preview | 同步 |
| qwen3-next-80b-a3b-instruct | 同步 |
| qwen3-next-80b-a3b-thinking | 同步 |
| qwen-max | 同步 |
| qwen-flash | 同步 |
| qwen3-max-2025-09-23 | 同步 |
| qwen-plus-character | 同步 |
| qwen-flash-character | 同步 |
| qwen-flash-character-2026-02-26 | 同步 |
| qwen3.6-plus | 同步 |
| qwen3.6-plus-2026-04-02 | 同步 |
| qwen3.5-plus | 同步 |
| qwen3.5-plus-2026-02-15 | 同步 |
| qwen3.5-flash | 同步 |
| qwen3.5-flash-2026-02-23 | 同步 |
| qwen3-coder-next | 同步 |
| qwen-plus-latest | 同步 |
| qwen3-max-2026-01-23 | 同步 |
| qwen3.5-omni-flash | 同步 |
| qwen3.5-omni-flash-2026-03-15 | 同步 |
| qwen3.5-omni-flash-realtime | 同步 |
| qwen3.5-omni-flash-realtime-2026-03-15 | 同步 |
| qwen3.5-omni-plus | 同步 |
| qwen3.5-omni-plus-2026-03-15 | 同步 |
| qwen3.5-omni-plus-realtime | 同步 |
| qwen3.5-omni-plus-realtime-2026-03-15 | 同步 |

### 加密推理 (Encrypted Inference)

| 模型 ID | 调用模式 |
|---------|----------|
| qwen-plus | 同步 |
| qwen-max | 同步 |

## API 调用模式

### 认证方式
百炼文本生成 API 使用 Bearer Token 认证方式。

- 请求头格式：`Authorization: Bearer <your_api_key>`
- 凭据环境变量：`DASHSCOPE_API_KEY`

### 服务端点 (Endpoint)
百炼文本生成 API 支持多个区域的服务端点：

- 中国区域：`https://dashscope.aliyuncs.com`
- 国际区域：`https://dashscope-intl.aliyuncs.com`
- 美国区域：`https://dashscope-us.aliyuncs.com`
- 香港区域：`https://cn-hongkong.dashscope.aliyuncs.com`
- 批量处理：`https://batch.dashscope.aliyuncs.com`

常见区域包括：cn-hangzhou, cn-shanghai, cn-beijing

### OpenAI 兼容模式
百炼提供 OpenAI 兼容的 API 接口，开发者可以使用标准的 OpenAI SDK 直接调用。

**调用流程：**
1. 初始化 OpenAI 客户端，设置 `base_url` 为百炼的兼容端点
2. 设置 `api_key` 为您的 DASHSCOPE_API_KEY
3. 调用 `chat.completions.create()` 方法，传入模型名称和消息
4. 处理返回的响应

**流式输出：**
- 设置 `stream=True` 参数启用流式输出
- 使用 `stream_options={"include_usage": True}` 在最后包含 token 使用情况
- 迭代响应对象获取增量内容

### DashScope 原生 API 模式
除了 OpenAI 兼容模式，百炼还提供原生的 DashScope API。

**调用流程：**
1. 使用 HTTP POST 请求发送到 `/api/v1/services/aigc/text-generation/generation`
2. 在请求头中包含 `Authorization: Bearer <your_api_key>`
3. 请求体包含 `model`、`input`（含 messages）和 `parameters`
4. 处理 JSON 响应

**流式输出：**
- 添加请求头 `X-DashScope-SSE: enable`
- 使用 Server-Sent Events (SSE) 协议接收流式响应
- 解析每个事件的数据块

### WebSocket 模式
对于实时会话（如 Qwen-Omni-Realtime），使用 WebSocket 连接。

**调用流程：**
1. 建立 WebSocket 连接到 `wss://api.qwen.ai/v1/realtime`
2. 发送 `session.update` 事件配置会话参数
3. 发送 `response.create` 事件开始生成
4. 通过 `input_audio_buffer.append` 和 `input_image_buffer.append` 发送多模态输入
5. 接收服务器推送的响应事件

### 异步批处理模式
对于非实时场景，可以使用批量 API 提高吞吐量。

**调用流程：**
1. 发送请求到 `https://batch.dashscope.aliyuncs.com/compatible-mode/v1/chat/completions`
2. 设置较长的超时时间（最大 3600 秒）
3. 等待完整响应返回
4. 按成功请求的 token 数量计费

## 参数参考

### 通用文本生成参数

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| model | string | 是 | 模型 ID，如 qwen-plus、qwen-max 等 |
| messages | array | 是 | 对话消息数组，包含 role 和 content 字段 |
| temperature | float | 否 | 控制输出多样性，范围 [0, 2)，默认值因模型而异 |
| top_p | float | 否 | 核采样阈值，范围 (0, 1.0]，默认值因模型而异 |
| max_tokens | integer | 否 | 生成的最大 token 数量 |
| stream | boolean | 否 | 是否启用流式输出，默认 false |
| stream_options | object | 否 | 流式选项，如 {"include_usage": true} |
| seed | integer | 否 | 随机种子，用于可重现的输出 |
| stop | string or array | 否 | 停止生成的字符串或 token ID |
| n | integer | 否 | 生成的回复数量（1-4），仅 qwen-plus 支持 |
| presence_penalty | float | 否 | 减少重复的惩罚，范围 [-2.0, 2.0] |

### 工具调用参数

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| tools | array | 否 | 可调用的工具列表，每个工具包含 type、function 等字段 |
| tool_choice | string or object | 否 | 工具选择策略：'auto'、'none' 或指定工具 |
| parallel_tool_calls | boolean | 否 | 是否允许并行工具调用 |
| enable_search | boolean | 否 | 是否启用网络搜索功能 |
| search_options | object | 否 | 搜索选项配置，如 freshness、assigned_site_list 等 |

### 深度思考模式参数

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| enable_thinking | boolean | 否 | 是否启用思考模式，生成 reasoning_content |
| thinking_budget | integer | 否 | 思考步骤的最大 token 数量 |
| preserve_thinking | boolean | 否 | 是否在多轮对话中保留之前的推理内容 |

### 多模态输入参数

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| messages[n].content | array | 是 | 多模态内容数组，包含 text、image_url、video_url 等类型 |
| fps | number | 否 | 视频帧提取频率（0.1-10），默认 2.0 |
| max_frames | integer | 否 | 视频最大提取帧数，默认 2000 |
| vl_high_resolution_images | boolean | 否 | 是否启用高分辨率图像处理 |
| vl_enable_image_hw_output | boolean | 否 | 是否在输出中包含图像尺寸信息 |

### 结构化输出参数

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| response_format | object | 是 | 响应格式，设置为 {"type": "json_object"} 启用 JSON 模式 |
| response_format.schema | object | 否 | JSON Schema 定义，用于约束输出结构 |

## 代码示例

### 基础文本生成 - Python - 中国

```python
import os
from openai import OpenAI

client = OpenAI(
    api_key=os.getenv("DASHSCOPE_API_KEY"),
    base_url="https://dashscope.aliyuncs.com/compatible-mode/v1",
)

completion = client.chat.completions.create(
    model="qwen-plus",
    messages=[
        {"role": "system", "content": "You are a helpful assistant."},
        {"role": "user", "content": "Who are you?"},
    ]
)
print(completion.choices[0].message.content)
```

### 流式输出带思考模式 - Python - 中国

```python
from openai import OpenAI
import os

client = OpenAI(
    api_key=os.getenv("DASHSCOPE_API_KEY"),
    base_url="https://dashscope.aliyuncs.com/compatible-mode/v1",
)

messages = [{"role": "user", "content": "Who are you?"}]
completion = client.chat.completions.create(
    model="deepseek-v3.2",
    messages=messages,
    extra_body={"enable_thinking": True},
    stream=True,
    stream_options={"include_usage": True},
)

reasoning_content = ""
answer_content = ""
is_answering = False
print("\n" + "=" * 20 + "Reasoning Process" + "=" * 20 + "\n")

for chunk in completion:
    if not chunk.choices:
        print("\n" + "=" * 20 + "Token Usage" + "=" * 20 + "\n")
        print(chunk.usage)
        continue

    delta = chunk.choices[0].delta
    if hasattr(delta, "reasoning_content") and delta.reasoning_content is not None:
        if not is_answering:
            print(delta.reasoning_content, end="", flush=True)
        reasoning_content += delta.reasoning_content

    if hasattr(delta, "content") and delta.content:
        if not is_answering:
            print("\n" + "=" * 20 + "Full Response" + "=" * 20 + "\n")
            is_answering = True
        print(delta.content, end="", flush=True)
        answer_content += delta.content
```

### 多轮对话 - Python - 国际

```python
import os
from openai import OpenAI

def get_response(messages):
    client = OpenAI(
        api_key=os.getenv("DASHSCOPE_API_KEY"),
        base_url="https://cn-hongkong.dashscope.aliyuncs.com/compatible-mode/v1",
    )
    completion = client.chat.completions.create(model="qwen-plus", messages=messages)
    return completion

# Initialize a messages array
messages = [
    {
        "role": "system",
        "content": "You are a salesperson at Bailian phone store...",
    }
]

assistant_output = "Welcome to the Bailian phone store. What screen size are you looking for?"
print(f"Model output: {assistant_output}\n")
while "I have noted your purchase intent" not in assistant_output:
    user_input = input("Please enter: ")
    messages.append({"role": "user", "content": user_input})
    assistant_output = get_response(messages).choices[0].message.content
    messages.append({"role": "assistant", "content": assistant_output})
    print(f"Model output: {assistant_output}")
    print("")
```

### 结构化 JSON 输出 - Python - 中国

```python
from openai import OpenAI
import os

client = OpenAI(
    api_key=os.getenv("DASHSCOPE_API_KEY"),
    base_url="https://cn-hongkong.dashscope.aliyuncs.com/compatible-mode/v1",
)

completion = client.chat.completions.create(
    model="qwen-flash",
    messages=[
        {
            "role": "system",
            "content": "Extract the user's name and age, and return the information in JSON format"
        },
        {
            "role": "user",
            "content": "Hello everyone, my name is Liu Wu, I am 34 years old..."
        },
    ],
    response_format={"type": "json_object"}
)

json_string = completion.choices[0].message.content
print(json_string)
```

### 网络搜索与工具调用 - Python - 中国

```python
import os
from openai import OpenAI

client = OpenAI(
    api_key=os.getenv("DASHSCOPE_API_KEY"),
    base_url="https://dashscope.aliyuncs.com/compatible-mode/v1",
)

response = client.responses.create(
    model="qwen3.6-plus",
    input="Find the Alibaba Cloud website and extract key information",
    tools=[
        {"type": "web_search"},
        {"type": "code_interpreter"},
        {"type": "web_extractor"}
    ],
    extra_body={"enable_thinking": True}
)

print(response.output_text)
```

### 长文档处理 - Python - 中国

```python
import os
from openai import OpenAI, BadRequestError

client = OpenAI(
    api_key=os.getenv("DASHSCOPE_API_KEY"),
    base_url="https://dashscope.aliyuncs.com/compatible-mode/v1",
)
try:
    completion = client.chat.completions.create(
        model="qwen-long",
        messages=[
            {'role': 'system', 'content': 'You are a helpful assistant.'},
            {'role': 'system', 'content': f'fileid://{FILE_ID}'},
            {'role': 'user', 'content': 'What is this article about?'}
        ],
        stream=True,
        stream_options={"include_usage": True}
    )

    full_content = ""
    for chunk in completion:
        if chunk.choices and chunk.choices[0].delta.content:
            full_content += chunk.choices[0].delta.content
            print(chunk.model_dump())
        if chunk.usage:
            print(f"Total tokens: {chunk.usage.total_tokens}")
    print(full_content)

except BadRequestError as e:
    print(f"Error: {e}")
    print("See documentation: https://help.aliyun.com/zh/model-studio/developer-reference/error-code")
```

### 角色扮演对话 - Java - 所有区域

```java
import com.alibaba.dashscope.aigc.generation.Generation;
import com.alibaba.dashscope.aigc.generation.GenerationParam;
import com.alibaba.dashscope.aigc.generation.GenerationResult;
import com.alibaba.dashscope.common.Message;
import com.alibaba.dashscope.common.Role;
import com.alibaba.dashscope.exception.ApiException;
import com.alibaba.dashscope.exception.InputRequiredException;
import com.alibaba.dashscope.exception.NoApiKeyException;

import java.util.Arrays;
import java.util.HashMap;
import java.util.Map;

public class Main {
    public static void callWithMessage() throws ApiException, NoApiKeyException, InputRequiredException {
        Generation gen = new Generation();
        Message systemMsg = Message.builder()
                .role(Role.SYSTEM.getValue())
                .content("You are Jiang Rang, a male Go prodigy who has won many awards...")
                .build();
        Message assistantMsg = Message.builder()
                .role(Role.ASSISTANT.getValue())
                .content("Class monitor, what are you up to?")
                .build();
        Message userMsg = Message.builder()
                .role(Role.USER.getValue())
                .content("I'm reading a book.")
                .build();

        Map<Integer, Integer> logitBiasMap = new HashMap<>();
        logitBiasMap.put(7, -100);
        logitBiasMap.put(8, -100);
        // ... more logit bias entries

        Map<String, Object> parametersMap = new HashMap<>();
        parametersMap.put("logit_bias", logitBiasMap);

        GenerationParam param = GenerationParam.builder()
                .apiKey(System.getenv("DASHSCOPE_API_KEY"))
                .model("qwen-plus-character")
                .parameters(parametersMap)
                .messages(Arrays.asList(systemMsg, assistantMsg, userMsg))
                .build();

        GenerationResult result = gen.call(param);
        System.out.println(result.getOutput().getChoices().get(0).getMessage().getContent());
    }

    public static void main(String[] args) {
        try {
            callWithMessage();
        } catch (ApiException | NoApiKeyException | InputRequiredException e) {
            System.err.println("An error occurred while calling the generation service: " + e.getMessage());
        }
        System.exit(0);
    }
}
```

### 加密推理 - Python - 所有区域

```python
import os
import base64
import json
from cryptography.hazmat.primitives.ciphers import Cipher, algorithms, modes
from cryptography.hazmat.primitives import serialization, hashes
from cryptography.hazmat.primitives.asymmetric import padding
from cryptography.hazmat.backends import default_backend
import requests

# Constant definition
GCM_IV_LENGTH = 12       # 12-byte IV

def main():
    public_key_id = "xxx"  # Replace with the actual public_key_id value of the obtained RSA public key.
    public_key = "xxx"     # Replace with the actual public_key value of the obtained RSA public key.
    
    # Get the API key from the environment variable.
    api_key = os.getenv("DASHSCOPE_API_KEY")
    if not api_key:
        raise ValueError("DASHSCOPE_API_KEY environment variable not set")

    # Generate an AES key.
    aes_secret_key = generate_aes_secret_key()
    
    # Generate an IV.
    iv = generate_iv()
    
    # Encrypt the input data.
    input_data = '{"messages": [{"role":"user","content":"Who are you?"}]}'
    encrypted_input = encrypt_input_with_aes(aes_secret_key, iv, input_data)
    
    # Encrypt the AES key with the RSA public key.
    encrypted_aes_key = encrypt_aes_key_with_rsa(aes_secret_key, public_key)
    
    # Send the encrypted request.
    response = send_encrypted_request(api_key, public_key_id, encrypted_aes_key, iv, encrypted_input)
    
    # Decrypt the response.
    decrypted_output = decrypt_response_with_aes(aes_secret_key, iv, response)
    print("The output content is:", decrypted_output)

# ... (rest of the encryption/decryption helper functions)
```

## 常见问题

Q: 如何选择合适的 Qwen 模型？
A: 根据需求选择：qwen-turbo 速度快成本低，适合简单任务；qwen-plus 平衡性能和成本，适合大多数场景；qwen-max 能力最强，适合复杂任务；qwen-flash 最新版本，性价比高；专用模型如 qwen-math、qwen-coder 针对特定领域优化。

Q: 流式输出和普通输出有什么区别？
A: 流式输出（streaming）会逐个 token 返回结果，用户可以立即看到生成过程，降低感知延迟；普通输出需要等待完整生成后才返回。流式输出适用于聊天、实时生成等场景，普通输出适用于批处理、后台任务等场景。

Q: 如何处理多轮对话的上下文？
A: 将完整的对话历史（包括 system、user、assistant 消息）作为 messages 参数传入每次请求。注意控制上下文长度避免超出模型限制，可使用上下文缓存功能降低长上下文的成本。

Q: 思考模式（thinking mode）是什么？如何启用？
A: 思考模式让模型先进行推理步骤再给出最终答案，提高复杂问题的解答质量。通过设置 enable_thinking=true 参数启用，在流式响应中会先收到 reasoning_content 再收到 content。

Q: 如何实现结构化 JSON 输出？
A: 设置 response_format={"type": "json_object"} 参数，并在 system 消息中明确要求输出 JSON 格式。模型会严格按照 JSON 格式输出，避免额外文本，便于程序解析。

## 计费说明

### 计费模式
百炼文本生成 API 采用按 token 计费模式，根据实际使用的输入和输出 token 数量收费。部分特殊功能（如网络搜索、工具调用）可能有额外费用。

### 价格参考

| 模型/规格 | 输入价格 | 输出价格 | 其他费用 |
|-----------|---------|---------|---------|
| qwen-plus | 0.002 元/千tokens | 0.002 元/千tokens | |
| qwen-flash | 0.001 元/千tokens | 0.001 元/千tokens | |
| qwen-turbo | 0.001 元/千tokens | 0.001 元/千tokens | |
| qwen-max | 0.004 元/千tokens | 0.004 元/千tokens | |
| qwen3-max | 0.006 元/千tokens | 0.006 元/千tokens | |
| qwen3.6-plus | 0.003 元/千tokens | 0.003 元/千tokens | |
| qwen3.5-plus | 0.0025 元/千tokens | 0.0025 元/千tokens | |
| qwen3.5-flash | 0.0015 元/千tokens | 0.0015 元/千tokens | |
| qwen-vl-plus | 0.004 元/千tokens | 0.004 元/千tokens | |
| qwen-vl-max | 0.006 元/千tokens | 0.006 元/千tokens | |
| deepseek-v3.2 | 0.002 元/千tokens | 0.002 元/千tokens | |
| glm-5.1 | 0.002 元/千tokens | 0.002 元/千tokens | |
| kimi-k2.5 | 0.002 元/千tokens | 0.002 元/千tokens | |
| qwen-deep-research | 0.002 元/千tokens | 0.004 元/千tokens | |
| qwen-long | 0.003 元/千tokens | 0.003 元/千tokens | |
| qwen-math-plus | 0.002 元/千tokens | 0.002 元/千tokens | |
| qwen-plus-character | 0.002 元/千tokens | 0.002 元/千tokens | |
| web_search | | | turbo ¥3/1k次，max ¥4/1k次，agent ¥4/1k次（中国）或 ¥73.39/1k次（国际） |

### 免费额度
大多数模型提供每月 100 万 tokens 的免费额度，有效期为激活 Model Studio 后 90 天内。部分专用模型（如 qwen-long、qwen-math）有独立的免费额度。

### 用量限制
- QPS 限制：大多数模型为 100 QPS
- 单次最大 tokens：通常为 8K tokens，部分模型支持更长上下文
- 批量 API：最大 10,000 待处理请求，1000 QPS 或每 10 秒 10,000 次调用
- 长文档处理：最大 10M tokens 上下文，100 GB 存储空间

### 计费注意事项
- 思考模式下，推理步骤（reasoning_content）按输出 token 计费
- 网络搜索会增加输入 token 数量（包含搜索结果），并产生额外的搜索调用费用
- 上下文缓存可显著降低重复前缀的输入成本：显式缓存命中按 10% 标准价格计费
- 批量 API 仅对成功完成的请求计费，失败或超时的请求不产生费用
- 加密推理功能不产生额外费用，按标准模型使用量计费