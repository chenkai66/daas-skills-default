---
name: rds-billing
description: |
  This troubleshooting guide helps users diagnose and resolve common issues related to ApsaraDB RDS billing and cost management. It covers problems such as overdue payments causing instance suspension, unexpected charges from backup storage or SQL Audit, and Savings Plan offset discrepancies. The guide provides actionable steps to restore service, verify billing configurations, and optimize costs using available plans.
  Trigger: FAQ,Savings Plan,billing,error,overdue,payment,troubleshoot,付款,价格,停机,冻结,失败,成本,报错,排查,故障,欠费,续费,续费失败,节省计划,计费,诊断,账单,账户,费用,释放,错误,问题
---

# ApsaraDB RDS 计费与成本 (Billing and Cost) Troubleshooting Guide

## 问题索引 (Problem Index)

| 问题 | 症状 | 严重程度 | 解决方案概要 |
|------|------|---------|------------|
| Overdue payment leads to instance suspension | Instance status changes to "Locked" or "Stopped"; service unavailable | High | Pay outstanding balance via Account Overview console |
| Unexpected charges for backup storage or SQL Audit | Higher-than-expected bill despite unchanged instance configuration | Medium | Review enabled features like cross-region backup and SQL Audit; disable if unused |
| Savings Plan not offsetting usage | No offset details appear in usage report after purchasing Savings Plan | Medium | Verify Savings Plan eligibility, linkage to instances, and billable item compatibility |

## 问题详解 (Problem Details)

### Problem 1: Overdue payment leads to instance suspension

**症状 (Symptoms)**
- Error message: `Your pay-as-you-go RDS instance has been locked due to overdue payment.`
- Behavior: Application connections fail; instance appears in "Locked" or "Stopped" state in console
- Context: Occurs when account balance is insufficient for ongoing pay-as-you-go charges

**原因 (Root Cause)**
- Alibaba Cloud suspends pay-as-you-go RDS instances after a grace period if the account has an overdue balance.
- Subscription instances are not affected by short-term overdue payments but may be released upon expiration without renewal.

**解决方案 (Solution)**
1. Navigate to the **Account Overview** page in the Alibaba Cloud console:
   - URL: https://usercenter2-intl.aliyun.com/billing/#/account/overview
2. Click the **Pay Now** button in the main content area.
3. In the dialog that appears, click **Payment Methods** to add or update a valid payment method (credit card or PayPal).
4. Complete the payment to clear the overdue balance.

**验证 (Verification)**
- After payment, check the RDS instance status in the console—it should return to "Running" within 5–10 minutes.
- Confirm service availability by connecting to the database from your application or using a test client.

### Problem 2: Unexpected charges for backup storage or SQL Audit

**症状 (Symptoms)**
- Behavior: Monthly bill shows charges for "Backup Storage", "Cross-region Backup", or "SQL Audit" even though no explicit action was taken to enable them
- Context: Charges appear after enabling performance monitoring, automatic backups, or security auditing features

**原因 (Root Cause)**
- Features like **SQL Audit**, **cross-region backups**, and **long-term backup retention** incur additional costs beyond base instance fees.
- These services may be enabled by default during instance creation or via automated policies.

**解决方案 (Solution)**
1. Log in to the **ApsaraDB RDS console**.
2. Go to your RDS instance and navigate to **Backup and Restoration** > **Backup Settings**.
   - Reduce backup retention period or disable cross-region backup if not needed.
3. Navigate to **Security** > **SQL Audit**.
   - If unused, click **Disable SQL Audit** to stop associated charges.
4. Review **Monitoring and Alerts** settings under **Performance Monitoring**—some detailed metrics may incur costs.

**验证 (Verification)**
- Check the next billing cycle’s invoice or use the **Cost Center** in the Billing console to confirm that charges for these items have decreased or disappeared.
- Use the **Usage Report** to monitor daily consumption of billable features.

### Problem 3: Savings Plan not offsetting usage

**症状 (Symptoms)**
- Error message: `I purchased an RDS Savings Plan. Why are there no offset details in my usage report?`
- Behavior: Pay-as-you-go charges continue to accrue despite active Savings Plan purchase
- Context: Occurs after purchasing a General-purpose or Elastic Savings Plan for RDS

**原因 (Root Cause)**
- The Savings Plan only offsets eligible billable items (e.g., compute usage of specific instance types).
- The plan may not be linked to the correct region, instance family, or billing account.
- Some RDS features (e.g., backup storage, read-only instances) are not covered by Savings Plans.

**解决方案 (Solution)**
1. Go to the **Savings Plans console** and verify the plan’s:
   - Region
   - Instance family (e.g., `rds.mysql.s2.large`)
   - Commitment amount and duration
2. Ensure your RDS instances match the plan’s specifications (same region, compatible instance type).
3. Confirm that the billable items (e.g., vCPU and memory usage) are eligible for offset—refer to official documentation on [Savings Plan offset rules](https://www.alibabacloud.com/help/en/rds/latest/savings-plan-faq).
4. Wait up to 24 hours for usage reporting to reflect offsets, as data may be delayed.

**验证 (Verification)**
- In the **Billing Management** console, go to **Savings Plans** > **Usage Report**.
- Look for entries showing “Offset Amount” against your RDS usage.
- Expected behavior: Pay-as-you-go charges for eligible resources should be reduced or eliminated.

## 常见问题 (FAQ)

**Q: How can I check if my RDS instance is affected by an overdue payment?**  
A: In the RDS console, check the instance status. If it shows “Locked” or “Stopped” and you recently received a billing notification, it is likely due to an overdue balance. Visit the Account Overview page to confirm and resolve.

**Q: Are read-only instances and backup storage covered by RDS Savings Plans?**  
A: No. RDS Savings Plans only offset the compute costs of primary instances that match the plan’s attributes. Read-only instances, backup storage, SQL Audit, and cross-region replication are billed separately and are not eligible for offset.

**Q: What happens to my data if my pay-as-you-go RDS instance is released due to long-term overdue payment?**  
A: After the service suspension protection period (typically 15 days), the instance is moved to the recycle bin and retained for up to 7 days. During this time, you can recover it by settling the overdue balance. After 7 days, data is permanently deleted unless cross-region backups or manual snapshots were configured.

**Q: Can I get a refund if I accidentally purchased a Savings Plan?**  
A: No. RDS Savings Plans cannot be canceled or refunded once purchased. However, you can adjust the commitment amount or switch between General-purpose and Elastic types during the term, subject to terms and conditions.

**Q: How do I prevent unexpected billing surprises with RDS?**  
A: Enable billing alerts in the Cost Center, regularly review enabled features (like SQL Audit and cross-region backup), and use Savings Plans or subscription billing for predictable workloads. Monitor daily usage via the Usage Report dashboard.