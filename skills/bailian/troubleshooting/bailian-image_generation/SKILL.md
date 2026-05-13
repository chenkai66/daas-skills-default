---
name: bailian-image_generation
description: |
  本故障排查指南涵盖百炼图像生成（Image Generation）服务中常见的错误、失败场景及诊断方法，包括API调用失败、限流超时、图像URL不可访问、请求体解析错误、模型参数配置不当等问题。适用于文本到图像（text-to-image）和背景生成（background generation）等场景。
  Trigger: 问题,troubleshoot,错误,error,FAQ,排查,诊断,故障,报错,失败,图像生成错误,image generation error,API错误,API error,生成失败,generation failure,图像质量,image quality,分辨率,resolution,超时,timeout,限流,rate limit
---

# 百炼 图像生成 (Image Generation) Troubleshooting Guide

## 问题索引 (Problem Index)

| 问题 | 症状 | 严重程度 | 解决方案概要 |
|------|------|---------|------------|
| API 请求返回 429 错误 | Error message: `{"code":"Throttling","message":"Request rate limit exceeded"}` | High | 降低请求频率或申请提升配额 |
| 图像 URL 无法访问 | Error message: `{"code":"InvalidParameter","message":"The image URL is not accessible"}` | Medium | 确保图片URL可公开访问且格式正确 |
| 请求体解析失败 | Error message: `{"code":"InvalidParameter","message":"Failed to parse request body"}` | Medium | 检查JSON格式、必填字段和参数类型 |
| 生成任务超时 | Behavior: 请求长时间无响应或返回 timeout | Low | 启用异步模式或优化网络环境 |

## 问题详解 (Problem Details)

### Problem 1: API 请求返回 429 错误（限流）

**症状 (Symptoms)**
- Error message: `{"code":"Throttling","message":"Request rate limit exceeded"}`
- Behavior: 调用图像生成API时立即返回429状态码，请求被拒绝
- Context: 高频调用或并发任务超过限制时发生

**原因 (Root Cause)**
- 百炼图像生成服务对任务提交有速率限制：**2 QPS（每秒查询数）** 和 **1个并发任务**。
- 免费额度（500张图像）共享于主账号及其所有RAM用户，超出后若未配置付费将触发限流。

**解决方案 (Solution)**
1. 控制请求频率，确保不超过2次/秒：
   ```bash
   # 示例：使用 sleep 控制调用间隔（适用于脚本）
   for i in {1..3}; do
     curl -X POST https://dashscope.aliyuncs.com/api/v1/services/aigc/text2image/image-synthesis \
       -H "Authorization: Bearer $DASHSCOPE_API_KEY" \
       -H "Content-Type: application/json" \
       -d '{"model":"wanx2.1-t2i-turbo","input":{"prompt":"a cat"},"parameters":{"n":1}}'
     sleep 0.6  # 保证间隔 > 0.5 秒
   done
   ```
2. 如需更高并发，请联系阿里云技术支持申请提升配额。
3. 检查是否多个应用或用户共用同一API Key导致累计超限。

**验证 (Verification)**
- 成功调用后应返回 `200 OK` 及包含 `result.url` 的响应体。
- 使用以下命令测试单次请求是否成功：
  ```bash
  curl -s -w "%{http_code}" -o /dev/null -X POST https://dashscope.aliyuncs.com/api/v1/services/aigc/text2image/image-synthesis \
    -H "Authorization: Bearer $DASHSCOPE_API_KEY" \
    -H "Content-Type: application/json" \
    -d '{"model":"wanx2.1-t2i-turbo","input":{"prompt":"test"},"parameters":{"n":1}}'
  # 预期输出：200
  ```

### Problem 2: 图像 URL 无法访问

**症状 (Symptoms)**
- Error message: `{"code":"InvalidParameter","message":"The image URL is not accessible"}`
- Behavior: 在使用 `base_image_url` 或 `ref_image_url` 时API返回错误
- Context: 提供的图片链接为私有OSS地址、已失效或需要鉴权

**原因 (Root Cause)**
- 百炼服务后端需能**直接公开访问**所提供的图像URL（无需登录、无需Token）。
- 常见问题包括：OSS未设置公共读、URL拼写错误、HTTP跳转、防盗链限制等。

**解决方案 (Solution)**
1. 确保图像URL可通过浏览器直接打开（无需登录）。
2. 若使用阿里云OSS，请将Bucket权限设为“公共读”：
   - 登录 [OSS控制台](https://oss.console.aliyun.com/)
   - 找到对应Bucket → 权限管理 → 读写权限 → 设置为“公共读”
3. 验证URL有效性：
   ```bash
   curl -I "https://your-bucket.oss-cn-shanghai.aliyuncs.com/image.jpg"
   # 应返回 HTTP/1.1 200 OK
   ```
4. 避免使用本地文件路径、内网地址或带临时Token的URL。

**验证 (Verification)**
- 使用有效公开URL重新发起请求，应成功返回生成结果。
- 可先用简单curl测试URL连通性：
  ```bash
  curl -f "https://vision-poster.oss-cn-shanghai.aliyuncs.com/.../a.png" > /dev/null && echo "OK" || echo "FAIL"
  ```

### Problem 3: 请求体解析失败

**症状 (Symptoms)**
- Error message: `{"code":"InvalidParameter","message":"Failed to parse request body"}`
- Behavior: API返回400错误，即使网络正常也无法处理请求
- Context: JSON格式错误、缺少必填字段或参数类型不符

**原因 (Root Cause)**
- 请求体不符合API规范，例如：
  - 缺少必填字段 `model` 或 `input.prompt`
  - `parameters.size` 值非法（如 `"512x512"` 而非 `"512*512"`）
  - `parameters.n` 为字符串而非整数
  - JSON存在语法错误（如多余逗号、未闭合引号）

**解决方案 (Solution)**
1. 确保包含所有必填参数：
   ```json
   {
     "model": "wanx2.1-t2i-turbo",
     "input": {
       "prompt": "A scenic mountain landscape"
     },
     "parameters": {
       "size": "1024*1024",
       "n": 1
     }
   }
   ```
2. 验证JSON格式合法性（可使用在线校验工具）。
3. 检查参数类型：
   - `parameters.n` 必须是整数（如 `1`，不能是 `"1"`）
   - `size` 必须使用 `*` 分隔（如 `"1024*1024"`，不能是 `"1024x1024"`）
4. 使用官方示例作为模板修改。

**验证 (Verification)**
- 使用正确格式的请求体调用API，应返回200及图像URL。
- 可通过以下Python代码验证JSON结构：
  ```python
  import json
  payload = {
      "model": "wanx2.1-t2i-turbo",
      "input": {"prompt": "test"},
      "parameters": {"size": "1024*1024", "n": 1}
  }
  print(json.dumps(payload, ensure_ascii=False))  # 应无异常输出
  ```

## 常见问题 (FAQ)

**Q: 如何查看当前已使用的免费额度？**  
A: 免费额度（500张图像）在90天内有效，可在阿里云费用中心或DashScope控制台的用量统计页面查看剩余配额。额度由主账号及其所有RAM用户共享。

**Q: 图像生成支持哪些分辨率？**  
A: 当前支持的标准分辨率为 `1024*1024`。其他尺寸可能导致生成失败或图像变形，请勿随意更改 `parameters.size` 参数值。

**Q: 为什么启用异步模式（X-DashScope-Async: enable）后仍感觉慢？**  
A: 异步模式仅表示任务提交后立即返回任务ID，并不加速生成过程。实际图像生成仍需时间，需通过轮询任务状态获取结果。建议在高负载场景使用异步以避免阻塞。

**Q: 是否支持中文提示词（prompt）？**  
A: 支持。`input.prompt` 可使用中文描述，但建议语义清晰、避免歧义以获得更佳生成效果。

**Q: 生成的图像质量不佳怎么办？**  
A: 可尝试优化提示词（如增加细节描述）、确保使用最新模型（如 `wanx2.1-t2i-turbo`），并检查是否因网络问题导致图像截断。若持续低质，请确认未超出免费额度而降级服务。