---
name: alimail-service
description: |
  This troubleshooting guide helps users diagnose and resolve common issues with Alibaba Mail 邮件服务 (Email Service), including email sending failures, login page access problems, DNS configuration errors, account disablement, mailbox expiration, and network connectivity issues. It provides step-by-step solutions based on official documentation for error messages such as "Your email account is disabled" and "The resolution record of mail.abc.com is not added to the DNS server." Use this guide when encountering service unavailability, page load failures, or email delivery errors.
  Trigger: 问题,troubleshoot,error,错误,排查,FAQ,诊断,邮件服务,email service,登录页面,login page,webmail,网页邮箱,无法打开,cannot open,服务不可用,service unavailable,邮箱访问,email access,页面加载失败,page load failure,mail.abc.com,域名访问,domain access
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [解决邮件发送失败的问题](../../intent/alimail-resolve-failure/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# Alibaba Mail 邮件服务 (Email Service) Troubleshooting Guide

## 问题索引 (Problem Index)

| 问题 | 症状 | 严重程度 | 解决方案概要 |
|------|------|---------|------------|
| Webmail Email Sending Failure | Error: `Your email account is disabled` or `Mailbox has expired` | High | Re-enable account via postmaster or submit support ticket |
| Login Page Access Failure | Error: `The resolution record of mail.abc.com is not added to the DNS server.` | High | Add DNS record or use alternative login URL temporarily |
| Persistent Login Page Load Failure | Error: `You are still unable to open the page after the DNS record has been added.` | Medium | Restart router or open ticket via Alibaba Cloud console |

## 问题详解 (Problem Details)

### Problem 1: Webmail Email Sending Failure

**症状 (Symptoms)**
- Error message: `Your email account is disabled`
- Error message: `Mailbox has expired`
- Behavior: User cannot send emails through the webmail interface; compose window may fail to submit or return an error immediately
- Context: Typically occurs after account inactivity, domain renewal lapse, or administrative action by the organization’s postmaster

**原因 (Root Cause)**
- The email account has been disabled by the postmaster due to policy violations, non-payment, or security concerns
- The mailbox subscription has expired because the associated domain or enterprise email package was not renewed
- No notification email was received, or the user missed the alert about impending disablement

**解决方案 (Solution)**
1. Check your inbox (including spam/junk folders) for any notification emails regarding account disablement or expiration.
2. If you find a notification, contact your organization’s **postmaster** to request re-enabling of the email account.
3. If no notification was received and the issue persists:
   - Log in to the [Alibaba Cloud Console](https://account.aliyun.com) using your member account.
   - Navigate to **Support > Submit Ticket**.
   - Provide the exact error message, your email address, and the time the issue started.

**验证 (Verification)**
- After the account is re-enabled, attempt to send a test email via webmail.
- Expected behavior: Email sends successfully without error, and recipient receives the message.

### Problem 2: Login Page Access Failure Due to Missing DNS Record

**症状 (Symptoms)**
- Error message: `The resolution record of mail.abc.com is not added to the DNS server.`
- Behavior: Browser fails to load the custom login page (e.g., `https://mail.abc.com`) with connection timeout or DNS error
- Context: Occurs when setting up a custom domain for Alibaba Mail but DNS configuration is incomplete

**原因 (Root Cause)**
- The required DNS MX or CNAME record for `mail.abc.com` has not been added to the domain’s DNS zone file
- DNS changes were made but have not yet propagated globally (though the error message specifically indicates absence, not propagation delay)

**解决方案 (Solution)**
1. Contact your organization’s **postmaster** or domain administrator.
2. Request that they add the correct DNS resolution record for `mail.abc.com` as specified in the Alibaba Mail setup documentation.
3. As a temporary workaround, access the standard Alibaba Mail login portal at:
   - `https://mail.mxhichina.com`  
     or  
   - `https://qiye.aliyun.com`

**验证 (Verification)**
- After DNS record is added and propagated (typically within 10–30 minutes), visit `https://mail.abc.com` in a browser.
- Expected behavior: Login page loads successfully with Alibaba Mail branding and login form.

### Problem 3: Login Page Still Unreachable After DNS Configuration

**症状 (Symptoms)**
- Error message: `You are still unable to open the page after the DNS record has been added.`
- Behavior: Custom login URL (`mail.abc.com`) remains inaccessible despite confirmed DNS record presence
- Context: Occurs after DNS setup but before full network or local cache refresh

**原因 (Root Cause)**
- Local DNS cache or ISP resolver is serving stale records
- Home/office router is caching old DNS responses
- Network-level filtering or firewall blocking access to the mail server

**解决方案 (Solution)**
1. **Restart your router** to clear its DNS cache and obtain fresh records from upstream resolvers.
2. Flush local DNS cache:
   - On Windows: Open Command Prompt and run:
     ```bash
     ipconfig /flushdns
     ```
   - On macOS: Run in Terminal:
     ```bash
     sudo dscacheutil -flushcache; sudo killall -HUP mDNSResponder
     ```
3. If the issue persists:
   - Log in to the [Alibaba Cloud Console](https://account.aliyun.com) using your member account.
   - Go to **Support > Submit Ticket**.
   - Request network diagnostics to verify server-side accessibility of your mail domain.

**验证 (Verification)**
- After restarting the router and flushing DNS, try accessing `https://mail.abc.com`.
- Expected behavior: Page loads without error. Alternatively, confirm resolution using:
  ```bash
  nslookup mail.abc.com
  ```
  Output should return an IP address belonging to Alibaba Mail infrastructure.

## 常见问题 (FAQ)

**Q: How do I check if my email account is disabled or expired?**  
A: Attempt to log in to webmail. If you see the error `Your email account is disabled` or `Mailbox has expired`, your account is inactive. Check your inbox for prior notifications, or contact your postmaster.

**Q: What DNS records are required for mail.abc.com to work?**  
A: You must configure a CNAME record pointing `mail.abc.com` to `mail.mxhichina.com` (or as specified in your Alibaba Mail domain setup guide). MX records are for inbound mail delivery and do not affect login page access.

**Q: Can I access my email if mail.abc.com is down?**  
A: Yes. Use the universal login URLs: `https://mail.mxhichina.com` or `https://qiye.aliyun.com`. These bypass custom domain dependencies and provide full webmail functionality.

**Q: How long does DNS propagation take after adding the record?**  
A: Typically 10–30 minutes for Alibaba Mail services, though global propagation can take up to 48 hours. However, local access often works much sooner after cache refresh.

**Q: Who is the postmaster, and how do I contact them?**  
A: The postmaster is the administrator of your organization’s Alibaba Mail domain (usually your IT department or cloud account owner). They manage user accounts, DNS settings, and service renewals. Reach out internally or check your company’s IT support channel.