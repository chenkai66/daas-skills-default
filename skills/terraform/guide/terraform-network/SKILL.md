---
name: terraform-network
description: |
  This guide covers console operations for Terraform-based network security configurations in Alibaba Cloud, including managing RDS network settings, configuring firewall policies, creating VPC firewalls and address books, setting up CDN/DCDN domains, accelerating OSS content via CDN, creating SLB instances, provisioning VPCs, and deploying Anycast EIPs. It provides step-by-step navigation paths, UI element identification, form field specifications, and prerequisites for each operation.
  Trigger: CDN, DCDN, EIP, OSS, PrivateZone, SLB, VPC, acceleration, access control, add_cdn_domain, address book, anycast, cache, console, content delivery, dashboard, domain, edge, firewall, forwarding, network configuration, policy, priority, security, 控制台, 操作, 界面, 管理台, 页面
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [配置网络安全（VPC、防火墙、SLB）](../../intent/terraform-configure-security/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# Terraform 网络安全 (Network Security) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前置条件 | 说明 |
|------|-----------|---------|------|
| 管理数据库网络配置 (Manage Database Network Settings) | Console > RDS > Instances > Manage Network Configurations | RDS instance created and running; RAM user with AccessKey; Terraform environment ready | Apply for, modify, or release public endpoints and change vSwitch for RDS PostgreSQL |
| 更改防火墙策略优先级 (Change Firewall Policy Priority) | Cloud Firewall > Access Control > Internet Border | Internet access control policy configured; RAM user permissions; Terraform runtime | Adjust the priority of an existing internet firewall access control policy |
| 创建 VPC 防火墙 (Create VPC Firewall) | Console > Cloud Firewall > Firewall Settings > VPC Firewall | Alibaba Cloud account permissions; RAM user with AccessKey; Terraform ≥0.12.28 | Create a VPC firewall for traffic between VPCs or between VPC and CEN transit router |
| 创建地址簿 (Create Address Book) | Console > Cloud Firewall > Address Books | RAM user permissions; Terraform ≥0.12.28 | Create an IP, domain, port, or tag-based address book for Cloud Firewall |
| 配置 DCDN 域名 (Configure DCDN Domain) | Console > DCDN > Overview | DCDN service activated; RAM user with least privilege; Terraform runtime | Add and configure a DCDN accelerated domain with IP whitelist |
| 创建 SLB 实例 (Create SLB Instance) | Console > SLB > Instances > Create Instance | VPC and VSwitch created; Terraform installed | Create an SLB instance in a VPC and add listeners |
| 创建 Anycast EIP (Create Anycast EIP) | Console > API Tools > Terraform | Existing SLB or region selection; Terraform installed | Create and bind an Anycast Elastic IP using Terraform quick start |
| 添加 CDN 域名 (Add CDN Domain) | Console > CDN > Domain > Add Domain | CDN service activated; RAM user with least privilege; Terraform runtime | Add a CDN-accelerated domain and configure IP address whitelist |
| 加速 OSS 内容 (Accelerate OSS Content) | Console > CDN > Domain Names | OSS bucket with resources; valid domain; ICP license (if serving China) | Configure CDN to accelerate static content from an OSS bucket |

## 操作步骤

### 管理数据库网络配置 (Manage Database Network Settings)

**Navigation**: Console > RDS > Instances > Manage Network Configurations

**Prerequisites**:
- An RDS instance is created
- The RDS instance is in the Running state
- An Alibaba Cloud account has all permissions on resources within the account
- RAM user is created with AccessKey pair
- Terraform environment is prepared

**Steps**:

1. Create a working directory and a configuration file named **main.tf**
   - Element: **main.tf** (link) — location: working directory
   - Notes: Copy the provided Terraform code into this file.

2. Run the **terraform init** command
   - Element: **terraform init** (button) — location: terminal
   - Notes: Initializes the Terraform provider plugins.

3. Run the **terraform plan** command
   - Element: **terraform plan** (button) — location: terminal
   - Notes: Previews the changes to be applied.

4. Run the **terraform apply** command
   - Element: **terraform apply** (button) — location: terminal
   - Notes: Enter 'yes' when prompted to create or modify the public endpoint.

5. Run the **terraform show** command
   - Element: **terraform show** (button) — location: terminal
   - Notes: Verify the public endpoint or vSwitch configuration.

### 更改防火墙策略优先级 (Change Firewall Policy Priority)

**Navigation**: Cloud Firewall > Access Control > Internet Border

**Prerequisites**:
- A RAM user with appropriate permissions
- Terraform runtime environment set up
- Internet access control policy configured

**Steps**:

1. Log on to the **Cloud Firewall console**
   - Element: **Cloud Firewall console** (link) — location: top navigation panel

2. Navigate to the **Access Control** section
   - Element: **Access Control** (menu) — location: left navigation panel

3. Select the **Internet Border** page
   - Element: **Internet Border** (tab) — location: Access Control section

4. Search for the policy ID
   - Element: **Search** (text_input) — location: top-right corner
   - Notes: Enter the specific policy UUID to locate it.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| application_name | dropdown | Yes | ANY, HTTP, HTTPS, MQTT, Memcache, MongoDB, MySQL, RDP, Redis, SMTP, SMTPS, SSH, SSL, VNC | The application type supported by the access control policy. |
| acl_action | dropdown | Yes | accept, drop, log | The action that Cloud Firewall performs on the traffic. |
| description | text_input | Yes | — | The description of the access control policy. |
| destination_type | dropdown | Yes | net, group, domain, location | The type of the destination address in the access control policy. |
| destination | text_input | Yes | — | The destination address in the access control policy. |
| direction | dropdown | Yes | in, out | The traffic direction for the access control policy. |
| proto | dropdown | Yes | ANY, TCP, UDP, ICMP | The protocol type supported by the access control policy. |
| source | text_input | Yes | — | The source address in the access control policy. |
| source_type | dropdown | Yes | net, group, location | The type of the source address in the access control policy. |
| acl_uuid | text_input | Yes | — | The unique ID of the access control policy. |
| order | number_input | Yes | — | The priority of the access control policy. Priority values start from 1. A smaller value indicates a higher priority. |

### 创建 VPC 防火墙 (Create VPC Firewall)

**Navigation**: Console > Cloud Firewall > Firewall Settings > VPC Firewall

**Prerequisites**:
- An Alibaba Cloud account with appropriate permissions
- A RAM user with an AccessKey pair
- Terraform 0.12.28 or later installed
- Permissions on Cloud Firewall and related resources

**Steps**:

1. Log on to the **Cloud Firewall console**
   - Element: **Cloud Firewall console** (link) — location: Top navigation panel

2. Navigate to the **Firewall Settings** page
   - Element: **Firewall Settings** (tab) — location: Left navigation panel

3. Click the **VPC Firewall** tab
   - Element: **VPC Firewall** (tab) — location: Top navigation panel

4. Search for the VPC firewall by using the firewall ID
   - Element: **Firewall ID search field** (text_input) — location: Main content area
   - Notes: Enter the specific firewall ID to view or verify its details.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| vpc_firewall_name | text_input | Yes | — | The name of the VPC firewall. |
| status | dropdown | Yes | open, close | The status of the VPC firewall. |
| vpc_region | dropdown | Yes | cn-qingdao, other regions | The region ID of the VPC. |

### 创建地址簿 (Create Address Book)

**Navigation**: Console > Cloud Firewall > Address Books

**Prerequisites**:
- An Alibaba Cloud account with appropriate permissions
- A RAM user with the required permissions
- Terraform 0.12.28 or later installed

**Steps**:

1. Log on to the **Cloud Firewall console**
   - Element: **Cloud Firewall console** (link) — location: homepage

2. Navigate to the **Address Books** page
   - Element: **Prevention Configuration > Address Books** (menu) — location: left navigation panel

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| description | text_input | No | — | The description of the address book. |
| group_name | text_input | Yes | — | The name of the address book. |
| group_type | dropdown | Yes | ip, ipv6, domain, port, tag | The type of the address book. |
| address_list | text_input | Yes | — | The list of addresses in the address book. |

### 配置 DCDN 域名 (Configure DCDN Domain)

**Navigation**: Console > DCDN > Overview

**Prerequisites**:
- Activate the DCDN service
- Create a RAM user with least privilege
- Prepare a Terraform runtime environment

**Steps**:

1. Create a working directory and a configuration file named **main.tf**
   - Element: **main.tf** (link) — location: working directory
   - Notes: Add the provided Terraform code to the file.

2. Run the **terraform init** command to initialize the Terraform runtime environment
   - Element: **terraform init** (button) — location: terminal

3. Run the **terraform apply** command to add the accelerated domain name
   - Element: **yes** (text_input) — location: terminal prompt
   - Notes: Enter 'yes' at the prompt to approve the changes.

4. Configure an IP address whitelist for the accelerated domain name
   - Element: **alicloud_dcdn_domain_config** (panel) — location: main.tf file
   - Notes: Add the provided code block to configure the IP whitelist.

5. Run the **terraform apply** command again to apply the configuration
   - Element: **yes** (text_input) — location: terminal prompt

### 创建 SLB 实例 (Create SLB Instance)

**Navigation**: Console > SLB > Instances > Create Instance

**Prerequisites**:
- A VPC and VSwitch must be created
- Terraform installed and configured

**Steps**:

1. Create a VPC and a VSwitch
   - Element: **Create VPC** (button) — location: VPC management page
   - Notes: Ensure the VPC and VSwitch are created in the same region and zone.

2. Add a listener to the SLB instance
   - Element: **Add Listener** (button) — location: SLB instance details page
   - Notes: Configure the listener with the appropriate protocol and port settings.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| VPC Name | text_input | Yes | — | Name of the VPC to be created. |
| CIDR Block | text_input | Yes | — | CIDR block for the VPC. |
| Zone | dropdown | Yes | cn-hangzhou-b | Zone where the VPC and VSwitch will be created. |
| SLB Instance Name | text_input | Yes | — | Name of the SLB instance. |
| Load Balancer Spec | dropdown | Yes | slb.s3.small | Spec of the SLB instance. |
| Internet Charge Type | dropdown | Yes | PayByTraffic | Charge type for the SLB instance. |
| Address Type | dropdown | Yes | internet | Address type for the SLB instance. |
| Backend Port | text_input | Yes | — | Port on which the backend server listens. |
| Frontend Port | text_input | Yes | — | Port on which the SLB instance listens. |
| Protocol | dropdown | Yes | tcp | Protocol used by the listener. |
| Bandwidth | text_input | Yes | — | Bandwidth for the SLB instance. |

### 创建 Anycast EIP (Create Anycast EIP)

**Navigation**: Console > API Tools > Terraform

**Prerequisites**:
- Existing SLB instance or region selection
- Terraform installation

**Steps**:

1. Click **Run Now** to start the Terraform process
   - Element: **Run Now** (link) — location: Top of the page

2. Select an existing SLB instance or create a new one
   - Element: **Create SLB** (checkbox) — location: Configuration parameters section
   - Notes: If creating a new SLB, specify the region.

3. Click **Initiate** to start the process
   - Element: **Initiate** (button) — location: Bottom of the configuration form

4. Click **Test** to validate the configuration
   - Element: **Test** (button) — location: After initiating the process

5. Click **Preview and Execute** to apply the changes
   - Element: **Preview and Execute** (button) — location: After testing the configuration

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| alicloud_slb_load_balancer_id | text_input | Yes | — | The ID of the existing SLB instance. |
| create_slb | checkbox | Yes | true, false | Whether to create a new SLB instance. |
| region | dropdown | Yes | Singapore, Other regions | The region of the SLB instance. |

### 添加 CDN 域名 (Add CDN Domain)

**Navigation**: Console > CDN > Domain > Add Domain

**Prerequisites**:
- Activate the CDN service
- Create a RAM user with least privilege
- Prepare a Terraform runtime environment

**Steps**:

1. Create a working directory
   - Element: **Create directory** (button) — location: File system

2. Create a configuration file named **main.tf**
   - Element: **main.tf** (text_input) — location: Code editor

3. Run the **terraform init** command
   - Element: **terraform init** (text_input) — location: Terminal

4. Run the **terraform apply** command
   - Element: **terraform apply** (text_input) — location: Terminal

5. Configure an IP address whitelist
   - Element: **Add IP whitelist** (button) — location: CDN console
   - Notes: Log on to the CDN console and check the IP Blacklist/Whitelist configuration.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| domain_name | text_input | Yes | — | The name of the CDN-accelerated domain. |
| cdn_type | dropdown | Yes | download, web | The type of CDN acceleration. |
| scope | dropdown | Yes | domestic, overseas | The scope of the CDN acceleration. |
| sources.content | text_input | Yes | — | The source URL for the CDN domain. |
| sources.type | dropdown | Yes | oss, ip | The type of source for the CDN domain. |
| function_name | dropdown | Yes | ip_allow_list_set | The function to configure for the CDN domain. |
| function_args.arg_value | text_input | Yes | — | The IP address to add to the whitelist. |

### 加速 OSS 内容 (Accelerate OSS Content)

**Navigation**: Console > CDN > Domain Names

**Prerequisites**:
- Alibaba Cloud account with identity verification
- OSS activated and resources uploaded
- Valid domain name
- ICP license for Chinese mainland traffic

**Steps**:

1. Log on to the **CDN console**
   - Element: **Log on to the CDN console** (link) — location: top navigation panel

2. Navigate to the **Domain Names** page
   - Element: **Domain Names** (menu) — location: left navigation panel

3. Click **Add Domain Name**
   - Element: **Add Domain Name** (button) — location: top-right corner

4. Configure basic information for the domain
   - Element: **Basic Information** (tab) — location: main content area

5. Add origin server information
   - Element: **Add Origin Server** (button) — location: origin server section

6. Configure cache expiration rules
   - Element: **Cache Expiration** (tab) — location: main content area

7. Configure Ignore Parameters
   - Element: **Ignore Parameters** (checkbox) — location: cache settings section

8. Enable Range Origin Fetch
   - Element: **Range Origin Fetch** (checkbox) — location: origin fetch settings

9. Configure DNS resolution
   - Element: **Settings** (button) — location: domain details section

10. Create CNAME record
    - Element: **Add Record** (button) — location: DNS console

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Domain Name | text_input | Yes | — | The domain name for providing your content to the Internet |
| Region | dropdown | Yes | China, International | The region closest to your primary user base |
| Resource Type | dropdown | Yes | Images and Small Files, Large Files, Dynamic Content | Your resource type |
| Origin Info | dropdown | Yes | OSS Domain | Origin server information |
| Domain Name | dropdown | Yes | Public endpoint of the target OSS Bucket | Select the public endpoint of the target OSS Bucket |

## 常见问题

Q: Where can I find the Cloud Firewall console to manage VPC firewalls or address books?
A: Navigate to https://yundun.console.aliyun.com/?p=cfwnext. From there, use the left navigation panel to access Firewall Settings or Prevention Configuration > Address Books.

Q: What happens if I leave the description field empty when creating an address book?
A: The description field is optional. Leaving it empty will not prevent the address book from being created, but it may make future identification harder.

Q: Can I modify the priority of a firewall policy after it has been created?
A: Yes, you can change the priority (order) of an internet firewall access control policy through the Cloud Firewall console under Access Control > Internet Border by updating the order field.

Q: Do I need an ICP license to accelerate OSS content via CDN for users in mainland China?
A: Yes, if your CDN domain serves content to users in mainland China, you must have a valid ICP filing (license) for the domain.

Q: What permissions does a RAM user need to perform these Terraform-based console operations?
A: The RAM user must have permissions corresponding to the services involved (e.g., AliyunRDSFullAccess, AliyunCdnFullAccess, AliyunYundunCfwFullAccess, AliyunVPCFullAccess) and an AccessKey pair for Terraform authentication.