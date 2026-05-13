---
name: rds-dr
description: |
  This guide covers step-by-step console operations for configuring one-click disaster recovery (DR) for ApsaraDB RDS for PostgreSQL instances. It includes navigation paths, prerequisites, UI interactions, and feasibility assessment steps required to set up a disaster recovery instance in the Alibaba Cloud console. The guide is intended for users managing high availability and cross-region or hybrid-cloud resilience through the web interface.
  Trigger: 控制台,console,操作,界面,管理台,dashboard,页面,disaster recovery,one-click DR,容灾,灾备,恢复,high availability,geo-disaster recovery,multi-cloud disaster recovery,cloud-based disaster recovery,DR instance,network connectivity,feasibility assessment,RDS PostgreSQL,Alibaba Cloud RDS
---

# ApsaraDB RDS 高可用与容灾 (High Availability and Disaster Recovery) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 设置容灾实例 (Setup Disaster Recovery Instance) | Console > RDS > Disaster Recovery > Setup Disaster Recovery Instance | - Source and DR instances must have the same major engine version<br>- DR instance must be a primary instance<br>- Billing method must be pay-as-you-go or subscription<br>- DR instance must be empty with sufficient storage capacity | Configure one-click disaster recovery for an ApsaraDB RDS for PostgreSQL instance to protect against regional outages |

## 操作步骤

### 设置容灾实例 (Setup Disaster Recovery Instance)

**Navigation**: Console > RDS > Disaster Recovery > Setup Disaster Recovery Instance

**Prerequisites**:
- The major engine version matches that of the source instance
- The instance is a primary instance (read-only instances cannot serve as DR instances)
- The billing method is pay-as-you-go or subscription (serverless instances cannot serve as DR instances)
- The instance is empty, and its available storage capacity is greater than or equal to the total data size of the source instance

**Steps**:

1. **Set up network connectivity** based on your source instance type (e.g., on-premises, third-party cloud, or another Alibaba Cloud region).
   - Element: **Set up network connectivity** (button) — located in the main content area
   - Notes: Use Express Connect, VPN Gateway, Smart Access Gateway (SAG), Cloud Enterprise Network (CEN), or Internet NAT gateway depending on your deployment scenario.

2. **Review the DR overview** to understand supported architectures and choose the appropriate disaster recovery approach.
   - Element: **Review the DR overview** (link) — located in the main content area
   - Notes: Refer to the "Overview of disaster recovery solutions" documentation for guidance on geo-DR and multi-cloud DR topologies.

3. **Complete pre-setup preparation** by configuring the source PostgreSQL instance and verifying that the target DR instance meets all prerequisites.
   - Element: **Complete pre-setup preparation** (link) — located in the main content area
   - Notes: Ensure logical replication is enabled on the source instance and that network latency and bandwidth meet replication requirements.

4. **Create and manage the DR instance** with ongoing replication configuration.
   - Element: **Create and manage the DR instance** (link) — located in the main content area
   - Notes: Follow the detailed instructions to initialize the DR instance and establish continuous data synchronization.

5. **Assess feasibility** by reviewing the automatically generated feasibility assessment report.
   - Element: **Assess feasibility** (link) — located in the main content area
   - Notes: The report validates compatibility, network readiness, and storage sufficiency. Address any warnings or errors before proceeding.

**Form Fields**: None

## 常见问题

Q: Can I use a read-only RDS instance as a disaster recovery target?
A: No. Only primary instances can serve as disaster recovery instances. Read-only instances are not supported as DR targets.

Q: What network options are available for connecting my on-premises database to the DR instance in Alibaba Cloud?
A: You can use Express Connect, VPN Gateway, Smart Access Gateway (SAG), or Internet NAT gateway, depending on your security, latency, and bandwidth requirements.

Q: Is it possible to modify the disaster recovery configuration after setup?
A: Yes, you can manage and update replication settings, failover policies, and monitoring configurations through the "Create and manage the DR instance" section in the console.

Q: What happens if the DR instance has less storage than the source instance?
A: The setup will fail during the feasibility assessment. The DR instance must be empty and have available storage capacity greater than or equal to the total data size of the source instance.

Q: Do I need to enable any specific features on the source PostgreSQL instance before setting up DR?
A: Yes. Logical replication must be enabled on the source instance, and the instance must allow connections from the DR instance over the configured network path.