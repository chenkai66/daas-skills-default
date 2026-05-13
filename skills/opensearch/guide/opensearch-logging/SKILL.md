---
name: opensearch-logging
description: |
  This guide covers console-based operations for OpenSearch Logging and Monitoring, including configuring SDK logging output, monitoring applications via CloudMonitor, and viewing business operation reports. It provides step-by-step navigation and UI interaction instructions for users and automation tools.
  Trigger: CloudMonitor, SDK logging, configure logging, console, dashboard, log outputs, logging, metrics, report, 业务报表, 控制台, 操作, 日志配置, 界面, 监控, 管理台, 页面
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [监控与分析日志](../../intent/opensearch-monitor-logs/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# OpenSearch 日志与监控 (Logging and Monitoring) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 配置SDK日志 (Configure SDK Logging) | Not applicable (code-level configuration) | Added the OpenSearch SDK for Java dependency to your pom.xml | Set up log4j to output SDK logs to console and rolling files for debugging |
| 监控应用 (Monitor Application) | Console > OpenSearch > Instance Management > Details > View CloudMonitor Metrics | Alibaba Cloud account, OpenSearch instance created | Integrate with CloudMonitor to view metrics and configure alert rules |
| 查看业务运营报表 (View Business Operation Report) | Report Statistics > Business Operation Report | Access to OpenSearch console, Application configured for metrics collection | Analyze application performance across core, traffic, user, and query metrics |

## 操作步骤

### 配置SDK日志 (Configure SDK Logging)

**Navigation**: Not applicable — this is a code-level configuration, not a console operation.

**Prerequisites**:
- Added the OpenSearch SDK for Java dependency to your pom.xml

**Steps**:

This operation does **not** involve console interactions. It requires adding a logging binding (e.g., Log4j) and creating a `log4j2.xml` configuration file in your Java project to enable SDK log output to the console and rolling log files. Since this is a development-time setup and not performed in the web console, no UI elements or Playwright steps are applicable.

> **Note**: This function is included in the skill because users may search for "日志配置" or "logging" in the context of OpenSearch, but the actual configuration occurs in code, not the console.

---

### 监控应用 (Monitor Application)

**Navigation**: Console > OpenSearch > Instance Management > Details > View CloudMonitor Metrics

**Prerequisites**:
- Alibaba Cloud account
- OpenSearch instance created

**Steps**:

1. Log on to the OpenSearch console and select the correct edition.
   - Element: **OpenSearch edition selector** (dropdown) — upper-left corner
   - Notes: Select 'OpenSearch High-performance Search Edition'

2. Navigate to your instance and open its details page.
   - Element: **Details** (button) — Actions column
   - Notes: Click this button next to your target instance

3. Access CloudMonitor metrics from the instance details page.
   - Element: **View CloudMonitor Metrics** (button) — upper-right corner
   - Notes: This redirects you to the CloudMonitor integration view

4. Enable proactive alerting if not already active.
   - Element: **Initiative Alert** (button) — Instance Management page
   - Notes: Appears after viewing CloudMonitor metrics

5. If Initiative Alert is disabled, activate it.
   - Element: **Enable Now** (button) — Initiative Alert dialog
   - Notes: Confirm enabling real-time alerting

6. Go to the CloudMonitor console to manage alerts.
   - Element: **Alerts > Initiative Alert** (menu) — CloudMonitor console
   - Notes: Locate OpenSearch in the service list and ensure Initiative Alert is turned on

**Form Fields**: None

---

### 查看业务运营报表 (View Business Operation Report)

**Navigation**: Report Statistics > Business Operation Report

**Prerequisites**:
- Access to OpenSearch console
- Application configured for metrics collection

**Steps**:

1. Navigate to the Business Operation Report page.
   - Element: **Report Statistics > Business Operation Report** (link) — left-side navigation pane
   - Notes: Expand "Report Statistics" if needed

2. Select the OpenSearch application to analyze.
   - Element: **Application Name** (dropdown) — top section of the page
   - Notes: Required field; choose from your deployed applications

3. Choose a business scenario for focused analysis.
   - Element: **Business Scenario** (dropdown) — top section of the page
   - Notes: Required field; options depend on your application setup

4. Adjust the time range for the report.
   - Element: **Date picker** (text_input) — top section of the page
   - Notes: Enter or select start and end dates

5. Explore metric trends within each category.
   - Element: **Change Trends in Metrics** (dropdown) — metric category tabs
   - Notes: Available under tabs like Core Metrics, Traffic Metrics, etc.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Application Name | dropdown | Yes | `<select an application>` | Select the OpenSearch application to analyze |
| Business Scenario | dropdown | Yes | `<select a scenario>` | Select the business scenario to focus on |

## 常见问题

Q: Where can I find the Business Operation Report in the OpenSearch console?
A: Navigate via the left-side menu: **Report Statistics > Business Operation Report**. Ensure your application has metrics collection enabled.

Q: Do I need to configure anything in the console to enable SDK logging?
A: No. SDK logging is configured in your application code using a logging framework like Log4j. It does not require any console operations.

Q: Why can't I see the "View CloudMonitor Metrics" button on my instance page?
A: Ensure you are using the **OpenSearch High-performance Search Edition** and that your instance is in an active state. The button only appears for supported editions.

Q: Can I modify the date range after loading the Business Operation Report?
A: Yes. Use the **Date picker** (text_input) at the top of the page to change the time range and refresh the displayed metrics.

Q: What permissions are required to view CloudMonitor metrics for OpenSearch?
A: Your Alibaba Cloud account must have read access to both OpenSearch and CloudMonitor services. Typically, this is granted via RAM policies such as `AliyunCloudMonitorReadOnlyAccess` and `AliyunOpenSearchReadOnlyAccess`.