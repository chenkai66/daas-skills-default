---
name: ecs-cloud-assistant
description: |
  This skill covers the Alibaba Cloud ECS Cloud Assistant API for managing remote command execution, file transfer, terminal sessions, and agent settings on ECS instances.
  It includes APIs to create/run/stop commands, upload files, start WebSocket-based terminal sessions, install the Cloud Assistant agent, and configure service settings.
  Trigger keywords include both Chinese and English terms for discoverability in mixed-language queries.
  Trigger: API, SDK, 代码, code, 编程, programming, 调用, 接口, cloud assistant, 云助手, command, 命令, run command, execute, file transfer, 文件传输, terminal session, 终端会话, session manager, 会话管理
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [管理ECS实例的生命周期](../../intent/ecs-manage-lifecycle/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# ECS 云助手 (Cloud Assistant)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 管理云助手命令 (Manage Cloud Assistant Command) | 同步 | 创建、删除、修改、查询和执行云助手命令，以及停止正在执行的命令。 |
| 管理云助手文件传输 (Manage Cloud Assistant File Transfer) | 同步 | 上传本地文件到ECS实例，并查询文件传输的状态和结果。 |
| 管理终端会话 (Manage Terminal Session) | WebSocket | 开始终端会话、关闭会话以及查询会话历史记录。 |
| 管理云助手设置 (Manage Cloud Assistant Settings) | 同步 | 安装云助手Agent，查询和修改云助手的服务配置及插件状态。 |

## API 调用模式

### 认证方式
The primary authentication method is Bearer Token authentication using an Alibaba Cloud access token.

- Use the header: `Authorization: Bearer <your_access_token>`
- Store your credential in the environment variable: `ALIBABA_CLOUD_ACCESS_TOKEN`
- Alternative methods like AccessKey authentication are supported via Alibaba Cloud SDKs, but Bearer Token is recommended for direct API calls.

### 服务端点 (Endpoint)
The Cloud Assistant APIs use region-specific endpoints with the following pattern:

`https://api.alibabacloud.com/api/Ecs/2014-05-26/{Action}`

Common regions include:
- `cn-hangzhou` (China Hangzhou)
- `cn-shanghai` (China Shanghai)
- `cn-beijing` (China Beijing)

Note: Some older examples may use `https://ecs.aliyuncs.com` as the base endpoint, but the newer `api.alibabacloud.com` format is preferred.

### 同步 (Synchronous)
Most Cloud Assistant APIs follow a synchronous request-response pattern:

1. Send a POST or GET request to the specific action endpoint
2. Include required parameters in the request body (POST) or query string (GET)
3. Receive an immediate JSON response with results or status
4. Handle errors based on HTTP status codes and error messages in the response

This pattern applies to command management (CreateCommand, DeleteCommand, etc.), file transfer (SendFile), and settings management APIs.

### WebSocket
The terminal session functionality uses a hybrid approach:

1. First, make a synchronous POST request to `StartTerminalSession` to obtain a WebSocket URL
2. Extract the `Url` field from the response
3. Establish a WebSocket connection to that URL for interactive terminal access
4. The WebSocket connection handles bidirectional data transfer for the terminal session

## 参数参考

### 管理云助手命令 (Manage Cloud Assistant Command)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| RegionId | string | 是 | 地域 ID。您可以调用 DescribeRegions 查看最新的阿里云地域列表。 |
| CommandId | string | 是 | 命令 ID。您可以通过接口 DescribeCommands 查询所有可用的 CommandId。 |
| Name | string | 是 | 命令名称，支持全字符集。长度不得超过 128 个字符。 |
| Type | string | 是 | 命令的类型。取值范围：RunBatScript、RunPowerShellScript、RunShellScript。 |
| CommandContent | string | 是 | 命令 Base64 编码后的内容。该参数的值必须使用 Base64 编码后传输，且脚本内容的大小在 Base64 编码之后不能超过 18 KB。 |
| InstanceId | array | 否 | 需要执行命令的实例列表。 |
| Timeout | long | 否 | 您创建的命令在 ECS 实例中执行时最大的超时时间，单位为秒。 |
| EnableParameter | boolean | 否 | 创建的命令是否使用自定义参数。 |
| ContentEncoding | string | 否 | 命令内容（CommandContent）的编码方式。取值范围：PlainText、Base64。默认值：Base64。 |

### 管理云助手文件传输 (Manage Cloud Assistant File Transfer)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| RegionId | string | 是 | 目标 ECS 实例所在的地域 ID。 |
| InstanceId | array | 是 | 需要执行命令的 ECS 实例列表。最多能指定 50 台 ECS 实例 ID。 |
| Name | string | 是 | 文件名称。支持全字符集，长度不得超过 255 个字符。 |
| Content | string | 是 | 文件内容。文件内容在 Base64 编码后，大小不能超过 32 KB。 |
| TargetDir | string | 是 | 文件下发目标 ECS 实例中的目录。如不存在则会自动创建。长度不得超过 255 个字符。 |
| Overwrite | boolean | 否 | 如果同名文件在目标目录已存在，是否覆盖文件。 |
| FileOwner | string | 否 | 文件的用户。只对 Linux 实例生效，默认为 root。 |
| FileMode | string | 否 | 文件的权限。只对 Linux 实例生效，设置方式与 chmod 命令相同。 |

### 管理终端会话 (Manage Terminal Session)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| RegionId | string | 是 | 实例所在地域 ID。您可以调用 DescribeRegions 查看最新的阿里云地域列表。 |
| InstanceId | array | 是 | 实例 ID 列表。N 表示可以同时指定多台 ECS 实例，最多可指定 10 台 ECS 实例。N 的取值范围：1~10。 |
| PortNumber | integer | 否 | 指定 ECS 实例的端口号，用于数据转发。例如，SSH 使用 22 端口。 |
| CommandLine | string | 否 | 发起会话后，指定执行的命令内容。长度不能超过 512 个字符。 |
| ConnectionType | string | 否 | 远程连接实例所需 WebSocket URL 的网络类型。 |
| Username | string | 否 | 指定连接时的用户名称。 |

### 管理云助手设置 (Manage Cloud Assistant Settings)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| RegionId | string | 是 | 实例所在地域 ID。您可以调用 DescribeRegions 查看最新的阿里云地域列表。 |
| InstanceId | array | 是 | 实例 ID 列表。列表元素数量为 1~50。 |
| SettingType | array | 是 | 待查询的服务配置列表。 |
| Name | string | 否 | 插件名称，支持全字符集。长度不得超过 255 个字符。 |

## 代码示例

### 创建云助手命令 - Python - China

```python
import requests

url = "https://api.alibabacloud.com/api/Ecs/2014-05-26/CreateCommand"
headers = {
    "Content-Type": "application/json",
    "Authorization": "Bearer <your_access_token>"
}

data = {
    "RegionId": "cn-hangzhou",
    "Name": "testCommand",
    "Type": "RunShellScript",
    "CommandContent": "ZWNobyAxMjM=",
    "Timeout": 60
}

response = requests.post(url, headers=headers, json=data)
print(response.text)
```

### 执行云助手命令 - Python - All Regions

```python
import requests

url = "https://ecs.aliyuncs.com/api/2014-05-26/InvokeCommand"
headers = {
    "Content-Type": "application/json",
    "Authorization": "Bearer <your_access_token>"
}

data = {
    "RegionId": "cn-hangzhou",
    "CommandId": "c-e996287206324975b5fbe1d****",
    "InstanceId": ["i-bp185dy2o3o6n****"]
}

response = requests.post(url, headers=headers, json=data)
print(response.json())
```

### 创建并执行命令 - Python - China

```python
from aliyunsdk.core.client import AcsClient
from aliyunsdk.ecs.request.v20140526 import RunCommandRequest

client = AcsClient(
    '<your-access-key-id>',
    '<your-access-key-secret>',
    'cn-hangzhou'
)

request = RunCommandRequest.RunCommandRequest()
request.set_accept_format('json')

request.set_RegionId('cn-hangzhou')
request.set_Type('RunShellScript')
request.set_CommandContent('echo Hello World')
request.set_InstanceId(['i-xxxxxx'])

response = client.do_action_with_exception(request)
print(response)
```

### 上传文件到ECS实例 - Python - China

```python
import requests

url = "https://api.alibabacloud.com/api/Ecs/2014-05-26/SendFile"
headers = {
    "Content-Type": "application/json",
    "Authorization": "Bearer <your_access_token>"
}

data = {
    "RegionId": "cn-hangzhou",
    "InstanceId": ["i-bp185dy2o3o6n****"],
    "Name": "file.txt",
    "Content": "#!/bin/bash echo \"Current User is :\" echo $(ps | grep \"$$\" | awk '{print $2}') -------- oss://bucketName/objectName",
    "TargetDir": "/home"
}

response = requests.post(url, headers=headers, json=data)
print(response.json())
```

### 开始终端会话 - Python - China

```python
import requests

url = "https://api.alibabacloud.com/api/Ecs/2014-05-26/StartTerminalSession"
headers = {
    "Content-Type": "application/json",
    "Authorization": "Bearer <your_access_token>"
}

payload = {
    "RegionId": "cn-hangzhou",
    "InstanceId": ["i-bp1eifrtpxa9tb****"],
    "PortNumber": 22,
    "CommandLine": "ssh root@192.168.0.246",
    "ConnectionType": "Intranet"
}

response = requests.post(url, headers=headers, json=payload)
print(response.json())
```

### 安装云助手Agent - Python - All Regions

```python
import requests

url = "https://api.alibabacloud.com/api/Ecs/2014-05-26/InstallCloudAssistant"
headers = {
    "Content-Type": "application/json",
    "Authorization": "Bearer <your_access_token>"
}

payload = {
    "RegionId": "cn-hangzhou",
    "InstanceId": ["i-bp1iudwa5b1tqa****"]
}

response = requests.post(url, headers=headers, json=payload)
print(response.json())
```

### 查询插件状态 - Python - China

```python
import requests

url = "https://api.alibabacloud.com/api/Ecs/2014-05-26/ListPluginStatus"
headers = {
    "Content-Type": "application/json",
    "Authorization": "Bearer <your_access_token>"
}
params = {
    "RegionId": "cn-hangzhou",
    "InstanceId": ["i-bp1iudwa5b1tqa****"],
    "Name": "testPluginName",
    "PageNumber": 1,
    "PageSize": 10
}

response = requests.get(url, headers=headers, params=params)
print(response.json())
```

### 创建命令 - Bash - China

```bash
curl -X POST https://api.alibabacloud.com/api/Ecs/2014-05-26/CreateCommand \
-H "Content-Type: application/json" \
-H "Authorization: Bearer <your_access_token>" \
-d '{"RegionId":"cn-hangzhou","Name":"testCommand","Type":"RunShellScript","CommandContent":"ZWNobyAxMjM=","Timeout":60}'
```

## 常见问题

Q: How do I handle Base64 encoding for command content and file uploads?
A: For command content in CreateCommand/RunCommand and file content in SendFile, you must Base64 encode the content before sending it in the API request. Most programming languages have built-in Base64 encoding functions (e.g., `base64.b64encode()` in Python).

Q: What's the difference between RunCommand and InvokeCommand?
A: RunCommand creates a new command and executes it immediately in one call, while InvokeCommand executes an existing saved command (referenced by CommandId). Use RunCommand for ad-hoc commands and InvokeCommand for reusing predefined commands.

Q: How do I establish a terminal session after calling StartTerminalSession?
A: The StartTerminalSession API returns a WebSocket URL in the response. You need to extract this URL and establish a WebSocket connection to it using a WebSocket client library. The initial API call only prepares the session; the actual terminal interaction happens over WebSocket.

Q: What authentication method should I use for production applications?
A: For production applications, use Alibaba Cloud SDKs with AccessKey authentication rather than direct Bearer Token calls. The SDKs handle authentication automatically and provide better error handling and retry logic.

Q: Are there size limits for commands and files?
A: Yes, command content cannot exceed 18 KB after Base64 encoding when saving commands, or 24 KB when not saving (RunCommand with KeepCommand=false). File content cannot exceed 32 KB after Base64 encoding in SendFile operations.