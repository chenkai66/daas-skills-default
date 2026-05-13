---
name: ecs
description: |
  Elastic Compute Service (ECS) provides scalable virtual machines in the cloud. This skill covers all ECS capabilities across multiple domains:
  - Instance Management: create, configure, and manage ECS instances via console or API.
  - Disaster Recovery: manage asynchronous disk replication, consistency groups, failover, and drills.
  - Billing & Subscription: handle renewal, release, billing methods, and cost-related issues.
  - Snapshot Management: configure automatic snapshot policies and manage snapshot-consistent groups.
  - Monitoring: view instance and organization-level metrics and set thresholds.
  - Cloud Assistant: execute remote commands, transfer files, and manage terminal sessions via API.
  - System Security: configure security groups, ENIs, and troubleshoot OS-level security issues.
  - Database Management: deploy and troubleshoot databases like MySQL on ECS.
  - Resource Discovery: query regions, zones, quotas, inventory, and instance recommendations.
  - Resource Tagging: manage and query resource tags via API.
  - Network Monitoring: diagnose and optimize network performance.
  - Instance User Interface: resolve desktop environment issues (e.g., GNOME).
  Includes routing to api (for code/SDK), guide (for console/UI), and troubleshooting (for errors/FAQ) skills.
  Trigger: ecs, elastic compute service, 实例, instance, 容灾, disaster recovery, 复制, replication, 计费, billing, 快照, snapshot, 监控, monitoring, 云助手, cloud assistant, 安全组, security group, 数据库, database, 地域, region, 标签, tag, 控制台, console, API, SDK, 代码, code, 调用, 接口, 操作, 管理, 问题, error, FAQ, 排查, 故障, 报错, 演练, failover, RPO, RTO, 镜像, image, 磁盘, disk, 密钥对, key pair, RAM角色, RAM role, VNC, 远程桌面, RDP, SSH, SELinux, GNOME, 带宽, bandwidth, 配额, quota, 库存, inventory, 推荐, recommend
---

# ECS Skill

## 我想做什么 (Common User Intents)

- **管理ECS实例的生命周期 (Manage ECS instance lifecycle (start/stop/delete/etc.))** — Start, stop, restart, or delete ECS instances → `skills/ecs/intent/ecs-manage-lifecycle/SKILL.md` (2 alternative paths)
- **排查和修复远程连接问题 (Troubleshoot and fix remote access to ECS instances)** — Fix SSH, RDP, or VNC connection failures → `skills/ecs/intent/ecs-troubleshoot-access/SKILL.md` (3 alternative paths)
- **配置ECS数据保护策略 (Configure data protection for ECS (snapshots & disaster recovery))** — Set up automatic snapshots or cross-region disaster recovery → `skills/ecs/intent/ecs-configure-protection/SKILL.md` (2 alternative paths)
- **在ECS上管理数据库（如MySQL） (Manage databases (e.g., MySQL) deployed on ECS instances)** — Reset passwords, change data directories, or fix permissions → `skills/ecs/intent/ecs-manage-ecs/SKILL.md` (2 alternative paths)

## 平台概述

| 能力领域 | 类型 | 子 Skill | 说明 |
|----------|------|----------|------|
| 容灾复制 (Disaster Recovery) | api | ecs-disaster-recovery | 管理云盘异步复制对和复制组，支持容灾演练、故障切换等操作。 |
| 计费与订阅管理 (Billing and Subscription Management) | troubleshooting | ecs-billing | 解决欠费、释放、退订及续费相关问题。 |
| 实例管理 (Instance Management) | guide | ecs-instance | 通过控制台创建、启动、停止、连接、配置ECS实例及管理磁盘、镜像、密钥等资源。 |
| 实例管理 (Instance Management) | troubleshooting | ecs-system | 排查操作系统内部问题，如内核、服务、性能、文件修复等。 |
| 快照管理 (Snapshot Management) | guide | ecs-snapshot | 在控制台管理自动快照策略和快照一致性组。 |
| 快照管理 (Snapshot Management) | api | ecs-storage | 通过API管理专用块存储集群等存储资源。 |
| 监控管理 (Monitoring Management) | guide | ecs-monitoring | 查看实例和组织监控数据，配置告警阈值。 |
| 云助手 (Cloud Assistant) | api | ecs-cloud-assistant | 通过API远程执行命令、传输文件、管理终端会话。 |
| 云助手 (Cloud Assistant) | troubleshooting | ecs-remote | 解决远程桌面（RDP/VNC）连接错误和协议问题。 |
| 系统安全 (System Security) | guide | ecs-network | 管理安全组、弹性网卡、IP地址和VNC证书。 |
| 系统安全 (System Security) | troubleshooting | ecs-security | 排查SELinux、防火墙、SSH等安全配置导致的问题。 |
| 数据库管理 (Database Management) | guide | ecs-license | 管理微软许可证、软件保障和许可移动性。 |
| 数据库管理 (Database Management) | troubleshooting | ecs-database | 解决MySQL密码重置、数据目录变更、权限等问题。 |
| 实例用户界面 (Instance User Interface) | troubleshooting | ecs-desktop | 修复GNOME等桌面环境显示或功能异常。 |
| 网络监控 (Network Monitoring) | troubleshooting | ecs-network_monitoring | 诊断带宽、延迟、丢包等网络性能问题。 |
| 资源发现 (Resource Discovery) | api | ecs-resource-query | 查询地域、可用区、配额、库存和实例规格推荐。 |
| 资源标签 (Resource Tagging) | api | ecs-tag | 查询已绑定标签的资源列表。 |

## 意图路由指南

- **高层用户意图（如：怎么部署模型 / how to deploy）** → intent skills (recommended starting point)
- **API/SDK/代码/编程/code/programming/调用/接口** → api skills
- **控制台/操作/console/界面/管理台/dashboard/页面** → guide skills
- **问题/错误/FAQ/排查/诊断/故障/解决/报错/失败** → troubleshooting skills

Domain-specific routing keywords:
- **容灾复制 (Disaster Recovery)**: 容灾, disaster recovery, 复制, replication, 异步复制, async replication, 故障切换, failover, 演练, drill, 一致性组, consistency group, RPO, RTO, 从盘, secondary disk, 反向复制, reprotect
- **计费与订阅管理 (Billing and Subscription Management)**: 欠费, 释放, 退订, 续费, 计费方式, 账单, 费用, 价格, 折扣, 优惠, 资源包, 预留实例, 按量付费, 包年包月, 自动续费, 到期释放, 退款
- **实例管理 (Instance Management)**: ECS实例, 创建实例, 启动实例, 停止实例, 重启实例, 删除实例, 修改实例, 实例属性, 实例类型, 实例回收站, 实例密码, 实例连接, 实例监控, 磁盘, 镜像, 密钥对, RAM角色, 云助手, 快照, GuestOS, 内核, 服务, 性能调优, 日志分析, 系统更新
- **快照管理 (Snapshot Management)**: 自动快照, 快照策略, 创建快照策略, 删除快照策略, 修改快照策略, 应用快照策略, 快照一致性组
- **监控管理 (Monitoring Management)**: 监控, 告警, 实例监控, 组织监控, 监控指标, 阈值配置, 资源优化
- **云助手 (Cloud Assistant)**: 云助手, cloud assistant, 命令, command, run command, 文件传输, file transfer, 终端会话, terminal session, 远程桌面, RDP, VNC, Workbench
- **系统安全 (System Security)**: 安全组, 防火墙, SELinux, SSH安全, 加密, 认证, 授权, 审计, 弹性网卡, ENI, IP地址, IPv6, VNC证书
- **数据库管理 (Database Management)**: MySQL, 数据库, 密码重置, 数据目录, 权限问题, 部署, 配置, 连接, 性能, 微软许可证, 软件保障, 许可移动性
- **实例用户界面 (Instance User Interface)**: GNOME, 桌面, 任务栏, 顶部栏, UI, 图形界面, 显示问题, 分辨率, 多显示器
- **网络监控 (Network Monitoring)**: 网络性能, 带宽, 延迟, 吞吐量, 丢包, 抖动, QoS, iperf, netperf, mtr, traceroute
- **资源发现 (Resource Discovery)**: 地域, regions, 可用区, zones, 配额, quota, 库存, inventory, 推荐, recommend, describe, list, query
- **资源标签 (Resource Tagging)**: 标签, tag, resource tag, 绑定, 分类, 组织

## 通用信息

### API Information
- **Base URL**: All ECS APIs are served via standard Alibaba Cloud endpoints (e.g., `ecs.<region>.aliyuncs.com`).
- **Authentication**: Use AccessKey ID and AccessKey Secret with Signature Version 1.0 or later.
- **Environment Variables**: Set `ALIBABA_CLOUD_ACCESS_KEY_ID` and `ALIBABA_CLOUD_ACCESS_KEY_SECRET` for SDKs.
- **SDK Installation**: Install official Alibaba Cloud SDKs via package managers (e.g., `pip install alibabacloud_ecs20140526` for Python).

### Console Information
- **Console URL**: https://ecs.console.aliyun.com/
- **Login**: Use your Alibaba Cloud account or RAM user credentials.
- **Navigation**: Use the left-side menu to access instances, disks, images, security groups, snapshots, monitoring, etc.
- **Common Patterns**: Most operations follow a "list → select → action" flow (e.g., select instances → click "Start").

## 常见问题

**Q: 我应该使用API还是控制台？**  
A: 使用控制台进行一次性或探索性操作；使用API/SDK实现自动化、批量操作或集成到应用程序中。

**Q: 如何获取API调用所需的AccessKey？**  
A: 在阿里云控制台 > 用户中心 > 安全信息 中创建或查看AccessKey。建议为生产环境使用RAM角色而非主账号密钥。

**Q: 控制台看不到某些资源怎么办？**  
A: 检查当前地域/可用区是否正确，并确认账号具备相应资源的查看权限（通过RAM策略控制）。

**Q: 遇到错误时该查哪个技能？**  
A: 若涉及代码/API调用错误 → 查api技能；若控制台操作失败 → 查guide技能；若系统内部报错（如SSH连不上、服务崩溃）→ 查troubleshooting技能。

**Q: 如何快速找到容灾或快照相关功能？**  
A: 容灾复制（跨地域）属于“容灾复制”域；本地自动备份属于“快照管理”域。前者用于灾难恢复，后者用于日常数据保护。