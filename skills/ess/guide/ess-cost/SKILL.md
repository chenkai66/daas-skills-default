---
name: ess-cost
description: |
  This guide explains how to use the Auto Scaling console to estimate monthly costs for ECS instances based on workload patterns and billing methods. It covers enabling the cost estimation feature, configuring parameters such as workload type, instance count, duration, zone, and instance type, and interpreting the resulting cost and savings ratio. The guide is intended for users performing GUI-based operations in the Alibaba Cloud console.
  Trigger: 控制台,console,操作,界面,管理台,dashboard,页面,成本,费用,估算,预算,计费,价格,定价,节省,优化,分析,报告,预测,支出,账单,资源,实例,按量,包年包月,抢占式,经济型
---

# Auto Scaling 成本估算 (Cost Estimation) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前置条件 | 说明 |
|------|-----------|---------|------|
| 启用自动伸缩成本估算功能 (Enable Cost Estimation Feature) | Console > Auto Scaling > Scaling Groups > Estimate Cost | Scaling group must be of ECS type<br>Workload requirements must be defined | Configure workload and billing parameters to estimate monthly ECS instance costs and view potential savings |

## 操作步骤

### 启用自动伸缩成本估算功能 (Enable Cost Estimation Feature)

**Navigation**: Console > Auto Scaling > Scaling Groups > Estimate Cost

**Prerequisites**:
- Scaling group must be of ECS type
- Workload requirements must be defined

**Steps**:

1. On the **Scaling Groups** page, click the **Estimate Cost** button in the upper-left corner  
   - Element: **Estimate Cost** (button) — located in the upper-left corner of the Scaling Groups page  
   - Notes: This opens the cost estimation configuration panel

2. Select a workload pattern from the **Workload Type** dropdown  
   - Element: **Workload Type** (dropdown) — in the main content area  
   - Notes: Options are **Daily Peak Traffic**, **Weekly Peak Traffic**, or **Monthly Peak Traffic**. The selected type determines which additional parameters appear.

3. If **Daily Peak Traffic** is selected, choose applicable days of the week  
   - Element: **Monday**, **Tuesday**, etc. (checkbox) — appears only for Daily Peak Traffic  
   - Notes: Select one or more days to estimate resource needs for those specific days

4. Enter the minimum number of instances needed during low-demand periods  
   - Element: **Number of Instances Required During Off-peak Periods** (number_input) — in the main content area  
   - Notes: This value must be less than or equal to the peak period value

5. Enter the maximum number of instances needed during high-demand periods  
   - Element: **Number of Instances Required During Peak Periods** (number_input) — in the main content area  

6. Specify how long peak traffic lasts  
   - Element: **Duration with Peak Traffic** (text_input) — in the main content area  
   - Notes: For **Daily Peak Traffic**, max 24 hours; **Weekly Peak Traffic**, max 7 days; **Monthly Peak Traffic**, max 31 days

7. Choose a billing method for the estimated instances  
   - Element: **Billing Method** (radio) — in the main content area  
   - Notes: Options are **Pay-as-you-go** or **Spot Instance**

8. Select a deployment zone within your region  
   - Element: **Zone** (dropdown) — in the main content area  
   - Notes: Available zones depend on your selected region

9. Pick an instance type based on compute requirements  
   - Element: **Instance Type** (dropdown) — in the main content area  
   - Notes: You can filter options by vCPU and Memory

10. Click **Calculate** to generate the cost estimate  
    - Element: **Calculate** (button) — in the main content area  
    - Notes: Results display estimated monthly cost and cost savings ratio. To update estimates after changing parameters, click **Recalculate**

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Workload Type | dropdown | Yes | Daily Peak Traffic, Weekly Peak Traffic, Monthly Peak Traffic | Specifies the amount of required resources based on business requirements. Determines which parameters are displayed |
| Days | checkbox | No | Monday, Tuesday, Wednesday, Thursday, Friday, Saturday, Sunday | Select one or more days for which you want to estimate resource requirements (only applicable for Daily Peak Traffic) |
| Number of Instances Required During Off-peak Periods | number_input | Yes | — | Enter the minimum number of instances required during off-peak hours |
| Number of Instances Required During Peak Periods | number_input | Yes | — | Enter the maximum number of instances required during peak hours |
| Duration with Peak Traffic | text_input | Yes | — | Specify the duration in hours, minutes, and seconds that instances need to handle peak traffic |
| Billing Method | radio | Yes | Pay-as-you-go, Spot Instance | Choose the billing method for the instances being estimated |
| Zone | dropdown | Yes | — | Select a specific zone within the chosen region |
| Instance Type | dropdown | Yes | — | Select an instance type based on computing power needs. Can be filtered by vCPU and Memory |

## 常见问题

Q: Where can I find the cost estimation feature in the Auto Scaling console?
A: Navigate to Console > Auto Scaling > Scaling Groups, then click the **Estimate Cost** button in the upper-left corner of the page.

Q: What happens if I leave the "Number of Instances Required During Off-peak Periods" field empty?
A: The field is required. You must enter a valid integer that is less than or equal to the peak period instance count; otherwise, the **Calculate** button will be disabled.

Q: Can I modify my cost estimation parameters after clicking Calculate?
A: Yes. After viewing results, you can adjust any parameter and click **Recalculate** to generate a new estimate without restarting the process.

Q: Are all instance types available in every zone?
A: No. The **Instance Type** dropdown only shows types available in the selected **Zone**. Changing the zone may update the list of available instance types.

Q: Does the cost estimation include data transfer or storage fees?
A: No. The estimate covers only the compute cost of ECS instances based on the selected billing method (Pay-as-you-go or Spot Instance). Additional charges like bandwidth, disk, or snapshot fees are not included.