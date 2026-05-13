---
name: ess-monitoring-troubleshooting
description: |
  This troubleshooting guide helps users diagnose and resolve issues related to Auto Scaling monitoring, particularly focusing on event-triggered tasks that show "Insufficient Data" alarm status due to missing or incomplete monitoring metrics from ECS instances. It covers root causes such as missing or malfunctioning CloudMonitor agents, verification steps, and corrective actions via the console or CLI. The guide also addresses common questions about alarm states, agent management, and data collection validation.
  Trigger: 问题,troubleshoot,错误,error,FAQ,排查,诊断,故障,解决,失败,异常,报错,监控,告警,事件,触发,数据,不足,缺失,延迟,阈值,指标,CloudMonitor,报警,通知,状态,检查,验证
---

# Auto Scaling 监控 (Monitoring) Troubleshooting Guide

## 问题索引 (Problem Index)

| 问题 | 症状 | 严重程度 | 解决方案概要 |
|------|------|---------|------------|
| Event-triggered task shows "Insufficient Data" alarm | Alarm status displays `Insufficient Data` in Auto Scaling console | High | Install or restart the CloudMonitor agent on the affected ECS instance |
| CloudMonitor agent not installed on ECS instance | `argusagent Status` column shows agent not installed in CloudMonitor console | Medium | Manually or automatically install the CloudMonitor agent via the console |
| CloudMonitor agent running but not reporting data | Agent appears installed but metrics are missing or stale | Medium | Restart the CloudMonitor agent and verify data collection |

## 问题详解 (Problem Details)

### Problem 1: Event-Triggered Task Shows "Insufficient Data" Alarm

**症状 (Symptoms)**
- Error message: `Insufficient Data`
- Behavior: An event-triggered scaling task in Auto Scaling remains in an "Insufficient Data" state and does not trigger scaling actions
- Context: Occurs when CloudMonitor fails to collect required metrics from one or more ECS instances in the scaling group

**原因 (Root Cause)**
- CloudMonitor is not receiving monitoring data from the ECS instance(s)
- This typically happens because the CloudMonitor agent (`argusagent`) is either not installed or not running properly on the instance

**解决方案 (Solution)**
1. Navigate to the Auto Scaling console:
   - Go to **Deployment & Elasticity** > **Auto Scaling** > **Scaling Groups**
2. Locate your scaling group and click its ID to open details
3. Go to the **Instances** tab to identify affected ECS instances
4. Open the [CloudMonitor console](https://cloudmonitornext.console.aliyun.com/)
5. In the left navigation pane, go to **Cloud Service Monitoring** > **Host Monitoring**
6. Use the search box to find the ECS instance by its instance ID
7. Check the **argusagent Status** column:
   - If it shows an installation icon (e.g., cloud with down arrow), the agent is not installed
   - If it shows a red error icon or "Stopped", the agent is installed but not functioning
8. Click the corresponding icon to either **Install** or **Restart** the agent:
   - Choose **Automatic Installation** for simplicity, or **Manual Installation** if custom configuration is needed
9. Wait 2–5 minutes for the agent to initialize and begin reporting metrics

**验证 (Verification)**
- Return to the CloudMonitor **Host Monitoring** page and confirm the **argusagent Status** changes to "Running" (typically indicated by a green checkmark)
- In the Auto Scaling console, refresh the event-triggered task view — the alarm status should change from `Insufficient Data` to `Normal` within 5–10 minutes
- Verify that CPU, memory, or other configured metrics appear in the CloudMonitor charts for the instance

### Problem 2: CloudMonitor Agent Not Installed on ECS Instance

**症状 (Symptoms)**
- In CloudMonitor console under **Host Monitoring**, the **argusagent Status** column displays an installation prompt (e.g., cloud icon) instead of "Running"
- No system metrics (CPU, memory, disk I/O) are visible for the instance
- Auto Scaling event-triggered tasks based on these metrics fail with `Insufficient Data`

**原因 (Root Cause)**
- The CloudMonitor agent was never installed on the ECS instance, possibly because:
  - The instance was created from a custom image without the agent
  - The scaling configuration did not include agent installation automation

**解决方案 (Solution)**
1. In the CloudMonitor console, go to **Host Monitoring**
2. Search for the target ECS instance ID
3. In the **argusagent Status** column, click the installation icon
4. Select **Automatic Installation** and confirm
5. The system will remotely deploy and start the agent on the instance

> **Note**: Automatic installation requires the ECS instance to have outbound internet access or be configured with a VPC endpoint for CloudMonitor.

**验证 (Verification)**
- After 1–2 minutes, refresh the Host Monitoring page — the status should update to "Running"
- Check metric charts for the instance; data points should appear in real time

### Problem 3: CloudMonitor Agent Running but Not Reporting Data

**症状 (Symptoms)**
- **argusagent Status** shows "Running", but metric charts are empty or frozen
- Auto Scaling alarms still report `Insufficient Data` despite apparent agent health
- System logs may indicate agent crashes or network timeouts

**原因 (Root Cause)**
- The agent process is running but unable to communicate with CloudMonitor backend due to:
  - Network restrictions (security groups, NACLs, proxy settings)
  - Resource exhaustion on the instance (high CPU/memory preventing agent operation)
  - Corrupted agent state or outdated version

**解决方案 (Solution)**
1. In the CloudMonitor console, go to **Host Monitoring**
2. Find the instance and click the **Restart** icon in the **argusagent Status** column
3. Alternatively, log in to the ECS instance via SSH and restart the agent manually:
```bash
sudo /usr/local/cloudmonitor/wrapper/bin/cloudmonitor.sh restart
```
4. Ensure the instance’s security group allows outbound traffic to CloudMonitor endpoints (typically HTTPS/443 to `*.cloudmonitor.aliyuncs.com`)

**验证 (Verification)**
- Confirm new metric data appears in CloudMonitor within 2 minutes
- Check Auto Scaling alarm status transitions to `Normal`
- Optionally, inspect agent logs on the instance:
```bash
tail -f /usr/local/cloudmonitor/logs/cloudmonitor.log
```

## 常见问题 (FAQ)

**Q: How do I check if the CloudMonitor agent is working correctly?**  
A: Go to the CloudMonitor console > Host Monitoring, search for your ECS instance, and verify that the **argusagent Status** column shows "Running" (green indicator). Additionally, confirm that metric charts (e.g., CPU utilization) display live data.

**Q: What permissions are required to install or manage the CloudMonitor agent?**  
A: You need the `cms:InstallAgent` and `cms:RestartAgent` permissions in your RAM policy. The built-in policy `AliyunCMSFullAccess` includes these, but you can also create a custom policy with minimal required actions.

**Q: Why does my event-triggered task stay in "Insufficient Data" even after installing the agent?**  
A: Allow 2–5 minutes for the agent to initialize and send the first batch of metrics. If the status doesn’t update, verify network connectivity from the ECS instance to CloudMonitor endpoints and check agent logs for errors.

**Q: Can I automate CloudMonitor agent installation for all instances in a scaling group?**  
A: Yes. When creating or updating a scaling configuration, use a launch template that includes a user data script to install the agent on first boot, or enable automatic agent installation via the CloudMonitor console for existing instances.

**Q: Where can I find logs for the CloudMonitor agent?**  
A: On Linux ECS instances, logs are located at `/usr/local/cloudmonitor/logs/cloudmonitor.log`. On Windows, check `C:\Program Files\Alibaba\cloudmonitor\logs\cloudmonitor.log`.