---
name: pai-scene
description: |
  This skill covers the Platform for AI (PAI) Scene Management API, which allows developers to delete application scenes used in recommendation or AI workflows. It provides guidance on synchronous API usage, authentication, endpoints, and error handling.
  Trigger: API, SDK, 代码, code, 编程, programming, 调用, 接口, scene, application scene, use case, 场景管理, delete scene, PAI, Alibaba Cloud, PAI Scene, manage scenes, scene deletion, AI scene, workflow scene
---

# Platform for AI (PAI) 场景管理 (Scene Management)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 管理场景 (Manage Scenes) | 同步 | Delete scenes. |

## API 调用模式

### 认证方式
The primary authentication method for the PAI Scene Management API is **Alibaba Cloud AccessKey-based signature authentication** (using `Authorization` header with signed requests). However, the documented `DeleteScene` endpoint does not specify explicit authentication headers in its example, suggesting it may rely on transport-layer security via Alibaba Cloud API Gateway with implicit credential binding.

For general Alibaba Cloud API calls:
- Use the `Authorization` header formatted as a signed request per [Alibaba Cloud Signature Version 4](https://www.alibabacloud.com/help/en/doc-detail/signature-version-4)
- Store credentials in environment variables: `ALIBABA_CLOUD_ACCESS_KEY_ID` and `ALIBABA_CLOUD_ACCESS_KEY_SECRET`
- When using official SDKs (e.g., `alibabacloud_pairecservice20221213`), pass credentials via client configuration

> **Recommendation**: Use the official Alibaba Cloud SDK for PAI, which handles authentication automatically when credentials are set in environment variables or passed explicitly.

### 服务端点 (Endpoint)
The base endpoint for the Scene Management API is:

```text
https://api.alibabacloud.com/api/PaiRecService/2022-12-13/DeleteScene
```

This endpoint is **global** (`region: all`) and does not require region-specific routing. However, for other PAI services that are region-dependent, the standard pattern is:

```text
https://pai.{region}.aliyuncs.com
```

Common regions include: `cn-hangzhou`, `cn-shanghai`, `cn-beijing`.

### 同步 (Synchronous)
The `DeleteScene` API uses a **synchronous** calling pattern:
1. Send an HTTP `DELETE` request directly to the endpoint
2. Include required parameters (e.g., `SceneId`) in the query string or request context
3. Receive an immediate JSON response indicating success or failure
4. Parse the response for `RequestId` (for tracing) and error codes

No polling or streaming is involved. The operation completes in a single round-trip.

## 参数参考

### 管理场景 (Manage Scenes)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| SceneId | string | 是 | The unique identifier of the scene to be deleted. |

> Note: Additional parameters may be passed via HTTP headers or query string depending on SDK implementation. Refer to the specific SDK documentation for full details.

## 代码示例

### Delete a Scene - Python - Global

```python
# This example uses the official Alibaba Cloud SDK for PAI Rec Service
from alibabacloud_pairecservice20221213.client import Client
from alibabacloud_tea_openapi import models as open_api_models

def create_client(access_key_id, access_key_secret):
    config = open_api_models.Config(
        access_key_id=access_key_id,
        access_key_secret=access_key_secret,
        endpoint='pai.cn-hangzhou.aliyuncs.com'  # Example region; adjust as needed
    )
    return Client(config)

def delete_scene(client, scene_id):
    # Note: Actual method name and parameters depend on SDK version
    # This is a representative example based on standard Alibaba Cloud SDK patterns
    request = {
        'scene_id': scene_id
    }
    response = client.delete_scene(request)
    return response

# Usage
# client = create_client(os.getenv('ALIBABA_CLOUD_ACCESS_KEY_ID'), os.getenv('ALIBABA_CLOUD_ACCESS_KEY_SECRET'))
# result = delete_scene(client, 'your-scene-id')
```

### Delete a Scene via Direct HTTP Request - Bash

```bash
# Using curl to call the DeleteScene API directly
# Note: Real-world usage requires proper request signing per Alibaba Cloud standards
SCENE_ID="your-scene-id"
ACCESS_KEY_ID="your-access-key-id"
ACCESS_KEY_SECRET="your-access-key-secret"

# This is a simplified example; actual request must be signed
curl -X DELETE \
  "https://api.alibabacloud.com/api/PaiRecService/2022-12-13/DeleteScene?SceneId=${SCENE_ID}" \
  -H "Content-Type: application/json"
```

### Initialize PAI Client - Java - cn-hangzhou

```java
import com.aliyun.pairecservice20221213.Client;
import com.aliyun.teaopenapi.models.Config;

public class PaiSceneExample {
    public static Client createClient(String accessKeyId, String accessKeySecret) throws Exception {
        Config config = new Config()
            .setAccessKeyId(accessKeyId)
            .setAccessKeySecret(accessKeySecret)
            .setEndpoint("pai.cn-hangzhou.aliyuncs.com");
        return new Client(config);
    }

    // Use client to call deleteScene (method name may vary by SDK version)
}
```

### Error Handling Pattern - Python

```python
from alibabacloud_tea_util import models as util_models

try:
    response = client.delete_scene(delete_scene_request)
    print(f"Success: RequestId={response.body.request_id}")
except Exception as e:
    print(f"Error: {e.message}")
    # Handle specific error codes like InvalidSceneId, SceneInUse, etc.
```

## 常见问题

Q: What permissions are required to delete a scene in PAI?
A: Your Alibaba Cloud RAM user must have the `pai:DeleteScene` permission attached via a policy. Ensure the scene belongs to your Alibaba Cloud account and region.

Q: Can I delete a scene that is currently in use by a recommendation instance?
A: No. The API will return an error (e.g., `SceneInUse`) if the scene is associated with an active workflow or experiment. You must disassociate the scene first.

Q: Is the DeleteScene API idempotent?
A: Yes. Deleting a non-existent scene typically returns a success response or a specific "not found" error that can be safely ignored, depending on the backend implementation.

Q: Why am I getting a 403 Forbidden error when calling DeleteScene?
A: This usually indicates missing or incorrect authentication credentials, or insufficient RAM permissions. Verify your `AccessKey` pair and ensure the RAM policy grants `pai:DeleteScene` on the target resource.

Q: Does the Scene Management API support asynchronous deletion?
A: No. The current `DeleteScene` operation is synchronous and completes immediately. There is no async_task or polling mechanism for this function.