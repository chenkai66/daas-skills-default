---
name: cas-monitoring
description: |
  This guide covers step-by-step console operations for configuring domain name monitoring notifications in Certificate Management Service (CAS). It explains how to enable and customize alerts for SSL certificate expiration and incomplete certificate chains via email, text message, DingTalk, WeCom, Lark, or internal messaging. Users can manage notification settings through the web-based management dashboard.
  Trigger: 控制台,console,操作,界面,管理台,dashboard,页面,certificate monitoring,domain monitoring,notification,alert,expiration alert,certificate expiry,domain expiry,monitoring setup,SSL certificate expiration,incomplete certificate chain,anomaly notification,contact configuration,notification method
---

# Certificate Management Service 证书监控 (Certificate Monitoring) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 配置域名监控通知 (Configure Domain Name Monitoring Notifications) | Console > Certificate Management Service > Domain Name Monitoring > Configure Notifications | 无 | Set up alert notifications for SSL certificate expiration or incomplete certificate chains using multiple channels. |

## 操作步骤

### 配置域名监控通知 (Configure Domain Name Monitoring Notifications)

**Navigation**: Console > Certificate Management Service > Domain Name Monitoring > Configure Notifications

**Prerequisites**:
- None

**Steps**:

1. Navigate to the **Domain Name Monitoring** tab  
   - Element: **Domain Name Monitoring** (tab) — located in the top navigation panel  
   - Notes: This tab displays all monitored domain names and their certificate status.

2. Locate the target domain name in the list and click the **Edit** button in the operating column  
   - Element: **Edit** (button) — appears in the main content area under the "Actions" column for each domain  
   - Notes: Ensure you select the correct domain for which you want to configure notifications.

3. In the right-side configuration panel, turn on the **Enable Notifications** toggle to activate alerting  
   - Element: **Enable Notifications** (toggle) — located at the top of the right-side panel  
   - Notes: The panel includes fields for Contact, Notification Method, and Anomaly Time. Enabling this toggle is required to proceed with configuration.

4. Fill in the notification settings and click **Confirm** to save changes  
   - Element: **Confirm** (button) — positioned at the bottom of the right-side panel  
   - Notes: After clicking Confirm, the system saves your settings immediately. A success message may appear briefly.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Contact | text_input | No | — | Specifies the person or team responsible for receiving notifications. |
| Notification Method | dropdown | Yes | Email, Text Message, Internal Message, DingTalk, WeCom, Lark | Selects the preferred method for receiving alerts about domain anomalies. |
| Anomaly Time | dropdown | Yes | Immediately, Within 1 hour, Within 6 hours, Within 24 hours | Defines when the notification should be sent after an anomaly is detected. |

## 常见问题

Q: Where can I find the option to configure notifications for a specific domain?
A: Go to Console > Certificate Management Service > Domain Name Monitoring, then click the **Edit** button in the Actions column next to your domain.

Q: What happens if I don’t specify a Contact in the notification settings?
A: The notification will still be sent via the selected method, but without a named recipient. It’s recommended to include a contact for accountability.

Q: Can I change the notification method after saving the configuration?
A: Yes. Return to the Domain Name Monitoring page, click **Edit** for the domain, update the **Notification Method** dropdown, and click **Confirm** again.

Q: Do I need special permissions to configure domain monitoring notifications?
A: You need write or management permissions for the Certificate Management Service in your Alibaba Cloud account. Read-only users cannot modify notification settings.

Q: Are notifications sent automatically once enabled, or do I need to trigger them manually?
A: Notifications are sent automatically when an anomaly (e.g., certificate expiration or incomplete chain) is detected, based on your configured **Anomaly Time** setting. No manual triggering is required.