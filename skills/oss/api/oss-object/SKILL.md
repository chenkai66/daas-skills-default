---
name: oss-object
description: |
  This skill covers core Object Storage Service (OSS) object operations including upload, download, copy, delete, metadata management, symbolic links, restore, and listing. It provides API patterns, authentication guidance, parameter references, and code examples for developers working with Alibaba Cloud OSS objects.
  Trigger: API, SDK, 代码, code, 编程, programming, 调用, 接口, object, upload, download, copy, delete, append, multipart, restore, symlink, metadata, head, list, version
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是以下路径选择 skill 的一种实现路径。如果你不确定该用哪条路径，先查看对应的 routing skill：

> - [管理存储对象（上传/下载/复制等）](../../intent/oss-manage-objects/SKILL.md)
> - [同步或传输大规模数据集](../../intent/oss-sync-datasets/SKILL.md)


# Object Storage Service 对象操作 (Object Operations)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 上传对象 (Upload Object) | 同步 | Uploads a file to a bucket using simple, multipart, or append upload methods. |
| 下载对象 (Download Object) | 同步 | Retrieves an object's content from a bucket. |
| 复制对象 (Copy Object) | 同步 | Copies objects within or across buckets in the same region. |
| 删除对象 (Delete Object) | 同步 | Deletes single or multiple objects from a bucket. |
| 管理对象元数据 (Manage Object Metadata) | 同步 | Gets or queries object metadata without retrieving content. |
| 管理符号链接 (Manage Symbolic Links) | 同步 | Creates and retrieves symbolic links pointing to target objects. |
| 恢复对象 (Restore Object) | 同步 | Restores archived objects for temporary access. |
| 列出对象 (List Objects) | 同步 | Lists objects in a bucket with support for versioning and pagination. |

## API 调用模式

### 认证方式
The primary authentication method is **Signature-based Authorization Header** using AccessKey credentials.

- **Header format**: `Authorization: OSS <AccessKeyId>:<Signature>`
- **Environment variable**: `ALIBABA_CLOUD_ACCESS_KEY_ID` and `ALIBABA_CLOUD_ACCESS_KEY_SECRET`
- Alternative methods like POST policy-based authentication exist for browser uploads, but signature-based headers are recommended for server-side applications.

### 服务端点 (Endpoint)
APIs use region-specific endpoints following this pattern:
`https://{bucket-name}.{region}.aliyuncs.com`

Common regions include:
- `cn-hangzhou`
- `cn-shanghai` 
- `cn-beijing`

### 同步调用模式
All object operations in this domain follow a synchronous request-response pattern:

1. Construct the HTTP request with proper method (GET, PUT, POST, DELETE, HEAD)
2. Include required headers including `Authorization`, `Date`, and operation-specific headers
3. Send the request to the appropriate endpoint
4. Process the immediate JSON/XML response or object data
5. Handle error codes (4xx/5xx) as needed

For operations requiring request bodies (e.g., DeleteMultipleObjects, DoMetaQuery), include properly formatted XML payloads with required `Content-Length` and `Content-MD5` headers.

## 参数参考

### 上传对象 (Upload Object)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| Append | String | true | Indicates that the request is sent to perform an AppendObject operation. |
| Position | String | true | Specifies the position from where the AppendObject operation starts. |
| Cache-Control | String | false | Specifies the Web page caching behavior for the object. |
| Content-Disposition | String | false | Specifies the name of the object when the object is downloaded. |
| Content-Encoding | String | false | Specifies the content encoding format of the object. |
| Content-MD5 | String | false | Content-MD5 is a string calculated by the MD5 algorithm. This header is used to check whether the message content is consistent with the sent content. |
| Expires | Integer | false | Specifies the expiration time. |
| x-oss-server-side-encryption | String | false | Specifies the server-side encryption algorithm. |
| x-oss-object-acl | String | false | Specifies the ACL for the object. |
| x-oss-storage-class | String | false | Specifies the storage class of the object. |

### 下载对象 (Download Object)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| response-content-type | String | false | Specifies the content-type header in the request returned by OSS. |
| response-content-language | String | false | Specifies the content-language header in the response returned by OSS. |
| response-expires | String | false | Specifies the expires header in the response returned by OSS. |
| response-cache-control | String | false | Specifies the cache-control header in the response returned by OSS. |
| response-content-disposition | String | false | Specifies the content-disposition header in the response returned by OSS. |
| response-content-encoding | String | false | Specifies the content-encoding header in the response returned by OSS. |
| Range | String | false | Specifies the range of object that is transmitted. |
| If-Modified-Since | String | false | If the time specified in the parameter is earlier than the object modification time or does not conform to the standards, OSS returns the object and the 200 OK message. Otherwise, the 304 Not Modified message is returned. |
| If-Unmodified-Since | String | false | If the time specified in the parameter is the same as or later than the object modification time, OSS returns the object and the 200 OK message. Otherwise, the 412 Precondition Failed message is returned. |
| If-Match | String | false | If the introduced ETag matches the ETag of the object, OSS transmits the object normally and returns the 200 OK message. Otherwise, the 412 Precondition Failed message is returned. |
| If-None-Match | String | false | If the introduced ETag does not match the ETag of the object, OSS transmits the object normally and returns the 200 OK message. Otherwise, the 304 Not Modified message is returned. |
| Accept-Encoding | String | false | Specifies the encoding type at the client-side. |

### 复制对象 (Copy Object)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| x-oss-copy-source | string | true | Specifies the address of the source object. |
| x-oss-copy-source-if-match | string | false | If the ETag of the source object is the same as the ETag provided by the user, the copy operation is performed. |
| x-oss-copy-source-if-none-match | string | false | If the ETag of the source object is different from the ETag provided by the user, the copy operation is performed. |
| x-oss-copy-source-if-unmodified-since | string | false | If the specified time is the same as or later than the modification time of the object, the object is copied normally. |
| x-oss-copy-source-if-modified-since | string | false | If the source object is modified after the time specified by the user, the copy operation is performed. |
| x-oss-metadata-directive | string | false | Specifies how to set the metadata of the target object. Valid values are COPY and REPLACE. |
| x-oss-server-side-encryption | string | false | Specifies the server-side entropy encoding encryption algorithm when OSS creates the target object. |
| x-oss-server-side-encryption-key-id | string | false | Indicates the primary key managed by KMS. |
| x-oss-object-acl | string | false | Specifies the ACL for the target object when it is created. |
| x-oss-storage-class | string | false | Specifies the storage class of the object. |
| x-oss-tagging | string | false | Specifies the tag of the object. |
| x-oss-tagging-directive | string | false | Specifies how to set the tag of the target object. |

### 删除对象 (Delete Object)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| Encoding-type | string | false | The Key parameter is UTF-8 encoded. If the Key parameter includes control characters which are not supported by the XML 1.0 standard, you can specify this header to encode the Key parameter in the returned result. |
| Content-Length | string | true | Indicates the length of the HTTP message body. |
| Content-MD5 | string | true | Content-MD5 is a string calculated with the MD5 algorithm. This header is used to check whether the content of the received message is consistent with that of the sent message. |
| Quiet | enumerated string | true | Enables the Quiet response mode. Valid values: true (enables Quiet mode), false (enables Verbose mode). |
| Key | string | true | Specifies the name of the object to be deleted. |
| VersionId | string | false | Indicates the version of the object that you want to delete. |

### 管理对象元数据 (Manage Object Metadata)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| mode | string | true | Specifies the retrieval mode (scalar or vector). |
| NextToken | string | false | The token used for pagination when the total number of objects is greater than the value of MaxResults. |
| MaxResults | integer | false | The maximum number of objects to return. Valid values: 0 to 100. |
| Query | string | true | The query condition. It includes the following options: Operation, Field, Value, and SubQueries. |
| Sort | string | false | Sorts the results by a specified field. |
| Order | string | false | The sorting order. Valid values: asc (ascending) or desc (descending). |
| Aggregations | container | false | The container for the information about aggregate operations. |

### 管理符号链接 (Manage Symbolic Links)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| x-oss-symlink-target | string | true | Indicates the target object that the symbolic link directs to. |
| x-oss-storage-class | string | false | Specifies the storage class of the target object. |

### 恢复对象 (Restore Object)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| restore | string | true | A query parameter indicating the restore operation. |
| versionId | string | false | The version ID of the object to be restored. |

### 列出对象 (List Objects)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| delimiter | String | false | A character for grouping object names. All object names that contain the same string from the prefix to the first occurrence of the delimiter are grouped as a single element named CommonPrefixes. |
| marker | String | false | The object from which the listing operation begins. Objects are returned in alphabetical order after the specified marker. |
| max-keys | String | false | The maximum number of objects to return. If the listing is not complete because of this limit, the response includes the NextMarker element to use as the marker for the next request. |
| prefix | String | false | The prefix that the names of objects to be listed must contain. |
| encoding-type | String | false | The encoding type of the content in the response. |
| list-type | Number | true | The version of the operation. Set the value to 2. |
| start-after | String | false | The object key after which the listing begins. |
| continuation-token | String | false | The token from which the list operation starts. |
| fetch-owner | Boolean | false | Specifies whether to include owner information in the response. |

## 代码示例

### 上传追加对象 - HTTP - all

```http
POST /oss.jpg?append&position=0 HTTP/1.1 
Host: oss-example.oss.aliyuncs.com 
Cache-control: no-cache 
Expires: Wed, 08 Jul 2015 16:57:01 GMT 
Content-Encoding: utf-8 
x-oss-storage-class: Archive
Content-Disposition: attachment;filename=oss_download.jpg 
Date: Wed, 08 Jul 2015 06:57:01 GMT 
Content-Type: image/jpg 
Content-Length: 1717 
Authorization: OSS qn6qrrqxo2oawuk53otfjbyc:kZoYNv66bsmc10+dcGKw5x2P****  

[1717 bytes of object data]
```

### 下载对象 - HTTP - china

```http
GET /oss.jpg HTTP/1.1
Host: oss-example.oss-cn-hangzhou.aliyuncs.com
Date: Fri, 24 Feb 2012 06:38:30 GMT
Authorization: OSS qn6qrrqxo2oawuk53otf****:UNQDb7GapEgJCZkcde6OhZ9J****
```

### 复制对象 - HTTP - china

```http
PUT /copy_oss.jpg HTTP/1.1 
Host: oss-example.oss-cn-hangzhou.aliyuncs.com 
Date: Fri, 24 Feb 2012 07:18:48 GMT 
x-oss-storage-class: Archive
x-oss-copy-source: /oss-example/oss.jpg 
Authorization: OSS qn6qrrqxo2oawuk53otfjbyc:gmnwPKuu20LQEjd+iPkL259A****
```

### 删除多个对象 - HTTP - all

```http
POST /?delete HTTP/1.1
Host: oss-example.oss-cn-hangzhou.aliyuncs.com
Date: Wed, 29 Feb 2012 12:26:16 GMT
Content-Length:151
Content-MD5: ohhnqLBJFiKkPSBO1eNaUA==
Authorization: OSS qn6qrrqxo2oawuk53otfjbyc:+z3gBfnFAxBcBDgx27Y/jEfb****
<?xml version="1.0" encoding="UTF-8"?>
<Delete> 
  <Quiet>false</Quiet>  
  <Object> 
    <Key>multipart.data</Key> 
  </Object>  
  <Object> 
    <Key>test.jpg</Key> 
  </Object>  
  <Object> 
    <Key>demo.jpg</Key> 
  </Object> 
</Delete>
```

### 获取对象元数据 - HTTP - china

```http
HEAD /oss.jpg HTTP/1.1
Host: oss-example.oss-cn-hangzhou.aliyuncs.com
Date: Fri, 24 Feb 2012 07:32:52 GMT
Authorization: OSS qn6qrrqxo2oawuk53otf****:JbzF2LxZUtanlJ5dLA092wpD****
```

### 创建符号链接 - HTTP - china

```http
PUT /link-to-oss.jpg?symlink HTTP/1.1 
Host: oss-example.oss-cn-hangzhou.aliyuncs.com 
Cache-control: no-cache 
Content-Disposition: attachment;filename=oss_download.jpg 
Date: Tue, 08 Nov 2016 02:00:25 GMT 
Authorization: OSS qn6qrrqxo2oawuk53otfjbyc:kZoYNv66bsmc10+dcGKw5x2****= x-oss-symlink-target: oss****
x-oss-storage-class: Standard
```

### 恢复归档对象 - HTTP - china

```http
POST /oss.jpg?restore HTTP/1.1
Host: oss-archive-example.oss-cn-hangzhou.aliyuncs.com
Date: Sat, 15 Apr 2017 07:45:28 GMT
Authorization: OSS e1Unnbm1rgdnpI:y4eyu+4yje5ioRCr****
```

### 列出对象V2 - HTTP - all

```http
GET /?list-type=2 HTTP/1.1
Host: examplebucket.oss-cn-hangzhou.aliyuncs.com
Date: Thu, 17 Apr 2025 08:43:27 GMT
Authorization: OSS4-HMAC-SHA256 Credential=LTAI********************/20250417/cn-hangzhou/oss/aliyun_v4_request,Signature=a7c3554c729d71929e0b84489addee6b2e8d5cb48595adfc51868c299c0c218e
```

## 常见问题

Q: How do I handle versioned objects when performing operations?
A: For versioned buckets, include the `versionId` parameter in your requests to target specific object versions. Operations like DeleteObject will create delete markers for the latest version if no versionId is specified.

Q: What authentication method should I use for server-side applications?
A: Use signature-based authorization with AccessKey credentials stored in environment variables (`ALIBABA_CLOUD_ACCESS_KEY_ID` and `ALIBABA_CLOUD_ACCESS_KEY_SECRET`). This provides secure, programmatic access to OSS APIs.

Q: How do I resume interrupted multipart uploads?
A: List existing multipart uploads using the ListMultipartUploads API, then upload remaining parts and complete the upload. Keep track of the uploadId returned during initialization.

Q: What's the difference between HeadObject and GetObjectMeta?
A: HeadObject returns standard HTTP headers plus OSS-specific headers, while GetObjectMeta returns only basic metadata (ETag, Size, LastModified) and uses a different endpoint with the `objectMeta` query parameter.

Q: How do I handle large object downloads efficiently?
A: Use the Range header to download objects in chunks, enabling parallel downloads and resumable transfers. This is especially useful for objects larger than 100MB.