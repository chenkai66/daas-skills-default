---
name: bailian-legal
description: |
  百炼专业应用（Specialized Applications）提供面向垂直领域的 AI 能力，涵盖法律文档生成、用户意图识别、文本理解、对话分析、虚拟试穿（服装/鞋类）等场景。支持同步、异步、OpenAI 兼容等多种调用模式，适用于智能客服、电商、法律科技、内容理解等业务。
  Trigger: AITryOn, API, NLU, OpenNLU, OutfitAnyone, SDK, Tongyi Farui, Tongyi Intent, classification, clothing display, clothing try-on, code, contract generation, conversation analysis, footwear display, footwear try-on, intent detection, intent recognition, legal AI, legal consultation, legal document, natural language understanding, programming, semantic analysis, shoe model, shoe try-on, text parsing, text understanding, tongyi-xiaomi, try-on image, user intent, virtual shoe try-on, virtual try-on, 交互分析, 代码, 会话分析, 关键信息提取, 分类, 合同生成, 客户对话, 客服分析, 对话优化, 对话分析, 对话处理, 对话挖掘, 对话摘要, 对话洞察, 对话理解, 对话记录, 对话评估, 对话质量, 情感分析, 意图检测, 意图识别, 接口, 文本理解, 文本解析, 服装展示, 服装试穿, 沟通分析, 法律AI, 法律咨询, 法律文档, 用户反馈, 用户意图, 编程, 自然语言理解, 虚拟试穿, 虚拟试鞋, 试穿图像, 语义分析, 调用, 通义意图, 通义法睿, 鞋子试穿, 鞋模, 鞋类展示, 鞋类试穿
---

# 百炼 专业应用 (Specialized Applications)

## 能力概述

| 子能力 | 模型 | 调用模式 | 说明 |
|--------|------|----------|------|
| 生成法律文档 (Generate Legal Document) | farui-plus 等 1 个 | 同步 | 生成专业的法律相关文档 |
| 识别意图 (Identify Intent) | tongyi-intent-detect-v3 等 1 个 | OpenAI 兼容 | 识别用户输入的意图类别 |
| 文本理解 (Text Understanding) | opennlu-v1 等 1 个 | 同步 | 对输入文本进行深度理解和分析 |
| 对话分析 (Conversation Analysis) | tongyi-xiaomi-analysis-flash, tongyi-xiaomi-analysis-pro 等 2 个 | OpenAI 兼容 | 分析对话内容并提取洞察 |
| 创建虚拟试穿 (Create Virtual Try-on) | aitryon-plus 等 1 个 | 异步任务 | 生成人物虚拟试穿服装的图像 |
| 创建试穿图像 (Create Try-on Image) | aitryon 等 1 个 | 异步任务 | 使用基础版OutfitAnyone生成试穿图像 |
| 优化试穿图像 (Refine Try-on Image) | aitryon-refiner 等 1 个 | 异步任务 | 对试穿图像进行精细化处理 |
| 解析服装区域 (Parse Clothing Areas) | aitryon-parsing-v1 等 1 个 | 同步 | 识别和分割图像中的服装区域 |
| 虚拟试穿 (Virtual Try-on) | aitryon, aitryon-plus, aitryon-refiner, aitryon-parsing-v1 等 4 个 | 同步 | 综合虚拟试穿能力 |
| 生成鞋类试穿图像 (Generate Footwear Try-on Image) | shoemodel-v1 等 1 个 | 异步任务 | 生成人物试穿鞋子的虚拟图像 |

## 模型选择指南

### 生成法律文档 (Generate Legal Document)

| 模型 ID | 调用模式 |
|---------|----------|
| farui-plus | 同步 |

### 识别意图 (Identify Intent)

| 模型 ID | 调用模式 |
|---------|----------|
| tongyi-intent-detect-v3 | OpenAI 兼容 |

### 文本理解 (Text Understanding)

| 模型 ID | 调用模式 |
|---------|----------|
| opennlu-v1 | 同步 |

### 对话分析 (Conversation Analysis)

| 模型 ID | 调用模式 |
|---------|----------|
| tongyi-xiaomi-analysis-flash | OpenAI 兼容 |
| tongyi-xiaomi-analysis-pro | OpenAI 兼容 |

### 创建虚拟试穿 (Create Virtual Try-on)

| 模型 ID | 调用模式 |
|---------|----------|
| aitryon-plus | 异步任务 |

### 创建试穿图像 (Create Try-on Image)

| 模型 ID | 调用模式 |
|---------|----------|
| aitryon | 异步任务 |

### 优化试穿图像 (Refine Try-on Image)

| 模型 ID | 调用模式 |
|---------|----------|
| aitryon-refiner | 异步任务 |

### 解析服装区域 (Parse Clothing Areas)

| 模型 ID | 调用模式 |
|---------|----------|
| aitryon-parsing-v1 | 同步 |

### 虚拟试穿 (Virtual Try-on)

| 模型 ID | 调用模式 |
|---------|----------|
| aitryon | 同步 |
| aitryon-plus | 同步 |
| aitryon-refiner | 同步 |
| aitryon-parsing-v1 | 同步 |

### 生成鞋类试穿图像 (Generate Footwear Try-on Image)

| 模型 ID | 调用模式 |
|---------|----------|
| shoemodel-v1 | 异步任务 |

## API 调用模式

### 认证方式
推荐使用 **Bearer Token** 方式进行认证：
- 请求头格式：`Authorization: Bearer <your_api_key>`
- 凭据环境变量：`DASHSCOPE_API_KEY`
- 所有 API 均通过此方式认证，无需其他凭证。

### 服务端点 (Endpoint)
百炼专业应用 API 使用多个端点，具体取决于功能类型：

- **文本生成类（法律、意图、对话）**：
  - OpenAI 兼容模式：`https://dashscope.aliyuncs.com/compatible-mode/v1`
  - DashScope 原生模式：`https://dashscope.aliyuncs.com/api/v1/services/aigc/text-generation/generation`

- **图像生成与处理类（虚拟试穿、鞋类试穿）**：
  - 图像合成：`https://dashscope.aliyuncs.com/api/v1/services/aigc/image2image/image-synthesis`
  - 图像处理：`https://dashscope.aliyuncs.com/api/v1/services/vision/image-process/process`
  - 虚拟模特：`https://dashscope.aliyuncs.com/api/v1/services/aigc/virtualmodel/generation`
  - 任务查询：`https://dashscope.aliyuncs.com/api/v1/tasks/{task_id}`

- **通用 NLU**：
  - `https://dashscope.aliyuncs.com/api/v1/services/nlp/nlu/understanding`

常见区域：`cn-hangzhou`, `cn-beijing`, `cn-shanghai`（部分服务为全局端点，不区分区域）。

### 同步调用
适用于法律文档生成、文本理解、服装区域解析等场景。客户端发送 POST 请求后，服务端立即返回结果 JSON。无需轮询，适合低延迟要求的实时交互。

### 异步任务
适用于虚拟试穿、鞋类试穿、图像精修等耗时较长的任务。调用流程如下：
1. 在请求头中添加 `X-DashScope-Async: enable`
2. 发送 POST 请求，服务端返回 `task_id`
3. 客户端定期轮询 `GET /api/v1/tasks/{task_id}` 获取结果
4. 任务状态为 `SUCCEEDED` 时，从 `output.results[0].url` 获取结果图像 URL
5. 任务结果保留 24 小时，请及时下载

### OpenAI 兼容
适用于意图识别和对话分析。使用标准 OpenAI SDK，设置 `base_url="https://dashscope.aliyuncs.com/compatible-mode/v1"` 和 `api_key` 即可调用。支持 `messages`、`temperature`、`top_k` 等参数，输出格式与 OpenAI 一致。

## 参数参考

### 生成法律文档 (farui-plus)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| model | string | 是 | 指定模型：目前仅 `farui-plus`。最大输入+输出：14,000 tokens。 |
| messages | array | 否 | 对话历史：[{\"role\": role, \"content\": content}]。角色包括 system（必须为首条）、user、assistant。 |
| prompt | string | 否 | 用户当前输入指令（字符串）。若未提供 `messages` 可使用此参数，但会限制模型上下文感知能力。 |
| max_tokens | int | 否 | 最大生成 token 数。根据模型限制调整（默认：2000）。 |
| top_p | float | 否 | 核采样阈值（0, 1.0）。值越高越随机，越低越确定（默认：0.8）。 |
| top_k | int | 否 | 候选集大小。若为 `None` 或 >100，则禁用 top_k，仅使用 top_p。 |
| stream | bool | 否 | 启用流式输出。返回生成器，每次 yield 为部分结果，最后一次为完整输出（默认：False）。 |
| result_format | string | 否 | 输出格式：`"text"`（旧版）或 `"message"`（OpenAI 兼容）。建议使用 `"message"`。 |

### 识别意图 (tongyi-intent-detect-v3)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| model | string | 是 | 模型 ID：`tongyi-intent-detect-v3` |
| messages | array | 是 | 消息列表，包含 role 和 content。system 消息需包含工具定义和响应模式指令（如 `Response in INTENT_MODE`）。 |
| result_format | string | 否 | 响应格式。DashScope 中使用 `'message'` 获取结构化输出。 |

### 文本理解 (opennlu-v1)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| model | String | 是 | 模型名称：`opennlu-v1` |
| task | String | 否 | 任务类型：`extraction`（信息抽取）或 `classification`（分类），默认为 `extraction` |
| sentence | String | 是 | 待处理文本内容，支持中英文，总长度不超过 1,024 tokens |
| labels | String | 是 | 抽取任务指定信息类型，分类任务指定分类体系，多个标签用逗号分隔 |

### 对话分析 (tongyi-xiaomi-analysis)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| model | string | 是 | 模型：`tongyi-xiaomi-analysis-flash`（快速结构化）或 `tongyi-xiaomi-analysis-pro`（复杂推理） |
| messages | array | 是 | 消息列表，content 需遵循 `[turn] role: content` 格式以确保准确解析 |
| temperature | number | 是 | 设为 0.0 以获得确定性输出 |
| top_k | integer | 是 | 设为 1 以选择最高概率 token，确保结果可预测 |
| extra_body | object | 否 | 额外参数，在 OpenAI 兼容调用中用于传递 `top_k` |

### 虚拟试穿 (aitryon / aitryon-plus)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| model | String | 是 | 模型 ID：`aitryon` 或 `aitryon-plus` |
| input.person_image_url | String | 是 | 人物图像 URL，需含完整单人，尺寸 150–4096 像素，格式 JPG/PNG 等 |
| input.top_garment_url | String | 否 | 上装/连衣裙 URL，需为平铺图，背景干净 |
| input.bottom_garment_url | String | 否 | 下装 URL，要求同上 |
| parameters.resolution | Int | 否 | 输出分辨率：-1（默认，同原图）、1024（576x1024）、1280（720x1280） |
| parameters.restore_face | Bool | 否 | 是否保留原人脸（true 默认），若后续需精修则必须为 true |

### 鞋类试穿 (shoemodel-v1)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| model | string | 是 | 模型 ID：`shoemodel-v1` |
| input.template_image_url | string | 是 | 模特模板图像 URL |
| input.shoe_image_url | list | 是 | 鞋类多视角图像 URL 列表，最多 2 张 |
| parameters.n | integer | 否 | 生成图像数量（1–4，默认 1） |
| scale | float | 否 | 生成强度（2.0–8.0，默认 5.0），值越大色彩越鲜艳 |

## 代码示例

### 生成法律文档 - Python - all

```python
from dashscope import Generation

messages = [{'role': 'system', 'content': 'You are a helpful assistant.'},
            {'role': 'user', 'content': 'My brother owes me 10,000 CNY. Generate a statement of claim for me.'}]
response = Generation.call(model="farui-plus", messages=messages, result_format='message')
print(response)
messages.append({'role': response.output.choices[0]['message']['role'], 'content': response.output.choices[0]['message']['content']})
messages.append({'role': 'user', 'content': 'If the loan interest rate is 4%, regenerate a statement of claim.'})
response = Generation.call(model="farui-plus", messages=messages, result_format='message')
print(response)
```

### 识别用户意图 - Python - china

```python
import os
import json
from openai import OpenAI

tools = [
    {
        "name": "get_current_time",
        "description": "This is useful when you want to know the current time.",
        "parameters": {}
    },
    {
        "name": "get_current_weather",
        "description": "This is useful when you want to query the weather of a specified city.",
        "parameters": {
            "type": "object",
            "properties": {
                "location": {
                    "type": "string",
                    "description": "A city or district, such as Beijing, Hangzhou, or Yuhang District.",
                }
            },
            "required": ["location"]
        }
    }
]

tools_string = json.dumps(tools, ensure_ascii=False)

system_prompt = f"""You are Qwen, created by Alibaba Cloud. You are a helpful assistant. You may call one or more tools to assist with the user query. The tools you can use are as follows:
{tools_string}
Response in INTENT_MODE."""
client = OpenAI(
    api_key=os.getenv("DASHSCOPE_API_KEY"),
    base_url="https://dashscope.aliyuncs.com/compatible-mode/v1",
)
messages = [
    {'role': 'system', 'content': system_prompt},
    {'role': 'user', 'content': "Weather in Hangzhou"}
    ]
response = client.chat.completions.create(
    model="tongyi-intent-detect-v3",
    messages=messages
)

print(response.choices[0].message.content)
```

### 文本情感分类 - Python - all

```python
# coding=utf-8
# For prerequisites running the following sample, visit https://help.aliyun.com/document_detail/611472.html

from dashscope import Understanding
from http import HTTPStatus
import json

response = Understanding.call(
    model='opennlu-v1',
    sentence='The teacher praised me today',
    labels='Positive,Negative',
    task='classification')

if response.status_code == HTTPStatus.OK:
    print(json.dumps(response, indent=4, ensure_ascii=False))
else:
    print('Code: %d, status: %s, message: %s' % (response.status_code, response.code, response.message))
```

### 创建虚拟试穿任务 - bash - china

```bash
curl --location 'https://dashscope.aliyuncs.com/api/v1/services/aigc/image2image/image-synthesis/' \
--header 'X-DashScope-Async: enable' \
--header "Authorization: Bearer $DASHSCOPE_API_KEY" \
--header 'Content-Type: application/json' \
--data '{
    "model": "aitryon-plus",
    "input": {
        "person_image_url": "https://help-static-aliyun-doc.aliyuncs.com/file-manage-files/zh-CN/20250626/ubznva/model_person.png",
        "top_garment_url": "https://help-static-aliyun-doc.aliyuncs.com/file-manage-files/zh-CN/20250626/epousa/short_sleeve.jpeg"
    },
    "parameters": {
        "resolution": -1,
        "restore_face": true
    }
}'
```

### 查询异步任务结果 - bash - all

```bash
curl -X GET https://dashscope.aliyuncs.com/api/v1/tasks/86ecf553-d340-4e21-xxxxxxxxx \
--header "Authorization: Bearer $DASHSCOPE_API_KEY"
```

### 对话满意度分析 - Python - beijing

```python
from openai import OpenAI
import os

dialogue = """[1] Agent: Hello, welcome to AB E-commerce platform. How can I help you today?
[2] Customer: Hi, I bought a food processor from your store last week, and it’s making a strange noise when running.
[3] Agent: I’m sorry for the inconvenience. Does the noise occur immediately after startup or after it’s been running for a while?
[4] Customer: It starts a few seconds after turning on, and the sound is very sharp.
[5] Agent: Understood. Could you please record a short video of it running and send it to our technical team for verification?
[6] Customer: Sure, I’ll send it shortly.
[7] Agent: Great. We’ll reply with a resolution within two hours of receiving the video.
[8] Customer: If it’s confirmed as a quality issue, can I get a direct replacement?
[9] Agent: Yes, if it’s verified as a quality issue, we’ll replace it free of charge and cover shipping.
[10] Customer: Okay, I’ll wait for your feedback. Thank you for your patient assistance."""

analysis_prompt = f"""## Customer Service Quality Inspection: Satisfaction Assessment Rules

### Objective
Analyze customer emotion and feedback to determine **satisfaction level** (Satisfied / Dissatisfied / Neutral), with reasoning.

### Workflow (Match top-down; stop at first match)
1. **No Customer Input**: Result → Neutral
2. **Complaint/Dissatisfaction**: Mentions complaint or shows anxiety/questioning → Dissatisfied
3. **Negative Final Utterance**: Last statement expresses negativity → Dissatisfied
4. **No Gratitude**: Never says \"thank you\" → Neutral
5. **Explicit Satisfaction**: Clearly praises agent → Satisfied (overrides Rule 4)
6. **Gratitude After Solution**: Thanks after compensation offered → Satisfied
7. **All Other Cases**: Result → Neutral

### Conversation Content
```text
{dialogue}
```

### Output Format
```text
Satisfaction Label#Reasoning
```
Examples:
```text
Neutral#No thanks, no complaint → neutral
Dissatisfied#Clear frustration → matches Rule 2
```"""

client = OpenAI(
    api_key=os.getenv("DASHSCOPE_API_KEY"),
    base_url="https://dashscope.aliyuncs.com/compatible-mode/v1",
)

completion = client.chat.completions.create(
    model="tongyi-xiaomi-analysis-flash",
    messages=[{'role': 'user', 'content': analysis_prompt}],
    temperature=0,
    extra_body={"top_k": 1}
)

print(completion.choices[0].message.content)
```

### 解析服装区域 - curl - china

```bash
curl --location 'https://dashscope.aliyuncs.com/api/v1/services/vision/image-process/process' \
--header 'Content-Type: application/json' \
--header "Authorization: Bearer $DASHSCOPE_API_KEY" \
--data '{
  "model": "aitryon-parsing-v1",
  "input": {
      "image_url":"https://help-static-aliyun-doc.aliyuncs.com/file-manage-files/zh-CN/20250630/bakbqz/aitryon_parse_model.png"
  },
  "parameters": {
      "clothes_type": ["upper"]
  }
}'
```

### 生成鞋类试穿图像 - curl - china

```bash
curl --location 'https://dashscope.aliyuncs.com/api/v1/services/aigc/virtualmodel/generation/' \
--header 'X-DashScope-Async: enable' \
--header "Authorization: Bearer $DASHSCOPE_API_KEY" \
--header 'Content-Type: application/json' \
--data '{
    "model": "shoemodel-v1",
    "input": {
        "template_image_url": "https://help-static-aliyun-doc.aliyuncs.com/assets/img/zh-CN/8268778171/p809310.webp",
        "shoe_image_url": ["https://help-static-aliyun-doc.aliyuncs.com/assets/img/zh-CN/8268778171/p809301.webp"]
    },
    "parameters": 
    {
        "n": 1
    }
}'
```

## 常见问题

Q: 如何处理虚拟试穿任务的异步结果？
A: 提交任务后获取 `task_id`，然后循环调用 `GET /api/v1/tasks/{task_id}` 直到状态变为 `SUCCEEDED`。结果图像 URL 在 `output.results[0].url` 中，有效期为 24 小时。

Q: 法律文档生成是否支持多轮对话？
A: 支持。通过在 `messages` 中传入完整的对话历史（包含 system、user、assistant 角色），可实现上下文连续的多轮法律问答与文档生成。

Q: 意图识别模型如何定义工具？
A: 在 system 消息中以 JSON 字符串形式提供工具列表，并明确指示响应模式（如 `Response in INTENT_MODE`）。模型将根据用户输入匹配最合适的工具。

Q: 虚拟试穿对输入图像有什么要求？
A: 人物图像需包含完整单人，服装图像需为平铺、干净背景、无多余物品。所有图像需为公开可访问的 HTTP/HTTPS URL，尺寸在 150–4096 像素之间，格式为 JPG/PNG/BMP/HEIC。

Q: 对话分析为何要使用特定的 `[turn] role: content` 格式？
A: 该格式帮助模型准确识别对话轮次和说话人角色，提升多轮对话理解的准确性。请严格按照此格式组织输入文本。

## 计费说明

### 计费模式
- 文本类模型（farui-plus, opennlu-v1, tongyi-intent-detect-v3, tongyi-xiaomi-analysis）：按输入和输出 token 总数计费
- 图像类模型（aitryon, aitryon-plus, aitryon-refiner, aitryon-parsing-v1）：按每次请求计费
- 鞋类试穿（shoemodel-v1）：免费试用，不支持付费

### 价格参考

| 模型/规格 | 输入价格 | 输出价格 |
|-----------|---------|---------|
| farui-plus | 0.002 元/千tokens | 0.004 元/千tokens |
| tongyi-intent-detect-v3 | CNY 0.0004 / 1K tokens | CNY 0.001 / 1K tokens |
| opennlu-v1 | CNY 0.00465 per 1,000 tokens | CNY 0.00465 per 1,000 tokens |
| tongyi-xiaomi-analysis-flash | 0.002 元/千tokens | 0.002 元/千tokens |
| tongyi-xiaomi-analysis-pro | 0.004 元/千tokens | 0.004 元/千tokens |
| aitryon | CNY 0.20/image |  |
| aitryon-plus | CNY 0.50/image |  |
| aitryon-refiner | Tiered pricing |  |
| aitryon-parsing-v1 | CNY 0.004/image |  |

### 免费额度
- farui-plus：无明确免费额度
- tongyi-intent-detect-v3：激活 Model Studio 后 90 天内赠送 100 万 tokens
- opennlu-v1：新用户享有免费额度（详情见官网）
- 对话分析模型：每月 100 万 tokens 免费
- 虚拟试穿系列（aitryon/plus/refiner/parsing）：各 400 次免费调用
- 鞋类试穿（shoemodel-v1）：500 张免费图像

### 用量限制
- farui-plus：最大输入+输出 14,000 tokens
- opennlu-v1：60 QPM 或 10,000 TPM
- 对话分析：100 QPS
- 虚拟试穿任务提交：10 RPS，最多 5 个并发任务
- 鞋类试穿：2 QPS，1 个并发任务

### 计费注意事项
- 异步任务在完成时计费，无论成功与否
- 任务结果仅保留 24 小时，请及时下载
- 鞋类试穿模型（shoemodel-v1）仅限免费试用，额度用尽后无法继续调用
- token 计算：1 token ≈ 1.5 个中文字符 或 0.7 个英文单词