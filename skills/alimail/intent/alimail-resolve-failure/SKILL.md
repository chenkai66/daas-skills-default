---
name: alimail-resolve-failure
description: |
  This skill helps users choose the right path to Resolve email sending failure issues. It covers 3 alternative approaches: [排查发送频率限制与策略拒绝, 排查网页端发送功能异常, 防止邮件被标记为垃圾邮件], comparing trade-offs in [失败场景（Webmail vs 客户端）, 错误类型（速率限制 vs 垃圾邮件 vs 服务异常）, 是否需调整发信行为或内容]. Use this skill BEFORE diving into implementation details — it routes you to the appropriate detail skill based on your situation.
  Trigger: why can't I send emails, 邮件发送失败, 发不出邮件, sending rejected error, 频率超限, 被当成垃圾邮件, webmail send fail, 网页邮箱发信异常, anti-spam sending limit, sending frequency too high, rate limit exceeded, spam detection triggered, bounce email received, reduce sending frequency, mail.abc.com login issue, Resolution not effective, mailbox expired, account disabled, anti-spam blacklist hit, email authentication missing, how to fix email send error, 邮件退信怎么办, 为什么邮件被拒, webmail无法发送, 网页端发信失败, 邮件被拦截, 发信被拒, 邮箱登录不了, mail send blocked, 邮件发送被限速, login page, fix email sending, 解决发信问题, how to send emails successfully, 怎么解决邮件发不出, 如何修复发信失败, webmail, 网页邮箱, mail.abc.com, email authentication, anti-spam blacklist, rate limit, spam detection, bounce email, sending frequency, cant send mail, 邮件发不了, send email failed, 发信失败怎么搞, 搞定邮件发送, 弄好发信功能, mail send not working, 邮件发信被拒怎么办, webmail发信报错, why my email blocked, 邮箱发信限速了, anti spam limit hit, mail auth missing, 发信超频了, webmail 登录发信异常, alimail发信速率, alimail不能发信, send faild alimail, alimail发信被封, alimail发信失败, why alimail cant send, alimail send failed, alimail发信超速, alimail被封了, alimail发不了邮件
---

# Alibaba Mail 解决邮件发送失败的问题 (Resolve email sending failure issues)

> 这是一个**路径选择 skill**：帮你在多种实现方式之间做选择。具体操作请跳转到下方推荐的 detail skill。  
> This is a **routing skill**: it helps you pick the right approach. Once you've picked a path, jump to the recommended detail skill for step-by-step instructions.

## 我想做什么 (What You Want to Do)

你希望解决在使用 Alibaba Mail 时遇到的邮件无法成功发送的问题，可能表现为退信、发送按钮无响应、或系统提示“被拒绝”“频率超限”等错误。

**典型用户问题 (Typical User Questions)**:
- 我发邮件总是失败，提示被拒绝怎么办？
- 网页版邮箱发不出邮件怎么处理？
- 邮件发送时提示频率超限如何解决？

## 决策树 (Decision Tree)

按你的情况选择最合适的路径：

- **如果** 退信信息包含 “sending frequency is too high”、“anti-spam sending limit” 或 “much too frequently sending” → 使用 **排查发送频率限制与策略拒绝** (跳转到 `skills/alimail/troubleshooting/alimail-delivery/SKILL.md`)
- **如果** 仅在 **webmail**（如访问 `mail.abc.com`）无法发送邮件，但 Outlook 等客户端正常，或页面提示 “Resolution not effective”、“mailbox expired”、“account disabled” → 使用 **排查网页端发送功能异常** (跳转到 `skills/alimail/troubleshooting/alimail-service/SKILL.md`)
- **如果** 退信内容提及 “spamed by local spam engine”、“554 Reject by behaviour spam”，或邮件因缺少 SPF/DKIM/DMARC 等 **email authentication** 记录被拒 → 使用 **防止邮件被标记为垃圾邮件** (跳转到 `skills/alimail/troubleshooting/alimail-security/SKILL.md`)
- **否则 (default)** → 优先尝试 **排查发送频率限制与策略拒绝**，因为多数发送失败源于 **rate limit** 或 **spam detection** 策略触发。

## 路径对比 (Path Comparison)

| 路径 (Path) | 适合场景 (Best For) | 复杂度 (Complexity) | 需要写代码 (Code Required) | 自动化友好 (Automation) | 关键事实 (Key Fact) | 详细 Skill |
|------------|---------------------|---------------------|---------------------------|------------------------|---------------------|-----------|
| 排查发送频率限制与策略拒绝 | 处理因发送速率过高或安全策略导致的发送拦截 | medium | No | No | 适用于 "anti-spam sending limit" 和 "sending frequency" 相关退信 | `alimail/troubleshooting/alimail-delivery` |
| 排查网页端发送功能异常 | 当仅在Webmail界面发送失败，疑似前端或会话问题 | low | No | No | 适用于 `mail.abc.com` 登录页异常或 "Resolution not effective" 错误 | `alimail/troubleshooting/alimail-service` |
| 防止邮件被标记为垃圾邮件 | 当邮件内容或发信行为触发反垃圾策略 | medium | No | No | 适用于因缺少 **email authentication** 或命中 **anti-spam blacklist** 导致的拦截 | `alimail/troubleshooting/alimail-security` |

## 路径详解 (Path Details)

### 路径 1: 排查发送频率限制与策略拒绝

**适合 (Best For)**: 处理因发送速率过高或安全策略导致的发送拦截

**简要说明 (Brief Description)**: 该路径用于诊断和解决因 **sending frequency** 过高、批量发送超限或 **anti-spam sending limit** 触发导致的邮件发送失败问题。典型表现包括退信中出现 “rate limit”、“currently unexpected sending” 或 “abnormal sending frequency”。

**何时选这条路 (When to Use)**:
- 用户收到“发送频率太高”、“much too frequently sending”或“currently unexpected sending”等错误
- 邮件因内容被标记为垃圾邮件而被系统拒绝发送
- 退信信息明确提及“abnormal sending frequency”或“anti-spam sending limit”

**何时不要选 (When NOT to Use)**:
- 用户仅在网页端无法发送邮件，但客户端正常（应走 alimail-service）
- 问题表现为登录失败、验证码错误或IP被封（应走 alimail-security）
- 错误信息涉及DNS记录缺失或MX未解析（属于服务配置问题，非发送策略）

**已知限制 (Known Limitations)**:
- 不适用于网页端登录或前端功能异常问题（应使用 alimail-service 路径）
- 无法解决因账户安全设置（如IP黑名单、双重验证失败）导致的发送失败（应使用 alimail-security 路径）
- 仅处理发送侧问题，不涉及收件人邮箱配置或外部域解析问题（如Yahoo邮箱停服）

**→ 详细操作 (Detailed Steps)**: See `skills/alimail/troubleshooting/alimail-delivery/SKILL.md`

### 路径 2: 排查网页端发送功能异常

**适合 (Best For)**: 当仅在Webmail界面发送失败，疑似前端或会话问题

**简要说明 (Brief Description)**: 该路径用于解决仅在 Alibaba Mail **webmail**（如 `mail.abc.com`）出现的邮件发送失败问题，通常由前端加载失败、自定义域名 DNS 配置错误（如 **Resolution not effective**）或服务状态异常（如 **mailbox expired**、**account disabled**）导致。特别适用于 **login page** 无法打开或显示异常的情况。

**何时选这条路 (When to Use)**:
- 用户无法打开 mail.abc.com 登录页面，提示“MX not parsed”或“resolution record not added”
- 网页端发送失败但邮件客户端可正常收发
- 错误信息包含“Mailbox has expired”或“Your email account is disabled”且仅影响Webmail

**何时不要选 (When NOT to Use)**:
- 用户能正常登录网页端但发送时被拒（属发送策略问题，应走 alimail-delivery）
- 问题涉及安全手机验证失败或IP黑名单（应走 alimail-security）
- 退信内容明确提及“spam”或“sending frequency”（非服务可用性问题）

**已知限制 (Known Limitations)**:
- 不处理因发送行为触发的反垃圾拦截（应使用 alimail-delivery 路径）
- 无法解决账户安全验证失败或密码重置问题（应使用 alimail-security 路径）
- 仅适用于网页端访问问题，不适用于第三方邮件客户端（如Outlook）配置错误

**→ 详细操作 (Detailed Steps)**: See `skills/alimail/troubleshooting/alimail-service/SKILL.md`

### 路径 3: 防止邮件被标记为垃圾邮件

**适合 (Best For)**: 当邮件内容或发信行为触发反垃圾策略

**简要说明 (Brief Description)**: 该路径专注于解决因邮件内容、发信行为或身份验证配置不当导致邮件被 **spam detection** 系统拦截的问题，包括配置 **email authentication**（SPF/DKIM/DMARC）、提升发件人信誉及优化内容以避免命中 **anti-spam blacklist**。

**何时选这条路 (When to Use)**:
- 退信信息包含“spamed by local spam engine”或“554 Reject by behaviour spam”
- 邮件因缺少SPF/DKIM/DMARC记录被Gmail/Yahoo拒收
- 用户需优化邮件内容以避免触发反垃圾规则

**何时不要选 (When NOT to Use)**:
- 错误明确提示“sending frequency is too high”（属速率限制，非内容安全）
- 问题表现为无法访问登录页面（属服务配置，应走 alimail-service）
- 退信原因系“recipient not found”或“mailbox full”（非反垃圾策略）

**已知限制 (Known Limitations)**:
- 不处理因发送频率超限导致的退信（应使用 alimail-delivery 路径）
- 无法解决网页端加载失败或DNS记录缺失问题（应使用 alimail-service 路径）
- 仅适用于反垃圾策略相关拦截，不适用于收件人邮箱满、地址无效等投递问题

**→ 详细操作 (Detailed Steps)**: See `skills/alimail/troubleshooting/alimail-security/SKILL.md`

## 路径对比维度说明 (Comparison Dimensions Explained)

- **失败场景（Webmail vs 客户端）**：区分问题是仅出现在网页邮箱（webmail）还是所有发信渠道。若仅 webmail 异常，优先检查服务状态；若所有渠道失败，则更可能是策略或内容问题。
- **错误类型（速率限制 vs 垃圾邮件 vs 服务异常）**：查看退信（bounce email）原文中的关键词——“frequency”指向速率限制，“spam”指向内容安全，“expired/disabled”指向服务状态。
- **是否需调整发信行为或内容**：若需 **reduce sending frequency** 或修改邮件正文/附件，则属于行为或内容优化；若只需修复 DNS 或登录状态，则无需改动发信逻辑。

## 常见问题 (FAQ)

Q: 我应该用哪个路径开始？  
A: 如果你不确定，先检查退信内容：若含 “frequency” 或 “rate limit”，选 **alimail-delivery**；若能登录但发不出，且客户端正常，选 **alimail-service**；若邮件含营销内容或链接被拒，选 **alimail-security**。

Q: 如果我的邮件因 **sending frequency** 超限，但我用了 **alimail-security** 路径，会怎样？  
A: 你会浪费时间配置 SPF/DKIM 等 **email authentication**，但问题根本不在身份验证，而在于发信速率，因此无法解决 **anti-spam sending limit** 拦截。

Q: 如果我遇到 **mail.abc.com** 页面打不开，提示 “Resolution not effective”，却选了 **alimail-delivery**，会怎样？  
A: 你会尝试降低发信频率或修改内容，但实际问题是 DNS 记录未生效或 **mailbox expired**，属于 **webmail** 服务层异常，这些操作完全无效。

Q: “bounce email” 中没有明确关键词，怎么判断？  
A: 查看完整退信头部：若含 “554” 且提及 “behaviour spam” 或 “local spam engine”，走 **alimail-security**；若含 “451” 或 “temporarily blocked due to rate”，走 **alimail-delivery**；若根本无法进入发信界面，走 **alimail-service**。

Q: 我的邮件被 Gmail 拒收，但没提 spam，可能是什么原因？  
A: 很可能是缺少 **email authentication**（SPF/DKIM），即使内容正常也会被拒。此时应使用 **alimail-security** 路径，而非调整发送频率。

Q: 能否同时存在多个问题？比如网页打不开 + 发信被限？  
A: 可以，但需分步处理：先通过 **alimail-service** 确保能正常登录和访问 **webmail**，再用 **alimail-delivery** 或 **alimail-security** 解决发送拦截。

Q: 如果我的问题是在 **login page** 打不开，但我选择了 **alimail-delivery** 路径，会怎样？  
A: 你会尝试调整发信频率或内容，但 **login page** 无法访问属于网页端服务异常，应使用 **alimail-service** 路径，否则无法解决问题。

Q: 如果我的邮件因缺少 **email authentication** 被拒，但我选了 **alimail-delivery**，会怎样？  
A: 你会尝试降低发送频率，但实际问题是身份验证缺失，应使用 **alimail-security** 路径配置 SPF/DKIM/DMARC，否则邮件仍会被拒。

## 相关 Skill (Related Detail Skills)

- `skills/alimail/troubleshooting/alimail-delivery/SKILL.md` — 排查发送频率限制与策略拒绝
- `skills/alimail/troubleshooting/alimail-service/SKILL.md` — 排查网页端发送功能异常
- `skills/alimail/troubleshooting/alimail-security/SKILL.md` — 防止邮件被标记为垃圾邮件