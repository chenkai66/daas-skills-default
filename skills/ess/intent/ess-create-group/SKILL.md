---
name: ess-create-group
description: |
  This skill helps users choose the right path to Create an Auto Scaling group. It covers 2 alternative approaches: [通过API创建伸缩组, 通过控制台创建伸缩组], comparing trade-offs in [代码需求, 自动化友好性, 配置灵活性, 上手难度]. Use this skill BEFORE diving into implementation details — it routes you to the appropriate detail skill based on your situation.
  Trigger: how to create scaling group, 创建自动伸缩组, 怎么设置伸缩组, How do I set up a scaling group, 创建伸缩组有哪些方式, Can I create a scaling group via API or console, 伸缩组创建支持哪些配置, 如何通过控制台新建伸缩组, Is there a programmatic way to create scaling groups, deploy autoscaling group, setup ESS group, configure auto scaling, ESS API create, console create scaling group, autoscaling group creation, 弹性伸缩组配置, 用API创建伸缩组, 控制台创建ESS, CreateScalingGroup API, 伸缩组 MinSize MaxSize, LaunchTemplateId usage, VSwitchId in ESS, ForceAttach parameter, Authorization Bearer ESS, ess.cn-hangzhou.aliyuncs.com, Billing Method for scaling group, Instance Configuration Source, 安全组 vSwitch VPC网络, make autoscaling group, get scaling group running, 搞定伸缩组, 弄好自动伸缩, how to setup autoscaling, 如何创建ESS组, 可以创建伸缩组吗, CreateScalingGroup, 最小实例数, 最大实例数, vSwitch, autosclaing group, cretae scaling group, 伸缩租配置, deploy ESS group, 用控制台建伸缩组, ESS 创建接口, auto scaling setup, 怎么新建伸缩组, create ESS via API, 配置弹性伸缩, autoscaling group deploy, 搞个自动扩容, 自动扩容集群, 搞自动伸缩组, 创建自动扩容, 自动扩容的集群, 搞个伸缩组, 自动扩容设置, 搭建自动扩容, 配置自动扩容, 自动扩容怎么搞
---

# Auto Scaling 创建自动伸缩组 (Create an Auto Scaling group)

> 这是一个**路径选择 skill**：帮你在多种实现方式之间做选择。具体操作请跳转到下方推荐的 detail skill。
> This is a **routing skill**: it helps you pick the right approach. Once you've picked a path, jump to the recommended detail skill for step-by-step instructions.

## 我想做什么 (What You Want to Do)

你希望在阿里云上创建一个自动伸缩组（Auto Scaling Group），用于根据负载动态调整ECS实例数量，需配置最小/最大实例数、网络、启动模板等核心参数。

**典型用户问题 (Typical User Questions)**:
- 如何创建自动伸缩组？
- 怎么设置伸缩组？

## 决策树 (Decision Tree)

按你的情况选择最合适的路径：

- **如果** 你需要将伸缩组创建集成到CI/CD流水线或自动化脚本中 → 使用 通过API创建伸缩组 (跳转到 `skills/ess/api/ess-instance/SKILL.md`)
- **如果** 你首次接触弹性伸缩功能，或偏好从下拉列表中可视化选择VPC网络、vSwitch、安全组等资源 → 使用 通过控制台创建伸缩组 (跳转到 `skills/ess/guide/ess-instance/SKILL.md`)
- **如果** 你需要精确控制`DefaultCooldown=300`、`ForceAttach`或批量创建多个配置相似的伸缩组 → 使用 通过API创建伸缩组 (跳转到 `skills/ess/api/ess-instance/SKILL.md`)
- **否则 (default)** → 通过控制台创建伸缩组，因其提供直观表单引导和实时资源选择，适合快速验证单个伸缩组的基本功能。

## 路径对比 (Path Comparison)

| 路径 (Path) | 适合场景 (Best For) | 复杂度 (Complexity) | 需要写代码 (Code Required) | 自动化友好 (Automation) | 关键事实 (Key Fact) | 详细 Skill |
|------------|---------------------|---------------------|---------------------------|------------------------|---------------------|-----------|
| 通过API创建伸缩组 | 需要自动化、脚本化或集成到CI/CD流程中的场景。 | medium | Yes | Yes | 必须使用`Authorization: Bearer <your_access_key_id>:<your_access_key_secret>`认证 | `ess/api/ess-instance` |
| 通过控制台创建伸缩组 | 希望快速可视化配置、无需编写代码的用户。 | low | No | No | 计费模式为Pay-as-you-go（按量付费） | `ess/guide/ess-instance` |

## 路径详解 (Path Details)

### 路径 1: 通过API创建伸缩组

**适合 (Best For)**: 需要自动化、脚本化或集成到CI/CD流程中的场景。

**简要说明 (Brief Description)**: Auto Scaling REST API 是一个基于HTTP的编程接口，用于创建和管理伸缩组。用户发送包含`MinSize`、`MaxSize`、`LaunchTemplateId`、`VSwitchId`等参数的POST请求到区域化端点（如`https://ess.{region}.aliyuncs.com`），调用`CreateScalingGroup`完成部署。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 自动伸缩 (Auto-scaling): Yes

**何时选这条路 (When to Use)**:
- 需要将伸缩组创建集成到CI/CD流水线或自动化脚本中
- 需批量创建多个具有相似配置的伸缩组
- 要求精确控制每个API参数（如`DefaultCooldown=300`）而不依赖UI默认值

**何时不要选 (When NOT to Use)**:
- 用户不熟悉HTTP API调用或缺乏编程能力
- 需要实时可视化验证网络配置（如VPC/vSwitch选择）
- 希望快速试错调整配置而无需编写代码

**已知限制 (Known Limitations)**:
- 必须手动构造HTTP请求并处理认证头，无法通过图形界面操作
- 所有参数需以表单编码或查询字符串形式提供，不支持交互式配置验证
- 仅支持同步调用模式，无异步任务队列机制
- 对弹性容器实例(ECI)的特定API支持未明确提及（文档中ECI相关内容出现在控制台路径）

**→ 详细操作 (Detailed Steps)**: See `skills/ess/api/ess-instance/SKILL.md`

### 路径 2: 通过控制台创建伸缩组

**适合 (Best For)**: 希望快速可视化配置、无需编写代码的用户。

**简要说明 (Brief Description)**: 阿里云控制台提供图形化界面创建伸缩组，用户通过导航至'控制台 > ECS > 弹性伸缩 > 伸缩组'，在表单中填写伸缩组名称、最小实例数、最大实例数、VPC网络、vSwitch、安全组、Billing Method、Instance Configuration Source等参数，点击'创建'按钮完成配置。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 计费 (Billing): Pay-as-you-go（按量付费）

**何时选这条路 (When to Use)**:
- 用户首次接触弹性伸缩功能，需要直观的配置引导
- 需快速验证单个伸缩组的基本功能（如CPU监控触发扩缩容）
- 偏好可视化选择资源（如从下拉列表选择VPC/vSwitch）而非手动输入ID

**何时不要选 (When NOT to Use)**:
- 需要重复创建数十个配置相似的伸缩组
- 要求与第三方系统（如Jenkins）集成实现自动部署
- 运维团队强制要求基础设施即代码（IaC）实践

**已知限制 (Known Limitations)**:
- 无法自动化执行，每次创建需手动填写表单
- 不支持脚本化或程序化集成到外部系统
- 部分高级参数（如RemovalPolicies）在基础创建流程中不可见
- 依赖浏览器操作，不适合大规模批量部署场景

**→ 详细操作 (Detailed Steps)**: See `skills/ess/guide/ess-instance/SKILL.md`

## 路径对比维度说明 (Comparison Dimensions Explained)

- **代码需求**: 指是否必须编写代码或脚本来完成创建。API路径要求构造HTTP请求；控制台路径完全无代码。
- **自动化友好性**: 指能否集成到CI/CD、定时任务或外部系统。API支持程序化调用；控制台仅限人工操作。
- **配置灵活性**: API允许设置所有参数（如`ForceAttach`、`DefaultCooldown`）；控制台可能隐藏部分高级选项。
- **上手难度**: 控制台提供向导式表单和资源下拉选择，适合新手；API需理解参数含义和认证机制，门槛较高。

## 常见问题 (FAQ)

Q: 我应该用哪个路径开始？
A: 如果你是首次尝试或只需创建一个伸缩组用于测试，默认使用**通过控制台创建伸缩组**；如果你需要自动化或批量部署，则必须使用API。

Q: 如果我的团队要求基础设施即代码（IaC），但我用了控制台创建伸缩组，会怎样？
A: 你会无法将伸缩组纳入版本控制或自动化部署流程，违反IaC规范，且难以复现或审计配置。

Q: 如果我不熟悉HTTP API，但强行使用API路径创建伸缩组，会遇到什么问题？
A: 你可能因错误构造`Authorization: Bearer`头、遗漏`MinSize`/`MaxSize`参数或输错`VSwitchId`而导致API调用失败，且缺乏UI的即时验证反馈。

Q: 控制台创建时能否指定`LaunchTemplateId`和`ForceAttach`？
A: 控制台通过“Instance Configuration Source”和“Launch Template”字段间接支持启动模板，但`ForceAttach`等高级参数在基础创建流程中不可见，需后续API调用补充。

Q: API路径是否支持所有地域？
A: 根据事实卡，API明确支持`cn-hangzhou`、`cn-shanghai`、`cn-beijing`，其他地域需查阅最新文档；控制台地域支持未明确列出。

Q: 创建伸缩组时账户余额不足100元会怎样？
A: 若使用控制台路径，因要求账户余额至少100.00 RMB，创建会失败；API路径虽未明确余额要求，但底层ECS实例创建仍受账户状态限制。

Q: 如果你需要批量创建50个伸缩组但选择了控制台路径，会发生什么？
A: 你将不得不手动填写50次表单，效率极低且容易出错，违背了自动化运维的最佳实践。

Q: 如果你不熟悉编程但选择了API路径，会遇到什么困难？
A: 你将难以正确构造HTTP请求、处理认证头（如`Authorization: Bearer`）或调试参数错误，导致反复失败且缺乏可视化反馈。

## 相关 Skill (Related Detail Skills)

- `skills/ess/api/ess-instance/SKILL.md` — 通过API创建伸缩组
- `skills/ess/guide/ess-instance/SKILL.md` — 通过控制台创建伸缩组