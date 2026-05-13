---
name: rocketmq-processing
description: |
  本技能涵盖 RocketMQ 消息处理（Message Processing）相关的核心 API 使用，包括消息消费、事务执行、消息元数据获取（如生成时间、重试次数、分片键）等关键操作。适用于开发者在实现消息监听器、事务消息回调、消息重试控制及顺序消息处理等场景。所有接口均为同步调用模式，基于 RocketMQ SDK 提供的本地方法，无需远程 HTTP 调用。
  Trigger: API,SDK,代码,code,编程,programming,调用,接口,consume,execute,消息消费,消息处理,消费消息,process message,message handler,消息回调,消费逻辑,消息元数据,reconsume,重试消费,消息时间戳,分片键,sharding key,消息处理 API
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [消费并处理消息](../../intent/rocketmq-consume-logic/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# RocketMQ 消息处理 (Message Processing)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 消费消息 (Consume Messages) | 同步 | 实现消息消费逻辑，处理从队列接收到的消息。 |
| 执行事务 (Execute Transaction) | 同步 | 在事务消息场景中执行本地事务逻辑。 |
| 获取消息生成时间 (Get Message Production Time) | 同步 | 获取消息在生产者端生成的时间戳。 |
| 获取重试消费次数 (Get Reconsume Times) | 同步 | 获取消息被重新投递消费的次数。 |
| 获取分片键 (Get Sharding Key) | 同步 | 获取用于消息顺序分片的键值。 |
| 设置重试消费次数 (Set Message Reconsume Times) | 同步 | 手动设置消息的重试消费次数（通常用于测试或特殊场景）。 |

## API 调用模式

### 认证方式
RocketMQ 消息处理 API 为 **本地 SDK 方法调用**，不涉及远程 HTTP 请求，因此**无需网络认证**。  
- 所有方法均通过 `Message`、`ConsumeContext` 等对象在消费者回调函数内部直接调用。
- 实际消息收发的认证由 RocketMQ 客户端初始化时完成（如 AccessKey/SecretKey），但消息处理阶段本身无独立认证步骤。

### 服务端点 (Endpoint)
本技能所涉及的 API 均为 **客户端本地方法**，无远程服务端点。  
- 消息处理逻辑运行在消费者应用进程中，通过 RocketMQ SDK 提供的回调接口触发。
- 远程通信（如拉取消息）由 SDK 内部管理，开发者仅需实现本地处理函数。

### 同步调用模式
所有消息处理操作均为**同步本地方法调用**，典型流程如下：
1. 开发者实现 `MessageListener`、`BatchMessageListener` 或 `MessageOrderListener` 接口。
2. 在 `consume()` 方法中接收 `Message` 和上下文对象（如 `ConsumeContext`）。
3. 直接调用 `message.getBornTimestamp()`、`message.getReconsumeTimes()` 等方法获取元数据。
4. 在事务场景中，实现 `LocalTransactionExecuter.execute()` 方法处理本地事务。
5. 所有方法立即返回结果，无异步等待或流式响应。

## 参数参考

### 消费消息 (Consume Messages)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| message | Message | 是 | 消息对象，包含消息体及元数据 |
| context | ConsumeContext / ConsumeOrderContext | 是 | 消费上下文，提供消费状态控制方法 |

### 执行事务 (Execute Transaction)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| message | Message | 是 | 事务消息对象 |
| arg | Object | 是 | 应用自定义参数，由发送方传入 |

### 设置重试消费次数 (Set Message Reconsume Times)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| value | int | 是 | 重试消费次数值 |

## 代码示例

### 普通消息消费 - Java

```java
import org.apache.rocketmq.client.consumer.listener.ConsumeConcurrentlyContext;
import org.apache.rocketmq.client.consumer.listener.ConsumeConcurrentlyStatus;
import org.apache.rocketmq.client.consumer.listener.MessageListenerConcurrently;
import org.apache.rocketmq.common.message.MessageExt;

import java.util.List;

public class MyMessageListener implements MessageListenerConcurrently {
    @Override
    public ConsumeConcurrentlyStatus consumeMessage(List<MessageExt> msgs, ConsumeConcurrentlyContext context) {
        for (MessageExt msg : msgs) {
            // 获取消息生成时间
            long bornTimestamp = msg.getBornTimestamp();
            // 获取重试次数
            int reconsumeTimes = msg.getReconsumeTimes();
            System.out.println("Received message: " + new String(msg.getBody()) +
                ", born at: " + bornTimestamp + ", reconsumed: " + reconsumeTimes + " times");
        }
        return ConsumeConcurrentlyStatus.CONSUME_SUCCESS;
    }
}
```

### 顺序消息消费 - Java

```java
import org.apache.rocketmq.client.consumer.listener.ConsumeOrderlyContext;
import org.apache.rocketmq.client.consumer.listener.ConsumeOrderlyStatus;
import org.apache.rocketmq.client.consumer.listener.MessageListenerOrderly;
import org.apache.rocketmq.common.message.MessageExt;

import java.util.List;

public class MyOrderlyMessageListener implements MessageListenerOrderly {
    @Override
    public ConsumeOrderlyStatus consumeMessage(List<MessageExt> msgs, ConsumeOrderlyContext context) {
        for (MessageExt msg : msgs) {
            // 获取分片键（用于顺序消息）
            String shardingKey = msg.getShardingKey();
            System.out.println("Processing ordered message with sharding key: " + shardingKey);
        }
        return ConsumeOrderlyStatus.SUCCESS;
    }
}
```

### 事务消息执行 - Java

```java
import org.apache.rocketmq.client.producer.LocalTransactionExecuter;
import org.apache.rocketmq.client.producer.LocalTransactionState;
import org.apache.rocketmq.common.message.Message;

public class MyLocalTransactionExecuter implements LocalTransactionExecuter {
    @Override
    public LocalTransactionState execute(Message msg, Object arg) {
        // 执行本地事务逻辑
        try {
            // 例如：更新数据库
            boolean success = doLocalTransaction(arg);
            if (success) {
                return LocalTransactionState.COMMIT_MESSAGE;
            } else {
                return LocalTransactionState.ROLLBACK_MESSAGE;
            }
        } catch (Exception e) {
            return LocalTransactionState.UNKNOW;
        }
    }

    private boolean doLocalTransaction(Object arg) {
        // 实际业务逻辑
        return true;
    }
}
```

### 批量消息消费 - Java

```java
import org.apache.rocketmq.client.consumer.listener.ConsumeConcurrentlyContext;
import org.apache.rocketmq.client.consumer.listener.ConsumeConcurrentlyStatus;
import org.apache.rocketmq.client.consumer.listener.MessageListenerConcurrently;
import org.apache.rocketmq.common.message.MessageExt;

import java.util.List;

public class MyBatchMessageListener implements MessageListenerConcurrently {
    @Override
    public ConsumeConcurrentlyStatus consumeMessage(List<MessageExt> msgs, ConsumeConcurrentlyContext context) {
        // 批量处理消息
        for (MessageExt msg : msgs) {
            // 可设置重试次数（仅用于测试）
            // 注意：生产环境通常不手动设置
            // msg.setReconsumeTimes(3);
            processMessage(msg);
        }
        return ConsumeConcurrentlyStatus.CONSUME_SUCCESS;
    }

    private void processMessage(MessageExt msg) {
        // 处理单条消息
    }
}
```

## 常见问题

Q: 消息处理中的 `getReconsumeTimes()` 返回值从多少开始？
A: 初始消费时返回 0；第一次重试消费时返回 1，依此类推。该值由 Broker 在消息重投时自动递增。

Q: 能否在消费逻辑中修改 `reconsumeTimes`？是否会影响 Broker 的重试机制？
A: 可以通过 `setReconsumeTimes()` 修改本地消息对象的值，但这**仅影响当前进程内的副本**，不会改变 Broker 端的实际重试计数，也不会影响后续重试行为。通常仅用于日志记录或调试。

Q: 顺序消息的分片键（Sharding Key）是如何设置的？
A: 分片键由生产者在发送顺序消息时通过 `MessageQueueSelector` 指定，消费者通过 `message.getShardingKey()` 获取。该键决定了消息被分配到哪个消息队列（MessageQueue），从而保证同一键值的消息按序消费。

Q: 事务消息的 `execute()` 方法抛出异常会怎样？
A: 若 `execute()` 方法抛出未捕获异常，RocketMQ 会将事务状态视为 `UNKNOW`，随后 Broker 会发起事务状态回查（通过 `check()` 方法），直到得到明确的 COMMIT 或 ROLLBACK 状态。

Q: 消息的 `bornTimestamp` 是什么时区？
A: `bornTimestamp` 是 UTC 时间戳（毫秒），表示消息在生产者端创建的时间。开发者可根据需要转换为本地时区显示。