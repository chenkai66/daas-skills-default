---
name: terraform-security
description: |
  This guide covers step-by-step console operations for Terraform-based security tasks in Alibaba Cloud, including limiting IP access via RAM policies, purchasing and enabling KMS instances, creating KMS keys and secrets, setting up Application Access Points (AAP), and viewing cloud product security status in Security Center. It is intended for users performing GUI-based configuration through the web console or browser automation tools like Playwright.
  Trigger: 控制台,console,操作,security,安全,view,查看,enable,启用,purchase,购买,create,创建,limit,限制,access control,访问控制,IP address,IP地址,KMS,key,密钥,secret,AAP,audit,monitoring,监控,risk,风险,compliance,合规,security center,安全中心,security posture,安全态势,cloud product,云产品,status,状态
---

# Terraform 安全 (Security) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 基于 IP 地址限制访问 (Limit IP Access) | Permissions > Policies > Create Policy | RAM user with administrative rights | Create a custom RAM policy to restrict resource access by IP address |
| 购买并启用 KMS 实例 (Purchase and Enable KMS Instance) | Key Management Service > Instances > Create Instance | RAM user with permissions, AccessKey, Terraform environment, Aliyun provider ≥1.245.0 | Deploy a software KMS instance using Terraform via console-verified workflow |
| 创建 KMS 密钥 (Create KMS Key) | Console > Key Management Service > Keys > Create Key | KMS instance created, RAM user with AliyunKMSFullAccess | Provision a cryptographic key in KMS using Terraform |
| 创建 AAP (Create AAP) | KMS > Application Access Points > Create AAP | KMS instance ready, RAM user with full KMS permissions, Terraform environment | Set up an Application Access Point for secure client authentication |
| 创建密钥 (Create Secret) | Key Management Service > Secrets > Create Secret | KMS instance and key created, RAM user with permissions | Store sensitive data as a managed secret in KMS |
| 查看云产品安全状态 (View cloud product security status) | 态势感知 > 资产中心 | Access to Security Center console, appropriate role permissions | Inspect security posture and risk status of deployed cloud products |

## 操作步骤

### 基于 IP 地址限制访问 (Limit IP Access)

**Navigation**: RAM Console > Permissions > Policies > Create Policy

**Prerequisites**:
- RAM user with administrative rights
- Access to Alibaba Cloud resources

**Steps**:

1. Log on to the **RAM console**
   - Element: **RAM console** (link) — top navigation pane
   - Notes: Ensure you have administrative rights to create policies.

2. Navigate to the Policies section under Permissions
   - Element: **Permissions** (menu) — left-side navigation pane
   - Notes: Select 'Policies' from the expanded menu.

3. Click **Create Policy** to start defining a custom access policy
   - Element: **Create Policy** (button) — top-right corner
   - Notes: Choose either Visual editor or JSON tab to define the policy document.

4. After saving the policy, attach it to a target RAM user
   - Element: **Users** (menu) — left-side navigation pane
   - Notes: Locate the user, go to the Permissions tab, and attach the newly created policy.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Policy Name | text_input | Yes | — | Enter a name for the custom policy. |
| Policy Document | textarea | Yes | — | Paste the JSON policy document that includes IP-based condition blocks (e.g., `acs:SourceIp`). |

### 购买并启用 KMS 实例 (Purchase and Enable KMS Instance)

**Navigation**: Security Console > Key Management Service > Instances > Create Instance

**Prerequisites**:
- RAM user with appropriate permissions
- AccessKey for the RAM user
- Terraform runtime environment
- Aliyun/Alicloud provider version 1.245.0 or later

**Steps**:

1. Create a working directory and a Terraform configuration file named **main.tf**
   - Element: **main.tf** (link) — working directory
   - Notes: This file defines the KMS instance, VPC, and vSwitch resources.

2. Initialize the Terraform environment
   - Element: **terraform init** (button) — terminal
   - Notes: Downloads the required provider plugins.

3. Preview the execution plan
   - Element: **terraform plan** (button) — terminal
   - Notes: Verifies the resources to be created.

4. Apply the configuration to create the KMS instance
   - Element: **terraform apply** (button) — terminal
   - Notes: Confirms and deploys the infrastructure.

5. Verify the result
   - Element: **terraform show** (button) — terminal
   - Notes: Alternatively, log into the KMS console to confirm the instance appears under Instances.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| region | text_input | Yes | — | The region where the KMS instance will be created (e.g., cn-shanghai). |
| instance_name | text_input | Yes | — | The name of the KMS instance (e.g., tf-kms-vpc-172-16). |
| instance_type | text_input | Yes | — | The instance type (e.g., ecs.e-c1m2.large). |
| vpc_name | text_input | Yes | — | Name of the associated VPC. |
| cidr_block (VPC) | text_input | Yes | — | CIDR block for the VPC (e.g., 172.16.0.0/12). |
| vswitch_name | text_input | Yes | — | Name of the vSwitch. |
| cidr_block (vSwitch) | text_input | Yes | — | CIDR block for the vSwitch (e.g., 172.16.0.0/21). |
| product_version | text_input | Yes | — | KMS product version (e.g., 3). |
| vpc_num | text_input | Yes | — | Number of VPCs associated (e.g., 1). |
| key_num | text_input | Yes | — | Maximum number of keys (e.g., 1000). |
| secret_num | text_input | Yes | — | Maximum number of secrets (e.g., 100). |
| spec | text_input | Yes | — | Instance specification (e.g., 1000). |

### 创建 KMS 密钥 (Create KMS Key)

**Navigation**: Security Console > Key Management Service > Keys > Create Key

**Prerequisites**:
- An Alibaba Cloud account with full permissions or a RAM user with the AliyunKMSFullAccess policy attached
- A Terraform environment set up (online, Cloud Shell, or local installation)
- A KMS instance created

**Steps**:

1. Create a **main.tf** configuration file in your working directory
   - Element: **main.tf** (link) — working directory
   - Notes: Define the KMS key resource with required parameters like instance_id and key_spec.

2. Initialize the Terraform environment
   - Element: **terraform init** (button) — terminal
   - Notes: Ensures the Alicloud provider is ready.

3. Generate and review the execution plan
   - Element: **terraform plan** (button) — terminal
   - Notes: Shows the key that will be created.

4. Apply the configuration
   - Element: **terraform apply** (button) — terminal
   - Notes: Creates the KMS key; wait for confirmation message.

### 创建 AAP (Create AAP)

**Navigation**: Security Console > KMS > Application Access Points > Create AAP

**Prerequisites**:
- An Alibaba Cloud account with full permissions on all resources
- RAM user with AccessKey pair
- AliyunKMSFullAccess policy attached to the RAM user
- Terraform environment prepared (Terraform Explorer, Cloud Shell, or local installation)

**Steps**:

1. Log on to the KMS console
   - Element: **KMS** (link) — top navigation panel

2. Navigate to Application Access Points
   - Element: **Application Access Points** (menu) — left navigation panel

3. Click **Create AAP**
   - Element: **Create AAP** (button) — main content area

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| application_access_point_name | text_input | Yes | — | The name of the AAP |
| policies | dropdown | Yes | sample_policy | The list of associated policies |
| description | text_input | No | — | The description of the AAP |
| aap_name | text_input | Yes | — | The name of the specified AAP |
| password | text_input | Yes | — | The password of the client key |
| not_before | date_picker | Yes | — | The start time of the validity period for the client key |
| not_after | date_picker | Yes | — | The end time of the validity period for the client key |
| private_key_data_file | text_input | Yes | — | The path of the local file that stores the client key |

### 创建密钥 (Create Secret)

**Navigation**: Security Console > Key Management Service > Secrets > Create Secret

**Prerequisites**:
- An Alibaba Cloud account with appropriate permissions
- A KMS instance and key created
- A RAM user with necessary permissions
- Terraform environment set up

**Steps**:

1. Navigate to the **Key Management Service** console
   - Element: **Key Management Service** (link) — main navigation panel

2. Open the Secrets section
   - Element: **Secrets** (menu) — left navigation panel

3. Click **Create Secret**
   - Element: **Create Secret** (button) — top-right corner

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| secret_name | text_input | Yes | — | The name of the secret to be created |
| secret_type | dropdown | Yes | Generic, RAMCredentials, Rds, ECS | The type of secret to be created |
| description | text_input | No | — | A description for the secret |
| encryption_key_id | text_input | Yes | — | The ID of the KMS key used to encrypt the secret |
| secret_data | textarea | Yes | — | The data to be stored as the secret |

### 查看云产品安全状态 (View cloud product security status)

**Navigation**: Security Center > 态势感知 > 资产中心

**Prerequisites**:
- Need access to the cloud security console
- Appropriate role permissions assigned

**Steps**:

1. Enter the Asset Center
   - Element: **态势感知** (menu) — left navigation bar

2. Switch to the Cloud Products view
   - Element: **云产品** (tab) — top of the page

3. Filter to show only at-risk products
   - Element: **存在风险的云产品** (link) — in the "All Cloud Products" section

4. View detailed information for a specific product
   - Element: **查看** (link) — in the Actions column of the table row
   - Notes: Opens a detail panel with risk findings.

5. Filter by asset type (e.g., SLB, NAT Gateway)
   - Element: **负载均衡** (link) — under Asset Type section

6. Apply tag-based filtering
   - Element: **标签** (menu) — in the filter panel

7. Use multi-condition search
   - Element: **所有云产品** (dropdown) — in the search bar

8. Save frequently used filters
   - Element: **保存** (button) — right side of the search bar
   - Notes: Saved filters appear in the quick-access list for future use.

## 常见问题

Q: Where can I find the KMS console to manage keys and secrets?
A: Navigate to https://yundun.console.aliyun.com/ and select "Key Management Service" from the service list.

Q: Can I modify the IP restrictions in a RAM policy after it's created?
A: Yes, you can edit the policy document in the RAM console under Permissions > Policies, then update the JSON or visual conditions.

Q: What permissions are required to create a KMS instance via Terraform?
A: The RAM user must have permissions equivalent to AliyunKMSFullAccess and also permissions to create VPC and vSwitch resources if they are included in the Terraform config.

Q: Is it possible to view security risks for specific cloud products like SLB or NAT Gateway?
A: Yes, in the Security Center Asset Center, use the "Asset Type" filter to select "负载均衡" (SLB) or "NAT网关" to narrow the view.

Q: Do I need to manually enable a KMS instance after Terraform creates it?
A: No, the `terraform apply` command fully provisions and enables the KMS instance; no additional console activation is needed.