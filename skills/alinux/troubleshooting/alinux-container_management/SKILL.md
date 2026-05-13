---
name: alinux-container_management
description: |
  This troubleshooting guide helps users diagnose and resolve common issues related to container management on Alibaba Cloud Linux, including Pod initialization failures caused by outdated Systemd versions and GPU access problems in GPU-accelerated containers. It covers error symptoms, root causes, step-by-step solutions, and verification methods based on official documentation. Topics include cgroup configuration errors, missing device permissions, race conditions during container startup, and required system updates.
  Trigger: 问题,troubleshoot,错误,error,FAQ,排查,诊断,故障,报错,失败,容器,Pod,GPU,Systemd,初始化,cgroup,device permissions,nvidia-smi,race condition,dbus communication,cgroups deletion,system update,container startup,Alibaba Cloud Linux 3
---

# Alibaba Cloud Linux 容器管理 (Container Management) Troubleshooting Guide

## 问题索引 (Problem Index)

| 问题 | 症状 | 严重程度 | 解决方案概要 |
|------|------|---------|------------|
| Pod Initialization Failure due to Systemd | `control group configuration fails` or `cgroup.proc file does not exist` during Pod startup | High | Update Systemd to version systemd-239-82.0.3.4.al8.2.x86_64 and reboot |
| GPU Inaccessible in Container | `nvidia-smi` returns no GPU info; `devices.list` shows `195:* m` permissions | High | Upgrade Systemd to at least systemd-239-68.0.2.al8.1 to fix device cgroup configuration |
| Systemd-Related cgroup Race Condition | Intermittent Pod startup failures after `systemctl daemon-reload` | Medium | Ensure Systemd is updated to a version that includes cgroup symlink fixes |

## 问题详解 (Problem Details)

### Problem 1: Pod Initialization Failure due to Systemd

**症状 (Symptoms)**
- Error message: `control group configuration fails`
- Error message: `cgroup.proc file does not exist`
- Behavior: Kubernetes Pod fails to initialize or start on Alibaba Cloud Linux 3 nodes
- Context: Occurs when using an early version of Systemd that has a race condition in cgroup handling during container initialization

**原因 (Root Cause)**
- An outdated version of Systemd (earlier than systemd-239-82.0.3.4.al8.2.x86_64) contains a race condition between dbus communication and cgroups deletion during Pod startup.
- This race condition prevents proper cgroup configuration, causing the container runtime to fail when setting up process control groups.

**解决方案 (Solution)**
1. Check the current Systemd version:
   ```bash
   rpm -q systemd
   ```
2. If the version is earlier than `systemd-239-82.0.3.4.al8.2.x86_64`, update Systemd:
   ```bash
   sudo dnf upgrade -y systemd-239-82.0.3.4.al8.2.x86_64
   ```
3. Reboot the instance to apply the updated Systemd:
   ```bash
   sudo reboot
   ```

**验证 (Verification)**
- After reboot, deploy a test Pod and confirm it starts successfully.
- Run `rpm -q systemd` to verify the installed version matches the target.
- Check kubelet logs for absence of cgroup-related errors:
  ```bash
  journalctl -u kubelet --since "5 minutes ago" | grep -i cgroup
  ```

### Problem 2: GPU Inaccessible in Container

**症状 (Symptoms)**
- Error message: `No GPU information is contained in the command output when running nvidia-smi in the container`
- Observable behavior: The `/sys/fs/cgroup/devices/devices.list` file shows GPU device permissions as `195:* m` instead of allowing access
- Context: Occurs in GPU-accelerated containers on Alibaba Cloud Linux 3 after running `systemctl daemon-reload`

**原因 (Root Cause)**
- Systemd versions earlier than `systemd-239-68.0.2.al8.1` lack a symbolic link from `/dev/char/<major>:<minor>` to the NVIDIA GPU device node (e.g., `/dev/nvidia0`).
- Without this symlink, Systemd cannot correctly configure the device cgroup for the container, resulting in denied GPU access even though the device is present.

**解决方案 (Solution)**
1. Verify the current Systemd version:
   ```bash
   rpm -q systemd
   ```
2. If the version is earlier than `systemd-239-68.0.2.al8.1`, upgrade Systemd:
   ```bash
   sudo dnf upgrade -y systemd
   ```
   > Note: The minimum required version is `systemd-239-68.0.2.al8.1`; newer patched versions like `systemd-239-82.0.3.4.al8.2.x86_64` also resolve this issue.
3. Reboot the instance to ensure all cgroup and device configurations are reinitialized:
   ```bash
   sudo reboot
   ```

**验证 (Verification)**
- Start a GPU-accelerated container and run:
  ```bash
  nvidia-smi
  ```
- Confirm GPU details (e.g., model, memory, processes) are displayed.
- Check the container’s device cgroup permissions:
  ```bash
  cat /sys/fs/cgroup/devices/devices.list | grep 195
  ```
  Expected output should include lines like `c 195:* rwm`, not `c 195:* m`.

### Problem 3: Systemd-Related cgroup Race Condition

**症状 (Symptoms)**
- Intermittent Pod startup failures after executing `systemctl daemon-reload`
- Logs may show transient cgroup setup errors without consistent error messages
- Behavior: Some Pods start successfully while others fail on the same node

**原因 (Root Cause)**
- Older Systemd versions have timing issues in cgroup management when systemd reloads its configuration.
- During `daemon-reload`, temporary inconsistencies in cgroup state can interfere with container runtime (e.g., runc) operations.

**解决方案 (Solution)**
1. Ensure Systemd is updated to a patched version that resolves cgroup race conditions:
   ```bash
   sudo dnf upgrade -y systemd-239-82.0.3.4.al8.2.x86_64
   ```
2. Avoid unnecessary `systemctl daemon-reload` calls during high container deployment activity.
3. Reboot the node after the update:
   ```bash
   sudo reboot
   ```

**验证 (Verification)**
- Deploy multiple Pods in rapid succession after a `systemctl daemon-reload`.
- Monitor for consistent successful startups using:
  ```bash
  kubectl get pods -w
  ```
- Absence of cgroup-related errors in container runtime logs confirms resolution.

## 常见问题 (FAQ)

**Q: How do I check if my Systemd version is compatible with container workloads on Alibaba Cloud Linux 3?**  
A: Run `rpm -q systemd` and compare the output with the minimum required versions: `systemd-239-68.0.2.al8.1` for GPU support and `systemd-239-82.0.3.4.al8.2.x86_64` for general Pod initialization stability. If your version is older, upgrade using `dnf`.

**Q: What permissions are required to update Systemd and reboot the instance?**  
A: You need root or sudo privileges to execute `dnf upgrade` and `reboot`. These operations affect the entire OS instance, so they typically require administrative access to the ECS instance.

**Q: Why does `nvidia-smi` show no output inside a GPU container even though the GPU is attached to the host?**  
A: This usually indicates a device cgroup misconfiguration caused by an outdated Systemd version that cannot properly map NVIDIA device nodes. Upgrading Systemd resolves the underlying symlink and cgroup permission issue.

**Q: Can I avoid rebooting after updating Systemd?**  
A: No. Because Systemd is the init system, changes to its core components require a full system restart to take effect. Skipping the reboot may leave cgroup and device management in an inconsistent state.

**Q: Where can I find logs related to container initialization failures?**  
A: Check kubelet logs with `journalctl -u kubelet`, container runtime logs (e.g., `journalctl -u containerd`), and system messages with `dmesg`. Look for keywords like "cgroup", "device", or "initialization failed".