---
name: alinux-system_management
description: |
  This troubleshooting guide covers common system management issues in Alibaba Cloud Linux, including kernel crashes, memory usage anomalies, cgroup performance jitter, systemd service failures, time synchronization problems, disk space discrepancies, and file system mount errors. It provides step-by-step solutions for diagnosing and resolving these issues based on official documentation.
  Trigger: 问题,troubleshoot,error,错误,排查,FAQ,诊断,12小时,24小时,DNF,EROFS,FAT,Linux,SGX,SysAK,cgroup,date,dentry,df/du,integrity,printk,segmentation fault,slab,unbound,vmcore,内存,内核,内核日志,失败,完整性,宕机,容器内存,常见问题,打开,报错,挂载,故障,文件,文件系统,时间,格式,死锁,段错误,知识库,稳定性,系统,维护,综合,解决,进程,配置
---

# Alibaba Cloud Linux 系统管理 (System Management) Troubleshooting Guide

## 问题索引 (Problem Index)

| 问题 | 症状 | 严重程度 | 解决方案概要 |
|------|------|---------|------------|
| Kernel crash without vmcore generation | No vmcore file is generated after panic | High | Enable `crash_kexec_post_notifiers` parameter |
| cgroup-induced performance jitter | Intermittent latency spikes, high kernel CPU usage | Medium | Limit cgroups to <10 per parent and <1000 total |
| High slab_unreclaimable memory usage | SUnreclaim: 6069340 kB or >10% of total memory | High | Identify memory leak source and reclaim unreclaimable slabs |
| Cannot switch to earlier kernel version | System boots into newer kernel despite GRUB selection | Medium | Replace `/boot/grub2/grubenv` symbolic link with actual file |
| OverlayFS dentry leak crash | System crash with call stack info | High | Apply live patch or upgrade kernel |
| EROFS mount causes NULL pointer dereference | "Unable to handle kernel NULL pointer dereference" | High | Install kernel hotfix or upgrade to fixed version |
| printk deadlock causes downtime | System unresponsive, warning logs in dmesg | High | Suppress serial port warning logs by adjusting log level |
| Cannot create large number of processes | "-1 EAGAIN (Resource temporarily unavailable)" | Medium | Increase process limit via `ulimit` or `prlimit` |
| Intel SGX driver memory leak | Gradual memory consumption increase | High | Upgrade to patched kernel version |
| YUM fails in classic network | YUM command returns repository errors | Medium | Configure correct Aliyun mirror URLs in repo files |
| Instance time lags behind NTP server | Local time differs by 8 hours from NTP | Low | Add `hwclock --hctosys` to startup script |
| df and du output inconsistent | Disk appears full despite file deletion | Medium | Close deleted-but-open files or truncate via /proc |
| Container memory > host memory | Container shows higher memory than host | Low | Update `procps-ng` package |
| systemd service timeout error | "Failed to activate service 'org.freedesktop.systemd1': timed out" | High | Upgrade systemd or restart with `kill -15 1` |
| unbound.service fails on startup | "Job for unbound.service failed because a timeout was exceeded" | Medium | Disable `unbound-anchor` by setting `DISABLE_UNBOUND_ANCHOR=yes` |
| date command shows 12-hour format | Time displayed as "02:30 PM" instead of "14:30" | Low | Set `LC_TIME=C.UTF-8` in `/etc/locale.conf` |
| FAT filesystem mount warning | "fat: utf8 is not a recommended IO charset..." | Low | Use `iocharset=ascii` or `utf8=1` mount option |

## 问题详解 (Problem Details)

### Problem 1: Kernel crash without vmcore generation

**症状 (Symptoms)**
- Error message: `No vmcore file is generated`
- Behavior: After a kernel panic, no vmcore file is created for post-mortem analysis
- Context: Occurs on Alibaba Cloud Linux 3 instances with kdump configured

**原因 (Root Cause)**
- The `crash_kexec_post_notifiers` kernel parameter is disabled by default
- Without this parameter, the system cannot execute post-crash notifiers needed for vmcore generation

**解决方案 (Solution)**
1. Edit the kernel command line parameters:
   ```bash
   sudo grubby --update-kernel=ALL --args="crash_kexec_post_notifiers=1"
   ```
2. Reboot the system to apply the changes:
   ```bash
   sudo reboot
   ```
3. Verify kdump is operational:
   ```bash
   sudo systemctl status kdump
   ```

**验证 (Verification)**
- After a test crash (using `echo c > /proc/sysrq-trigger`), check for vmcore file in `/var/crash/`
- Expected output: A timestamped directory containing `vmcore` file

### Problem 2: cgroup-induced performance jitter

**症状 (Symptoms)**
- Error message: `Intermittent latency spikes`
- Behavior: Applications experience unpredictable performance degradation
- Context: Common in containerized environments with many cgroups

**原因 (Root Cause)**
- Excessive memory cgroups consume significant kernel CPU time
- Large numbers of cpuacct and cpu cgroups affect the Completely Fair Scheduler (CFS)

**解决方案 (Solution)**
1. Check current cgroup count:
   ```bash
   cat /proc/cgroups
   ```
2. Profile kernel CPU usage:
   ```bash
   perf top -g
   ```
3. Implement cgroup limits:
   - Limit child cgroups per parent to no more than 10
   - Keep total system-wide cgroups below 1,000

**验证 (Verification)**
- Monitor application latency after implementing limits
- Expected behavior: Consistent performance without intermittent spikes

### Problem 3: High slab_unreclaimable memory usage

**症状 (Symptoms)**
- Error message: `slab_unreclaimable memory takes up more than 10% of the total memory`
- Behavior: `SUnreclaim: 6069340 kB` in `/proc/meminfo`
- Context: System may trigger OOM Killer due to memory pressure

**原因 (Root Cause)**
- Kernel slab allocator holds unreclaimable memory for long-lived objects
- Memory fragmentation prevents efficient reclamation

**解决方案 (Solution)**
1. Identify top slab consumers:
   ```bash
   sudo slabtop -o
   ```
2. Check for memory leaks in kernel modules:
   ```bash
   dmesg | grep -i "memory leak"
   ```
3. If caused by specific workload, consider:
   - Restarting affected services
   - Upgrading to newer kernel with slab improvements

**验证 (Verification)**
- Monitor `SUnreclaim` value in `/proc/meminfo` after fixes
- Expected output: Value decreases significantly or stabilizes below 10% of total memory

### Problem 4: Cannot switch to earlier kernel version

**症状 (Symptoms)**
- Behavior: System boots into newer kernel despite selecting older version in GRUB
- Context: After installing earlier kernel version on Alibaba Cloud Linux 3

**原因 (Root Cause)**
- Alibaba Cloud Linux 3 loads files instead of symbolic links from `/boot/grub2/`
- GRUB cannot obtain `grubenv` file from symbolic link during boot

**解决方案 (Solution)**
1. Replace the symbolic link with actual file:
   ```bash
   sudo cp /boot/efi/EFI/alinux/grubenv /boot/grub2/grubenv
   ```
2. Alternative: Use Alibaba Cloud Linux 3.2104 U9.1 or later image

**验证 (Verification)**
- Reboot and select earlier kernel version in GRUB menu
- Expected behavior: System boots into selected earlier kernel version

### Problem 5: OverlayFS dentry leak crash

**症状 (Symptoms)**
- Error message: `system crash`
- Behavior: Complete system unresponsiveness requiring hard reset
- Context: Occurs on Alibaba Cloud Linux 2 with OverlayFS usage

**原因 (Root Cause)**
- Kernel bug causing dentry leak in OverlayFS implementation
- Accumulated dentries exhaust system resources leading to crash

**解决方案 (Solution)**
1. Apply live patch if available:
   ```bash
   # Check for available patches
   alikernel-livepatch list
   ```
2. Upgrade kernel to fixed version:
   ```bash
   sudo yum update kernel
   sudo reboot
   ```

**验证 (Verification)**
- Monitor system stability after patch/kernel upgrade
- Expected behavior: No further crashes related to OverlayFS operations

### Problem 6: EROFS mount causes NULL pointer dereference

**症状 (Symptoms)**
- Error message: `Unable to handle kernel NULL pointer dereference at virtual address 0000000000000370`
- Behavior: Immediate system crash when mounting EROFS filesystem
- Context: Occurs on Alibaba Cloud Linux 3 with kernel 5.10.134-15.al8

**原因 (Root Cause)**
- Bug in `__erofs_bread()` function in affected kernel version
- NULL pointer dereference when accessing block device metadata

**解决方案 (Solution)**
1. Install kernel hotfix:
   ```bash
   sudo yum update kernel --advisory=ALINUX3-SA-2023:0001
   ```
2. Or upgrade to newer kernel version:
   ```bash
   sudo yum update kernel
   sudo reboot
   ```

**验证 (Verification)**
- Attempt to mount EROFS filesystem after fix
- Expected behavior: Successful mount without system crash

### Problem 7: printk deadlock causes downtime

**症状 (Symptoms)**
- Error message: `printk deadlock`
- Behavior: System becomes completely unresponsive
- Context: Occurs when kernel holds spinlock and calls printk simultaneously

**原因 (Root Cause)**
- Kernel deadlock when trying to print warning logs while holding spinlock
- Common with scheduling and work_queue related warnings

**解决方案 (Solution)**
1. Adjust kernel log level to suppress warning messages:
   ```bash
   echo 'kernel.printk = 4 4 1 7' | sudo tee -a /etc/sysctl.conf
   sudo sysctl -p
   ```
2. Prevent warning logs from being printed on serial port

**验证 (Verification)**
- Monitor system stability under load conditions that previously triggered deadlock
- Expected behavior: System remains responsive without deadlocks

### Problem 8: Cannot create large number of processes

**症状 (Symptoms)**
- Error message: `-1 EAGAIN (Resource temporarily unavailable)`
- Behavior: `bash: fork: retry: No child processes`
- Context: When attempting to spawn many processes/threads

**原因 (Root Cause)**
- System resource limits (`ulimit`) restrict maximum number of processes
- Default limits may be too low for high-concurrency applications

**解决方案 (Solution)**
1. Terminate processes consuming excessive threads:
   ```bash
   kill -9 <PID>
   ```
2. Increase user process limit temporarily:
   ```bash
   ulimit -u <$Num_Of_Process>
   ```
3. Increase process limit permanently for specific process:
   ```bash
   sudo yum install -y util-linux
   prlimit --pid <$PID> --nproc=unlimited
   ```

**验证 (Verification)**
- Attempt to create processes after applying limits
- Expected behavior: Processes created successfully without EAGAIN error

### Problem 9: Intel SGX driver memory leak

**症状 (Symptoms)**
- Behavior: Gradual increase in system memory usage over time
- Context: Systems with Intel SGX enabled running affected kernel versions

**原因 (Root Cause)**
- Memory leak in Intel SGX driver implementation in specific kernel versions
- Allocated memory not properly released during SGX operations

**解决方案 (Solution)**
1. Upgrade to patched kernel version:
   ```bash
   sudo yum update kernel
   sudo reboot
   ```

**验证 (Verification)**
- Monitor memory usage over extended period after kernel upgrade
- Expected behavior: Stable memory usage without gradual increase

### Problem 10: YUM fails in classic network

**症状 (Symptoms)**
- Behavior: YUM commands fail with repository connection errors
- Context: Alibaba Cloud Linux 2 instances in classic network

**原因 (Root Cause)**
- Default repository URLs not accessible from classic network
- Need to use Aliyun mirror endpoints

**解决方案 (Solution)**
1. Configure correct repository URLs in `/etc/yum.repos.d/alinux.repo`:
   ```ini
   [base]
   name=AliYun-$releasever - Base - mirrors.aliyun.com
   baseurl=http://mirrors.aliyun.com/alinux/$releasever/os/$basearch/
   gpgcheck=1
   gpgkey=http://mirrors.aliyun.com/alinux/RPM-GPG-KEY-ALIYUN

   [updates]
   name=AliYun-$releasever - Updates - mirrors.aliyun.com
   baseurl=http://mirrors.aliyun.com/alinux/$releasever/updates/$basearch/
   gpgcheck=1
   gpgkey=http://mirrors.aliyun.com/alinux/RPM-GPG-KEY-ALIYUN

   [extras]
   name=AliYun-$releasever - Extras - mirrors.aliyun.com
   baseurl=http://mirrors.aliyun.com/alinux/$releasever/extras/$basearch/
   gpgcheck=1
   gpgkey=http://mirrors.aliyun.com/alinux/RPM-GPG-KEY-ALIYUN

   [plus]
   name=AliYun-$releasever - Plus - mirrors.aliyun.com
   baseurl=http://mirrors.aliyun.com/alinux/$releasever/plus/$basearch/
   gpgcheck=1
   gpgkey=http://mirrors.aliyun.com/alinux/RPM-GPG-KEY-ALIYUN
   ```

**验证 (Verification)**
- Run `yum clean all && yum makecache`
- Expected behavior: Successful repository metadata download

## 常见问题 (FAQ)

**Q: How do I check if the kdump service is working properly?**
A: Run `sudo systemctl status kdump` to check service status. You can also test by triggering a crash with `echo c > /proc/sysrq-trigger` (on test systems only) and verifying vmcore generation in `/var/crash/`.

**Q: What permissions are needed to modify cgroup limits?**
A: Root privileges are required to modify system-wide cgroup configurations. For user-specific limits, you need appropriate sudo access or membership in relevant administrative groups.

**Q: How do I enable debug logging for systemd services?**
A: Use `systemctl edit <service>` to add `Environment=SYSTEMD_LOG_LEVEL=debug` to the service configuration, then restart the service with `systemctl restart <service>`.

**Q: What are the common causes of time synchronization issues in Alibaba Cloud Linux?**
A: Common causes include kernel version limitations affecting RTC_HCTOSYS functionality, missing NTP client configuration, or network connectivity issues preventing access to NTP servers.

**Q: How do I identify which process is holding deleted files open?**
A: Use `sudo lsof +L1` to list all deleted files still held open by processes. The output shows the process ID and file descriptor, allowing you to either restart the process or truncate the file via `/proc/<PID>/fd/<FD>`.