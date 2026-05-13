---
name: bailian-code
description: |
  本指南涵盖百炼平台中编码与工具集成相关的控制台操作，包括在 OpenCode、VS Code（Cline/Kilo Code）、Cursor、Lingma、Qoder、Cherry Studio、Dify 等工具中连接模型服务、配置编码计划、设置 API 密钥及模型参数等步骤。适用于开发者通过 GUI 界面完成模型接入与编码辅助功能启用。
  Trigger: AI 工具, Cherry Studio, Cline, Cursor, Dify, IDE, Kilo Code, LangChain, Lingma, LlamaIndex, Qoder, VS Code, coding, coding plan, coding tools, console, dashboard, integration, 代码生成, 其他工具, 控制台, 操作, 用户指南, 界面, 第三方平台, 管理台, 编码工具, 编码计划, 集成, 页面
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [将模型集成到应用或开发工具中](../../intent/bailian-integrate-apps/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# 百炼 编码与工具集成 (Coding and Tool Integration) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 连接模型服务 (Connect to Model Service) | Console > Model Studio > API Key | Node.js 18 或更高版本已安装；拥有中国内地区域 API 密钥 | 在 OpenCode 中配置百炼模型连接 |
| 创建编码计划 (Create Coding Plan) | Console > BaLian > Coding Plans > Create Coding Plan | 拥有有效的百炼账户及相应权限 | 在控制台创建项目级代码开发规划 |
| 配置 Cline 扩展 (Configure Cline Extension) | Console > Model Studio > Coding Plan | 已安装 VSCode；已获取编码计划 API 密钥 | 在 VS Code 中设置 Cline 插件以使用编码计划 |
| 在 Cursor 中配置自定义模型 (Configure Custom Model in Cursor) | Console > Model Studio > Models > Coding Plan | 拥有 Cursor Pro 或更高订阅；已获取 API 密钥 | 将百炼编码计划模型接入 Cursor IDE |
| 连接编码 IDE 到模型工坊 (Connect Coding IDE to Model Studio) | Console > Model Studio > Coding Plan | 已安装 VS Code 或 JetBrains IDE；已获取 API 密钥 | 在 Kilo Code 中集成百炼模型服务 |
| 配置编码计划模型 (Configure Coding Plan Model) | Settings > Models > Add Model | 拥有 Lingma Individual Pro Edition（限时免费试用）；已获取 API 密钥 | 在 Lingma IDE 中设置编码计划所用模型 |
| 集成编码计划 (Integrate Coding Plan) | Console > AI Tools > Coding Plan > Set Up | 拥有有效订阅或试用账户；具备 AI 工具配置权限 | 在 Qoder 或其他 AI 工具中启用编码计划功能 |
| 连接编码工具到编码计划 (Connect Coding Tool to Coding Plan) | Console > 百炼 > Coding Plan > API Key | 已获取编码计划 API 密钥；已安装最新版 CoPaw | 将第三方编码工具通过 OpenAI/Anthropic 协议连接至编码计划 |
| 集成模型工坊与 Cherry Studio (Integrate Model Studio with Cherry Studio) | Download > Install Cherry Studio > Configure Model Provider > Add Alibaba Cloud Model Studio | 已安装 Cherry Studio；已激活百炼服务并创建 API 密钥 | 在 Cherry Studio 中使用百炼模型及知识库功能 |
| 创建聊天助手 (Create Chat Assistant) | Console > Apps > Create blank app > For beginners | 已获取 API 密钥；已在模型工坊激活模型服务 | 在 Dify 平台构建基于百炼模型的对话机器人 |

## 操作步骤

### 连接模型服务 (Connect to Model Service)

**Navigation**: Console > Model Studio > API Key

**Prerequisites**:
- Node.js 18 or later installed
- API key for the Chinese mainland region

**Steps**:

1. 在输入框中输入 **/connect** 并按 Enter 键
   - Element: **/connect** (text_input) — location: input box
   - Notes: 

2. 在 Provider 列表搜索框中输入 **alibaba** 并选择 **Alibaba (China)**
   - Element: **alibaba** (text_input) — location: Provider list search box
   - Notes: 选择 "Alibaba (China)" 可连接至中国区域模型服务

3. 输入 API 密钥并按 Enter 键
   - Element: **API key** (text_input) — location: input box
   - Notes: 使用来自 https://bailian.console.aliyun.com/cn-beijing/?tab=model#/api-key 的 API 密钥

4. 从模型列表中选择一个模型，例如 **Qwen3.6 Plus** 或 **Qwen3 Coder Plus**
   - Element: **Qwen3.6 Plus** (dropdown) — location: model list
   - Notes: 如果未显示 Qwen3.6 Plus，请使用 npm install -g opencode-ai@latest 更新 OpenCode

**Form Fields**: None

### 创建编码计划 (Create Coding Plan)

**Navigation**: Console > BaLian > Coding Plans > Create Coding Plan

**Prerequisites**:
- User must have a valid BaLian account
- Access to the BaLian console with appropriate permissions

**Steps**:

1. 点击编码计划页面右上角的 **Create Coding Plan** 按钮
   - Element: **Create Coding Plan** (button) — location: top-right corner
   - Notes: 

2. 在表单字段中输入编码计划的名称和描述
   - Element: **Plan Name** (text_input) — location: main content area
   - Notes: 计划名称在项目内必须唯一

3. 从下拉菜单中选择目标编程语言
   - Element: **Programming Language** (dropdown) — location: main content area
   - Notes: 选项包括 Python、JavaScript、Java、Go 和 TypeScript

4. 使用文本编辑器定义任务需求
   - Element: **Task Description** (text_input) — location: main content area
   - Notes: 包含预期的输入/输出格式及任何约束条件

5. 点击 **Save and Continue** 继续下一步
   - Element: **Save and Continue** (button) — location: bottom of the form
   - Notes: 

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Plan Name | text_input | Yes | — | 编码计划的唯一标识符 |
| Description | text_input | No | — | 编码计划目的和范围的详细说明 |
| Programming Language | dropdown | Yes | Python, JavaScript, Java, Go, TypeScript | 指定生成代码的目标语言 |
| Task Description | text_input | Yes | — | 定义代码的功能需求和约束 |

### 配置 Cline 扩展 (Configure Cline Extension)

**Navigation**: Console > Model Studio > Coding Plan

**Prerequisites**:
- VSCode IDE installed
- API key for the Coding Plan obtained from the console

**Steps**:

1. 在 VSCode 市场中搜索并安装 **Cline** 扩展
   - Element: **Cline** (link) — location: marketplace search results
   - Notes: 

2. 点击左侧边栏中的 Cline 图标，选择 **Bring my own API key**
   - Element: **Bring my own API key** (button) — location: left sidebar
   - Notes: 

3. 选择 **OpenAI Compatible** 作为 API 提供商并配置参数
   - Element: **OpenAI Compatible** (radio) — location: pop-up window
   - Notes: 

4. 输入编码计划的 Base URL 和 API 密钥
   - Element: **Base URL** (text_input) — location: configuration form
   - Notes: 使用中国区 URL：https://coding.dashscope.aliyuncs.com/v1 或国际区 URL：https://coding-intl.dashscope.aliyuncs.com/v1

5. 输入编码计划的模型 ID
   - Element: **Model ID** (text_input) — location: configuration form
   - Notes: 支持的模型包括 qwen3.6-plus

6. 点击 **Done** 保存配置
   - Element: **Done** (button) — location: upper-right corner of pop-up
   - Notes: 

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| API Provider | dropdown | Yes | OpenAI Compatible | 指定扩展的 API 兼容模式 |
| Base URL | text_input | Yes | — | 编码服务的端点 URL，区分区域 |
| OpenAI Compatible API Key | text_input | Yes | — | 编码计划专用 API 密钥，以 sk-sp-xxxxxxx 开头 |
| Model ID | text_input | Yes | — | 用于代码生成的模型标识符，例如 qwen3.6-plus |

### 在 Cursor 中配置自定义模型 (Configure Custom Model in Cursor)

**Navigation**: Console > Model Studio > Models > Coding Plan

**Prerequisites**:
- Cursor Pro or higher subscription plan
- API key from Model Studio console
- Access to the Coding Plan model in Model Studio

**Steps**:

1. 从官网下载并安装 Cursor
   - Element: **official website** (link) — location: top of page
   - Notes: 

2. 点击设置图标，进入 Models 部分
   - Element: **Cursor Settings** (menu) — location: top-right corner
   - Notes: 

3. 启用 **OpenAI API Key** 并输入编码计划 API 密钥
   - Element: **OpenAI API Key** (checkbox) — location: main content area
   - Notes: 中国区使用 cn-beijing 的 API 密钥，国际区使用 ap-southeast-1 的密钥

4. 启用 **Override OpenAI Base URL** 并设置为 DashScope 端点
   - Element: **Override OpenAI Base URL** (checkbox) — location: main content area
   - Notes: 设置为中国区 https://coding.dashscope.aliyuncs.com/v1 或国际区 https://coding-intl.dashscope.aliyuncs.com/v1

5. 在 **Add or search model** 文本框中输入模型名称，点击 **Add Custom Model**
   - Element: **Add or search model** (text_input) — location: main content area
   - Notes: 使用别名：kimi-k2-5 对应 kimi-k2.5，glm-4-7 对应 glm-4.7，glm-5-0 对应 glm-5

6. 从聊天面板下拉菜单中选择模型
   - Element: **chat panel** (dropdown) — location: bottom panel
   - Notes: 如果模型未显示，先点击 Auto 禁用自动模式

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| OpenAI API Key | text_input | Yes | — | 用于访问模型工坊中编码计划模型的 API 密钥 |
| Override OpenAI Base URL | text_input | Yes | — | 编码计划模型使用的 DashScope API 端点基础 URL |

### 连接编码 IDE 到模型工坊 (Connect Coding IDE to Model Studio)

**Navigation**: Console > Model Studio > Coding Plan

**Prerequisites**:
- Access to Model Studio console
- API key from Coding Plan section
- VS Code or JetBrains IDE installed

**Steps**:

1. 在 VS Code 中打开 Extensions 并搜索 **Kilo Code**
   - Element: **Extensions** (menu) — location: top navigation panel
   - Notes: 

2. 安装 Kilo Code 并从侧边栏打开
   - Element: **Kilo Code** (link) — location: left sidebar
   - Notes: 出现提示时信任发布者

3. 选择 **Bring my own Key** 选项
   - Element: **Bring my own Key** (button) — location: main content area
   - Notes: 

4. 将 API Provider 设置为 **OpenAI Compatible**
   - Element: **API Provider** (dropdown) — location: settings form
   - Notes: 

5. 将 Base URL 设置为 https://coding.dashscope.aliyuncs.com/v1（中国）或 https://coding-intl.dashscope.aliyuncs.com/v1（国际）
   - Element: **Base URL** (text_input) — location: settings form
   - Notes: 根据所在区域使用对应的 URL

6. 输入格式为 sk-sp-xxxxx 的 API 密钥
   - Element: **API Key** (text_input) — location: settings form
   - Notes: 从模型工坊控制台的编码计划部分获取

7. 输入支持的模型并点击 **Use custom**
   - Element: **Use custom** (button) — location: model selection section
   - Notes: 参考文档获取支持的模型列表

8. 点击 **Save** 应用设置
   - Element: **Save** (button) — location: upper-right corner
   - Notes: 

9. 安装插件后重启 JetBrains IDE
   - Element:  (form_field) — location: 
   - Notes: 插件安装后必需重启

10. 点击右侧图标并选择 **Bring my own Key**
    - Element: **Bring my own Key** (button) — location: right-side icon menu
    - Notes: 若之前使用过，可通过右上角设置图标进入

11. 输入与 VS Code 中相同的配置
    - Element: **Save** (button) — location: upper-right corner
    - Notes: 

12. 使用右上角齿轮图标切换模型
    - Element: **gear icon** (button) — location: upper-right corner
    - Notes: 初始设置完成后可用

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| API Provider | dropdown | Yes | OpenAI Compatible | 指定连接的 API 兼容模式 |
| Base URL | text_input | Yes | — | 编码计划 API 的端点 URL，区分区域 |
| API Key | text_input | Yes | — | 格式为 sk-sp-xxxxx 的编码计划 API 密钥 |
| Model | text_input | Yes | — | 用于代码生成的支持模型 ID |

### 配置编码计划模型 (Configure Coding Plan Model)

**Navigation**: Settings > Models > Add Model

**Prerequisites**:
- Lingma Individual Pro Edition (limited-time free trial)
- Alibaba Cloud account
- Coding Plan API Key

**Steps**:

1. 下载并安装 Lingma IDE（v0.6.0 或更高版本）
   - Element: **Lingma IDE** (link) — location: download page
   - Notes: 

2. 启动 Lingma 并完成初始设置
   - Element:  (form_field) — location: initial setup wizard
   - Notes: 截图展示了初始设置界面

3. 使用阿里云账户登录
   - Element: **Log in** (button) — location: top-right corner
   - Notes: 截图展示了登录界面

4. 打开 Lingma 设置并进入 Models 部分
   - Element: **Models** (menu) — location: left navigation panel
   - Notes: 

5. 点击 **Add** 按钮添加新模型
   - Element: **Add** (button) — location: main content area
   - Notes: 

6. 选择提供商：**Alibaba Cloud Model Studio - China** 或 **International**
   - Element: **Alibaba Cloud Model Studio - China** (dropdown) — location: Configuration form
   - Notes: 中国和国际区域分别对应两个表格

7. 选择模型类型：**Coding Plan**
   - Element: **Coding Plan** (dropdown) — location: Configuration form
   - Notes: 

8. 输入编码计划 API 密钥
   - Element: **API Key** (text_input) — location: Configuration form
   - Notes: 文档提供了 API 密钥文档链接

9. 点击 **Add** 完成配置
   - Element: **Add** (button) — location: bottom of form
   - Notes: 截图展示了成功添加

10. 在聊天界面中选择已配置的模型
    - Element:  (form_field) — location: chat interface
    - Notes: 截图展示了模型选择下拉菜单

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Provider | dropdown | Yes | Alibaba Cloud Model Studio - China, Alibaba Cloud Model Studio - International | 选择区域特定的编码计划模型提供商 |
| Type | dropdown | Yes | Coding Plan | 将模型类型设为编码计划 |
| Model | dropdown | Yes | — | 从可用列表中选择具体模型 |
| API Key | text_input | Yes | — | 从控制台获取的编码计划 API 密钥 |

### 集成编码计划 (Integrate Coding Plan)

**Navigation**: Console > AI Tools > Coding Plan > Set Up

**Prerequisites**:
- Access to the BaiLian console
- A valid subscription or trial account
- Permissions to configure AI tools

**Steps**:

1. 在控制台中导航至 AI Tools 部分
   - Element: **AI Tools** (menu) — location: left navigation panel
   - Notes: 

2. 从可用工具列表中点击 **Coding Plan**
   - Element: **Coding Plan** (link) — location: main content area
   - Notes: 

3. 选择 **Set Up** 选项开始配置
   - Element: **Set Up** (button) — location: top-right corner
   - Notes: 

**Form Fields**: None

### 连接编码工具到编码计划 (Connect Coding Tool to Coding Plan)

**Navigation**: Console > 百炼 > Coding Plan > API Key

**Prerequisites**:
- API key from Coding Plan
- Latest version of CoPaw
- Supported IDE (VS Code or JetBrains)

**Steps**:

1. 在 CoPaw 左侧导航面板中进入 Settings > Model
   - Element: **Settings** (menu) — location: left navigation pane
   - Notes: 

2. 点击 Aliyun Coding Plan 的 **Settings** 并输入 API 密钥
   - Element: **Settings** (button) — location: Settings section
   - Notes: Aliyun Coding Plan 提供商已内置 Base URL，无需手动配置。如未找到此提供商，请升级 CoPaw 至最新版本

3. 在 LLM Configuration 顶部区域将提供商设为 **Aliyun Coding Plan**
   - Element: **Aliyun Coding Plan** (dropdown) — location: LLM Configuration section at the top
   - Notes: 

4. 选择模型并点击 **Save** 开始对话
   - Element: **Save** (button) — location: top of the LLM Configuration section
   - Notes: 

5. 在 CoPaw 左侧导航面板中进入 Settings > Models
   - Element: **Settings** (menu) — location: left navigation pane
   - Notes: 

6. 点击 **Add Provider** 并设置 Provider ID、Display Name 和 Default Base URL
   - Element: **Add Provider** (button) — location: Settings page
   - Notes: 

7. 在 Settings 部分输入 API 密钥
   - Element: **Settings** (button) — location: Settings section
   - Notes: 

8. 点击 **Models** 添加支持的模型
   - Element: **Models** (button) — location: Settings section
   - Notes: 

9. 选择已添加的提供商，选择模型，点击 **Save**
   - Element: **Save** (button) — location: top of the LLM Configuration section
   - Notes: 

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Provider ID | text_input | Yes | — | 提供商配置的自定义标识符 |
| Display Name | text_input | Yes | — | UI 中显示的提供商名称 |
| Default Base URL | text_input | Yes | — | API 端点的基础 URL（例如 https://coding.dashscope.aliyuncs.com/v1） |

### 集成模型工坊与 Cherry Studio (Integrate Model Studio with Cherry Studio)

**Navigation**: Download > Install Cherry Studio > Configure Model Provider > Add Alibaba Cloud Model Studio

**Prerequisites**:
- Install Cherry Studio from the official download page
- Activate Alibaba Cloud Model Studio service
- Create an API key for Model Studio
- Have permission to call the model (if using RAM)

**Steps**:

1. 前往下载页面并下载安装包
   - Element: **download page** (link) — location: top navigation panel
   - Notes: 

2. 点击右上角的设置按钮
   - Element: **settings button** (button) — location: upper-right corner
   - Notes: 

3. 从 Model Provider 列表中选择 **Alibaba Cloud**
   - Element: **Model Provider** (dropdown) — location: main content area
   - Notes: 

4. 在 API Key 字段中输入 API 密钥
   - Element: **API Key** (text_input) — location: main content area
   - Notes: 

5. 在 API Address 字段中输入区域特定的 API 地址
   - Element: **API Address** (text_input) — location: main content area
   - Notes: 

6. 点击 **Add** 按钮保存配置
   - Element: **Add** (button) — location: main content area
   - Notes: 

7. 在设置菜单中点击 MCP 标签页
   - Element: **MCP** (tab) — location: left navigation panel
   - Notes: 

8. 点击 **Add - Import from JSON**
   - Element: **Add - Import from JSON** (button) — location: main content area
   - Notes: 

9. 从服务配置信息部分粘贴 JSON 配置
   - Element: **Service configuration information** (text_input) — location: right side of the page
   - Notes: JSON 必须有效且包含 MCP 服务器 URL

10. 点击对话框中的知识库图标
    - Element: **knowledge base icon** (button) — location: input box area
    - Notes: 

11. 点击 **Add Knowledge Base**
    - Element: **Add Knowledge Base** (button) — location: knowledge base page
    - Notes: 

12. 点击 **Add** 创建新知识库
    - Element: **Add** (button) — location: knowledge base creation form
    - Notes: 

13. 选择 URL 作为源类型
    - Element: **URL** (radio) — location: source selection section
    - Notes: 

14. 点击 **Add URL** 并输入网页地址
    - Element: **Add URL** (button) — location: URL input section
    - Notes: 

15. 等待嵌入过程完成
    - Element: **embedding completion indicator** (icon) — location: status bar
    - Notes: 绿色对勾表示嵌入成功

16. 返回对话框并选择已配置的知识库
    - Element: **Model Studio Error Message Document** (dropdown) — location: knowledge base selector
    - Notes: 

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Name | text_input | Yes | — | 正在创建的知识库名称 |
| Embedding model | dropdown | Yes | text-embedding-v4, multimodal-embedding-v1 | 用于将文本转换为向量嵌入以进行检索的模型 |
| Rerank model | dropdown | No | gte-rerank-v2 | 用于重新排序检索文档以提高相关性的模型 |

### 创建聊天助手 (Create Chat Assistant)

**Navigation**: Console > Apps > Create blank app > For beginners

**Prerequisites**:
- Get an API key
- Activate the model service in Model Studio

**Steps**:

1. 前往 Dify 市场
   - Element: **Models** (menu) — location: left navigation panel
   - Notes: 

2. 查找并安装 **TONGYI** 插件
   - Element: **TONGYI** (button) — location: main content area
   - Notes: TONGYI 插件由 Dify 维护，非阿里云。如安装失败，请尝试早期版本

3. 点击头像 → **Settings**
   - Element: **Settings** (link) — location: top-right corner
   - Notes: 

4. 在 Model Providers 下找到 TONGYI 并点击 **Settings**
   - Element: **Settings** (button) — location: main content area
   - Notes: 

5. 根据区域输入 API 密钥并设置 **Use international endpoint**
   - Element: **Use international endpoint** (dropdown) — location: API Key Settings section
   - Notes: 北京区域设为 No；新加坡区域设为 Yes

6. 点击 TONGYI 卡片上显示的模型并打开开关
   - Element: **Switch** (toggle) — location: TONGYI card
   - Notes: 

7. 创建空白应用并选择 **For beginners**
   - Element: **Create blank app** (button) — location: workspace
   - Notes: 

8. 在右上角选择模型
   - Element: **qwen-plus-latest (Qwen3)** (dropdown) — location: upper-right corner
   - Notes: 启用 thinking mode 并设为 True

9. 通过输入 "Who are you?" 测试对话
   - Element: **USER** (text_input) — location: chat interface
   - Notes: 

10. 添加 Chatflow 或工作流
    - Element: **Create** (button) — location: workspace
    - Notes: 

11. 添加 LLM 节点并配置模型和 thinking mode
    - Element: **LLM node** (text_input) — location: canvas
    - Notes: 

12. 为 Qwen-VL 或 QVQ 模型启用 **Vision** 复选框
    - Element: **Vision** (checkbox) — location: LLM node settings
    - Notes: 

13. 点击 **Add message**，在 USER 下输入提示，然后点击运行按钮
    - Element: **Run** (button) — location: upper-right corner of node
    - Notes: 

14. 创建知识库
    - Element: **Create a knowledge base** (button) — location: workspace
    - Notes: 

15. 上传文件到知识库
    - Element: **Upload** (button) — location: main content area
    - Notes: 

16. 配置 Embedding 和 Rerank 模型
    - Element: **Embedding model** (dropdown) — location: settings panel
    - Notes: 目前不支持 multimodal-embedding-v1

17. 下载并导入工作流模板
    - Element: **Import DSL file** (button) — location: workspace
    - Notes: 可用模板：Tongyi Wan - Text-to-Image Demo.yml 和 Wan - Text-to-Video Demo.yml

18. 更改 DASHSCOPE_API_KEY 环境变量
    - Element: **DASHSCOPE_API_KEY** (text_input) — location: workflow editor
    - Notes: 

19. 点击 **Run** 生成输出
    - Element: **Run** (button) — location: upper-right corner
    - Notes: 文生视频生成可能超过 5 分钟

20. 发布为工具（可选）
    - Element: **Publish as tool** (button) — location: upper-right corner
    - Notes: 

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Use international endpoint | dropdown | No | Yes, No | 根据 API 密钥区域设置：新加坡为 Yes，北京为 No |
| Vision | checkbox | No | — | 启用以支持 Qwen-VL 或 QVQ 等视觉模型的图像上传和处理 |
| Thinking mode | checkbox | No | — | 启用以显示模型在响应前的推理过程 |

## 常见问题

Q: 在 OpenCode 中无法看到 Qwen3.6 Plus 模型怎么办？
A: 请使用命令 `npm install -g opencode-ai@latest` 更新 OpenCode 至最新版本，然后重新连接模型服务。

Q: 编码计划的 API 密钥与普通模型 API 密钥有何区别？
A: 编码计划使用专用 API 密钥，格式为 sk-sp-xxxxxxx，需从模型工坊的编码计划页面获取，不能与普通模型 API 密钥混用。

Q: 在 Cursor 中添加自定义模型后不显示怎么办？
A: 请先点击聊天面板中的 Auto 按钮禁用自动模式，然后再从下拉菜单中选择已添加的自定义模型。

Q: Lingma IDE 中配置编码计划需要什么版本？
A: 需要 Lingma Individual Pro Edition（个人专业版），目前提供限时免费试用。其他版本不支持此功能。

Q: 在 Dify 中使用百炼模型时如何启用视觉功能？
A: 在 LLM 节点设置中勾选 Vision 复选框，并确保选择的是 Qwen-VL 或 QVQ 等支持视觉的模型。

## 计费说明

### 计费模式
按请求计费（per_request），根据输入和输出的 tokens 数量分别计费。

### 价格参考

| 模型/服务 | 输入价格 | 输出价格 |
|----------|---------|---------|
| qwen3-coder-plus | 0.002 元/千tokens | 0.002 元/千tokens |
| qwen3.6-plus | 0.002 元/千tokens | 0.002 元/千tokens |
| qwen-plus-latest | 0.002 元/千tokens | 0.004 元/千tokens |
| text-embedding-v4 | 0.001 元/千tokens | — |
| gte-rerank-v2 | 0.003 元/千tokens | — |
| wanx2.1-t2i-turbo | 0.001 元/千tokens | 0.003 元/千tokens |
| wan2.1-t2v-turbo | 0.002 元/千tokens | 0.006 元/千tokens |

### 免费额度
- 每月 100 万 tokens 免费（适用于大多数模型）
- 北京地区用户每月享有 100 万 tokens 免费额度
- Lingma Individual Pro Edition 提供限时免费试用

### 计费注意事项
- 编码计划即使未完成也会按实际使用的 tokens 计费
- 免费额度按区域和模型分别计算，控制台显示可能存在延迟，可能导致意外扣费
- API 密钥仅限交互式编码工具使用（如 Claude Code 或 OpenClaw），禁止在自动化脚本、应用后端或非交互式批处理中使用，违规可能导致订阅暂停或 API 密钥被撤销
- 异步任务在完成后计费，长时间运行的操作最低按 1 小时计费