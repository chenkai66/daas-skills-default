---
name: terraform-kafka
description: |
  This guide covers step-by-step console operations for managing Kafka topics and granting SASL user permissions in the Terraform 数据服务 (Data Services) console. It includes navigation paths, prerequisites, UI element interactions, and form field configurations for ApsaraMQ for Kafka. Operations are performed via the web console using Terraform-driven workflows.
  Trigger: Kafka, SASL, console, consumer group, dashboard, message queue, permission, publish, queue, subscribe, topic, user, 控制台, 操作, 界面, 管理台, 页面, Terraform, ACL, VPC, vSwitch, security group, RAM, AccessKey, instance
---

# Terraform 数据服务 (Data Services) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 授予 SASL 用户权限 (Grant SASL User Permissions) | Console > ApsaraMQ for Kafka > SASL Users > Permissions | - Alibaba Cloud account with full permissions<br>- RAM user with AccessKey<br>- RAM authorization configured | Grants read/write ACL permissions to SASL users for Kafka topics using Terraform |
| 管理 Kafka 主题 (Manage Kafka Topics) | Console > ApsaraMQ for Kafka > Topics > Create Topic | - RAM user with AccessKey<br>- Least-privilege RAM permissions<br>- Terraform runtime environment | Manages the full lifecycle of Kafka topics (create, update, query, delete) via Terraform |

## 操作步骤

### 授予 SASL 用户权限 (Grant SASL User Permissions)

**Navigation**: Console > ApsaraMQ for Kafka > SASL Users > Permissions

**Prerequisites**:
- Your Alibaba Cloud account has full permissions on all resources.
- Use a RAM user and create an AccessKey for the RAM user.
- RAM authorization is configured to manage access permissions for cloud resources.

**Steps**:

1. Create a working directory and a configuration file named **main.tf**  
   - Element: **main.tf** (link) — local machine  
   - Notes: Copy the provided Terraform code into this file.

2. Run the **terraform init** command  
   - Element: **terraform init** (button) — terminal  
   - Notes: Initializes the Terraform runtime environment.

3. Run the **terraform plan** command  
   - Element: **terraform plan** (button) — terminal  
   - Notes: Previews the infrastructure changes before applying.

4. Run the **terraform apply** command  
   - Element: **terraform apply** (button) — terminal  
   - Notes: Applies the configuration to create or update resources. Confirm by typing "yes" when prompted.

5. Verify the result using **terraform show**  
   - Element: **terraform show** (button) — terminal  
   - Notes: Displays details of the created SASL user and ACL permissions.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| name | text_input | Yes | — | The name of the resource. Default: `tf-example` |
| region | dropdown | Yes | cn-shenzhen | The region where the resource will be created. |
| zone_id | dropdown | Yes | cn-shenzhen-f | The zone ID for resource deployment. |
| vpc_name | text_input | Yes | — | The name of the VPC. Default: `tf-example` |
| cidr_block (VPC) | text_input | Yes | — | The CIDR block for the VPC. Default: `10.4.0.0/16` |
| vswitch_name | text_input | Yes | — | The name of the vSwitch. Default: `tf-example` |
| cidr_block (vSwitch) | text_input | Yes | — | The CIDR block for the vSwitch. Default: `10.4.0.0/24` |
| username | text_input | Yes | — | The SASL username. Default: `tf-example` |
| password | text_input | Yes | — | The SASL password. Default: `tf_example123` |
| acl_resource_type | dropdown | Yes | Topic | The type of ACL resource. Only "Topic" is supported. |
| acl_resource_name | text_input | Yes | — | The Kafka topic name for the ACL. Default: `example-topic` |
| acl_operation_type | dropdown | Yes | Write | The permitted operation. Options include Write (for publishing) or Read (for consuming). |

### 管理 Kafka 主题 (Manage Kafka Topics)

**Navigation**: Console > ApsaraMQ for Kafka > Topics > Create Topic

**Prerequisites**:
- An Alibaba Cloud account with an AccessKey pair for a RAM user
- RAM permissions that follow the principle of least privilege
- A Terraform runtime environment set up through Terraform Explorer, Cloud Shell, or on-premises installation

**Steps**:

1. Create a working directory and add a file named **main.tf**  
   - Element: **main.tf** (link) — working directory  
   - Notes: This file contains the Terraform configuration for the Kafka topic.

2. Initialize the Terraform working directory using **terraform init**  
   - Element: **terraform init** (button) — terminal  
   - Notes: Downloads required providers and sets up the backend.

3. Preview the changes with **terraform plan**  
   - Element: **terraform plan** (button) — terminal  
   - Notes: Shows what resources will be created or modified.

4. Apply the configuration using **terraform apply**  
   - Element: **terraform apply** (button) — terminal  
   - Notes: Creates the Kafka topic. Wait for the success message before proceeding.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| region | dropdown | Yes | cn-shenzhen, other regions | The region for the Kafka instance and topic. |
| instance_name | text_input | Yes | — | The name of the ApsaraMQ for Kafka instance. Default: `alikafkaInstanceName` |
| zone_id | dropdown | Yes | cn-shenzhen-f, other zones | The availability zone for the instance. |
| partition_num | number_input | Yes | — | Number of partitions for the topic. Default: `12` |
| remark | text_input | No | — | Optional description for the topic. Default: `kafka_topic_remark` |

## 常见问题

Q: Do I need to create a VPC and vSwitch manually before running the Terraform configuration for SASL permissions?
A: No — the provided Terraform configuration creates the VPC, vSwitch, security group, Kafka instance, SASL user, and ACLs automatically as part of the same workflow.

Q: Can I grant both read and write permissions to a SASL user in one operation?
A: Yes — you can define multiple ACL blocks in your Terraform configuration with `acl_operation_type` set to "Read" and "Write" respectively for the same user and topic.

Q: Where can I find the Kafka instance ID needed for topic management?
A: The instance ID is output by the Terraform configuration that creates the ApsaraMQ for Kafka instance. Use `terraform output` or check the state file. It is not entered manually in the console during topic creation via Terraform.

Q: What happens if I change the `partition_num` after creating a Kafka topic?
A: Increasing the partition count is allowed and supported by ApsaraMQ for Kafka. Decreasing it is not permitted. Always verify compatibility with your consumer applications before updating.

Q: Are the console navigation paths used directly in Terraform operations?
A: No — the navigation paths indicate where the corresponding resources appear in the web console for verification. Terraform operations are executed via CLI commands (`terraform apply`, etc.), not through clicking in the UI.