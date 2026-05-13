---
name: es-ab_testing-guide
description: |
  This guide covers step-by-step console operations for configuring and managing A/B tests in Elasticsearch (OpenSearch) via the web management dashboard. It includes creating experiment groups, setting traffic allocation, selecting query analysis and sort policies, and viewing detailed A/B testing reports with core, behavioral, and transaction metrics. Users can evaluate algorithm changes before full rollout using this feature.
  Trigger: 控制台,console,操作,界面,管理台,dashboard,页面,A/B test,AB测试,configure test,配置实验,测试报告,A/B testing,experiment group,traffic allocation,scene_tag,flow_divider,whitelist,behavioral data collection,statistical report,query analysis,sort policy
---

# Elasticsearch A/B 测试 (A/B Testing) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 配置 A/B 测试 (Configure A/B Test) | Console > Feature Extensions > A/B Testing | - Click behavior data collection enabled<br>- At least one published sort policy or query analysis rule exists<br>- User has appropriate RAM permissions | Create and manage A/B testing experiments for search algorithms |
| 查看 A/B 测试报告 (View A/B Test Report) | Statistical Reports > A/B Testing Report | - Behavioral data uploaded<br>- `user_id` set in search requests<br>- Data collection enabled for certain metrics | View detailed statistical reports comparing experiment performance across multiple metric categories |

## 操作步骤

### 配置 A/B 测试 (Configure A/B Test)

**Navigation**: Console > Feature Extensions > A/B Testing

**Prerequisites**:
- Click behavior data collection must be enabled for comprehensive metrics
- At least one published sort policy or query analysis rule exists
- User has appropriate RAM permissions to access A/B testing features

**Steps**:

1. Navigate to the A/B Testing page
   - Element: **Feature Extensions > A/B Testing** (menu) — left navigation panel

2. Start the A/B testing creation wizard
   - Element: **Create** (button) — top-right corner of the A/B testing page

3. Enter a name for the experiment group
   - Element: **Experiment group name** (text_input) — main content area
   - Notes: Name cannot exceed 30 characters

4. Add an experiment within the group
   - Element: **Add Experiment** (button) — main content area

5. Configure experiment settings in the modal dialog
   - Element: **Configuration dialog box** (text_input) — modal popup
   - Notes: Only existing rules and policies in Published state are selectable. Configure query analysis, rough sort, and fine sort logic here.

6. Set the traffic percentage for the experiment
   - Element: **Experiment traffic** (text_input) — main content area
   - Notes: Minimum is 1%. Total traffic across all active experiments in the same group must not exceed 100%.

7. Complete the wizard
   - Element: **Finish** (button) — bottom of the wizard

8. Start the test (if not auto-started)
   - Element: **Start Test** (button) — Actions column in the experiment group list
   - Notes: Available only for groups in 'To be tested' or 'Stopped' state

9. View experiment details and statistics
   - Element: **Details** (link) — A/B testing experiment group list page
   - Notes: Also accessible via Statistical Report > A/B Testing Report

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Experiment group name | text_input | Yes | — | Display name for the experiment group; cannot exceed 30 characters |
| Experiment name | text_input | Yes | — | Custom name for the experiment; cannot exceed 30 characters |
| Query analysis type | dropdown | No | Same as online, Custom | Selects whether to use the current online logic or a custom rule |
| Sort policy type | dropdown | No | Same as online, Custom | Selects whether to use the current online logic or a custom policy |
| Experiment traffic | number_input | Yes | — | Percentage of traffic allocated to this experiment; minimum 1% |

### 查看 A/B 测试报告 (View A/B Test Report)

**Navigation**: Statistical Reports > A/B Testing Report

**Prerequisites**:
- Behavioral data must be uploaded to enable report generation
- The `user_id` parameter must be set in search requests when using SDK or API
- Data collection feature must be enabled for certain metrics

**Steps**:

1. Navigate to the Statistical Reports section
   - Element: **Statistical Reports** (menu) — left navigation panel

2. Open the A/B Testing Report page
   - Element: **A/B Testing Report** (link) — main content area

3. Select filters to scope the report
   - Element: **Application** (dropdown) — top-right corner
   - Notes: Additional filters include Experiment Group, Experiment, Metric Type, and Time Range. All are required.

4. Analyze the time-series chart
   - Element: **Chart legend** (button) — chart area
   - Notes: Click the icon next to a metric name to show or hide it in the chart. Metrics update based on selected filters.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Application | dropdown | Yes | — | Select the application for which you want to view the A/B testing report. |
| Experiment Group | dropdown | Yes | — | Select the experiment group to compare in the report. |
| Experiment | dropdown | Yes | — | Select the specific experiment to analyze. |
| Metric Type | dropdown | Yes | Core Metrics, Traffic Metrics, Behavioral Metrics, Transaction Metrics, User Analysis Metrics | Choose the category of metrics to display in the report. |
| Time Range | dropdown | Yes | Last 7 days, Last 30 days, Custom date range | Set the time period for which the report data is displayed. |

## 常见问题

Q: Where can I find the A/B testing feature in the console?
A: You can access A/B testing under two paths: (1) Console > Feature Extensions > A/B Testing for configuration, and (2) Statistical Reports > A/B Testing Report for viewing results.

Q: What happens if I leave the "Query analysis type" or "Sort policy type" as "Same as online"?
A: The experiment will inherit the currently active (online) query analysis rule or sort policy. This is useful for baseline comparisons or when only part of the pipeline is being tested.

Q: Can I modify the traffic percentage after starting an A/B test?
A: Yes, you can edit the traffic allocation for an experiment while it is running, as long as the total traffic across all experiments in the group remains ≤100%.

Q: Why are some metrics missing from my A/B testing report?
A: Certain metrics (especially behavioral and transaction metrics) require behavioral data to be uploaded and the `user_id` parameter to be included in search requests. Ensure data collection is enabled and properly configured.

Q: Do I need special permissions to create or view A/B tests?
A: Yes, your RAM user must have permissions to access the A/B testing feature in OpenSearch, including actions like `opensearch:CreateABTest`, `opensearch:ListABTests`, and `opensearch:GetABTestReport`.