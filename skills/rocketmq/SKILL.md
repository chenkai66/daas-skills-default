---
name: rocketmq
description: |
  RocketMQ 是一款分布式消息中间件，支持高吞吐、低延迟、高可靠的消息投递与处理。本技能集覆盖以下能力领域：
  - 服务管理：检查 RocketMQ 服务实例的运行状态（启动/关闭）。
  - 消息投递：发送普通、事务、定时、顺序等各类消息。
  - 消息队列管理：创建和管理生产者与消费者实例。
  - 消息处理：实现消费逻辑、获取元数据、执行事务。
  - 消息元数据管理：设置和获取消息 ID、Tag 等属性。
  - 消息代理交互：操作消息主题、Broker 主机信息。
  - 消息顺序控制：通过分片键保证消息有序。
  - 用户属性管理：管理自定义用户属性。
  - 软件开发基础：使用 SDK 中的枚举等通用功能。
  - 消息订阅：配置消费者对主题的订阅关系。
  Trigger: RocketMQ, rocketmq, 消息队列, message queue, API, SDK, 代码, code, 编程, programming, 调用, 接口, 控制台, console, 操作, 管理, 服务状态, 发送消息, 生产者, 消费者, 消息消费, 消息订阅, 顺序消息, 事务消息, 定时消息, 消息标签, 消息ID, 分片键, 用户属性, 枚举, isStarted, send, producer, consumer, consume, subscribe, tag, msgID, sharding key, enum
---

# RocketMQ Skill

## 我想做什么 (Common User Intents)

- **发送具有投递保障的消息 (Send messages with delivery guarantees (ordered, transactional, etc.))** — 发送顺序、事务或定时消息以满足业务一致性要求 → `skills/rocketmq/intent/rocketmq-send-guarantees/SKILL.md` (2 alternative paths)
- **消费并处理消息 (Consume and process incoming messages)** — 实现消息接收、处理逻辑及错误重试机制 → `skills/rocketmq/intent/rocketmq-consume-logic/SKILL.md` (3 alternative paths)
- **配置消息元数据与自定义属性 (Configure message metadata and custom attributes)** — 设置或读取消息的 Tag、Key、自定义属性等 → `skills/rocketmq/intent/rocketmq-configure-attributes/SKILL.md` (3 alternative paths)

## 平台概述

| 能力领域 | 类型 | 子 Skill | 说明 |
|----------|------|----------|------|
| 服务管理 (Service Management) | api | rocketmq-service | 管理 RocketMQ 服务实例的生命周期状态，包括检查服务是否已启动或关闭。 |
| 消息投递 (Message Delivery) | api | rocketmq-message | 发送、配置和管理 RocketMQ 消息的投递行为，包括普通消息、事务消息、定时消息等。 |
| 消息队列管理 (Message Queue Management) | api | rocketmq-queue | 管理 RocketMQ 的生产者和消费者实例，包括创建、启动、关闭以及订阅操作。 |
| 消息处理 (Message Processing) | api | rocketmq-processing | 处理接收到的 RocketMQ 消息，包括消费逻辑、获取消息元数据和事务执行。 |
| 消息元数据管理 (Message Metadata Management) | api | rocketmq-metadata | 获取和设置 RocketMQ 消息的元数据，如消息 ID、标签等。 |
| 消息代理交互 (Message Broker Interaction) | api | rocketmq-broker | 与 RocketMQ 消息代理（Broker）交互，获取或设置消息的主题、生成主机等信息。 |
| 消息顺序控制 (Message Ordering Control) | api | rocketmq-ordering | 控制 RocketMQ 消息的顺序投递和消费，通过分片键确保消息有序。 |
| 用户属性管理 (User Property Management) | api | rocketmq-user | 管理 RocketMQ 消息或客户端中的自定义用户属性。 |
| 软件开发基础 (Software Development Fundamentals) | api | rocketmq-dev | 提供 RocketMQ SDK 中通用的编程语言基础功能，如枚举操作。 |
| 消息订阅 (Message Subscription) | api | rocketmq-subscription | 管理消费者对 RocketMQ 主题的订阅关系。 |

## 意图路由指南

所有技能均为 **api** 类型，适用于代码、SDK 或 API 调用场景。根据用户关键词路由至对应领域：

- **服务管理**：服务状态、isStarted、isClosed、check status、service lifecycle、运行状态、服务启停、服务检查
- **消息投递**：send、sendAsync、sendOneway、发送消息、消息发送、投递消息、异步发送、单向发送、同步发送、消息生产、定时消息、事务消息
- **消息队列管理**：producer、consumer、start、shutdown、createProducer、createConsumer、生产者、消费者、启动实例、关闭实例、创建生产者、创建消费者
- **消息处理**：consume、execute、消息消费、消息处理、消费消息、消息回调、重试消费、reconsume、消息时间戳
- **消息元数据管理**：message ID、msgID、tag、消息ID、消息标签、消息属性、消息标识、消息分类
- **消息代理交互**：topic、broker、消息主题、主题管理、broker host、生产主机、消息来源、消息路由
- **消息顺序控制**：sharding key、顺序消息、ordered message、分片键、hash key、顺序投递、顺序消费
- **用户属性管理**：user properties、自定义属性、用户属性、custom properties、扩展属性、property map
- **软件开发基础**：enum、枚举、valueOf、values、常量、Java enum、工具方法
- **消息订阅**：subscribe、订阅、消息订阅、订阅主题、订阅消息、订阅表达式、消息监听

> 💡 **提示**：若用户表达高层目标（如“如何发送顺序消息”），优先引导至 **意图技能（intent skills）**。

## 通用信息

### SDK 安装与依赖
RocketMQ SDK 通常通过 Maven 或 Gradle 引入。示例（Java）：
```xml
<dependency>
  <groupId>org.apache.rocketmq</groupId>
  <artifactId>rocketmq-client</artifactId>
  <version>5.x.x</version>
</dependency>
```

### API 基础配置
- **NameServer 地址**：需在客户端配置 `namesrvAddr`（如 `127.0.0.1:9876`）
- **认证**：部分部署环境需 AccessKey/SecretKey，通过 `AclClientRPCHook` 配置
- **环境变量**：建议将 NameServer 地址、Topic 名称等参数外置为环境变量或配置文件

### 初始化流程（通用模式）
1. 创建 Producer/Consumer 实例
2. 设置 NameServer 地址
3. 启动实例（`start()`）
4. 执行业务操作（发送/消费）
5. 关闭实例（`shutdown()`）

## 常见问题

**Q1：如何选择正确的子技能？**  
A：根据操作对象判断——  
- 操作“服务是否运行” → **服务管理**  
- 涉及“发送消息” → **消息投递**  
- 创建“生产者/消费者” → **消息队列管理**  
- 处理“收到的消息内容” → **消息处理**  
- 设置“Tag/Key/自定义属性” → **消息元数据管理** 或 **用户属性管理**

**Q2：SDK 初始化失败怎么办？**  
A：常见原因包括：  
- NameServer 地址配置错误（检查网络连通性）  
- 未调用 `start()` 方法  
- Topic 未在 Broker 上创建（需提前创建或开启自动创建）

**Q3：消息发送成功但消费者收不到？**  
A：请检查：  
- 消费者是否正确订阅了相同 Topic 和 Tag  
- 消费者是否已 `start()`  
- 消息是否被过滤（Tag 不匹配）  
- 是否存在消费异常导致消息重试或死信

**Q4：如何保证消息顺序？**  
A：使用 **顺序消息** 功能：  
- 发送时指定相同的 **分片键（Sharding Key）**  
- 使用 `create_order_producer` 和 `create_ordered_consumer`  
- 消费逻辑需幂等（因可能重复投递）

**Q5：事务消息如何实现？**  
A：需实现 `TransactionListener` 接口：  
- `executeLocalTransaction`：执行本地事务  
- `checkLocalTransaction`：回查事务状态  
- 使用 `create_transaction_producer` 创建生产者