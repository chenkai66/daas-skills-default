---
name: bailian-model-training
description: |
  本故障排查指南涵盖百炼模型生命周期管理中常见的错误与问题，包括模型API调用失败、参数缺失、训练异常、权限不足、服务未激活等典型场景。适用于开发者在使用百炼进行模型训练、部署和推理过程中遇到的各类报错与异常行为。指南提供症状识别、根本原因分析、分步解决方案及验证方法，并包含高频FAQ。
  Trigger: 问题,troubleshoot,错误,error,FAQ,排查,诊断,故障,报错,失败,模型训练,model training,API错误,API errors,训练失败,training failure,模型错误,model errors,调试,debugging,日志分析,log analysis,错误码,error codes,异常处理,exception handling,问题解决,problem solving,技术支持,technical support,常见问题,common issues,解决方案
---

# 百炼 模型生命周期管理 (Model Lifecycle Management) Troubleshooting Guide

## 问题索引 (Problem Index)

| 问题 | 症状 | 严重程度 | 解决方案概要 |
|------|------|---------|------------|
| API调用缺少必填参数 | 返回错误：`Missing required parameter: Prompt/User/Bot` | High | 补全请求体中的必填字段 Prompt、User 和 Bot |
| 未激活模型服务 | 调用API返回403或服务不可用 | High | 在控制台激活百炼模型服务 |
| API密钥无效或过期 | 返回401 Unauthorized 或 `Invalid Bearer token` | Medium | 重新获取有效API密钥并更新Authorization头 |

## 问题详解 (Problem Details)

### Problem 1: API调用缺少必填参数

**症状 (Symptoms)**
- Error message: `Missing required parameter: Prompt`
- Error message: `Missing required parameter: User`
- Error message: `Missing required parameter: Bot`
- Behavior: API调用立即失败，返回HTTP 400状态码
- Context: 用户通过curl或SDK调用`/v2/app/completions`接口时未提供完整参数

**原因 (Root Cause)**
- 百炼API要求所有请求必须包含三个必填参数：`Prompt`（输入提示）、`User`（用户标识）和`Bot`（助手标识）。若任一缺失，后端校验失败，拒绝处理请求。
- 常见于首次集成API或从其他平台迁移代码时忽略参数规范。

**解决方案 (Solution)**
1. 确保请求体JSON包含以下三个字段：
   ```json
   {
     "Prompt": "What's the weather like in Shenzhen today?",
     "User": "1",
     "Bot": "1"
   }
   ```
2. 若使用curl命令，请参考标准格式：
   ```bash
   curl --location 'https://bailian.aliyuncs.com/v2/app/completions' \
   --header 'Content-Type: application/json' \
   --header 'Authorization: Bearer YOUR_API_KEY' \
   --data '{
     "AppId": "your-app-id",
     "Prompt": "Your prompt here",
     "User": "user-id",
     "Bot": "bot-id"
   }'
   ```
3. 检查字段名大小写：`Prompt`、`User`、`Bot`首字母大写，不可写为`prompt`或`user`。

**验证 (Verification)**
- 成功调用后应返回HTTP 200及包含`Data`字段的JSON响应。
- 可通过打印响应内容确认生成结果是否正常。

---

### Problem 2: 未激活模型服务

**症状 (Symptoms)**
- Error message: `Service not activated` 或 HTTP 403 Forbidden
- Behavior: 所有API调用被拒绝，即使参数和密钥正确
- Context: 新用户首次使用百炼，或账号切换后未重新激活服务

**原因 (Root Cause)**
- 百炼模型服务需在阿里云控制台显式激活后方可使用。未激活状态下，API网关会拦截所有请求。
- 激活操作与账号实名认证绑定，未完成实名认证的账号无法激活服务。

**解决方案 (Solution)**
1. 登录阿里云账号（确保已完成实名认证）。
2. 访问百炼控制台：[https://bailian.console.aliyun.com/#/home](https://bailian.console.aliyun.com/#/home)
3. 在首页或“模型”页面点击 **“Activate the model service”** 按钮完成激活。
4. 等待1-2分钟使配置生效，再重试API调用。

**验证 (Verification)**
- 返回控制台，确认服务状态显示为“已激活”。
- 再次调用API，预期返回成功响应而非403错误。

---

### Problem 3: API密钥无效或过期

**症状 (Symptoms)**
- Error message: `Invalid Bearer token`
- Error message: `Unauthorized`
- Behavior: 返回HTTP 401状态码，无论请求参数是否正确
- Context: 使用旧密钥、复制错误密钥，或密钥已被删除

**原因 (Root Cause)**
- 百炼API采用Bearer Token认证，密钥需通过控制台生成并正确填入`Authorization`头。
- 密钥一旦在控制台被删除或轮换，原有密钥立即失效。

**解决方案 (Solution)**
1. 登录百炼控制台，进入 **API-Key** 管理页面（位于导航面板）。
2. 创建新的API密钥（支持北京、新加坡、弗吉尼亚等区域）。
3. 将新密钥替换到请求头中：
   ```bash
   --header 'Authorization: Bearer NEW_API_KEY_HERE'
   ```
4. 避免在代码中硬编码密钥，建议使用环境变量管理。

**验证 (Verification)**
- 使用新密钥调用API，预期返回200状态码。
- 可通过简单测试请求（如短文本生成）快速验证密钥有效性。

## 常见问题 (FAQ)

**Q: 如何确认我的账号是否已激活百炼服务？**  
A: 登录百炼控制台（https://bailian.console.aliyun.com），若首页显示“已激活”或可直接访问模型列表，则服务已启用；若提示“请先激活服务”，则需点击激活按钮完成操作。

**Q: 调用API时必须提供User和Bot字段吗？它们的作用是什么？**  
A: 是的，`User`和`Bot`是必填字段。`User`用于标识终端用户（支持会话追踪），`Bot`用于标识助手实例（支持多机器人场景）。即使单用户单机器人场景，也需提供非空字符串值，如"1"。

**Q: API返回400错误但未说明具体缺失哪个参数，如何排查？**  
A: 检查请求体JSON是否严格包含`Prompt`、`User`、`Bot`三个字段，且字段名首字母大写。可使用JSON校验工具验证格式，并对比官方curl示例确保结构一致。

**Q: 是否可以在不激活服务的情况下试用百炼？**  
A: 不可以。百炼要求所有用户在调用API前完成服务激活，这是阿里云安全与计费策略的一部分。激活过程免费，但后续调用按实际请求计费。

**Q: 如何查看API调用失败的详细日志？**  
A: 目前百炼未开放原始访问日志下载，但可通过返回的错误信息定位问题。建议在开发阶段启用详细日志记录（如打印完整请求/响应），并确保捕获HTTP状态码与响应体内容。