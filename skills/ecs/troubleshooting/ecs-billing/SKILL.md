---
name: ecs-billing
description: |
  This troubleshooting guide helps users diagnose and resolve common issues related to ECS billing and subscription management, including overdue payments, instance release, renewal failures, refund requests, and account-related billing concerns. It covers symptoms such as unexpected instance termination, inability to renew resources, failed refund applications, and data loss after release. The guide provides step-by-step solutions based on official documentation for scenarios like enabling auto-renewal, backing up data before expiration, and understanding refund eligibility.
  Trigger: 问题,troubleshoot,错误,error,FAQ,排查,诊断,故障,解决,报错,失败,欠费,释放,退订,续费,计费方式,计费项,账单,费用,价格,折扣,优惠,资源包,预留实例,按量付费,包年包月,自动续费,手动续费,到期释放,退款
---

# ECS 计费与订阅管理 (Billing and Subscription Management) Troubleshooting Guide

## 问题索引 (Problem Index)

| 问题 | 症状 | 严重程度 | 解决方案概要 |
|------|------|---------|------------|
| Instance released due to overdue payment | Instance becomes unavailable; console shows "Released" status | High | Back up data before expiration; enable auto-renewal to prevent release |
| Unable to renew expired ECS instance | Renewal button disabled or error during renewal attempt | Medium | Renew within 15-day grace period via console or API |
| Refund request denied for subscription instance | Refund application rejected with no clear reason | Medium | Confirm refund eligibility: unused resources, within 5 days of purchase, no usage history |

## 问题详解 (Problem Details)

### Problem 1: Instance Released Due to Overdue Payment

**症状 (Symptoms)**
- Error message: `The instance has been released due to overdue payment.`
- Behavior: ECS instance is no longer accessible; public IP is reclaimed; console status shows "Released"
- Context: Occurs when a subscription (prepaid) instance expires and the account remains unpaid beyond the grace period

**原因 (Root Cause)**
- Subscription instances are automatically released if not renewed within 15 days after expiration
- No automatic data backup is performed by the system upon release — user data is permanently lost unless manually backed up beforehand
- Auto-renewal was not enabled, and manual renewal was not completed in time

**解决方案 (Solution)**
1. **Prevent future releases**: Enable auto-renewal for critical instances:
   - In ECS Console: Go to **Instances > Select instance > More > Auto-Renewal Settings > Enable**
2. **Back up data proactively**: Before expiration, create snapshots of system and data disks:
   ```bash
   # Example: Create snapshot via CLI (requires aliyun CLI configured)
   aliyun ecs CreateSnapshot --DiskId d-xxxxxx --SnapshotName pre-expiry-backup
   ```
3. **Monitor expiration alerts**: Set up CloudMonitor alerts for instance expiration (7-day and 1-day warnings)

**验证 (Verification)**
- After enabling auto-renewal, check instance details page: "Auto-Renewal" status should show **Enabled**
- Confirm snapshot creation in **ECS Console > Snapshots** with correct timestamp and disk association

### Problem 2: Unable to Renew Expired ECS Instance

**症状 (Symptoms)**
- Behavior: Renew button is grayed out in console; API call `RenewInstance` returns error
- Context: Attempting renewal more than 15 days after instance expiration

**原因 (Root Cause)**
- Subscription instances can only be renewed within 15 days after expiration
- After 15 days, the instance is permanently released and cannot be restored or renewed
- The resource ID is recycled, making renewal impossible

**解决方案 (Solution)**
1. Check expiration date and current time:
   - In console: **Instances > Instance Details > Expiration Time**
2. If within 15-day grace period:
   - Renew manually via console: **Instances > Select instance > Renew**
   - Or use API:
     ```bash
     aliyun ecs RenewInstance --InstanceId i-xxxxxx --Period 1 --PeriodUnit Month
     ```
3. If beyond 15 days: redeploy a new instance and restore from prior snapshots (if available)

**验证 (Verification)**
- Successful renewal updates the **Expiration Time** in console
- Instance status changes from "Expired" to "Running" (if previously stopped due to expiration)

### Problem 3: Refund Request Denied for Subscription Instance

**症状 (Symptoms)**
- Behavior: Refund application fails or is rejected without detailed explanation
- Context: User requests refund shortly after purchasing a subscription instance

**原因 (Root Cause)**
- Refunds are only allowed under strict conditions:
  - Within 5 calendar days of purchase
  - Instance has never been started (no usage record)
  - No associated resources (e.g., snapshots, custom images) created from it
- Automatic refund approval does not apply if any usage occurred

**解决方案 (Solution)**
1. Verify eligibility before applying:
   - Purchase date ≤ 5 days ago
   - Instance status is **Stopped** and has **0% CPU usage** in monitoring
   - No snapshots or images derived from the instance
2. Submit refund request via Billing Console:
   - **Billing Management > Refund > Apply for Refund**
3. If auto-refund fails, contact customer support with order ID and justification

**验证 (Verification)**
- Eligible refunds are processed automatically within 24 hours
- Refund amount appears in original payment method; order status changes to "Refunded"

## 常见问题 (FAQ)

**Q: How can I prevent my ECS instance from being released due to overdue payment?**  
A: Enable auto-renewal in the ECS console and ensure your payment method has sufficient balance. Additionally, set up expiration alerts via CloudMonitor to receive notifications 7 and 1 day before expiration.

**Q: Can I recover data from an ECS instance that was released due to non-payment?**  
A: No. Once an instance is released, all data on its system and data disks is permanently deleted unless you created snapshots or backups before expiration. Always back up critical data proactively.

**Q: What are the conditions for getting a refund on a subscription ECS instance?**  
A: You must apply within 5 calendar days of purchase, the instance must never have been started (no usage), and no dependent resources (like snapshots or custom images) can have been created from it.

**Q: How long do I have to renew an expired subscription instance?**  
A: You have a 15-day grace period after expiration to renew the instance. After 15 days, the instance is permanently released and cannot be recovered or renewed.

**Q: Does stopping an ECS instance stop billing for subscription instances?**  
A: No. Subscription (prepaid) instances continue to incur charges until expiration regardless of running state. Only pay-as-you-go instances stop billing when stopped (excluding reserved resources like disks).