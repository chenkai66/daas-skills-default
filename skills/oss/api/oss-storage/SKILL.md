---
name: oss-storage
description: |
  Manage Object Storage Service (OSS) buckets through API operations including creation, deletion, ACL, policy, lifecycle, encryption, logging, CORS, referer, inventory, website hosting, retention, acceleration, overwrite protection, requester pays, archive direct read, redundancy transition, resource group, public access blocking, tags, versioning, access monitoring, callback policy, custom log fields, custom domains, and replication.
  Trigger: bucket, bucket management, ACL, policy, lifecycle, encryption, logging, cors, referer, inventory, website, retention, accelerator, overwrite, request payment, archive, redundancy, resource group, tags, versioning, access monitor, callback, custom domain, replication, 桶管理, 代码, 接口, 编程, 调用, ACL, 策略, 生命周期, 加密, 日志, 防盗链, 清单, 静态网站, 合规保留, 传输加速, 覆盖, 请求者付费, 归档, 冗余, 资源组, 标签, 版本控制, 访问跟踪, 回调, 自定义域名, 复制
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [配置存储桶安全策略](../../intent/oss-configure-security/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# Object Storage Service 存储桶管理 (Bucket Management)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 管理存储桶基础操作 (Manage Bucket Basic Operations) | 同步 | 创建、删除存储桶以及获取存储桶基本信息。 |
| 配置存储桶 ACL (Configure Bucket ACL) | 同步 | 设置和获取存储桶的访问控制列表（ACL）。 |
| 配置存储桶策略 (Configure Bucket Policy) | 同步 | 设置、获取、删除和检查存储桶的访问策略。 |
| 配置生命周期规则 (Configure Lifecycle Rules) | 同步 | 设置、获取和删除存储桶的生命周期管理规则。 |
| 配置存储桶加密 (Configure Bucket Encryption) | 同步 | 启用、获取和删除存储桶的服务器端加密配置。 |
| 配置存储桶日志 (Configure Bucket Logging) | 同步 | 启用、获取和禁用存储桶的访问日志记录功能。 |
| 配置 CORS 规则 (Configure CORS Rules) | 同步 | 设置、获取和删除存储桶的跨域资源共享（CORS）规则。 |
| 配置防盗链 (Configure Referer) | 同步 | 设置和获取存储桶的防盗链（Referer）规则。 |
| 配置清单报告 (Configure Inventory Reports) | 同步 | 设置、获取、列出和删除存储桶的清单报告配置。 |
| 配置静态网站托管 (Configure Static Website Hosting) | 同步 | 设置和删除存储桶的静态网站托管配置。 |
| 管理合规保留策略 (Manage Compliance Retention) | 同步 | 创建、锁定、延长、获取和删除存储桶的 WORM 合规保留策略。 |
| 配置传输加速 (Configure Transfer Acceleration) | 同步 | 启用、获取和删除存储桶的数据传输加速配置。 |
| 配置覆盖保护 (Configure Overwrite Protection) | 同步 | 启用、获取和删除存储桶的覆盖保护配置。 |
| 启用请求者付费 (Enable Requester Pays) | 同步 | 启用、获取存储桶的请求者付费模式配置。 |
| 启用归档直读 (Enable Archive Direct Read) | 同步 | 启用、获取存储桶的归档直读功能配置。 |
| 管理数据冗余转换 (Manage Data Redundancy Transition) | 同步 | 创建、获取、列出和删除存储桶的数据冗余转换任务。 |
| 配置资源组 (Configure Resource Group) | 同步 | 设置和获取存储桶所属的资源组。 |
| 管理公共访问阻止 (Manage Block Public Access) | 同步 | 启用、获取和删除账户级别、存储桶级别或接入点级别的公共访问阻止配置。 |
| 管理存储桶标签 (Manage Bucket Tags) | 同步 | 添加、获取和删除存储桶的标签。 |
| 管理版本控制 (Manage Versioning) | 同步 | 启用、获取存储桶的版本控制状态。 |
| 管理访问跟踪 (Manage Access Tracking) | 同步 | 启用、获取存储桶的访问跟踪状态。 |
| 管理回调策略 (Manage Callback Policy) | 同步 | 获取存储桶的回调策略配置。 |
| 管理自定义日志字段 (Manage User-Defined Log Fields) | 同步 | 设置、获取和删除自定义的日志字段配置。 |
| 管理自定义域名 (Manage Custom Domains) | 同步 | 为存储桶映射、验证、列出和删除自定义域名（CNAME）。 |
| 配置跨区域复制 (Configure Cross-Region Replication) | 同步 | 设置存储桶的跨区域复制（CRR）规则。 |

## API 调用模式

### 认证方式
The primary authentication method for OSS Bucket Management APIs is the **OSS4-HMAC-SHA256 signature** included in the `Authorization` header.

- **Header format**: `Authorization: OSS4-HMAC-SHA256 Credential=<AccessKeyId>/<date>/<region>/oss/aliyun_v4_request,Signature=<signature>`
- **Environment variable**: `ALIBABA_CLOUD_ACCESS_KEY_ID` and `ALIBABA_CLOUD_ACCESS_KEY_SECRET`
- Alternative methods like simple OSS signature (`OSS <AccessKeyId>:<signature>`) exist but OSS4-HMAC-SHA256 is recommended for enhanced security.

### 服务端点 (Endpoint)
OSS APIs use region-specific endpoints following this pattern:

- **Endpoint pattern**: `https://{bucket-name}.{region}.aliyuncs.com`
- **Common regions**: `cn-hangzhou`, `cn-shanghai`, `cn-beijing`

For global operations (like account-level public access blocking), use: `https://oss-{region}.aliyuncs.com`

### 同步 API 调用模式
All bucket management operations in OSS are synchronous REST API calls that follow standard HTTP methods (PUT, GET, DELETE, POST) with XML or JSON payloads where required. The typical flow is:

1. Construct the request URL using the bucket name and region-specific endpoint
2. Set required headers including `Host`, `Date`, and `Authorization`
3. For PUT/POST requests, include the configuration in the request body (usually XML format)
4. Send the request and handle the immediate response (2xx for success, 4xx/5xx for errors)
5. Parse the response body for configuration details (for GET operations) or confirm success (for PUT/DELETE)

No polling or async handling is required as all operations complete immediately.

## 参数参考

### 管理存储桶基础操作 (Manage Bucket Basic Operations)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| x-oss-acl | string | false | 指定Bucket的访问权限ACL。取值范围如下：public-read-write、public-read、private（默认）。 |
| x-oss-resource-group-id | string | false | 指定资源组ID。如果在请求中携带该请求头并指定资源组ID，则创建的Bucket属于该资源组。 |
| x-oss-bucket-tagging | string | false | 指定 Bucket 标签。 |
| x-oss-hns-status | string | false | 指定Bucket是否开启分层命名空间。只能在创建Bucket时设置是否开启分层命名空间。 |
| x-oss-server-side-encryption | string | false | 设置服务端默认加密方式。取值：KMS、AES256、SM4。 |
| x-oss-server-side-data-encryption | string | false | 指定Object的加密算法。如果未指定此选项，表明Object使用AES256加密算法。此选项仅当SSEAlgorithm取值为KMS有效。 |
| x-oss-server-side-encryption-key-id | string | false | 当SSEAlgorithm值为KMS，且使用指定的密钥加密时，需输入KMSMasterKeyID。其他情况下，必须为空。 |
| StorageClass | string | false | 指定Bucket的存储类型。取值范围如下：Standard（默认）、IA、Archive、ColdArchive、DeepColdArchive。 |
| DataRedundancyType | string | false | 指定Bucket的数据容灾类型。取值范围如下：LRS（默认）、ZRS。 |

### 配置存储桶加密 (Configure Bucket Encryption)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| SSEAlgorithm | string | true | The default server-side encryption method. Valid values: KMS, AES256, and SM4. |
| KMSMasterKeyID | string | false | The CMK ID that must be specified when SSEAlgorithm is set to KMS and a specified CMK is used for encryption. |
| KMSDataEncryption | string | false | The algorithm used to encrypt objects. Valid value: SM4. |

### 配置生命周期规则 (Configure Lifecycle Rules)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| ID | string | false | The ID of the lifecycle rule. The ID can be up to 255 characters in length. |
| Prefix | string | false | The prefix in the names of the objects to which the rule applies. |
| Status | string | true | Specifies whether to enable the rule. Valid values: Enabled, Disabled. |
| Days | positive integer | false | The number of days from when the objects were last modified to when the lifecycle rule takes effect. |
| CreatedBeforeDate | string | false | The date based on which the lifecycle rule takes effect. |
| StorageClass | string | false | The storage class to which objects are changed. |

### 配置覆盖保护 (Configure Overwrite Protection)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| OverwriteConfiguration | Container | true | The root node for the overwrite protection configuration. |
| Rule | Container | true | An overwrite protection rule. |
| ID | String | false | The unique identifier of the rule. |
| Action | String | true | The operation type. Currently, only 'forbid' (prohibit overwrites) is supported. |
| Prefix | String | false | The prefix of object names to filter the objects that you want to process. |
| Suffix | String | false | The suffix of object names to filter the objects that you want to process. |
| Principals | Container | false | A collection of authorized entities. |
| Principal | String | false | The authorized entity. |

### 管理数据冗余转换 (Manage Data Redundancy Transition)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| x-oss-target-redundancy-type | string | true | The redundancy type to which you want to convert the bucket. You can only convert the redundancy type of a bucket from LRS to ZRS. |
| x-oss-redundancy-transition-taskid | String | true | The ID of the redundancy type change task. |

## 代码示例

### Create Bucket with Encryption - HTTP - china

```http
PUT / HTTP/1.1
Host: oss-example.oss-cn-hangzhou.aliyuncs.com
Date: Thu, 17 Apr 2025 03:15:40 GMT
x-oss-acl: private
x-oss-server-side-encryption: KMS
Authorization: OSS4-HMAC-SHA256 Credential=LTAI********************/20250417/cn-hangzhou/oss/aliyun_v4_request,Signature=a7c3554c729d71929e0b84489addee6b2e8d5cb48595adfc51868c299c0c218e
<?xml version="1.0" encoding="UTF-8"?>
<CreateBucketConfiguration>
    <StorageClass>Standard</StorageClass>
    <DataRedundancyType>LRS</DataRedundancyType>    
</CreateBucketConfiguration>
```

### Configure Bucket Lifecycle Rule - HTTP - all

```http
PUT /?lifecycle HTTP/1.1
Host: oss-example.oss.aliyuncs.com
Content-Length: 336
Date: Mon, 6 May 2019 15:23:20 GMT
Authorization: OSS4-HMAC-SHA256 Credential=LTAI********************/20250417/cn-hangzhou/oss/aliyun_v4_request,AdditionalHeaders=content-length,Signature=a7c3554c729d71929e0b84489addee6b2e8d5cb48595adfc51868c299c0c218e
<?xml version="1.0" encoding="UTF-8"?>
<LifecycleConfiguration>
  <Rule>
    <ID>rule</ID>
    <Prefix>log/</Prefix>
    <Status>Enabled</Status>
    <Transition>
      <Days>30</Days>
      <StorageClass>IA</StorageClass>
    </Transition>    
  </Rule>
</LifecycleConfiguration>
```

### Configure Bucket Overwrite Protection - XML - all

```xml
PUT /?overwriteConfig HTTP/1.1
Host: bucket-name.oss-cn-hangzhou.aliyuncs.com
Authorization: SignatureValue
<?xml version="1.0" encoding="UTF-8"?>
<OverwriteConfiguration>
  <Rule>
    <ID>rule-001</ID>
    <Action>forbid</Action>
    <Prefix>a/</Prefix>
    <Suffix>.txt</Suffix>
    <Principals>
      <Principal>27737962156157xxxx</Principal>
    </Principals>
  </Rule>
  <Rule>
    <ID>rule-002</ID>
    <Action>forbid</Action>
    <Prefix>images/</Prefix>
  </Rule>
  <Rule>
    <ID>rule-003</ID>
    <Action>forbid</Action>
    <Suffix>.jpg</Suffix>
  </Rule>
  <Rule>
    <ID>rule-004</ID>
    <Action>forbid</Action>
    <Principals>
      <Principal>27737962156157xxxx</Principal>
    </Principals>
  </Rule>
</OverwriteConfiguration>
```

### Create Data Redundancy Transition Task - HTTP - all

```http
POST /?redundancyTransition&x-oss-target-redundancy-type=ZRS HTTP/1.1
Host: oss-example.oss-cn-hangzhou.aliyuncs.com
Date: Thu, 17 Apr 2025 08:40:17 GMT
Authorization: OSS4-HMAC-SHA256 Credential=LTAI********************/20250417/cn-hangzhou/oss/aliyun_v4_request,Signature=a7c3554c729d71929e0b84489addee6b2e8d5cb48595adfc51868c299c0c218e
```

### Configure Bucket Referer Protection - plaintext - all

```http
PUT /?referer HTTP/1.1
Date: GMT Date
Content-Length: ContentLength
Content-Type: application/xml
Host: BucketName.oss.aliyuncs.com
Authorization: SignatureValue

<?xml version="1.0" encoding="UTF-8"?>
<RefererConfiguration>
  <AllowEmptyReferer>false</AllowEmptyReferer>
  <AllowTruncateQueryString>true</AllowTruncateQueryString>
  <TruncatePath>true</TruncatePath>
  <RefererList>
    <Referer>http://www.aliyun.com</Referer>
    <Referer>https://www.aliyun.com</Referer>
    <Referer>http://www.*.com</Referer>
    <Referer>https://www.?.aliyuncs.com</Referer>
  </RefererList>
  <RefererBlacklist>
    <Referer>http://www.refuse.com</Referer>
    <Referer>https://*.hack.com</Referer>
    <Referer>http://ban.*.com</Referer>
    <Referer>https://www.?.deny.com</Referer>
  </RefererBlacklist>
</RefererConfiguration>
```

### Delete Bucket - plaintext - china

```http
DELETE / HTTP/1.1
Host: test.oss-cn-hangzhou.aliyuncs.com
Accept-Encoding: identity
User-Agent: aliyun-sdk-python/2.6.0(Windows/7/AMD64;3.7.0)
Accept: */*
Connection: keep-alive
date: Tue, 15 Jan 2019 08:19:04 GMT
authorization: OSS4-HMAC-SHA256 Credential=LTAI********************/20250417/cn-hangzhou/oss/aliyun_v4_request,Signature=a7c3554c729d71929e0b84489addee6b2e8d5cb48595adfc51868c299c0c218e
Content-Length: 0
```

### Configure Bucket CORS Rules - plaintext - all

```http
PUT /?cors HTTP/1.1
Host: oss-example.oss-cn-hangzhou.aliyuncs.com
Content-Length: 186
Date: Fri, 04 May 2012 03:21:12 GMT
Authorization: OSS4-HMAC-SHA256 Credential=LTAI********************/20250417/cn-hangzhou/oss/aliyun_v4_request,AdditionalHeaders=content-length,Signature=a7c3554c729d71929e0b84489addee6b2e8d5cb48595adfc51868c299c0c218e
<?xml version="1.0" encoding="UTF-8"?>
<CORSConfiguration>
    <CORSRule>
      <AllowedOrigin>*</AllowedOrigin>
      <AllowedMethod>PUT</AllowedMethod>
      <AllowedMethod>GET</AllowedMethod>
      <AllowedHeader>Authorization</AllowedHeader>
    </CORSRule>
    <CORSRule>
      <AllowedOrigin>http://example.com</AllowedOrigin>
      <AllowedOrigin>http://example.net</AllowedOrigin>
      <AllowedMethod>GET</AllowedMethod>
      <AllowedHeader> Authorization</AllowedHeader>
      <ExposeHeader>x-oss-test</ExposeHeader>
      <ExposeHeader>x-oss-test1</ExposeHeader>
      <MaxAgeSeconds>100</MaxAgeSeconds>
    </CORSRule>
    <ResponseVary>false</ResponseVary>
</CORSConfiguration>
```

### Map Custom Domain to Bucket - plaintext - all

```http
POST /?cname&comp=add HTTP/1.1
Host: oss-example.oss-cn-hangzhou.aliyuncs.com
Content-Type: application/xml
Content-Length: 186
Date: Thu, 24 Sep 2015 15:39:12 GMT
Authorization: OSS4-HMAC-SHA256 Credential=LTAI********************/20250417/cn-hangzhou/oss/aliyun_v4_request,AdditionalHeaders=host,Signature=a7c3554c729d71929e0b84489addee6b2e8d5cb48595adfc51868c299c0c218e
<BucketCnameConfiguration>
  <Cname>
    <Domain>example.com</Domain>
  </Cname>
</BucketCnameConfiguration>
```

## 常见问题

Q: How do I authenticate my OSS bucket management API requests?
A: Use the OSS4-HMAC-SHA256 signature method by setting the Authorization header with your AccessKey ID and calculated signature. Store your credentials in ALIBABA_CLOUD_ACCESS_KEY_ID and ALIBABA_CLOUD_ACCESS_KEY_SECRET environment variables.

Q: What's the correct endpoint format for bucket operations?
A: Use the pattern https://{bucket-name}.{region}.aliyuncs.com for bucket-specific operations. Replace {bucket-name} with your actual bucket name and {region} with the region ID like cn-hangzhou or cn-shanghai.

Q: Can I configure multiple lifecycle rules for a single bucket?
A: Yes, you can configure multiple lifecycle rules in a single PutBucketLifecycle request by including multiple <Rule> elements in the XML configuration, each with a unique ID and different prefixes or conditions.

Q: How do I enable versioning on my bucket?
A: Send a PUT request to /?versioning with an XML body containing <VersioningConfiguration><Status>Enabled</Status></VersioningConfiguration>. Only the bucket owner can perform this operation.

Q: What happens if I try to delete a non-empty bucket?
A: The DeleteBucket operation will fail with a 409 Conflict error if the bucket contains any objects or has features like versioning enabled with delete markers. You must empty the bucket first before deletion.