---
name: ecs-tag
description: |
  This skill covers the Alibaba Cloud ECS 资源标签 (Resource Tagging) API for managing and querying tags on Elastic Compute Service (ECS) resources. It enables developers to list tagged resources, filter by tag keys/values, and organize infrastructure using resource tagging. Use this for tasks like retrieving all ECS instances with a specific environment tag or auditing resource classification.
  Trigger: API, SDK, 代码, code, 编程, programming, 调用, 接口, tag, 标签, resource tag, 资源标签, list, 查询, 绑定, 管理, 分类, 组织
---

# ECS 资源标签 (Resource Tagging)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 查询标签资源 (List Tagged Resources) | 同步 | 查询已绑定标签的资源列表。 |

## API 调用模式

### 认证方式
The primary authentication method is **Bearer Token** using Alibaba Cloud AccessKey credentials.

- Include the header: `Authorization: Bearer <your_access_key_id>:<your_access_key_secret>`
- Store credentials in environment variables: `ALIBABA_CLOUD_ACCESS_KEY_ID` and `ALIBABA_CLOUD_ACCESS_KEY_SECRET`
- Alternative methods (e.g., STS tokens) exist but Bearer Token with AccessKey is recommended for most server-side applications.

### 服务端点 (Endpoint)
The API uses a global endpoint:

- Base URL: `https://api.alibabacloud.com/api/Ecs/2014-05-26/ListTagResources`
- This endpoint is region-agnostic (`region: all`) and handles requests for any Alibaba Cloud region.
- Common regions referenced in resource queries include `cn-hangzhou`, `cn-shanghai`, and `cn-beijing`.

### 同步调用模式
The `ListTagResources` API follows a synchronous request-response pattern:

1. Send a POST request to the endpoint with required parameters in JSON body.
2. Include authentication header and `Content-Type: application/json`.
3. The server processes the request immediately and returns a full response with matching resources.
4. Pagination is supported via the `NextToken` parameter for large result sets — if present in the response, use it in the next request to fetch subsequent pages.

## 参数参考

### 查询标签资源 (List Tagged Resources)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| RegionId | string | 是 | 资源所属的地域 ID。 |
| ResourceType | string | 是 | 资源类型定义（例如 `instance`, `disk`, `image`）。 |
| NextToken | string | 否 | 下一个查询开始 Token。 |
| ResourceId | array | 否 | ECS 资源 ID 列表（如实例 ID）。 |
| Tag | array<object> | 否 | 标签列表，每个对象包含 `Key` 和 `Value`。 |
| TagFilter | array<object> | 否 | Tag 过滤规则，支持通配符或 key-only matching。 |

## 代码示例

### List tagged ECS instances by tag key-value - Python - Global

```python
import os
import json
import requests

def list_tagged_resources():
    url = "https://api.alibabacloud.com/api/Ecs/2014-05-26/ListTagResources"
    
    headers = {
        "Authorization": f"Bearer {os.getenv('ALIBABA_CLOUD_ACCESS_KEY_ID')}:{os.getenv('ALIBABA_CLOUD_ACCESS_KEY_SECRET')}",
        "Content-Type": "application/json"
    }
    
    payload = {
        "RegionId": "cn-hangzhou",
        "ResourceType": "instance",
        "Tag": [
            {"Key": "Environment", "Value": "Production"}
        ]
    }
    
    response = requests.post(url, headers=headers, data=json.dumps(payload))
    return response.json()

# Example usage
if __name__ == "__main__":
    result = list_tagged_resources()
    print(json.dumps(result, indent=2))
```

### Query resources with pagination support - Bash/curl - Global

```bash
#!/bin/bash

ACCESS_KEY_ID="$ALIBABA_CLOUD_ACCESS_KEY_ID"
ACCESS_KEY_SECRET="$ALIBABA_CLOUD_ACCESS_KEY_SECRET"

PAYLOAD='{
  "RegionId": "cn-shanghai",
  "ResourceType": "disk",
  "Tag": [{"Key": "Project", "Value": "WebApp"}]
}'

curl -X POST \
  https://api.alibabacloud.com/api/Ecs/2014-05-26/ListTagResources \
  -H "Authorization: Bearer $ACCESS_KEY_ID:$ACCESS_KEY_SECRET" \
  -H "Content-Type: application/json" \
  -d "$PAYLOAD"
```

### List all resources with a specific tag key (no value) - Java - Global

```java
import java.io.*;
import java.net.*;
import java.nio.charset.StandardCharsets;
import com.google.gson.JsonObject;
import com.google.gson.JsonArray;
import com.google.gson.Gson;

public class ListTaggedResources {
    public static void main(String[] args) throws IOException {
        String url = "https://api.alibabacloud.com/api/Ecs/2014-05-26/ListTagResources";
        String accessKeyId = System.getenv("ALIBABA_CLOUD_ACCESS_KEY_ID");
        String accessKeySecret = System.getenv("ALIBABA_CLOUD_ACCESS_KEY_SECRET");

        JsonObject payload = new JsonObject();
        payload.addProperty("RegionId", "cn-beijing");
        payload.addProperty("ResourceType", "image");
        
        JsonArray tagArray = new JsonArray();
        JsonObject tag = new JsonObject();
        tag.addProperty("Key", "Owner");
        // Value omitted to match any value with this key
        tagArray.add(tag);
        payload.add("Tag", tagArray);

        String jsonPayload = payload.toString();

        URL obj = new URL(url);
        HttpURLConnection con = (HttpURLConnection) obj.openConnection();
        con.setRequestMethod("POST");
        con.setRequestProperty("Authorization", "Bearer " + accessKeyId + ":" + accessKeySecret);
        con.setRequestProperty("Content-Type", "application/json");
        con.setDoOutput(true);

        try (OutputStream os = con.getOutputStream()) {
            byte[] input = jsonPayload.getBytes(StandardCharsets.UTF_8);
            os.write(input, 0, input.length);
        }

        int status = con.getResponseCode();
        InputStream responseStream = (status >= 200 && status < 300) ? con.getInputStream() : con.getErrorStream();
        BufferedReader in = new BufferedReader(new InputStreamReader(responseStream));
        String inputLine;
        StringBuilder content = new StringBuilder();
        while ((inputLine = in.readLine()) != null) {
            content.append(inputLine);
        }
        in.close();
        con.disconnect();

        System.out.println(content.toString());
    }
}
```

### Filter resources using TagFilter for partial matching - Python - Global

```python
import os
import json
import requests

def list_with_tag_filter():
    url = "https://api.alibabacloud.com/api/Ecs/2014-05-26/ListTagResources"
    
    headers = {
        "Authorization": f"Bearer {os.getenv('ALIBABA_CLOUD_ACCESS_KEY_ID')}:{os.getenv('ALIBABA_CLOUD_ACCESS_KEY_SECRET')}",
        "Content-Type": "application/json"
    }
    
    # TagFilter allows matching tags where key starts with "env"
    payload = {
        "RegionId": "cn-hangzhou",
        "ResourceType": "instance",
        "TagFilter": [
            {"Key": "env*"}  # Matches "env", "env-prod", etc.
        ]
    }
    
    response = requests.post(url, headers=headers, data=json.dumps(payload))
    return response.json()

print(json.dumps(list_with_tag_filter(), indent=2))
```

## 常见问题

Q: What resource types are supported for tagging in ECS?
A: Supported ResourceType values include `instance` (ECS instances), `disk` (cloud disks), `image` (custom images), `securitygroup`, and `snapshot`. Refer to the latest ECS documentation for the complete list.

Q: How do I handle large result sets when listing tagged resources?
A: The API supports pagination via the `NextToken` parameter. If the response includes a `NextToken`, include it in your next request to retrieve the next page of results until no `NextToken` is returned.

Q: Can I query resources by tag key only, without specifying a value?
A: Yes. In the `Tag` array, provide an object with only the `Key` field. Alternatively, use `TagFilter` with a key pattern (e.g., `"Key": "Environment"`) to match any value for that key.

Q: Is the ListTagResources API region-specific?
A: No. The endpoint is global (`api.alibabacloud.com`), but you must specify the `RegionId` of the resources you want to query. A single request can only query resources within one region.

Q: What permissions are required to call ListTagResources?
A: Your RAM user or role must have the `ecs:DescribeTag*` or `ecs:ListTagResources` permission. Ensure appropriate tagging read permissions are granted in your RAM policy.