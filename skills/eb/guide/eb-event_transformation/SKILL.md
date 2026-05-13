---
name: eb-event_transformation
description: |
  This guide covers step-by-step console operations for starting a connector in the EventBridge event transformation (事件转换) workflow. It includes navigation paths, UI interactions, and prerequisites required to initiate a connector via the web-based management interface.  
  Trigger: 控制台,console,操作,界面,管理台,dashboard,页面,connector console,start connector,event processing UI,message processing console,agent management,API destination console,connection management UI,事件转换,启动连接器,EventBridge console,connector management,web UI,GUI操作,management dashboard,console navigation,connector start button,confirmation dialog
---

# EventBridge 事件转换 (Event Transformation) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 启动连接器（控制台）(Start Connector - Console) | Console > EventBridge > Connectors > Start Connector | A connector is created. For more information, see Create a connector | Start an existing connector from the EventBridge console interface |

## 操作步骤

### 启动连接器（控制台）(Start Connector - Console)

**Navigation**: Console > EventBridge > Connectors > Start Connector

**Prerequisites**:
- A connector is created. For more information, see Create a connector

**Steps**:

1. Click on the connector to start  
   - Element: **Start** (button) — located on the Connector details page  
   - Notes: Ensure the connector is in a state that allows starting (e.g., not already running or in error state).

2. Confirm the start action  
   - Element: **Confirm** (button) — appears in the Confirmation dialog after clicking Start  
   - Notes: Review the details before confirming. The action cannot be undone once confirmed.

**Form Fields**: None

## 常见问题

Q: Where can I find the Start button for my connector?
A: Navigate to the EventBridge console, go to Connectors, select your specific connector to open its details page, and look for the **Start** button in the top section of the page.

Q: What happens if I try to start a connector that is already running?
A: The **Start** button will be disabled or hidden if the connector is already in a running state. You must stop it first before restarting.

Q: Do I need special permissions to start a connector in the console?
A: Yes, your RAM user must have the `eventbridge:StartConnector` permission attached via a policy to perform this operation.

Q: Is there a delay after clicking Confirm before the connector actually starts?
A: Yes, after clicking **Confirm**, the system initiates the startup process. The status may take a few seconds to update from "Starting" to "Running" — wait for the status indicator to change.

Q: Can I cancel the start action after clicking Confirm?
A: No, once you click **Confirm** in the confirmation dialog, the start request is submitted and cannot be canceled. Ensure all settings are correct before confirming.