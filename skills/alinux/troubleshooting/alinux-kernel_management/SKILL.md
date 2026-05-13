---
name: alinux-kernel_management
description: |
  This troubleshooting guide helps users diagnose and resolve common issues related to kernel management in Alibaba Cloud Linux, including kernel upgrade failures, NVIDIA GPU driver incompatibility after kernel updates, kernel live patching problems, and statistical anomalies such as incorrect `rq->nr_running` values under cgroup throttling. It provides step-by-step solutions, root cause analysis, and verification methods based on official documentation.
  Trigger: kernel,内核,error,错误,troubleshoot,排查,FAQ,诊断,问题,failure,失败,报错,fault,故障,upgrade,升级,Live Patching,热补丁,NVIDIA,驱动,rq->nr_running,throttle,调度,solve,解决
---

# Alibaba Cloud Linux 内核管理 (Kernel Management) Troubleshooting Guide

## 问题索引 (Problem Index)

| 问题 | 症状 | 严重程度 | 解决方案概要 |
|------|------|---------|------------|
| Kernel upgrade fails on Alibaba Cloud Linux 3.8 | `dracut` fails during kernel installation due to missing or conflicting virtio drivers | High | Remove conflicting entries from `/etc/dracut.conf.d/virt-drivers.conf` before upgrading |
| NVIDIA GPU driver fails to load after kernel update | System logs show "NVIDIA: module license 'NVIDIA' taints kernel" or driver not found | High | Reinstall NVIDIA driver using DKMS or manual recompilation |
| `rq->nr_running` statistics anomaly under cgroup throttle | `task bash:130503 blocked for more than 122 seconds`, soft lockup warnings, incorrect load average | Medium | Upgrade kernel to a version that includes the fix for nested cgroup throttling |

## 问题详解 (Problem Details)

### Problem 1: Kernel Upgrade Fails on Alibaba Cloud Linux 3.8

**症状 (Symptoms)**
- Error message: `dracut: Failed to find module 'virtio_blk'` or similar during `yum install kernel`
- Behavior: Kernel upgrade process aborts; new kernel not bootable
- Context: Occurs when upgrading the kernel on an Alibaba Cloud Linux 3.8 image

**原因 (Root Cause)**
- The `/etc/dracut.conf.d/virt-drivers.conf` file contains hardcoded references to virtualization drivers (`virtio_blk`, `xen-blkfront`, etc.) that may not be available or compatible with the new kernel modules.
- During `dracut` initramfs generation, missing modules cause the build to fail.

**解决方案 (Solution)**
1. Edit the dracut configuration file to remove problematic driver entries:
   ```bash
   sudo sed -i "s/virtio_blk//" /etc/dracut.conf.d/virt-drivers.conf
   ```
2. Also remove Xen-related drivers if present:
   ```bash
   sudo sed -i "s/xen-blkfront xen-netfront//" /etc/dracut.conf.d/virt-drivers.conf
   ```
3. Proceed with the kernel upgrade:
   ```bash
   sudo yum install kernel
   ```
4. Reboot into the new kernel after successful installation.

**验证 (Verification)**
- After reboot, confirm the new kernel is active:
  ```bash
  uname -r
  ```
- Check that the system boots without initramfs errors in `dmesg` or `/var/log/messages`.

---

### Problem 2: NVIDIA GPU Driver Fails to Load After Kernel Update

**症状 (Symptoms)**
- Error message: `NVIDIA: module license 'NVIDIA' taints kernel` followed by failure to initialize
- Behavior: `nvidia-smi` command not found or returns "NVIDIA-SMI has failed because it couldn't communicate with the NVIDIA driver"
- Context: Occurs after a kernel update on GPU-accelerated instances running Alibaba Cloud Linux

**原因 (Root Cause)**
- NVIDIA GPU drivers are kernel-module-specific. A kernel update changes the kernel ABI (kABI), making previously compiled drivers incompatible.
- Without Dynamic Kernel Module Support (DKMS), the driver is not automatically rebuilt for the new kernel.

**解决方案 (Solution)**
Choose one of the following approaches:

**Option A: Reinstall NVIDIA driver manually**
1. Download the appropriate NVIDIA driver for your GPU from the official NVIDIA website.
2. Stop the display manager (if applicable):
   ```bash
   sudo systemctl stop gdm
   ```
3. Run the NVIDIA installer:
   ```bash
   sudo sh ./NVIDIA-Linux-x86_64-*.run
   ```
4. Reboot the instance.

**Option B: Use DKMS to auto-rebuild the driver**
1. Install DKMS and kernel headers:
   ```bash
   sudo yum install dkms kernel-devel-$(uname -r)
   ```
2. Reinstall the NVIDIA driver with DKMS support enabled (ensure the installer option is selected during installation).
3. Verify DKMS registration:
   ```bash
   dkms status
   ```

**验证 (Verification)**
- Run:
  ```bash
  nvidia-smi
  ```
- Expected output: GPU list with driver version and utilization stats.

---

### Problem 3: `rq->nr_running` Statistics Anomaly Under cgroup Throttle

**症状 (Symptoms)**
- Error message: `INFO: task bash:130503 blocked for more than 122 seconds.`
- Call trace includes `soft lockup` warnings
- Behavior: System appears unresponsive; load average is abnormally low despite high CPU usage
- Context: Occurs in Alibaba Cloud Linux 3 ECS instances using nested cgroups with CPU throttling

**原因 (Root Cause)**
- In certain kernel versions, when two layers of cgroups apply CPU throttling simultaneously, the `rq->nr_running` counter (which tracks runnable tasks per CPU runqueue) can underflow.
- This leads to incorrect load average calculation, scheduler misbehavior, and soft lockup detector false positives.

**解决方案 (Solution)**
1. Check your current kernel version:
   ```bash
   uname -r
   ```
2. Upgrade to a fixed kernel version that includes the patch for this issue (e.g., Alibaba Cloud Linux 3 kernel ≥ 5.10.134-16.al8 or as specified in release notes).
   ```bash
   sudo yum update kernel
   ```
3. Reboot to activate the new kernel.

**验证 (Verification)**
- After reboot, monitor system stability under cgroup-throttled workloads.
- Confirm absence of `blocked for more than X seconds` messages in:
  ```bash
  dmesg | grep -i "blocked\|lockup"
  ```
- Validate that load average reflects actual system load using `uptime` or `top`.

## 常见问题 (FAQ)

**Q: How do I check if my NVIDIA driver is compatible with the current kernel?**  
A: Run `dkms status` to see if the NVIDIA module is built for the running kernel. If not listed or marked as "built but not installed", the driver needs rebuilding. Alternatively, check `lsmod | grep nvidia` — if no output, the driver isn’t loaded.

**Q: What should I do before upgrading the kernel to avoid driver issues?**  
A: Ensure critical drivers (like NVIDIA GPU or custom modules) support DKMS. Install `kernel-devel` and `dkms` packages beforehand so modules can be automatically rebuilt for the new kernel.

**Q: How can I verify that kernel live patching is active and applied?**  
A: Use the `klp` command-line tool:  
```bash
klp status
```  
This shows active live patches. You can also check `/sys/kernel/livepatch/` for applied patches.

**Q: Why does my system show high CPU usage but low load average?**  
A: This may indicate a kernel statistics bug such as the `rq->nr_running` underflow under cgroup throttling. Check kernel version and upgrade if affected. Monitor with `perf` or `sar` for accurate metrics.

**Q: Where are kernel-related logs stored for troubleshooting?**  
A: Key log sources include:  
- Kernel ring buffer: `dmesg`  
- System logs: `/var/log/messages` or `journalctl -k`  
- Boot logs: `journalctl -b`  
These contain error messages like soft lockups, module load failures, or dracut errors.