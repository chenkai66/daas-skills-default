---
name: alimail-email_management
description: |
  This guide covers step-by-step console operations for accessing and navigating the Alibaba Mail domain administration platform. It includes region-specific login procedures for administrators (postmaster) to manage email domains and access webmail interfaces. The guide is intended for UI-based interactions only—no API or CLI usage is included.
  Trigger: 控制台,console,操作指南,user guide,管理平台,admin platform,域名管理,domain management,邮箱设置,mailbox settings,界面操作,UI operation,管理台,dashboard,配置向导,setup wizard,管理员操作,admin operations,邮箱管理,email management,访问平台,access platform,域控台,domain console,邮箱配置,mailbox configuration,用户管理,user management,邮件策略,email policy,控制面板,control panel
---

# Alibaba Mail 邮件管理 (Email Management) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 访问域名管理平台 (Access Domain Admin Platform) | Console > Alibaba Mail > Domain Admin Platform | Administrator account (postmaster) credentials | Log in to the domain admin console using region-specific URLs based on your edition and location |

## 操作步骤

### 访问域名管理平台 (Access Domain Admin Platform)

**Navigation**: Console > Alibaba Mail > Domain Admin Platform

**Prerequisites**:
- Administrator account (postmaster) credentials

**Steps**:

1. Navigate to the appropriate **domain admin platform** login page based on your region and edition.
   - Element: **domain admin platform** (link) — main content area
   - Notes: Use the correct URL: standard edition uses https://qiye.aliyun.com/; domestic China edition uses https://mail.xc.aliyun.com/; international regions include https://mail.sg.aliyun.com/ (Singapore), https://mail.de.alibabacloud.com/ (Germany), etc.

2. After logging into the domain admin platform, you may also access the user-facing email interface via the **webmail** link if needed.
   - Element: **webmail** (link) — main content area
   - Notes: Select the region-matching webmail URL (e.g., https://mail.sg.aliyun.com/ for Singapore users). This step is optional and only required if you need to test or access end-user mailboxes.

**Form Fields**: None

## 常见问题

Q: Where can I find the correct login URL for my Alibaba Mail domain admin platform?
A: The URL depends on your service edition and geographic region. Standard edition uses https://qiye.aliyun.com/. Domestic China deployments use https://mail.xc.aliyun.com/. International regions have dedicated URLs such as https://mail.sg.aliyun.com/ (Singapore) or https://mail.de.alibabacloud.com/ (Germany).

Q: What account do I need to access the domain admin platform?
A: You must use the administrator account, typically the postmaster account created during domain setup. Regular user accounts cannot access the domain admin platform.

Q: Can I switch between regions after logging in?
A: No. Each region has a separate deployment and authentication system. You must use the URL corresponding to the region where your domain was provisioned.

Q: Is the webmail interface the same as the domain admin platform?
A: No. The domain admin platform (e.g., qiye.aliyun.com) is for managing domains, users, and policies. Webmail (e.g., mail.sg.aliyun.com) is the end-user email client for reading and sending messages.

Q: Do I need additional permissions beyond the postmaster account to perform email management tasks?
A: The postmaster account has full administrative privileges by default. No additional permissions are required to manage domains, users, or email settings in the console.