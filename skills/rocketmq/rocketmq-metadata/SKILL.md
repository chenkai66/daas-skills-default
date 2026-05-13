---
name: rocketmq-metadata
description: |
  本技能涵盖 RocketMQ 消息元数据管理的核心 API，包括获取消息 ID、获取消息标签（Tag）和设置消息标签等功能。这些元数据用于消息的唯一标识、分类、过滤与追踪，是构建可靠消息系统的关键组成部分。
  开发者可通过标准 SDK 方法直接操作消息对象，无需调用远程 HTTP API。所有功能均为同步本地方法调用，适用于生产者和消费者端的消息处理逻辑。
  Trigger: API, SDK, 代码, code, 编程, programming, 调用, 接口, message ID, msgID, tag, 消息ID, 消息标签, message metadata, 消息属性, 消息头, 消息标识, 消息分类, 消息过滤, tag filter, 消息追踪, 消息溯源, 消息元信息
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [配置消息元数据与自定义属性](../../intent/rocketmq-configure-attributes/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# RocketMQ 消息元数据管理 (Message Metadata Management)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 获取消息 ID (Get Message ID) | 同步 | 获取 RocketMQ 消息的唯一标识符。|
| 获取消息标签 (Get Message Tag) | 同步 | 获取消息的标签（Tag），用于消息过滤和分类。|
| 设置消息标签 (Set Message Tag) | 同步 | 为消息设置标签，便于消费者进行过滤。|

## API 调用模式

### 认证方式
RocketMQ 消息元数据管理功能通过 **本地 SDK 方法调用** 实现，**无需网络认证**。  
- 所有操作均在客户端内存中完成，不涉及远程 API 调用
- 因此无需设置 `Authorization` 头或环境变量（如 `ALIBABA_CLOUD_ACCESS_KEY_ID`）
- 前提是已正确初始化 RocketMQ 客户端（Producer/Consumer）并配置了有效的阿里云访问凭证（用于连接 RocketMQ 实例本身）

> 注意：虽然元数据操作本身无认证，但创建 Producer 或 Consumer 时仍需通过阿里云 AccessKey 进行实例连接认证。

### 服务端点 (Endpoint)
本技能所涉及的元数据操作 **不调用任何 HTTP 端点**，属于本地对象方法调用。  
- 消息对象（`Message`）和发送结果（`SendResult`）均为 SDK 内存对象
- 实际消息发送/消费时才会连接 RocketMQ 实例，其端点格式为：`http://<instance-id>.<region>.mq-internal.aliyuncs.com:8080`（内网）或公网地址
- 常见区域：cn-hangzhou, cn-shanghai, cn-beijing

### 同步调用模式
所有元数据操作均为 **同步本地方法调用**，执行流程如下：
1. 创建或接收一个 `Message` 对象（生产者）或从 `SendResult` 获取消息 ID（生产者）
2. 直接调用对象的方法（如 `message.getTag()`、`sendResult.getMessageId()`）
3. 方法立即返回结果，无异步回调、流式响应或轮询逻辑

## 参数参考

### 设置消息标签 (Set Message Tag)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| tag | String | 是 | 消息标签，用于消费者端的消息过滤。只能包含字母、数字、下划线、短横线和点号，长度不超过 255 字符。|

> 其他函数（获取消息 ID、获取消息标签）无输入参数，直接调用即可。

## 代码示例

### 发送带标签的消息并获取消息 ID - Java - cn-hangzhou

```java
import org.apache.rocketmq.client.producer.DefaultMQProducer;
import org.apache.rocketmq.client.producer.SendResult;
import org.apache.rocketmq.common.message.Message;

public class SendMessageWithTag {
    public static void main(String[] args) throws Exception {
        // 初始化 Producer（需配置 AccessKey 和实例信息）
        DefaultMQProducer producer = new DefaultMQProducer("YOUR_GROUP_NAME");
        producer.setNamesrvAddr("YOUR_NAMESRV_ADDR"); // 如：rmq-cn-hangzhou.aliyuncs.com:8080
        producer.start();

        // 创建消息并设置标签
        Message msg = new Message("YOUR_TOPIC", "YOUR_TAG", "Hello RocketMQ".getBytes());
        
        // 发送消息
        SendResult sendResult = producer.send(msg);
        
        // 获取消息 ID 和标签
        String msgId = sendResult.getMessageId();
        String tag = msg.getTag();
        
        System.out.println("Message ID: " + msgId);
        System.out.println("Message Tag: " + tag);
        
        producer.shutdown();
    }
}
```

### 在消费者中读取消息标签 - Java - cn-shanghai

```java
import org.apache.rocketmq.client.consumer.DefaultMQPushConsumer;
import org.apache.rocketmq.client.consumer.listener.ConsumeConcurrentlyContext;
import org.apache.rocketmq.client.consumer.listener.ConsumeConcurrentlyStatus;
import org.apache.rocketmq.client.consumer.listener.MessageListenerConcurrently;
import org.apache.rocketmq.common.message.MessageExt;

public class ConsumeWithTag {
    public static void main(String[] args) throws Exception {
        DefaultMQPushConsumer consumer = new DefaultMQPushConsumer("YOUR_GROUP_NAME");
        consumer.setNamesrvAddr("YOUR_NAMESRV_ADDR");
        consumer.subscribe("YOUR_TOPIC", "YOUR_TAG"); // 可在此处订阅特定标签
        
        consumer.registerMessageListener(new MessageListenerConcurrently() {
            @Override
            public ConsumeConcurrentlyStatus consumeMessage(
                java.util.List<MessageExt> msgs,
                ConsumeConcurrentlyContext context) {
                for (MessageExt msg : msgs) {
                    // 获取消息标签
                    String tag = msg.getTags();
                    String msgId = msg.getMsgId();
                    System.out.println("Received message ID: " + msgId + ", Tag: " + tag);
                }
                return ConsumeConcurrentlyStatus.CONSUME_SUCCESS;
            }
        });
        
        consumer.start();
        System.out.println("Consumer started.");
    }
}
```

### 使用 Python SDK 设置和获取消息标签 - Python - cn-beijing

```python
from rocketmq.client import Producer, Message

# 初始化 Producer
producer = Producer('YOUR_GROUP_NAME')
producer.set_namesrv_addr('YOUR_NAMESRV_ADDR')  # e.g., rmq-cn-beijing.aliyuncs.com:8080
producer.start()

# 创建消息并设置标签
msg = Message('YOUR_TOPIC')
msg.set_tags('ORDER_PAID')  # 设置标签
msg.set_body('Order payment confirmed')

# 发送消息
send_result = producer.send_sync(msg)

# 获取消息 ID（来自发送结果）
msg_id = send_result.msg_id
print(f"Sent message with ID: {msg_id}")

# 获取标签（从原消息对象）
tag = msg.get_tags()
print(f"Message tag: {tag}")

producer.shutdown()
```

### 通过 curl 模拟？——不适用说明

```text
RocketMQ 消息元数据管理（如 getMessageId、getTag、setTag）是 SDK 本地方法，
不提供独立的 HTTP API，因此无法通过 curl 直接调用。
所有操作必须通过官方 SDK（Java/Python/C++ 等）在应用程序中完成。
```

## 常见问题

Q: 为什么我无法通过 REST API 直接获取消息的 ID 或标签？
A: RocketMQ 的消息元数据（ID、Tag 等）是 SDK 层面的对象属性，仅在消息发送/消费过程中由客户端 SDK 管理。阿里云 RocketMQ 不提供独立的元数据查询 HTTP 接口，必须通过 Producer/Consumer SDK 在代码中访问。

Q: 消息 ID 是全局唯一的吗？
A: 是的。RocketMQ 为每条成功发送的消息生成全局唯一的 Message ID（也称 MsgID），可用于消息轨迹查询、幂等处理和问题排查。

Q: 标签（Tag）可以包含中文或特殊字符吗？
A: 不可以。Tag 只能包含字母、数字、下划线（_）、短横线（-）和点号（.），且长度不能超过 255 个字符。建议使用英文或数字组合以确保兼容性。

Q: 在消费者端如何根据标签过滤消息？
A: 在订阅时指定 Tag 表达式，例如 `consumer.subscribe("TOPIC", "TAGA || TAGB")`。只有匹配的 Tag 的消息才会被推送给该消费者。注意：Tag 过滤是在 Broker 端完成的，可有效减少网络传输。

Q: 设置 Tag 后还能修改吗？
A: 可以，但在消息发送前修改才有效。一旦消息通过 `producer.send()` 发出，其 Tag 就不可更改。建议在构造消息对象后、发送前确定最终 Tag。