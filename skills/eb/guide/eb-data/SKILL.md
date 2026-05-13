---
name: eb-data
description: |
  This guide covers step-by-step console operations for creating AI-powered data processing pipelines in EventBridge, including configuring event sources (Simple Message Queue), applying filtering rules, transforming data via Alibaba Cloud Model Studio with models like qwen-max, and routing results to output queues. It details navigation, form fields, and required prerequisites for deploying an end-to-end AI inference workflow through the web interface.
  Trigger: 控制台,console,操作,界面,管理台,dashboard,页面,data pipeline,AI,inference,processing,workflow,automation,solution,数据管道,人工智能,处理,EventBridge,Model Studio,Simple Message Queue,MNS,qwen-max,real-time processing,data masking
---

# EventBridge 数据处理 (Data Processing) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| AI数据推理解决方案 (AI Data Inference Solution) | Console > EventBridge > Event Streams > Create Event Stream | Activate necessary services (EventBridge, Simple Message Queue, Model Studio); Obtain an API key for Alibaba Cloud Model Studio | Create a data processing pipeline that uses AI inference from Model Studio to transform events in real time |

## 操作步骤

### AI数据推理解决方案 (AI Data Inference Solution)

**Navigation**: Console > EventBridge > Event Streams > Create Event Stream

**Prerequisites**:
- Activate EventBridge, Simple Message Queue (formerly MNS), and Model Studio services
- Obtain an API key for Alibaba Cloud Model Studio

**Steps**:

1. Log on to the **EventBridge console**
   - Element: **EventBridge console** (link) — top-right corner

2. Click **Event Streams** in the navigation pane
   - Element: **Event Streams** (menu) — left navigation panel

3. Click **Create Event Stream**
   - Element: **Create Event Stream** (button) — main content area

4. On the **Task Creation** tab, click the **Source** tab to configure source parameters
   - Element: **Source** (tab) — Task Creation tab

5. In the Source section, select **Simple Message Queue (formerly MNS)** as the data provider
   - Element: **Data Provider** (dropdown) — Source section

6. Select the **eventbridge-dev** queue from the list
   - Element: **Queue Name** (dropdown) — Source section

7. Click **Next** to proceed to filtering configuration
   - Element: **Next** (button) — Task Creation tab
   - Notes: Ensure all required source fields are filled before proceeding

8. Click the **Filtering** tab to configure event filtering
   - Element: **Filtering** (tab) — Task Creation tab

9. Set the filter pattern to **Match All Events**
   - Element: **Pattern Content** (dropdown) — Filtering section

10. Click **Next** to proceed to transform configuration
    - Element: **Next** (button) — Filtering tab

11. Click the **Transform** tab to configure AI transformation
    - Element: **Transform** (tab) — Task Creation tab

12. Select **Model/Agent Invocation (Alibaba Cloud Model Studio)** as the service type
    - Element: **Select Alibaba Cloud Service** (dropdown) — Transform section

13. Enter **qwen-max** as the model name
    - Element: **Model Name** (text_input) — Transform section

14. Configure the model context and structured output format as needed
    - Element: **Model Context** (textarea) — Transform section
    - Notes: This defines the prompt or schema for AI inference

15. Enter your Model Studio **API Key**
    - Element: **API Key** (text_input) — Transform section
    - Notes: The key must have permissions to invoke the specified model

16. Click **Next** to proceed to sink configuration
    - Element: **Next** (button) — Transform tab

17. Click the **Sink** tab to configure the output destination
    - Element: **Sink** (tab) — Task Creation tab

18. Select **Simple Message Queue (formerly MNS)** as the service type
    - Element: **Service Type** (dropdown) — Sink section

19. Select the **eventbridge-online** queue
    - Element: **Queue Name** (dropdown) — Sink section

20. Set the message body to use transformed data by selecting **Partial Event**
    - Element: **Message Body (body)** (dropdown) — Sink section

21. Click **Save** to create the event stream
    - Element: **Save** (button) — Sink tab
    - Notes: After clicking, wait for the success notification. The pipeline becomes active immediately.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Task Name | text_input | Yes | — | Custom name for the task |
| Billing Mode | dropdown | Yes | Pay-by-Event | Select the billing mode for the task |
| Data Provider | dropdown | Yes | Simple Message Queue (formerly MNS) | Select the data provider for the source |
| Queue Name | dropdown | Yes | eventbridge-dev | Select the queue for the source |
| Pattern Content | dropdown | Yes | Match All Events | Set the filter pattern for events |
| Select Alibaba Cloud Service | dropdown | Yes | Model/Agent Invocation (Alibaba Cloud Model Studio) | Select the service for transformation |
| Model Name | text_input | Yes | — | Enter the model name for invocation (e.g., qwen-max) |
| API Key | text_input | Yes | — | Enter the API key for Model Studio |
| Service Type | dropdown | Yes | Simple Message Queue (formerly MNS) | Select the service type for the sink |
| Queue Name | dropdown | Yes | eventbridge-online | Select the queue for the sink |
| Message Body (body) | dropdown | Yes | Partial Event | Select the message body format for the sink |

## 常见问题

Q: Where can I find the Event Streams page in the EventBridge console?
A: After logging into the EventBridge console, click **Event Streams** in the left navigation panel under the "Event Ingestion" section.

Q: What happens if I leave the Model Name field empty?
A: The transform step will fail validation. You must specify a valid model name such as **qwen-max** that is supported by Alibaba Cloud Model Studio.

Q: Can I change the source or sink queue after creating the event stream?
A: No, the source and sink configurations are immutable after creation. You must delete and recreate the event stream to change them.

Q: Do I need special permissions to use Model Studio in the transform step?
A: Yes, your account must have permissions to invoke models in Model Studio, and the provided API key must be active and scoped appropriately.

Q: Why is "Simple Message Queue (formerly MNS)" listed instead of just "MNS"?
A: The service was rebranded but retains compatibility; the console displays the updated name to reflect current product branding while indicating its origin.