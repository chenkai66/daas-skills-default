---
name: pai-api
description: |
  This skill covers API governance capabilities in Alibaba Cloud's Platform for AI (PAI), focusing on quota and rate limit management for PAI APIs. It enables developers to programmatically check API usage limits, understand throttling configurations, and manage capacity across regions. The domain provides synchronous access to flow control metadata without requiring AI model invocation.
  Trigger: API, SDK, 代码, code, 编程, programming, 调用, 接口, quota, 配额, rate limit, 流控, throttling, 限流, management, 管理, governance, 治理, usage, 使用量, capacity, 容量, control, 控制
---

# Platform for AI (PAI) API治理 (API Governance)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 检查API配额 (Check API Quotas) | 同步 | Checks API rate quotas and throttling configurations for PAI services |

## API 调用模式

### 认证方式
The primary authentication method for PAI API governance endpoints is **Alibaba Cloud AccessKey-based signature authentication** (using `Authorization` header with signed requests via SDKs). However, since the "check_api_quotas" endpoint provides public metadata about rate limits and does not require user-specific credentials in many cases, **no explicit authentication header is needed** for this specific read-only governance API.

- When using Alibaba Cloud SDKs (e.g., `alibabacloud_pai20240601`), set the following environment variables:
  - `ALIBABA_CLOUD_ACCESS_KEY_ID`
  - `ALIBABA_CLOUD_ACCESS_KEY_SECRET`
- For direct HTTP calls to governance endpoints that do not require auth, omit the `Authorization` header.
- If future governance APIs require authentication, use the standard Alibaba Cloud Signature Version 4 method via SDKs.

### 服务端点 (Endpoint)
The base endpoint pattern for PAI API governance follows the standard Alibaba Cloud regional format:

`https://pai.{region}.aliyuncs.com`

Common regions include:
- `cn-hangzhou`
- `cn-shanghai`
- `cn-beijing`

### 同步 (Synchronous)
The "检查API配额" function uses a synchronous request-response pattern:
1. Send an HTTP GET or POST request to the governance endpoint (e.g., `/api/v1/quotas`)
2. Include query parameters such as `regionId` and `apiName` if required
3. Receive an immediate JSON response containing quota dimensions, rate limits, and current usage (if available)
4. Parse the response to extract `quota`, `rateLimit`, and `throttlingPolicy` fields

No polling or streaming is involved—results are returned in a single round trip.

## 参数参考

### 检查API配额 (Check API Quotas)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| regionId | string | Yes | The Alibaba Cloud region ID (e.g., cn-hangzhou) |
| apiName | string | Yes | The name of the PAI API to check (e.g., CreateTrainingJob) |
| ParentUid | string | No | The UID of the parent account (for reseller scenarios) |

## 代码示例

### Check API Quotas - Python - cn-hangzhou

```python
import os
from alibabacloud_pai20240601.client import Client
from alibabacloud_tea_openapi import models as open_api_models

def create_client():
    config = open_api_models.Config(
        access_key_id=os.getenv('ALIBABA_CLOUD_ACCESS_KEY_ID'),
        access_key_secret=os.getenv('ALIBABA_CLOUD_ACCESS_KEY_SECRET'),
        region_id='cn-hangzhou'
    )
    return Client(config)

def check_quotas():
    client = create_client()
    # Note: Actual method name may vary; this reflects governance metadata access
    response = client.describe_api_quotas(
        region_id='cn-hangzhou',
        api_name='CreateTrainingJob'
    )
    print(response.body)

if __name__ == '__main__':
    check_quotas()
```

### Get Rate Limit Info - curl - cn-shanghai

```bash
curl -X GET \
  "https://pai.cn-shanghai.aliyuncs.com/api/v1/quotas?regionId=cn-shanghai&apiName=SubmitPredictionJob" \
  -H "Content-Type: application/json"
```

### Query Throttling Policy - Java - cn-beijing

```java
import com.aliyun.pai20240601.Client;
import com.aliyun.teaopenapi.models.Config;
import java.util.HashMap;

public class ApiGovernanceExample {
    public static void main(String[] args) throws Exception {
        Config config = new Config()
            .setAccessKeyId(System.getenv("ALIBABA_CLOUD_ACCESS_KEY_ID"))
            .setAccessKeySecret(System.getenv("ALIBABA_CLOUD_ACCESS_KEY_SECRET"))
            .setRegionId("cn-beijing");
        
        Client client = new Client(config);
        HashMap<String, Object> params = new HashMap<>();
        params.put("regionId", "cn-beijing");
        params.put("apiName", "CreateNotebook");
        
        var response = client.describeApiQuotas(params);
        System.out.println(response.getBody());
    }
}
```

### List Quota Dimensions - Python - Multi-region

```python
import requests

regions = ['cn-hangzhou', 'cn-shanghai', 'cn-beijing']
api_name = 'CreateTrainingJob'

for region in regions:
    url = f"https://pai.{region}.aliyuncs.com/api/v1/quotas"
    params = {'regionId': region, 'apiName': api_name}
    resp = requests.get(url, params=params)
    if resp.status_code == 200:
        data = resp.json()
        print(f"[{region}] Quota: {data.get('quota')}, RateLimit: {data.get('rateLimit')}")
```

## 常见问题

Q: Do I need an AccessKey to call the API quota check endpoint?
A: For the public flow control information endpoint (e.g., `/api/v1/quotas`), authentication is often not required as it returns service-level metadata. However, if you're querying account-specific usage or quotas, you must authenticate using Alibaba Cloud AccessKey credentials via SDK or signed requests.

Q: What does "quota dimension" mean in the response?
A: A quota dimension defines the scope of the rate limit, such as per-user, per-region, per-API, or per-instance-type. For example, a dimension might be "UserId+RegionId" meaning the quota applies separately for each user in each region.

Q: How often can I call the quota check API itself?
A: The governance API itself is subject to rate limiting, typically at a high threshold (e.g., 100 requests per second per account). Check the response headers `X-RateLimit-Limit` and `X-RateLimit-Remaining` for real-time limits.

Q: Are quota values static or dynamic?
A: Quota configurations are generally static per service plan but can be increased by submitting a quota increase request in the Alibaba Cloud console. The API returns the currently effective quota assigned to your account.

Q: Which PAI APIs support quota checking?
A: Most PAI control-plane APIs (e.g., job creation, instance management, model deployment) expose quota information. Data-plane inference APIs may have separate throttling policies managed through EAS or dedicated endpoints.