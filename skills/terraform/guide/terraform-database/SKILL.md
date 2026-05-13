---
name: terraform-database
description: |
  This guide covers console-based operations for managing Terraform-driven database resources on Alibaba Cloud, including creating and managing RDS PostgreSQL instances, MongoDB instances, read-only replicas, databases, backups, and pg_hba.conf configuration. It provides step-by-step navigation paths, prerequisites, UI element references, and form field details for browser automation or manual execution via the web console.
  Trigger: MongoDB, PostgreSQL, RDS, account, backup, cluster, connection, console, dashboard, database, network, parameter, pg_hba.conf, privilege, read-only, replica, sharding, 控制台, 操作, 界面, 管理台, 页面
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [管理数据库实例（创建、配置、备份）](../../intent/terraform-manage-instances/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# Terraform 数据库管理 (Database Management) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 管理 RDS 备份 (Manage RDS Backups) | Console > RDS > Instances > Create Instance | An RDS instance is created, Running state, RAM permissions, Terraform ready | Manage backup files and settings for RDS PostgreSQL using Terraform |
| 管理 RDS 数据库 (Manage RDS Database) | Console > RDS > Instances > Create Instance | RDS instance created and running, RAM user with AccessKey, permissions configured | Create or modify PostgreSQL databases via Terraform |
| 管理 RDS 实例 (Manage RDS Instance) | Console > ApsaraDB RDS > Instances > Create Instance | Full account permissions or RAM authorization, Terraform environment ready | Create, modify, or delete ApsaraDB RDS for PostgreSQL instances |
| 修改 pg_hba.conf 文件 (Modify pg_hba.conf File) | RDS > Instances > [Instance Name] > Configuration | RDS PostgreSQL instance running, Terraform ready | Customize client authentication rules in pg_hba.conf |
| 创建 MongoDB 实例 (Create MongoDB Instance) | Console > ApsaraDB for MongoDB > Instances > Create Instance | RAM user with AliyunMongoDBFullAccess and AliyunVPCFullAccess, Terraform ready | Deploy standalone, replica set, or sharded MongoDB instances |
| 创建只读 RDS 实例 (Create Read-Only RDS Instance) | Console > RDS > Instances > Create Read-Only Instance | Primary RDS instance exists and is Running, Terraform environment prepared | Provision a read-only replica of an existing RDS PostgreSQL instance |

## 操作步骤

### 管理 RDS 备份 (Manage RDS Backups)

**Navigation**: Console > RDS > Instances > Create Instance

**Prerequisites**:
- An RDS instance is created
- The RDS instance is in the Running state
- An Alibaba Cloud account has all permissions on resources within the account
- RAM user with AccessKey pair is created
- RAM permissions are granted to manage access to cloud resources
- Terraform environment is prepared

**Steps**:

1. Create a working directory and a configuration file named **main.tf**
   - Element: **main.tf** (link) — location: working directory
   - Notes: Copy the provided code to the main.tf configuration file.

2. Run the **terraform init** command to initialize the runtime environment
   - Element: **terraform init** (button) — location: terminal
   - Notes: This initializes the Terraform backend and downloads the necessary provider plugins.

3. Run the **terraform plan** command to create an execution plan
   - Element: **terraform plan** (button) — location: terminal
   - Notes: This previews the changes that will be made to the infrastructure.

4. Run the **terraform apply** command to create the resources
   - Element: **terraform apply** (button) — location: terminal
   - Notes: Enter 'yes' when prompted to confirm the changes.

5. Log on to the **ApsaraDB RDS console** to view the created backup file
   - Element: **ApsaraDB RDS console** (link) — location: web browser
   - Notes: Navigate to the RDS console and check the instance status.

**Form Fields**: None

### 管理 RDS 数据库 (Manage RDS Database)

**Navigation**: Console > RDS > Instances > Create Instance

**Prerequisites**:
- An RDS instance is created
- The RDS instance is in the Running state
- An Alibaba Cloud account has all permissions on resources within the account
- RAM user with AccessKey pair is created
- RAM user permissions are configured

**Steps**:

1. Create a working directory and a configuration file named **main.tf**
   - Element: **main.tf** (link) — location: working directory
   - Notes: Copy the provided code to the main.tf configuration file.

2. Run the **terraform init** command to initialize the runtime environment
   - Element: **terraform init** (button) — location: terminal
   - Notes: This initializes the backend and downloads provider plugins.

3. Create an execution plan and preview the changes using **terraform plan**
   - Element: **terraform plan** (button) — location: terminal
   - Notes: This shows the infrastructure changes that will be made.

4. Run the **terraform apply** command to create the resources
   - Element: **terraform apply** (button) — location: terminal
   - Notes: Enter 'yes' when prompted to confirm the changes.

5. Verify the result using the **terraform show** command
   - Element: **terraform show** (button) — location: terminal
   - Notes: This displays the current state of the infrastructure.

6. Log on to the **ApsaraDB RDS console** to view database information
   - Element: **ApsaraDB RDS console** (link) — location: web browser
   - Notes: Navigate to the RDS console to check the database status.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| region | dropdown | Yes | cn-heyuan, other regions | Select the region where the RDS instance will be created. |
| zone_id | dropdown | Yes | cn-heyuan-b, other zone IDs | Select the availability zone for the RDS instance. |
| instance_type | dropdown | Yes | pg.n2.2c.2m, other instance types | Select the instance type for the RDS instance. |
| engine | dropdown | Yes | PostgreSQL | Select the database engine for the RDS instance. |
| engine_version | dropdown | Yes | 13.0 | Select the version of the PostgreSQL engine. |
| instance_storage | text_input | Yes | — | Enter the storage capacity for the RDS instance. |
| instance_charge_type | dropdown | Yes | Postpaid | Select the billing method for the RDS instance. |
| name | text_input | Yes | — | Enter the name of the database. |
| description | text_input | No | — | Enter a description for the database. |

### 管理 RDS 实例 (Manage RDS Instance)

**Navigation**: Console > ApsaraDB RDS > Instances > Create Instance

**Prerequisites**:
- Your Alibaba Cloud account has full permissions on all its resources.
- Use RAM authorization to efficiently manage access permissions for your cloud resources.
- Prepare a Terraform runtime environment.

**Steps**:

1. Create a working directory and a configuration file named **main.tf**
   - Element: **main.tf** (link) — location: working directory
   - Notes: Copy the sample code to the main.tf file.

2. Run the **terraform init** command to initialize the Terraform runtime environment
   - Element: **terraform init** (button) — location: terminal
   - Notes: The command initializes the backend and downloads provider plugins.

3. Run the **terraform plan** command to create an execution plan
   - Element: **terraform plan** (button) — location: terminal
   - Notes: This command previews the changes that will be made to the infrastructure.

4. Run the **terraform apply** command to create the resources
   - Element: **terraform apply** (button) — location: terminal
   - Notes: Confirm the changes by entering 'yes' when prompted.

5. Verify the result by running the **terraform show** command
   - Element: **terraform show** (button) — location: terminal
   - Notes: This command displays information about the created resources.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| region | dropdown | Yes | cn-hangzhou, other regions | Select the region where the ApsaraDB RDS instance will be created. |
| zone_id | dropdown | Yes | cn-hangzhou-b, other zones | Select the availability zone for the ApsaraDB RDS instance. |
| instance_type | dropdown | Yes | pg.n2.2c.2m, other instance types | Select the instance type for the ApsaraDB RDS instance. |
| engine | dropdown | Yes | PostgreSQL | Select the database engine for the ApsaraDB RDS instance. |
| engine_version | dropdown | Yes | 13.0 | Select the version of the PostgreSQL engine. |
| instance_storage | number_input | Yes | — | Specify the storage capacity of the ApsaraDB RDS instance in GB. |
| instance_charge_type | dropdown | Yes | Postpaid | Select the billing method for the ApsaraDB RDS instance. |
| vswitch_id | text_input | Yes | — | Enter the ID of the vSwitch for the ApsaraDB RDS instance. |

### 修改 pg_hba.conf 文件 (Modify pg_hba.conf File)

**Navigation**: RDS > Instances > [Instance Name] > Configuration

**Prerequisites**:
- An ApsaraDB RDS for PostgreSQL instance is created
- The instance is in the Running state
- An Alibaba Cloud account has full permissions on all resources or a RAM user with appropriate permissions is configured
- Terraform runtime environment is prepared

**Steps**:

1. Create a working directory and a configuration file named **main.tf**
   - Element: **main.tf** (link) — location: working directory
   - Notes: Copy the provided code into main.tf

2. Add the **pg_hba_conf** configuration to the alicloud_db_instance resource block
   - Element: **pg_hba_conf** (text_input) — location: resource block in main.tf
   - Notes: This configuration overwrites default settings

3. Run **terraform init** to initialize the environment
   - Element: **terraform init** (button) — location: terminal
   - Notes: This command downloads necessary provider plugins

4. Run **terraform plan** to preview changes
   - Element: **terraform plan** (button) — location: terminal
   - Notes: Review the execution plan before applying changes

5. Run **terraform apply** to create resources
   - Element: **terraform apply** (button) — location: terminal
   - Notes: Confirm with 'yes' when prompted

6. Verify the configuration using **terraform show**
   - Element: **terraform show** (button) — location: terminal
   - Notes: Check the pg_hba_conf settings in the output

7. Log on to the **RDS console** to view the configuration
   - Element: **RDS console** (link) — location: web browser
   - Notes: Navigate to the instance and check the pg_hba.conf file

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| region | dropdown | Yes | cn-heyuan, other regions | Select the region for the resources |
| zone_id | dropdown | Yes | cn-heyuan-b, other zones | Select the availability zone for the resources |
| instance_type | dropdown | Yes | pg.n2.2c.2m, other instance types | Select the instance type for the RDS database |
| engine_version | dropdown | Yes | 13.0, other versions | Select the engine version for the RDS database |
| pg_hba_conf | text_input | Yes | — | Configure the pg_hba.conf file settings |

### 创建 MongoDB 实例 (Create MongoDB Instance)

**Navigation**: Console > ApsaraDB for MongoDB > Instances > Create Instance

**Prerequisites**:
- A RAM user with an AccessKey pair
- The AliyunMongoDBFullAccess and AliyunVPCFullAccess permissions granted to the RAM user
- A Terraform runtime environment set up

**Steps**:

1. Create a working directory and a file named **main.tf**
   - Element: **main.tf** (link) — location: Local file system
   - Notes: Define the Terraform configuration for the MongoDB instance.

2. Initialize Terraform using **terraform init**
   - Element: **terraform init** (button) — location: Terminal/Command Line
   - Notes: Initialize the backend and install provider plugins.

3. Preview the deployment plan with **terraform plan**
   - Element: **terraform plan** (button) — location: Terminal/Command Line
   - Notes: Review the planned infrastructure changes.

4. Deploy the resources using **terraform apply**
   - Element: **terraform apply** (button) — location: Terminal/Command Line
   - Notes: Confirm with 'yes' to proceed with resource creation.

5. Verify the result using **terraform show**
   - Element: **terraform show** (button) — location: Terminal/Command Line
   - Notes: View the created resources in the terminal.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| region | dropdown | Yes | cn-heyuan, other regions | Select the region where the MongoDB instance will be created. |
| engine_version | dropdown | Yes | 7.0, other versions | Choose the database engine version for the MongoDB instance. |
| db_instance_class | dropdown | Yes | mdb.shard.2x.xlarge.d, other classes | Select the instance type for the MongoDB instance. |
| db_instance_storage | number_input | Yes | — | Specify the storage capacity in GB for the MongoDB instance. |
| network_type | dropdown | Yes | VPC | Choose the network type for the MongoDB instance. |
| vswitch_id | text_input | Yes | — | Enter the ID of the VSwitch for the MongoDB instance. |
| vpc_id | text_input | Yes | — | Enter the ID of the VPC for the MongoDB instance. |
| zone_id | dropdown | Yes | available zones | Select the zone for the MongoDB instance. |
| name | text_input | Yes | — | Enter a name for the MongoDB instance. |
| security_ip_list | text_input | No | — | Enter IP addresses to allow access to the MongoDB instance. |
| tags | text_input | No | — | Add tags to the MongoDB instance for organization and management. |

### 创建只读 RDS 实例 (Create Read-Only RDS Instance)

**Navigation**: Console > RDS > Instances > Create Read-Only Instance

**Prerequisites**:
- An RDS instance is created
- The RDS instance is in the Running state
- A RAM user with appropriate permissions is configured
- Terraform environment is prepared

**Steps**:

1. Create a working directory and a configuration file named **main.tf**
   - Element: **main.tf** (link) — location: working directory
   - Notes: Copy the provided code to the main.tf configuration file.

2. Run the **terraform init** command to initialize Terraform
   - Element: **terraform init** (button) — location: terminal
   - Notes: This initializes the Terraform backend and downloads necessary provider plugins.

3. Run the **terraform plan** command to preview changes
   - Element: **terraform plan** (button) — location: terminal
   - Notes: This shows the execution plan for creating the resources.

4. Run the **terraform apply** command to create the resources
   - Element: **terraform apply** (button) — location: terminal
   - Notes: Enter 'yes' when prompted to confirm the resource creation.

5. Validate the result using **terraform show** command or by logging into the RDS console
   - Element: **terraform show** (button) — location: terminal
   - Notes: This displays the details of the created read-only RDS instance.

**Form Fields**: None

## 常见问题

Q: Where can I find the RDS console to verify my Terraform-created resources?
A: You can access the RDS console at https://rdsnext.console.aliyun.com/dashboard/cn-hangzhou. Navigate to Instances and locate your instance by ID or name.

Q: What happens if I leave the description field empty when creating a database?
A: The description field is optional. Leaving it empty will result in no description being set for the database, which is allowed.

Q: Can I modify the pg_hba.conf file after the RDS instance is created?
A: Yes, you can update the pg_hba.conf configuration by modifying the Terraform configuration file and reapplying it with terraform apply. The change will overwrite the existing settings.

Q: Do I need to manually create a VPC and vSwitch before creating a MongoDB instance?
A: Yes, you must have a VPC and vSwitch already created in the target region and zone. Their IDs must be provided in the vpc_id and vswitch_id fields during instance creation.

Q: What permissions does a RAM user need to manage RDS instances via Terraform?
A: The RAM user needs permissions such as AliyunRDSFullAccess and AliyunVPCFullAccess to manage RDS instances, networks, and related resources through Terraform.