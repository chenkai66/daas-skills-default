---
name: rocketmq-user
description: |
  本技能涵盖 RocketMQ 中用户属性管理（User Property Management）相关功能，主要用于在消息或客户端中获取自定义的用户属性（也称为扩展属性、元数据、自定义字段等）。这些属性以键值对形式存储，可用于传递业务上下文、追踪信息或个性化配置。开发者可通过该技能查询指定 key 对应的用户属性值。
  Trigger: API, SDK, 代码, code, 编程, programming, 调用, 接口, user properties, 自定义属性, 用户属性, custom properties, message attributes, 扩展属性, 元数据扩展, 用户字段, property map, 属性设置, 属性获取, 消息扩展, 客户端属性, 应用属性
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [配置消息元数据与自定义属性](../../intent/rocketmq-configure-attributes/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# RocketMQ 用户属性管理 (User Property Management)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 获取用户属性 (Get User Property) | 同步 | 获取消息或客户端中存储的自定义用户属性。 |

## API 调用模式

### 认证方式
RocketMQ 用户属性管理功能属于客户端本地操作，**无需网络调用或服务端认证**。该功能通过 RocketMQ 客户端 SDK（如 Java、C++、Go 等）在本地消息对象上直接调用方法实现，不涉及 HTTP 请求、API 密钥或阿里云访问凭证。

- 无 `Authorization` 头部要求
- 无需设置环境变量（如 `ALIBABA_CLOUD_ACCESS_KEY_ID`）
- 所有操作在应用进程内完成，不与 RocketMQ 服务端交互

### 服务端点 (Endpoint)
不适用（N/A）。  
用户属性的读取是客户端本地行为，不通过 HTTP/HTTPS 调用远程服务端点。消息中的用户属性在消息发送前由生产者设置，在消费者接收消息后通过本地方法读取。

### 同步调用模式
用户属性获取采用同步调用模式：
1. 生产者在构造 `Message` 对象时，通过 `putUserProperty(String key, String value)` 方法设置自定义属性
2. 消费者接收到 `Message` 对象后，调用 `getUserProperty(String key)` 方法同步获取对应属性值
3. 该方法立即返回字符串结果（若 key 不存在则返回 null），无异步回调、流式响应或轮询机制

## 参数参考

### 获取用户属性 (Get User Property)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| key | String | 是 | 自定义属性的键名，用于检索对应的属性值 |

## 代码示例

### 设置并获取用户属性 - Java - 通用

```java
import org.apache.rocketmq.client.producer.DefaultMQProducer;
import org.apache.rocketmq.common.message.Message;
import org.apache.rocketmq.client.consumer.DefaultMQPushConsumer;
import org.apache.rocketmq.client.consumer.listener.ConsumeConcurrentlyContext;
import org.apache.rocketmq.client.consumer.listener.ConsumeConcurrentlyStatus;
import org.apache.rocketmq.client.consumer.listener.MessageListenerConcurrently;
import org.apache.rocketmq.common.message.MessageExt;

// 生产者：设置用户属性
DefaultMQProducer producer = new DefaultMQProducer("ProducerGroup");
producer.setNamesrvAddr("localhost:9876");
producer.start();

Message msg = new Message("TopicTest", "TagA", "Hello RocketMQ".getBytes());
msg.putUserProperty("userId", "12345");
msg.putUserProperty("traceId", "abc-xyz-789");
producer.send(msg);
producer.shutdown();

// 消费者：获取用户属性
DefaultMQPushConsumer consumer = new DefaultMQPushConsumer("ConsumerGroup");
consumer.setNamesrvAddr("localhost:9876");
consumer.subscribe("TopicTest", "*");
consumer.registerMessageListener(new MessageListenerConcurrently() {
    @Override
    public ConsumeConcurrentlyStatus consumeMessage(List<MessageExt> msgs, ConsumeConcurrentlyContext context) {
        for (MessageExt msg : msgs) {
            String userId = msg.getUserProperty("userId");
            String traceId = msg.getUserProperty("traceId");
            System.out.println("userId: " + userId + ", traceId: " + traceId);
        }
        return ConsumeConcurrentlyStatus.CONSUME_SUCCESS;
    }
});
consumer.start();
```

### 仅获取用户属性（消费者侧） - Java - 通用

```java
import org.apache.rocketmq.common.message.MessageExt;

public class UserPropertyConsumer {
    public void processMessage(MessageExt message) {
        // 从接收到的消息中获取用户属性
        String businessType = message.getUserProperty("businessType");
        String priority = message.getUserProperty("priority");
        
        if ("ORDER".equals(businessType)) {
            System.out.println("处理订单消息，优先级：" + priority);
        }
    }
}
```

### 使用多个自定义属性 - Java - 通用

```java
import org.apache.rocketmq.common.message.Message;

Message msg = new Message("MyTopic", "MyTag", "Payload".getBytes());

// 设置多个用户属性
msg.putUserProperty("source", "mobile_app");
msg.putUserProperty("version", "2.1.0");
msg.putUserProperty("locale", "zh-CN");
msg.putUserProperty("deviceId", "D123456789");

// 这些属性将随消息一起传输，在消费端可被读取
```

### 验证属性是否存在 - Java - 通用

```java
import org.apache.rocketmq.common.message.MessageExt;

public boolean hasRequiredProperties(MessageExt msg) {
    String env = msg.getUserProperty("env");
    String requestId = msg.getUserProperty("requestId");
    
    // 检查关键属性是否已设置
    return env != null && requestId != null;
}
```

## 常见问题

Q: 用户属性和系统属性有什么区别？
A: 用户属性是由应用开发者通过 `putUserProperty` 自定义设置的键值对，用于业务逻辑；系统属性（如 `MSG_TYPE`、`BORN_TIMESTAMP`）由 RocketMQ 内部自动设置，用于协议控制和消息追踪，用户不应修改。

Q: 用户属性的 key 和 value 有什么限制？
A: key 和 value 都必须是字符串类型（String），且不能为 null。建议 key 使用字母、数字、下划线组合，避免特殊字符。value 不宜过大，以免影响网络传输性能。

Q: 用户属性在消息传输过程中会被修改吗？
A: 不会。RocketMQ 保证用户属性在生产者设置后，在整个传输和存储过程中保持不变，消费者读取到的值与生产者设置的完全一致。

Q: 是否支持批量获取所有用户属性？
A: 是的。可通过 `message.getProperties()` 方法获取包含所有用户属性和部分系统属性的完整 Map。若仅需用户属性，可结合前缀过滤（用户属性无固定前缀，但通常不含下划线开头的系统保留字段）。

Q: 用户属性是否会影响消息的路由或过滤？
A: 默认不会。但消费者可基于用户属性实现自定义过滤逻辑。此外，RocketMQ 的 SQL92 表达式过滤功能支持在订阅时按用户属性过滤（需 Broker 开启 enablePropertyFilter=true）。