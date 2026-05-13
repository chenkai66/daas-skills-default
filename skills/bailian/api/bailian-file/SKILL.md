---
name: bailian-file
description: |
  百炼文件与数据处理技能支持上传文件获取临时URL、执行通用文件操作（上传/列出/删除）、从图像中提取文本（OCR）、以及从文档中提取结构化数据。适用于智能文档处理、票据识别、证件信息抽取、表格解析、多语言文本识别等场景。
  支持 Qwen-VL OCR、DeepSeek-OCR、qwen-doc-turbo 等专用模型，提供 OpenAI 兼容接口和原生 DashScope API 调用方式。
  Trigger: 文件处理, 数据提取, OCR, 文字识别, 图像转文本, 文档解析, PDF解析, 表格识别, 证件识别, 票据识别, 临时URL, 文件上传, 文件管理, 文本提取, 内容识别, 信息抽取, 结构化数据, 光学字符识别, image text, text extraction, data mining, document scanning, file upload, temporary URL, qwen-vl-ocr, qwen-doc-turbo, deepseek-ocr
---

# 百炼 文件与数据处理 (File and Data Processing)

## 能力概述

| 子能力 | 模型 | 调用模式 | 说明 |
|--------|------|----------|------|
| 上传文件并获取临时URL (Upload File and Get Temporary URL) | qwen-vl-plus 等 1 个 | 同步 | 上传本地文件至临时存储，获取48小时有效的OSS URL用于多模态模型输入 |
| 文件操作 (File Operations) | — | 同步 | 执行文件上传、列出、获取信息和删除等通用文件管理操作 |
| 从图像提取文本 (Extract Text from Image) | vanchin/deepseek-ocr, qwen-vl-ocr-latest, qwen-vl-ocr-2025-11-20 等 11 个 | OpenAI 兼容（流式） | 从图像中识别并提取文本，支持票据、证件、表格、公式等多种OCR任务 |
| 文件数据提取 (Data Mining) | qwen-doc-turbo, PRO-100, PRO-200 等 5 个 | 同步 | 从PDF、Word等文件中提取结构化数据，支持JSON格式输出 |

## 模型选择指南

### 从图像提取文本 (Extract Text from Image)

| 模型 ID | 调用模式 |
|---------|----------|
| vanchin/deepseek-v3.2-think | OpenAI 兼容（流式） |
| vanchin/deepseek-v3.2-speciale | OpenAI 兼容（流式） |
| vanchin/deepseek-v3.1-terminus | OpenAI 兼容（流式） |
| vanchin/deepseek-r1 | OpenAI 兼容（流式） |
| vanchin/deepseek-v3 | OpenAI 兼容（流式） |
| vanchin/deepseek-ocr | OpenAI 兼容（流式） |
| qwen-vl-ocr-latest | OpenAI 兼容（流式） |
| qwen-vl-ocr-2025-11-20 | OpenAI 兼容（流式） |
| qwen-vl-ocr-2025-08-28 | OpenAI 兼容（流式） |
| qwen-vl-ocr-2025-04-13 | OpenAI 兼容（流式） |
| qwen-vl-ocr-2024-10-28 | OpenAI 兼容（流式） |
| qwen-vl-ocr | OpenAI 兼容（流式） |

### 文件数据提取 (Data Mining)

| 模型 ID | 调用模式 |
|---------|----------|
| qwen-doc-turbo | 同步 |
| PRO-100 | 同步 |
| PRO-200 | 同步 |
| SEC-400 | 同步 |
| SEC-500 | 同步 |

## API 调用模式

### 认证方式
使用 **Bearer Token** 认证，这是最常用且推荐的方式。

- 请求头格式：`Authorization: Bearer <your_api_key>`
- 环境变量：`DASHSCOPE_API_KEY`
- 其他方式（如API Key参数）存在但不推荐；请始终使用 `Authorization` 头

### 服务端点 (Endpoint)
API 使用区域化端点，基础格式为：

```text
https://dashscope.{region}.aliyuncs.com
```

常见区域：
- 中国内地：`https://dashscope.aliyuncs.com`
- 国际（新加坡）：`https://dashscope-intl.aliyuncs.com`
- 国际（美西）：`https://dashscope-us.aliyuncs.com`

主要API路径：
- 文件上传（临时URL）：`/api/v1/uploads`
- 文件管理：`/api/v1/files`
- 多模态生成（OCR/文档）：`/api/v1/services/aigc/multimodal-generation/generation`
- 文本生成（文档提取）：`/api/v1/services/aigc/text-generation/generation`
- OpenAI兼容接口：`/compatible-mode/v1/chat/completions`

### 同步调用（文件操作、文档数据提取）
1. 发送 POST/GET/DELETE 请求到对应端点
2. 在 `Authorization` 头中携带 API Key
3. 对于文件上传，使用 `multipart/form-data` 格式
4. 直接返回结果，无需轮询

### OpenAI 兼容（流式）调用（OCR）
1. 使用标准 OpenAI SDK（如 `openai` Python 包）
2. 设置 `base_url` 为区域化兼容端点（如 `https://dashscope.aliyuncs.com/compatible-mode/v1`）
3. 设置 `model` 为指定OCR模型ID（如 `qwen-vl-ocr-latest`）
4. 在 `messages` 中包含 `image_url` 类型内容
5. 可选设置 `stream=True` 获取流式响应
6. 对于高级OCR任务，可通过 `extra_body` 或 `parameters` 传递 `ocr_options`

### 临时URL上传流程
1. 调用 `GET /api/v1/uploads?action=getPolicy&model=xxx` 获取OSS上传策略
2. 使用返回的策略直接向OSS上传文件（非DashScope）
3. 组装 `oss://<bucket>/<key>` 格式的URL
4. 在后续模型调用中使用该URL，并添加头 `X-DashScope-OssResourceResolve: enable`

## 参数参考

### 上传文件并获取临时URL

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| api_key | string | 是 | Model Studio API key |
| model_name | string | 是 | 目标模型名称，如 `qwen-vl-plus` |
| file_path | string | 是 | 本地文件路径 |
| action | string | 是 | 固定为 `getPolicy` |
| model | string | 是 | 目标模型，同 `model_name` |

### 文件操作

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| files | File stream | 是 | 要上传的文件流，支持多个 |
| purpose | string | 是 | 文件用途：`fine-tune`、`file-extract` 或 `batch` |
| descriptions | File Stream | 否 | 文件描述信息 |
| page_no | Number | 是 | 页码，最小为1，默认1 |
| page_size | Number | 是 | 每页条数，范围1-100，默认10 |
| file_id | String | 是 | 文件唯一ID，用于查询或删除 |

### 从图像提取文本（OCR）

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| model | string | 是 | OCR模型ID，如 `qwen-vl-ocr-latest` |
| messages | array | 是 | 消息列表，用户消息需含图像 |
| messages.content[].image_url.url | string | 是 | 图像URL（公网可访问） |
| messages.content[].min_pixels | integer | 否 | 最小像素数，默认3072 |
| messages.content[].max_pixels | integer | 否 | 最大像素数，默认8388608 |
| messages.content[].enable_rotate | boolean | 否 | 是否启用自动旋转校正 |
| ocr_options.task | string | 否 | OCR任务类型：`text_recognition`、`key_information_extraction`、`table_parsing`、`formula_recognition`、`multi_lan`、`advanced_recognition`、`document_parsing` |
| ocr_options.task_config.result_schema | object | 否 | 自定义字段提取的JSON Schema |
| detail | string | 否 | 图像细节级别（DeepSeek-OCR）：`auto`、`high`、`low` |

### 文件数据提取

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| model | string | 是 | 模型ID，当前仅支持 `qwen-doc-turbo` |
| messages | array | 是 | 包含系统和用户消息的列表 |
| messages.content[].doc_url | array | 否 | 公网文件URL列表，最多10个 |
| messages.content[].file_id | string | 否 | 已上传文件ID，格式 `fileid://{FILE_ID}` |
| file_parsing_strategy | string | 否 | 解析策略：`auto`、`text_only`、`text_and_images` |

## 代码示例

### 上传文件获取临时URL - Python - international

```python
import os
import requests
from pathlib import Path
from datetime import datetime, timedelta

def get_upload_policy(api_key, model_name):
    url = "https://dashscope.aliyuncs.com/api/v1/uploads"
    headers = {"Authorization": f"Bearer {api_key}", "Content-Type": "application/json"}
    params = {"action": "getPolicy", "model": model_name}
    response = requests.get(url, headers=headers, params=params)
    if response.status_code != 200:
        raise Exception(f"Failed: {response.text}")
    return response.json()['data']

def upload_file_to_oss(policy_data, file_path):
    file_name = Path(file_path).name
    key = f"{policy_data['upload_dir']}/{file_name}"
    with open(file_path, 'rb') as file:
        files = {
            'OSSAccessKeyId': (None, policy_data['oss_access_key_id']),
            'Signature': (None, policy_data['signature']),
            'policy': (None, policy_data['policy']),
            'x-oss-object-acl': (None, policy_data['x_oss_object_acl']),
            'x-oss-forbid-overwrite': (None, policy_data['x_oss_forbid_overwrite']),
            'key': (None, key),
            'success_action_status': (None, '200'),
            'file': (file_name, file)
        }
        response = requests.post(policy_data['upload_host'], files=files)
        if response.status_code != 200:
            raise Exception(f"Failed: {response.text}")
    return f"oss://{key}"

def upload_file_and_get_url(api_key, model_name, file_path):
    policy_data = get_upload_policy(api_key, model_name)
    return upload_file_to_oss(policy_data, file_path)

if __name__ == "__main__":
    api_key = os.getenv("DASHSCOPE_API_KEY")
    if not api_key:
        raise Exception("Set DASHSCOPE_API_KEY env var.")
    model_name = "qwen-vl-plus"
    file_path = "/tmp/cat.png"
    try:
        public_url = upload_file_and_get_url(api_key, model_name, file_path)
        expire_time = datetime.now() + timedelta(hours=48)
        print(f"Uploaded. Valid until {expire_time.strftime('%Y-%m-%d %H:%M:%S')}")
        print(f"URL: {public_url}")
        print("Note: Add X-DashScope-OssResourceResolve: enable header when calling model.")
    except Exception as e:
        print(f"Error: {str(e)}")
```

### 票据信息提取（OCR）- Python - international

```python
from openai import OpenAI
import os

PROMPT_TICKET_EXTRACTION = """
Please extract the invoice number, train number, departure station, arrival station, departure date and time, seat number, seat class, ticket price, ID card number, and passenger name from the train ticket image.
You must accurately extract the key information. Do not omit or fabricate information. Replace any single character that is blurry or obscured by strong light with an English question mark (?).
Return the data in JSON format as follows: {'invoice_number': 'xxx', 'departure_station': 'xxx', 'arrival_station': 'xxx', 'departure_date_and_time':'xxx', 'seat_number': 'xxx','ticket_price':'xxx', 'id_card_number': 'xxx', 'passenger_name': 'xxx'},
"""

try:
    client = OpenAI(
        api_key=os.getenv("DASHSCOPE_API_KEY"),
        base_url="https://dashscope-intl.aliyuncs.com/compatible-mode/v1",
    )
    completion = client.chat.completions.create(
        model="qwen-vl-ocr-2025-11-20",
        messages=[
            {
                "role": "user",
                "content": [
                    {
                        "type": "image_url",
                        "image_url": {"url":"https://img.alicdn.com/imgextra/i2/O1CN01ktT8451iQutqReELT_!!6000000004408-0-tps-689-487.jpg"},
                        "min_pixels": 32 * 32 * 3,
                        "max_pixels": 32 * 32 * 8192
                    },
                    {"type": "text", "text": PROMPT_TICKET_EXTRACTION}
                ]
            }
        ])
    print(completion.choices[0].message.content)
except Exception as e:
    print(f"Error message: {e}")
```

### 文件管理（上传/列出）- curl - all

```bash
# 上传文件
curl --request POST "https://dashscope.aliyuncs.com/api/v1/files" \
  --header "Authorization: Bearer ${DASHSCOPE_API_KEY}" \
  --form 'files=@"./train_data.jsonl"' \
  --form 'purpose="file-extract"' \
  --form 'descriptions="Training data for document extraction"'

# 列出文件
curl --location --request GET "https://dashscope.aliyuncs.com/api/v1/files?page_no=1&pageSize=20" \
--header "Authorization: Bearer ${DASHSCOPE_API_KEY}"
```

### 文档数据提取（使用已上传文件）- Python - china

```python
import os
import time
from pathlib import Path
from openai import OpenAI, BadRequestError

client = OpenAI(api_key=os.getenv("DASHSCOPE_API_KEY"), base_url="https://dashscope.aliyuncs.com/compatible-mode/v1")

try:
    # Step 1: Upload
    file_object = client.files.create(file=Path("Sample Product Manual A.docx"), purpose="file-extract")
    file_id = file_object.id
    print(f"Uploaded. file-id: {file_id}")

    # Step 2: Wait for parsing
    max_retries = 10
    retry_count = 0
    while retry_count < max_retries:
        try:
            completion = client.chat.completions.create(
                model="qwen-doc-turbo",
                messages=[
                    {'role': 'system', 'content': 'You are a helpful assistant.'},
                    {'role': 'system', 'content': f'fileid://{file_id}'},
                    {'role': 'user', 'content': 'Extract product info into JSON: model, name, price (no symbols/commas).'}
                ],
                stream=True,
                stream_options={"include_usage": True}
            )
            full_content = ""
            for chunk in completion:
                if chunk.choices and chunk.choices[0].delta.content:
                    full_content += chunk.choices[0].delta.content
                    print(chunk.model_dump())
            print(full_content)
            break
        except BadRequestError as e:
            if "file not ready" in str(e):
                retry_count += 1
                time.sleep(2)
            else:
                raise e
    else:
        print("Max retries exceeded.")
except Exception as e:
    print(f"Error: {e}")
```

### 表格识别（OCR）- Java - international

```java
// dashscope SDK version >= 2.21.8
import java.util.Arrays;
import java.util.HashMap;
import com.alibaba.dashscope.aigc.multimodalconversation.MultiModalConversation;
import com.alibaba.dashscope.aigc.multimodalconversation.OcrOptions;
import com.alibaba.dashscope.common.MultiModalMessage;
import com.alibaba.dashscope.common.Role;
import com.alibaba.dashscope.exception.ApiException;
import com.alibaba.dashscope.exception.NoApiKeyException;
import com.alibaba.dashscope.exception.UploadFileException;
import com.alibaba.dashscope.utils.Constants;

public class Main {
    static { Constants.baseHttpApiUrl="https://dashscope-intl.aliyuncs.com/api/v1"; }

    public static void simpleMultiModalConversationCall() throws ApiException, NoApiKeyException, UploadFileException {
        MultiModalConversation conv = new MultiModalConversation();
        Map<String, Object> map = new HashMap<>();
        map.put("image", "https://help-static-aliyun-doc.aliyuncs.com/file-manage-files/zh-CN/20241108/ctdzex/biaozhun.jpg");
        map.put("max_pixels", 8388608);
        map.put("min_pixels", 3072);
        map.put("enable_rotate", false);

        OcrOptions ocrOptions = OcrOptions.builder().task(OcrOptions.Task.TABLE_PARSING).build();
        MultiModalMessage userMessage = MultiModalMessage.builder().role(Role.USER.getValue())
                .content(Arrays.asList(map)).build();
        MultiModalConversationParam param = MultiModalConversationParam.builder()
                .apiKey(System.getenv("DASHSCOPE_API_KEY"))
                .model("qwen-vl-ocr-2025-11-20")
                .messages(Arrays.asList(userMessage))
                .ocrOptions(ocrOptions)
                .build();
        MultiModalConversationResult result = conv.call(param);
        System.out.println(result.getOutput().getChoices().get(0).getMessage().getContent().get(0).getText());
    }
}
```

### 多语言文本识别 - curl - china

```bash
curl --location 'https://dashscope.aliyuncs.com/api/v1/services/aigc/multimodal-generation/generation' \
--header "Authorization: Bearer $DASHSCOPE_API_KEY" \
--header 'Content-Type: application/json' \
--data '{
  "model": "qwen-vl-ocr-latest",
  "input": {
    "messages": [
      {
        "role": "user",
        "content": [
          {
            "image": "https://img.alicdn.com/imgextra/i2/O1CN01VvUMNP1yq8YvkSDFY_!!6000000006629-2-tps-6000-3000.png",
            "min_pixels": 3072,
            "max_pixels": 8388608,
            "enable_rotate": false
          }
        ]
      }
    ]
  },
  "parameters": {
    "ocr_options": {
      "task": "multi_lan"
    }
  }
}'
```

## 常见问题

Q: 临时URL的有效期是多久？能否延长？
A: 临时URL有效期固定为48小时，无法延长。仅用于开发测试，生产环境应使用阿里云OSS自行管理文件。

Q: OCR模型支持哪些文件格式？有大小限制吗？
A: 支持JPEG、JPG、PNG格式图像，单文件大小不超过10MB。对于PDF等文档，需先转换为图像或使用qwen-doc-turbo模型直接处理。

Q: 如何提高票据或证件信息提取的准确率？
A: 建议：1) 使用高分辨率清晰图像；2) 在prompt中明确指定字段名称和格式；3) 对于模糊字符，模型会自动替换为"?"；4) 选用最新版OCR模型（如qwen-vl-ocr-2025-11-20）。

Q: 文件上传后如何删除以释放配额？
A: 调用 `DELETE /api/v1/files/{file_id}` 接口删除已上传文件。注意：临时URL对应的文件在48小时后自动清理，无需手动删除。

Q: 为什么调用OCR时返回“file not ready”错误？
A: 当使用 `fileid://` 方式引用刚上传的文件时，系统需要时间解析文件内容。建议在调用前等待2-5秒，或实现重试逻辑（如示例代码所示）。

## 计费说明

### 计费模式
- OCR类模型（qwen-vl-ocr、deepseek-ocr）：按输入/输出token数量计费
- 文档提取模型（qwen-doc-turbo）：按请求次数计费（含固定费用+token费用）
- 文件管理操作：上传/下载免费，存储空间按量计费

### 价格参考

| 模型/规格 | 输入价格 | 输出价格 | 其他费用 |
|-----------|---------|---------|---------|
| qwen-vl-ocr-latest | 0.002 元/千tokens | 0.004 元/千tokens | |
| qwen-vl-ocr-2025-11-20 | 0.002 元/千tokens | 0.004 元/千tokens | |
| vanchin/deepseek-ocr | 0.004 元/千tokens | 0.004 元/千tokens | |
| qwen-doc-turbo | CNY 0.0006 | CNY 0.001 | $0.087 / 1K tokens (input), $0.144 / 1K tokens (output) |

### 免费额度
- qwen-vl-ocr系列：每月100万tokens免费（仅限北京和新加坡区域）
- qwen-vl-plus：每月100万tokens免费
- deepseek系列：无免费额度

### 用量限制
- OCR模型：单次最大8K tokens，QPS上限100
- 文件上传：单文件≤150MB，单次请求≤10文件，总存储≤100GB或10,000文件
- 临时URL：每账号每模型100 QPS

### 计费注意事项
- 图像输入token数基于像素计算，最新模型按每1024像素≈1 token估算
- Context cache命中可降低输入费用（按10%-40%计费）
- 临时URL仅限开发测试，高并发或生产场景将受严格限流
- 文件存储费用独立计费，长期不用的文件应及时删除