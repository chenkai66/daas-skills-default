---
name: eb-event-stream-management
description: |
  This guide covers step-by-step console operations for managing event streams in Alibaba Cloud EventBridge, including creating event streams from ApsaraMQ for RocketMQ, Simple Log Service (SLS), and self-managed Apache Kafka clusters. It details navigation paths, configuration parameters, filtering, transformation, sink setup, and enabling streams.  
  Trigger: 控制台,console,操作,dashboard,事件流管理,event stream management,事件源,event source,日志服务,log service,日志流,log stream,消息队列,message queue,Apache Kafka,RocketMQ,SLS,Simple Log Service,stream configuration,stream setup,stream management,log collection,log analysis,log monitoring,log storage,流配置,流设置,流管理,日志收集,日志分析,日志监控,日志存储,界面,管理台,页面
---

# EventBridge 事件流管理 (Event Stream Management) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| Create Event Stream from ApsaraMQ for RocketMQ | Console > EventBridge > Event Streams > Create Event Stream | EventBridge activated; ApsaraMQ for RocketMQ instance running | Configure RocketMQ as an event source with topic, consumer group, and batch settings |
| Create Event Stream from Simple Log Service (SLS) | Console > Event Streams > Create Event Stream | Active SLS subscription; SLS project and Logstore exist; EventBridge permissions granted | Stream log events from SLS to downstream targets with offset and role configuration |
| Configure Self-managed Apache Kafka as Event Source | Console > EventBridge > Event Streams > Create Event Stream | EventBridge activated; Kafka cluster accessible via VPC or public network | Connect a self-hosted Kafka cluster with endpoint, authentication, VPC, and data format settings |

## 操作步骤

### Create Event Stream from ApsaraMQ for RocketMQ

**Navigation**: Console > EventBridge > Event Streams > Create Event Stream

**Prerequisites**:
- EventBridge is activated and the required permissions are granted to a RAM user
- An ApsaraMQ for RocketMQ instance is purchased and deployed, and is in the Running state

**Steps**:

1. Click **Create Event Stream** (button) — top-right corner
2. Enter values for **Task Name** (text_input) and **Description** (text_input) — main content area
3. In the Source step, set **Data Provider** (dropdown) to "Message Queue for Apache RocketMQ"
4. Select the region of your RocketMQ instance using **Region** (dropdown) — Source step
5. Choose your instance from **ApsaraMQ for RocketMQ** (dropdown) — Source step
6. Enter the topic name in **Topic** (text_input) — Source step
7. Optionally enter a message tag in **Tag** (text_input) — Source step
8. Enter a unique **Consumer Group** (text_input) — Source step  
   - Notes: Must use a separate consumer group for ApsaraMQ for RocketMQ
9. Set message consumption start point using **Offset** (dropdown) — Source step
10. Toggle **Batch Push** (toggle) to enable or disable — Source step
11. If Batch Push is enabled, configure **Messages** (number_input) and **Interval (Unit: Seconds)** (number_input) — Source step
12. Click **Next Step** (button) — source configuration section
13. Configure event filtering in the **Filtering** (section) — main content area
14. Define transformation rules in the **Transformation** (section) — main content area
15. Set the event target in the **Sink** (section) — main content area
16. Click **Save** (button) — source configuration section
17. On the Event Streams page, click **Enable** (button) in the Actions column  
   - Notes: Enabling an event stream requires 30 to 60 seconds to complete

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Task Name | text_input | Yes | — | Name of the event stream |
| Description | text_input | Yes | — | Description of the event stream |
| Region | dropdown | Yes | China (Hangzhou), International (Singapore) | The region where the source ApsaraMQ for RocketMQ instance resides |
| ApsaraMQ for RocketMQ | dropdown | Yes | — | The ApsaraMQ for RocketMQ instance on which messages are produced |
| Topic | text_input | Yes | — | The topic in which messages are produced on the ApsaraMQ for RocketMQ instance |
| Tag | text_input | No | — | The tag used to filter messages on the ApsaraMQ for RocketMQ instance |
| Consumer Group | text_input | Yes | — | The name of the consumer group on the ApsaraMQ for RocketMQ instance |
| Offset | dropdown | Yes | Latest Offset, Earliest Offset | The offset from which messages are consumed |
| Batch Push | toggle | No | Enable, Disable | The batch push feature helps you aggregate multiple events at a time |
| Messages | number_input | No | — | The maximum number of messages that can be sent in each function invocation |
| Interval (Unit: Seconds) | number_input | No | — | The time interval at which the function is invoked |

### Create Event Stream from Simple Log Service (SLS)

**Navigation**: Console > Event Streams > Create Event Stream

**Prerequisites**:
- An active Simple Log Service subscription
- An SLS project and Logstore
- EventBridge activated and permissions granted to a RAM user

**Steps**:

1. Log on to the **EventBridge console** (link) — Top navigation bar
2. Click **Event Streams** (menu) — Left-side navigation panel
3. Select a region and click **Create Event Stream** (button) — Top navigation bar
4. Enter **Task Name** (text_input) and optionally **Description** (text_input) — Main content area
5. Click the **Source** (tab) — Main content area
6. Set **Data Provider** to "Simple Log Service", then select **Project** (dropdown) and **Logstore** (dropdown) — Source configuration section
7. Configure **Consumer Offset** (dropdown) — choose start position in log stream
8. Enter the RAM **Role** (text_input) that EventBridge assumes to read logs
9. Set **Messages** (number_input) and **Interval (Unit: Seconds)** (number_input) for batch delivery
10. Click **Next Step** (button) — Source configuration section
11. Configure filtering, transformation, and sink in subsequent tabs (**Filtering**, **Transformation**, **Sink**) — Main content area
12. Click the **Task Property** (tab) to configure retry policy and dead-letter queue
13. Click **Save** (button) — Main content area
14. On the Event Streams page, click **Enable** (button) to activate the stream

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Task Name | text_input | Yes | — | The name of the event stream task. |
| Description | text_input | No | — | A brief description of the event stream task. |
| Project | dropdown | Yes | test-Project | The SLS project to consume logs from. |
| Logstore | dropdown | Yes | test-LogStore | The SLS Logstore to consume logs from. |
| Consumer Offset | dropdown | Yes | Earliest Offset, Latest Offset, Specified Time | The position in the log stream where consumption starts. |
| Role | text_input | Yes | testRole | The RAM role that EventBridge assumes to read logs from SLS. |
| Messages | number_input | Yes | — | The maximum number of messages that can be sent in each function invocation. |
| Interval (Unit: Seconds) | number_input | Yes | — | The time interval at which you want to invoke the function. |

### Configure Self-managed Apache Kafka as Event Source

**Navigation**: Console > EventBridge > Event Streams > Create Event Stream

**Prerequisites**:
- Activate EventBridge and grant permissions
- An Apache Kafka cluster is deployed and accessible from your Alibaba Cloud virtual private cloud (VPC)

**Steps**:

1. Navigate to **Event Streams** (link) — left navigation panel
2. Click **Create Event Stream** (button) — top-right corner
3. Enter **Task Name** (text_input) and **Description** (text_input) — main content area
4. In the source configuration wizard, open **Data Provider** (menu) and select "Self-managed Service > Apache Kafka"
5. Enter Kafka broker endpoints in **Endpoint** (text_input) — format: {Broker IP address}:{Port number}
6. Specify the topic in **Topic** (text_input)
7. Enter a unique **Group ID** (text_input) for the consumer group  
   - Notes: Use a unique Group ID for the event source
8. Select **Network Configuration** (dropdown) — choose "Virtual Private Cloud" or "Public Network"
9. If VPC is selected, choose **VPC** (dropdown), **vSwitch** (dropdown), and **Security Group** (dropdown)
10. Select **Authentication Mode** (dropdown) — "PLAINTEXT" or "SASL_PLAINTEXT"
11. If SASL_PLAINTEXT is selected, enter **Username** (text_input) and **Password** (text_input)
12. Choose **SASL authentication method** (dropdown) — PLAIN, SCRAM-SHA-256, or SCRAM-SHA-512
13. Set **Consumer Offset** (dropdown) — "Latest offset" or "Earliest Offset"
14. Select **Data Format** (dropdown) — JSON, Text, or Binary
15. Enter **Batch Push Size** (text_input) — value must be in [1, 10000]
16. Enter **Batch Push Interval (Seconds)** (text_input) — value must be in [0, 15]
17. Proceed to configure **Filtering**, **Transformation**, and **Sink** (section) — configuration wizards
18. Set **Retry Policy** and dead-letter queue in **Task Property** (section)
19. Click **Save** (button) — create event stream panel
20. Return to the Event Streams page via **Event Streams** (link) — upper-left corner
21. Click **Enable** (button) — upper-right corner of the event stream overview page  
   - Notes: After enabling, it takes 30–60 seconds to start

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Task Name | text_input | Yes | — | Name of the event stream task |
| Description | text_input | Yes | — | Description of the event stream task |
| Endpoint | text_input | Yes | — | Broker endpoints for the Kafka cluster. Format: {Broker IP address}:{Port number} |
| Topic | text_input | Yes | — | Topic name |
| Group ID | text_input | Yes | — | Consumer group ID that subscribes to the topic |
| Network Configuration | dropdown | Yes | Virtual Private Cloud, Public Network | Select a network configuration |
| VPC | dropdown | Yes | — | Select the VPC ID |
| vSwitch | dropdown | Yes | — | Select the vSwitch ID |
| Security Group | dropdown | Yes | — | Select the security group where the instance is located |
| Authentication Mode | dropdown | Yes | PLAINTEXT, SASL_PLAINTEXT | Select an authentication mode |
| Username | text_input | No | — | SASL username |
| Password | text_input | No | — | SASL password |
| SASL authentication method | dropdown | No | PLAIN, SCRAM-SHA-256, SCRAM-SHA-512 | SASL authentication mechanism |
| Consumer Offset | dropdown | Yes | Latest offset, Earliest Offset | Select the offset from which to start consuming messages |
| Data Format | dropdown | Yes | JSON (Default text format encoding. Binary data is UTF-8 encoded into the JSON format and placed in the payload.), Text (Binary data is UTF-8 encoded into a string and placed in the payload.), Binary (Binary format encoding. Binary data is Base64-encoded into a string and placed in the payload.) | Select the data format |
| Batch Push Size | text_input | Yes | — | Maximum number of messages in a batch for a single function call |
| Batch Push Interval (Seconds) | text_input | Yes | — | Interval at which the function is called |

## 常见问题

Q: Where do I find the Event Streams page in the EventBridge console?
A: After logging into the EventBridge console, click "Event Streams" in the left-side navigation panel.

Q: Can I modify the source configuration (e.g., Topic or Consumer Group) after creating an event stream?
A: No, source parameters such as Topic, Consumer Group, or Kafka Endpoint cannot be modified after creation. You must delete and recreate the event stream.

Q: What permissions does the RAM role need when connecting to Simple Log Service (SLS)?
A: The RAM role must have the AliyunLogReadOnlyAccess policy or equivalent permissions to read logs from the specified SLS project and Logstore.

Q: Why is my self-managed Kafka event stream failing to connect?
A: Ensure the Kafka cluster is reachable from the selected VPC/vSwitch/security group, the endpoint format is correct ({IP}:{Port}), and SASL credentials (if used) are valid. Also verify that the Group ID is not shared with other consumers.

Q: How long does it take for an event stream to become active after clicking Enable?
A: It typically takes 30 to 60 seconds for the event stream to transition to the "Running" state after enabling.