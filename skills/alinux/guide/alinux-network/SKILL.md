---
name: alinux-network
description: |
  This guide covers console-based operations for Alibaba Cloud Linux networking and performance management, including network diagnostics (jitter and packet loss), DNS configuration, IPv6 settings, security controls, and interface management. It provides step-by-step instructions for navigating the Alibaba Cloud Console to perform key networking tasks on ECS instances running Alibaba Cloud Linux.
  Trigger: DNS, IPv6, NIC, NetworkManager, XPS, console, dashboard, dummy接口, resolv.conf, systemd-resolved, 安全, 手动管理, 控制台, 操作, 界面, 策略路由, 管理台, 缓存, 网络, 解析, 设置, 访问控制, 路由, 配置, 配置文件, 页面
---

# Alibaba Cloud Linux 网络管理与性能 (Networking and Performance) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 网络抖动诊断 (Network Jitter Diagnosis) | Console > ECS > Instances > System Diagnosis | ECS instance with appropriate permissions | Diagnose causes of network jitter using system diagnosis tools |
| 网络丢包诊断 (Network Packet Loss Diagnosis) | Console > System Diagnosis > Network Diagnosis | ECS instance with appropriate permissions | Analyze packet loss issues and generate diagnostic reports |
| 网络安全配置 (Network Security Configuration) | Console > ECS > Instances > Create Instance | VPC already created, RAM role configured | Configure network access control and add IPs to RDS whitelist |

## 操作步骤

### 网络抖动诊断 (Network Jitter Diagnosis)

**Navigation**: Console > ECS > Instances > System Diagnosis

**Prerequisites**:
- ECS instance with appropriate permissions
- Access to the system diagnosis feature

**Steps**:

1. Navigate to the **Instances** page in the ECS console
   - Element: **System Diagnosis** (link) — left navigation panel

2. Select the target ECS instance for diagnosis
   - Element: **Instance ID** (table_row) — main content area

3. Choose **Network Jitter** from the diagnostic options
   - Element: **Network Jitter** (link) — Diagnostic Item list
   - Notes: Also specify the diagnosis duration as needed

4. Run the diagnosis and view results
   - Element: **View Report** (button) — Diagnosis Records section
   - Notes: Wait for the diagnosis to complete before viewing the report

### 网络丢包诊断 (Network Packet Loss Diagnosis)

**Navigation**: Console > System Diagnosis > Network Diagnosis

**Prerequisites**:
- ECS instance with appropriate permissions
- Access to the system diagnosis feature

**Steps**:

1. Open the system diagnosis section
   - Element: **System Diagnosis** (menu) — left navigation panel

2. Select network diagnosis type
   - Element: **Diagnosis Type** (dropdown) — main content area
   - Notes: Choose "Network Diagnosis" from the dropdown

3. Choose packet loss diagnosis
   - Element: **Diagnostic Item** (dropdown) — main content area
   - Notes: Select "Packet Loss Diagnosis" from available options

4. Enter instance details and run diagnosis
   - Element: **Run Diagnosis** (button) — main content area
   - Notes: Ensure the correct Instance ID is entered before running

5. View the diagnostic report
   - Element: **View Report** (link) — diagnosis records section

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Instance ID | text_input | Yes | — | The ID of the ECS instance to be diagnosed |

### 网络安全配置 (Network Security Configuration)

**Navigation**: Console > ECS > Instances > Create Instance

**Prerequisites**:
- VPC already created
- RAM role configured

**Steps**:

1. Navigate to the specific instance
   - Element: **Instance Details** (link) — Main content area
   - Notes: Click on the instance you want to configure

2. Access network configuration settings
   - Element: **Network Configuration** (tab) — Left navigation panel
   - Notes: This tab contains network access and security settings

3. Manage whitelist settings
   - Element: **White List Management** (button) — Security Settings section
   - Notes: Required for ECS instances to access RDS services

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| White List Group | dropdown | Yes | Default Group, Custom Group | Select the group to which the IP address will be added |
| IP Address | text_input | Yes | — | Enter the IP address of the ECS instance to be added to the white list |

## 常见问题

Q: Where can I find the network diagnostics tools in the console?
A: Network diagnostics tools are located under Console > ECS > Instances > System Diagnosis in the left navigation panel.

Q: What permissions do I need to run network diagnostics on my ECS instance?
A: You need appropriate permissions to access the system diagnosis feature and the specific ECS instance you want to diagnose.

Q: Can I modify the whitelist settings after creating an ECS instance?
A: Yes, you can modify whitelist settings at any time by navigating to the instance's Network Configuration tab and using the White List Management button.

Q: What happens if I don't specify an Instance ID when running packet loss diagnosis?
A: The diagnosis cannot proceed without a valid Instance ID since it needs to know which specific ECS instance to analyze.

Q: Do I need to restart my instance after configuring network security settings?
A: No, network security configurations like whitelist updates take effect immediately without requiring an instance restart.