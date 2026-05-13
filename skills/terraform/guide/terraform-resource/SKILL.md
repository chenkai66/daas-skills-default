---
name: terraform-resource
description: |
  This guide covers console operations for Terraform-based resource management across Alibaba Cloud services including ECS, RDS, OSS, NAS, HBase, Hologres, Tablestore, Elasticsearch, EDAS, Auto Scaling, and more. It provides step-by-step instructions for creating, configuring, securing, and managing cloud resources through the web console using Infrastructure-as-Code principles with Terraform. Operations include creating applications, managing resource directory members, deploying node pools with auto scaling, configuring RDS security and accounts, restoring instances, upgrading versions, managing tags, disabling failover, building Hadoop/FTP/WordPress/LAMP/LNMP environments, deploying RabbitMQ/SVN/Node.js, configuring multiple websites, and managing access via resource groups.
  Trigger: 控制台,console,操作,界面,管理台,页面,BT-Panel,CloudOps,Django,ECS,EDAS,Elasticsearch,FTP,GitLab,HBase,Hologres,LAMP,LNMP,NAS,Node.js,OSS,RDS,RabbitMQ,SVN,Simple Application Server,Tablestore,Tomcat,WordPress,application,auto scaling,bucket,capacity,cluster,dashboard,database,delete,deployment,elastic,file system,instance,member,network attached storage,object storage,orchestration,resource directory,scale in,scale out,scaling,scaling configuration,scaling group,scaling rule,spot instance,storage,web server
---

# Terraform 资源管理 (Resource Management) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 创建应用 (Create Application) | Application Management | Use a RAM user with least privilege, Prepare a Terraform runtime environment | Orchestrate CloudOps Orchestration Service to create an OOS application |
| 创建/删除资源目录成员 (Create/Delete Resource Directory Member) | Resource Directory > Directory Management | Use a RAM user with appropriate permissions, Enable member deletion feature | Create or delete a member in a resource directory using Terraform |
| 创建带自动伸缩的节点池 (Create Node Pool with Auto Scaling) | Clusters > Nodes > Node Pools | Auto Scaling activated, OOS permissions granted, Terraform environment set up | Add an auto-scaling node pool to an ACK cluster |
| 配置 RDS 安全 (Configure RDS Security) | Console > RDS > Instances > [Instance Name] > Security | RDS PostgreSQL instance in Running state, RAM user with AccessKey, Terraform environment | Configure security groups, IP whitelists, SSL encryption, and enhanced whitelist mode |
| 管理 RDS 账户 (Manage RDS Account) | Console > RDS > Instances > Create Instance | RDS instance created and running, RAM permissions configured, Terraform environment | Create, modify, query, and delete accounts for an RDS PostgreSQL instance |
| 创建 ECS 抢占式实例 (Create Spot Instance) | Console > ECS > Instances > Create Instance | RAM user with minimal permissions, ECS permissions granted, AccessKey configured | Create an ECS spot instance with configurable bidding and interruption settings |
| 批量创建 ECS 实例 (Create Multiple ECS Instances) | Console > ECS > Instances > Create Instance | Alibaba Cloud account and AccessKey pair, Terraform installed | Use a Terraform module to create multiple ECS instances simultaneously |
| 部署 WordPress (Deploy WordPress) | Console > ECS > Instances > Create Instance | Public network access enabled, Security Group configured for ports 22 and 80 | Manually build a WordPress site on Linux by deploying an LNMP stack |
| 创建 EDAS ECS 集群 (Create EDAS ECS Cluster) | Console > ECS > Instances > Create Instance | EDAS, CLB, and ECS services activated, RAM user with minimum permissions | Create an EDAS ECS cluster and deploy a Java application with CLB binding |
| 创建 Elasticsearch 集群 (Create Elasticsearch Cluster) | Console > Elasticsearch > Clusters > Create Cluster | RAM user with minimum permissions, Terraform runtime environment | Create an Alibaba Cloud Elasticsearch cluster with VPC and security group |
| 管理 ECS 实例访问权限 (Manage ECS Instance Access) | RAM > Users > Create RAM User | Account administrator, ECS instance created, Resource group created | Control RAM user access to specific ECS instances using resource groups |

## 操作步骤

### 创建应用 (Create Application)

**Navigation**: Application Management

**Prerequisites**:
- Use a RAM user with least privilege
- Prepare a Terraform runtime environment

**Steps**:

1. Create a working directory and configure the **main.tf** file
   - Element: **main.tf** (text_input) — working directory
   - Notes: Copy the provided code into the main.tf file.

2. Run the **terraform init** command
   - Element: **terraform init** (text_input) — terminal
   - Notes: Initialize the Terraform runtime environment.

3. Run the **terraform apply** command
   - Element: **yes** (text_input) — terminal
   - Notes: Confirm the action by entering 'yes' and pressing Enter.

4. Verify the result by running **terraform show** or checking the console
   - Element: **Application Management** (tab) — CloudOps Orchestration Service console
   - Notes: View the created application in the console.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| region | dropdown | Yes | cn-hangzhou, other regions | Select the region for the OOS application. |
| name | text | Yes | — | Enter the name for the OOS application. |

### 创建/删除资源目录成员 (Create/Delete Resource Directory Member)

**Navigation**: Resource Directory > Directory Management

**Prerequisites**:
- Use a RAM user with appropriate permissions
- Enable member deletion feature for the resource directory
- Only delete members created in the resource directory

**Steps**:

1. Create a working directory and file
   - Element: **main.tf** (text_input) — file system
   - Notes: Create a file named main.tf in the working directory

2. Run **terraform init** command
   - Element: **terraform init** (button) — terminal
   - Notes: Initialize the Terraform runtime environment

3. Run **terraform apply** command
   - Element: **terraform apply** (button) — terminal
   - Notes: Execute the code to create a member

4. Verify the result in the console
   - Element: **Resource Directory** (menu) — left navigation pane
   - Notes: View the created member in the Resource Organization View or Member List View

5. Run **terraform destroy** command
   - Element: **terraform destroy** (button) — terminal
   - Notes: Delete the member from the resource directory

### 创建带自动伸缩的节点池 (Create Node Pool with Auto Scaling)

**Navigation**: Clusters > Nodes > Node Pools

**Prerequisites**:
- Auto Scaling activated and the default Auto Scaling role assigned to your account
- CloudOps Orchestration Service (OOS) permissions granted by creating the AliyunOOSLifecycleHook4CSRole role
- A Terraform runtime environment set up

**Steps**:

1. Log on to the **ACK console**
   - Element: **ACK console** (link) — Top navigation bar
   - Notes: 

2. Click the name of the target cluster
   - Element: **Clusters** (menu) — Left navigation pane
   - Notes: 

3. Choose **Nodes > Node Pools**
   - Element: **Nodes** (menu) — Left navigation pane
   - Notes: 

4. Click **Create Node Pool**
   - Element: **Create Node Pool** (button) — Top-right corner
   - Notes: 

5. Click **Console-to-Code**
   - Element: **Console-to-Code** (button) — Bottom-left corner
   - Notes: 

6. Click the **Terraform** tab
   - Element: **Terraform** (tab) — Code block section
   - Notes: 

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| cluster_id | text_input | Yes | — | The ID of your ACK cluster |
| name | text_input | Yes | — | Name of the node pool |
| vswitch_ids | text_input | Yes | — | A vSwitch ID in the same VPC as your cluster |
| instance_types | text_input | Yes | — | ECS instance types for worker nodes |
| password | text_input | Yes | — | SSH login password for worker nodes |
| min_size | number | Yes | — | Minimum number of nodes the pool maintains |
| max_size | number | Yes | — | Maximum number of nodes the pool can scale to |

### 配置 RDS 安全 (Configure RDS Security)

**Navigation**: Console > RDS > Instances > [Instance Name] > Security

**Prerequisites**:
- An ApsaraDB RDS for PostgreSQL instance in the Running state
- A RAM user with an AccessKey pair
- RAM permissions based on the principle of least privilege
- A Terraform environment (Terraform Explorer, Cloud Shell, or local installation)

**Steps**:

1. Create a working directory and a file named **main.tf**
   - Element: **main.tf** (link) — File system
   - Notes: This configuration creates a VPC, a vSwitch, a security group, and an RDS instance.

2. Run **terraform init** to initialize the working directory
   - Element: **terraform init** (button) — Terminal
   - Notes: This command initializes the backend and downloads the necessary provider plugins.

3. Run **terraform plan** to preview the changes
   - Element: **terraform plan** (button) — Terminal
   - Notes: This command shows the infrastructure changes that will be made.

4. Run **terraform apply** to apply the configuration
   - Element: **terraform apply** (button) — Terminal
   - Notes: This command creates the resources defined in the configuration.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| region | dropdown | Yes | cn-shenzhen, other regions | The region where the RDS instance will be created. |
| zone_id | dropdown | Yes | cn-shenzhen-c, other zone IDs | The availability zone within the selected region. |
| instance_type | dropdown | Yes | pg.n2.2c.2m, other instance types | The type of RDS instance to create. |
| engine | dropdown | Yes | PostgreSQL | The database engine to use for the RDS instance. |
| engine_version | dropdown | Yes | 13.0 | The version of the PostgreSQL engine to use. |
| instance_storage | text | Yes | — | The storage capacity of the RDS instance in GB. |
| instance_charge_type | dropdown | Yes | Postpaid | The billing method for the RDS instance. |
| vswitch_id | dropdown | Yes | alicloud_vswitch.main.id | The ID of the vSwitch to associate with the RDS instance. |
| security_group_ids | text | No | — | The security group IDs to associate with the RDS instance. |
| security_ips | text | No | — | The IP addresses or CIDR blocks allowed to connect to the RDS instance. |
| ssl_action | dropdown | No | Open | Whether to enable SSL encryption for the RDS instance. |
| security_ip_mode | dropdown | No | safety | The mode of the IP address whitelist for the RDS instance. |

### 管理 RDS 账户 (Manage RDS Account)

**Navigation**: Console > RDS > Instances > Create Instance

**Prerequisites**:
- An RDS instance is created
- When an instance is running, you can view it in the following two ways: Check the value of the status parameter or log on to the ApsaraDB RDS console
- An Alibaba Cloud account has all permissions on resources within the account
- You must use RAM to manage access permissions on cloud resources in an efficient manner
- Prepare the Terraform environment

**Steps**:

1. Create a working directory and a configuration file named **main.tf**
   - Element: **main.tf** (link) — working directory
   - Notes: Copy the provided code to the main.tf configuration file.

2. Run the **terraform init** command to initialize the runtime environment for Terraform
   - Element: **terraform init** (button) — terminal
   - Notes: If the following information is returned, Terraform is initialized.

3. Run the **terraform plan** command to create an execution plan and preview the changes
   - Element: **terraform plan** (button) — terminal
   - Notes: 

4. Run the **terraform apply** command to create the resources
   - Element: **terraform apply** (button) — terminal
   - Notes: During the execution, enter yes as prompted and press the Enter key.

5. Validate the result by running the **terraform show** command
   - Element: **terraform show** (button) — terminal
   - Notes: This command shows the details of the created resources.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| region | text | Yes | — | The region where the resources will be created. |
| zone_id | text | Yes | — | The zone ID for the resources. |
| instance_type | text | Yes | — | The type of the RDS instance. |
| vpc_name | text | Yes | — | The name of the VPC. |
| cidr_block | text | Yes | — | The CIDR block for the VPC. |
| vswitch_id | text | Yes | — | The ID of the vSwitch. |
| engine | text | Yes | — | The database engine. |
| engine_version | text | Yes | — | The version of the database engine. |
| instance_storage | text | Yes | — | The storage capacity of the instance. |
| instance_charge_type | text | Yes | — | The charge type of the instance. |
| account_name | text | Yes | — | The name of the account. |
| account_password | text | Yes | — | The password for the account. |

### 创建 ECS 抢占式实例 (Create Spot Instance)

**Navigation**: Console > ECS > Instances > Create Instance

**Prerequisites**:
- AccessKey created for a RAM user with minimal permissions
- RAM user granted ECS permissions
- Environment variables configured for AccessKey
- ECS SDK installed

**Steps**:

1. Go to the instance creation page
   - Element: **Custom Launch** (tab) — top of the page
   - Notes: 

2. Configure ECS resources
   - Element: **Billing method** (dropdown) — right side of the page
   - Notes: Select 'Spot Instance' as the billing method.

3. Set instance usage duration
   - Element: **Instance usage duration** (dropdown) — right side of the page
   - Notes: Choose between 'Set 1-hour usage' and 'No fixed usage duration'.

4. Set maximum hourly price per instance
   - Element: **Maximum hourly price per instance** (dropdown) — right side of the page
   - Notes: Choose between 'Use automatic bidding' and 'Set a maximum price'.

5. Set instance interruption mode
   - Element: **Instance interruption mode** (dropdown) — right side of the page
   - Notes: Choose between 'Release immediately' and 'Economical mode'.

6. Click **Confirm Order**
   - Element: **Confirm Order** (button) — right side of the page
   - Notes: 

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Billing method | dropdown | Yes | Pay-as-you-go, Spot Instance | Select the billing method for the instance. |
| Instance usage duration | dropdown | Yes | Set 1-hour usage, No fixed usage duration | Set the usage duration for the spot instance. |
| Maximum hourly price per instance | dropdown | Yes | Use automatic bidding, Set a maximum price | Set the maximum hourly price for the spot instance. |
| Instance interruption mode | dropdown | Yes | Release immediately, Economical mode | Set the interruption mode for the spot instance. |

### 批量创建 ECS 实例 (Create Multiple ECS Instances)

**Navigation**: Console > ECS > Instances > Create Instance

**Prerequisites**:
- An Alibaba Cloud account and an AccessKey pair are created
- Terraform is installed and configured

**Steps**:

1. Create a virtual private cloud (VPC) and a vSwitch
   - Element: **Create the terraform.tf file** (link) — current working directory
   - Notes: Enter the provided content into the terraform.tf file.

2. Run the **terraform apply** command
   - Element: **terraform apply** (button) — terminal
   - Notes: Execute this command to create the VPC and vSwitch.

3. Run the **terraform show** command
   - Element: **terraform show** (button) — terminal
   - Notes: Use this command to view the created VPC and vSwitch.

4. Create a security group for the VPC and add a security group rule
   - Element: **Add content to terraform.tf** (link) — terraform.tf
   - Notes: Insert the provided code snippet into the terraform.tf file.

5. Run the **terraform apply** command
   - Element: **terraform apply** (button) — terminal
   - Notes: Execute this command to create the security group and security group rule.

6. Run the **terraform show** command
   - Element: **terraform show** (button) — terminal
   - Notes: Use this command to view the created security group and security group rule.

7. Use a module to create multiple ECS instances
   - Element: **Add content to terraform.tf** (link) — terraform.tf
   - Notes: Insert the provided code snippet into the terraform.tf file.

8. Run the **terraform apply** command
   - Element: **terraform apply** (button) — terminal
   - Notes: Execute this command to create the ECS instances.

9. Run the **terraform show** command
   - Element: **terraform show** (button) — terminal
   - Notes: Use this command to view the created ECS instances.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| vpc_name | text | Yes | — | Name of the VPC |
| cidr_block | text | Yes | — | CIDR block for the VPC |
| security_group_name | text | Yes | — | Name of the security group |
| image_ids | dropdown | Yes | data.alicloud_images.default.images[0].id | Image ID for the ECS instances |
| instance_type | dropdown | Yes | data.alicloud_instance_types.default.instance_types[0].id | Instance type for the ECS instances |
| internet_max_bandwidth_out | number | Yes | — | Maximum public bandwidth for the ECS instances |
| associate_public_ip_address | toggle | Yes | true | Whether to assign a public IP address to the ECS instances |
| instance_name | text | Yes | — | Name prefix for the ECS instances |
| host_name | text | Yes | — | Host name for the ECS instances |
| internet_charge_type | dropdown | Yes | PayByTraffic | Billing method for public bandwidth |
| password | text | Yes | — | Password for the ECS instances |
| system_disk_category | dropdown | Yes | cloud_ssd | System disk category for the ECS instances |

### 部署 WordPress (Deploy WordPress)

**Navigation**: Console > ECS > Instances > Create Instance

**Prerequisites**:
- Public network access enabled
- Security Group configured for ports 22 and 80

**Steps**:

1. Enable public network access
   - Element: **Static public IP address or EIP** (checkbox) — Instance details page
   - Notes: Assign a static public IP address or associate an Elastic IP Address (EIP) with the instance.

2. Configure Security Group
   - Element: **Security Group settings** (dropdown) — Instance details page
   - Notes: Allow inbound traffic on TCP ports 22 and 80.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Database Name | text | Yes | — | The name of the database for WordPress. |
| Database User | text | Yes | — | The username for the database. |
| Database Password | password | Yes | — | The password for the database user. |

### 创建 EDAS ECS 集群 (Create EDAS ECS Cluster)

**Navigation**: Console > ECS > Instances > Create Instance

**Prerequisites**:
- Activated the following services: Enterprise Distributed Application Service (EDAS), Classic Load Balancer (CLB), Elastic Compute Service (ECS)
- A RAM user with the minimum required permissions
- A Terraform runtime environment

**Steps**:

1. Create a working directory and add a file named **main.tf**
   - Element: **main.tf** (link) — working directory
   - Notes: Add the provided configuration to the main.tf file.

2. Initialize the Terraform working directory
   - Element: **terraform init** (button) — terminal
   - Notes: Run the terraform init command to initialize the working directory.

3. Validate the configuration
   - Element: **terraform validate** (button) — terminal
   - Notes: Run the terraform validate command to check for syntax errors.

4. Preview the execution plan
   - Element: **terraform plan** (button) — terminal
   - Notes: Run the terraform plan command to preview what Terraform will create.

5. Apply the configuration
   - Element: **terraform apply** (button) — terminal
   - Notes: Run the terraform apply command and type 'yes' when prompted.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| region | dropdown | Yes | cn-shanghai, other regions | The region where all resources are created |
| instance_type | dropdown | Yes | ecs.e-c1m1.large, other instance types | The ECS instance specification |
| vpc_cidr_block | text_input | Yes | — | The IP address range for the VPC |
| vsw_cidr_block | text_input | Yes | — | The IP address range for the vSwitch |
| system_disk_category | dropdown | Yes | cloud_essd, other disk categories | The disk type for the system disk |

### 创建 Elasticsearch 集群 (Create Elasticsearch Cluster)

**Navigation**: Console > Elasticsearch > Clusters > Create Cluster

**Prerequisites**:
- A RAM user with minimum permissions
- A Terraform runtime environment

**Steps**:

1. Create a working directory and a configuration file named **main.tf**
   - Element: **main.tf** (link) — working directory
   - Notes: 

2. Copy the Terraform configuration code into the **main.tf** file
   - Element: **code editor** (text_input) — main.tf file
   - Notes: Ensure not to hardcode AccessKey credentials in the .tf file

3. Run the **terraform init** command
   - Element: **terminal** (text_input) — working directory
   - Notes: Initialize the Terraform runtime environment

4. Run the **terraform apply** command
   - Element: **terminal** (text_input) — working directory
   - Notes: Confirm with 'yes' when prompted

5. Verify the created resources using **terraform show** command
   - Element: **terminal** (text_input) — working directory
   - Notes: 

6. Log on to the **Elasticsearch console**
   - Element: **Elasticsearch console** (link) — web browser
   - Notes: View the created cluster

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| region | dropdown | Yes | cn-qingdao, other regions | The region where the Elasticsearch cluster will be created |
| vpc_cidr_block | text | Yes | — | The CIDR block for the virtual private cloud (VPC) |
| vsw_cidr_block | text | Yes | — | The CIDR block for the vSwitch |
| node_spec | text | Yes | — | The instance type for data nodes, master nodes, and Kibana nodes |
| description | text | Yes | — | A description for the Elasticsearch cluster |
| instance_charge_type | dropdown | Yes | PostPaid | The billing method for the Elasticsearch cluster |
| data_node_amount | number | Yes | — | The number of data nodes in the cluster |
| data_node_spec | text | Yes | — | The instance type for data nodes |
| data_node_disk_size | number | Yes | — | The disk size for each data node in GB |
| data_node_disk_type | dropdown | Yes | cloud_ssd | The disk type for data nodes |
| vswitch_id | text | Yes | — | The ID of the vSwitch where the cluster will be deployed |
| password | text | Yes | — | The access password for the cluster |
| version | text | Yes | 6.7_with_X-Pack | The Elasticsearch version with X-Pack enabled |
| master_node_spec | text | Yes | — | The instance type for dedicated master nodes |
| zone_count | number | Yes | — | The number of zones for cluster deployment |
| master_node_disk_type | dropdown | Yes | cloud_ssd | The disk type for master nodes |
| kibana_node_spec | text | Yes | — | The instance type for the Kibana node |
| data_node_disk_performance_level | dropdown | Yes | PL1 | The performance level for cloud_ssd disks |

### 管理 ECS 实例访问权限 (Manage ECS Instance Access)

**Navigation**: RAM > Users > Create RAM User

**Prerequisites**:
- An account administrator
- ECS instance i-001 created
- Resource group ECS-Admin created

**Steps**:

1. Log on to the **RAM console**
   - Element: **Log on to the RAM console** (link) — top navigation panel
   - Notes: Requires administrator credentials

2. Create a RAM user named Alice
   - Element: **Create RAM User** (button) — Users section
   - Notes: Follow the wizard to complete the creation

3. Log on to the **Resource Management console**
   - Element: **Log on to the Resource Management console** (link) — top navigation panel
   - Notes: Requires administrator credentials

4. Create a resource group named ECS-Admin
   - Element: **Create Resource Group** (button) — Resource Groups section
   - Notes: Follow the wizard to complete the creation

5. Add the ECS instance i-001 to the resource group ECS-Admin
   - Element: **Add to Resource Group** (button) — ECS instance details page
   - Notes: Can be done during instance creation or by moving an existing instance

6. Grant permissions to Alice in the RAM console
   - Element: **Grant Permissions** (button) — User details page
   - Notes: Select Specific Resource Group and assign the AliyunECSFullAccess policy

7. Verify the result by logging in as Alice
   - Element: **Log on to ECS console** (link) — top navigation panel
   - Notes: Ensure the correct region and resource group are selected

## 常见问题

Q: Where do I find the Console-to-Code feature for generating Terraform configurations?
A: In the ACK console, navigate to Clusters > Nodes > Node Pools, click Create Node Pool, and then look for the Console-to-Code button in the bottom-left corner of the configuration page.

Q: What happens if I leave the security_ips field empty when configuring RDS security?
A: If you leave the security_ips field empty or unspecified, the RDS instance may not have any IP addresses whitelisted by default, which could prevent any external connections. It's recommended to specify at least your client IP or use '0.0.0.0/0' for testing (though this is less secure).

Q: Can I modify the auto scaling parameters (min_size, max_size) after creating a node pool?
A: Yes, you can modify these parameters after creation by updating your Terraform configuration file and running terraform apply again, or by editing the node pool directly in the ACK console under the Node Pools section.

Q: What permissions do I need to manage ECS instance access using resource groups?
A: You need to be an account administrator to create resource groups and assign them to ECS instances. Additionally, you must have the AliyunECSFullAccess policy or equivalent permissions to manage ECS instances, and appropriate RAM permissions to create and manage RAM users and policies.

Q: How do I verify that my Terraform-created resources appear correctly in the console?
A: After running terraform apply, you can verify resources by logging into the respective service console (e.g., ECS Console, RDS Console, etc.) and navigating to the resource list page. You can also run terraform show in your terminal to see the current state of managed resources.