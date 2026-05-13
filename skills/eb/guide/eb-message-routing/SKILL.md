---
name: eb-message-routing
description: |
  This guide covers console operations for EventBridge message routing, including creating message inflow and outflow tasks, cross-region and cross-instance routing, content mapping, content splitting, dynamic routing, and routing to Function Compute. It provides step-by-step instructions for configuring message bridging between ApsaraMQ for Kafka, RocketMQ, RabbitMQ, MQTT, and SMQ.
  Trigger: 控制台,console,操作,界面,管理台,页面,message routing,消息路由,ApsaraMQ,Kafka,RocketMQ,RabbitMQ,MQTT,SMQ,message inflow,message outflow,cross-region,cross-instance,content mapping,content splitting,dynamic routing,message transformation,message filtering,message forwarding,message distribution,消息流入,消息流出,跨区域,跨实例,内容映射,内容拆分,动态路由,消息转换,消息过滤,消息转发,消息分发
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [管理事件规则与动态路由](../../intent/eb-manage-routing/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# EventBridge 消息路由 (Message Routing) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 创建消息流入任务 (Create Message Inflow Task) | Console > EventBridge > Streaming Tasks > Create Message Inflow Task | ApsaraMQ source and destination instances in Running state | Creates a task to ingest messages from Kafka, MQTT, RabbitMQ, RocketMQ, or SMQ into RocketMQ |
| 创建消息流出任务 (Create Message Outflow Task) | Console > RocketMQ > Message Outflow Tasks > Create Message Outflow Task | ApsaraMQ source and destination instances in Running state | Creates a task to route messages from RocketMQ to Kafka, RabbitMQ, RocketMQ, SMQ, or Function Compute |
| 跨区域路由消息 (Route Messages Across Regions) | Console > Message Integration > Message Inflow or Message Outflow | CEN configured for cross-border messaging | Routes messages between different geographic regions |
| 跨资源和实例路由消息 (Route Messages Across Resources and Instances) | Console > Message Routing > Create Migration Task | Access to relevant messaging services | Routes messages between different resources and instances including self-managed clusters |
| 内容映射 (Content Mapping) | Console > Message Outflow > Create Message Outflow Task | Region selected, task created | Applies field mapping and transformation to message content |
| 内容拆分 (Content Splitting) | Console > RocketMQ > Message Outflow > Create Message Outflow Task | RocketMQ instance created, region selected | Splits message content into multiple parts for processing |
| 动态路由 (Dynamic Routing) | Console > Message Outflow > Create Message Outflow Task | Region selected | Dynamically determines routing targets based on message content |
| 路由消息到函数计算 (Route Messages to Function Compute) | Console > ApsaraMQ for RocketMQ > Message Routing > Create Sink Task | RocketMQ instance in service, Function Compute activated | Routes messages to Function Compute for serverless processing |

## 操作步骤

### 创建消息流入任务 (Create Message Inflow Task)

**Navigation**: Console > EventBridge > Streaming Tasks > Create Message Inflow Task

**Prerequisites**:
- An ApsaraMQ for RocketMQ instance is purchased and deployed and is in the Running state.
- A source messaging service instance (Kafka, MQTT, RabbitMQ, or SMQ) is created and running.

**Steps**:

1. Navigate to the message inflow task creation page
   - Element: **Create Message Inflow Task** (button) — top-right corner

2. Select the source messaging service type
   - Element: **Message Queue for Apache Kafka Instance** / **ApsaraMQ for MQTT instance** / **RabbitMQ Instance** / **SMQ Queue Name** (text_input or dropdown) — main content area

3. Configure source-specific parameters
   - For Kafka: Set **Group ID**, **Topic**, **Consumer Offset**
   - For RabbitMQ: Select **Vhost** and **Queue**
   - For SMQ: Enter **SMQ Queue Name** and optionally enable **Base64 Decoding**

4. Configure network settings if required
   - Element: **Network Configuration** (dropdown) — main content area
   - Notes: Select 'Basic Network' or 'Internet' based on your requirements

5. Configure batch push settings
   - Element: **Batch Push** (toggle/checkbox) — batch push configuration section
   - Element: **Messages** / **Batch Push Count** (number_input)
   - Element: **Interval (Unit: Seconds)** / **Batch Push Interval** (number_input)

6. Save the configured task
   - Element: **Save** (button) — bottom of the page
   - Notes: The task will be enabled after 30-60 seconds

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Region | dropdown | Yes | China (Beijing), Other regions | The region where the source instance resides |
| Message Queue for Apache Kafka Instance | text_input | Yes | — | The ApsaraMQ for Kafka instance producing messages |
| Topic | text_input | Yes | — | The topic on the source instance producing messages |
| Group ID | text_input | Yes | — | The consumer group name on the source instance |
| Concurrency Quota (Consumers) | number_input | Yes | — | The number of consumers on the source instance |
| Consumer Offset | dropdown | Yes | Latest Offset, Earliest Offset | The offset from which messages are consumed |
| Network Configuration | dropdown | Yes | Basic Network, Internet | The network type for message routing |
| VPC | text_input | No | — | The VPC ID of the source instance |
| vSwitch | text_input | No | — | The vSwitch ID associated with the source instance |
| Security Group | text_input | No | — | The security group of the source instance |
| Batch Push | toggle | Yes | Enable, Disable | Enables batch aggregation of multiple events |
| Messages | number_input | Yes | — | Max messages sent per function invocation (1-10000) |
| Interval (Unit: Seconds) | number_input | Yes | — | Time interval for function invocation (0-15 seconds) |
| ApsaraMQ for MQTT instance | text_input | Yes | — | The ApsaraMQ for MQTT instance producing messages |
| RabbitMQ Instance | dropdown | Yes | amqp-cn-7pp2mwbc**** | The source RabbitMQ instance |
| Vhost | dropdown | Yes | test | The Vhost in the source instance |
| Queue | dropdown | Yes | test | The queue storing messages |
| SMQ Queue Name | text_input | Yes | — | The SMQ queue name |
| Base64 Decoding | checkbox | No | Enabled, Disabled | Enables Base64 decoding for SMQ data |

### 创建消息流出任务 (Create Message Outflow Task)

**Navigation**: Console > RocketMQ > Message Outflow Tasks > Create Message Outflow Task

**Prerequisites**:
- An ApsaraMQ for RocketMQ instance is purchased and deployed and is in the Running state.
- A destination messaging service instance (Kafka, RabbitMQ, RocketMQ, SMQ, or Function Compute) is created and running.

**Steps**:

1. Navigate to the message outflow task creation page
   - Element: **Create Message Outflow Task** (link/button) — top navigation panel or top-right corner

2. Configure the task parameters
   - Element: **Task Creation** (section) — main content area

3. Set the destination service type
   - Element: **Message Queue for Apache Kafka** / **Message Queue for RabbitMQ** / **SMQ** (dropdown) — destination configuration section

4. Configure destination-specific parameters
   - For Kafka: Set **Kafka Instance**, **Topic**, **Ack Mode**
   - For RabbitMQ: Set **Vhost**, select **Target Type** (Exchange/Queue), configure **Routing Key** if needed
   - For SMQ: Enter **SMQ Queue Name**, optionally enable **Base64 Encoding**

5. Configure message transformation parameters
   - Element: **Data Extraction** (text_input) — destination configuration section
   - Element: **Key Extraction** / **Body** / **Properties** (text_input)

6. Save the configuration
   - Element: **Save** (button) — bottom of the page

7. Return to the task list and enable the task
   - Element: **Task List** (link) — top navigation panel
   - Element: **Enable** (button) — task action column
   - Notes: Enabling requires 30-60 seconds to complete

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Task Name | text_input | Yes | — | The name of the message outflow task |
| Kafka Instance | text_input | Yes | — | The destination ApsaraMQ for Kafka instance |
| Topic | text_input | Yes | — | The topic on the destination Kafka instance |
| Ack Mode | dropdown | Yes | None, Auto, Manual | Kafka acknowledgment mode |
| Data Extraction | text_input | Yes | — | JSONPath expression to extract data from events |
| Key Extraction | text_input | Yes | — | JSONPath expression to extract keys from events |
| Destination Instance | text_input | Yes | — | The destination RabbitMQ instance |
| Vhost | text_input | Yes | — | The vhost in the destination instance |
| Target Type | dropdown | Yes | Exchange, Queue | The target type for message routing |
| Exchange | text_input | No | — | The exchange for routing messages |
| Queue | text_input | No | — | The queue for receiving messages |
| Routing Key | text_input | No | — | The key for routing to exchange |
| Body | text_input | No | — | The message body extracted from the event |
| Properties | text_input | No | — | The message properties extracted from the event |
| SMQ Queue Name | text_input | Yes | — | The destination SMQ queue name |
| Enable Base64 Encoding | checkbox | No | Yes, No | Enables Base64 encoding for SMQ messages |
| Body Transformation Method | dropdown | Yes | Complete Event, Other | The method to transform events |

### 跨区域路由消息 (Route Messages Across Regions)

**Navigation**: Console > Message Integration > Message Inflow or Message Outflow

**Prerequisites**:
- ApsaraMQ for Kafka instance configured
- Cloud Enterprise Network (CEN) set up for cross-border messaging

**Steps**:

1. Navigate to the message integration section
   - Element: **Message Integration** (menu) — left-side navigation pane

2. Create a message inflow or outflow task
   - Element: **Message Inflow** (button) — message integration page
   - Notes: Alternatively, select 'Message Outflow' for outbound routing

3. Configure parameters for cross-region routing
   - Element: **Region selection dropdown** (dropdown) — parameter configuration panel
   - Notes: Select different regions for source and destination

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Source Region | dropdown | Yes | China (Hangzhou), China (Beijing), US (Silicon Valley), US (Virginia) | The region where the message originates |
| Destination Region | dropdown | Yes | China (Hangzhou), China (Beijing), US (Silicon Valley), US (Virginia) | The region where the message is routed |

### 跨资源和实例路由消息 (Route Messages Across Resources and Instances)

**Navigation**: Console > Message Routing > Create Migration Task

**Prerequisites**:
- A region must be selected
- Access to the relevant messaging services (e.g., RocketMQ, Kafka, MQTT, RabbitMQ, MNS)

**Steps**:

1. Select a region
   - Element: **Region selector** (dropdown) — Top navigation bar

2. Navigate to the message outflow page
   - Element: **Message Outflow** (menu) — Left-side navigation pane

3. Create a migration task
   - Element: **Create Task** (button) — Message Outflow page

4. Configure parameters for message routing
   - Element: **Message Inflow Resource Config** (text_input) — Message Outflow Create panel
   - Notes: Configure parameters such as Instance ID and Topic

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Instance ID | text_input | Yes | — | The ID of the instance where the message is sourced |
| Topic | text_input | Yes | — | The topic from which the message is routed |

### 内容映射 (Content Mapping)

**Navigation**: Console > Message Outflow > Create Message Outflow Task

**Prerequisites**:
- Region selected
- Message outflow task created

**Steps**:

1. Select a region
   - Element: **Region selector** (dropdown) — top navigation bar

2. Click to create a message outflow task
   - Element: **Create Task** (button) — top navigation bar

3. Configure parameters and confirm
   - Element: **Confirm** (button) — message outflow configuration panel
   - Notes: Use default values for other parameters

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Message Filtering | dropdown | Yes | Null | Specify whether to filter data in messages |
| Message Conversion | dropdown | Yes | User Custom Config | Rule to convert messages |
| Body Label | dropdown | Yes | Function | Parameter for message body |
| Cleaning Function Template | dropdown | Yes | Create Cleaning Function Template | Template for data cleansing |
| Content Mapping | dropdown | Yes | Transform Projection | Content mapping template for data cleansing |

### 内容拆分 (Content Splitting)

**Navigation**: Console > RocketMQ > Message Outflow > Create Message Outflow Task

**Prerequisites**:
- ApsaraMQ for RocketMQ instance created
- Region selected
- Message routing rules configured

**Steps**:

1. Select a region
   - Element: **Region selector** (dropdown) — Top navigation bar

2. Create a message outflow task
   - Element: **Create Message Outflow Task** (button) — Message Outflow page

3. Configure parameters and confirm
   - Element: **Confirm** (button) — Configuration panel
   - Notes: Use default values for other parameters

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Task Name | text_input | Yes | — | The task name |
| Service Type | dropdown | Yes | ApsaraMQ for RocketMQ, ApsaraMQ for RabbitMQ, SMQ, ApsaraMQ for Kafka | The service to which you want to route messages |
| Source Region | dropdown | Yes | China (Hangzhou), Other regions | The region where the source instance resides |
| Instance Version | dropdown | Yes | RocketMQ 5.x | The version of the source instance |
| Source Instance | text_input | Yes | — | The source instance |
| Topic | text_input | Yes | — | The topic on the source instance |
| Tags | text_input | No | — | The tags used to filter messages |
| Group ID | text_input | Yes | — | The group ID |
| Offset | dropdown | Yes | End of log, Other options | The offset from which messages are consumed |
| Target Version | dropdown | Yes | RocketMQ 5.x | The version of the destination instance |
| Target Instance | text_input | Yes | — | The destination instance ID |
| Target Topic | text_input | Yes | — | The topic on the destination instance |
| Message Filtering | dropdown | Yes | No filtering, Other options | Specify whether to filter data in messages |
| Message Conversion Rule | dropdown | Yes | Custom configuration, Other options | The rule to convert messages |
| Function Code | text_input | Yes | — | The code in the Function Code editor |

### 动态路由 (Dynamic Routing)

**Navigation**: Console > Message Outflow > Create Message Outflow Task

**Prerequisites**:
- A region selected in the top navigation bar

**Steps**:

1. Select a region
   - Element: **Region selector** (dropdown) — top navigation bar

2. Click to create a message outflow task
   - Element: **Create Message Outflow Task** (button) — message outflow page

3. Configure parameters and confirm
   - Element: **Confirm** (button) — message outflow configuration panel
   - Notes: Use default values for other parameters

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Message Filtering | checkbox | No | Filter data in messages | Specify whether to filter data in messages |
| Message Transfer Configuration | dropdown | Yes | Custom configuration | The rule to convert messages |
| Body Parameter | dropdown | Yes | Function Code | Parameter for message body processing |
| Cleaning Function Template | dropdown | Yes | Dynamic Routing | Template for message cleaning function |
| Dynamic Routing Template | dropdown | Yes | dynamic_routing | Specific dynamic routing template to use |

### 路由消息到函数计算 (Route Messages to Function Compute)

**Navigation**: Console > ApsaraMQ for RocketMQ > Message Routing > Create Sink Task

**Prerequisites**:
- You have purchased an ApsaraMQ for RocketMQ instance that is in the In Service state
- The Function Compute service has been activated
- EventBridge has been activated and permissions have been granted

**Steps**:

1. Navigate to the message routing section
   - Element: **Message Routing** (menu) — left navigation panel

2. Create a new sink task
   - Element: **Create Sink Task** (button) — top-right corner

3. Select Function Compute as the destination service
   - Element: **Service** (dropdown) — task creation panel
   - Notes: Select an existing Function Compute service

4. Select a Function Compute function
   - Element: **Function** (dropdown) — task creation panel
   - Notes: Select an existing Function Compute function

5. Configure service version and alias
   - Element: **Service Version and Alias** (dropdown) — task creation panel
   - Notes: Select a service version or alias

6. Set execution mode
   - Element: **Execution Mode** (dropdown) — task creation panel
   - Notes: Select synchronous or asynchronous execution

7. Configure event content transformation
   - Element: **Event** (dropdown) — task creation panel
   - Notes: Select the event content transformation type

8. Save the task configuration
   - Element: **Save** (button) — task creation panel

9. Enable the task
   - Element: **Enable** (button) — task list page
   - Notes: After enabling, it may take 30-60 seconds to start

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Service | dropdown | Yes | test | Select an existing Function Compute service |
| Function | dropdown | Yes | test | Select an existing Function Compute function |
| Service Version and Alias | dropdown | Yes | Default Version | Select a service version or alias |
| Execution Mode | dropdown | Yes | Synchronous, Asynchronous | Select synchronous or asynchronous execution |
| Event | dropdown | Yes | Complete Event | Select the event content transformation type |

## 常见问题

Q: Where can I find the message routing feature in the console?
A: The message routing feature can be accessed through multiple paths depending on your use case: Console > EventBridge > Streaming Tasks, Console > RocketMQ > Message Inflow/Outflow Tasks, or Console > Message Integration > Message Inflow/Outflow.

Q: What happens if I leave the batch push settings at their default values?
A: By default, batch push is enabled with 100 messages per batch and a 3-second interval. This means messages will be aggregated and sent when either 100 messages accumulate or 3 seconds pass, whichever comes first.

Q: Can I modify message routing task parameters after creation?
A: Most task parameters cannot be modified after creation. You'll need to delete the existing task and create a new one with the desired configuration. However, some basic settings like task status (enable/disable) can be changed.

Q: What permissions do I need to create message routing tasks?
A: You need appropriate RAM permissions for both the source and destination messaging services, as well as EventBridge permissions. Specifically, you need read access to the source instance and write access to the destination instance.

Q: How long does it take for a message routing task to become active after enabling?
A: After clicking Enable, it typically takes 30-60 seconds for the task to become fully active and start processing messages. During this time, the task status will show as "Starting" or similar transitional state.