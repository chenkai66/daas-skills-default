---
name: ecs-network
description: |
  This guide covers console operations for ECS System Security, including managing security groups (creation, modification, deletion, rule management), managing instances in security groups (adding/removing instances), managing elastic network interfaces (ENIs) such as creating, binding, unbinding, and modifying ENIs, managing IP addresses (assigning IPv6 and changing private IPs), and installing VNC certificates. These operations are performed through the Alibaba Cloud ECS console interface.
  Trigger: 控制台,console,操作,界面,管理台,dashboard,页面,安全组,network interface,ENI,IP地址,IPv6,VNC证书,security group rules,create security group,configure security group,manage security group,弹性网卡,私有IP,公网IP,VNC连接
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [排查和修复远程连接问题](../../intent/ecs-troubleshoot-access/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# ECS 系统安全 (System Security) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前置条件 | 说明 |
|------|-----------|---------|------|
| 创建安全组 (Create Security Group) | Console > ECS > Security Groups > Create Security Group | A VPC is created | Create a new security group within a specified VPC and region |
| 管理安全组规则 (Manage Security Group Rules) | Console > ECS > Security Groups > Manage Rules | A security group exists | Add, modify, clone, import, export, or delete inbound/outbound rules |
| 修改安全组 (Modify Security Group) | Console > ECS > Security Groups > Modify | Security group already created | Update the name or description of an existing security group |
| 删除安全组 (Delete Security Group) | Console > ECS > Security Groups > Delete Security Group | Security group contains no instances and is not referenced by other rules | Permanently remove a security group |
| 添加实例到安全组 (Add Instance to Security Group) | Console > ECS > Security Groups > [Security Group] > Manage Instances | Instance and security group exist in the same region | Assign an ECS instance to a security group |
| 从安全组移除实例 (Remove Instance from Security Group) | Console > ECS > Security Groups > [Security Group] > Manage Instances | Instance belongs to at least two security groups | Remove an instance from a specific security group |
| 创建弹性网卡 (Create ENI) | Console > ECS > Network Interfaces > Create ENI | VPC, vSwitch, and security group exist | Create a secondary elastic network interface |
| 绑定弹性网卡 (Bind ENI to Instance) | Console > ECS > Instances > [Instance] > ENIs > Bind ENI | ENI is Available; instance is Running/Stopped; same VPC and zone | Attach a secondary ENI to an ECS instance |
| 解绑弹性网卡 (Unbind ENI from Instance) | Console > ECS > Network Interfaces > [ENI] > Unbind | ENI is Bound; instance is Running/Stopped | Detach a secondary ENI from an instance |
| 修改弹性网卡属性 (Modify ENI Attributes) | Console > ECS > Network Interfaces > [ENI] > Modify | ENI is in Available state | Change ENI name or security group |
| 删除弹性网卡 (Delete ENI) | Console > ECS > Network Interfaces > [ENI] > Delete | ENI is in Available state | Permanently delete a secondary ENI |
| 分配IPv6地址 (Assign IPv6 Address) | Console > ECS > Instances > [Instance] > Manage Secondary Private IP Addresses | VPC/vSwitch has IPv6 CIDR; instance family supports IPv6 | Enable and assign an IPv6 address to an instance |
| 更改私有IP地址 (Change Private IP Address) | Console > ECS > Instances > [Instance] > Network and Security Group > Manage Secondary Private IP Addresses | Instance is in Stopped state | Change the primary private IPv4 address of an instance |
| 安装VNC证书 (Install VNC Certificate) | Console > Apsara Uni-manager > VNC Settings > Install Certificate | Windows OS; browser access to console | Install trusted certificate for secure VNC connections |

## 操作步骤

### 创建安全组 (Create Security Group)

**Navigation**: Console > ECS > Security Groups > Create Security Group

**Prerequisites**:
- A virtual private cloud (VPC) is created

**Steps**:

1. Navigate to **Security Groups** in the left navigation panel
   - Element: **Security Groups** (menu) — left navigation panel

2. Click **Create Security Group** in the top-right corner
   - Element: **Create Security Group** (button) — top-right corner

3. Configure the required parameters in the form
   - Element: **Configure the parameters described in the following table** (link) — main content area

4. Click **Submit** to create the security group
   - Element: **Submit** (button) — bottom of the form
   - Notes: After creation, the security group appears on the Security Groups page.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Organization | dropdown | Yes | — | Select an organization. The security group and VPC must belong to the same organization. |
| Resource Set | dropdown | Yes | — | Select a resource set. The security group and VPC must belong to the same resource set. |
| Region | dropdown | Yes | — | Select a region. The security group and VPC must reside in the same region. |
| Zone | dropdown | Yes | — | Select a zone for the security group. |
| Sharing Scope | dropdown | Yes | Current Resource Set, Current Organization and Subordinate Organizations, Current Organization | Select the scope for sharing the security group. |
| VPC | dropdown | Yes | — | Select a VPC in which to create the security group. |
| Security Group Name | text_input | Yes | — | Enter a name (2–128 chars, starts with letter; allowed: letters, digits, . _ - : ,; cannot start with http:// or https://). |
| Description | text_input | No | — | Optional description (2–256 chars, same format rules as name). |

### 管理安全组规则 (Manage Security Group Rules)

**Navigation**: Console > ECS > Security Groups > Manage Rules

**Prerequisites**:
- A security group is created
- User has appropriate permissions

**Steps**:

1. Go to **Security Groups** in the left navigation panel
   - Element: **Security Groups** (menu) — left navigation panel

2. Find your security group and click **Manage Rules** in the Actions column
   - Element: **Manage Rules** (button) — Actions column

3. Select the **Inbound** or **Outbound** tab based on rule type
   - Element: **Inbound** (tab) — Rules page
   - Element: **Outbound** (tab) — Rules page

4. To add a rule: click **Add Rule** (not detailed here; covered in rule-specific guides)
5. To modify a rule: find the rule and click **Modify Properties**
   - Element: **Modify Properties** (button) — Actions column
   - Notes: A dialog appears to edit rule attributes.

6. To clone a rule: click **Clone** next to the rule
   - Element: **Clone** (button) — Actions column
   - Notes: Opens **Clone Rule** dialog to adjust and confirm.

7. To delete a rule: click **Delete** in the Actions column or select multiple and use bulk delete
   - Element: **Delete** (button) — Actions column or lower-left corner

8. To export rules: click **Export** in the upper-right corner
   - Element: **Export** (button) — upper-right corner
   - Notes: Downloads an Excel file of current rules.

9. To import rules: click **Import**, then upload a backup file
   - Element: **Import** (button) — Rules tab
   - Element: **Upload File** (button) — Import Security Group Rule dialog box

### 添加实例到安全组 (Add Instance to Security Group)

**Navigation**: Console > ECS > Security Groups > [Security Group Name] > Manage Instances

**Prerequisites**:
- ECS instance exists in the same region as the security group
- Security group already exists

**Steps**:

1. On the **Security Groups** page, find your target security group
2. Click the **More** icon in the Actions column
   - Element: **More** (icon) — top-right of Actions column

3. Select **Manage Instances** from the dropdown menu
   - Element: **Manage Instances** (menu) — dropdown menu

4. Click **Add Instance**
   - Element: **Add Instance** (button) — main content area

5. In the **Add Instance** dialog, select an instance from the list
6. Click **OK** to confirm
   - Element: **OK** (button) — dialog box
   - Notes: An instance can belong to up to five security groups. Rules apply immediately after assignment.

### 创建弹性网卡 (Create ENI)

**Navigation**: Console > ECS > Network Interfaces > Create ENI

**Prerequisites**:
- A VPC and vSwitch are created
- A security group exists in the VPC

**Steps**:

1. Navigate to **Network Interfaces** in the left panel or via ECS console
2. Click **Create ENI**
   - Element: **Create ENI** (button) — main content area

3. Fill in the configuration form
   - Element: **Configure the parameters described in the following table** (link) — main content area

4. Click **Submit**
   - Element: **Submit** (button) — main content area

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Organization | dropdown | Yes | — | The organization for the ENI. |
| Resource Set | dropdown | Yes | — | The resource set for the ENI. |
| Region | dropdown | Yes | — | Region where the ENI will be created. |
| Zone | dropdown | Yes | — | Zone (must match instance zone when bound). |
| VPC | dropdown | Yes | — | VPC for the ENI (must match target instance’s VPC). |
| VSwitch | dropdown | Yes | — | vSwitch to connect the ENI to. |
| Security Group | dropdown | Yes | — | Security group within the VPC. |
| ENI Name | text_input | Yes | — | Name (2–128 characters). |
| Description | text_input | No | — | Optional description for management. |
| Primary Private IP Address | text_input | No | — | Specify a primary IPv4 address (optional). |

### 分配IPv6地址 (Assign IPv6 Address)

**Navigation**: Console > ECS > Instances > [Instance] > Manage Secondary Private IP Addresses

**Prerequisites**:
- The VPC and vSwitch are associated with an IPv6 CIDR block
- The instance family supports IPv6

**Steps**:

1. On the **Instances** page, find your target instance
2. Click the **More** icon in the Actions column
   - Element: **More** (icon) — Actions column

3. Navigate to **Network and Security Group > Manage Secondary Private IP Addresses**
   - Element: **Network and Security Group** (menu) — Actions column

4. In the dialog, go to the **IPv6 Addresses** section
5. Click **Enable**
   - Element: **Enable** (button) — Manage Secondary Private IP Addresses dialog box
   - Notes: If IPv6 is not enabled on the vSwitch, you must enable it first on the vSwitch details page.

6. Click **OK** to confirm
   - Element: **OK** (button) — dialog box

### 安装VNC证书 (Install VNC Certificate)

**Navigation**: Console > Apsara Uni-manager > VNC Settings > Install Certificate

**Prerequisites**:
- Windows operating system
- Browser with certificate management (e.g., Chrome)
- Access to Apsara Uni-manager Management Console

**Steps**:

1. Log in to the **Apsara Uni-manager Management Console**
2. Open browser DevTools using **F12**
   - Element: **F12** (link) — browser window

3. Go to the **Security** tab and click **View certificate**
   - Element: **View certificate** (button) — Security tab in DevTools

4. In the certificate window, click **Install Certificate**
   - Element: **Install Certificate** (button) — certificate dialog box

5. In the Certificate Import Wizard, select **Trusted Root Certificate Authority**
   - Element: **Trusted Root Certificate Authority** (dropdown) — Certificate Import Wizard

6. Complete the installation wizard
   - Notes: This ensures the VNC proxy service is trusted by your system.

## 常见问题

Q: Where can I find the option to manage security group rules?
A: Navigate to Console > ECS > Security Groups, select a security group, and click "Manage Rules" in the Actions column. This opens the rule management interface with Inbound and Outbound tabs.

Q: Can I modify a security group's VPC after creation?
A: No. The VPC, region, and zone of a security group are immutable after creation. You must create a new security group in the desired VPC if changes are needed.

Q: What happens if I try to delete a security group that contains instances?
A: The console will prevent deletion. You must first remove all instances from the security group and ensure no other security group rules reference it before deletion is allowed.

Q: Why can't I assign an IPv6 address to my instance?
A: Ensure that both the VPC and vSwitch have IPv6 CIDR blocks enabled, and that your instance family supports IPv6 (e.g., ecs.g7, ecs.c7a). Some older instance types do not support IPv6.

Q: Do I need to restart my instance after changing its private IP address?
A: Yes. The instance must be in the Stopped state to change its private IP address. After the change, you can start it again. The new IP takes effect upon restart.