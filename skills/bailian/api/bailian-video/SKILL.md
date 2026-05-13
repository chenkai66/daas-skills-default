---
name: bailian-video
description: |
  百炼视频生成 API 提供全面的 AI 视频创作能力，涵盖文本生成视频、图像生成视频、参考视频生成、唇形同步、动态肖像、舞蹈视频、表情包视频、视频风格转换、角色替换和视频编辑等功能。支持 Wan、Kling、PixVerse、Vidu、AnimateAnyone、LivePortrait、EMO 等多种先进模型，采用异步任务处理模式，适用于复杂视频生成场景。
  Trigger: AI视频, API, AnimateAnyone, EMO, Kling, LivePortrait, PixVerse, SDK, Vidu, Wan, async, code, image to video, programming, reference to video, text to video, video generation, wan, wan2.1, wan2.2, wan2.5, wan2.6, 代码, 关键帧, 动态图像, 参考视频, 异步任务, 接口, 编程, 视频内容, 视频创作, 视频制作, 视频合成, 视频处理, 视频特效, 视频生成, 视频编辑, 视频转换, 调用, 首尾帧
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [处理和编辑图像或视频内容](../../intent/bailian-process-media/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# 百炼 视频生成 (Video Generation)

## 能力概述

| 子能力 | 模型 | 调用模式 | 说明 |
|--------|------|----------|------|
| 文本生成视频 (Text-to-Video) | wan2.7-t2v, wan2.6-t2v, wan2.5-t2v 等 13 个 | 异步任务 | 根据文本描述生成对应的视频内容。 |
| 图像生成视频 (Image-to-Video) | wan2.7-i2v, wan2.6-i2v, wan2.6-i2v-us 等 10 个 | 异步任务 | 基于单张或多张图像生成动态视频。 |
| 从图像生成舞蹈视频 (Generate Dance Video from Image) | animate-anyone-gen2, animateanyone-video-generation-api 等 4 个 | 异步任务 | 使用 AnimateAnyone 技术将静态人像转化为舞蹈动作视频。 |
| 生成动态肖像视频 (Generate Dynamic Portrait Video) | liveportrait | 异步任务 | 通过 LivePortrait 技术让静态人像开口说话或做表情。 |
| 生成演唱与表演视频 (Generate Singing and Acting Video) | emo-v1 | 异步任务 | 基于 EMO 模型生成人物演唱和表演的视频。 |
| 视频唇形同步 (Lip-sync Replacement) | videoretalk, wan2.2-s2v 等 2 个 | 异步任务 | 替换视频中人物的唇部动作以匹配新音频。 |
| 生成表情包视频 (Generate Emoji Video) | emoji-v1 | 异步任务 | 创建卡通风格的表情包视频。 |
| 视频风格转换 (Video Style Transform) | video-style-transform | 异步任务 | 将视频转换为指定艺术风格。 |
| 基于参考视频生成 (Generate Video from Reference) | wan2.7-r2v, wan2.6-r2v-flash, wan2.6-r2v 等 6 个 | 异步任务 | 参考已有视频的风格或内容生成新视频。 |
| 首尾帧生成视频 (Create Video from First and Last Frame) | wan2.2-kf2v-flash, wanx2.1-kf2v-plus, wan2.1-kf2v-plus 等 9 个 | 异步任务 | 根据首帧和尾帧图像生成中间过渡动画。 |
| 视频角色替换 (Video Character Swap) | wan2.2-animate-mix | 异步任务 | 在视频中替换特定角色的形象。 |
| 创建视频编辑任务 (Create Video Editing Task) | wanx2.1-vace-plus, wan2.1-vace-plus, wan2.7-videoedit 等 4 个 | 异步任务 | 提交视频剪辑、特效添加等编辑任务。 |
| 微调视频生成模型 (Fine-tune Video Generation Model) | wan2.6-i2v, wan2.5-i2v-preview, wan2.2-i2v-flash 等 6 个 | 异步任务 | 对 Wan 等视频模型进行定制化微调。 |

## 模型选择指南

### 文本生成视频 (Text-to-Video)

| 模型 ID | 调用模式 |
|---------|----------|
| wan2.7-t2v | 同步 |
| wan2.6-t2v | 异步任务 |
| wan2.5-t2v | 异步任务 |
| wan2.2-t2v | 异步任务 |
| wanx2.1-t2v | 异步任务 |
| wan2.1-t2v | 异步任务 |
| wan2.1-t2v-plus | 异步任务 |
| wan2.1-t2v-turbo | 异步任务 |
| wan2.2-t2v-plus | 异步任务 |
| wan2.5-t2v-preview | 异步任务 |
| wan2.6-t2v-us | 异步任务 |
| wanx2.1-t2v-plus | 异步任务 |
| wanx2.1-t2v-turbo | 异步任务 |
| kling/kling-v3-omni-video-generation | 异步任务 |
| kling/kling-v3-video-generation | 异步任务 |
| pixverse/pixverse-c1-t2v | 异步任务 |
| pixverse/pixverse-v6-t2v | 异步任务 |
| pixverse/pixverse-v5.6-t2v | 异步任务 |
| vidu/viduq3-turbo_text2video | 异步任务 |
| vidu/viduq3-pro_text2video | 异步任务 |
| vidu/viduq2_text2video | 异步任务 |

### 图像生成视频 (Image-to-Video)

| 模型 ID | 调用模式 |
|---------|----------|
| wan2.7-i2v | 异步任务 |
| wan2.6-i2v-flash | 异步任务 |
| wan2.6-i2v | 异步任务 |
| wan2.6-i2v-us | 异步任务 |
| wan2.5-i2v-preview | 异步任务 |
| wan2.2-i2v-flash | 异步任务 |
| wan2.2-i2v-plus | 异步任务 |
| wanx2.1-i2v-turbo | 异步任务 |
| wanx2.1-i2v-plus | 异步任务 |
| wan2.1-i2v-plus | 异步任务 |
| wan2.1-i2v-turbo | 异步任务 |
| pixverse/pixverse-c1-it2v | 异步任务 |
| pixverse/pixverse-v6-it2v | 异步任务 |
| pixverse/pixverse-v5.6-it2v | 异步任务 |
| vidu/viduq3-pro_img2video | 异步任务 |
| vidu/viduq3-turbo_img2video | 异步任务 |
| vidu/viduq2-pro_img2video | 异步任务 |
| vidu/viduq2-turbo_img2video | 异步任务 |

### 从图像生成舞蹈视频 (Generate Dance Video from Image)

| 模型 ID | 调用模式 |
|---------|----------|
| animate-anyone-gen2 | 异步任务 |
| animateanyone-video-generation-api | 异步任务 |

### 生成动态肖像视频 (Generate Dynamic Portrait Video)

| 模型 ID | 调用模式 |
|---------|----------|
| liveportrait | 异步任务 |

### 生成演唱与表演视频 (Generate Singing and Acting Video)

| 模型 ID | 调用模式 |
|---------|----------|
| emo-v1 | 异步任务 |

### 视频唇形同步 (Lip-sync Replacement)

| 模型 ID | 调用模式 |
|---------|----------|
| videoretalk | 异步任务 |
| wan2.2-s2v | 异步任务 |

### 生成表情包视频 (Generate Emoji Video)

| 模型 ID | 调用模式 |
|---------|----------|
| emoji-v1 | 异步任务 |

### 视频风格转换 (Video Style Transform)

| 模型 ID | 调用模式 |
|---------|----------|
| video-style-transform | 异步任务 |

### 基于参考视频生成 (Generate Video from Reference)

| 模型 ID | 调用模式 |
|---------|----------|
| wan2.7-r2v | 异步任务 |
| wan2.6-r2v-flash | 异步任务 |
| wan2.6-r2v | 异步任务 |
| vidu/viduq2_reference2video | 异步任务 |
| vidu/viduq2-pro_reference2video | 异步任务 |
| pixverse/pixverse-c1-r2v | 异步任务 |
| pixverse/pixverse-v5.6-r2v | 异步任务 |

### 首尾帧生成视频 (Create Video from First and Last Frame)

| 模型 ID | 调用模式 |
|---------|----------|
| wan2.2-kf2v-flash | 异步任务 |
| wanx2.1-kf2v-plus | 异步任务 |
| wan2.1-kf2v-plus | 异步任务 |
| pixverse/pixverse-c1-kf2v | 异步任务 |
| pixverse/pixverse-v6-kf2v | 异步任务 |
| pixverse/pixverse-v5.6-kf2v | 异步任务 |
| vidu/viduq3-turbo_start-end2video | 异步任务 |
| vidu/viduq3-pro_start-end2video | 异步任务 |
| vidu/viduq2-turbo_start-end2video | 异步任务 |
| vidu/viduq2-pro_start-end2video | 异步任务 |

### 视频角色替换 (Video Character Swap)

| 模型 ID | 调用模式 |
|---------|----------|
| wan2.2-animate-mix | 异步任务 |

### 创建视频编辑任务 (Create Video Editing Task)

| 模型 ID | 调用模式 |
|---------|----------|
| wanx2.1-vace-plus | 异步任务 |
| wan2.1-vace-plus | 异步任务 |
| wanx-vace-api-reference | 异步任务 |
| wan2.7-videoedit | 异步任务 |

### 微调视频生成模型 (Fine-tune Video Generation Model)

| 模型 ID | 调用模式 |
|---------|----------|
| wan2.6-i2v | 异步任务 |
| wan2.5-i2v-preview | 异步任务 |
| wan2.2-i2v-flash | 异步任务 |
| wan2.2-kf2v-flash | 异步任务 |
| qwen3-vl-plus | 异步任务 |
| wan2.5-checkpoint-160 | 异步任务 |

## API 调用模式

### 认证方式
百炼视频生成 API 使用 Bearer Token 认证方式。这是最常用且推荐的认证方法。

- 请求头格式：`Authorization: Bearer <your_api_key>`
- 环境变量名称：`DASHSCOPE_API_KEY`

### 服务端点 (Endpoint)
百炼视频生成 API 使用区域化的端点模式：

- 中国区域（北京）：`https://dashscope.aliyuncs.com/api/v1`
- 国际区域（新加坡）：`https://dashscope-intl.aliyuncs.com/api/v1`
- 美国区域：`https://dashscope-us.aliyuncs.com/api/v1`

常见区域包括：cn-hangzhou（杭州）、cn-beijing（北京）、ap-southeast-1（新加坡）、cn-shanghai（硅谷）。

### 异步任务模式
百炼视频生成 API 主要采用异步任务模式处理视频生成请求，流程如下：

1. **提交任务**：向视频合成端点发送 POST 请求，包含模型、输入参数和生成设置。请求头必须包含 `X-DashScope-Async: enable` 以启用异步模式。
   - 端点：`POST https://dashscope.aliyuncs.com/api/v1/services/aigc/video-generation/video-synthesis`
   - 成功响应包含 `task_id`，用于后续查询

2. **轮询结果**：使用返回的 `task_id` 定期查询任务状态
   - 端点：`GET https://dashscope.aliyuncs.com/api/v1/tasks/{task_id}`
   - 任务状态包括：`PENDING`（等待中）、`RUNNING`（运行中）、`SUCCEEDED`（成功）、`FAILED`（失败）

3. **获取结果**：当任务状态为 `SUCCEEDED` 时，响应中包含 `video_url` 字段，提供生成视频的下载链接
   - 视频 URL 有效期为 24 小时，请及时下载保存

4. **错误处理**：当任务状态为 `FAILED` 时，响应包含错误代码和消息，用于诊断问题

## 参数参考

### 文本生成视频 (Text-to-Video)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| model | string | 是 | 模型 ID，如 wan2.7-t2v |
| input.prompt | string | 是 | 文本提示，描述期望的视频内容 |
| input.audio_url | string | 否 | 音频文件 URL，用于音视频同步 |
| input.negative_prompt | string | 否 | 负面提示，排除不希望出现的内容 |
| parameters.resolution | string | 否 | 分辨率：720P 或 1080P |
| parameters.ratio | string | 否 | 宽高比：16:9, 9:16, 1:1, 4:3, 3:4 |
| parameters.duration | integer | 否 | 视频时长（秒），范围 5-15 |
| parameters.prompt_extend | boolean | 否 | 是否启用 LLM 提示重写 |
| parameters.watermark | boolean | 否 | 是否添加水印 |

### 图像生成视频 (Image-to-Video)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| model | string | 是 | 模型 ID |
| prompt | string | 否 | 文本提示，描述视频内容 |
| img_url | string | 是 | 首帧图像 URL 或 Base64 |
| audio_url | string | 否 | 音频文件 URL |
| resolution | string | 否 | 分辨率：480P, 720P, 1080P |
| duration | integer | 否 | 视频时长（秒） |
| shot_type | string | 否 | 镜头类型：single 或 multi |
| watermark | boolean | 否 | 是否添加水印 |
| seed | integer | 否 | 随机种子，用于结果复现 |

### 首尾帧生成视频 (Create Video from First and Last Frame)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| model | string | 是 | 模型 ID |
| first_frame_url | string | 是 | 首帧图像 URL 或 Base64 |
| last_frame_url | string | 是 | 尾帧图像 URL 或 Base64 |
| prompt | string | 否 | 描述首尾帧之间的过渡效果 |
| resolution | string | 否 | 分辨率：480P, 720P, 1080P |
| duration | integer | 否 | 视频时长（秒），通常固定为 5 秒 |
| prompt_extend | boolean | 否 | 是否启用提示扩展 |
| watermark | boolean | 否 | 是否添加水印 |

### 基于参考视频生成 (Generate Video from Reference)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| model | string | 是 | 模型 ID |
| prompt | string | 是 | 文本提示，描述期望的视频内容 |
| media | array | 是 | 参考媒体资源数组，包含图像或视频 URL |
| parameters.resolution | string | 否 | 输出分辨率 |
| parameters.duration | integer | 否 | 视频时长（秒） |
| parameters.watermark | boolean | 否 | 是否添加水印 |
| parameters.prompt_extend | boolean | 否 | 是否启用提示重写 |

## 代码示例

### 文本生成视频 - Python - 中国

```python
from http import HTTPStatus
from dashscope import VideoSynthesis
import os

api_key = os.getenv("DASHSCOPE_API_KEY")

def sample_async_call_t2v():
    rsp = VideoSynthesis.async_call(
        api_key=api_key,
        model='pixverse/pixverse-c1-t2v',
        prompt='In a rainy cyber city, a raccoon walks on a railing. Suddenly, its eyes glow blue, and it transforms into a high-tech drone, flying quickly out of the frame.',
        size='1280*720',
        duration=5,
        audio=False,
        watermark=True
    )
    print(rsp)
    if rsp.status_code == HTTPStatus.OK:
        print("task_id:", rsp.output.task_id)
    else:
        print('Failed: status_code=%s, code=%s, message=%s' % (rsp.status_code, rsp.code, rsp.message))

    status = VideoSynthesis.fetch(task=rsp, api_key=api_key)
    if status.status_code == HTTPStatus.OK:
        print(status.output.task_status)
    else:
        print('Failed: status_code=%s, code=%s, message=%s' % (status.status_code, status.code, status.message))

    rsp = VideoSynthesis.wait(task=rsp, api_key=api_key)
    print(rsp)
    if rsp.status_code == HTTPStatus.OK:
        print(rsp.output.video_url)
    else:
        print('Failed: status_code=%s, code=%s, message=%s' % (rsp.status_code, rsp.code, rsp.message))

if __name__ == '__main__':
    sample_async_call_t2v()
```

### 图像生成视频 - Bash - 中国

```bash
curl --location 'https://dashscope.aliyuncs.com/api/v1/services/aigc/video-generation/video-synthesis' \
-H 'X-DashScope-Async: enable' \
-H "Authorization: Bearer $DASHSCOPE_API_KEY" \
-H 'Content-Type: application/json' \
-d '{
  "model": "wan2.6-i2v-flash",
  "input": {
    "prompt": "A scene of urban fantasy art...",
    "img_url": "https://help-static-aliyun-doc.aliyuncs.com/file-manage-files/zh-CN/20250925/wpimhv/rap.png",
    "audio_url": "https://help-static-aliyun-doc.aliyuncs.com/file-manage-files/zh-CN/20250925/ozwpvi/rap.mp3"
  },
  "parameters": {
    "resolution": "720P",
    "prompt_extend": true,
    "duration": 10,
    "shot_type": "multi"
  }
}'
```

### 首尾帧生成视频 - Java - 国际

```java
import com.alibaba.dashscope.aigc.videosynthesis.VideoSynthesis;
import com.alibaba.dashscope.aigc.videosynthesis.VideoSynthesisParam;
import com.alibaba.dashscope.aigc.videosynthesis.VideoSynthesisResult;
import com.alibaba.dashscope.exception.ApiException;
import com.alibaba.dashscope.exception.InputRequiredException;
import com.alibaba.dashscope.exception.NoApiKeyException;
import com.alibaba.dashscope.utils.JsonUtils;
import com.alibaba.dashscope.utils.Constants;

public class Image2Video {
    static { Constants.baseHttpApiUrl = "https://dashscope-intl.aliyuncs.com/api/v1"; }
    static String apiKey = System.getenv("DASHSCOPE_API_KEY");

    public static void image2video() throws ApiException, NoApiKeyException, InputRequiredException {
        VideoSynthesis vs = new VideoSynthesis();
        VideoSynthesisParam param = VideoSynthesisParam.builder()
            .apiKey(apiKey)
            .model("wan2.2-kf2v-flash")
            .prompt("A cute blue monster with a slightly sad expression stands in the rain. The camera slowly zooms in and stops on the moment it looks up at the sky.")
            .firstFrameUrl("https://help-static-aliyun-doc.aliyuncs.com/file-manage-files/zh-CN/20260126/ixdxvt/wan-kf2v-blue-1.png")
            .lastFrameUrl("https://help-static-aliyun-doc.aliyuncs.com/file-manage-files/zh-CN/20260126/nhtdrc/wan-kf2v-blue-2.png")
            .resolution("720P")
            .promptExtend(true)
            .watermark(true)
            .build();
        System.out.println("please wait...");
        VideoSynthesisResult result = vs.call(param);
        System.out.println(JsonUtils.toJson(result));
    }

    public static void main(String[] args) {
        try { image2video(); } catch (ApiException | NoApiKeyException | InputRequiredException e) { System.out.println(e.getMessage()); }
        System.exit(0);
    }
}
```

### 基于参考视频生成 - Python - 中国

```python
import requests
import os

API_KEY = os.environ.get("DASHSCOPE_API_KEY")
BASE_URL = "https://dashscope.aliyuncs.com/api/v1"

headers = {
    "Authorization": f"Bearer {API_KEY}",
    "Content-Type": "application/json",
    "X-DashScope-Async": "enable",
}

# Step 1: Submit the task
payload = {
    "model": "wan2.6-r2v-flash",
    "input": {
        "prompt": (
            'Character2 sits on a chair by the window, holding character3, '
            'and plays a soothing American country folk song next to character4. '
            'Character1 says to Character2: "that sounds great"'
        ),
        "reference_urls": [
            "https://help-static-aliyun-doc.aliyuncs.com/file-manage-files/en-US/20260205/aacgyk/wan-r2v-role1.mp4",
            "https://help-static-aliyun-doc.aliyuncs.com/file-manage-files/en-US/20260205/mmizqq/wan-r2v-role2.mp4",
            "https://help-static-aliyun-doc.aliyuncs.com/file-manage-files/zh-CN/20260129/qpzxps/wan-r2v-object4.png",
            "https://help-static-aliyun-doc.aliyuncs.com/file-manage-files/zh-CN/20260129/wfjikw/wan-r2v-backgroud5.png",
        ],
    },
    "parameters": {
        "size": "1280*720",
        "duration": 10,
        "audio": True,
        "shot_type": "multi",
        "watermark": True,
    },
}

response = requests.post(
    f"{BASE_URL}/services/aigc/video-generation/video-synthesis",
    headers=headers,
    json=payload,
)
result = response.json()
task_id = result["output"]["task_id"]
print(f"Task submitted: {task_id}")

# Step 2: Poll for the result
poll_headers = {"Authorization": f"Bearer {API_KEY}"}

while True:
    status_response = requests.get(
        f"{BASE_URL}/tasks/{task_id}", headers=poll_headers
    )
    status = status_response.json()
    task_status = status["output"]["task_status"]

    if task_status == "SUCCEEDED":
        video_url = status["output"]["video_url"]
        print(f"Video ready: {video_url}")
        break
    elif task_status == "FAILED":
        print(f"Task failed: {status['output'].get('message', 'Unknown error')}")
        break
    else:
        print(f"Status: {task_status} -- waiting 10s...")
        time.sleep(10)
```

### 动态肖像视频 - Curl - 中国

```bash
curl --location 'https://dashscope.aliyuncs.com/api/v1/services/aigc/image2video/video-synthesis/' \
--header 'X-DashScope-Async: enable' \
--header "Authorization: Bearer $DASHSCOPE_API_KEY" \
--header 'Content-Type: application/json' \
--data '{
    "model": "liveportrait",
    "input": {
        "image_url": "https://help-static-aliyun-doc.aliyuncs.com/file-manage-files/zh-CN/20250911/ynhjrg/p874909.png",
        "audio_url": "https://help-static-aliyun-doc.aliyuncs.com/file-manage-files/zh-CN/20251226/fwnqyq/liveportrait_boy.mp3"
    },
      "parameters": {
         "template_id": "normal",
         "eye_move_freq": 0.5,
         "video_fps":30,
         "mouth_move_strength":1,
         "paste_back": true,
         "head_move_strength":0.7
    }
  }'
```

### 视频风格转换 - Python - 中国

```python
import requests
import os

DASHSCOPE_API_KEY = os.getenv("DASHSCOPE_API_KEY")
# Replace this with your video URL
video_url = "https://help-static-aliyun-doc.aliyuncs.com/file-manage-files/zh-CN/20250704/viwndw/%E5%8E%9F%E8%A7%86%E9%A2%91.mp4"

response = requests.post(
            "https://dashscope.aliyuncs.com/api/v1/services/aigc/video-generation/video-synthesis",
            headers={
                "Authorization": f"Bearer {DASHSCOPE_API_KEY}",
                "X-DashScope-Async": "enable",
            },
            json={
            "model": "video-style-transform",
            "input": {
                "video_url": video_url
            },
            "parameters": {
                "style": 0,
                "video_fps": 15
            }
        }
        )
print(response.json())
```

### 视频角色替换 - Curl - 国际

```bash
curl --location 'https://dashscope-intl.aliyuncs.com/api/v1/services/aigc/image2video/video-synthesis' \
--header 'X-DashScope-Async: enable' \
--header "Authorization: Bearer $DASHSCOPE_API_KEY" \
--header 'Content-Type: application/json' \
--data '{
    "model": "wan2.2-animate-mix",
    "input": {
        "image_url": "https://help-static-aliyun-doc.aliyuncs.com/file-manage-files/zh-CN/20250919/bhkfor/mix_input_image.jpeg",
        "video_url": "https://help-static-aliyun-doc.aliyuncs.com/file-manage-files/zh-CN/20250919/wqefue/mix_input_video.mp4",
        "watermark": true
    },
    "parameters": {
        "mode": "wan-std"
    }
  }'
```

### 查询任务状态 - Bash - 中国

```bash
curl -X GET 'https://dashscope.aliyuncs.com/api/v1/tasks/{task_id}' \
--header "Authorization: Bearer $DASHSCOPE_API_KEY"
```

## 常见问题

Q: 视频生成任务失败了怎么办？
A: 首先检查任务失败返回的错误代码和消息，常见原因包括：输入图像不符合要求（分辨率、格式）、音频文件质量问题、提示词过长或包含不支持的内容。确保使用符合规格的输入，并参考具体模型的参数限制。

Q: 生成的视频 URL 有效期是多久？
A: 生成的视频 URL 有效期为 24 小时。建议在获取到视频 URL 后立即下载并保存到自己的存储系统中，避免链接过期无法访问。

Q: 如何提高视频生成的质量？
A: 可以尝试以下方法：1) 使用更详细的提示词，包含场景、动作、风格等细节；2) 对于图像生成视频，确保输入图像质量高、主体清晰；3) 启用 `prompt_extend` 参数让系统自动优化提示词；4) 选择更高分辨率的输出设置；5) 对于需要多镜头的场景，使用 `shot_type: "multi"` 参数。

Q: 异步任务的轮询频率有什么限制？
A: 任务查询 API 有 20 QPS（每秒查询次数）的限制。如果需要更高的查询频率，建议配置 EventBridge 事件转发，通过回调方式接收任务完成通知，而不是主动轮询。

Q: 不同区域的 API 端点有什么区别？
A: 中国区域（北京）使用 `dashscope.aliyuncs.com`，国际区域（新加坡）使用 `dashscope-intl.aliyuncs.com`，美国区域使用 `dashscope-us.aliyuncs.com`。API 密钥在所有区域通用，但某些模型可能只在特定区域可用。请根据您的业务需求和用户地理位置选择合适的区域端点。

## 计费说明

### 计费模式
百炼视频生成 API 采用多种计费模式：
- 按请求次数计费：适用于部分模型，如 wan2.7-t2v
- 按视频时长计费：适用于大多数模型，按生成视频的秒数计费
- 按 token 计费：适用于部分 Wan 系列模型

### 价格参考

| 模型/规格 | 输入价格 | 输出价格 | 其他费用 |
|-----------|---------|---------|---------|
| animate-anyone-gen2 | 0.002 元/次 | 0.002 元/次 | |
| liveportrait | 0.002 元/千tokens | 0.002 元/千tokens | |
| emo-v1 | USD 0.011469 per second | | 1:1 aspect ratio |
| emo-v1 | USD 0.022937 per second | | 3:4 aspect ratio |
| kling/kling-v3-omni-video-generation | 0.002 元/秒 | 0.002 元/秒 | |
| kling/kling-v3-video-generation | 0.002 元/秒 | 0.002 元/秒 | |
| pixverse/pixverse-c1-t2v | 0.002 元/秒 | 0.002 元/秒 | Resolution tier affects cost |
| pixverse/pixverse-v6-t2v | 0.002 元/秒 | 0.002 元/秒 | Resolution tier affects cost |
| pixverse/pixverse-v5.6-t2v | 0.0015 元/秒 | 0.0015 元/秒 | Resolution tier affects cost |
| wan2.7-t2v | 0.03 元/次 | 0.03 元/次 | |
| wanx2.1-t2v-plus | 0.04 元/次 | 0.04 元/次 | |
| wan2.6-r2v-flash | 0.002 元/秒 | 0.003 元/秒 | |
| wan2.6-r2v | 0.003 元/秒 | 0.004 元/秒 | |
| wan2.2-s2v 480P | CNY 0.5/second | CNY 0.5/second | |
| wan2.2-s2v 720P | CNY 0.9/second | CNY 0.9/second | |
| video-style-transform 720p | CNY 0.5/second | CNY 0.5/second | |
| video-style-transform 540p | CNY 0.2/second | CNY 0.2/second | |

### 免费额度
- liveportrait：每月 100 万 tokens 免费
- wan2.7-t2v：每月 100 次免费调用
- wan 系列多数模型：每月 100 万 tokens 免费
- emo-v1：200 images (China region), 1,800 seconds (China region)
- wan2.2-s2v：100 seconds

### 用量限制
- wan2.7-t2v：每秒最多 10 次请求 (10 QPS)
- animate-anyone-gen2：任务查询 API 20 QPS 限制
- liveportrait：100 QPS
- emo-v1：任务提交 QPS: 5, Concurrent tasks: 1, Task query QPS: 20
- Kling 系列：默认每秒20次请求（RPS）
- PixVerse 系列：20 RPS (requests per second)

### 计费注意事项
- 任务按完成时间计费，失败的任务通常不计费（具体取决于模型）
- 最小计费单位通常为 1 秒或 1 次请求
- 音频生成功能和更高分辨率会增加成本
- 任务 ID 有效期为 24 小时，过期后无法查询结果
- 视频 URL 有效期为 24 小时，需及时下载保存
- 对于按 token 计费的模型，输入和输出 token 都会计费