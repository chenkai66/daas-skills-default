---
name: terraform-eventbus
description: |
  This guide covers step-by-step console operations for managing event buses and creating ActionTrail trails using Terraform in the Alibaba Cloud console. It includes navigation paths, prerequisites, UI interactions, and verification steps for EventBridge and ActionTrail services. Users can perform tasks such as viewing event buses, verifying Terraform-deployed resources, and confirming trail creation through the web interface.
  Trigger: ActionTrail, audit, console, create, dashboard, event, event bus, event-driven, integration, logging, manage, messaging, notification, trail, 控制台, 操作, 界面, 管理台, 页面
---

# Terraform 事件管理 (Event Management) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 管理事件总线 (Manage Event Buses) | Console > EventBridge > Event Buses | EventBridge is activated, Simple Message Queue (SMQ) is activated, RAM user with minimum required permissions | View and verify event buses and event sources created via Terraform |
| 创建 ActionTrail 跟踪 (Create ActionTrail Trail) | Console > ActionTrail > Trails > Create Trail | Prepare a Terraform runtime environment, Use a RAM user with least privilege, Attach the required policy to the RAM user | Confirm successful creation of an ActionTrail trail that delivers events to Simple Log Service |

## 操作步骤

### 管理事件总线 (Manage Event Buses)

**Navigation**: Console > EventBridge > Event Buses

**Prerequisites**:
- EventBridge is activated
- Simple Message Queue (SMQ) is activated
- RAM user with minimum required permissions

**Steps**:

1. Log on to the **EventBridge console**
   - Element: **EventBridge console** (link) — top navigation bar
   - Notes: Ensure you select the correct region where your event bus was created via Terraform

2. Navigate to the **Event Buses** page
   - Element: **Event Buses** (link) — left-side navigation pane
   - Notes: This page lists all event buses in the selected region

3. View details of your event bus
   - Element: **[Event Bus Name]** (table_row) — main table on Event Buses page
   - Notes: Click the name of the event bus created by Terraform to open its detail view

4. Verify associated event sources
   - Element: **Event Sources** (tab) — within the event bus detail page
   - Notes: Confirm that the event source defined in your Terraform configuration appears here

**Form Fields**: —

### 创建 ActionTrail 跟踪 (Create ActionTrail Trail)

**Navigation**: Console > ActionTrail > Trails > Create Trail

**Prerequisites**:
- Prepare a Terraform runtime environment
- Use a RAM user with least privilege
- Attach the required policy to the RAM user

**Steps**:

1. Log on to the **ActionTrail console**
   - Element: **ActionTrail console** (link) — top navigation bar or service menu
   - Notes: Select the region matching your Terraform deployment

2. Go to the **Trails** page
   - Element: **Trails** (link) — left-side navigation pane
   - Notes: This page displays all existing trails

3. Locate your newly created trail
   - Element: **[Trail Name]** (table_row) — trails list table
   - Notes: The trail name should match the one specified in your Terraform configuration; verify its status is **Active**

4. (Optional) View trail details
   - Element: **[Trail Name]** (link) — click the trail name in the table
   - Notes: Confirm delivery settings point to the correct Simple Log Service project and logstore

**Form Fields**: —

## 常见问题

Q: Where can I verify that my Terraform-created event bus exists in the console?
A: After running `terraform apply`, log in to the EventBridge console, navigate to Event Buses, and look for your event bus by name in the list. Click it to confirm associated event sources and rules.

Q: Do I need to configure anything in the console if I manage resources entirely with Terraform?
A: No configuration is needed in the console for creation, but the console is essential for verification, monitoring, and troubleshooting. Always use the console to validate that Terraform-deployed resources appear as expected.

Q: Why doesn’t my ActionTrail trail show up in the console after `terraform apply`?
A: Ensure you are viewing the correct region in the ActionTrail console. Also confirm that the RAM user used by Terraform has sufficient permissions and that the trail name matches exactly. The trail may take a few seconds to appear after creation.

Q: Can I modify an event bus created by Terraform through the console?
A: While technically possible, it is strongly discouraged. Manual changes in the console will cause drift from your Terraform state, leading to unexpected behavior during future `terraform apply` runs. Always manage infrastructure through Terraform code.

Q: What permissions does my RAM user need to view these resources in the console?
A: To view event buses, the RAM user needs `eventbridge:ListEventBuses` and `eventbridge:DescribeEventBus`. For ActionTrail trails, `actiontrail:DescribeTrails` and `actiontrail:GetTrailStatus` are required. Full read access policies like `AliyunEventBridgeReadOnlyAccess` and `AliyunActionTrailReadOnlyAccess` are recommended for verification purposes.