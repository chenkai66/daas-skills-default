---
name: ecs-storage
description: |
  This skill covers the management of ECS snapshot and block storage resources via Alibaba Cloud APIs.
  It includes creating dedicated block storage clusters, specifying capacity, performance type, availability zone,
  and billing parameters. Use this for infrastructure automation, storage provisioning, and resource lifecycle management.
  Trigger: API, SDK, 代码, code, 编程, programming, 调用, 接口, 存储API, 块存储, 专用块存储, 存储集群, CreateDedicatedBlockStorageCluster, 同步API, 异步API, 云存储, ECS存储, 存储资源, 存储服务, 存储管理
---

# ECS 快照管理 (Snapshot Management)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 创建专用块存储集群 (Create Dedicated Block Storage Cluster) | 同步 | Create a dedicated block storage cluster by specifying parameters such as Azone, Capacity, Type, and PeriodUnit. |

## API 调用模式

### 认证方式
The primary authentication method is **Bearer Token** using an Alibaba Cloud AccessKey pair.

- Include the header: `Authorization: Bearer <your_access_key_id>:<your_access_key_secret>`
- Store credentials in environment variables: `ALIBABA_CLOUD_ACCESS_KEY_ID` and `ALIBABA_CLOUD_ACCESS_KEY_SECRET`
- Alternative methods (e.g., STS tokens) exist but Bearer Token with AccessKey is recommended for most server-side integrations.

### 服务端点 (Endpoint)
The base endpoint follows the pattern:  
`https://api.aliyun.com/api/ebs/2021-07-30/{Action}` (for China regions)  
`https://api.alibabacloud.com/api/ebs/2021-07-30/{Action}` (for international regions)

Common regions include:
- `cn-hangzhou`
- `cn-shanghai`
- `cn-beijing`

### 同步调用模式
For synchronous APIs like `CreateDedicatedBlockStorageCluster`:
1. Send a POST request to the endpoint with JSON body containing required parameters.
2. Include the `Authorization` header with Bearer token.
3. The API returns a JSON response immediately with result (e.g., `DbscId`, `OrderId`) or error.
4. No polling is needed — the operation completes before the response is sent.

## 参数参考

### 创建专用块存储集群 (Create Dedicated Block Storage Cluster)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| RegionId | string | 是 | The ID of the region where the dedicated block storage cluster is located. You can call DescribeRegions to view the latest list of Alibaba Cloud regions. |
| Azone | string | 是 | The ID of the availability zone where the dedicated block storage cluster is located. You can call DescribeZones to get the list of availability zones. |
| DbscName | string | 是 | The name of the dedicated block storage cluster. |
| Capacity | integer | 是 | The capacity of the dedicated block storage cluster. The value range is 61440~2334720GiB (2280 TiB), with a minimum increment of 12288 GiB. |
| Type | string | 是 | The performance type of the dedicated block storage cluster. Valid values: Standard (basic type), Premium (performance type). |
| ResourceGroupId | string | 否 | The ID of the enterprise resource group where the dedicated block storage cluster is located. |
| Tag | array<object> | 否 | A list of tags, up to 20 items. |
| Period | integer | 否 | The duration for which the instance is purchased. Valid values: 6, 7, 8, 9, 10, 11, 12, 24, 36. |
| PeriodUnit | string | 否 | The time unit for the package-year-and-month duration, i.e., the unit of the Period parameter. Currently, only Month is supported. |
| DbscId | string | 否 | This parameter is deprecated. |

## 代码示例

### Create Dedicated Block Storage Cluster - curl - china

```bash
curl -X POST "https://api.aliyun.com/api/ebs/2021-07-30/CreateDedicatedBlockStorageCluster" \
  -H "Authorization: Bearer $ALIBABA_CLOUD_ACCESS_KEY_ID:$ALIBABA_CLOUD_ACCESS_KEY_SECRET" \
  -H "Content-Type: application/json" \
  -d '{
    "RegionId": "cn-hangzhou",
    "Azone": "cn-hangzhou-i",
    "DbscName": "my-dbsc-cluster",
    "Capacity": 61440,
    "Type": "Standard"
  }'
```

### Create Dedicated Block Storage Cluster - Python - china

```python
import os
import json
import requests

access_key_id = os.getenv("ALIBABA_CLOUD_ACCESS_KEY_ID")
access_key_secret = os.getenv("ALIBABA_CLOUD_ACCESS_KEY_SECRET")

url = "https://api.aliyun.com/api/ebs/2021-07-30/CreateDedicatedBlockStorageCluster"
headers = {
    "Authorization": f"Bearer {access_key_id}:{access_key_secret}",
    "Content-Type": "application/json"
}
payload = {
    "RegionId": "cn-hangzhou",
    "Azone": "cn-hangzhou-i",
    "DbscName": "my-dbsc-cluster",
    "Capacity": 61440,
    "Type": "Standard"
}

response = requests.post(url, headers=headers, data=json.dumps(payload))
print(response.json())
```

### Create Dedicated Block Storage Cluster - Java - china

```java
import java.io.*;
import java.net.*;
import java.nio.charset.StandardCharsets;
import com.google.gson.Gson;

public class CreateDBSC {
    public static void main(String[] args) throws IOException {
        String accessKeyId = System.getenv("ALIBABA_CLOUD_ACCESS_KEY_ID");
        String accessKeySecret = System.getenv("ALIBABA_CLOUD_ACCESS_KEY_SECRET");

        URL url = new URL("https://api.aliyun.com/api/ebs/2021-07-30/CreateDedicatedBlockStorageCluster");
        HttpURLConnection conn = (HttpURLConnection) url.openConnection();
        conn.setRequestMethod("POST");
        conn.setRequestProperty("Authorization", "Bearer " + accessKeyId + ":" + accessKeySecret);
        conn.setRequestProperty("Content-Type", "application/json");
        conn.setDoOutput(true);

        Gson gson = new Gson();
        String jsonInputString = gson.toJson(new Object() {
            String RegionId = "cn-hangzhou";
            String Azone = "cn-hangzhou-i";
            String DbscName = "my-dbsc-cluster";
            Integer Capacity = 61440;
            String Type = "Standard";
        });

        try (OutputStream os = conn.getOutputStream()) {
            byte[] input = jsonInputString.getBytes(StandardCharsets.UTF_8);
            os.write(input, 0, input.length);
        }

        try (BufferedReader br = new BufferedReader(
                new InputStreamReader(conn.getInputStream(), StandardCharsets.UTF_8))) {
            StringBuilder response = new StringBuilder();
            String responseLine;
            while ((responseLine = br.readLine()) != null) {
                response.append(responseLine.trim());
            }
            System.out.println(response.toString());
        }
    }
}
```

### Successful Response Example - JSON

```json
{
  "RequestId": "20758A-585D-4A41-A9B2-28DA8F4F****",
  "OrderId": "50155660025****",
  "DbscId": "dbsc-f8z4d3k4nsgg9okb****"
}
```

## 常见问题

Q: What regions support dedicated block storage clusters?
A: Dedicated block storage clusters are available in select regions including cn-hangzhou, cn-shanghai, and cn-beijing. Use the DescribeRegions API to get the full and up-to-date list.

Q: Why am I getting an authentication error when calling the API?
A: Ensure that your `Authorization` header uses the correct format: `Bearer <AccessKeyID>:<AccessKeySecret>`, and that both environment variables (`ALIBABA_CLOUD_ACCESS_KEY_ID` and `ALIBABA_CLOUD_ACCESS_KEY_SECRET`) are set correctly.

Q: Can I modify the capacity of a dedicated block storage cluster after creation?
A: No, the capacity is fixed at creation time. To change capacity, you must create a new cluster.

Q: What is the minimum and maximum capacity for a dedicated block storage cluster?
A: The capacity must be between 61440 GiB and 2334720 GiB (2280 TiB), in increments of 12288 GiB.

Q: Is the CreateDedicatedBlockStorageCluster API synchronous or asynchronous?
A: It is a synchronous API — the response is returned only after the cluster creation request has been accepted and an order ID is generated.