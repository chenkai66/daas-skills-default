---
name: es-analytics
description: |
  This guide covers step-by-step console operations for Elasticsearch analytics and monitoring features, including viewing top search reports, dropdown suggestion reports, hint reports, and setting up Cloud Monitor alerts. It provides navigation paths, UI element references, form field details, and prerequisites for each operation.
  Trigger: Cloud Monitor, alerts, analytics, console, dashboard, dropdown suggestion, report, top search, 下拉提示, 分析, 告警, 报表, 报警, 控制台, 操作, 热门搜索, 界面, 监控, 管理台, 页面
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [分析搜索性能与用户行为](../../intent/es-analyze-performance/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# Elasticsearch 分析与监控 (Analytics and Monitoring) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 查看热门搜索报告 (View Top Search Report) | Console > Report Statistics > Top search report | Behavioral data must be uploaded; report available the day after upload | View user's most frequently searched keywords with core, traffic, click, and guided search metrics |
| 查看下拉提示报告 (View Dropdown Suggestion Report) | Console > OpenSearch > Statistical Reports > Drop-down Suggestion Report | OpenSearch application created; data collection enabled; behavioral data uploaded | Analyze effectiveness and click-through rate of dropdown search suggestions |
| 查看提示报告 (View Hint Report) | Console > OpenSearch > Statistical Reports > Hint Report | Behavioral data uploaded; T+1 data latency | View usage and performance metrics for search hint functionality |
| 设置监控告警 (Set Up Alerts) | Console > OpenSearch > Instance Management > Details | Alibaba Cloud account; access to OpenSearch console | Configure Cloud Monitor alert rules for OpenSearch instance metrics |

## 操作步骤

### 查看热门搜索报告 (View Top Search Report)

**Navigation**: Console > Report Statistics > Top search report

**Prerequisites**:
- Behavioral data must be uploaded
- The top search report is available the day after data upload

**Steps**:

1. In the left-side navigation pane, choose **Report Statistics** (menu)
   - Element: **Report Statistics** (menu) — left-side navigation panel

2. Select an application from the **Application Name** drop-down list
   - Element: **Application Name** (dropdown) — main content area

3. Select a model from the **Model name** drop-down list
   - Element: **Model name** (dropdown) — main content area

4. Click a **Metric category tab**
   - Element: **Metric category tab** (tab) — main content area

5. Set the **Date picker control** to a time period as needed
   - Element: **Date picker control** (dropdown) — main content area
   - Notes: By default, the report displays metrics for the day before the current day

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Application Name | dropdown | Yes | — | Selects the application for which the top search report is generated |
| Model name | dropdown | Yes | — | Selects the model used for generating the top search report |
| Date picker control | dropdown | No | — | Sets the time period for which the report is displayed |

### 查看下拉提示报告 (View Dropdown Suggestion Report)

**Navigation**: Console > OpenSearch > Statistical Reports > Drop-down Suggestion Report

**Prerequisites**:
- An OpenSearch application must be created
- Data collection feature must be enabled
- Behavioral data for user clicks, searches, and actions must be uploaded

**Steps**:

1. Navigate to the **Statistical Reports** section
   - Element: **Statistical Reports** (link) — navigation bar

2. Select the **Drop-down Suggestion Report**
   - Element: **Drop-down Suggestion Report** (link) — Statistical Reports page

3. Select an application from the **Application** dropdown
   - Element: **Application** (dropdown) — top of the report page

4. Select a model name from the **Model Name** dropdown
   - Element: **Model Name** (dropdown) — top of the report page

5. Choose a metric type from the **Metric Type** dropdown
   - Element: **Metric Type** (dropdown) — top of the report page

6. Set a time range using the **Date Control**
   - Element: **Date Control** (text_input) — top of the report page
   - Notes: Data is generated on a T+1 basis; today's data is available tomorrow.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Application | dropdown | Yes | — | Select the OpenSearch application to analyze. |
| Model Name | dropdown | Yes | — | Select the model used for generating drop-down suggestions. |
| Metric Type | dropdown | Yes | Core Metrics, Traffic Metrics, Click Metrics, Guided Search Metrics, Query Analysis Metrics | Choose the category of metrics to display in the report. |
| Time Range | text_input | No | — | Set the date or time span for which data should be displayed. Data is updated daily with a T+1 delay. |

### 查看提示报告 (View Hint Report)

**Navigation**: Console > OpenSearch > Statistical Reports > Hint Report

**Prerequisites**:
- Behavioral data must be uploaded to enable report generation
- Data processing has a one-day latency (T+1)
- The application, model name, metric type, and time range must be selected to view the chart

**Steps**:

1. Click on **Statistical Reports** in the navigation bar
   - Element: **Statistical Reports** (link) — navigation bar

2. Select **Hint Report** from the list of reports
   - Element: **Hint Report** (link) — Statistical Reports section

3. Select an application, model name, metric type, and time range
   - Element: **Application** (dropdown) — main content area
   - Notes: Use the date control to select a different date or time span

4. View the statistical chart
   - Element: **Chart** (tab) — main content area
   - Notes: Click the icon for a metric to show or hide it in the chart

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Application | dropdown | Yes | — | Select the application to analyze |
| Model Name | dropdown | Yes | — | Select the model used for hint generation |
| Metric Type | dropdown | Yes | Core Metrics, Traffic Metrics, Click Metrics, Guided Search Metrics | Choose the category of metrics to display |
| Time Range | dropdown | Yes | Last 7 days, Custom range | Set the time period for data analysis |

### 设置监控告警 (Set Up Alerts)

**Navigation**: Console > OpenSearch > Instance Management > Details

**Prerequisites**:
- Alibaba Cloud account
- Access to OpenSearch console

**Steps**:

1. Log on to the OpenSearch console and go to the **Instance Management** page
   - Element: **Instance Management** (link) — left navigation panel

2. Click **Details** on the instance
   - Element: **Details** (button) — main content area

3. In the upper-right corner, click **Cloud Monitor**
   - Element: **Cloud Monitor** (button) — upper-right corner
   - Notes: Displays the Cloud Monitor interface with current usage data

4. Go to the **One-click Alert** section in the OpenSearch console
   - Element: **One-click Alert** (button) — main content area
   - Notes: If status is Not Enabled, click Enable button

5. Navigate to Cloud Monitor console and enable one-click alerts for OpenSearch
   - Element: **Cloud Monitor** (link) — top navigation bar
   - Notes: Go to Alert Service > One-click Alert, find OpenSearch, and enable alerts

## 常见问题

Q: Where can I find the top search report in the console?
A: Navigate to Console > Report Statistics > Top search report in the left-side navigation panel.

Q: Why don't I see today's data in my analytics reports?
A: All analytics reports (top search, dropdown suggestion, hint) have a T+1 data generation delay, meaning today's data becomes available tomorrow.

Q: What permissions do I need to set up Cloud Monitor alerts for OpenSearch?
A: You need appropriate RAM permissions to access both the OpenSearch console and Cloud Monitor services, typically granted through your Alibaba Cloud account administrator.

Q: Can I customize the time range for dropdown suggestion reports?
A: Yes, you can set a custom time range using the Date Control field at the top of the Drop-down Suggestion Report page.

Q: What happens if I don't select a model name when viewing analytics reports?
A: The report will not load properly since both Application and Model Name are required fields for all analytics reports in the console.