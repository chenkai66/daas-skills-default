---
name: alimail-delivery
description: |
  This troubleshooting guide helps users diagnose and resolve common issues related to Alibaba Mail email delivery, including failure to receive emails despite successful DNS resolution, MX record misconfiguration, email bounce due to rate limiting, and delivery rejection. It covers symptoms such as "email not received", "sending too frequently", and "delivery failure", and provides actionable steps for verification, root cause analysis, and resolution.  
  Trigger: 问题,troubleshoot,error,错误,排查,FAQ,诊断,邮件投递,email delivery,无法接收邮件,cannot receive email,投递失败,delivery failure,MX记录,MX record,邮件退回,email bounce,发送频率,sending frequency,频率限制,rate limit,投递问题,delivery issue,邮件未收到,email not received,解析成功但收不到,resolution successful but no email,邮件发送被拒,email sending rejected,投递诊断,delivery diagnosis,邮件路由,email routing,SMTP问题,SMTP issue,邮件队列,mail queue
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是以下路径选择 skill 的一种实现路径。如果你不确定该用哪条路径，先查看对应的 routing skill：

> - [解决邮件发送失败的问题](../../intent/alimail-resolve-failure/SKILL.md)
> - [排查邮件未收到的问题](../../intent/alimail-troubleshoot-received/SKILL.md)


# Alibaba Mail 邮件投递 (Email Delivery) Troubleshooting Guide

## 问题索引 (Problem Index)

| 问题 | 症状 | 严重程度 | 解决方案概要 |
|------|------|---------|------------|
| MX记录配置错误 | Can send emails but cannot receive emails | High | Verify and correct MX record pointing to Alibaba Mail servers |
| 解析成功但收不到邮件 | Resolution successful but no email received | Medium | Check mailbox rules, spam folder, anti-spam settings, and sender-side logs |
| 邮件发送频率超限 | Error: `too frequently sending` or `much too frequently sending` | Medium | Reduce sending frequency and volume; wait before retrying |
| 已发送邮件未送达收件人 | Confirmed sent but recipient never receives it | High | Collect sender/recipient/subject/time details and open a support ticket |

## 问题详解 (Problem Details)

### Problem 1: MX记录配置错误 (Incorrect MX Record Configuration)

**症状 (Symptoms)**
- Error message: `Can send emails but cannot receive emails`
- Behavior: User can send outbound emails successfully but receives no inbound messages
- Context: Typically occurs after domain setup or DNS migration

**原因 (Root Cause)**
- The domain’s MX (Mail Exchange) record is not correctly configured to point to Alibaba Mail’s mail servers
- Without proper MX records, external mail servers do not know where to deliver incoming emails for the domain

**解决方案 (Solution)**
1. Log in to your DNS provider’s management console (e.g., Alibaba Cloud DNS)
2. Locate the MX record for your domain
3. Ensure the MX record value matches Alibaba Mail’s required format:
```text
   mx.<your-domain>.alibaba-mail.com
   ```
   with priority typically set to `10`
4. Save the DNS changes and allow up to 48 hours for global propagation (though usually faster)

**验证 (Verification)**
- Use a public DNS lookup tool (e.g., `dig` or online MX checker):
  ```bash
  dig MX your-domain.com
  ```
- Expected output should include Alibaba Mail MX hosts (e.g., `mx.your-domain.alibaba-mail.com`)
- Send a test email from an external account (e.g., Gmail) and confirm receipt

---

### Problem 2: 解析成功但收不到邮件 (Email Not Received Despite Successful DNS Resolution)

**症状 (Symptoms)**
- Behavior: Domain resolves correctly, but user still does not receive expected emails
- Context: Occurs even when MX records are valid and sender reports successful delivery

**原因 (Root Cause)**
- Local mailbox filtering rules (e.g., auto-forwarding, deletion rules)
- Anti-spam settings blocking legitimate mail
- Email delivered to Spam/Junk folder
- Sender’s mail server encountered transient failure or used incorrect routing

**解决方案 (Solution)**
1. Check the **Spam/Junk folder** in Alibaba Mail web interface
2. Review **mailbox receiving rules**:
   - Go to Alibaba Mail Settings → Mail Rules → Receiving Rules
   - Disable or adjust any rule that might discard or redirect incoming mail
3. Verify **anti-spam configuration**:
   - Navigate to Settings → Security → Anti-spam
   - Ensure legitimate senders are not on the blacklist; consider adding them to the whitelist
4. Ask the sender to:
   - Confirm the exact recipient address was used
   - Check their own mail logs for delivery status or bounce messages

**验证 (Verification)**
- Have the sender resend a test email with a unique subject line
- Monitor Inbox, Spam, and Trash folders for the message
- If still missing, proceed to Problem 4 (support escalation)

---

### Problem 3: 邮件发送频率超限 (Email Sending Rate Limit Exceeded)

**症状 (Symptoms)**
- Error message: `too frequently sending`
- Error message: `much too frequently sending`
- Error message: `currently unexpected sending`
- Behavior: Emails are rejected or bounced during sending attempts
- Context: Occurs when sending bulk emails or automated messages rapidly

**原因 (Root Cause)**
- Alibaba Mail enforces per-account and per-domain (for free domains) sending frequency thresholds to prevent abuse
- Exceeding these undisclosed limits triggers automatic rejection

**解决方案 (Solution)**
1. Immediately **stop sending emails** from the affected account
2. **Reduce sending frequency**: space out email sends over time (e.g., 1 email per minute instead of bursts)
3. **Decrease volume**: avoid sending large batches; split into smaller groups with delays
4. Wait at least **1–2 hours** before attempting to send again
5. For business needs requiring high-volume sending, consider upgrading to a paid Alibaba Mail plan with higher quotas

**验证 (Verification)**
- After waiting and reducing rate, send a single test email
- Confirm it is delivered without error
- Gradually increase volume while monitoring for reoccurrence

---

### Problem 4: 已发送邮件未送达收件人 (Sent Email Not Delivered to Recipient)

**症状 (Symptoms)**
- Behavior: Sender confirms email was sent successfully from Alibaba Mail, but recipient never receives it
- No bounce message returned to sender
- Context: Critical communication missing; no obvious local filtering

**原因 (Root Cause)**
- Potential intermediate mail server failure
- Silent dropping due to reputation or content filtering
- Internal Alibaba Mail delivery queue issue (rare)

**解决方案 (Solution)**
1. Gather the following information:
   - Sender email address
   - Recipient email address
   - Exact email subject line
   - Date and time of sending (with timezone)
2. Open a **support ticket** via Alibaba Cloud Console:
   - Go to Support Center → Submit Ticket
   - Select service: **Alibaba Mail**
   - Provide all four data points above in the description
3. Do not attempt repeated resends, as this may worsen rate-limiting

**验证 (Verification)**
- Alibaba Cloud support will investigate delivery logs and provide findings
- Resolution typically involves backend log analysis and potential queue reprocessing

## 常见问题 (FAQ)

**Q: How do I check if my MX records are correctly configured for Alibaba Mail?**  
A: Use the `dig` command in terminal: `dig MX your-domain.com`. The answer section should list MX records ending with `.alibaba-mail.com` and have a valid priority (e.g., 10). You can also use online tools like MXToolbox.

**Q: What should I do if I’m not receiving emails but my MX records are correct?**  
A: First check your Spam folder. Then review your mailbox’s receiving rules and anti-spam settings in Alibaba Mail Settings. Ensure no filters are discarding messages. Also ask the sender to verify they used the correct address and check for bounce notifications.

**Q: Why am I getting “too frequently sending” errors even when sending just a few emails?**  
A: Alibaba Mail applies strict rate limits, especially on free domain accounts. These limits are per account and sometimes per domain. Even small bursts can trigger the restriction. Always send emails gradually and avoid automation without throttling.

**Q: How long does it take for MX record changes to take effect?**  
A: DNS propagation typically takes 5 minutes to 48 hours, though most changes reflect within 10–30 minutes. Use `dig` or online checkers to confirm global propagation before testing email reception.

**Q: When should I contact Alibaba Cloud support for email delivery issues?**  
A: Contact support when you’ve confirmed the email was sent successfully, MX records are correct, local filters are ruled out, and the recipient still hasn’t received the message—especially for time-sensitive communications. Always include sender, recipient, subject, and timestamp.