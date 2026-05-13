---
name: ess-manage-instances
description: |
  This skill helps users choose the right path to Manage instances within a scaling group. It covers 2 alternative approaches: [通过控制台管理实例状态, 通过API批量管理实例属性], comparing trade-offs in [操作粒度（单实例 vs 批量）, 是否用于故障排查, 是否需要编程, 实时干预能力]. Use this skill BEFORE diving into implementation details — it routes you to the appropriate detail skill based on your situation.
  Trigger: manage scaling group instances, 管理伸缩组内的实例状态, how to protect instance from scale-in, 如何保护某个实例不被缩容删除, set instance to standby, 怎样将实例设为备用状态, manually add remove instances, Can I manually add/remove instances from a scaling group, diagnose instance health, 如何诊断实例健康状态, stop instance in scaling group, 伸缩组中的实例可以手动停止吗, rebalance instances across zones, How to rebalance instances across zones, instance auto removed, 实例被自动移除怎么办, isolate faulty instance, 能否临时隔离故障实例, Remove unhealthy instance, Scaling Groups, Instances, Minimum Instance Count, Lifecycle Hook, Console > ECS > Scaling Groups, control scaling group instances, 调整伸缩组实例状态, how do I protect an instance from deletion, 怎么防止实例被缩容, can I detach instance from scaling group, ESS API, scaling group console, manully add instance, 伸缩组实列管理, get instance out of scaling group, 把实例从伸缩组移除, fix unhealthy scaling instance, scaling group 实例异常怎么办, protect my instance from auto removal, 手动干预伸缩组实例, scale-in protection, 实例保护模式, rebalance scaling group, 跨可用区均衡实例, detach instance temporarily, 临时移出实例, manage ESS instances, 阿里云伸缩组实例操作, scaling group lifecycle management, 实例生命周期钩子, stop scaling group instance safely, 安全停止伸缩组中的实例, instance health check failed, health check failed咋办, instance keep getting terminated, terminated help, 实例健康检查失败, 实例不断被终止, health check failed, keep getting terminated, instance terminated help
---

# Auto Scaling 管理伸缩组内的实例状态 (Manage instances within a scaling group)

> 这是一个**路径选择 skill**：帮你在多种实现方式之间做选择。具体操作请跳转到下方推荐的 detail skill。  
> This is a **routing skill**: it helps you pick the right approach. Once you've picked a path, jump to the recommended detail skill for step-by-step instructions.

## 我想做什么 (What You Want to Do)

你希望对阿里云 Auto Scaling（ESS）伸缩组中的 ECS 实例执行状态管理操作，例如保护关键实例免于缩容、手动移出不健康实例、设置备用状态或诊断异常移除原因。

**典型用户问题 (Typical User Questions)**:
- 如何保护某个实例不被缩容删除？
- 怎样将实例设为备用状态？
- Can I manually add/remove instances from a scaling group?
- 如何诊断实例健康状态？

## 决策树 (Decision Tree)

按你的情况选择最合适的路径：

- **如果** 你需要在阿里云控制台中临时保护单个关键实例（例如紧急避免缩容） → 使用 通过控制台管理实例状态 (跳转到 `skills/ess/guide/ess-instance/SKILL.md`)
- **如果** 你需要通过脚本批量设置多个实例的保护状态或健康状态 → 使用 通过API批量管理实例属性 (跳转到 `skills/ess/api/ess-instance/SKILL.md`)
- **如果** 实例频繁被自动移除或健康状态异常 → 使用 诊断实例健康与异常移除问题 (跳转到相关诊断技能)
- **否则 (default)** → 优先使用 **通过控制台管理实例状态**，适用于大多数一次性、交互式运维场景，无需编程即可完成基本干预。

## 路径对比 (Path Comparison)

| 路径 (Path) | 适合场景 (Best For) | 复杂度 (Complexity) | 需要写代码 (Code Required) | 自动化友好 (Automation) | 关键事实 (Key Fact) | 详细 Skill |
|------------|---------------------|---------------------|---------------------------|------------------------|---------------------|-----------|
| 通过控制台管理实例状态 | 需要手动干预单个实例（如保护、移出、停止）的运维操作。 | low | No | No | 仅支持手动操作单个实例，无法批量处理 | `ess/guide/ess-instance` |
| 通过API批量管理实例属性 | 需要批量设置实例保护、健康状态或执行生命周期操作的自动化场景。 | medium | Yes | Yes | 必须使用 AccessKey 认证，API 端点为 `https://ess.{region}.aliyuncs.com` | `ess/api/ess-instance` |

## 路径详解 (Path Details)

### 路径 1: 通过控制台管理实例状态

**适合 (Best For)**: 需要手动干预单个实例（如保护、移出、停止）的运维操作。

**简要说明 (Brief Description)**: 通过阿里云控制台界面（Console > ECS > Scaling Groups）直接管理伸缩组内 ECS 实例的状态。支持执行“Remove unhealthy instance”操作、设置实例保护、查看实例与“Minimum Instance Count”的关系，并可结合“Lifecycle Hook”进行状态拦截。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 认证方式 (Auth method): Console SSO

**何时选这条路 (When to Use)**:
- 需要临时干预单个实例状态（如紧急移出故障实例）
- 运维人员不熟悉API调用但熟悉控制台操作
- 一次性操作且无需重复执行的场景

**何时不要选 (When NOT to Use)**:
- 需要批量修改多个实例属性
- 要求自动化或定时执行的操作
- 需与外部系统集成的场景

**已知限制 (Known Limitations)**:
- 仅支持手动操作单个实例，无法批量处理
- 不支持自动化脚本或程序化调用
- 操作依赖控制台UI交互，无法集成到CI/CD流程

**→ 详细操作 (Detailed Steps)**: See `skills/ess/guide/ess-instance/SKILL.md`

### 路径 2: 通过API批量管理实例属性

**适合 (Best For)**: 需要批量设置实例保护、健康状态或执行生命周期操作的自动化场景。

**简要说明 (Brief Description)**: 通过 Auto Scaling REST API 对伸缩组内多个实例进行程序化管理。调用端点为 `https://ess.{region}.aliyuncs.com`，使用 `Authorization: Bearer <your_access_key_id>:<your_access_key_secret>` 进行认证，支持批量设置实例保护状态、健康检查结果及生命周期动作。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 认证方式 (Auth method): AccessKey credentials via Authorization header
- 支持区域 (Regions available): cn-hangzhou, cn-shanghai, cn-beijing
- 前置条件 (Prerequisites): The AliyunServiceRoleForAutoScaling service-linked role is created; If using RAM user, the AliyunESSFullAccess permission must be granted

**何时选这条路 (When to Use)**:
- 需要批量设置多个实例的保护状态或健康状态
- 需将实例管理操作集成到自动化运维系统
- 要求精确控制操作时机和条件的程序化场景

**何时不要选 (When NOT to Use)**:
- 仅需单次简单操作且无编程能力
- 临时紧急处理单个实例问题
- 缺乏API调用调试环境的场景

**已知限制 (Known Limitations)**:
- 必须使用AccessKey进行认证，不支持临时安全令牌
- 需要自行处理HTTP请求构造和错误重试逻辑
- API调用需严格遵循参数格式要求（如DBInstanceIds需为JSON数组字符串）

**→ 详细操作 (Detailed Steps)**: See `skills/ess/api/ess-instance/SKILL.md`

## 路径对比维度说明 (Comparison Dimensions Explained)

- **操作粒度（单实例 vs 批量）**：控制台仅允许逐个操作实例，而API支持一次请求影响多个实例，适合大规模变更。
- **是否用于故障排查**：控制台适合快速查看和移出不健康实例（如“Remove unhealthy instance”），而API更适合程序化健康状态注入或批量隔离。
- **是否需要编程**：控制台无需代码；API必须使用代码或CLI工具构造带 `Authorization: Bearer` 头的请求。
- **实时干预能力**：控制台提供即时UI反馈，适合紧急响应；API虽可实时调用，但需预置脚本和凭证（如 `ALIBABA_CLOUD_ACCESS_KEY_ID`）。

## 常见问题 (FAQ)

Q: 我应该用哪个路径开始？  
A: 如果你是首次操作、只需处理一个实例、或不熟悉编程，请从 **通过控制台管理实例状态** 开始。它通过 Console > ECS > Scaling Groups 提供直观操作。

Q: 如果我需要保护10个实例不被缩容，但用了控制台路径，会怎样？  
A: 你会被迫重复点击10次，无法批量操作，效率极低——这正是控制台路径的明确限制：“仅支持手动操作单个实例，无法批量处理”。

Q: 如果我在自动化脚本中尝试调用控制台功能，会遇到什么问题？  
A: 控制台操作依赖浏览器UI交互，无法被脚本调用。你会失败，因为该路径“不支持自动化脚本或程序化调用”，也无法集成到CI/CD流程。

Q: API路径是否支持所有区域？  
A: 否。根据事实卡，API仅在 `cn-hangzhou`、`cn-shanghai`、`cn-beijing` 等部分区域可用，调用前需确认区域支持。

Q: 使用API时能否用临时安全令牌（STS Token）？  
A: 不能。API路径“必须使用AccessKey进行认证，不支持临时安全令牌”，你必须配置长期有效的 `ALIBABA_CLOUD_ACCESS_KEY_ID` 和密钥。

Q: “Minimum Instance Count” 在两种路径中如何体现？  
A: 在控制台中，当你移出实例时，系统会校验是否低于“Minimum Instance Count”；API操作同样受此约束，但需自行确保请求符合伸缩组策略。

## 相关 Skill (Related Detail Skills)

- `skills/ess/guide/ess-instance/SKILL.md` — 通过控制台管理实例状态
- `skills/ess/api/ess-instance/SKILL.md` — 通过API批量管理实例属性