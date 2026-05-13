---
name: airec-deployment
description: |
  This guide covers step-by-step console operations for deploying and preparing AIRec services via the Apsara Stack ASI console. It includes deployment initiation, toolkit preparation, private cloud readiness checks, downloading plan data, and business planning prerequisites.  
  Trigger: AIRec deployment, ASI console, ASI plan, architecture design, business planning, capacity planning, cloud deployment, configuration data, console, cost estimation, dashboard, deployment artifact, deployment bundle, deployment checklist, deployment design, deployment execution, deployment initiation, deployment input, deployment method, deployment plan, deployment prep, deployment preparation, deployment snapshot, deployment toolkit, deployment workflow, download plan, environment validation, export plan, hardware check, infrastructure sizing, installation package, metadata, network check, on-prem deployment, plan data, plan file, planning, planning output, planning phase, pre-installation, prerequisite, readiness check, requirements gathering, resource allocation, resource planning, scaling strategy, service catalog, service deployment, site survey, timeline planning, toolkit setup, validation steps, workload estimation, 控制台, 操作, 界面, 管理台, 页面
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [部署AIRec服务](../../intent/airec-deploy-service/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# AIRec 部署 (Deployment) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前置条件 | 说明 |
|------|-----------|---------|------|
| 通过Apsara Stack ASI控制台部署AIRec服务 (Deploy AIRec Service via ASI Console) | Console > AIRec > Deployments > Create Deployment | Access to Apsara Stack ASI console with appropriate permissions, Valid subscription or resource quota for AIRec service, Network connectivity to the target deployment region | Launch a new AIRec deployment through the web interface |
| 准备部署工具包和安装包 (Prepare Deployment Toolkit and Installation Package) | Console > Apsara Stack ASI > Deployment > Prepare Toolkit and Installation Package | Access to Apsara Stack ASI console, Mobile hard disk provided by delivery personnel, Apsara Stack Deployment Planner installed and configured | Review and obtain required toolkits and installation packages |
| 部署准备 (Deployment Preparation) | Console > Apsara Stack > Deployment Preparation | Mobile hard disk with installation package mounted to /mnt directory, OPS1 USB flash drive installed properly, Network configuration ready, Final state _Tianji_imports imported to /apsarapangu/disk3/u_disk directory | Perform environment self-check, copy installation packages, and initialize network |
| 私有云部署准备 (Private Cloud Deployment Preparation) | Console > AIRec > Deployment > Deployment Preparations | Access to the AIRec console with admin privileges, A private cloud environment with sufficient compute resources, Network connectivity between the private cloud and the AIRec service endpoints, Storage capacity allocated for model artifacts and logs, Authentication credentials configured for internal services | Validate private cloud readiness using a checklist before deployment |
| 下载计划数据和ASI计划元数据 (Download Plan Data and ASI Plan Metadata) | Cloud Instance Management > Project List > Display Version List > Management > Export Planning Data | Access to Apsara Stack Deployment Planner, Project and version already created in the system | Download getOutput4TianjiNew.json and ASI_DATA.tar for offline use |

## 操作步骤

### 通过Apsara Stack ASI控制台部署AIRec服务 (Deploy AIRec Service via ASI Console)

**Navigation**: Console > AIRec > Deployments > Create Deployment

**Prerequisites**:
- Access to Apsara Stack ASI console with appropriate permissions
- Valid subscription or resource quota for AIRec service
- Network connectivity to the target deployment region

**Steps**:

1. Navigate to the AIRec service page in the Apsara Stack ASI console  
   - Element: **AIRec** (menu) — left navigation panel

2. Click on the 'Deployments' tab to view existing deployments or create a new one  
   - Element: **Deployments** (tab) — main content area

3. Click the 'Create Deployment' button to start the deployment wizard  
   - Element: **Create Deployment** (button) — top-right corner

4. Select the desired region from the dropdown menu  
   - Element: **Region** (dropdown) — form fields section  
   - Notes: Ensure the selected region supports AIRec service availability

5. Enter a unique name for the deployment in the Name field  
   - Element: **Name** (text_input) — form fields section  
   - Notes: The name must be unique within the account and region

6. Configure the deployment settings including instance type and scaling options  
   - Element: **Deployment Settings** (text_input) — main content area  
   - Notes: Refer to the documentation for recommended configurations based on workload

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Name | text_input | Yes | — | Enter a unique name for the deployment to identify it in the console |
| Region | dropdown | Yes | China (Beijing), China (Shanghai), International (Singapore), International (Virginia) | Select the geographic region where the deployment will be hosted |
| Instance Type | dropdown | Yes | Standard (1 vCPU, 2 GB RAM), High Performance (4 vCPU, 8 GB RAM), Enterprise (8 vCPU, 16 GB RAM) | Choose the compute resources allocated to the AIRec service |
| Auto Scaling | toggle | No | — | Enable automatic scaling based on traffic load |

### 准备部署工具包和安装包 (Prepare Deployment Toolkit and Installation Package)

**Navigation**: Console > Apsara Stack ASI > Deployment > Prepare Toolkit and Installation Package

**Prerequisites**:
- Access to Apsara Stack ASI console
- Mobile hard disk provided by delivery personnel
- Apsara Stack Deployment Planner installed and configured

**Steps**:

1. Navigate to the deployment section in the Apsara Stack ASI console  
   - Element: **Deployment** (menu) — left navigation panel

2. Click on 'Prepare Toolkit and Installation Package' in the deployment menu  
   - Element: **Prepare Toolkit and Installation Package** (link) — main content area

3. Review the list of required toolkits and installation packages  
   - Element: **Toolkits and installation packages** (table) — main content area  
   - Notes: The table includes details on how to obtain each item. Some items require manual creation (e.g., HTTPS certificate directory), while others are downloadable or provided via mobile hard disk.

### 部署准备 (Deployment Preparation)

**Navigation**: Console > Apsara Stack > Deployment Preparation

**Prerequisites**:
- Mobile hard disk with installation package mounted to /mnt directory
- OPS1 USB flash drive installed properly
- Network configuration ready
- Final state _Tianji_imports imported to /apsarapangu/disk3/u_disk directory

**Steps**:

1. Click the Planning Overview tab to view and confirm deployment plan information  
   - Element: **Planning Overview** (tab) — top navigation pane

2. Click the OPS1 Environment Self-check button to verify the OPS1 server installation  
   - Element: **OPS1 Environment Self-check** (button) — left-side navigation pane  
   - Notes: If the result is 'Pass', the environment is normal

3. Click Next in the left-side navigation pane to proceed to the Installation package copy page  
   - Element: **Next** (button) — left-side navigation pane

4. Check if the mobile hard disk is mounted to /mnt and if only one lz4 file exists in that directory  
   - Notes: If not, remount to /mnt or update the lz4_dir field in conf.json

5. Click the Installation Package Copy button to start copying the package  
   - Element: **Installation Package Copy** (button) — main content area  
   - Notes: The process may take a long time. After completion, 'copied successfully' is displayed

6. Click Next in the left-side navigation pane to enter the Network Initialization page  
   - Element: **Next** (button) — left-side navigation pane  
   - Notes: You can initiate network initialization while copying the package

7. Click the Network Initialization button to start network bootstrap  
   - Element: **Network Initialization** (button) — main content area  
   - Notes: If failed, use Packet Capture Tool to diagnose. The process takes about 30 minutes; if it fails after 1 hour, check switch connection and configuration

8. After successful network initialization and package copy, click Next to go to the deployment completion page  
   - Element: **Next** (button) — left-side navigation pane

9. Click the IDC_CHECK button to proceed to the IDC_CHECK stage  
   - Element: **IDC_CHECK** (button) — main content area

### 私有云部署准备 (Private Cloud Deployment Preparation)

**Navigation**: Console > AIRec > Deployment > Deployment Preparations

**Prerequisites**:
- Access to the AIRec console with admin privileges
- A private cloud environment with sufficient compute resources
- Network connectivity between the private cloud and the AIRec service endpoints
- Storage capacity allocated for model artifacts and logs
- Authentication credentials configured for internal services

**Steps**:

1. Navigate to the AIRec console and select the Deployment section  
   - Element: **Deployment** (menu) — left navigation panel

2. Click on 'Deployment Preparations' to open the preparation checklist  
   - Element: **Deployment Preparations** (link) — main content area

3. Review each item in the checklist and confirm completion  
   - Element: **Checklist items** (checkbox) — main content area  
   - Notes: Items marked as incomplete will display a warning icon. Hover over icons for details

4. Click 'Start Deployment' after all prerequisites are met  
   - Element: **Start Deployment** (button) — top-right corner  
   - Notes: Only visible when all prerequisites are satisfied

### 下载计划数据和ASI计划元数据 (Download Plan Data and ASI Plan Metadata)

**Navigation**: Cloud Instance Management > Project List > Display Version List > Management > Export Planning Data

**Prerequisites**:
- Access to Apsara Stack Deployment Planner
- Project and version already created in the system

**Steps**:

1. Find the corresponding project and click 'Display Version List'  
   - Element: **Display Version List** (button) — Cloud Instance Management page

2. In the Operation column, click 'Management' then 'Export Planning Data'  
   - Element: **Management** (menu) — Operation column

3. Click 'Download The API Plan Metadata' to download ASI_DATA.tar  
   - Element: **Download The API Plan Metadata** (button) — Export Plan Data page

4. Click 'Download Plan Data' to download getOutput4TianjiNew.json  
   - Element: **Download Plan Data** (button) — Export Plan Data page  
   - Notes: The file opens in a new browser tab; user must right-click and select 'Save as (A)...'

## 常见问题

Q: Where do I find the option to create a new AIRec deployment?
A: Navigate to Console > AIRec > Deployments and click the **Create Deployment** button in the top-right corner.

Q: What happens if I leave the Name field empty during deployment creation?
A: The **Name** field is required. You will not be able to proceed with deployment unless a unique name is provided.

Q: Can I modify the Region or Instance Type after the deployment is created?
A: No, these settings are immutable after deployment creation. You would need to create a new deployment with the desired configuration.

Q: Why is the 'Start Deployment' button grayed out in the private cloud preparation checklist?
A: The button only becomes active when all checklist items are confirmed as complete. Incomplete items show a warning icon—hover for details and resolve them first.

Q: How do I save the plan data file (getOutput4TianjiNew.json) if it opens in a new browser tab?
A: Right-click anywhere on the page and select **Save as (A)...** to download the JSON file to your local machine.