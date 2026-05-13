---
name: bailian-embedding
description: |
  百炼多模态AI API支持文本、图像、视频、音频的统一嵌入生成、多模态理解、实时交互与视觉推理。涵盖Qwen-VL、Qwen-Omni、QVQ等系列模型，提供同步、流式、OpenAI兼容及WebSocket等多种调用模式。适用于跨模态检索、内容理解、实时对话、音频描述、视觉问答等场景。
  Trigger: 多模态, multimodal, embedding, 嵌入, Qwen-VL, Qwen-Omni, Qwen-Omni-Realtime, OpenAI compatible, openai兼容, WebSocket, websocket, 实时, realtime, real-time, 图像理解, image understanding, 视频分析, video analysis, 音频理解, audio understanding, 视觉推理, visual reasoning, 多模态嵌入, multimodal embedding, 多模态对话, multimodal conversation, 向量, vector, 相似度, similarity, 内容理解, content understanding, 编程, programming, 代码, code
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是以下路径选择 skill 的一种实现路径。如果你不确定该用哪条路径，先查看对应的 routing skill：

> - [将模型集成到应用或开发工具中](../../intent/bailian-integrate-apps/SKILL.md)
> - [构建基于知识库的问答系统](../../intent/bailian-build-system/SKILL.md)


# 百炼 多模态AI (Multimodal AI)

## 能力概述

| 子能力 | 模型 | 调用模式 | 说明 |
|--------|------|----------|------|
| 生成多模态嵌入 (Generate Multimodal Embedding) | qwen3-vl-embedding, qwen2.5-vl-embedding, tongyi-embedding-vision-plus-2026-03-06 等 9 个 | 同步 | 为文本和图像生成统一的嵌入向量 |
| 生成多模态响应 (Generate Multimodal Response) | qwen3.5-omni-plus, qwen3.5-omni-flash, qwen-omni-turbo 等 4 个 | OpenAI 兼容（流式） | 基于多模态输入生成文本或语音响应 |
| 分析图像/视频 (Analyze Image/Video) | qwen-vl-max, qwen-vl-plus, qwen2.5-vl 等 60+ 个 | OpenAI 兼容 | 对图像或视频内容进行理解和问答 |
| 调用视觉模型 (Call Vision Model) | qwen3-vl-plus, qwen3-vl-flash, qwen-vl-max, qvq-max, qwen-vl-ocr 等 50+ 个 | OpenAI 兼容（流式） | 通过 OpenAI 兼容接口调用多模态大模型 |
| 音频描述生成 (Audio Understanding) | qwen3-omni-30b-a3b-captioner, qwen3-omni-captioner 等 2 个 | OpenAI 兼容 | 生成音频内容的详细描述 |
| 视觉问题解决 (Visual Reasoning) | qvq-max, qvq-plus, qwen3.5-plus, qwen3-vl-plus 等 20+ 个 | OpenAI 兼容（流式） | 通过推理过程解决视觉问题 |
| 实时多模态交互 (Real-time Multimodal Interaction) | 无模型 | WebSocket | 实现文本、语音、图像的实时多模态交互 |
| 实时多模态处理 (Real-time Multimodal Processing) | 无模型 | 流式 | 实时处理多模态输入数据 |
| 实时多模态对话 (Real-time Multimodal Conversation) | qwen3.5-omni-realtime, qwen3-omni-flash-realtime, qwen-omni-turbo-realtime 等 5 个 | WebSocket | 进行实时多模态对话交互 |

## 模型选择指南

### 生成多模态嵌入 (Generate Multimodal Embedding)

| 模型 ID | 调用模式 |
|---------|----------|
| qwen3-vl-embedding | 同步 |
| qwen2.5-vl-embedding | 同步 |
| tongyi-embedding-vision-plus-2026-03-06 | 同步 |
| tongyi-embedding-vision-flash-2026-03-06 | 同步 |
| tongyi-embedding-vision-plus | 同步 |
| tongyi-embedding-vision-flash | 同步 |
| multimodal-embedding-v1 | 同步 |
| qwen2.5-vl-embedding-code-id | 同步 |
| qwen3-vl-embedding-code-id | 同步 |

### 生成多模态响应 (Generate Multimodal Response)

| 模型 ID | 调用模式 |
|---------|----------|
| qwen3.5-omni-plus | OpenAI 兼容（流式） |
| qwen3.5-omni-flash | OpenAI 兼容（流式） |
| qwen-omni-turbo | OpenAI 兼容（流式） |
| qwen3-omni-flash | OpenAI 兼容（流式） |

### 分析图像/视频 (Analyze Image/Video)

| 模型 ID | 调用模式 |
|---------|----------|
| qwen3.6-plus | OpenAI 兼容 |
| qwen3.5-plus | OpenAI 兼容 |
| qwen3.5-flash | OpenAI 兼容 |
| qwen3-vl-plus | OpenAI 兼容 |
| qwen3-vl-flash | OpenAI 兼容 |
| qwen-vl-max | OpenAI 兼容 |
| qwen2.5-vl | OpenAI 兼容 |
| qwen3.5-27b | OpenAI 兼容 |
| qwen3.5-35b-a3b | OpenAI 兼容 |
| qwen3.5-397b-a17b | OpenAI 兼容 |
| qwen3.5-122b-a10b | OpenAI 兼容 |
| qwen3-vl-235b-a22b-thinking | OpenAI 兼容 |
| qwen3-vl-235b-a22b-instruct | OpenAI 兼容 |
| qwen3-vl-32b-thinking | OpenAI 兼容 |
| qwen3-vl-32b-instruct | OpenAI 兼容 |
| qwen3-vl-30b-a3b-thinking | OpenAI 兼容 |
| qwen3-vl-30b-a3b-instruct | OpenAI 兼容 |
| qwen3-vl-8b-thinking | OpenAI 兼容 |
| qwen3-vl-8b-instruct | OpenAI 兼容 |
| qwen-vl-max-latest | OpenAI 兼容 |
| qwen-vl-max-2025-08-13 | OpenAI 兼容 |
| qwen-vl-max-2025-04-02 | OpenAI 兼容 |
| qwen-vl-max-2025-01-25 | OpenAI 兼容 |
| qwen-vl-max-2024-12-30 | OpenAI 兼容 |
| qwen-vl-max-2024-11-19 | OpenAI 兼容 |
| qwen-vl-max-2024-10-30 | OpenAI 兼容 |
| qwen-vl-max-2024-08-09 | OpenAI 兼容 |
| qwen-vl-plus-latest | OpenAI 兼容 |
| qwen-vl-plus-2025-08-15 | OpenAI 兼容 |
| qwen-vl-plus-2025-07-10 | OpenAI 兼容 |
| qwen-vl-plus-2025-05-07 | OpenAI 兼容 |
| qwen-vl-plus-2025-01-25 | OpenAI 兼容 |
| qwen-vl-plus-2025-01-02 | OpenAI 兼容 |
| qwen-vl-plus-2024-08-09 | OpenAI 兼容 |
| qwen2.5-vl-3b-instruct | OpenAI 兼容 |
| qwen2.5-vl-7b-instruct | OpenAI 兼容 |
| qwen2.5-vl-32b-instruct | OpenAI 兼容 |
| qwen2.5-vl-72b-instruct | OpenAI 兼容 |
| qvq-max | OpenAI 兼容 |
| qvq-max-latest | OpenAI 兼容 |
| qvq-max-2025-05-15 | OpenAI 兼容 |
| qvq-max-2025-03-25 | OpenAI 兼容 |
| qvq-plus | OpenAI 兼容 |
| qvq-plus-latest | OpenAI 兼容 |
| qvq-plus-2025-05-15 | OpenAI 兼容 |
| qwen2-vl | OpenAI 兼容 |
| qwen3-vl | OpenAI 兼容 |
| qwen3-vl-flash-2025-10-15 | OpenAI 兼容 |
| qwen3-vl-plus-2025-09-23 | OpenAI 兼容 |
| qwen3.5-120b-a10b | OpenAI 兼容 |
| qwen3.6-plus-2026-02-15 | OpenAI 兼容 |
| qwen3.6-plus-2026-02-23 | OpenAI 兼容 |

### 调用视觉模型 (Call Vision Model)

| 模型 ID | 调用模式 |
|---------|----------|
| qwen3-vl-plus | OpenAI 兼容（流式） |
| qwen3-vl-plus-2025-12-19 | OpenAI 兼容（流式） |
| qwen3-vl-plus-2025-09-23 | OpenAI 兼容（流式） |
| qwen3-vl-flash | OpenAI 兼容（流式） |
| qwen3-vl-flash-2025-10-15 | OpenAI 兼容（流式） |
| qwen3-vl-235b-a22b-thinking | OpenAI 兼容（流式） |
| qwen3-vl-235b-a22b-instruct | OpenAI 兼容（流式） |
| qwen3-vl-32b-instruct | OpenAI 兼容（流式） |
| qwen3-vl-30b-a3b-thinking | OpenAI 兼容（流式） |
| qwen3-vl-30b-a3b-instruct | OpenAI 兼容（流式） |
| qwen3-vl-8b-thinking | OpenAI 兼容（流式） |
| qwen3-vl-8b-instruct | OpenAI 兼容（流式） |
| qwen-vl-max | OpenAI 兼容（流式） |
| qwen-vl-max-latest | OpenAI 兼容（流式） |
| qwen-vl-max-2025-08-13 | OpenAI 兼容（流式） |
| qwen-vl-max-2025-04-08 | OpenAI 兼容（流式） |
| qwen-vl-max-2025-04-02 | OpenAI 兼容（流式） |
| qwen-vl-max-2025-01-25 | OpenAI 兼容（流式） |
| qwen-vl-max-2024-12-30 | OpenAI 兼容（流式） |
| qwen-vl-max-2024-11-19 | OpenAI 兼容（流式） |
| qwen-vl-plus | OpenAI 兼容（流式） |
| qwen-vl-plus-latest | OpenAI 兼容（流式） |
| qwen-vl-plus-2025-08-15 | OpenAI 兼容（流式） |
| qwen-vl-plus-2025-07-10 | OpenAI 兼容（流式） |
| qwen-vl-plus-2025-05-07 | OpenAI 兼容（流式） |
| qwen-vl-plus-2025-01-25 | OpenAI 兼容（流式） |
| qwen-vl-plus-2025-01-02 | OpenAI 兼容（流式） |
| qwen2.5-vl-72b-instruct | OpenAI 兼容（流式） |
| qwen2.5-vl-32b-instruct | OpenAI 兼容（流式） |
| qwen2.5-vl-7b-instruct | OpenAI 兼容（流式） |
| qwen2.5-vl-3b-instruct | OpenAI 兼容（流式） |
| qwen2-vl-72b-instruct | OpenAI 兼容（流式） |
| qwen2-vl-7b-instruct | OpenAI 兼容（流式） |
| qwen2-vl-2b-instruct | OpenAI 兼容（流式） |
| qvq-max | OpenAI 兼容（流式） |
| qvq-max-latest | OpenAI 兼容（流式） |
| qvq-max-2025-05-15 | OpenAI 兼容（流式） |
| qvq-max-2025-03-25 | OpenAI 兼容（流式） |
| qvq-plus | OpenAI 兼容（流式） |
| qvq-plus-latest | OpenAI 兼容（流式） |
| qvq-plus-2025-05-15 | OpenAI 兼容（流式） |
| qwen-vl-ocr | OpenAI 兼容（流式） |
| qwen-vl-ocr-latest | OpenAI 兼容（流式） |
| qwen-vl-ocr-2025-11-20 | OpenAI 兼容（流式） |
| qwen-vl-ocr-2025-08-28 | OpenAI 兼容（流式） |
| qwen-vl-ocr-2025-04-13 | OpenAI 兼容（流式） |
| qwen-vl-ocr-2024-10-28 | OpenAI 兼容（流式） |
| qwen3-vl-flash-us | OpenAI 兼容（流式） |
| qwen3-vl-flash-2025-10-15-us | OpenAI 兼容（流式） |

### 音频描述生成 (Audio Understanding)

| 模型 ID | 调用模式 |
|---------|----------|
| qwen3-omni-30b-a3b-captioner | OpenAI 兼容 |
| qwen3-omni-captioner | OpenAI 兼容 |

### 视觉问题解决 (Visual Reasoning)

| 模型 ID | 调用模式 |
|---------|----------|
| qvq-max | OpenAI 兼容（流式） |
| qvq-plus | OpenAI 兼容（流式） |
| qwen3.5-plus | OpenAI 兼容（流式） |
| qwen3.5-flash | OpenAI 兼容（流式） |
| qwen3.5-397b-a17b | OpenAI 兼容（流式） |
| qwen3.5-122b-a10b | OpenAI 兼容（流式） |
| qwen3.5-27b | OpenAI 兼容（流式） |
| qwen3.5-35b-a3b | OpenAI 兼容（流式） |
| qwen3-vl-plus | OpenAI 兼容（流式） |
| qwen3-vl-plus-2025-12-19 | OpenAI 兼容（流式） |
| qwen3-vl-plus-2025-09-23 | OpenAI 兼容（流式） |
| qwen3-vl-flash | OpenAI 兼容（流式） |
| qwen3-vl-flash-2025-10-15 | OpenAI 兼容（流式） |
| qwen3-vl-235b-a22b-thinking | OpenAI 兼容（流式） |
| qwen3-vl-32b-thinking | OpenAI 兼容（流式） |
| qwen3-vl-30b-a3b-thinking | OpenAI 兼容（流式） |
| qwen3-vl-8b-thinking | OpenAI 兼容（流式） |
| kimi-k2.5 | OpenAI 兼容（流式） |
| qwen3-vl | OpenAI 兼容（流式） |
| qwen3.5-flash-2026-02-23 | OpenAI 兼容（流式） |
| qwen3.5-plus-2026-02-15 | OpenAI 兼容（流式） |

### 实时多模态对话 (Real-time Multimodal Conversation)

| 模型 ID | 调用模式 |
|---------|----------|
| qwen3.5-omni-realtime | WebSocket |
| qwen3-omni-flash-realtime | WebSocket |
| qwen-omni-turbo-realtime | WebSocket |
| gummy-realtime-v1 | WebSocket |
| qwen3.5-omni-plus-realtime | WebSocket |

## API 调用模式

### 认证方式
推荐使用 **Bearer Token** 认证方式，这是百炼多模态API最常用且官方SDK默认支持的方式。

- 请求头格式：`Authorization: Bearer <your_api_key>`
- 凭据环境变量：`DASHSCOPE_API_KEY`
- 其他认证方式（如AK/SK）在部分底层API中可用，但Bearer Token是多模态场景的首选。

### 服务端点 (Endpoint)
百炼多模态API根据区域和功能使用不同的端点：

- **中国（北京）区域**：
  - OpenAI兼容接口：`https://dashscope.aliyuncs.com/compatible-mode/v1/chat/completions`
  - DashScope原生接口：`https://dashscope.aliyuncs.com/api/v1/services/aigc/multimodal-generation/generation`
  - 多模态嵌入：`https://dashscope.aliyuncs.com/api/v1/services/embeddings/multimodal-embedding/multimodal-embedding`
  - 实时多模态（WebSocket）：`wss://dashscope.aliyuncs.com/api-ws/v1/realtime`

- **国际（新加坡）区域**：
  - OpenAI兼容接口：`https://dashscope-intl.aliyuncs.com/compatible-mode/v1/chat/completions`
  - DashScope原生接口：`https://dashscope-intl.aliyuncs.com/api/v1/services/aigc/multimodal-generation/generation`
  - 实时多模态（WebSocket）：`wss://dashscope-intl.aliyuncs.com/api-ws/v1/realtime`

- **中国（香港）区域**（部分视觉模型）：
  - `https://cn-hongkong.dashscope.aliyuncs.com/compatible-mode/v1/chat/completions`

常见区域包括：`cn-beijing`（北京）、`ap-southeast-1`（新加坡）、`cn-hongkong`（香港）。

### 同步调用（Synchronous）
适用于多模态嵌入生成等快速响应场景：
1. 客户端发送POST请求到指定端点
2. 服务端立即处理并返回完整JSON响应
3. 无需轮询或保持连接

### OpenAI 兼容调用（OpenAI Compatible）
适用于图像/视频理解、音频描述等任务：
1. 使用标准OpenAI SDK（Python/Node.js等）
2. 设置`base_url`为阿里云DashScope的兼容端点
3. 调用`chat.completions.create()`方法，传入含`image_url`、`input_audio`等内容的消息
4. 支持流式（`stream=True`）和非流式两种模式

### WebSocket 实时交互（WebSocket）
适用于实时多模态对话：
1. 客户端通过WebSocket连接到`wss://.../realtime`端点
2. 发送`session.update`事件配置模型、语音、VAD等参数
3. 通过`input_audio_buffer.append`发送音频数据，`input_audio_buffer.commit`提交触发推理
4. 接收`response.text.delta`、`response.audio.delta`等事件获取实时输出
5. 支持VAD自动检测语音边界或手动控制交互流程

## 参数参考

### 生成多模态嵌入 (Generate Multimodal Embedding)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| model | string | 是 | 模型名称，如 qwen3-vl-embedding |
| input | object | 是 | 输入内容，包含text、image、video或多图数组 |
| enable_fusion | boolean | 否 | 是否融合多模态内容为单一嵌入向量 |
| dimension | integer | 否 | 输出向量维度，如1152 |
| res_level | integer | 否 | 多分辨率级别（0-3），仅快照模型支持 |
| max_video_frames | integer | 否 | 最大视频帧数（1-64），默认8 |

### 生成多模态响应 (Generate Multimodal Response)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| model | string | 是 | 模型ID，如 qwen3.5-omni-plus |
| messages | array | 是 | 消息列表，可含text、image_url、input_audio、video_url |
| modalities | array | 是 | 返回模态，必须包含'text'，可选'audio' |
| audio | object | 否 | 音频配置，含voice（如'Tina'）和format（如'wav'） |
| stream | boolean | 是 | 必须为true，启用流式响应 |
| stream_options | object | 否 | 流选项，如{include_usage: true} |
| extra_body | object | 否 | 额外参数，如{enable_thinking: true} |

### 分析图像/视频 (Analyze Image/Video)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| model | string | 是 | 模型ID，如 qwen-vl-max |
| messages | array | 是 | 消息数组，含role和content（text/image/video） |
| vl_high_resolution_images | boolean | 否 | 启用高分辨率图像处理（最高16,384 tokens） |
| fps | number | 否 | 视频帧率（仅DashScope SDK），默认0.5 |
| stream | boolean | 否 | 启用流式输出 |
| incremental_output | boolean | 否 | 启用增量流式输出（仅DashScope SDK） |
| enable_thinking | boolean | 否 | 启用推理模式（默认False） |
| thinking_budget | int | 否 | 推理最大token数，默认81920 |

### 实时多模态对话 (Real-time Multimodal Conversation)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| model | string | 是 | 模型名称，如 qwen3.5-omni-realtime |
| modalities | array | 否 | 输出模态：["TEXT"] 或 ["TEXT", "AUDIO"] |
| voice | string | 否 | 语音名称，默认Tina/Cherry/Chelsie |
| instructions | string | 否 | 系统指令，设定AI角色和目标 |
| enable_input_audio_transcription | boolean | 否 | 启用输入音频转录 |
| turn_detection_type | string | 否 | VAD类型：server_vad 或 semantic_vad |
| turn_detection_threshold | float | 否 | VAD阈值，范围[-1.0, 1.0]，默认0.5 |
| turn_detection_silence_duration_ms | integer | 否 | 语音结束静音时长（200-6000ms），默认800 |
| enable_search | boolean | 否 | 启用网络搜索（仅qwen3.5-omni-realtime） |
| temperature | float | 否 | 采样温度，控制输出多样性 |
| top_p | float | 否 | 核采样概率阈值 |
| max_tokens | integer | 否 | 最大输出token数 |

## 代码示例

### 多模态嵌入生成 - Python - China

```python
import dashscope
import json
import os
from http import HTTPStatus

text = "White sports shoes, lightweight and breathable, suitable for running and daily wear."
image = "https://dashscope.oss-cn-beijing.aliyuncs.com/images/256_1.png"

input_data = [{"text": text, "image": image}]

resp = dashscope.MultiModalEmbedding.call(
    api_key=os.getenv("DASHSCOPE_API_KEY"),
    model="tongyi-embedding-vision-plus-2026-03-06",
    input=input_data,
    dimension=1152
)

if resp.status_code == HTTPStatus.OK:
    result = {
        "status_code": resp.status_code,
        "request_id": getattr(resp, "request_id", ""),
        "output": resp.output,
        "usage": resp.usage
    }
    print(json.dumps(result, ensure_ascii=False, indent=4))
```

### 图像理解（OpenAI兼容） - Python - China

```python
import os
from openai import OpenAI

client = OpenAI(
    api_key=os.getenv("DASHSCOPE_API_KEY"),
    base_url="https://dashscope.aliyuncs.com/compatible-mode/v1"
)

completion = client.chat.completions.create(
    model="qwen3.6-plus",
    messages=[{
        "role": "user",
        "content": [
            {"type": "image_url", "image_url": {"url": "https://help-static-aliyun-doc.aliyuncs.com/file-manage-files/zh-CN/20241022/emyrja/dog_and_girl.jpeg"}},
            {"type": "text", "text": "What is depicted in the image?"}
        ]
    }]
)
print(completion.choices[0].message.content)
```

### 音频描述生成 - Python - China

```python
import os
from openai import OpenAI
import base64

client = OpenAI(
    api_key=os.getenv("DASHSCOPE_API_KEY"),
    base_url="https://dashscope.aliyuncs.com/compatible-mode/v1",
)

def encode_audio(audio_path):
    with open(audio_path, "rb") as f:
        return base64.b64encode(f.read()).decode("utf-8")

audio_file_path = "xxx/ABSOLUTE_PATH/welcome.mp3"
base64_audio = encode_audio(audio_file_path)

completion = client.chat.completions.create(
    model="qwen3-omni-30b-a3b-captioner",
    messages=[{
        "role": "user",
        "content": [{
            "type": "input_audio",
            "input_audio": {"data": f"data:;base64,{base64_audio}"}
        }]
    }]
)
print(completion.choices[0].message.content)
```

### 视觉推理（流式） - Python - China

```python
from openai import OpenAI
import os

client = OpenAI(
    api_key=os.getenv("DASHSCOPE_API_KEY"),
    base_url="https://dashscope.aliyuncs.com/compatible-mode/v1"
)

reasoning_content = ""
answer_content = ""
is_answering = False

completion = client.chat.completions.create(
    model="qvq-max",
    messages=[{
        "role": "user",
        "content": [
            {"type": "image_url", "image_url": {"url": "https://img.alicdn.com/imgextra/i1/O1CN01gDEY8M1W114Hi3XcN_!!6000000002727-0-tps-1024-406.jpg"}},
            {"type": "text", "text": "How do I solve this problem?"}
        ]
    }],
    stream=True
)

print("\n" + "=" * 20 + "Thinking process" + "=" * 20 + "\n")

for chunk in completion:
    if not chunk.choices:
        print("\nUsage:")
        print(chunk.usage)
    else:
        delta = chunk.choices[0].delta
        if hasattr(delta, 'reasoning_content') and delta.reasoning_content is not None:
            print(delta.reasoning_content, end='', flush=True)
            reasoning_content += delta.reasoning_content
        else:
            if delta.content != "" and not is_answering:
                print("\n" + "=" * 20 + "Full response" + "=" * 20 + "\n")
                is_answering = True
            print(delta.content, end='', flush=True)
            answer_content += delta.content
```

### 实时多模态对话（WebSocket） - Python - China

```python
from dashscope.audio.qwen_omni import OmniRealtimeConversation

# Initialize conversation
conversation = OmniRealtimeConversation(model="qwen3.5-omni-realtime", callback=MyCallback())

# Connect to server
conversation.connect()

# Update session settings
conversation.update_session(
    output_modalities=["TEXT", "AUDIO"],
    voice="Tina",
    enable_turn_detection=True,
    turn_detection_type="server_vad"
)

# Append audio data (Base64 encoded)
conversation.append_audio(audio_b64="...base64_encoded_audio...")

# Commit audio to trigger inference
conversation.commit()

# Create response
conversation.create_response(instructions="You are a helpful assistant.")
```

### 图像理解（DashScope SDK） - Java - China

```java
import java.util.Arrays;
import java.util.Collections;
import com.alibaba.dashscope.aigc.multimodalconversation.MultiModalConversation;
import com.alibaba.dashscope.aigc.multimodalconversation.MultiModalConversationParam;
import com.alibaba.dashscope.aigc.multimodalconversation.MultiModalConversationResult;
import com.alibaba.dashscope.common.MultiModalMessage;
import com.alibaba.dashscope.common.Role;
import com.alibaba.dashscope.exception.ApiException;
import com.alibaba.dashscope.exception.NoApiKeyException;
import com.alibaba.dashscope.exception.UploadFileException;
import com.alibaba.dashscope.utils.Constants;

public class Main {
    static {Constants.baseHttpApiUrl="https://dashscope.aliyuncs.com/api/v1";}

    public static void simpleMultiModalConversationCall()
            throws ApiException, NoApiKeyException, UploadFileException {
        MultiModalConversation conv = new MultiModalConversation();
        MultiModalMessage userMessage = MultiModalMessage.builder().role(Role.USER.getValue())
                .content(Arrays.asList(Collections.singletonMap("image", "https://help-static-aliyun-doc.aliyuncs.com/file-manage-files/zh-CN/20241022/emyrja/dog_and_girl.jpeg"),
                        Collections.singletonMap("text", "What is depicted in the image?"))).build();
        MultiModalConversationParam param = MultiModalConversationParam.builder()
                .apiKey(System.getenv("DASHSCOPE_API_KEY"))
                .model("qwen3.6-plus")
                .messages(Arrays.asList(userMessage))
                .build();
        MultiModalConversationResult result = conv.call(param);
        System.out.println(result.getOutput().getChoices().get(0).getMessage().getContent().get(0).get("text"));
    }

    public static void main(String[] args) {
        try {simpleMultiModalConversationCall();} catch (ApiException | NoApiKeyException | UploadFileException e) {System.out.println(e.getMessage());}
        System.exit(0);
    }
}
```

### 多模态响应（带音频） - Node.js - China

```javascript
// npm install openai wav
import OpenAI from "openai"; import { createWriteStream } from 'node:fs'; import { Writer } from 'wav';

async function convertAudio(audioString, audioPath) {
    const wavBuffer = Buffer.from(audioString, 'base64');
    const writer = new Writer({ sampleRate: 24000, channels: 1, bitDepth: 16 });
    const outputStream = createWriteStream(audioPath);
    writer.pipe(outputStream);
    writer.write(wavBuffer); writer.end();
    await new Promise((resolve, reject) => {
        outputStream.on('finish', resolve);
        outputStream.on('error', reject);
    });
    await new Promise(resolve => setTimeout(resolve, 800));
    console.log(`\nAudio file saved to: ${audioPath}`);
}

const openai = new OpenAI({
    apiKey: process.env.DASHSCOPE_API_KEY,
    baseURL: "https://dashscope.aliyuncs.com/compatible-mode/v1"
});

const completion = await openai.chat.completions.create({
    model: "qwen3.5-omni-plus",
    messages: [{"role": "user", "content": "Who are you?"}],
    stream: true,
    stream_options: { include_usage: true },
    modalities: ["text", "audio"],
    audio: { voice: "Tina", format: "wav" }
});

let audioString = ""; console.log("Model response:");
for await (const chunk of completion) {
    if (Array.isArray(chunk.choices) && chunk.choices.length > 0) {
        if (chunk.choices[0].delta.content) process.stdout.write(chunk.choices[0].delta.content);
        if (chunk.choices[0].delta.audio && chunk.choices[0].delta.audio["data"]) audioString += chunk.choices[0].delta.audio["data"];
    }
}
convertAudio(audioString, "audio_assistant.wav");
```

### 实时交互（纯WebSocket） - Python - China

```python
import json, websocket, os
API_KEY = os.getenv("DASHSCOPE_API_KEY")
API_URL = "wss://dashscope.aliyuncs.com/api-ws/v1/realtime?model=qwen3.5-omni-plus-realtime"
headers = ["Authorization: Bearer " + API_KEY]
def on_open(ws): print(f"Connected: {API_URL}")
def on_message(ws, msg): print("Recv:", json.loads(msg))
def on_error(ws, err): print("Error:", err)
ws = websocket.WebSocketApp(API_URL, header=headers, on_open=on_open, on_message=on_message, on_error=on_error)
ws.run_forever()
```

## 常见问题

Q: 如何选择合适的多模态模型？
A: 根据任务类型选择：嵌入任务用qwen3-vl-embedding系列；图像理解用qwen-vl-max或qwen3.6-plus；实时对话用qwen3.5-omni-realtime；音频理解用qwen3-omni-captioner；复杂推理用qvq-max或qwen3-vl-thinking系列。

Q: 多模态API支持哪些输入格式？
A: 文本直接传入字符串；图像支持URL或Base64编码；视频支持URL（自动抽帧）；音频支持URL、Base64或本地文件路径（需先编码）。实时对话中音频需为PCM_16000HZ_MONO_16BIT格式。

Q: 如何处理流式响应中的推理过程和最终答案？
A: 在视觉推理模型中，流式响应包含`reasoning_content`（推理过程）和`content`（最终答案）两个字段。客户端需分别处理：先显示推理过程，再显示最终答案。

Q: 实时多模态对话中的VAD模式有什么区别？
A: `server_vad`基于声学特征检测语音活动，适合一般场景；`semantic_vad`基于语义过滤填充词和噪音，仅qwen3.5-omni-realtime支持，适合嘈杂环境；手动模式需显式调用commit触发响应。

Q: 多模态输入的token如何计算？
A: 文本按常规token计算；图像按分辨率计费（如32×32像素=1 token）；视频按帧数和每帧分辨率计算；音频按时长计算（如1秒=12.5 tokens）。具体规则因模型而异，详见各模型计费说明。

## 计费说明

### 计费模式
多模态API主要采用**按token计费**模式，部分功能（如多模态嵌入）采用**按请求计费**。实时对话按实际使用的输入/输出token数量计费。

### 价格参考

| 模型/规格 | 输入价格 | 输出价格 | 其他费用 |
|-----------|---------|---------|---------|
| qwen3-vl-embedding | 0.002 元/千tokens | 0.002 元/千tokens | |
| qwen2.5-vl-embedding | 0.001 元/千tokens | 0.001 元/千tokens | |
| tongyi-embedding-vision-plus-2026-03-06 | 0.0015 元/千tokens | 0.0015 元/千tokens | |
| qwen3.5-omni-plus | 7 tokens per second of audio | 12.5 tokens per second of audio | 1 token per 32×32 pixels for images |
| qwen3.6-plus | 0.002 元/千tokens | 0.004 元/千tokens | |
| qwen-vl-max | 0.003 元/千tokens | 0.006 元/千tokens | |
| qwen3-omni-30b-a3b-captioner | 0.002 元/千tokens | 0.006 元/千tokens | |
| qvq-max | 0.005 元/千tokens | 0.010 元/千tokens | |
| qwen3.5-omni-realtime | 0.008 元/千tokens | 0.012 元/千tokens | |

### 免费额度
大多数多模态模型提供**每月100万tokens免费额度**。新用户还可获得函数计算和模型工作室的额外免费配额。

### 用量限制
- QPS限制：通常为100 QPS，实时对话为10 QPS
- 单次请求最大token数：8K tokens
- 音频限制：单次最大40分钟，文件大小≤10MB（Base64/本地），≤1GB（URL）
- 视频限制：最大64帧，高分辨率图像可能受token上限约束

### 计费注意事项
- 融合嵌入按总输入token计费，多图输入按多张图像计算token
- 视频处理按抽帧数量计费，高分辨率图像成本更高
- 音频不足1秒按1秒计算，实时对话响应时间超过1秒可能产生额外费用
- Web搜索和工具调用互斥，Web搜索按独立策略计费
- 推理过程（thinking_content）按输出token计费