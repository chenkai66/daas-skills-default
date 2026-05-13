---
name: terraform-container
description: |
  This guide covers step-by-step console operations for managing container orchestration resources using Terraform on Alibaba Cloud, including creating ACK Serverless and managed Kubernetes clusters, deploying WordPress applications, setting up Docker environments, and creating image repositories. It provides navigation paths, prerequisites, UI interaction steps, and form field details for each operation. Designed for users performing GUI-based workflows via the web console or browser automation tools like Playwright.
  Trigger: ACK, Docker, Docker Compose, Kubernetes, WordPress, autoscaling, cluster, console, container, dashboard, dedicated, deployment, grant, image, install, k8s, managed, module, node pool, orchestration, permission, registry, repository, run, serverless, setup, 控制台, 操作, 界面, 管理台, 页面
---

# Terraform 容器编排 (Container Orchestration) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前置条件 | 说明 |
|------|-----------|---------|------|
| 创建 Serverless 集群 (Create Serverless Cluster) | Console > Container Service for Kubernetes (ACK) > Clusters > Create Cluster | Terraform 0.12.28+, RAM user with VPC/ACK permissions, console access | 使用 Terraform 创建 ACK Serverless 集群 |
| 创建 Kubernetes 集群 (Create Kubernetes Cluster) | Console > Container Service for Kubernetes (ACK) > Clusters > Create Cluster | Terraform installed, Alibaba Cloud account with permissions, basic Terraform knowledge | 创建 ACK 托管 Kubernetes 集群 |
| 部署 Kubernetes 集群和 WordPress (Deploy Kubernetes Cluster and WordPress) | Console > Container Service for Kubernetes > Create Kubernetes Cluster | Container Service activated, AccessKey pair ready, Terraform installed | 部署完整 Kubernetes 集群及 WordPress 应用 |
| 创建 ACK 集群 (Create ACK Cluster) | Console > Container Service for Kubernetes (ACK) > Clusters > Create Cluster | Service activated, security compliance met, Terraform environment ready | 通过控制台生成 Terraform 代码创建 ACK 集群 |
| 安装 Docker (Install Docker) | Image Tools > Image Accelerator | Linux instance access, basic Linux CLI knowledge | 获取镜像加速器地址以安装 Docker 和 Docker Compose |
| 创建镜像仓库 (Create Image Repository) | Console > Container Registry > Instances > Repositories | Container Registry activated, RAM user with permissions | 创建镜像仓库并导航至仓库管理页面 |

## 操作步骤

### 创建 Serverless 集群 (Create Serverless Cluster)

**Navigation**: Console > Container Service for Kubernetes (ACK) > Clusters > Create Cluster

**Prerequisites**:
- Terraform 0.12.28 or later installed
- RAM user with appropriate permissions to create VPCs, vSwitches, security groups, and ACK clusters
- Access to the Alibaba Cloud console

**Steps**:

1. Navigate to the ACK console  
   - Element: **ACK console** (link) — top navigation panel  
   - Notes: Log on to the ACK console to view the created cluster.

2. Create a Terraform configuration file named `main.tf` in your project directory  
   - Element: **main.tf** (text_input) — project directory  
   - Notes: Add the provided Terraform code to this file.

3. Initialize the Terraform environment  
   - Element: **terraform init** (button) — terminal  
   - Notes: Run this command in the project directory to initialize providers.

4. Generate an execution plan  
   - Element: **terraform plan** (button) — terminal  
   - Notes: Preview the resources that will be created before applying.

5. Create the cluster  
   - Element: **terraform apply** (button) — terminal  
   - Notes: Confirm with 'yes' when prompted. The cluster creation may take several minutes.

### 创建 Kubernetes 集群 (Create Kubernetes Cluster)

**Navigation**: Console > Container Service for Kubernetes (ACK) > Clusters > Create Cluster

**Prerequisites**:
- Terraform installed on the local machine
- Alibaba Cloud account with appropriate permissions
- Basic understanding of Terraform syntax and configuration

**Steps**:

1. Compile a cluster description by referring to the Argument Reference section in the `alicloud_cs_managed_kubernetes` documentation  
   - Element: **Argument Reference section** (section) — In the alicloud_cs_managed_kubernetes documentation  
   - Notes: Use the provided sample code as a template for parameter configuration.

2. Save the configuration as a `main.tf` file  
   - Element: **main.tf** (link) — Local file system  
   - Notes: Ensure the file is saved in your Terraform working directory.

3. Run the `terraform init` command  
   - Element: **terraform init** (button) — Terminal or command prompt  
   - Notes: This downloads required provider plugins.

4. Run the `terraform apply` command  
   - Element: **terraform apply** (button) — Terminal or command prompt  
   - Notes: Enter 'yes' when prompted to confirm resource creation.

### 部署 Kubernetes 集群和 WordPress (Deploy Kubernetes Cluster and WordPress)

**Navigation**: Console > Container Service for Kubernetes > Create Kubernetes Cluster

**Prerequisites**:
- Activate Alibaba Cloud Container Service
- Prepare an Alibaba Cloud account and an AccessKey pair
- Install and configure Terraform

**Steps**:

1. Download the Terraform template for Container Service for Kubernetes from GitHub  
   - Element: **GitHub** (link) — Top of the document  
   - Notes: The template includes `main.tf`, `outputs.tf`, and `variables.tf`.

2. Run the `terraform init` command  
   - Element: **terraform init** (button) — Terminal  
   - Notes: Initializes the Terraform workspace.

3. Run the `terraform apply` command  
   - Element: **terraform apply** (button) — Terminal  
   - Notes: Creates the Kubernetes cluster and related infrastructure (VPC, vSwitches, etc.).

4. Download the Terraform template for WordPress from GitHub  
   - Element: **GitHub** (link) — Top of the document  
   - Notes: Contains `localvolumes.tf`, `mysql.tf`, and `wordpress.tf`.

5. Run the `terraform apply` command with the `mysql_password` variable  
   - Element: **terraform apply -var 'mysql_password=Abc1234'** (button) — Terminal  
   - Notes: Deploys MySQL and WordPress into the created Kubernetes cluster. Replace `Abc1234` with your desired password.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| mysql_password | text | Yes | — | Please input mysql password. |
| availability_zone | text | No | — | The available zone to launch ecs instance and other resources. |
| example_name | text | No | tf-example-kubernetes | The default name for resources. |
| cpu_core_count | number | No | 2 | CPU core count is used to fetch instance types. |
| memory_size | number | No | 4 | Memory size used to fetch instance types. |
| vpc_id | text | No | — | A existing vpc id used to create several vswitches and other resources. |
| vpc_cidr | text | No | 10.1.0.0/21 | The cidr block used to launch a new vpc when 'vpc_id' is not specified. |
| vswitch_ids | list | No | [] | List of existing vswitch id. |
| vswitch_cidrs | list | No | ['10.1.2.0/24'] | List of cidr blocks used to create several new vswitches when 'vswitch_ids' is not specified. |
| worker_instance_type | text | No | — | The ecs instance type used to launch worker nodes. |
| k8s_worker_number | number | No | 3 | The number of worker nodes in each kubernetes cluster. |
| k8s_pod_cidr | text | No | 172.20.0.0/16 | The kubernetes pod cidr block. |
| k8s_service_cidr | text | No | 172.21.0.0/20 | The kubernetes service cidr block. |
| wordpress_version | text | No | 4.7.3 | The version of wordpress. |
| mysql_version | text | No | 5.6 | The version of mysql which wordpress used. |

### 创建 ACK 集群 (Create ACK Cluster)

**Navigation**: Console > Container Service for Kubernetes (ACK) > Clusters > Create Cluster

**Prerequisites**:
- Service activation
- Security compliance
- Required permissions
- Environment setup (Terraform Explorer, Cloud Shell, ROS, or Local CLI)

**Steps**:

1. Navigate to the ACK console  
   - Element: **ACK console** (link) — top navigation panel  
   - Notes: Log on to start creating a cluster.

2. Click **Create Cluster**  
   - Element: **Create Cluster** (button) — main content area  
   - Notes: Select cluster type (e.g., managed) and configure basic settings.

3. After configuring all parameters, proceed to the **Confirm** step and click **Console-to-Code**  
   - Element: **Console-to-Code** (button) — top right corner  
   - Notes: This button appears only on the final confirmation page.

4. Switch to the **Terraform** tab to view auto-generated HCL code  
   - Element: **Terraform** (tab) — top navigation panel  
   - Notes: Copy this code to use in your Terraform workflow.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| region_id | dropdown | Yes | cn-shenzhen, other regions | The region where the cluster will be created. |
| cluster_spec | dropdown | Yes | ack.standard, ack.pro.small | The specifications of the Kubernetes cluster. |
| availability_zone | dropdown | Yes | cn-shenzhen-c, cn-shenzhen-e, cn-shenzhen-f | The availability zones for vSwitches. |
| worker_instance_types | dropdown | Yes | ecs.g6.2xlarge, ecs.g6.xlarge | The ECS instance types for launching worker nodes. |

### 安装 Docker (Install Docker)

**Navigation**: Image Tools > Image Accelerator

**Prerequisites**:
- Access to a Linux instance
- Basic knowledge of Linux command line

**Steps**:

1. Log on to the Container Registry console  
   - Element: **Container Registry console** (link) — navigation pane on the left  
   - Notes: Ensure you are in the correct region.

2. Navigate to **Image Tools > Image Accelerator**  
   - Element: **Image Tools** (menu) — navigation pane on the left  
   - Notes: This section provides Docker installation guidance.

3. Obtain the **Accelerator Address**  
   - Element: **Accelerator Address** (button) — Image Accelerator page  
   - Notes: Use this address in your Docker daemon configuration to speed up image pulls.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| create_instance | checkbox | Yes | true, false | Set to true to create a new instance with Docker pre-installed |
| instance_id | text_input | No | — | ID of an existing instance |

### 创建镜像仓库 (Create Image Repository)

**Navigation**: Console > Container Registry > Instances > Repositories

**Prerequisites**:
- Container Registry is activated
- RAM user with appropriate permissions

**Steps**:

1. Log on to the Container Registry console  
   - Element: **Instances** (menu) — left navigation panel  
   - Notes: Select the correct instance type.

2. Click **Instance of Personal Edition**  
   - Element: **Instance of Personal Edition** (button) — main content area  
   - Notes: Opens the personal edition instance dashboard.

3. Choose **Repositories** from the top navigation  
   - Element: **Repositories** (menu) — top navigation panel  
   - Notes: This leads to the image repository management page where you can create new repositories.

## 常见问题

Q: Where can I find the Console-to-Code feature for generating Terraform code?
A: The Console-to-Code button appears in the top-right corner of the ACK cluster creation wizard, but only on the final "Confirm" step after all parameters are configured.

Q: What happens if I leave the mysql_password field empty when deploying WordPress?
A: The deployment will fail because mysql_password is a required field. You must provide a valid password for the MySQL database used by WordPress.

Q: Can I modify cluster parameters like worker instance type after the ACK cluster is created?
A: Some parameters (e.g., worker node instance type) cannot be modified after cluster creation. You would need to create a new node pool with the desired instance type or recreate the cluster.

Q: Do I need to manually create a VPC before creating a Serverless ACK cluster?
A: No, the Terraform configuration for Serverless clusters can automatically create a VPC and vSwitches if you do not specify existing ones. However, you must have permissions to create these resources.

Q: How do I use the Accelerator Address from the Container Registry console?
A: Add the Accelerator Address to the "registry-mirrors" array in your Docker daemon configuration file (/etc/docker/daemon.json), then restart Docker to apply the change.