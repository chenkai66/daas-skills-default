---
name: rocketmq-send-guarantees
description: |
  This skill helps users choose the right path to send messages with delivery guarantees (ordered, transactional, etc.). It covers 2 alternative approaches: [直接使用消息 API 发送（普通/顺序/事务/定时）, 创建专用生产者实例（顺序/事务）再发送], comparing trade-offs in [初始化开销, 代码复杂度, 适用消息类型, 生命周期管理责任]. Use this skill BEFORE diving into implementation details — it routes you to the appropriate detail skill based on your situation.
  Trigger: 怎么发顺序消息, 如何发送事务消息, RocketMQ 顺序消息, RocketMQ 事务消息, 定时消息怎么发, delayed message RocketMQ, exactly once RocketMQ, 保证消息顺序投递, send ordered message, send transactional message, RocketMQ 消息投递保障, 消息按序消费, RocketMQ LocalTransactionExecuter, RocketMQ shardingKey, ONSFactory createProducer, RocketMQ start shutdown, Properties PropertyKeyConst, ONSAddr 配置, ProducerId 设置, LocalTransactionChecker 实现, publish ordered message, deliver message in order, ensure message ordering, how to send ordered messages, 怎么发送事务型消息, 如何实现 exactly once, RocketMQ 支持顺序消息吗, 可以发事务消息吗, sendAsync RocketMQ, sendOneway usage, createProducer example, LocalTransactionExecuter typo, shardingKey misspelled, ONSFactory error, 搞定了顺序消息, 搞定事务消息, 弄好 exactly once, make RocketMQ ordered work, deploy transactional messaging, 用 RocketMQ 发顺序消息, RocketMQ send 方法, tranactional message RocketMQ, orderd message RocketMQ, 定时消息 RocketMQ 怎么用, exactly-once 语义怎么实现, 消息顺序怎么保证, LocalTransationChecker, ONSFactroy createProducer, ProducerID 配置, PropertyKeyConst 示例, 发有序消息, 发送有序消息, 我想发有序, 怎么发有序, 有序消息发送, 发一个有序, 消息有序发送, 发送顺序消息, 发顺序消息
---

# RocketMQ 发送具有投递保障的消息 (Send messages with delivery guarantees (ordered, transactional, etc.))

> 这是一个**路径选择 skill**：帮你在多种实现方式之间做选择。具体操作请跳转到下方推荐的 detail skill。  
> This is a **routing skill**: it helps you pick the right approach. Once you've picked a path, jump to the recommended detail skill for step-by-step instructions.

## 我想做什么 (What You Want to Do)

你想在 RocketMQ 中发送具有特定投递保障的消息，例如顺序消息（确保同一业务键的消息按序处理）、事务消息（实现本地事务与消息发送的原子性）或定时/延时消息。

**典型用户问题 (Typical User Questions)**:
- 如何发送顺序消息？
- RocketMQ 支持事务消息吗？怎么用？

## 决策树 (Decision Tree)

按你的情况选择最合适的路径：

- **如果** 你已经有一个运行中的 `DefaultMQProducer` 或 `TransactionProducer` 实例 → 使用 直接使用消息 API 发送（普通/顺序/事务/定时） (跳转到 `skills/rocketmq/api/rocketmq-message/SKILL.md`)
- **如果** 你需要从零初始化一个事务或顺序生产者（例如首次创建 `ONSFactory.createProducer`） → 使用 创建专用生产者实例（顺序/事务）再发送 (跳转到 `skills/rocketmq/api/rocketmq-queue/SKILL.md`)
- **否则 (default)** → 如果你不确定是否已有生产者实例，优先选择 **创建专用生产者实例（顺序/事务）再发送**，因为它显式管理完整生命周期，避免因实例未初始化导致的运行时错误。

## 路径对比 (Path Comparison)

| 路径 (Path) | 适合场景 (Best For) | 复杂度 (Complexity) | 需要写代码 (Code Required) | 自动化友好 (Automation) | 关键事实 (Key Fact) | 详细 Skill |
|------------|---------------------|---------------------|---------------------------|------------------------|---------------------|-----------|
| 直接使用消息 API 发送（普通/顺序/事务/定时） | 已有生产者实例，只需构造并发送消息对象。 | medium | Yes | Yes | 必须提供 `shardingKey` 才能发送顺序消息；事务消息需实现 `LocalTransactionExecuter` | `rocketmq/api/rocketmq-message` |
| 创建专用生产者实例（顺序/事务）再发送 | 需要初始化特定类型生产者（如事务或顺序）的完整生命周期。 | high | Yes | Yes | 必须通过 `Properties` 配置 `ONSAddr`、`ProducerId` 和 AccessKey；事务生产者需提供 `LocalTransactionChecker` | `rocketmq/api/rocketmq-queue` |

## 路径详解 (Path Details)

### 路径 1: 直接使用消息 API 发送（普通/顺序/事务/定时）

**适合 (Best For)**: 已有生产者实例，只需构造并发送消息对象。

**简要说明 (Brief Description)**: 该路径通过已初始化的生产者实例调用 `send`、`sendAsync`、`sendOneway` 或事务专用方法发送 `Message` 对象，并获取 `SendResult`。顺序消息必须指定 `shardingKey` 以确保路由到同一队列，事务消息需传入 `LocalTransactionExecuter` 实现本地事务逻辑。

**关键事实 (Key Facts)** — pulled from fact_card.facts:  
（无具体计费、冷启动等数据，以下字段未明确）

**何时选这条路 (When to Use)**:
- 用户已有运行中的生产者实例，只需发送单条消息
- 需要快速发送不同类型消息（普通、顺序、事务）而无需管理实例生命周期
- 在已有代码中嵌入消息发送逻辑，避免额外的实例初始化开销

**何时不要选 (When NOT to Use)**:
- 尚未创建任何生产者实例，需从零初始化事务或顺序生产者
- 需要完整控制生产者生命周期（start/shutdown）的场景
- 应用架构要求将生产者创建与消息发送解耦

**已知限制 (Known Limitations)**:
- 必须已有已启动的生产者实例（如 DefaultMQProducer 或 TransactionProducer），不能直接创建新实例
- 事务消息发送依赖 LocalTransactionExecuter 实现本地事务逻辑，需用户自行提供执行器实现
- 顺序消息必须提供 shardingKey 参数以确保队列选择一致性

**→ 详细操作 (Detailed Steps)**: See `skills/rocketmq/api/rocketmq-message/SKILL.md`

### 路径 2: 创建专用生产者实例（顺序/事务）再发送

**适合 (Best For)**: 需要初始化特定类型生产者（如事务或顺序）的完整生命周期。

**简要说明 (Brief Description)**: 该路径使用 `ONSFactory` 工厂类通过 `createProducer` 创建专用生产者（如顺序或事务类型），并通过 `start()` 启动、`shutdown()` 关闭。所有配置（包括 `ONSAddr`、`ProducerId`、AccessKey）必须通过 `Properties` 对象传入，并使用 `PropertyKeyConst` 常量定义键名。事务生产者还需实现 `LocalTransactionChecker` 用于状态回查。

**关键事实 (Key Facts)** — pulled from fact_card.facts:  
（无具体计费、冷启动等数据，以下字段未明确）

**何时选这条路 (When to Use)**:
- 需要从零初始化专用生产者（如事务或顺序）并完全控制其生命周期
- 应用启动时需预创建多个生产者实例供后续复用
- 使用阿里云 RocketMQ SDK 的 ONSFactory 工厂模式进行标准化客户端管理

**何时不要选 (When NOT to Use)**:
- 已有可用生产者实例，仅需发送消息而不想处理实例创建逻辑
- 临时发送单条消息，不希望承担实例初始化和关闭的复杂性
- 使用非阿里云标准 SDK（如 Apache RocketMQ 原生客户端）而非 ONSFactory

**已知限制 (Known Limitations)**:
- 必须显式管理生产者生命周期：先 create，再 start，最后 shutdown，否则资源泄漏
- 事务生产者必须提供 LocalTransactionChecker 实现用于事务状态回查
- 所有配置必须通过 Properties 对象传入，不支持构造函数直接传参

**→ 详细操作 (Detailed Steps)**: See `skills/rocketmq/api/rocketmq-queue/SKILL.md`

## 路径对比维度说明 (Comparison Dimensions Explained)

- **初始化开销**：指是否需要从零创建并启动生产者实例。路径2需调用 `createProducer` + `start`，开销更高；路径1假设实例已存在，无额外开销。
- **代码复杂度**：路径2需处理 `Properties` 配置、生命周期管理（`start`/`shutdown`）及事务回查器（`LocalTransactionChecker`），复杂度更高。
- **适用消息类型**：两者均支持顺序、事务、普通消息，但路径1要求顺序消息必须传 `shardingKey`，路径2在创建时即确定生产者类型。
- **生命周期管理责任**：路径2要求开发者显式管理 `start` 和 `shutdown`，否则可能资源泄漏；路径1将此责任交给已有实例的持有者。

## 常见问题 (FAQ)

Q: 我应该用哪个路径开始？  
A: 如果你尚未创建任何生产者实例（例如应用刚启动），请选择 **创建专用生产者实例（顺序/事务）再发送**。如果你在已有服务中追加消息发送逻辑且确认生产者已启动，则选 **直接使用消息 API 发送**。

Q: 如果我需要发送顺序消息但没提供 `shardingKey`，会怎样？  
A: 如果你使用 **直接使用消息 API 发送** 路径但未设置 `shardingKey`，RocketMQ 无法保证消息顺序，可能导致乱序投递——这是该路径的硬性限制。

Q: 如果我用 **直接使用消息 API 发送** 路径但根本没有生产者实例，会怎样？  
A: 你会遇到空指针异常或运行时错误，因为 `send` 等方法必须在已调用 `start()` 的生产者实例上调用。该路径明确要求“必须已有已启动的生产者实例”。

Q: 事务消息必须同时实现 `LocalTransactionExecuter` 和 `LocalTransactionChecker` 吗？  
A: 不是。`LocalTransactionExecuter` 用于 **直接使用消息 API 发送** 路径中的本地事务执行；而 `LocalTransactionChecker` 是 **创建专用生产者实例** 路径中用于 Broker 回查事务状态的组件。两者属于不同路径，不可混用。

Q: 我能否在 **创建专用生产者实例** 路径中不调用 `shutdown()`？  
A: 可以运行，但会导致连接和线程资源泄漏，长期运行可能耗尽系统资源。该路径明确要求“必须显式管理生命周期”，`shutdown()` 是必要步骤。

Q: 两个路径支持的地域是否相同？  
A: 是的，两者均支持 `cn-hangzhou`、`cn-shanghai`、`cn-beijing` 等阿里云地域，无差异。

## 相关 Skill (Related Detail Skills)

- `skills/rocketmq/api/rocketmq-message/SKILL.md` — 直接使用消息 API 发送（普通/顺序/事务/定时）
- `skills/rocketmq/api/rocketmq-queue/SKILL.md` — 创建专用生产者实例（顺序/事务）再发送