---
name: terraform-log
description: |
  This guide covers console operations for Terraform-based monitoring and alerting setup in Alibaba Cloud, including configuring Logtail log collection, creating log alert rules, managing alert contacts, and setting up DingTalk notifications. It provides step-by-step navigation and form field details for GUI-driven workflows in Simple Log Service and CloudMonitor consoles.
  Trigger: CloudMonitor, DingTalk, Logtail, SLS, alert, collection, console, contact, dashboard, group, log service, message, metric, monitoring, notification, project, receive, rule, simple log service, threshold, webhook, 控制台, 操作, 界面, 管理台, 页面
---

# Terraform 监控与告警 (Monitoring and Alerting) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 配置 Logtail 收集 (Configure Logtail Collection) | Simple Log Service > Project List > Log Storage > Logtail Configuration | You have successfully activated Simple Log Service; Use a RAM user with the least privilege | Create a project, machine group, Logstore, and Logtail configuration via console after Terraform deployment |
| 创建日志告警规则 (Create Log Alert Rules) | Console > Simple Log Service > Projects > Alerts | Activated Simple Log Service; A RAM user with the minimum required permissions | Set up alert rules based on log queries in a Logstore |
| 创建告警联系人 (Create Alert Contact) | Console > CloudMonitor > Alert Contacts > Create Alert Contact | An Alibaba Cloud account and a RAM user with an AccessKey pair; The AliyunCloudMonitorFullAccess permission granted to the RAM user; A Terraform runtime environment | Define a contact who receives email or SMS notifications when alerts trigger |
| 接收告警通知 (Receive Alert Notifications) | Alert Service > Alert Contacts | An alert contact must be created | Configure a DingTalk robot webhook to receive alert notifications in a group chat |

## 操作步骤

### 配置 Logtail 收集 (Configure Logtail Collection)

**Navigation**: Simple Log Service > Project List > Log Storage > Logtail Configuration

**Prerequisites**:
- You have successfully activated Simple Log Service
- Use a RAM user with the least privilege

**Steps**:

1. Log on to the **Simple Log Service console** (link) — top navigation panel  
   - Notes: Navigate to https://sls.console.aliyun.com/lognext/profile

2. In the **Project List**, click a **project name** (link) — main content area  
   - Element: **Project name** (link)

3. Click the **Log Storage** (tab) — top navigation panel

4. View the created **Logstores** and **Logtail configurations**  
   - Notes: Resources were provisioned via Terraform (`terraform apply`). Verify that the Logstore and Logtail config appear as defined in `main.tf`.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| project_name | text_input | Yes | — | The name of the project. |
| description | text_input | No | — | A description for the project. |
| name | text_input | Yes | — | The name of the machine group. |
| identify_type | dropdown | Yes | ip, tag | The type of identification for the machine group. |
| identify_list | text_input | Yes | — | The list of IP addresses or tags for the machine group. |
| logstore_name | text_input | Yes | — | The name of the Logstore. |
| retention_period | number_input | Yes | — | The retention period for the Logstore in days. |
| input_type | dropdown | Yes | file, syslog, http, kafka, other | The type of input for the Logtail configuration. |
| output_type | dropdown | Yes | LogService, Other | The type of output for the Logtail configuration. |
| logPath | text_input | Yes | — | The path to the log files. |
| filePattern | text_input | Yes | — | The pattern for the log files. |
| logType | dropdown | Yes | json_log, text_log, other | The type of log. |
| topicFormat | dropdown | Yes | default, custom | The format for the topic. |
| discardUnmatch | checkbox | Yes | — | Whether to discard unmatched logs. |
| enableRawLog | checkbox | Yes | — | Whether to enable raw logs. |
| fileEncoding | dropdown | Yes | gbk, utf-8, other | The encoding for the log files. |
| maxDepth | number_input | Yes | — | The maximum depth for searching log files. |

### 创建日志告警规则 (Create Log Alert Rules)

**Navigation**: Console > Simple Log Service > Projects > Alerts

**Prerequisites**:
- Activated Simple Log Service
- A RAM user with the minimum required permissions

**Steps**:

1. Log on to the **Simple Log Service console** (link) — top navigation panel  
   - Element: **Log on to the Simple Log Service console** (link)

2. In the left navigation panel, click **Projects** (menu)

3. In the Projects list, click the target **Project name** (link)

4. Click the **Log Storage** (tab) — top navigation panel

5. Click the **Alerts** (tab) — top navigation panel  
   - Notes: This opens the alert rules management page for the selected Logstore.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| project_name | text_input | Yes | — | Name of the project |
| logstore_name | text_input | Yes | — | Name of the logstore |
| alert_name | text_input | Yes | — | Name of the alert rule |
| condition | text_input | Yes | — | Condition for triggering the alert |
| email_list | text_input | Yes | — | List of email addresses for alert notifications |

### 创建告警联系人 (Create Alert Contact)

**Navigation**: Console > CloudMonitor > Alert Contacts > Create Alert Contact

**Prerequisites**:
- An Alibaba Cloud account and a RAM user with an AccessKey pair
- The AliyunCloudMonitorFullAccess permission granted to the RAM user
- A Terraform runtime environment

**Steps**:

1. Log on to the **CloudMonitor console** (link) — top-right corner  
   - Element: **Log on to the CloudMonitor console** (link)  
   - Notes: Navigate to https://cloudmonitor.console.alibabacloud.com

2. In the left navigation panel, click **Alert Contacts** (menu)

3. After Terraform execution, verify the contact appears in the **Alert Contact List** (tab) — main content area  
   - Notes: The contact is created via Terraform; this step confirms visibility in the console.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| alarm_contact_name | text_input | Yes | — | Name of the alert contact. Must be 2 to 40 characters |
| describe | text_input | Yes | — | Description of the alert contact |
| channels_mail | text_input | No | — | Email address for alert notifications |
| channels_sms | text_input | No | — | Phone number for SMS alert notifications |

### 接收告警通知 (Receive Alert Notifications)

**Navigation**: Alert Service > Alert Contacts

**Prerequisites**:
- An alert contact must be created

**Steps**:

1. In the left navigation pane, click **Alert Service > Alert Contacts** (menu)

2. In the **Alert Contact List**, find your contact and click **Edit** (button) — Operation column

3. In the **Set Alert Contact** form, enter the **Webhook Address** (text_input) — main content area  
   - Element: **Webhook Address** (text_input)  
   - Notes: Paste the DingTalk robot webhook URL obtained from your DingTalk group settings.

4. Click **Confirm** (button) — main content area

5. Switch to the **Alert Contact Group** (tab) — top navigation

6. Click **Create Contact Group** (button) — top navigation

7. In the creation form, enter **Name** and select the alert contact configured with DingTalk webhook  
   - Element: **Name** (text_input)

8. Click **Confirm** (button) — main content area  
   - Notes: This group can now be used in alert rules to deliver notifications to DingTalk.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Webhook Address | text_input | Yes | — | Enter the webhook address of the DingTalk robot. |
| Name | text_input | Yes | — | Enter a name for the alert contact group. |

## 常见问题

Q: Where can I view the Logtail configuration after deploying with Terraform?
A: After running `terraform apply`, log in to the Simple Log Service console, navigate to your project, then go to Log Storage > Logtail Configuration to see the deployed configuration.

Q: Can I modify the alert contact’s DingTalk webhook after creation?
A: Yes. Go to Alert Service > Alert Contacts, find the contact, click Edit, update the Webhook Address field, and click Confirm.

Q: What permissions does the RAM user need to manage alert contacts in CloudMonitor?
A: The RAM user must have the AliyunCloudMonitorFullAccess policy attached, or a custom policy granting `cms:PutContact` and `cms:DescribeContacts` permissions.

Q: Is it possible to create alert rules directly in the console without using Terraform?
A: Yes, but this guide focuses on verifying and managing resources initially created via Terraform. The console allows full manual configuration under the Alerts tab in Simple Log Service.

Q: Why don’t I see my project in the Simple Log Service console after Terraform apply?
A: Ensure you are viewing the correct region. Projects in Simple Log Service are region-specific. Switch regions in the console header if needed.