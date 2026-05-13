---
name: pai-product
description: |
  This skill enables developers to interact with the Platform for AI (PAI) Product Catalog & Billing APIs to list available products and create purchase orders. It supports pay-as-you-go billing for PAI, DataWorks, OSS, and MaxCompute. Use this for product discovery, order creation, and managing subscriptions programmatically.
  Trigger: API, SDK, 代码, code, 编程, programming, 调用, 接口, product, order, purchase, buy, catalog, 产品, 订单, 购买, 目录, list, create, 产品目录, 计费, billing, pricing, subscription
---

# Platform for AI (PAI) 产品目录与计费 (Product Catalog & Billing)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 管理产品 (Manage Products) | 同步 | Lists available products and creates purchase orders for PAI, DataWorks, OSS, and MaxCompute using pay-as-you-go billing. |

## API 调用模式

### 认证方式
The primary authentication method is **Bearer Token** via the `Authorization` header.

- Use the header: `Authorization: Bearer <your_api_key>`
- Store your credential in the environment variable: `ALIBABA_CLOUD_ACCESS_TOKEN`
- While Alibaba Cloud also supports AccessKey-based authentication for other services, the PAI Product Catalog & Billing APIs documented here exclusively use Bearer Token (access token) obtained via OAuth or RAM roles.

### 服务端点 (Endpoint)
APIs use a fixed base URL pattern depending on your region:

- China regions: `https://api.aliyun.com/api/AIWorkSpace/2021-02-04`
- International regions: `https://api.alibabacloud.com/api/AIWorkSpace/2021-02-04`

Common regions include `cn-hangzhou`, `cn-shanghai`, and `ap-southeast-1`. However, these APIs are **global** and do not require region-specific endpoints—the above base URLs route requests appropriately.

### 同步 (Synchronous)
All operations in this domain are synchronous:
1. Send a GET or POST request to the endpoint with required parameters and `Authorization` header.
2. The server processes the request immediately.
3. A JSON response is returned with results (e.g., product list or order ID).
4. No polling or streaming is needed—handle the response directly.

For `ListProducts`: use HTTP GET with query parameters.  
For `CreateProductOrders`: use HTTP POST with a JSON body.

## 参数参考

### 管理产品 (Manage Products)

#### ListProducts Parameters

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| ProductCodes | string | false | The product codes, separated by commas. Supported codes: DataWorks_share, MaxCompute_share, PAI_share, OSS_share. |
| ServiceCodes | string | false | The service codes, separated by commas. |
| Verbose | boolean | false | Whether to return detailed information. |

#### CreateProductOrders Parameters

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| AutoPay | boolean | false | Specifies whether to automatically pay for all products listed in the Products parameter. |
| Products | array<object> | false | The list of products to purchase. Each object contains ProductCode, ChargeType, OrderType, PricingCycle, Duration, and InstanceProperties. |
| AutoRenew | boolean | false | Specifies whether to enable auto-renewal. |
| ProductCode | string | false | The product code. Supported: DataWorks_share, MaxCompute_share, PAI_share, OSS_share. |
| ChargeType | string | false | The billing method. Currently, only POSTPAY is supported. |
| OrderType | string | false | The order type. Currently, only BUY is supported. |
| PricingCycle | string | false | The billing cycle. Supported values: Month, Hour. |
| Duration | integer | false | The subscription duration. Used with PricingCycle. Currently, only 1 is supported. |
| InstanceProperties | array<object> | false | The list of instance properties. Each has Code, Name, and Value. |
| Code | string | false | The code of the instance property. |
| Name | string | false | The name of the instance property. |
| Value | string | false | The value of the instance property. |

## 代码示例

### List Available Products - curl - china

```bash
curl -X GET "https://api.aliyun.com/api/AIWorkSpace/2021-02-04/ListProducts?ProductCodes=PAI_share,OSS_share" \
  -H "Authorization: Bearer $ALIBABA_CLOUD_ACCESS_TOKEN"
```

### Create a Pay-as-you-go Order for PAI - Python - international

```python
import os
import json
import requests

url = "https://api.alibabacloud.com/api/AIWorkSpace/2021-02-04/CreateProductOrders"
headers = {
    "Authorization": f"Bearer {os.getenv('ALIBABA_CLOUD_ACCESS_TOKEN')}",
    "Content-Type": "application/json"
}
payload = {
    "Products": [
        {
            "ProductCode": "PAI_share",
            "ChargeType": "POSTPAY",
            "OrderType": "BUY",
            "PricingCycle": "Hour",
            "Duration": 1
        }
    ],
    "AutoPay": True
}

response = requests.post(url, headers=headers, data=json.dumps(payload))
print(response.json())
```

### Create Product Order with Instance Properties - Java - china

```java
import java.io.*;
import java.net.http.*;
import java.net.URI;
import java.util.*;
import com.fasterxml.jackson.databind.ObjectMapper;

public class CreateProductOrder {
    public static void main(String[] args) throws Exception {
        String accessToken = System.getenv("ALIBABA_CLOUD_ACCESS_TOKEN");
        String url = "https://api.aliyun.com/api/AIWorkSpace/2021-02-04/CreateProductOrders";

        Map<String, Object> product = new HashMap<>();
        product.put("ProductCode", "DataWorks_share");
        product.put("ChargeType", "POSTPAY");
        product.put("OrderType", "BUY");
        product.put("PricingCycle", "Month");
        product.put("Duration", 1);

        List<Map<String, String>> instanceProps = new ArrayList<>();
        Map<String, String> prop = new HashMap<>();
        prop.put("Code", "region");
        prop.put("Name", "RegionId");
        prop.put("Value", "cn-hangzhou");
        instanceProps.add(prop);
        product.put("InstanceProperties", instanceProps);

        Map<String, Object> requestBody = new HashMap<>();
        requestBody.put("Products", Arrays.asList(product));
        requestBody.put("AutoPay", true);

        HttpClient client = HttpClient.newHttpClient();
        HttpRequest request = HttpRequest.newBuilder()
            .uri(URI.create(url))
            .header("Authorization", "Bearer " + accessToken)
            .header("Content-Type", "application/json")
            .POST(HttpRequest.BodyPublishers.ofString(new ObjectMapper().writeValueAsString(requestBody)))
            .build();

        HttpResponse<String> response = client.send(request, HttpResponse.BodyHandlers.ofString());
        System.out.println(response.body());
    }
}
```

### Example Response for CreateProductOrders - JSON - all

```json
{
  "RequestId": "ksdjf-jksd-*****slkdjf",
  "OrderId": "210292536260646",
  "Message": "Normal",
  "BuyProductRequestId": "3ed6a882-0d85-4dd8-ad36-cd8d74ab9fdb",
  "ProductIds": [""]
}
```

## 常见问题

Q: What product codes are supported for purchase via CreateProductOrders?
A: Supported product codes include: DataWorks_share, MaxCompute_share, PAI_share, and OSS_share. These correspond to shared pay-as-you-go offerings of those services.

Q: Can I use AccessKey ID and Secret for authentication instead of a Bearer token?
A: No. The documented endpoints for ListProducts and CreateProductOrders require a Bearer token in the Authorization header. Obtain this token via Alibaba Cloud’s OAuth flow or RAM role assumption.

Q: Is it possible to purchase reserved instances or subscription plans?
A: Currently, only pay-as-you-go (POSTPAY) billing is supported, with PricingCycle limited to Hour or Month and Duration fixed to 1. Reserved capacity or long-term subscriptions are not available through this API.

Q: Why is my CreateProductOrders request failing with a permission error?
A: Ensure your access token has the necessary permissions for product ordering (e.g., `BssOrderAccess` or equivalent). Also verify that AutoPay is set to true if you intend immediate payment—orders may be created but not activated otherwise.

Q: Are these APIs region-specific?
A: No. The endpoints are global. Use `api.aliyun.com` for China accounts and `api.alibabacloud.com` for international accounts, regardless of the target service region (e.g., cn-hangzhou). Instance properties like RegionId are specified in the request body.