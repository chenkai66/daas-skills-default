---
name: alinux-networking
description: |
  This troubleshooting guide helps users diagnose and resolve common networking and performance issues on Alibaba Cloud Linux, including NFS mount failures, routing configuration problems, SMC (Shared Memory Communication) errors, TCP BBR congestion control impacts, and unexpected `ss` command output. It covers error messages, root causes, step-by-step fixes, and verification methods based on official documentation.
  Trigger: BBR, FAQ, GPU, NFS, SMC, Send-Q, TCP, error, mount, socket, ss, ss命令, troubleshoot, 优化, 失败, 性能, 报错, 拥塞控制, 排查, 故障, 状态, 网络, 诊断, 路由, 连接, 错误, 问题
---

# Alibaba Cloud Linux 网络管理与性能 (Networking and Performance) Troubleshooting Guide

## 问题索引 (Problem Index)

| 问题 | 症状 | 严重程度 | 解决方案概要 |
|------|------|---------|------------|
| NFS文件系统挂载失败 (NFS Mount Failure) | Error message: `mount.nfs: access denied by server` or `mount.nfs: requested NFS version or transport protocol is not supported` | High | Install nfs-utils, verify exports with `no_root_squash`, and use correct mount syntax |
| 无法查询或配置路由信息 (Routing Configuration Failure) | Command like `ip route` fails or returns incomplete results; policy-based routes missing | Medium | Ensure kernel version supports advanced routing; use appropriate tools for Alibaba Cloud Linux 2 |
| SMC连接回退到TCP (SMC Falls Back to TCP) | Error message: `SMC falls back to TCP` or `No SMC-D or SMC-R devices available` | Medium | Verify eRDMA support, check peer compatibility, and ensure sufficient RDMA resources |
| TCP BBR影响网络性能 (BBR Degrades Network Performance) | High CPU usage, reduced throughput in internal networks | Medium | Switch from BBR to CUBIC or apply `tc-fq` scheduler |
| ss命令显示Send-Q为0 (ss Shows Send-Q as 0) | Output of `ss -lnt` shows `Send-Q` column as 0 for listening sockets | Low | Upgrade kernel to include `tcp_diag` module for accurate diagnostics |

## 问题详解 (Problem Details)

### Problem 1: NFS文件系统挂载失败 (NFS Mount Failure)

**症状 (Symptoms)**
- Error message: `mount.nfs: access denied by server`
- Error message: `mount.nfs: requested NFS version or transport protocol is not supported`
- Behavior: Mount command hangs or fails immediately
- Context: Occurs when mounting an NFS share from a remote server to an Alibaba Cloud Linux 2/3 ECS instance

**原因 (Root Cause)**
- Missing `nfs-utils` and `rpcbind` packages on the client
- Server-side `/etc/exports` lacks `no_root_squash` for root access
- Incorrect mount syntax or unsupported NFS version/protocol

**解决方案 (Solution)**
1. Install required packages:
   ```bash
   sudo yum install -y nfs-utils rpcbind
   ```
2. Verify NFS utilities are installed:
   ```bash
   sudo yum list installed | grep nfs-utils
   ```
3. On the NFS server, ensure the export directory allows root access:
   ```bash
   sudo mkdir -p /nfs/testdir
   sudo vim /etc/exports
   ```
   Add line (replace `<client_ip>`):
```text
   /nfs/testdir <client_ip>(rw,sync,no_root_squash)
   ```
4. Reload exports on the server:
   ```bash
   sudo exportfs -r
   ```
5. Mount using explicit NFS type:
   ```bash
   sudo mount -t nfs <server_ip>:/directory /mnt
   ```

**验证 (Verification)**
- Run `df -h` to confirm the NFS filesystem is mounted
- Create a test file in `/mnt` and verify it appears on the server

### Problem 2: 无法查询或配置路由信息 (Routing Configuration Failure)

**症状 (Symptoms)**
- Commands like `ip route show table all` return incomplete or no policy-based routes
- Custom route tables not visible or modifiable
- Context: Occurs on Alibaba Cloud Linux 2 instances with older kernel versions

**原因 (Root Cause)**
- Alibaba Cloud Linux 2 uses a customized kernel that may limit visibility of certain routing features in user space
- Policy-based routing (PBR) requires specific kernel support and tooling

**解决方案 (Solution)**
1. Confirm kernel version:
   ```bash
   uname -r
   ```
2. Use standard `ip route` commands for basic routing:
   ```bash
   ip route show
   ```
3. For advanced routing, ensure you are using Alibaba Cloud Linux 2 with a supported kernel version (≥ 4.19)
4. Avoid relying on legacy tools like `route`; prefer `ip route` for consistency

**验证 (Verification)**
- After adding a test route, verify it appears:
  ```bash
  sudo ip route add 192.168.100.0/24 via 10.0.0.1
  ip route show | grep 192.168.100.0
  ```

### Problem 3: SMC连接回退到TCP (SMC Falls Back to TCP)

**症状 (Symptoms)**
- Error message: `SMC falls back to TCP`
- Error message: `No SMC-D or SMC-R devices available`
- Error message: `Peer does not support SMC`
- Behavior: Applications show no performance improvement despite SMC being enabled
- Context: Occurs when using SMC-R over eRDMA-capable instances

**原因 (Root Cause)**
- Local or remote host lacks eRDMA/SMC-R hardware or driver support
- Insufficient RDMA resources (e.g., queue pairs, memory regions)
- Application uses unsupported features like `MSG_FASTOPEN`
- Peer system does not have SMC enabled

**解决方案 (Solution)**
1. Verify SMC is enabled:
   ```bash
   cat /proc/sys/net/smc/enable
   # Should return 1
   ```
2. Check for available SMC devices:
   ```bash
   ls /dev/smcr*
   ```
3. Ensure both endpoints support SMC-R and are in the same region/zone with eRDMA
4. Avoid using `MSG_FASTOPEN` with SMC sockets
5. Monitor cause codes in logs (e.g., `0x03010000` = peer doesn’t support SMC)

**验证 (Verification)**
- Use `ss -i` to check active connections:
  ```bash
  ss -tni | grep smc
  ```
- Successful SMC connections will show `smc` in the output

### Problem 4: TCP BBR影响网络性能 (BBR Degrades Network Performance)

**症状 (Symptoms)**
- High CPU utilization during network transfers
- Lower than expected throughput in internal (VPC) networks
- Context: Default TCP congestion control is BBR in Alibaba Cloud Linux 2

**原因 (Root Cause)**
- BBR is optimized for high-bandwidth, high-latency Internet paths, not low-latency internal networks
- BBR can increase CPU overhead due to its pacing and bandwidth estimation logic

**解决方案 (Solution)**
1. Switch to CUBIC for internal networks:
   ```bash
   echo 'net.core.default_qdisc=fq' | sudo tee -a /etc/sysctl.conf
   echo 'net.ipv4.tcp_congestion_control=cubic' | sudo tee -a /etc/sysctl.conf
   sudo sysctl -p
   ```
2. For Internet-facing services, keep BBR but optimize queuing:
   ```bash
   sudo tc qdisc replace dev eth0 root fq
   ```
3. Alternatively, apply `tc-fq` scheduler to reduce CPU usage:
   ```bash
   echo 'net.core.default_qdisc=fq' | sudo tee /etc/sysctl.d/90-fq.conf
   sudo sysctl --system
   ```
4. Consider upgrading to the latest Alibaba Cloud Linux kernel for improved BBR efficiency

**验证 (Verification)**
- Confirm congestion control algorithm:
  ```bash
  sysctl net.ipv4.tcp_congestion_control
  ```
- Monitor CPU usage during network load tests before and after change

### Problem 5: ss命令显示Send-Q为0 (ss Shows Send-Q as 0)

**症状 (Symptoms)**
- Error message: `Send-Q return value is 0`
- Behavior: `ss -lnt` shows `Send-Q` column as 0 for all listening TCP sockets
- Context: Observed on Alibaba Cloud Linux 2 with older kernels

**原因 (Root Cause)**
- The `tcp_diag` kernel module is not built into the kernel
- `ss` falls back to reading `/proc/net/tcp`, which does not provide accurate `Send-Q` (listen backlog) values

**解决方案 (Solution)**
1. Upgrade the kernel to a version that includes `tcp_diag`:
   ```bash
   sudo yum update kernel
   sudo reboot
   ```
2. After upgrade, verify `tcp_diag` is available:
   ```bash
   lsmod | grep tcp_diag
   # Or check if built-in:
   grep TCP_DIAG /boot/config-$(uname -r)
   ```

**验证 (Verification)**
- Run `ss -lnt` again; `Send-Q` should now reflect the actual listen backlog (e.g., 128, 511)
- Compare with application’s configured backlog value (e.g., from `listen()` syscall)

## 常见问题 (FAQ)

**Q: How do I check if SMC is working correctly on my Alibaba Cloud Linux 3 instance?**  
A: Run `ss -i` and look for `smc` in the connection details. You can also check `/proc/sys/net/smc/enable` (should be 1) and verify eRDMA device availability under `/dev/smcr*`. Ensure both endpoints support SMC-R and are in compatible zones.

**Q: What permissions are required to mount an NFS file system from a remote server?**  
A: The NFS client must have `nfs-utils` and `rpcbind` installed. On the server, the exported directory must grant access to the client IP in `/etc/exports`, typically with options like `(rw,sync,no_root_squash)` to allow root access. Firewall rules must permit NFS (port 2049) and RPC (port 111) traffic.

**Q: Why does BBR cause high CPU usage in internal networks, and how can I fix it?**  
A: BBR is designed for Internet-scale networks with variable latency and packet loss. In stable, low-latency VPC environments, it adds unnecessary computational overhead. Switch to the CUBIC algorithm using `sysctl net.ipv4.tcp_congestion_control=cubic` and apply the `fq` queuing discipline to reduce CPU load.

**Q: How do I enable debug logging for network issues on Alibaba Cloud Linux?**  
A: Enable dynamic debugging for networking subsystems:
```bash
echo 'module tcp_diag +p' | sudo tee /sys/kernel/debug/dynamic_debug/control
```
Also check `/var/log/messages` and use `dmesg` for kernel-level network events. For SMC, monitor `/proc/net/smc/` statistics.

**Q: What should I do if my custom route table disappears after a reboot?**  
A: Persistent routing rules must be added via configuration files. On Alibaba Cloud Linux, use `/etc/sysconfig/network-scripts/route-<interface>` or create a systemd service/script that runs `ip route` commands at boot. Avoid relying on runtime-only configurations.