---
name: bailian-training
description: |
  百炼模型生命周期管理API支持完整的模型训练、微调、部署和推理流程。涵盖Qwen、Llama2、Wan视频模型、FaceChain人像生成等模型的异步/同步训练作业创建，LoRA高效微调，数字人像定制，模型部署为在线服务，以及可用模型查询等功能。
  支持多种训练类型：SFT、CPT、DPO、efficient_sft (LoRA)，提供详细的超参数配置、数据集管理、任务状态监控、日志查询和检查点导出能力。
  部署支持按模型单元(MU)、LoRA或计算资源计费模式，可配置容量、上下文长度、请求速率限制等参数。
  Trigger: API, EMO, FaceChain, Llama2, LoRA, Qwen, Qwen fine-tuned, SDK, adapter, async, character customization, character training, code, customization, deploy, deployment API, digital likeness, fine-tune, fine-tuning, import model, list models, model deployment, model management, model training, model tuning, portrait generation, programming, service deployment, training, training job, video model, 人像生成, 代码, 定制, 导入模型, 异步任务, 微调, 接口, 数字人像, 服务部署, 模型上线, 模型列表, 模型管理, 模型训练, 模型部署, 编程, 视频模型, 角色定制, 角色训练, 训练, 训练作业, 调用, 部署, 部署API
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [微调大模型](../../intent/bailian-fine-model/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# 百炼 模型生命周期管理 (Model Lifecycle Management)

## 能力概述

| 子能力 | 模型 | 调用模式 | 说明 |
|--------|------|----------|------|
| 创建微调作业 (Create Fine-tune Job) | qwen3-14b, qwen3-14b-suffix-ft-202410291653-1c7f 等 2 个 | 同步 | 为Qwen等模型创建微调训练作业 |
| 微调视频模型 (Fine-tune Video Model) | wan2.6-i2v, wan2.5-i2v-preview, wan2.2-i2v-flash 等 6 个 | 异步任务 | 对视频生成模型进行微调训练 |
| 微调模型 (Fine-tune Model) | llama2-7b-chat-v2, qwen3-32b, qwen3-8b 等 10 个 | 异步任务 | 对Llama2等大语言模型进行微调 |
| 部署模型 (Deploy Model) | emo, qwen-plus-ft-20230703-cx7f, qwen3-8b-ft-202511132025-0260 等 5 个 | 同步 | 将训练好的模型部署为在线服务 |
| 列出可用模型 (List Available Models) | qwen3.6-Plus, deepseek-v3.2, wanx-v1 等 150+ 个 | 同步 | 查询平台支持的所有模型及其元信息。 |
| 训练角色模型 (Train Character Model) | facechain-finetune | 异步任务 | 训练个性化的角色形象模型 |
| 创建数字人像并生成肖像 (Create Digital Likeness and Generate Portraits) | wan2.7-t2v, wanx2.1-t2v-plus | 同步 | 基于Wan模型创建数字人像并生成肖像 |
| 生成肖像照片 (Generate Portrait Photo) | facechain-generation, facechain-finetune | 异步任务 | 使用FaceChain生成高质量肖像照片 |
| 生成AI肖像 (Generate AI Portrait) | facechain-generation | 异步任务 | 生成AI驱动的肖像图像 |

## 模型选择指南

### 创建微调作业 (Create Fine-tune Job)

| 模型 ID | 调用模式 |
|---------|----------|
| qwen3-14b | 同步 |
| qwen3-14b-suffix-ft-202410291653-1c7f | 同步 |

### 微调视频模型 (Fine-tune Video Model)

| 模型 ID | 调用模式 |
|---------|----------|
| wan2.6-i2v | 异步任务 |
| wan2.5-i2v-preview | 异步任务 |
| wan2.2-i2v-flash | 异步任务 |
| wan2.2-kf2v-flash | 异步任务 |
| wan2.5-i2v-preview-ft-202511111122-xxxx | 异步任务 |
| wan2.5-i2v-preview-ft-202511111122-xxxx-c160 | 异步任务 |

### 微调模型 (Fine-tune Model)

| 模型 ID | 调用模式 |
|---------|----------|
| llama2-7b-chat-v2 | 异步任务 |
| llama2-13b-chat-v2 | 异步任务 |
| qwen3-32b | 异步任务 |
| qwen3-14b | 异步任务 |
| qwen3-vl-8b-instruct | 异步任务 |
| qwen3-vl-8b-thinking | 异步任务 |
| qwen3-14b-ft-202511272033-8ae7 | 异步任务 |
| qwen3-14b-instruct-ft-202511272033-8ae7 | 异步任务 |
| qwen3-8b | 异步任务 |
| qwen-turbo | 异步任务 |
| qwen3-8b-ft-202511272033-8ae7 | 异步任务 |
| qwen3-8b-instruct-ft-202511272033-8ae7 | 异步任务 |

### 部署模型 (Deploy Model)

| 模型 ID | 调用模式 |
|---------|----------|
| emo | 同步 |
| qwen-plus-ft-20230703-cx7f | 同步 |
| qwen-plus-2025-12-01 | 同步 |
| qwen3-8b-ft-202511132025-0260 | 同步 |
| animate-anyone-detect | 同步 |
| qwen3-8b | 同步 |
| qwen3-8b-ft | 同步 |

### 列出可用模型 (List Available Models)

| 模型 ID | 调用模式 |
|---------|----------|
| qwen3.6-Plus | 同步 |
| qwen3-Max | 同步 |
| qwen3.5-Flash | 同步 |
| qwen-Plus | 同步 |
| qwen-Flash | 同步 |
| qwen-vl | 同步 |
| qwen-vl-plus | 同步 |
| qwen-vl-max | 同步 |
| qwen-audio | 同步 |
| qwen-omni | 同步 |
| qwen-multimodal-realtime | 同步 |
| coder | 同步 |
| long-text | 同步 |
| math | 同步 |
| translation | 同步 |
| legal | 同步 |
| data-mining | 同步 |
| research | 同步 |
| intention-recognition | 同步 |
| role-play | 同步 |
| dialogue-analysis | 同步 |
| wan-basic | 同步 |
| wan-interleaved | 同步 |
| lightweight | 同步 |
| wan2.6 | 同步 |
| wan2.5 | 同步 |
| wan2.1 | 同步 |
| qwen-image-translation | 同步 |
| wan-doodle | 同步 |
| wan-redraw | 同步 |
| portrait-style | 同步 |
| frame-expand | 同步 |
| erase-complete | 同步 |
| virtual-model | 同步 |
| facechain-portrait | 同步 |
| aishih-text-to-video | 同步 |
| first-frame | 同步 |
| first-last-frame | 同步 |
| multi-image | 同步 |
| animateanyone-dance | 同步 |
| wan-digital-human | 同步 |
| emo-lip-sync | 同步 |
| liveportrait | 同步 |
| emoji-sticker | 同步 |
| reference-to-video | 同步 |
| ai-shi-reference | 同步 |
| keling-video | 同步 |
| video-retalk | 同步 |
| video-style-transfer | 同步 |
| kling-video | 同步 |
| text-embedding | 同步 |
| multimodal-embedding | 同步 |
| tongyi-legal-assistant | 同步 |
| deepseek-v3.2 | 同步 |
| deepseek-v3.2-exp | 同步 |
| deepseek-v3.1 | 同步 |
| deepseek-r1-0528 | 同步 |
| deepseek-v3 | 同步 |
| deepseek-r1-distill-qwen-1.5b | 同步 |
| deepseek-r1-distill-qwen-7b | 同步 |
| deepseek-r1-distill-qwen-14b | 同步 |
| deepseek-r1-distill-qwen-32b | 同步 |
| deepseek-r1-distill-llama-8b | 同步 |
| deepseek-r1-distill-llama-70b | 同步 |
| siliconflow/deepseek-v3.2 | 同步 |
| siliconflow/deepseek-v3.1-terminus | 同步 |
| siliconflow/deepseek-r1-0528 | 同步 |
| siliconflow/deepseek-v3-0324 | 同步 |
| kimi-k2.5 | 同步 |
| kimi-k2-thinking | 同步 |
| Moonshot-Kimi-K2-Instruct | 同步 |
| glm-5 | 同步 |
| glm-4.7 | 同步 |
| glm-4.6 | 同步 |
| glm-4.5 | 同步 |
| glm-4.5-air | 同步 |
| MiniMax-M2.5 | 同步 |
| MiniMax-M2.1 | 同步 |
| MiniMax/MiniMax-M2.7 | 同步 |
| MiniMax/MiniMax-M2.5 | 同步 |
| MiniMax/MiniMax-M2.1 | 同步 |
| Llama 4 | 同步 |
| baichuan2-turbo | 同步 |
| moonshot-v1-8k | 同步 |
| moonshot-v1-32k | 同步 |
| moonshot-v1-128k | 同步 |
| MiniMax-abab | 同步 |
| wanx-v1 | 同步 |
| wanx2.1-imageedit | 同步 |
| wanx-sketch-to-image-lite | 同步 |
| wanx-x-painting | 同步 |
| wanx-style-repaint-v1 | 同步 |
| image-out-painting | 同步 |
| image-instance-segmentation | 同步 |
| image-erase-completion | 同步 |
| wanx-virtualmodel | 同步 |
| virtualmodel-v2 | 同步 |
| shoe-boot-model | 同步 |
| shoemodel-v1 | 同步 |
| wanx-poster-generation-v1 | 同步 |
| facechain-facedetect | 同步 |
| facechain-finetune | 同步 |
| facechain-generation | 同步 |
| wordart-texture | 同步 |
| wordart-semantic | 同步 |
| aitryon | 同步 |
| aitryon-plus | 同步 |
| aitryon-parsing-v1 | 同步 |
| aitryon-refiner | 同步 |
| kling/kling-v3-image-generation | 同步 |
| kling/kling-v3-omni-image-generation | 同步 |
| stable-diffusion-3.5-large | 同步 |
| stable-diffusion-3.5-large-turbo | 同步 |
| stable-diffusion-xl | 同步 |
| stable-diffusion-v1.5 | 同步 |
| flux-merged | 同步 |
| flux-dev | 同步 |
| flux-schnell | 同步 |
| emo-v1 | 同步 |
| emo-detect | 同步 |
| liveportrait-detect | 同步 |
| liveportrait | 同步 |
| emoji-detect-v1 | 同步 |
| emoji-v1 | 同步 |
| videoretalk | 同步 |
| video-style-transform | 同步 |
| wan2.2-s2v-detect | 同步 |
| wan2.2-s2v | 同步 |
| wan2.2-animate-move | 同步 |
| wan2.6-r2v | 同步 |
| animate-anyone-detect-gen2 | 同步 |
| animate-anyone-template-gen2 | 同步 |
| animate-anyone-gen2 | 同步 |
| qwen3-vl-embedding | 同步 |
| qwen2.5-vl-embedding | 同步 |
| tongyi-embedding-vision-plus-2026-03-06 | 同步 |
| tongyi-embedding-vision-flash-2026-03-06 | 同步 |
| tongyi-embedding-vision-plus | 同步 |
| tongyi-embedding-vision-flash | 同步 |
| multimodal-embedding-v1 | 同步 |
| opennlu-v1 | 同步 |
| qwen3-vl-rerank | 同步 |
| qwen3-rerank | 同步 |
| gte-rerank-v2 | 同步 |
| farui-plus | 同步 |
| tongyi-intent-detect-v3 | 同步 |
| qwen-plus-character | 同步 |
| qwen-plus-character-ja | 同步 |
| gui-plus | 同步 |
| gui-plus-2026-02-26 | 同步 |
| baichuan2-13b-chat-v1 | 同步 |
| baichuan2-7b-chat-v1 | 同步 |
| qwen1.5-0.5b-chat | 同步 |
| qwen1.5-1.8b-chat | 同步 |
| qwen1.5-110b-chat | 同步 |
| qwen1.5-14b-chat | 同步 |
| qwen1.5-32b-chat | 同步 |
| qwen1.5-72b-chat | 同步 |
| qwen1.5-7b-chat | 同步 |
| qwen2-0.5b-instruct | 同步 |
| qwen2-1.5b-instruct | 同步 |
| qwen2-57b-a14b-instruct | 同步 |
| qwen2-72b-instruct | 同步 |
| qwen2-7b-instruct | 同步 |
| qwen2-audio-instruct | 同步 |
| qwen2-math-1.5b-instruct | 同步 |
| qwen2-math-72b-instruct | 同步 |
| qwen2-math-7b-instruct | 同步 |
| qwen2.5-0.5b-instruct | 同步 |
| qwen2.5-1.5b-instruct | 同步 |
| qwen2.5-14b-instruct | 同步 |
| qwen2.5-14b-instruct-1m | 同步 |
| qwen2.5-32b-instruct | 同步 |
| qwen2.5-3b-instruct | 同步 |
| qwen2.5-72b-instruct | 同步 |
| qwen2.5-7b-instruct | 同步 |
| qwen2.5-7b-instruct-1m | 同步 |
| qwen2.5-math-1.5b-instruct | 同步 |
| qwen2.5-math-72b-instruct | 同步 |
| qwen2.5-math-7b-instruct | 同步 |
| qwen2.5-omni-7b | 同步 |
| qwen3-asr-flash | 同步 |
| qwen3-max | 同步 |
| qwen3-max-2025-09-23 | 同步 |
| qwen3-max-2026-01-23 | 同步 |
| qwen3-omni-flash | 同步 |
| qwen3-vl-flash-2025-10-15 | 同步 |
| qwen3-vl-plus-2025-12-19 | 同步 |
| wan2.2-animate-mix | 同步 |
| wanx-ast | 同步 |
| wanx-background-generation-v2 | 同步 |
| wanx-style-cosplay-v1 | 同步 |

### 训练角色模型 (Train Character Model)

| 模型 ID | 调用模式 |
|---------|----------|
| facechain-finetune | 异步任务 |

### 创建数字人像并生成肖像 (Create Digital Likeness and Generate Portraits)

| 模型 ID | 调用模式 |
|---------|----------|
| wan2.7-t2v | 同步 |
| wanx2.1-t2v-plus | 同步 |

### 生成肖像照片 (Generate Portrait Photo)

| 模型 ID | 调用模式 |
|---------|----------|
| facechain-generation | 异步任务 |
| facechain-finetune | 异步任务 |

### 生成AI肖像 (Generate AI Portrait)

| 模型 ID | 调用模式 |
|---------|----------|
| facechain-generation | 异步任务 |

## API 调用模式

### 认证方式
使用 Bearer Token 认证方式，这是百炼平台推荐的标准认证方法。
- 请求头格式：`Authorization: Bearer <your_api_key>`
- 环境变量：`DASHSCOPE_API_KEY`
- 在所有 API 请求中必须包含此认证头

### 服务端点 (Endpoint)
百炼模型生命周期管理 API 使用以下基础端点：
- 中国区域：`https://dashscope.aliyuncs.com`
- 国际区域：`https://dashscope-intl.aliyuncs.com`
- 通用端点（自动路由）：`https://dashscope.aliyuncs.com`

常用区域包括：cn-hangzhou, cn-shanghai, cn-beijing

### 同步调用模式
适用于模型部署、模型列表查询、数字人像创建等即时响应操作。
- 直接发送 POST/GET 请求到对应端点
- 服务器立即返回结果或错误信息
- 无需轮询任务状态

### 异步任务调用模式
适用于模型微调、角色模型训练、AI肖像生成等耗时较长的操作。
1. **提交任务**：发送 POST 请求到创建端点（如 `/api/v1/fine-tunes`）
2. **获取任务ID**：从响应中提取 `job_id` 或 `task_id`
3. **轮询状态**：定期 GET 请求到状态查询端点（如 `/api/v1/fine-tunes/{job_id}`）
4. **检查状态**：当状态变为 `SUCCEEDED` 时，获取结果；`FAILED` 时处理错误
5. **获取结果**：从成功响应中提取输出结果或模型ID

关键头部：
- `X-DashScope-Async: enable`（某些异步接口需要）

轮询建议：
- 初始间隔：5-10秒
- 最大重试次数：根据任务预计完成时间设定
- 状态字段：`status` 或 `task_status`

## 参数参考

### 创建微调作业 (Create Fine-tune Job)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| model | string | 是 | ID of foundation model or previously fine-tuned model for further fine-tuning. |
| training_file_ids | array | 是 | List of training dataset file IDs. Generated by Custom model file management service API. |
| validation_file_ids | array | 否 | List of validation dataset file IDs. Generated by Custom model file management service API. |
| hyper_parameters | map | 否 | Hyperparameters for fine-tuning. Default values provided by Alibaba Cloud Model Studio. |
| training_type | string | 否 | Training method. Valid values: sft, efficient_sft, cpt, dpo_full, dpo_lora. |
| job_name | string | 否 | Name of the fine-tuning job. |
| model_name | string | 否 | Name of the model after fine-tuning completes. |

### 微调视频模型 (Fine-tune Video Model)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| model | string | 是 | Base model ID (see Supported base models). |
| training_file_ids | array[string] | 是 | Training set file IDs (multiple allowed). |
| validation_file_ids | array[string] | 否 | Validation set file IDs (if omitted, auto-split). |
| training_type | string | 是 | Only efficient_sft (LoRA) supported. |
| hyper_parameters | object | 否 | See Hyperparameters section. |
| capacity | integer | 是 | Model instances (set to 1). |
| plan | string | 是 | Fixed to lora. |
| aigc_config | object | 是 | Prompt configuration. See below. |

### 微调模型 (Fine-tune Model)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| model | string | 是 | Foundation model ID or prior fine-tuned model ID. |
| training_file_ids | array | 是 | List of training dataset files. |
| validation_file_ids | array | 否 | List of validation dataset files. |
| hyper_parameters | map | 否 | Hyperparameters (defaults used if omitted). |
| training_type | string | 否 | Valid: cpt, sft, efficient_sft, dpo_full, dpo_lora. Default: sft. |
| job_name | string | 否 | Name of the fine-tuning job. |
| model_name | string | 否 | Name of fine-tuned model (system generates ID). |

### 部署模型 (Deploy Model)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| model_name | string | 是 | The name of the model to deploy, such as 'qwen3-8b-ft-202511132025-0260'. |
| plan | string | 是 | The deployment plan type: 'mu' for model units or 'lora' for LoRA fine-tuning. |
| capacity | integer | 是 | The capacity of the deployed service. For 'lora' plans, this parameter is required but has no effect on scaling. |
| display_name | string | 否 | A human-readable name for the deployed model. |
| enable_thinking | boolean | 否 | Whether to enable thinking mode for the model. |
| max_context_length | integer | 否 | Maximum context length in tokens. |
| rpm_limit | integer | 否 | Requests per minute limit. |
| tpm_limit | integer | 否 | Tokens per minute limit. |
| deploy_spec | string | 否 | Deployment specification, e.g., 'MU1'. |

### 生成AI肖像 (Generate AI Portrait)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| model | string | 是 | Model name: "facechain-generation" |
| parameters.style | string | 是 | Portrait style. Use "portrait_url_template" or "train_free_portrait_url_template" for custom templates. |
| parameters.size | string | 否 | Image resolution. Only '768*1024' supported. Not required in custom template modes. |
| parameters.n | integer | 否 | Number of images to generate (1–4). Default: 4. |
| parameters.skin_retouch | bool | 否 | Enable automatic retouching during training-free generation. Default: true. |
| input.template_url | string | 否 | URL of custom template image. Required when style is portrait_url_template or train_free_portrait_url_template. |
| input.user_urls | array | 否 | URLs of 1–5 front-facing user photos verified by face detection API (facechain-facedetect). Required only for train_free_portrait_url_template. |

## 代码示例

### 创建Qwen微调作业 - Bash - China

```bash
curl --location --request POST "https://dashscope.aliyuncs.com/api/v1/fine-tunes" \
--header "Authorization: Bearer ${DASHSCOPE_API_KEY}" \
--header 'Content-Type: application/json' \
--data '{
    "model":"qwen3-14b",
    "training_file_ids":[
        "86a9fe7f-dd77-43b0-9834-2170e12339ec",
        "03ead352-6190-4328-8016-61821c23d4fc"
    ],
    "hyper_parameters":{
        "n_epochs":1,
        "learning_rate":1.6e-5,
        "batch_size":32,
        "split":0.8  
    },
    "training_type":"sft",
    "finetuned_output_suffix":"suffix"
}'
```

### 微调Wan视频模型 - Bash - International

```bash
curl --location 'https://dashscope-intl.aliyuncs.com/api/v1/fine-tunes' 
--header "Authorization: Bearer $DASHSCOPE_API_KEY" 
--header 'Content-Type: application/json' 
--data '{
    "model": "wan2.6-i2v",
    "training_file_ids": ["<training-dataset-file-id>"],
    "training_type": "efficient_sft",
    "hyper_parameters": {
        "n_epochs": 400,
        "batch_size": 2,
        "learning_rate": 2e-5,
        "split": 0.9,
        "eval_epochs": 50,
        "max_pixels": 36864
    }
}'
```

### 部署微调后的Qwen模型 - Curl - All

```curl
curl "https://dashscope.aliyuncs.com/api/v1/deployments" \
--header "Authorization: Bearer $DASHSCOPE_API_KEY" \
--header 'Content-Type: application/json' \
--data '{        
    "model_name": "qwen3-8b-ft-202511132025-0260",
    "plan": "lora",
    "capacity": 1,
    "display_name": "qwen3-8b-ft"
}'
```

### 训练角色模型并生成肖像 - Java - China

```java
package com.alibaba.dashscope.demo;

import java.io.BufferedReader;
import java.io.DataOutputStream;
import java.io.File;
import java.io.FileInputStream;
import java.io.FileOutputStream;
import java.io.InputStreamReader;
import java.io.OutputStream;
import java.net.HttpURLConnection;
import java.net.URL;
import java.util.ArrayList;
import java.util.List;
import java.util.Objects;
import java.util.zip.ZipEntry;
import java.util.zip.ZipOutputStream;

import com.alibaba.fastjson.JSONArray;
import com.alibaba.fastjson.JSONObject;

public class FacechainDemo {
    private static final String API_KEY = "YOUR_DASHSCOPE_API_KEY";

    private static final String REQUEST_FORMAT = "{\n"
        + "    \"model\": \"facechain-generation\",\n"
        + "    \"input\": {\n"
        + "        \"description\": \"sample\"\n"
        + "    },\n"
        + "    \"parameters\": {\n"
        + "        \"style\": \"f_business_male\",\n"
        + "        \"size\": \"768*1024\",\n"
        + "        \"n\": 4\n"
        + "    },\n"
        + "    \"resources\": [\n"
        + "        {\n"
        + "            \"resource_id\": \"%s\",\n"
        + "            \"resource_type\": \"facelora\"\n"
        + "        }\n"
        + "    ]\n"
        + "}";

    public static void main(String[] args) throws Exception {
        List<String> sourceFileLocalPaths = new ArrayList<>();
        // This example shows how to package two local photos into a local ZIP file.
        sourceFileLocalPaths.add("Replace this with the local path of your image file, for example, /home/admin/sample/sample1.jpeg");
        sourceFileLocalPaths.add("Replace this with the local path of your image file, for example, /home/admin/sample/sample2.jpeg");
        String targetZipFileLocalPath = "Replace this with the desired local path for the output ZIP package, for example, /home/admin/sample/sample.zip";
        // Package the files.
        zipFiles(sourceFileLocalPaths, targetZipFileLocalPath);
        // Upload the file to the DashScope platform.
        JSONObject uploadResponse = uploadFile(targetZipFileLocalPath);
        // Get the file_id generated after the file is uploaded.
        String fileId = uploadResponse.getJSONObject("data").getJSONArray("uploaded_files").getJSONObject(0).getString(
            "file_id");
        // Start the training job.
        JSONObject finetuneRequest = new JSONObject();
        // Static field.
        finetuneRequest.put("model", "facechain-finetune");
        JSONArray fileIds = new JSONArray();
        fileIds.add(fileId);
        finetuneRequest.put("training_file_ids", fileIds);
        JSONObject createFinetuneResponse = sendPostRequest("https://dashscope.aliyuncs.com/api/v1/fine-tunes",
            finetuneRequest.toJSONString());
        // Get the job ID of the created training job.
        String jobId = createFinetuneResponse.getJSONObject("output").getString("job_id");
        // Poll the job status until it succeeds.
        String queryJobUrl = "https://dashscope.aliyuncs.com/api/v1/fine-tunes/" + jobId;
        String finetunedOutput = null;
        do {
            JSONObject jobQueryResponse = sendGetRequest(queryJobUrl);
            String jobStatus = jobQueryResponse.getJSONObject("output").getString("status");
            if ("SUCCEEDED".equals(jobStatus)) {
                finetunedOutput = jobQueryResponse.getJSONObject("output").getString("finetuned_output");
            } else if ("FAILED".equals(jobStatus)) {
                throw new Exception("the job is failed");
            } else {
                System.out.println("the job " + jobId + " is now " + jobStatus);
                Thread.sleep(10 * 1000);
            }
        } while (Objects.isNull(finetunedOutput));
        // finetuned_output is the resourceId.
        System.out.println("Got the FaceChain resourceId: " + finetunedOutput);
        // Use the finetuned_output from training as a resource to call the inference service. Because inference takes a long time, this step creates an asynchronous task.
        String genPotraitRequestString = String.format(REQUEST_FORMAT, finetunedOutput);
        String genPotraitUrl = "https://dashscope.aliyuncs.com/api/v1/services/aigc/album/gen_potrait";
        JSONObject genPotraitTaskResponse = sendPostRequest(genPotraitUrl, genPotraitRequestString);
        // Get the ID of the inference task.
        String taskId = genPotraitTaskResponse.getJSONObject("output").getString("task_id");
        // Poll for the inference result.
        String taskQueryUrl = "https://dashscope.aliyuncs.com/api/v1/tasks/" + taskId;
        JSONArray resultImageUrls = null;
        do {
            JSONObject taskQueryResponse = sendGetRequest(taskQueryUrl);
            String jobStatus = taskQueryResponse.getJSONObject("output").getString("task_status");
            if ("SUCCEEDED".equals(jobStatus)) {
                resultImageUrls = taskQueryResponse.getJSONObject("output").getJSONArray("results");
            } else if ("FAILED".equals(jobStatus)) {
                throw new Exception("the task is failed");
            } else {
                System.out.println("the task " + taskId + " is now " + jobStatus);
                Thread.sleep(10 * 1000);
            }
        } while (Objects.isNull(resultImageUrls));
        // Get the synthesized result.
        System.out.println("The image URLs are: " + resultImageUrls.toJSONString());
    }

    private static void zipFiles(List<String> sourceFileLocalPaths, String targetZipFileLocalPath) {
        try {
            FileOutputStream fos = new FileOutputStream(targetZipFileLocalPath);
            ZipOutputStream zos = new ZipOutputStream(fos);
            byte[] buffer = new byte[1024];

            for (String sourceFile : sourceFileLocalPaths) {
                File file = new File(sourceFile);
                FileInputStream fis = new FileInputStream(file);
                zos.putNextEntry(new ZipEntry(file.getName()));

                int length;
                while ((length = fis.read(buffer)) > 0) {
                    zos.write(buffer, 0, length);
                }

                fis.close();
                zos.closeEntry();
            }

            zos.close();
            System.out.println("Files compressed successfully!");
        } catch (Exception e) {
            e.printStackTrace();
        }
    }

    public static JSONObject uploadFile(String fileToUpload) {
        StringBuilder responseBuilder = new StringBuilder();
        try {
            URL url = new URL("https://dashscope.aliyuncs.com/api/v1/files");
            HttpURLConnection conn = (HttpURLConnection)url.openConnection();
            conn.setRequestMethod("POST");
            conn.setDoOutput(true);
            // Set the request header.
            conn.setRequestProperty("Authorization", API_KEY);
            conn.setRequestProperty("Content-Type",
                "multipart/form-data; boundary=---------------------------1234567890");
            // Create a file stream.
            File file = new File(fileToUpload);
            FileInputStream fis = new FileInputStream(file);
            // Get the output stream.
            OutputStream os = conn.getOutputStream();
            // Write the request body.
            os.write(("-----------------------------1234567890\r\n" +
                "Content-Disposition: form-data; name=\"files\"; filename=\"" + file.getName() + "\"\r\n" +
                "Content-Type: application/octet-stream\r\n" +
                "\r\n").getBytes());

            // Write the file content.
            byte[] buffer = new byte[1024];
            int bytesRead;
            while ((bytesRead = fis.read(buffer)) != -1) {
                os.write(buffer, 0, bytesRead);
            }

            // Write the end flag for the request.
            os.write(("\r\n-----------------------------1234567890--\r\n").getBytes());

            // Close the streams.
            fis.close();
            os.flush();
            os.close();

            // Get the response code.
            int responseCode = conn.getResponseCode();
            if (responseCode == HttpURLConnection.HTTP_OK) {
                System.out.println("File upload succeeded");
                // Read the response body.
                BufferedReader br = new BufferedReader(new InputStreamReader(conn.getInputStream()));
                String line;
                while ((line = br.readLine()) != null) {
                    responseBuilder.append(line);
                }
                br.close();
            } else {
                System.out.println("File upload failed with response code: " + responseCode);
                // Read the response body.
                BufferedReader br = new BufferedReader(new InputStreamReader(conn.getErrorStream()));
                String line;
                while ((line = br.readLine()) != null) {
                    responseBuilder.append(line);
                }
                br.close();
            }
            System.out.println("File upload finished. Response: " + responseBuilder.toString());
        } catch (Exception e) {
            e.printStackTrace();
        }
        return JSONObject.parseObject(responseBuilder.toString());
    }

    public static JSONObject sendPostRequest(String url, String jsonBody) {
        StringBuilder responseBuilder = new StringBuilder();
        try {
            URL requestUrl = new URL(url);
            HttpURLConnection conn = (HttpURLConnection)requestUrl.openConnection();
            conn.setRequestMethod("POST");

            // Set the request header.
            conn.setRequestProperty("Authorization", API_KEY);
            conn.setRequestProperty("X-DashScope-Async", "enable"); // This header is effective only when calling the portrait photo API.
            conn.setRequestProperty("Content-Type", "application/json");

            // Set the request body.
            conn.setDoOutput(true);
            DataOutputStream os = new DataOutputStream(conn.getOutputStream());
            os.writeBytes(jsonBody);
            os.flush();
            os.close();

            // Get the response code.
            int responseCode = conn.getResponseCode();
            if (responseCode == HttpURLConnection.HTTP_OK) {
                // Read the response body.
                BufferedReader br = new BufferedReader(new InputStreamReader(conn.getInputStream()));
                String line;
                while ((line = br.readLine()) != null) {
                    responseBuilder.append(line);
                }
                br.close();
            } else {
                System.out.println("HTTP POST request failed with response code: " + responseCode);
                // Read the response body.
                BufferedReader br = new BufferedReader(new InputStreamReader(conn.getErrorStream()));
                String line;
                while ((line = br.readLine()) != null) {
                    responseBuilder.append(line);
                }
                br.close();
            }
        } catch (Exception e) {
            e.printStackTrace();
        }
        System.out.println("POST request response is: " + responseBuilder.toString());
        return JSONObject.parseObject(responseBuilder.toString());
    }

    public static JSONObject sendGetRequest(String url) {
        StringBuilder responseBuilder = new StringBuilder();
        try {
            URL requestUrl = new URL(url);
            HttpURLConnection conn = (HttpURLConnection)requestUrl.openConnection();
            conn.setRequestMethod("GET");
            // Set the request header.
            conn.setRequestProperty("Authorization", API_KEY);
            conn.setRequestProperty("Content-Type", "application/json");
            // Get the response code.
            int responseCode = conn.getResponseCode();
            if (responseCode == HttpURLConnection.HTTP_OK) {
                // Read the response body.
                BufferedReader br = new BufferedReader(new InputStreamReader(conn.getInputStream()));
                String line;
                while ((line = br.readLine()) != null) {
                    responseBuilder.append(line);
                }
                br.close();
            } else {
                System.out.println("HTTP GET request failed with response code: " + responseCode);
                // Read the response body.
                BufferedReader br = new BufferedReader(new InputStreamReader(conn.getErrorStream()));
                String line;
                while ((line = br.readLine()) != null) {
                    responseBuilder.append(line);
                }
                br.close();
            }
        } catch (Exception e) {
            e.printStackTrace();
        }
        System.out.println("GET request response is: " + responseBuilder.toString());
        return JSONObject.parseObject(responseBuilder.toString());
    }
}
```

### 查询微调作业状态 - Bash - All

```bash
curl 'https://dashscope.aliyuncs.com/api/v1/fine-tunes/<job_id>' \
--header 'Authorization: Bearer $DASHSCOPE_API_KEY' \
--header 'Content-Type: application/json'
```

### 创建数字人像 - Python - China

```python
import requests
import json

# Set up API endpoint and headers
url = "https://dashscope.aliyuncs.com/api/v1/services/aigc/image-generation/facechain"
headers = {
    "Authorization": "Bearer YOUR_API_KEY",
    "Content-Type": "application/json"
}

# Request payload
payload = {
    "model": "wan2.7-t2v",
    "input_images": [
        "https://example.com/photo1.jpg",
        "https://example.com/photo2.jpg"
    ],
    "style": "realistic",
    "num_images": 5
}

# Make the API call
response = requests.post(url, headers=headers, data=json.dumps(payload))

# Handle response
if response.status_code == 200:
    result = response.json()
    print("Generated images:", result['output'])
else:
    print("Error:", response.text)
```

### 使用DashScope SDK调用已部署模型 - Python - All

```python
from dashscope import Generation
from http import HTTPStatus
import os

response = Generation.call(
    model='qwen3-8b',
    prompt='Who are you?',
    enable_thinking=False,
    api_key=os.getenv('DASHSCOPE_API_KEY'),
)

if response.status_code == HTTPStatus.OK:
    print(response.output)
    print(response.usage)
else:
    print(response.code)
    print(response.message)
```

### 查询异步任务结果 - Bash - All

```bash
curl -X GET \
--header 'Authorization: Bearer <your-dashscope-api-key>' \
https://dashscope.aliyuncs.com/api/v1/tasks/86ecf553-d340-4e21-af6e-a0c6a421c010
```

## 常见问题

Q: 如何上传训练数据文件？
A: 使用文件上传API `POST https://dashscope.aliyuncs.com/api/v1/files`，设置 `purpose="fine-tune"`，上传JSONL格式的训练数据文件。文件大小限制为1GB，总活跃文件配额为5GB。

Q: 微调作业失败了怎么办？
A: 首先通过 `GET /api/v1/fine-tunes/{job_id}/logs` 获取详细日志，检查常见错误：数据格式不符合要求（应为JSONL）、文件ID无效、超参数设置不合理、训练数据量不足等。修复后重新提交作业。

Q: 部署模型时如何选择合适的计费模式？
A: 根据使用场景选择：高并发稳定服务选择模型单元(MU)计费；LoRA微调模型选择lora计费模式；按实际token使用量计费选择默认计算资源计费。注意不同计费模式的capacity参数含义不同。

Q: 异步任务的最大等待时间是多久？
A: 异步任务（如微调、人像生成）通常有最大执行时间限制，具体取决于模型类型和任务复杂度。建议在轮询时设置合理的超时机制（如30分钟），避免无限等待。

Q: 如何管理多个微调版本的模型？
A: 每次微调会生成唯一的模型ID（如qwen3-14b-ft-202511272033-8ae7），可通过 `model_name` 参数自定义名称便于识别。使用部署API时指定具体的模型ID即可部署特定版本。

## 计费说明

### 计费模式
根据不同功能采用多种计费模式：
- 模型微调：按训练token数量计费（per_token）
- 视频模型微调：按请求次数和训练token计费（per_request + per_token）
- 模型部署：按实例小时计费（per_instance_hour）或按模型单元使用时长计费
- 人像生成：按请求次数计费（per_request）
- 基础模型调用：按输入输出token数量计费（per_token）

### 价格参考

| 模型/规格 | 输入价格 | 输出价格 | 其他费用 |
|-----------|---------|---------|---------|
| qwen3-14b | 0.002 元/千tokens | 0.002 元/千tokens | |
| wan2.6-i2v | 0.002 元/千tokens | 0.004 元/千tokens | |
| wan2.5-i2v-preview | 0.002 元/千tokens | 0.004 元/千tokens | |
| wan2.2-i2v-flash | 0.001 元/千tokens | 0.002 元/千tokens | |
| wan2.2-kf2v-flash | 0.001 元/千tokens | 0.002 元/千tokens | |
| qwen3-8b | 0.002 元/千tokens | 0.004 元/千tokens | |
| qwen-turbo | 0.001 元/千tokens | 0.002 元/千tokens | |
| facechain-finetune | 0.002 元/千tokens | 0.003 元/千tokens | 每训练任务 1 元 |
| wan2.7-t2v | 0.02 元/次 | 0.03 元/次 | |
| wanx2.1-t2v-plus | 0.04 元/次 | 0.06 元/次 | |
| facechain-generation | 0.002 元/次 | 0.002 元/次 | |
| qwen3.6-Plus | $0.5 / 1M tokens | $2.5 / 1M tokens | |
| qwen3-Max | $1.2 / 1M tokens | $6 / 1M tokens | |
| qwen3.5-Flash | $0.1 / 1M tokens | $0.5 / 1M tokens | |

### 免费额度
- 大多数模型：每月 100 万 tokens 免费
- FaceChain训练：每月 10 次免费训练任务
- 人像生成：每月 100 次免费调用
- 新用户激活Model Studio后90天内：1M tokens免费额度

### 用量限制
- 单次最大 8K tokens（Qwen微调）
- 100 QPS（部分服务）
- 最大并发任务数：1（FaceChain训练）
- QPS ≤2，单账号并发任务≤1（AI肖像生成）
- Max file size: 1 GB; Total active files quota: 5 GB; Max active files: 100

### 计费注意事项
- 微调作业按训练完成时的实际token消耗计费，最低收费1元/任务
- 部署服务从部署成功开始计费，即使未被调用
- 异步任务按完成计费，结果保留24小时
- 批量调用成本降低50%
- 上下文缓存可享受折扣
- 训练数据增强会增加token消耗量