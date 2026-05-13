---
name: eb-event_orchestration
description: |
  This guide covers console operations for EventBridge 事件编排 (Event Orchestration), including managing event rules (delete, edit, enable, view), managing connectors (create OSS sink connector, delete, edit, start), viewing event buses, querying events by time range, and publishing events via the web UI.
  Trigger: 控制台,console,操作,界面,管理台,dashboard,页面,event bus console,event rule UI,event source management,event target setup,publish event console,query events UI,delete event rule,edit event rule,enable event rule,view event rule,view event buses,connector management,event streaming console
---

# EventBridge 事件编排 (Event Orchestration) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 管理事件规则（控制台）(Manage Event Rule - Console) | Console > EventBridge > Event Rules | Access to EventBridge console and permissions to manage event rules | Delete, edit, enable, or view event rules for system or custom event buses |
| 管理连接器（控制台）(Manage Connector - Console) | Console > EventBridge > Connectors or Streaming > Task List | Existing connector or OSS bucket (for OSS sink) | Create, delete, edit, or start connectors such as OSS sink connectors |
| 查看事件总线（控制台）(View Event Bus - Console) | Console > EventBridge > Event Buses | Access to EventBridge console and view permissions | View details of system or custom event buses |
| 查询事件（控制台）(Query Event - Console) | Console > EventBridge > Query by Time Range | Existing event data in the system | Query events by time range and view event traces or details |
| 发布事件（控制台）(Publish Event - Console) | Console > EventBridge > Event Bus > Publish Event | None | Publish a test event to a custom event bus via the console |

## 操作步骤

### 管理事件规则（控制台）(Manage Event Rule - Console)

**Navigation**: Console > EventBridge > Event Rules

**Prerequisites**:
- Access to the EventBridge console
- Permission to manage event rules
- For editing or viewing: an existing event rule

**Steps**:

1. Navigate to **Event Rules** via the left navigation panel  
   - Element: **Event Rules** (tab) — top navigation bar

2. To **view** an event rule:  
   - Element: **View** (button) — row actions in the event rule list  
   - Notes: Opens a page showing basic info, event pattern, and event targets

3. To **edit** an event rule:  
   - Element: **Edit Rule** (link) — row actions or event rule list page  
   - Modify event target or pattern settings as needed  
   - Element: **Save** (button) — bottom of the page

4. To **enable** a disabled event rule:  
   - Click the event rule name to open its details  
     - Element: **event rule name** (link) — main content area  
   - Click **Enable**  
     - Element: **Enable** (button) — top-right corner  
   - Confirm in the note message  
     - Element: **OK** (button) — note message  
   - Verify status changes to "Enabled"  
     - Element: **Status** (column) — rules page

5. To **delete** an event rule:  
   - Select the event rule and click **Delete** (not explicitly shown but implied from context)  
   - Confirm deletion in the **Note** message  
     - Element: **OK** (button) — Note message  
   - Complete account verification if prompted:  
     - Element: **Get Verification Code** (button) — Verify Account Security dialog box  
     - Element: **Verification Code** (text_input) — dialog box  
     - Element: **OK** (button) — Verify Account Security dialog box

### 管理连接器（控制台）(Manage Connector - Console)

**Navigation**: Console > EventBridge > Connectors or Console > EventBridge > Streaming > Task List

**Prerequisites**:
- For OSS sink connector: an OSS bucket must be created; bucket must not be deleted while task runs; OSS storage class must be Standard or IA
- For other operations: a connector must already exist

**Steps**:

1. To **create an OSS sink connector**:  
   - Navigate to **Streaming > Task List**  
     - Element: **Menu Cascade** (menu) — left navigation pane  
   - Click **Create Task**  
     - Element: **Create Task** (button) — Task List page  
   - Configure parameters in the setup wizard (see Form Fields below)  
   - Click **Save**  
     - Element: **Save** (button) — Setup wizard  
   - Start the task  
     - Element: **Start Task** (button) — Task List page  
     - Notes: Task may take 30–60 seconds to start; status changes from Starting to Running

2. To **edit a connector**:  
   - Navigate to the connector details  
     - Element: **Edit Connector** (link) — main content area  
   - Modify relevant fields  
     - Element: **parameters** (text_input) — main content area  
   - Click **Save and Start**  
     - Element: **Save and Start** (button) — bottom of the page

3. To **start a connector**:  
   - On the connector details page, click **Start**  
     - Element: **Start** (button) — Connector details page  
   - Confirm in the dialog  
     - Element: **Confirm** (button) — Confirmation dialog

4. To **delete a connector**:  
   - Navigate to **Connectors**  
     - Element: **Connectors** (menu) — left navigation panel  
   - Select the connector  
     - Element: **Connector name** (link) — main content area  
   - Click **Delete**  
     - Element: **Delete** (button) — top-right corner  
   - Confirm deletion  
     - Element: **Confirm** (button) — confirmation dialog

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| OSS Bucket | text_input | Yes | — | The created OSS bucket. Must not be deleted while task runs. |
| Save Path | text_input | Yes | — | An ObjectKey consists of a Path and a Name. Supports time variables and JsonPath for custom partitioning. |
| Batch Aggregation File Size | number_input | Yes | — | File size for aggregation. Value must be in [1, 1024] MB. Default: 5. |
| Batch Aggregation Time Window | number_input | Yes | — | Time window for aggregation. Value must be in [1, 1440] minutes. Default: 1. |
| File Compression | dropdown | Yes | No compression, GZIP, Snappy, Zstd | Select compression method. |
| File Content | dropdown | Yes | Full data, Extract data | Choose whether to deliver full or extracted data. Default: Extract data. |

### 查看事件总线（控制台）(View Event Bus - Console)

**Navigation**: Console > EventBridge > Event Buses > [Select event bus]

**Prerequisites**:
- Access to the EventBridge console
- Permission to view event bus details

**Steps**:

1. Navigate to **EventBridge**  
   - Element: **EventBridge** (menu) — left navigation panel

2. Switch to **Event Buses** tab  
   - Element: **Event Buses** (tab) — top navigation bar

3. Click the event bus name  
   - Element: **Event Bus Name** (link) — event bus list

4. View details  
   - Element: **Details** (button) — top-right corner

### 查询事件（控制台）(Query Event - Console)

**Navigation**: Console > EventBridge > Query by Time Range

**Prerequisites**:
- Access to the EventBridge console
- Existing event data in the system

**Steps**:

1. Click the **Query by Time Range** tab  
   - Element: **Query by Time Range** (tab) — top navigation panel

2. Configure query parameters  
   - Element: **Time Range** (dropdown) — parameters configuration area  
   - Also set: **Event Bus**, **Event Source**, **Event Type**, **Rule Name** (all dropdowns)

3. Click **Query**  
   - Element: **Query** (button) — top-right corner of parameters area

4. To view **event trace**:  
   - In results table, click **Event Trace**  
     - Element: **Event Trace** (link) — Actions column  
   - On trace page, optionally export  
     - Element: **Export Event Trace** (button) — upper-right corner

5. To view **event details**:  
   - In results table, click **Event Details**  
     - Element: **Event Details** (link) — Actions column  
   - View full event payload including datacontenttype, aliyunaccountid, data, subject, source, type, etc.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Time Range | dropdown | Yes | Select a time range, Custom start time and end time | Choose predefined range or specify custom start/end times |
| Event Bus | dropdown | Yes | — | Filter events by event bus |
| Event Source | dropdown | Yes | — | Filter events by source |
| Event Type | dropdown | Yes | — | Filter events by type |
| Rule Name | dropdown | Yes | — | Filter events by associated rule name |

### 发布事件（控制台）(Publish Event - Console)

**Navigation**: Console > EventBridge > Event Bus > Publish Event

**Prerequisites**:
- None

**Steps**:

1. Navigate to **EventBridge**  
   - Element: **EventBridge** (link) — left navigation panel

2. Select target event bus  
   - Element: **Event Bus** (dropdown) — top navigation bar

3. Click **Publish Event**  
   - Element: **Publish Event** (button) — top-right corner

4. Configure event parameters  
   - Element: **Event Parameters** (text_input) — main content area

5. Submit the event  
   - Element: **Submit** (button) — bottom of the form

## 常见问题

Q: Where can I find the option to delete an event rule?
A: Go to Console > EventBridge > Event Rules, locate your rule in the list, and use the row actions (typically a "Delete" or "More" menu). Deletion requires confirmation and may trigger account verification.

Q: What happens if I leave the Save Path blank when creating an OSS sink connector?
A: The Save Path is required. It defines the object key prefix in OSS. Leaving it blank will prevent task creation. You can use time variables (e.g., YYYY/MM/dd) or JsonPath for dynamic partitioning.

Q: Can I modify an event rule after it has been created?
A: Yes. Navigate to the event rule, click "Edit Rule", update the event pattern or targets, and click "Save" to apply changes.

Q: Why don’t I see any events when querying by time range?
A: Ensure that events were actually published during the selected time window and that you’ve selected the correct event bus, source, and type filters. Events may take a few seconds to appear.

Q: Do I need special permissions to start a connector?
A: Yes. You need appropriate RAM permissions to manage EventBridge connectors. The connector must also be in a stopped or failed state to allow starting.