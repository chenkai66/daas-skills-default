---
name: idaas-reporting
description: |
  This guide covers step-by-step console operations for viewing user activity and metrics reports in the IDaaS (CIAM) platform. It includes navigation to the Overview and Report Analysis sections, filtering by application and time range, and interpreting statistical charts such as geographic distribution, registration sources, authentication methods, and device usage.  
  Trigger: 控制台,console,操作,界面,管理台,dashboard,页面,reporting,analytics,metrics,overview,用户报告,user reports,审计,audit,报表分析,report analysis,数据概览,data overview,统计图表,statistical charts
---

# IDaaS 报告 (Reporting) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 查看用户报告 (View User Reports) | Console > CIAM > Overview 或 Console > CIAM > Audit > Report analysis | Administrator account with report viewing permissions, Access to the CIAM management platform | View user activity metrics including active users, geographic distribution, registration sources, and device usage |

## 操作步骤

### 查看用户报告 (View User Reports)

**Navigation**: Console > CIAM > Overview, or Console > CIAM > Audit > Report analysis

**Prerequisites**:
- Administrator account with report viewing permissions
- Access to the CIAM management platform

**Steps**:

1. Log on to the CIAM management platform  
   - Element: **Log on** (button) — top-right corner  
   - Notes: Ensure you are using an account with sufficient permissions to view reports.

2. Navigate to the Overview section  
   - Element: **Overview** (tab) — main navigation panel  
   - Notes: This tab provides a high-level summary of user metrics.

3. Alternatively, access detailed reports via the audit menu  
   - Element: **Audit** (menu) — left navigation panel  
   - Notes: After clicking **Audit**, select **Report analysis** from the submenu.

4. Filter reports by application  
   - Element: **Select application** (dropdown) — top section of the report page  
   - Notes: You can select a specific application or choose 'all applications'.

5. Set the access period for data analysis  
   - Element: **Access Period** (dropdown) — top section of the report page  
   - Notes: Date span cannot exceed 30 days. Choose between daily selection or a custom date range.

6. Switch between predefined time ranges  
   - Element: **Last Seven Days/Last Month** (tab) — date range selection area  
   - Notes: These tabs provide quick access to common reporting periods.

7. View user access geographic distribution  
   - Element: **Access geographic distribution** (panel) — main content area  
   - Notes: Larger dots indicate higher access frequency from that region.

8. Inspect registration source breakdown  
   - Element: **Registration source** (pie chart) — main content area  
   - Notes: Hover over segments to see the percentage contribution of each registration channel.

9. Review authentication method usage  
   - Element: **Authentication method** (pie chart) — main content area  
   - Notes: Hover to reveal the percentage of users authenticating via each method (e.g., password, SMS, SSO).

10. Analyze logon channels by device type  
    - Element: **Use equipment** (bar chart) — main content area  
    - Notes: Shows distribution of user logins across device types (e.g., mobile, desktop).

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Select application | dropdown | No | All applications, Specific application name | Filter reports by application. |
| Access Period | dropdown | No | Daily selection, Date span selection (max 30 days) | Define the time range for access volume statistics. |
| Last Seven Days/Last Month | tab | No | Last Seven Days, Last Month | Switch between different time ranges for user visits analysis. |

## 常见问题

Q: Where can I find user activity reports in the IDaaS console?  
A: You can access user reports via two paths: **Console > CIAM > Overview** for a summary view, or **Console > CIAM > Audit > Report analysis** for detailed analytics.

Q: Can I view reports for a specific application only?  
A: Yes. Use the **Select application** dropdown at the top of the report page to filter data for a single application or view all applications combined.

Q: Why is my date range limited to 30 days in the report analysis?  
A: The **Access Period** selector enforces a maximum span of 30 days to ensure performance and data clarity. For longer trends, use the **Last Month** tab or export data periodically.

Q: Do I need special permissions to view these reports?  
A: Yes. You must have an administrator account with explicit report viewing permissions in the CIAM platform.

Q: How do I interpret the geographic distribution map?  
A: The **Access geographic distribution** chart uses dot size to represent access frequency—larger dots indicate regions with more user activity. Hover over areas for precise counts if supported.