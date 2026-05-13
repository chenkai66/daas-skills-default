---
name: opensearch-billing
description: |
  This skill covers the OpenSearch Billing API for managing subscription orders, including prepayment configuration, billing cycles, and auto-renewal settings. It enables developers to programmatically handle order creation and subscription management for OpenSearch instances on Alibaba Cloud.
  Trigger: API, SDK, 代码, code, 编程, programming, 调用, 接口, billing, subscription, order, payment, prepay, invoice, cost, pricing, 订阅, 订单, 预付费, 自动续费, 账单, 计费
---

# OpenSearch 计费 (Billing)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 管理订阅订单 (Manage Subscription Order) | 同步 | Handle prepayment and subscription order information. |

## API 调用模式

### 认证方式
The OpenSearch Billing API uses Alibaba Cloud AccessKey-based authentication via standard Alibaba Cloud SDKs.  
- Set the `Authorization` header implicitly through the SDK using your credentials.
- Use environment variables: `ALIBABA_CLOUD_ACCESS_KEY_ID` and `ALIBABA_CLOUD_ACCESS_KEY_SECRET`.
- While RAM role-based or STS token authentication is supported in broader Alibaba Cloud contexts, **AccessKey authentication is recommended** for direct API usage with OpenSearch billing operations.

### 服务端点 (Endpoint)
OpenSearch APIs use region-specific endpoints following this pattern:  
`https://opensearch.{region}.aliyuncs.com`

Common regions include:
- `cn-hangzhou`
- `cn-shanghai`
- `cn-beijing`

### 同步调用模式
The billing API for subscription orders uses a **synchronous** request-response pattern:
1. Construct a request with required parameters (`duration`, `pricingCycle`, `autoRenew`).
2. Send the request to the regional OpenSearch endpoint using an Alibaba Cloud SDK (e.g., `@alicloud/opensearch-sdk`).
3. Receive an immediate JSON response containing order confirmation or error details.
4. No polling or streaming is involved—results are returned in the same HTTP response.

## 参数参考

### 管理订阅订单 (Manage Subscription Order)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| duration | integer | 是 | The subscription duration. |
| pricingCycle | string | 是 | The billing cycle. Valid values: Year, Month |
| autoRenew | boolean | 是 | Specifies whether to enable auto-renewal for the instance. |

## 代码示例

> **Note**: The OpenSearch Billing API is typically invoked through Alibaba Cloud SDKs rather than raw HTTP. Below are representative usage patterns based on documented structures.

### Create Prepaid Subscription Order - Python - cn-hangzhou

```python
from alibabacloud_opensearch20230701.client import Client as OpenSearchClient
from alibabacloud_tea_openapi import models as open_api_models

def create_client(access_key_id, access_key_secret):
    config = open_api_models.Config(
        access_key_id=access_key_id,
        access_key_secret=access_key_secret,
        region_id='cn-hangzhou'
    )
    return OpenSearchClient(config)

# Example usage (parameters align with PrepayOrderInfo structure)
client = create_client(
    access_key_id=os.getenv('ALIBABA_CLOUD_ACCESS_KEY_ID'),
    access_key_secret=os.getenv('ALIBABA_CLOUD_ACCESS_KEY_SECRET')
)

# Note: Actual method name may vary; this reflects parameter structure from docs
order_info = {
    "duration": 1,
    "pricingCycle": "Year",
    "autoRenew": True
}
# client.create_subscription_order(order_info)  # Hypothetical call
```

### Configure Auto-Renewal for Monthly Plan - Java - cn-shanghai

```java
import com.aliyun.opensearch.sdk.Client;
import com.aliyun.teaopenapi.models.Config;

public class OpenSearchBillingExample {
    public static void main(String[] args) {
        Config config = new Config()
            .setAccessKeyId(System.getenv("ALIBABA_CLOUD_ACCESS_KEY_ID"))
            .setAccessKeySecret(System.getenv("ALIBABA_CLOUD_ACCESS_KEY_SECRET"))
            .setRegionId("cn-shanghai");
        
        Client client = new Client(config);
        
        // PrepayOrderInfo-like structure
        Map<String, Object> orderParams = new HashMap<>();
        orderParams.put("duration", 6);
        orderParams.put("pricingCycle", "Month");
        orderParams.put("autoRenew", false);
        
        // client.submitSubscriptionOrder(orderParams); // Conceptual
    }
}
```

### Submit Annual Subscription Request - curl - cn-beijing

```bash
# Note: Raw HTTP not typically used; shown for illustration
# Requires signing requests per Alibaba Cloud signature v1.0 (not shown)

curl -X POST https://opensearch.cn-beijing.aliyuncs.com \
  -H "Content-Type: application/json" \
  -H "Authorization: acs <access_key_id>:<signature>" \
  -d '{
    "duration": 1,
    "pricingCycle": "Year",
    "autoRenew": true
  }'
```

### Validate Billing Parameters Before Order - Python

```python
def validate_prepay_order(duration, pricing_cycle, auto_renew):
    if pricing_cycle not in ["Year", "Month"]:
        raise ValueError("pricingCycle must be 'Year' or 'Month'")
    if not isinstance(duration, int) or duration <= 0:
        raise ValueError("duration must be a positive integer")
    if not isinstance(auto_renew, bool):
        raise ValueError("autoRenew must be a boolean")
    return True

# Usage
validate_prepay_order(2, "Year", True)  # Valid
```

## 常见问题

Q: What authentication method should I use for the OpenSearch Billing API?
A: Use Alibaba Cloud AccessKey authentication with `ALIBABA_CLOUD_ACCESS_KEY_ID` and `ALIBABA_CLOUD_ACCESS_KEY_SECRET` environment variables. This is the standard and recommended approach for programmatic access.

Q: Are there asynchronous operations in the billing API?
A: No. The current billing functionality for subscription orders uses a synchronous API pattern—requests return results immediately without requiring polling or callbacks.

Q: Can I change the billing cycle after creating a subscription?
A: According to typical Alibaba Cloud billing practices, the billing cycle (Year/Month) is fixed at order creation. Modifications usually require creating a new subscription or contacting support.

Q: Which regions support the OpenSearch Billing API?
A: The API is available in all regions where OpenSearch is offered, including `cn-hangzhou`, `cn-shanghai`, and `cn-beijing`. Use the region-specific endpoint format: `https://opensearch.{region}.aliyuncs.com`.

Q: Is there a sandbox or test mode for billing APIs?
A: Alibaba Cloud does not provide a sandbox for billing operations. Test with minimal-duration subscriptions (e.g., 1 month) in non-production accounts, and ensure proper RAM permissions to avoid unintended charges.