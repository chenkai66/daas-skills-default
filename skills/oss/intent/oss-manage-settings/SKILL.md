---
name: oss-manage-settings
description: |
  This skill helps users choose the right path to Manage Quality of Service (QoS) settings. It covers 2 alternative approaches: [通过 REST API 管理QoS, 通过 ossutil CLI 管理QoS], comparing trade-offs in [自动化程度, 配置精度, 部署速度, 维护成本]. Use this skill BEFORE diving into implementation details — it routes you to the appropriate detail skill based on your situation.
  Trigger: manage qos settings, how to manage bandwidth throttling for buckets, configure requester priority, set QoS for OSS resource pool, 查看资源池QoS配置, oss qos configuration, manage quality of service, oss bandwidth limit, set bucket priority, oss resource pool qos, ossutil qos, oss api qos, qos management, oss qos setup, configure TotalUploadBandwidth, set DefaultPriorityLevel, PriorityCount setting, IntranetUploadBandwidth config, Authorization: OSS4-HMAC-SHA256, ossutil api invoke-operation, get-resource-pool-info, put-resource-pool-requester-priority-qos-configuration, delete-resource-pool-requester-qos-info, list-resource-pool-requester-qos-infos, --parameters resourcePool=, requesterPriorityQos, resourcePoolInfo, GetResourcePoolInfo, PutResourcePoolRequesterPriorityQosConfiguration, adjust qos settings, tune qos for oss, 怎么设置OSS QoS, 如何配置请求优先级, can i limit upload bandwidth, QoS怎么弄, ossutil invoke put-resource-pool-requester-priority-qos-configuration, list-resource-pool-requester-qos-infos cli, qos settigns, bandwith throttling, oss qios config, 搞定OSS QoS, 弄好资源池限速, make oss qos work, set qos for my bucket, configure qos in oss, oss QoS 怎么配, 用ossutil配QoS, oss qos deploy, QoS setup for requester priority, qos设置失败, 限制bucket带宽, 不同用户设不同QoS, 查看当前QoS规则, qos配置在哪, 控制流量分配, CLI改QoS, 怎么设置qos, qos咋办, 设置某个bucket的带宽, QoS规则查看, 流量分配控制, 命令行修改QoS, 限流某个bucket, CLI改qos参数, API调QoS接口, QoS接口文档, 限流bucket访问, 用CLI修改QoS, 调QoS接口文档, 限制bucket的访问
---

# Object Storage Service 管理服务质量（QoS）配置 (Manage Quality of Service (QoS) settings)

> 这是一个**路径选择 skill**：帮你在多种实现方式之间做选择。具体操作请跳转到下方推荐的 detail skill。
> This is a **routing skill**: it helps you pick the right approach. Once you've picked a path, jump to the recommended detail skill for step-by-step instructions.

## 我想做什么 (What You Want to Do)

你希望为阿里云 OSS 资源池配置服务质量（QoS）策略，包括设置请求者优先级、上传带宽限制（如 `TotalUploadBandwidth` 和 `IntranetUploadBandwidth`），或查询现有配置。

**典型用户问题 (Typical User Questions)**:
- 如何为OSS资源池配置QoS？
- How to manage bandwidth throttling for buckets?

## 决策树 (Decision Tree)

按你的情况选择最合适的路径：

- **如果** 你需要在自定义应用程序中直接调用 `PutResourcePoolRequesterPriorityQosConfiguration` 或 `GetResourcePoolInfo` 等 REST API → 使用 通过 REST API 管理QoS (跳转到 `skills/oss/api/oss-resource`)
- **如果** 你已在使用 `ossutil` 工具，并希望通过命令行执行 `ossutil api invoke-operation` 来管理 QoS → 使用 通过 ossutil CLI 管理QoS (跳转到 `skills/oss/api/oss-resource`)
- **如果** 你的运维环境不允许安装额外工具，但已有 HTTP 客户端并能处理 `Authorization: OSS4-HMAC-SHA256` 签名 → 使用 通过 REST API 管理QoS (跳转到 `skills/oss/api/oss-resource`)
- **否则 (default)** → 使用 通过 ossutil CLI 管理QoS，因其更适合一次性配置和脚本化任务，且无需从头构造签名请求。

## 路径对比 (Path Comparison)

| 路径 (Path) | 适合场景 (Best For) | 复杂度 (Complexity) | 需要写代码 (Code Required) | 自动化友好 (Automation) | 关键事实 (Key Fact) | 详细 Skill |
|------------|---------------------|---------------------|---------------------------|------------------------|---------------------|-----------|
| 通过 REST API 管理QoS | 需要程序化配置资源池QoS、请求者优先级和带宽限制的开发者。 | medium | Yes | Yes | 所有操作需手动构造带签名的 HTTP 请求，包括 `Authorization: OSS4-HMAC-SHA256` | `oss/api/oss-resource` |
| 通过 ossutil CLI 管理QoS | 通过命令行脚本管理QoS配置的系统管理员。 | medium | No | Yes | 所有 QoS 操作必须通过 `ossutil api invoke-operation` 间接调用，不能使用专用子命令 | `oss/api/oss-resource` |

## 路径详解 (Path Details)

### 路径 1: 通过 REST API 管理QoS

**适合 (Best For)**: 需要程序化配置资源池QoS、请求者优先级和带宽限制的开发者。

**简要说明 (Brief Description)**: OSS REST API 提供同步 HTTP 接口用于管理资源池 QoS 配置，支持查询、创建、更新和删除基于请求者或存储桶的策略。关键操作包括 `GetResourcePoolInfo` 获取资源池信息，以及 `PutResourcePoolRequesterPriorityQosConfiguration` 设置请求者优先级策略，其中需指定 `PriorityCount`（3–10 的整数）和 `DefaultPriorityLevel`。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 认证方式 (Auth): HMAC-SHA256 signature-based authorization using the Authorization header
- 可用地域 (Regions): cn-hangzhou, cn-shanghai, cn-beijing
- 前提条件 (Prerequisites): ALIBABA_CLOUD_ACCESS_KEY_ID and ALIBABA_CLOUD_ACCESS_KEY_SECRET environment variables; resource pool name unique within the region

**何时选这条路 (When to Use)**:
- 需要在自定义应用程序中直接集成 QoS 管理逻辑
- 已有 HTTP 客户端基础设施并希望避免额外 CLI 依赖
- 需要精确控制请求头、签名算法和 XML 负载结构以满足合规或审计要求

**何时不要选 (When NOT to Use)**:
- 用户希望使用命令行工具快速执行一次性配置任务
- 缺乏处理 HMAC-SHA256 签名和 XML 构造能力的开发环境
- 需要通过脚本批量管理多个资源池而不想编写完整 HTTP 客户端代码

**已知限制 (Known Limitations)**:
- 所有操作必须手动构造带签名的 HTTP 请求，包括 Authorization 头、Date 头和正确格式的查询参数
- 更新 QoS 配置需提供符合规范的 XML 请求体，例如 PriorityCount 必须为 3 到 10 的整数，DefaultPriorityLevel 必须在 1 到 PriorityCount 范围内
- 仅支持同步调用，不支持异步或事件驱动模式
- 带宽单位为 Gbit/s，但文档未说明是否支持动态调整或实时生效延迟

**→ 详细操作 (Detailed Steps)**: See `skills/oss/api/oss-resource/SKILL.md`

### 路径 2: 通过 ossutil CLI 管理QoS

**适合 (Best For)**: 通过命令行脚本管理QoS配置的系统管理员。

**简要说明 (Brief Description)**: `ossutil api invoke-operation` 封装了 REST API 调用，允许通过命令行管理资源池 QoS。支持的操作包括 `get-resource-pool-info`、`put-resource-pool-requester-priority-qos-configuration` 和 `list-resource-pool-requester-qos-infos`。每次调用需通过 `--parameters resourcePool=` 显式指定资源池名称，并提供包含 `requesterPriorityQos` 配置的 XML 文件。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 认证方式 (Auth): HMAC-SHA256 signature-based authorization using the Authorization header
- 前提条件 (Prerequisites): 已安装 ossutil 工具；配置了 ALIBABA_CLOUD_ACCESS_KEY_ID 和 ALIBABA_CLOUD_ACCESS_KEY_SECRET 环境变量

**何时选这条路 (When to Use)**:
- 系统管理员希望通过 shell 脚本自动化 QoS 配置任务
- 已在运维流程中使用 ossutil 进行其他 OSS 操作，希望保持工具一致性
- 需要在无编程环境（如跳板机）中执行 QoS 管理操作

**何时不要选 (When NOT to Use)**:
- 需要在应用程序内部深度集成 QoS 控制逻辑
- 希望使用图形界面或专用 SDK 而非命令行工具
- XML 配置复杂且缺乏模板支持，导致 CLI 使用成本高于直接 API 调用

**已知限制 (Known Limitations)**:
- 所有 QoS 操作必须通过 ossutil api invoke-operation 命令间接调用，不能使用专用子命令（如 ossutil qos set）
- 更新操作仍需用户提供符合规范的 XML 配置文件，CLI 不提供交互式配置生成器
- 命令参数格式严格，例如 --parameters resourcePool=hz-rp-01 必须显式指定，且 op-name 必须与文档完全一致
- 文档未说明 CLI 是否缓存凭据或支持 STS Token，仅提及标准 AccessKey 认证

**→ 详细操作 (Detailed Steps)**: See `skills/oss/api/oss-resource/SKILL.md`

## 路径对比维度说明 (Comparison Dimensions Explained)

- **自动化程度**：指是否易于嵌入 CI/CD 或定时任务。两者均支持自动化，但 REST API 更适合深度集成，而 ossutil 更适合 shell 脚本。
- **配置精度**：两者均需提供符合规范的 XML 配置，精度相同，均要求 `PriorityCount`、`DefaultPriorityLevel`、`TotalUploadBandwidth` 等字段正确。
- **部署速度**：ossutil CLI 更快完成一次性任务，因无需编写 HTTP 客户端；REST API 初次集成较慢但长期更灵活。
- **维护成本**：REST API 需维护签名逻辑和错误处理；ossutil 依赖外部工具安装和版本兼容性，但减少代码量。

## 常见问题 (FAQ)

Q: 我应该用哪个路径开始？
A: 如果你是系统管理员或只需偶尔调整 QoS，优先用 ossutil CLI；如果你在开发平台需自动同步 QoS 策略，则用 REST API。

Q: 如果我的环境无法安装 ossutil 但选了 CLI 路径，会怎样？
A: 你将无法执行任何 QoS 管理命令，因为所有操作依赖 `ossutil api invoke-operation`，且 CLI 不提供独立二进制分发以外的运行方式。

Q: 如果我需要设置 `IntranetUploadBandwidth` 但使用了 ossutil CLI，会遇到什么问题？
A: 你仍需手动编写包含 `IntranetUploadBandwidth` 的 XML 配置文件，CLI 不提供交互式生成器或参数校验，容易因格式错误导致请求失败。

Q: 如果我在应用程序中直接调用 REST API 但忽略了 `Authorization: OSS4-HMAC-SHA256` 签名，会发生什么？
A: 所有请求将返回 403 Forbidden 错误，因为 OSS 强制要求使用该签名机制进行身份验证。

Q: 能否通过 ossutil 直接设置 `PriorityCount=5` 而不写 XML？
A: 不能。即使使用 CLI，也必须提供完整的 XML 请求体，其中包含 `PriorityCount` 和 `DefaultPriorityLevel` 等字段，CLI 仅封装 HTTP 调用而不简化负载构造。

Q: REST API 是否支持在 `cn-shenzhen` 区域管理 QoS？
A: 不支持。根据事实卡，REST API 仅在 `cn-hangzhou`、`cn-shanghai`、`cn-beijing` 可用，其他区域调用会失败。

## 相关 Skill (Related Detail Skills)

- `skills/oss/api/oss-resource/SKILL.md` — 通过 REST API 管理QoS
- `skills/oss/api/oss-resource/SKILL.md` — 通过 ossutil CLI 管理QoS