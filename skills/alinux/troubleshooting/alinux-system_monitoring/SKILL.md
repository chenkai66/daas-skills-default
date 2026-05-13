---
name: alinux-system_monitoring
description: |
  This troubleshooting guide helps users diagnose and resolve common issues related to system monitoring and diagnosis on Alibaba Cloud Linux, including abnormal system load values, softirq latency problems involving the ksoftirqd thread, and general system diagnostics procedures. It provides actionable steps for identifying root causes, applying fixes, and verifying resolution using built-in tools and kernel features.
  Trigger: 问题,troubleshoot,错误,error,FAQ,排查,诊断,故障,报错,失败,监控,负载,系统诊断,softirq,ksoftirqd,system load,load average,latency,interrupt handling,performance analysis,log analysis,monitoring tools,root cause analysis,automated O&M,kernel scheduling
---

# Alibaba Cloud Linux 系统监控与诊断 (System Monitoring and Diagnosis) Troubleshooting Guide

## 问题索引 (Problem Index)

| 问题 | 症状 | 严重程度 | 解决方案概要 |
|------|------|---------|------------|
| Abnormal system load value in Alibaba Cloud Linux 3 | `the value of load is greater than 1 when Alibaba Cloud Linux 3 does not have load` | Medium | Upgrade kernel to version that fixes container resource statistics enhancement flaw |
| High softirq latency due to ksoftirqd scheduling | `High IRQ-to-softirq latency: 132169 usec (132 ms) on CPU:11 comm:ksoftirqd/11` | High | Use bpftrace/ftrace to analyze latency and adjust system configuration or workload |
| General system issue requiring diagnostics | System instability, performance degradation, or unexplained behavior | Medium | Use built-in system diagnostics tools for log analysis, performance profiling, and root cause identification |

## 问题详解 (Problem Details)

### Problem 1: Abnormal System Load Value in Alibaba Cloud Linux 3

**症状 (Symptoms)**
- Error message: `the value of load is greater than 1 when Alibaba Cloud Linux 3 does not have load`
- Behavior: System reports non-zero load average (e.g., >1) even when the instance is idle with no active processes
- Context: Occurs specifically on Alibaba Cloud Linux 3 with kernel version `kernel-5.10.60-9.al8`

**原因 (Root Cause)**
- A statistical flaw exists in the container resource statistics enhancement feature introduced in this kernel version
- The flaw causes incorrect accumulation of load averages, leading to misleadingly high load values despite actual system idleness

**解决方案 (Solution)**
1. Verify your current kernel version:
   ```bash
   uname -r
   ```
2. If the version is `5.10.60-9.al8`, upgrade to a newer kernel version that includes the fix:
   ```bash
   sudo yum update kernel
   ```
3. Reboot the system to apply the new kernel:
   ```bash
   sudo reboot
   ```

**验证 (Verification)**
- After reboot, check the kernel version again to confirm the update:
  ```bash
  uname -r
  ```
- Monitor the load average using `uptime` or `top` while the system is idle; it should now correctly show values near 0.00

### Problem 2: High softirq Latency Due to ksoftirqd Scheduling

**症状 (Symptoms)**
- Error message: `High IRQ-to-softirq latency: 132169 usec (132 ms) on CPU:11 comm:ksoftirqd/11`
- Behavior: Noticeable system latency, packet drops, or degraded network/storage performance
- Context: Typically observed under high interrupt load (e.g., heavy network traffic or I/O operations)

**原因 (Root Cause)**
- The `ksoftirqd` kernel thread, responsible for processing soft interrupts, experiences scheduling delays
- This delay between hardware interrupt (IRQ) and softirq processing can cause significant latency spikes
- Common in workloads with bursty interrupt patterns or when CPU resources are constrained

**解决方案 (Solution)**
1. Install diagnostic tools if not already present:
   ```bash
   sudo yum install bpftrace ftrace-utils
   ```
2. Use `bpftrace` to monitor softirq latency in real time:
   ```bash
   sudo bpftrace -e 'tracepoint:irq:softirq_entry { @start[tid] = nsecs; } tracepoint:irq:softirq_exit /@start[tid]/ { $lat = nsecs - @start[tid]; @lat_us = hist($lat / 1000); delete(@start[tid]); }'
   ```
3. Alternatively, enable `ftrace` to capture detailed scheduling events:
   ```bash
   echo 1 | sudo tee /sys/kernel/debug/tracing/events/irq/enable
   echo 1 | sudo tee /sys/kernel/debug/tracing/tracing_on
   # Let it run for a few seconds, then disable
   echo 0 | sudo tee /sys/kernel/debug/tracing/tracing_on
   cat /sys/kernel/debug/tracing/trace
   ```
4. Analyze output to identify CPUs with high latency and consider:
   - Isolating CPUs for critical workloads using `isolcpus`
   - Tuning IRQ affinity via `/proc/irq/*/smp_affinity`
   - Reducing interrupt coalescing thresholds on NICs

**验证 (Verification)**
- Rerun the `bpftrace` command after applying changes
- Confirm that the histogram shows reduced latency (e.g., most entries < 1000 µs)
- Observe improved application responsiveness or reduced packet loss

### Problem 3: General System Issue Requiring Diagnostics

**症状 (Symptoms)**
- No specific error message, but symptoms include slow performance, unexpected reboots, or service failures
- Behavior: System behaves abnormally without clear indication of cause
- Context: Can occur after updates, configuration changes, or under sustained load

**原因 (Root Cause)**
- Multiple potential causes: misconfiguration, resource exhaustion, kernel bugs, or hardware issues
- Without structured diagnostics, root cause identification becomes time-consuming

**解决方案 (Solution)**
1. Use the built-in system diagnostics feature to collect comprehensive system state:
   ```bash
   alinux-diagnostics --collect --output=/tmp/diag-report.tar.gz
   ```
2. Examine key logs for anomalies:
   ```bash
   journalctl -u systemd --since "1 hour ago"
   dmesg -T | tail -50
   ```
3. Check resource utilization:
   ```bash
   top
   iostat -x 1 5
   sar -n DEV 1 5
   ```
4. Review the generated diagnostics report for flagged issues:
   ```bash
   tar -xzf /tmp/diag-report.tar.gz -C /tmp/diag-report
   less /tmp/diag-report/summary.txt
   ```

**验证 (Verification)**
- After addressing identified issues (e.g., freeing disk space, restarting services), rerun diagnostics
- Confirm that the new report shows no critical warnings
- Validate that original symptoms no longer occur under similar workload conditions

## 常见问题 (FAQ)

**Q: How do I check if my system is affected by the incorrect load average bug?**
A: Run `uname -r` to check your kernel version. If it is `5.10.60-9.al8`, and `uptime` shows load > 0.5 while the system is idle (verified via `top` showing no active processes), you are likely affected. Upgrade the kernel to resolve.

**Q: What permissions are required to run system diagnostics tools like bpftrace or access ftrace?**
A: Root privileges (sudo) are required to use `bpftrace`, access `/sys/kernel/debug/tracing`, and run the `alinux-diagnostics` tool. Regular users cannot access these kernel-level tracing interfaces due to security restrictions.

**Q: Where are system diagnostic logs stored by default?**
A: The `alinux-diagnostics` tool stores collected data in a compressed archive (e.g., `/tmp/diag-report.tar.gz`). Kernel logs are available via `dmesg` and persisted in `/var/log/messages` or through `journalctl` depending on system configuration.

**Q: Can I automate system health checks on Alibaba Cloud Linux?**
A: Yes. You can schedule periodic diagnostics using cron, for example: `0 */6 * * * /usr/bin/alinux-diagnostics --collect --output=/var/log/diag-$(date +\%s).tar.gz`. Additionally, integrate with CloudMonitor for automated alerting based on metrics.

**Q: How do I distinguish between hardware-related and software-related system issues?**
A: Start with software diagnostics: check kernel logs (`dmesg`) for hardware errors (e.g., `EDAC`, `PCIe`, `SMART` messages). If none appear, use `alinux-diagnostics` to rule out configuration or resource issues. Persistent unexplained crashes may indicate hardware faults—contact support with diagnostic reports.