---
name: ess-event-notification
description: |
  This guide covers step-by-step console operations for configuring and viewing Auto Scaling event notifications in the Alibaba Cloud console. It includes how to set up notifications via CloudMonitor, MNS Topic, or MNS Queue, and how to verify delivered messages or events. Users can manage notification methods, select event types, and inspect message delivery status through the web interface.
  Trigger: 控制台,console,操作,dashboard,UI,web interface,management console,界面,管理台,how-to,step-by-step,manual,visual,可视化,配置,设置,订阅,通知,事件,消息,推送,接收,告警,回调,审计,日志,活动,状态,邮件,短信,站内信,主题,队列,页面
---

# Auto Scaling 事件通知 (Event Notification) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 配置事件通知 (Configure Event Notifications) | Console > Auto Scaling > Scaling Groups > Configure Notifications | Scaling group already created; MNS topic/queue or CloudMonitor configured if using those methods | Set up event notifications for scaling activities using CloudMonitor, MNS Topic, or MNS Queue |
| 查看事件通知 (View Event Notification) | Console > Auto Scaling > Event Notifications | Auto Scaling service enabled; CloudMonitor or MNS service configured for event delivery | View details of delivered events or messages by navigating to CloudMonitor or MNS console |

## 操作步骤

### 配置事件通知 (Configure Event Notifications)

**Navigation**: Console > Auto Scaling > Scaling Groups > Configure Notifications

**Prerequisites**:
- Scaling group already created
- MNS topic or queue created (if using MNS)
- CloudMonitor configured (if using CloudMonitor)

**Steps**:

1. In the **Scaling Groups** list, click the name of the target scaling group to open its details page  
   - Element: **Scaling Group** (link) — main content area

2. Navigate to the **Notifications** tab  
   - Element: **Notifications** (tab) — top navigation panel

3. Click **Create Event Notification** to start configuration  
   - Element: **Create Event Notification** (button) — top-right corner

4. Select a notification method: choose **CloudMonitor**, **MNS Topic**, or **MNS Queue**  
   - Element: **CloudMonitor** (radio) — notification method selection  
   - Notes: If you select **MNS Topic** or **MNS Queue**, an additional dropdown for selecting the specific resource will appear

5. Select one or more event types to trigger notifications  
   - Element: **Successful Scale-out Event** (checkbox) — event type list  
   - Element: **Scale-out Activity Started** (checkbox) — event type list  
   - Notes: Other available options include **Scale-in Activity Started**, **Successful Scale-in Event**, **Failed Scale-out Event**, and **Scale-out Activity Rejected**

6. If using MNS, select the target **MNS Topic/Queue** from the dropdown  
   - Element: **MNS Topic/Queue** (dropdown) — appears only when MNS method is selected

7. Click **Save** to apply the configuration  
   - Element: **Save** (button) — bottom of form  
   - Notes: After clicking, wait for the success confirmation message

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Notification Method | radio | Yes | CloudMonitor, MNS Topic, MNS Queue | Specifies where the event notification is sent after a scaling activity occurs. |
| Event Types | checkbox | Yes | Scale-out Activity Started, Successful Scale-out Event, Scale-in Activity Started, Successful Scale-in Event, Failed Scale-out Event, Scale-out Activity Rejected | Defines which scaling events trigger a notification. |
| MNS Topic/Queue | dropdown | No | — | The specific MNS topic or queue to receive the notification. Only visible when MNS Topic or MNS Queue is selected as the notification method. |

### 查看事件通知 (View Event Notification)

**Navigation**: Console > Auto Scaling > Event Notifications

**Prerequisites**:
- Auto Scaling service enabled
- CloudMonitor or MNS service configured for event delivery

**Steps**:

1. In the event notification list, find the target entry and click the link in the **Notification Method** column  
   - Element: **Notification Method** (link) — main content area  
   - Notes: The link directs to either the CloudMonitor console (for CloudMonitor notifications) or the MNS console (for MNS Topic/Queue)

2. **If redirected to CloudMonitor**:  
   - Click the **Event Monitoring** tab  
     - Element: **Event Monitoring** (tab) — top navigation panel  
   - Select **System Event** and then choose **Auto Scaling** from the product dropdown to filter relevant events

3. **If redirected to MNS Topic page**:  
   - Locate your topic in the **Topic List**  
     - Element: **Topic List** (link) — main content area  
   - Check if the **Message Count** increases, indicating new messages have been published

4. **If redirected to MNS Queue page**:  
   - Locate your queue in the **Queue List**  
     - Element: **Queue List** (link) — main content area  
   - Verify if the **Active Messages** count increases

5. To view message content in an MNS queue, click **Receive Message** in the **Actions** column  
   - Element: **Receive Message** (button) — Actions column  
   - Notes: This retrieves and displays the actual message payload from the queue

## 常见问题

Q: Where can I configure event notifications for my Auto Scaling group?
A: Go to the Auto Scaling console, open your scaling group details, and navigate to the **Notifications** tab. Click **Create Event Notification** to begin setup.

Q: What happens if I don’t select any event types during configuration?
A: The notification rule will not be created. At least one event type must be selected, as the **Event Types** field is required.

Q: Can I change the notification method after creating an event notification?
A: No. You must delete the existing notification configuration and create a new one with the desired method.

Q: Do I need to pre-create an MNS topic or queue before configuring MNS-based notifications?
A: Yes. The MNS topic or queue must exist in the same region as your scaling group before you can select it in the notification configuration.

Q: How can I verify that an event notification was successfully delivered?
A: For CloudMonitor, check **Event Monitoring > System Event > Auto Scaling**. For MNS, go to the **Topic List** or **Queue List** and observe if message counts increase after a scaling activity. Use **Receive Message** to inspect queue contents.