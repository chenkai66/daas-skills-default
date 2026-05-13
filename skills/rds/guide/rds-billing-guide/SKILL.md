---
name: rds-billing-guide
description: |
  This guide provides step-by-step instructions for performing billing and cost management operations in the ApsaraDB RDS console, including purchasing Savings Plans and changing billing methods. It covers navigation paths, UI interactions, form configurations, and prerequisites for each operation.
  Trigger: 控制台,console,操作,UI,dashboard,management console,portal,web interface,button,click,menu,navigate,option,configuration,configure,setting,setup,procedure,workflow,how to,purchase,buying,计费,billing,成本优化,cost optimization,节省计划,Savings Plan,折扣,discount,购买,purchase,操作指南,guide,界面,page
---

# ApsaraDB RDS 计费与成本 (Billing and Cost) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 购买节省计划 (Purchase Savings Plan) | Console > ApsaraDB RDS > Savings Plan > Purchase Savings Plan | - An active Alibaba Cloud account<br>- RDS instances with pay-as-you-go billing | Purchase a Savings Plan to reduce long-term pay-as-you-go costs by committing to hourly spend. |
| 计费方式变更 (Billing Method Change) | Console > RDS > Instances > Select Instance > Change Billing Method | - The RDS instance uses the pay-as-you-go billing method.<br>- The RDS instance is in the Running state.<br>- No unpaid subscription order exists.<br>- Instance type is not phased-out.<br>- For SQL Server 2008 R2 with high-performance local disks: major version upgraded to 2012 or 2016 first. | Switch an RDS instance from pay-as-you-go to subscription billing (or vice versa). |

## 操作步骤

### 购买节省计划 (Purchase Savings Plan)

**Navigation**: Console > ApsaraDB RDS > Savings Plan > Purchase Savings Plan

**Prerequisites**:
- An active Alibaba Cloud account
- RDS instances with pay-as-you-go billing

**Steps**:

1. Navigate to the RDS console  
   - Element: **RDS Console** (link) — upper-right corner of the RDS instance list page

2. Click on the Elastic Savings Plan (Special Offer) option  
   - Element: **Elastic Savings Plan (Special Offer)** (button) — upper-right corner of the RDS instance list page

3. On the Database Savings Plan page, select a savings plan type and set parameters  
   - Element: **Database Savings Plan** (link) — main content area

4. Select either 'Elastic (Special Offer)' or 'General-purpose' plan type  
   - Element: **Elastic (Special Offer)** (radio) — plan selection section  
   - Notes: Choosing "Elastic (Special Offer)" enables special pricing; "General-purpose" applies broadly across regions and instance types.

5. Set the Committed Spend (CNY) parameter  
   - Element: **Committed Spend (CNY)** (text_input) — parameter settings table  
   - Notes: This value cannot be changed after purchase. It represents the hourly amount committed for discounted offset against pay-as-you-go usage.

6. Choose a payment type: All Upfront, Partial Upfront, or No Upfront  
   - Element: **All Upfront** (radio) — payment type options  
   - Notes: Higher discount rates apply for All Upfront payments.

7. Select a subscription duration: 1 Year or 3 Year  
   - Element: **1 Year** (radio) — duration options  
   - Notes: Longer durations offer greater discounts.

8. Review total configuration fee, hourly payment, and upfront payment  
   - Element: **Total Configuration Fee** (text_input) — summary section

9. Click Buy Now to complete the purchase  
   - Element: **Buy Now** (button) — bottom of the configuration summary  
   - Notes: After clicking, wait for the success confirmation message. The Savings Plan becomes active immediately and starts offsetting eligible usage.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Committed Spend (CNY) | number_input | Yes | — | The hourly amount that you commit to spend is used to offset your pay-as-you-go bills with a discount. |
| Payment Type | radio | Yes | All Upfront, Partial Upfront, No Upfront | Determines how much of the committed spend is paid upfront and how much is billed hourly. |
| Duration | radio | Yes | 1 Year, 3 Year | Subscription duration for the savings plan. Longer durations offer greater discounts. |

### 计费方式变更 (Billing Method Change)

**Navigation**: Console > RDS > Instances > Select Instance > Change Billing Method

**Prerequisites**:
- The RDS instance uses the pay-as-you-go billing method.
- The RDS instance is in the Running state.
- The RDS instance does not have an unpaid subscription order.
- The RDS instance does not use a phased-out instance type.
- For SQL Server 2008 R2 with high-performance local disks: perform a major version upgrade to 2012 or 2016 first.

**Steps**:

1. Navigate to the RDS console and select the target instance  
   - Element: **RDS** (menu) — left navigation panel

2. Click on the instance to open its details page  
   - Element: **Instance ID or name** (link) — main content area

3. Click the 'Change Billing Method' button  
   - Element: **Change Billing Method** (button) — top-right corner  
   - Notes: This button is only visible if all prerequisites are met. If hidden, verify instance state and billing status.

4. Confirm the change in the dialog box  
   - Element: **Confirm** (button) — dialog box  
   - Notes: If there is a pending subscription order, it will become invalid. Cancel any such order first via Order Management before proceeding.

## 常见问题

Q: Where can I find the option to purchase a Savings Plan for my RDS instances?
A: Go to the RDS console, then click **Elastic Savings Plan (Special Offer)** in the upper-right corner of the instance list page. This redirects you to the Database Savings Plan purchase page.

Q: Can I modify the Committed Spend amount after purchasing a Savings Plan?
A: No. The **Committed Spend (CNY)** value is fixed at purchase and cannot be changed afterward. Choose carefully based on your expected hourly usage.

Q: Why is the "Change Billing Method" button not visible on my RDS instance page?
A: The button appears only if all prerequisites are met: the instance must be running, use pay-as-you-go billing, have no unpaid subscription orders, and not use a deprecated instance type. For SQL Server 2008 R2 with local SSDs, a version upgrade is required first.

Q: What happens to my existing pay-as-you-go charges when I switch to subscription billing?
A: Upon successful change, future usage is billed under the subscription model. Any accrued pay-as-you-go charges up to the switch time remain payable. Refunds for unused pay-as-you-go resources follow standard refund policies.

Q: Do Savings Plans apply to all RDS engine types and regions?
A: General-purpose Savings Plans apply across regions and instance types within ApsaraDB RDS. Elastic (Special Offer) plans may have specific scope limitations—review the offset details on the purchase page for exact coverage.