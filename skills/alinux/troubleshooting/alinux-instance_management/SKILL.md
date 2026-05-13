---
name: alinux-instance_management
description: |
  This troubleshooting guide covers common issues related to Alibaba Cloud Linux instance management, including system crashes due to inode release, Page Fault exceptions causing instance downtime, Ext4 filesystem resizing errors, instance boot failures after package installation, pod deletion problems in containerized environments, and kernel upgrade failures. It provides step-by-step diagnostic and resolution procedures based on official documentation.
  Trigger: 问题,troubleshoot,错误,error,FAQ,排查,诊断,故障,报错,失败,实例,ECS,系统崩溃,Page Fault,Ext4,inode,内核,无法启动,pod删除,热修复,grubby,soft lockup,use-after-free,filesystem resize,GRUB corruption
---

# Alibaba Cloud Linux 实例管理 (Instance Management) Troubleshooting Guide

## 问题索引 (Problem Index)

| 问题 | 症状 | 严重程度 | 解决方案概要 |
|------|------|---------|------------|
| System crash due to released inode | `BUG: unable to handle kernel NULL pointer dereference at 0000000000000000` or `Oops: 0000 [#1] SMP PTI` | High | Apply kernel hot patch or upgrade to fixed kernel version |
| Instance downtime from Page Fault exception | `Kernel panic - not syncing: softlockup: hung tasks` or `soft lockup - CPU#7 stuck for 11s!` | High | Disable THP via MADV_NOHUGEPAGE or apply live patch |
| Ext4 filesystem resize failure | Errors like "super-block", "device busy", or "permission denied" during `resize2fs` | Medium | Unmount filesystem, run fsck, ensure partition is expanded first |
| Instance fails to start after alinux-base-setup install | GRUB boot failure after installing `alinux-base-setup-3.2-7.al8` | High | Repair GRUB config or update to patched package version |
| Pod deletion hangs indefinitely | Pod stuck in terminating state; process in D state (uninterruptible sleep) | Medium | Apply kernel live patch for cgroup suspension fix |
| Kernel upgrade fails with grubby error | `grubby: Qboot image not found` or initramfs generation failure | Medium | Fix /dev/root symlink and udev rules, clean dracut config |

## 问题详解 (Problem Details)

### Problem 1: System Crash Due to Released Inode (Use-After-Free in EXT4)

**症状 (Symptoms)**
- Error message: `BUG: unable to handle kernel NULL pointer dereference at 0000000000000000`
- Error message: `Oops: 0000 [#1] SMP PTI`
- Behavior: ECS instance becomes unresponsive or reboots unexpectedly
- Context: Occurs under heavy I/O load on EXT4 filesystem with JBD2 transactions

**原因 (Root Cause)**
- A race condition in the EXT4 filesystem causes a use-after-free (UAF) vulnerability when an inode is released while still being referenced in a JBD2 transaction
- This leads to a kernel NULL pointer dereference and system crash
- Affects specific kernel versions of Alibaba Cloud Linux 2 prior to fixes

**解决方案 (Solution)**
1. **For instances that can be restarted**: Upgrade to a kernel version that includes the fix:
   ```bash
   sudo yum update -y kernel
   sudo reboot
   ```
2. **For production systems requiring zero downtime**: Apply the official kernel live patch:
   ```bash
   # Check available live patches
   alinux-livepatch list
   # Apply the patch for CVE or UAF issue (exact name from patch catalog)
   alinux-livepatch apply <patch-id>
   ```

**验证 (Verification)**
- After applying the fix, monitor system stability under I/O load
- Check kernel logs for absence of the original error:
  ```bash
  dmesg | grep -i "null pointer\|oops"
  ```
- Expected output: No matching lines indicating the crash has been resolved

### Problem 2: Instance Downtime from Page Fault Exception (Soft Lockup)

**症状 (Symptoms)**
- Error message: `Kernel panic - not syncing: softlockup: hung tasks`
- Error message: `soft lockup - CPU#7 stuck for 11s!`
- Behavior: Instance becomes completely unresponsive, requires hard reboot
- Context: Occurs during memory-intensive operations with Transparent Huge Pages (THP) enabled

**原因 (Root Cause)**
- A Page Fault exception triggers a soft lockup when handling MADV_FREE operations with Transparent Huge Pages (THP)
- The kernel gets stuck in an uninterruptible state, leading to system hang
- Common in workloads using memory-mapped files or large anonymous mappings

**解决方案 (Solution)**
1. **Immediate mitigation**: Disable THP for affected applications by setting memory advice:
   ```c
   // In application code, before mmap():
   madvise(addr, length, MADV_NOHUGEPAGE);
   ```
2. **System-wide workaround** (if application changes aren't feasible):
   ```bash
   echo never > /sys/kernel/mm/transparent_hugepage/enabled
   ```
3. **Permanent fix**: Upgrade kernel or apply live patch:
   ```bash
   sudo yum update -y kernel
   sudo reboot
   # OR apply live patch if available
   alinux-livepatch apply <thp-fix-patch-id>
   ```

**验证 (Verification)**
- Confirm THP is disabled (if using workaround):
  ```bash
  cat /sys/kernel/mm/transparent_hugepage/enabled
  # Should show "[never]" highlighted
  ```
- Monitor for soft lockup messages:
  ```bash
  dmesg | grep -i "soft lockup"
  ```
- Expected: No new occurrences after fix

### Problem 3: Ext4 Filesystem Resize Failure

**症状 (Symptoms)**
- Error during `resize2fs`: "The filesystem is mounted", "Device or resource busy", "Permission denied", or super-block errors
- Behavior: Unable to expand or shrink Ext4 volume after disk resize
- Context: Attempting to resize filesystem without proper preparation steps

**原因 (Root Cause)**
- Filesystem is still mounted during resize attempt
- Underlying partition hasn't been expanded to match new disk size
- Filesystem inconsistencies prevent safe resizing
- Attempting to shrink without unmounting first

**解决方案 (Solution)**
1. **For expanding a filesystem**:
   ```bash
   # Check current layout
   lsblk --fs /dev/vdb
   # Expand partition first (assuming /dev/vdb1)
   sudo growpart /dev/vdb 1
   # Then resize filesystem
   sudo resize2fs /dev/vdb1
   ```
2. **For shrinking or if errors occur**:
   ```bash
   # Unmount first
   sudo umount /mnt/test
   # Check and repair filesystem
   sudo fsck -y /dev/vdb1
   # Then resize (e.g., to 50G)
   sudo resize2fs /dev/vdb1 50G
   # Remount
   sudo mount /dev/vdb1 /mnt/test
   ```

**验证 (Verification)**
- Confirm new size is reflected:
  ```bash
  df -h /mnt/test
  lsblk /dev/vdb
  ```
- Check for filesystem errors:
  ```bash
  dmesg | grep "EXT4-fs"
  ```
- Expected: No error messages and correct size reported

### Problem 4: Instance Fails to Start After alinux-base-setup Install

**症状 (Symptoms)**
- Behavior: Instance boots to GRUB rescue prompt or fails to load OS after installing `alinux-base-setup-3.2-7.al8`
- Context: Occurs immediately after package update on Alibaba Cloud Linux 3

**原因 (Root Cause)**
- The `alinux-base-setup-3.2-7.al8` package contains a bug that corrupts GRUB configuration
- GRUB cannot locate the correct boot image or configuration file
- Results in boot failure before OS initialization

**解决方案 (Solution)**
1. **Emergency boot recovery** (from GRUB rescue):
   ```bash
   # Find GRUB config
   search --no-floppy --file /boot/grub2/grub.cfg
   # Load config (replace <ID> with actual device ID from search)
   configfile (<ID>)/boot/grub2/grub.cfg
   ```
2. **Permanent fix after booting**:
   ```bash
   # Update to fixed version
   sudo yum clean all
   sudo yum update -y alinux-base-setup
   sudo reboot
   ```

**验证 (Verification)**
- Confirm package version is updated:
  ```bash
  rpm -q alinux-base-setup
  # Should show version newer than 3.2-7.al8
  ```
- Reboot successfully without manual GRUB intervention

### Problem 5: Pod Deletion Hangs Indefinitely

**症状 (Symptoms)**
- Behavior: Kubernetes pod remains in "Terminating" state indefinitely
- Error message: Process observed in D state (uninterruptible sleep)
- Context: Occurs on Alibaba Cloud Linux 2 instances running container workloads

**原因 (Root Cause)**
- When a process triggers a coredump, its cgroup may be suspended before cleanup completes
- Threads enter exiting state but cannot proceed, preventing cgroup resumption
- Kubernetes cannot delete the pod because underlying processes never fully exit

**解决方案 (Solution)**
1. **Apply kernel live patch** (recommended):
   ```bash
   # List available patches
   alinux-livepatch list
   # Apply cgroup suspension fix
   alinux-livepatch apply <cgroup-fix-patch-id>
   ```
2. **Temporary workaround** (not recommended for production):
   - Manually kill stuck processes (risky):
     ```bash
     # Identify D-state processes
     ps aux | awk '$8 ~ /D/'
     # Force kill (may cause data loss)
     sudo kill -9 <pid>
     ```

**验证 (Verification)**
- After patching, delete a test pod and confirm it terminates within expected time
- Monitor for D-state processes:
  ```bash
  ps aux | awk '$8 ~ /D/ && NR>1'
  ```
- Expected: Empty output under normal conditions

### Problem 6: Kernel Upgrade Fails with grubby Error

**症状 (Symptoms)**
- Error during `yum update kernel`: `grubby: Qboot image not found` or initramfs generation failure
- Behavior: New kernel installed but not bootable; system reverts to old kernel
- Context: Attempting kernel upgrade on Alibaba Cloud Linux 2

**原因 (Root Cause)**
- Missing `/dev/root` symlink required by Qboot and initramfs generation
- Incorrect udev rules prevent creation of necessary device links
- Conflicting dracut configuration files interfere with initramfs build

**解决方案 (Solution)**
1. **Fix device symlink and udev rules**:
   ```bash
   # Create root symlink (adjust vda1 to your root device)
   sudo ln -sf /dev/vda1 /dev/root
   # Update udev rules to persist the symlink
   sudo sed -i '/ACTION=="remove"/a\
   \
   # create symbol link for /dev/root\
   ACTION!="remove", SUBSYSTEM=="block", ENV{MAJOR}=="254", ENV{MINOR}=="1", SYMLINK+="root"' /usr/lib/udev/rules.d/60-persistent-storage.rules
   ```
2. **Clean dracut configuration**:
   ```bash
   sudo rm -rf /etc/dracut.conf.d/*
   ```
3. **Retry kernel upgrade**:
   ```bash
   sudo yum update -y kernel
   sudo reboot
   ```

**验证 (Verification)**
- Confirm new kernel is active:
  ```bash
  uname -r
  ```
- Check that `/dev/root` exists and points correctly:
  ```bash
  ls -l /dev/root
  # Should show symlink to actual root partition
  ```

## 常见问题 (FAQ)

**Q: How do I check if my Alibaba Cloud Linux instance is affected by the inode release crash?**
A: Check kernel logs for the specific error messages: `dmesg | grep -E "NULL pointer dereference|Oops.*SMP"`. If found, verify your kernel version with `uname -r` and compare against fixed versions in the release notes.

**Q: What permissions are required to perform filesystem resizing operations?**
A: You need root privileges to run `resize2fs`, `growpart`, and `fsck`. The filesystem must be unmounted for shrinking operations, and the underlying partition must be expanded before growing the filesystem.

**Q: How do I enable debug logging for kernel-related issues?**
A: Increase kernel log verbosity by adding `loglevel=8` to the kernel command line in GRUB, or dynamically adjust with `echo 8 > /proc/sys/kernel/printk`. For persistent changes, modify `/etc/default/grub` and run `grub2-mkconfig`.

**Q: What are the common causes of GRUB boot failures after package updates?**
A: Corrupted GRUB configuration, missing initramfs images, incorrect root device detection, or bugs in setup packages (like the known issue with `alinux-base-setup-3.2-7.al8`). Always verify package changelogs before updating critical system components.

**Q: How do I roll back a failed kernel upgrade?**
A: Reboot and select the previous kernel version from the GRUB menu. Then remove the problematic kernel: `sudo yum remove kernel-<bad-version>`. Ensure at least one working kernel remains installed before removal.