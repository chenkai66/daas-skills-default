---
name: rocketmq-service
description: |
  本技能涵盖 RocketMQ 服务管理（Service Management）相关 API 的使用，主要用于检查 RocketMQ 客户端实例（如生产者、消费者）的运行状态。
  开发者可通过 isStarted() 和 isClosed() 方法判断服务是否已启动或已关闭，适用于生产者（Producer）、顺序生产者（OrderProducer）、事务生产者（TransactionProducer）、消费者（Consumer）、顺序消费者（OrderConsumer）、批量消费者（BatchConsumer）等实例。
  这些方法均为同步调用，返回布尔值，无需网络请求或外部认证，直接在本地客户端实例上调用。
  Trigger: API, SDK, 代码, code, 编程, programming, 调用, 接口, 服务状态, isStarted, isClosed, check status, service lifecycle, status check, instance status, 运行状态, 服务启停, 服务控制, 状态查询, 服务监控, 服务健康, 服务可用性, 服务检查, 服务管理 API
---

# RocketMQ 服务管理 (Service Management)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 检查服务状态 (Check Service Status) | 同步 | 检查 RocketMQ 服务实例是否已启动或已关闭。|

## API 调用模式

### 认证方式
RocketMQ 服务管理 API 中的 `isStarted()` 和 `isClosed()` 方法属于本地客户端实例方法，**无需任何外部认证**。这些方法直接在已创建的 Producer 或 Consumer 实例上调用，不涉及网络请求或云服务鉴权。

### 服务端点 (Endpoint)
`isStarted()` 和 `isClosed()` 是 **本地 SDK 方法**，不通过 HTTP/HTTPS 调用远程服务端点，因此无服务端点（Endpoint）。它们仅反映当前客户端实例的内部生命周期状态。

### 同步调用模式
- 这些方法为同步调用，立即返回布尔值（`true` / `false`）
- 调用流程：
  1. 创建 RocketMQ 客户端实例（如 `DefaultMQProducer`）
  2. 调用 `start()` 方法启动实例
  3. 随时调用 `isStarted()` 检查是否已启动，或调用 `isClosed()` 检查是否已关闭
- 无异步、流式或 WebSocket 模式，所有调用均为本地同步执行

## 参数参考

### 检查服务状态 (Check Service Status)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| （无参数） | - | - | `isStarted()` 和 `isClosed()` 均为无参方法 |

## 代码示例

### 检查生产者是否已启动 - Java - all

```java
public boolean isStarted() {
    // Implementation to check if the service is started
    return true; // Example return value
}
```

### 使用 DefaultMQProducer 检查状态 - Java - all

```java
import org.apache.rocketmq.client.producer.DefaultMQProducer;

public class ProducerStatusExample {
    public static void main(String[] args) throws Exception {
        DefaultMQProducer producer = new DefaultMQProducer("example_group");
        producer.setNamesrvAddr("localhost:9876");
        
        System.out.println("Before start: isStarted=" + producer.isStarted());
        
        producer.start();
        System.out.println("After start: isStarted=" + producer.isStarted());
        
        producer.shutdown();
        System.out.println("After shutdown: isClosed=" + producer.isClosed());
    }
}
```

### 检查消费者状态 - Java - all

```java
import org.apache.rocketmq.client.consumer.DefaultMQPushConsumer;

public class ConsumerStatusExample {
    public static void main(String[] args) throws Exception {
        DefaultMQPushConsumer consumer = new DefaultMQPushConsumer("example_group");
        consumer.setNamesrvAddr("localhost:9876");
        consumer.subscribe("TopicTest", "*");
        
        System.out.println("Initial: isStarted=" + consumer.isStarted() + ", isClosed=" + consumer.isClosed());
        
        consumer.start();
        System.out.println("After start: isStarted=" + consumer.isStarted());
        
        consumer.shutdown();
        System.out.println("After shutdown: isClosed=" + consumer.isClosed());
    }
}
```

### 顺序生产者状态检查 - Java - all

```java
import org.apache.rocketmq.client.producer.DefaultMQProducer;

public class OrderProducerStatusCheck {
    public static void main(String[] args) throws Exception {
        DefaultMQProducer orderProducer = new DefaultMQProducer("order_producer_group");
        orderProducer.setNamesrvAddr("localhost:9876");
        
        if (!orderProducer.isStarted()) {
            orderProducer.start();
        }
        
        // Perform message sending...
        
        if (orderProducer.isStarted()) {
            orderProducer.shutdown();
        }
    }
}
```

## 常见问题

Q: isStarted() 和 isClosed() 是否需要连接 RocketMQ 服务端？
A: 不需要。这两个方法仅检查本地客户端实例的内部状态，不依赖网络连接或服务端响应。

Q: 调用 isStarted() 返回 false 是否表示服务异常？
A: 不一定。返回 false 仅表示实例尚未调用 `start()` 方法或已被 `shutdown()`。这是正常生命周期状态，不代表错误。

Q: 是否所有 RocketMQ 客户端实例都支持 isStarted() 和 isClosed()？
A: 是的。包括 DefaultMQProducer、TransactionMQProducer、DefaultMQPushConsumer、DefaultMQPullConsumer 等主流客户端类均继承自公共基类，提供这两个方法。

Q: 这些方法是否线程安全？
A: RocketMQ 客户端实例本身不是完全线程安全的，但 `isStarted()` 和 `isClosed()` 仅读取 volatile 状态字段，可在多线程环境中安全调用以检查状态。

Q: 能否在未初始化的实例上调用这些方法？
A: 可以。未调用 `start()` 的实例 `isStarted()` 返回 false，`isClosed()` 返回 false；调用 `shutdown()` 后 `isClosed()` 返回 true。这些方法不会抛出异常。