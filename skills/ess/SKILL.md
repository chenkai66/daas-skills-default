---
name: ess
description: |
  Auto Scaling (ESS) enables automatic adjustment of computing resources based on demand, supporting ECS and ECI instances. It covers core features like scaling groups, rules, scheduled/event-triggered tasks, lifecycle hooks, instance refresh, monitoring, event notifications, resource tagging, Kubernetes integration, cost estimation, and security/authentication. Domains include instance management, auto scaling logic, monitoring, event notification, resource tagging, Kubernetes deployment, cost estimation, and security/auth.
  Trigger: Auto Scaling, ESS, 自动伸缩, 伸缩组, scaling group, 实例管理, instance management, 资源标签, resource tagging, Kubernetes, 容器服务, 成本估算, cost estimation, 监控, monitoring, 事件通知, event notification, 安全认证, security authentication, API, SDK, 代码, code, 控制台, console, 问题排查, troubleshooting, 错误, error, FAQ, 权限, permissions, 扩缩容, scale in/out
---

# Auto Scaling Skill

## 我想做什么 (Common User Intents)

- **创建自动伸缩组 (Create an Auto Scaling group)** — Set up a new scaling group with launch configurations → `skills/ess/intent/ess-create-group/SKILL.md` (2 alternative paths)
- **配置自动扩缩容触发规则 (Configure scaling triggers (scheduled or event-based))** — Define when and how scaling occurs using time or metrics → `skills/ess/intent/ess-configure-triggers/SKILL.md` (3 alternative paths)
- **管理伸缩组内的实例状态 (Manage instances within a scaling group)** — Protect, add, remove, or set standby status for instances → `skills/ess/intent/ess-manage-instances/SKILL.md` (2 alternative paths)
- **配置自动伸缩的访问权限 (Set up access control for Auto Scaling)** — Grant RAM users or roles permissions to manage Auto Scaling resources → `skills/ess/intent/ess-setup-ess/SKILL.md` (2 alternative paths)

## 平台概述

| 能力领域 | 类型 | 子 Skill | 说明 |
|----------|------|----------|------|
| 实例管理 (Instance Management) | api | ess-instance | Manage scaling groups, instances, configurations, lifecycle hooks, and scaling activities via API |
| 实例管理 (Instance Management) | guide | ess-instance_management | Perform all instance and scaling group operations through the console |
| 实例管理 (Instance Management) | troubleshooting | ess-instance_management-troubleshooting | Resolve common issues like integration, billing, task configuration, and health diagnosis |
| 自动伸缩核心功能 (Auto Scaling Core Features) | guide | ess-auto-scaling | Configure scheduled tasks, event-triggered tasks, and custom metric reporting |
| 自动伸缩核心功能 (Auto Scaling Core Features) | troubleshooting | ess-auto_scaling | Troubleshoot scaling rule and task execution problems |
| 监控 (Monitoring) | guide | ess-monitoring | View instance metrics and manage monitoring tasks |
| 监控 (Monitoring) | troubleshooting | ess-monitoring-troubleshooting | Fix issues like "insufficient data" in event-triggered tasks |
| 事件通知 (Event Notification) | guide | ess-event-notification | Configure and view event notifications via MNS, Webhook, email, etc. |
| 资源标签 (Resource Tagging) | guide | ess-tag | Apply and manage tags for cost allocation and resource organization |
| Kubernetes管理 (Kubernetes Management) | guide | ess-container | Deploy container applications using Auto Scaling and Apsara DevOps |
| 成本估算 (Cost Estimation) | guide | ess-cost | Enable and use cost estimation to forecast resource spending |
| 安全与认证 (Security & Authentication) | api | ess-auth | Implement API request signing and secure authentication |
| 安全与认证 (Security & Authentication) | guide | ess-identity | Manage RAM identities and policies for Auto Scaling access |
| 安全与认证 (Security & Authentication) | troubleshooting | ess-authentication | Resolve login and authentication-related issues |

## 意图路由指南

- **高层用户意图（如：怎么部署模型 / how to deploy）** → intent skills (recommended starting point)
- **API/SDK/代码/编程/调用/接口/REST API/自动化/开发** → api skills (`ess-instance`, `ess-auth`)
- **控制台/操作/console/界面/UI/管理台/步骤/how-to/可视化/页面** → guide skills (`ess-instance_management`, `ess-auto-scaling`, `ess-monitoring`, etc.)
- **问题/错误/FAQ/排查/诊断/故障/报错/失败/异常/解决方法** → troubleshooting skills (`ess-instance_management-troubleshooting`, `ess-auto_scaling`, etc.)

Domain-specific routing keywords:
- **实例管理**: 伸缩组, scaling group, ECS实例, ECI实例, 生命周期挂钩, lifecycle hook, 实例刷新, instance refresh, 健康检查
- **自动伸缩核心功能**: 定时任务, scheduled task, 事件触发, event-triggered, 扩缩容规则, scaling rule, CloudMonitor, 自定义指标
- **监控**: CPU, 内存, 指标, metrics, 监控数据, 监控任务, CloudMonitor, 实例状态
- **事件通知**: 通知, notification, MNS, Webhook, 邮件, 短信, 消息队列, 订阅, 回调
- **资源标签**: 标签, tag, 标签键, 标签值, 成本分摊, 资源分类, 批量打标
- **Kubernetes管理**: 容器, Kubernetes, ACK, 部署, DevOps, 应用发布
- **成本估算**: 成本, 费用, 估算, 预算, 节省计划, 按量付费, 抢占式实例
- **安全与认证**: RAM, AccessKey, 签名, signature, 权限策略, service-linked role, 授权, authentication

## 通用信息

### API Information
- **Base URL**: All Auto Scaling APIs are called via Alibaba Cloud’s standard endpoint format: `ess.<region-id>.aliyuncs.com`
- **Authentication**: Requires AccessKey ID and Secret. Requests must be signed using the [Alibaba Cloud Signature v1.0](https://help.aliyun.com/) method.
- **SDK Installation**: Available for Python, Java, Go, Node.js, .NET, and PHP. Install via package managers (e.g., `pip install aliyun-python-sdk-ess`).

### Console Access
- **Console URL**: [Auto Scaling Console](https://ess.console.aliyun.com/)
- **Login**: Use your Alibaba Cloud account or RAM user credentials.
- **Navigation**: After login, select a region from the top bar. Main sections include Scaling Groups, Scaling Configurations, Scaling Rules, Scheduled Tasks, Event-Triggered Tasks, Monitoring, and Notifications.

## 常见问题

**Q1: 我应该使用 API 还是控制台？**  
A: Use the **console** for one-time setup, visual monitoring, or manual operations. Use the **API/SDK** for automation, integration into CI/CD pipelines, or managing large-scale deployments programmatically.

**Q2: 如何获取 API 调用所需的 AccessKey？**  
A: Go to the [Alibaba Cloud Console > Security Management > AccessKey](https://ram.console.aliyun.com/manage/ak). Create or use an existing AccessKey pair. For production, assign minimal permissions via RAM policies.

**Q3: 控制台中看不到我的伸缩组，怎么办？**  
A: Ensure you’ve selected the correct **region** (top navigation bar). Auto Scaling resources are region-specific. Also verify your RAM user has `ess:DescribeScalingGroups` permission.

**Q4: 自动伸缩为什么没有按预期触发？**  
A: Check: (1) scaling group is **enabled**, (2) scaling configuration is **active**, (3) monitoring data meets trigger thresholds, and (4) no cooldown period is active. Use the **troubleshooting** skill for detailed diagnostics.

**Q5: 如何为多个环境（dev/staging/prod）隔离自动伸缩资源？**  
A: Use **resource tagging** (e.g., `env=prod`) combined with **RAM policies** that restrict actions based on tag conditions. This allows fine-grained access control across teams or environments.