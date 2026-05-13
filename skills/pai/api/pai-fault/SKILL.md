---
name: pai-fault
description: |
  This skill covers the Platform for AI (PAI) 韧性测试 (Resilience Testing) API, specifically for creating fault injection tasks in Elastic Algorithm Service (EAS) to evaluate system robustness under failure conditions. It includes synchronous API usage, required parameters like ClusterId and ServiceName, fault types (CPU, memory, network, disk), and authentication via Bearer token. Use this for chaos engineering, resilience validation, and automated failure testing in PAI/EAS environments.
  Trigger: API, SDK, 代码, code, 编程, programming, 调用, 接口, fault, injection, resilience, testing, chaos, create, 故障注入, 韧性测试, PAI, EAS, 弹性算法服务, CreateFaultInjection, fault type, ClusterId, ServiceName, InstanceName, FaultArgs
---

# Platform for AI (PAI) 韧性测试 (Resilience Testing)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 创建故障注入任务 (Create Fault Injection Task) | 同步 | Creates a fault injection task for the Elastic Algorithm Service (EAS). |

## API 调用模式

### 认证方式
The primary authentication method is **Bearer Token** using an Alibaba Cloud API key.

- Include the header: `Authorization: Bearer <your_api_key>`
- Store your credential in the environment variable: `ALIBABA_CLOUD_API_KEY`
- While other methods (e.g., AccessKey-based signature) may exist for other PAI APIs, the CreateFaultInjection endpoint uses Bearer token as shown in official examples.

### 服务端点 (Endpoint)
The API uses region-agnostic global endpoints:

- China region: `https://api.aliyun.com/api/eas/2021-07-01/CreateFaultInjection`
- International region: `https://api.alibabacloud.com/api/eas/2021-07-01/CreateFaultInjection`

These endpoints are not region-specific (e.g., no `{region}` placeholder). Use the appropriate base URL based on your account's geographic scope.

### 同步调用模式
The CreateFaultInjection API follows a **synchronous** request-response pattern:

1. Send a POST request to the endpoint with required headers and JSON body
2. Include `Content-Type: application/json` and `Authorization: Bearer <token>` headers
3. The service processes the request immediately and returns a JSON response with `RequestId` and status
4. No polling or async result retrieval is needed — the response indicates immediate success or failure

## 参数参考

### 创建故障注入任务 (Create Fault Injection Task)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| ClusterId | string | 是 | The region where the private gateway is located. |
| ServiceName | string | 是 | The name of the service. |
| InstanceName | string | 是 | The name of the service instance. |
| FaultType | string | 否 | The fault type. Device faults: 1. CPU full load fault. 2. Memory load fault. 3. Network fault. 4. Disk read/write fault. 5. Disk fill fault. |
| FaultArgs | any | 否 | The parameters for each fault type are described as follows: |
| body | object | 否 | The request body. For information about key request parameters, see Table 1. Request body parameters and Table 2. metadata parameters below. |

## 代码示例

### Create Fault Injection Task - curl - all

```bash
curl -X POST https://api.aliyun.com/api/eas/2021-07-01/CreateFaultInjection \
  -H "Authorization: Bearer $ALIBABA_CLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "ClusterId": "cn-hangzhou",
    "ServiceName": "my-eas-service",
    "InstanceName": "instance-001",
    "FaultType": "cpu_full_load",
    "FaultArgs": {
      "cpu_percent": 90,
      "duration": 60
    }
  }'
```

### Successful Response Example - json - all

```json
{
  "RequestId": "40325405-579C-4D82***",
  "Message": "Addon prometheus_discovery is successfully reinstalled"
}
```

### Create Fault Injection with Network Fault - Python - all

```python
import os
import requests
import json

api_key = os.getenv("ALIBABA_CLOUD_API_KEY")
url = "https://api.aliyun.com/api/eas/2021-07-01/CreateFaultInjection"

headers = {
    "Authorization": f"Bearer {api_key}",
    "Content-Type": "application/json"
}

payload = {
    "ClusterId": "cn-shanghai",
    "ServiceName": "resilience-test-svc",
    "InstanceName": "pod-abc123",
    "FaultType": "network_fault",
    "FaultArgs": {
        "delay_ms": 500,
        "loss_percent": 10,
        "direction": "both"
    }
}

response = requests.post(url, headers=headers, data=json.dumps(payload))
print(response.json())
```

### Create Disk Fill Fault - Java - all

```java
import java.io.IOException;
import java.net.URI;
import java.net.http.HttpClient;
import java.net.http.HttpRequest;
import java.net.http.HttpResponse;
import java.nio.file.Files;
import java.nio.file.Paths;

public class CreateFaultInjection {
    public static void main(String[] args) throws IOException, InterruptedException {
        String apiKey = System.getenv("ALIBABA_CLOUD_API_KEY");
        String url = "https://api.aliyun.com/api/eas/2021-07-01/CreateFaultInjection";

        String jsonBody = """
        {
          "ClusterId": "cn-beijing",
          "ServiceName": "storage-service",
          "InstanceName": "disk-test-instance",
          "FaultType": "disk_fill",
          "FaultArgs": {
            "fill_percent": 80,
            "path": "/data"
          }
        }
        """;

        HttpRequest request = HttpRequest.newBuilder()
            .uri(URI.create(url))
            .header("Authorization", "Bearer " + apiKey)
            .header("Content-Type", "application/json")
            .POST(HttpRequest.BodyPublishers.ofString(jsonBody))
            .build();

        HttpClient client = HttpClient.newHttpClient();
        HttpResponse<String> response = client.send(request, HttpResponse.BodyHandlers.ofString());
        System.out.println(response.body());
    }
}
```

## 常见问题

Q: What fault types are supported in PAI resilience testing?
A: Supported fault types include: CPU full load, memory load, network fault (latency/packet loss), disk read/write fault, and disk fill fault. Specify the type using the `FaultType` parameter.

Q: How do I authenticate when calling the CreateFaultInjection API?
A: Use a Bearer token in the `Authorization` header: `Authorization: Bearer <your_api_key>`. Set your API key via the `ALIBABA_CLOUD_API_KEY` environment variable.

Q: Is the CreateFaultInjection API synchronous or asynchronous?
A: It is a synchronous API. The response is returned immediately after the request is processed, containing either a success message or an error.

Q: Can I use regional endpoints like `eas.cn-hangzhou.aliyuncs.com` for this API?
A: No. The CreateFaultInjection API uses global endpoints: `api.aliyun.com` (China) or `api.alibabacloud.com` (international). Do not construct region-specific URLs.

Q: What permissions are required to run fault injection tasks?
A: Your Alibaba Cloud account must have permissions to manage EAS services and perform fault injection operations. Ensure your RAM user or role has the necessary policies attached for `eas:CreateFaultInjection`.