---
name: airec-instance_management
description: |
  This guide covers console operations for AIRec instance management, including installation configuration, deployment status checks, hardware setup, license updates, and post-deployment tasks. It supports both private cloud and Apsara Stack environments through GUI-based workflows in the ASI and Apsara Infrastructure Management Framework consoles.
  Trigger: 控制台,console,操作,界面,管理台,dashboard,页面,instance console,server management,hardware setup,deployment guide,installation guide,configuration UI,machine status,rolling task,clone status,delivery,IDC check,OPS installation,post-deployment,global variables,cloud products,software list,survey upload,device installation,system installation
---

# AIRec 实例管理 (Instance Management) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 配置安装信息 (Configure Installation Info) | Console > ASI > Onsite Delivery Tools / System Toolbox | Browser installed (Chrome recommended), access to OPS1 eth0 IP, port 8848 open, ASI agent not deployed | Set up installation configurations using ASI toolkits |
| 设置安装标签 (Set Installation Tags) | Console > Deployment Planner > Server Installation | Server role groups defined, device slots pre-assigned, rack model configured | Assign tags to control server placement during deployment |
| 检查克隆状态 (Check Clone Status) | Console > Reports > System Reports | 无 | Monitor cloning progress of control machines and reclone if failed |
| 检查部署状态 (Check Deployment Status) | Console > Tasks > Deployment Summary | Apsara Infrastructure Management Framework console access, OPS service deployment initiated | Verify OPS service deployment status via console and Docker commands |
| 终止滚动任务 (Stop Rolling Task) | Console > Apsara Infrastructure Management Framework > Tasks > Running Tasks | 无 | Cancel an ongoing rolling deployment or update task |
| 检查滚动任务失败信息 (Check Rolling Task Failure Information) | Console > Tasks > Running Tasks | 无 | Diagnose failure reasons for rolling deployment tasks |
| 检查机器状态 (Check Machine Status) | Console > Operations > Cluster Operations | Access to Apsara Infrastructure Management Framework console, project with clusters created | Verify if machines have reached their desired operational state |
| 启动云平台部署 (Start Cloud Platform Deployment) | Console > System Toolbox > Start Deployment | IDC_CHECK successfully executed | Initiate cloud platform infrastructure deployment |
| 部署Apsara Stack产品 (Deploy Apsara Stack Product) | Console > Apsara Stack > Product Deployment | Access to Apsara Stack ASI console, valid subscription/license | Deploy Apsara Stack products through the ASI console |
| 启动IDC检查 (Start IDC Check) | Console > Apsara Stack > Deployment > IDC_CHECK | Software package copied, network initialized, _tianji_imports directory copied, HTTPS certificate ready | Begin data center validation before cloud platform installation |
| 启动交付 (Start Delivery) | Console > Project Overview | Browser installed (Chrome recommended), API access address available, network connectivity to OPS1 | Begin the delivery process for deployed infrastructure |
| 准备私有云硬件 (Prepare Hardware for Private Cloud Deployment) | — | External clock source, USB drive, physical machines with ≥4 network ports, USB boot support | Perform hardware readiness tasks before private cloud deployment |
| 检查硬件连接 (Check Hardware Connection) | — | Device physically connected, system powered on | Validate physical connectivity before OS installation |
| 安装操作系统 (Install Operating System) | — | OS image obtained from onsite engineers (for OPS1); CentOS 7.4+ for nodes | Install OS on OPS1 or cluster nodes via USB or CD |
| 安装OPS1系统 (Install OPS1 System) | — | 无 | Complete full OPS1 system installation |
| 部署后配置实例 (Configure Instance After Deployment) | Console > AIRec > Instances > Post-deployment Configuration | AIRec instance deployed, admin access rights | Perform post-deployment configuration on AIRec instances |
| 更新ZStack许可证 (Update ZStack License) | Console > Product Operations and Maintenance Management > Product List > IaaS > ZStack | ZStack product successfully deployed | Renew or replace ZStack license for the deployed system |
| 配置云产品 (Configure Cloud Products) | Deployment Planner > Find Cloud Instance > Manage Cloud > Project List > Display Version List > Cloud Service Configuration > Cloud Products | Customer and pre-sales projects created, cloud instance imported | Select cloud product baselines and features based on enterprise needs |
| 创建服务器软件清单 (Create Server Software List) | Console > AIRec > Generate server software list | Product models modifiable, access to software list page | Define software components to be installed on servers |
| 上传数据中心调研文件 (Upload Data Center Survey File) | Deployment Planner > Cloud Instance > Manage Cloud > Project List > Display version list > Data Center Investigation | Business planning completed | Submit collected data center information for planning |
| 安装网络设备和服务器 (Install Network Device and Server) | Console > AIRec > Device Installation | Data center survey file uploaded, installation templates ready | Physically install and rack network and compute hardware |
| 编辑全局变量 (Edit Global Variables) | Apsara Stack Deployment Planner > Cloud Instance Topology > Manage Cloud Instance > Edit Global Variables | Business planning completed, cloud instance topology created | Modify system-wide configuration parameters like domains, CIDR, timezone |

## 操作步骤

### 配置安装信息 (Configure Installation Info)

**Navigation**: Console > ASI > Onsite Delivery Tools / System Toolbox

**Prerequisites**:
- Browser installed (recommended: Chrome)
- Access to OPS1 eth0 IP address
- Port 8848 open for connection
- ASI agent not yet deployed

**Steps**:

1. Open your browser  
   - Notes: We recommend using Chrome.

2. Enter the ASI access address in the address bar and press Enter to log on to the ASI platform  
   - Element: **Enter** (button) — address bar  
   - Notes: The default port is 8848. Example format: 10.201.*.*:8848.

3. Move the pointer over the **Onsite Delivery Tools** icon and click related tools as needed  
   - Element: **Onsite Delivery Tools** (menu) — top navigation panel  
   - Notes: Available tools include Upload tool, Installation information configuration, Restore the final state on site, License import, OPS1 environment cleaning, IDC environment initialization.

4. Move the pointer over the **System Toolbox** and click related tools  
   - Element: **System Toolbox** (menu) — top navigation panel  
   - Notes: Available tools include ASI system cleanup, Download the startup script, Download and install drivers, Unlock.

### 设置安装标签 (Set Installation Tags)

**Navigation**: Console > Deployment Planner > Server Installation

**Prerequisites**:
- Server role groups must be defined before configuring tags
- Device slots in Table C must be pre-assigned with appropriate tags based on server count
- Rack model must be configured prior to automatic installation

**Steps**:

1. Enter tag names or network area information in the **Business attribute tag** column for rack-level tags  
   - Element: **Business attribute tag** (text_input) — Table C (for server racks only)

2. Map tags to device slots using a semicolon-separated format with colons between tag name and device slot(s). Use hyphens for ranges and commas for discontinuous slots  
   - Element: **Mapping between tags and device slots** (text_input) — Table C (for server racks only)  
   - Notes: Example: tag2:1,2-3,4-8;tag3:9-16. A tag can map to non-contiguous device slots.

3. Configure a tag for each server role group on the Server Installation page  
   - Element: **Tag configuration field** (text_input) — Server Installation page  
   - Notes: Ensure the number of tagged device slots matches or exceeds the number of servers in the role group.

4. Modify the **Rack Model** setting and click **Automatically Install Servers On Racks**  
   - Element: **Automatically Install Servers On Racks** (button) — top-right corner of the Server Installation page  
   - Notes: If tagged device slots equal server count, select 'No Dispersion Requirement for ASWs'. If more slots exist and allow even distribution, choose an appropriate dispersion policy.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Rack Model | dropdown | Yes | Model A, Model B, Model C | Specifies the physical rack model being used for server installation. |
| Installation Mode | dropdown | Yes | No Dispersion Requirement for ASWs, Even Dispersion Required, Custom Dispersion Policy | Determines how servers are distributed across device slots based on tag availability and requirements. |

### 检查克隆状态 (Check Clone Status)

**Navigation**: Console > Reports > System Reports

**Prerequisites**:  
- None

**Steps**:

1. Log on to the Apsara Infrastructure Management Framework console and navigate to System Reports  
   - Element: **Reports** (menu) — top navigation bar

2. Click **Machine Info Report** in the Report column  
   - Element: **Machine Info Report** (link) — main content area  
   - Notes: The Machine Info Report page appears. If 'GOOD' is displayed in the Machine Status column, the machine is cloned. If 'OS_ERROR' is displayed, the machine failed to be cloned.

3. Navigate to Machine Operations  
   - Element: **Operations** (menu) — top navigation bar

4. Select the target machine and click **Machine Operation**  
   - Element: **Machine Operation** (button) — row corresponding to the selected machine  
   - Notes: A dialog box appears with operation options.

5. Select **Reclone** from the operation options  
   - Element: **Reclone** (radio) — dialog box  
   - Notes: Screenshot shows the Reclone option selected.

6. Click **Confirm** to execute the reclone operation  
   - Element: **Confirm** (button) — bottom of dialog box

### 检查部署状态 (Check Deployment Status)

**Navigation**: Console > Tasks > Deployment Summary

**Prerequisites**:
- Apsara Infrastructure Management Framework console access
- OPS service deployment initiated by the system

**Steps**:

1. Go to the Deployment Summary page  
   - Element: **Tasks** (menu) — top navigation bar

2. Click the **Deployment Details** tab  
   - Element: **Deployment Details** (tab) — top navigation panel

3. View deployment progress details for the ops line  
   - Element: **Details** (button) — Deployment Progress column  
   - Notes: Screenshot shows server roles with tick signs indicating desired state

4. Log on to OPS1 and run **docker ps -a** command  
   - Element: **docker ps -a** (text_input) — terminal/command line  
   - Notes: Screenshot shows output confirming all Docker containers are started

### 终止滚动任务 (Stop Rolling Task)

**Navigation**: Console > Apsara Infrastructure Management Framework > Tasks > Running Tasks

**Prerequisites**:  
- None

**Steps**:

1. Log on to the Apsara Infrastructure Management Framework console and navigate to the Running Tasks page  
   - Element: **Tasks** (menu) — top navigation bar

2. Optionally set search conditions to filter clusters  
   - Element: **Set search conditions** (text_input) — main content area  
   - Notes: Screenshot shows search interface with filtering options.

3. Select the cluster associated with the rolling task you want to terminate  
   - Element: **cluster** (checkbox) — table of clusters

4. Move the pointer over 'running' in the Rolling Task Status column and click **View Tasks**  
   - Element: **View Tasks** (button) — Rolling Task Status column  
   - Notes: Screenshot shows the task details page after clicking View Tasks.

5. In the Change Task section, click the Actions drop-down list and select **Stop** to terminate the task  
   - Element: **Stop** (link) — Actions column  
   - Notes: Screenshot confirms the Stop option is available in the Actions dropdown.

### 检查滚动任务失败信息 (Check Rolling Task Failure Information)

**Navigation**: Console > Tasks > Running Tasks

**Prerequisites**:  
- None

**Steps**:

1. Hover over the icon next to the cluster and click **Dashboard**  
   - Element: **Dashboard** (button) — left navigation pane  
   - Notes: The Cluster Dashboard page appears with a screenshot showing the interface.

2. Right-click the message in the Msg column and select **Show More** for details  
   - Element: **Show More** (menu) — Cluster Resource Request Status section  
   - Notes: A screenshot is displayed showing the detailed error message.

3. Log on to the Apsara Infrastructure Management Framework console and navigate to Tasks > Running Tasks  
   - Element: **Tasks** (menu) — top navigation bar

4. Hover over the area next to failed and click **View Tasks**  
   - Element: **View Tasks** (button) — Running Tasks page  
   - Notes: The Rolling Task page appears with a screenshot showing failure details.

### 检查机器状态 (Check Machine Status)

**Navigation**: Console > Operations > Cluster Operations

**Prerequisites**:
- Access to the Apsara Infrastructure Management Framework console
- A project with clusters already created

**Steps**:

1. Log on to the Apsara Infrastructure Management Framework console and navigate to Cluster Operations  
   - Element: **Operations** (menu) — top navigation bar

2. Select a project on the Cluster Operations page  
   - Element: **Cluster Operations** (page_title) — main content area  
   - Notes: Look for a cluster where 'Other SR' appears in the Final Status of Normal Machines column.

3. Click on **Other SR** to view the failure details page  
   - Element: **Other SR** (link) — main content area  
   - Notes: The failure details page displays server roles and machines not in the desired state. Screenshot included.

4. Click **View Details** in the Actions column to see more information about the machine  
   - Element: **View Details** (button) — Actions column  
   - Notes: Screenshot shows the detailed view of the machine configuration.

5. Click the name of a specific machine to view its full information  
   - Element: **machine name** (link) — main content area

6. Hover over 'ERROR' in the SR Running Status column and click **Details** to view the error message  
   - Element: **Details** (button) — hover tooltip  
   - Notes: Error message appears after clicking; screenshot shows the error message display.

### 启动云平台部署 (Start Cloud Platform Deployment)

**Navigation**: Console > System Toolbox > Start Deployment

**Prerequisites**:
- IDC_CHECK has been successfully executed

**Steps**:

1. Click **Start Deployment** on the Start Deployment page  
   - Element: **Start Deployment** (button) — top-right corner

2. Click **Next** in the left-side navigation pane to enter the Deployment progress page  
   - Element: **Next** (button) — left-side navigation pane

3. Click **Learn More** on the Deployment Progress page to view startup sequence and common errors  
   - Element: **Learn More** (link) — Deployment Progress page

4. Click the **multi-machine Apsara Infrastructure Management Framework portal** link at the bottom of the page to log on to the console  
   - Element: **multi-machine Apsara Infrastructure Management Framework portal** (link) — bottom of the page

5. Select **Task > Deployment Overview** in the Apsara Infrastructure Management Framework portal  
   - Element: **Task > Deployment Overview** (menu) — top navigation

6. Click **Deployment Details** at the top of the Deployment overview page to view deployment status and alerts  
   - Element: **Deployment Details** (button) — top of the page

7. Click the **Dependency** icon to view product dependencies  
   - Element: **Dependency** (icon) — top of the page  
   - Notes: If a product has a deployment dependency, its task runs only when the dependent product reaches the final state.

8. Hover over the Role column and click **Details** to view roles with alerts  
   - Element: **Details** (button) — Role column in Deployment Progress

9. Click a role with an alert to view host, status, error cause, and monitoring statistics  
   - Element: **Terminal** (button) — host details panel  
   - Notes: To log on to the host, click Terminal.

10. Click **Monitoring Statistics** to view alarm details  
    - Element: **Monitoring Statistics** (button) — alert details panel

11. After handling alarms, click **Next** in the left-side navigation pane to enter the Deployment completed page  
    - Element: **Next** (button) — left-side navigation pane

12. Confirm the deployment report is correct and click **Completed** to finalize deployment  
    - Element: **Completed** (button) — Deployment Completed page

13. Optional: Click **System Toolbox > Unlock** to modify and redeploy if needed  
    - Element: **System Toolbox > Unlock** (menu) — top navigation  
    - Notes: The page is automatically locked after completion; unlocking allows re-deployment.

### 部署Apsara Stack产品 (Deploy Apsara Stack Product)

**Navigation**: Console > Apsara Stack > Product Deployment

**Prerequisites**:
- Access to Apsara Stack ASI console with appropriate permissions
- Valid subscription or license for target Apsara Stack product

**Steps**:

1. Navigate to the Apsara Stack section in the console  
   - Element: **Apsara Stack** (menu) — left navigation panel

2. Click on **Product Deployment** to start the deployment process  
   - Element: **Product Deployment** (link) — main content area

3. Select the target Apsara Stack product from the list  
   - Element: **Select Product** (dropdown) — top-right corner  
   - Notes: Available products include Apsara Stack Enterprise, Apsara Stack Standard, etc.

4. Configure deployment settings such as region and instance type  
   - Element: **Configure Settings** (button) — bottom of the form  
   - Notes: Region selection affects available product versions and compliance requirements.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Product Type | dropdown | Yes | Apsara Stack Enterprise, Apsara Stack Standard, Apsara Stack Express | Specifies the version and feature set of the Apsara Stack product to be deployed. |
| Region | dropdown | Yes | China (Hangzhou), China (Shanghai), International (Singapore), International (Virginia) | Defines the geographical location where the product will be deployed. |
| Instance Type | dropdown | Yes | Small, Medium, Large, X-Large | Determines the compute resources allocated to the deployed product instance. |

### 启动IDC检查 (Start IDC Check)

**Navigation**: Console > Apsara Stack > Deployment > IDC_CHECK

**Prerequisites**:
- Software installation package copy is successful
- Network initialization is completed
- The _tianji_imports final state directory is copied to u_disk
- HTTPS certificate is copied to /tmp/certificate4bootstrap

**Steps**:

1. Click **Start IDC_CHECK** on the Start IDC_CHECK page  
   - Element: **Start IDC_CHECK** (button) — top of the page  
   - Notes: The last step is Finally Submit The Final State. After submission, multi-machine Apsara Infrastructure Management Framework starts rolling.

2. Click **Next** in the left-side navigation pane to view the IDC_CHECK status  
   - Element: **Next** (button) — left-side navigation panel  
   - Notes: The IDC_CHECK Status Display page shows clone progress and status of each machine.

3. Click **Run** to re-clone a machine if it fails  
   - Element: **Run** (button) — on the IDC_CHECK Status Display page  
   - Notes: When Execution Status shows Success and Execution Progress shows 100%, the machine is successfully cloned.

4. Click **Next** after confirming all machines are cloned successfully  
   - Element: **Next** (button) — on the IDC_CHECK Status Display page

5. Click **Cloud Platform Deployment** in the left-side navigation pane to proceed to the next stage  
   - Element: **Cloud Platform Deployment** (link) — left-side navigation panel  
   - Notes: Ensure all clone progress is 100% and status is success before proceeding.

### 启动交付 (Start Delivery)

**Navigation**: Console > Project Overview

**Prerequisites**:
- Browser installed (Chrome recommended)
- API access address available (e.g., 10.201.*.*:8848)
- Correct network connectivity to OPS1 machine group via eth0 IP

**Steps**:

1. Open your browser (Chrome is recommended)

2. Enter the API access address in the address bar, and then press Enter to log on to the Apsara Stack Operation console  
   - Element: **Enter** (text_input) — address bar  
   - Notes: The API accesses the machine group through the eth0 IP address of OPS1. The default port is 8848. Example format: 10.201.*.*:8848.

3. In the Project Overview page, confirm the project information and set Cloud Architecture and Delivery Scenario  
   - Element: **Project Overview** (link) — top navigation panel  
   - Notes: See descriptions for key parameters: Cloud Architecture (select Apsara Stack), Delivery Scenario (Standard Delivery Mode or Quick Installation Mode). If non-standard machine is used, select Quick Installation Mode.

4. After completing the configurations, click **Start Delivery**  
   - Element: **Start Delivery** (button) — main content area

5. In the dialog box that appears, confirm the OPS1 system time, server out-of-band user name, and password  
   - Notes: Screenshot shows confirmation fields for system time, username, and password.

6. After you confirm that the information is correct, click **Confirm** to enter this delivery  
   - Element: **Confirm** (button) — dialog box

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| OPS1 System Time | text | Yes | — | The current system time of the OPS1 machine must be confirmed before delivery starts. |
| Server Out-of-Band User Name | text | Yes | — | The username for out-of-band management of the server. |
| Password | text | Yes | — | The password for out-of-band management of the server. |

### 部署后配置实例 (Configure Instance After Deployment)

**Navigation**: Console > AIRec > Instances > Post-deployment Configuration

**Prerequisites**:
- AIRec instance successfully deployed
- Admin access rights to the console

**Steps**:

1. Navigate to the AIRec console  
   - Element: **AIRec** (link) — top navigation bar

2. Click on **Instances** in the left sidebar  
   - Element: **Instances** (link) — left navigation panel

3. Select the target instance from the list  
   - Element: **Instance List** (table) — main content area  
   - Notes: Ensure the instance is in 'Running' status before proceeding.

4. Click the **Post-deployment Configuration** button  
   - Element: **Post-deployment Configuration** (button) — top-right corner  
   - Notes: This button appears only after successful deployment.

### 更新ZStack许可证 (Update ZStack License)

**Navigation**: Console > Product Operations and Maintenance Management > Product List > IaaS > ZStack

**Prerequisites**:
- The ZStack product has been deployed successfully.

**Steps**:

1. Log on to the ZStack operations console  
   - Element: **product Operations and Maintenance Management** (menu) — left navigation panel

2. Click the user avatar in the upper-right corner and then click **About**  
   - Element: **About** (link) — upper-right corner

3. In the License page, click **Request Code** to save the license request code of the current ZStack management node  
   - Element: **Request Code** (button) — License page

4. Click **More** in the upper-left tab. On the node list, click **Request Code** column to download the license request code for another ZStack management node  
   - Element: **Request Code** (link) — node list

5. Apply for a POC license by providing the two license request codes to PM or CBM

6. Log on to the ZStack operations console

7. On the ZStack page, click the user avatar in the upper-right corner and then click **About**  
   - Element: **About** (link) — upper-right corner

8. Import the POC licenses for the current ZStack management node  
   - Element: **Upload License** (button) — License page

9. In the Upload License dialog box, select the POC license for the current node  
   - Element: **Upload License** (dialog) — dialog box

10. After the license is uploaded, click **Confirm**  
    - Element: **Confirm** (button) — dialog box

11. Import the POC license for another ZStack management node  
    - Element: **Upload license** (link) — Actions column

12. In the Upload License dialog box, select the POC license for the node  
    - Element: **Upload License** (dialog) — dialog box

13. After the license is uploaded, click **Confirm**  
    - Element: **Confirm** (button) — dialog box

14. Click the **License** and **More** tab. On both nodes, check License Type, Number of Authorized Physical Machines, Issue Time and Expiration Time etc.  
    - Element: **License** (tab) — top navigation

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Creation Method | dropdown | No | Manual | Select the method for creating the physical server. |
| Parameter | text | No | — | The recommended naming format is host-IP. When adding through IP range, you set host and the system will automatically add IP. |
| Overview | text | No | — | The description of the physical server. We recommend that you set this parameter based on the usage of the physical server, to facilitate recognition. |
| Cluster | dropdown | No | — | Click +, and then select the cluster on the right. |
| Type | dropdown | No | KVM, x-Dragon | Select the supported KVM or x-Dragon according to the actual situation. |
| Add server IP | dropdown | No | IP, IP range | Two approaches are supported: IP (directly enter the IP addresses of physical servers) or IP range (via start IP and end IP set an IP range). |
| IOMMU settings for scanning physical machines | checkbox | No | — | Scans the IOMMU of the host to enable GPU passthrough. This check item is not selected by default. |
| Turn off Intel EPT hardware assistance | checkbox | No | — | The Intel EPT hardware assistance feature is enabled. Optional, to disable the hardware accessibility of Intel EPT. |
| The SSH port | text | No | — | Default SSH port is 22. |
| Username | text | No | — | Default username is toot. |
| Password | text | No | — | Default password is AliOS%1688. |
| Add more physical machines | checkbox | No | — | When Add Server IP is set to IP, this configuration item is available. Click + to add more physical servers. |

### 配置云产品 (Configure Cloud Products)

**Navigation**: Deployment Planner > Find Cloud Instance > Manage Cloud > Project List > Display Version List > Cloud Service Configuration > Cloud Products

**Prerequisites**:
- A customer and pre-sales projects of the customer are created
- A cloud instance is created in Deployment Planner and the pre-sales projects are imported to Deployment Planner

**Steps**:

1. Log on to Deployment Planner  
   - Element: **Deployment Planner** (link) — top navigation

2. Find the cloud instance and click **Manage Cloud**  
   - Element: **Manage Cloud** (button) — in the cloud instance row

3. In the project list, find the project and click **Display version list** in the Operation column  
   - Element: **Display version list** (button) — Operation column

4. In the Versions list, find the version and click the icon in the **Cloud Service Configuration** column to go to the Cloud Products step  
   - Element: **Cloud Service Configuration** (column header) — Versions list table  
   - Notes: Click the icon within this column to navigate

5. Select the cloud product baseline  
   - Element: **Select the cloud product baseline** (text_input) — main content area  
   - Notes: Must confirm major and minor versions and server hardware generation

6. Select the product features  
   - Element: **Select the product features** (checkbox) — lower part of the page  
   - Notes: Available under categories: Elastic Computing, Networking, Database Services, Storage, Large-scale Computing, Big Data, Middleware, Alibaba Cloud Security, Monitoring and O&M, Internal Software Modules (optional)

7. Click **Next** to go to the Server Software List step  
   - Element: **Next** (button) — bottom of the page

### 创建服务器软件清单 (Create Server Software List)

**Navigation**: Console > AIRec > Generate server software list

**Prerequisites**:
- Product models can be modified before changing the server software list
- Access to the Generate server software list page

**Steps**:

1. View the server summary on the Generate server software list page  
   - Element: **Total Models by NIC** (text_input) — main content area

2. View the product capabilities in the **Capability Evaluation** section  
   - Element: **Capability Evaluation** (section) — main content area

3. Click **Edit** in the upper-right corner of the Server section to enter editing mode  
   - Element: **Edit** (button) — upper-right corner of Server section  
   - Notes: By default, the server software list is in the Locked state and cannot be modified. After clicking Edit, the list enters the Editing state.

4. Modify the model, actual quantity, and revised quality values of servers  
   - Element: **Server** (section) — main content area  
   - Notes: Actual quantity = Calculated quantity + Revised quantity. The calculated quantity is fixed. When you modify either the actual or revised quantity, the other quantity is changed.

5. Click **Save** and then **Lock** to finalize the changes  
   - Element: **Save** (button) — main content area

6. Click **Next** to proceed to the Network Device List step  
   - Element: **Next** (button) — main content area

### 上传数据中心调研文件 (Upload Data Center Survey File)

**Navigation**: Deployment Planner > Cloud Instance > Manage Cloud > Project List > Display version list > Data Center Investigation

**Prerequisites**:
- Confirm that the business planning is complete for the project.

**Steps**:

1. Log on to Deployment Planner  
   - Element: **Deployment Planner** (link) — top navigation

2. Find the created cloud instance and click **Manage Cloud**  
   - Element: **Manage Cloud** (button) — main content area

3. In the project list, find the project and then click **Display version list** in the Operation column  
   - Element: **Display version list** (button) — Operation column

4. In the version list, find the version and then click the icon in the **Data Center Investigation** column to go to the Data Center Investigation step  
   - Element: **Data Center Investigation** (icon) — Data Center Investigation column

5. On the Data Center Investigation page, click **Export Data Center Checked Template** to export the data center survey template  
   - Element: **Export Data Center Checked Template** (button) — upper-left corner  
   - Notes: The template contains the number of racks and all sample data required for the planning. You must enter the rack information in the survey file based on the survey results.

6. Prepare the data center survey file based on the survey results  
   - Notes: Device slot range must be continuous and described using Maximum number of servers, Number of uninstalled servers, and Number of installed servers. Port ranges use comma and hyphen notation (e.g., 1-3,4,5,6,7-16).

7. After the data center survey file is prepared, click **Upload Data Center Checked File** in the upper-right corner of the page to upload the file  
   - Element: **Upload Data Center Checked File** (button) — upper-right corner

8. In the dialog box that appears, click **Select File** to select the file to be uploaded, and then click **Confirm**  
   - Element: **Select File** (button) — dialog box

9. Turn off the **Display Rack Graph** switch to convert the rack layout graph into a rack information list  
   - Element: **Display Rack Graph** (toggle) — top-right corner  
   - Notes: After upload, the rack details are converted into a rack layout graph (green: network racks, orange: server racks). Hovering over a rack shows its details.

10. After confirming the data center and rack information is correct, click **Next** to install the devices  
    - Element: **Next** (button) — bottom

### 安装网络设备和服务器 (Install Network Device and Server)

**Navigation**: Console > AIRec > Device Installation

**Prerequisites**:
- Data center survey file uploaded
- Network device installation table template available
- Server installation information prepared

**Steps**:

1. Click **Export Rack Table Template** on the Network Device Installation page  
   - Element: **Export Rack Table Template** (button) — top-right corner of the Network Device Installation page

2. Fill in relevant information in the exported network device installation table template  
   - Element: — (text_input) — main content area  
   - Notes: Required fields: Machine SN, Room, Rack Num, Rack Position. Room is pre-filled based on uploaded data center survey file.

3. Click **Import Rack Table** to upload the completed installation table  
   - Element: **Import Rack Table** (button) — main content area

4. Select a file using the **Select File** button and click Open  
   - Element: **Select File** (button) — Upload File dialog box

5. Click **OK** to confirm the upload  
   - Element: **OK** (button) — Upload File dialog box

6. Click **Next** to proceed to the Server Installation page  
   - Element: **Next** (button) — bottom of the current page

7. Set the server installation mode  
   - Element: — (radio) — main content area  
   - Notes: Two MiniRDS servers must be installed in two different racks.

8. Set installation tags  
   - Element: — (checkbox) — main content area  
   - Notes: For more information, refer to the linked documentation.

9. Click **Automatically Install Servers On Racks** to calculate installation locations  
   - Element: **Automatically Install Servers On Racks** (button) — main content area  
   - Notes: After successful execution, ASW and rack numbers are displayed; hovering shows detailed information.

10. Export the rack table after automatic installation  
    - Element: **Export Rack Table** (button) — main content area  
    - Notes: Must be done after clicking 'Automatically Install Servers On Racks'. The exported table contains updated data from Tables A and C.

11. Enter the SN and modify room, rack number, and device slot information  
    - Element: — (text_input) — main content area  
    - Notes: Fields that can be modified: Room, Rack No., Device Slot.

12. Click **Import Rack Table** to import the updated installation table  
    - Element: **Import Rack Table** (button) — main content area  
    - Notes: After import, server installation location updates accordingly.

13. Click **Next** to go to the Network Connection page  
    - Element: **Next** (button) — bottom of the current page

### 编辑全局变量 (Edit Global Variables)

**Navigation**: Apsara Stack Deployment Planner > Cloud Instance Topology > Manage Cloud Instance > Edit Global Variables

**Prerequisites**:
- Business planning has been completed
- Cloud instance topology has been created

**Steps**:

1. Log on to the Apsara Stack Deployment Planner  
   - Element: **Apsara Stack Deployment Planner** (link) — top navigation panel

2. Locate the created cloud instance topology and click **Manage Cloud Instance**  
   - Element: **Manage Cloud Instance** (button) — main content area

3. Select Region and click **Edit Global Variables**  
   - Element: **Edit Global Variables** (button) — top-right corner

4. Enter relevant information in the **View Global Variables** dialog box  
   - Element: **View Global Variables** (dialog) — center of screen  
   - Notes: Fields include city, internet-domain, intranet-domain, project, version, vpc_customer_private_cidr, stable_clock, defaultLocale, timezone. Some fields have validation rules (e.g., no duplicate domain names, correct version format).

5. Click **Save** after editing  
   - Element: **Save** (button) — bottom of dialog

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| city | text_input | Yes | — | The city where the cloud platform is deployed. Must be entered in English letters and cannot be blank. |
| internet-domain | text_input | Yes | — | The user-side Internet domain name provided by the customer. Cannot be blank and must not match the intranet-domain value. |
| intranet-domain | text_input | Yes | — | The intranet domain name on the O&M side, provided by the customer. Cannot be blank and must not match the internet-domain value. |
| project | text_input | Yes | — | Project name using lowercase English letters or numbers. Cannot exceed 32 characters in length. Recommend using pinyin abbreviation. |
| version | text_input | Yes | — | Apsara Stack version to be deployed, accurate to three sections (x.y.z). Cannot be blank. |
| vpc_customer_private_cidr | text_input | Yes | — | Customer's VPC private CIDR block. Must be within the range of vpc_default_private_cidr and follow proper format with square brackets. Cannot exceed 10 IP network segments. |
| stable_clock | text_input | Yes | — | IP address of the external and stable clock source required by the cloud platform. Provided by customer or purchased separately. |
| defaultLocale | text_input | No | — | Default language of the cloud platform. |
| timezone | dropdown | Yes | Asia/Shanghai, UTC, Europe/London, America/New_York | Time zone of the region. Select Asia/Shanghai for projects in mainland China; otherwise, select based on actual conditions. |

## 常见问题

Q: Where can I find the ASI toolkits for installation configuration?
A: The ASI toolkits are accessible via Console > ASI > Onsite Delivery Tools / System Toolbox after logging in to http://<OPS1_eth0_IP>:8848 using a browser like Chrome.

Q: What should I do if a machine shows 'OS_ERROR' in the Machine Info Report?
A: Navigate to Machine Operations, select the machine, click Machine Operation, choose Reclone in the dialog, and confirm to restart the cloning process.

Q: Can I modify the server software list after it has been locked?
A: No, the server software list is in a Locked state by default and cannot be modified. You must click Edit to enter the Editing state before making changes, then Save and Lock again.

Q: How do I verify that the OPS service deployment is complete?
A: Check the Deployment Summary page under Tasks, then view Deployment Details to confirm all server roles show a tick sign. Additionally, log on to OPS1 and run 'docker ps -a' to ensure all containers are running.

Q: What happens if I don't complete the IDC_CHECK phase successfully?
A: You cannot proceed to Cloud Platform Deployment until all machines show 100% clone progress and success status in the IDC_CHECK Status Display page. Failed machines must be re-cloned using the Run button.