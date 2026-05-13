---
name: alimail-management
description: |
  This troubleshooting guide helps users diagnose and resolve common issues with Alibaba Mail email management, including problems receiving emails, missing messages in the inbox, mailbox capacity limits, and unintended email deletion after POP3 configuration. It covers client-side and server-side diagnostics, rule misconfigurations, spam filtering, and storage constraints.
  Trigger: 问题,troubleshoot,error,错误,排查,FAQ,诊断,邮件管理,email management,收不到邮件,cannot receive emails,邮件丢失,missing email,邮箱空间,mailbox space,邮箱容量,mailbox capacity,POP3配置,POP3 setup,邮件删除,email deletion,找不到邮件,cannot find email,邮件不在收件箱,email not in inbox,协议设置,protocol configuration,邮件同步,email sync,历史邮件,previous emails,邮箱使用,mailbox usage,邮件存储,email storage,邮件归档,email archiving,邮件过滤,email filtering
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [排查邮件未收到的问题](../../intent/alimail-troubleshoot-received/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# Alibaba Mail 邮件管理 (Email Management) Troubleshooting Guide

## 问题索引 (Problem Index)

| 问题 | 症状 | 严重程度 | 解决方案概要 |
|------|------|---------|------------|
| Cannot receive emails despite successful DNS resolution | `cannot receive emails`, `failure may have occurred due to a network or mail server issue` | High | Check receiving rules, spam filters, blacklist, and whitelist settings |
| Email missing from Inbox folder | Expected email not visible in Inbox | Medium | Search by subject and review receiving rules that may redirect emails |
| Mailbox full prevents new email reception | `Cannot receive emails despite proper resolution and network` | High | Delete unnecessary emails and verify mailbox usage via avatar icon |
| Emails disappear after POP3 client setup | `all emails on Webmail are deleted`, `the result indicates these emails are deleted by the POP protocol` | High | Enable "Leave a copy on server" in client and set server-side deletion policy to "Not Allowed" |

## 问题详解 (Problem Details)

### Problem 1: Cannot Receive Emails Despite Successful DNS Resolution

**症状 (Symptoms)**
- Error message: `cannot receive emails`
- Behavior: User can send emails but receives none, even from known senders like QQ or NetEase
- Context: Occurs after confirming DNS records (MX, SPF) are correctly configured and network connectivity is functional

**原因 (Root Cause)**
- Incoming emails are being blocked or redirected by:
  - Receiving rules that auto-delete or move messages
  - Anti-spam system classifying legitimate emails as junk
  - Sender address listed in the user's blacklist
  - Missing sender in whitelist when strict filtering is enabled

**解决方案 (Solution)**
1. Send a test email from an external account (e.g., QQ Mail or NetEase) to verify delivery attempt.
2. Navigate to **Settings > Receiving Rules** and disable or adjust any rules that might block or redirect incoming mail.
3. Go to **Settings > Blacklist** and remove any unintended blocked addresses.
4. Open the **Junk Email** folder and locate the missing message; click the **Trust** button to move it to Inbox and add sender to whitelist.
5. Access **Settings > Whitelist** and click **Add to Whitelist** to explicitly allow critical senders.

**验证 (Verification)**
- After applying fixes, send another test email.
- Confirm the message appears in the **Inbox** (not Junk or other folders).
- Expected behavior: Email arrives within 1–2 minutes with no manual intervention required.

### Problem 2: Email Missing from Inbox Folder

**症状 (Symptoms)**
- Behavior: An expected email does not appear in the Inbox folder
- Context: Sender confirms successful delivery; recipient has no obvious filtering rules

**原因 (Root Cause)**
- Active receiving rules may automatically route emails to custom folders based on sender, subject, or keywords.
- User may have manually moved or archived the message without recall.

**解决方案 (Solution)**
1. Use the search bar at the top of the mailbox interface and search by **email subject** or **sender address**.
2. If found in another folder (e.g., "Projects", "Newsletters"), drag it back to Inbox if needed.
3. Review all active rules under **Settings > Receiving Rules**:
   - Look for conditions matching the missing email’s attributes
   - Temporarily disable suspicious rules to test impact
4. If no rule explains the behavior, check **Deleted Items** and **Archive** folders.

**验证 (Verification)**
- After rule adjustment, request a re-send of the email.
- Confirm it lands directly in the Inbox without manual search.
- Expected outcome: Email appears in primary view upon arrival.

### Problem 3: Mailbox Full Prevents New Email Reception

**症状 (Symptoms)**
- Error message: `Cannot receive emails despite proper resolution and network`
- Behavior: Incoming emails bounce or are silently dropped; sending still works
- Context: User has accumulated large attachments or old messages over time

**原因 (Root Cause)**
- The mailbox has reached its total storage capacity.
- Alibaba Mail blocks new incoming messages when used space equals or exceeds allocated quota.

**解决方案 (Solution)**
1. Click the **avatar icon** in the upper-right corner of the webmail interface.
2. View the **mailbox usage** indicator (e.g., "4.8 GB / 5 GB used").
3. If near or at capacity:
   - Go to **Inbox**, **Sent**, and **Archive** folders
   - Select and delete large or unnecessary emails (especially those with attachments)
   - Empty the **Deleted Items** folder to reclaim space immediately
4. Optionally, use **Search** to find emails with large attachments: `has:attachment larger:10M`

**验证 (Verification)**
- After cleanup, check the usage indicator again—ensure free space is available (e.g., <90% used).
- Send a test email from an external account.
- Expected result: Email arrives successfully within normal delivery time.

### Problem 4: Emails Disappear After POP3 Client Configuration

**症状 (Symptoms)**
- Error message: `all emails on Webmail are deleted`
- Behavior: After setting up Outlook (or similar) with POP3, historical emails vanish from Alibaba Mail web interface
- Context: User configures POP3 to download mail to desktop client

**原因 (Root Cause)**
- By default, POP3 clients **delete messages from the server** after downloading unless instructed otherwise.
- Additionally, Alibaba Mail’s server-side setting **"Receiving Software Delete Letter"** may be set to **Allowed**, permitting client-initiated deletions.

**解决方案 (Solution)**
1. **In Outlook (or other client):**
   - Go to Account Settings > More Settings > Advanced
   - Check the box: **"Leave a copy of messages on the server"**
   - (Optional) Set retention period (e.g., "Remove from server after 30 days")
2. **In Alibaba Mail Webmail:**
   - Click **Settings** in the upper-right corner
   - Select **Mailbox Settings** from dropdown
   - Navigate to **POP Settings** in left panel
   - Find **"Receiving Software Delete Letter"** dropdown
   - Change value from **"Allowed"** to **"Not Allowed"**

```text
Console path: Settings > Mailbox Settings > POP Settings > Receiving Software Delete Letter
```

**验证 (Verification)**
- After updating both client and server settings, send a new test email.
- Verify it appears in **both** the desktop client **and** the webmail Inbox.
- Expected behavior: Server retains all messages regardless of client download activity.

## 常见问题 (FAQ)

**Q: How do I check if my mailbox is full?**  
A: Click your avatar icon in the upper-right corner of the Alibaba Mail web interface. A usage bar will display your current storage consumption (e.g., "3.2 GB / 5 GB"). If usage is near 100%, you must delete emails to receive new ones.

**Q: What permissions or settings are required to manage email rules and filters?**  
A: Any user with access to their Alibaba Mail account can manage personal settings including receiving rules, blacklist, whitelist, and POP3 configurations via the **Settings** menu. No admin privileges are needed for individual mailbox adjustments.

**Q: Why do some legitimate emails go to Junk Email?**  
A: Alibaba Mail’s anti-spam system may flag messages based on content, sender reputation, or lack of authentication (e.g., missing DKIM/SPF). To prevent this, ask senders to authenticate properly, and always click **Trust** on legitimate messages in the Junk folder to train the filter.

**Q: Can I recover emails deleted by a POP3 client?**  
A: Only if they were backed up elsewhere. Once a POP3 client deletes messages from the server (and "Leave a copy" was not enabled), they are permanently removed from Alibaba Mail. Always enable server retention before initial POP3 setup.

**Q: How do I ensure all my devices stay synchronized with my emails?**  
A: Use IMAP instead of POP3 for multi-device access. IMAP keeps messages on the server and syncs read/unread status, folders, and deletions across all clients. POP3 is designed for single-client download and is not recommended for synchronization.