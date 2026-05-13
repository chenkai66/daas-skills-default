---
name: bailian-detect
description: |
  百炼图像检测 API 提供多种图像合规性与人脸检测能力，适用于 FaceChain、LivePortrait、EMO、Wan、AnimateAnyone 等下游视频生成任务的前置校验。支持检测人脸位置、图像是否符合动画生成要求、是否满足特定模型输入规范等。开发者可通过统一 API 调用不同检测模型，实现图像预检、合规检查与适用性验证。
  Trigger: 图像检测, image detection, 人脸检测, face detection, 人体检测, human detection, 检测API, detection API, 合规检查, pre-check, 适合动画, suitability, FaceChain, LivePortrait, EMO, Wan, AnimateAnyone, SDK, API, 接口, 编程, programming, code, 代码, 调用
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [处理和编辑图像或视频内容](../../intent/bailian-process-media/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# 百炼 图像检测 (Image Detection)

## 能力概述

| 子能力 | 模型 | 调用模式 | 说明 |
|--------|------|----------|------|
| 检测人脸 (Detect Human Faces) | facechain-facedetect 等 1 个 | 同步 | 在图像中检测和定位人脸，用于 FaceChain 微调前的质量校验 |
| 检测图像合规性 (Detect Image Compliance) | liveportrait-detect, emoji-detect-v1, emo-detect-v1, wan2.2-s2v-detect 等 4 个 | 同步 | 检查图像是否满足视频生成等下游任务的要求 |
| 检查图像是否适合动画 (Check Image Suitability for Animation) | animate-anyone-detect-gen2 等 1 个 | 同步 | 验证图像是否可用于 AnimateAnyone 动画生成 |

## 模型选择指南

### 检测人脸 (Detect Human Faces)

| 模型 ID | 调用模式 |
|---------|----------|
| facechain-facedetect | 同步 |

### 检测图像合规性 (Detect Image Compliance)

| 模型 ID | 调用模式 |
|---------|----------|
| liveportrait-detect | 同步 |
| emoji-detect-v1 | 同步 |
| emo-detect-v1 | 同步 |
| wan2.2-s2v-detect | 同步 |

### 检查图像是否适合动画 (Check Image Suitability for Animation)

| 模型 ID | 调用模式 |
|---------|----------|
| animate-anyone-detect-gen2 | 同步 |

## API 调用模式

### 认证方式
使用 **Bearer Token** 方式进行身份认证，这是百炼图像检测 API 的标准认证方法。

- 请求头格式：`Authorization: Bearer <your_api_key>`
- 推荐将 API Key 存储在环境变量 `DASHSCOPE_API_KEY` 中
- 所有请求必须包含此头部，否则将返回 401 错误

### 服务端点 (Endpoint)
图像检测 API 使用多个端点，具体取决于功能：

- 人脸检测（FaceChain）：`https://dashscope.aliyuncs.com/api/v1/services/vision/facedetection/detect`
- 图像合规性检测（LivePortrait / EMO / Emoji / Wan）：`https://dashscope.aliyuncs.com/api/v1/services/aigc/image2video/face-detect`
- AnimateAnyone 动画适用性检测：`https://dashscope.aliyuncs.com/api/v1/services/aigc/image2video/aa-detect`

所有端点均支持中国区域（如 cn-hangzhou、cn-shanghai、cn-beijing），部分端点也支持国际区域。

### 同步调用模式
所有图像检测 API 均采用 **同步** 调用模式：

1. 客户端发送 POST 请求至对应端点
2. 请求体为 JSON 格式，包含 `model`、`input` 和可选 `parameters`
3. 服务端立即处理并返回完整响应（非异步任务）
4. 响应包含检测结果（如 `check_pass`、`face_bbox` 等）和用量信息（`usage.image_count`）

无需轮询或 WebSocket 连接，单次请求即可获得结果。

## 参数参考

### 检测人脸 (facechain-facedetect)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| model | string | 是 | 固定为 `"facechain-facedetect"` |
| input.images | array | 是 | 图像 URL 列表，支持 JPEG/PNG/JPG/WEBP，分辨率 256×256 至 4096×4096，单图 ≤5 MB |
| Content-Type | string | 是 | 固定为 `application/json` |
| Authorization | string | 是 | Bearer Token 格式的 API Key |

### 检测图像合规性 (liveportrait-detect / emoji-detect-v1 / emo-detect-v1 / wan2.2-s2v-detect)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| model | string | 是 | 模型 ID，如 `"liveportrait-detect"`、`"emo-detect-v1"` 等 |
| input.image_url | string | 是 | 公网可访问的图像 URL（HTTP/HTTPS），支持 JPEG/JPG/PNG/BMP/WEBP |
| parameters.ratio | string | 是（部分模型） | 检测区域宽高比，如 `"1:1"`（头像）、`"3:4"`（半身） |
| Content-Type | string | 是 | 固定为 `application/json` |
| Authorization | string | 是 | Bearer Token 格式的 API Key |

> **注意**：`wan2.2-s2v-detect` 不需要 `parameters.ratio`；`emoji-detect-v1` 和 `emo-detect-v1` 必须提供。

### 检查图像是否适合动画 (animate-anyone-detect-gen2)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| model | string | 是 | 固定为 `"animate-anyone-detect-gen2"` |
| input.image_url | string | 是 | 公网可访问的图像 URL（HTTP/HTTPS），支持常见图像格式 |
| Content-Type | string | 是 | 固定为 `application/json` |
| Authorization | string | 是 | Bearer Token 格式的 API Key |

## 代码示例

### 人脸检测（FaceChain） - Bash - all

```bash
curl --location --request POST 'https://dashscope.aliyuncs.com/api/v1/services/vision/facedetection/detect' \
--header "Authorization: Bearer ${DASHSCOPE_API_KEY}" \
--header 'Content-Type: application/json' \
--data '{
  "model": "facechain-facedetect",
  "input": {
    "images": [
      "http://finetune-swap-wulanchabu.oss-cn-wulanchabu.aliyuncs.com/zhicheng/tmp/1E1D5AFA-3C3A-4B6F-ABD6-8742CA983C42.png",
      "http://finetune-swap-wulanchabu.oss-cn-wulanchabu.aliyuncs.com/zhicheng/tmp/3.JPG",
      "http://finetune-swap-wulanchabu.oss-cn-wulanchabu.aliyuncs.com/zhicheng/tmp/F2EA3984-6EE2-44CD-928F-109B7276BCB6.png"
    ]
  },
  "parameters": {
  }
}'
```

### LivePortrait 图像合规检测 - Bash - china

```bash
curl --location 'https://dashscope.aliyuncs.com/api/v1/services/aigc/image2video/face-detect' \
--header "Authorization: Bearer $DASHSCOPE_API_KEY" \
--header 'Content-Type: application/json' \
--data-raw '{
  "model": "liveportrait-detect",
  "input": {
      "image_url":"https://help-static-aliyun-doc.aliyuncs.com/file-manage-files/zh-CN/20250911/ynhjrg/p874909.png"
  }
}'
```

### EMO 图像检测（带 ratio 参数） - Bash - china

```bash
export DASHSCOPE_API_KEY=<your-api-key>
curl --location 'https://dashscope.aliyuncs.com/api/v1/services/aigc/image2video/face-detect' \
--header "Authorization: Bearer $DASHSCOPE_API_KEY" \
--header 'Content-Type: application/json' \
--data '{
  "model": "emo-detect-v1",
  "input": {
    "image_url": "https://help-static-aliyun-doc.aliyuncs.com/file-manage-files/zh-CN/20251225/onmomb/emo.png"
  },
  "parameters": {
    "ratio": "1:1"
  }
}'
```

### AnimateAnyone 动画适用性检测 - Bash - all

```bash
curl --location --request POST 'https://dashscope.aliyuncs.com/api/v1/services/aigc/image2video/aa-detect' \
--header "Authorization: Bearer $DASHSCOPE_API_KEY" \
--header 'Content-Type: application/json' \
--data-raw '{
  "model": "animate-anyone-detect-gen2",
  "input": {
      "image_url":"https://help-static-aliyun-doc.aliyuncs.com/file-manage-files/zh-CN/20251224/pkswoc/p883941.png"
  }
}'
```

### Wan2.2-s2v 检测成功响应示例 - JSON - all

```json
{
    "output":{
        "check_pass": true,
        "humanoid": true
    },
    "usage":{
        "image_count":1
    },
    "request_id":"c56f62df-724e-9c19-96bd-xxxxxx"
}
```

### Wan2.2-s2v 检测失败响应示例 - JSON - all

```json
{
    "output":{
        "check_pass": false,
        "code": "",
        "message": ""
    },
    "usage":{
        "image_count":1
    },
    "request_id":"c56f62df-724e-9c19-96bd-xxxxxx"
}
```

## 常见问题

Q: 图像检测 API 是否支持本地文件上传？
A: 不支持直接上传本地文件。所有图像必须通过公网可访问的 HTTP/HTTPS URL 提供，建议先将图像上传至 OSS 等对象存储服务并生成公开链接。

Q: 检测失败是否会计费？
A: 大多数模型（如 emo-detect-v1、wan2.2-s2v-detect）在检测执行后即计费，即使结果为不合规；但请求因网络错误或认证失败而未到达服务端则不计费。具体以各模型的 billing_notes 为准。

Q: 如何判断图像是否通过检测？
A: 查看响应中的 `output.check_pass` 字段：`true` 表示通过，`false` 表示未通过。部分模型还会返回 `code` 和 `message` 说明失败原因。

Q: 单次请求可以检测多张图像吗？
A: 仅 `facechain-facedetect` 支持批量检测（`input.images` 为数组），其他模型（如 LivePortrait、EMO 等）每次只能检测一张图像（`input.image_url` 为单个 URL）。

Q: 图像分辨率和格式有哪些限制？
A: 不同模型要求略有差异，但通常支持 JPEG/JPG/PNG/BMP/WEBP 格式，文件大小 ≤10 MB，分辨率在 400×400 至 7000×7000 像素之间，且长边 ≤4096 像素（FaceChain 要求 ≤4096×4096）。

## 计费说明

### 计费模式
按实际调用次数计费（per-request），以 `usage.image_count` 为计费单位。每次成功发起的检测请求（无论结果是否通过）均会计费。

### 价格参考

| 模型/规格 | 输入价格 |
|-----------|---------|
| facechain-facedetect | 免费 |
| liveportrait-detect | 0.002 元/千次请求 |
| emoji-detect-v1 | 0.002 元/次 |
| emo-detect-v1 | 0.002 元/次 |
| wan2.2-s2v-detect | CNY 0.004/image 或 $0.000574/image |
| animate-anyone-detect-gen2 | 0.002 元/次 |

### 免费额度
- facechain-facedetect：目前有限时免费
- liveportrait-detect：每月 1000 次免费请求
- emoji-detect-v1：每月 100 次免费检测
- wan2.2-s2v-detect：200 张免费图像
- animate-anyone-detect-gen2：无免费额度

### 用量限制
- facechain-facedetect：单账户 QPS ≤5
- liveportrait-detect：QPS ≤100
- emoji-detect-v1：QPS ≤10
- emo-detect-v1：QPS ≤100
- wan2.2-s2v-detect：任务提交 RPS ≤5（同步 API 并发无限制）
- animate-anyone-detect-gen2：QPS ≤10

### 计费注意事项
- 非合规图像仍会计费，因检测已执行
- 请求失败（如网络超时、认证错误）不计费
- wan2.2-s2v-detect 按成功请求计费，失败请求不计费
- billing_notes 明确说明：“非合规图像仍会收费”