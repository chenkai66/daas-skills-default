---
name: rds-database_extensions
description: |
  This guide covers console-based operations for managing database extensions in ApsaraDB RDS, including enabling, disabling, and configuring PostgreSQL-compatible extensions such as pgcrypto, uuid-ossp, hstore, jsonb, and postgis. It provides step-by-step instructions for navigating the RDS console, selecting extensions, setting schema and version parameters, and applying changes through the UI. Suitable for users performing extension management via browser or automation tools like Playwright.
  Trigger: 控制台,console,操作,界面,管理台,dashboard,页面,数据库扩展,PostgreSQL扩展,扩展管理,extension console,extension management guide,how to manage extensions,extension UI,extension plugin console,PostgreSQL plugin,database plugin management,extension setup,extension configuration UI,RDS extension guide
---

# ApsaraDB RDS 数据库扩展 (Database Extensions) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 管理数据库扩展 (Manage Database Extensions) | Console > ApsaraDB RDS > Instances > [Instance Name] > Extensions | An ApsaraDB RDS instance must be created and running; The user must have sufficient permissions to manage extensions | Enable, disable, or configure supported PostgreSQL extensions like pgcrypto, postgis, and hstore |

## 操作步骤

### 管理数据库扩展 (Manage Database Extensions)

**Navigation**: Console > ApsaraDB RDS > Instances > [Instance Name] > Extensions

**Prerequisites**:
- An ApsaraDB RDS instance must be created and running
- The user must have sufficient permissions to manage extensions

**Steps**:

1. Navigate to the **Extensions** tab in the left navigation panel.
   - Element: **Extensions** (tab) — location description: left navigation panel
   - Notes: This tab is only visible for RDS instances that support extension management (e.g., PostgreSQL 14+)

2. Click the **Enable Extension** button to begin adding a new extension.
   - Element: **Enable Extension** (button) — location description: top-right corner
   - Notes: This button may be disabled if the instance does not support extension management or if no extensions are available

3. Select an extension from the **Extension List** dropdown.
   - Element: **Extension List** (dropdown) — location description: main content area
   - Notes: Available options include pgcrypto, uuid-ossp, hstore, jsonb, and postgis. The list varies by engine version.

4. Configure optional settings such as **Schema** and **Version** if required by the selected extension.
   - Element: **Configuration Settings** (text_input) — location description: main content area
   - Notes: Some extensions require a schema name; leaving it blank defaults to "public". Version selection may affect compatibility.

5. Click **Confirm** to apply the changes.
   - Element: **Confirm** (button) — location description: bottom of form
   - Notes: Enabling certain extensions may trigger an automatic instance restart. Wait for the success message before proceeding.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Extension Name | dropdown | Yes | pgcrypto, uuid-ossp, hstore, jsonb, postgis | Select the database extension to enable or disable |
| Schema | text_input | No | — | Specify the schema where the extension will be installed (default: public) |
| Version | dropdown | No | latest, 1.0, 2.0 | Choose the version of the extension to install |

## 常见问题

Q: Where can I find the Extensions management page in the ApsaraDB RDS console?
A: After selecting your RDS instance from the Instances list, click the **Extensions** tab in the left navigation panel. This tab only appears for compatible engines like PostgreSQL 14 or higher.

Q: What happens if I leave the Schema field empty when enabling an extension?
A: The extension will be installed in the default **public** schema. You can specify a different schema if your application requires isolation or custom organization.

Q: Can I modify or disable an extension after it has been enabled?
A: Yes, once an extension is enabled, you can return to the Extensions page to disable it or reconfigure its settings, subject to database engine constraints.

Q: Do I need special permissions to manage database extensions?
A: Yes, your RAM user or account must have the necessary permissions (e.g., AliyunRDSFullAccess or custom policies granting rds:ModifyDBInstanceSpec and rds:DescribeExtensions).

Q: Will enabling an extension cause my RDS instance to restart?
A: Some extensions require a restart to take effect. The console will indicate this during confirmation. Always schedule changes during maintenance windows to minimize disruption.