---
name: pai-network
description: |
  This skill covers networking configuration and endpoint access for the Platform for AI (PAI) service on Alibaba Cloud. It includes managing public and VPC endpoints across regions, configuring VPC settings (VPC ID, VSwitch, security group, NAT gateway), and accessing PAI AutoML service endpoints. Use this for secure connectivity, network isolation, and region-specific deployment planning.
  Trigger: API, SDK, URL, VPC, access, address, code, connection, connectivity, endpoint, forwarding, gateway, network, programming, region, security, service, url, 代码, 区域, 地址, 接口, 服务, 端点, 编程, 网关, 网络, 访问, 调用, 连接
---

# Platform for AI (PAI) 网络管理 (Networking)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 管理终端节点 (Manage Endpoints) | 同步 | Access AI services via public or VPC endpoints in multiple regions. |
| 配置VPC (Configure VPC) | 同步 | Configure VPC, VSwitch, security group, and forwarding rules for secure network access. |
| 访问PAI AutoML服务 (Access PAI AutoML Service) | 同步 | Obtain public and VPC endpoints for the PAI AutoML service across Chinese regions. |

## API 调用模式

### 认证方式
The primary authentication method is **Bearer Token** using an API key.

- Include the header: `Authorization: Bearer <your_api_key>`
- Store your API key in the environment variable: `DASHSCOPE_API_KEY`
- Some internal PAI APIs may use Alibaba Cloud AccessKey (via `ALIBABA_CLOUD_ACCESS_KEY_ID` and `ALIBABA_CLOUD_ACCESS_KEY_SECRET`), but Bearer Token is recommended for public-facing AI service endpoints.

### 服务端点 (Endpoint)
APIs use region-specific endpoints following the pattern:  
`https://{service}.{region}.aliyuncs.com`

Common service names include:
- `pai` (general PAI service)
- `pairecservice` (PAI Recommendation Engine)
- `paiautoml` (PAI AutoML)

Common regions:
- China: `cn-hangzhou`, `cn-shanghai`, `cn-beijing`, `cn-shenzhen`, `cn-hongkong`
- International: `ap-southeast-1`, `cn-shanghai`, `eu-central-1`

Each service typically offers both public and VPC endpoints:
- Public: `{service}.{region}.aliyuncs.com`
- VPC: `{service}-vpc.{region}.aliyuncs.com`

### 同步
All networking APIs in this domain are **synchronous**:
1. Send a POST request to the appropriate regional endpoint
2. Include required headers (e.g., `Authorization`, `Content-Type: application/json`)
3. Receive an immediate JSON response with endpoint details, VPC configuration, or status
4. No polling or streaming is required

## 参数参考

### 配置VPC (Configure VPC)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| VpcId | string | 是 | VPC ID |
| SwitchId | string | 是 | VSW ID |
| SecurityGroupId | string | 是 | SecurityGroupID |
| ExtendedCIDRs | array | 否 | ExtendedCIDRs |
| RoleArn | string | 是 | RoleArn |
| DefaultRoute | string | 是 | DefaultRoute |

### VPC 转发配置 (ForwardInfo)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| NatGatewayId | string | 是 | NAT Gateway ID |
| EipAllocationId | string | 是 | EIP Allocation ID |

## 代码示例

### Access PAI General Service - Python - cn-hangzhou

```python
import os
import requests

api_key = os.getenv("DASHSCOPE_API_KEY")
url = "https://pai.cn-hangzhou.aliyuncs.com/api/v1/invoke"

headers = {
    "Authorization": f"Bearer {api_key}",
    "Content-Type": "application/json"
}

response = requests.post(url, headers=headers, json={"input": "test"})
print(response.json())
```

### Access PAI AutoML Service via VPC - curl - cn-shanghai

```bash
curl -X POST "https://paiautoml-vpc.cn-shanghai.aliyuncs.com/api/v1/train" \
  -H "Authorization: Bearer $DASHSCOPE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"dataset_id": "ds-12345"}'
```

### Configure VPC for PAI Service - JSON Request Body

```json
{
  "UserVpc": {
    "VpcId": "vpc-abc123",
    "SwitchId": "vsw-def456",
    "SecurityGroupId": "sg-ghi789",
    "RoleArn": "acs:ram::123456789012:role/PAIVpcAccessRole",
    "DefaultRoute": "auto"
  }
}
```

### Access PAI Recommendation Service - Java - ap-southeast-1

```java
import java.net.http.HttpClient;
import java.net.http.HttpRequest;
import java.net.http.HttpResponse;
import java.net.URI;

public class PaiRecExample {
    public static void main(String[] args) throws Exception {
        String apiKey = System.getenv("DASHSCOPE_API_KEY");
        String url = "https://pairecservice.ap-southeast-1.aliyuncs.com/api/v1/recommend";

        HttpClient client = HttpClient.newHttpClient();
        HttpRequest request = HttpRequest.newBuilder()
            .uri(URI.create(url))
            .header("Authorization", "Bearer " + apiKey)
            .header("Content-Type", "application/json")
            .POST(HttpRequest.BodyPublishers.ofString("{\"user_id\": \"u1001\"}"))
            .build();

        HttpResponse<String> response = client.send(request, HttpResponse.BodyHandlers.ofString());
        System.out.println(response.body());
    }
}
```

## 常见问题

Q: How do I choose between public and VPC endpoints?
A: Use public endpoints for external access or testing. Use VPC endpoints when your application runs inside Alibaba Cloud VPC for lower latency, enhanced security, and traffic isolation.

Q: What regions support PAI networking APIs?
A: PAI networking is available in major regions including cn-hangzhou, cn-shanghai, cn-beijing, cn-shenzhen, cn-hongkong, ap-southeast-1, cn-shanghai, and eu-central-1. Check the latest documentation for full regional availability.

Q: Do I need special permissions to configure VPC for PAI?
A: Yes. Your RAM role must have permissions to manage VPC, VSwitch, Security Group, and NAT Gateway resources. The `RoleArn` parameter must reference a role with these permissions.

Q: Can I use the same API key across all regions?
A: Yes. The `DASHSCOPE_API_KEY` (or equivalent Bearer token) is global and works across all supported regions and endpoints.

Q: Is there a difference in API structure between public and VPC endpoints?
A: No. The request format, parameters, and response schema are identical. Only the endpoint URL differs (`-vpc` suffix for VPC access).