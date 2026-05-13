---
name: alinux-kernel
description: |
  This guide covers console-based operations for managing the kernel of Alibaba Cloud Linux 3 instances, including upgrading or downgrading to specific kernel versions via the web management interface. It provides step-by-step navigation, UI element identification, and configuration details for performing kernel version changes through the graphical dashboard.  
  Trigger: 控制台,console,操作,界面,管理台,dashboard,页面,内核,kernel,升级,降级,热补丁,livepatch,yum,Alibaba Cloud Linux,instance,kernel version,change kernel,management,GUI,web interface
---

# Alibaba Cloud Linux 内核管理 (Kernel Management) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 更改内核版本 (Change Kernel Version) | ECS Console > Instances > Instance Details > Kernel Management | - Running Alibaba Cloud Linux 3 instance<br>- Instance in **Running** state | Upgrade or downgrade the kernel version using the console-integrated yum-based workflow |

## 操作步骤

### 更改内核版本 (Change Kernel Version)

**Navigation**: ECS Console > Instances > Select Instance > Instance Details Page > **Kernel Management** tab

**Prerequisites**:
- The instance must be running Alibaba Cloud Linux 3
- The instance status must be **Running**
- You must have **ECS Admin** or equivalent permissions to modify instance settings

**Steps**:

1. In the left-side navigation pane of the ECS Console, click **Instances**.
   - Element: **Instances** (link) — under "Compute" section in main menu

2. Find your target instance in the table and click its **Instance ID** to open the details page.
   - Element: **Instance ID** (link) — in the "Instance ID/Name" column of the instances table

3. On the instance details page, click the **Kernel Management** tab near the top of the page.
   - Element: **Kernel Management** (tab) — in the horizontal tab bar below the instance overview header

4. On the Kernel Management page, view the current kernel version displayed under **Current Kernel Version**.
   - Element: **Current Kernel Version** (section) — read-only display panel on the left side

5. Click the **Change Kernel Version** button to start the version change process.
   - Element: **Change Kernel Version** (button) — top-right corner of the Kernel Management panel
   - Notes: This action will open a configuration dialog. Ensure the instance is stable before proceeding.

6. In the **Change Kernel Version** dialog, select the desired operation type:
   - To upgrade to the latest available version, choose **Upgrade to Latest**.
   - To specify a version, choose **Specify Version** and enter or select a valid kernel version.
   - Element: **Operation Type** (radio) — options: "Upgrade to Latest", "Specify Version"
   - Element: **Kernel Version** (dropdown) — appears only if "Specify Version" is selected; populated with available versions from yum repositories

7. Review the warning message about instance restart requirements.
   - Notes: Changing the kernel version requires a **reboot** to take effect. Data will not be lost, but services will be temporarily interrupted.

8. Click **Confirm** to apply the change.
   - Element: **Confirm** (button) — bottom-right of the dialog
   - Playwright hint: After clicking, wait for the success notification toast: "Kernel version change initiated"

9. Reboot the instance manually from the instance details page to activate the new kernel.
   - Element: **Reboot** (button) — on the instance details page, in the "Actions" dropdown under "More"
   - Notes: The kernel change **does not auto-reboot** the instance. You must trigger reboot separately.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Operation Type | radio | Yes | Upgrade to Latest, Specify Version | Determines whether to use the newest kernel or a specific version |
| Kernel Version | dropdown | Conditional | List of available kernel versions (e.g., `5.10.134-1.al8.x86_64`, `5.10.120-1.al8.x86_64`) | Only enabled when "Specify Version" is selected; values sourced from Alibaba Cloud Linux 3 yum repos |

## 常见问题

Q: Where can I find the Kernel Management tab in the ECS console?
A: After opening an instance’s details page, look for the horizontal tab bar just below the instance name and status. The **Kernel Management** tab appears only for instances running Alibaba Cloud Linux 3.

Q: Do I need to reboot the instance after changing the kernel version?
A: Yes. The new kernel will only take effect after a manual reboot. The console does not automatically restart the instance.

Q: Can I downgrade to any older kernel version?
A: You can only downgrade to versions that are still available in the Alibaba Cloud Linux 3 yum repository. Very old or deprecated versions may not appear in the dropdown.

Q: What happens if I cancel the kernel change after confirmation?
A: If you close the dialog before clicking **Confirm**, no changes are made. Once confirmed, the package installation begins in the background, but the kernel won’t activate until reboot.

Q: Are there any service interruptions during the kernel change process?
A: The yum-based kernel package installation occurs while the instance is running and causes no downtime. However, the required reboot will interrupt services briefly. Plan accordingly.