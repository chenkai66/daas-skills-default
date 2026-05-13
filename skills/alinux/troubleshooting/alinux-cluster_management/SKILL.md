---
name: alinux-cluster_management
description: |
  This troubleshooting guide covers common issues related to cluster management in Alibaba Cloud Linux, including node health check failures, connectivity problems between cluster nodes, and diagnostic tool errors. It provides step-by-step solutions for diagnosing and resolving these issues based on system logs, performance metrics, and built-in diagnostic utilities. The guide also includes best practices for verifying cluster stability and interpreting health check results.
  Trigger: 问题,troubleshoot,error,错误,排查,FAQ,诊断,故障,报错,失败,集群,节点,健康检查,node,cluster,connectivity,timeout,permission,log analysis,performance analysis,monitoring,diagnostics,system check,configuration error,service unavailable
---

# Alibaba Cloud Linux 集群管理 (Cluster Management) Troubleshooting Guide

## 问题索引 (Problem Index)

| 问题 | 症状 | 严重程度 | 解决方案概要 |
|------|------|---------|------------|
| Node Health Check Fails | `Node diagnostics report shows critical status` | High | Run built-in diagnostics and review system logs |
| Cluster Node Unreachable | `Connection timeout when accessing node via SSH or API` | High | Verify network security group rules and node status |
| Diagnostic Tool Execution Error | `Command 'aliyun-node-diag' returns permission denied` | Medium | Grant required permissions or run with elevated privileges |

## 问题详解 (Problem Details)

### Problem 1: Node Health Check Fails

**症状 (Symptoms)**
- Error message: `Node diagnostics report shows critical status`
- Behavior: The node appears unhealthy in the cluster management console; workloads may be rescheduled
- Context: Occurs after system updates, high resource utilization, or hardware issues

**原因 (Root Cause)**
- The node may be experiencing high CPU/memory usage, disk I/O bottlenecks, or kernel panics
- System services required for cluster operation (e.g., kubelet, containerd) may have crashed or become unresponsive
- Underlying hardware or virtualization layer issues can also trigger health check failures

**解决方案 (Solution)**
1. Run the built-in node diagnostics tool:
   ```bash
   aliyun-node-diag --full
   ```
2. Review the generated report located at `/var/log/aliyun/node-diag-report-$(date +%Y%m%d).tar.gz`
3. Check key system logs for errors:
   ```bash
   journalctl -u kubelet --since "1 hour ago"
   dmesg | tail -50
   ```
4. If resource exhaustion is detected, identify and terminate problematic processes:
   ```bash
   top -o %CPU
   # or
   iotop -o
   ```

**验证 (Verification)**
- Re-run the health check command and confirm the status changes to `healthy`
- Expected output: `Node diagnostics report shows healthy status`
- Verify that the node rejoins the cluster and accepts new workloads

### Problem 2: Cluster Node Unreachable

**症状 (Symptoms)**
- Error message: `Connection timeout when accessing node via SSH or API`
- Behavior: Unable to connect to the node using standard remote access methods
- Context: Typically occurs after network configuration changes or unexpected node shutdown

**原因 (Root Cause)**
- Security group rules may block inbound traffic on required ports (e.g., 22 for SSH, 6443 for Kubernetes API)
- The node instance may be in a stopped or impaired state in the cloud console
- Network ACLs or route table misconfigurations can prevent traffic from reaching the node

**解决方案 (Solution)**
1. Check the node instance status in the Alibaba Cloud ECS console — ensure it is in `Running` state
2. Verify security group rules allow inbound traffic from your IP or management subnet:
   - Port 22 (SSH)
   - Port 6443 (Kubernetes API server, if applicable)
   - Custom application ports
3. Test basic connectivity using ping (if ICMP is allowed):
   ```bash
   ping <node-private-ip>
   ```
4. If ping fails but the instance is running, inspect VPC route tables and network ACLs

**验证 (Verification)**
- Successfully establish an SSH connection to the node:
  ```bash
  ssh alinux@<node-public-ip>
  ```
- Confirm expected response time (< 1s latency indicates healthy network path)

### Problem 3: Diagnostic Tool Execution Error

**症状 (Symptoms)**
- Error message: `Command 'aliyun-node-diag' returns permission denied`
- Behavior: Diagnostic commands fail immediately with access errors
- Context: Occurs when running diagnostics as a non-root user without proper sudo rights

**原因 (Root Cause)**
- The `aliyun-node-diag` tool requires root privileges to access system logs, kernel parameters, and process information
- User account lacks sudo permissions or the tool binary has restrictive file permissions

**解决方案 (Solution)**
1. Run the diagnostic tool with sudo:
   ```bash
   sudo aliyun-node-diag --basic
   ```
2. If sudo is not available, contact your system administrator to grant necessary permissions
3. Alternatively, verify file permissions on the diagnostic binary:
   ```bash
   ls -l /usr/bin/aliyun-node-diag
   ```
   Expected permissions: `-rwxr-xr-x` (executable by all)

**验证 (Verification)**
- Command executes without permission errors and generates a diagnostic report
- Output includes sections like `System Info`, `Resource Usage`, and `Service Status`

## 常见问题 (FAQ)

**Q: How do I check if a cluster node is healthy?**  
A: Use the built-in `aliyun-node-diag --basic` command to perform a quick health assessment. You can also check the node status in the cluster management console or run `kubectl get nodes` if using Kubernetes.

**Q: What permissions are required to run node diagnostics?**  
A: The `aliyun-node-diag` tool requires root or sudo privileges to access system-level information such as kernel logs, process trees, and hardware metrics. Regular users cannot execute full diagnostics without elevation.

**Q: Where are diagnostic logs stored after running a health check?**  
A: Full diagnostic reports are archived as compressed tarballs in `/var/log/aliyun/` with filenames like `node-diag-report-YYYYMMDD.tar.gz`. Basic output is also printed directly to the terminal.

**Q: What are the common causes of node health check failures?**  
A: Common causes include high CPU or memory usage (>90% sustained), disk pressure (inodes or space exhausted), critical system service crashes (e.g., kubelet), and kernel-level errors visible in `dmesg`.

**Q: How can I enable more verbose logging for troubleshooting?**  
A: Use the `--verbose` flag with the diagnostic tool: `sudo aliyun-node-diag --full --verbose`. This increases log detail for resource monitoring, service checks, and network diagnostics.