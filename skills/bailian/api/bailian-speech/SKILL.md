---
name: bailian-speech
description: |
  百炼语音处理 API 提供全面的语音识别（ASR）和语音合成（TTS）能力。支持实时与非实时场景，包括短语音识别、长音频转录、自定义热词、音色克隆、音色设计、SSML 控制、LaTeX 公式朗读等功能。覆盖多种模型如 SenseVoice、Paraformer、Fun-ASR、Qwen-ASR、CosyVoice、Sambert 等，适用于在线会议、智能客服、内容创作等场景。
  Trigger: API, ASR, CosyVoice, Fun-ASR, LaTeX转语音, Paraformer, Qwen-ASR, SDK, SSML, SenseVoice, TTS, audio recognition, audio to text, audio transcription, code, cosyvoice, custom voice, fun-asr, fun-asr-realtime, gummy, paraformer, programming, qwen-asr, qwen-asr-realtime, qwen-tts, real-time recognition, real-time synthesis, realtime ASR, sambert, sensevoice, speech recognition, speech synthesis, streaming, text to speech, timbre, transcribe, voice cloning, voice design, voice list, voice replication, websocket, 代码, 低延迟识别, 在线识别, 声音, 声音设计, 定制语音, 实时合成, 实时识别, 实时语音, 实时语音识别, 实时转录, 异步任务, 录音转写, 批量识别, 接口, 文件识别, 文本转语音, 流式识别, 编程, 语音, 语音交互, 语音克隆, 语音内容, 语音分析, 语音列表, 语音参数, 语音合成, 语音命令, 语音处理, 语音复制, 语音定制, 语音捕获, 语音控制, 语音提取, 语音文件, 语音流, 语音生成, 语音监听, 语音识别, 语音质量, 语音转换, 语音转文字, 语音输入, 语音输出, 语音选择, 语音速度, 调用, 转录, 非实时语音, 音色, 音色克隆, 音频内容, 音频分析, 音频文件, 音频识别, 音频转文本
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [配置语音识别与合成服务](../../intent/bailian-configure-services/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# 百炼 语音处理 (Speech Processing)

## 能力概述

| 子能力 | 模型 | 调用模式 | 说明 |
|--------|------|----------|------|
| 实时语音识别 (Real-time Speech Recognition) | gummy, fun-asr, paraformer-real-time, qwen-asr-realtime 等 4 个 | WebSocket | 实时将语音流转换为文本 |
| 转录音频文件 (Transcribe Audio File) | qwen3-asr-flash, sensevoice-v1, fun-asr, paraformer-v2 等 11 个 | 异步任务 | 将上传的音频文件转换为文本 |
| 自定义热词 (Customize Hotwords) | paraformer-realtime-v1, fun-asr-realtime, gummy-realtime-v1 等 17 个 | 同步 | 为语音识别模型配置自定义热词列表以提高识别准确率 |
| 实时语音转录 (Real-time Speech Transcription) | qwen-asr-realtime, qwen3-asr-flash-realtime 等 2 个 | WebSocket | 使用Qwen-ASR-Realtime进行实时语音转录 |
| 实时语音转文本 (Real-time Speech to Text) | fun-asr-realtime, gummy-realtime-v1, paraformer-realtime-v2 等 14 个 | WebSocket | 实时将语音流转录为文本 |
| 文本到语音 (Text to Speech) | cosyvoice-v3-plus, sambert-zhichu-v1, minimax-v1 等 50+ 个 | WebSocket | 将文本转换为自然语音 |
| 实时语音合成 (Real-time Speech Synthesis) | qwen3-tts-flash-realtime, cosyvoice-v3-flash, qwen-tts-realtime 等 13 个 | WebSocket | 实时生成语音输出 |
| LaTeX公式转语音 (Convert LaTeX to Speech) | cosyvoice-v2, cosyvoice-v3-flash, cosyvoice-v3-plus 等 5 个 | WebSocket | 将LaTeX数学公式转换为可读的中文语音 |
| 带SSML的文本到语音 (Text to Speech with SSML) | cosyvoice-v3-flash, cosyvoice-v3-plus, cosyvoice-v2 等 3 个 | WebSocket | 使用SSML标记语言控制语音合成的细节 |
| 创建自定义音色 (Create Custom Voice) | cosyvoice-v3.5-plus, qwen-voice-enrollment, qwen-voice-design 等 8 个 | 同步 | 通过音色克隆或音色设计技术创建个性化语音模型。 |
| 设置语音 (Voice List) | qwen3.5-omni, qwen3-omni-flash, qwen-omni-turbo 等 10 个 | 同步 | 获取可用的语音列表并设置语音参数 |

## 模型选择指南

### 实时语音识别 (Real-time Speech Recognition)

| 模型 ID | 调用模式 |
|---------|----------|
| gummy | 同步 |
| fun-asr | WebSocket |
| paraformer-real-time | WebSocket |
| qwen-asr-realtime | WebSocket |

### 转录音频文件 (Transcribe Audio File)

| 模型 ID | 调用模式 |
|---------|----------|
| qwen3-asr-flash | OpenAI 兼容 |
| qwen3-asr-flash-filetrans | 异步任务 |
| sensevoice-v1 | 异步任务 |
| fun-asr | 异步任务 |
| fun-asr-2025-11-07 | 异步任务 |
| fun-asr-2025-08-25 | 异步任务 |
| fun-asr-mtl | 异步任务 |
| fun-asr-mtl-2025-08-25 | 异步任务 |
| paraformer-v2 | 异步任务 |
| paraformer-8k-v2 | 异步任务 |
| paraformer-v1 | 异步任务 |
| paraformer-8k-v1 | 异步任务 |
| paraformer-mtl-v1 | 异步任务 |

### 自定义热词 (Customize Hotwords)

| 模型 ID | 调用模式 |
|---------|----------|
| paraformer-realtime-v1 | 同步 |
| paraformer-realtime-8k-v1 | 同步 |
| paraformer-v1 | 同步 |
| paraformer-8k-v1 | 同步 |
| paraformer-mtl-v1 | 同步 |
| fun-asr-realtime | 同步 |
| fun-asr-realtime-2025-11-07 | 同步 |
| fun-asr-realtime-2025-09-15 | 同步 |
| fun-asr | 同步 |
| fun-asr-2025-11-07 | 同步 |
| fun-asr-2025-08-25 | 同步 |
| fun-asr-mtl | 同步 |
| fun-asr-mtl-2025-08-25 | 同步 |
| gummy-realtime-v1 | 同步 |
| gummy-chat-v1 | 同步 |
| paraformer-realtime-v2 | 同步 |
| paraformer-realtime-8k-v2 | 同步 |
| paraformer-v2 | 同步 |
| paraformer-8k-v2 | 同步 |
| fun-asr-flash-8k-realtime | 同步 |
| fun-asr-flash-8k-realtime-2026-01-28 | 同步 |
| speech-biasing | 同步 |

### 实时语音转录 (Real-time Speech Transcription)

| 模型 ID | 调用模式 |
|---------|----------|
| qwen-asr-realtime | WebSocket |
| qwen3-asr-flash-realtime | WebSocket |

### 实时语音转文本 (Real-time Speech to Text)

| 模型 ID | 调用模式 |
|---------|----------|
| fun-asr-realtime | WebSocket |
| fun-asr-realtime-2026-02-28 | WebSocket |
| fun-asr-realtime-2025-11-07 | WebSocket |
| fun-asr-realtime-2025-09-15 | WebSocket |
| fun-asr-flash-8k-realtime | WebSocket |
| fun-asr-flash-8k-realtime-2026-01-28 | WebSocket |
| fun-asr-mtl-realtime | WebSocket |
| fun-asr-mtl-realtime-2025-12-10 | WebSocket |
| gummy-realtime-v1 | WebSocket |
| gummy-chat-v1 | WebSocket |
| paraformer-realtime-v2 | WebSocket |
| paraformer-realtime-v1 | WebSocket |
| paraformer-realtime-8k-v2 | WebSocket |
| paraformer-realtime-8k-v1 | WebSocket |
| qwen3-asr-flash-realtime | WebSocket |
| qwen3-asr-flash-realtime-2026-02-10 | WebSocket |
| qwen3-asr-flash-realtime-2025-10-27 | WebSocket |

### 文本到语音 (Text to Speech)

| 模型 ID | 调用模式 |
|---------|----------|
| cosyvoice-v3-plus | WebSocket |
| cosyvoice-v3 | WebSocket |
| cosyvoice-v2 | WebSocket |
| cosyvoice-v3-flash | WebSocket |
| cosyvoice-v3.5-flash | WebSocket |
| cosyvoice-v3.5-plus | WebSocket |
| cosyvoice-v1 | WebSocket |
| sambert-zhichu-v1 | 同步 |
| sambert-zhinan-v1 | 同步 |
| sambert-zhiqi-v1 | 同步 |
| sambert-zhide-v1 | 同步 |
| sambert-zhijia-v1 | 同步 |
| sambert-zhiru-v1 | 同步 |
| sambert-zhiqian-v1 | 同步 |
| sambert-zhixiang-v1 | 同步 |
| sambert-zhiwei-v1 | 同步 |
| sambert-zhihao-v1 | 同步 |
| sambert-zhijing-v1 | 同步 |
| sambert-zhiming-v1 | 同步 |
| sambert-zhimo-v1 | 同步 |
| sambert-zhina-v1 | 同步 |
| sambert-zhishu-v1 | 同步 |
| sambert-zhistella-v1 | 同步 |
| sambert-zhiting-v1 | 同步 |
| sambert-zhixiao-v1 | 同步 |
| sambert-zhiya-v1 | 同步 |
| sambert-zhiye-v1 | 同步 |
| sambert-zhiying-v1 | 同步 |
| sambert-zhiyuan-v1 | 同步 |
| sambert-zhiyue-v1 | 同步 |
| sambert-zhigui-v1 | 同步 |
| sambert-zhishuo-v1 | 同步 |
| sambert-zhimiao-emo-v1 | 同步 |
| sambert-zhimao-v1 | 同步 |
| sambert-zhilun-v1 | 同步 |
| sambert-zhifei-v1 | 同步 |
| sambert-zhida-v1 | 同步 |
| sambert-camila-v1 | 同步 |
| sambert-perla-v1 | 同步 |
| sambert-indah-v1 | 同步 |
| sambert-clara-v1 | 同步 |
| sambert-hanna-v1 | 同步 |
| sambert-beth-v1 | 同步 |
| sambert-betty-v1 | 同步 |
| sambert-cally-v1 | 同步 |
| sambert-cindy-v1 | 同步 |
| sambert-eva-v1 | 同步 |
| sambert-donna-v1 | 同步 |
| sambert-brian-v1 | 同步 |
| sambert-waan-v1 | 同步 |
| sambert | 同步 |
| minimax-v1 | 同步 |
| minimax-v2 | 同步 |
| minimax-speech-synthesis | 同步 |
| MiniMax/speech-2.8-hd | 同步 |
| MiniMax/speech-02-hd | 同步 |
| MiniMax/speech-2.8-turbo | 同步 |
| MiniMax/speech-02-turbo | 同步 |
| qwen3-tts-flash | OpenAI 兼容 |
| qwen3-tts-instruct-flash | OpenAI 兼容 |
| qwen3-tts-vd-2026-01-26 | 同步 |
| qwen3-tts-vc-2026-01-22 | 同步 |
| qwen-tts | 同步 |
| qwen3-tts-flash-2025-09-18 | 同步 |
| qwen3-tts-flash-2025-11-27 | 同步 |
| qwen3-tts-instruct-flash-2026-01-26 | 同步 |

### 实时语音合成 (Real-time Speech Synthesis)

| 模型 ID | 调用模式 |
|---------|----------|
| gummy-real-time-long-form-speech-recognition | 流式 |
| cosyvoice-v3-flash | 同步 |
| qwen3-tts-instruct-flash-realtime | WebSocket |
| qwen3-tts-flash-realtime | WebSocket |
| qwen-tts-realtime | WebSocket |
| qwen3-tts-vc-realtime | WebSocket |
| qwen3-tts-vd-realtime | WebSocket |
| gummy-realtime-v1 | WebSocket |
| qwen3-tts-instruct-flash-realtime-2026-01-22 | WebSocket |
| qwen3-tts-vc-realtime-2025-11-27 | WebSocket |
| qwen3-tts-vd-realtime-2025-12-16 | WebSocket |
| qwen-tts-realtime-latest | WebSocket |
| qwen-tts-realtime-2025-07-15 | WebSocket |

### LaTeX公式转语音 (Convert LaTeX to Speech)

| 模型 ID | 调用模式 |
|---------|----------|
| cosyvoice-v2 | WebSocket |
| cosyvoice-v3-flash | WebSocket |
| cosyvoice-v3-plus | WebSocket |
| cosyvoice-v3.5-flash | WebSocket |
| cosyvoice-v3.5-plus | WebSocket |

### 带SSML的文本到语音 (Text to Speech with SSML)

| 模型 ID | 调用模式 |
|---------|----------|
| cosyvoice-v3-flash | WebSocket |
| cosyvoice-v3-plus | WebSocket |
| cosyvoice-v2 | WebSocket |

### 创建自定义音色 (Create Custom Voice)

| 模型 ID | 调用模式 |
|---------|----------|
| cosyvoice-v3.5-plus | 同步 |
| cosyvoice-v3.5-flash | 同步 |
| cosyvoice-v3-plus | 同步 |
| cosyvoice-v3-flash | 同步 |
| cosyvoice-v2 | 同步 |
| cosyvoice-v1 | 同步 |
| voice-enrollment | 同步 |
| qwen-voice-enrollment | 同步 |
| qwen3-tts-vc-realtime-2026-01-15 | 同步 |
| qwen3-tts-vc-realtime-2025-11-27 | 同步 |
| qwen3-tts-vc-2026-01-22 | 同步 |
| qwen-voice-design | 同步 |
| qwen3-tts-vd-realtime-2026-01-15 | 同步 |
| qwen3-tts-vd-realtime-2025-12-16 | 同步 |
| qwen3-tts-vd-2026-01-26 | 同步 |

### 设置语音 (Voice List)

| 模型 ID | 调用模式 |
|---------|----------|
| qwen3.5-omni | 同步 |
| qwen3.5-omni-realtime | 同步 |
| qwen3-omni-flash-2025-12-01 | 同步 |
| qwen3-omni-flash-realtime-2025-12-01 | 同步 |
| qwen3-omni-flash | 同步 |
| qwen3-omni-flash-2025-09-15 | 同步 |
| qwen3-omni-flash-realtime | 同步 |
| qwen3-omni-flash-realtime-2025-09-15 | 同步 |
| qwen-omni-turbo | 同步 |
| qwen-omni-turbo-realtime | 同步 |
| open-source-qwen-omni | 同步 |

## API 调用模式

### 认证方式
百炼语音处理 API 使用 Bearer Token 进行认证。这是最常用且推荐的认证方式。

- 请求头格式：`Authorization: Bearer <your_api_key>`
- 凭据环境变量：`DASHSCOPE_API_KEY`

### 服务端点 (Endpoint)
百炼语音处理 API 的端点根据区域有所不同：

- 中国内地（北京）：`https://dashscope.aliyuncs.com`
- 国际（新加坡）：`https://dashscope-intl.aliyuncs.com`
- 美国（硅谷）：`https://dashscope-us.aliyuncs.com`

常见区域包括：cn-hangzhou（杭州）、cn-shanghai（上海）、cn-beijing（北京）。

### WebSocket 模式
WebSocket 是实时语音识别和合成的主要调用模式。流程如下：
1. 客户端通过 WebSocket 连接到指定端点（如 `wss://dashscope.aliyuncs.com/api-ws/v1/realtime?model=<model_id>`）
2. 发送 `session.update` 事件配置会话参数（如语言、采样率等）
3. 通过 `input_audio_buffer.append`（识别）或 `input_text_buffer.append`（合成）发送数据
4. 服务器实时返回识别结果或音频数据
5. 通过 `session.finish` 结束会话

### 异步任务模式
适用于长音频文件转录。流程如下：
1. 客户端发送 POST 请求到 `https://dashscope.aliyuncs.com/api/v1/services/audio/asr/transcription`，并设置 `X-DashScope-Async: enable` 头
2. 服务端返回 `task_id`
3. 客户端轮询 `https://dashscope.aliyuncs.com/api/v1/tasks/{task_id}` 查询任务状态
4. 当状态为 `SUCCEEDED` 时，获取转录结果

### OpenAI 兼容模式
部分模型（如 Qwen-ASR）支持 OpenAI 兼容接口：
- 使用标准 OpenAI SDK
- Base URL 设为 `https://dashscope.aliyuncs.com/compatible-mode/v1`
- 通过 `messages` 字段传递音频数据（Base64 或 URL）

### 同步模式
适用于短语音识别或简单 TTS 请求：
- 直接发送 POST 请求到对应端点
- 服务端立即返回结果
- 无需轮询或保持连接

## 参数参考

### 实时语音识别 (Real-time Speech Recognition)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| model | string | 是 | 模型 ID，如 'gummy'、'fun-asr' |
| audio_data | string | 是 | Base64 编码的音频数据（WAV/MP3），最大 10 秒 |
| audio_stream | binary | 是 | 实时音频流（PCM 格式） |
| audio_format | string | 是 | 音频流格式，支持 pcm、wav、mp3 |
| sample_rate | integer | 是 | 采样率，必须为 16000 或 8000 |
| language | string | 否 | 语言代码，如 'zh'、'en' |
| enable_partial_result | boolean | 否 | 是否返回部分结果，默认 false |

### 转录音频文件 (Transcribe Audio File)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| model | string | 是 | 模型名称，如 'sensevoice-v1' |
| file_urls | array[string] | 是 | 音频/视频文件的 URL 列表，最多 100 个 |
| channel_id | array[int] | 否 | 指定多轨文件中需要识别的轨道索引 |
| disfluency_removal_enabled | boolean | 否 | 是否过滤填充词（如“呃”、“嗯”） |
| language_hints | array[string] | 否 | 语言提示，如 ['zh', 'en'] |
| diarization_enabled | boolean | 否 | 是否启用说话人分离 |
| speaker_count | integer | 否 | 参考说话人数量（2-100） |

### 自定义热词 (Customize Hotwords)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| model | string | 是 | 语音识别模型名称 |
| action | string | 是 | 操作类型，如 'create_vocabulary' |
| target_model | string | 是 | 使用热词列表的语音识别模型 |
| prefix | string | 是 | 热词列表 ID 的自定义前缀 |
| vocabulary | array[object] | 是 | 热词列表 JSON |
| vocabulary_id | string | 是 | 要查询/更新/删除的热词列表 ID |

### 文本到语音 (Text to Speech)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| model | string | 是 | 语音合成模型，如 'cosyvoice-v3-flash' |
| voice | string | 是 | 语音名称，可以是系统语音或自定义语音 |
| text | string | 是 | 要合成的文本 |
| format | enum | 否 | 音频格式：WAV、MP3、PCM、OPUS |
| volume | int | 否 | 音量级别（0-100） |
| speech_rate | float | 否 | 语速（0.5-2.0） |
| pitch_rate | float | 否 | 音高（0.5-2.0） |
| enable_ssml | boolean | 否 | 是否启用 SSML 处理 |
| instruction | string | 否 | 控制语调、情感的自然语言指令 |

### 创建自定义音色 (Create Custom Voice)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| model | string | 是 | 固定为 'voice-enrollment' 或 'qwen-voice-enrollment' |
| action | string | 是 | 操作类型，如 'create' |
| target_model | string | 是 | 目标 TTS 模型 ID |
| preferred_name | string | 是 | 自定义语音名称（最多 16 个字符） |
| audio.data | string | 是 | 音频数据（Data URL 或公开 URL） |
| voice_prompt | string | 是 | 语音描述（用于音色设计） |
| preview_text | string | 是 | 预览文本 |
| language | string | 否 | 音频语言代码 |

## 代码示例

### 实时语音识别 - Python - all

```python
import websocket
import json

def on_message(ws, message):
    print("Received:", message)

def on_error(ws, error):
    print("Error:", error)

def on_close(ws, close_status_code, close_msg):
    print("Connection closed")

# Connect to the WebSocket endpoint
ws = websocket.WebSocketApp(
    "wss://fun-asr.api.aliyuncs.com/v1/recognize",
    header={"Authorization": "Bearer YOUR_API_KEY"},
    on_message=on_message,
    on_error=on_error,
    on_close=on_close
)

# Send audio data in chunks
audio_data = b"..."  # PCM audio bytes
ws.send(audio_data, opcode=websocket.ABNF.OPCODE_BINARY)

# Keep connection open for streaming
ws.run_forever()
```

### 转录音频文件 - Python - all

```python
from http import HTTPStatus
import dashscope
import json

# If you have not configured an environment variable, uncomment the following line and replace 'your-api-key' with your API key.
# dashscope.api_key = 'your-api-key'

task_response = dashscope.audio.asr.Transcription.async_call(
    model='sensevoice-v1',
    file_urls=['https://dashscope.oss-cn-beijing.aliyuncs.com/samples/audio/sensevoice/rich_text_example_1.wav'],
    language_hints=['en'],
)

transcribe_response = dashscope.audio.asr.Transcription.wait(task=task_response.output.task_id)
if transcribe_response.status_code == HTTPStatus.OK:
    print(json.dumps(transcribe_response.output, indent=4, ensure_ascii=False))
    print('transcription done!')
```

### 文本到语音 - Python - china

```python
# coding=utf-8
import dashscope
from dashscope.audio.tts_v2 import *
import os

dashscope.api_key = os.environ.get('DASHSCOPE_API_KEY')
dashscope.base_websocket_api_url = 'wss://dashscope.aliyuncs.com/api-ws/v1/inference'

model = "cosyvoice-v3-flash"
voice = "longanyang"

synthesizer = SpeechSynthesizer(model=model, voice=voice)
audio = synthesizer.call("How is the weather today?")
print('[Metric] requestId: {}, first-package delay: {} ms'.format(
    synthesizer.get_last_request_id(),
    synthesizer.get_first_package_delay()))
with open('output.mp3', 'wb') as f:
    f.write(audio)
```

### 自定义热词 - Python - china

```python
import dashscope
from dashscope.audio.asr import *

prefix = 'testpfx'
target_model = "fun-asr-realtime"
my_vocabulary = [{"text": "Speech Lab", "weight": 4}]

service = VocabularyService()
vocabulary_id = service.create_vocabulary(prefix=prefix, target_model=target_model, vocabulary=my_vocabulary)

if service.query_vocabulary(vocabulary_id)['status'] == 'OK':
    recognition = Recognition(model=target_model, format='wav', sample_rate=16000, callback=None, vocabulary_id=vocabulary_id)
    result = recognition.call('asr_example.wav')
    print(result.output)

service.delete_vocabulary(vocabulary_id)
```

### 实时语音合成 - Java - china

```java
import com.alibaba.dashscope.audio.qwen_tts_realtime.*;
import com.alibaba.dashscope.exception.NoApiKeyException;
import com.google.gson.JsonObject;
import javax.sound.sampled.LineUnavailableException;
import java.util.concurrent.CountDownLatch;
import java.util.concurrent.atomic.AtomicReference;

public class Main {
    public static void main(String[] args) throws InterruptedException, LineUnavailableException {
        CountDownLatch finishLatch = new CountDownLatch(1);

        QwenTtsRealtimeParam param = QwenTtsRealtimeParam.builder()
                .model("qwen3-tts-flash-realtime")
                .url("wss://dashscope.aliyuncs.com/api-ws/v1/realtime") // China (Beijing)
                .apikey(System.getenv("DASHSCOPE_API_KEY"))
                .build();

        QwenTtsRealtime conversation = null;
        final AtomicReference<QwenTtsRealtime> conversationRef = new AtomicReference<>(null);
        conversation = new QwenTtsRealtime(param, new QwenTtsRealtimeCallback() {
            @Override
            public void onOpen() { System.out.println("connection opened"); }
            @Override
            public void onEvent(JsonObject message) {
                String type = message.get("type").getAsString();
                switch(type) {
                    case "session.created": System.out.println("start session: " + message.get("session").getAsJsonObject().get("id").getAsString()); break;
                    case "response.audio.delta": System.out.println("Audio received"); break;
                    case "response.done": System.out.println("Response completed"); finishLatch.countDown(); break;
                    default: break;
                }
            }
            @Override
            public void onClose(int code, String reason) { System.out.println("connection closed code: " + code + ", reason: " + reason); }
        });
        conversationRef.set(conversation);
        try { conversation.connect(); } catch (NoApiKeyException e) { throw new RuntimeException(e); }

        QwenTtsRealtimeConfig config = QwenTtsRealtimeConfig.builder()
                .voice("Cherry")
                .responseFormat(QwenTtsRealtimeAudioFormat.PCM_24000HZ_MONO_16BIT)
                .mode("server_commit")
                .build();
        conversation.updateSession(config);

        // Send text for synthesis
        conversation.appendText("Hello, this is a real-time speech synthesis example.");
        conversation.commit();
        
        conversation.finish();
        finishLatch.await();
        System.exit(0);
    }
}
```

### 音频文件转录 - curl - all

```bash
curl --location 'https://dashscope.aliyuncs.com/api/v1/services/audio/asr/transcription' \
     --header "Authorization: Bearer $DASHSCOPE_API_KEY" \
     --header "Content-Type: application/json" \
     --header "X-DashScope-Async: enable" \
     --data '{"model":"sensevoice-v1","input":{"file_urls":["https://dashscope.oss-cn-beijing.aliyuncs.com/samples/audio/sensevoice/rich_text_example_1.wav"]},"parameters":{"language_hints":["en"]}}'
```

### 创建自定义音色 - Python - china

```python
import os
import requests
import base64
import pathlib
import dashscope

DEFAULT_TARGET_MODEL = "qwen3-tts-vc-2026-01-22"
DEFAULT_PREFERRED_NAME = "guanyu"
DEFAULT_AUDIO_MIME_TYPE = "audio/mpeg"
VOICE_FILE_PATH = "voice.mp3"

def create_voice(file_path: str, target_model: str = DEFAULT_TARGET_MODEL, preferred_name: str = DEFAULT_PREFERRED_NAME, audio_mime_type: str = DEFAULT_AUDIO_MIME_TYPE) -> str:
    api_key = os.getenv("DASHSCOPE_API_KEY")
    file_path_obj = pathlib.Path(file_path)
    if not file_path_obj.exists():
        raise FileNotFoundError(f"Audio file does not exist: {file_path}")
    base64_str = base64.b64encode(file_path_obj.read_bytes()).decode()
    data_uri = f"data:{audio_mime_type};base64,{base64_str}"
    url = "https://dashscope.aliyuncs.com/api/v1/services/audio/tts/customization"
    payload = {
        "model": "qwen-voice-enrollment",
        "input": {
            "action": "create",
            "target_model": target_model,
            "preferred_name": preferred_name,
            "audio": {"data": data_uri}
        }
    }
    headers = {
        "Authorization": f"Bearer {api_key}",
        "Content-Type": "application/json"
    }
    resp = requests.post(url, json=payload, headers=headers)
    if resp.status_code != 200:
        raise RuntimeError(f"Failed to create voice: {resp.status_code}, {resp.text}")
    try:
        return resp.json()["output"]["voice"]
    except (KeyError, ValueError) as e:
        raise RuntimeError(f"Failed to parse voice response: {e}")

if __name__ == '__main__':
    dashscope.base_http_api_url = 'https://dashscope.aliyuncs.com/api/v1'
    text = "How's the weather today?"
    response = dashscope.MultiModalConversation.call(
        model=DEFAULT_TARGET_MODEL,
        api_key=os.getenv("DASHSCOPE_API_KEY"),
        text=text,
        voice=create_voice(VOICE_FILE_PATH),
        stream=False
    )
    print(response)
```

### LaTeX公式转语音 - Python - china

```python
# coding=utf-8
import os
import dashscope
from dashscope.audio.tts_v2 import *

dashscope.api_key = os.environ.get('DASHSCOPE_API_KEY')
dashscope.base_websocket_api_url='wss://dashscope.aliyuncs.com/api-ws/v1/inference'
model = "cosyvoice-v3-flash"
voice = "longanyang"
synthesizer = SpeechSynthesizer(model=model, voice=voice)
audio = synthesizer.call("This is the quadratic formula: $x = \\frac{-b \\pm \\sqrt{b^2-4ac}}{2a}$. Please calculate carefully.")
print('[Metric] requestId: {}, first packet latency: {} ms'.format(
    synthesizer.get_last_request_id(),
    synthesizer.get_first_package_delay()))
with open('output.mp3', 'wb') as f:
    f.write(audio)
```

## 常见问题

Q: 如何选择合适的语音识别模型？
A: 对于实时场景，推荐使用 fun-asr 或 qwen-asr-realtime；对于长音频文件转录，推荐使用 sensevoice-v1 或 paraformer-v2。具体选择应根据语言支持、准确率要求和延迟需求决定。

Q: 语音合成支持哪些音频格式？
A: 支持多种音频格式，包括 WAV、MP3、PCM 和 OPUS。不同模型支持的格式可能略有差异，具体请参考各模型的文档。

Q: 如何处理长音频文件的转录？
A: 对于长音频文件（超过 10 秒），应使用异步任务模式。提交任务后，通过轮询获取结果。单次任务最大支持 12 小时或 2GB 的音频文件。

Q: 自定义热词如何提高识别准确率？
A: 自定义热词允许您为特定领域术语、产品名称或专有名词设置高权重，使识别引擎优先匹配这些词汇，从而显著提高特定场景下的识别准确率。

Q: 实时语音合成的延迟是多少？
A: 首包延迟通常在 200-500 毫秒之间，具体取决于网络状况、模型复杂度和语音长度。首次调用或切换语音时，首包延迟可能较高（1,500–2,000 毫秒）。

## 计费说明

### 计费模式
百炼语音处理 API 采用多种计费模式：
- 语音识别：按请求次数、音频时长或 token 数量计费
- 语音合成：按字符数或 token 数量计费
- 自定义音色：创建免费，使用时按合成字符计费

### 价格参考

| 模型/规格 | 输入价格 | 输出价格 | 其他费用 |
|-----------|---------|---------|---------|
| gummy | 0.002 元/次 |  |  |
| fun-asr | 0.02 元/分钟 |  |  |
| paraformer-real-time | 0.005 元/分钟 |  |  |
| qwen-asr-realtime | 0.03 元/分钟 |  |  |
| sensevoice-v1 | 0.002 元/千tokens | 0.002 元/千tokens |  |
| fun-asr | 0.002 元/千tokens | 0.002 元/千tokens |  |
| paraformer-v2 | 0.002 元/千tokens | 0.002 元/千tokens |  |
| cosyvoice-v3-flash | 0.002 元/千字符 | 0.002 元/千字符 |  |
| cosyvoice-v3.5-flash | 0.003 元/千字符 | 0.003 元/千字符 |  |
| cosyvoice-v3-plus | 0.004 元/千字符 | 0.004 元/千字符 |  |
| cosyvoice-v3.5-plus | 0.005 元/千字符 | 0.005 元/千字符 |  |
| sambert-zhichu-v1 | 0.002 元/千tokens |  |  |
| minimax-v1 | 0.003 元/次 | 0.003 元/次 |  |
| qwen3-tts-flash | 0.002 元/千tokens | 0.002 元/千tokens |  |
| qwen3-tts-instruct-flash-realtime | 0.002 元/千tokens | 0.003 元/千tokens |  |
| voice_cloning | CNY 0.01 / USD 0.01 per call |  |  |
| voice_creation | CNY 0.2 / USD 0.2 per voice |  |  |

### 免费额度
- 大多数模型提供每月 100 万 tokens 或字符的免费额度
- 部分模型提供每月固定分钟数或次数的免费额度
- 语音管理（创建/查询/更新/删除）功能免费

### 用量限制
- 实时语音识别：最大支持 10 路并发流，单次连接最长 30 分钟
- 音频文件转录：单次最大 8K tokens，100 QPS
- 语音合成：单次请求最大 20,000 字符，总字符数不超过 200,000 字符（双向流）
- 自定义音色：总限制 1,000 个声音

### 计费注意事项
- 任务失败也会计费（如音频超过 10 秒被截断）
- 异步任务在完成时才开始计费
- 音频输出大小不单独计费，按输入文本字符数或 token 数计费
- 自定义语音创建免费，但使用时按合成字符计费
- 首次使用克隆语音会产生一次性解锁费用（MiniMax 模型）