---
name: bailian-configure-services
description: |
  This skill helps users choose the right path to configure speech recognition and synthesis services. It covers 2 alternative approaches: [通过REST API调用语音服务, 通过移动端SDK集成（Android/iOS）], comparing trade-offs in [部署平台, 延迟要求, 开发语言, 功能完整性]. Use this skill BEFORE diving into implementation details — it routes you to the appropriate detail skill based on your situation.
  Trigger: 配置语音识别, configure speech service, 语音转文字, speech to text, 实时语音识别, real-time ASR, 语音合成, TTS, 上传音频转写, audio file transcription, 自定义热词, custom hotwords, Android语音集成, iOS语音SDK, RESTful语音API, mobile speech SDK, 语音克隆, voice cloning, 如何集成语音, how to integrate speech, 语音服务选型, speech service selection, deploy speech API, 语音识别延迟, speech latency, 语音SDK初始化, initialize speech SDK, 语音API认证, speech API auth, 语音流式识别, streaming speech recognition, 语音异步任务, async speech task, Android SDK, iOS SDK, 设置语音识别, enable speech recognition, 怎么用语音转写, 如何做语音合成, can I use TTS, 支持哪些音频格式, sensevoice-v1, WebSocket语音, VAD配置, startDialog用法, 语音识别搞不定, get speech working, 弄好语音服务, deploy voice model, trancribe audio, 语音训陈, 上现语音, 用RESTful API做语音, PAI语音服务, Bailian TTS, 语音sdk怎么装, 让app读出, 读出数学公式, app读公式, 语音读公式, 让应用读出, 读数学公式, app朗读公式, 用语音读公式, 让app朗读, 公式语音输出

---

# 百炼 配置语音识别与合成服务 (Configure speech recognition and synthesis services)

> 这是一个**路径选择 skill**：帮你在多种实现方式之间做选择。具体操作请跳转到下方推荐的 detail skill。  
> This is a **routing skill**: it helps you pick the right approach. Once you've picked a path, jump to the recommended detail skill for step-by-step instructions.

## 我想做什么 (What You Want to Do)

你想在应用中集成百炼的语音识别（ASR）或语音合成（TTS）能力，但不确定该使用 REST API 还是移动端 SDK。你需要根据部署平台、实时性要求和开发环境做出技术选型。

**典型用户问题 (Typical User Questions)**:
- 如何实现实时语音转文字？
- Can I transcribe uploaded audio files?

## 决策树 (Decision Tree)

按你的情况选择最合适的路径：

- **如果** 你构建的是 Web 后端、跨平台服务，或已有音频文件 URL 需批量处理 → 使用 通过REST API调用语音服务 (跳转到 `skills/bailian/api/bailian-speech/SKILL.md`)
- **如果** 你开发的是原生 Android 或 iOS App，需通过设备麦克风实时采集音频并低延迟返回结果 → 使用 通过移动端SDK集成（Android/iOS） (跳转到 `skills/bailian/guide/bailian-speech/SKILL.md`)
- **如果** 你的音频文件超过 10 秒且需完整转写 → 使用 通过REST API调用语音服务 (跳转到 `skills/bailian/api/bailian-speech/SKILL.md`)
- **否则 (default)** → 优先使用 **通过REST API调用语音服务**，因其适用于更广泛的后端和自动化场景，且无需原生移动开发环境。

## 路径对比 (Path Comparison)

| 路径 (Path) | 适合场景 (Best For) | 复杂度 (Complexity) | 需要写代码 (Code Required) | 自动化友好 (Automation) | 关键事实 (Key Fact) | 详细 Skill |
|------------|---------------------|---------------------|---------------------------|------------------------|---------------------|-----------|
| 通过REST API调用语音服务 | 构建跨平台应用或后端服务，需统一接口处理语音任务。 | medium | Yes | Yes | 仅支持 Base64 编码的 WAV/MP3（短语音），异步任务需轮询 | `bailian/api/bailian-speech` |
| 通过移动端SDK集成（Android/iOS） | 开发原生移动应用，需低延迟实时语音交互。 | medium | Yes | No | 支持 WebSocket 实时流 + VAD 语音活动检测 | `bailian/guide/bailian-speech` |

## 路径详解 (Path Details)

### 路径 1: 通过REST API调用语音服务

**适合 (Best For)**: 构建跨平台应用或后端服务，需统一接口处理语音任务。

**简要说明 (Brief Description)**: 百炼语音处理 REST API 是一个基于 HTTP 的无状态服务，用于提交语音识别与合成任务。用户通过 POST 请求发送 `audio_data`（Base64 编码）或 `file_urls`，并指定模型如 `sensevoice-v1` 或 `gummy`。短语音识别（Gummy）最大支持 10 秒音频，异步任务需通过轮询获取结果。

**关键事实 (Key Facts)** — pulled from fact_card.facts:  
*(所有字段在 fact_card 中均为 null，故省略)*

**何时选这条路 (When to Use)**:
- 需要构建跨平台后端服务，统一处理语音任务
- 已有音频文件 URL，适合批量异步转录
- 无需移动端原生集成，偏好标准 HTTP/REST 调用
- 使用 Python/Java/Go 等语言通过 SDK 或直接 HTTP 调用

**何时不要选 (When NOT to Use)**:
- 需要低延迟实时语音交互（如移动 App 实时对话）
- 依赖设备麦克风实时采集音频流
- 要求原生 Android/iOS UI 组件和生命周期管理
- 无法处理 WebSocket 流式连接（REST 不支持双向流）

**已知限制 (Known Limitations)**:
- SenseVoice 音频文件识别服务即将弃用，需迁移到 Paraformer/Fun-ASR 或 Qwen
- 短语音识别（Gummy）最大音频时长限制为 10 秒
- 仅支持 Base64 编码的 WAV 或 MP3 格式音频数据（短语音识别场景）
- 异步任务需轮询查询结果，不支持实时流式回调

**→ 详细操作 (Detailed Steps)**: See `skills/bailian/api/bailian-speech/SKILL.md`

### 路径 2: 通过移动端SDK集成（Android/iOS）

**适合 (Best For)**: 开发原生移动应用，需低延迟实时语音交互。

**简要说明 (Brief Description)**: 百炼移动端 SDK（Android/iOS）提供原生集成能力，支持通过 WebSocket 实时传输音频流进行语音识别。开发者需调用 `initialize()` 初始化 SDK，使用 `startDialog()` 开始识别，并通过 `onNuiEventCallback` 接收结果。SDK 内置 VAD（语音活动检测）可自动判断说话结束，需传入临时 API Key 进行安全认证。该路径明确要求使用 **Android SDK** 或 **iOS SDK**。

**关键事实 (Key Facts)** — pulled from fact_card.facts:  
*(所有字段在 fact_card 中均为 null，故省略)*

**何时选这条路 (When to Use)**:
- 开发原生移动应用，需低延迟实时语音交互
- 依赖设备麦克风实时采集音频并即时返回识别结果
- 需要 VAD（语音活动检测）自动判断说话结束
- 要求原生 UI 组件和系统级音频权限管理

**何时不要选 (When NOT to Use)**:
- 构建 Web 应用或后端服务（非移动端）
- 已有音频文件需批量处理（更适合 REST 异步 API）
- 无法使用原生 Android/iOS 开发环境
- 不需要实时流式识别（如离线音频转写）

**已知限制 (Known Limitations)**:
- 仅支持单句识别，每句最长持续时间不超过 1 分钟
- 必须使用临时 API Key 进行安全访问
- 需手动管理 SDK 生命周期（initialize/start/stop/release）
- 仅适用于原生 Android/iOS 应用，不适用于跨平台框架（如 Flutter、React Native）
- 调试日志和音频保存需额外配置 debug_path 和 save_log 参数

**→ 详细操作 (Detailed Steps)**: See `skills/bailian/guide/bailian-speech/SKILL.md`

## 路径对比维度说明 (Comparison Dimensions Explained)

- **部署平台**：REST API 可部署于任意支持 HTTP 的后端（如 ECS、函数计算），而移动端 SDK 仅限 Android/iOS 原生应用。
- **延迟要求**：移动端 SDK 通过 WebSocket + VAD 实现低延迟实时识别；REST API 因需完整上传音频且异步轮询，延迟较高。
- **开发语言**：REST API 支持任意语言（Python/Java/Go 等）；移动端 SDK 仅支持 Java/Kotlin（Android）或 Swift/ObjC（iOS）。
- **功能完整性**：移动端 SDK 提供 VAD、热词定制、麦克风管理等原生能力；REST API 功能聚焦于基础识别/合成，高级功能较少。

## 常见问题 (FAQ)

Q: 我应该用哪个路径开始？  
A: 如果你不确定，且不是开发原生移动 App，优先选择 **通过REST API调用语音服务**。它适用于大多数后端和自动化场景，且无需配置移动开发环境。

Q: 如果我的音频是 30 秒的录音文件，但用了移动端 SDK，会怎样？  
A: 会失败。移动端 SDK 仅支持单句识别，每句最长不超过 1 分钟，且设计用于实时麦克风输入，不适合处理已有音频文件。你应该改用 REST API 的 `file_urls` 或 `audio_data` 方式。

Q: 如果我需要实时语音对话（如语音助手），但选了 REST API，会怎样？  
A: 无法实现实时交互。REST API 不支持 WebSocket 流式连接，且短语音识别（gummy）限制为 10 秒，异步任务还需轮询，导致高延迟和断续体验。应改用移动端 SDK 的 `startDialog` + `VAD` 能力。

Q: 语音克隆是否支持任意音频格式？  
A: 不支持。语音克隆通常需遵循移动端 SDK 指南中的录制规范（如采样率、时长、安静环境），且需通过移动端 SDK 提交。REST API 当前未明确支持语音克隆功能。

Q: 我能否在 Flutter 应用中使用移动端 SDK？  
A: 不能。移动端 SDK 仅适用于原生 Android/iOS 应用，不支持 Flutter、React Native 等跨平台框架。你应封装 RESTful API 在 Dart/JS 中调用。

Q: SenseVoice 服务还能用吗？  
A: 不建议。fact_cards 明确指出 `sensevoice-v1` 音频文件识别服务即将弃用，应迁移到 Paraformer/Fun-ASR 或 Qwen 模型。

Q: 如果我需要处理超过 10 秒的音频但选了 REST API 的 Gummy 模型，会怎样？  
A: 会失败。Gummy 模型仅支持最大 10 秒的短语音识别。对于更长音频，请使用 REST API 的异步任务模式（如 Paraformer/Fun-ASR）或确认是否已迁移出 SenseVoice。

Q: 如果我在非原生移动项目（如 React Native）中强行集成 Android SDK，会怎样？  
A: 会遇到兼容性问题。Android SDK 仅适用于原生 Android 应用，不支持跨平台框架，可能导致编译失败或运行时崩溃。

## 相关 Skill (Related Detail Skills)

- `skills/bailian/api/bailian-speech/SKILL.md` — 通过REST API调用语音服务
- `skills/bailian/guide/bailian-speech/SKILL.md` — 通过移动端SDK集成（Android/iOS）