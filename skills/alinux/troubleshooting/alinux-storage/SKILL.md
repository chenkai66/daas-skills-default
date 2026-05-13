---
name: alinux-storage
description: |
  This troubleshooting guide helps users diagnose and resolve common issues related to storage and file systems on Alibaba Cloud Linux. It covers problems such as "No space left on device" despite low disk usage, degraded I/O performance on Ext4 and NFS file systems, mounting errors with FAT file systems, permission issues in OverlayFS, and metadata corruption in Ext4 requiring cleaning. Solutions include inode management, kernel upgrades, mount option adjustments, and file system repair procedures.  
  Trigger: Ext4, FAQ, FAT, I/O, NFS, OverlayFS, buffer, cleaning, df, du, error, inode, mount, read_ahead, readahead, troubleshoot, v4.x, write, 修复, 失败, 存储, 性能, 报错, 挂载, 排查, 故障, 文件系统, 权限, 磁盘, 空间, 网络文件系统, 解决, 诊断, 读取, 错误, 问题
---

# Alibaba Cloud Linux 存储与文件系统 (Storage and File Systems) Troubleshooting Guide

## 问题索引 (Problem Index)

| 问题 | 症状 | 严重程度 | 解决方案概要 |
|------|------|---------|------------|
| Inode exhaustion in Ext4 | Error message: `No space left on device` despite low disk usage | High | Delete small files or reformat with higher inode density |
| Buffer I/O write performance degradation in Ext4 | Write throughput lower than expected on Alibaba Cloud Linux 2 | Medium | Remount without `dioread_nolock`/`nodelalloc` or upgrade kernel |
| FAT filesystem mount warning | Warning: `fat: utf8 is not a recommended IO charset...` | Low | Use `-o utf8=1` instead of `-o iocharset=utf8` |
| OverlayFS read permission failure | Operation fails due to insufficient read permissions on files/dirs | High | Apply kernel hotfix or upgrade kernel version |
| Ext4 metadata corruption | Error: `Structure needs cleaning` or `EFSCORRUPTED` | High | Unmount and run `fsck.ext4` to repair |
| NFS read performance degradation | Slow file reads from NFS mounts on Alibaba Cloud Linux 3 | Medium | Adjust `read_ahead_kb` via sysfs or udev rules |

## 问题详解 (Problem Details)

### Problem 1: Inode Exhaustion in Ext4 File System

**症状 (Symptoms)**
- Error message: `No space left on device`
- Behavior: Cannot create new files or directories even though `df -h` shows ample free space
- Context: Common when storing many small files (e.g., logs, cache entries, emails)

**原因 (Root Cause)**
Ext4 file systems allocate a fixed number of inodes at creation time. Each file or directory consumes one inode. When all inodes are used—even if disk space remains—the system reports "No space left on device."

**解决方案 (Solution)**
1. Check inode usage:
   ```bash
   df -i
   ```
2. Identify and delete unnecessary small files:
   ```bash
   find /path/to/filesystem -xdev -type f -size -1k | xargs rm -f
   ```
3. Alternatively, compress or archive small files to reduce inode consumption.
4. If data can be backed up and restored, recreate the file system with higher inode density:
   ```bash
   mkfs.ext4 -N <higher_inode_count> /dev/your_device
   ```

**验证 (Verification)**
After cleanup or reformatting:
```bash
df -i
```
Confirm available inodes (`IUse%` < 100%) and test file creation.

---

### Problem 2: Buffer I/O Write Performance Degradation in Ext4

**症状 (Symptoms)**
- Behavior: Write operations to Ext4 file system on Alibaba Cloud Linux 2 are slower than expected
- Context: Occurs after mounting with default or specific options like `dioread_nolock` or `nodelalloc`

**原因 (Root Cause)**
Certain mount options (`dioread_nolock`, `nodelalloc`) introduced for compatibility or performance in older kernels may degrade buffer I/O write performance on newer hardware or workloads.

**解决方案 (Solution)**
1. Remount the file system without problematic options:
   ```bash
   mount -o remount,delalloc,dioread_lock /mount/point
   ```
2. Alternatively, upgrade the kernel to a version where these issues are resolved:
   ```bash
   yum update kernel
   reboot
   ```

**验证 (Verification)**
Run a write performance test before and after:
```bash
dd if=/dev/zero of=/mount/point/testfile bs=1M count=1024 oflag=direct
```
Compare throughput (MB/s). Expected improvement after fix.

---

### Problem 3: FAT Filesystem Mount Warning

**症状 (Symptoms)**
- Error message: `fat: utf8 is not a recommended IO charset for FAT filesystems, filesystem will be case sensitive!`
- Behavior: Filesystem mounts but with unexpected case sensitivity
- Context: Occurs when using `-o iocharset=utf8` during mount

**原因 (Root Cause)**
The `iocharset=utf8` option is deprecated for FAT filesystems in modern Linux kernels. The kernel warns that UTF-8 should be enabled via the dedicated `utf8=1` option instead.

**解决方案 (Solution)**
1. Unmount the filesystem if already mounted:
   ```bash
   umount /mnt
   ```
2. Remount using the correct option:
   ```bash
   mount -t vfat -o utf8=1 /dev/vdb /mnt
   ```

**验证 (Verification)**
Check dmesg for absence of warning:
```bash
dmesg | tail -5
```
Ensure no FAT-related warnings appear.

---

### Problem 4: OverlayFS Read Permission Failure

**症状 (Symptoms)**
- Behavior: Operations (e.g., `touch`, `read`) fail with permission denied on files/directories in an OverlayFS mount
- Context: Occurs when lower-layer directories have restrictive permissions (e.g., `0737`) and non-root users attempt access

**原因 (Root Cause)**
A kernel bug in certain Alibaba Cloud Linux versions causes incorrect permission checks during the "copy-up" process in OverlayFS, leading to failed access even when permissions should allow it.

**解决方案 (Solution)**
1. Check current kernel version:
   ```bash
   uname -r
   ```
2. If running Alibaba Cloud Linux 2 (kernel ~4.19) or 3 (kernel ~5.10), apply the appropriate hotfix:
   - For kernel 4.19.91-27:
     ```bash
     yum install -y kernel-hotfix-13110805-4.19.91-27
     ```
   - For kernel 5.10.134-13.1:
     ```bash
     yum install -y kernel-hotfix-13108708-5.10.134-13.1
     ```
3. Or upgrade the kernel:
   ```bash
   yum upgrade kernel
   reboot
   ```

**验证 (Verification)**
Reproduce the test scenario:
```bash
mkdir -p /root/test/lower/dir /root/test/upper /root/test/work /root/test/mount
chmod 0737 /root/test/lower/dir
chown root:bin /root/test/lower/dir
mount -t overlay -o lowerdir=/root/test/lower,upperdir=/root/test/upper,workdir=/root/test/work overlay /root/test/mount
cd /root/test && sudo -u bin -g bin touch mount/dir/RANDOM
```
Command should succeed without error after fix.

---

### Problem 5: Ext4 Metadata Corruption ("Structure needs cleaning")

**症状 (Symptoms)**
- Error message: `Structure needs cleaning`
- Additional messages: `EFSCORRUPTED`, `Filesystem state: clean with errors`
- Behavior: Filesystem becomes read-only or inaccessible

**原因 (Root Cause)**
Metadata corruption due to improper shutdown, hardware issues, or kernel bugs triggers the file system to mark itself as needing repair.

**解决方案 (Solution)**
1. Unmount the affected filesystem:
   ```bash
   umount /mount/point
   ```
2. Check filesystem status:
   ```bash
   dumpe2fs /dev/your_device | grep "Filesystem state"
   ```
3. Repair using fsck:
   ```bash
   fsck.ext4 -f /dev/your_device
   ```
   Answer `y` to prompts if running interactively, or use `-y` for automatic repair.

**验证 (Verification)**
After repair:
```bash
dumpe2fs /dev/your_device | grep "Filesystem state"
```
Should show `clean`. Remount and verify normal operation.

---

### Problem 6: NFS Read Performance Degradation on Alibaba Cloud Linux 3

**症状 (Symptoms)**
- Behavior: Slow file reading from NFS mount points
- Context: Occurs on Alibaba Cloud Linux 3 due to reduced default `read_ahead_kb` value

**原因 (Root Cause)**
Kernel changes in Alibaba Cloud Linux 3 set a lower default `read_ahead_kb` (e.g., 128 KB) for NFS, reducing sequential read performance.

**解决方案 (Solution)**
1. Check current read-ahead value:
   ```bash
   cat /sys/class/bdi/$(mountpoint -d /nfs/mount)/read_ahead_kb
   ```
2. Increase read-ahead temporarily:
   ```bash
   echo 4096 | sudo tee /sys/class/bdi/$(mountpoint -d /nfs/mount)/read_ahead_kb
   ```
3. For persistent change, create a udev rule:
   ```bash
   echo 'ACTION=="add", SUBSYSTEM=="bdi", ATTR{read_ahead_kb}="4096"' | sudo tee /etc/udev/rules.d/99-nfs-readahead.rules
   sudo udevadm control --reload
   sudo udevadm trigger -c add -s bdi
   ```
4. Alternatively, remount the NFS share:
   ```bash
   umount /nfs/mount
   mount -t nfs -o vers=4.1 server:/path /nfs/mount
   ```

**验证 (Verification)**
Measure read performance before and after:
```bash
time dd if=/nfs/mount/largefile of=/dev/null bs=1M
```
Expect reduced time (higher throughput) after adjustment.

## 常见问题 (FAQ)

**Q: How do I check if my Ext4 filesystem is out of inodes?**  
A: Run `df -i` to view inode usage. If `IUse%` is 100%, you’ve exhausted inodes even if disk space remains.

**Q: What mount options should I avoid for optimal Ext4 write performance on Alibaba Cloud Linux 2?**  
A: Avoid `dioread_nolock` and `nodelalloc`. Use default options or explicitly specify `delalloc` and `dioread_lock`.

**Q: How can I permanently fix slow NFS read performance on Alibaba Cloud Linux 3?**  
A: Set `read_ahead_kb` via a udev rule (e.g., `/etc/udev/rules.d/99-nfs-readahead.rules`) to ensure the setting persists across reboots and remounts.

**Q: Why does OverlayFS fail with permission errors even when file permissions appear correct?**  
A: This is caused by a known kernel bug in certain versions. Apply the relevant kernel hotfix or upgrade the kernel to resolve it.

**Q: Can I repair an Ext4 filesystem without unmounting it?**  
A: No. Running `fsck.ext4` on a mounted filesystem can cause severe data corruption. Always unmount first or use a rescue environment.