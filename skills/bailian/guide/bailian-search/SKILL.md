---
name: bailian-search
description: |
  本指南介绍如何在百炼控制台中为专业应用（如 Qwen Code、Claude Code 等 AI 编程工具）启用网络搜索 MCP（Model Context Protocol）插件，以支持模型调用实时联网搜索能力。涵盖从导航到激活、获取配置信息的完整操作流程，并说明免费额度与计费规则。
  Trigger: 控制台,console,操作,界面,管理台,dashboard,页面,用户指南,网络搜索,web search,MCP,插件,plugin,实时信息,联网,Model Studio,MCP Marketplace,Streamable HTTP,Firecrawl,API key,免费额度,调用限额
---

# 百炼 专业应用 (Specialized Applications) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 启用网络搜索 MCP (Enable Web Search MCP) | Console > Model Studio > MCP Marketplace | 已订阅 Coding Plan；已配置 Qwen Code 或 Claude Code 等工具；已获取阿里云 Model Studio API 密钥（sk-xxx 格式）；国际用户需注册 Firecrawl 并获取其 API 密钥 | 为 AI 编程模型启用实时网络搜索插件，支持通过 MCP 协议调用搜索服务 |

## 操作步骤

### 启用网络搜索 MCP (Enable Web Search MCP)

**Navigation**: Console > Model Studio > MCP Marketplace

**Prerequisites**:
- 已订阅 Coding Plan
- 已设置 Coding Plan 工具（例如 Qwen Code 或 Claude Code）
- 已获取阿里云 Model Studio API 密钥（格式为 sk-xxx）
- 对于国际用户：已注册 Firecrawl 并获取其 API 密钥

**Steps**:

1. 进入 Model Studio 的 MCP Marketplace 页面  
   - Element: **MCP Marketplace** (link) — 位于顶部导航面板  
   - Notes: 确保已登录阿里云账号并进入百炼控制台（https://bailian.console.aliyun.com）

2. 点击“Enable Now”按钮以激活网络搜索 MCP 服务  
   - Element: **Enable Now** (button) — 位于主内容区域  
   - Notes: 如果您之前使用的是旧版 SSE 协议，请先点击 **Cancel Activation**，再点击 **Enable Now**

3. 激活成功后，在配置区域查看并复制 Streamable HTTP 端点和 API 密钥  
   - Element: **Streamable HTTP endpoint** (text_input) — 位于配置区域  
   - Notes: 端点地址固定为 `https://dashscope.aliyuncs.com/api/v1/mcps/WebSearch/mcp`；该信息用于在 AI 工具中配置 MCP 插件连接

**Form Fields**: None

## 常见问题

Q: 启用网络搜索 MCP 后，是否需要在 AI 工具中额外配置？
A: 是的，您需要将控制台提供的 Streamable HTTP 端点和 Model Studio API 密钥填入所使用的 AI 编程工具（如 Qwen Code）的 MCP 插件设置中。

Q: 如果我之前启用了旧版 SSE 协议的网络搜索，现在还能继续使用吗？
A: 旧版 SSE 协议已逐步停用，建议先点击 **Cancel Activation** 取消旧版，再启用新版 Streamable HTTP 协议的 MCP 服务。

Q: 国际用户是否必须使用 Firecrawl？
A: 是的，对于中国大陆以外的用户，系统会调用 Firecrawl 作为第三方搜索服务，因此您需要自行注册 Firecrawl 并在其平台获取 API 密钥，该密钥需在 AI 工具侧配置，而非百炼控制台。

Q: 免费额度用完后会发生什么？
A: 每月 2,000 次免费调用额度用尽后，网络搜索 MCP 服务将自动停止，无法继续调用，直到下个自然月重置或开通付费服务（如有）。

Q: 是否可以在多个 AI 工具中同时使用同一个 MCP 配置？
A: 可以，只要这些工具支持 MCP 协议（如 Qwen Code、Claude Code 等），均可使用相同的端点和 API 密钥进行配置。

## 计费说明

### 计费模式
按调用次数计费（per_request），每月享有免费额度。

### 价格参考
| 服务项 | 输入价格 | 输出价格 | 其他费用 |
|--------|----------|----------|----------|
| web search MCP | 免费（每月 2,000 次调用） | — | 第三方服务可能有额外费用 |

### 免费额度
每月 2,000 次调用免费。

### 计费注意事项
当免费额度用尽后，服务将停止。使用第三方 MCP 服务（如 Firecrawl）可能产生额外费用，具体以第三方服务商的计费规则为准。