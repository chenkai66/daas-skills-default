---
name: rds-query-opt
description: |
  This guide covers console operations for enabling and managing the pg_hint_plan extension in ApsaraDB RDS PostgreSQL to customize SQL query execution plans. It includes steps to install, upgrade, or uninstall the extension via the web console, along with required form fields and navigation paths. The guide supports performance tuning through hint-based plan control without modifying application code.
  Trigger: 控制台,console,操作,界面,管理台,dashboard,页面,pg_hint_plan,query plan,hint,优化,执行计划,performance optimization,query optimization,RDS PostgreSQL,extension management,plug-ins,SQL hints,execution plan customization,instance management,database tuning
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [优化数据库性能](../../intent/rds-optimize-performance/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# ApsaraDB RDS 性能优化 (Performance Optimization) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 自定义查询计划 (Customize Query Plan) | Console > RDS > Instances > Instance ID > Plug-ins > Extension Management | An RDS PostgreSQL 10 or later instance; a privileged account; for PostgreSQL 17, minor engine version ≥ 20241030 | Install or manage the pg_hint_plan extension to override default query plans using SQL comment hints |

## 操作步骤

### 自定义查询计划 (Customize Query Plan)

**Navigation**: Console > RDS > Instances > Instance ID > Plug-ins > Extension Management

**Prerequisites**:
- An RDS PostgreSQL 10 or later instance
- A privileged account on the instance
- For RDS PostgreSQL 17: minor engine version must be 20241030 or later

**Steps**:

1. Go to the RDS instance list and select a region  
   - Element: **RDS instance list** (link) — top navigation panel  

2. Click the instance ID to open its details page  
   - Element: **instance ID** (link) — main content area  

3. In the left navigation panel, click **Plug-ins**  
   - Element: **Plug-ins** (menu) — left navigation panel  

4. On the Extension Management page, click the **Uninstalled Extensions** tab  
   - Element: **Uninstalled Extensions** (tab) — top of page  

5. Locate **pg_hint_plan** in the extension list and click **Install** in the Actions column  
   - Element: **Install** (button) — Actions column  

6. In the installation dialog, select the **Target Database** and **Privileged Account**, then click **OK**  
   - Element: **OK** (button) — dialog box  
   - Notes: Both fields are required. The selected account must have permissions to install extensions.

7. After installation, verify the extension status by clicking the **Installed Extensions** tab  
   - Element: **Installed Extensions** (tab) — top of page  

8. (Optional) To upgrade or remove the extension, click **Upgrade** or **Uninstall** in the Actions column  
   - Element: **Upgrade** (button) — Actions column  
   - Notes: If no **Upgrade** button appears, the extension is already at the latest version.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Target Database | dropdown | Yes | — | The database where the extension will be installed. |
| Privileged Account | dropdown | Yes | — | A database user with sufficient privileges to install extensions. |

## 常见问题

Q: Where can I find the pg_hint_plan extension in the RDS console?
A: Navigate to your RDS PostgreSQL instance > **Plug-ins** > **Extension Management**, then switch to the **Uninstalled Extensions** tab to locate and install it.

Q: What happens if I don’t select a privileged account during installation?
A: The installation will fail. You must choose a database user with superuser or equivalent privileges to install extensions like pg_hint_plan.

Q: Can I modify the pg_hint_plan configuration after installation through the console?
A: No. The console only supports installing, upgrading, or uninstalling the extension. Actual hint usage is done by embedding /*+ ... */ comments in your SQL queries.

Q: Why doesn’t the Upgrade button appear for pg_hint_plan?
A: The **Upgrade** button only appears when a newer version of the extension is available. If it’s missing, your extension is already up to date.

Q: Do I need to restart the RDS instance after installing pg_hint_plan?
A: No. The pg_hint_plan extension takes effect immediately after installation and does not require an instance restart.