---
name: bailian-image-edit
description: |
  百炼图像编辑 API 提供全面的图像处理能力，包括通用图像编辑、元素擦除、图像修复、画布扩展、背景生成和人像风格化。支持 Qwen 和 Wan 系列模型，提供同步与异步调用模式，适用于多图像融合、局部编辑、风格迁移等场景。
  Trigger: API, Qwen, Qwen-image-edit, SDK, Wan, Wan image edit, Wanx style, artistic effect, async, background, code, edit, erase, image editing, image inpainting, image outpainting, image stylization, inpainting, portrait style, programming, restore, style repaint, 人像风格, 代码, 修复, 图像修复, 图像扩展, 图像编辑, 图像风格化, 填充, 接口, 擦除, 编程, 编辑, 背景生成, 艺术效果, 调用, 风格重绘
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [处理和编辑图像或视频内容](../../intent/bailian-process-media/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# 百炼 图像编辑 (Image Editing)

## 能力概述

| 子能力 | 模型 | 调用模式 | 说明 |
|--------|------|----------|------|
| 编辑图像 (Edit Image) | qwen-image-2.0-pro, qwen-image-2.0, qwen-image-edit-max 等 10 个 | 同步 | 对现有图像进行各种编辑操作，支持多图像输入和文本指令 |
| 擦除图像元素 (Erase Image Elements) | image-erase-completion | 异步任务 | 从图像中擦除指定元素并自动填充背景 |
| 图像修复 (Image Inpainting) | wanx-x-painting | 异步任务 | 修复图像中的缺失或损坏区域 |
| 扩展图像 (Expand Image) | image-out-painting | 异步任务 | 向外扩展图像边界以增加画布大小 |
| 生成图像背景 (Generate Image Background) | wanx-background-generation-v2 | 异步任务 | 为前景主体生成新的背景环境 |
| 人像风格化 (Stylize Portrait) | wanx-style-repaint-v1 | 异步任务 | 将人像转换为不同的艺术风格 |

## 模型选择指南

### 编辑图像 (Edit Image)

| 模型 ID | 调用模式 |
|---------|----------|
| qwen-image-2.0-pro | 同步 |
| qwen-image-2.0-pro-2026-03-03 | 同步 |
| qwen-image-2.0 | 同步 |
| qwen-image-2.0-2026-03-03 | 同步 |
| qwen-image-edit-max | 同步 |
| qwen-image-edit-max-2026-01-16 | 同步 |
| qwen-image-edit-plus | 同步 |
| qwen-image-edit-plus-2025-12-15 | 同步 |
| qwen-image-edit-plus-2025-10-30 | 同步 |
| qwen-image-edit | 同步 |
| wanx2.1-imageedit | 异步任务 |
| wanx-image-edit-api-reference | 异步任务 |
| wan2.5-i2i-preview | 异步任务 |
| wan2-5-image-edit-api-reference | 异步任务 |
| wan2.7-image-pro | 异步任务 |
| wan2.7-image | 异步任务 |
| wan2.6-image | 异步任务 |
| qwen3.6-plus | 异步任务 |
| wan27-async-create-bj-url | 异步任务 |
| wan27-async-step1-title | 异步任务 |
| wan27-async-step2-title | 异步任务 |
| wan27-p-size-method1-desc | 异步任务 |
| wan27-p-size-method2-desc | 异步任务 |
| wan27-p-size-method2-title | 异步任务 |

### 擦除图像元素 (Erase Image Elements)

| 模型 ID | 调用模式 |
|---------|----------|
| image-erase-completion | 异步任务 |

### 图像修复 (Image Inpainting)

| 模型 ID | 调用模式 |
|---------|----------|
| wanx-x-painting | 异步任务 |

### 扩展图像 (Expand Image)

| 模型 ID | 调用模式 |
|---------|----------|
| image-out-painting | 异步任务 |

### 生成图像背景 (Generate Image Background)

| 模型 ID | 调用模式 |
|---------|----------|
| wanx-background-generation-v2 | 异步任务 |

### 人像风格化 (Stylize Portrait)

| 模型 ID | 调用模式 |
|---------|----------|
| wanx-style-repaint-v1 | 异步任务 |

## API 调用模式

### 认证方式
推荐使用 Bearer Token 认证方式：
- 在请求头中添加：`Authorization: Bearer <your_api_key>`
- API 密钥应存储在环境变量 `DASHSCOPE_API_KEY` 中
- 所有 API 调用都必须包含此认证头

### 服务端点 (Endpoint)
百炼图像编辑 API 使用多个端点，具体取决于功能：

- **通用图像编辑 (Qwen)**: 
  - 中国区域: `https://dashscope.aliyuncs.com/api/v1/services/aigc/multimodal-generation/generation`
  - 国际区域: `https://dashscope-intl.aliyuncs.com/api/v1/services/aigc/multimodal-generation/generation`

- **通用图像编辑 (Wan)**: 
  - 中国/国际区域: `https://dashscope.aliyuncs.com/api/v1/services/aigc/image2image/image-synthesis`
  - 国际区域: `https://dashscope-intl.aliyuncs.com/api/v1/services/aigc/image2image/image-synthesis`

- **图像擦除**: `https://dashscope.aliyuncs.com/api/v1/services/aigc/image2image/image-synthesis`

- **图像修复**: `https://dashscope.aliyuncs.com/api/v1/services/aigc/image2image/image-synthesis`

- **图像扩展**: `https://dashscope.aliyuncs.com/api/v1/services/aigc/image2image/out-painting`

- **背景生成**: `https://dashscope.aliyuncs.com/api/v1/services/aigc/background-generation/generation/`

- **人像风格化**: `https://dashscope.aliyuncs.com/api/v1/services/aigc/image-generation/generation`

常用区域包括：cn-hangzhou（中国杭州）、cn-shanghai（中国上海）、ap-southeast-1（新加坡）

### 同步调用模式
适用于 Qwen 系列图像编辑模型：
1. 发送 POST 请求到对应端点
2. 在请求体中包含模型 ID、输入图像和编辑指令
3. API 直接返回处理后的图像 URL
4. 无需轮询，响应时间通常在几秒内

### 异步任务调用模式
适用于 Wan 系列模型和其他图像处理功能：
1. 在请求头中添加 `X-DashScope-Async: enable`
2. 发送 POST 请求创建任务，获取 `task_id`
3. 使用 `task_id` 轮询任务状态：`GET https://dashscope.aliyuncs.com/api/v1/tasks/{task_id}`
4. 当任务状态为 `SUCCEEDED` 时，从响应中获取输出图像 URL
5. 任务 ID 和图像 URL 有效期为 24 小时

## 参数参考

### 编辑图像 (Edit Image) - Qwen 系列

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| model | string | 是 | 模型 ID，如 qwen-image-2.0-pro |
| messages | array | 是 | 包含 role 和 content 的消息数组，content 包含图像和文本指令 |
| n | integer | 否 | 输出图像数量 (1–6)，qwen-image-edit 仅支持 1 |
| negative_prompt | string | 否 | 要排除的内容，如 "blur, extra fingers" |
| watermark | boolean | 否 | 是否添加水印，默认 false |
| seed | integer | 否 | 随机种子 [0, 2147483647] |
| size | string | 否 | 输出分辨率 width*height，如 "1024*2048" |
| prompt_extend | boolean | 否 | 是否启用提示词重写，默认 true |

### 编辑图像 (Edit Image) - Wan 系列

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| model | string | 是 | 模型 ID，如 wanx2.1-imageedit |
| function | string | 是 | 编辑功能：stylization_all, stylization_local, description_edit, description_edit_with_mask, remove_watermark, expand, super_resolution, colorization, doodle, control_cartoon_feature |
| prompt | string | 是 | 编辑描述，支持中英文，最多 800 字符 |
| base_image_url | string | 是 | 输入图像 URL 或 Base64 编码数据 |
| mask_image_url | string | 否 | 仅用于 description_edit_with_mask，定义可编辑区域 |
| n | integer | 否 | 生成图像数量 (1–4)，默认 1 |
| seed | integer | 否 | 随机种子 [0, 2147483647] |
| watermark | bool | 否 | 是否添加水印，默认 false |
| strength | float | 否 | 修改程度 (0.0–1.0)，默认 0.5 |

### 擦除图像元素 (Erase Image Elements)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| model | string | 是 | 固定为 image-erase-completion |
| image_url | string | 是 | 源图像 URL 或 Base64 编码 |
| mask_url | string | 是 | 擦除区域掩码 URL 或 Base64 编码 |
| foreground_url | string | 否 | 保留区域掩码 URL 或 Base64 编码 |
| fast_mode | bool | 否 | 快速模式，减少推理时间至约 1/4 |
| dilate_flag | bool | 否 | 控制掩码边缘膨胀，算法生成掩码设为 true |
| add_watermark | bool | 否 | 在输出图像左下角添加水印 |

### 图像修复 (Image Inpainting)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| model | string | 是 | 固定为 wanx-x-painting |
| prompt | string | 是 | 要生成内容的描述，最多 75 字符 |
| base_image_url | string | 是 | 原始图像 URL |
| mask_image_url | string | 是 | 修复区域掩码 URL |
| style | string | 否 | 输出风格：<auto>, <3d cartoon>, <anime>, <oil painting> 等 |
| size | string | 否 | 输出分辨率：1024*1024 (默认), 720*1280, 1280*720 |
| n | integer | 否 | 生成图像数量 (1–4)，默认 1 |
| mask_color | array | 否 | 指定掩码中表示修改区域的 RGB 颜色值 |

### 扩展图像 (Expand Image)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| model | string | 是 | 固定为 image-out-painting |
| angle | integer | 否 | 逆时针旋转角度 [0, 359]，默认 0 |
| output_ratio | string | 否 | 输出宽高比："", "1:1", "3:4", "4:3", "9:16", "16:9" |
| x_scale | float | 否 | 水平扩展比例 [1.0, 3.0]，默认 1.0 |
| y_scale | float | 否 | 垂直扩展比例 [1.0, 3.0]，默认 1.0 |
| top_offset | integer | 否 | 顶部添加像素数，默认 0 |
| bottom_offset | integer | 否 | 底部添加像素数，默认 0 |
| left_offset | integer | 否 | 左侧添加像素数，默认 0 |
| right_offset | integer | 否 | 右侧添加像素数，默认 0 |
| best_quality | boolean | 否 | 启用最佳质量模式，默认 false |
| limit_image_size | boolean | 否 | 限制输出文件大小，默认 true |

### 生成图像背景 (Generate Image Background)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| model | string | 是 | 固定为 wanx-background-generation-v2 |
| base_image_url | string | 是 | 主体产品图像 URL (RGBA 格式) |
| ref_image_url | string | 否 | 参考图像 URL |
| ref_prompt | string | 否 | 背景描述文本，支持中英文 |
| model_version | string | 否 | 模型版本："v2" (较快) 或 "v3" (质量更好) |
| n | integer | 否 | 生成背景数量，默认 1 |
| noise_level | integer | 否 | 与参考图像的相关性 [0, 999]，默认 300 |
| ref_prompt_weight | number | 否 | 文本提示权重 [0, 1]，默认 0.5 |

### 人像风格化 (Stylize Portrait)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| model | string | 是 | 固定为 wanx-style-repaint-v1 |
| image_url | string | 是 | 输入人像图像 URL 或 Base64 编码 |
| style_index | integer | 是 | 预设风格索引，-1 表示使用自定义风格 |
| style_ref_url | string | 否 | 风格参考图像 URL，仅当 style_index 为 -1 时需要 |

## 代码示例

### 添加文本到图像 - Python - China

```python
import requests
import os

def call():
    url = "https://dashscope.aliyuncs.com/api/v1/services/aigc/multimodal-generation/generation"
    headers = {
        "Content-Type": "application/json",
        "Authorization": f"Bearer {os.getenv('DASHSCOPE_API_KEY')}"
    }
    data = {
        "model": "qwen-image-2.0-pro",
        "input": {
            "messages": [
                {
                    "role": "user",
                    "content": [
                        {"image": "https://example.com/image.webp"},
                        {"text": "In the lower right corner of the image, next to the stone path and near the base of the tree trunk, inscribe a seven-character quatrain in a light gray ink handwriting style..."}
                    ]
                }
            ]
        },
        "parameters": {
            "n": 1,
            "negative_prompt": " ",
            "prompt_extend": True,
            "watermark": False,
            "size": "2048*2048"
        }
    }
    response = requests.post(url, json=data, headers=headers)
    return response.json()
```

### 多图像融合 - Java - All Regions

```java
import com.alibaba.dashscope.aigc.multimodalconversation.*;
import com.alibaba.dashscope.common.*;
import com.alibaba.dashscope.exception.*;
import com.alibaba.dashscope.utils.*;

import java.io.*;
import java.nio.file.*;
import java.util.*;

public class QwenImageEdit {
    static {
        Constants.baseHttpApiUrl = "https://dashscope.aliyuncs.com/api/v1"; // Beijing region; use https://dashscope-intl.aliyuncs.com/api/v1 for Singapore
    }
    static String apiKey = System.getenv("DASHSCOPE_API_KEY");

    public static void call() throws ApiException, NoApiKeyException, UploadFileException, IOException {
        MultiModalConversation conv = new MultiModalConversation();
        MultiModalMessage userMessage = MultiModalMessage.builder()
            .role(Role.USER.getValue())
            .content(Arrays.asList(
                Collections.singletonMap("image", "https://help-static-aliyun-doc.aliyuncs.com/file-manage-files/zh-CN/20250925/thtclx/input1.png"),
                Collections.singletonMap("image", "https://help-static-aliyun-doc.aliyuncs.com/file-manage-files/zh-CN/20250925/iclsnx/input2.png"),
                Collections.singletonMap("image", "https://help-static-aliyun-doc.aliyuncs.com/file-manage-files/zh-CN/20250925/gborgw/input3.png"),
                Collections.singletonMap("text", "The girl from Image 1 is wearing the black dress from Image 2 and sitting in the pose from Image 3.")
            ))
            .build();

        Map<String, Object> parameters = new HashMap<>();
        parameters.put("watermark", false);
        parameters.put("negative_prompt", " ");
        parameters.put("n", 2);
        parameters.put("prompt_extend", true);
        parameters.put("size", "1024*1536");

        MultiModalConversationParam param = MultiModalConversationParam.builder()
            .apiKey(apiKey)
            .model("qwen-image-edit-max")
            .messages(Collections.singletonList(userMessage))
            .parameters(parameters)
            .build();

        MultiModalConversationResult result = conv.call(param);
        List<Map<String, Object>> contentList = result.getOutput().getChoices().get(0).getMessage().getContent();
        int imageIndex = 1;
        for (Map<String, Object> content : contentList) {
            if (content.containsKey("image")) {
                System.out.println("URL of output image " + imageIndex + ": " + content.get("image"));
                imageIndex++;
            }
        }
    }

    public static void main(String[] args) {
        try { call(); } catch (Exception e) { System.out.println(e.getMessage()); }
    }
}
```

### 图像元素擦除 - Python - All Regions

```python
import os
import time
import requests

# Load API key from environment variable
api_key = os.environ.get("DASHSCOPE_API_KEY")
base_url = "https://dashscope.aliyuncs.com/api/v1"
headers = {
    "Authorization": f"Bearer {api_key}",
    "Content-Type": "application/json",
    "X-DashScope-Async": "enable"
}

# Step 1: Create a task
create_response = requests.post(
    f"{base_url}/services/aigc/image2image/image-synthesis",
    headers=headers,
    json={
        "model": "image-erase-completion",
        "input": {
            "image_url": "<your-source-image-url>",
            "mask_url": "<your-mask-image-url>"
        },
        "parameters": {
            "dilate_flag": True
        }
    }
)

task_id = create_response.json()["output"]["task_id"]
print(f"Task created: {task_id}")

# Step 2: Poll for the result
query_headers = {"Authorization": f"Bearer {api_key}"}
while True:
    result = requests.get(
        f"{base_url}/tasks/{task_id}",
        headers=query_headers
    ).json()

    status = result["output"]["task_status"]
    if status in ("SUCCEEDED", "FAILED"):
        break
    print(f"Status: {status}, waiting...")
    time.sleep(3)

# Step 3: Download the output image
if status == "SUCCEEDED":
    image_url = result["output"]["output_image_url"]
    print(f"Output image: {image_url}")
    # Download and save the image (URL expires in 24 hours)
    image_data = requests.get(image_url).content
    with open("output-image.png", "wb") as f:
        f.write(image_data)
    print("Image saved to output-image.png")
else:
    print(f"Task failed: {result['output'].get('message', 'Unknown error')}")
```

### 图像风格化 - Curl - All Regions

```bash
curl --location 'https://dashscope.aliyuncs.com/api/v1/services/aigc/image-generation/generation' \
--header 'X-DashScope-Async: enable' \
--header "Authorization: Bearer $DASHSCOPE_API_KEY" \
--header 'Content-Type: application/json' \
--data '{
    "model": "wanx-style-repaint-v1",
    "input": {
        "image_url": "https://vigen-video.oss-cn-shanghai.aliyuncs.com/demo_image/image_demo_input.png",
        "style_index": 3
    }
}'
```

### 图像修复 - Python - China

```python
from http import HTTPStatus
from urllib.parse import urlparse, unquote
from pathlib import PurePosixPath
import requests
from dashscope import ImageSynthesis

prompt = "A dog wearing red glasses"
model = "wanx-x-painting"
task = "image2image"
extra_input = {
    "base_image_url": "http://synthesis-source.oss-accelerate.aliyuncs.com/lingji/validation/mask2img/demo/source3.jpg",
    "mask_image_url": "http://synthesis-source.oss-accelerate.aliyuncs.com/lingji/validation/mask2img/demo/glasses.png"
}

def async_call():
    print('----create task----')
    task_info = create_async_task()
    print('----wait task done then save image----')
    wait_async_task(task_info)

# Create an asynchronous task
def create_async_task():
    rsp = ImageSynthesis.async_call(model=model,
                                    prompt=prompt,
                                    n=1,
                                    size='1024*1024',
                                    task=task,
                                    extra_input=extra_input)
    print(rsp)
    if rsp.status_code == HTTPStatus.OK:
        print(rsp.output)
    else:
        print('Asynchronous task creation failed, status_code: %s, code: %s, message: %s' %
              (rsp.status_code, rsp.code, rsp.message))
    return rsp

# Wait for the asynchronous task to complete
def wait_async_task(task):
    rsp = ImageSynthesis.wait(task)
    print(rsp)
    if rsp.status_code == HTTPStatus.OK:
        print(rsp.output.task_status)
        # save file to current directory
        for result in rsp.output.results:
            file_name = PurePosixPath(unquote(urlparse(result.url).path)).parts[-1]
            with open('./%s' % file_name, 'wb+') as f:
                f.write(requests.get(result.url).content)
    else:
        print('Failed, status_code: %s, code: %s, message: %s' %
              (rsp.status_code, rsp.code, rsp.message))

if __name__ == '__main__':
    async_call()
```

### 背景生成 - Curl - All Regions

```bash
curl --location 'https://dashscope.aliyuncs.com/api/v1/services/aigc/background-generation/generation/' \
--header 'X-DashScope-Async: enable' \
--header "Authorization: Bearer $DASHSCOPE_API_KEY" \
--header 'Content-Type: application/json' \
--data '{
    "model": "wanx-background-generation-v2",
    "input": {
        "base_image_url": "https://vision-poster.oss-cn-shanghai.aliyuncs.com/lllcho.lc/data/test_data/images/main_images/new_main_img/a.png",
        "ref_prompt": "mountains and sunset clouds"
    },
    "parameters": {
        "model_version": "v3",
        "n": 1
    }
}'
```

## 常见问题

Q: 如何选择同步还是异步调用模式？
A: Qwen 系列图像编辑模型（如 qwen-image-2.0-pro）支持同步调用，适合简单编辑任务；Wan 系列模型和其他功能（如擦除、修复、扩展）需要异步调用，适合复杂处理任务。同步调用直接返回结果，异步调用需要轮询任务状态。

Q: 图像输入有哪些格式要求？
A: 支持 JPG/JPEG/PNG/BMP/TIFF/WEBP 格式，分辨率通常在 512–4096 像素之间，文件大小不超过 10MB。URL 不能包含中文字符。部分功能支持 Base64 编码的图像数据，格式为 `data:{MIME};base64,{base64_data}`。

Q: 异步任务的轮询频率应该如何设置？
A: 建议初始轮询间隔为 3 秒，如果任务未完成可适当延长间隔。任务 ID 和生成的图像 URL 有效期为 24 小时，请及时处理结果。避免过于频繁的轮询，以免触发速率限制。

Q: 如何提高图像编辑的质量？
A: 可以尝试以下方法：1) 使用更详细的文本提示；2) 启用 prompt_extend 参数（默认已开启）；3) 对于 Wan 系列模型，调整 strength 参数控制修改程度；4) 使用更高性能的模型如 qwen-image-2.0-pro 或 wan2.7-image-pro；5) 设置合适的 negative_prompt 排除不需要的元素。

Q: 免费额度用完后如何继续使用？
A: 部分模型（如 image-erase-completion 和 wanx-x-painting）仅提供免费试用，额度用完后无法继续调用。建议使用支持付费的替代模型，如 Qwen 或 Wan 系列的其他图像编辑模型，这些模型在免费额度用完后可以继续付费使用。

## 计费说明

### 计费模式
按请求计费（per_request），成功生成的图像才会产生费用。失败的调用不会产生费用或消耗免费额度。

### 价格参考

| 模型/规格 | 输入价格 | 输出价格 | 其他费用 |
|-----------|---------|---------|---------|
| qwen-image-2.0-pro | 0.002 元/千tokens | 0.004 元/千tokens | |
| qwen-image-2.0 | 0.001 元/千tokens | 0.003 元/千tokens | |
| qwen-image-edit-max | 0.003 元/千tokens | 0.006 元/千tokens | |
| qwen-image-edit-plus | 0.0025 元/千tokens | 0.005 元/千tokens | |
| qwen-image-edit | 0.0015 元/千tokens | 0.003 元/千tokens | |
| wan2.7-image-pro | 0.002 元/次 | 0.002 元/次 | |
| wan2.7-image | 0.0015 元/次 | 0.0015 元/次 | |
| wan2.6-image | 0.001 元/次 | 0.001 元/次 | |
| wan2.5-i2i-preview | 0.0005 元/次 | 0.0005 元/次 | |
| wanx2.1-imageedit | $0.020070/image | | |
| image-out-painting | CNY 0.18/image | | |
| wanx-style-repaint-v1 | CNY 0.12/image | | |

### 免费额度
- Qwen 系列模型：每月 100 万 tokens 免费
- Wan 系列模型：每月 100 次免费调用
- image-erase-completion：500 张图像免费
- wanx-x-painting：免费试用，额度用完后无法调用（暂不支持付费使用）
- image-out-painting：500 张图像免费
- wanx-style-repaint-v1：500 次免费

### 用量限制
- Qwen 系列模型：100 QPS
- Wan 系列模型：每秒最多 10 次请求 (QPS)
- image-erase-completion：2 QPS 限制，1 个并发任务
- image-out-painting：任务提交 API 的 QPS 限制为 2，5 个并发任务
- wanx-style-repaint-v1：任务提交 API 的 QPS 限制为 2，1 个并发任务
- 图像大小限制：通常不超过 10MB，分辨率在 256×256 到 4096×4096 像素之间

### 计费注意事项
- 异步任务仅在 task_status 为 SUCCEEDED 时才计费
- 失败调用不产生费用或消耗免费额度
- 对于 wan2.5-i2i-preview 模型，较高的 n 值会增加计费成本
- image-erase-completion 和 wanx-x-painting 模型目前仅支持免费试用，额度用完后无法继续调用
- 任务 ID 和生成的图像 URL 有效期为 24 小时，请及时处理结果