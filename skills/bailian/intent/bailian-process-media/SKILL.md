---
name: bailian-process-media
description: |
  This skill helps users choose the right path to process and edit images or video content. It covers 4 alternative approaches: [通过API执行图像编辑（擦除/修复/扩展等）, 通过控制台可视化编辑图像, 生成动态视频（舞蹈/肖像/演唱等）, 预检图像质量与合规性], comparing trade-offs in [操作方式（代码vs界面）, 输出类型（静态图vs动态视频）, 前置检查需求, 批量处理能力]. Use this skill BEFORE diving into implementation details — it routes you to the appropriate detail skill based on your situation.
  Trigger: 怎么处理图片, how to edit image, 图像编辑, image editing, 视频生成, video generation, 擦除物体, remove object from image, 修复老照片, restore old photo, 扩展画布, expand canvas, 动态肖像, LivePortrait, 舞蹈视频, dance video, 检测图像质量, check image quality, animate image, 图片变视频, image to video, deploy media pipeline, 处理媒体内容, media processing, 百炼图像编辑, Bailian image edit, generate talking head, 生成演唱视频, emo-v1 usage, liveportrait-detect, wan2.7-t2v, qwen-image-2.0-pro, edit photo, 怎么修图, 如何生成视频, can I animate this image, image-erase-completion, animate-anyone-gen2, wanx-background-generation-v2, emo-detect-v1, fix old picture, make dancing video, deply model, tranfer style, 搞定图像编辑, 弄好视频生成, 用 Bailian 修图, PAI or image edit, expand image canvas, remove unwanted object, restore photo quality, detect if image can animate, how to use LivePortrait, 怎么用 emo-v1, 把旧照变清晰, 修破损的老相片, console里扩画布, 旧照片变清晰, 修复破损相片, 能修老相片吗, 扩画布 console, 让旧照变清楚, 老照片修复清晰, console 扩展画布

---

# 百炼 处理和编辑图像或视频内容 (Process and edit images or video content)

> 这是一个**路径选择 skill**：帮你在多种实现方式之间做选择。具体操作请跳转到下方推荐的 detail skill。  
> This is a **routing skill**: it helps you pick the right approach. Once you've picked a path, jump to the recommended detail skill for step-by-step instructions.

## 我想做什么 (What You Want to Do)

你想对图像进行编辑（如擦除物体、修复老照片、扩展画布）或基于静态图像生成动态视频（如跳舞、说话、演唱），并希望选择最适合你技术栈和使用场景的百炼（Bailian）能力。

**典型用户问题 (Typical User Questions)**:
- 如何擦除图片中的物体？
- Can I expand the canvas of an image?
- 怎样生成舞蹈视频？
- 支持LivePortrait动态肖像吗？
- 如何检测图像是否适合动画生成？
- 能否修复老照片？

## 决策树 (Decision Tree)

按你的情况选择最合适的路径：

- **如果** 你需要程序化批量处理图像（例如调用 `qwen-image-2.0-pro` 或 `image-erase-completion`） → 使用 通过API执行图像编辑（擦除/修复/扩展等） (跳转到 `skills/bailian/api/bailian-image-edit/SKILL.md`)
- **如果** 你仅编辑单张图片且不写代码，希望所见即所得 → 使用 通过控制台可视化编辑图像 (跳转到 `skills/bailian/guide/bailian-image-edit/SKILL.md`)
- **如果** 你的目标是生成人物动作视频（如使用 `liveportrait`、`animate-anyone-gen2` 或 `emo-v1`） → 使用 生成动态视频（舞蹈/肖像/演唱等） (跳转到 `skills/bailian/api/bailian-video/SKILL.md`)
- **如果** 你不确定输入图像是否适合视频生成（例如需验证是否满足 `liveportrait-detect` 的 <10MB 和 ≤4096 像素要求） → 使用 预检图像质量与合规性 (跳转到 `skills/bailian/api/bailian-detect/SKILL.md`)
- **否则 (default)** → 先使用 **预检图像质量与合规性**，再根据结果决定是否进入视频生成流程，这是避免无效调用的最佳实践。

## 路径对比 (Path Comparison)

| 路径 (Path) | 适合场景 (Best For) | 复杂度 (Complexity) | 需要写代码 (Code Required) | 自动化友好 (Automation) | 关键事实 (Key Fact) | 详细 Skill |
|------------|---------------------|---------------------|---------------------------|------------------------|---------------------|-----------|
| 通过API执行图像编辑（擦除/修复/扩展等） | 需要程序化批量处理图像或集成到自动化流程中。 | medium | Yes | Yes | 同步调用响应时间通常在几秒内；Qwen 系列模型仅支持同步调用 | `bailian/api/bailian-image-edit` |
| 通过控制台可视化编辑图像 | 单次手动编辑，希望所见即所得操作界面。 | low | No | No | 文档未提供技术细节 | `bailian/guide/bailian-image-edit` |
| 生成动态视频（舞蹈/肖像/演唱等） | 基于静态图像创建高质量人物动作视频。 | medium | Yes | Yes | 主要采用异步任务模式；需设置 `X-DashScope-Async: enable` 请求头 | `bailian/api/bailian-video` |
| 预检图像质量与合规性 | 在生成视频前验证输入图像是否满足技术要求。 | low | Yes | Yes | 同步调用，单次请求即可获得结果；如 `emo-detect-v1` 必须提供 `parameters.ratio` 参数 | `bailian/api/bailian-detect` |

## 路径详解 (Path Details)

### 路径 1: 通过API执行图像编辑（擦除/修复/扩展等）

**适合 (Best For)**: 需要程序化批量处理图像或集成到自动化流程中。

**简要说明 (Brief Description)**: 百炼图像编辑 API 提供程序化图像处理能力，支持通用编辑、元素擦除、图像修复、画布扩展、背景生成和人像风格化。关键模型包括 `qwen-image-2.0-pro`（同步）、`wanx-x-painting`、`image-erase-completion`（擦除）、`image-out-painting`（扩展）、`wanx-background-generation-v2` 和 `wanx-style-repaint-v1`。可通过同步或异步模式调用，异步任务需使用 `X-DashScope-Async` 头并处理 `task_id`。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 冷启动 (Cold start): 同步调用响应时间通常在几秒内
- 认证方式 (Auth method): Bearer Token
- 可用地域 (Regions available): cn-hangzhou, cn-shanghai, ap-southeast-1
- 前置条件 (Prerequisites): API 密钥存储在环境变量 DASHSCOPE_API_KEY 中；所有调用必须包含 Authorization: Bearer <your_api_key>

**何时选这条路 (When to Use)**:
- 需要程序化批量处理图像
- 需要集成到自动化流程中
- 需要使用特定模型如 qwen-image-2.0-pro 进行同步编辑
- 需要执行元素擦除、图像修复、画布扩展等特定编辑操作

**何时不要选 (When NOT to Use)**:
- 只需要单次手动编辑
- 希望所见即所得操作界面
- 不需要编程或代码集成

**已知限制 (Known Limitations)**:
- 异步任务的 task ID 和图像 URL 有效期为 24 小时
- Qwen 系列模型仅支持同步调用，Wan 系列和其他功能仅支持异步任务
- 编辑图像 (Edit Image) 的 qwen-image-edit 模型仅支持输出 1 张图像 (n=1)
- Wan 系列编辑功能的 prompt 参数最多支持 800 字符
- 图像修复 (Image Inpainting) 的 prompt 参数最多支持 75 字符

**→ 详细操作 (Detailed Steps)**: See `skills/bailian/api/bailian-image-edit/SKILL.md`

### 路径 2: 通过控制台可视化编辑图像

**适合 (Best For)**: 单次手动编辑，希望所见即所得操作界面。

**简要说明 (Brief Description)**: 此路径提供图形化界面，无需编写代码即可完成图像编辑操作。适用于快速尝试或一次性任务，但不支持批量处理或自动化集成。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
（无具体技术事实提供）

**何时选这条路 (When to Use)**:
- 单次手动编辑
- 希望所见即所得操作界面

**何时不要选 (When NOT to Use)**:
- 需要程序化批量处理图像
- 需要集成到自动化流程中
- 需要代码控制编辑过程

**已知限制 (Known Limitations)**:
（无具体限制提供）

**→ 详细操作 (Detailed Steps)**: See `skills/bailian/guide/bailian-image-edit/SKILL.md`

### 路径 3: 生成动态视频（舞蹈/肖像/演唱等）

**适合 (Best For)**: 基于静态图像创建高质量人物动作视频。

**简要说明 (Brief Description)**: 百炼视频生成 API 支持文本生成视频、图像生成视频、舞蹈视频、动态肖像、演唱视频等多种功能。核心模型包括 `wan2.7-t2v`、`animate-anyone-gen2`、`liveportrait`、`emo-v1`、`videoretalk`、`emoji-v1` 和 `video-style-transform`。主要采用异步任务处理模式，需在请求头中包含 `X-DashScope-Async: enable`。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 认证方式 (Auth method): Bearer Token
- 可用地域 (Regions available): cn-hangzhou, cn-beijing, ap-southeast-1, cn-shanghai
- 前置条件 (Prerequisites): API 密钥存储在环境变量 DASHSCOPE_API_KEY 中；所有调用必须包含 Authorization: Bearer <your_api_key>；请求头必须包含 X-DashScope-Async: enable

**何时选这条路 (When to Use)**:
- 需要基于静态图像创建高质量人物动作视频
- 需要生成舞蹈视频、动态肖像、演唱视频等特定类型内容
- 需要程序化批量生成视频
- 需要集成到自动化流程中

**何时不要选 (When NOT to Use)**:
- 只需要简单编辑现有视频
- 不需要复杂的视频生成功能
- 希望所见即所得操作界面

**已知限制 (Known Limitations)**:
- 主要采用异步任务模式，需要轮询任务状态
- 不同视频生成功能有特定的输入要求，如 LivePortrait 需要先通过 LivePortrait-detect 验证图像
- AnimateAnyone 需要三步流程：检测、模板生成、视频合成
- EMO 视频生成需要先通过 EMO-detect 获取 face_bbox 和 ext_bbox 坐标
- 视频生成任务可能有分辨率、时长等限制

**→ 详细操作 (Detailed Steps)**: See `skills/bailian/api/bailian-video/SKILL.md`

### 路径 4: 预检图像质量与合规性

**适合 (Best For)**: 在生成视频前验证输入图像是否满足技术要求。

**简要说明 (Brief Description)**: 百炼图像检测 API 用于 FaceChain、LivePortrait、EMO、Wan、AnimateAnyone 等下游视频生成任务的前置校验。关键检测模型包括 `facechain-facedetect`、`liveportrait-detect`、`emo-detect-v1`、`wan2.2-s2v-detect` 和 `animate-anyone-detect-gen2`。采用同步调用模式，可快速返回人脸位置（如 `face_bbox`）或动态区域坐标。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 冷启动 (Cold start): 同步调用，单次请求即可获得结果
- 认证方式 (Auth method): Bearer Token
- 可用地域 (Regions available): cn-hangzhou, cn-shanghai, cn-beijing
- 前置条件 (Prerequisites): API 密钥存储在环境变量 DASHSCOPE_API_KEY 中；所有调用必须包含 Authorization: Bearer <your_api_key>；图像必须满足特定格式和分辨率要求

**何时选这条路 (When to Use)**:
- 在生成视频前验证输入图像是否满足技术要求
- 需要检查图像是否适合特定视频生成模型
- 需要获取人脸位置或动态区域坐标用于后续视频生成
- 需要快速同步获取检测结果

**何时不要选 (When NOT to Use)**:
- 不需要图像预检
- 已经确认图像符合要求
- 需要直接进行图像编辑或视频生成

**已知限制 (Known Limitations)**:
- 不同检测模型有特定的输入要求，如 emo-detect-v1 必须提供 parameters.ratio 参数
- 图像有格式、分辨率、文件大小限制，如 LivePortrait 检测要求图像<10MB，最大边长≤4096像素
- wan2.2-s2v-detect 不支持 parameters.ratio 参数
- 仅支持同步调用模式，不适合大批量长时间处理

**→ 详细操作 (Detailed Steps)**: See `skills/bailian/api/bailian-detect/SKILL.md`

## 路径对比维度说明 (Comparison Dimensions Explained)

- **操作方式（代码vs界面）**：API 路径需编写代码并处理认证（Bearer Token）和异步任务（task_id），而控制台路径提供无代码 GUI，适合非开发者。
- **输出类型（静态图vs动态视频）**：图像编辑路径输出静态图像（如通过 `wanx-style-repaint-v1`），视频生成路径输出动态视频（如通过 `liveportrait` 或 `emo-v1`）。
- **前置检查需求**：视频生成（如 `animate-anyone-gen2`）通常依赖预检 API（如 `animate-anyone-detect-gen2`）获取 `face_bbox` 等坐标，跳过此步可能导致生成失败。
- **批量处理能力**：API 路径（图像编辑、视频生成、检测）支持自动化批量处理，而控制台路径仅适合单次操作。

## 常见问题 (FAQ)

Q: 我应该用哪个路径开始？  
A: 如果你计划生成人物动作视频（如跳舞或说话），**务必先使用“预检图像质量与合规性”**（例如调用 `liveportrait-detect`），确认图像满足 <10MB 和 ≤4096 像素等要求，再进入视频生成流程。这是避免无效调用和资源浪费的关键步骤。

Q: 如果我的图像超过 10MB 但直接调用 `liveportrait`，会怎样？  
A: 你会遇到失败，因为 `liveportrait` 要求输入图像必须先通过 `liveportrait-detect` 验证，而该检测明确限制图像 <10MB 且最大边长 ≤4096 像素。

Q: 如果我想批量擦除图片中的物体但用了控制台编辑，会怎样？  
A: 你无法实现批量处理，因为控制台路径仅支持单次手动编辑，不支持自动化或程序化调用，也无法集成到流水线中。

Q: 使用 `emo-v1` 生成视频时，为什么必须先调用 `emo-detect-v1`？  
A: 因为 `emo-v1` 需要 `emo-detect-v1` 返回的 `face_bbox` 和 `ext_bbox` 坐标作为输入，且 `emo-detect-v1` 要求必须提供 `parameters.ratio` 参数，否则检测会失败。

Q: `wanx-x-painting` 和 `qwen-image-2.0-pro` 在调用方式上有何区别？  
A: `qwen-image-2.0-pro` 仅支持**同步调用**（几秒内返回结果），而 `wanx-x-painting` 属于 Wan 系列，仅支持**异步任务**（需轮询 `task_id`），两者不能混用调用模式。

Q: 我能否跳过预检直接生成视频？  
A: 技术上可以尝试，但高概率失败。例如 `animate-anyone-gen2` 需要三步流程（检测 → 模板 → 合成），缺少 `animate-anyone-detect-gen2` 步骤将导致后续步骤缺少必要参数。

## 相关 Skill (Related Detail Skills)

- `skills/bailian/api/bailian-image-edit/SKILL.md` — 通过API执行图像编辑（擦除/修复/扩展等）
- `skills/bailian/guide/bailian-image-edit/SKILL.md` — 通过控制台可视化编辑图像
- `skills/bailian/api/bailian-video/SKILL.md` — 生成动态视频（舞蹈/肖像/演唱等）
- `skills/bailian/api/bailian-detect/SKILL.md` — 预检图像质量与合规性