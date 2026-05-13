---
name: bailian-translation
description: |
  百炼翻译 API 提供全面的多语言翻译能力，包括文本翻译、实时语音翻译、音视频文件翻译、图像文本翻译等。支持专业术语干预、翻译记忆、领域提示、热词定制等功能，适用于内容本地化、跨语言交流、会议直播、字幕生成等场景。
  Trigger: translation, 翻译, machine translation, 机器翻译, text translation, 文本翻译, speech translation, 语音翻译, real-time translation, 实时翻译, audio video translation, 音视频翻译, image translation, 图像翻译, Qwen-MT, qwen-mt, livetranslate, websocket翻译, streaming, 流式翻译, openai兼容, 多语言, multilingual, 专业翻译, 术语翻译, 上下文翻译, 视觉翻译
---

# 百炼 翻译 (Translation)

## 能力概述

| 子能力 | 模型 | 调用模式 | 说明 |
|--------|------|----------|------|
| 翻译文本 (Translate Text) | qwen-mt-plus, qwen-mt-flash, qwen-mt-lite 等 5 个 | OpenAI 兼容 | 将文本从一种语言翻译到另一种语言，支持术语干预和领域提示 |
| 实时语音翻译 (Real-time Speech Translation) | qwen3-livetranslate-flash-realtime, qwen3-asr-flash-realtime 等 2 个 | WebSocket | 对实时音频流进行语音识别并翻译成目标语言 |
| 实时语音识别与翻译 (Real-time Speech Recognition and Translation) | gummy-realtime-v1, gummy-chat-v1 等 2 个 | 流式 | 同时完成语音识别和翻译，适用于会议、直播等场景 |
| 音视频翻译 (Audio/Video Translation) | qwen3-livetranslate-flash, qwen3-livetranslate-flash-2025-12-01 等 3 个 | OpenAI 兼容（流式） | 对上传的音视频文件或实时流进行翻译并生成字幕 |
| 翻译图像文本 (Translate Image Text) | qwen-mt-image | 异步任务 | 识别并翻译图像中的文本内容 |

## 模型选择指南

### 翻译文本 (Translate Text)

| 模型 ID | 调用模式 |
|---------|----------|
| qwen-mt-plus | OpenAI 兼容 |
| qwen-mt-flash | OpenAI 兼容 |
| qwen-mt-lite | OpenAI 兼容 |
| qwen-mt-lite-us | OpenAI 兼容 |
| qwen-mt-turbo | OpenAI 兼容 |

### 实时语音翻译 (Real-time Speech Translation)

| 模型 ID | 调用模式 |
|---------|----------|
| qwen3-livetranslate-flash-realtime | WebSocket |
| qwen3-asr-flash-realtime | WebSocket |

### 实时语音识别与翻译 (Real-time Speech Recognition and Translation)

| 模型 ID | 调用模式 |
|---------|----------|
| gummy-realtime-v1 | 流式 |
| gummy-chat-v1 | 流式 |

### 音视频翻译 (Audio/Video Translation)

| 模型 ID | 调用模式 |
|---------|----------|
| qwen3-livetranslate-flash | OpenAI 兼容（流式） |
| qwen3-livetranslate-flash-2025-12-01 | OpenAI 兼容（流式） |
| qwen3-livetranslate-flash-api | OpenAI 兼容（流式） |

### 翻译图像文本 (Translate Image Text)

| 模型 ID | 调用模式 |
|---------|----------|
| qwen-mt-image | 异步任务 |

## API 调用模式

### 认证方式
推荐使用 Bearer Token 认证方式：
- 在请求头中添加：`Authorization: Bearer <your_api_key>`
- 通过环境变量 `DASHSCOPE_API_KEY` 配置 API 密钥
- 所有 API 调用均需此认证方式

### 服务端点 (Endpoint)
不同功能使用不同的服务端点：

**文本翻译与音视频翻译**  
- 中国内地：`https://dashscope.aliyuncs.com/compatible-mode/v1/chat/completions`
- 国际区域：`https://dashscope-intl.aliyuncs.com/compatible-mode/v1/chat/completions`

**实时语音与音视频翻译 (WebSocket)**  
- 中国内地：`wss://dashscope.aliyuncs.com/api-ws/v1/realtime`
- 国际区域：`wss://dashscope-intl.aliyuncs.com/api-ws/v1/realtime`

**图像翻译**  
- 统一端点：`https://dashscope.aliyuncs.com/api/v1/services/aigc/image2image/image-synthesis`

常见区域包括：cn-hangzhou（中国内地）、新加坡（国际区域）

### OpenAI 兼容模式
适用于文本翻译和音视频文件翻译：
1. 使用标准 OpenAI SDK 初始化客户端
2. 设置正确的 base_url 和 API key
3. 构造包含 `messages` 和 `translation_options` 的请求
4. 对于音视频翻译，需在 `messages` 中包含 `input_audio` 或 `video_url`
5. 流式响应通过设置 `stream=true` 启用

### WebSocket 模式
适用于实时语音和实时音视频翻译：
1. 建立 WebSocket 连接，携带 Authorization 头
2. 发送会话配置消息（session.update）设置目标语言、输出模态等
3. 持续发送 Base64 编码的音频数据块（input_audio_buffer.append）
4. 可选发送图像帧（input_image_buffer.append）用于视觉增强
5. 监听服务器事件，处理翻译结果（response.audio_transcript.done）和音频流（response.audio.delta）
6. 完成后发送结束信号并关闭连接

### 异步任务模式
适用于图像翻译：
1. POST 请求提交翻译任务，添加 `X-DashScope-Async: enable` 头
2. 从响应中获取 `task_id`
3. 轮询 `GET /api/v1/tasks/{task_id}` 获取任务状态
4. 当状态为 `SUCCEEDED` 时，从 `output` 字段获取结果
5. 结果包含翻译后的图像 URL 和文本信息

## 参数参考

### 翻译文本 (Translate Text)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| model | string | 是 | 模型名称：qwen-mt-plus, qwen-mt-flash, qwen-mt-lite, qwen-mt-lite-us, qwen-mt-turbo |
| messages | array | 是 | 包含单个 user 角色消息，content 为待翻译文本 |
| translation_options | object | 是 | 翻译配置参数 |
| translation_options.source_lang | string | 是 | 源语言，支持 auto 自动检测 |
| translation_options.target_lang | string | 是 | 目标语言 |
| translation_options.terms | array | 否 | 术语干预列表，每个元素包含 source 和 target 字段 |
| translation_options.domains | string | 否 | 领域提示（仅支持英文输出） |
| stream | boolean | 否 | 是否启用流式输出，默认 false |

### 实时语音翻译 (Real-time Speech Translation)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| model | string | 是 | 模型名称：qwen3-livetranslate-flash-realtime |
| session.modalities | array | 否 | 输出模态：["text"] 或 ["text", "audio"] |
| session.voice | string | 否 | 合成语音的音色，默认 Cherry |
| session.translation.language | string | 否 | 目标语言，默认 en |
| session.translation.corpus.phrases | object | 否 | 热词映射表，键为源语言术语，值为目标语言翻译 |
| InputAudioTranscription | string | 否 | ASR 模型：qwen3-asr-flash-realtime（用于获取原文转录） |

### 音视频翻译 (Audio/Video Translation)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| model | string | 是 | 模型名称：qwen3-livetranslate-flash 等 |
| messages | array | 是 | 包含 input_audio 或 video_url 的用户消息 |
| modalities | array | 是 | 输出模态：["text"] 或 ["text", "audio"] |
| audio | object | 否 | 音频输出配置（当 modalities 包含 audio 时必需） |
| audio.voice | string | 是 | 合成语音音色 |
| audio.format | string | 是 | 音频格式，仅支持 wav |
| translation_options.source_lang | string | 否 | 源语言，可自动检测 |
| translation_options.target_lang | string | 是 | 目标语言 |
| stream | boolean | 是 | 必须为 true（仅支持流式） |

### 翻译图像文本 (Translate Image Text)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| model | string | 是 | 固定为 qwen-mt-image |
| input.image_url | string | 是 | 图像的公开 HTTP/HTTPS URL |
| input.source_lang | string | 是 | 源语言（必须与 target_lang 不同） |
| input.target_lang | string | 是 | 目标语言（必须与 source_lang 不同） |
| ext.domainHint | string | 否 | 领域提示（仅支持英文） |
| ext.sensitives | array | 否 | 敏感词列表（精确匹配） |
| ext.terminologies | array | 否 | 术语对列表，每个元素包含 src 和 tgt 字段 |
| ext.config.imageSegment | boolean | 否 | 是否分割图像，默认 false |

## 代码示例

### 文本翻译 - Python - 中国内地

```python
import os
from openai import OpenAI

client = OpenAI(
    api_key=os.getenv("DASHSCOPE_API_KEY"),
    base_url="https://dashscope.aliyuncs.com/compatible-mode/v1",
)
messages = [{"role": "user", "content": "No me reí después de ver este video"}]
translation_options = {"source_lang": "auto", "target_lang": "English"}

completion = client.chat.completions.create(
    model="qwen-mt-plus",
    messages=messages,
    extra_body={"translation_options": translation_options}
)
print(completion.choices[0].message.content)
```

### 实时语音翻译 - Python - 国际区域

```python
import os
import sys
import base64
import signal
import pyaudio
from dashscope.audio.qwen_omni import (
    OmniRealtimeConversation,
    OmniRealtimeCallback,
    MultiModality,
)
from dashscope.audio.qwen_omni.omni_realtime import TranslationParams


class Callback(OmniRealtimeCallback):
    """Callback handler class for real-time translation"""

    def __init__(self, speaker):
        self.speaker = speaker

    def on_open(self):
        print("[Connection established]")

    def on_close(self, code, msg):
        print(f"[Connection closed] code: {code}, msg: {msg}")

    def on_event(self, response):
        event_type = response.get("type", "")
        if event_type == "input_audio_buffer.speech_started":
            print("====== Speech input detected ======")
        elif event_type == "input_audio_buffer.speech_stopped":
            print("====== Speech input ended ======")
        elif event_type == "conversation.item.input_audio_transcription.completed":
            print(f"[Original text] {response.get('transcript', '')}")
        elif event_type == "response.audio_transcript.done":
            print(f"[Translation result] {response.get('transcript', '')}")
        elif event_type == "response.audio.delta":
            audio_b64 = response.get("delta", "")
            if audio_b64:
                self.speaker.write(base64.b64decode(audio_b64))
        elif event_type == "error":
            print(f"[Error] {response.get('error', {}).get('message', '')}")


def main():
    # Check for the API key.
    if not os.environ.get("DASHSCOPE_API_KEY"):
        print("Set the DASHSCOPE_API_KEY environment variable.")
        sys.exit(1)

    # Initialize PyAudio.
    pya = pyaudio.PyAudio()

    # Initialize the speaker for playing back the translated audio.
    speaker = pya.open(
        format=pyaudio.paInt16,
        channels=1,
        rate=24000,
        output=True,
        frames_per_buffer=2400
    )

    # Initialize the microphone for capturing speech input.
    mic = pya.open(
        format=pyaudio.paInt16,
        channels=1,
        rate=16000,
        input=True,
        frames_per_buffer=1600
    )

    # Create a callback instance.
    callback = Callback(speaker=speaker)

    # Create a real-time session.
    conversation = OmniRealtimeConversation(
        model="qwen3-livetranslate-flash-realtime",
        # For Chinese Mainland region, use wss://dashscope.aliyuncs.com/api-ws/v1/realtime
        url="wss://dashscope-intl.aliyuncs.com/api-ws/v1/realtime",  
        callback=callback
    )

    # Connect to the server.
    conversation.connect()

    # Configure translation parameters.
    translation_params = TranslationParams(
        language="en",  # Target language for translation: English
        corpus=TranslationParams.Corpus(
            phrases={
                "Source Term 1": "Target Translation 1",
                "Source Term 2": "Target Translation 2"
            }
        )
    )

    # Update the session configuration.
    conversation.update_session(
        output_modalities=[MultiModality.TEXT, MultiModality.AUDIO],
        input_audio_transcription_model="qwen3-asr-flash-realtime",
        voice="Cherry",
        translation_params=translation_params,
    )

    # Register the exit signal handler.
    def on_exit(sig, frame):
        print("\n[Exiting...]")
        mic.stop_stream()
        mic.close()
        speaker.stop_stream()
        speaker.close()
        pya.terminate()
        conversation.close()
        sys.exit(0)

    signal.signal(signal.SIGINT, on_exit)

    print("[Starting real-time translation] Speak into the microphone. Press Ctrl+C to exit.")

    # Continuously capture and send microphone audio.
    while True:
        audio_data = mic.read(1600, exception_on_overflow=False)
        conversation.append_audio(base64.b64encode(audio_data).decode("ascii"))


if __name__ == "__main__":
    main()
```

### 音视频文件翻译 - curl - 中国内地

```bash
# ======= Important notice =======
# API keys differ between Singapore and Beijing regions. Get your API key: https://help.aliyun.com/zh/model-studio/get-api-key
# This is a Beijing-region example. For Singapore region, change the endpoint to: https://dashscope-intl.aliyuncs.com/compatible-mode/v1/chat/completions
# === Remove this comment before running ===
curl -X POST https://dashscope.aliyuncs.com/compatible-mode/v1/chat/completions \
-H "Authorization: Bearer $DASHSCOPE_API_KEY" \
-H "Content-Type: application/json" \
-d '{
    "model": "qwen3-livetranslate-flash",
    "messages": [
        {
            "role": "user",
            "content": [
                {
                    "type": "input_audio",
                    "input_audio": {
                        "data": "https://help-static-aliyun-doc.aliyuncs.com/file-manage-files/zh-CN/20250211/tixcef/cherry.wav",
                        "format": "wav"
                    }
                }
            ]
        }
    ],
    "modalities": ["text", "audio"],
    "audio": {
        "voice": "Cherry",
        "format": "wav"
    },
    "stream": true,
    "stream_options": {
        "include_usage": true
    },
    "translation_options": {
        "source_lang": "zh",
        "target_lang": "en"
    }
}'
```

### 图像文本翻译 - curl - 国际区域

```bash
curl --location 'https://dashscope.aliyuncs.com/api/v1/services/aigc/image2image/image-synthesis' 
--header 'X-DashScope-Async: enable' 
--header "Authorization: Bearer $DASHSCOPE_API_KEY" 
--header 'Content-Type: application/json' 
--data '{
    "model": "qwen-mt-image",
    "input": {
        "image_url": "https://help-static-aliyun-doc.aliyuncs.com/file-manage-files/zh-CN/20250916/arpjoo/p1000391.webp",
        "source_lang": "en",
        "target_lang": "ja",
        "ext": {
            "config": {
                "imageSegment": false
            }
        }
    }
}'
```

### 实时语音识别与翻译 - Java - 全球通用

```java
import com.alibaba.dashscope.audio.asr.translation.*;
import java.nio.ByteBuffer;
import javax.sound.sampled.*;

public class Main {
    public static void main(String[] args) throws InterruptedException {
        ExecutorService executor = Executors.newSingleThreadExecutor();
        executor.submit(new RealtimeRecognitionTask());
        executor.shutdown();
        executor.awaitTermination(1, TimeUnit.MINUTES);
        System.exit(0);
    }
}

class RealtimeRecognitionTask implements Runnable {
    @Override
    public void run() {
        String targetLanguage = "en";
        TranslationRecognizerParam param = TranslationRecognizerParam.builder()
            .model("gummy-realtime-v1")
            .format("pcm")
            .sampleRate(16000)
            .transcriptionEnabled(true)
            .sourceLanguage("auto")
            .translationEnabled(true)
            .translationLanguages(new String[]{targetLanguage})
            .build();

        ResultCallback<TranslationRecognizerResult> callback = new ResultCallback<TranslationRecognizerResult>() {
            @Override
            public void onEvent(TranslationRecognizerResult result) {
                System.out.println("RequestId: " + result.getRequestId());
                if (result.getTranscriptionResult() != null) {
                    System.out.println("Transcription Result:" + result);
                    if (result.isSentenceEnd()) System.out.println("\tFix:" + result.getTranscriptionResult().getText());
                    else System.out.println("\tTemp Result:" + result.getTranscriptionResult().getText());
                }
                if (result.getTranslationResult() != null) {
                    System.out.println("English Translation Result:");
                    if (result.isSentenceEnd()) System.out.println("\tFix:" + result.getTranslationResult().getTranslation(targetLanguage).getText());
                    else System.out.println("\tTemp Result:" + result.getTranslationResult().getTranslation(targetLanguage).getText());
                }
            }

            @Override
            public void onComplete() { System.out.println("Translation complete"); }

            @Override
            public void onError(Exception e) {
                e.printStackTrace();
                System.out.println("TranslationCallback error: " + e.getMessage());
            }
        };

        TranslationRecognizerRealtime translator = new TranslationRecognizerRealtime();
        try {
            translator.call(param, callback);
            AudioFormat format = new AudioFormat(16000, 16, 1, true, false);
            TargetDataLine line = AudioSystem.getTargetDataLine(format);
            line.open(format);
            line.start();
            System.out.println("Speak into the microphone...");
            ByteBuffer buffer = ByteBuffer.allocate(1024);
            long start = System.currentTimeMillis();
            while (System.currentTimeMillis() - start < 50000) {
                int read = line.read(buffer.array(), 0, buffer.capacity());
                if (read > 0) {
                    buffer.limit(read);
                    translator.sendAudioFrame(buffer);
                    buffer = ByteBuffer.allocate(1024);
                    Thread.sleep(20);
                }
            }
            translator.stop();
        } catch (Exception e) { e.printStackTrace(); }
        finally { translator.getDuplexApi().close(1000, "bye"); }

        System.out.println("[Metric] requestId: " + translator.getLastRequestId() + ", first package delay ms: " + translator.getFirstPackageDelay() + ", last package delay ms: " + translator.getLastPackageDelay());
    }
}
```

### 实时音视频翻译 - Python - WebSocket 基础连接

```python
# pip install websocket-client
import json
import websocket
import os

API_KEY=os.getenv("DASHSCOPE_API_KEY")
API_URL = "wss://dashscope.aliyuncs.com/api-ws/v1/realtime?model=qwen3-livetranslate-flash-realtime"

headers = ["Authorization: Bearer " + API_KEY]

def on_open(ws): print(f"Connected to server: {API_URL}")
def on_message(ws, message): data = json.loads(message); print("Received event:", json.dumps(data, indent=2))
def on_error(ws, error): print("Error:", error)

ws = websocket.WebSocketApp(API_URL, header=headers, on_open=on_open, on_message=on_message, on_error=on_error)
ws.run_forever()
```

## 常见问题

Q: 如何处理翻译中的专业术语？
A: 可以通过 `translation_options.terms` 参数（文本翻译）或 `session.translation.corpus.phrases`（实时翻译）提供术语对，确保特定词汇按指定方式翻译。

Q: 实时语音翻译支持哪些音频格式？
A: 支持 PCM（16kHz, 16-bit, 单声道）、WAV、MP3、Opus、Speex、AAC、AMR 等格式。实时流推荐使用 PCM 格式以获得最低延迟。

Q: 图像翻译对图片有什么要求？
A: 支持 JPG/JPEG/PNG/BMP/PNM/PPM/TIFF/WEBP 格式，文件大小不超过 100MB，尺寸在 15-8192 像素之间，长宽比在 1:10 到 10:1 之间。

Q: 如何获取翻译任务的详细计费信息？
A: 在流式翻译中设置 `stream_options.include_usage=true`，最终 chunk 会包含 token 使用详情；异步任务可通过任务查询接口获取用量信息。

Q: 实时翻译的延迟大概是多少？
A: 实时语音翻译延迟约 300-500ms，实时音视频翻译因包含视觉处理，延迟约 3 秒，但能提供更准确的翻译质量。

## 计费说明

### 计费模式
按 token 或时间计费，具体取决于模型类型：
- 文本翻译和音视频文件翻译：按输入/输出 token 数计费
- 实时语音和音视频翻译：按处理时长计费
- 图像翻译：按成功生成的图像数量计费

### 价格参考

| 模型/规格 | 输入价格 | 输出价格 | 其他费用 |
|-----------|---------|---------|---------|
| qwen-mt-plus | 0.002 元/千tokens | 0.004 元/千tokens | |
| qwen-mt-flash | 0.001 元/千tokens | 0.002 元/千tokens | |
| qwen-mt-lite | 0.0005 元/千tokens | 0.001 元/千tokens | |
| qwen-mt-lite-us | 0.0006 元/千tokens | 0.0012 元/千tokens | |
| qwen-mt-turbo | 0.0015 元/千tokens | 0.003 元/千tokens | |
| qwen3-livetranslate-flash | 0.002 元/千tokens | 0.004 元/千tokens | |
| qwen3-livetranslate-flash-2025-12-01 | 0.0018 元/千tokens | 0.0036 元/千tokens | |
| gummy-realtime-v1 | CNY 0.00015/second | CNY 0.00015/second | |
| gummy-chat-v1 | CNY 0.00015/second | CNY 0.00015/second | |
| gummy | 0.02 元/分钟 | 0.02 元/分钟 | |

### 免费额度
- 文本翻译和音视频翻译：每月 100 万 tokens 免费
- Gummy 语音翻译：每月 100 分钟免费翻译
- Gummy 短语音翻译：每月 50 次免费请求

### 用量限制
- Qwen-MT 系列：100 QPS
- Gummy 实时语音：单次音频最长 30 分钟
- Gummy 短语音：单次音频不超过 30 秒，最大 10 MB
- 图像翻译：详见 Rate limits 文档

### 计费注意事项
- Token 计数包含输入和输出 tokens，最小计费单位为 1 token
- 音频按实际处理时长计费，最小计费单位为 1 秒（Gummy）或 1 分钟（qwen-livetranslate-realtime）
- 异步任务仅对成功生成的结果计费，失败调用不产生费用
- 视频翻译额外计算视频 tokens，基于帧数和分辨率