---
name: ecs-instance
description: |
  Guide for performing ECS instance management operations through the web console.
  Covers creating, starting, stopping, restarting, deleting, and restoring instances.
  Includes connecting to instances via SSH, RDP, or VNC management terminal.
  Describes managing instance attributes like name, hostname, password, and user data.
  Explains disk management including attach, detach, resize, and encryption.
  Details image management such as creating, sharing, importing, and exporting custom images.
  Covers key pair operations for secure SSH access.
  Includes RAM role attachment for permission control.
  Describes Cloud Assistant usage for command execution.
  Explains snapshot and snapshot-consistent group management.
  Provides software installation guidance for GPU drivers, cloud-init, and FTP.
  Shows how to view instance information and monitored instances.
  Trigger keywords include both Chinese and English terms for console operations.
  Trigger: 控制台, console, 操作, 界面, 管理台, dashboard, 页面, ECS实例, 创建实例, 启动实例, 停止实例, 重启实例, 删除实例, 修改实例, 实例属性, 实例类型, 实例回收站, 实例密码, 实例连接, 实例监控
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [管理ECS实例的生命周期](../../intent/ecs-manage-lifecycle/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# ECS 实例管理 (Instance Management) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 创建实例 (Create Instance) | Console > ECS > Instances > Create Instance | A virtual private cloud (VPC) and a vSwitch are created. A security group is created. | Create new ECS instances using the console wizard with basic, network, and system configurations. |
| 管理实例生命周期 (Manage Instance Lifecycle) | Console > ECS > Instances | The instance must be in the appropriate state (Running for stop/restart, Stopped for start/delete). | Start, stop, restart, delete, and restore ECS instances through the console. |
| 连接实例 (Connect to Instance) | Console > ECS > Instances > Connect to Instance | The instance is in the Running state with public IP or VPC access configured. | Connect to Linux or Windows instances using SSH, RDC, or VNC management terminal. |
| 管理实例属性 (Manage Instance Attributes) | Console > ECS > Instances > Modify Instance Properties | An ECS instance must be created. | Modify instance properties, change instance type, manage release protection, and configure user data. |
| 管理磁盘 (Manage Disks) | Console > ECS > Disks | Understanding of ECS instance lifecycle and disk types. | Create, attach, detach, resize, encrypt, and format disks for ECS instances. |
| 管理镜像 (Manage Images) | Console > ECS > Images | A valid ECS account with appropriate permissions. | Create, delete, share, import, export, and encrypt custom images for ECS instances. |
| 管理密钥对 (Manage Key Pairs) | Console > ECS > Key Pairs | The key pair and VPC must belong to the same organization, resource set, and region. | Create, bind, and unbind SSH key pairs for secure instance access. |
| 管理实例RAM角色 (Manage Instance RAM Roles) | Console > ECS > Instances > [Select instance] > Actions > Instance Settings > Attach/Detach RAM Role | An instance RAM role is created and the ECS instance is in a VPC. | Attach, detach, and replace RAM roles for ECS instances to control permissions. |
| 使用云助手 (Use Cloud Assistant) | Console > ECS > Cloud Assistant | The instances are in the Running state and Cloud Assistant client is installed. | Install, configure, and run commands using Cloud Assistant for instance management. |
| 管理快照 (Manage Snapshots) | Console > ECS > Snapshots | The associated instance of the disk is in the Running or Stopped state. | Create, delete, view snapshots and use them to roll back disks or create images. |
| 管理快照一致性组 (Manage Snapshot Consistent Groups) | Console > ECS > Snapshots > Snapshot-consistent Groups | The ECS instance must be in the Running or Stopped state. | Create and delete snapshot-consistent groups and use them to roll back multiple disks. |
| 安装软件 (Install Software) | Console > ECS > Instances > Connect to Instance | An ECS instance is created and running with internet access or FTP client. | Install GPU drivers, cloud-init, FTP software, and other components on instances. |
| 查看实例信息 (View Instance Information) | Console > ECS > Instances | None | View detailed information about instances, monitored instances, and related resources. |

## 操作步骤

### 创建实例 (Create Instance)

**Navigation**: Console > ECS > Instances > Create Instance

**Prerequisites**:
- A virtual private cloud (VPC) and a vSwitch are created.
- If you want to assign an IPv6 address to the instance, make sure that the VPC and vSwitch are associated with IPv6 CIDR blocks.
- A security group is created.

**Steps**:

1. Click **Create Instance** (button) — top-right corner
   - Notes: This opens the instance creation wizard.

2. Configure the basic settings in the **Basic Configurations** (tab) — main content area
   - Element: **Organization** (dropdown)
   - Element: **Resource Set** (dropdown)
   - Element: **Region** (dropdown)
   - Element: **Zone** (dropdown)
   - Element: **Architecture** (dropdown)
   - Element: **Instance Generation** (dropdown)
   - Element: **Instance Specifications** (dropdown)
   - Element: **Image Type** (dropdown)
   - Notes: Configure parameters such as Organization, Resource Set, Region, Zone, Instance Type, Image, and Storage.

3. Configure the network settings in the **Network Settings** (tab) — main content area
   - Element: **VPC** (dropdown)
   - Element: **VSwitch** (dropdown)
   - Element: **Security Group** (dropdown)
   - Notes: Select VPC, vSwitch, Private IP Address, IPv6, and Security Group.

4. Configure the system settings in the **System Settings** (tab) — main content area
   - Element: **Key Pair** (dropdown)
   - Element: **Password** (text_input)
   - Element: **Instance Name** (text_input)
   - Element: **Hostname** (text_input)
   - Notes: Set logon credentials, hostname, and user data.

5. Submit the configuration by clicking **Submit** (button) — bottom of the page
   - Notes: Review all configurations and click Submit to create the instance.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Organization | dropdown | Yes | — | Select an organization. |
| Resource Set | dropdown | Yes | — | Select a resource set. |
| Region | dropdown | Yes | — | Select a region. |
| Zone | dropdown | Yes | — | Select a zone. |
| Architecture | dropdown | Yes | x86_64, i386, arm64 | Select an architecture type. |
| Instance Generation | dropdown | Yes | — | Select an instance family. |
| Instance Specifications | dropdown | Yes | — | Select an instance type. |
| Image Type | dropdown | Yes | Public Image, Custom Image, Shared Custom Image | Select an image type. |
| VPC | dropdown | Yes | — | Select a VPC. |
| VSwitch | dropdown | Yes | — | Select a vSwitch. |
| Security Group | dropdown | Yes | — | Select a security group. |
| Key Pair | dropdown | No | — | Select an existing key pair or create a new one. |
| Password | text_input | No | — | Enter and confirm a password for the instance. |
| Instance Name | text_input | Yes | — | Enter the name of the instance. |
| Hostname | text_input | No | — | Enter the hostname displayed in the operating system. |

### 管理实例生命周期 (Manage Instance Lifecycle)

**Navigation**: Console > ECS > Instances

**Prerequisites**:
- For start operation: The instance is in the Stopped state
- For stop/restart operation: The instance is in the Running state
- For delete operation: The instance must be in the Stopped state

**Steps**:

1. Find the instance in the instance list and access lifecycle operations from the **Actions** column
   - Element: **Instance Status** (menu) — Actions column
   - Notes: Different operations are available based on the current instance state.

2. To start an instance:
   - Element: **Start Instance** (menu) — Actions column
   - Element: **Start** (button) — lower-left corner of the Instances page
   - Element: **Start Instance** (button) — message dialog

3. To stop an instance:
   - Element: **Stop Instance** (menu) — Actions column
   - Element: **Stop** (button) — lower-left corner of the Instances page
   - Element: **Stop Instance** (button) — message dialog

4. To restart an instance:
   - Element: **Restart Instance** (menu) — Actions column
   - Element: **Restart** (button) — lower-left corner of the Instances page
   - Element: **Force Restart** (checkbox) — message that appears
   - Element: **Restart Instance** (button) — message dialog
   - Notes: If Force Restart is selected, the instance is forcibly restarted which may result in loss of unsaved data.

5. To delete an instance:
   - Element: **Delete** (menu) — Actions column
   - Element: **Move to Recycle Bin** (checkbox) — Dialog box
   - Element: **Delete** (button) — Dialog box
   - Element: **Delete** (button) — Lower part of the Instances page (for multiple instances)
   - Notes: Instances with local disks cannot be moved to the recycle bin.

6. To restore an instance from recycle bin:
   - Navigation: Console > ECS > Instances > Recycle Bin
   - Element: **Restore** (button) — Actions column
   - Element: **OK** (button) — Message dialog

7. To permanently delete instances from recycle bin:
   - Element: **Permanently Delete** (button) — Actions column
   - Element: **Delete** (button) — confirmation message

### 连接实例 (Connect to Instance)

**Navigation**: Console > ECS > Instances > Connect to Instance

**Prerequisites**:
- The instance is in the Running state
- For SSH/RDP connections: A logon password is set, an Elastic IP address is bound, and security group rules allow the connection port
- For VNC connection: The root certificate is imported to your web browser

**Steps**:

1. Navigate to the instance list and find your target instance
   - Element: **Instances** (tab) — top navigation bar

2. For console-based connection:
   - Element: **Connect to Instance** (button) — top-right corner
   - Notes: This option appears only if the instance is in a running state

3. For VNC management terminal connection:
   - Element: **Remote Connection** (link) — Actions column
   - Element: **OK** (button) — VNC password input dialog
   - Element: **username and password fields** (text_input) — VNC management terminal login page
   - Notes: For Linux instances, enter 'root' as the username. For Windows instances, use Ctrl+Alt+Delete via the List icon.

4. For SSH connection to Linux instances (using external tools):
   - Use terminal commands or PuTTY with the instance's public IP address
   - Element: **Host Name (or IP Address)** (text_input) — Main PuTTY configuration window
   - Element: **Connection Type** (dropdown) — Main PuTTY configuration window
   - Element: **Open** (button) — Main PuTTY configuration window

5. For RDC connection to Windows instances:
   - Element: **Remote Desktop Connection** (dialog) — remote desktop connection dialog
   - Element: **Username** (text_input) — remote desktop connection dialog
   - Element: **Allow me to save credentials** (checkbox) — remote desktop connection dialog
   - Element: **Connect** (button) — remote desktop connection dialog
   - Element: **Windows Security** (dialog) — windows security dialog

### 管理实例属性 (Manage Instance Attributes)

**Navigation**: Console > ECS > Instances > Modify Instance Properties

**Prerequisites**:
- An ECS instance must be created

**Steps**:

1. Find the instance you want to modify
   - Element: **More** (button) — Actions column

2. Choose the appropriate attribute modification option:
   - Element: **Instance Settings** (menu) — Dropdown menu
   - Options include: Modify Instance Properties, Change Instance Type, Reset Instance Password, Reset VNC Password

3. For modifying basic properties:
   - Element: **Instance Name** (text_input) — Modify Instance Properties dialog box
   - Element: **Hostname** (text_input) — Modify Instance Properties dialog box
   - Element: **Instance Description** (text_input) — Modify Instance Properties dialog box
   - Element: **OK** (button) — Bottom of dialog box

4. For changing instance type:
   - Element: **Change Instance Type** (button) — top-right corner
   - Element: **Instance Type** (dropdown) — Change Instance Type dialog
   - Notes: The instance must be in running or stopped state and not part of a scaling group.

5. For resetting passwords:
   - Element: **Reset Instance Password** (menu) — Actions column
   - Element: **New Password** (text_input) — Reset Password dialog box
   - Element: **Confirm Password** (text_input) — Reset Password dialog box

6. For managing release protection:
   - During instance creation: Element: **Release Protection** (checkbox) — System Configurations step
   - For existing instances: Element: **Change Release Protection Settings** (menu) — Instance Settings menu

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Instance Name | text | Yes | — | The name of the instance. Must be 2-128 characters, start with a letter, and cannot start with http:// or https://. |
| Hostname | text | Yes | — | The hostname that is displayed inside the operating system. |
| Instance Description | text | Yes | — | The description of the instance. Must be 2-256 characters and cannot start with http:// or https://. |
| User Data | text | No | — | The user data of the instance. |
| New Password | text_input | Yes | — | Enter the new password for the ECS instance |
| Confirm Password | text_input | Yes | — | Confirm the new password for the ECS instance |
| Release Protection | checkbox | No | Yes, No | Enable or disable release protection for the instance |

### 管理磁盘 (Manage Disks)

**Navigation**: Console > ECS > Disks

**Prerequisites**:
- For attach operations: The disk resides in the same zone as the instance, the instance is in Running or Stopped state, and the disk is in Available state
- For detach operations: Stop read and write operations on the disk before detaching to prevent data loss

**Steps**:

1. To create a disk:
   - Element: **Create Disk** (button) — top-right corner
   - Element: **Submit** (button) — bottom of the form

2. To attach a data disk:
   - From instance details: Element: **Disks** (tab) — Instance Details page, then **Attach Disk** (button)
   - From disk list: Element: **More** (icon) — Actions column, then **Attach** (button)
   - Element: **Instance** (dropdown) — Attach dialog box
   - Element: **Release Disk with Instance** (checkbox) — Attach dialog box
   - Element: **OK** (button) — Attach dialog box

3. To detach a data disk:
   - First unmount the disk from within the operating system
   - Element: **More** (button) — Actions column
   - Element: **Detach** (button) — context menu

4. To resize a disk:
   - Element: **More** (button) — Actions column
   - Element: **Resize Disk** (menu) — Actions dropdown
   - Element: **Resizing method** (dropdown) — Resize Disk dialog box
   - Element: **New capacity** (text_input) — Resize Disk dialog box
   - Element: **OK** (button) — Dialog box

5. To encrypt a disk:
   - During disk creation: Element: **Encryption** (checkbox), **Encryption Method** (dropdown), **Encryption Key** (dropdown)
   - Element: **Submit** (button) — bottom of the page

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Organization | dropdown | Yes | — | Select an organization in which to create the disk. |
| Resource Set | dropdown | Yes | — | Select a resource set in which to create the disk. |
| Region | dropdown | Yes | — | Select a region in which to create the disk. |
| Zone | dropdown | Yes | — | Select a zone in which to create the disk. |
| Creation Method | radio | Yes | Disk Creation, Storage Set Creation | Select a method used to create the disk. |
| Specifications | dropdown | Yes | Premium Performance Disk, Standard Performance Disk, Ultra Disk, Standard SSD, Shared Ultra Disk, Shared SSD | Select a disk category. |
| Disk Size | text_input | Yes | — | Specify a disk size in the range of 20 GiB to 32,768 GiB. |
| Multi-attach | checkbox | No | Enable multi-attach | Specify whether to enable multi-attach for the disk. |
| Encryption | checkbox | No | Yes, No | Specify whether to encrypt the disk. |
| Encryption Method | dropdown | No | AES256, SM4 | Select an encryption algorithm. |
| Release Disk with Instance | checkbox | No | Yes, No | If selected, the disk is automatically released when its associated instance is released. |
| Resizing method | dropdown | Yes | Online resizing, Offline resizing | Select the method to resize the disk |
| New capacity | text_input | Yes | — | Enter the new capacity for the disk |

## 常见问题

Q: Where do I find the option to create a new ECS instance in the console?
A: Navigate to Console > ECS > Instances and click the "Create Instance" button in the top-right corner of the page.

Q: What happens if I leave the password field empty when creating an instance?
A: If you don't set a password during instance creation, you'll need to reset the password later through the console before you can connect to the instance. For Linux instances, you can also use SSH key pairs instead of passwords.

Q: Can I modify the instance type after the instance has been created?
A: Yes, you can change the instance type for existing instances. The instance must be in either Running or Stopped state, and it cannot be part of a scaling group. Some instance types support hot configuration changes without requiring a restart.

Q: What permissions do I need to manage ECS instances through the console?
A: You need appropriate RAM (Resource Access Management) permissions assigned to your account. Basic operations require permissions like ecs:DescribeInstances, while lifecycle operations require ecs:StartInstance, ecs:StopInstance, etc. For full management capabilities, the AliyunECSFullAccess policy is recommended.

Q: How do I connect to my instance if I don't have a public IP address assigned?
A: You can use the VNC management terminal available in the ECS console, which works for all instances regardless of public IP assignment. Alternatively, if your instance is in a VPC, you can connect through a bastion host or VPN gateway that has access to your VPC network.