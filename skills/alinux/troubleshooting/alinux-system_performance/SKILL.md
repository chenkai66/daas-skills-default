---
name: alinux-system_performance
description: |
  This troubleshooting guide helps users diagnose and resolve common system performance issues in Alibaba Cloud Linux, including high CPU usage caused by soft interrupts (ksoftirqd), latency due to kernel features like CONFIG_PARAVIRT_SPINLOCK and Transparent Huge Pages (THP), NFS delegation conflicts, AIO defects in NFS v4.1/v4.2, and performance impacts from Meltdown/Spectre mitigations. It provides actionable steps to identify root causes, apply configuration changes, and verify fixes.
  Trigger: 问题,troubleshoot,错误,error,FAQ,排查,诊断,故障,报错,失败,性能,已知问题,系统,软中断,延迟,ksoftirqd,high CPU,soft interrupt,NFS,AIO,THP,spinlock,mitigation,performance tuning
---

# Alibaba Cloud Linux 系统性能优化 (System Performance Optimization) Troubleshooting Guide

## 问题索引 (Problem Index)

| 问题 | 症状 | 严重程度 | 解决方案概要 |
|------|------|---------|------------|
| High CPU usage by ksoftirqd due to network soft interrupts | `top` shows ksoftirqd/0 or similar consuming >70% CPU; system feels unresponsive | High | Disable receive packet steering (RPS) or tune network IRQ affinity |
| Performance degradation from Transparent Huge Pages (THP) | Application latency spikes; memory allocation delays observed in logs | Medium | Disable THP via sysfs or kernel boot parameter |
| NFS v4.0 delegation conflict causing hangs | NFS client hangs during file operations; `nfsstat -o net` shows delegation errors | Medium | Upgrade to NFS v4.1+ or disable delegation on the server |
| AIO defect in NFS v4.1/v4.2 leading to I/O stalls | Asynchronous I/O requests stall indefinitely; `iostat` shows zero throughput despite pending ops | High | Avoid AIO with NFS v4.1/v4.2 or apply kernel patch if available |
| Excessive overhead from Meltdown/Spectre mitigations | Significant CPU performance drop after security updates; `dmesg` shows PTI/IBRS enabled | Medium | Evaluate mitigation trade-offs; selectively disable if environment is trusted |

## 问题详解 (Problem Details)

### Problem 1: High CPU Usage by ksoftirqd Due to Network Soft Interrupts

**症状 (Symptoms)**
- Error message: Not a literal error, but observable in monitoring tools
- Behavior: `top` or `htop` shows `ksoftirqd/0`, `ksoftirqd/1`, etc., consuming sustained high CPU (e.g., >70%)
- Context: Common on instances with high network throughput (e.g., web servers, load balancers)

**原因 (Root Cause)**
- The `ksoftirqd` kernel thread handles soft interrupts, especially for network packet processing.
- Under heavy RX traffic, if hardware offloading is limited or Receive Packet Steering (RPS) is misconfigured, all soft interrupts may be processed on a single CPU core, causing `ksoftirqd` to monopolize that core.

**解决方案 (Solution)**
1. Check current RPS configuration:
   ```bash
   cat /sys/class/net/eth0/queues/rx-0/rps_cpus
   ```
2. If RPS is enabled (non-zero value) and causing imbalance, disable it:
   ```bash
   echo 0 > /sys/class/net/eth0/queues/rx-0/rps_cpus
   ```
3. Alternatively, distribute RPS across multiple CPUs (e.g., CPUs 0–3 on a 4-core system):
   ```bash
   echo f > /sys/class/net/eth0/queues/rx-0/rps_cpus
   ```
4. For persistent changes, add the command to `/etc/rc.local` or a systemd service.

**验证 (Verification)**
- Run `top -H -p $(pgrep ksoftirqd)` and observe CPU usage per `ksoftirqd` thread.
- Expected: CPU usage drops below 20% per core under similar load.

### Problem 2: Performance Degradation from Transparent Huge Pages (THP)

**症状 (Symptoms)**
- Error message: No explicit error, but logs may show `thp_fault_alloc` delays
- Behavior: Database or Java applications exhibit unpredictable latency spikes
- Context: Occurs on workloads with frequent memory allocation/deallocation (e.g., Redis, MySQL)

**原因 (Root Cause)**
- THP automatically combines small pages into 2MB huge pages to reduce TLB pressure.
- However, the `khugepaged` daemon can cause significant stalls during page compaction, especially under memory pressure.

**解决方案 (Solution)**
1. Check current THP status:
   ```bash
   cat /sys/kernel/mm/transparent_hugepage/enabled
   ```
2. Disable THP immediately:
   ```bash
   echo never > /sys/kernel/mm/transparent_hugepage/enabled
   echo never > /sys/kernel/mm/transparent_hugepage/defrag
   ```
3. Make the change persistent by adding to `/etc/rc.local` or creating a systemd tmpfile:
   ```bash
   echo 'echo never > /sys/kernel/mm/transparent_hugepage/enabled' >> /etc/rc.local
   echo 'echo never > /sys/kernel/mm/transparent_hugepage/defrag' >> /etc/rc.local
   chmod +x /etc/rc.local
   ```

**验证 (Verification)**
- Monitor application latency before and after the change.
- Confirm THP is disabled:
  ```bash
  cat /sys/kernel/mm/transparent_hugepage/enabled
  # Output should be: always madvise [never]
  ```

### Problem 3: NFS v4.0 Delegation Conflict Causing Hangs

**症状 (Symptoms)**
- Error message: `NFS4: state recovery failed` in `dmesg`
- Behavior: File operations (e.g., `ls`, `cat`) on NFS mounts hang indefinitely
- Context: Occurs when multiple clients access the same file with NFS v4.0

**原因 (Root Cause)**
- NFS v4.0 uses delegations to allow clients to cache files aggressively.
- If the server revokes a delegation (e.g., due to another client writing), and the client fails to return it promptly, a deadlock can occur.

**解决方案 (Solution)**
1. Prefer NFS v4.1 or v4.2, which handle delegations more robustly:
   ```bash
   mount -t nfs -o vers=4.1,proto=tcp server:/export /mnt
   ```
2. If stuck on v4.0, disable delegations on the NFS server (requires server access):
   ```bash
   # On NFS server, in /etc/nfs.conf or export options:
   fsid=0,no_subtree_check,async,insecure,no_root_squash,delegations=no
   ```
3. Alternatively, force client-side delegation disable (not standard, but some kernels support):
   ```bash
   mount -t nfs -o vers=4.0,nconnect=8 server:/export /mnt
   ```

**验证 (Verification)**
- Perform concurrent file access tests from multiple clients.
- Use `nfsstat -o net` to confirm no delegation-related errors.

### Problem 4: AIO Defect in NFS v4.1/v4.2 Leading to I/O Stalls

**症状 (Symptoms)**
- Error message: No explicit error; I/O just stops progressing
- Behavior: Applications using `io_submit()` (e.g., databases with AIO enabled) freeze during writes
- Context: Specific to NFS v4.1 and v4.2 with asynchronous I/O

**原因 (Root Cause)**
- A known defect in the Linux kernel’s NFS client implementation causes AIO requests to be lost or not properly completed under certain conditions in v4.1/v4.2.

**解决方案 (Solution)**
1. Avoid using AIO with NFS v4.1/v4.2. Switch application to synchronous I/O if possible.
2. If AIO is required, fall back to NFS v3:
   ```bash
   mount -t nfs -o vers=3,proto=tcp server:/export /mnt
   ```
3. Check for kernel updates from Alibaba Cloud Linux that include the fix (e.g., kernel ≥ 5.10.134-1.al8).

**验证 (Verification)**
- Run an AIO stress test (e.g., using `fio` with `ioengine=libaio`).
- Monitor I/O completion with `iostat -x 1`; ensure throughput remains stable.

### Problem 5: Excessive Overhead from Meltdown/Spectre Mitigations

**症状 (Symptoms)**
- Error message: `Kernel/User page tables isolation: enabled` in `dmesg`
- Behavior: CPU-intensive workloads show 10–30% performance regression after security updates
- Context: After enabling mitigations for CVE-2017-5754 (Meltdown) and related Spectre variants

**原因 (Root Cause)**
- Mitigations like Page Table Isolation (PTI), Indirect Branch Restricted Speculation (IBRS), and Retpolines introduce additional CPU cycles per system call or indirect jump.

**解决方案 (Solution)**
1. Assess risk vs. performance. In trusted environments (e.g., isolated VPCs), consider disabling non-essential mitigations.
2. Disable PTI at boot by adding to kernel cmdline in `/etc/default/grub`:
   ```text
   spectre_v2=off pti=off
   ```
3. Regenerate GRUB config and reboot:
   ```bash
   grub2-mkconfig -o /boot/grub2/grub.cfg
   reboot
   ```
   **Warning**: Only do this if your threat model permits.

**验证 (Verification)**
- Compare benchmark results (e.g., `sysbench cpu --threads=4 run`) before and after.
- Confirm mitigations are off:
  ```bash
  cat /proc/cpuinfo | grep bugs
  # Should not show "pti" or "ibrs" if disabled
  ```

## 常见问题 (FAQ)

**Q: How do I check if Transparent Huge Pages is enabled?**
A: Run `cat /sys/kernel/mm/transparent_hugepage/enabled`. If the output shows `[always]` or `[madvise]`, THP is active. `[never]` means it's disabled.

**Q: What causes ksoftirqd to use high CPU, and how can I confirm it's network-related?**
A: High RX network traffic without proper IRQ balancing causes this. Confirm by running `cat /proc/softirqs` and observing high `NET_RX` counts on one CPU, or use `perf top -p $(pgrep ksoftirqd)`.

**Q: Can I safely disable Meltdown/Spectre mitigations on Alibaba Cloud Linux?**
A: Only in fully trusted environments where side-channel attacks are not a concern (e.g., dedicated instances with no untrusted code). Always evaluate security policies before disabling.

**Q: Why does my NFS mount hang when multiple clients write to the same file?**
A: This is often due to NFS v4.0 delegation conflicts. Upgrade to NFS v4.1+ or disable delegations on the server to resolve.

**Q: How do I make performance-related sysfs changes persistent across reboots?**
A: Add the commands to `/etc/rc.local` (ensure it's executable) or create a systemd service/tmphiles entry. For example, use `/etc/tmpfiles.d/disable-thp.conf` with: `w /sys/kernel/mm/transparent_hugepage/enabled - - - - never`.