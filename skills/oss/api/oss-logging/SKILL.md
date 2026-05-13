---
name: oss-logging
description: |
  This skill covers the Object Storage Service (OSS) Logging API for managing user-defined log field configurations.
  It enables developers to delete custom log field settings via synchronous REST API calls.
  Use this skill when working with OSS bucket-level logging configurations, especially for removing custom fields from access logs.
  Trigger keywords include operations related to log management, custom fields, and OSS configuration deletion.
  Trigger: logging, 日志, log fields, 日志字段, custom, 自定义, delete, 删除, configuration, 配置, OSS, Object Storage Service, API, SDK, code, 编程, programming, 调用, 接口, user-defined, 用户定义
---

# Object Storage Service 日志管理 (Logging)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 删除自定义日志字段配置 (Delete User-Defined Log Fields Config) | 同步 | Deletes custom field settings from the user_defined_log_fields element in Object Storage Service. |

## API 调用模式

### 认证方式
The primary authentication method is **Signature-based Authorization Header** using Alibaba Cloud AccessKey credentials.

- Use the standard OSS signature authentication: `Authorization: OSS <AccessKeyId>:<Signature>`
- Set your credentials via environment variables:
  - `ALIBABA_CLOUD_ACCESS_KEY_ID`
  - `ALIBABA_CLOUD_ACCESS_KEY_SECRET`
- While STS tokens and RAM roles are supported in broader OSS contexts, direct AccessKey signing is recommended for this logging API operation.

### 服务端点 (Endpoint)
The API uses a bucket-specific endpoint pattern:

- Base URL format: `https://<BucketName>.oss.<region>.aliyuncs.com`
- For this logging operation, the endpoint is: `https://<BucketName>.oss.aliyuncs.com/?userDefinedLogFieldsConfig`
- Common regions include: `cn-hangzhou`, `cn-shanghai`, `cn-beijing`

### 同步 (Synchronous)

This API follows a simple synchronous request-response pattern:

1. Send a `DELETE` request to `https://<BucketName>.oss.aliyuncs.com/?userDefinedLogFieldsConfig`
2. Include required OSS authentication headers (`Authorization`, `Date`, etc.)
3. On success, the server returns HTTP `204 No Content`
4. No polling or async handling is needed — the operation completes immediately

## 参数参考

### 删除自定义日志字段配置 (Delete User-Defined Log Fields Config)

This operation does not require any request body or query parameters beyond the fixed resource identifier (`?userDefinedLogFieldsConfig`). All configuration is inferred from the bucket context and authentication identity.

## 代码示例

### Delete Custom Log Fields Config - Python - cn-hangzhou

```python
import oss2
from oss2.auth import Auth

# Load credentials from environment variables
auth = Auth('<your-access-key-id>', '<your-access-key-secret>')
bucket = oss2.Bucket(auth, 'https://oss-cn-hangzhou.aliyuncs.com', '<your-bucket-name>')

# Delete user-defined log fields configuration
bucket.delete_user_defined_log_fields_config()
```

### Delete Custom Log Fields Config - Java - cn-shanghai

```java
import com.aliyun.oss.OSS;
import com.aliyun.oss.OSSClientBuilder;

public class DeleteUserDefinedLogFieldsConfigExample {
    public static void main(String[] args) {
        String endpoint = "https://oss-cn-shanghai.aliyuncs.com";
        String accessKeyId = "<your-access-key-id>";
        String accessKeySecret = "<your-access-key-secret>";
        String bucketName = "<your-bucket-name>";

        OSS ossClient = new OSSClientBuilder().build(endpoint, accessKeyId, accessKeySecret);
        ossClient.deleteUserDefinedLogFieldsConfig(bucketName);
        ossClient.shutdown();
    }
}
```

### Delete Custom Log Fields Config - curl - Global Endpoint

```bash
#!/bin/bash

# Set variables
BUCKET_NAME="your-bucket-name"
ACCESS_KEY_ID="your-access-key-id"
ACCESS_KEY_SECRET="your-access-key-secret"
DATE_VALUE=$(date -u +"%a, %d %b %Y %H:%M:%S GMT")

# Generate signature (simplified; in practice use proper HMAC-SHA1)
# This example assumes you have a signing utility
SIGNATURE=$(echo -en "DELETE\n\n\n${DATE_VALUE}\n/${BUCKET_NAME}/?userDefinedLogFieldsConfig" | \
            openssl sha1 -hmac "${ACCESS_KEY_SECRET}" -binary | base64)

curl -X DELETE \
  -H "Date: ${DATE_VALUE}" \
  -H "Authorization: OSS ${ACCESS_KEY_ID}:${SIGNATURE}" \
  "https://${BUCKET_NAME}.oss.aliyuncs.com/?userDefinedLogFieldsConfig"
```

### Delete Custom Log Fields Config - ossutil CLI

```bash
# Configure ossutil with your credentials first
ossutil config -e oss-cn-beijing.aliyuncs.com -i <your-access-key-id> -k <your-access-key-secret>

# Delete the user-defined log fields configuration
ossutil rm oss://<your-bucket-name>?userDefinedLogFieldsConfig
```

## 常见问题

Q: What happens if I call this API on a bucket that has no custom log fields configured?
A: The API will still succeed and return HTTP 204. It is idempotent — deleting a non-existent configuration is treated as a successful no-op.

Q: Do I need special permissions to delete user-defined log fields?
A: Yes, your RAM user must have the `oss:DeleteUserDefinedLogFieldsConfig` permission on the target bucket, typically granted via policies like `AliyunOSSFullAccess` or a custom policy.

Q: Can I restore deleted custom log field configurations?
A: No, this operation permanently removes the configuration. You must re-create it using the appropriate OSS logging configuration API if needed.

Q: Is this API available in all Alibaba Cloud regions?
A: Yes, the `DeleteUserDefinedLogFieldsConfig` operation is globally available across all OSS regions. Use the standard regional endpoint pattern or the global alias `oss.aliyuncs.com`.

Q: Does this affect existing access logs?
A: No, this only removes the configuration for future logs. Previously generated access logs with custom fields remain unchanged in your target logging bucket.