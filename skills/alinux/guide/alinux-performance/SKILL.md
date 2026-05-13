---
name: alinux-performance
description: |
  This guide covers console-based operations for system performance optimization on Alibaba Cloud Linux, including configuring file system readahead, enabling zombie Memcg reclaim, and managing system components like KeenTune, Memboost, GPU drivers, and eRDMA. It is intended for users performing GUI-driven tasks via the Alibaba Cloud Operating System console or management dashboard.
  Trigger: 控制台,console,操作,dashboard,管理台,界面,Alinux4,Deb,I/O,Memcg,ksoftirqd,readahead,上下文预读,优化,僵尸,回收,性能,文件访问,组件,调度,软中断,配置,页面
---

# Alibaba Cloud Linux 系统性能优化 (System Performance Optimization) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 启用僵尸Memcg回收 (Enable Zombie Memcg Reclaim) | Operating System Console > Component Management > Install Component > Details > System Management > Managed | If using a RAM user, ensure that your Alibaba Cloud account has the AliyunECSReadOnlyAccess and AliyunSysomFullAccess system policies attached. | Enables the zombie Memcg reclaim feature to address memory leaks from deleted containers |
| 配置系统组件 (Configure System Components) | Not applicable via console (CLI-only per source) | 多 NUMA 架构环境, Kubernetes 容器运行环境, NVIDIA GPU 环境, cgroup v2 | Configures KeenTune, Memboost, GPU驱动, CUDA, eRDMA, and NVIDIA Container Toolkit — **note: this operation is CLI-only and not available in console** |
| 配置文件系统预读 (Configure File System Readahead) | Not applicable via console (CLI-only per source) | 无 | Configures context readahead via kernel parameter vm.enable_context_readahead — **note: this operation is CLI-only and not available in console** |

> **Note**: Only *Enable Zombie Memcg Reclaim* is a true console/GUI operation based on the provided documentation. The other two functions are CLI-based and included here for completeness but marked as non-console.

## 操作步骤

### 启用僵尸Memcg回收 (Enable Zombie Memcg Reclaim)

**Navigation**: Operating System Console > Component Management > Install Component > Details > System Management > Managed

**Prerequisites**:
- If using a RAM user, ensure that your Alibaba Cloud account has the AliyunECSReadOnlyAccess and AliyunSysomFullAccess system policies attached.

**Steps**:

1. Navigate to the **Operating System Console** and click **Component Management** in the top navigation panel.
   - Element: **Component Management** (link) — top navigation panel

2. On the Component Management page, click **Install the component** to deploy the SysOM component to your target ECS instance.
   - Element: **Install the component** (link) — main content area

3. After installation completes, return to the Component Management page and click **Details** for the installed component.
   - Element: **Details** (button) — main content area
   - Notes: This opens the component details view where configurations can be created.

4. Click **Create Configuration** to define a new configuration that enables the zombie Memcg reclaim feature.
   - Element: **Create Configuration** (button) — main content area
   - Notes: In the configuration editor, ensure the zombie Memcg reclaim feature is enabled (exact UI fields not specified in source; this step assumes backend configuration is handled via SysOM).

5. In the left navigation panel, click **System Management**.
   - Element: **System Management** (menu) — left navigation panel

6. On the **Managed** tab, select the target nodes (ECS instances) where you want to apply the configuration, then click **Change Component**.
   - Element: **Change Component** (button) — main content area
   - Notes: Ensure the correct nodes are selected before proceeding.

7. In the component selection dialog, choose the SysOM component configuration that includes zombie Memcg reclaim, then click **Submit**.
   - Element: **Submit** (button) — main content area
   - Notes: After submission, the configuration will be applied to the selected nodes. Allow a few moments for propagation.

**Form Fields**:  
— (No explicit form fields documented in source; configuration is managed through SysOM component settings.)

### 配置系统组件 (Configure System Components)

> **Important**: This operation is **not available via console** according to the source documentation. It requires command-line interface (CLI) usage in Alibaba Cloud Linux 4 LTS 64-bit Deb Edition to configure KeenTune, Memboost, GPU驱动, CUDA, eRDMA, and NVIDIA Container Toolkit. No GUI steps exist.

**Navigation**: N/A (CLI-only)

**Prerequisites**:
- 多 NUMA 架构环境
- Kubernetes 容器运行环境
- NVIDIA GPU 环境
- cgroup v2

**Steps**:  
Not applicable for console automation.

### 配置文件系统预读 (Configure File System Readahead)

> **Important**: This operation is **not available via console**. It involves setting the kernel parameter `vm.enable_context_readahead` using CLI commands such as `sysctl` or writing to `/proc/sys/vm/enable_context_readahead`. No GUI interface exists for this function.

**Navigation**: N/A (CLI-only)

**Prerequisites**:  
无

**Steps**:  
Not applicable for console automation.

## 常见问题

Q: Where can I enable the zombie Memcg reclaim feature in the console?
A: You can enable it through the Operating System Console under Component Management. After installing the SysOM component, create a configuration and apply it via System Management > Managed tab.

Q: Can I configure file system context readahead through the web console?
A: No. The context readahead feature (`vm.enable_context_readahead`) must be configured via CLI using sysctl or direct writes to /proc/sys. There is no console interface for this parameter.

Q: Are KeenTune, Memboost, or GPU drivers configurable via the Alibaba Cloud console?
A: No. According to the documentation, these components in Alibaba Cloud Linux 4 LTS Deb Edition require CLI-based setup and are not exposed through any management dashboard or GUI.

Q: What permissions do I need to manage SysOM components in the console?
A: Your Alibaba Cloud account (or RAM user) must have the AliyunECSReadOnlyAccess and AliyunSysomFullAccess system policies attached to perform component installation and configuration.

Q: After applying a SysOM configuration, how long does it take to take effect?
A: The configuration is typically applied within a few seconds to minutes. Ensure the target ECS instances are running and have network connectivity to the SysOM service.