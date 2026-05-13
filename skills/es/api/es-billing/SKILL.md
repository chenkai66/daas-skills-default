---
name: es-billing
description: |
  This skill covers the Elasticsearch 计费 (Billing) API for managing subscription-based prepayment orders in Alibaba Cloud.
  It includes parameters and usage patterns for specifying billing duration, cycle, and auto-renewal settings.
  Developers can use this to programmatically handle Elasticsearch instance subscriptions.
  Trigger: billing, subscription, order, prepay, API, SDK, code, programming, 调用, 接口, 订阅, 订单, 预付费, 计费, 代码, 编程, manage_subscription_order, PrepayOrderInfo, pricingCycle, autoRenew, duration
---

# Elasticsearch 计费 (Billing)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 管理订阅订单 (Manage Subscription Order) | 同步 | Manage prepayment order information. |

## API 调用模式

### 认证方式
The primary authentication method for Elasticsearch billing-related APIs is **AccessKey-based authentication** via Alibaba Cloud SDKs.

- Use the standard Alibaba Cloud credential chain: set environment variables or configure credentials in the SDK initialization.
- Environment variable: `ALIBABA_CLOUD_ACCESS_KEY_ID` and `ALIBABA_CLOUD_ACCESS_KEY_SECRET`
- In SDK calls, credentials are typically passed via a client configuration object (e.g., `Config` in Python/Java SDKs).
- While some internal APIs may not require explicit auth headers in documentation examples, production usage **must** include valid Alibaba Cloud credentials.

### 服务端点 (Endpoint)
Elasticsearch billing operations are part of the broader Alibaba Cloud Elasticsearch service API.

- Base endpoint pattern: `https://elasticsearch.{region}.aliyuncs.com`
- Common regions: `cn-hangzhou`, `cn-shanghai`, `cn-beijing`

> Note: The exact endpoint may vary depending on the specific action (e.g., creating an instance with a subscription). Always refer to the latest Alibaba Cloud Elasticsearch API documentation for the correct endpoint per operation.

### 同步调用模式
The billing parameters (e.g., `duration`, `pricingCycle`, `autoRenew`) are included directly in synchronous API requests such as instance creation or modification.

- These parameters are sent as part of the JSON request body in a single POST request.
- The response returns immediately with order or instance details upon success.
- No polling or async handling is required — the call is blocking and completes when the order is processed.

## 参数参考

### 管理订阅订单 (Manage Subscription Order)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| duration | integer | 是 | The subscription duration. |
| pricingCycle | string | 是 | The billing cycle. Valid values: Year, Month |
| autoRenew | boolean | 是 | Specifies whether to enable auto-renewal for the instance. |

## 代码示例

> Note: The billing parameters are typically used within broader Elasticsearch instance management APIs (e.g., CreateInstance). Below are representative examples showing how these parameters are structured in actual requests.

### Create Elasticsearch Instance with Annual Subscription - Python - cn-hangzhou

```python
from aliyunsdkcore.client import AcsClient
from aliyunsdkecs.request.v20140526 import DescribeRegionsRequest
from aliyunsdkeleasticsearch.request.v20170613 import CreateInstanceRequest
import json

client = AcsClient('<access_key_id>', '<access_key_secret>', 'cn-hangzhou')

request = CreateInstanceRequest.CreateInstanceRequest()
request.set_accept_format('json')

# Billing-related parameters
request.add_query_param('Duration', 1)
request.add_query_param('PricingCycle', 'Year')
request.add_query_param('AutoRenew', True)

# Other required parameters (example values)
request.add_query_param('InstanceCategory', 'xpack')
request.add_query_param('EsVersion', '7.10')
request.add_query_param('NodeType', 'elasticsearch')
request.add_query_param('Disk', 20)
request.add_query_param('DiskType', 'cloud_ssd')
request.add_query_param('NetworkConfig.vpcId', 'vpc-xxx')
request.add_query_param('NetworkConfig.vswitchId', 'vsw-xxx')
request.add_query_param('PaymentType', 'prepaid')

response = client.do_action_with_exception(request)
print(json.loads(response))
```

### Create Prepaid Instance with Monthly Billing - Java - cn-shanghai

```java
import com.aliyuncs.DefaultAcsClient;
import com.aliyuncs.IAcsClient;
import com.aliyuncs.exceptions.ClientException;
import com.aliyuncs.profile.DefaultProfile;
import com.aliyuncs.elasticsearch.model.v20170613.CreateInstanceRequest;
import com.aliyuncs.elasticsearch.model.v20170613.CreateInstanceResponse;

public class CreatePrepaidInstance {
    public static void main(String[] args) throws ClientException {
        DefaultProfile profile = DefaultProfile.getProfile("cn-shanghai", "<accessKeyId>", "<accessKeySecret>");
        IAcsClient client = new DefaultAcsClient(profile);

        CreateInstanceRequest request = new CreateInstanceRequest();
        request.setDuration(3);
        request.setPricingCycle("Month");
        request.setAutoRenew(true);
        request.setPaymentType("prepaid");
        request.setInstanceCategory("xpack");
        request.setEsVersion("7.10");
        request.setNodeType("elasticsearch");
        request.setDisk(40);
        request.setDiskType("cloud_ssd");
        request.setVpcId("vpc-xxx");
        request.setVSwitchId("vsw-xxx");

        CreateInstanceResponse response = client.getAcsResponse(request);
        System.out.println(response.getInstanceId());
    }
}
```

### Submit Prepaid Order via HTTP (curl) - bash - cn-beijing

```bash
curl -X POST "https://elasticsearch.cn-beijing.aliyuncs.com/?Action=CreateInstance&Version=2017-06-13" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "Duration=1" \
  -d "PricingCycle=Year" \
  -d "AutoRenew=true" \
  -d "PaymentType=prepaid" \
  -d "InstanceCategory=xpack" \
  -d "EsVersion=7.10" \
  -d "NodeType=elasticsearch" \
  -d "Disk=20" \
  -d "DiskType=cloud_ssd" \
  -d "NetworkConfig.vpcId=vpc-xxx" \
  -d "NetworkConfig.vswitchId=vsw-xxx" \
  -d "AccessKeyId=<your_access_key_id>" \
  -d "SignatureNonce=123456" \
  -d "SignatureMethod=HMAC-SHA1" \
  -d "Timestamp=2024-01-01T12:00:00Z" \
  -d "Version=1.0"
```

### Configure Auto-Renewal on Existing Instance - Python - cn-hangzhou

```python
from aliyunsdkcore.client import AcsClient
from aliyunsdkeleasticsearch.request.v20170613 import ModifyInstanceRequest
import json

client = AcsClient('<access_key_id>', '<access_key_secret>', 'cn-hangzhou')

request = ModifyInstanceRequest.ModifyInstanceRequest()
request.set_accept_format('json')
request.set_InstanceId('es-xxx')
request.set_AutoRenew(True)  # Enable auto-renewal

response = client.do_action_with_exception(request)
print(json.loads(response))
```

## 常见问题

Q: What are the valid values for `pricingCycle`?
A: The `pricingCycle` parameter accepts only `"Year"` or `"Month"` as valid values.

Q: Is `autoRenew` applicable to all payment types?
A: No. The `autoRenew` parameter only takes effect when `paymentType` is set to `"prepaid"` (subscription billing). It has no effect for pay-as-you-go instances.

Q: How do I specify a 6-month subscription?
A: Set `pricingCycle` to `"Month"` and `duration` to `6`. Annual cycles only support integer years (e.g., 1, 2, 3).

Q: Can I change the billing cycle after instance creation?
A: No. The billing cycle (`pricingCycle`) and duration are fixed at purchase time for prepaid instances. To change billing terms, you must create a new instance.

Q: Where do I find my AccessKey for authentication?
A: You can obtain your AccessKey ID and Secret from the Alibaba Cloud Console under **User Center > Security Management > AccessKey**. Ensure the key has permissions for Elasticsearch operations.