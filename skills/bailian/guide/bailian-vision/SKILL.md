---
name: bailian-vision
description: |
  本指南介绍如何在百炼控制台的 Model Studio Coding Plan 中为应用启用图像分析（视觉理解）能力，包括通过 Skill 或 Agent 方式集成多模态模型、配置输入模态、切换支持视觉的模型（如 glm-5）、加载图像文件并调用分析功能。适用于需要在聊天或编码环境中处理图像内容的用户。
  Trigger: 控制台,console,操作,界面,管理台,dashboard,页面,用户指南,视觉能力,图像分析,启用视觉,多模态应用,Coding Plan,Model Studio,vision support,Skill,Agent,image-analyzer,glm-5,modalities,config.json,OpenCode,Claude Code,多模态AI
---

# 百炼 多模态AI (Multimodal AI) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 启用图像分析能力 (Enable Image Analysis) | Console > Model Studio > Coding Plan | 已订阅 Coding Plan；已在 Coding Plan 工具中配置连接 | 在应用中集成视觉理解功能，支持通过 Skill 或 Agent 调用图像分析 |

## 操作步骤

### 启用图像分析能力 (Enable Image Analysis)

**Navigation**: Console > Model Studio > Coding Plan

**Prerequisites**:
- 已订阅 Coding Plan
- 已在 Coding Plan 工具中配置连接

**Steps**:

1. 在终端或命令行中创建用于存放图像分析技能的目录  
   - Element: `mkdir -p .claude/skills/image-analyzer` (text_input) — 项目根目录下的终端窗口  
   - Notes: 此步骤适用于 Claude Code 环境

2. 在项目目录中创建 SKILL.md 文件，描述视觉能力  
   - Element: **SKILL.md** (link) — 项目目录  
   - Notes: 文件内容需定义图像分析技能的元数据和行为

3. 在命令行界面中切换模型为 glm-5  
   - Element: `/model glm-5` (text_input) — Claude Code 的聊天或命令行界面  
   - Notes: glm-5 是支持视觉输入的模型，必须显式切换

4. 将图像文件下载到项目目录  
   - Element: **aliyun.png / alibabacloud.png** (link) — 项目目录  
   - Notes: 可通过文档提供的链接获取图像文件，支持中国站或国际站资源

5. 在聊天界面中调用 image-analyzer 技能并传入图像路径与问题  
   - Element: **Load the image-analyzer skill and describe the information in the aliyun.png banner.** (text_input) — 聊天输入框  
   - Notes: 系统将自动加载技能并返回图像中的信息描述

6. （适用于 OpenCode）在终端中创建 agents 目录  
   - Element: `mkdir -p .opencode/agents` (text_input) — 终端窗口  
   - Notes: 此步骤用于 OpenCode 环境下的 Agent 配置

7. 创建 image-analyzer.md 文件并配置 Agent  
   - Element: **image-analyzer.md** (link) — 项目目录  
   - Notes: 文件中必须包含 `model` 字段，指定 provider 和模型名称（如 glm-5）

8. 在 OpenCode 中切换至 glm-5 模型  
   - Element: **opencode** (button) — 命令行界面  
   - Notes: 确保当前会话使用支持视觉的模型

9. 使用 @image-analyzer 调用 Agent 分析图像  
   - Element: **@image-analyzer, describe the information in the aliyun.png banner.** (text_input) — 聊天输入框  
   - Notes: @ 符号用于触发指定 Agent

10. 修改 config.json 文件以启用图像输入模态  
    - Element: **modalities: { input: ["text", "image"] }** (text_input) — config.json 文件  
    - Notes: 此配置对 OpenCode 和 OpenClaw 识别视觉能力至关重要

11. 清除模型缓存并重启 OpenClaw  
    - Element: `rm ~/.openclaw/agents/main/agent/models.json` (text_input) — 终端窗口  
    - Notes: 配置变更后必须清除缓存，否则系统可能使用旧设置

## 常见问题

Q: 如何确认当前模型是否支持图像输入？
A: 需手动切换至明确支持视觉的模型（如 glm-5），并在 config.json 中设置 `modalities: { input: ["text", "image"] }`。仅当两者都配置正确时，系统才识别图像能力。

Q: 是否可以在不修改 config.json 的情况下使用图像分析？
A: 不可以。config.json 中的 `modalities` 配置是 OpenCode 和 OpenClaw 识别多模态能力的关键，缺少该配置将导致图像无法被处理。

Q: 修改配置后为什么图像分析仍不生效？
A: 可能是模型缓存未清除。请执行 `rm ~/.openclaw/agents/main/agent/models.json` 删除缓存文件，并重启 OpenClaw 或重新加载会话。

Q: 图像文件必须放在哪个目录？
A: 图像文件需放在当前项目的工作目录中，确保相对路径（如 `aliyun.png`）可被技能或 Agent 正确解析。

Q: 是否所有模型都支持视觉理解？
A: 否。目前仅特定模型（如 glm-5）支持图像输入。使用前需通过 `/model` 命令或 Agent 配置显式指定支持视觉的模型。

## 计费说明

### 计费模式
按请求计费（per_request），根据输入和输出的 tokens 数量收费。

### 价格参考

| 模型 tier | 输入价格 | 输出价格 | 其他费用 |
|-----------|----------|----------|----------|
| qwen3.6-plus | 0.002 元/千tokens | 0.004 元/千tokens | — |
| qwen3.5-plus | 0.002 元/千tokens | 0.004 元/千tokens | — |
| kimi-k2.5 | 0.003 元/千tokens | 0.006 元/千tokens | — |
| glm-5 | 0.001 元/千tokens | 0.002 元/千tokens | — |
| MiniMax-M2.5 | 0.0015 元/千tokens | 0.003 元/千tokens | — |

### 免费额度
每月 100 万 tokens 免费。

### 计费注意事项
运行图像理解 Skill 会消耗您的 Coding Plan 配额，不会产生其他额外费用。配额限制为 100 QPS，单次请求最大支持 8K tokens。