---
name: oss-access
description: |
  This skill covers managing access point policies in Alibaba Cloud Object Storage Service (OSS). It includes configuring, retrieving, and deleting access policies for standard access points and Object FC Access Points. These operations control fine-grained permissions for RAM users, STS tokens, and other principals interacting with OSS resources via access points. Use this skill to implement secure, policy-based access control aligned with your organization's data governance requirements.
  Trigger: API, SDK, 代码, code, 编程, programming, 调用, 接口, access point, 接入点, policy, 策略, ARN, VPC, endpoint, 权限, permission, RAM, STS, 安全, security, OSS, 对象存储, object storage, 访问控制, access control
---

# Object Storage Service 接入点管理 (Access Point Management)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 管理接入点策略 (Manage Access Point Policy) | 同步 | 为接入点配置、获取和删除访问策略。 |

## API 调用模式

### 认证方式
The primary authentication method is **OSS Signature Version 4** using the `Authorization` header.

- Header format:  
  `Authorization: OSS4-HMAC-SHA256 Credential=<AccessKeyId>/<date>/<region>/oss/aliyun_v4_request,AdditionalHeaders=<headers>,Signature=<signature>`
- Environment variable for credentials: `ALIBABA_CLOUD_ACCESS_KEY_ID` and `ALIBABA_CLOUD_ACCESS_KEY_SECRET`
- While Bearer Token (`Authorization: Bearer <token>`) appears in one internal example, OSS APIs predominantly use signature-based authentication. Always prefer HMAC-SHA256 signing for production use.

### 服务端点 (Endpoint)
APIs use region-specific endpoints following the pattern:  
`https://{bucket-name}.oss-{region}.aliyuncs.com`

Common regions include:
- `cn-hangzhou`
- `cn-shanghai`
- `cn-qingdao`

The bucket must be in the same region as the access point.

### 同步调用模式
All access point policy operations (Put, Get, Delete) are synchronous REST calls:

1. **Construct the request URL**: Append the query parameter `?accessPointPolicy` (for standard access points) or `?accessPointPolicyForObjectProcess` (for Object FC Access Points) to the bucket endpoint.
2. **Set required headers**:
   - `x-oss-access-point-name` (standard) or `x-oss-access-point-for-object-process-name` (Object FC)
   - Standard OSS headers (`Date`, `Host`, `Content-Length`, etc.)
   - Signed `Authorization` header
3. **Send HTTP request**:
   - `PUT` to set a policy (with JSON policy body)
   - `GET` to retrieve the current policy
   - `DELETE` to remove the policy
4. **Handle response**: Immediate success (2xx) or error (4xx/5xx) — no polling required.

## 参数参考

### 管理接入点策略 (Manage Access Point Policy)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| x-oss-access-point-name | string | 是 | The name of the standard access point. |
| x-oss-access-point-for-object-process-name | string | 是 | The name of the Object FC Access Point. |

> Note: Only one of these headers is used per request, depending on the access point type.

## 代码示例

### Set Access Point Policy - HTTP - cn-hangzhou

```http
PUT /?accessPointPolicy HTTP/1.1
Date: Mon, 19 Jun 2023 03:15:40 GMT
Content-Length: 230
Content-Type: application/json
Host: oss-example.oss-cn-hangzhou.aliyuncs.com
x-oss-access-point-name: ap-01
Authorization: OSS4-HMAC-SHA256 Credential=LTAI********************/20250417/cn-hangzhou/oss/aliyun_v4_request,AdditionalHeaders=content-length,Signature=a7c3554c729d71929e0b84489addee6b2e8d5cb48595adfc51868c299c0c218e

{
   "Version":"1",
   "Statement":[
   {
     "Action":[
       "oss:PutObject",
       "oss:GetObject"
    ],
    "Effect":"Deny",
    "Principal":["27737962156157xxxx"],
    "Resource":[
       "acs:oss:cn-hangzhou:111933544165xxxx:accesspoint/ap-01",
       "acs:oss:cn-hangzhou:111933544165xxxx:accesspoint/ap-01/object/*"
     ]
   }
  ]
}
```

### Get Access Point Policy - HTTP - All Regions

```http
GET /?accessPointPolicy HTTP/1.1
Date: Mon, 19 Jun 2023 03:15:40 GMT
Content-Length: 230
Content-Type: application/xml
Host: oss-example.oss-cn-hangzhou.aliyuncs.com
x-oss-access-point-name: ap-01
Authorization: OSS4-HMAC-SHA256 Credential=LTAI********************/20250417/cn-hangzhou/oss/aliyun_v4_request,AdditionalHeaders=content-length,Signature=a7c3554c729d71929e0b84489addee6b2e8d5cb48595adfc51868c299c0c218e
```

### Delete Access Point Policy - HTTP - All Regions

```http
DELETE /?accessPointPolicy HTTP/1.1
Date: Mon, 19 Jun 2023 03:15:40 GMT
Content-Length: 230
Content-Type: application/xml
Host: oss-example.oss-cn-hangzhou.aliyuncs.com
x-oss-access-point-name: ap-01
Authorization: OSS4-HMAC-SHA256 Credential=LTAI********************/20250417/cn-hangzhou/oss/aliyun_v4_request,AdditionalHeaders=content-length,Signature=a7c3554c729d71929e0b84489addee6b2e8d5cb48595adfc51868c299c0c218e
```

### Set Object FC Access Point Policy - HTTP - cn-qingdao

```http
PUT /?accessPointPolicyForObjectProcess HTTP/1.1
Date: Mon, 30 Oct 2023 03:15:40 GMT
Content-Length: 240
Content-Type: application/xml
Host: oss-example.oss-cn-qingdao.aliyuncs.com
x-oss-access-point-for-object-process-name: fc-ap-01
Authorization: OSS4-HMAC-SHA256 Credential=LTAI********************/20250417/cn-hangzhou/oss/aliyun_v4_request,AdditionalHeaders=content-length,Signature=a7c3554c729d71929e0b84489addee6b2e8d5cb48595adfc51868c299c0c218e 

{
	"Version": "1",
	"Statement": [{
		"Effect": "Allow",
		"Action": [
			"oss:GetObject"
		],
		"Principal": [
			"23721626365841xxxx"
		],
		"Resource": [
			"acs:oss:cn-qingdao:111933544165xxxx:accesspointforobjectprocess/fc-ap-001/object/*"
		]
	}]
}
```

## 常见问题

Q: What permissions are required to manage access point policies?
A: To configure or delete a policy, you need the `oss:PutAccessPointPolicy` or `oss:DeleteAccessPointPolicy` permission. To retrieve a policy, you need `oss:GetAccessPointPolicy`. These can be granted via RAM policies.

Q: Can I use the same access point name across different buckets?
A: Yes, access point names only need to be unique within a single bucket. You can have an access point named "ap-01" in multiple buckets.

Q: What is the difference between a standard access point and an Object FC Access Point?
A: Standard access points provide general-purpose access to OSS objects. Object FC Access Points are specialized for Function Compute (FC) integration, enabling serverless functions to securely access OSS with fine-grained policies.

Q: Are access point policies additive to bucket policies?
A: No. Access point policies are evaluated independently but must align with bucket-level permissions. A request through an access point must satisfy both the access point policy and the bucket policy (if any).

Q: How do I sign requests programmatically?
A: Use the official Alibaba Cloud OSS SDKs (Python, Java, etc.), which handle signature generation automatically. Avoid manual signing unless necessary for custom implementations.