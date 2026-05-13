---
name: pai-alerting
description: |
  This guide covers step-by-step console operations for configuring event notifications in Platform for AI (PAI), including setting up alerts for DLC jobs, Flow tasks, DSW instances, and model version status changes. It explains how to activate EventBridge, grant permissions, create event rules, and configure notification targets such as DingTalk, WeCom, Lark, HTTP/HTTPS webhooks, voice calls, text messages, and email.
  Trigger: 控制台,console,操作,界面,管理台,dashboard,页面,事件通知,event notification,configure notifications,告警通知,alerting,notification setup,PAI console,EventBridge,workspace configuration
---

# Platform for AI (PAI) 告警通知 (Alerting) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 配置事件通知 (Configure Event Notifications) | Console > PAI Workspace > Workspace Details > Configuration > Event Notification | Activate EventBridge, Grant PAI access to cloud resources, Create a custom policy for RAM users (optional) | Set up notification rules for system events from Flow tasks, DLC jobs, models, and DSW instances |

## 操作步骤

### 配置事件通知 (Configure Event Notifications)

**Navigation**: Console > PAI Workspace > Workspace Details > Configuration > Event Notification

**Prerequisites**:
- Activate EventBridge
- Grant PAI access to cloud resources
- Create a custom policy for RAM users (optional)

**Steps**:

1. Go to **Workspace Details**
   - Element: **Workspace Details** (link) — upper-right corner
   - Notes: Ensure you are in the correct Alibaba Cloud account and region

2. Select a PAI workspace
   - Element: **workspace name** (dropdown) — upper-right corner
   - Notes: The selected workspace must already exist

3. Click on **Configure Event Notification**
   - Element: **Configure Event Notification** (button) — upper-right corner
   - Notes: This opens the Event Notification Configuration tab

4. Click **Activate for Free** to activate EventBridge
   - Element: **Activate for Free** (button) — Event Notification Configuration tab
   - Notes: Required only if EventBridge is not already activated in your account

5. Click **Grant Permissions** to create the service-linked role
   - Element: **Grant Permissions** (button) — Event Notification Configuration tab
   - Notes: This grants PAI the necessary permissions to send events via EventBridge

6. Click **Create Event Rule** to create a new rule
   - Element: **Create Event Rule** (button) — Event Notification Configuration tab
   - Notes: After clicking, a configuration form appears for defining the event rule

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Event Source | dropdown | Yes | Flow task, DLC job, Model, DSW instance | Select the event source to monitor |
| Event Types | checkbox | Yes | Task Failed, Task Finished, Job progress, Automatic fault tolerance, Job timeout, Other events, Model version approved for deployment, Model version status changed, Instance status changes, Image saving, Instance shutdown | Select the event types to monitor |
| Event Target | dropdown | Yes | DingTalk notification, WeCom notification, Lark notification, HTTP/HTTPS, Voice call, Text message, Email | Select the delivery method for notifications |
| Webhook | text_input | Yes | — | Enter the webhook URL for the selected event target |
| Signing Key | text_input | Yes | — | Enter the signing key for the selected event target |

**Notes**:
- If **HTTP/HTTPS** is selected as the Event Target, both **Webhook** and **Signing Key** must be provided.
- For DingTalk, WeCom, or Lark notifications, the webhook and signing key must be obtained from the respective collaboration platform.
- After submitting the form, the event rule takes effect immediately. Test by triggering a monitored event.

## 常见问题

Q: Where can I find the Event Notification settings in the PAI console?
A: Navigate to Console > PAI Workspace > Workspace Details > Configuration > Event Notification. You must first select a workspace from the upper-right dropdown.

Q: What happens if I don’t activate EventBridge before configuring notifications?
A: The **Activate for Free** button will appear. You must click it to enable EventBridge, which is required for PAI to deliver event notifications.

Q: Can I modify an event rule after it’s created?
A: Yes. Return to the Event Notification Configuration tab, locate your rule in the list, and use the edit or delete options provided next to the rule entry.

Q: Do I need special permissions to configure event notifications?
A: Yes. Your RAM user must have permissions to manage EventBridge rules and assume the service-linked role. Administrators can attach a custom policy if needed.

Q: Why are Webhook and Signing Key required for all notification types?
A: These fields are only used when **HTTP/HTTPS** is selected as the Event Target. However, the console currently requires them for all targets—ensure you provide valid values matching your chosen notification channel (e.g., from DingTalk robot settings).