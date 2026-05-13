---
name: idaas-resource
description: |
  This guide covers console operations for managing IDaaS instances and resources, with a focus on configuring balance alerting policies, contact settings, and SMS brute-force protection. It provides step-by-step instructions for navigating the IDaaS management dashboard to set up notifications when compute unit (CU) balance falls below a threshold, manage alert contacts, and enforce message limits for verification codes.
  Trigger: 控制台,console,操作,界面,管理台,dashboard,页面,资源管理,resource management,余额告警,balance alert,用量监控,usage monitoring,配额,quota,预算,budget,消费,spending,账单,billing,预警,alert
---

# IDaaS 实例与资源管理 (Instance and Resource Management) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 余额告警 (Balance Alerting) | Console > IDaaS > Balance Alerting | A resource plan must be created; Contacts with valid mobile numbers and email addresses must be added | Configure alerts triggered when CU balance drops below a threshold, including notification contacts and SMS protection settings |

## 操作步骤

### 余额告警 (Balance Alerting)

**Navigation**: Console > IDaaS > Balance Alerting

**Prerequisites**:
- A resource plan must be created
- Contacts with valid mobile numbers and email addresses must be added

**Steps**:

1. Navigate to the Balance Alerting page in the IDaaS console  
   - Element: **Balance Alerting** (link) — left navigation panel  
   - Notes: Ensure you are in the correct region if multi-region support is enabled

2. Click the 'Add Alert Policy' button to create a new policy  
   - Element: **Add Alert Policy** (button) — top-right corner  

3. Set the balance alert threshold value in the input field  
   - Element: **Threshold** (text_input) — main content area  
   - Notes: Enter a numeric value representing the CU balance threshold

4. Set the silence period duration using the dropdown menu  
   - Element: **Silence Period** (dropdown) — main content area  
   - Notes: Choose interval in minutes or hours to avoid repeated alerts

5. Select one or more contacts from the contact list  
   - Element: **Contact List** (checkbox) — main content area  
   - Notes: Contacts must have valid mobile numbers and email addresses

6. Enable the alert notification feature toggle  
   - Element: **Alert Notification** (toggle) — main content area  
   - Notes: We recommend enabling this feature to prevent service downtime

7. Go to Contact Settings section and click 'Add Contact'  
   - Element: **Add Contact** (button) — Contact Settings section  

8. Enter mobile number and email address in the form fields  
   - Element: **Mobile Number** (text_input) — form fields  
   - Element: **Email Address** (text_input) — form fields  

9. Click 'Save' to confirm the contact addition  
   - Element: **Save** (button) — bottom of form  

10. Configure SMS brute-force protection by setting daily and monthly limits  
    - Element: **SMS Protection** (tab) — main content area  
    - Notes: Maximum 40 messages per mobile number per day

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Threshold | number_input | Yes | — | The CU balance threshold that triggers an alert |
| Silence Period | dropdown | Yes | 5 minutes, 10 minutes, 30 minutes, 1 hour, 2 hours | Interval between consecutive alerts for the same authentication method |
| Contact List | checkbox | Yes | — | List of contacts who will receive alert notifications via SMS and email |
| Alert Notification | toggle | No | Enabled, Disabled | Enables or disables the alert notification feature |
| Mobile Number | text_input | Yes | — | Phone number for SMS notifications |
| Email Address | text_input | Yes | — | Email address for email notifications |
| Daily Message Limit | number_input | Yes | — | Maximum number of verification code messages per mobile number per day |
| Monthly Message Limit | number_input | Yes | — | Maximum number of verification code messages per mobile number per month |

## 常见问题

Q: Where can I find the Balance Alerting settings in the IDaaS console?
A: Navigate via Console > IDaaS > Balance Alerting in the left navigation panel.

Q: What happens if I don’t add any contacts before creating an alert policy?
A: You won’t be able to complete the policy creation—selecting at least one contact from the Contact List is required.

Q: Can I modify the alert threshold after the policy is created?
A: Yes, you can edit the policy by returning to the Balance Alerting page and updating the Threshold field.

Q: Why is there a limit of 40 SMS messages per day per mobile number?
A: This is a built-in protection against SMS brute-force attacks to prevent abuse of verification code services.

Q: Do I need special permissions to configure balance alerts?
A: You need the appropriate RAM permissions for IDaaS resource management, typically granted to administrators or users with billing and security roles.