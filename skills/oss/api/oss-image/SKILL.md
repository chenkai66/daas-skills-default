---
name: oss-image
description: |
  This skill covers the Object Storage Service (OSS) Image Processing API for managing image styles, including creating, querying, listing, and deleting custom image transformation presets. Image styles allow you to define reusable IMG parameter sequences (e.g., resize, crop, watermark) that can be applied to images via URL suffixes. This is a synchronous, infrastructure-level API with no AI models involved. Use this for programmatic bucket-level image style management.
  Trigger: API, SDK, 代码, code, 编程, programming, 调用, 接口, image, 图片, style, 样式, processing, 处理, resize, crop, watermark, image style, IMG parameters, PutStyle, GetStyle, ListStyle, DeleteStyle, OSS image processing
---

# Object Storage Service 图片处理 (Image Processing)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 管理图片样式 (Manage Image Styles) | 同步 | 创建、查询、列出和删除存储桶的图片样式。 |

## API 调用模式

### 认证方式
Use **HMAC-SHA256 signature-based authentication** via the `Authorization` header, which is the standard method for OSS APIs.

- Header format:  
  `Authorization: OSS4-HMAC-SHA256 Credential=<access_key_id>/<date>/<region>/oss/aliyun_v4_request,Signature=<signature>`
- Store your credentials in environment variables:  
  `ALIBABA_CLOUD_ACCESS_KEY_ID` and `ALIBABA_CLOUD_ACCESS_KEY_SECRET`
- While temporary tokens (STS) are supported, permanent access keys are recommended for server-side image style management.

### 服务端点 (Endpoint)
The base endpoint follows the OSS regional pattern:

- Endpoint pattern: `https://{bucket_name}.oss-{region}.aliyuncs.com`
- Common regions: `cn-hangzhou`, `cn-shanghai`, `cn-beijing`

All image style operations are bucket-scoped and use query parameters (`?style`, `?style&styleName=...`) on the bucket endpoint.

### 同步调用模式
All image style operations (create, get, list, delete) are **synchronous**:

1. Construct a request to the bucket endpoint with the appropriate HTTP method and query parameters.
2. Sign the request using your AccessKey pair.
3. Send the request — the response is immediate:
   - `PUT /?style&styleName=...` → creates a style (200 OK on success)
   - `GET /?style&styleName=...` → retrieves a specific style (200 OK + XML body)
   - `GET /?style` → lists all styles (200 OK + XML body)
   - `DELETE /?style&styleName=...` → deletes a style (200 OK on success)

No polling or async handling is required.

## 参数参考

### 管理图片样式 (Manage Image Styles)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| styleName | string | 是 | The name of the image style. Must be unique within the bucket. |
| Style | container | 是 (for create) | XML container for the image style definition. |
| Content | string | 是 (for create) | The IMG processing parameters (e.g., `image/resize,p_50`). Supports multiple operations separated by forward slashes. |

> Note: For `DeleteStyle`, the `styleName` is passed as a query parameter, not in the body.

## 代码示例

### Create an image style - HTTP - cn-hangzhou

```http
PUT /?style&styleName=imagestyle HTTP/1.1
Date: Thu, 17 Apr 2025 05:34:24 GMT
Content-Length: 63
Host: oss-example.oss-cn-hangzhou.aliyuncs.com
Authorization: OSS4-HMAC-SHA256 Credential=LTAI********************/20250417/cn-hangzhou/oss/aliyun_v4_request,AdditionalHeaders=content-length,Signature=a7c3554c729d71929e0b84489addee6b2e8d5cb48595adfc51868c299c0c218e

<Style>
 <Content>image/resize,p_50</Content>
</Style>
```

### Query a specific image style - HTTP - cn-hangzhou

```http
GET /?style&styleName=imagestyle HTTP/1.1
Date: Thu, 17 Apr 2025 05:34:24 GMT
Host: oss-example.oss-cn-hangzhou.aliyuncs.com
Authorization: OSS4-HMAC-SHA256 Credential=LTAI********************/20250417/cn-hangzhou/oss/aliyun_v4_request,Signature=a7c3554c729d71929e0b84489addee6b2e8d5cb48595adfc51868c299c0c218e
```

### List all image styles - HTTP - cn-hangzhou

```http
GET /?style HTTP/1.1
Date: Thu, 17 Apr 2025 05:34:24 GMT
Host: oss-example.oss-cn-hangzhou.aliyuncs.com
Authorization: OSS4-HMAC-SHA256 Credential=LTAI********************/20250417/cn-hangzhou/oss/aliyun_v4_request,Signature=a7c3554c729d71929e0b84489addee6b2e8d5cb48595adfc51868c299c0c218e
```

### Delete an image style - HTTP - cn-hangzhou

```http
DELETE /?style&styleName=imagestyle HTTP/1.1
Date: Thu, 17 Apr 2025 05:38:38 GMT
Host: oss-example.oss-cn-hangzhou.aliyuncs.com
Authorization: OSS4-HMAC-SHA256 Credential=LTAI********************/20250417/cn-hangzhou/oss/aliyun_v4_request,Signature=a7c3554c729d71929e0b84489addee6b2e8d5cb48595adfc51868c299c0c218e
```

> Available regions include `cn-hangzhou`, `cn-shanghai`, `cn-beijing`, `ap-southeast-1`, and others. Replace the region in the hostname accordingly.

## 常见问题

Q: What are IMG parameters and how do I use them in a style?
A: IMG parameters are OSS-specific transformation instructions (e.g., `image/resize,w_200`, `image/crop,w_100,h_100`). You combine them into a single string (separated by `/`) and assign it as the `Content` of an image style. Once saved, append `?x-oss-process=style/<styleName>` to any image URL to apply it.

Q: Can I update an existing image style?
A: No. OSS does not support updating a style directly. You must delete the old style and create a new one with the same name and updated content.

Q: Are image styles region-specific?
A: Yes. Image styles are bound to a specific bucket in a specific region. You must manage them using the endpoint of that bucket’s region.

Q: What permissions are required to manage image styles?
A: Your RAM user or role needs the `oss:PutStyle`, `oss:GetStyle`, `oss:ListStyle`, and `oss:DeleteStyle` actions on the target bucket.

Q: Why am I getting a 403 error when calling these APIs?
A: Ensure your AccessKey has sufficient permissions and that the request is correctly signed using the OSS v4 signing process. Also verify that the bucket exists and the region in the endpoint matches the bucket’s actual region.