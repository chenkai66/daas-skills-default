---
name: oss-resource
description: |
  This skill provides access to the Object Storage Service (OSS) Resource Pool Management APIs for listing, retrieving, configuring, and deleting Quality of Service (QoS) settings for resource pools. It supports operations on both bucket-level and requester-level QoS configurations, including bandwidth limits, priority levels, and throttling policies. Use this skill to manage throughput, prioritize workloads, and control resource allocation across OSS buckets and requesters.
  Trigger: API, QoS, SDK, bandwidth, code, configuration, priority, programming, requester, resource pool, throughput, 代码, 接口, 编程, 调用
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [管理服务质量（QoS）配置](../../intent/oss-manage-settings/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# Object Storage Service 资源池管理 (Resource Pool Management)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 列出资源池 (List Resource Pools) | 同步 | Retrieve details about all resource pools associated with the current Alibaba Cloud account, including names and creation times. |
| 获取资源池信息 (Get Resource Pool Info) | 同步 | Queries the information about a resource pool. |
| 删除资源池QoS配置 (Delete Resource Pool QoS Configuration) | 同步 | Deletes the priority Quality of Service (QoS) configuration for buckets and bucket groups in a specified resource pool. |
| 获取资源池QoS配置 (Get Resource Pool QoS Configuration) | 同步 | Retrieves priority Quality of Service (QoS) configurations for buckets and bucket groups in a specified resource pool, including priority levels, guaranteed bandwidth settings, and assigned buckets/bucket groups. |
| 获取请求者优先级QoS配置 (Get Requester Priority QoS Configuration) | 同步 | Retrieves priority-based throttling and bandwidth configurations for requesters in a specified resource pool. |
| 更新资源池QoS配置 (Update Resource Pool QoS Configuration) | 同步 | Updates the requester priority-based throttling and minimum bandwidth commitment settings for a resource pool using an XML configuration. |
| 列出请求者QoS信息 (List Requester QoS Infos) | 同步 | Queries the throttling configurations of all requesters in a resource pool. |
| 删除请求者QoS信息 (Delete Requester QoS Info) | 同步 | Deletes the throttling configurations of a specific requester in a resource pool. |

## API 调用模式

### 认证方式
The primary authentication method is **HMAC-SHA256 signature-based authorization** using the `Authorization` header.

- **Header format**:  
  `Authorization: OSS4-HMAC-SHA256 Credential=<access_key_id>/<date>/<region>/oss/aliyun_v4_request,Signature=<signature>`
- **Environment variable**: `ALIBABA_CLOUD_ACCESS_KEY_ID` and `ALIBABA_CLOUD_ACCESS_KEY_SECRET`
- While other auth methods may exist, HMAC-SHA256 is the standard for OSS REST API calls and is used in all documented examples.

### 服务端点 (Endpoint)
APIs use region-specific endpoints following the pattern:  
`https://oss-{region}.aliyuncs.com`

Common regions include:
- `cn-hangzhou`
- `cn-shanghai`
- `cn-beijing`

All operations are performed via HTTP methods (GET, PUT, DELETE) with query parameters specifying the action (e.g., `?resourcePool`, `?priorityQos`).

### 同步调用模式
All Resource Pool Management APIs are **synchronous**:
1. Construct a properly signed HTTP request with the required query parameters and headers.
2. Send the request to the region-specific OSS endpoint.
3. Receive an immediate response:
   - Successful operations return `200 OK` (with XML body) or `204 No Content` (for deletions).
   - Errors return standard HTTP error codes (e.g., `403`, `404`) with XML error details.
4. Parse the XML response to extract configuration data or confirm deletion.

No polling or async handling is required—responses are returned immediately upon processing.

## 参数参考

### 列出资源池 (List Resource Pools)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| max-keys | Integer | false | The maximum number of resource pool information entries returned this time. |
| continuation-token | String | false | The resource pool from which information starts to be returned. |

### 获取资源池信息 (Get Resource Pool Info)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| resourcePool | String | true | The name of the resource pool. |

### 删除资源池QoS配置 (Delete Resource Pool QoS Configuration)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| resourcePool | String | true | The name of the resource pool from which you want to delete the priority QoS configuration. |

### 获取资源池QoS配置 (Get Resource Pool QoS Configuration)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| resourcePool | string | true | The name of the resource pool to query. |

### 获取请求者优先级QoS配置 (Get Requester Priority QoS Configuration)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| resourcePool | String | true | The name of the resource pool to query. The name must be unique within the region for the current Alibaba Cloud account. |

### 更新资源池QoS配置 (Update Resource Pool QoS Configuration)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| resourcePool | String | true | The name of the target resource pool. |
| PriorityQosConfiguration | Container | true | A container for the priority-based throttling configurations of the resource pool. |
| PriorityCount | Integer | true | The number of priority levels. The value must be an integer from 3 to 10. |
| DefaultPriorityLevel | Integer | true | The default priority level. The value must be an integer from 1 to the value of PriorityCount. |
| DefaultGuaranteedQosConfiguration | Container | false | The default minimum bandwidth commitment configuration. |
| QosPriorityLevelConfiguration | Container | true | A container for the throttling configuration of a specific priority level. |
| PriorityLevel | Integer | true | The priority level. The value must be an integer from 1 to the value of PriorityCount. |
| GuaranteedQosConfiguration | Container | true | A container for the minimum bandwidth commitment configuration of a specific priority level. |
| TotalUploadBandwidth | Integer | false | The minimum total upload bandwidth. Unit: Gbit/s. |
| IntranetUploadBandwidth | Integer | false | The minimum internal network upload bandwidth. Unit: Gbit/s. |
| ExtranetUploadBandwidth | Integer | false | The minimum external network upload bandwidth. Unit: Gbit/s. |
| TotalDownloadBandwidth | Integer | false | The minimum total download bandwidth. Unit: Gbit/s. |
| IntranetDownloadBandwidth | Integer | false | The minimum internal network download bandwidth. Unit: Gbit/s. |
| ExtranetDownloadBandwidth | Integer | false | The minimum external network download bandwidth. Unit: Gbit/s. |
| Subjects | Container | true | A container for the throttling objects that are subject to a specific priority level. |
| Requester | String | true | The UID of the requester that is subject to the current priority level. |

### 列出请求者QoS信息 (List Requester QoS Infos)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| resourcePool | String | true | The name of the resource pool. |
| max-keys | Integer | false | The maximum number of requesters whose throttling configurations you want to query. |
| continuation-token | String | false | The requester from which the throttling configurations are returned. |

### 删除请求者QoS信息 (Delete Requester QoS Info)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| resourcePool | String | true | Name of the target resource pool. |
| qosRequester | String | true | User ID (UID) of the requester. |

## 代码示例

### List Resource Pools - Shell - All Regions

```bash
GET /?resourcePool&max-keys=10&continuation-token=abcd
Host: oss-cn-hangzhou.aliyuncs.com
Date: Fri, 27 Dec 2024 03:21:12 GMT
Authorization: OSS4-HMAC-SHA256 Credential=LTAI********************/20250417/cn-hangzhou/oss/aliyun_v4_request,Signature=a7c3554c729d71929e0b84489addee6b2e8d5cb48595adfc51868c299c0c218e
```

### Get Resource Pool Info - Shell - All Regions

```bash
GET /?resourcePoolInfo&resourcePool=resource-pool-for-ai
Host: oss-cn-hangzhou.aliyuncs.com
Date: Fri, 27 Dec 2024 03:21:12 GMT
Authorization: OSS4-HMAC-SHA256 Credential=LTAI********************/20250417/cn-hangzhou/oss/aliyun_v4_request,Signature=a7c3554c729d71929e0b84489addee6b2e8d5cb48595adfc51868c299c0c218e
```

### Get Resource Pool Info Response - XML - All Regions

```xml
HTTP/1.1 200 OK
Date: Fri, 27 Dec 2024 03:21:12 GMT
Content-Length: 624
Content-Type: application/xml

<?xml version="1.0" encoding="UTF-8"?>
<GetResourcePoolInfoResponse>
  <Region>oss-cn-hangzhou</Region>
  <Name>resource-pool-for-ai</Name>
  <Owner>103xxxx</Owner>
  <CreateTime>2024-11-29T08:42:32.000Z</CreateTime>
  <QoSConfiguration>
    <TotalUploadBandwidth>10</TotalUploadBandwidth>
    <IntranetUploadBandwidth>-1</IntranetUploadBandwidth>
    <ExtranetUploadBandwidth>-1</ExtranetUploadBandwidth>
    <TotalDownloadBandwidth>10</TotalDownloadBandwidth>
    <IntranetDownloadBandwidth>-1</IntranetDownloadBandwidth>
    <ExtranetDownloadBandwidth>-1</ExtranetDownloadBandwidth>
  </QoSConfiguration>
</GetResourcePoolInfoResponse>
```

### Delete Requester QoS Info - Shell - All Regions

```bash
DELETE /?requesterQosInfo&resourcePool=resource-pool-for-ai&qosRequester=300xxxx
Host: oss-cn-hangzhou.aliyuncs.com  
Date: Fri, 27 Dec 2024 03:21:12 GMT
Authorization: OSS4-HMAC-SHA256 Credential=LTAI********************/20250417/cn-hangzhou/oss/aliyun_v4_request,Signature=a7c3554c729d71929e0b84489addee6b2e8d5cb48595adfc51868c299c0c218e
```

### Get Requester Priority QoS Configuration - HTTP - All Regions

```http
GET /?requesterPriorityQos&resourcePool=my-test-pool HTTP/1.1
Host: oss-cn-hangzhou.aliyuncs.com
Date: Fri, 10 Oct 2025 07:38:42 GMT
Authorization: OSS qn6qrrqxo2oawuk53otfjbyc:kZoYNv66bsmc10+dcGKw5x2P****
```

### Update Requester Priority QoS Configuration - XML - China

```xml
PUT /?requesterPriorityQos&resourcePool=ResourcePoolName
Host: oss-cn-shanghai.aliyuncs.com
Date: Fri, 10 Oct 2025 07:38:42 GMT
Content-Type: application/xml
Content-Length: content length

<PriorityQosConfiguration>
  <PriorityCount>5</PriorityCount>
  <DefaultPriorityLevel>1</DefaultPriorityLevel>
  <DefaultGuaranteedQosConfiguration>
    <TotalUploadBandwidth>10</TotalUploadBandwidth>
    <IntranetUploadBandwidth>20</IntranetUploadBandwidth>
    <ExtranetUploadBandwidth>30</ExtranetUploadBandwidth>
    <TotalDownloadBandwidth>40</TotalDownloadBandwidth>
    <IntranetDownloadBandwidth>50</IntranetDownloadBandwidth>
    <ExtranetDownloadBandwidth>60</ExtranetDownloadBandwidth>
  </DefaultGuaranteedQosConfiguration>
  <QosPriorityLevelConfiguration>
    <PriorityLevel>1</PriorityLevel>
    <GuaranteedQosConfiguration>
      <TotalUploadBandwidth>20</TotalUploadBandwidth>
      <TotalDownloadBandwidth>20</TotalDownloadBandwidth>
      <ExtranetUploadBandwidth>10</ExtranetUploadBandwidth>
      <IntranetUploadBandwidth>10</IntranetUploadBandwidth>
      <ExtranetDownloadBandwidth>10</ExtranetDownloadBandwidth>
      <IntranetDownloadBandwidth>10</IntranetDownloadBandwidth>
    </GuaranteedQosConfiguration>
    <Subjects>
      <Requester>2387497xx390843</Requester>
      <Requester>348397xxx348793</Requester>
    </Subjects>
  </QosPriorityLevelConfiguration>
  <QosPriorityLevelConfiguration>
    <PriorityLevel>5</PriorityLevel>
    <GuaranteedQosConfiguration>
      <TotalUploadBandwidth>20</TotalUploadBandwidth>
      <TotalDownloadBandwidth>20</TotalDownloadBandwidth>
      <ExtranetUploadBandwidth>10</ExtranetUploadBandwidth>
      <IntranetUploadBandwidth>10</IntranetUploadBandwidth>
      <ExtranetDownloadBandwidth>10</ExtranetDownloadBandwidth>
      <IntranetDownloadBandwidth>10</IntranetDownloadBandwidth>
    </GuaranteedQosConfiguration>
    <Subjects>
      <Requester>2387497xx390843</Requester>
      <Requester>348397xxx348793</Requester>
    </Subjects>
  </QosPriorityLevelConfiguration>
</PriorityQosConfiguration>
```

### List Requester QoS Infos - Shell - All Regions

```bash
GET /?requesterQosInfo&resourcePool=resource-pool-for-ai&continuation-token=1105678&max-keys=2
Host: oss-cn-shanghai.aliyuncs.com
Date: Sun, 11 Aug 2024 17:45:00 GMT
Authorization: SignatureValue
```

## 常见问题

Q: What authentication method should I use for OSS Resource Pool Management APIs?
A: Use HMAC-SHA256 signature-based authorization with your Alibaba Cloud AccessKey ID and Secret. Set the `Authorization` header as shown in the examples. Store credentials in environment variables `ALIBABA_CLOUD_ACCESS_KEY_ID` and `ALIBABA_CLOUD_ACCESS_KEY_SECRET`.

Q: Are these APIs synchronous or asynchronous?
A: All Resource Pool Management APIs are synchronous. You receive the full response (or confirmation of deletion) immediately after sending the request—no polling is required.

Q: How do I specify the region for my API calls?
A: Use the region-specific endpoint `https://oss-{region}.aliyuncs.com`. Common regions include `cn-hangzhou`, `cn-shanghai`, and `cn-beijing`. The resource pool name must be unique within the specified region.

Q: What does a bandwidth value of -1 mean in QoS configurations?
A: A value of `-1` indicates that there is no bandwidth limit (unlimited) for that specific traffic type (e.g., intranet upload, extranet download).

Q: Can I manage both bucket-level and requester-level QoS with these APIs?
A: Yes. Use `priorityQos` endpoints for bucket and bucket group QoS, and `requesterPriorityQos` or `requesterQosInfo` endpoints for requester (UID)-based QoS configurations.