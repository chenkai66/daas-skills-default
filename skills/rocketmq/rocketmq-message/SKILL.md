---
name: rocketmq-message
description: |
  本技能涵盖 RocketMQ 消息投递（Message Delivery）相关的核心 API 使用，包括普通消息、异步消息、顺序消息、事务消息的发送，以及消息对象的创建与属性设置（如投递时间、业务标识、消息 ID 等）。同时包含消费者取消订阅主题的操作。适用于使用 Alibaba Cloud RocketMQ SDK 进行消息生产与消费的开发者。
  Trigger: API, SDK, 代码, code, 编程, programming, 调用, 接口, send, sendAsync, sendOneway, 发送消息, 消息发送, 投递消息, message delivery, publish message, message API, 异步发送, 单向发送, 同步发送, 消息生产, 消息发布, 消息推送, 消息传输, 消息队列发送
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是以下路径选择 skill 的一种实现路径。如果你不确定该用哪条路径，先查看对应的 routing skill：

> - [配置消息元数据与自定义属性](../../intent/rocketmq-configure-attributes/SKILL.md)
> - [发送具有投递保障的消息](../../intent/rocketmq-send-guarantees/SKILL.md)


# RocketMQ 消息投递 (Message Delivery)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 发送普通消息 (Send Message) | 同步 | 发送普通 RocketMQ 消息。 |
| 异步发送消息 (Send Message Async) | 同步 | 以异步方式发送 RocketMQ 消息。 |
| 发送顺序消息 (Send Ordered Message) | 同步 | 发送保证顺序的 RocketMQ 消息。 |
| 发送事务消息 (Send Transactional Message) | 同步 | 发送支持分布式事务的 RocketMQ 消息。 |
| 创建消息对象 (Create Message) | 同步 | 构造 RocketMQ 消息对象，设置其内容和属性。 |
| 设置消息投递时间 (Set Message Delivery Time) | 同步 | 为定时/延时消息设置开始投递的时间。 |
| 设置消息生成时间 (Set Message Production Time) | 同步 | 设置消息的生成时间戳。 |
| 设置业务标识 (Set Business Tag) | 同步 | 为消息设置业务相关的唯一标识（Key）。 |
| 设置消息 ID (Set Message ID) | 同步 | 手动设置消息的唯一标识符。 |
| 获取定时消息开始时间 (Get Scheduled Message Start Time) | 同步 | 获取定时消息的计划投递开始时间。 |
| 取消订阅主题 (Unsubscribe Topic) | 同步 | 取消消费者对指定主题的订阅。 |

## API 调用模式

### 认证方式
RocketMQ SDK 的 API 调用依赖于实例级别的访问凭证（AccessKey ID 和 AccessKey Secret），通过 SDK 初始化时传入。推荐使用环境变量管理凭证：

- 在初始化 Producer 或 Consumer 时，通过 `SessionCredentials` 或类似机制传入 `accessKey` 和 `secretKey`
- 推荐将凭证存储在环境变量中：`ALIBABA_CLOUD_ACCESS_KEY_ID` 和 `ALIBABA_CLOUD_ACCESS_KEY_SECRET`
- 注意：RocketMQ SDK 不使用 Bearer Token 或 API Key 方式认证，而是基于阿里云 RAM 的 AccessKey 体系

### 服务端点 (Endpoint)
RocketMQ 实例的接入点（Endpoint）在控制台创建实例后分配，格式通常为：
```text
http://{instanceId}.{region}.rmq.aliyuncs.com:{port}
```
或公网接入点：
```text
http://{instanceId}.rmq.{region}.aliyuncs.com:{port}
```
常见区域包括：`cn-hangzhou`、`cn-shanghai`、`cn-beijing`。具体 Endpoint 需在 [RocketMQ 控制台](https://mq.console.aliyun.com/) 的“实例详情”中获取。

### 同步调用模式
所有消息发送和设置操作均采用同步调用模式：
1. 创建 `Message` 对象并设置必要属性（topic、body 等）
2. 根据消息类型选择对应的 Producer（普通、顺序、事务）
3. 调用 `send()`、`sendAsync()` 或 `sendOneway()` 方法
4. 同步方法（如 `send()`）会阻塞直到收到服务端响应（成功或异常）
5. 异步方法（`sendAsync`）通过回调函数处理结果，但方法本身立即返回
6. 单向发送（`sendOneway`）不等待任何响应，适用于日志等场景

## 参数参考

### 发送普通消息 (Send Message)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| message | Message | 是 | 要发送的消息对象 |

### 异步发送消息 (Send Message Async)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| message | Message | 是 | 要发送的消息对象 |
| sendCallback | SendCallback | 是 | 发送完成要执行的回调函数 |

### 发送顺序消息 (Send Ordered Message)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| message | Message | 是 | The ordered message object to be sent |
| shardingKey | String | 是 | The sharding key used to select the specific message queue for ordered messages |

### 发送事务消息 (Send Transactional Message)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| message | Message | 是 | The transactional message to be sent |
| executer | LocalTransactionExecuter | 是 | The local transaction executor, see LocalTransactionExecuter class documentation for details |
| arg | Object | 否 | Custom application parameter passed to the local transaction executor |

### 创建消息对象 (Create Message)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| topic | String | 是 | 消息主题，最长不超过255个字符；由a-z, A-Z, 0-9，以及中划线 |
| tag | String | 否 | 消息标签，请使用合法标识符，尽量简短且见名知意。 |
| key | String | 否 | 业务标识。 |
| body | byte | 是 | 消息体，消息体长度默认不超过4M，具体请参阅集群部署文档描述。 |

### 设置消息投递时间 (Set Message Delivery Time)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| value | long | 是 | The absolute time for message delivery. |

### 设置消息生成时间 (Set Message Production Time)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| value | long | 是 | 消息生产时间。 |

### 设置业务标识 (Set Business Tag)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| key | String | 是 | Business identifier |

### 设置消息 ID (Set Message ID)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| msgid | String | 是 | 消息ID |

### 取消订阅主题 (Unsubscribe Topic)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| topic | String | 是 | 消息主题 |

## 代码示例

### 发送普通消息 - Java - cn-hangzhou

```java
import org.apache.rocketmq.client.producer.DefaultMQProducer;
import org.apache.rocketmq.common.message.Message;
import org.apache.rocketmq.client.producer.SendResult;

public class SendMessageExample {
    public static void main(String[] args) throws Exception {
        DefaultMQProducer producer = new DefaultMQProducer("ProducerGroup");
        producer.setNamesrvAddr("your-namesrv-address:9876");
        producer.start();

        Message msg = new Message("TopicTest", "TagA", "OrderID188", "Hello RocketMQ".getBytes());
        SendResult sendResult = producer.send(msg);
        System.out.printf("%s%n", sendResult);

        producer.shutdown();
    }
}
```

### 异步发送消息 - Java - cn-shanghai

```java
import org.apache.rocketmq.client.producer.DefaultMQProducer;
import org.apache.rocketmq.client.producer.SendCallback;
import org.apache.rocketmq.client.producer.SendResult;
import org.apache.rocketmq.common.message.Message;

public class AsyncSendMessageExample {
    public static void main(String[] args) throws Exception {
        DefaultMQProducer producer = new DefaultMQProducer("AsyncProducerGroup");
        producer.setNamesrvAddr("your-namesrv-address:9876");
        producer.start();

        Message msg = new Message("TopicTest", "TagA", "AsyncOrderID", "Hello Async RocketMQ".getBytes());
        producer.send(msg, new SendCallback() {
            @Override
            public void onSuccess(SendResult sendResult) {
                System.out.printf("Success: %s%n", sendResult.getMsgId());
            }

            @Override
            public void onException(Throwable e) {
                System.err.printf("Failed: %s%n", e.getMessage());
            }
        });

        // Wait for callback to complete
        Thread.sleep(3000);
        producer.shutdown();
    }
}
```

### 发送顺序消息 - Java - cn-beijing

```java
import org.apache.rocketmq.client.producer.DefaultMQProducer;
import org.apache.rocketmq.client.producer.SendResult;
import org.apache.rocketmq.common.message.Message;

public class OrderedMessageExample {
    public static void main(String[] args) throws Exception {
        DefaultMQProducer producer = new DefaultMQProducer("OrderedProducerGroup");
        producer.setNamesrvAddr("your-namesrv-address:9876");
        producer.start();

        String[] tags = new String[]{"TagA", "TagB", "TagC"};
        for (int i = 0; i < 10; i++) {
            Message msg = new Message("TopicTest", tags[i % tags.length], "KEY" + i,
                ("Hello RocketMQ " + i).getBytes());
            // Use order ID as sharding key to ensure ordering
            SendResult sendResult = producer.send(msg, "ORDERID_100");
            System.out.printf("%s%n", sendResult);
        }

        producer.shutdown();
    }
}
```

### 发送事务消息 - Java - cn-hangzhou

```java
import org.apache.rocketmq.client.producer.LocalTransactionState;
import org.apache.rocketmq.client.producer.TransactionListener;
import org.apache.rocketmq.client.producer.TransactionMQProducer;
import org.apache.rocketmq.common.message.Message;
import org.apache.rocketmq.common.message.MessageExt;

public class TransactionMessageExample {
    public static void main(String[] args) throws Exception {
        TransactionListener transactionListener = new TransactionListenerImpl();
        TransactionMQProducer producer = new TransactionMQProducer("TransactionProducerGroup");
        producer.setNamesrvAddr("your-namesrv-address:9876");
        producer.setTransactionListener(transactionListener);
        producer.start();

        Message msg = new Message("TopicTest", "TagA", "TransactionID", "Hello Transaction".getBytes());
        producer.sendMessageInTransaction(msg, null);

        Thread.sleep(3000);
        producer.shutdown();
    }

    static class TransactionListenerImpl implements TransactionListener {
        @Override
        public LocalTransactionState executeLocalTransaction(Message msg, Object arg) {
            // Execute local transaction logic here
            System.out.println("Executing local transaction");
            return LocalTransactionState.COMMIT_MESSAGE;
        }

        @Override
        public LocalTransactionState checkLocalTransaction(MessageExt msg) {
            // Check local transaction status
            return LocalTransactionState.COMMIT_MESSAGE;
        }
    }
}
```

### 创建定时消息 - Java - cn-shanghai

```java
import org.apache.rocketmq.client.producer.DefaultMQProducer;
import org.apache.rocketmq.client.producer.SendResult;
import org.apache.rocketmq.common.message.Message;

public class ScheduledMessageExample {
    public static void main(String[] args) throws Exception {
        DefaultMQProducer producer = new DefaultMQProducer("ScheduledProducerGroup");
        producer.setNamesrvAddr("your-namesrv-address:9876");
        producer.start();

        Message msg = new Message("TopicTest", "TagA", "ScheduledID", "Hello Scheduled Message".getBytes());
        // Set delivery time to 10 seconds later
        long deliverTime = System.currentTimeMillis() + 10000;
        msg.setStartDeliverTime(deliverTime);

        SendResult sendResult = producer.send(msg);
        System.out.printf("Message sent at %d, scheduled for %d%n", 
            System.currentTimeMillis(), deliverTime);

        producer.shutdown();
    }
}
```

### 取消订阅主题 - Java - cn-beijing

```java
import org.apache.rocketmq.client.consumer.DefaultMQPushConsumer;
import org.apache.rocketmq.client.consumer.listener.ConsumeConcurrentlyContext;
import org.apache.rocketmq.client.consumer.listener.ConsumeConcurrentlyStatus;
import org.apache.rocketmq.client.consumer.listener.MessageListenerConcurrently;
import org.apache.rocketmq.common.message.MessageExt;

public class UnsubscribeTopicExample {
    public static void main(String[] args) throws Exception {
        DefaultMQPushConsumer consumer = new DefaultMQPushConsumer("ConsumerGroup");
        consumer.setNamesrvAddr("your-namesrv-address:9876");
        consumer.subscribe("TopicToSubscribe", "*");
        consumer.registerMessageListener(new MessageListenerConcurrently() {
            @Override
            public ConsumeConcurrentlyStatus consumeMessage(java.util.List<MessageExt> msgs,
                    ConsumeConcurrentlyContext context) {
                System.out.printf("%s Receive New Messages: %s %n", 
                    Thread.currentThread().getName(), msgs);
                return ConsumeConcurrentlyStatus.CONSUME_SUCCESS;
            }
        });
        consumer.start();

        // After some time, unsubscribe from the topic
        Thread.sleep(5000);
        consumer.unsubscribe("TopicToSubscribe");
        System.out.println("Unsubscribed from TopicToSubscribe");

        // Keep running for a while
        Thread.sleep(5000);
        consumer.shutdown();
    }
}
```

## 常见问题

Q: RocketMQ 消息发送有哪几种模式？如何选择？
A: RocketMQ 提供三种发送模式：同步发送（send）、异步发送（sendAsync）和单向发送（sendOneway）。同步发送适用于需要明确知道发送结果的场景；异步发送适用于高吞吐量且能容忍少量失败的场景；单向发送适用于日志收集等完全不需要响应的场景。

Q: 如何实现定时/延时消息？
A: 通过 `Message.setStartDeliverTime(long)` 方法设置绝对时间戳（毫秒）。注意：RocketMQ 开源版仅支持固定的几个延时等级（1s, 5s, 10s...），而阿里云 RocketMQ 商业版支持任意时间的定时消息。

Q: 事务消息的本地事务执行失败怎么办？
A: 在 `executeLocalTransaction` 方法中，根据本地事务执行结果返回 `LocalTransactionState.COMMIT_MESSAGE`（提交）、`LocalTransactionState.ROLLBACK_MESSAGE`（回滚）或 `LocalTransactionState.UNKNOW`（未知，后续由 Broker 回查）。务必确保本地事务逻辑幂等。

Q: 消息的 Key（业务标识）有什么作用？
A: Key 用于在 RocketMQ 控制台快速查询和追踪特定业务消息。建议使用订单号、用户ID等具有业务意义的唯一标识。注意：同一个 Topic 下 Key 不要求全局唯一，但建议保持唯一性以便追踪。

Q: 如何正确关闭 Producer 和 Consumer？
A: 必须在应用退出前调用 `producer.shutdown()` 或 `consumer.shutdown()`，否则可能导致资源泄漏或消息丢失。建议在 finally 块或 JVM Shutdown Hook 中执行关闭操作。