---
name: rocketmq-ordering
description: |
  本技能涵盖 RocketMQ 中消息顺序控制的核心功能，主要用于通过设置分片键（Sharding Key）来确保具有相同键值的消息被投递到同一消息队列并按发送顺序被消费。适用于需要严格消息顺序的业务场景，如订单状态变更、账户流水处理等。
  开发者可通过 SDK 调用 setShardingKey 方法实现顺序消息的分组与排序。
  Trigger: API, SDK, 代码, code, 编程, programming, 调用, 接口, sharding key, 顺序消息, ordered message, message ordering, 顺序投递, 顺序消费, 分片键, hash key, 消息分组, 顺序保证, 消息序列, 顺序控制, 消息排序, 顺序一致性
---

# RocketMQ 消息顺序控制 (Message Ordering Control)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 设置分片键 (Set Sharding Key) | 同步 | 为顺序消息设置分片键，确保相同键的消息被顺序处理。 |

## API 调用模式

### 认证方式
RocketMQ 消息顺序控制功能通过阿里云 SDK 实现，无需单独的 API 调用认证。实际消息发送时的认证由 RocketMQ 客户端在连接实例时完成，通常使用阿里云 AccessKey 进行身份验证。

- 在初始化 Producer 或 Consumer 时，通过 `SessionCredentials` 或类似机制传入 `AccessKeyId` 和 `AccessKeySecret`
- 推荐将凭证存储在环境变量中：`ALIBABA_CLOUD_ACCESS_KEY_ID` 和 `ALIBABA_CLOUD_ACCESS_KEY_SECRET`
- 注意：顺序消息本身不涉及独立的 HTTP API 调用，因此无 `Authorization` 请求头

### 服务端点 (Endpoint)
RocketMQ 客户端通过 TCP 协议连接到部署在阿里云上的 RocketMQ 实例，端点格式为：
- 实例接入点（可在 RocketMQ 控制台获取）：`<instance-id>.mq.<region>.aliyuncs.com:8080`
- 常见区域包括：`cn-hangzhou`、`cn-shanghai`、`cn-beijing`

### 同步调用模式
顺序消息的“同步”体现在消息发送行为本身是同步阻塞的（等待 Broker 确认），而顺序控制通过 `setShardingKey` 方法在客户端本地完成：

1. 创建 `Message` 对象
2. 调用 `message.setShardingKey("your_order_id")` 设置分片键
3. 使用 `Producer.send(message)` 发送消息（同步等待响应）
4. 具有相同 `shardingKey` 的消息会被路由到同一个 MessageQueue，从而保证 FIFO 顺序

该过程完全在客户端 SDK 内部处理，无异步任务或轮询逻辑。

## 参数参考

### 设置分片键 (Set Sharding Key)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| value | String | 是 | 用于计算不同分区的值，在顺序消息中作为分片键，确保相同键的消息进入同一队列并顺序投递。 |

## 代码示例

### 发送顺序消息 - Java - cn-hangzhou

```java
import org.apache.rocketmq.client.producer.DefaultMQProducer;
import org.apache.rocketmq.common.message.Message;

public class OrderedMessageExample {
    public static void main(String[] args) throws Exception {
        DefaultMQProducer producer = new DefaultMQProducer("ordered_producer_group");
        producer.setNamesrvAddr("your-namesrv-address"); // 替换为实际接入点
        producer.start();

        String orderId = "ORDER_123";
        Message msg = new Message("OrderedTopic", "TagA", "Hello RocketMQ".getBytes());
        // 设置分片键，确保同一订单的消息顺序投递
        msg.setShardingKey(orderId);

        try {
            producer.send(msg);
            System.out.println("消息发送成功，分片键: " + orderId);
        } catch (Exception e) {
            e.printStackTrace();
        }

        producer.shutdown();
    }
}
```

### 使用分片键实现订单状态顺序更新 - Python - cn-shanghai

```python
from rocketmq.client import Producer, Message

def send_ordered_message():
    producer = Producer('ordered_producer_group')
    producer.set_namesrv_addr('your-namesrv-address')  # 替换为实际接入点
    producer.start()

    order_id = "ORDER_456"
    msg = Message('OrderedTopic')
    msg.set_keys('key1')
    msg.set_tags('TagA')
    msg.set_body('Order status updated to SHIPPED')
    # 设置分片键为订单ID，保证该订单所有状态变更按序处理
    msg.set_sharding_key(order_id)

    try:
        ret = producer.send_sync(msg)
        print(f"消息发送成功，msgId: {ret.msg_id}, 分片键: {order_id}")
    except Exception as e:
        print(f"发送失败: {e}")

    producer.shutdown()
```

### 批量发送同一分片键的多条顺序消息 - Java - cn-beijing

```java
import org.apache.rocketmq.client.producer.DefaultMQProducer;
import org.apache.rocketmq.common.message.Message;

public class BatchOrderedMessage {
    public static void main(String[] args) throws Exception {
        DefaultMQProducer producer = new DefaultMQProducer("batch_ordered_group");
        producer.setNamesrvAddr("your-namesrv-address");
        producer.start();

        String userId = "USER_789";
        for (int i = 0; i < 5; i++) {
            Message msg = new Message("UserActionTopic", "ACTION", 
                ("User action " + i).getBytes());
            // 所有用户行为使用相同分片键，确保动作顺序
            msg.setShardingKey(userId);
            producer.send(msg);
        }

        producer.shutdown();
    }
}
```

### 顺序消息消费者示例（配合分片键） - Java - cn-hangzhou

```java
import org.apache.rocketmq.client.consumer.DefaultMQPushConsumer;
import org.apache.rocketmq.client.consumer.listener.ConsumeOrderlyContext;
import org.apache.rocketmq.client.consumer.listener.ConsumeOrderlyStatus;
import org.apache.rocketmq.client.consumer.listener.MessageListenerOrderly;
import org.apache.rocketmq.common.message.MessageExt;

import java.util.List;

public class OrderedConsumer {
    public static void main(String[] args) throws Exception {
        DefaultMQPushConsumer consumer = new DefaultMQPushConsumer("ordered_consumer_group");
        consumer.setNamesrvAddr("your-namesrv-address");
        consumer.subscribe("OrderedTopic", "*");
        
        // 使用顺序消费监听器
        consumer.registerMessageListener(new MessageListenerOrderly() {
            @Override
            public ConsumeOrderlyStatus consumeMessage(List<MessageExt> msgs, 
                    ConsumeOrderlyContext context) {
                for (MessageExt msg : msgs) {
                    String shardingKey = msg.getShardingKey(); // 获取分片键
                    System.out.printf("收到顺序消息，分片键: %s, 内容: %s%n", 
                        shardingKey, new String(msg.getBody()));
                }
                return ConsumeOrderlyStatus.SUCCESS;
            }
        });

        consumer.start();
        System.out.println("顺序消费者已启动");
    }
}
```

## 常见问题

Q: 分片键（Sharding Key）和普通消息的 Tag 或 Key 有什么区别？
A: 分片键专门用于顺序消息的队列路由，相同分片键的消息会被强制分配到同一个 MessageQueue，从而保证 FIFO 顺序；而 Tag 用于消息过滤，Key 用于消息追踪，二者不影响消息的物理路由顺序。

Q: 如果不设置分片键，RocketMQ 能保证消息顺序吗？
A: 不能。普通消息（无分片键）会轮询发送到多个队列，即使单个队列内有序，全局也无法保证顺序。只有设置了相同的分片键，才能确保该组消息在单一队列中顺序投递和消费。

Q: 分片键的值可以是任意字符串吗？长度有限制吗？
A: 分片键应为非空字符串，建议使用业务唯一标识（如订单ID、用户ID）。虽然 RocketMQ 未严格限制长度，但过长的键可能影响哈希计算性能，建议控制在合理长度（如 64 字符以内）。

Q: 顺序消息是否会影响吞吐量？
A: 是的。由于相同分片键的消息只能串行处理（单队列、单消费者线程），高并发下可能成为瓶颈。建议合理设计分片键粒度——既保证业务顺序性，又避免过度集中（例如按订单ID而非用户ID分片）。

Q: 消费者必须使用顺序消费模式（MessageListenerOrderly）吗？
A: 是的。即使生产者设置了分片键，若消费者使用并发监听器（MessageListenerConcurrently），仍可能乱序处理。必须使用 `MessageListenerOrderly` 并返回 `ConsumeOrderlyStatus.SUCCESS` 才能维持顺序语义。