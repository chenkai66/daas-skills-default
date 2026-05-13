---
name: bailian-coding_and_tool_integration
description: |
  百炼 编码与工具集成 API 提供代码生成、代码补全、代码解释器、GUI 自动化交互以及 MCP（Model Context Protocol）外部工具集成能力。支持多种专用模型，包括 Qwen-Coder 系列、GUI-Plus、Qwen-Max/Plus/Flash 等，适用于编程辅助、数学计算、数据分析、UI 自动化测试、第三方服务调用等场景。开发者可通过 OpenAI 兼容接口、DashScope SDK 或直接 HTTP 调用使用这些能力。
  Trigger: API, API集成, code, code generation, code interpreter, coder, tool integration, GUI interaction, GUI交互, UI automation, UI自动化, MCP, qwen-coder, qwen3-coder, 代码, 代码生成, 代码补全, 代码解释器, 工具集成, GUI自动化, 界面交互, 编程API, 代码能力, 外部工具, 自动化操作, 交互式编程
---

# 百炼 编码与工具集成 (Coding and Tool Integration)

## 能力概述

| 子能力 | 模型 | 调用模式 | 说明 |
|--------|------|----------|------|
| 代码能力 (Code Capabilities) | qwen3-coder-next, qwen3-coder-plus, qwen2.5-coder-7b-instruct 等 11 个 | OpenAI 兼容 | 支持代码生成、补全和工具调用的专用代码模型 |
| MCP连接 (MCP) | qwen3.6-plus, qwen3.5-plus, qwen3.5-flash 等 10 个 | OpenAI 兼容（流式） | 通过 MCP 协议连接外部工具服务器，支持 SSE 流式交互 |
| 代码解释器 (Code Interpreter) | qwen3-max-2026-01-23, qwen3.6-plus, qwen3-coder-next 等 15 个 | 流式 | 启用内置 Python 沙箱执行代码，用于数学计算和数据分析 |
| GUI交互 (GUI Interaction) | gui-plus, gui-plus-2026-02-26 | 同步 | 基于多模态输入解析界面并生成鼠标/键盘操作指令 |
| 与GUI交互 (Interact with GUI) | gui-plus-2026-02-26, gui-plus | OpenAI 兼容 | 使用专用 GUI-Plus 模型与图形界面进行交互 |

## 模型选择指南

### 代码能力 (Code Capabilities)

| 模型 ID | 调用模式 |
|---------|----------|
| qwen3-coder-next | OpenAI 兼容 |
| qwen3-coder-plus | OpenAI 兼容 |
| qwen2.5-coder-7b-instruct | OpenAI 兼容 |
| qwen2.5-coder-14b-instruct | OpenAI 兼容 |
| qwen2.5-coder-32b-instruct | OpenAI 兼容 |
| qwen-coder-turbo-0919 | OpenAI 兼容 |
| qwen-coder-turbo-latest | OpenAI 兼容 |
| qwen-coder-turbo | OpenAI 兼容 |
| qwen2.5-coder | OpenAI 兼容 |
| qwen3-coder | OpenAI 兼容 |
| qwen3-coder-flash | OpenAI 兼容 |

### MCP连接 (MCP)

| 模型 ID | 调用模式 |
|---------|----------|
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

### 代码解释器 (Code Interpreter)

| 模型 ID | 调用模式 |
|---------|----------|
| qwen3-max-2026-01-23 | 流式 |
| qwen3.6-plus | 流式 |
| qwen3.6-plus-2026-04-02 | 流式 |
| qwen3.5-plus | 流式 |
| qwen3.5-plus-2026-02-15 | 流式 |
| qwen3.5-flash | 流式 |
| qwen3.5-flash-2026-02-23 | 流式 |
| qwen3.5-397b-a17b | 流式 |
| qwen3.5-122b-a10b | 流式 |
| qwen3.5-27b | 流式 |
| qwen3.5-35b-a3b | 流式 |
| qwen3-coder-next | 流式 |
| qwen3-max | 流式 |
| qwen3-max-preview | 流式 |
| qwen3-max-thinking | 流式 |

### GUI交互 (GUI Interaction)

| 模型 ID | 调用模式 |
|---------|----------|
| gui-plus | 同步 |
| gui-plus-2026-02-26 | 同步 |

### 与GUI交互 (Interact with GUI)

| 模型 ID | 调用模式 |
|---------|----------|
| gui-plus-2026-02-26 | OpenAI 兼容 |
| gui-plus | OpenAI 兼容 |

## API 调用模式

### 认证方式
推荐使用 **Bearer Token** 方式进行认证：
- 请求头格式：`Authorization: Bearer <your_api_key>`
- 凭据环境变量：`DASHSCOPE_API_KEY`
- 在初始化 OpenAI 客户端或 DashScope SDK 时传入该密钥

### 服务端点 (Endpoint)
API 使用区域化端点，基础 URL 模式为：
- 中国内地：`https://dashscope.aliyuncs.com`
- 国际区域：`https://dashscope-intl.aliyuncs.com`

常用完整端点包括：
- OpenAI 兼容接口：`https://dashscope.aliyuncs.com/compatible-mode/v1/chat/completions`
- Responses API：`https://dashscope.aliyuncs.com/compatible-mode/v1/responses`
- 多模态对话：`https://dashscope.aliyuncs.com/api/v1/multi-modal/conversation`
- 文本生成服务：`https://dashscope.aliyuncs.com/api/v1/services/aigc/text-generation/generation`

### OpenAI 兼容
使用标准 OpenAI SDK 调用：
1. 设置 `base_url` 为兼容模式端点
2. 设置 `api_key` 为 DashScope API Key
3. 调用 `chat.completions.create()` 或 `responses.create()`
4. 对于流式响应，设置 `stream=True` 并迭代事件

### 流式 (Streaming)
代码解释器和部分 MCP 调用仅支持流式：
1. 设置 `stream=True`（Python SDK）或 `"stream": true`（HTTP）
2. 对于 HTTP 请求，添加头 `X-DashScope-SSE: enable`
3. 逐块读取 SSE 事件，处理 `reasoning_content`（思考过程）和 `content`（最终回答）
4. 最后接收 `usage` 字段获取 token 消耗

### 同步
GUI 交互默认为同步调用：
1. 发送 POST 请求到多模态对话端点
2. 在请求体中包含系统提示（system prompt）、用户图像和文本指令
3. 等待完整响应，解析返回的工具调用指令（如 `computer_use`）

## 参数参考

### 代码能力 (Code Capabilities)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| model | string | 是 | 使用的模型 ID，如 qwen3-coder-next |
| messages | array | 是 | 包含角色和内容的消息列表 |
| tools | array | 否 | 模型可调用的工具列表 |
| result_format | string | 否 | 响应输出格式，如 'message' |
| partial | boolean | 否 | 是否启用增量代码生成的 partial 模式 |

### MCP连接 (MCP)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| type | string | 是 | 设为 "mcp" |
| server_protocol | string | 是 | 与 MCP 服务器的通信协议，目前仅支持 "sse" |
| server_label | string | 是 | MCP 服务器的标签名称，用于标识服务 |
| server_description | string | 否 | MCP 服务器功能描述，建议填写以提高调用准确性 |
| server_url | string | 是 | MCP 服务器的端点 URL |
| headers | object | 否 | 连接 MCP 服务器时需包含的请求头，如 Authorization |

### 代码解释器 (Code Interpreter)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| model | string | 是 | 支持代码解释器的模型 ID |
| tools | array | 否 | 启用的工具列表，包含 {"type": "code_interpreter"} |
| enable_code_interpreter | boolean | 否 | 设为 true 启用代码解释器（部分 API 支持） |
| enable_thinking | boolean | 否 | 设为 true 启用思考模式，使用代码解释器必需 |
| extra_body | object | 否 | 传递非标准参数，如 enable_code_interpreter |
| stream | boolean | 否 | 设为 true 启用流式输出，代码解释器仅支持流式 |

### GUI交互 (GUI Interaction)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| model | string | 是 | 模型 ID，如 gui-plus-2026-02-26 |
| messages | array | 是 | 包含系统提示和用户输入（图像+文本）的消息列表 |
| extra_body | object | 否 | 额外参数，包含 vl_high_resolution_images 标志 |

### 与GUI交互 (Interact with GUI)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| model | string | 是 | 模型标识符，如 "gui-plus-2026-02-26" |
| input | object | 是 | 消息格式的对话上下文 |
| parameters.vl_high_resolution_images | boolean | 否 | 启用高分辨率图像处理，默认 false |
| parameters.enable_thinking | boolean | 否 | 启用混合思考模式（仅 gui-plus-2026-02-26），默认 false |
| parameters.seed | integer | 否 | 随机种子，范围 [0, 2^31−1] |
| parameters.temperature | float | 否 | 控制文本多样性，范围 [0, 2) |
| parameters.top_p | float | 否 | 核采样阈值，范围 (0, 1.0] |
| stream | boolean | 否 | 启用服务器发送事件（SSE） |

## 代码示例

### 代码生成 - Python - 中国内地

```python
import os
from openai import OpenAI

client = OpenAI(
    api_key=os.getenv("DASHSCOPE_API_KEY"),
    base_url="https://dashscope.aliyuncs.com/compatible-mode/v1",
)
completion = client.chat.completions.create(
    model="qwen3-coder-next",
    messages=[
        {'role': 'system', 'content': 'You are a helpful assistant.'},
        {'role': 'user', 'content': 'Write a Python function find_prime_numbers that takes an integer n as input and returns a list of all prime numbers less than n. Do not output any non-code content or Markdown code blocks.'}
    ],
)
print(completion.choices[0].message.content)
```

### MCP 连接 - Python - 中国内地

```python
import os
from openai import OpenAI

client = OpenAI(
    api_key=os.getenv("DASHSCOPE_API_KEY"),
    base_url="https://dashscope.aliyuncs.com/compatible-mode/v1"
)

mcp_tool = {
    "type": "mcp",
    "server_protocol": "sse",
    "server_label": "amap-maps",
    "server_description": "AMAP MCP Server that provides features such as maps, navigation, route planning, and weather queries.",
    "server_url": "https://dashscope.aliyuncs.com/api/v1/mcps/amap-maps/sse",
    "headers": {
        "Authorization": "Bearer " + os.getenv("DASHSCOPE_API_KEY")
    }
}

response = client.responses.create(
    model="qwen3.6-plus",
    input="What are the driving directions from Beijing to Shanghai?",
    tools=[mcp_tool]
)

print("[Model Response]")
print(response.output_text)
print(f"\n[Token Usage] Input: {response.usage.input_tokens}, Output: {response.usage.output_tokens}, Total: {response.usage.total_tokens}")
```

### 代码解释器 - Python - 中国内地

```python
from openai import OpenAI
import os

client = OpenAI(
    api_key=os.getenv("DASHSCOPE_API_KEY"),
    base_url="https://dashscope.aliyuncs.com/compatible-mode/v1",
)

messages = [{"role": "user", "content": "What is 123 to the power of 21?"}]

completion = client.chat.completions.create(
    model="qwen3-max-2026-01-23",
    messages=messages,
    extra_body={"enable_thinking": True, "enable_code_interpreter": True},
    stream=True,
    stream_options={
        "include_usage": True
    },
)

reasoning_content = ""  # Full thinking process
answer_content = ""  # Full response
is_answering = False  # Whether the response phase has started
print("\n" + "=" * 20 + "Thinking Process" + "=" * 20 + "\n")

for chunk in completion:
    if not chunk.choices:
        print("\nUsage:")
        print(chunk.usage)
        continue

    delta = chunk.choices[0].delta

    # Only collect thinking content
    if hasattr(delta, "reasoning_content") and delta.reasoning_content is not None:
        if not is_answering:
            print(delta.reasoning_content, end="", flush=True)
        reasoning_content += delta.reasoning_content

    # Received content, start responding
    if hasattr(delta, "content") and delta.content:
        if not is_answering:
            print("\n" + "=" * 20 + "Full Response" + "=" * 20 + "\n")
            is_answering = True
        print(delta.content, end="", flush=True)
        answer_content += delta.content
```

### GUI 交互 - Python - 中国内地

```python
import os
from openai import OpenAI

system_prompt = """# Tools
<tools>
{"type": "function", "function": {"name": "computer_use", "description": "Mouse/keyboard on desktop GUI. No terminal. Click center of elements. Screen: 1000x1000.", "parameters": {"properties": {"action": {"enum": ["key", "type", "mouse_move", "left_click", "left_click_drag", "right_click", "middle_click", "double_click", "scroll", "hscroll", "wait", "terminate", "answer", "interact"], "type": "string"}, "keys": {"type": "array"}, "text": {"type": "string"}, "coordinate": {"type": "array"}, "pixels": {"type": "number"}, "time": {"type": "number"}, "status": {"enum": ["success", "failure"], "type": "string"}}, "required": ["action"], "type": "object"}}}
</tools>

For each function call, return JSON within <tool_call>...<tool_call>:
<tool_call>{"name": <function-name>, "arguments": <args-json-object>}</tool_call>

# Response format
1) Action: short imperative
2) Single <tool_call>...<tool_call> block

Rules:
- Output exactly: Action, <tool_call>
- Be brief
- No extra output
- Use action=terminate to finish"""

messages = [
    {
        "role": "system",
        "content": system_prompt
    },
    {
        "role": "user",
        "content": [
            {"type": "image_url", "image_url": {"url": "https://img.alicdn.com/imgextra/i2/O1CN016iJ8ob1C3xP1s2M6z_!!6000000000026-2-tps-3008-1758.png"}},
            {"type": "text", "text": "Open the browser for me."}
        ]
    }
]

client = OpenAI(
    api_key=os.getenv("DASHSCOPE_API_KEY"),
    base_url="https://dashscope.aliyuncs.com/compatible-mode/v1",
)

completion = client.chat.completions.create(
    model="gui-plus-2026-02-26",
    messages=messages,
    extra_body={"vl_high_resolution_images": True}
)

print(completion.choices[0].message.content)
```

### 使用 DashScope SDK 调用代码能力 - Python - 国际区域

```python
import dashscope
import os

dashscope.base_http_api_url = 'https://dashscope-intl.aliyuncs.com/api/v1'

messages = [
    {"role": "system", "content": "You are a helpful assistant."},
    {"role": "user", "content": "Write a Python function find_prime_numbers that takes an integer n as a parameter and returns a list of all prime numbers less than n. Do not output non-code content or Markdown code blocks."}
]

response = dashscope.Generation.call(
    api_key=os.getenv("DASHSCOPE_API_KEY"),
    model="qwen3-coder-next",
    messages=messages,
    result_format="message"
)

if response.status_code == 200:
    print(response.output.choices[0].message.content)
else:
    print(f"HTTP return code: {response.status_code}")
    print(f"Error code: {response.code}")
    print(f"Error message: {response.message}")
```

### GUI 交互流式调用 - Java - 通用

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

public class Main {
    public static void streamCall() throws ApiException, NoApiKeyException, UploadFileException {
        String systemPrompt = "..."; // same as above
        MultiModalConversation conv = new MultiModalConversation();
        MultiModalMessage systemMsg = MultiModalMessage.builder().role(Role.SYSTEM.getValue()).content(Arrays.asList(Collections.singletonMap("text", systemPrompt))).build();
        MultiModalMessage userMessage = MultiModalMessage.builder().role(Role.USER.getValue()).content(Arrays.asList(
                Collections.singletonMap("image", "https://img.alicdn.com/imgextra/i2/O1CN016iJ8ob1C3xP1s2M6z_!!6000000000026-2-tps-3008-1758.png"),
                Collections.singletonMap("text", "Help me open the browser."))).build();
        MultiModalConversationParam param = MultiModalConversationParam.builder()
                .apiKey(System.getenv("DASHSCOPE_API_KEY"))
                .model("gui-plus")
                .messages(Arrays.asList(systemMsg, userMessage))
                .vlHighResolutionImages(true)
                .build();
        Flowable<MultiModalConversationResult> stream = conv.streamCall(param);
        stream.subscribe(result -> System.out.println(result.getOutput().getChoices().get(0).getMessage().getContent().get(0).get("text")));
    }

    public static void main(String[] args) {
        try {
            streamCall();
        } catch (ApiException | NoApiKeyException | UploadFileException e) {
            System.out.println(e.getMessage());
        }
        System.exit(0);
    }
}
```

### MCP 流式调用 - curl - 中国内地

```bash
curl -X POST https://dashscope.aliyuncs.com/compatible-mode/v1/responses \
-H "Authorization: Bearer $DASHSCOPE_API_KEY" \
-H "Content-Type: application/json" \
-d '{
    "model": "qwen3.6-plus",
    "input": "What are the driving directions from Beijing to Shanghai?",
    "tools": [
        {
            "type": "mcp",
            "server_protocol": "sse",
            "server_label": "amap-maps",
            "server_description": "AMAP MCP Server that provides features such as maps, navigation, route planning, and weather queries.",
            "server_url": "https://dashscope.aliyuncs.com/api/v1/mcps/amap-maps/sse",
            "headers": {
                "Authorization": "Bearer your-api-key"
            }
        }
    ],
    "stream": true
}'
```

### 代码解释器 - curl - 国际区域

```bash
curl -X POST https://dashscope-intl.aliyuncs.com/compatible-mode/v1/chat/completions \
-H "Authorization: Bearer $DASHSCOPE_API_KEY" \
-H "Content-Type: application/json" \
-d '{
    "model": "qwen3-max-2026-01-23",
    "messages": [
        {
            "role": "user", 
            "content": "What is 123 to the power of 21?"
        }
    ],
    "enable_code_interpreter": true,
    "enable_thinking": true,
    "stream": true
}'
```

## 常见问题

Q: 如何启用代码解释器功能？
A: 需要同时设置 `enable_thinking=true` 和 `enable_code_interpreter=true`（或在 tools 中包含 `{"type": "code_interpreter"}`），并且必须使用流式调用（stream=true）。仅部分模型如 qwen3-max-2026-01-23 支持此功能。

Q: GUI-Plus 模型需要什么样的输入格式？
A: 需要提供系统提示（包含 computer_use 工具定义）、用户图像（URL 或 base64）和文本指令。图像分辨率建议为 1000x1000，可通过设置 `vl_high_resolution_images=true` 启用高分辨率处理。

Q: MCP 连接时如何处理认证？
A: 在 MCP 工具配置的 `headers` 字段中添加认证信息，例如 `"headers": {"Authorization": "Bearer your-api-key"}`。MCP 服务器的认证由其自身决定，可能需要平台特定的 token。

Q: 为什么代码生成模型返回了非代码内容？
A: 请在用户提示中明确要求“不要输出非代码内容或 Markdown 代码块”，并确保系统提示设置为代码助手角色。使用 `result_format="message"` 可获得结构化响应。

Q: 如何查看 API 调用的 token 消耗？
A: 在非流式调用中，响应对象包含 `usage` 字段；在流式调用中，最后一个事件包含完整的 `usage` 信息。也可通过阿里云费用中心查看详细账单。

## 计费说明

### 计费模式
按 token 用量计费，分为输入 tokens 和输出 tokens，部分功能（如 MCP 服务器）可能有额外费用。

### 价格参考

| 模型/规格 | 输入价格 | 输出价格 |
|-----------|---------|---------|
| qwen3-coder-next | 0.002 元/千tokens | 0.004 元/千tokens |
| qwen3-coder-plus | 0.004 元/千tokens | 0.008 元/千tokens |
| qwen2.5-coder-7b-instruct | 0.001 元/千tokens | 0.002 元/千tokens |
| qwen2.5-coder-14b-instruct | 0.002 元/千tokens | 0.004 元/千tokens |
| qwen2.5-coder-32b-instruct | 0.004 元/千tokens | 0.008 元/千tokens |
| qwen-coder-turbo-0919 | 0.001 元/千tokens | 0.002 元/千tokens |
| qwen-coder-turbo-latest | 0.001 元/千tokens | 0.002 元/千tokens |
| qwen-coder-turbo | 0.001 元/千tokens | 0.002 元/千tokens |
| qwen3-max-2026-01-23 | 0.002 元/千tokens | 0.002 元/千tokens |
| qwen3.6-plus | 0.001 元/千tokens | 0.001 元/千tokens |
| qwen3.5-flash | 0.0005 元/千tokens | 0.0005 元/千tokens |
| gui-plus | 0.001 元/千tokens | 0.003 元/千tokens |
| gui-plus-2026-02-26 | 0.002 元/千tokens | 0.004 元/千tokens |

### 免费额度
- 代码能力：新用户赠送 100 万 tokens（90 天有效期）
- GUI-Plus：每月 100 万 tokens 免费
- 代码解释器：限时免费启用

### 用量限制
- 代码解释器：100 QPS
- GUI-Plus：100 QPS
- 通用限制：RPM（每分钟请求数）、TPM（每分钟 token 数）

### 计费注意事项
- 工具描述（如 MCP server_description）会计入 token 用量并产生费用
- 上下文缓存可降低 10–20% 成本
- 代码解释器会触发多次模型推理，增加 token 消耗
- MCP 服务器费用遵循各服务器自身的计费规则
- 图像 token 根据分辨率单独计算