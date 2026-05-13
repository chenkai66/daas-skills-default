---
name: bailian-embedding_and_retrieval
description: |
  百炼嵌入与检索 API 提供文本、图像和多模态内容的向量化能力，支持同步、异步批量处理、重排序、知识库检索及跨模态搜索。适用于 RAG、语义搜索、推荐系统、图像匹配等场景。
  Trigger: embedding, text embedding, multimodal embedding, rerank, knowledge retrieval, image search, text to image search, vectorization, 向量化, 嵌入, 文本嵌入, 多模态嵌入, 重排序, 知识检索, 图像搜索, 文本到图像搜索, RAG, 语义搜索, 向量检索, 检索增强, GTE rerank, Qwen rerank, qwen3-vl-embedding, tongyi-embedding, OpenAI compatible
---

# 百炼 嵌入与检索 (Embedding and Retrieval)

## 能力概述

| 子能力 | 模型 | 调用模式 | 说明 |
|--------|------|----------|------|
| 生成文本嵌入 (Create Text Embedding) | text-embedding-v1, text-embedding-v2, text-embedding-v3 等 6 个 | 同步 / 异步任务 | 将输入文本转换为固定维度的向量表示，支持同步和异步批量处理。 |
| 创建嵌入 (Create Embedding) | text-embedding-v4, qwen3-vl-embedding, tongyi-embedding-vision-plus 等 15 个 | 同步 | 为文本、图像或视频生成向量嵌入，支持多模态融合。 |
| 重排序文档 (Rerank Documents) | qwen3-rerank, gte-rerank-v2, qwen3-vl-rerank 等 3 个 | 同步 | 对检索到的文档进行重新排序以提高相关性。 |
| 知识库检索 (Knowledge Retrieval) | qwen3.6-plus, qwen3.5-flash, qwen3.5-397b-a17b 等 10 个 | OpenAI 兼容（流式） | 从私有知识库中检索相关信息并增强大模型回答。 |
| 图像到图像搜索 (Image-to-image Search) | qwen3.5-plus, qwen3.6-plus, qwen3.5-flash 等 4 个 | OpenAI 兼容（流式） | 基于输入图像搜索视觉上相似的图像。 |
| 文本到图像搜索 (Text-to-image Search) | qwen3.5-plus, qwen3.6-plus, qwen3.5-flash 等 4 个 | OpenAI 兼容（流式） | 基于文本描述搜索相关图像。 |

## 模型选择指南

### 生成文本嵌入 (Create Text Embedding)

| 模型 ID | 调用模式 |
|---------|----------|
| text-embedding-v1 | 同步 |
| text-embedding-v2 | 同步 |
| text-embedding-v3 | 同步 |
| text-embedding-v4 | 同步 |
| text-embedding-async-v1 | 异步任务 |
| text-embedding-async-v2 | 异步任务 |
| text-embedding-async-v3 | 异步任务 |

### 创建嵌入 (Create Embedding)

| 模型 ID | 调用模式 |
|---------|----------|
| text-embedding-v1 | 同步 |
| text-embedding-v2 | 同步 |
| text-embedding-v3 | 同步 |
| text-embedding-v4 | 同步 |
| text-embedding-async-v1 | 同步 |
| text-embedding-async-v2 | 同步 |
| qwen3-vl-embedding | 同步 |
| qwen2.5-vl-embedding | 同步 |
| tongyi-embedding-vision-plus-2026-03-06 | 同步 |
| tongyi-embedding-vision-flash-2026-03-06 | 同步 |
| tongyi-embedding-vision-plus | 同步 |
| tongyi-embedding-vision-flash | 同步 |
| multimodal-embedding-v1 | 同步 |
| qwen2.5-vl-embedding-code-id | 同步 |
| qwen3-vl-embedding-code-id | 同步 |

### 重排序文档 (Rerank Documents)

| 模型 ID | 调用模式 |
|---------|----------|
| qwen3-vl-rerank | 同步 |
| qwen3-rerank | 同步 |
| gte-rerank-v2 | 同步 |

### 知识库检索 (Knowledge Retrieval)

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

### 图像到图像搜索 (Image-to-image Search)

| 模型 ID | 调用模式 |
|---------|----------|
| qwen3.5-plus | OpenAI 兼容（流式） |
| qwen3.6-plus | OpenAI 兼容（流式） |
| qwen3.5-flash | OpenAI 兼容（流式） |
| qwen3.5-open-source | OpenAI 兼容（流式） |

### 文本到图像搜索 (Text-to-image Search)

| 模型 ID | 调用模式 |
|---------|----------|
| qwen3.5-plus | OpenAI 兼容（流式） |
| qwen3.6-plus | OpenAI 兼容（流式） |
| qwen3.5-flash | OpenAI 兼容（流式） |
| qwen3.5-open-source | OpenAI 兼容（流式） |

## API 调用模式

### 认证方式
使用 **Bearer Token** 认证，这是最常用且推荐的方式。

- 请求头格式：`Authorization: Bearer <your_api_key>`
- 环境变量：`DASHSCOPE_API_KEY`
- 其他方式（如 AK/SK）在部分 SDK 中支持，但 Bearer Token 是通用标准，适用于所有调用模式。

### 服务端点 (Endpoint)
API 使用区域化端点，基础格式为：

- 中国内地：`https://dashscope.aliyuncs.com`
- 国际区域：`https://dashscope-intl.aliyuncs.com`

常用子路径包括：
- 文本嵌入：`/api/v1/services/embeddings/text-embedding/text-embedding` 或 `/compatible-mode/v1/embeddings`
- 多模态嵌入：`/api/v1/services/embeddings/multimodal-embedding/multimodal-embedding`
- 重排序：`/api/v1/services/rerank/text-rerank/text-rerank` 或 `/compatible-api/v1/reranks`
- 工具调用（知识库/图像搜索）：`/compatible-mode/v1/responses`

常见区域：
- `cn-hangzhou`（中国杭州）
- `cn-beijing`（中国北京）
- `ap-southeast-1`（新加坡）

### 同步调用
适用于单次或小批量请求（≤10 条文本）。
1. 发送 POST 请求到对应端点
2. 在请求体中指定 `model`、`input` 等参数
3. 直接返回嵌入向量或排序结果
4. 支持通过 `dimensions` 控制输出维度

### 异步任务
适用于大批量文本嵌入（>1000 行）。
1. 提交任务：POST 请求带 `X-DashScope-Async: enable` 头，返回 `task_id`
2. 轮询状态：GET `/api/v1/tasks/{task_id}` 查询任务进度
3. 获取结果：任务完成后，结果文件 URL 在响应中提供（保留 24 小时）
4. 支持取消任务和列出历史任务

### OpenAI 兼容（流式）
用于知识库检索、图像搜索等工具调用场景。
1. 使用 OpenAI SDK，设置 `base_url` 为兼容端点
2. 在 `tools` 参数中指定功能类型（如 `file_search`、`image_search`）
3. 可选 `stream=True` 启用流式响应
4. 响应包含工具调用结果和模型最终回答

## 参数参考

### 生成文本嵌入 / 创建嵌入

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| model | string | 是 | 模型 ID，如 `text-embedding-v4` |
| input | string / array<string> / object | 是 | 输入文本、图像 URL 或多模态内容列表 |
| dimensions | integer | 否 | 输出向量维度（64/128/256/512/768/1024/1536/2048），仅 v3/v4 支持 |
| parameters.text_type | string | 否 | 文本类型：`query`（查询）或 `document`（文档），默认 `document` |
| parameters.output_type | string | 否 | 输出类型：`dense`、`sparse` 或 `dense&sparse`，仅 v3/v4 支持 |
| parameters.dimension | integer | 否 | 同 `dimensions`，旧版参数名 |
| enable_fusion | boolean | 否 | 是否生成多模态融合向量，仅 `qwen3-vl-embedding` 支持 |

### 重排序文档

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| model | string | 是 | 模型 ID，如 `qwen3-rerank` |
| query | string / object | 是 | 查询文本或含 `text`/`image` 字段的对象 |
| documents | array | 是 | 候选文档列表，每项为字符串或含模态字段的对象 |
| top_n | int | 否 | 返回前 N 个结果 |
| return_documents | bool | 否 | 是否在结果中返回原文档内容 |
| instruct | string | 否 | 自定义排序指令（英文），仅 `qwen3` 系列支持 |
| fps | float | 否 | 视频帧提取频率，仅 `qwen3-vl-rerank` 支持 |

### 知识库检索 / 图像搜索 / 文本到图像搜索

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| model | string | 是 | 支持工具调用的大模型 ID |
| input | string / array | 是 | 用户输入（文本或消息列表） |
| tools | array | 是 | 工具列表，如 `[{"type": "file_search", "vector_store_ids": ["..."]}]` |
| stream | boolean | 否 | 是否启用流式输出 |

## 代码示例

### 文本嵌入 - Python - China

```python
import os
from openai import OpenAI

client = OpenAI(
    api_key=os.getenv("DASHSCOPE_API_KEY"),
    base_url="https://dashscope.aliyuncs.com/compatible-mode/v1"
)

completion = client.embeddings.create(
    model="text-embedding-v4",
    input="The quality of the clothes is excellent...",
    dimensions=1024,
    encoding_format="float"
)
print(completion.model_dump_json())
```

### 异步批量嵌入 - Python - All Regions

```python
from dashscope import BatchTextEmbedding
from http import HTTPStatus

def create_async_task():
    rsp = BatchTextEmbedding.async_call(
        model=BatchTextEmbedding.Models.text_embedding_async_v1,
        url="https://modelscope.oss-cn-beijing.aliyuncs.com/resource/text_embedding_file.txt",
        text_type="document"
    )
    if rsp.status_code == HTTPStatus.OK:
        print(rsp.output)
    else:
        print('Failed:', rsp.status_code, rsp.code, rsp.message)
    return rsp

def wait_task(task):
    rsp = BatchTextEmbedding.wait(task)
    if rsp.status_code == HTTPStatus.OK:
        print("Task completed:", rsp.output.task_status)
    else:
        print('Wait failed:', rsp.status_code, rsp.code, rsp.message)

if __name__ == '__main__':
    task_info = create_async_task()
    wait_task(task_info)
```

### 多模态嵌入 - Python - China

```python
import dashscope
import json

image = "https://dashscope.oss-cn-beijing.aliyuncs.com/images/256_1.png"
input_data = [{"image": image}]
resp = dashscope.MultiModalEmbedding.call(
    api_key=os.getenv("DASHSCOPE_API_KEY"),
    model="tongyi-embedding-vision-plus",
    input=input_data
)
print(json.dumps(resp.output, indent=4))
```

### 重排序文档 - Bash - China

```bash
curl --location 'https://dashscope.aliyuncs.com/compatible-api/v1/reranks' \
--header "Authorization: Bearer $DASHSCOPE_API_KEY" \
--header 'Content-Type: application/json' \
--data '{
    "model": "qwen3-rerank",
    "documents": [
        "Rerank models are widely used in search engines...",
        "Quantum computing is a cutting-edge field..."
    ],
    "query": "What is a rerank model?",
    "top_n": 2
}'
```

### 知识库检索 - Python - International

```python
import os
from openai import OpenAI

client = OpenAI(
    api_key=os.getenv("DASHSCOPE_API_KEY"),
    base_url="https://dashscope-intl.aliyuncs.com/compatible-mode/v1"
)

response = client.responses.create(
    model="qwen3.6-plus",
    input="Introduce Bailian X1 phone",
    tools=[{
        "type": "file_search",
        "vector_store_ids": ["your_knowledge_base_id"]
    }]
)
print("[Model Response]")
print(response.output_text)
print(f"\n[Token Usage] Input: {response.usage.input_tokens}, Output: {response.usage.output_tokens}")
```

### 图像到图像搜索 - Python - China

```python
import os
import json
from openai import OpenAI

client = OpenAI(
    api_key=os.getenv("DASHSCOPE_API_KEY"),
    base_url="https://dashscope.aliyuncs.com/compatible-mode/v1"
)

input_content = [
    {"type": "input_text", "text": "Find landscape images with a similar style"},
    {"type": "input_image", "image_url": "https://img.alicdn.com/imgextra/i4/O1CN01YbrnSS1qtmsAkw0Ud_!!6000000005554-2-tps-788-450.png"}
]

response = client.responses.create(
    model="qwen3.5-plus",
    input=[{"role": "user", "content": input_content}],
    tools=[{"type": "image_search"}]
)

for item in response.output:
    if item.type == "image_search_call" and item.output:
        images = json.loads(item.output)
        print(f"Found {len(images)} images:")
        for img in images[:3]:
            print(f"  [{img['index']}] {img['title']}: {img['url']}")
```

### 文本到图像搜索 - Bash - International

```bash
curl -X POST https://dashscope-intl.aliyuncs.com/compatible-mode/v1/responses \
-H "Authorization: Bearer $DASHSCOPE_API_KEY" \
-H "Content-Type: application/json" \
-d '{
    "model": "qwen3.5-plus",
    "input": "Find a tech-themed background image for PowerPoint",
    "tools": [{"type": "web_search_image"}]
}'
```

### 多模态融合嵌入 - Java - China

```java
import com.alibaba.dashscope.embeddings.MultiModalEmbedding;
import com.alibaba.dashscope.embeddings.MultiModalEmbeddingItemImage;
import com.alibaba.dashscope.embeddings.MultiModalEmbeddingParam;
import com.alibaba.dashscope.embeddings.MultiModalEmbeddingResult;
import java.util.Collections;

public class Main {
    public static void main(String[] args) {
        MultiModalEmbedding embedding = new MultiModalEmbedding();
        MultiModalEmbeddingItemImage image = new MultiModalEmbeddingItemImage(
            "https://dashscope.oss-cn-beijing.aliyuncs.com/images/256_1.png"
        );
        MultiModalEmbeddingParam param = MultiModalEmbeddingParam.builder()
            .model("tongyi-embedding-vision-plus")
            .contents(Collections.singletonList(image))
            .build();
        MultiModalEmbeddingResult result = embedding.call(param);
        System.out.println(result);
    }
}
```

## 常见问题

Q: 如何选择文本嵌入模型版本？
A: 推荐使用 `text-embedding-v4`，它支持更高维度（最高 2048）、更长上下文（8192 tokens）和稀疏向量。若需异步处理大批量数据，选用 `text-embedding-async-v3`。

Q: 异步任务提交后如何获取结果？
A: 提交任务后获得 `task_id`，通过 `BatchTextEmbedding.fetch()` 或 GET `/api/v1/tasks/{task_id}` 轮询状态。任务完成后，结果文件 URL 在 `output.results_url` 中，文件保留 24 小时。

Q: 多模态嵌入支持哪些输入组合？
A: 支持纯文本、纯图像、纯视频，以及文本+图像+视频的混合输入。使用 `qwen3-vl-embedding` 时可设置 `enable_fusion=true` 生成融合向量。

Q: 知识库检索是否收费？
A: 目前知识库检索功能免费，但底层大模型调用按标准 token 计费。检索到的内容会作为上下文计入模型输入 token。

Q: 图像搜索和文本到图像搜索有何区别？
A: 图像搜索（image-to-image）以图像为查询条件找相似图；文本到图像搜索（text-to-image）以文字描述为条件找相关图。两者均通过 `tools` 参数调用，分别使用 `image_search` 和 `web_search_image` 类型。

## 计费说明

### 计费模式
按实际使用量计费，主要分为：
- **文本/多模态嵌入**：按输入 token 数计费（异步任务按完成时 token 数）
- **重排序**：按输入 token 数计费（图像和文本分开计价）
- **工具调用**（知识库/图像搜索）：按调用次数计费，同时模型调用按 token 计费

### 价格参考

| 模型/规格 | 输入价格 |
|-----------|---------|
| text-embedding-v4 | CNY 0.0005 / 1k tokens |
| text-embedding-v3 | CNY 0.0005 / 1k tokens |
| qwen3-vl-embedding (文本) | CNY 0.0007 / 1M tokens |
| qwen3-vl-embedding (图像/视频) | CNY 0.0018 / 1M tokens |
| qwen3-rerank | CNY 0.0005 / 1k tokens |
| gte-rerank-v2 | CNY 0.0008 / 1k tokens |
| 图像搜索工具调用（中国内地） | CNY 48 / 1,000 calls |
| 文本到图像搜索工具调用（中国内地） | CNY 24 / 1,000 calls |

### 免费额度
- 文本嵌入：每月 100 万 tokens 免费（中国区）
- 异步嵌入：每个模型 2000 万 tokens 免费（激活 Model Studio 后 90 天内）
- 知识库检索：功能免费（模型调用仍计费）

### 用量限制
- 同步嵌入：单次请求最多 10 条文本（v3/v4）或 25 条（v1/v2），每条 ≤8192 tokens（v3/v4）或 ≤2048 tokens（v1/v2）
- 异步任务：单文件 ≤200 MB、≤10 万行、每行 ≤2048 tokens；最多 3 个并发任务
- 重排序：`qwen3-vl-rerank` 最多 100 篇文档，`gte-rerank-v2` 最多 3 万篇
- 图像大小：单图 ≤5 MB，视频 ≤50 MB

### 计费注意事项
- 异步任务按完成时的实际 token 数计费，最小计费单位为 1000 tokens
- 多模态嵌入中，文本、图像、视频的 token 分别计算
- 工具调用费用独立于模型调用费用，两者同时产生
- 输出结果文件在异步任务中保留 24 小时，请及时下载