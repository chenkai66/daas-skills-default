---
name: ess-instance
description: |
  Manage Auto Scaling instance groups, configurations, lifecycle hooks, and scaling activities programmatically.
  Create and manage scaling groups with ECS or ECI instances, attach/detach load balancers and databases,
  configure event-triggered scaling tasks, handle instance refresh operations, and monitor scaling activities.
  Includes APIs for health diagnosis, monitoring data queries, permission verification, and regional limits.
  Trigger: Auto Scaling, 实例管理, Instance Management, scaling group, 伸缩组, API, SDK, code, 编程, programming, 调用, 接口, REST API, HTTP request, programmatic, automation, 自动化, 开发, developer
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是以下路径选择 skill 的一种实现路径。如果你不确定该用哪条路径，先查看对应的 routing skill：

> - [创建自动伸缩组](../../intent/ess-create-group/SKILL.md)
> - [配置自动扩缩容触发规则](../../intent/ess-configure-triggers/SKILL.md)
> - [管理伸缩组内的实例状态](../../intent/ess-manage-instances/SKILL.md)


# Auto Scaling 实例管理 (Instance Management)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 创建伸缩组 (Create Scaling Group) | 同步 | Creates a scaling group in Auto Scaling to automate the adjustment of computing power based on business requirements and scaling policies. |
| 管理伸缩组 (Manage Scaling Group) | 同步 | Modifies, enables, disables, or deletes an existing scaling group with dynamic adjustment of instance counts. |
| 关联/解除关联资源 (Attach/Detach Resources) | 同步 | Attaches or detaches load balancers, database instances, or server groups to/from a scaling group. |
| 管理伸缩配置 (Manage Scaling Configuration) | 同步 | Creates, modifies, deletes, or queries scaling configurations for ECS or ECI instances. |
| 管理伸缩组内实例 (Manage Instances in Scaling Group) | 同步 | Sets instance health, protection status, standby state, or rebalances instances in a scaling group. |
| 管理生命周期挂钩 (Manage Lifecycle Hooks) | 同步 | Creates, modifies, deletes, or describes lifecycle hooks for scaling group instances. |
| 管理事件通知 (Manage Event Notifications) | 同步 | Creates, modifies, deletes, or describes notification configurations for scaling events. |
| 管理事件触发任务 (Manage Event-Triggered Tasks) | 同步 | Creates, modifies, enables, disables, or describes alarm-based scaling tasks. |
| 管理实例刷新 (Manage Instance Refresh) | 同步 | Starts, cancels, suspends, resumes, or rolls back instance refresh operations. |
| 查询伸缩活动 (Query Scaling Activities) | 同步 | Retrieves details and statistics about scaling activities and instance creation/deletion. |
| 诊断伸缩问题 (Diagnose Scaling Issues) | 同步 | Creates, describes, or deletes diagnose reports for scaling group health issues. |
| 查询监控数据 (Query Monitoring Data) | 同步 | Retrieves historical or predictive metrics and task information for scaling decisions. |
| 管理告警配置 (Manage Alert Configuration) | 同步 | Configures and queries alert settings for scaling operations. |
| 验证权限 (Verify Permissions) | 同步 | Verifies service-linked role assumption or Auto Scaling status. |
| 查询区域和限制 (Query Regions and Limits) | 同步 | Gets available regions and scaling limitations for the account. |

## API 调用模式

### 认证方式
The primary authentication method is using AccessKey credentials via the `Authorization` header.

- Header format: `Authorization: Bearer <your_access_key_id>:<your_access_key_secret>`
- Environment variable: `ALIBABA_CLOUD_ACCESS_KEY_ID` and `ALIBABA_CLOUD_ACCESS_KEY_SECRET`

### 服务端点 (Endpoint)
The APIs use region-specific endpoints following this pattern:

`https://ess.{region}.aliyuncs.com`

Common regions include:
- `cn-hangzhou` (China Hangzhou)
- `cn-shanghai` (China Shanghai) 
- `cn-beijing` (China Beijing)

For international regions, use the appropriate region ID in the endpoint pattern.

### 同步调用模式
All APIs in this domain follow a synchronous calling pattern:

1. Construct an HTTP POST or GET request to the appropriate endpoint
2. Include required parameters in the query string or request body
3. Add authentication headers with your AccessKey credentials
4. Send the request and receive an immediate JSON response
5. Handle the response containing either success data or error information

For POST requests, parameters are typically sent as form-encoded data. For GET requests, parameters are included in the query string. All responses follow a consistent JSON structure with a `RequestId` field for tracking.

## 参数参考

### 创建伸缩组 (Create Scaling Group)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| ScalingGroupName | string | false | The name of the scaling group. The name must be unique in a region and can contain letters, digits, underscores, hyphens, and periods. It must start with a letter or digit. |
| LaunchTemplateId | string | false | The ID of the launch template that provides instance configurations for Auto Scaling to create instances. |
| LaunchTemplateVersion | string | false | The version number of the launch template. Valid values: a fixed version number, Default, or Latest. |
| InstanceId | string | false | The ID of an existing ECS instance. Auto Scaling uses its configuration to create a scaling configuration. |
| RegionId | string | true | The region ID of the scaling group. |
| MinSize | integer | true | The minimum number of instances that must be contained in the scaling group. Must be less than or equal to MaxSize. |
| MaxSize | integer | true | The maximum number of instances that can be contained in the scaling group. The value range depends on the quota limit (up to 2,000 instances). |
| DefaultCooldown | integer | false | The cooldown period after a scaling activity completes, in seconds (0 to 86400). Default is 300. |
| LoadBalancerIds | string | false | The IDs of Classic Load Balancer (CLB) instances to associate with the scaling group. Can be a JSON array of multiple IDs separated by commas. |
| DBInstanceIds | string | false | The IDs of ApsaraDB RDS instances to associate with the scaling group. Can be a JSON array of multiple IDs separated by commas. |
| RemovalPolicies | array | false | The instance removal policies. Valid values: OldestInstance, NewestInstance, OldestScalingConfiguration, CustomPolicy. CustomPolicy requires CustomPolicyARN. |
| VSwitchId | string | false | The ID of the vSwitch. If specified, the network type is VPC. Otherwise, it's classic network. |
| MultiAZPolicy | string | false | The multi-zone scaling policy. Valid values: PRIORITY, COST_OPTIMIZED, BALANCE, COMPOSABLE. Default is PRIORITY. |
| HealthCheckType | string | false | The health check mode. Valid values: NONE, ECS, LOAD_BALANCER. Default is ECS. |
| ScalingPolicy | string | false | The reclaim mode of the scaling group. Valid values: recycle, release, forcerelease, forcerecycle. Forcerelease and forcerecycle result in irreversible data loss. |
| ClientToken | string | false | A client token used to ensure idempotence of the request. Must be unique among different requests and contain only ASCII characters (max 64 characters). |

### 管理伸缩配置 (Manage Scaling Configuration)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| ScalingGroupId | string | true | The ID of the scaling group in which you want to create a scaling configuration. |
| ImageId | string | false | The ID of the image that Auto Scaling uses to automatically create ECS instances. |
| InstanceType | string | false | The instance type of the ECS instance. For more information, see the Instance families topic. |
| Cpu | integer | false | The number of vCPUs. You can specify the number of vCPUs and the memory size to determine the range of instance types. |
| Memory | integer | false | The memory size. Unit: GiB. You can specify the number of vCPUs and the memory size to determine the range of instance types. |
| SecurityGroupId | string | false | The ID of the security group with which ECS instances are associated. ECS instances that are associated with the same security group can access each other. |
| IoOptimized | string | false | Specifies whether to create an I/O optimized instance. Valid values: none (does not create an I/O optimized instance), optimized (creates an I/O optimized instance). |
| InternetChargeType | string | false | The metering method for network usage. Valid values: PayByBandwidth (charged for maximum available bandwidth), PayByTraffic (charged based on transferred data). |
| InternetMaxBandwidthOut | integer | false | The maximum outbound public bandwidth. Unit: Mbit/s. Valid values: 0 to 100. Default value: 0. |
| SystemDisk.Category | string | false | The category of the system disk. Valid values: cloud (basic disk), cloud_efficiency (ultra disk), cloud_ssd (standard SSD), ephemeral_ssd (local SSD), cloud_essd (enhanced SSD), cloud_auto (ESSD AutoPL disk). |
| SystemDisk.Size | integer | false | The size of the system disk. Unit: GiB. Valid values vary by disk category. The value must be at least 1 and greater than or equal to the image size. Default value: 40 or the size of the image, whichever is larger. |
| ScalingConfigurationName | string | false | The name of the scaling configuration. Must be 2 to 64 characters long, contain letters, digits, underscores, hyphens, periods, and start with a letter or digit. Must be unique in a region. |
| LoadBalancerWeight | integer | false | The weight of an ECS instance as a backend server. Valid values: 1 to 100. Default value: 50. |
| Tags | string | false | The tags of the ECS instance. Must be specified as key-value pairs. Up to 20 tags allowed. |
| UserData | string | false | The user data of the Elastic Compute Service (ECS) instance. Must be encoded in Base64 format. Raw data before encoding cannot exceed 32 KB. |
| KeyPairName | string | false | The name of the key pair that you want to use to log on to an ECS instance. Windows instances do not support this parameter. |

### 管理生命周期挂钩 (Manage Lifecycle Hooks)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| ScalingGroupId | string | true | The ID of the scaling group. |
| LifecycleHookName | string | false | The name of the lifecycle hook. Each lifecycle hook name must be unique within a scaling group. The name must be 2 to 64 characters in length, and can contain letters, digits, underscores (_), hyphens (-), and periods (.). It must start with a letter or a digit. |
| LifecycleTransition | string | true | The type of the scaling activity to which the lifecycle hook applies. Valid values: SCALE_OUT, SCALE_IN. |
| DefaultResult | string | false | The action that you want Auto Scaling to perform after the lifecycle hook times out. Valid values: CONTINUE, ABANDON. Default value: CONTINUE. |
| HeartbeatTimeout | integer | false | The period of time before the lifecycle hook times out. After the lifecycle hook times out, Auto Scaling performs the default action. Valid values: 30 to 21600. Unit: seconds. Default value: 600. |
| NotificationMetadata | string | false | The notification metadata that is sent when the lifecycle hook takes effect. This helps you manage and categorize notifications in an efficient manner. |
| NotificationArn | string | false | The Alibaba Cloud Resource Name (ARN) of the notification recipient. If you do not specify this parameter, no notification is sent when the lifecycle hook takes effect. |

## 代码示例

### 创建伸缩组 - Python - cn-qingdao

```python
import json
from aliyunsdkcore.client import AcsClient
from aliyunsdkess.request.v20220222 import CreateScalingGroupRequest

# Initialize client
client = AcsClient(
    access_key_id='your-access-key-id',
    access_key_secret='your-access-key-secret',
    region_id='cn-qingdao'
)

# Create request
request = CreateScalingGroupRequest.CreateScalingGroupRequest()
request.set_ScalingGroupName('my-scaling-group')
request.set_RegionId('cn-qingdao')
request.set_MinSize(2)
request.set_MaxSize(20)
request.set_DefaultCooldown(300)

# Send request
response = client.do_action_with_exception(request)
print(response)
```

### 修改伸缩组 - Python - all regions

```python
import requests
import json

# Set the API endpoint
url = "https://ess.aliyuncs.com/api/v2/ModifyScalingGroup"

# Set the request headers
headers = {
    "Content-Type": "application/json",
    "Authorization": "Bearer YOUR_ACCESS_TOKEN"
}

# Set the request body
payload = {
    "ScalingGroupId": "asg-bp1ffogfdauy0jw0****",
    "MinSize": 1,
    "MaxSize": 99,
    "DesiredCapacity": 5
}

# Send the request
response = requests.post(url, headers=headers, data=json.dumps(payload))

# Print the response
print(response.json())
```

### 创建伸缩配置 - Bash - all regions

```bash
curl -X POST https://ess.aliyuncs.com/ \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
  -d "Action=CreateScalingConfiguration&ScalingGroupId=asg-bp14wlu85wrpchm0****&ImageId=centos6u5_64_20G_aliaegis****.vhd&InstanceType=ecs.g6.large&IoOptimized=optimized&InternetChargeType=PayByTraffic&InternetMaxBandwidthOut=50&SystemDisk.Category=cloud_ssd&SystemDisk.Size=100&ScalingConfigurationName=scalingconfig****&Version=2022-02-22&SignatureMethod=HMAC-SHA1&SignatureVersion=1.0&AccessKeyId=YOUR_ACCESS_KEY_ID&Timestamp=2024-01-12T13:53:23Z"
```

### 查询伸缩活动 - Python - all regions

```python
import requests
import json

# Set up the API endpoint
url = "https://ess.aliyuncs.com/"

# Define the request parameters
params = {
    "Action": "DescribeScalingActivities",
    "Version": "2022-02-22",
    "RegionId": "cn-hangzhou",
    "ScalingGroupId": "asg-bp18p2yfxow2dloq****",
    "PageSize": 10,
    "PageNumber": 1,
    "SignatureMethod": "HMAC-SHA1",
    "SignatureVersion": "1.0",
    "AccessKeyId": "your-access-key-id",
    "Timestamp": "2024-03-13T12:00:00Z",
    "SignatureNonce": "1234567890",
    "Format": "JSON"
}

# Make the request
response = requests.get(url, params=params)

# Print the response
print(response.json())
```

### 创建生命周期挂钩 - JSON response - all regions

```json
{
  "RequestId": "473469C7-AA6F-4DC5-B3DB-A3DC0DE3C83E",
  "LifecycleHookId": "ash-bp1at9ufhmcf9cmy****"
}
```

### 查询实例刷新任务 - Python - all regions

```python
import requests
import json

# Set up the API endpoint
url = "https://ess.aliyuncs.com/api/v2/DescribeInstanceRefreshes"

# Set up headers with your credentials
headers = {
    "Authorization": "Bearer YOUR_ACCESS_TOKEN",
    "Content-Type": "application/json"
}

# Define the request parameters
params = {
    "RegionId": "cn-hangzhou",
    "ScalingGroupId": "asg-bp1ffogfdauy0jw0****",
    "MaxResults": 10
}

# Make the API call
response = requests.get(url, headers=headers, params=params)

# Check if the request was successful
if response.status_code == 200:
    data = response.json()
    print(json.dumps(data, indent=4))
else:
    print(f"Error: {response.status_code} - {response.text}")
```

### 附加数据库实例 - Python - all regions

```python
import requests

def attach_rds_instances(scaling_group_id, rds_instance_ids, force_attach=True):
    url = "https://autoscaling.aliyuncs.com/api/v2/AttachDBInstances"
    headers = {
        "Authorization": "Bearer <your-access-token>",
        "Content-Type": "application/json"
    }
    payload = {
        "ScalingGroupId": scaling_group_id,
        "RdsInstanceIds": rds_instance_ids,
        "ForceAttach": force_attach
    }
    response = requests.post(url, json=payload, headers=headers)
    return response.json()

# Example usage
result = attach_rds_instances("sg-12345678", ["rds-12345678"], force_attach=True)
print(result)
```

### 创建ECI伸缩配置 - Bash - all regions

```bash
curl -X POST https://ess.aliyuncs.com/api/v2/2022-02-22/CreateEciScalingConfiguration \
-H "Content-Type: application/json" \
-H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
-d '{
  "ScalingGroupId": "asg-bp14wlu85wrpchm0****",
  "ScalingConfigurationName": "scalingconfig****",
  "SecurityGroupId": "sg-uf66jeqopgqa9hdn****",
  "ContainerGroupName": "nginx-test",
  "RestartPolicy": "Always",
  "Cpu": 1.0,
  "Memory": 2.0
}'
```

## 常见问题

Q: How do I authenticate API requests to Auto Scaling?
A: Use your Alibaba Cloud AccessKey ID and Secret in the Authorization header with the format: `Authorization: Bearer <access_key_id>:<access_key_secret>`. Store these credentials securely using environment variables `ALIBABA_CLOUD_ACCESS_KEY_ID` and `ALIBABA_CLOUD_ACCESS_KEY_SECRET`.

Q: What regions support Auto Scaling services?
A: Auto Scaling is available in multiple regions including cn-hangzhou, cn-shanghai, cn-beijing, and international regions. Use the DescribeRegions API to get the complete list of supported regions for your account.

Q: How can I handle scaling group creation failures?
A: Check the error response for specific error codes. Common issues include insufficient quotas, invalid instance types, or missing permissions. Use the CreateDiagnoseReport API to generate a diagnostic report that identifies potential configuration issues.

Q: What's the difference between ECS and ECI scaling configurations?
A: ECS scaling configurations create traditional Elastic Compute Service instances, while ECI configurations create Elastic Container Instances. ECI configurations support container-specific parameters like restart policies, CPU/memory allocation, and container group names.

Q: How do I monitor scaling activities and receive notifications?
A: Use DescribeScalingActivities to query historical scaling activities. For real-time notifications, create notification configurations using CreateNotificationConfiguration with ARNs pointing to CloudMonitor, MNS queues, or topics to receive alerts about scaling events.