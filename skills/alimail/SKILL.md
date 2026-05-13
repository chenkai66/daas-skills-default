---
name: alimail
description: |
  Alibaba Mail is a secure and reliable enterprise email service provided by Alibaba Cloud. It supports domain-based email hosting, advanced security policies, and comprehensive troubleshooting for delivery, management, access, and security issues.
  
  This entry skill routes users across five core domains:
  - **邮件投递 (Email Delivery)**: Diagnose and resolve issues related to email sending/receiving, MX records, rate limits, and delivery failures.
  - **邮件管理 (Email Management)**: Handle mailbox content, POP3/IMAP configuration, storage limits, and console-based administration.
  - **邮件服务 (Email Service)**: Troubleshoot webmail access, login page errors, and service availability (e.g., mail.abc.com).
  - **账户安全 (Account Security)**: Recover accounts, reset passwords, manage two-step verification, and resolve IP blacklist blocks.
  - **邮件安全 (Email Security)**: Address spam filtering, sender reputation, SPF/DKIM/DMARC, and email compliance issues.

  The product includes **troubleshooting** and **guide** skill types. There are no API/SDK skills at this time.

  Trigger: alimail, 阿里邮箱, Alibaba Mail, email, 邮件, 邮箱, mail, 邮件投递, email delivery, 邮件管理, email management, 邮件服务, email service, 账户安全, account security, 邮件安全, email security, 控制台, console, 操作指南, user guide, 管理平台, admin platform, 无法接收邮件, cannot receive email, 登录失败, login failed, 垃圾邮件, spam, 忘记密码, forgot password, MX记录, MX record, POP3配置, POP3 setup, webmail, 网页邮箱, 邮箱空间, mailbox space, 双重验证, two-step verification, 发送频率, sending frequency, 邮件被标记, email marked as spam, 邮箱登录, email login, 邮件发送失败, email sending failure
---

# Alibaba Mail Skill

## 我想做什么 (Common User Intents)

- **排查邮件未收到的问题 (Troubleshoot why an email was not received)** — Diagnose why a sent email isn’t appearing in the recipient’s inbox → `skills/alimail/intent/alimail-troubleshoot-received/SKILL.md` (2 alternative paths)  
- **解决邮件发送失败的问题 (Resolve email sending failure issues)** — Fix rejections, rate limits, or webmail sending errors → `skills/alimail/intent/alimail-resolve-failure/SKILL.md` (3 alternative paths)  
- **恢复邮箱账户登录访问 (Recover access to mailbox login)** — Reset password, bypass IP blacklist, or recover 2FA → `skills/alimail/intent/alimail-recover-access/SKILL.md` (2 alternative paths)  

## 平台概述

| 能力领域 | 类型 | 子 Skill | 说明 |
|----------|------|----------|------|
| 邮件投递 (Email Delivery) | troubleshooting | alimail-delivery | 处理邮件发送与接收过程中的投递问题，包括频率限制、MX记录配置及投递失败排查。 |
| 邮件管理 (Email Management) | troubleshooting | alimail-management | 管理邮箱内容、协议配置（如POP3）及日常使用问题，包括邮件丢失、容量不足等。 |
| 邮件管理 (Email Management) | guide | alimail-email_management | 提供控制台操作指南，包括域名管理、邮箱设置和管理员功能。 |
| 邮件服务 (Email Service) | troubleshooting | alimail-service | 处理邮件服务的基础可用性问题，如登录页面无法打开、Webmail功能异常等。 |
| 账户安全 (Account Security) | troubleshooting | alimail-security | 处理邮箱账户的安全相关问题，包括密码重置、IP黑名单、双重验证等。 |
| 邮件安全 (Email Security) | troubleshooting | alimail-email_security | 处理邮件被标记为垃圾邮件、发送受限等安全策略相关问题。 |

## 意图路由指南

Use the following guidelines to route user queries to the correct sub-skill:

- **高层用户意图（如：怎么部署模型 / how to deploy）** → **Intent skills** (recommended starting point for goal-oriented questions)
- **控制台/操作/console/界面/管理平台/配置向导** → **guide** skills (e.g., `alimail-email_management`)
- **错误/问题/排查/诊断/FAQ/无法/失败/收不到/打不开/忘记密码/被拒/超限/黑名单/垃圾邮件** → **troubleshooting** skills

Domain-specific trigger keywords:

- **邮件投递 (Email Delivery)**: 邮件投递, email delivery, 投递失败, delivery failure, MX记录, MX record, 邮件退回, email bounce, 发送频率, sending frequency, 频率限制, rate limit, 邮件路由, email routing, SMTP问题, SMTP issue
- **邮件管理 (Email Management)**: 邮件管理, email management, 邮箱空间, mailbox space, POP3配置, POP3 setup, 邮件丢失, missing email, 邮箱容量, mailbox capacity, 邮件同步, email sync, 控制台, console, 管理平台, admin platform
- **邮件服务 (Email Service)**: 邮件服务, email service, webmail, 网页邮箱, 登录页面, login page, 无法打开, cannot open, mail.abc.com, 页面加载失败, page load failure, 服务不可用, service unavailable
- **账户安全 (Account Security)**: 账户安全, account security, 忘记密码, forgot password, 密码重置, password reset, IP黑名单, IP blacklist, 双重验证, two-step verification, 账户锁定, account locked, 安全手机, secure phone number
- **邮件安全 (Email Security)**: 邮件安全, email security, 垃圾邮件, spam, 邮件被标记, email marked as spam, SPF, DKIM, DMARC, 反垃圾, anti-spam, 发送受限, sending restricted, 信誉度, reputation

## 通用信息

### 控制台访问 (Console Access)
- **管理控制台 URL**: https://mail.aliyun.com  
- **登录方式**: Use your Alibaba Cloud account or domain administrator credentials.
- **导航提示**: After login, select your domain to access mailbox settings, user management, security policies, and diagnostic tools.

### 故障排查通用建议 (General Troubleshooting Tips)
- Always verify **domain DNS records** (especially MX, SPF, DKIM) when facing delivery or spam issues.
- Check **mailbox storage quota** if new emails aren’t arriving.
- For login issues, confirm your **IP address isn’t blacklisted** and that **two-step verification** is properly configured.
- Webmail problems often relate to **browser compatibility** or **HTTPS certificate errors**—try incognito mode or another browser.

## 常见问题

**Q1: 我应该使用控制台还是联系技术支持来解决问题？**  
A: Use the **guide skill** (`alimail-email_management`) for routine tasks like user management or policy setup. Use **troubleshooting skills** for errors, delivery failures, or access issues. If self-help fails, contact Alibaba Cloud support with diagnostic details.

**Q2: 为什么我配置了MX记录但仍收不到邮件？**  
A: MX record correctness is necessary but not sufficient. Also check: (1) firewall or ISP blocking port 25/587, (2) recipient mailbox full, (3) email marked as spam. Use the **邮件投递 (Email Delivery)** troubleshooting skill for step-by-step diagnosis.

**Q3: 忘记密码且无法通过手机验证怎么办？**  
A: If you’ve lost access to your security phone and can’t answer security questions, domain administrators can reset your password via the **控制台 (console)**. End users without admin help should use the **账户安全 (Account Security)** skill to explore recovery options.

**Q4: 邮件被对方标记为垃圾邮件，如何解决？**  
A: This involves sender reputation and email authentication. Ensure SPF, DKIM, and DMARC are correctly published in DNS. Avoid spammy content. Use the **邮件安全 (Email Security)** skill to prevent future spam marking.

**Q5: 控制台里找不到某个设置选项？**  
A: Some features are only available to **domain administrators**, not regular mailbox users. Confirm your role in the **用户管理** section of the console. If you’re an admin and still can’t find it, refer to the **邮件管理 guide skill** for navigation guidance.