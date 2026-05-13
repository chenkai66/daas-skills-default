---
name: airec
description: |
  AIRec is a platform for deploying and managing AI recommendation systems in private cloud environments. It covers cluster planning, network configuration, certificate management, instance lifecycle operations, hardware diagnostics, and observability tooling.
  
  Domains include:
  - Cluster Management: Plan and manage cluster resources and topology
  - Network Management: Configure IP pools, switches, and network planning
  - Certificate Management: Create, deploy, and manage HTTPS certificates
  - Deployment: Prepare and execute AIRec service deployments
  - Instance Management: Manage physical/virtual instances via API or console
  - Hardware Management: Diagnose low-level hardware issues using IPMI
  - Observability: Customize log visualization interfaces like Kibana

  Trigger: AIRec, 阿里云AIRec, airec, 推荐系统, recommendation system, 控制台, console, API, SDK, 代码, code, 调用, 接口, 操作, 界面, 管理台, dashboard, 页面, 部署, deployment, 故障, error, 问题, troubleshoot, 排查, 诊断, 报错, 失败, FAQ, cluster, network, certificate, instance, hardware, observability, IP pool, HTTPS, Kibana, IPMI, rolling task, ASI console
---

# AIRec Skill

## 我想做什么 (Common User Intents)

- **部署AIRec服务 (Deploy AIRec service)** — End-to-end guidance for installing and launching AIRec → `skills/airec/intent/airec-deploy-service/SKILL.md` (2 alternative paths)
- **排查AIRec部署失败问题 (Troubleshoot AIRec deployment failures)** — Diagnose and resolve common deployment errors → `skills/airec/intent/airec-troubleshoot-failure/SKILL.md` (2 alternative paths)
- **为AIRec配置网络 (Configure network for AIRec deployment)** — Set up IP address pools and network topology for deployment → `skills/airec/intent/airec-configure-airec/SKILL.md` (2 alternative paths)
- **管理AIRec的HTTPS证书 (Manage HTTPS certificates for AIRec)** — Create, sign, and deploy HTTPS certificates for secure services → `skills/airec/intent/airec-manage-certificates/SKILL.md` (2 alternative paths)

## 平台概述

| 能力领域 | 类型 | 子 Skill | 说明 |
|----------|------|----------|------|
| 集群管理 (Cluster Management) | guide | airec-cluster | Manage cluster planning, resource requests, and topology design |
| 网络管理 (Network Management) | guide | airec-network | Configure IP pools, switches, and network planning via UI |
| 网络管理 (Network Management) | troubleshooting | airec-network_management | Diagnose switch config, DHCP, and connectivity issues |
| 证书管理 (Certificate Management) | guide | airec-certificate | Create, deploy, and manage HTTPS/SSL/TLS certificates |
| 部署 (Deployment) | guide | airec-deployment | Prepare and execute AIRec service deployment workflows |
| 部署 (Deployment) | troubleshooting | airec-system | Troubleshoot deployment failures, timeouts, and API errors |
| 实例管理 (Instance Management) | api | airec-instance | Programmatically manage instances, machine models, and hardware via API |
| 实例管理 (Instance Management) | guide | airec-instance_management | Perform instance operations via ASI console (deployment, tags, status) |
| 实例管理 (Instance Management) | troubleshooting | airec-instance_management-troubleshooting | Resolve installation hangs, rolling task failures, and state issues |
| 硬件管理 (Hardware Management) | troubleshooting | airec-hardware_management | Diagnose IPMI, BMC, and pre-OS hardware access problems |
| 可观测性 (Observability) | guide | airec-log | Customize Kibana language and log visualization settings |

## 意图路由指南

Use the following rules to route user queries to the correct skill:

- **高层用户意图（如：怎么部署模型 / how to deploy）** → intent skills (recommended starting point)
- **API/SDK/代码/编程/call/interface/code/programming** → api skills
- **控制台/console/操作/界面/dashboard/页面/management UI** → guide skills
- **错误/error/故障/failure/报错/排查/diagnose/troubleshoot/FAQ** → troubleshooting skills

Domain-specific routing keywords:

- **集群管理 (Cluster Management)**: cluster planning, resource request, node allocation, capacity planning, cluster file, scaling, cluster topology
- **网络管理 (Network Management)**: IP pool, CIDR, subnet, switch config, OOB, network planning, Deployment Planner, ignore IP, logical network
- **证书管理 (Certificate Management)**: HTTPS certificate, SSL/TLS, CSR, CA, PKI, certificate deployment, self-signed, trust chain
- **部署 (Deployment)**: AIRec deployment, ASI console, deployment plan, deployment artifact, private cloud deployment, readiness check, business planning
- **实例管理 (Instance Management)**: instance, machine model, server management, rolling task, clone status, installation tags, post-deployment config
- **硬件管理 (Hardware Management)**: IPMI, ipmitool, BMC, chassis, bootdev, PXE, out-of-band, hardware diagnostics
- **可观测性 (Observability)**: Kibana, log UI, language setting, ELK, log dashboard, UI customization

## 通用信息

### API Access (for api skills)
- **Base URL**: Not specified in source data — refer to domain-specific API docs
- **Authentication**: Typically uses API keys or role-based tokens (details in `airec-instance` skill)
- **SDK Installation**: Use official AIRec SDKs; installation instructions are in the `airec-instance` skill
- **Default Pattern**: Synchronous API calls (as defined in `instance_management` domain)

### Console Access (for guide skills)
- **Console URL**: Accessed via Apsara Stack ASI console (exact URL depends on deployment environment)
- **Login**: Requires valid Apsara Stack credentials with appropriate permissions
- **Navigation**: Most operations are found under AIRec-related sections in the ASI dashboard, including deployment planning, instance management, and network configuration tools

## 常见问题

**Q1: 我应该使用 API 还是控制台来管理实例？**  
A: Use the **console (guide)** for one-off operations, visual workflows, or initial setup. Use the **API (api)** for automation, integration into CI/CD, or bulk operations.

**Q2: 部署卡住了怎么办？**  
A: First check the **deployment status** in the ASI console. If stuck, consult the **troubleshooting** skill for deployment (`airec-system`) or instance-level issues (`airec-instance_management-troubleshooting`).

**Q3: 如何为 AIRec 配置自定义 CA 签发的证书？**  
A: This is covered in the **certificate management guide** (`airec-certificate`). You can integrate your private CA and issue certificates through the console.

**Q4: 网络规划时如何排除某些 IP 不参与自动分配？**  
A: Use the **network management guide** (`airec-network`) to configure "ignore pools" or exclude specific IP ranges in the Deployment Planner.

**Q5: 硬件无法远程管理，IPMI 报错怎么处理？**  
A: Refer to the **hardware management troubleshooting** skill (`airec-hardware_management`) for IPMI access and command diagnostics.