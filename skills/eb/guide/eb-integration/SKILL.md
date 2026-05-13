---
name: eb-integration
description: |
  This guide covers step-by-step console operations for EventBridge 事件集成 (Event Integration), including setting up HTTP event targets, creating API destinations, and integrating third-party applications like DingTalk and Jenkins. It explains how to configure custom event buses, event sources, rules, and targets through the web interface.
  Trigger: 控制台,console,操作,界面,管理台,dashboard,页面,integration,集成,HTTP,API destination,webhook,connect,link,application,external,third-party,dingtalk,jenkins,lark,wecom
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是以下路径选择 skill 的一种实现路径。如果你不确定该用哪条路径，先查看对应的 routing skill：

> - [集成外部服务或应用](../../intent/eb-integrate-service/SKILL.md)
> - [将事件投递到存储或消息队列](../../intent/eb-deliver-mq/SKILL.md)


# EventBridge 事件集成 (Event Integration) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 钉钉新成员加入时触发HTTP API (Trigger HTTP API When New DingTalk Member Joins) | Console > EventBridge > Event Buses | A DingTalk account with administrative access to a team, EventBridge activated with required permissions, Function Compute activated | Create a custom event bus that triggers an HTTP API when a new member joins a DingTalk team |
| 使用HTTP事件目标集成应用 (Integrate Applications Using HTTP Event Targets) | EventBridge > Event Targets > Add HTTP Event Target | An existing EventBridge event rule, A target application with an HTTP endpoint | Configure an HTTP event target to send events to external applications |
| 通过API目标集成Jenkins (Integrate Jenkins with EventBridge Through API Destination) | Integration Center > API Destination | Activated EventBridge and granted permissions to a RAM user, Created a custom event bus, Installed Jenkins, Installed the Jenkins Notification plug-in | Set up an API destination and connection to trigger Jenkins builds from EventBridge events |

## 操作步骤

### 钉钉新成员加入时触发HTTP API (Trigger HTTP API When New DingTalk Member Joins)

**Navigation**: Console > EventBridge > Event Buses

**Prerequisites**:
- A DingTalk account with administrative access to a team
- EventBridge activated with required permissions
- Function Compute activated

**Steps**:

1. Log in to the **EventBridge console** (link) — top menu bar  
   - Notes: Select a region in the top menu bar.

2. Click **Event Buses** (menu) — left-side navigation panel

3. Click **Quick Create** (button) — main content area, in the Custom Event Buses section

4. Enter a custom event bus name in **Custom Event Bus Name** (text_input) — Create Custom Event Bus panel

5. Configure the event source parameters in **Event Source Name** (text_input) — Create Custom Event Bus panel  
   - Notes: Set Request Type to HTTPS and Request Method to POST.

6. Click **Next** (button) — Create Custom Event Bus panel

7. Click **Skip** (button) — Create Custom Event Bus panel, in the Rule tab

8. Click **Confirm** (button) — Create Custom Event Bus Directly dialog box

9. Click **Details** (button) — event source list  
   - Notes: Copy the Public Request URL for use in DingTalk configuration.

### 使用HTTP事件目标集成应用 (Integrate Applications Using HTTP Event Targets)

**Navigation**: EventBridge > Event Targets > Add HTTP Event Target

**Prerequisites**:
- An existing EventBridge event rule
- A target application with an HTTP endpoint

**Steps**:

1. Navigate to the **EventBridge** (menu) — left navigation panel

2. Select an existing event rule via the **Event Rules** (tab) — main content area

3. Click **Add Event Target** (button) — top-right corner

4. Select **HTTP** (dropdown) — event target selection panel

5. Enter the HTTP endpoint URL of the target application in **HTTP Endpoint** (text_input) — form fields section  
   - Notes: Ensure the URL is accessible from EventBridge.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| HTTP Endpoint | text_input | Yes | — | The URL of the target application that will receive events |
| Authentication Type | dropdown | Yes | None, Basic Auth, API Key | Select the authentication method for the HTTP endpoint |

### 通过API目标集成Jenkins (Integrate Jenkins with EventBridge Through API Destination)

**Navigation**: Integration Center > API Destination

**Prerequisites**:
- Activated EventBridge and granted permissions to a RAM user
- Created a custom event bus
- Installed Jenkins
- Installed the Jenkins Notification plug-in

**Steps**:

1. Log on to Jenkins and click your **Account name** (link) — upper-right corner

2. Click **Configure** (link) — left-side navigation pane

3. Click **Add new Token** (button) — API Token section

4. Enter a token name and click **Generate** (button) — Token generation panel

5. Copy the generated token string using the **Copy icon** (button) — Token details section

6. Log on to the **EventBridge console** (link) — browser

7. Choose **Integration Center** (menu) > **API Destination** — left-side navigation pane

8. Click the **Connection Configuration** tab and then **Create** (button) — Connection Configuration tab

9. Configure the connection parameters and click **OK** (button) — Create Connection panel

10. Click the **API Destination** tab and then **Create** (button) — API Destination tab

11. Configure the API destination parameters and click **OK** (button) — Create API Destination panel

12. In the **Event Buses** section, click **Create** (button) — Custom Event Buses section

13. Configure the event bus parameters and click **Next Step** (button) — Create Custom Event Bus panel

14. Configure the event source parameters and click **Next Step** (button) — Event Source configuration panel

15. Configure the event rule parameters and click **Next Step** (button) — Event Rule configuration panel

16. Configure the event target parameters and click **Create** (button) — Event Target configuration panel

17. On the **Event Buses** page, click **Publish Event** (link) — Actions column

18. Select the custom event source and click **OK** (button) — Publish Event panel

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Name | text_input | Yes | — | A descriptive name for the connection |
| Description | text_input | No | — | A brief description of the connection |
| Authentication | dropdown | Yes | Basic, OAuth, API key | Select the authentication method for the connection |
| Username | text_input | Yes | — | Your Jenkins account username |
| Password | text_input | Yes | — | The API token string from Step 1 |
| Network | dropdown | Yes | Internet, Private Network | Select the network configuration for the connection |
| Method | dropdown | Yes | Custom, Other | Select the HTTP method for the API destination |
| URL | text_input | Yes | — | The Jenkins build API URL |
| HTTP Method | dropdown | Yes | POST, GET, PUT, DELETE | Select the HTTP method for the API destination |
| Select Existing Connection | dropdown | Yes | — | Choose the connection created in Step 2 |
| Event Bus | text_input | Yes | — | Enter a name for the event bus |
| Event Source Name | text_input | Yes | — | Enter a name for the event source |
| Event Provider | dropdown | Yes | Custom Application | Select the event provider |
| Event Rule Name | text_input | Yes | — | Enter a name for the event rule |
| Service Type | dropdown | Yes | Triggered by API operation | Select the service type for the event target |
| Method | dropdown | Yes | Use Existing Item | Select the method for the event target |
| HTTP Parameter | text_input | Yes | — | Specify the parameters to pass when the event triggers a Jenkins build |

## 常见问题

Q: Where do I find the Public Request URL after creating a custom event bus?
A: After creating the event bus, go to the event source list, click the **Details** button for your event source, and copy the Public Request URL from the panel.

Q: What authentication methods are supported for HTTP event targets?
A: EventBridge supports **None**, **Basic Auth**, and **API Key** authentication types for HTTP event targets.

Q: Can I modify the HTTP endpoint URL after creating an event target?
A: Yes, you can edit the event target configuration by navigating to the event rule, selecting the target, and updating the **HTTP Endpoint** field.

Q: What permissions are required to create API destinations in EventBridge?
A: You need EventBridge activation and appropriate RAM permissions granted to your user account, including permissions for managing connections and API destinations.

Q: Do I need to install any plugins in Jenkins to receive events from EventBridge?
A: Yes, you must install the **Jenkins Notification plug-in** to enable Jenkins to receive and process webhook-style events from EventBridge.