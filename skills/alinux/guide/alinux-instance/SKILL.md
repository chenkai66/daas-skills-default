---
name: alinux-instance
description: |
  This guide covers console operations for managing Alibaba Cloud Linux instances, including creating security-hardened instances, batch creating instances from custom images, managing system components and subscriptions, deploying AI models (ChatGLM3-6B, Qwen-7B-Chat), running AC2 containers, configuring system diagnostics, and performing OS migration. It provides step-by-step instructions for navigating the ECS and Operating System consoles to perform these tasks through the GUI.
  Trigger: 控制台,console,操作,dashboard,管理台,界面,页面,ECS,实例,创建实例,批量创建,镜像,自定义镜像,安全加固,等保,MLPS,组件管理,订阅管理,系统管理,部署,深度学习,AI容器,AC2镜像,内核热修复,诊断,迁移,CentOS,操作系统
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [管理ECS实例的创建、配置与维护](../../intent/alinux-manage-lifecycle/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# Alibaba Cloud Linux 实例管理 (Instance Management) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 创建安全加固实例 (Create Security-Hardened Instance) | Console > ECS > Instances > Create Instance | A VPC must be created; RAM role configured for ECS instances | Create an ECS instance using an MLPS 2.0 Level 3 security-hardened image with username/password authentication |
| 批量创建实例 (Batch Create Instances) | Console > ECS > Instances > Create Instance | Have a hardened ECS instance that passed Security Center baseline checks | Create multiple instances from a custom image with MLPS 2.0 security hardening to save configuration time |
| 组件管理 (Component Management) | Console > ECS > System Management > Component Management | Managed ACK clusters; supported operating systems | Install, upgrade, or uninstall system components on ECS instances or ACK cluster nodes |
| 订阅管理 (Subscription Management) | Console > ECS > Subscription Management | ECS instance in Running state; Cloud Assistant Agent installed | Create or unsubscribe from YUM repository subscriptions for private package access |
| 部署AI模型 (Deploy AI Model) | Console > ECS > Instances > Create Instance | Alibaba Cloud Linux 3.2104 LTS 64-bit image; Docker installed | Deploy ChatGLM3-6B model on AMD CPU instances with specific resource requirements |
| 部署Qwen模型 (Deploy Qwen Model) | Console > ECS > Instances > Create Instance | Alibaba Cloud Linux 3.2104 LTS 64-bit image; Docker installed | Deploy Qwen-7B-Chat model on Intel CPU instances with specific resource requirements |
| 系统诊断 - OOM事件 (System Diagnosis - OOM Events) | Console > Operating System Console > System Diagnosis | RAM user with AliyunECSReadOnlyAccess and AliyunSysomFullAccess policies | Diagnose historical Out-of-Memory events by specifying instance ID and time range |
| 系统诊断 - I/O流量 (System Diagnosis - I/O Traffic) | Console > ECS > Instances > System Diagnosis > Storage Diagnosis | Access to ECS console; necessary diagnostic permissions | Analyze I/O burst issues by running storage diagnosis on target instances |
| 操作系统迁移 (OS Migration) | Console > ECS > Instances > Migrate OS | CentOS 8 ECS instance in Stopped state; sufficient resources | Migrate from CentOS 8 to Alibaba Cloud Linux 3 using the provided migration tool |

## 操作步骤

### 创建安全加固实例 (Create Security-Hardened Instance)

**Navigation**: Console > ECS > Instances > Create Instance

**Prerequisites**:
- A VPC must be created
- RAM role configured for ECS instances

**Steps**:

1. Click **Create Instance** (button) — top-right corner
   - Notes: Ensure you select the correct region and availability zone.

2. Select an MLPS 2.0 Level 3 image from the **Image** (dropdown) — left navigation panel
   - Notes: Choose an image like 'Alibaba Cloud Linux 2.1903 LTS 64-bit MLPS 2.0 Level 3'.

3. Set logon credentials to Custom Password using **Logon Credentials** (dropdown) — main content area
   - Notes: MLPS-compliant images only support username and password authentication.

4. Remotely connect to the ECS instance using **Connect** (button) — instance details page
   - Notes: Use the username and password to log on.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Username | text_input | Yes | — | The username used to log on to the ECS instance. |
| Password | password | Yes | — | The password used to log on to the ECS instance. |

### 批量创建实例 (Batch Create Instances)

**Navigation**: Console > ECS > Instances > Create Instance

**Prerequisites**:
- You have created an ECS instance that uses an Alibaba Cloud Linux 2 or Alibaba Cloud Linux 3 MLPS 2.0 Level 3 image and completed MLPS 2.0 security hardening.
- The ECS instance has passed all baseline checks in Security Center.

**Steps**:

1. Navigate to the ECS console via **Instances** (menu) — left navigation panel

2. Select the hardened ECS instance and choose **Actions** (column) — main content area

3. Click **Disk and Image > Create Custom Image** (menu) — main content area
   - Notes: Specify the configuration in the dialog box.

4. Create instances using the custom image by clicking **Create Instance** (button) — top-right corner
   - Notes: Set the number of instances, select the custom image, and configure logon credentials.

5. Log on to an instance and switch to root user using **su root** (text_input) — terminal
   - Notes: Use the preset password of the image to log on.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Number of Instances | number_input | Yes | — | Enter the number of instances to create. |
| Image | dropdown | Yes | Custom Image | Select 'Custom Image' and specify the name of your custom image. |
| Logon Credential | dropdown | Yes | Use Preset Password of Image | Select the option to use the preset password of the image. |
| Instance Name | text_input | No | — | Set sequential instance names for easier management. |
| Hostname | text_input | No | — | Set sequential hostnames for easier management. |

### 组件管理 (Component Management)

**Navigation**: Console > ECS > System Management > Component Management

**Prerequisites**:
- Managed Alibaba Cloud Container Service for Kubernetes (ACK) clusters
- Supported operating systems for components

**Steps**:

1. Select the component that you want to install using **Install** (button) — Main content area

2. Select the target instances or cluster from **Node** (dropdown) — Operation Method section
   - Notes: The instance list displays only instances with operating systems that are supported by the component.

3. Click **Execute** (button) — Bottom of the page to view the installation status

### 订阅管理 (Subscription Management)

**Navigation**: Console > ECS > Subscription Management

**Prerequisites**:
- The ECS instance is in the Running state
- The Cloud Assistant Agent is installed

**Steps**:

1. Click **Subscription Management** (link) — left navigation panel

2. Click **Create Subscription** (button) — main content area

3. Select subscription content and target instances, then click **Next** (button) — main content area

4. Click **Create** (button) — main content area after passing the dependency check
   - Notes: If the Status is Failed, install the required dependent components as instructed.

5. Click **Unsubscribe** (button) — main content area in the Actions column for the subscription you want to cancel
   - Notes: You can click the number in the Subscription Number column to view the subscription details.

### 部署AI模型 (Deploy AI Model)

**Navigation**: Console > ECS > Instances > Create Instance

**Prerequisites**:
- Alibaba Cloud Linux 3.2104 LTS 64-bit image
- Docker installed
- Public IP assigned
- Data disk of at least 100 GiB

**Steps**:

1. Go to the instance creation page via **instance creation page** (link) — top navigation panel

2. Configure parameters and create an ECS instance using **Create Instance** (button) — main content area
   - Notes: Select an instance type with at least 64 GiB of memory, choose Alibaba Cloud Linux 3.2104 LTS 64-bit as the image, assign a public IPv4 address, and set the data disk size to 100 GiB.

3. Install Docker by following **Install and use Docker and Docker Compose** (link) — related articles section
   - Notes: Follow the instructions provided in the linked document.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Instance | dropdown | Yes | ecs.g8a.4xlarge, other | Select an instance type with at least 64 GiB of memory. |
| Image | dropdown | Yes | Alibaba Cloud Linux 3.2104 LTS 64-bit | Choose the operating system image for the ECS instance. |
| Public IP | checkbox | Yes | Assign Public IPv4 Address | Enable a public IP address for the ECS instance. |
| Bandwidth Billing Method | dropdown | Yes | Pay-By-Traffic | Select the bandwidth billing method. |
| Peak Bandwidth | number_input | Yes | — | Set the peak bandwidth to 100 Mbps to accelerate model download. |
| Data Disk | text_input | Yes | — | Set the data disk size to 100 GiB to ensure smooth operation of the model. |

### 部署Qwen模型 (Deploy Qwen Model)

**Navigation**: Console > ECS > Instances > Create Instance

**Prerequisites**:
- Alibaba Cloud Linux 3.2104 LTS 64-bit image
- Docker installed on the ECS instance

**Steps**:

1. Navigate to the instance buy page via **instance buy page** (link) — top navigation panel
   - Notes: Open in a new tab

2. Configure instance parameters in **Instance** (text_input) — main content area
   - Notes: Select ecs.g8i.4xlarge for 64 GiB of Memory

3. Select image from **Image** (dropdown) — main content area
   - Notes: Choose Alibaba Cloud Linux 3.2104 LTS 64-bit

4. Configure public IP address using **Assign Public IPv4 Address** (checkbox) — main content area
   - Notes: Set bandwidth billing method to Pay-by-traffic

5. Configure data disk in **Data Disk** (text_input) — main content area
   - Notes: Set size to 100 GiB

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Instance | dropdown | Yes | ecs.g8i.4xlarge, other instance types | Select an instance type with at least 64 GiB of memory |
| Image | dropdown | Yes | Alibaba Cloud Linux 3.2104 LTS 64-bit | Choose the operating system image |
| Public IP Address | checkbox | Yes | Assign Public IPv4 Address | Enable public IP address assignment |
| Bandwidth Billing Method | dropdown | Yes | Pay-by-traffic | Select the billing method for public IP address |
| Data Disk | text_input | Yes | — | Set the size of the data disk |

### 系统诊断 - OOM事件 (System Diagnosis - OOM Events)

**Navigation**: Console > Operating System Console > System Diagnosis

**Prerequisites**:
- RAM user with AliyunECSReadOnlyAccess and AliyunSysomFullAccess policies attached
- Console service activation

**Steps**:

1. Log on to the operating system console via **Operating System Console - System Diagnosis** (link) — upper-left corner
   - Notes: Select the region where the target instance is located.

2. Select the historical diagnosis pattern using **Historical Diagnosis** (button) — main content area

3. Enter instance ID and time range for diagnosis in **Instance ID** (text_input) — main content area
   - Notes: Run the diagnosis after entering the required information.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Instance ID | text_input | Yes | — | Enter the ID of the target instance for diagnosis. |
| Time Range | date_picker | Yes | — | Specify the time range for the diagnosis (last 14 days). |

### 系统诊断 - I/O流量 (System Diagnosis - I/O Traffic)

**Navigation**: Console > ECS > Instances > System Diagnosis > Storage Diagnosis

**Prerequisites**:
- The user must have access to the ECS console
- The user must have the necessary permissions to perform system diagnostics

**Steps**:

1. Click on **System Diagnosis** (link) — left navigation pane

2. Select **Storage Diagnosis** (dropdown) — main content area from the 'Diagnosis Type' list

3. Select **I/O Traffic Analysis** (dropdown) — main content area from the 'Diagnostic Item' list

4. Configure the parameters and click **Run Diagnosis** (button) — main content area

5. Click **View Report** (link) — diagnosis records section in the 'Diagnosis Records' section

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Instance ID | text_input | Yes | — | The ID of the target ECS instance. |
| Diagnosis Duration | text_input | Yes | — | The duration of the diagnosis. |
| Target Disk | text_input | No | — | The name of the disk to check, such as sda. |

### 操作系统迁移 (OS Migration)

**Navigation**: Console > ECS > Instances > Migrate OS

**Prerequisites**:
- Access to a CentOS 8 ECS instance
- Instance must be in Stopped state
- Sufficient system resources (memory, disk space)

**Steps**:

1. Connect to the CentOS 8 ECS instance using **Connect** (button) — ECS instance details page
   - Notes: Follow the instructions for connecting to an ECS instance.

2. Change the CentOS 8 repository address via **Repository Settings** (menu) — System settings
   - Notes: Update the repository configuration to point to the migration tool's software repository.

3. Install the migration tool using **Install Tool** (button) — Migration section
   - Notes: Run the provided commands to install the migration tool.

4. Run the migration tool using **Run Migration** (button) — Migration tool interface
   - Notes: Execute the migration process using the command-line tool.

5. Check post-migration OS information via **OS Information** (link) — System details
   - Notes: Verify that the migration was successful by checking the OS version.

6. Check and clean up CentOS repositories via **Repository Management** (menu) — System settings
   - Notes: Ensure no residual CentOS repositories remain to avoid conflicts.

## 常见问题

Q: Where can I find the MLPS 2.0 Level 3 security-hardened images when creating an ECS instance?
A: In the Create Instance wizard, navigate to the Image section in the left navigation panel and look for images labeled with "MLPS 2.0 Level 3" or "等保2.0三级版".

Q: Can I modify the logon credentials after creating a security-hardened instance?
A: No, MLPS-compliant images only support username and password authentication, and this cannot be changed after creation. You must set the credentials during the initial instance creation.

Q: What happens if my subscription creation fails during the dependency check?
A: If the Status shows as Failed, you need to install the required dependent components as instructed in the error message before retrying the subscription creation.

Q: Do I need special permissions to perform system diagnostics like OOM event analysis?
A: Yes, your RAM user must have both AliyunECSReadOnlyAccess and AliyunSysomFullAccess policies attached to access the Operating System Console and perform diagnostics.

Q: Can I migrate from CentOS 8 to Alibaba Cloud Linux 3 while the instance is running?
A: No, the CentOS 8 ECS instance must be in the Stopped state before you can begin the migration process using the migration tool.