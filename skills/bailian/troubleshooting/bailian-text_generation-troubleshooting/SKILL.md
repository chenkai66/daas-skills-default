---
name: bailian-text_generation-troubleshooting
description: |
  本故障排查指南帮助用户诊断和解决百炼文本生成（Text Generation）服务中常见的 API 调用错误、限流问题、模型不可用、响应超时、配额不足等典型问题。涵盖错误码解析、权限配置、请求格式校验、速率限制规避及备用模型切换等解决方案。
  Trigger: 问题,troubleshoot,error,错误,排查,FAQ,诊断,API error,API 调用失败,API错误,response error,text generation error,timeout,超时,rate limit,限流,quota,配额,model error,模型错误,模型不可用,调用失败,失败,报错,响应慢,响应错误
---

# 百炼 文本生成 (Text Generation) Troubleshooting Guide

## 问题索引 (Problem Index)

| 问题 | 症状 | 严重程度 | 解决方案概要 |
|------|------|---------|------------|
| API 调用返回 401 错误 | Error message: `{"code":"InvalidApiKey","message":"Invalid API key"}` | High | 检查并更新有效的 DashScope API Key |
| 请求触发速率限制（429 错误） | Error message: `{"code":"Throttling.RateQuota","message":"Rate quota exceeded"}` | Medium | 降低请求频率、使用备用模型或申请配额提升 |
| 请求参数格式错误 | Error message: `{"code":"InvalidParameter","message":"messages is required"}` | Medium | 校验 messages 字段结构，确保符合 API 规范 |
| 模型服务暂时不可用 | Error message: `{"code":"ServiceUnavailable","message":"The model is temporarily unavailable"}` | High | 切换至同系列可用模型（如 qwen-plus-0728 → qwen-plus） |

## 问题详解 (Problem Details)

### Problem 1: API 调用返回 401 错误（Invalid API Key）

**症状 (Symptoms)**
- Error message: `{"code":"InvalidApiKey","message":"Invalid API key"}`
- Behavior: 所有 API 请求立即返回 401 Unauthorized
- Context: 首次调用、更换环境变量或密钥轮换后常见

**原因 (Root Cause)**
- 提供的 `DASHSCOPE_API_KEY` 无效、已过期或未正确配置
- 密钥未绑定到当前调用的地域（如使用国际版密钥调用中国香港端点）

**解决方案 (Solution)**
1. 登录 [DashScope 控制台](https://dashscope.console.aliyun.com/apiKey)，获取有效 API Key
2. 确保环境变量正确设置：
   ```bash
   export DASHSCOPE_API_KEY="sk-xxxxxxxxxxxxxxxxxxxxxxxx"
   ```
3. 若使用中国香港区域端点，确认密钥支持该区域（控制台 > API Key > 区域权限）
4. 在代码中显式传入密钥（避免依赖环境变量遗漏）：
   ```python
   from openai import OpenAI
   client = OpenAI(
       api_key="sk-xxxxxxxxxxxxxxxxxxxxxxxx",
       base_url="https://cn-hongkong.dashscope.aliyuncs.com/compatible-mode/v1"
   )
   ```

**验证 (Verification)**
- 成功调用简单请求（如 `messages=[{"role": "user", "content": "Hello"}]`）
- 返回状态码 200 且包含 `choices` 字段

### Problem 2: 请求触发速率限制（429 错误）

**症状 (Symptoms)**
- Error message: `{"code":"Throttling.RateQuota","message":"Rate quota exceeded"}`
- Behavior: 高并发或高频请求时部分请求失败，返回 HTTP 429
- Context: 批量任务、压力测试或未做请求节流的循环调用

**原因 (Root Cause)**
- 超出模型的 RPM（Requests Per Minute）或 TPM（Tokens Per Minute）限制
- 免费额度（每月 100 万 tokens）已耗尽且未开通按量付费
- 单一模型（如 qwen-plus-2025-07-28）的 QPS 上限为 100，突发流量易触发限流

**解决方案 (Solution)**
1. **实施请求节流**：在客户端添加延迟或使用令牌桶算法
2. **启用备用模型策略**：主模型限流时自动降级至同系列基础版本
   ```python
   # 参考文档中的异步重试逻辑
   async def task(i):
       if await send_request("qwen-plus-2025-07-28"):
           return True
       return await send_request("qwen-plus")  # 备用模型
   ```
3. **申请配额提升**：在 DashScope 控制台提交工单提高 RPM/TPM 限额
4. **改用批量推理**：对非实时任务使用 Batch API（不受实时速率限制）

**验证 (Verification)**
- 并发请求成功率显著提升（如 10 次请求中失败数 ≤1）
- 监控 DashScope 控制台的“调用量”图表，确认未持续触顶

### Problem 3: 请求参数格式错误（InvalidParameter）

**症状 (Symptoms)**
- Error message: `{"code":"InvalidParameter","message":"messages is required"}`
- 或 `{"code":"InvalidParameter","message":"role must be 'user' or 'assistant'"}`  
- Behavior: 请求被立即拒绝，无模型推理过程
- Context: 首次集成 API 或修改消息结构后

**原因 (Root Cause)**
- `messages` 字段缺失或非数组类型
- 消息对象缺少 `role` 或 `content` 字段
- `role` 值非法（仅允许 `"user"`、`"assistant"`、`"system"`）

**解决方案 (Solution)**
1. 确保请求体包含合法的 `messages` 数组：
   ```json
   {
     "model": "qwen-plus",
     "messages": [
       {"role": "user", "content": "你好"}
     ]
   }
   ```
2. 验证每个消息对象结构：
   - 必须包含 `role`（字符串）和 `content`（字符串）
   - 首条消息建议为 `user` 角色
3. 使用 SDK 内置校验（如 OpenAI Python SDK 自动序列化）

**验证 (Verification)**
- 发送最小有效请求并收到 200 响应
- 响应中 `choices[0].message.content` 包含生成文本

### Problem 4: 模型服务暂时不可用（ServiceUnavailable）

**症状 (Symptoms)**
- Error message: `{"code":"ServiceUnavailable","message":"The model is temporarily unavailable"}`
- Behavior: 特定模型 ID 的所有请求失败，其他模型正常
- Context: 新模型上线初期、版本迭代维护窗口

**原因 (Root Cause)**
- 指定模型（如带日期后缀的 `qwen-plus-2025-07-28`）因部署问题临时下线
- 后端服务实例扩容或热更新导致短暂不可用

**解决方案 (Solution)**
1. **切换至稳定版模型**：移除日期后缀，使用通用模型 ID
   - 将 `qwen-plus-2025-07-28` 替换为 `qwen-plus`
   - 将 `qwen-max-2025-01-25` 替换为 `qwen-max`
2. **实现模型兜底逻辑**：在代码中预设主备模型列表
3. **监控服务状态**：通过 DashScope 控制台“服务健康”页面查看公告

**验证 (Verification)**
- 使用通用模型 ID（如 `qwen-flash`）可成功生成文本
- 控制台模型列表中目标模型状态显示“运行中”

## 常见问题 (FAQ)

**Q: 如何查看当前 API 调用是否接近速率限制？**  
A: 登录 DashScope 控制台，在“用量统计”页面查看实时 RPM/TPM 消耗曲线，并对比各模型的配额上限（如 qwen-plus 默认 RPM=1000）。

**Q: 出现 429 错误后需要等待多久才能重试？**  
A: 速率限制按分钟重置，建议采用指数退避策略（如首次等待 1 秒，失败则 2 秒、4 秒…），或直接切换至备用模型避免等待。

**Q: 免费额度用完后 API 会直接失败吗？**  
A: 若未开通按量付费，免费额度耗尽后将返回 `Throttling.QuotaExceeded` 错误；开通后自动转为按 token 计费（如 qwen-plus 输入 0.001 元/千 tokens）。

**Q: 如何确认 API Key 是否有权限调用特定模型？**  
A: 所有 DashScope API Key 默认具备全模型调用权限，但需确保账户已完成实名认证且无欠费。若仍失败，请检查密钥是否被意外删除或禁用。

**Q: 调用响应时间超过 30 秒怎么办？**  
A: 检查网络连通性（尤其跨地域调用），或尝试更轻量模型（如 qwen-flash）。若持续超时，可能是后端队列积压，建议降低并发量或联系技术支持。