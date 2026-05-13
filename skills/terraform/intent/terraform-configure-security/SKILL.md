---
name: terraform-configure-security
description: |
  This skill helps users choose the right path to Configure network security (VPC, firewall, SLB). It covers 3 alternative approaches: [通过场景化指南配置网络组件, 通过 CLI 驱动的防火墙策略管理, 通过细粒度 API 资源管理安全策略], comparing trade-offs in [功能覆盖范围, 配置精细度, 学习曲线, 自动化集成能力]. Use this skill BEFORE diving into implementation details — it routes you to the appropriate detail skill based on your situation.
  Trigger: 怎么配置 VPC, how to set up SLB, 防火墙策略 Terraform, configure Cloud Firewall, VPC 安全组, Terraform 网络安全, deploy VPC with Terraform, setup SLB load balancer, activate_cloud_firewall, configure_firewall_policy, manage access control policy, Internet Border rules, alicloud_cloud_firewall_control_policy_order, acl_uuid priority, order firewall rules, PrivateZone Endpoint, alicloud_pvtz_resolver_endpoint, ip_configs for resolver, security_group_id binding, vpc_id reference, main.tf example, terraform init network, terraform apply firewall, VPC and vSwitch setup, SLB with EIP, Cloud Firewall activation, DNS private zone Terraform, fine-grained policy order, CEN firewall config, 部署云防火墙, 配置私有 DNS, set up VPC security, apply network rules, enable cloud firewall, 怎么用 Terraform 配置防火墙, 如何创建 SLB 实例, can I configure VPC with Terraform, terraform plan network, alicloud_vpc, alicloud_slb, cloudfirewall, terrafom, terafform, 搞定 VPC 配置, 弄好负载均衡, make SLB work, get firewall running, 用 Terraform 部署 VPC, setup my Cloud Firewall, 配置我的 SLB, Terraform 配置网络安全咋做, VPC 怎么搞, firewall rule order, resolver endpoint config, private zone dns setup, 给子网加, 子网安全规则, 添加子网规则, 配置子网安全, 子网防火墙规则, 设置子网安全, 子网加规则, 安全规则子网, 为子网配置, 子网访问控制
---

# Terraform 配置网络安全（VPC、防火墙、SLB） (Configure network security (VPC, firewall, SLB))

> 这是一个**路径选择 skill**：帮你在多种实现方式之间做选择。具体操作请跳转到下方推荐的 detail skill。  
> This is a **routing skill**: it helps you pick the right approach. Once you've picked a path, jump to the recommended detail skill for step-by-step instructions.

## 我想做什么 (What You Want to Do)

你希望通过 Terraform 在阿里云上配置网络安全组件，包括创建 VPC 和子网（vSwitch）、设置负载均衡（SLB）、激活并管理云防火墙（Cloud Firewall）策略，或绑定 PrivateZone 解析端点。

**典型用户问题 (Typical User Questions)**:
- 如何用 Terraform 创建 VPC 和子网？
- Can I set up cloud firewall policies with Terraform?
- Terraform 怎么配置 SLB 负载均衡？

## 决策树 (Decision Tree)

按你的情况选择最合适的路径：

- **如果** 你需要配置 DNS 私有区域（PrivateZone）或精确控制防火墙策略的 `order` 和 `priority` → 使用 通过细粒度 API 资源管理安全策略 (跳转到 `skills/terraform/api/terraform-network/SKILL.md`)
- **如果** 你的目标是快速激活 Cloud Firewall 并设置基础的 Internet Border 访问控制策略（如 `acl_action`, `direction`, `proto`） → 使用 通过 CLI 驱动的防火墙策略管理 (跳转到 `skills/terraform/cli/terraform-network/SKILL.md`)
- **如果** 你需要构建完整网络架构（包含 `VPC`、`vSwitch`、`SLB`、EIP 和 Cloud Firewall）并依赖 `main.tf` 中的端到端示例 → 使用 通过场景化指南配置网络组件 (跳转到 `skills/terraform/guide/terraform-network/SKILL.md`)
- **否则 (default)** → 使用 **通过场景化指南配置网络组件**，因为它提供最完整的网络拓扑支持和 console + 代码双指引，适合大多数初次搭建场景。

## 路径对比 (Path Comparison)

| 路径 (Path) | 适合场景 (Best For) | 复杂度 (Complexity) | 需要写代码 (Code Required) | 自动化友好 (Automation) | 关键事实 (Key Fact) | 详细 Skill |
|------------|---------------------|---------------------|---------------------------|------------------------|---------------------|-----------|
| 通过场景化指南配置网络组件 | 适合需要从零搭建网络拓扑（如 VPC + SLB + 防火墙）的用户，提供端到端示例。 | medium | Yes | Yes | 不支持直接配置 PrivateZone 端点；要求 Terraform 0.12.28+ | `terraform/guide/terraform-network` |
| 通过 CLI 驱动的防火墙策略管理 | 适合聚焦于防火墙策略激活与基础配置的运维场景。 | low | Yes | Yes | 仅支持 Internet Border 策略，不支持 CEN 或 Express Connect 的 VPC 防火墙 | `terraform/cli/terraform-network` |
| 通过细粒度 API 资源管理安全策略 | 适合需要精确控制防火墙策略顺序、PrivateZone 绑定等高级网络功能的用户。 | high | Yes | Yes | PrivateZone 端点 (`alicloud_pvtz_resolver_endpoint`) 需要 2–6 个 `ip_configs` 以实现高可用 | `terraform/api/terraform-network` |

## 路径详解 (Path Details)

### 路径 1: 通过场景化指南配置网络组件

**适合 (Best For)**: 适合需要从零搭建网络拓扑（如 VPC + SLB + 防火墙）的用户，提供端到端示例。

**简要说明 (Brief Description)**: 此路径基于 `main.tf` 文件，结合 `terraform init`、`terraform plan` 和 `terraform apply` 命令，指导用户创建 `alicloud_vpc`、`alicloud_vswitch`、`alicloud_slb_load_balancer` 和 `alicloud_cloud_firewall_control_policy`。它还包含 Console > RDS > Instances > Manage Network Configurations 的导航指引，适用于 PostgreSQL 实例的网络配置。

**关键事实 (Key Facts)** — pulled from fact_card.facts:  
*(所有字段在 fact_card 中均为 null，故省略)*

**何时选这条路 (When to Use)**:
- User needs to build complete network topology from scratch (VPC + SLB + Firewall)
- User requires step-by-step console navigation guidance alongside Terraform code
- User is configuring multiple interconnected network components simultaneously

**何时不要选 (When NOT to Use)**:
- User only needs to manage firewall policies without other network components
- User requires fine-grained control over policy ordering or advanced PrivateZone features
- User wants minimal configuration focused solely on firewall activation

**已知限制 (Known Limitations)**:
- Requires pre-existing VPC and VSwitch for SLB creation
- Cloud Firewall configuration requires Terraform 0.12.28 or later
- RDS network configuration only applies to PostgreSQL instances
- Does not support direct configuration of PrivateZone endpoints through this guide path

**→ 详细操作 (Detailed Steps)**: See `skills/terraform/guide/terraform-network/SKILL.md`

### 路径 2: 通过 CLI 驱动的防火墙策略管理

**适合 (Best For)**: 适合聚焦于防火墙策略激活与基础配置的运维场景。

**简要说明 (Brief Description)**: 此路径聚焦于使用 `terraform init` 和 `terraform apply` 快速执行 `activate_cloud_firewall` 和 `configure_firewall_policy` 操作，配置基础的 Internet Border `access control policy`，包括 `acl_action`、`direction` 和 `proto` 参数。

**关键事实 (Key Facts)** — pulled from fact_card.facts:  
*(所有字段在 fact_card 中均为 null，故省略)*

**何时选这条路 (When to Use)**:
- User needs quick activation of Cloud Firewall with basic policy setup
- User focuses exclusively on Internet firewall policies without complex network topologies
- User requires minimal configuration for operational firewall management

**何时不要选 (When NOT to Use)**:
- User needs to configure VPC firewalls for CEN or Express Connect
- User requires precise control over policy priority ordering
- User needs to build complete network infrastructure including VPC and SLB

**已知限制 (Known Limitations)**:
- Limited to basic firewall policy configuration without advanced ordering capabilities
- Does not support VPC firewall creation for CEN or Express Connect scenarios
- Cannot manage address books or PrivateZone endpoints
- Requires pre-activation of Cloud Firewall service before policy configuration

**→ 详细操作 (Detailed Steps)**: See `skills/terraform/cli/terraform-network/SKILL.md`

### 路径 3: 通过细粒度 API 资源管理安全策略

**适合 (Best For)**: 适合需要精确控制防火墙策略顺序、PrivateZone 绑定等高级网络功能的用户。

**简要说明 (Brief Description)**: 此路径使用高阶 Terraform 资源如 `alicloud_cloud_firewall_control_policy_order`（用于设置 `order` 和 `priority`）和 `alicloud_pvtz_resolver_endpoint`（用于 PrivateZone Endpoint），要求传入 `acl_uuid`、`vpc_id`、`security_group_id` 和 `ip_configs` 列表。

**关键事实 (Key Facts)** — pulled from fact_card.facts:  
*(所有字段在 fact_card 中均为 null，故省略)*

**何时选这条路 (When to Use)**:
- User needs precise control over firewall policy priority ordering
- User requires PrivateZone endpoint configuration with specific IP and security group settings
- User is managing VPC firewalls for Enterprise Edition CEN with transit routers

**何时不要选 (When NOT to Use)**:
- User needs basic firewall activation without policy ordering requirements
- User lacks existing CEN or transit router infrastructure
- User wants simple end-to-end network setup without fine-grained API control

**已知限制 (Known Limitations)**:
- Requires existing CEN and transit router instances for VPC firewall configuration
- PrivateZone endpoint requires at least 2 and up to 6 IP configurations for high availability
- Policy ordering requires existing policy UUIDs to reference
- Complex setup with multiple prerequisite resources (VPC, vSwitch, CEN, transit router)

**→ 详细操作 (Detailed Steps)**: See `skills/terraform/api/terraform-network/SKILL.md`

## 路径对比维度说明 (Comparison Dimensions Explained)

- **功能覆盖范围**：指路径能配置的组件广度。例如，“场景化指南”覆盖 VPC/SLB/防火墙，而“CLI 驱动”仅限基础防火墙策略。
- **配置精细度**：指对策略参数的控制粒度。例如，“细粒度 API”支持 `order`/`priority` 和 `ip_configs`，而“CLI 驱动”无法控制策略顺序。
- **学习曲线**：由所需前置知识决定。“CLI 驱动”最简单（只需激活服务），“细粒度 API”最复杂（需理解 CEN、transit router 等概念）。
- **自动化集成能力**：三者均支持自动化（因都需代码），但“场景化指南”因依赖 console 导航，在纯 CI/CD 场景中可能需额外适配。

## 常见问题 (FAQ)

Q: 我应该用哪个路径开始？  
A: 如果你是首次搭建网络环境，建议从 **通过场景化指南配置网络组件** 开始，它提供 VPC、vSwitch、SLB 和 Cloud Firewall 的完整示例。如果你已有网络基础且只调策略，则选 CLI 或 API 路径。

Q: 如果我需要配置 PrivateZone Endpoint 但用了“场景化指南”路径，会怎样？  
A: 你会遇到限制：该路径 **不支持直接配置 PrivateZone 端点**。必须改用“细粒度 API 资源管理安全策略”路径，并使用 `alicloud_pvtz_resolver_endpoint` 资源。

Q: 如果我想控制防火墙策略的 `priority` 顺序，但选了“CLI 驱动的防火墙策略管理”，会怎样？  
A: 你将无法实现：该路径 **不支持策略排序**，也无法使用 `alicloud_cloud_firewall_control_policy_order` 或指定 `order` 字段。必须切换到 API 路径。

Q: “CLI 驱动”路径能否用于 CEN（云企业网）场景下的 VPC 防火墙？  
A: 不能。该路径 **不支持 VPC 防火墙创建 for CEN or Express Connect**。若涉及 CEN，必须使用“细粒度 API”路径并确保已有 transit router 实例。

Q: 使用“细粒度 API”路径时，PrivateZone Endpoint 的 `ip_configs` 有什么要求？  
A: 根据事实卡，`alicloud_pvtz_resolver_endpoint` 的 `ip_configs` **必须至少配置 2 个、最多 6 个 IP**，以满足高可用要求。

Q: 所有路径是否都需要运行 `terraform init` 和 `terraform apply`？  
A: 是的。所有三条路径都 **要求代码/CLI**，且必须执行 `terraform init` 初始化和 `terraform apply` 应用变更。

## 相关 Skill (Related Detail Skills)

- `skills/terraform/guide/terraform-network/SKILL.md` — 通过场景化指南配置网络组件
- `skills/terraform/cli/terraform-network/SKILL.md` — 通过 CLI 驱动的防火墙策略管理
- `skills/terraform/api/terraform-network/SKILL.md` — 通过细粒度 API 资源管理安全策略