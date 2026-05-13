---
name: bailian-coding
description: |
  本故障排查指南涵盖百炼平台在编码与工具集成（Coding and Tool Integration）过程中常见的错误、失败和配置问题，包括 API 密钥无效、模型不支持、配额超限、连接失败、请求参数错误等典型场景。适用于使用 Claude Code、OpenCode、Qwen Code 等工具时遇到的诊断与修复。
  Trigger: 问题,troubleshoot,错误,error,FAQ,排查,诊断,故障,报错,失败,编码计划,coding plan,代码生成失败,模型不响应,插件错误,API密钥,配额超限,连接错误,模型不支持,认证失败,输入过长,思考模式,上下文窗口,订阅过期,配置文件
---

# 百炼 编码与工具集成 (Coding and Tool Integration) Troubleshooting Guide

## 问题索引 (Problem Index)

| 问题 | 症状 | 严重程度 | 解决方案概要 |
|------|------|---------|------------|
| API 密钥无效或过期 | `401 invalid access token or token expired` 或 `HTTP 401: Incorrect API key provided` | High | 使用编码计划专用密钥（sk-sp-xxx），并在控制台重置密钥 |
| 模型不支持或未知 | `model 'xxx' is not supported` 或 `Agent failed before reply: Unknown model` | Medium | 确认订阅状态并配置正确的模型提供方（bailian） |
| 配额超限 | `hour allocated quota exceeded` / `week allocated quota exceeded` / `month allocated quota exceeded` | High | 检查订阅页面配额使用情况，等待重置或升级套餐 |
| 输入长度或参数超出限制 | `400 InvalidParameter: Range of input length should be [1, xxx]` 或 `The thinking_budget parameter must be a positive integer and not greater than 38912` | Medium | 缩短输入内容或调整 opencode.json 中的 budgetTokens 参数 |
| 连接或发现模型失败 | `Connection error` 或 `Failed to discover Alibaba Cloud models` | Medium | 检查 base URL 配置，清除本地缓存，更新工具版本 |

## 问题详解 (Problem Details)

### Problem 1: API 密钥无效或认证失败

**症状 (Symptoms)**
- Error message: `401 invalid access token or token expired`
- Error message: `HTTP 401: Incorrect API key provided`
- Error message: `No API key found for provider 'xxxxx'`
- Behavior: 请求被拒绝，无法调用编码计划服务
- Context: 首次配置工具或密钥轮换后常见

**原因 (Root Cause)**
- 使用了通用 DashScope API 密钥（格式为 `sk-xxx`），而非编码计划专用密钥（格式为 `sk-sp-xxx`）
- 密钥已过期、被删除或权限不足
- 工具配置文件中未正确设置 API 密钥或提供方名称

**解决方案 (Solution)**
1. 登录 [百炼控制台](https://bailian.console.aliyun.com/)，进入 **编码计划 > API 密钥管理**
2. 获取以 `sk-sp-` 开头的专用密钥（非 `sk-` 开头的通用密钥）
3. 在工具配置文件（如 `.env` 或 `opencode.json`）中设置：
   ```json
   {
     "api_key": "sk-sp-xxxxxxxx",
     "provider": "bailian"
   }
   ```
4. 若密钥疑似泄露或失效，在控制台点击 **重置密钥** 并更新本地配置

**验证 (Verification)**
- 执行简单代码生成请求，预期返回有效响应（非 401 错误）
- 使用以下命令测试（以 OpenCode 为例）：
  ```bash
  opencode --test-auth
  ```
  应输出 `Authentication successful`

### Problem 2: 模型不支持或未知

**症状 (Symptoms)**
- Error message: `model 'xxx' is not supported`
- Error message: `Agent failed before reply: Unknown model`
- Behavior: 工具启动失败或无法选择目标模型
- Context: 切换模型或首次使用新模型时发生

**原因 (Root Cause)**
- 当前账号未订阅该模型对应的编码计划套餐（Pro/Lite）
- 工具配置中指定的模型名称拼写错误或不属于百炼支持列表
- 本地缓存的模型列表过期，未能同步最新可用模型

**解决方案 (Solution)**
1. 访问 **百炼控制台 > 编码计划**，确认已成功订阅所需套餐
2. 确保配置文件中模型提供方设为 `bailian`：
   ```json
   {
     "model_provider": "bailian",
     "model": "qwen3.6-plus"
   }
   ```
3. 清除本地模型缓存（路径因工具而异）：
   ```bash
   rm -rf ~/.openclaw/agents/main/agent/models.json
   ```
4. 更新工具至最新版本（如 OpenCode v1.2.16+），确保兼容性

**验证 (Verification)**
- 重启工具后应能正常列出可用模型
- 执行 `opencode --list-models` 应显示包含 `qwen3.6-plus` 等有效模型

### Problem 3: 配额超限

**症状 (Symptoms)**
- Error message: `hour allocated quota exceeded`
- Error message: `week allocated quota exceeded`
- Error message: `month allocated quota exceeded`
- Behavior: 请求突然失败，此前功能正常
- Context: 高频使用或临近配额重置时间点

**原因 (Root Cause)**
- 编码计划采用固定周期配额：每日 5 小时，每周一 00:00 UTC+8 重置，每月同日 00:00 UTC+8 重置
- 配额耗尽后不会自动切换为按量付费，服务直接拒绝请求
- 订阅过期后无法继续使用，且不支持过期后续订

**解决方案 (Solution)**
1. 登录 **百炼控制台 > 编码计划**，查看当前配额使用情况
2. 若处于当日/周/月配额上限，需等待对应周期重置
3. 如需更高配额，升级至 Pro 套餐（如有）
4. 避免在配额临界点进行大批量任务，合理规划使用节奏

**验证 (Verification)**
- 配额重置后，新请求应恢复正常
- 控制台配额仪表盘显示剩余时间为正数

### Problem 4: 输入长度或参数超出限制

**症状 (Symptoms)**
- Error message: `400 InvalidParameter: Range of input length should be [1, xxx]`
- Error message: `Request Entity Too Large`
- Error message: `The thinking_budget parameter must be a positive integer and not greater than 38912`
- Error message: `InternalError.Algo.InvalidParameter: Range of max_tokens should be [1, xxxx]`
- Behavior: 大文件处理或复杂任务失败

**原因 (Root Cause)**
- 输入文本超过模型上下文窗口限制
- `thinking_budget` 或 `max_tokens` 参数设置超出模型允许范围
- 未启用“思考模式”导致复杂任务无法处理

**解决方案 (Solution)**
1. 对于大输入，拆分为多个小任务分别处理
2. 在 `opencode.json` 中调整参数，确保符合模型限制：
   ```json
   {
     "budgetTokens": 38912,
     "max_tokens": 4096
   }
   ```
3. 对于 Qwen Code，启用思考模式以提升复杂推理能力：
   ```json
   {
     "enable_thinking": true
   }
   ```
4. 优先选用支持更长上下文的模型（如 `qwen3.6-plus`）

**验证 (Verification)**
- 修改后重新提交相同任务，应不再报参数错误
- 日志中显示 `tokens used: xxx / 38912` 表明参数生效

### Problem 5: 连接错误或模型发现失败

**症状 (Symptoms)**
- Error message: `Connection error`
- Error message: `Failed to discover Alibaba Cloud models`
- Error message: `auth.profiles.xxx errors`
- Behavior: 工具无法连接服务或加载模型列表

**原因 (Root Cause)**
- Base URL 配置错误（如 Claude Code 需使用特定路径）
- 网络代理或防火墙阻断连接
- 本地缓存损坏或工具版本过旧

**解决方案 (Solution)**
1. 确认不同工具的正确 Base URL：
   - Claude Code: `https://coding.dashscope.aliyuncs.com/apps/anthropic`
   - 其他工具默认使用 `https://dashscope.aliyuncs.com`
2. 在配置文件中显式设置 endpoint：
   ```json
   {
     "base_url": "https://coding.dashscope.aliyuncs.com/apps/anthropic"
   }
   ```
3. 清除认证和模型缓存：
   ```bash
   rm -rf ~/.openclaw/
   ```
4. 升级工具至最新稳定版（如 OpenCode ≥ v1.2.16）

**验证 (Verification)**
- 工具启动时成功加载模型列表
- 执行 `curl -I https://coding.dashscope.aliyuncs.com/health` 返回 `HTTP/2 200`

## 常见问题 (FAQ)

**Q: 如何检查当前编码计划的配额使用情况？**  
A: 登录百炼控制台，进入“编码计划”页面，即可查看当日、当周、当月的已用配额和重置时间。配额每日5小时，每周一00:00 UTC+8重置，每月同日00:00 UTC+8重置。

**Q: 为什么我使用 sk- 开头的 API 密钥无法调用编码计划？**  
A: 编码计划必须使用专用密钥，其格式为 sk-sp- 开头。请在百炼控制台“编码计划 > API 密钥管理”中获取专用密钥，并替换配置文件中的通用密钥。

**Q: 如何启用“思考模式”以提升代码生成质量？**  
A: 在 Qwen Code 的配置文件（如 opencode.json）中添加 `"enable_thinking": true`。该模式适用于复杂逻辑推理任务，但会消耗更多配额。

**Q: 遇到“模型不支持”错误时该如何处理？**  
A: 首先确认已在控制台订阅对应套餐；其次检查配置中的模型名称是否正确（如 qwen3.6-plus）；最后清除本地缓存并更新工具版本，确保模型列表同步。

**Q: 配额用完后能否自动转为按量付费继续使用？**  
A: 不能。编码计划采用订阅制，配额耗尽后服务将拒绝请求，不会自动切换为按量计费。需等待配额重置或升级更高套餐。