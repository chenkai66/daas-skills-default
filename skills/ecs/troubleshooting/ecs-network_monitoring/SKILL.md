---
name: ecs-network_monitoring
description: |
  This troubleshooting guide helps users diagnose and resolve common issues related to ECS network monitoring, including packet loss, high latency, bandwidth limitations, throughput bottlenecks, and QoS-related performance degradation. It covers diagnostic methods using tools like iperf, netperf, mtr, and traceroute, as well as configuration checks for public bandwidth billing modes, EIPs, and shared bandwidth plans. The guide also addresses cross-region communication problems and internal network performance anomalies.
  Trigger: 问题,troubleshoot,错误,error,FAQ,排查,诊断,故障,解决,报错,失败,网络性能,带宽,延迟,吞吐量,丢包,抖动,QoS,网络监控,性能优化,瓶颈分析,网络测试,iperf,netperf,mtr,traceroute
---

# ECS 网络监控 (Network Monitoring) Troubleshooting Guide

## 问题索引 (Problem Index)

| 问题 | 症状 | 严重程度 | 解决方案概要 |
|------|------|---------|------------|
| High Packet Loss in Cross-Region Communication | `mtr` or `ping` shows >5% packet loss between regions | High | Verify cross-region routing and check for ISP or backbone congestion |
| Low Throughput Despite Sufficient Bandwidth | `iperf` reports throughput far below instance bandwidth limit | Medium | Disable TCP segmentation offload (TSO) or enable jumbo frames if supported |
| Unexpected Public Bandwidth Throttling | Instance network speed drops suddenly during peak traffic | High | Confirm billing mode (pay-by-bandwidth vs. pay-by-traffic) and EIP association status |

## 问题详解 (Problem Details)

### Problem 1: High Packet Loss in Cross-Region Communication

**症状 (Symptoms)**
- Error message: `mtr` output shows consistent packet loss (e.g., `10.0%` loss on hop 5)
- Behavior: Applications experience timeouts or retransmissions when communicating across Alibaba Cloud regions
- Context: Occurs during data transfer between ECS instances in different regions (e.g., Beijing to Singapore)

**原因 (Root Cause)**
- Cross-region traffic traverses the public internet or shared backbone links that may experience congestion
- Intermediate network hops (ISPs or transit providers) may drop packets under load
- No guaranteed SLA for cross-region latency or packet loss in default configurations

**解决方案 (Solution)**
1. Run `mtr` from the source instance to the destination public IP:
   ```bash
   mtr -rwc 10 <destination-public-ip>
   ```
2. If packet loss occurs at intermediate hops (not the final destination), contact Alibaba Cloud support with the full `mtr` report
3. For critical workloads, consider using **Cloud Enterprise Network (CEN)** to route cross-region traffic over Alibaba Cloud’s private backbone, which offers lower loss and jitter

**验证 (Verification)**
- After enabling CEN or receiving ISP remediation, re-run `mtr`:
  ```bash
  mtr -rwc 10 <destination-public-ip>
  ```
- Expected result: Packet loss ≤ 1% on all hops, especially the final destination

### Problem 2: Low Throughput Despite Sufficient Bandwidth

**症状 (Symptoms)**
- Error message: `iperf3` reports throughput of 200 Mbps on an instance with 1 Gbps bandwidth capability
- Behavior: File transfers or streaming applications perform slower than expected
- Context: Observed during internal (VPC) or external (public internet) data transfer tests

**原因 (Root Cause)**
- TCP offloading features (like TSO/GSO) may cause inaccurate bandwidth measurement or suboptimal kernel handling
- Small MTU size (default 1500 bytes) limits per-packet payload efficiency
- CPU bottleneck on small instance types during encryption or protocol processing

**解决方案 (Solution)**
1. Temporarily disable TCP segmentation offload on both client and server:
   ```bash
   ethtool -K eth0 tso off gso off gro off
   ```
2. Increase socket buffer sizes for `iperf3`:
   ```bash
   iperf3 -c <server-ip> -w 64K -P 4
   ```
3. If the instance type supports jumbo frames (MTU 8500+), configure it consistently across VPC and peer instances:
   ```bash
   ip link set dev eth0 mtu 8500
   ```

**验证 (Verification)**
- Re-run `iperf3` with optimized settings:
  ```bash
  iperf3 -c <server-ip> -t 30 -P 8
  ```
- Expected result: Throughput reaches ≥90% of the instance’s documented bandwidth limit

### Problem 3: Unexpected Public Bandwidth Throttling

**症状 (Symptoms)**
- Error message: Network speed drops from 100 Mbps to 10 Mbps during sustained upload/download
- Behavior: Web servers or APIs become unresponsive under moderate load
- Context: Instance uses **pay-by-traffic** billing mode with an associated Elastic IP (EIP)

**原因 (Root Cause)**
- In **pay-by-traffic** mode, peak bandwidth is capped based on purchased baseline (e.g., 10 Mbps) unless burst credits are available
- Shared bandwidth plans may impose aggregate limits across multiple EIPs
- EIP not properly associated with the instance’s primary ENI

**解决方案 (Solution)**
1. Check current bandwidth billing mode in the ECS console:
   - Navigate to **控制台 > ECS > 实例 > 网络性能**
   - Verify **公网带宽计费模式** is set correctly
2. If using **pay-by-traffic**, switch to **pay-by-bandwidth** for predictable performance:
   - In the instance details page, click **更多 > 网络和安全组 > 变更带宽配置**
   - Select **按固定带宽** and specify desired Mbps value
3. Confirm EIP is bound to the correct ENI:
   - Go to **弹性公网IP** console
   - Ensure the EIP status is **已绑定** to the target instance

**验证 (Verification)**
- Perform a sustained `iperf3` test to a public server:
  ```bash
  iperf3 -c iperf.he.net -t 60
  ```
- Expected result: Stable throughput matching the configured bandwidth (±10%)

## 常见问题 (FAQ)

**Q: How do I check if my ECS instance is hitting its network performance limits?**  
A: Use `sar -n DEV 1` to monitor real-time RX/TX packet rates and errors. Compare against the instance type’s documented PPS (packets per second) and bandwidth limits. Also check `/proc/net/dev` for dropped or overrun counters.

**Q: What permissions are required to view network performance metrics in the ECS console?**  
A: The RAM user needs the `ecs:DescribeInstances` and `vpc:DescribeEipAddresses` permissions. For full network diagnostics, include `cms:QueryMetricList` to access CloudMonitor data.

**Q: Why does internal (VPC) latency appear higher than expected?**  
A: Internal latency should typically be <1 ms. Higher values may indicate instance CPU saturation, misconfigured security groups causing connection tracking overhead, or placement across availability zones without proper vSwitch routing. Use `ping` between private IPs to isolate the issue.

**Q: Can I use netperf instead of iperf for more accurate TCP throughput testing?**  
A: Yes. `netperf` provides detailed TCP_STREAM and UDP_STREAM benchmarks. Install via `yum install netperf` (CentOS) or `apt-get install netperf` (Ubuntu), then run `netperf -H <server-private-ip>` for VPC-internal tests.

**Q: How do I enable detailed network logging for troubleshooting?**  
A: Enable CloudMonitor custom metrics for network interfaces. Additionally, use `tcpdump` to capture traffic:
```bash
tcpdump -i eth0 -w /tmp/network.pcap port 80
```
Analyze the `.pcap` file with Wireshark to inspect retransmissions, duplicate ACKs, or out-of-order packets.