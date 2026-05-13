---
name: airec-instance
description: |
  This skill covers the AIRec Instance Management API, which allows developers to register and manage nonstandard machine models for deployment planning in AIRec. It includes synchronous API calls to add custom hardware configurations with parameters like cloud instance ID, product, feature, cluster type, server role group, machine type, OS, and template. Use this for integrating physical or virtual server specifications into AIRec's resource management system.
  Trigger: API, SDK, 代码, code, 编程, programming, 调用, 接口, instance API, machine model, nonstandard machine, add machine, hardware API, server API, deployment API, configuration API, instance management API, physical server, virtual instance, machine registration, model registration, API reference, synchronous API, instance configuration, 添加非标机型
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是以下路径选择 skill 的一种实现路径。如果你不确定该用哪条路径，先查看对应的 routing skill：

> - [部署AIRec服务](../../intent/airec-deploy-service/SKILL.md)
> - [排查AIRec部署失败问题](../../intent/airec-troubleshoot-failure/SKILL.md)


# AIRec 实例管理 (Instance Management)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 添加非标机型 (Add Nonstandard Machine Model) | 同步 | Register or add nonstandard machine models to the system for deployment and management. |

## API 调用模式

### 认证方式
The primary authentication method for the AIRec Instance Management API is **no authentication** (open access within internal networks).  
- No `Authorization` header is required.
- These endpoints are typically accessible only from within Alibaba’s internal network or via approved gateways.
- If external access is needed, ensure your request originates from an authorized environment (e.g., through a corporate proxy or VPC).

> **Note**: While no explicit credentials are used, access is controlled at the network level. Do not expose these endpoints publicly.

### 服务端点 (Endpoint)
The API uses region-agnostic HTTP endpoints. Common base URLs include:
- `http://apiServer address/addNonStandardMachineType`
- `http://zhuquenew.alibaba-inc.com/addNonStandardMachineType`

These are internal Alibaba endpoints and do not follow the standard `{product}.{region}.aliyuncs.com` pattern. They are accessible across all regions (`cn-hangzhou`, `cn-shanghai`, `cn-beijing`, etc.) as long as the caller is within the permitted network.

### 同步调用模式
The "添加非标机型" function uses a **synchronous** calling pattern:
1. Send a `GET` request to the endpoint with all required query parameters.
2. The server processes the request immediately and returns a response (typically success/failure status).
3. No polling or async result retrieval is needed — the operation completes in one round trip.

Key characteristics:
- Method: `GET`
- Parameters passed as URL query string
- Immediate JSON or plain-text response indicating success or error

## 参数参考

### 添加非标机型 (Add Nonstandard Machine Model)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| cloudId | string | 是 | The cloud instance ID for the project |
| product | string | 是 | The product corresponding to the nonstandard model |
| feature | string | 是 | The feature corresponding to the nonstandard model |
| clusterType | string | 是 | The cluster type corresponding to the nonstandard model |
| serverRoleGroup | string | 是 | The server role group corresponding to the nonstandard model |
| machineType | string | 是 | The code for the nonstandard model, such as Q45.22 |
| os | string | 否 | The operating system of the nonstandard model |
| template | string | 否 | The template of the nonstandard model |

## 代码示例

### Add Nonstandard Machine Model - Bash - All Regions

```bash
http://apiServer address/addNonStandardMachineType?cloudId=Cloud instance ID&product=ecs-blockstorage&feature=RiverHybrid&clusterType=RiverHybridCluster&serverRoleGroup=ChunkServer&machineType=N48.2B&os=AliOS5U7-x86-64&template=houyi_kvmserver_5u7_hybrid_private
```

### Add Nonstandard Machine Model with Different Product - Bash - All Regions

```bash
http://zhuquenew.alibaba-inc.com/addNonStandardMachineType?cloudId=liantong_8c9f&product=ecs&feature=controller&clusterType=Basic&serverRoleGroup=srgroup&machineType=Q46.22&os=AliOS6U2-x86-64&template=houyi_kvmserver_5u7_hybrid_private
```

### Python Requests Example - Python - All Regions

```python
import requests

url = "http://zhuquenew.alibaba-inc.com/addNonStandardMachineType"
params = {
    "cloudId": "test_cloud_123",
    "product": "airec",
    "feature": "ranking",
    "clusterType": "AIRecCluster",
    "serverRoleGroup": "InferenceServer",
    "machineType": "Q45.22",
    "os": "AliOS7U3-x86-64",
    "template": "airec_inference_template_v1"
}

response = requests.get(url, params=params)
print(response.text)
```

### Java HttpClient Example - Java - All Regions

```java
import java.net.URI;
import java.net.http.HttpClient;
import java.net.http.HttpRequest;
import java.net.http.HttpResponse;

public class AddNonstandardMachine {
    public static void main(String[] args) throws Exception {
        String url = "http://apiServer address/addNonStandardMachineType" +
                     "?cloudId=test_id" +
                     "&product=airec" +
                     "&feature=recommendation" +
                     "&clusterType=RecCluster" +
                     "&serverRoleGroup=FeatureServer" +
                     "&machineType=N48.2B" +
                     "&os=AliOS6U2-x86-64" +
                     "&template=rec_feature_template";

        HttpRequest request = HttpRequest.newBuilder()
                .uri(URI.create(url))
                .GET()
                .build();

        HttpResponse<String> response = HttpClient.newHttpClient()
                .send(request, HttpResponse.BodyHandlers.ofString());

        System.out.println(response.body());
    }
}
```

## 常见问题

Q: Do I need an API key or access token to call the instance management API?
A: No. The AIRec instance management endpoints do not require authentication headers. However, they are only accessible from within Alibaba’s internal network or approved environments.

Q: What happens if I omit a required parameter like `machineType` or `cloudId`?
A: The server will return an error response (often HTTP 400 or a plain-text error message) indicating that required parameters are missing. Always ensure all required fields are provided.

Q: Can I use POST instead of GET for adding nonstandard machine models?
A: Based on current documentation and examples, only `GET` requests with query parameters are supported. Do not use `POST` or JSON bodies unless explicitly documented.

Q: Are these endpoints available on the public internet?
A: No. These are internal Alibaba endpoints (e.g., `*.alibaba-inc.com`) and are not exposed to the public internet. Access requires being on the corporate network or using an internal gateway.

Q: How do I know if my nonstandard machine model was successfully registered?
A: The API returns a response immediately upon submission. A successful registration typically returns a success message or HTTP 200 status. Check the response body for confirmation details.