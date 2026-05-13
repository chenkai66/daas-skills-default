---
name: terraform-infrastructure
description: |
  This guide covers step-by-step console operations for managing cloud infrastructure using Terraform through Alibaba Cloud's web-based interfaces such as Terraform Explorer, IaC Console, and Cloud Shell. It includes creating VPCs, provisioning ECS instances, configuring modules, debugging templates, and managing OOS automation tasks—all via GUI workflows without CLI or API usage. Operations are designed for users who prefer visual configuration over code editing.
  Trigger: Terraform, automate_service_activation, automation, best practice, cloud_automation, configuration, console, count, create_cloud_infrastructure, create_infrastructure_resources, dashboard, dependency, dependency source, for_each, implement_infrastructure_automation, install_terraform, manage_cloud_resources, module, output, provisioning, resource, template, terraform_debugging, upgrade, 控制台, 操作, 模块, 界面, 管理台, 页面
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [以模块化方式管理基础设施](../../intent/terraform-manage-code/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# Terraform 基础设施管理 (Infrastructure Management) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 创建 VPC (Create VPC) | Templates > Registry | AccessKey (AK) for authentication / RAM role for secure authentication in production environments | Create and execute a Terraform template to provision a VPC using the IaC service console |
| 调试 Terraform 配置 (Debug Terraform Configuration) | Console > Terraform > Explorer | Basic understanding of Terraform concepts / Access to Alibaba Cloud account | Use Terraform Explorer to generate, preview, and execute infrastructure configurations online |
| 安装 Terraform (Install Terraform) | Console > Cloud Shell | Valid Alibaba Cloud account with required permissions | Verify or access pre-installed Terraform via Cloud Shell without local setup |
| 自动化资源供应 (Automate Resource Provisioning) | Console > ECS > Instances > Create Instance | VPC already created / RAM role configured / Terraform installed / Git setup | Apply Terraform configurations to create ECS instances through version-controlled automation |
| 管理 OOS 模板 (Manage OOS Template) | Automated Task > Custom Template | A RAM user with the required permissions / A Terraform runtime environment | Create and verify OOS templates using Terraform, then confirm in the OOS console |

## 操作步骤

### 创建 VPC (Create VPC)

**Navigation**: Templates > Registry

**Prerequisites**:
- AccessKey (AK) for authentication
- RAM role for secure authentication in production environments

**Steps**:

1. Log on to the console  
   - Element: **Templates** (link) — main navigation panel

2. Search for a module  
   - Element: **Category** (dropdown) — template creation page  
   - Notes: Set category to 'Official'

3. Select a module  
   - Element: **alibaba / vpc** (link) — module search results

4. Create a template  
   - Element: **Create New** (button) — upper-right corner of the page

5. Set template parameters  
   - Element: **Template Name** (text_input) — template creation form  
   - Notes: Use a semantic name

6. Publish template version  
   - Element: **Publish New Version** (button) — template details page

7. Create a task  
   - Element: **Run Template** (button) — template details page

8. Configure task parameters  
   - Element: **Task Name** (text_input) — task creation form  
   - Notes: Follow naming requirements (2–128 characters; letters, digits, Chinese, hyphens, underscores, periods; no leading/trailing special chars)

9. Execute the task  
   - Element: **Run** (button) — task details page

10. View job details  
    - Element: **Job ID** (link) — job list tab

11. Destroy resources  
    - Element: **Destroy** (button) — task details page

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Template Name | text_input | Yes | — | Set the template name. Use a semantic name, such as 'OrganizationName-ScenarioName-XXTemplate-OrdinalNumber'. |
| Template Description (Optional) | text_input | No | — | The description of the template. |
| Add to Project Group (Optional) | dropdown | No | — | Select a project group to manage multiple templates. |
| Registry Module | text_input | Yes | — | This field is automatically filled based on the selected module. |
| Version | text_input | Yes | — | This field is automatically filled based on the selected module. |
| Tags (Optional) | text_input | No | — | Add tags to cloud resources for filtering resources, cost allocation, and other purposes. |
| Task Name | text_input | Yes | — | Enter a task name. Requirements: 2 to 128 characters in length. It can contain uppercase and lowercase letters, digits, Chinese characters, hyphens (-), underscores (_), and periods (.). It cannot start or end with a special character. |
| Task Description (Optional) | text_input | No | — | The description of the task. |
| Add to Project Group (Optional) | dropdown | No | — | Select a project group to manage and batch execute tasks by project. A task can only belong to one project. |
| Associate Parameter Set (Optional) | dropdown | No | — | Associate a parameter set to automatically fill variables when executing the task. |
| Execution Plan Mode | dropdown | Yes | Manual, Automatic | Select the execution plan mode. |
| Trigger Mode | dropdown | Yes | Manual, Automatic | Select the trigger mode for the task. |
| RAM Role (Optional) | dropdown | No | — | Grant a RAM role to the task. This role executes the task in automatic trigger or offline scenarios. |
| Protection Strategy (Optional) | checkbox | No | Prevent Destroy, Prevent Update, Prevent Replace | Set a security policy to prevent accidental deletion or modification of important resources. |
| Terraform Version (Optional) | dropdown | No | — | Select the Terraform version. The task executes using the specified version. |
| Tags (Optional) | text_input | No | — | Add tags to the resources created by the task. Each resource can have up to 20 tags. |

### 调试 Terraform 配置 (Debug Terraform Configuration)

**Navigation**: Console > Terraform > Explorer

**Prerequisites**:
- Basic understanding of Terraform concepts
- Access to Alibaba Cloud account

**Steps**:

1. Select a cloud product and resource type  
   - Element: **Select a cloud product and related resource type** (dropdown) — left panel

2. Click 'Start Debugging' button  
   - Element: **Start Debugging** (button) — top-right corner

3. Fill in parameters through the form  
   - Element: **Form fields** (text_input) — left panel

4. Click 'Preview' to generate execution plan  
   - Element: **Preview** (button) — main content area

5. Click 'Execute' to run the plan  
   - Element: **Execute** (button) — main content area

6. Click 'Destroy Resources' to remove created resources  
   - Element: **Destroy Resources** (button) — main content area  
   - Notes: This action destroys resources without confirmation

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Cloud Product | dropdown | Yes | ECS, RDS, VPC, SLB | Select the cloud product for which you want to create a configuration file. |
| Resource Type | dropdown | Yes | Instance, Database, Network, Load Balancer | Select the specific resource type within the chosen cloud product. |
| Parameters | text_input | No | — | Enter additional parameters for the selected resource. |

### 安装 Terraform (Install Terraform)

**Navigation**: Console > Cloud Shell

**Prerequisites**:
- Valid Alibaba Cloud account with required permissions

**Steps**:

1. Open Cloud Shell  
   - Element: **Cloud Shell** (link) — top-right corner  
   - Notes: Access at https://shell.aliyun.com or https://shell.alibabacloud.com/

2. Run Terraform command  
   - Element: **terraform** (text_input) — main content area  
   - Notes: Run the 'terraform' command to verify installation; Terraform is pre-installed in Cloud Shell

### 自动化资源供应 (Automate Resource Provisioning)

**Navigation**: Console > ECS > Instances > Create Instance

**Prerequisites**:
- VPC already created
- RAM role configured
- Terraform installed
- Git setup

**Steps**:

1. Review the Terraform configuration files  
   - Element: **Terraform configuration files** (link) — main content area  
   - Notes: Ensure all parameters are correctly defined for the target environment.

2. Initialize Terraform  
   - Element: **Initialize Terraform** (button) — terminal or command line interface  
   - Notes: Run 'terraform init' to set up the working directory.

3. Apply the Terraform configuration  
   - Element: **Apply Configuration** (button) — terminal or command line interface  
   - Notes: Run 'terraform apply' to create the infrastructure.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| instance_name | text_input | Yes | — | The name of the ECS instance. |
| availability_zone | dropdown | Yes | availability_zone_1, availability_zone_2 | The availability zone where the ECS instance will be created. |
| instance_type | dropdown | Yes | ecs_instance_type | The type of ECS instance. |
| vswitch_id | text_input | Yes | — | The ID of the VSwitch for the ECS instance. |
| security_groups | checkbox | Yes | security_groups_1 | The security groups associated with the ECS instance. |

### 管理 OOS 模板 (Manage OOS Template)

**Navigation**: Automated Task > Custom Template

**Prerequisites**:
- A RAM user with the required permissions
- A Terraform runtime environment

**Steps**:

1. Create a working directory and a file named main.tf  
   - Element: **main.tf** (link) — working directory  
   - Notes: Add the provided Terraform configuration code to the file.

2. Initialize the Terraform runtime environment  
   - Element: **terraform init** (button) — terminal  
   - Notes: Run this command in the working directory.

3. Create the OOS template  
   - Element: **terraform apply** (button) — terminal  
   - Notes: Enter 'yes' when prompted to approve the changes.

4. Verify the result  
   - Element: **terraform show** (button) — terminal  
   - Notes: Run this command to view resource details.

5. Log on to the OOS console  
   - Element: **OOS console** (link) — web browser  
   - Notes: Navigate to the OOS console and check the list of templates.

## 常见问题

Q: Where can I find the Terraform Explorer tool in the console?
A: Navigate to Console > Terraform > Explorer, or access it via the API Portal under Tool Center > Terraform Debugging Tool.

Q: Can I modify a Terraform template after publishing a version?
A: Once a template version is published, it becomes immutable. To make changes, you must create and publish a new version of the template.

Q: What happens if I leave optional fields like "Description" or "Tags" empty during VPC creation?
A: The infrastructure will still be created successfully. Optional fields are not required for resource provisioning but may affect resource management, cost tracking, or operational visibility.

Q: Do I need to manually destroy resources created via Terraform Explorer?
A: Yes, unless you enable automatic cleanup. You must explicitly click **Destroy Resources** to remove them; otherwise, they persist and incur charges.

Q: What permissions are required to run Terraform tasks in the IaC console?
A: Your account or assigned RAM role must have permissions to manage the target cloud resources (e.g., VPC, ECS) and IaC service actions such as CreateTemplate, RunTask, and DestroyResource.