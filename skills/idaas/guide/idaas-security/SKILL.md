---
name: idaas-security
description: |
  This guide covers step-by-step console operations for configuring security features in IDaaS, with a focus on enabling secondary authentication (2FA/MFA) using text message verification codes. It includes navigation paths, prerequisites, UI interactions, and form guidance for administrators managing application-level security settings.
  Trigger: 控制台,console,操作,界面,管理台,dashboard,页面,security,MFA,2FA,secondary auth,authentication,二次认证,多因素认证,短信验证,安全设置,IDaaS,应用配置,登录安全,身份验证
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [配置用户认证方式](../../intent/idaas-configure-authentication/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# IDaaS 安全 (Security) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 启用二次认证 (Enable Secondary Authentication) | Console > IDaaS > Applications > Application List > Configure Secondary Authentication | Text message gateway configured in IDaaS, Short Message Service activated in Cloud Communications | Enable SMS-based secondary authentication for an application to enhance login security |

## 操作步骤

### 启用二次认证 (Enable Secondary Authentication)

**Navigation**: Console > IDaaS > Applications > Application List > Configure Secondary Authentication

**Prerequisites**:
- Text message gateway configured in IDaaS
- Short Message Service activated in Cloud Communications

**Steps**:

1. Select an application from the **Application List**  
   - Element: **Application List** (table) — main content area  
   - Notes: Ensure the target application is visible in the list; use search or filters if needed

2. Click the **Configure Secondary Authentication** button for the selected application  
   - Element: **Configure Secondary Authentication** (button) — right side of the application row  
   - Notes: This action opens the secondary authentication configuration panel for the chosen application

**Form Fields** (if applicable):

*No form fields are presented in this operation based on current documentation. Configuration relies on pre-existing SMS gateway setup.*

## 常见问题

Q: Where can I find the "Configure Secondary Authentication" option?
A: After navigating to Console > IDaaS > Applications > Application List, locate your target application in the table. The "Configure Secondary Authentication" button appears on the right side of the corresponding row.

Q: What must be set up before enabling secondary authentication via SMS?
A: You must have already configured a text message gateway within IDaaS and activated Alibaba Cloud’s Short Message Service (SMS) under Cloud Communications.

Q: Can I enable secondary authentication for multiple applications at once?
A: No, the current console interface requires you to configure secondary authentication individually for each application by selecting it from the Application List and clicking the configuration button.

Q: What happens after secondary authentication is enabled?
A: Users logging into the application will be required to enter a username and password first, then provide a one-time verification code sent via SMS to complete login and receive a logon token.

Q: Do I need special permissions to access the secondary authentication settings?
A: Yes, you need administrative privileges for the IDaaS instance and sufficient RAM permissions to manage application configurations and security policies.