---
name: ess-instance_management-troubleshooting
description: |
  This troubleshooting guide helps users diagnose and resolve common issues related to Auto Scaling instance management, including instance creation failures, health check errors, billing-related disruptions, integration problems with SLB/RDS, and scaling task misconfigurations. It covers error messages, root causes, step-by-step solutions, and verification methods based on official documentation.
  Trigger: 问题,troubleshoot,错误,error,FAQ,排查,诊断,fault,报错,失败,issue,debug,resolve,fix,help,support,why,原因,solution,解决方法,常见问题,问题排查,故障排除,异常
---

# Auto Scaling 实例管理 (Instance Management) Troubleshooting Guide

## 问题索引 (Problem Index)

| 问题 | 症状 | 严重程度 | 解决方案概要 |
|------|------|---------|------------|
| Instance Creation Fails Due to Marketplace Image Quota | `Fail to create Instance into scaling group("The specified image is from the image market. You have not bought it or your quota has been exceeded.")` | High | Purchase the required number of Alibaba Cloud Marketplace image licenses in advance |
| Resource Exhaustion in Selected Zone | `Fail to create Instance into scaling group("The resource is out of usage".)` or `The specified region is in resource control, please try later.` | Medium | Change the scaling group's zone or retry during off-peak hours |
| Unhealthy Instance Not Replaced | `Instance health check failed`, `Auto scaling group cannot replace unhealthy instance` | High | Verify health check configuration, network settings, and application status; manually restart if needed |

## 问题详解 (Problem Details)

### Problem 1: Instance Creation Fails Due to Marketplace Image Quota

**症状 (Symptoms)**
- Error message: `Fail to create Instance into scaling group("The specified image is from the image market. You have not bought it or your quota has been exceeded.")`
- Behavior: Auto Scaling fails to launch new ECS instances when using an Alibaba Cloud Marketplace image
- Context: Occurs when creating instances via scaling activities using a paid marketplace image without sufficient purchase quota

**原因 (Root Cause)**
- Alibaba Cloud Marketplace images require explicit purchase before use in Auto Scaling
- The number of instances you can create is limited by the number of times you’ve purchased the image
- If you want to create N instances using the same marketplace image, you must purchase it at least N times in advance

**解决方案 (Solution)**
1. Go to the [Alibaba Cloud Marketplace](https://marketplace.aliyun.com/) console
2. Search for the specific image used in your scaling configuration
3. Purchase the image the same number of times as the maximum number of instances you plan to run concurrently
4. Alternatively, switch to a public image or a custom image you own if marketplace licensing is not required

**验证 (Verification)**
- Trigger a manual scale-out activity or wait for an automatic scaling event
- Confirm that new instances are successfully created and enter the `Running` state
- Check the scaling activity log in the Auto Scaling console for success messages

### Problem 2: Resource Exhaustion in Selected Zone

**症状 (Symptoms)**
- Error message: `Fail to create Instance into scaling group("The resource is out of usage".)`
- Error message: `The specified region is in resource control, please try later.`
- Behavior: Scaling activities fail repeatedly during peak demand periods
- Context: Common in popular zones during high-traffic events or in regions with constrained capacity

**原因 (Root Cause)**
- The selected availability zone lacks sufficient compute resources (vCPUs, memory, or instance types)
- Alibaba Cloud may impose temporary resource controls during maintenance or high utilization
- Scaling groups configured with only one zone are more vulnerable to this issue

**解决方案 (Solution)**
1. Modify your scaling group configuration to include multiple availability zones:
   ```json
   {
     "MultiAZPolicy": "PRIORITY",
     "VSwitchIds": ["vsw-zone-a", "vsw-zone-b", "vsw-zone-c"]
   }
   ```
2. In the Auto Scaling console:
   - Navigate to **Scaling Groups** > select your group > **Edit**
   - Under **Network**, add vSwitches from alternative zones in the same region
3. If multi-zone setup isn’t feasible, retry the scaling activity during off-peak hours (e.g., outside business hours)

**验证 (Verification)**
- Initiate a test scaling activity
- Monitor the **Scaling Activities** tab for successful instance creation
- Use the following API to check zone-level resource availability (requires ECS permissions):
   ```bash
   aliyun ecs DescribeAvailableResource \
     --RegionId cn-hangzhou \
     --ZoneId cn-hangzhou-g \
     --InstanceType ecs.g7.large
   ```

### Problem 3: Unhealthy Instance Not Replaced

**症状 (Symptoms)**
- Error message: `Instance health check failed`
- Error message: `Instance is marked as unhealthy`
- Error message: `Auto scaling group cannot replace unhealthy instance`
- Behavior: Faulty instances remain in the group without being terminated and replaced
- Context: Occurs when health checks fail but Auto Scaling doesn’t trigger replacement

**原因 (Root Cause)**
- Health check type mismatch between SLB and Auto Scaling expectations
- Network ACLs or security groups blocking health probe traffic
- Application crashes or high resource usage causing unresponsiveness
- Minimum instance count (`MinSize`) set too low to allow replacement

**解决方案 (Solution)**
1. Ensure SLB health checks are properly configured:
   - In the SLB console, verify that **Health Check** is enabled for the listener
   - Confirm the health check path (e.g., `/health`) returns HTTP 200
2. Validate network connectivity:
   - Check security group rules to allow inbound traffic from SLB health check IPs (typically `100.64.0.0/10`)
   - Ensure no network ACLs block port 80/443 or your custom health check port
3. Adjust scaling group settings:
   - Set `MinSize` ≥ number of critical instances to allow replacement
   - Increase `HealthCheckGracePeriod` to give new instances time to initialize
4. Manually restart the instance if it’s temporarily stuck:
   ```bash
   aliyun ecs RebootInstance --InstanceId i-xxxxxx
   ```

**验证 (Verification)**
- After applying fixes, simulate a failure (e.g., stop the application process)
- Observe whether Auto Scaling detects unhealthiness within the grace period
- Confirm a new instance is launched and added to the SLB backend server group
- Check Auto Scaling logs for entries like `"LifecycleState": "InService"` for the new instance

## 常见问题 (FAQ)

**Q: How do overdue payments affect Auto Scaling instances?**
A: Overdue payments cause pay-as-you-go ECS instances in scaling groups to be stopped after a grace period. Subscription instances expire normally. Auto Scaling stops launching new instances until the account balance is restored. Top up your account and enable auto-renewal to prevent disruptions.

**Q: Why are my scheduled scaling tasks not executing at the expected time?**
A: Scheduled tasks execute based on UTC time, not local time. Also, if a scaling activity is already in progress, new tasks are skipped to avoid conflicts. Verify your task’s timezone setting and check the scaling activity history for overlaps.

**Q: Can I prevent Auto Scaling from terminating specific instances?**
A: Yes. Enable **Release Protection** on critical ECS instances via the ECS console or by setting `DeletionProtection=true` during instance creation. Protected instances won’t be removed by Auto Scaling even during scale-in events.

**Q: How do I retain custom /etc/hosts entries after instance reboot in a scaling group?**
A: Add your modifications to the `/etc/rc.local` file so they persist across reboots. Auto Scaling uses the same launch template for all instances, so ensure your user data script includes this persistence logic.

**Q: What permissions are required to manage Auto Scaling instances?**
A: The RAM role or user must have permissions for `ess:Describe*`, `ess:CreateScalingRule`, `ecs:RunInstances`, `ecs:DescribeInstances`, and `slb:DescribeLoadBalancers` (if integrated with SLB). Use the managed policy `AliyunESSFullAccess` for full control.