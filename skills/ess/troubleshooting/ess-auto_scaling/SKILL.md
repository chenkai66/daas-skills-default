---
name: ess-auto_scaling
description: |
  This troubleshooting guide helps users diagnose and resolve common issues with Auto Scaling core features, including scaling rule configuration errors, unexpected scaling behavior, permission failures, and service limits. It covers error messages, root causes, step-by-step fixes, and verification methods based on official documentation. Topics include failed scaling activities, misconfigured rules, missing dependencies, and FAQ about rule evaluation logic.
  Trigger: 问题,troubleshoot,error,错误,排查,FAQ,诊断,fault,issue,debug,resolve,fix,help,support,why,原因,solution,解决方法,常见问题,问题排查,故障排除,异常
---

# Auto Scaling 自动伸缩核心功能 (Auto Scaling Core Features) Troubleshooting Guide

## 问题索引 (Problem Index)

| 问题 | 症状 | 严重程度 | 解决方案概要 |
|------|------|---------|------------|
| Scaling rule fails to trigger | Scaling activity not initiated despite metric threshold breach | High | Verify rule conditions, cooldown settings, and instance health status |
| Invalid scaling configuration | Error: `InvalidScalingConfiguration` during rule creation | Medium | Ensure launch template ID and version are valid and accessible |
| Insufficient permissions | Error: `Forbidden.RAM` when managing scaling rules | High | Attach required RAM policy for Auto Scaling operations |

## 问题详解 (Problem Details)

### Problem 1: Scaling Rule Fails to Trigger Despite Metric Threshold Breach

**症状 (Symptoms)**
- Error message: No explicit error, but scaling activity does not occur
- Behavior: CloudMonitor metrics exceed configured thresholds, yet no new instances launch or terminate
- Context: Occurs after rule creation or during expected scaling events

**原因 (Root Cause)**
- The scaling group may be in a cooldown period from a previous scaling activity
- Instance health checks might be failing, preventing further scaling
- The associated CloudMonitor alarm may not be in `ALARM` state due to evaluation period settings
- Minimum or maximum capacity limits may block scaling actions

**解决方案 (Solution)**
1. Check the current cooldown status of the scaling group:
   ```bash
   aliyun ess DescribeScalingGroups --ScalingGroupId your-scaling-group-id
   ```
   Look for `Cooldown` field in the response.

2. Verify the CloudMonitor alarm state:
   - Navigate to **CloudMonitor Console > Alarms > Alarm Rules**
   - Confirm the linked alarm is in `ALARM` state and has triggered recently

3. Ensure the desired capacity change stays within `[MinSize, MaxSize]` bounds defined in the scaling group.

4. If using custom metrics, confirm data points are being reported correctly to CloudMonitor.

**验证 (Verification)**
- After cooldown expires and alarm remains active, a new scaling activity should appear in **ESS Console > Scaling Activities**
- Expected output: New entry with status `Successful` and instance ID(s) listed

### Problem 2: InvalidScalingConfiguration Error When Creating Scaling Rule

**症状 (Symptoms)**
- Error message: `InvalidScalingConfiguration`
- Behavior: Rule creation fails via API or console
- Context: Occurs when referencing a launch template in scaling configuration

**原因 (Root Cause)**
- The specified launch template ID does not exist or is in a different region
- The launch template version (e.g., `$Default`, `$Latest`, or numeric version) is invalid or deleted
- The Auto Scaling service lacks permission to access the launch template due to RAM restrictions

**解决方案 (Solution)**
1. Validate the launch template exists and is in the same region as the scaling group:
   ```bash
   aliyun ecs DescribeLaunchTemplates --LaunchTemplateId lt-xxxxxxxxx --RegionId cn-hangzhou
   ```

2. Confirm the launch template version is valid:
   ```bash
   aliyun ecs DescribeLaunchTemplateVersions --LaunchTemplateId lt-xxxxxxxxx --VersionNumber 1
   ```

3. If using `$Default` or `$Latest`, ensure at least one version is marked accordingly in the ECS console.

4. Grant Auto Scaling permission to use the launch template by attaching the following RAM policy to the service role:
   ```json
   {
     "Version": "1",
     "Statement": [
       {
         "Action": "ecs:DescribeLaunchTemplates",
         "Resource": "*",
         "Effect": "Allow"
       }
     ]
   }
   ```

**验证 (Verification)**
- Retry creating the scaling rule; it should succeed without error
- In ESS Console, the rule appears under **Scaling Rules** with status `Active`

### Problem 3: Forbidden.RAM Error When Managing Scaling Rules

**症状 (Symptoms)**
- Error message: `Forbidden.RAM`
- Behavior: User cannot create, modify, or delete scaling rules
- Context: Occurs when using RAM user accounts without proper permissions

**原因 (Root Cause)**
- The RAM user lacks the necessary permissions to perform Auto Scaling (`ess:`) actions
- Required policies such as `AliyunESSFullAccess` or custom policies are not attached

**解决方案 (Solution)**
1. Attach the managed policy `AliyunESSFullAccess` to the RAM user:
   - Go to **RAM Console > Users > [Your User] > Add Permissions**
   - Select policy `AliyunESSFullAccess`

2. Alternatively, create a custom policy with minimal required permissions:
   ```json
   {
     "Version": "1",
     "Statement": [
       {
         "Action": [
           "ess:CreateScalingRule",
           "ess:ModifyScalingRule",
           "ess:DeleteScalingRule",
           "ess:DescribeScalingRules"
         ],
         "Resource": "*",
         "Effect": "Allow"
       }
     ]
   }
   ```

3. Ensure the RAM user also has permissions for dependent services (e.g., ECS, CloudMonitor) if rules reference them.

**验证 (Verification)**
- Run a describe command to confirm access:
  ```bash
  aliyun ess DescribeScalingRules --ScalingGroupId your-scaling-group-id
  ```
- Expected output: JSON list of scaling rules without permission errors

## 常见问题 (FAQ)

**Q: How can I check why a scaling activity failed?**  
A: Go to the ESS Console, navigate to **Scaling Groups > [Your Group] > Scaling Activities**, and click the failed activity to view the detailed error message and cause.

**Q: What permissions are required to manage scaling rules?**  
A: The RAM user or role must have permissions for `ess:CreateScalingRule`, `ess:ModifyScalingRule`, `ess:DeleteScalingRule`, and `ess:DescribeScalingRules`. Access to dependent resources (e.g., launch templates in ECS) may also be required.

**Q: Why doesn’t my scaling rule trigger immediately after a metric crosses the threshold?**  
A: CloudMonitor alarms require consecutive breaches over the evaluation period (e.g., 3 out of 5 minutes). Additionally, Auto Scaling enforces a cooldown period (default 300 seconds) between scaling activities to prevent rapid fluctuations.

**Q: Can I use a deleted launch template version in a scaling configuration?**  
A: No. The launch template version must exist and be accessible at the time of scaling activity execution. Using a deleted or invalid version will cause scaling failures with `InvalidScalingConfiguration`.

**Q: How do I test a scaling rule without waiting for real metric breaches?**  
A: Use the **Execute Now** feature in the ESS Console for target tracking or step scaling rules, or manually trigger the associated CloudMonitor alarm using the `PutCustomMetric` API for testing purposes.