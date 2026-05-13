---
name: rocketmq-subscription
description: |
  本技能涵盖 RocketMQ 消息订阅（Message Subscription）相关 API 的使用，包括如何通过 SDK 订阅指定主题的消息、设置消息过滤表达式以及注册消息监听器。适用于开发者在 Java 或其他语言中实现消息消费者逻辑。
  Trigger: API,SDK,代码,code,编程,programming,调用,接口,subscribe,订阅,消息订阅,topic subscription,订阅主题,订阅消息,消息过滤,订阅管理,消费者订阅,订阅关系,消息接收配置,订阅表达式,消息监听,订阅 API
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [消费并处理消息](../../intent/rocketmq-consume-logic/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# RocketMQ 消息订阅 (Message Subscription)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| subscribe_message | 同步 | 订阅指定主题的消息，以便接收和处理。 |

## API 调用模式

### 认证方式
RocketMQ 消息订阅通常通过阿里云 AccessKey 进行身份验证，但在客户端 SDK 中一般由运行时环境自动处理（如 ECS 实例 RAM 角色或本地配置的 credentials）。  
- 推荐使用 `ALIBABA_CLOUD_ACCESS_KEY_ID` 和 `ALIBABA_CLOUD_ACCESS_KEY_SECRET` 环境变量配置凭证  
- 在初始化 Consumer 客户端时，SDK 会自动读取这些凭证用于与 RocketMQ 服务建立安全连接  

> 注意：消息订阅本身是客户端行为，不涉及 HTTP API 调用，因此无需手动设置 Authorization 头。

### 服务端点 (Endpoint)
RocketMQ 客户端通过 NameServer 地址连接服务，而非直接调用 HTTP 端点。  
- 配置方式：在 Consumer 初始化时指定 NameServer 地址（如 `127.0.0.1:9876` 或公网/内网地址）  
- 公网接入点格式：`<instance_id>.mq.<region>.public.aliyuncs.com:8080`（仅部分实例支持）  
- 常见地域：cn-hangzhou, cn-shanghai, cn-beijing  

> 实际开发中，建议使用 VPC 内网地址以获得更低延迟和更高安全性。

### 同步订阅模式
RocketMQ 的消息订阅采用**同步初始化 + 异步回调**模式：
1. 创建并配置 `DefaultMQPushConsumer` 实例
2. 设置 Consumer Group、NameServer 地址、AccessKey 等必要参数
3. 调用 `subscribe(topic, subExpression)` 方法注册订阅关系
4. 注册 `MessageListener` 回调处理器
5. 调用 `start()` 启动消费者
6. SDK 内部自动拉取消息并通过回调线程异步分发给 `MessageListener`

此过程为同步 API 调用（方法立即返回），但消息接收是事件驱动的异步行为。

## 参数参考

### subscribe_message

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| topic | String | 是 | 消息主题 |
| subExpression | String | 是 | 订阅过滤表达式字符串，MQ 服务器依据此表达式进行过滤，只支持或 ( / ) 运算 |
| listener | MessageListener | 是 | 消息回调监听器 |

## 代码示例

### 订阅消息 - Java - cn-hangzhou

```java
import org.apache.rocketmq.client.consumer.DefaultMQPushConsumer;
import org.apache.rocketmq.client.consumer.listener.ConsumeConcurrentlyContext;
import org.apache.rocketmq.client.consumer.listener.ConsumeConcurrentlyStatus;
import org.apache.rocketmq.client.consumer.listener.MessageListenerConcurrently;
import org.apache.rocketmq.common.message.MessageExt;

public class SubscribeMessageExample {
    public static void main(String[] args) throws Exception {
        // 初始化消费者实例
        DefaultMQPushConsumer consumer = new DefaultMQPushConsumer("YOUR_CONSUMER_GROUP");
        
        // 设置 NameServer 地址（替换为实际地址）
        consumer.setNamesrvAddr("127.0.0.1:9876");
        
        // 设置 AccessKey（若在阿里云环境可省略，自动获取）
        // consumer.setAccessKey("yourAccessKeyId");
        // consumer.setSecretKey("yourAccessKeySecret");
        
        // 订阅主题和过滤表达式
        consumer.subscribe("YOUR_TOPIC", "*");
        
        // 注册消息监听器
        consumer.registerMessageListener(new MessageListenerConcurrently() {
            @Override
            public ConsumeConcurrentlyStatus consumeMessage(
                List<MessageExt> msgs,
                ConsumeConcurrentlyContext context
            ) {
                for (MessageExt msg : msgs) {
                    System.out.printf("Received message: %s%n", new String(msg.getBody()));
                }
                return ConsumeConcurrentlyStatus.CONSUME_SUCCESS;
            }
        });
        
        // 启动消费者
        consumer.start();
        System.out.println("Consumer started.");
    }
}
```

### 使用标签过滤订阅 - Java - cn-shanghai

```java
// ... 初始化 consumer 同上 ...

// 订阅特定标签的消息（例如 "TagA || TagB"）
consumer.subscribe("OrderTopic", "TagA || TagB");

consumer.registerMessageListener((msgs, context) -> {
    msgs.forEach(msg -> {
        System.out.println("Tag: " + msg.getTags() + ", Body: " + new String(msg.getBody()));
    });
    return ConsumeConcurrentlyStatus.CONSUME_SUCCESS;
});

consumer.start();
```

### Python SDK 示例（使用 rocketmq-client-python） - Python - cn-beijing

```python
from rocketmq.client import PushConsumer, ConsumeStatus

def callback(msg):
    print(f"Received message: {msg.body.decode('utf-8')}")
    return ConsumeStatus.CONSUME_SUCCESS

consumer = PushConsumer(group_id='YOUR_CONSUMER_GROUP')
consumer.set_name_server_address(['127.0.0.1:9876'])
# consumer.set_session_credentials('yourAccessKeyId', 'yourAccessKeySecret', '')

consumer.subscribe('YOUR_TOPIC', callback)
consumer.start()

try:
    input("Press Enter to stop...\n")
except KeyboardInterrupt:
    pass

consumer.shutdown()
```

### 订阅所有消息（无过滤） - Java - 全局

```java
// 使用 "*" 表示订阅该主题下所有消息
consumer.subscribe("BroadcastTopic", "*");
```

## 常见问题

Q: 订阅表达式支持哪些语法？
A: RocketMQ 仅支持基于标签（Tag）的简单过滤，表达式只能包含标签名称和逻辑或运算符（||），例如 "TagA || TagB || TagC"。不支持 SQL92 或复杂条件。

Q: 为什么订阅后收不到消息？
A: 请检查：1) Producer 是否已成功发送消息到对应 Topic；2) Consumer Group 是否首次启动（默认从最新位置消费，可能错过历史消息）；3) 网络是否能连通 NameServer 和 Broker；4) AccessKey 权限是否正确。

Q: 如何消费历史消息？
A: 在 Consumer 启动前调用 `consumer.setConsumeFromWhere(ConsumeFromWhere.CONSUME_FROM_FIRST_OFFSET)` 可从最早消息开始消费。注意：仅对新创建的 Consumer Group 生效。

Q: 一个 Consumer 能否订阅多个 Topic？
A: 可以。多次调用 `subscribe(topic, expression)` 即可订阅多个主题，每个主题可配独立的过滤表达式。

Q: 消息监听器中的异常如何处理？
A: 若监听器抛出异常或返回 `CONSUME_FAIL`，RocketMQ 会自动重试（默认最多 16 次）。建议在监听器内捕获异常并记录日志，避免因单条消息失败导致整个消费进程阻塞。