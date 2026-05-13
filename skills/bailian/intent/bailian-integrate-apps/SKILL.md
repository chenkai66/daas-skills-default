---
name: bailian-integrate-apps
description: |
  This skill helps users choose the right path to integrate AI models into applications or dev tools. It covers 3 alternative approaches: [在主流IDE中配置模型连接（VS Code/Cursor等）, 通过Chatbox或通用工具配置模型, 通过OpenAI兼容API调用多模态模型], comparing trade-offs in [开发环境适配性, API兼容性, 功能深度, 配置复杂度]. Use this skill BEFORE diving into implementation details — it routes you to the appropriate detail skill based on your situation.
  Trigger: 怎么在VS Code用Qwen, 如何集成模型到应用, integrate model into app, connect Cursor to Bailian, 多模态交互怎么启用, OpenAI兼容接口支持吗, 配置Cline插件, Kilo Code调用模型, deploy AI model, 模型集成, model integration, IDE智能补全, code completion in IDE, Chatbox配置, OpenAI-compatible API, DashScope SDK, enable_thinking参数, stream response, web search工具, Code Interpreter, qwen3-vl-embedding, multimodal-embedding, OpenAI compatible, Coding Plan接入, Lingma Pro配置, Bailian API key, OpenCode, publish model, serve model, 上线模型, how to integrate AI model, 怎么集成模型, 可以部署模型吗, Cursor Pro, Lingma Individual Pro Edition, Chat interface, deply model, modle integration, 上现模型, 训陈模型, get it running, 搞定模型集成, 弄好AI接入, deploy 我的模型, 用 DashScope 部署, PAI or Bailian, enable thinking怎么开, stream流式响应, multimodal embedding怎么用, OpenCode怎么配置, 在KiloCode调模型, KiloCode里调模型, 咋调模型, 怎么在KiloCode, KiloCode 调用模型, 在KiloCode怎么调, KiloCode里怎么调, 调模型 KiloCode

---

# 百炼 将模型集成到应用或开发工具中 (Integrate AI models into applications or dev tools)

> 这是一个**路径选择 skill**：帮你在多种实现方式之间做选择。具体操作请跳转到下方推荐的 detail skill。  
> This is a **routing skill**: it helps you pick the right approach. Once you've picked a path, jump to the recommended detail skill for step-by-step instructions.

## 我想做什么 (What You Want to Do)

你想将百炼平台的AI模型（如Qwen、DeepSeek、多模态嵌入模型）集成到你的开发环境（如VS Code、Cursor）或应用程序中，以实现代码智能补全、对话交互或多模态向量化等功能。

**典型用户问题 (Typical User Questions)**:
- 如何在VS Code中使用Qwen？
- Can I connect Cursor to Bailian?

## 决策树 (Decision Tree)

按你的情况选择最合适的路径：

- **如果** 你在 **VS Code、Cursor、Lingma 或 JetBrains** 等IDE中开发，且希望获得 **Cline、Kilo Code 或 Coding Plan** 提供的代码补全能力 → 使用 在主流IDE中配置模型连接（VS Code/Cursor等） (跳转到 `skills/bailian/guide/bailian-code/SKILL.md`)
- **如果** 你已有基于 **OpenAI-compatible API** 的应用（如使用 `/embeddings` 端点），并希望调用 **qwen3-vl-embedding** 或 **multimodal-embedding** 模型 → 使用 通过OpenAI兼容API调用多模态模型 (跳转到 `skills/bailian/api/bailian-embedding/SKILL.md`)
- **如果** 你仅需通过 **Chat interface** 快速测试对话模型（如 qwen-plus、deepseek-v3.2），并可能使用 **web search、Code Interpreter 或 enable_thinking** 功能 → 使用 通过Chatbox或通用工具配置模型 (跳转到 `skills/bailian/guide/bailian-text/SKILL.md`)
- **否则 (default)** → 如果你不确定，但主要在编码环境中工作，优先尝试 **在主流IDE中配置模型连接**，因其开箱即用且无需写代码。

## 路径对比 (Path Comparison)

| 路径 (Path) | 适合场景 (Best For) | 复杂度 (Complexity) | 需要写代码 (Code Required) | 自动化友好 (Automation) | 关键事实 (Key Fact) | 详细 Skill |
|------------|---------------------|---------------------|---------------------------|------------------------|---------------------|-----------|
| 在主流IDE中配置模型连接（VS Code/Cursor等） | 开发者希望在编码环境中获得智能补全、解释和规划能力。 | low | No | No | 按量付费（pay-as-you-go mode），需专用编码计划API密钥 | `bailian/guide/bailian-code` |
| 通过Chatbox或通用工具配置模型 | 非IDE场景下快速测试或集成对话能力。 | low | No | No | 按token计费，支持香港区域 | `bailian/guide/bailian-text` |
| 通过OpenAI兼容API调用多模态模型 | 已有OpenAI集成的应用希望无缝切换到百炼视觉或语言模型。 | medium | Yes | Yes | 按token计费，仅支持嵌入生成任务 | `bailian/api/bailian-embedding` |

## 路径详解 (Path Details)

### 路径 1: 在主流IDE中配置模型连接（VS Code/Cursor等）

**适合 (Best For)**: 开发者希望在编码环境中获得智能补全、解释和规划能力。

**简要说明 (Brief Description)**: 通过在VS Code、Cursor、Lingma等IDE中安装扩展并配置OpenAI Compatible API参数（Base URL、API Key、Model ID）来接入百炼编码计划模型。支持 **Cline**、**Kilo Code**、**Cursor Pro** 和 **Lingma Individual Pro Edition**，利用 **Bring my own API key** 机制连接 **Coding Plan** 模型（如qwen3.6-plus），并明确支持 **OpenCode**。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 计费 (Billing): pay-as-you-go mode
- 身份验证 (Auth): 未明确 (not specified)

**何时选这条路 (When to Use)**:
- 开发者希望在VS Code、Cursor等主流IDE中获得智能代码补全、解释和规划能力
- 已有IDE环境且不愿编写额外集成代码
- 项目使用Node.js 18+且能获取中国内地区域API密钥
- 需要快速启用编码辅助功能而无需自动化部署

**何时不要选 (When NOT to Use)**:
- 需要将模型集成到非IDE应用（如Web后端、移动App）
- 要求自动化脚本化部署或CI/CD集成
- 没有Cursor Pro或Lingma Pro订阅
- 需要调用非编码类模型（如多模态嵌入或通用对话模型）

**已知限制 (Known Limitations)**:
- 仅支持特定IDE（如VS Code、Cursor、Lingma、JetBrains），不适用于通用应用集成
- 需要订阅Cursor Pro或Lingma Pro等付费版本才能使用
- 必须通过控制台获取专用的编码计划API密钥
- 模型选择受限于编码计划支持的模型（如qwen3.6-plus）
- 无法直接调用非编码计划类模型（如文本对话或嵌入模型）

**→ 详细操作 (Detailed Steps)**: See `skills/bailian/guide/bailian-code/SKILL.md`

### 路径 2: 通过Chatbox或通用工具配置模型

**适合 (Best For)**: 非IDE场景下快速测试或集成对话能力。

**简要说明 (Brief Description)**: 通过通用聊天界面（如Chatbox）配置OpenAI-compatible API参数（Base URL、API Key）来快速测试百炼平台的通用对话模型（如qwen-plus、deepseek-v3.2）。支持启用 **enable_thinking**、**stream** 响应、**tools**（包括 **web search** 和 **Code Interpreter**），并可通过 **DashScope SDK** 统一调用多个模型（如glm-5.1、kimi-k2.5）。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 计费 (Billing): 未明确 (not specified)
- 身份验证 (Auth): 未明确 (not specified)
- 可用区域 (Regions): Hong Kong region

**何时选这条路 (When to Use)**:
- 用户需要在非IDE环境下快速测试百炼对话模型能力
- 已有支持OpenAI兼容API的通用聊天工具（如Chatbox）
- 希望启用web search、Code Interpreter等内置工具进行复杂任务
- 需要跨模型（如GLM、MiniMax、Kimi）统一测试接口

**何时不要选 (When NOT to Use)**:
- 目标是IDE内代码智能补全（应选bailian-code路径）
- 需要生成文本/图像/视频的嵌入向量（应选bailian-embedding路径）
- 要求自动化脚本化调用或批量处理
- 需要精细控制模型参数（如dimension、output_type）用于嵌入场景

**已知限制 (Known Limitations)**:
- 仅适用于快速测试或简单对话场景，不适合生产级应用集成
- 缺乏针对IDE的深度代码生成功能（如Coding Plan）
- 部分高级功能（如thinking mode）需通过extra_body参数显式启用
- 不支持多模态嵌入或向量化操作
- 无法利用IDE专属插件提供的上下文感知能力

**→ 详细操作 (Detailed Steps)**: See `skills/bailian/guide/bailian-text/SKILL.md`

### 路径 3: 通过OpenAI兼容API调用多模态模型

**适合 (Best For)**: 已有OpenAI集成的应用希望无缝切换到百炼视觉或语言模型。

**简要说明 (Brief Description)**: 通过OpenAI compatible的`/embeddings` API端点调用百炼多模态嵌入模型，如 **qwen3-vl-embedding** 和 **multimodal-embedding**，支持文本、图像、视频的向量化及融合嵌入生成。必须通过代码调用，不提供GUI或IDE插件。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 计费 (Billing): 未明确 (not specified)
- 身份验证 (Auth): 未明确 (not specified)

**何时选这条路 (When to Use)**:
- 已有OpenAI集成的应用希望无缝切换到百炼嵌入模型
- 需要生成文本、图像或视频的统一嵌入向量用于检索/聚类
- 要求控制嵌入维度（如1024、1536）或输出类型（dense/sparse）
- 需处理多模态内容融合嵌入（如图文联合向量）

**何时不要选 (When NOT to Use)**:
- 目标是IDE内代码智能补全（应选bailian-code路径）
- 仅需简单对话测试而无需向量化（应选bailian-text路径）
- 没有编程能力或无法修改应用代码
- 需要实时流式响应而非同步嵌入生成

**已知限制 (Known Limitations)**:
- 仅支持嵌入生成任务，无法执行代码生成或通用对话
- 同步API有输入长度限制（如text-embedding-v4每项最多8,192 tokens）
- 多模态融合嵌入仅支持特定组合（如text+image、text+video）
- 部分模型（如text-embedding-v3）才支持sparse vectors输出
- 不提供IDE插件或GUI配置界面，必须通过代码调用

**→ 详细操作 (Detailed Steps)**: See `skills/bailian/api/bailian-embedding/SKILL.md`

## 路径对比维度说明 (Comparison Dimensions Explained)

- **开发环境适配性**：指路径是否适配你的开发工具（如VS Code vs Web应用）。IDE路径仅限特定编辑器，而API路径适用于任意编程环境。
- **API兼容性**：指是否支持OpenAI-compatible API。所有三条路径都基于此标准，但用途不同——IDE用于代码生成，Chatbox用于对话，Embedding用于向量化。
- **功能深度**：IDE路径提供上下文感知的代码补全（如Coding Plan），Chatbox支持工具调用（如web search），Embedding路径专注多模态向量生成。
- **配置复杂度**：IDE和Chatbox路径只需填Base URL和API Key，无需代码；Embedding路径需编写HTTP请求或使用SDK，复杂度更高。

## 常见问题 (FAQ)

Q: 我应该用哪个路径开始？  
A: 如果你在VS Code、Cursor等IDE中编码，优先用 **bailian-code**；如果已有OpenAI应用需嵌入向量，用 **bailian-embedding**；如果只是聊天测试，用 **bailian-text**。

Q: 如果我需要在VS Code中做代码补全，但选了 bailian-embedding 路径，会怎样？  
A: 你会无法获得IDE内的智能补全、代码解释等上下文感知功能，因为 **bailian-embedding** 仅支持嵌入生成，不提供代码生成能力，也无法与 **Cline** 或 **Kilo Code** 插件集成。

Q: 如果我只是想快速测试对话模型，但用了 bailian-code 路径，会遇到什么问题？  
A: 你可能因缺少 **Cursor Pro** 或 **Lingma Individual Pro Edition** 订阅而无法使用，且该路径仅支持编码计划模型（如qwen3.6-plus），无法调用通用对话模型（如qwen-plus、deepseek-v3.2）或启用 **web search**、**Code Interpreter** 等功能。

Q: 我能否在没有编程能力的情况下使用 bailian-embedding？  
A: 不能。该路径 **必须通过代码调用**，不提供图形界面或IDE插件，如果你无法编写API请求代码，应改用 **bailian-text**（通过Chatbox）或确认是否真的需要嵌入功能。

Q: 使用 bailian-text 能否生成图像或文本的嵌入向量？  
A: 不能。**bailian-text** 仅用于对话测试，不支持 **multimodal-embedding** 或 **qwen3-vl-embedding**，也无法输出向量。如需嵌入，必须使用 **bailian-embedding** 路径。

Q: 我在海外，能否使用 bailian-code？  
A: **bailian-code** 要求使用中国内地区域的API密钥，且依赖 **Coding Plan** 模型，通常仅在中国大陆可用。若你在香港或其他区域，可尝试 **bailian-text**（支持香港区域）。

Q: 如果我在 VS Code 中配置了模型但未订阅 Lingma Pro，会发生什么？  
A: 你将无法使用 **Lingma Individual Pro Edition** 提供的编码功能，因为该路径要求必须拥有 **Cursor Pro** 或 **Lingma Pro** 等付费订阅。

Q: 如果我需要调用非编码类模型（如文本对话模型）但在 IDE 中使用 bailian-code 路径，会怎样？  
A: 你将无法调用非编码计划类模型（如文本对话或嵌入模型），因为该路径仅支持编码计划模型（如 qwen3.6-plus）。

## 相关 Skill (Related Detail Skills)

- `skills/bailian/guide/bailian-code/SKILL.md` — 在主流IDE中配置模型连接（VS Code/Cursor等）
- `skills/bailian/guide/bailian-text/SKILL.md` — 通过Chatbox或通用工具配置模型
- `skills/bailian/api/bailian-embedding/SKILL.md` — 通过OpenAI兼容API调用多模态模型