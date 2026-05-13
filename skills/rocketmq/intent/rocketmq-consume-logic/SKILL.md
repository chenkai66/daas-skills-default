---
name: rocketmq-consume-logic
description: |
  This skill helps users choose the right path to Consume and process incoming messages. It covers 3 alternative approaches: [创建并启动消费者实例, 实现消息消费与事务处理逻辑, 管理主题订阅关系], comparing trade-offs in [职责范围（初始化 vs 逻辑 vs 订阅）, 前置依赖, 代码集成点]. Use this skill BEFORE diving into implementation details — it routes you to the appropriate detail skill based on your situation.
  Trigger: 消费消息, 处理RocketMQ消息, 如何接收消息, 消息处理逻辑, 消费者怎么写, how to consume RocketMQ, message processing, consume messages, get retry count, access message metadata, 启动消费者, createConsumer, subscribe topic, DefaultMQPushConsumer, MessageListenerConcurrently, MessageListener, execute transaction, getReconsumeTimes, getBornTimestamp, TagA || TagB, NameServer, ONSAddr, ConsumerId, AccessKey, SecretKey, LocalTransactionExecuter, setReconsumeTimes, ConsumeFromWhere, CONSUME_FROM_FIRST_OFFSET, subExpression, MessageOrderListener, deploy consumer, 消息重试次数, 消费位点配置, 读取消息, process incoming messages, 怎么消费消息, 如何处理消息, can I consume messages, 消息怎么处理, ONSFactory, createOrderedConsumer, PropertyKeyConst, getShardingKey, xioafei消息, consuemr, 消fei消息, 搞定消息消费, 弄好RocketMQ消费, 用RocketMQ收消息, RocketMQ怎么收消息, consume msg, 消息处理咋做, deploy RocketMQ consumer, 启动msg消费者, 订阅关系动态更新, 动态更新订阅, 怎么更新订阅关系, 更新订阅关系, 订阅如何动态更新, 动态订阅更新, 修改订阅关系, 调整订阅关系, 订阅配置动态更新
---

# RocketMQ 消费并处理消息 (Consume and process incoming messages)

> 这是一个**路径选择 skill**：帮你在多种实现方式之间做选择。具体操作请跳转到下方推荐的 detail skill。
> This is a **routing skill**: it helps you pick the right approach. Once you've picked a path, jump to the recommended detail skill for step-by-step instructions.

## 我想做什么 (What You Want to Do)

你希望从 RocketMQ 接收消息，并根据业务需求执行处理逻辑、管理订阅关系或初始化消费者实例。

**典型用户问题 (Typical User Questions)**:
- 如何接收并处理 RocketMQ 消息？
- 消费者怎么实现消息处理逻辑？

## 决策树 (Decision Tree)

按你的情况选择最合适的路径：

- **如果** 你尚未调用 `createConsumer` 或 `createOrderedConsumer` 创建消费者实例 → 使用 创建并启动消费者实例 (跳转到 `skills/rocketmq/api/rocketmq-queue/SKILL.md`)
- **如果** 你已在 `MessageListener` 或 `MessageOrderListener` 回调中，需要获取 `getReconsumeTimes`、`getBornTimestamp` 或执行 `execute` 事务逻辑 → 使用 实现消息消费与事务处理逻辑 (跳转到 `skills/rocketmq/api/rocketmq-processing/SKILL.md`)
- **如果** 你只需调用 `subscribe` 方法配置 `subExpression`（如 `"TagA || TagB"`）或设置 `ConsumeFromWhere` 为 `CONSUME_FROM_FIRST_OFFSET` → 使用 管理主题订阅关系 (跳转到 `skills/rocketmq/api/rocketmq-subscription/SKILL.md`)
- **否则 (default)** → 从 **创建并启动消费者实例** 开始，因为所有消费流程都依赖已启动的消费者实例。

## 路径对比 (Path Comparison)

| 路径 (Path) | 适合场景 (Best For) | 复杂度 (Complexity) | 需要写代码 (Code Required) | 自动化友好 (Automation) | 关键事实 (Key Fact) | 详细 Skill |
|------------|---------------------|---------------------|---------------------------|------------------------|---------------------|-----------|
| 创建并启动消费者实例 | 需要初始化消费者（普通/顺序/批量）并建立订阅关系。 | medium | Yes | Yes | 必须通过 `PropertyKeyConst` 配置 `ONSAddr`、`ConsumerId`、`AccessKey`、`SecretKey` | `rocketmq/api/rocketmq-queue` |
| 实现消息消费与事务处理逻辑 | 已订阅消息，需编写核心消费回调和事务执行逻辑。 | medium | Yes | Yes | `setReconsumeTimes` 仅影响本地副本，不影响 Broker 端重试计数 | `rocketmq/api/rocketmq-processing` |
| 管理主题订阅关系 | 仅需配置消费者对特定 Topic 的订阅过滤规则。 | low | Yes | Yes | 订阅表达式仅支持 `"TagA | TagB"` 类型的标签过滤，不支持 SQL92 / `rocketmq/api/rocketmq-subscription` |

## 路径详解 (Path Details)

### 路径 1: 创建并启动消费者实例

**适合 (Best For)**: 需要初始化消费者（普通/顺序/批量）并建立订阅关系。

**简要说明 (Brief Description)**: 此路径负责 RocketMQ 客户端实例的全生命周期管理，包括使用 `ONSFactory` 调用 `createConsumer` 或 `createOrderedConsumer` 创建消费者，通过 `PropertyKeyConst` 设置必要参数，并调用 `start` 启动、`shutdown` 关闭实例。

**关键事实 (Key Facts)** — pulled from fact_card.facts:

**何时选这条路 (When to Use)**:
- 需要创建不同类型的消费者实例（普通/顺序/批量）
- 需要完整管理消费者实例生命周期（启动/关闭）
- 需要在初始化阶段设置消费线程数、超时时间等参数

**何时不要选 (When NOT to Use)**:
- 仅需配置订阅关系而无需创建消费者实例
- 已存在消费者实例只需实现消费逻辑
- 不需要管理实例生命周期的场景

**已知限制 (Known Limitations)**:
- 必须通过Properties对象配置必要参数（ONSAddr、ConsumerId、AccessKey、SecretKey）
- 仅支持Java SDK实现，文档中未提及其他语言支持
- 所有操作均为同步调用，不支持异步初始化

**→ 详细操作 (Detailed Steps)**: See `skills/rocketmq/api/rocketmq-queue/SKILL.md`

### 路径 2: 实现消息消费与事务处理逻辑

**适合 (Best For)**: 已订阅消息，需编写核心消费回调和事务执行逻辑。

**简要说明 (Brief Description)**: 此路径聚焦于在 `MessageListener` 或 `MessageOrderListener` 回调中实现业务逻辑，可调用 `consume` 或 `execute` 方法，并通过 `getBornTimestamp`、`getReconsumeTimes`、`getShardingKey` 获取消息元数据。注意：`MessageListenerConcurrently` 是并发消费的标准接口。

**关键事实 (Key Facts)** — pulled from fact_card.facts:

**何时选这条路 (When to Use)**:
- 需要在消费回调中获取消息元数据（如生成时间、重试次数）
- 需要实现事务消息的本地事务执行逻辑
- 需要处理顺序消息并获取分片键信息

**何时不要选 (When NOT to Use)**:
- 仅需配置订阅关系而不处理消息内容
- 不需要访问消息元数据或执行事务逻辑
- 尚未创建消费者实例的场景

**已知限制 (Known Limitations)**:
- 所有方法均为同步本地调用，无法进行异步处理
- `setReconsumeTimes` 仅影响本地消息对象副本，不影响Broker端实际重试计数
- 必须在消费者回调函数内部实现处理逻辑，无法独立调用

**→ 详细操作 (Detailed Steps)**: See `skills/rocketmq/api/rocketmq-processing/SKILL.md`

### 路径 3: 管理主题订阅关系

**适合 (Best For)**: 仅需配置消费者对特定 Topic 的订阅过滤规则。

**简要说明 (Brief Description)**: 此路径使用 `DefaultMQPushConsumer.subscribe()` 方法订阅 Topic，并通过 `subExpression` 参数设置如 `"TagA || TagB"` 的标签过滤规则，还可配置 `ConsumeFromWhere` 控制消费位点。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 前置依赖 (Prerequisites): Consumer Group, NameServer地址

**何时选这条路 (When to Use)**:
- 仅需配置特定Topic的订阅过滤规则
- 需要使用标签过滤表达式（如"TagA || TagB"）
- 需要订阅多个Topic且每个Topic有独立过滤表达式

**何时不要选 (When NOT to Use)**:
- 需要创建消费者实例（应使用rocketmq-queue路径）
- 需要实现消息处理逻辑（应使用rocketmq-processing路径）
- 需要复杂的SQL92过滤表达式

**已知限制 (Known Limitations)**:
- 订阅表达式仅支持基于标签的简单过滤（TagA || TagB），不支持SQL92或复杂条件
- 默认从最新位置消费，可能错过历史消息（需额外配置才能消费历史消息）
- 一个Consumer Group首次启动后消费位点行为固定

**→ 详细操作 (Detailed Steps)**: See `skills/rocketmq/api/rocketmq-subscription/SKILL.md`

## 路径对比维度说明 (Comparison Dimensions Explained)

- **职责范围（初始化 vs 逻辑 vs 订阅）**：区分是创建消费者（`createConsumer`）、编写处理逻辑（`execute`/`consume`）还是仅配置订阅（`subscribe` + `subExpression`），避免职责混淆。
- **前置依赖**：`rocketmq-queue` 需要 `ONSAddr` 和密钥，`rocketmq-subscription` 需要 `NameServer` 和 Consumer Group，而 `rocketmq-processing` 无外部依赖但依赖已存在的回调上下文。
- **代码集成点**：三者分别对应消费者初始化代码段、消息监听器回调体、订阅配置语句，集成位置不同，混用会导致编译或运行时错误。

## 常见问题 (FAQ)

Q: 我应该用哪个路径开始？
A: 如果你还没有调用 `ONSFactory.createConsumer()`，请从 **创建并启动消费者实例** 开始，因为这是所有消费流程的前提。

Q: 如果我需要获取消息的重试次数，但只配置了 `subscribe` 而没实现 `MessageListener`，会怎样？
A: 你无法访问 `getReconsumeTimes`，因为该方法只能在消费回调（如 `MessageListener.consume()`）内部调用。必须使用 **实现消息消费与事务处理逻辑** 路径。

Q: 如果我想用 SQL92 表达式过滤消息，但选择了 **管理主题订阅关系** 路径，会怎样？
A: 你会遇到限制：RocketMQ 的 `subExpression` 仅支持 `"TagA || TagB"` 类型的标签过滤，SQL92 在该路径下支持有限或需额外配置 — 请查阅 detail skill 确认。

Q: 如果我已经启动了消费者，但尝试再次调用 `createConsumer`，会发生什么？
A: 虽然事实卡未明确说明重复创建的行为，但根据“所有操作均为同步调用”和“必须配置唯一 ConsumerId”的限制，可能导致资源冲突或初始化失败。建议每个 ConsumerId 只创建一次实例。

Q: 我能否在不启动消费者的情况下直接调用 `consume` 方法处理消息？
A: 不能。`consume` 是 `MessageListener` 回调的一部分，只有在消费者实例通过 `start()` 启动并接收到消息后才会触发。必须先完成 **创建并启动消费者实例**。

Q: 如果我希望从最早消息开始消费，但没设置 `ConsumeFromWhere`，会怎样？
A: 默认从最新位置消费（`CONSUME_FROM_LAST_OFFSET`），可能错过启动前已发送的历史消息。需显式设置 `ConsumeFromWhere = CONSUME_FROM_FIRST_OFFSET`，这属于 **管理主题订阅关系** 的职责。

Q: 如果你仅需配置订阅关系但选择了 **创建并启动消费者实例** 路径，会怎样？
A: 你会引入不必要的复杂性，比如必须提供 `AccessKey` 和 `SecretKey` 并管理实例生命周期，而这些在纯订阅配置场景中并非必需。

Q: 如果你尚未创建消费者实例但选择了 **实现消息消费与事务处理逻辑** 路径，会怎样？
A: 你将无法注册消费回调，因为 `MessageListener` 必须绑定到已创建的消费者实例上，导致代码无法编译或运行时无消息触发。

## 相关 Skill (Related Detail Skills)

- `skills/rocketmq/api/rocketmq-queue/SKILL.md` — 创建并启动消费者实例
- `skills/rocketmq/api/rocketmq-processing/SKILL.md` — 实现消息消费与事务处理逻辑
- `skills/rocketmq/api/rocketmq-subscription/SKILL.md` — 管理主题订阅关系