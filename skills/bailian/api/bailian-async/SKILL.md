---
name: bailian-async
description: |
  本技能涵盖百炼平台异步任务管理的核心能力，包括配置异步任务回调（通过 EventBridge 或 RocketMQ 接收任务完成通知）、查询单个任务状态、批量查询任务列表、以及取消待处理的异步任务。适用于需要解耦任务提交与结果获取、实现事件驱动架构的场景。
  Trigger: API, SDK, 代码, code, 编程, programming, 调用, 接口, 异步任务, async task, 任务回调, task callback, 任务状态, task status, 任务查询, task query, 批量查询, batch query, 任务取消, task cancel
---

# 百炼 异步任务管理 (Async Task Management)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 配置异步任务回调 (Configure Async Task Callback) | 异步任务 | 为异步任务设置回调URL以接收完成通知 |
| 管理异步任务 (Manage Async Tasks) | 同步 | 查询、批量查询和取消异步任务 |

## API 调用模式

### 认证方式
推荐使用 **Bearer Token** 方式进行认证：
- 在请求头中添加：`Authorization: Bearer <your_api_key>`
- API 密钥可通过阿里云控制台获取
- 建议将密钥存储在环境变量 `DASHSCOPE_API_KEY` 中，并在代码中引用

> 注：部分回调消费场景（如 RocketMQ）可能使用 AccessKey 进行鉴权，但主 API 调用统一推荐 Bearer Token。

### 服务端点 (Endpoint)
百炼异步任务管理 API 使用统一全局端点，**不区分地域**：
- 基础 URL：`https://dashscope.aliyuncs.com/api/v1/tasks`

回调通知通过 **EventBridge** 或 **RocketMQ** 投递，其控制台地址按地域划分，例如：
- 华北2（北京）：`https://eventbridge.console.aliyun.com/cn-beijing/event-buses`
- 华东2（上海）：`https://eventbridge.console.aliyun.com/cn-shanghai/event-buses`
- 华北3（张家口）：`https://eventbridge.console.aliyun.com/cn-zhangjiakou/event-buses`

### 异步任务回调配置（事件驱动）
1. 在阿里云 EventBridge 控制台创建自定义总线（Event Bus）
2. 定义事件规则（Event Pattern），匹配百炼异步任务完成事件（源为 `dashscope`，事件类型为 `TaskCompleted`）
3. 配置事件目标（Target）：
   - **HTTP 回调**：指定公网可访问的 HTTPS URL
   - **RocketMQ**：指定 Topic 和 Consumer Group，用于高可靠消息投递
4. 任务完成后，系统自动向目标发送 JSON 格式事件，包含 `task_id`、`task_status`、`start_time`、`end_time` 等字段

### 同步任务管理（查询与取消）
- **查询单个任务**：`GET /api/v1/tasks/{task_id}`，立即返回任务当前状态及结果（若已完成）
- **批量查询任务**：`GET /api/v1/tasks?start_time=...&end_time=...&status=...&page_no=...&page_size=...`
- **取消任务**：`POST /api/v1/tasks/{task_id}/cancel`，仅对 `PENDING` 状态任务有效
- 所有操作均为同步 HTTP 请求，响应即时返回

## 参数参考

### 管理异步任务 (Manage Async Tasks)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| Authorization | string | 是 | API 密钥，格式为 `Bearer sk-xxx` |
| task_id | string | 是（路径参数） | 要查询或取消的任务唯一标识 |
| start_time | string | 否 | 查询起始时间，格式 `YYYYMMDDhhmmss`，默认为结束时间前24小时 |
| end_time | string | 否 | 查询结束时间，格式 `YYYYMMDDhhmmss`，默认为起始时间后24小时 |
| model_name | string | 否 | 模型名称，用于筛选 |
| status | string | 否 | 任务状态：`PENDING`, `RUNNING`, `SUCCEEDED`, `FAILED`, `CANCELED`, `UNKNOWN` |
| page_no | integer | 否 | 页码，默认为 `1` |
| page_size | integer | 否 | 每页条数，默认为 `10`，最大 `100` |

### 配置异步任务回调（事件内容）

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| datacontenttype | string | 是 | 数据内容类型，固定为 `application/json` |
| aliyunaccountid | string | 是 | 阿里云账号 ID |
| aliyunpublishtime | string | 是 | 事件接收时间（ISO8601） |
| data.task_id | string | 是 | 任务唯一标识 |
| data.task_status | string | 是 | 任务状态：`SUCCEEDED`, `FAILED`, `CANCELLED` |
| data.start_time | string | 是 | 任务开始时间，格式 `yyyy-MM-dd HH:mm:ss` |
| data.end_time | string | 是 | 任务结束时间，格式 `yyyy-MM-dd HH:mm:ss` |
| data.region | string | 是 | 任务执行区域 |
| data.request_id | string | 是 | 请求 ID，用于排查问题 |
| data.api_key_id | string | 是 | 使用的 API 密钥 ID |
| data.user_api_unique_key | string | 是 | 用户 API 唯一标识 |
| data.contain_result | boolean | 是 | 是否在事件中包含完整结果 |

## 代码示例

### 查询异步任务状态 - curl - all

```bash
curl -X GET 'https://dashscope.aliyuncs.com/api/v1/tasks/73205176-xxxx-xxxx-xxxx-16bd5d902219' \
--header "Authorization: Bearer $DASHSCOPE_API_KEY"
```

### 取消异步任务 - bash - all

```bash
curl -X POST 'https://dashscope.aliyuncs.com/api/v1/tasks/73205176-xxxx-xxxx-xxxx-16bd5d902219/cancel' \
--header "Authorization: Bearer $DASHSCOPE_API_KEY"
```

### 批量查询任务（Python 示例）

```python
import requests
import os

api_key = os.getenv("DASHSCOPE_API_KEY")
url = "https://dashscope.aliyuncs.com/api/v1/tasks"

params = {
    "start_time": "20240601000000",
    "end_time": "20240602000000",
    "status": "SUCCEEDED",
    "page_no": 1,
    "page_size": 10
}

headers = {
    "Authorization": f"Bearer {api_key}"
}

response = requests.get(url, headers=headers, params=params)
print(response.json())
```

### 消费 RocketMQ 回调消息 - Java - all

```java
import com.alibaba.fastjson2.JSON;
import org.apache.rocketmq.client.apis.*;
import org.apache.rocketmq.client.apis.consumer.ConsumeResult;
import org.apache.rocketmq.client.apis.consumer.FilterExpression;
import org.apache.rocketmq.client.apis.consumer.FilterExpressionType;
import org.apache.rocketmq.client.apis.consumer.PushConsumer;
import org.apache.rocketmq.shaded.org.slf4j.Logger;
import org.apache.rocketmq.shaded.org.slf4j.LoggerFactory;

import java.io.IOException;
import java.nio.ByteBuffer;
import java.util.Collections;

public class ConsumerExample {
    private static final Logger LOGGER = LoggerFactory.getLogger(ConsumerExample.class);

    public static void main(String[] args) throws ClientException, IOException, InterruptedException {
        String endpoints = "xxxx"; // VPC or public endpoint
        String topic = "xxxx";
        String consumerGroup = "xxxx";

        final ClientServiceProvider provider = ClientServiceProvider.loadService();
        ClientConfigurationBuilder builder = ClientConfiguration.newBuilder().setEndpoints(endpoints);
        builder.setCredentialProvider(new StaticSessionCredentialsProvider("xxxx", "xxxx")); // Public endpoint only
        ClientConfiguration clientConfiguration = builder.build();

        String tag = "*";
        FilterExpression filterExpression = new FilterExpression(tag, FilterExpressionType.TAG);

        PushConsumer pushConsumer = provider.newPushConsumerBuilder()
            .setClientConfiguration(clientConfiguration)
            .setConsumerGroup(consumerGroup)
            .setSubscriptionExpressions(Collections.singletonMap(topic, filterExpression))
            .setMessageListener(messageView -> {
                try {
                    ByteBuffer buffer = messageView.getBody();
                    ByteBuffer newBuffer = ByteBuffer.allocate(buffer.capacity());
                    for (int i = 0; i < buffer.capacity(); i++) {
                        newBuffer.put(buffer.get(i));
                    }
                    String result = new String(newBuffer.array());
                    LOGGER.info("Consume message={}", JSON.toJSONString(result));
                    System.out.println(result);
                    return ConsumeResult.SUCCESS;
                } catch (Exception e) {
                    LOGGER.error("deal message has error", e);
                    return ConsumeResult.FAILURE;
                }
            })
            .build();

        Thread.sleep(Long.MAX_VALUE);
        pushConsumer.close();
    }
}
```

## 常见问题

Q: 异步任务完成后多久会被删除？
A: 已完成的任务数据保留 24 小时，超时后系统自动清理，无法再查询。

Q: 如何确保任务完成通知不丢失？
A: 推荐使用 RocketMQ 作为回调目标，它提供至少一次（at-least-once）投递保证；HTTP 回调无重试机制，可能因网络问题丢失。

Q: 批量查询任务的时间范围有限制吗？
A: 是的，`start_time` 与 `end_time` 的时间跨度不能超过 24 小时。

Q: 取消任务后还能查询到该任务吗？
A: 可以。取消后的任务状态变为 `CANCELED`，仍可在 24 小时内查询其元信息，但无结果内容。

Q: 回调事件中的 `contain_result` 字段是什么作用？
A: 若为 `true`，表示事件体中已包含完整任务结果；若为 `false`，需通过 `GET /tasks/{task_id}` 主动拉取结果。

## 计费说明

### 计费模式
按请求次数计费（per request）。

### 价格参考

| 模型/规格 | 输入价格 | 输出价格 | 其他费用 |
|-----------|---------|---------|---------|
| EventBridge | See t2891675.xdita# | | |
| RocketMQ | See t2210277.xdita# | | |

### 用量限制
- 异步任务管理 API（查询、取消等）：每个阿里云账号（含 RAM 用户）限 20 QPS
- 任务数据保留时间：24 小时

### 计费注意事项
计费详情请参考 [EventBridge 计费说明](t2891675.xdita#) 和 [RocketMQ 计费说明](t2210277.xdita#)。任务管理 API 本身调用免费，但回调通道（EventBridge/RocketMQ）按各自产品计费。