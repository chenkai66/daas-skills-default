---
name: rds-integration
description: |
  This guide covers console operations for setting up and managing service integration features in ApsaraDB RDS, specifically focusing on creating and deleting service-linked roles required for cross-service functionality such as zero-ETL data synchronization between RDS MySQL and ApsaraDB for ClickHouse. It includes step-by-step navigation, UI interactions, prerequisites, and common troubleshooting tips.
  Trigger: 控制台,console,操作,界面,管理台,dashboard,页面,指南,教程,how-to,步骤,数据集成,service integration,linked roles,RAM roles,cross-service,integration setup,service configuration,role management,permission setup,integration guide
---

# ApsaraDB RDS 服务集成 (Service Integration) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 创建服务关联角色 (Create Service-Linked Role) | Console > ApsaraDB RDS > Instances > Create Instance | An ApsaraDB for ClickHouse instance must be created | Automatically creates the AliyunServiceRoleForRDSMySQL role when using zero-ETL solution |
| 删除服务关联角色 (Delete Service-Linked Role) | Console > ApsaraDB RDS > Instances > Create Instance | All ApsaraDB for ClickHouse instances that depend on the role must be released before deletion | Removes the service-linked role after dependent resources are cleaned up |

## 操作步骤

### 创建服务关联角色 (Create Service-Linked Role)

**Navigation**: Console > ApsaraDB RDS > Instances > Create Instance

**Prerequisites**:
- An ApsaraDB for ClickHouse instance must be created

**Steps**:

1. **Create an ApsaraDB for ClickHouse instance** in the main content area to enable zero-ETL data synchronization with RDS MySQL.
   - Element: **Create an ApsaraDB for ClickHouse instance** (link) — main content area
   - Notes: The system automatically creates the service-linked role **AliyunServiceRoleForRDSMySQL** if you use the zero-ETL solution during instance creation.

### 删除服务关联角色 (Delete Service-Linked Role)

**Navigation**: Console > ApsaraDB RDS > Instances > Create Instance

**Prerequisites**:
- All ApsaraDB for ClickHouse instances that depend on the role must be released before deletion

**Steps**:

1. **Release the ApsaraDB for ClickHouse instances** that were using the zero-ETL integration.
   - Element: **Release an ApsaraDB for ClickHouse instance** (link) — main content area
   - Notes: You cannot delete the service-linked role until all dependent instances are released.

2. **Delete the service-linked role** after confirming no dependent resources remain.
   - Element: **Delete a service-linked role** (link) — main content area
   - Notes: This option is only available after all dependent ApsaraDB for ClickHouse instances have been released. A confirmation dialog appears — click Confirm to proceed.

## 常见问题

Q: Where can I find the option to create or delete the service-linked role for RDS MySQL?
A: The options appear as links in the main content area of the ApsaraDB RDS console under Instances > Create Instance, but only when relevant actions (like creating or releasing a ClickHouse instance with zero-ETL) are performed.

Q: What happens if I try to delete the service-linked role while ApsaraDB for ClickHouse instances still depend on it?
A: The **Delete a service-linked role** link will not be available. You must first release all dependent ApsaraDB for ClickHouse instances before the deletion option becomes accessible.

Q: Is manual creation of the AliyunServiceRoleForRDSMySQL role required?
A: No. The role is created automatically by the system when you set up a zero-ETL data synchronization solution between RDS MySQL and ApsaraDB for ClickHouse via the console.

Q: Can I reuse the same service-linked role for multiple integrations?
A: Yes. The **AliyunServiceRoleForRDSMySQL** role is designed to support multiple zero-ETL integrations with ApsaraDB for ClickHouse instances within the same Alibaba Cloud account and region.

Q: Do I need special permissions to manage service-linked roles in the RDS console?
A: Yes. Your RAM user must have permissions to manage service-linked roles (e.g., `ram:CreateServiceLinkedRole`, `ram:DeleteServiceLinkedRole`) and access to both ApsaraDB RDS and ApsaraDB for ClickHouse services.