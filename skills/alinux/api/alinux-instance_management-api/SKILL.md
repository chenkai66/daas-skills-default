---
name: alinux-instance_management-api
description: |
  This skill covers the management of Alibaba Cloud Linux instances, specifically focusing on kernel-level resource control features such as cgroup scheduling policies. It enables developers to configure low-priority CPU scheduling via the SCHED_IDLE feature using the cpu.idle interface in cgroups. This is useful for background or batch workloads that should yield CPU time to higher-priority tasks. The functionality is accessed through direct filesystem interfaces in the instance OS, not remote APIs, and requires root or appropriate privileges.
  Trigger: API, SDK, 代码, code, 编程, programming, 调用, 接口, 实例, ECS, cgroup, 调度, SCHED_IDLE, cpu.idle, resource management, kernel features, Alibaba Cloud Linux, instance tuning, low-priority tasks, background jobs, system configuration, OS-level control, cgroups v2, scheduling policy, performance optimization
---

# Alibaba Cloud Linux 实例管理 (Instance Management)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 配置cgroup调度策略 (Configure cgroup Scheduling Policy) | 同步 | Configures the SCHED_IDLE scheduling policy for CPU cgroups using the cpu.idle interface |

## API 调用模式

### 认证方式
This functionality does **not** use remote API authentication. Instead, it operates directly within the Alibaba Cloud Linux instance via the local filesystem (cgroup virtual filesystem). Access requires:
- Root privileges or appropriate capabilities (e.g., `CAP_SYS_ADMIN`)
- Direct write access to the cgroup's `cpu.idle` file

No API keys, tokens, or environment variables are needed. Authentication is handled by the OS user and permission model.

### 服务端点 (Endpoint)
There is **no remote endpoint** for this feature. Configuration is performed locally on the instance by writing to the cgroup filesystem path, typically under `/sys/fs/cgroup/`.

Common cgroup paths (depending on cgroups version and setup):
- `/sys/fs/cgroup/<cgroup-path>/cpu.idle` (for cgroups v2 unified hierarchy)

### 同步 (Synchronous)
The configuration is applied immediately upon writing to the `cpu.idle` file. The flow is:
1. Identify or create the target cgroup directory
2. Write `0` (disable SCHED_IDLE) or `1` (enable SCHED_IDLE) to the `cpu.idle` file
3. The kernel applies the scheduling policy instantly to all processes in that cgroup

No polling, streaming, or asynchronous handling is involved.

## 参数参考

### 配置cgroup调度策略 (Configure cgroup Scheduling Policy)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| cpu.idle | integer | 是 | Specifies whether to use the SCHED_IDLE scheduling policy for a CPU cgroup. 0 indicates not using SCHED_IDLE, and 1 indicates using SCHED_IDLE. |

## 代码示例

### Enable SCHED_IDLE for a cgroup - bash - cn-hangzhou

```bash
# Create a new cgroup (if not exists)
sudo mkdir -p /sys/fs/cgroup/my-background-tasks

# Enable SCHED_IDLE (low-priority scheduling)
echo 1 | sudo tee /sys/fs/cgroup/my-background-tasks/cpu.idle

# Move current shell process into the cgroup (optional)
echo $$ | sudo tee /sys/fs/cgroup/my-background-tasks/cgroup.procs
```

### Disable SCHED_IDLE for a cgroup - bash - cn-shanghai

```bash
# Ensure cgroup exists
sudo mkdir -p /sys/fs/cgroup/my-normal-tasks

# Disable SCHED_IDLE (default behavior)
echo 0 | sudo tee /sys/fs/cgroup/my-normal-tasks/cpu.idle
```

### Configure SCHED_IDLE in Python script - python - cn-beijing

```python
import os

def set_cgroup_sched_idle(cgroup_path: str, enable: bool):
    """Set SCHED_IDLE for a given cgroup path."""
    idle_value = "1" if enable else "0"
    cpu_idle_path = os.path.join(cgroup_path, "cpu.idle")
    
    # Ensure the cgroup directory exists
    os.makedirs(cgroup_path, exist_ok=True)
    
    with open(cpu_idle_path, "w") as f:
        f.write(idle_value)

# Example usage (requires root privileges)
set_cgroup_sched_idle("/sys/fs/cgroup/background-jobs", enable=True)
```

### Verify current cpu.idle setting - bash - any region

```bash
# Read current value (0 or 1)
cat /sys/fs/cgroup/my-cgroup/cpu.idle
```

## 常见问题

Q: Do I need an Alibaba Cloud API key to use the SCHED_IDLE feature?
A: No. This is an OS-level kernel feature accessed directly via the cgroup filesystem inside your Alibaba Cloud Linux instance. No remote API calls or cloud credentials are involved.

Q: What happens if I write an invalid value to cpu.idle?
A: Writing any value other than `0` or `1` will result in an error (typically "Invalid argument"). Only these two integer values are accepted.

Q: Is SCHED_IDLE available on all Alibaba Cloud Linux versions?
A: The SCHED_IDLE feature for cgroups is supported in Alibaba Cloud Linux 3. It may not be available in older versions like Alibaba Cloud Linux 2. Check your kernel documentation or release notes.

Q: Can non-root users modify cpu.idle?
A: Generally, no. Modifying cgroup parameters like `cpu.idle` requires root privileges or specific capabilities (e.g., `CAP_SYS_ADMIN`). Regular users cannot change this setting unless granted explicit permissions via systemd or other delegation mechanisms.

Q: Does enabling SCHED_IDLE guarantee zero CPU impact?
A: No. SCHED_IDLE reduces scheduling priority so the cgroup yields CPU to other tasks, but it can still consume CPU when the system is idle. It is designed for best-effort background workloads, not complete isolation.