---
name: rds-resource
description: |
  This guide covers step-by-step console operations for managing ApsaraDB RDS resources and notifications, including tagging instances for cost allocation, configuring event-based alerts via email or SMS, and monitoring autonomous database events such as performance anomalies and optimization recommendations. It supports users navigating the web-based management interface to organize resources, set up communication channels, and leverage intelligent diagnostics.
  Trigger: 控制台,console,操作,管理台,界面,页面,Autonomy Center,RDS notification guide,alert settings,anomaly detection,auto diagnosis,event notification,failure prediction,how to configure notifications,message configuration,notification UI,notification console,notification guide,notification setup,performance anomaly,root cause analysis,self-healing,tag,成本分摊,智能诊断,标签,标签策略,资源分类,资源搜索,资源管理,通知管理,配置通知
---

# ApsaraDB RDS 资源与通知管理 (Resource and Notification Management) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 管理标签 (Manage Tags) | Console > ApsaraDB RDS > Instances > Tag Management | An ApsaraDB RDS instance must exist; User must have the necessary permissions to manage tags | Add and manage resource tags for classification and cost analysis |
| 配置通知 (Configure Notification) | Console > RDS > Instances > Notifications | An RDS instance must be created and running; User must have permissions to manage notifications | Set up email or SMS notifications for key RDS events like backup failure or high CPU usage |
| 查看自治中心事件 (View Autonomy Center Events) | Console > RDS > Instances > [Instance ID] > Autonomy Service > Diagnostics > Autonomy Center | Your RDS instance runs RDS High-availability Edition | Monitor performance anomalies, root cause analysis, and auto-scaling events from Database Autonomy Service (DAS) |

## 操作步骤

### 管理标签 (Manage Tags)

**Navigation**: Console > ApsaraDB RDS > Instances > Tag Management

**Prerequisites**:
- An ApsaraDB RDS instance must exist
- User must have the necessary permissions to manage tags

**Steps**:

1. Navigate to the Tag Management page  
   - Element: **Tag Management** (link) — left navigation panel

2. Click the Create Tag button  
   - Element: **Create Tag** (button) — top-right corner  
   - Notes: Available only if the user has write permissions for tags

3. Enter a tag key and value in the form fields  
   - Element: **Tag Key** (text_input) — main content area  
   - Notes: Tag keys cannot contain special characters or spaces

4. Click Save to apply the tag  
   - Element: **Save** (button) — bottom of the form  
   - Notes: The new tag will appear in the list of available tags

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Tag Key | text_input | Yes | — | A unique identifier for the tag category (e.g., Environment, Project) |
| Tag Value | text_input | Yes | — | The value assigned to the tag key (e.g., Production, Dev-01) |

### 配置通知 (Configure Notification)

**Navigation**: Console > RDS > Instances > Notifications

**Prerequisites**:
- An RDS instance must be created and running
- User must have permissions to manage notifications

**Steps**:

1. Click on the 'Notifications' tab in the instance details page  
   - Element: **Notifications** (tab) — top navigation panel of the instance details page

2. Click the 'Configure Notification' button to open the notification settings panel  
   - Element: **Configure Notification** (button) — main content area  
   - Notes: This button is only visible if the user has the required permissions.

3. Select the event types to receive notifications for  
   - Element: **Event Types** (dropdown) — notification settings panel  
   - Notes: Available options include: Instance Creation, Instance Deletion, Backup Failure, High CPU Usage, etc.

4. Choose the delivery method (Email or SMS)  
   - Element: **Delivery Method** (radio) — notification settings panel  
   - Notes: Both Email and SMS can be selected simultaneously.

5. Enter the contact email address or phone number  
   - Element: **Contact Information** (text_input) — notification settings panel  
   - Notes: The email must be verified before receiving notifications.

6. Click 'Save Settings' to apply changes  
   - Element: **Save Settings** (button) — bottom of the panel  
   - Notes: Changes take effect immediately after saving.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Event Types | dropdown | Yes | Instance Creation, Instance Deletion, Backup Failure, High CPU Usage, Disk Space Low, Connection Limit Exceeded | Select the database events that trigger notifications. |
| Delivery Method | radio | Yes | Email, SMS | Choose how notifications are delivered to the user. |
| Contact Information | text_input | Yes | — | Enter the email address or phone number where notifications will be sent. |

### 查看自治中心事件 (View Autonomy Center Events)

**Navigation**: Console > RDS > Instances > [Instance ID] > Autonomy Service > Diagnostics > Autonomy Center

**Prerequisites**:
- Your RDS instance runs RDS High-availability Edition

**Steps**:

1. Go to the Instances page and select the region where your RDS instance resides, then click the instance ID  
   - Element: **Instances** (link) — top navigation bar

2. Choose Autonomy Service > Diagnostics from the left-side navigation pane  
   - Element: **Autonomy Service** (menu) — left-side navigation pane

3. Click the Autonomy Center tab  
   - Element: **Autonomy Center** (tab) — main content area

4. Set the time range to scope the events you want to review  
   - Notes: The tab displays all events within the selected period. Trend chart shows duration and key metrics: CPU Utilization, Active Sessions, IOPS.

5. Find the event you want to investigate and click Details  
   - Element: **Details** (button) — event row  
   - Notes: Shows full analysis including detected anomaly, root cause, and actions taken or suggested.

## 常见问题

Q: Where can I find the Tag Management page in the RDS console?
A: Navigate to Console > ApsaraDB RDS > Instances, then click **Tag Management** in the left navigation panel.

Q: Can I configure both email and SMS notifications for the same RDS event?
A: Yes, the **Delivery Method** radio buttons allow selecting both Email and SMS simultaneously in the notification settings panel.

Q: Why don’t I see the Autonomy Center tab for my RDS instance?
A: The Autonomy Center is only available for RDS instances running the High-availability Edition. Ensure your instance meets this requirement.

Q: Are tag keys case-sensitive in ApsaraDB RDS?
A: Yes, tag keys are case-sensitive and must not contain spaces or special characters. Use alphanumeric characters and underscores only.

Q: Do I need to verify my email address before receiving RDS notifications?
A: Yes, the email address entered in **Contact Information** must be verified through Alibaba Cloud’s messaging service before notifications are delivered.