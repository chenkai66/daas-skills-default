---
name: terraform
description: |
  Terraform is an infrastructure as code (IaC) tool that enables users to safely and predictably create, change, and improve cloud infrastructure through declarative configuration files. This skill covers multiple domains including infrastructure management, container orchestration, database management, network security, identity and access management, security services, event management, application deployment, resource management, operation orchestration, monitoring and alerting, data services, enterprise governance, and machine learning.

  Domains include:
  - Infrastructure Management: Modules, dependencies, provisioning, and configuration
  - Container Orchestration: Kubernetes (ACK), Docker, and container deployments
  - Database Management: RDS, MongoDB, PostgreSQL instances, accounts, backups
  - Network Security: VPC, SLB, CDN, firewall, PrivateZone
  - Identity and Access Management: RAM roles/users/groups, Cloud SSO
  - Security: KMS keys, secrets, access policies
  - Event Management: EventBridge, ActionTrail
  - Application Deployment: Django, GitLab, WordPress, BT-Panel
  - Resource Management: ECS, OSS, NAS, Tablestore, auto-scaling
  - Operation Orchestration: OOS templates, executions, applications
  - Monitoring and Alerting: Log Service (SLS), CloudMonitor alerts
  - Data Services: DTS synchronization, Kafka topics
  - Enterprise Governance: Service Catalog, DMS user/permission management
  - Machine Learning: PAI experiments, datasets, services

  Trigger keywords span CLI commands, console operations, API/SDK usage, and high-level intents like "deploy", "configure", or "manage".

  Trigger: Terraform, terraform, 基础设施, infrastructure, 模块, module, 配置, configuration, 部署, deploy, 管理, manage, 创建, create, 控制台, console, CLI, 命令行, command, terminal, API, SDK, 代码, code, 接口, 调用, 编程, automation, provision, resource, VPC, RDS, ACK, Kubernetes, RAM, KMS, OOS, DTS, ECS, OSS, SLB, CDN, firewall, security, database, container, application, monitoring, alert, event, governance, machine learning, 机器学习, 安全, 网络, 数据库, 容器, 应用, 监控, 事件, 治理
---

# Terraform Skill

## 我想做什么 (Common User Intents)

- **管理数据库实例（创建、配置、备份） (Manage database instances (create, configure, backup))** — Create and manage RDS/PostgreSQL/MongoDB instances → `skills/terraform/intent/terraform-manage-instances/SKILL.md` (2 alternative paths)
- **配置网络安全（VPC、防火墙、SLB） (Configure network security (VPC, firewall, SLB))** — Set up VPCs, firewalls, load balancers → `skills/terraform/intent/terraform-configure-security/SKILL.md` (3 alternative paths)
- **管理身份与访问权限（RAM、SSO、DMS） (Manage identity and access (RAM, SSO, DMS))** — Manage RAM users, Cloud SSO, DMS permissions → `skills/terraform/intent/terraform-manage-access/SKILL.md` (3 alternative paths)
- **以模块化方式管理基础设施 (Manage infrastructure as code with modules)** — Reuse configurations via Terraform modules → `skills/terraform/intent/terraform-manage-code/SKILL.md` (2 alternative paths)

## 平台概述

| 能力领域 | 类型 | 子 Skill | 说明 |
|----------|------|----------|------|
| 基础设施管理 (Infrastructure Management) | guide | terraform-infrastructure | 使用 Terraform 管理和编排云基础设施资源，包括模块化配置、依赖管理和自动化部署。 |
| 基础设施管理 (Infrastructure Management) | cli | terraform-infrastructure_management | 使用 Terraform CLI 命令（如 init, plan, apply）管理基础设施。 |
| 容器编排 (Container Orchestration) | guide | terraform-container | 使用 Terraform 创建和管理 Kubernetes 集群及容器化应用部署。 |
| 数据库管理 (Database Management) | guide | terraform-database | 通过控制台操作管理数据库实例、账户、备份等。 |
| 数据库管理 (Database Management) | api | terraform-database_management | 通过 API/SDK/代码创建和管理数据库资源。 |
| 网络安全 (Network Security) | guide | terraform-network | 配置 VPC、SLB、CDN、防火墙等网络组件。 |
| 网络安全 (Network Security) | cli | terraform-network_security | 使用 CLI 配置防火墙策略、VPC 等。 |
| 网络安全 (Network Security) | api | terraform-network_security-api | 通过代码调用 API 管理 PrivateZone、CDN、防火墙策略。 |
| 身份和访问管理 (Identity and Access Management) | guide | terraform-iam | 管理 RAM 用户、角色、用户组及 Cloud SSO 集成。 |
| 身份和访问管理 (Identity and Access Management) | cli | terraform-identity_and_access_management | 使用 CLI 创建服务关联角色等 IAM 资源。 |
| 安全 (Security) | guide | terraform-security | 管理 KMS 密钥、AAP、IP 访问控制等安全功能。 |
| 安全 (Security) | api | terraform-security-api | 通过 API 创建 KMS 实例、密钥等。 |
| 事件管理 (Event Management) | guide | terraform-eventbus | 管理事件总线和 ActionTrail 跟踪。 |
| 事件管理 (Event Management) | api | terraform-event | 通过 API 创建事件源、规则、ActionTrail 跟踪。 |
| 应用部署 (Application Deployment) | guide | terraform-app | 部署 Django、GitLab、BT-Panel 等 Web 应用。 |
| 资源管理 (Resource Management) | guide | terraform-resource | 管理 ECS、RDS、OSS、NAS 等云资源及自动伸缩。 |
| 资源管理 (Resource Management) | api | terraform-elastic | 通过 API 管理 ECS、RDS 实例及部署集。 |
| 资源管理 (Resource Management) | cli | terraform-storage | 使用 CLI 管理 OSS 存储桶。 |
| 运维编排 (Operation Orchestration) | api | terraform-oos | 通过 API 管理 OOS 应用、执行和模板。 |
| 监控与告警 (Monitoring and Alerting) | guide | terraform-log | 配置日志收集、告警规则和通知渠道。 |
| 数据服务 (Data Services) | guide | terraform-kafka | 管理 Kafka 主题和 SASL 用户权限。 |
| 数据服务 (Data Services) | api | terraform-data | 通过 API 创建 DTS 同步实例。 |
| 数据服务 (Data Services) | cli | terraform-data_services | 使用 CLI 创建 DTS 同步实例。 |
| 企业治理 (Enterprise Governance) | guide | terraform-user | 创建 RAM 登录配置等用户管理操作。 |
| 企业治理 (Enterprise Governance) | api | terraform-catalog | 管理服务目录、DMS 用户和权限模板。 |
| 机器学习 (Machine Learning) | api | terraform-ml | 创建 PAI 实验、数据集和服务。 |

## 意图路由指南

- **高层用户意图（如：怎么部署模型 / how to deploy）** → intent skills (recommended starting point)
- **API/SDK/代码/编程/code/programming/interface/调用** → api skills
- **控制台/操作/console/界面/dashboard/管理台/页面** → guide skills
- **CLI/命令/command/terminal/命令行/flag/option** → cli skills
- **错误/问题/诊断/FAQ/troubleshooting/debugging** → troubleshooting skills (not listed here but may exist)

Domain-specific routing keywords:
- **基础设施管理**: Terraform, module, dependency, count, for_each, output, template, upgrade, install_terraform, terraform_debugging
- **容器编排**: ACK, Kubernetes, k8s, Docker, cluster, node pool, serverless, deployment, registry
- **数据库管理**: RDS, PostgreSQL, MongoDB, account, backup, replica, sharding, pg_hba.conf, readonly
- **网络安全**: VPC, SLB, CDN, DCDN, EIP, PrivateZone, firewall, access control, policy, security
- **身份和访问管理**: RAM, Cloud SSO, role, user, group, permission, accesskey, identity
- **安全**: KMS, key, secret, AAP, encryption, decryption, compliance, security center
- **事件管理**: event bus, ActionTrail, event-driven, logging, notification, trail
- **应用部署**: Django, GitLab, WordPress, BT-Panel, Nginx, uWSGI, web application
- **资源管理**: ECS, OSS, NAS, Tablestore, Hologres, Elasticsearch, RabbitMQ, auto scaling, spot instance
- **运维编排**: OOS, orchestration, template, execution, application
- **监控与告警**: SLS, Logtail, CloudMonitor, alert, DingTalk, webhook, metric, threshold
- **数据服务**: DTS, synchronization, Kafka, topic, consumer group, SASL
- **企业治理**: service catalog, portfolio, DMS, authority template, proxy access
- **机器学习**: PAI, experiment, dataset, machine learning

## 通用信息

### Console Access (Guide Skills)
- Access the Alibaba Cloud Console at [https://home.console.aliyun.com](https://home.console.aliyun.com)
- Log in with your Alibaba Cloud account or RAM user credentials
- Navigate to specific services (e.g., VPC, RDS, ACK) via the product menu
- Most Terraform guide operations mirror console workflows for resource creation and management

### API & CLI Setup (API/CLI Skills)
- **Terraform Installation**: Download from [https://developer.hashicorp.com/terraform/install](https://developer.hashicorp.com/terraform/install)
- **Alibaba Cloud Provider**: Configure using `alicloud` provider with AccessKey credentials
- **Authentication**: Set environment variables `ALICLOUD_ACCESS_KEY` and `ALICLOUD_SECRET_KEY`
- **Region Configuration**: Specify region via `region` argument in provider block
- **CLI Commands**: Common commands include `terraform init`, `plan`, `apply`, `destroy`, `state`, `workspace`

## 常见问题

**Q: 我应该使用控制台（guide）还是 API/代码（api）来管理资源？**  
A: Use **guide** for one-off tasks, exploration, or UI-based workflows. Use **api** for automation, CI/CD integration, or repeatable infrastructure-as-code patterns.

**Q: 如何开始使用 Terraform？**  
A: First install Terraform CLI, then configure the Alibaba Cloud provider with your credentials. Start with simple resources like VPC or ECS, and use modules for reusability.

**Q: Terraform CLI 和控制台操作有什么区别？**  
A: CLI (`terraform apply`) executes declarative configurations, while console operations are imperative clicks. CLI enables version control, collaboration, and auditability.

**Q: 遇到 Terraform 错误怎么办？**  
A: Check state file integrity, validate syntax with `terraform validate`, and use `terraform console` for debugging. For provider-specific issues, consult Alibaba Cloud Terraform documentation.

**Q: 是否所有服务都同时支持 API 和控制台操作？**  
A: Most core services (ECS, VPC, RDS) support both. Some newer or specialized features may only be available via API or CLI initially. Refer to the domain table above for coverage.