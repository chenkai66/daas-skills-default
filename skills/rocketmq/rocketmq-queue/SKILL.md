---
name: rocketmq-queue
description: |
  本技能涵盖 RocketMQ 消息队列客户端实例的全生命周期管理，包括创建各类生产者（普通、顺序、事务）和消费者（普通、顺序、批量）、启动与关闭实例、设置消息主题及用户自定义属性、订阅顺序消息等核心操作。适用于使用阿里云 RocketMQ SDK 进行消息收发的开发者。
  Trigger: API, SDK, 代码, code, 编程, programming, 调用, 接口, producer, consumer, start, shutdown, createProducer, createConsumer, 生产者, 消费者, 启动实例, 关闭实例, 创建生产者, 创建消费者, 消息队列 API, 实例管理, 队列客户端, 客户端生命周期, 消息收发实例
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是以下路径选择 skill 的一种实现路径。如果你不确定该用哪条路径，先查看对应的 routing skill：

> - [消费并处理消息](../../intent/rocketmq-consume-logic/SKILL.md)
> - [发送具有投递保障的消息](../../intent/rocketmq-send-guarantees/SKILL.md)


# RocketMQ 消息队列管理 (Message Queue Management)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 创建生产者 (Create Producer) | 同步 | 创建用于发送消息的 RocketMQ 生产者实例。 |
| 创建顺序生产者 (Create Order Producer) | 同步 | 创建用于发送顺序消息的生产者实例。 |
| 创建事务生产者 (Create Transaction Producer) | 同步 | 创建用于发送事务消息的生产者实例。 |
| 创建消费者 (Create Consumer) | 同步 | 创建用于接收消息的普通消费者实例。 |
| 创建顺序消费者 (Create Ordered Consumer) | 同步 | 创建用于按顺序消费消息的消费者实例。 |
| 创建批量消费者 (Create Batch Consumer) | 同步 | 创建支持批量消费消息的消费者实例。 |
| 启动事务生产者 (Start Transaction Producer) | 同步 | 启动事务消息生产者实例。 |
| 启动消费者 (Start Consumer) | 同步 | 启动消息消费者实例以开始接收消息。 |
| 关闭生产者 (Shutdown Producer) | 同步 | 关闭并释放生产者实例资源。 |
| 关闭消费者 (Shutdown Consumer) | 同步 | 关闭并释放消费者实例资源。 |
| 设置用户属性 (Put User Properties) | 同步 | 为消息或客户端设置自定义用户属性。 |
| 设置消息主题 (Set Message Topic) | 同步 | 为消息指定要发送到的主题（Topic）。 |
| 订阅顺序消息 (Subscribe to Ordered Messages) | 同步 | 订阅特定主题的顺序消息。 |

## API 调用模式

### 认证方式
RocketMQ 客户端通过在 `Properties` 对象中配置访问凭证进行认证，无需 HTTP 请求头认证。
- 必填参数：`AccessKey` 和 `SecretKey`（来自阿里云账号）
- 环境变量建议：将 `ALIBABA_CLOUD_ACCESS_KEY_ID` 和 `ALIBABA_CLOUD_ACCESS_KEY_SECRET` 作为环境变量管理，并在代码中读取赋值给 `Properties`
- 其他必填配置项：`ONSAddr`（接入点地址）、`ProducerId` 或 `ConsumerId`

### 服务端点 (Endpoint)
RocketMQ 客户端通过 `ONSAddr` 属性指定接入点，格式为：
```text
http://{instance_id}.{region}.ons.aliyuncs.com:{port}
```
常见区域包括：
- cn-hangzhou
- cn-shanghai
- cn-beijing

### 同步调用模式
所有客户端实例管理操作（创建、启动、关闭、设置属性、订阅等）均为同步调用：
1. 构造 `Properties` 对象并设置必要参数
2. 调用 `ONSFactory` 工厂类方法（如 `createProducer`）创建实例
3. 调用实例的 `start()` 方法启动服务
4. 执行业务逻辑（发送/消费消息）
5. 调用实例的 `shutdown()` 方法释放资源

## 参数参考

### 创建生产者 / 消费者通用参数

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| ONSAddr | String | 是 | RocketMQ 实例的接入点地址 |
| ProducerId / ConsumerId | String | 是 | 在控制台创建的生产者/消费者 Group ID |
| AccessKey | String | 是 | 阿里云账号的 AccessKey ID |
| SecretKey | String | 是 | 阿里云账号的 AccessKey Secret |
| NAMESRV_ADDR | String | 否 | Name Server 地址（部分场景使用） |
| SendMsgTimeoutMillis | int | 否 | 发送消息超时时间（毫秒） |
| ConsumeThreadNums | int | 否 | 消费线程数 |
| ConsumeTimeout | int | 否 | 消费超时时间（分钟） |
| ConsumeMessageBatchMaxSize | int | 否 | 批量消费最大消息数 |

### 创建事务生产者特有参数

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| checker | LocalTransactionChecker | 是 | 本地事务状态检查器实现 |

### 设置用户属性

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| key | String | 是 | 用户自定义属性键 |
| value | String | 是 | 用户自定义属性值 |

### 设置消息主题

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| topic | String | 是 | 消息主题名称 |

### 订阅顺序消息

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| topic | String | 是 | 消息主题名称 |
| subExpression | String | 是 | 订阅过滤表达式，仅支持 ` / ` 运算符 |
| listener | MessageOrderListener | 是 | 顺序消息监听器回调接口 |

## 代码示例

### 创建并启动普通生产者 - Java - cn-hangzhou

```java
import com.aliyun.openservices.ons.api.Producer;
import com.aliyun.openservices.ons.api.PropertyKeyConst;
import com.aliyun.openservices.ons.api.ONSFactory;
import java.util.Properties;

public class ProducerExample {
    public static void main(String[] args) {
        Properties properties = new Properties();
        properties.put(PropertyKeyConst.NAMESRV_ADDR, "http://MQ_INST_XXXXXX.cn-hangzhou.mq-internal.aliyuncs.com:8080");
        properties.put(PropertyKeyConst.ProducerId, "GID_example_producer");
        properties.put(PropertyKeyConst.AccessKey, System.getenv("ALIBABA_CLOUD_ACCESS_KEY_ID"));
        properties.put(PropertyKeyConst.SecretKey, System.getenv("ALIBABA_CLOUD_ACCESS_KEY_SECRET"));

        Producer producer = ONSFactory.createProducer(properties);
        producer.start();
        
        // 发送消息逻辑...
        
        producer.shutdown();
    }
}
```

### 创建并启动顺序消费者 - Java - cn-shanghai

```java
import com.aliyun.openservices.ons.api.OrderConsumer;
import com.aliyun.openservices.ons.api.MessageOrderListener;
import com.aliyun.openservices.ons.api.ConsumeOrderContext;
import com.aliyun.openservices.ons.api.Message;
import com.aliyun.openservices.ons.api.ONSFactory;
import com.aliyun.openservices.ons.api.PropertyKeyConst;
import java.util.Properties;

public class OrderedConsumerExample {
    public static void main(String[] args) {
        Properties properties = new Properties();
        properties.put(PropertyKeyConst.NAMESRV_ADDR, "http://MQ_INST_XXXXXX.cn-shanghai.mq-internal.aliyuncs.com:8080");
        properties.put(PropertyKeyConst.ConsumerId, "GID_example_consumer");
        properties.put(PropertyKeyConst.AccessKey, System.getenv("ALIBABA_CLOUD_ACCESS_KEY_ID"));
        properties.put(PropertyKeyConst.SecretKey, System.getenv("ALIBABA_CLOUD_ACCESS_KEY_SECRET"));

        OrderConsumer consumer = ONSFactory.createOrderedConsumer(properties);
        consumer.subscribe("example_topic", "*", new MessageOrderListener() {
            @Override
            public Action consume(Message message, ConsumeOrderContext context) {
                System.out.println("Receive: " + message.getMsgID());
                return Action.CommitMessage;
            }
        });
        consumer.start();
        
        // 保持进程运行...
        
        consumer.shutdown();
    }
}
```

### 创建事务生产者 - Java - cn-beijing

```java
import com.aliyun.openservices.ons.api.TransactionProducer;
import com.aliyun.openservices.ons.api.LocalTransactionChecker;
import com.aliyun.openservices.ons.api.Message;
import com.aliyun.openservices.ons.api.SendResult;
import com.aliyun.openservices.ons.api.ONSFactory;
import com.aliyun.openservices.ons.api.PropertyKeyConst;
import java.util.Properties;

public class TransactionProducerExample {
    public static void main(String[] args) {
        Properties properties = new Properties();
        properties.put(PropertyKeyConst.NAMESRV_ADDR, "http://MQ_INST_XXXXXX.cn-beijing.mq-internal.aliyuncs.com:8080");
        properties.put(PropertyKeyConst.ProducerId, "GID_example_tx_producer");
        properties.put(PropertyKeyConst.AccessKey, System.getenv("ALIBABA_CLOUD_ACCESS_KEY_ID"));
        properties.put(PropertyKeyConst.SecretKey, System.getenv("ALIBABA_CLOUD_ACCESS_KEY_SECRET"));

        TransactionProducer producer = ONSFactory.createTransactionProducer(properties, new LocalTransactionChecker() {
            @Override
            public LocalTransactionState check(Message msg) {
                // 检查本地事务状态
                return LocalTransactionState.COMMIT_MESSAGE;
            }
        });
        producer.start();
        
        // 发送事务消息...
        
        producer.shutdown();
    }
}
```

### 设置消息主题和用户属性 - Java

```java
import com.aliyun.openservices.ons.api.Message;

public class MessageConfigExample {
    public static void main(String[] args) {
        Message msg = new Message();
        msg.setTopic("my_topic");
        msg.putUserProperties("custom_key", "custom_value");
        msg.setBody("Hello RocketMQ".getBytes());
        
        // 使用生产者发送此消息...
    }
}
```

## 常见问题

Q: 如何正确管理 RocketMQ 客户端实例的生命周期？
A: 必须严格遵循“创建 → start() → 业务操作 → shutdown()”的流程。start() 必须在发送/消费前调用，shutdown() 必须在应用退出前调用以释放连接资源。

Q: AccessKey 和 SecretKey 应该如何安全存储？
A: 强烈建议通过环境变量或密钥管理服务获取，避免硬编码在源代码中。可使用 `System.getenv("ALIBABA_CLOUD_ACCESS_KEY_ID")` 方式读取。

Q: 不同类型的消费者（普通、顺序、批量）能否共用同一个 ConsumerId？
A: 不能。ConsumerId（Group ID）必须与消费者类型匹配，且同一 Group ID 下的所有实例必须使用相同的消费模式。

Q: 订阅表达式 subExpression 支持哪些语法？
A: 仅支持简单的标签过滤，使用 `||` 表示“或”关系，例如 `"tagA || tagB"`。不支持 SQL92 表达式或其他复杂语法。

Q: 生产者或消费者启动失败的常见原因有哪些？
A: 常见原因包括：AccessKey/SecretKey 权限不足、Group ID 未在控制台创建、网络不通导致无法连接 ONSAddr、客户端版本与服务端不兼容等。