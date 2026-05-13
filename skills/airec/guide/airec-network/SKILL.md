---
name: airec-network
description: |
  This guide covers console operations for AIRec Network Management, including managing IP address pools that do not require planning, ignoring IP pools in Deployment Planner, configuring out-of-band networks, creating network device lists, and setting up IP address allocations. It provides step-by-step instructions for navigating the AIRec, VPC, and Deployment Planner consoles to perform essential network setup and configuration tasks.
  Trigger: CIDR, Deployment Planner, IP configuration, IP exclusion, IP management, IP pool, OOB, address assignment, address pool, allocation, capacity planning, console, dashboard, dedicated network, deployment design, device inventory, device list, ignore IP, ignore pool, infrastructure planner, logical network, management network, network configuration UI, network console, network design, network device, network planning, network resource, network setup, network topology, out-of-band, physical network, planning input, planning output, planning tool, planning workflow, reservation, resource planning, subnet, subnet planning, switch config, topology planning, unplanned pool, 控制台, 操作, 界面, 管理台, 页面
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [为AIRec配置网络](../../intent/airec-configure-airec/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# AIRec 网络管理 (Network Management) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 管理无需规划的IP地址池 (Manage IP Address Pools That Do Not Need Planning) | Console > VPC > IP Address Pools | Access to the Alibaba Cloud console; Understanding of network deployment modes (single vs dual data center) | Review IP pools that are exempt from manual planning based on service type and deployment mode |
| 在部署规划器中忽略无需规划的IP地址池 (Ignore IP Pool in Deployment Planner) | Console > Deployment Planner > Planning Delivery Stage (Implementation Stage) > IP Address Allocation > IP Pool Configuration Tab | Access to Deployment Planner console; User has permissions to modify IP pool configurations | Exclude specific IP pools from automated planning calculations by selecting "Ignore or Not" |
| 配置带外网络 (Configure Out-of-Band Network) | Deployment Planner > Network Connection > Download Switch Configuration File | Access to Apsara Stack Deployment Planner; Project and version selected in the planner | Download and load switch configuration files for OSW and OMR switches to set up the out-of-band management network |
| 创建网络设备清单 (Create Network Device List) | Console > AIRec > Network Planning > Create Network Device List | A network baseline version must be selected; Network baseline type must be configured; Access to the AIRec console | Configure network baselines, calculate required devices, and export device and IP address lists |
| 配置IP地址池 (Configure IP Address Pool) | Console > AIRec > Network Connection | Access to the AIRec console; Permission to modify network settings | Allocate IP address segments, ignore anycast-related pools, and complete network connection setup |

## 操作步骤

### 管理无需规划的IP地址池 (Manage IP Address Pools That Do Not Need Planning)

**Navigation**: Console > VPC > IP Address Pools

**Prerequisites**:
- Access to the Alibaba Cloud console
- Understanding of network deployment modes (single vs dual data center)

**Steps**:

1. Navigate to the IP address pools section in the VPC console  
   - Element: **IP Address Pools** (link) — left navigation panel  
   - Notes: The page displays a list of IP address pools that may or may not require planning based on service and deployment mode.

2. Review the list of IP address pools and their planning requirements  
   - Element: **List of IP pools** (table) — main content area  
   - Notes: For SLB and VPC pools, no planning is required unless customer-specific needs dictate otherwise. For DNS anycast pools (anycast_vip1, anycast_vip2), planning is mandatory in dual data center mode.

### 在部署规划器中忽略无需规划的IP地址池 (Ignore IP Pool in Deployment Planner)

**Navigation**: Console > Deployment Planner > Planning Delivery Stage (Implementation Stage) > IP Address Allocation > IP Pool Configuration Tab

**Prerequisites**:
- Access to Deployment Planner console
- User has permissions to modify IP pool configurations

**Steps**:

1. Navigate to the IP Address Allocation page in the planning delivery stage (implementation stage)  
   - Element: **IP Address Allocation** (link) — left navigation panel

2. Select the IP Pool Configuration tab  
   - Element: **IP Pool Configuration** (tab) — top of the page

3. Select 'Ignore or Not' in the first column corresponding to the IP address pool that does not need to be planned  
   - Element: **Ignore or Not** (checkbox) — first column of the IP pool row  
   - Notes: If selected, Deployment Planner performs calculation as if no input was provided, even if data exists.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Ignore or Not | checkbox | No | Yes, No | Determines whether the IP address pool should be ignored during planning calculations. If selected, the pool is skipped in all calculations regardless of input. |

### 配置带外网络 (Configure Out-of-Band Network)

**Navigation**: Deployment Planner > Network Connection > Download Switch Configuration File

**Prerequisites**:
- Access to Apsara Stack Deployment Planner
- Project and version selected in the planner

**Steps**:

1. Find the corresponding project and version in the Apsara Stack Deployment Planner  
   - Element: **project and version** (dropdown) — main content area

2. Click the Network Connection tab to navigate to the Network Connection page  
   - Element: **Network Connection** (tab) — top navigation panel

3. Download the switch configuration file from the Network Connection page  
   - Element: **Download Switch Configuration File** (button) — main content area  
   - Notes: Includes a screenshot showing the '朱雀-网络连接-下载交换机配置文件' interface

4. Decompress the downloaded .zip file to access the .cfg configuration files  
   - Element: **decompress** (text_input) — file system  
   - Notes: The folder contains OSW and OMR configuration files; check for anycast-related settings if using OPS#1 and OPS#2 with 2C model

5. Load the OSW and OMR configuration files onto their respective switches  
   - Element: **load configurations** (button) — switch management interface  
   - Notes: Requires manual upload via switch console or management tool

### 创建网络设备清单 (Create Network Device List)

**Navigation**: Console > AIRec > Network Planning > Create Network Device List

**Prerequisites**:
- A network baseline version must be selected
- Network baseline type must be configured
- Access to the AIRec console

**Steps**:

1. Select the network baseline version and type  
   - Element: **Network Baseline Version** (dropdown) — main content area

2. Click the down-arrow button next to 'Expand advanced options' and configure network options for GE Access Switch, 10 GE Access Switch, and IB switch  
   - Element: **Expand advanced options** (button) — top of form

3. Set Device Group Ratio to 'Not Required' for both GE and 10 GE Access Switch options  
   - Element: **Device Group Ratio** (dropdown) — Network Options for GE Access Switch section

4. Click 'Calculate Network Devices' to generate the network device list  
   - Element: **Calculate Network Devices** (button) — center of page  
   - Notes: The network device list consists of three parts: core network devices, accessory network devices, and details of network devices.

5. Optionally modify manufacturer or quantity for core or accessory network devices  
   - Element: **Core Device Manufacturer** (dropdown) — upper-right corner  
   - Notes: When modifying device quantity, specify the reason for modification; otherwise, an error is returned.

6. Click 'Complete planning and export equipment list'  
   - Element: **Complete planning and export equipment list** (button) — bottom of page

7. On the Planning proposal confirmation page, confirm the server software and network device lists, then click 'Export IP address List' and 'Export Device List'  
   - Element: **Export IP address List** (button) — bottom of page  
   - Notes: Both exports are available on the Planning proposal confirmation page.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Network Baseline Version | dropdown | Yes | — | Select the version of the network baseline to use for planning. |
| Network Baseline Type | dropdown | Yes | — | Specify the type of network baseline (e.g., standard, custom). |
| Device Group Ratio | dropdown | No | Not Required, Required | Set the ratio of devices in each group for access switches. |
| GE Access Switch Quantity Adjustment | number_input | No | — | Adjust the number of GE access switches. Default is 0. |
| 10GE Access Switch Quantity Adjustment | number_input | No | — | Adjust the number of 10 GE access switches. Default is 0. |
| Number of physical machines in the lower port of ASW.GE in each group | number_input | No | — | Specifies how many physical machines connect to each GE access switch port. |
| Number of physical machines of lower port of each ASW.10GE | number_input | No | — | Specifies how many physical machines connect to each 10 GE access switch port. |
| IBLeaf device quantity adjustment | number_input | No | — | Adjust the number of IBLeaf devices. Default is 0. |
| IBSpine device adjustment | number_input | No | — | Adjust the number of IBSpine devices. Default is 0. |

### 配置IP地址池 (Configure IP Address Pool)

**Navigation**: Console > AIRec > Network Connection

**Prerequisites**:
- Access to the AIRec console
- Permission to modify network settings

**Steps**:

1. Move the mouse over a connection to view the connection relationship  
   - Element: **Move the mouse over a connection** (hover) — network topology view

2. Double-click the pod module to view its detailed topology  
   - Element: **pod module** (clickable_area) — network topology view

3. Click a network device to view the connection between the local port and the peer port  
   - Element: **network device** (clickable_area) — network topology view

4. Click Return to return the upper-layer topology  
   - Element: **Return** (button) — top navigation bar

5. Click Switch To Out-Of-Band Network to view the connection information of the out-of-band network  
   - Element: **Switch To Out-Of-Band Network** (button) — top-right corner

6. In the Network Connection area in the upper-right corner of the page, click IP Address Allocation  
   - Element: **IP Address Allocation** (button) — upper-right corner

7. Enter IP address segments based on the number of segments as required, and select ignore anycast-related IP address pools  
   - Element: **IP address pool configuration** (text_input) — tab page  
   - Notes: Subnet mask for NTP anycast VIP, DNS anycast VIP, and YUM anycast VIP must be /30. Ignore DMZ VPC CIDR and owner VPC CIDR IP address pools.

8. Click Save And Allocate IP Addresses  
   - Element: **Save And Allocate IP Addresses** (button) — bottom of form  
   - Notes: The system allocates the IP addresses.

9. Click Next  
   - Element: **Next** (button) — bottom of page  
   - Notes: Go to the Global Configuration page. The value here cannot be modified; use Edit Global Variables to change it.

10. Click Export site.csv to export Site.csv file  
    - Element: **Export site.csv** (button) — bottom of page  
    - Notes: Site.csv is global information shared across all projects in the same region.

11. Click Next  
    - Element: **Next** (button) — bottom of page  
    - Notes: Go to the Cluster Configuration page.

12. Click Automatically Generated  
    - Element: **Automatically Generated** (radio) — cluster configuration section  
    - Notes: We recommend that you do not modify the generated value.

13. Click Completed to complete the implementation planning  
    - Element: **Completed** (button) — bottom of page  
    - Notes: After the planning is completed, the system prompts you to export the plan data.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| IP address segments | text_input | Yes | — | Enter the required IP address segments for allocation. |
| Ignore anycast-related IP address pools | checkbox | No | — | Select this option to ignore anycast-related IP address pools. |

## 常见问题

Q: Where can I find the list of IP address pools that do not require planning?
A: Navigate to Console > VPC > IP Address Pools in the Alibaba Cloud console. The page displays all IP pools with their planning requirements based on service type and deployment mode.

Q: What happens if I leave the "Ignore or Not" checkbox unchecked for an unplanned IP pool in Deployment Planner?
A: If unchecked, the Deployment Planner will include the IP pool in its planning calculations, which may lead to unnecessary allocation or conflicts if the pool is not meant to be planned.

Q: Can I modify the number of network devices after clicking "Calculate Network Devices"?
A: Yes, you can modify the manufacturer or quantity for core or accessory network devices, but you must provide a reason for any quantity adjustment; otherwise, the system returns an error.

Q: Why must the subnet mask for DNS anycast VIP and NTP anycast VIP be /30?
A: These anycast services require point-to-point addressing with minimal host bits, and a /30 subnet provides exactly two usable IP addresses, which is standard for such high-availability VIP configurations.

Q: Do I need special permissions to configure the out-of-band network in Deployment Planner?
A: Yes, you need access to the Apsara Stack Deployment Planner and sufficient permissions to download switch configuration files and manage project versions. Additionally, physical access or credentials to the switch management interface are required to load the .cfg files.