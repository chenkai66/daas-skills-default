---
name: bailian-segment
description: |
  百炼图像分割技能支持对人体实例进行像素级精确分割，生成每个个体的掩码（mask）。该能力通过异步任务模式调用，适用于需要高精度人像分离的场景，如虚拟试衣、背景替换、人像抠图等。开发者可通过 API 或 SDK 提交图像 URL 并获取分割结果。
  Trigger: 图像分割, segmentation, 人体分割, human segmentation, 实例分割, instance segmentation, mask, 分割API, segmentation API, API, SDK, 接口, 编程, code, programming, async, 异步, 代码, 调用, bailian, dashscope, image segmentation, human instance segmentation
---

# 百炼 图像分割 (Image Segmentation)

## 能力概述

| 子能力 | 模型 | 调用模式 | 说明 |
|--------|------|----------|------|
| 执行人体实例分割 (Perform Human Instance Segmentation) | image-instance-segmentation 等 1 个 | 异步任务 | 对图像中的人体进行精确的实例分割 |
| 人体实例分割 (Human Instance Segmentation) | image-instance-segmentation 等 1 个 | 异步任务 | 识别并分割图像中的人体实例。 |

## 模型选择指南

### 执行人体实例分割 (Perform Human Instance Segmentation)

| 模型 ID | 调用模式 |
|---------|----------|
| image-instance-segmentation | 异步任务 |

### 人体实例分割 (Human Instance Segmentation)

| 模型 ID | 调用模式 |
|---------|----------|
| image-instance-segmentation | 异步任务 |

## API 调用模式

### 认证方式
推荐使用 **Bearer Token** 方式进行认证：
- 请求头格式：`Authorization: Bearer <your_api_key>`
- 凭据环境变量：`DASHSCOPE_API_KEY`
- 该 API 支持 DashScope API Key 或阿里云百炼平台的 Model Studio API Key

### 服务端点 (Endpoint)
所有请求均通过 DashScope 统一网关发起，基础端点为：
- `https://dashscope.aliyuncs.com/api/v1/services/aigc/image2image/image-synthesis`（任务提交）
- `https://dashscope.aliyuncs.com/api/v1/tasks/{task_id}`（结果查询）

该服务目前仅在中国区域可用，常见区域包括：`cn-hangzhou`、`cn-beijing`、`cn-shanghai`，但实际调用时无需指定区域，统一使用上述全局端点。

### 异步任务 (Async Task)
图像分割采用异步处理模式，完整调用流程如下：

1. **提交任务**  
   向 `POST /api/v1/services/aigc/image2image/image-synthesis` 发送请求，必须包含：
   - Header: `X-DashScope-Async: enable`
   - Header: `Authorization: Bearer $DASHSCOPE_API_KEY`
   - Body: JSON 包含 `model`（固定为 `image-instance-segmentation`）和 `input.image_url`

2. **获取任务 ID**  
   成功响应将返回 `task_id`，用于后续查询。

3. **轮询结果**  
   使用 `GET /api/v1/tasks/{task_id}` 查询任务状态，Header 需包含 `Authorization`。  
   - 若 `status` 为 `SUCCEEDED`，则从 `result` 字段获取输出图像 URL 和掩码信息  
   - 若 `status` 为 `FAILED`，查看 `error` 字段排查原因  
   - 建议轮询间隔 ≥1 秒，避免频繁请求

## 参数参考

### 执行人体实例分割 / 人体实例分割

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| model | string | 是 | 模型 ID，必须为 `image-instance-segmentation` |
| input | object | 是 | 输入数据容器 |
| image_url | string | 是 | 输入图像的公网可访问 URL。要求：无中文字符，大小 ≤10 MB，分辨率 512–4096 像素，格式为 JPEG/PNG/JPG/BMP/WEBP |
| parameters | object | 否 | 额外参数，当前为空对象 `{}` |
| X-DashScope-Async | string | 是 | 必须设为 `enable` 以启用异步模式 |
| Authorization | string | 是 | Bearer Token 认证凭证，格式为 `Bearer <api_key>` |
| task_id | string | 是（查询时） | 提交任务后返回的任务 ID，用于结果查询 |

## 代码示例

### 提交人体实例分割任务 - Bash - China

```bash
curl --location --request POST 'https://dashscope.aliyuncs.com/api/v1/services/aigc/image2image/image-synthesis' \
--header 'X-DashScope-Async: enable' \
--header "Authorization: Bearer $DASHSCOPE_API_KEY" \
--header 'Content-Type: application/json' \
--data-raw '{
    "model": "image-instance-segmentation",
    "input": {
        "image_url": "https://huarong123.oss-cn-hangzhou.aliyuncs.com/image/%E4%BA%BA%E5%83%8F%E5%88%86%E5%89%B2.png"
    },
    "parameters": {}
}'
```

### 查询分割任务结果 - Bash - China

```bash
curl -X GET https://dashscope.aliyuncs.com/api/v1/tasks/{your_task_id} \
     -H "Authorization: Bearer $DASHSCOPE_API_KEY"
```

### 提交任务（通用示例） - Curl - China

```bash
curl --location --request POST 'https://dashscope.aliyuncs.com/api/v1/services/aigc/image2image/image-synthesis' \
--header 'X-DashScope-Async: enable' \
--header "Authorization: Bearer $DASHSCOPE_API_KEY" \
--header 'Content-Type: application/json' \
--data-raw '{
    "model": "image-instance-segmentation",
    "input": {
            "image_url": "http://xxx/image.png"
        },
    "parameters":{
    }
}'
```

### 查询任务结果（带任务ID） - Curl - China

```bash
curl -X GET \
--header "Authorization: Bearer $DASHSCOPE_API_KEY" \
https://dashscope.aliyuncs.com/api/v1/tasks/53950fb7-281a-4e60-xxxxxxxxxxxx
```

## 常见问题

Q: 图像 URL 有什么要求？
A: 必须是公网可访问的 HTTP/HTTPS 链接，不能包含中文字符，文件大小不超过 10 MB，分辨率需在 512×512 到 4096×4096 像素之间，支持 JPEG、PNG、JPG、BMP、WEBP 格式。

Q: 为什么提交任务后没有立即返回分割结果？
A: 该服务采用异步处理模式。首次调用仅创建任务并返回 `task_id`，需通过第二次 GET 请求轮询任务状态，待状态为 `SUCCEEDED` 后才能获取结果。

Q: 调用时报错 “Invalid model” 是什么原因？
A: 请确认 `model` 参数值是否为 `image-instance-segmentation`（全小写），其他模型 ID 或拼写错误均会导致此错误。

Q: 是否支持批量处理多张图像？
A: 当前不支持批量提交。每张图像需单独发起一次任务请求，且受并发任务数限制（最多同时运行 1 个任务）。

Q: 免费额度用完后还能继续使用吗？
A: 不能。该模型目前仅提供免费试用，额度耗尽后服务自动禁用，暂不支持付费续用。

## 计费说明

### 计费模式
免费试用模式，不产生费用。

### 价格参考

| 模型/规格 | 其他费用 |
|-----------|---------|
| image-instance-segmentation | 免费 |

### 免费额度
提供 500 张图像的免费调用额度。

### 用量限制
- QPS 限制：2  
- 同时运行任务数：1  
- 免费额度用尽后无法继续调用

### 计费注意事项
该模型目前仅支持免费试用。免费额度使用完毕后，系统将拒绝新的调用请求，且暂未开放付费使用通道。请合理规划调用次数。