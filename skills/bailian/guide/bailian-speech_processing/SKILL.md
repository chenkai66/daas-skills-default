---
name: bailian-speech_processing
description: |
  本指南涵盖百炼平台语音处理相关功能的控制台操作，包括实时语音识别（Android/iOS SDK）、音频文件转写、文本到语音合成、语音克隆录音指南及实时语音合成交互流程等。适用于开发者通过管理界面下载SDK、配置API密钥、查看模型参数和计费信息等操作。
  Trigger: 控制台,console,操作,dashboard,管理台,页面,界面,使用说明,指南,教程,快速入门,开发指南,集成指南,移动端,mobile,iOS,Android,SDK安装,SDK install,语音识别,speech recognition,语音合成,speech synthesis,录音转写,audio transcription,实时识别,real-time recognition,语音克隆,voice cloning,TTS,text-to-speech
---

# 百炼 语音处理 (Speech Processing) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 实时语音转文本转换 (Real-time Speech to Text Conversion) | Console > DashScope > Speech Recognition > Android SDK | API key、Android Studio环境、网络访问权限 | 使用Android SDK进行Fun-ASR实时语音识别 |
| 实时语音转文本 (Real-time Speech to Text) | Console > 百炼 > 模型体验中心 > 语音 | API key、Xcode开发环境 | 使用iOS SDK进行Paraformer实时语音识别 |
| 转录音频文件 (Transcribe Audio File) | Console > 百炼 > 音频文件识别 | API key、可访问的音频URL、Android Studio环境 | 使用Android SDK对音频文件进行异步/同步转写 |
| 实时语音识别 (Real-time Speech Recognition) | Console > 百炼 > 模型体验中心 > 语音 | API key、麦克风权限、Android Studio环境 | 使用Gummy模型进行Android端实时语音识别 |
| 文本到语音 (Text to Speech) | Console > 百炼 > 语音合成 > Android SDK | API key、iOS/Android开发环境 | 使用CosyVoice或Sambert模型进行TTS合成 |
| 录制语音克隆音频 (Record Voice Cloning Audio) | Console > Model Studio > Voice Cloning > Recording Guide | 安静录音环境、脚本准备 | 按照指南录制高质量语音克隆样本 |
| 实时语音合成 (Real-time Speech Synthesis) | Console > 百炼 > 实时语音合成 > 交互流程 | WebSocket客户端、qwen-tts模型访问权限 | 了解qwen-tts实时语音合成的交互流程 |

## 操作步骤

### 实时语音转文本转换 (Real-time Speech to Text Conversion)

**Navigation**: Console > DashScope > Speech Recognition > Android SDK

**Prerequisites**:
- 从DashScope控制台获取API key
- 有效的设备ID用于日志记录
- 已配置的Android Studio项目
- 支持WebSocket连接的互联网访问

**Steps**:

1. 下载最新SDK包  
   - Element: **Download latest SDK** (link) — Getting Started section
   - Notes: 确保下载的是Fun-ASR Real-Time Speech Recognition Android SDK

2. 将AAR文件从app/libs文件夹提取并添加到项目依赖  
   - Element: **app/libs** (folder) — Project structure in Android Studio

3. 在Android Studio中打开示例项目  
   - Element: **DashFunAsrSpeechTranscriberActivity.java** (link) — Sample code in project

4. 替换代码中的API key占位符  
   - Element: **st-**** (text_input) — Code editor
   - Notes: 必须替换为实际API key后才能测试

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| service_type | number | Yes | — | 必须为4（表示实时识别） |
| nls_config.model | text | Yes | — | 识别模型，例如 fun-asr-realtime |
| nls_config.sr_format | text | Yes | pcm, opus, wav | 音频格式 |
| nls_config.sample_rate | number | Yes | 16000, 8000 | 采样率（Hz），仅支持16000 Hz |
| nls_config.semantic_punctuation_enabled | checkbox | No | true, false | 启用语义标点（提高准确率）或VAD（降低延迟） |
| nls_config.max_sentence_silence | number | No | — | VAD静音阈值（ms），范围200–6000，仅在semantic_punctuation_enabled=false时生效 |
| nls_config.multi_threshold_mode_enabled | checkbox | No | true, false | 防止VAD分段过长，仅在semantic_punctuation_enabled=false时生效 |
| nls_config.heartbeat | checkbox | No | true, false | 保持连接活跃（true）或60秒无活动后断开（false） |
| nls_config.vocabulary_id | text | No | — | 热词词表ID，用于提升特定术语识别率 |
| nls_config.language_hints | text | No | — | 语言提示 |

### 实时语音转文本 (Real-time Speech to Text)

**Navigation**: Console > 百炼 > 模型体验中心 > 语音

**Prerequisites**:
- 从控制台获取API key
- 有效期60秒的临时API key
- 配置好的Xcode iOS开发环境
- 项目已启用Framework支持

**Steps**:

1. 下载最新iOS SDK  
   - Element: **Download latest SDK** (link) — main content area

2. 解压SDK并将nuisdk.framework添加到项目  
   - Element: **nuisdk.framework** (link) — project navigator

3. 在Build Phases中将nuisdk.framework添加到Link Binary With Libraries  
   - Element: **Link Binary With Libraries** (menu) — Build Phases section

4. 在General > Frameworks, Libraries, and Embedded Content中设置Embed & Sign  
   - Element: **Embed & Sign** (dropdown) — General tab

5. 打开Xcode示例并替换API key  
   - Element: **DashParaformerSpeechTranscriberViewController** (link) — Xcode editor
   - Notes: 将占位符API key替换为有效的临时API key

### 转录音频文件 (Transcribe Audio File)

**Navigation**: Console > 百炼 > 音频文件识别

**Prerequisites**:
- 从控制台获取API key
- 音频文件托管在可公开访问的URL上
- Android Studio开发环境已配置

**Steps**:

1. 下载最新SDK包  
   - Element: **Download latest SDK** (link) — main content area

2. 从app/libs目录提取AAR文件  
   - Element: **app/libs** (folder) — project structure

3. 在Android Studio中将AAR添加到项目依赖  
   - Element: **Dependencies** (tab) — Project panel

4. 在Android Studio中打开示例Activity  
   - Element: **DashFunAsrFileTranscriberActivity.java** (link) — code editor
   - Notes: 测试前需将API key占位符替换为实际密钥

### 实时语音识别 (Real-time Speech Recognition)

**Navigation**: Console > 百炼 > 模型体验中心 > 语音

**Prerequisites**:
- 从控制台获取API key
- 用于高风险操作的临时API key（60秒有效）
- Android Studio项目已配置
- 设备或模拟器具备麦克风权限

**Steps**:

1. 获取API key  
   - Element: **Get and configure an API key** (link) — top of the page
   - Notes: 高风险操作建议使用临时API key

2. 下载SDK包  
   - Element: **Download latest SDK package** (link) — Getting started section
   - Notes: 解压后将AAR文件放入项目app/libs目录

3. 在Android Studio中打开示例代码  
   - Element: **DashGummySpeechTranscriberActivity.java** (link) — Getting started section
   - Notes: 替换API key占位符后方可测试

4. 访问在线演示  
   - Element: **Playground** (link) — Online demo section
   - Notes: 跳转至 https://bailian.console.aliyun.com/#/efm/model_experience_center/voice?currentTab=voiceTts 体验实时语音识别

### 文本到语音 (Text to Speech)

**Navigation**: Console > 百炼 > 语音合成 > Android SDK

**Prerequisites**:
- 从DashScope控制台获取API key
- Android Studio开发环境已配置
- 项目已添加AAR依赖

**Steps**:

> 注：此操作主要涉及代码集成，控制台主要用于获取API key和查看文档。具体步骤参考SDK文档中的初始化、参数配置和回调处理。

### 录制语音克隆音频 (Record Voice Cloning Audio)

**Navigation**: Console > Model Studio > Voice Cloning > Recording Guide

**Prerequisites**:
- 安静且反射少的房间
- 功能正常的麦克风或录音设备
- 按照指南准备的脚本

**Steps**:

> 注：此操作为录音指南，不涉及控制台交互操作。用户需按照文档中的环境设置、降噪、混响控制和脚本准备要求进行录音。

### 实时语音合成 (Real-time Speech Synthesis)

**Navigation**: Console > 百炼 > 实时语音合成 > 交互流程

**Prerequisites**:
- 支持WebSocket的客户端环境
- 对qwen-tts模型端点的访问权限
- 基本事件驱动编程知识

**Steps**:

1. 发起WebSocket连接  
   - Element: **Connect** (button) — top-right corner
   - Notes: 必须先建立连接才能进行后续操作

2. 使用append方法向输入缓冲区添加文本  
   - Element: **input_text_buffer.append** (text_input) — main content area
   - Notes: 可多次调用；ServerCommit模式下不会立即触发合成

3. 调用commit方法触发合成  
   - Element: **input_text_buffer.commit** (button) — main content area
   - Notes: Commit模式必需；ServerCommit模式下用于强制手动合成

4. 接收音频流数据块  
   - Element: **response.audio.delta** (text_input) — streaming output panel
   - Notes: 音频以base64编码块形式返回，直至收到audio.done

5. 调用session.finish结束会话  
   - Element: **session.finish** (button) — bottom panel
   - Notes: 清除服务端状态，安全断开连接

## 常见问题

Q: 如何获取用于语音处理的API key？
A: 登录百炼或DashScope控制台，在“API Key管理”页面创建或查看已有API key。对于高风险操作，建议使用临时API key（有效期60秒）。

Q: 实时语音识别中semantic_punctuation_enabled参数的作用是什么？
A: 当设为true时启用语义标点模式，提升识别准确率但增加延迟；设为false时使用VAD（语音活动检测）模式，降低延迟但可能牺牲部分准确性。

Q: 音频文件转写支持的最大文件大小和时长是多少？
A: 单次任务最大支持2 GB文件，最长12小时音频。超出限制可能导致任务失败。

Q: 语音克隆录音需要多少分钟的音频？
A: 免费额度支持每月最多10分钟的高质量录音。建议录音清晰、无背景噪音、语速自然。

Q: 实时语音合成的两种模式（ServerCommit和Commit）有何区别？
A: ServerCommit模式下，服务端自动判断何时开始合成；Commit模式需客户端显式调用commit()触发合成。前者适合流式输入，后者适合整句提交。

## 计费说明

### 计费模式
按请求次数计费，基于处理的token或字符数量。实时任务按会话计费，文件转写按完成时间计费。

### 价格参考

| 模型/服务 | 输入价格 | 输出价格 |
|----------|--------|--------|
| fun-asr-realtime / paraformer-realtime-v2 | 0.002 元/千tokens | 0.002 元/千tokens |
| paraformer-realtime-8k-v2 | 0.0015 元/千tokens | 0.0015 元/千tokens |
| paraformer-realtime-v1 | 0.001 元/千tokens | 0.001 元/千tokens |
| gummy-realtime-v1 | 0.002 元/千tokens | 0.003 元/千tokens |
| qwen-tts | 0.008 元/千字符 | 0.012 元/千字符 |

### 免费额度
- 语音识别与合成：每月100万tokens免费
- qwen-tts实时语音合成：每月10万字符免费
- 语音克隆：每月10分钟音频免费

### 计费注意事项
- 实时任务最小计费单位为1秒（识别）或1个请求（合成）
- 文件转写最小计费单位为1分钟
- 未完成的实时语音合成会话不产生费用
- 语音克隆超出免费额度后按分钟计费
- 所有服务QPS限制为100