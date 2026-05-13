---
name: rds-reporting
description: |
  This guide covers step-by-step console operations for setting up SQL Server Reporting Services (SSRS) on an ECS instance and configuring a data source to connect to an ApsaraDB RDS for SQL Server instance. It includes navigation paths, UI element identification, form field specifications, and prerequisites for successful report server configuration.  
  Trigger: 控制台,console,操作,界面,管理台,dashboard,页面,UI,web interface,portal,management console,操作指南,how to,steps,procedure,workflow,navigate,click,button,menu,option,setting,configuration,setup,configure
---

# ApsaraDB RDS 商业智能 (Business Intelligence) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| SSRS设置 (SSRS Setup) | Console > ECS > Instances > Install SSRS | An RDS instance is created, An ECS instance that runs a Windows operating system is created, SQL Server is installed on the ECS instance | Install SSRS on an ECS instance and configure a data source to connect to an ApsaraDB RDS for SQL Server instance for report generation. |

## 操作步骤

### SSRS设置 (SSRS Setup)

**Navigation**: Console > ECS > Instances > Install SSRS

**Prerequisites**:
- An RDS instance is created
- An ECS instance that runs a Windows operating system is created
- SQL Server is installed on the ECS instance

**Steps**:

1. Download and install SSRS on the ECS instance  
   - Element: **Download and install SSRS** (link) — main content area

2. Open Report Server Configuration Manager and connect to the report server  
   - Element: **Connect** (button) — top-right corner  
   - Notes: Report Server Configuration Manager automatically displays all the report server instances in the ECS instance. If multiple instances exist, select one as needed.

3. Configure service account and web service URL  
   - Element: **Service Account** (tab) — left navigation panel

4. Create a report server database in the ECS instance  
   - Element: **Database** (tab) — left navigation panel

5. Select 'Create a new report server database' and proceed through the wizard  
   - Element: **Create a new report server database** (radio) — right side of the page

6. Enter database name and select language for the script  
   - Element: **Next** (button) — bottom of the page

7. Configure credentials for the account to connect to the report server  
   - Element: **Next** (button) — bottom of the page

8. Confirm summary and click Finish to create the database  
   - Element: **Finish** (button) — bottom of the page

9. Set the Web Portal URL and apply changes  
   - Element: **Web Portal URL** (tab) — left navigation panel

10. Click Apply to enable the web portal URL  
    - Element: **Apply** (button) — top-right corner

11. Go to the Web portal of the report server using the generated URL  
    - Element: **URL** (link) — top-right corner

12. Create a new data source from the upper-right menu  
    - Element: **New** (menu) — upper-right corner

13. Select 'Data Source' from the cascade menu  
    - Element: **Data Source** (menu) — upper-right corner

14. Configure data source properties including name, description, and visibility  
    - Element: **Name** (text_input) — Properties section  
    - Notes: The name cannot contain special characters: / @ $ & * + = < > : ' , ? | \\

15. Set the connection type to Microsoft SQL Server  
    - Element: **Type** (dropdown) — Connections section

16. Enter the connection string in the format Data Source=Endpoint; Initial Catalog=DatabaseName  
    - Element: **Connection String** (text_input) — Connections section  
    - Notes: Make sure the ECS instance's IP is added to the RDS instance's IP whitelist.

17. Select 'Use the following credentials' for authentication  
    - Element: **Use the following credentials** (radio) — Credentials section

18. Choose 'Database username and password' as credential type  
    - Element: **Database username and password** (radio) — Credentials section

19. Enter the RDS database username  
    - Element: **Username** (text_input) — Credentials section

20. Enter the RDS database password  
    - Element: **Password** (text_input) — Credentials section

21. Click Create to finalize the data source  
    - Element: **Create** (button) — bottom of the page

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Name | text_input | Yes | — | Enter the name of the data source. The name cannot contain the following special characters: / @ $ & * + = < > : ' , ? / \\ |
| Description | text_input | No | — | Specify a description for the data source to identify different data sources. |
| Hide | checkbox | No | — | Select this option to hide the data source. |
| Enable the Data Source | checkbox | No | — | Check to enable this data source. |
| Type | dropdown | Yes | Microsoft SQL Server | Select a type for the data source. Select Microsoft SQL Server. |
| Connection String | text_input | Yes | — | Specify the endpoint and the database name of the ApsaraDB RDS for SQL Server instance in the Data Source=<Endpoint of the RDS instance>; Initial Catalog=<Database name> format. |
| Data Source Login | radio | Yes | Use the following credentials | Select Use the following credentials. |
| Credential Type | radio | Yes | Database username and password | Select Database username and password. |
| Username | text_input | Yes | — | The database account associated with the RDS SQL Server instance. |
| Password | text_input | Yes | — | The password for the database account on the RDS SQL Server instance. |

## 常见问题

Q: Where do I find the Report Server Configuration Manager after installing SSRS?
A: After installing SSRS on your Windows-based ECS instance, you can launch Report Server Configuration Manager from the Start menu or via the installation directory. It is a local application, not accessed through the Alibaba Cloud console.

Q: What should I do if the connection to the RDS instance fails when creating a data source?
A: Ensure that the ECS instance’s public or private IP address (depending on network setup) has been added to the RDS instance’s IP whitelist. Also verify that the connection string uses the correct RDS endpoint and database name, and that the provided username and password are valid.

Q: Can I modify the data source settings after it has been created?
A: Yes. In the SSRS Web Portal, navigate to the data source, click the ellipsis (...) next to its name, and select "Manage". You can then update properties such as the connection string, credentials, and visibility settings.

Q: Is it possible to use Windows Authentication instead of database credentials for the data source?
A: No. When connecting to an ApsaraDB RDS for SQL Server instance from SSRS on ECS, you must use SQL Server authentication (database username and password). Windows Authentication is not supported because RDS does not integrate with your local Windows domain.

Q: What permissions are required on the RDS database account used in the data source?
A: The RDS database account must have at least db_datareader permissions on the target database to allow SSRS to query data for reports. Additional permissions may be required depending on the complexity of the reports (e.g., executing stored procedures).