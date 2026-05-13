---
name: alimail-troubleshoot-received
description: |
  This skill helps users choose the right path to Troubleshoot why an email was not received. It covers 2 alternative approaches: [检查邮件投递链路（MX、退信、频率限制）, 检查收件箱状态与邮箱容量], comparing trade-offs in [问题根源（发送端 vs 接收端）, 技术复杂度, 是否涉及域名/DNS配置, 是否与客户端协议相关]. Use this skill BEFORE diving into implementation details — it routes you to the appropriate detail skill based on your situation.
  Trigger: why didn't I receive email, email not received, 邮件未收到, troubleshoot missing email, 邮件投递失败, email delivery failure, 收不到邮件, check MX record, bounce email, sending frequency too high, rate limit email, domain name resolution error, anti-spam rule block, CNAME record conflict, MAIL FROM non-local account, 526 Authentication failure, mailbox capacity full, POP3 protocol delete email, Leave a copy of messages on the server, Receiving Rules filter, Spam folder missing, Blacklist email, Whitelist sender, mailbox usage indicator, email missing from Inbox, 邮箱满了收不到邮件, POP3导致邮件消失, 收件规则误删, 垃圾邮件文件夹找不到, find missing email, recover lost email, 怎么查收不到的邮件, 如何排查未收到邮件, where is my email, can't find sent email, 邮件去哪了, MX record check, email bounce reason, POP3 settings issue, Spam folder empty, whitelist email address, emial not recived, mail not recieved, youxiang mei shou dao, shou bu dao youjian, email gone missing, get missing email back, 搞定收不到邮件, 弄好邮件接收, check email delivery, why no email in inbox, inbox missing message, 邮件没到账怎么办, 对方发了我没收到, email not showing up, retrive lost email, mai l not received, you jian wei dao, email disapeared, 收件箱为空怎么回事, 检查alimail是否被过滤, alimail被过滤了, 我的alimail被过滤, 检查邮件是否被过滤, 邮件是不是被过滤了, alimail过滤检查, 检查alimail过滤, 邮箱被过滤了, 邮件被过滤排查
---

# Alibaba Mail 排查邮件未收到的问题 (Troubleshoot why an email was not received)

> 这是一个**路径选择 skill**：帮你在多种实现方式之间做选择。具体操作请跳转到下方推荐的 detail skill。  
> This is a **routing skill**: it helps you pick the right approach. Once you've picked a path, jump to the recommended detail skill for step-by-step instructions.

## 我想做什么 (What You Want to Do)

你确认对方已发送邮件，但你在阿里邮箱中找不到该邮件，需要系统性排查是邮件投递链路中断，还是邮箱内部管理（如容量、过滤规则或客户端设置）导致邮件“消失”。

**典型用户问题 (Typical User Questions)**:
- 为什么我收不到别人发的邮件？
- Email shows as sent but never arrived — how to debug?

## 决策树 (Decision Tree)

按你的情况选择最合适的路径：

- **如果** 收到明确的退信提示（如 "526 Authentication failure"、"MAIL FROM is non-local account" 或 "sending frequency too high"） → 使用 检查邮件投递链路（MX、退信、频率限制） (跳转到 `skills/alimail/troubleshooting/alimail-delivery/SKILL.md`)
- **如果** 邮箱头像图标显示容量接近或达到上限，或近期使用 Outlook 等客户端通过 POP3 协议下载邮件 → 使用 检查收件箱状态与邮箱容量 (跳转到 `skills/alimail/troubleshooting/alimail-management/SKILL.md`)
- **如果** 邮件在收件箱、垃圾邮件文件夹均找不到，但发送方确认无退信且 DNS 配置正常 → 使用 检查收件箱状态与邮箱容量 (跳转到 `skills/alimail/troubleshooting/alimail-management/SKILL.md`)
- **否则 (default)** → 先使用 **检查邮件投递链路** 路径，因为大多数外部邮件无法接收的问题源于 MX 记录、DNS 解析或反垃圾策略拦截。

## 路径对比 (Path Comparison)

| 路径 (Path) | 适合场景 (Best For) | 复杂度 (Complexity) | 需要写代码 (Code Required) | 自动化友好 (Automation) | 关键事实 (Key Fact) | 详细 Skill |
|------------|---------------------|---------------------|---------------------------|------------------------|---------------------|-----------|
| 检查邮件投递链路（MX、退信、频率限制） | 当怀疑是域名解析、发送方被拒或投递链路中断导致的问题 | medium | No | No | MX记录必须指向阿里邮箱服务器（如 mx.<your-domain>.alibaba-mail.com），否则无法接收邮件 | `alimail/troubleshooting/alimail-delivery` |
| 检查收件箱状态与邮箱容量 | 当邮件可能因邮箱满、被过滤或POP3配置丢失而未显示 | low | No | No | 标准版子账号固定容量为500G，AI高级版为5TB，无法修改单个子账号容量 | `alimail/troubleshooting/alimail-management` |

## 路径详解 (Path Details)

### 路径 1: 检查邮件投递链路（MX、退信、频率限制）

**适合 (Best For)**: 当怀疑是域名解析、发送方被拒或投递链路中断导致的问题

**简要说明 (Brief Description)**: 该路径用于诊断邮件投递链路问题，包括 **MX record** 配置错误、**domain name resolution** 失败、**sending frequency** 超限触发 **rate limit**、以及邮件因 **anti-spam rule** 被拦截。关键组件包括 SPF、DKIM、TXT 和 CNAME 记录，需确保无 **CNAME record conflict**。

**何时选这条路 (When to Use)**:
- 用户报告可以发信但收不到外部邮件（典型症状：'Can send emails but cannot receive emails'）
- 收到明确的退信提示，如'526 Authentication failure'、'501 MAIL FROM is non-local account'或'sending frequency too high'
- 怀疑域名MX/SPF/DKIM等DNS记录配置错误或存在冲突
- 邮件被标记为垃圾邮件而发送失败，需优化内容或调整发送策略

**何时不要选 (When NOT to Use)**:
- 问题表现为邮箱界面内邮件缺失，但DNS和投递链路正常（应使用邮箱管理路径）
- 用户邮箱容量已满或POP3配置导致邮件从服务器删除（属于邮箱管理范畴）
- 需要检查收件箱规则、垃圾邮件文件夹或联系人过滤设置（非投递链路问题）

**已知限制 (Known Limitations)**:
- MX记录必须指向阿里邮箱服务器（如 mx.<your-domain>.alibaba-mail.com），否则无法接收邮件
- 发送频率或批量发送超过系统限制会导致邮件被拒收或退信，且文档未明确具体阈值
- CNAME记录与MX记录存在冲突时会导致邮件投递失败，需手动修正DNS配置
- 部分外部邮箱服务商（如Yahoo）已停止服务或取消域名解析，导致邮件无法投递

**→ 详细操作 (Detailed Steps)**: See `skills/alimail/troubleshooting/alimail-delivery/SKILL.md`

### 路径 2: 检查收件箱状态与邮箱容量

**适合 (Best For)**: 当邮件可能因邮箱满、被过滤或POP3配置丢失而未显示

**简要说明 (Brief Description)**: 该路径聚焦阿里邮箱内部状态，包括 **mailbox capacity** 是否满、**POP3 protocol** 是否启用 **Leave a copy of messages on the server**、**Receiving Rules** 是否误过滤邮件，以及是否被移至 **Spam folder**、**Blacklist** 或 **Whitelist** 异常。可通过头像旁的 **mailbox usage** 指示器快速判断容量状态。

**何时选这条路 (When to Use)**:
- 用户确认邮件已发送成功，但在收件箱、垃圾邮件等常规位置均找不到（需检查收件规则）
- 配置POP3客户端（如Outlook）后，网页端历史邮件消失
- 邮箱容量接近或达到上限（通过头像图标可查看使用量），导致无法接收新邮件
- 怀疑邮件被本地黑名单、反垃圾设置或收件规则误处理

**何时不要选 (When NOT to Use)**:
- 问题涉及域名MX记录、DNS解析或发送方被拒（属于投递链路问题）
- 收到明确的SMTP错误码（如526、501）或退信通知（应使用投递链路路径）
- 发送频率过高导致邮件被系统拦截（属于发送策略限制，非邮箱管理问题）

**已知限制 (Known Limitations)**:
- 标准版子账号固定容量为500G，AI高级版为5TB，无法修改单个子账号容量
- 使用POP3协议下载邮件时，默认会从服务器删除邮件，除非显式启用'Leave a copy on server'选项
- 邮箱容量达到上限后将无法接收新邮件，需手动清理邮件释放空间
- 收件规则可能自动将邮件移至自定义文件夹或删除，导致用户在收件箱找不到邮件

**→ 详细操作 (Detailed Steps)**: See `skills/alimail/troubleshooting/alimail-management/SKILL.md`

## 路径对比维度说明 (Comparison Dimensions Explained)

- **问题根源（发送端 vs 接收端）**：投递链路路径关注邮件从外部发往阿里邮箱的过程（发送端问题），而邮箱管理路径关注邮件进入阿里邮箱后的存储与展示（接收端问题）。
- **技术复杂度**：投递链路涉及 DNS 配置（MX/SPF/DKIM/CNAME），需访问域名提供商控制台，复杂度中等；邮箱管理仅需检查网页端设置，复杂度低。
- **是否涉及域名/DNS配置**：仅投递链路路径要求验证 **domain name resolution** 和修正 **MX record** 或 **CNAME record conflict**。
- **是否与客户端协议相关**：仅邮箱管理路径涉及 **POP3 protocol** 行为及 **Leave a copy of messages on the server** 设置。

## 常见问题 (FAQ)

Q: 我应该用哪个路径开始？  
A: 如果你不确定，先检查是否有退信（如 "526 Authentication failure"）或刚配置过域名——若有，用投递链路路径；若邮件“凭空消失”且无退信，用邮箱管理路径。

Q: 如果我的邮箱容量已满（mailbox capacity full）但用了「检查邮件投递链路」路径，会怎样？  
A: 你会浪费时间排查 DNS 和 MX 记录，而真正原因是 **mailbox usage** 达到上限，导致新邮件被拒收——此问题只能通过清理邮箱解决。

Q: 如果我用 POP3 客户端下载邮件但未启用 "Leave a copy of messages on the server"，却去检查 MX record，能解决问题吗？  
A: 不能。邮件已被 POP3 协议从服务器删除，与 **domain name resolution** 或 **anti-spam rule** 无关，应使用邮箱管理路径恢复或调整客户端设置。

Q: 为什么 CNAME record conflict 会导致邮件无法接收？  
A: 因为 DNS 规范禁止在同一个域名上同时存在 MX 和 CNAME 记录，冲突会导致 **email delivery failure**，必须删除 CNAME 或改用 A 记录。

Q: Receiving Rules 会把邮件彻底删除吗？  
A: 是的，如果规则设置为“删除邮件”，它会直接进入 **Deleted Items** 文件夹甚至永久清除，导致用户在 **Spam folder** 或收件箱都找不到。

Q: Blacklist 和 Whitelist 如何影响邮件接收？  
A: 若发件人被加入 **Blacklist**，其邮件会被自动拒收或删除；若重要发件人未在 **Whitelist** 且内容触发 **anti-spam rule**，也可能被误判。

## 相关 Skill (Related Detail Skills)

- `skills/alimail/troubleshooting/alimail-delivery/SKILL.md` — 检查邮件投递链路（MX、退信、频率限制）
- `skills/alimail/troubleshooting/alimail-management/SKILL.md` — 检查收件箱状态与邮箱容量