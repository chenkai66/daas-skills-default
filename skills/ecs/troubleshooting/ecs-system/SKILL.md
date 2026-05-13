---
name: ecs-system
description: |
  This troubleshooting guide covers common issues related to ECS instance management, including pip and yum package installation failures, slow system startup, periodic disk I/O spikes due to dnf update checks, SSH service startup errors caused by missing shared libraries, and general GuestOS internal problems such as login failures, network issues, and performance degradation. It provides step-by-step diagnostic and resolution procedures for Linux-based ECS instances.
  Trigger: problem,troubleshoot,error,错误,排查,FAQ,诊断,问题,故障,异常,失败,报错,解决,systemd,cron,dnf更新,yum安装,pip安装,依赖库,内核,内核模块,合规检查,备份恢复,安全加固,定时任务,崩溃,性能监控,性能调优,文件修复,日志分析,日志轮转,服务管理,权限错误,监控,磁盘空间,系统优化,系统内部,系统启动,系统更新,系统服务,系统运维,系统配置,脚本,自动化,资源使用,软件包,进程,驱动,GuestOS,操作系统
---

# ECS 实例管理 (Instance Management) Troubleshooting Guide

## 问题索引 (Problem Index)

| 问题 | 症状 | 严重程度 | 解决方案概要 |
|------|------|---------|------------|
| pip安装提示“No space left on device” | Error message: `No space left on device` despite sufficient disk space | Medium | Set TMPDIR environment variable or resize tmpfs |
| yum无法安装httpd after 宝塔面板安装 | Error message: `no package httpd available` | Medium | Comment out the last line in /etc/yum.conf |
| Linux系统启动缓慢 | System takes unusually long to boot | Medium | Use systemd-analyze to identify slow services |
| dnf自动更新导致周期性磁盘I/O升高 | Periodic high disk I/O every few hours | High | Disable dnf-automatic services and cron jobs |
| SSH启动失败 due to missing libcrypto.so.1.1 | Error: `error while loading shared libraries: libcrypto.so.1.1` | High | Repair system disk by attaching to another instance |

## 问题详解 (Problem Details)

### Problem 1: pip安装提示“No space left on device” despite sufficient disk space

**症状 (Symptoms)**
- Error message: `No space left on device`
- Behavior: `pip install` fails even though `df -h` shows ample space on root and home partitions
- Context: Occurs during Python package installation on Linux ECS instances using default `/tmp` directory

**原因 (Root Cause)**
- The `/tmp` directory is mounted as a `tmpfs` RAM-based filesystem with limited size (often 50% of RAM)
- Large pip installations require temporary space exceeding the `tmpfs` capacity, triggering the misleading "no space" error

**解决方案 (Solution)**
1. Specify an alternative temporary directory with more space:
   ```bash
   TMPDIR=/var/tmp pip install <package_name>
   ```
2. Alternatively, permanently increase the `tmpfs` size by remounting (requires root):
   ```bash
   sudo mount -o remount,size=2G /tmp
   ```
   To make this persistent across reboots, add to `/etc/fstab`:
   ```text
   tmpfs /tmp tmpfs defaults,size=2G 0 0
   ```

**验证 (Verification)**
- Run the pip install command again with the new `TMPDIR`:
  ```bash
  TMPDIR=/var/tmp pip install --dry-run requests
  ```
- Expected behavior: No "No space left on device" error; installation proceeds or completes successfully

### Problem 2: yum无法安装httpd after installing 宝塔面板

**症状 (Symptoms)**
- Error message: `no package httpd available`
- Behavior: `yum install httpd` fails to find the package after 宝塔 (BT Panel) installation
- Context: Occurs on CentOS/Alibaba Cloud Linux systems post-BT Panel setup

**原因 (Root Cause)**
- 宝塔面板 modifies `/etc/yum.conf` and adds a restrictive configuration line that disables repository access for certain packages
- Specifically, it appends a line like `exclude=httpd*` or similar that blocks httpd availability

**解决方案 (Solution)**
1. Open the yum configuration file:
   ```bash
   sudo vi /etc/yum.conf
   ```
2. Locate and comment out the last line (typically an `exclude=` directive):
   ```ini
   # exclude=httpd*
   ```
3. Save the file and retry the installation:
   ```bash
   sudo yum clean all
   sudo yum install httpd
   ```

**验证 (Verification)**
- After commenting the line, run:
  ```bash
  yum list available httpd
  ```
- Expected output: Shows available httpd package version(s) without error

### Problem 3: Linux系统启动缓慢

**症状 (Symptoms)**
- Behavior: ECS instance takes significantly longer than expected to become reachable after reboot
- Context: Occurs after system updates, new service installations, or configuration changes

**原因 (Root Cause)**
- One or more systemd services are taking excessive time during boot sequence
- Common culprits include network-dependent services, disk checks, or misconfigured units

**解决方案 (Solution)**
1. Get overall boot time baseline:
   ```bash
   systemd-analyze
   ```
2. Identify the slowest services:
   ```bash
   systemd-analyze blame
   ```
3. Analyze the critical chain (services blocking boot completion):
   ```bash
   systemd-analyze critical-chain
   ```
4. Visualize boot timeline (optional, requires graphical access or download):
   ```bash
   systemd-analyze plot > boot.svg
   ```
5. Based on findings, disable or reconfigure problematic services:
   ```bash
   sudo systemctl disable <slow-service>.service
   ```

**验证 (Verification)**
- Reboot the instance and measure boot time:
  ```bash
  uptime  # check since last boot
  ```
- Compare with previous boot times; should show significant improvement

### Problem 4: dnf自动更新导致周期性磁盘I/O升高

**症状 (Symptoms)**
- Behavior: Disk I/O usage spikes periodically (e.g., every 6 hours) without user-initiated activity
- Context: Observed on Alibaba Cloud Linux 3 or CentOS 8+ instances with default configurations

**原因 (Root Cause)**
- The `dnf-automatic` service and associated cron jobs perform automatic security metadata refreshes
- These operations scan package repositories and update local cache, causing temporary high disk I/O

**解决方案 (Solution)**
1. Stop and disable the dnf-automatic services:
   ```bash
   sudo systemctl stop dnf-automatic.timer
   sudo systemctl disable dnf-automatic.timer
   sudo systemctl stop dnf-automatic.service
   sudo systemctl disable dnf-automatic.service
   ```
2. Additionally, comment out related cron entries:
   ```bash
   sudo sed -i 's/^/#/' /etc/cron.d/dnf-automatic
   ```
3. If using `update-motd` scripts that trigger dnf checks, disable them:
   ```bash
   sudo chmod -x /etc/update-motd.d/*
   ```

**验证 (Verification)**
- Monitor disk I/O over time using:
  ```bash
  iostat -x 5
  ```
- Expected behavior: No periodic I/O spikes matching the previous pattern (e.g., every 6 hours)

### Problem 5: SSH服务启动失败 due to missing libcrypto.so.1.1

**症状 (Symptoms)**
- Error message: `error while loading shared libraries: libcrypto.so.1.1: cannot open shared object file: No such file or directory`
- Behavior: `systemctl start sshd` fails; SSH connections impossible
- Context: Occurs after partial system updates, disk corruption, or accidental library deletion

**原因 (Root Cause)**
- The OpenSSL shared library `libcrypto.so.1.1` is missing or corrupted in `/lib64/` or `/usr/lib64/`
- SSH daemon depends on this library and cannot start without it

**解决方案 (Solution)**
1. In the ECS console, navigate to the affected instance and **stop** it.
2. Go to **Disks** tab and **detach** the system disk.
3. Attach the detached system disk to a **healthy helper instance** (same OS version, same zone).
4. On the helper instance, mount the attached disk:
   ```bash
   sudo mkdir /mnt/broken
   sudo mount /dev/vdb1 /mnt/broken  # adjust device name as needed
   ```
5. Copy the correct library from the helper instance to the broken system:
   ```bash
   sudo cp /lib64/libcrypto.so.1.1 /mnt/broken/lib64/
   # Or reinstall openssl if multiple files are missing:
   sudo chroot /mnt/broken
   yum reinstall openssl-libs -y
   exit
   ```
6. Unmount the disk:
   ```bash
   sudo umount /mnt/broken
   ```
7. In the console, detach the disk from the helper instance and reattach it as the system disk to the original instance.
8. Start the original instance.

**验证 (Verification)**
- After restart, attempt to start SSH:
  ```bash
  sudo systemctl start sshd
  sudo systemctl status sshd
  ```
- Expected output: Active (running) state with no library errors

## 常见问题 (FAQ)

**Q: How do I check if my ECS instance is experiencing disk I/O bottlenecks?**
A: Use `iostat -x 1` to monitor disk utilization (`%util`) and await time (`await`). Values consistently above 80% for `%util` or high `await` (>20ms) indicate I/O pressure. Also check `iotop` for per-process I/O usage.

**Q: What permissions are required to manage system services on ECS instances?**
A: Managing systemd services (start/stop/enable) requires root privileges or membership in the `wheel` group with sudo access. Use `sudo systemctl ...` for service operations. Direct modification of `/etc` configuration files also requires root.

**Q: How can I enable detailed boot logging for systemd troubleshooting?**
A: Add `systemd.log_level=debug` to the kernel command line via GRUB, or set `LogLevel=debug` in `/etc/systemd/system.conf`. Then use `journalctl -b` to view verbose boot logs. Remember to revert after diagnosis to avoid log flooding.

**Q: Why does my system still show high I/O after disabling dnf-automatic?**
A: Check for other scheduled tasks: inspect `/etc/cron.d/`, `/etc/cron.hourly/`, and user crontabs (`crontab -l`). Also verify that `motd` scripts aren't triggering package checks—disable `/etc/update-motd.d/*` scripts if they call `dnf` or `yum`.

**Q: Can I repair system files without detaching the disk?**
A: Only if the instance can still boot into rescue mode or single-user mode. If the system is unbootable (e.g., missing critical libraries like libcrypto), disk detachment and attachment to a helper instance is the recommended and reliable method.