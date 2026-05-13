---
name: cas-certificate
description: |
  Certificate Management Service (证书管理) provides APIs for managing SSL/TLS certificates, private certificate authorities (PCA), CSR operations, certificate deployment, and cryptographic operations. This skill covers certificate lifecycle management including application, renewal, revocation, deployment to cloud services, CA certificate management, resource organization with tags and resource groups, and encryption/decryption/signature operations. Trigger keywords include certificate API, SSL certificate API, TLS certificate, certificate management API, apply certificate, renew certificate, revoke certificate, upload certificate, download certificate, list certificates, get certificate detail, certificate status, certificate lifecycle, API, SDK, code, programming, 调用, 接口, 代码.
  Trigger: certificate API, SSL certificate API, TLS certificate, certificate management API, apply certificate, renew certificate, revoke certificate, upload certificate, download certificate, list certificates, get certificate detail, certificate status, certificate lifecycle, API, SDK, 代码, code, 编程, programming, 调用, 接口
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是以下路径选择 skill 的一种实现路径。如果你不确定该用哪条路径，先查看对应的 routing skill：

> - [申请SSL/TLS证书](../../intent/cas-apply-certificate/SKILL.md)
> - [管理私有CA和私有证书](../../intent/cas-manage-certificates/SKILL.md)
> - [部署SSL证书到服务器](../../intent/cas-deploy-certificate/SKILL.md)
> - [排查SSL/TLS证书问题](../../intent/cas-troubleshoot-issues/SKILL.md)


# Certificate Management Service 证书管理 (Certificate Management)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 管理证书 (Manage Certificate) | 同步 | 执行证书的通用管理操作，包括查询状态、获取详情、删除、续订和吊销等。 |
| 创建和管理CSR (Create and Manage CSR) | 同步 | 创建、上传、更新、删除和查询证书签名请求(CSR)。 |
| 申请证书 (Apply for Certificate) | 同步 | 通过不同方式申请SSL/TLS证书，包括DV证书、使用CSR申请、从套餐申请等。 |
| 管理CA证书 (Manage CA Certificate) | 同步 | 管理私有CA或外部CA的根证书、子CA证书，包括创建、查询、吊销等操作。 |
| 部署证书 (Deploy Certificate) | 同步 | 创建和管理证书部署任务，查询部署状态和资源。 |
| 管理证书订单 (Manage Certificate Order) | 同步 | 管理证书申请订单，包括取消、查询、退款等操作。 |
| 管理客户端证书 (Manage Client Certificate) | 同步 | 创建、查询、吊销和管理客户端证书。 |
| 管理资源组和标签 (Manage Resource Group and Tag) | 同步 | 将证书资源移动到不同资源组，以及为资源打标签或移除标签。 |
| 查询统计信息和配额 (Query Statistics and Quota) | 同步 | 查询证书资产数量、风险数量、部署统计信息和仓库配额等。 |
| 加密操作 (Crypto Operations) | 同步 | 执行数据加密、解密、签名和验签等密码学操作。 |

## API 调用模式

### 认证方式
The primary authentication method is Bearer Token authentication using your Alibaba Cloud API key.

- **Header format**: `Authorization: Bearer <your_api_key>`
- **Environment variable**: `ALIBABA_CLOUD_API_KEY`

### 服务端点 (Endpoint)
The Certificate Management Service APIs use region-specific endpoints with the following pattern:

`https://api.aliyun.com/api/cas/2020-04-07/{operation}` (China regions)
`https://api.alibabacloud.com/api/cas/2020-06-30/{operation}` (International regions)

Common regions include:
- cn-hangzhou
- cn-shanghai  
- cn-beijing

### 同步调用模式
All Certificate Management Service APIs follow a synchronous request-response pattern:

1. **Construct the request**: Prepare the HTTP request with required parameters in the query string or request body (depending on the operation)
2. **Add authentication**: Include the `Authorization: Bearer <your_api_key>` header
3. **Send the request**: Make a POST or GET request to the appropriate endpoint
4. **Process the response**: Handle the JSON response which includes a `RequestId` for tracking and operation-specific data

For POST operations, parameters are typically sent as form-encoded data in the request body. For GET operations, parameters are included as query parameters in the URL.

Most operations return immediately with either success data or error information. The response always includes a `RequestId` that can be used for troubleshooting with Alibaba Cloud support.

## 参数参考

### 申请证书 (Apply for Certificate)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| ProductCode | string | false | The specifications of the certificate. Valid values: digicert-free-1-free (default): DigiCert single-domain DV certificate, which is free and valid for 3 months. symantec-free-1-free: DigiCert single-domain DV certificate, which is free and valid for 1 year. This value is available only on the China site (aliyun.com). symantec-dv-1-starter: DigiCert wildcard DV certificate. geotrust-dv-1-starter: GeoTrust single-domain DV certificate. geotrust-dv-w-starter: GeoTrust wildcard DV certificate. globalsign-dv-1-personal: GlobalSign single-domain DV certificate. globalsign-dv-w-advanced: GlobalSign wildcard DV certificate. |
| Username | string | true | The name of the applicant. |
| Phone | string | true | The phone number of the applicant. |
| Email | string | true | The contact email address of the applicant. |
| Domain | string | true | The domain name that you want to bind to the certificate. You can specify only one domain name. The domain name must match the certificate specifications that you specify for the ProductCode parameter. |
| ValidateType | string | true | The method to verify the ownership of a domain name. Valid values: DNS: DNS verification. FILE: file verification. |
| Tags | array<object> | false | A list of tags. |

### 创建和管理CSR (Create and Manage CSR)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| KeySize | integer | true | The key length of the algorithm. The key length for RSA algorithms is typically 2048, 3072, or 4096 bits. The key length for ECC and SM2 algorithms is typically 256 bits. |
| Algorithm | string | true | The key algorithm of the CSR. Valid values: RSA, SM2, and ECC. |
| CommonName | string | true | The primary domain name, which is a common name. |
| Sans | string | false | The subject alternative names (SANs). You can specify additional domain names for the same SSL certificate. Separate multiple domain names with commas (,). |
| CountryCode | string | true | The code of the country or region in which the organization is located. For example, you can use CN to indicate China and use US to indicate the United States. |
| Province | string | true | The province or state where the organization is located. |
| Locality | string | true | The city where the organization is located. |
| CorpName | string | false | The name of the organization. |
| Name | string | false | The name of the CSR. The name can be up to 50 characters in length and can contain letters, digits, underscores (_), hyphens (-), and periods (.). |
| Department | string | false | The department that uses the certificate. |

### 管理CA证书 (Manage CA Certificate)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| CommonName | string | true | The common name or abbreviation of the organization. Supports Chinese characters and letters. |
| OrganizationUnit | string | true | The name of the department or branch in the organization. Supports Chinese characters and letters. |
| Organization | string | true | The name of the organization for the root CA certificate. This is typically your company or enterprise name. Supports Chinese characters and letters. |
| Locality | string | true | The name of the city where the organization is located. Supports Chinese characters and letters. |
| State | string | true | The name of the province or state where the organization is located. Supports Chinese characters and letters. |
| CountryCode | string | false | The two-letter uppercase code of the country or region where the organization is located. For example, CN indicates China and US indicates the United States. |
| Algorithm | string | false | The key algorithm of the root CA certificate. The key algorithm is in the <encryption algorithm>_<key length> format. Valid values: RSA_1024, RSA_2048, RSA_4096, ECC_256, ECC_384, ECC_512, SM2_256. |
| Years | integer | true | The validity period of the root CA certificate. Unit: years. Set the validity period to 5 to 10 years. |

### 加密操作 (Crypto Operations)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| CertIdentifier | string | false | The unique identifier of the certificate. Call ListCert to obtain this parameter. The identifier of an SSL certificate is typically in the format {Certificate ID}-cn-hangzhou. |
| Algorithm | string | true | The encryption algorithm. Valid values: RSAES_OAEP_SHA_1, RSAES_OAEP_SHA_256, SM2PKE. |
| CiphertextBlob | string | true | The Base64-encoded data to decrypt. |
| MessageType | string | false | The message type. Valid values: RAW (returns plaintext in UTF-8 encoding), Base64 (default, returns Base64-encoded plaintext). |
| CustomIdentifier | string | false | A custom identifier that serves as a unique key. |
| WarehouseId | integer | false | The ID of the repository. Call ListCertWarehouse to obtain this ID. |

## 代码示例

### Apply for DV Certificate - Python - China

```python
import requests
import json
import os

# Set your API key as environment variable
api_key = os.environ.get('ALIBABA_CLOUD_API_KEY')
headers = {
    'Authorization': f'Bearer {api_key}',
    'Content-Type': 'application/x-www-form-urlencoded'
}

# Certificate application parameters
data = {
    'ProductCode': 'digicert-free-1-free',
    'Username': 'John Doe',
    'Phone': '13800138000',
    'Email': 'john.doe@example.com',
    'Domain': 'www.example.com',
    'ValidateType': 'DNS'
}

# Make the API request
response = requests.post(
    'https://api.aliyun.com/api/cas/2020-04-07/CreateCertificateRequest',
    headers=headers,
    data=data
)

# Process the response
if response.status_code == 200:
    result = response.json()
    print(f"Order ID: {result['OrderId']}")
    print(f"Request ID: {result['RequestId']}")
else:
    print(f"Error: {response.status_code} - {response.text}")
```

### Create CSR - Bash - International

```bash
#!/bin/bash

# Set your API key
API_KEY="your_api_key_here"

# CSR creation parameters
DATA="KeySize=2048&Algorithm=RSA&CommonName=www.example.com&Sans=api.example.com,admin.example.com&CountryCode=US&Province=California&Locality=San Francisco&CorpName=Example Inc&Department=IT"

# Make the API request
curl -X POST \
  https://api.alibabacloud.com/api/cas/2020-04-07/CreateCsr \
  -H "Authorization: Bearer $API_KEY" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "$DATA"
```

### Deploy Certificate to Cloud Services - Python - China

```python
import requests
import json
import os

# Set your API key
api_key = os.environ.get('ALIBABA_CLOUD_API_KEY')
headers = {
    'Authorization': f'Bearer {api_key}',
    'Content-Type': 'application/x-www-form-urlencoded'
}

# Deployment job parameters
data = {
    'Name': 'Production Deployment',
    'JobType': 'cloud',
    'CertIds': '12345678',
    'ResourceIds': 'slb-abc123,cdn-def456',
    'ContactIds': '1001,1002',
    'ScheduleTime': '1735689600'  # Unix timestamp for scheduled deployment
}

# Create deployment job
response = requests.post(
    'https://api.aliyun.com/api/cas/2020-04-07/CreateDeploymentJob',
    headers=headers,
    data=data
)

if response.status_code == 200:
    result = response.json()
    job_id = result['JobId']
    print(f"Deployment job created with ID: {job_id}")
    
    # Update job status to pending for execution
    update_data = {
        'JobId': job_id,
        'Status': 'pending'
    }
    
    update_response = requests.post(
        'https://api.aliyun.com/api/cas/2020-04-07/UpdateDeploymentJobStatus',
        headers=headers,
        data=update_data
    )
    
    if update_response.status_code == 200:
        print("Deployment job status updated to pending")
    else:
        print(f"Failed to update job status: {update_response.text}")
else:
    print(f"Failed to create deployment job: {response.text}")
```

### Encrypt Data Using Certificate - Java - International

```java
import java.io.IOException;
import java.net.URI;
import java.net.http.HttpClient;
import java.net.http.HttpRequest;
import java.net.http.HttpResponse;
import java.util.HashMap;
import java.util.Map;

public class CertificateEncryption {
    private static final String API_KEY = System.getenv("ALIBABA_CLOUD_API_KEY");
    private static final String ENDPOINT = "https://api.alibabacloud.com/api/cas/2020-04-07/Encrypt";
    
    public static void main(String[] args) throws IOException, InterruptedException {
        // Prepare encryption parameters
        Map<String, String> params = new HashMap<>();
        params.put("Plaintext", "The quick brown fox jumps over the lazy dog.");
        params.put("CertIdentifier", "12345678-cn-hangzhou");
        params.put("Algorithm", "RSAES_OAEP_SHA_256");
        params.put("MessageType", "RAW");
        
        // Build form data
        StringBuilder formData = new StringBuilder();
        for (Map.Entry<String, String> entry : params.entrySet()) {
            if (formData.length() > 0) formData.append("&");
            formData.append(entry.getKey()).append("=").append(entry.getValue());
        }
        
        // Create HTTP request
        HttpRequest request = HttpRequest.newBuilder()
            .uri(URI.create(ENDPOINT))
            .header("Authorization", "Bearer " + API_KEY)
            .header("Content-Type", "application/x-www-form-urlencoded")
            .POST(HttpRequest.BodyPublishers.ofString(formData.toString()))
            .build();
        
        // Send request
        HttpClient client = HttpClient.newHttpClient();
        HttpResponse<String> response = client.send(request, HttpResponse.BodyHandlers.ofString());
        
        // Process response
        if (response.statusCode() == 200) {
            System.out.println("Encryption successful:");
            System.out.println(response.body());
        } else {
            System.err.println("Encryption failed: " + response.statusCode());
            System.err.println(response.body());
        }
    }
}
```

### Query Certificate Details - Bash - China

```bash
#!/bin/bash

# Set your API key
API_KEY="your_api_key_here"
CERT_ID="12345678"

# Query certificate details
curl -X GET \
  "https://api.aliyun.com/api/cas/2020-04-07/GetUserCertificateDetail?CertId=$CERT_ID" \
  -H "Authorization: Bearer $API_KEY"
```

### Revoke Certificate - Python - International

```python
import requests
import os

# Set your API key
api_key = os.environ.get('ALIBABA_CLOUD_API_KEY')
headers = {
    'Authorization': f'Bearer {api_key}',
    'Content-Type': 'application/x-www-form-urlencoded'
}

# Certificate revocation parameters
data = {
    'InstanceId': 'cas-ivauto-hqito6'
}

# Revoke certificate
response = requests.post(
    'https://api.alibabacloud.com/api/cas/2020-04-07/RevokeCertificate',
    headers=headers,
    data=data
)

if response.status_code == 200:
    result = response.json()
    print(f"Certificate revoked successfully. Request ID: {result['RequestId']}")
else:
    print(f"Failed to revoke certificate: {response.status_code} - {response.text}")
```

### Create Root CA Certificate - Bash - China

```bash
#!/bin/bash

# Set your API key
API_KEY="your_api_key_here"

# Root CA certificate parameters
DATA="CommonName=MyRootCA&OrganizationUnit=Security&Organization=MyCompany&Locality=Hangzhou&State=Zhejiang&CountryCode=CN&Algorithm=RSA_2048&Years=10"

# Create root CA certificate
curl -X POST \
  https://api.aliyun.com/api/cas/2020-06-30/CreateRootCACertificate \
  -H "Authorization: Bearer $API_KEY" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "$DATA"
```

### List Certificate Orders - Python - International

```python
import requests
import json
import os

# Set your API key
api_key = os.environ.get('ALIBABA_CLOUD_API_KEY')
headers = {
    'Authorization': f'Bearer {api_key}',
    'Content-Type': 'application/x-www-form-urlencoded'
}

# List certificate orders parameters
data = {
    'OrderType': 'BUY',
    'Status': 'ISSUED',
    'CurrentPage': '1',
    'ShowSize': '20'
}

# List certificate orders
response = requests.post(
    'https://api.alibabacloud.com/api/cas/2020-04-07/ListUserCertificateOrder',
    headers=headers,
    data=data
)

if response.status_code == 200:
    result = response.json()
    print(f"Total certificates: {result['TotalCount']}")
    for order in result['CertificateOrderList']:
        print(f"Certificate ID: {order['CertificateId']}, Domain: {order['Domain']}, Status: {order['Status']}")
else:
    print(f"Failed to list certificates: {response.status_code} - {response.text}")
```

## 常见问题

Q: How do I handle domain validation after applying for a certificate?
A: After applying for a certificate, you need to complete domain ownership validation. Use the DescribeCertificateState API to get validation details. For DNS validation, add a TXT record to your domain's DNS settings. For file validation, upload a specified file to your web server. The validation method depends on what you specified in the ValidateType parameter during application.

Q: What should I do if my certificate deployment fails?
A: Check the deployment job status using DescribeDeploymentJobStatus API to see detailed error information. Common issues include insufficient permissions, invalid resource IDs, or network connectivity problems. Ensure your cloud resources are accessible and you have proper RAM permissions. You can also check individual worker task status using ListWorkerResource API.

Q: How can I renew an expiring certificate?
A: Use the RenewCertificateOrderForPackageRequest API to renew a certificate from a certificate resource plan. You'll need the OrderId of the expiring certificate. You can optionally provide a new CSR file, or the system will generate one automatically. Make sure to initiate renewal before the certificate expires to avoid service interruption.

Q: What are the differences between SSL certificates and Private CA certificates?
A: SSL certificates are public certificates issued by trusted Certificate Authorities (like DigiCert, GeoTrust) for public-facing websites and services. Private CA certificates are issued by your own Private Certificate Authority for internal use within your organization, such as securing internal applications, IoT devices, or microservices communication. Private CA certificates require you to manage your own root and intermediate CA infrastructure.

Q: How do I manage certificate quotas and limits?
A: Use the DescribePackageState API to check your certificate resource plan usage and quotas. For certificate application repositories, use GetCertWarehouseQuota to monitor call quotas. You can also use GetAssetCount and GetRiskCount APIs to get overall statistics about your certificate assets and identify potential risks like expiring certificates.