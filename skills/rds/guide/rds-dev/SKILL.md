---
name: rds-dev
description: |
  This guide covers step-by-step console operations for using the pldebugger extension to debug stored procedures in ApsaraDB RDS for PostgreSQL via pgAdmin 4. It includes enabling the required plugin, installing the debugging extension, and initiating debug sessions on functions written in plpgsql, plpython, plperl, or pltcl.  
  Trigger: 控制台,console,操作,界面,管理台,dashboard,页面,stored procedure,debug,pldebugger,development,调试存储过程,数据库开发,pgAdmin,extension,shared_preload_libraries,CREATE EXTENSION,pldbgapi,breakpoint,step into,step over,continue,function stack,local variables
---

# ApsaraDB RDS 开发工具 (Development Tools) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 调试存储过程 (Debug Stored Procedure) | Console > ApsaraDB RDS > PostgreSQL Instances > [Instance] > Database Management > SQL Console | An ApsaraDB RDS for PostgreSQL instance with major engine version 10-17 and minimum minor engine version 20230830 or later; a privileged account; pgAdmin 4 v4.19 or later | Enable pldebugger, install pldbgapi extension, and debug functions line by line using pgAdmin 4 |

## 操作步骤

### 调试存储过程 (Debug Stored Procedure)

**Navigation**: Console > ApsaraDB RDS > PostgreSQL Instances > [Instance] > Database Management > SQL Console

**Prerequisites**:
- An ApsaraDB RDS for PostgreSQL instance with major engine version 10–17 and minimum minor engine version 20230830 or later
- A privileged account on the instance
- pgAdmin 4 v4.19 or later installed locally (used alongside the web console for debugging)

**Steps**:

1. **Set the shared_preload_libraries parameter to include plugin_debugger**
   - Element: **shared_preload_libraries parameter** (text_input) — located in the Instance Configuration section of the instance details page
   - Notes: Append `plugin_debugger` to the existing value. Example: `'pg_stat_statements,auto_explain,plugin_debugger'`. After updating, restart the instance for the change to take effect.

2. **Connect to the database using a privileged account**
   - Element: **Connect to Database** (button) — located in the SQL Console interface after selecting your target database
   - Notes: Ensure you are connected with an account that has superuser privileges (e.g., the initial account created during instance setup).

3. **Run the CREATE EXTENSION pldbgapi; SQL command**
   - Element: **Run** (button) — located in the SQL Console toolbar above the query editor
   - Notes: Execute the exact command: `CREATE EXTENSION pldbgapi;`. This installs the debugging API required by pldebugger.

4. **Right-click the function to debug**
   - Element: **Debug** (context_menu) — appears in the Object Browser (typically left panel in pgAdmin 4) when right-clicking a function under Schemas > [schema] > Functions
   - Notes: The "Debug" option only appears if the function is written in a supported procedural language (plpgsql, plpython, plperl, or pltcl) and pldbgapi is installed.

5. **Use the debugging toolbar to step through execution**
   - Element: **Step Into** (button) — located in the Debugging Pane that opens after starting a debug session
   - Notes: Other available controls include **Step Over**, **Continue**, **Add Breakpoint**, and **Stop**. The pane displays local variables and the function call stack in real time.

**Form Fields**: None

## 常见问题

Q: Where do I configure the shared_preload_libraries parameter?
A: Navigate to your RDS PostgreSQL instance in the ApsaraDB RDS console, go to **Parameters** or **Instance Configuration**, search for `shared_preload_libraries`, and edit its value to include `plugin_debugger`.

Q: Why doesn’t the "Debug" option appear when I right-click my function in pgAdmin 4?
A: The "Debug" option only appears if: (1) the pldbgapi extension is installed in the current database, (2) the function uses a supported language (plpgsql/plpython/plperl/pltcl), and (3) you are connected as a privileged user.

Q: Do I need to restart the RDS instance after modifying shared_preload_libraries?
A: Yes. The `shared_preload_libraries` parameter requires a restart to take effect. The console will prompt you to restart, or you can manually trigger a restart from the instance overview page.

Q: Can I debug stored procedures directly in the ApsaraDB RDS web console?
A: No. The web-based SQL Console supports running `CREATE EXTENSION` and managing configurations, but actual debugging (breakpoints, stepping, variable inspection) must be done in pgAdmin 4 connected to your RDS instance.

Q: What PostgreSQL versions support pldebugger in ApsaraDB RDS?
A: Major versions 10 through 17 are supported, provided the minor engine version is 20230830 or later. Check your instance’s engine version in the **Basic Information** section of the console.