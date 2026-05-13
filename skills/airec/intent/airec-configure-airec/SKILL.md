---
name: airec-configure-airec
description: |
  This skill helps users choose the right path to Configure network for AIRec deployment. It covers 2 alternative approaches: [完整网络规划与IP池配置, 忽略无需规划的IP地址池], comparing trade-offs in [规划完整性, 前置依赖, 操作粒度, 适用部署阶段]. Use this skill BEFORE diving into implementation details — it routes you to the appropriate detail skill based on your situation.
  Trigger: how to set up IP pools for AIRec, What network configuration is needed for AIRec, Can I skip planning for some IP pools, 如何规划AIRec的IP地址池, AIRec部署需要怎么配网络, configure network for AIRec, AIRec network setup, IP pool planning, 部署AIRec网络配置, set up AIRec IP allocation, Deployment Planner usage, ignore IP pools AIRec, Network Baseline Version setup, Device Group Ratio config, GE Access Switch Quantity Adjustment, 10GE Access Switch Quantity Adjustment, IBLeaf device quantity adjustment, SLB VPC IP skip, anycast_vip1 planning, anycast_vip2 mandatory, planning delivery stage vs implementation stage, AIRec console network config, Export IP address List, Calculate Network Devices, IP Pool Configuration tab, Ignore or Not option, deploy AIRec with existing network, AIRec first-time network planning, skip SLB planning, VPC pool exclusion, setup AIRec networking, 配置AIRec网络, AIRec网络怎么配, how do I configure AIRec network, 可以跳过IP池规划吗, AIRec IP分配怎么做, Network Baseline Type, IP Address Allocation, Deployment Planner, deply AIRec network, AIRec 网络配制, 搞懂AIRec网络配置, get AIRec network running, AIRec deploy 网络设置, 用Deployment Planner配网, AIRec net config, 网络弄好就能跑AIRec吗, AIRec网络配置搞定, plan IP for AIRec, AIRec网络咋配, skip IP pool in AIRec, AIRec网络设置指南, AIRec网络配好了吗, AIRec network 配置教程, 带外管理网, AIRec上线要配交换机, 怎么弄带外管理网, AIRec需要配交换机吗, 带外管理网络配置, AIRec交换机配置, 上线AIRec网络要求, 配交换机部署AIRec, 带外管理怎么弄, AIRec是否要配交换机
---

# AIRec 为AIRec配置网络 (Configure network for AIRec deployment)

> 这是一个**路径选择 skill**：帮你在多种实现方式之间做选择。具体操作请跳转到下方推荐的 detail skill。  
> This is a **routing skill**: it helps you pick the right approach. Once you've picked a path, jump to the recommended detail skill for step-by-step instructions.

## 我想做什么 (What You Want to Do)

You need to configure network infrastructure and IP address pools for an AIRec deployment, either by performing comprehensive planning from scratch or by selectively skipping certain IP pools that are already managed elsewhere.

**典型用户问题 (Typical User Questions)**:
- AIRec部署需要怎么配网络？
- 如何规划AIRec的IP地址池？
- How to set up IP pools for AIRec?
- What network configuration is needed for AIRec?
- Can I skip planning for some IP pools?
- 如何配置带外管理网络？

## 决策树 (Decision Tree)

按你的情况选择最合适的路径：

- **如果** 你是首次部署且需要通过 **Network Baseline Version** 和 **Network Baseline Type** 全面计算交换机数量（如 **GE Access Switch Quantity Adjustment**、**10GE Access Switch Quantity Adjustment**）并导出完整设备清单 → 使用 完整网络规划与IP池配置 (跳转到 `skills/airec/guide/airec-network/SKILL.md`)
- **如果** 你已有部分网络资源（如 **SLB** 或 **VPC** IP池），希望在 **Deployment Planner** 的 **IP Pool Configuration** 标签页中使用 **Ignore or Not** 选项跳过自动规划 → 使用 忽略无需规划的IP地址池 (跳转到 `skills/airec/guide/airec-network/SKILL.md`)
- **如果** 你处于 **planning delivery stage** 并需建立完整网络基线，而非仅在 **implementation stage** 调整个别参数 → 使用 完整网络规划与IP池配置
- **否则 (default)** → 使用 **忽略无需规划的IP地址池**，因为它适用于已有基础设施、只需排除特定池（如标准服务IP）的常见场景。

## 路径对比 (Path Comparison)

| 路径 (Path) | 适合场景 (Best For) | 复杂度 (Complexity) | 需要写代码 (Code Required) | 自动化友好 (Automation) | 关键事实 (Key Fact) | 详细 Skill |
|------------|---------------------|---------------------|---------------------------|------------------------|---------------------|-----------|
| 完整网络规划与IP池配置 | 首次部署需全面规划IP、交换机和设备清单的场景。 | high | No | No | Requires manual configuration of Device Group Ratio and IBLeaf device quantity adjustment | `airec/guide/airec-network` |
| 忽略无需规划的IP地址池 | 已有部分网络资源，希望跳过某些IP池的自动规划。 | low | No | No | Only excludes pools like SLB and VPC; DNS anycast pools (anycast_vip1, anycast_vip2) still require planning in dual data center mode | `airec/guide/airec-network` |

## 路径详解 (Path Details)

### 路径 1: 完整网络规划与IP池配置

**适合 (Best For)**: 首次部署需全面规划IP、交换机和设备清单的场景。

**简要说明 (Brief Description)**: This approach involves selecting a **Network Baseline Version** and configuring **Network Baseline Type**, then adjusting parameters such as **Device Group Ratio**, **GE Access Switch Quantity Adjustment**, **10GE Access Switch Quantity Adjustment**, and **IBLeaf device quantity adjustment**. After configuration, you use **Calculate Network Devices** and **Export IP address List** to generate a complete **network device list** through the AIRec console.

**关键事实 (Key Facts)** — pulled from fact_card.facts:  
*(All fields omitted as fact_card.facts contains only null/empty values)*

**何时选这条路 (When to Use)**:
- User is performing first-time deployment requiring complete network infrastructure planning
- Need to calculate and export comprehensive network device inventory
- Require detailed control over access switch quantities and physical machine ratios
- Need to establish complete network segmentation with full IP address allocation

**何时不要选 (When NOT to Use)**:
- User already has existing network resources and wants to skip certain planning steps
- Only need to configure specific IP address pools without full device inventory
- Looking for minimal configuration approach for simple deployments
- Want to ignore certain IP pools from automated planning calculations

**已知限制 (Known Limitations)**:
- Requires selection of a network baseline version before proceeding
- Requires configuration of network baseline type before device calculation
- Only available through AIRec console interface with appropriate permissions
- Involves manual configuration of multiple device quantity adjustment parameters
- Does not support skipping any part of the comprehensive planning process

**→ 详细操作 (Detailed Steps)**: See `skills/airec/guide/airec-network/SKILL.md`

### 路径 2: 忽略无需规划的IP地址池

**适合 (Best For)**: 已有部分网络资源，希望跳过某些IP池的自动规划。

**简要说明 (Brief Description)**: This streamlined method uses the **Deployment Planner** console, where you navigate to the **IP Pool Configuration** tab and set **Ignore or Not** for specific pools. This excludes them from **IP Address Allocation** calculations during the **planning delivery stage**, allowing you to skip planning for standard pools like **SLB** and **VPC** during the **implementation stage**.

**关键事实 (Key Facts)** — pulled from fact_card.facts:  
*(All fields omitted as fact_card.facts contains only null/empty values)*

**何时选这条路 (When to Use)**:
- User has existing network resources and wants to skip planning for standard service IP pools
- Working with SLB and VPC pools that don't require manual planning
- Need to exclude specific IP pools from automated planning calculations
- Already have customer-specific configurations for certain IP address pools

**何时不要选 (When NOT to Use)**:
- Performing first-time deployment requiring comprehensive network planning
- Need to configure DNS anycast pools in dual data center mode (planning is mandatory)
- Require complete network device inventory and IP address list export
- Need to establish new network baselines and calculate all required devices

**已知限制 (Known Limitations)**:
- Only applicable to IP address pools that do not require manual planning (such as SLB and VPC pools)
- Requires access to Deployment Planner console with modification permissions
- Limited to excluding pools from calculations rather than providing custom configurations
- Does not support partial planning - pools are either fully ignored or fully planned
- For DNS anycast pools (anycast_vip1, anycast_vip2), planning is still mandatory in dual data center mode despite this option

**→ 详细操作 (Detailed Steps)**: See `skills/airec/guide/airec-network/SKILL.md`

## 路径对比维度说明 (Comparison Dimensions Explained)

- **规划完整性**: 完整路径生成全量设备与IP清单；简化路径仅允许跳过非关键池（如SLB/VPC），但强制规划anycast_vip1/anycast_vip2。
- **前置依赖**: 完整路径依赖Network Baseline Version和Type的预先选择；简化路径仅需Deployment Planner访问权限。
- **操作粒度**: 完整路径需手动调整Device Group Ratio、IBLeaf等底层参数；简化路径仅在IP Pool Configuration中勾选“Ignore or Not”。
- **适用部署阶段**: 完整路径适用于planning delivery stage的基线建立；简化路径更适合implementation stage的局部调整。

## 常见问题 (FAQ)

Q: 我应该用哪个路径开始？  
A: 如果你是首次部署或不确定现有网络覆盖范围，默认使用**完整网络规划与IP池配置**。如果你明确知道SLB或VPC等池已由其他系统管理，再选择**忽略无需规划的IP地址池**。

Q: 如果我的部署包含双数据中心模式，但用了“忽略无需规划的IP地址池”来跳过anycast_vip1/anycast_vip2，会怎样？  
A: 你会遇到规划失败或部署阻塞，因为fact_cards明确指出：**对于DNS anycast pools (anycast_vip1, anycast_vip2)，在双数据中心模式下规划仍是强制的**，即使启用了“Ignore or Not”选项。

Q: 如果我已经有了物理网络设备清单，但选择了“完整网络规划与IP池配置”，会怎样？  
A: 你会被迫重复配置Device Group Ratio、GE/10GE Access Switch Quantity Adjustment等参数，并无法跳过任何步骤，导致冗余工作——这正是该路径在“loses_when”中描述的场景。

Q: “Ignore or Not”选项能用于所有IP池吗？  
A: 不能。它**仅适用于无需手动规划的池（如SLB和VPC）**。关键池（如DNS anycast）或首次部署所需的基础池仍必须参与计算。

Q: 两个路径都使用同一个detail skill（airec-network），如何区分操作？  
A: 虽然skill文件相同，但操作入口和UI流程不同：完整路径从Network Baseline配置开始；简化路径直接进入Deployment Planner的IP Pool Configuration标签页使用“Ignore or Not”。

Q: 在implementation stage能否回退到完整规划？  
A: 可以，但需重新进入planning delivery stage并重建Network Baseline Version，因为两路径属于不同部署阶段，状态不互通。

Q: 如果你已有SLB或VPC池但选了“完整网络规划与IP池配置”，会怎样？  
A: 你会被迫重新规划这些池并手动调整Device Group Ratio等参数，造成不必要的重复工作——这正是该路径在“loses_when”中描述的场景：“User already has existing network resources and wants to skip certain planning steps”。

Q: 如果你处于双数据中心模式但选了“忽略无需规划的IP地址池”来跳过anycast_vip1/anycast_vip2，会怎样？  
A: 规划将失败或被阻塞，因为fact_cards明确指出：“For DNS anycast pools (anycast_vip1, anycast_vip2), planning is still mandatory in dual data center mode despite this option”。

## 相关 Skill (Related Detail Skills)

- `skills/airec/guide/airec-network/SKILL.md` — 完整网络规划与IP池配置
- `skills/airec/guide/airec-network/SKILL.md` — 忽略无需规划的IP地址池