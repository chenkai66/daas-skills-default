---
name: rocketmq-broker
description: |
  本技能涵盖 RocketMQ 消息代理交互的核心 API 能力，包括获取消息所属主题（Topic）和设置消息生成主机地址等操作。
  这些功能主要用于消息生产与消费过程中的元数据管理，适用于消息追踪、路由调试和系统集成场景。
  Trigger: API, SDK, 代码, code, 编程, programming, 调用, 接口, topic, broker, 消息主题, 主题管理, message topic, broker host, 生产主机, 消息来源, broker interaction, topic routing, 消息路由, 主题订阅, 主题发布, broker metadata, 消息代理
---

# RocketMQ 消息代理交互 (Message Broker Interaction)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 获取消息主题 (Get Message Topic) | 同步 | 获取消息所属的主题（Topic）名称。 |
| 设置消息生成主机 (Set Message Production Host) | 同步 | 设置消息生成时的源主机地址。 |

## API 调用模式

### 认证方式
RocketMQ 消息代理交互 API 属于客户端 SDK 内部方法调用，**无需网络认证**。  
- 这些方法（如 `getTopic()`、`setBornHost()`）是 RocketMQ 客户端 SDK 中 `Message` 或 `SendResult` 类的本地方法，直接在应用进程中执行。
- 无需设置 `Authorization` 头或环境变量。
- 注意：虽然这些方法本身无认证，但使用 RocketMQ 服务整体仍需通过阿里云 AccessKey 进行实例连接认证（由 Producer/Consumer 初始化时处理），本技能聚焦于消息对象级别的元数据操作。

### 服务端点 (Endpoint)
本技能所涉及的方法为 **本地 SDK 方法**，不涉及 HTTP API 调用，因此无远程服务端点。  
- 所有操作在应用程序内存中完成，不向 `*.aliyuncs.com` 发起请求。
- RocketMQ 实例本身的连接端点由 `ONSFactory.createProducer()` 等初始化配置决定，格式通常为 `http://<instanceId>.mq.<region>.aliyuncs.com`，常见区域包括 `cn-hangzhou`、`cn-shanghai`、`cn-beijing`。

### 同步调用模式
所有方法均采用同步调用模式：
1. 在代码中创建或接收到 `Message` 对象（生产侧）或 `SendResult` 对象（发送结果）。
2. 直接调用对象的 `getTopic()` 或 `setBornHost(value)` 方法。
3. 方法立即返回结果或完成设置，无异步回调、流式响应或轮询逻辑。

## 参数参考

### 设置消息生成主机 (Set Message Production Host)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| value | long | 是 | 消息生成主机的 IP 地址（以 long 类型表示的 IPv4 地址）。 |

> 注：`getTopic()` 方法无输入参数，直接返回字符串类型的 Topic 名称。

## 代码示例

### 获取消息主题 - Java - cn-hangzhou

```java
import org.apache.rocketmq.common.message.Message;
import org.apache.rocketmq.client.producer.SendResult;

// 创建消息时指定 Topic
Message msg = new Message("MyTestTopic", "Hello RocketMQ".getBytes());

// 获取消息的主题
String topic = msg.getTopic();
System.out.println("Message topic: " + topic);
```

### 设置消息生成主机 - Java - cn-shanghai

```java
import org.apache.rocketmq.common.message.Message;
import java.net.InetAddress;
import java.net.UnknownHostException;

Message msg = new Message("MyTestTopic", "Test message".getBytes());

try {
    // 将主机 IP 转换为 long 类型（IPv4）
    InetAddress localHost = InetAddress.getLocalHost();
    byte[] address = local日晚间Host.getAddress();
    long ipLong = ((address[0] & 0xFFL) << 24) |
                  ((address[1] & 0xFFL) << 16) |
                  ((address[2] & 0xFFL) << 8)  |
                   (address[3] & 0xFFL);
    
    // 设置消息生成主机
    msg.setBornHost(ipLong);
} catch (UnknownHostException e) {
    e.printStackTrace();
}
```

### 从发送结果中获取 Topic - Java - cn-beijing

```java
import org.apache.rocketmq.client.producer.DefaultMQProducer;
import org.apache.rocketmq.client.producer.SendResult;
import org.apache.rocketmq.common.message.Message;

DefaultMQProducer producer = new DefaultMQProducer("ProducerGroup");
producer.setNamesrvAddr("127.0.0.1:9876");
producer.start();

Message msg = new Message("OrderTopic", "Order created".getBytes());
SendResult sendResult = producer.send(msg);

// 从发送结果中获取 Topic（部分 SDK 版本支持）
String topicFromResult = sendResult.getMessageQueue().getTopic();
System.out.println("Sent to topic: " + topicFromResult);

producer.shutdown();
```

### 使用 MessageExt 获取原始 Topic（消费侧） - Java

```java
import org.apache.rocketmq.common.message.MessageExt;

// 在 MessageListener 中
public void consumeMessage(List<MessageExt> msgs, ConsumeContext context) {
    for (MessageExt msg : msgs) {
        // 获取消息原始 Topic
        String originalTopic = msg.getTopic();
        System.out.println("Consumed from topic: " + originalTopic);
    }
}
```

## 常见问题

Q: `getTopic()` 返回的是原始 Topic 还是重试 Topic？
A: 若消息来自重试队列（如 `%RETRY%GroupName`），`getTopic()` 返回的是重试队列名称。若需原始 Topic，应使用 `msg.getProperty(MessageConst.PROPERTY_REAL_TOPIC)`。

Q: `setBornHost()` 设置的主机地址有什么作用？
A: 该字段用于记录消息最初生成的主机 IP，在消息轨迹（Message Trace）和运维排查中可帮助定位消息来源。普通业务逻辑通常无需手动设置。

Q: 这些方法是否需要连接 RocketMQ 服务端才能调用？
A: 不需要。`getTopic()` 和 `setBornHost()` 是纯本地对象操作，即使未连接任何 RocketMQ 实例也可调用，仅影响消息对象自身的属性。

Q: `bornHost` 的 long 类型如何与 IP 地址对应？
A: 它是 IPv4 地址的 32 位整数表示（大端序）。例如，IP `192.168.1.100` 对应的 long 值为 `3232235876`。可通过位运算或 `InetAddress` 工具类转换。

Q: 是否支持 IPv6 地址作为 bornHost？
A: 当前 RocketMQ 客户端 SDK 的 `setBornHost(long)` 方法仅支持 IPv4。IPv6 地址需使用其他机制处理，通常不在 bornHost 字段中存储。