---
name: alinux
description: |
  Alibaba Cloud Linux is a Linux distribution optimized for cloud environments, offering enhanced performance, security, and compatibility on Alibaba Cloud infrastructure. It supports comprehensive management of ECS instances, system configuration, kernel tuning, AI model deployment, container orchestration, networking, storage, and compliance. This entry skill routes users to domain-specific skills based on intent and interaction type.
  
  Domains include: Instance Management, System Management, Kernel Management, Process Analysis, System Monitoring & Diagnosis, Networking, Storage, Security & Compliance, AI Computing, Container Management, Cluster Management, Memory Management, System Performance Optimization, Development Tools, Compatibility Certification, and OS Certification.

  Trigger: Alibaba Cloud Linux, alinux, alinux2, alinux3, alinux4, ECS, 实例, instance, 镜像, image, 内核, kernel, 安全, security, 合规, compliance, AI, 模型, model, 容器, container, Pod, 网络, network, 存储, storage, 性能, performance, 监控, monitoring, 诊断, diagnosis, 控制台, console, CLI, 命令, command, API, SDK, 代码, code, 错误, error, 问题, troubleshoot, FAQ, 迁移, migration, 部署, deploy, 管理, manage
---

# Alibaba Cloud Linux Skill

## 我想做什么 (Common User Intents)

- **部署AI模型用于推理或训练 (Deploy AI models for inference or training)** — Deploy Qwen, ChatGLM, DeepSeek, or other models on GPU/Intel TDX → `skills/alinux/intent/alinux-deploy-model/SKILL.md` (3 alternative paths)
- **诊断和解决系统性能问题 (Diagnose and resolve system performance issues)** — Investigate high CPU, memory, I/O, or load issues → `skills/alinux/intent/alinux-troubleshoot-performance/SKILL.md` (3 alternative paths)
- **管理ECS实例的创建、配置与维护 (Manage ECS instance creation, configuration, and maintenance)** — Create, migrate, secure, or batch-deploy instances → `skills/alinux/intent/alinux-manage-lifecycle/SKILL.md` (3 alternative paths)
- **配置系统安全策略与合规基线 (Configure system security policies and compliance baselines)** — Set up MLPS 2.0, subscribe to CVEs, meet level-3 compliance → `skills/alinux/intent/alinux-configure-compliance/SKILL.md` (2 alternative paths)

## 平台概述

| 能力领域 | 类型 | 子 Skill | 说明 |
|----------|------|----------|------|
| 实例管理 (Instance Management) | guide | alinux-instance | Manage ECS instances, custom images, security-hardened deployments, and system administration |
| 实例管理 (Instance Management) | troubleshooting | alinux-instance_management | Troubleshoot instance startup failures, kernel crashes, OOM, and hotfix issues |
| 实例管理 (Instance Management) | cli | alinux-instance_management-cli | Perform migrations and system operations via command line (e.g., CentOS to Alibaba Cloud Linux) |
| 实例管理 (Instance Management) | api | alinux-instance_management-api | Programmatically configure cgroup scheduling and other kernel features |
| 系统管理 (System Management) | guide | alinux-system | Use OS console, configure startup scripts, kdump, and OOM diagnostics |
| 系统管理 (System Management) | troubleshooting | alinux-system_management | Resolve kernel crashes, time sync, memory leaks, systemd errors, and file system issues |
| 系统管理 (System Management) | cli | alinux-system_management-cli | Switch cgroup versions, install curl, clear caches via terminal commands |
| 内核管理 (Kernel Management) | guide | alinux-kernel | Upgrade/downgrade kernel versions and apply live patches |
| 内核管理 (Kernel Management) | troubleshooting | alinux-kernel_management | Fix NVIDIA driver incompatibility, live patching errors, and kernel stats anomalies |
| 进程分析 (Process Analysis) | guide | alinux-process | Trace and analyze process hotspots using console tools |
| 系统监控与诊断 (System Monitoring and Diagnosis) | guide | alinux-monitoring | Monitor health, profile GPU/Java workloads, and run quick diagnostics |
| 系统监控与诊断 (System Monitoring and Diagnosis) | troubleshooting | alinux-system_monitoring | Diagnose abnormal load, softirq latency, and general system issues |
| 网络管理与性能 (Networking and Performance) | guide | alinux-network | Configure IPv6, XPS, policy routing, DNS, and NIC settings |
| 网络管理与性能 (Networking and Performance) | troubleshooting | alinux-networking | Troubleshoot packet loss, BBR congestion, NFS mounts, and SMC issues |
| 存储与文件系统 (Storage and File Systems) | troubleshooting | alinux-storage | Resolve Ext4/FAT/NFS errors, disk space discrepancies, and readahead issues |
| 安全与合规 (Security and Compliance) | guide | alinux-security | Configure MLPS baselines, CVE subscriptions, confidential containers, and access control |
| 安全与合规 (Security and Compliance) | troubleshooting | alinux-system-security | Handle kernel integrity check errors |
| AI计算与模型部署 (AI Computing and Model Deployment) | guide | alinux-ai | Deploy Qwen, DeepSeek, and private models on NVIDIA/Intel with vLLM or TDX |
| 容器管理 (Container Management) | guide | alinux-container | Diagnose Pods and run PyTorch training in ACK with AC2 images |
| 容器管理 (Container Management) | troubleshooting | alinux-container_management | Fix Pod init failures and GPU access in containers |
| 集群管理 (Cluster Management) | guide | alinux-cluster | Manage ACK clusters: GPU topology, canary deployments, RBAC |
| 集群管理 (Cluster Management) | troubleshooting | alinux-cluster_management | Perform node health checks and cluster diagnostics |
| 内存管理 (Memory Management) | guide | alinux-memory | Perform full-spectrum memory analysis and OOM/slab diagnostics |
| 系统性能优化 (System Performance Optimization) | guide | alinux-performance | Configure readahead, zombie Memcg reclaim, and Deb component tuning |
| 系统性能优化 (System Performance Optimization) | troubleshooting | alinux-system_performance | Resolve known performance-related system issues |
| 开发工具 (Development Tools) | guide | alinux-compiler | Install and use Alibaba Cloud Compiler for C++ applications |
| 兼容性认证 (Compatibility Certification) | guide | alinux-compatibility | Submit software compatibility certification requests |
| 操作系统认证 (OS Certification) | guide | alinux-os-adaptation | Submit server OS adaptation certification |

## 意图路由指南

- **高层用户意图（如：怎么部署模型 / how to deploy）** → intent skills (recommended starting point)
- **API/SDK/代码/编程/code/programming/调用/接口** → api skills
- **控制台/console/操作/界面/dashboard/管理台/页面** → guide skills
- **CLI/命令/command/terminal/命令行/flag/option** → cli skills
- **错误/error/问题/故障/报错/失败/排查/诊断/FAQ/troubleshoot** → troubleshooting skills

Domain-specific trigger keywords:
- **实例管理**: ECS, 实例, 镜像, 自定义镜像, 安全加固, 内核热修复, 批量创建, hostname, 磁盘分区, 迁移, CentOS, 部署, 组件管理
- **系统管理**: OOM, kdump, 启动脚本, SysOM, 系统负载, dentry, slab, 时间同步, systemd, 文件系统
- **内核管理**: kernel, 内核, 升级, 降级, 热补丁, livepatch, NVIDIA驱动
- **进程分析**: 进程, 热点, 追踪, profiling
- **系统监控**: 监控, 健康, PSI, GPU诊断, Java内存, 快速诊断, 告警
- **网络管理**: IPv6, XPS, 策略路由, DNS, NetworkManager, 丢包, 抖动, BBR, SMC
- **存储**: Ext4, FAT, NFS, OverlayFS, inode, df/du, 磁盘空间, readahead
- **安全合规**: MLPS, 等保, CVE, 机密容器, Inclavare, 远程证明, 基线检查
- **AI计算**: Qwen, ChatGLM, DeepSeek, vLLM, Intel TDX, NVIDIA GPU, 推理, 训练
- **容器/集群**: Pod, ACK, AC2, RBAC, GPU拓扑, 金丝雀部署, 节点健康

## 通用信息

### Console Access (Guide Skills)
- **Console URL**: Log in to the [Alibaba Cloud Console](https://home.console.aliyun.com/)
- **Navigation**: Go to **ECS** > **Instances** or **Alibaba Cloud Linux** service pages for OS-specific dashboards like SysOM.
- **Permissions**: Ensure your RAM user has appropriate permissions for ECS, VPC, and security services.

### API & SDK (API Skills)
- **Authentication**: Use AccessKey ID and Secret (via environment variables `ALIBABA_CLOUD_ACCESS_KEY_ID`, `ALIBABA_CLOUD_ACCESS_KEY_SECRET`) or instance RAM roles.
- **Base Endpoints**: APIs are typically served through standard Alibaba Cloud product endpoints (e.g., ECS API: `ecs.{region}.aliyuncs.com`).
- **SDK Installation**: Install official Alibaba Cloud SDKs (Python, Java, Go, etc.) from [Alibaba Cloud SDK Center](https://github.com/aliyun).

### CLI Usage (CLI Skills)
- Common tools: `yum`, `rpm`, `ossutil`, `terraform`, and OS-native utilities (`drop_caches`, `cgroup` commands).
- Run commands directly in the terminal of your Alibaba Cloud Linux instance.

## 常见问题

**Q1: 我应该使用控制台、CLI 还是 API？**  
A: Use the **console** for one-off tasks or visual workflows; **CLI** for scripting or automation on the instance itself; **API/SDK** for integrating Alibaba Cloud Linux management into external applications.

**Q2: 如何开始部署AI模型？**  
A: Start with the intent skill “部署AI模型用于推理或训练” — it guides you through options for Qwen, DeepSeek, and hardware-specific deployments (NVIDIA/Intel).

**Q3: 遇到系统崩溃或无法启动怎么办？**  
A: Route to **troubleshooting** skills under *实例管理* or *系统管理*. Check for OOM, kernel panics, or failed updates. Use SysOM or kdump if configured.

**Q4: 如何满足等保三级或MLPS合规要求？**  
A: Use the *安全与合规* **guide** skill to configure baselines, or start with the intent “配置系统安全策略与合规基线”.

**Q5: CentOS 迁移到 Alibaba Cloud Linux 有哪些方式？**  
A: You can migrate via **CLI** (using provided scripts), or create new instances from Alibaba Cloud Linux images (**guide**). See the *实例管理* domain for both approaches.