---
name: oss-replication
description: |
  This skill covers the Object Storage Service (OSS) Bucket Replication API, specifically for querying the progress of cross-region replication tasks. It enables developers to monitor data synchronization status between source and destination buckets using synchronous API calls. Use this skill when you need to track replication completion, verify rule execution, or integrate replication monitoring into operational workflows.
  Trigger: API, SDK, 代码, code, 编程, programming, 调用, 接口, replication, 复制, CRR, progress, 进度, location, 位置, bucket replication, 桶复制, GetBucketReplicationProgress, replication rule, data sync
---

# Object Storage Service 桶复制 (Bucket Replication)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 获取复制进度 (Get Replication Progress) | 同步 | Queries the progress of a data replication task of a bucket. |

## API 调用模式

### 认证方式
The primary authentication method is **OSS Signature (Authorization header)**, which uses your Alibaba Cloud AccessKey ID and Secret.

- Header format: `Authorization: OSS <AccessKeyID>:<Signature>`
- Environment variable for credentials: `ALIBABA_CLOUD_ACCESS_KEY_ID` and `ALIBABA_CLOUD_ACCESS_KEY_SECRET`
- Alternative methods (e.g., STS tokens) exist but are less common for basic replication monitoring; use the standard OSS signature for simplicity and broad compatibility.

### 服务端点 (Endpoint)
APIs use region-specific endpoints following the pattern:  
`https://{bucket-name}.{region}.aliyuncs.com`

Common regions include:
- `oss-cn-hangzhou`
- `oss-cn-shanghai`
- `oss-cn-beijing`

Replace `{bucket-name}` with your actual bucket name and `{region}` with the region where the bucket resides.

### 同步调用模式
The `GetBucketReplicationProgress` operation is a **synchronous** RESTful GET request:

1. Construct the request URL with query parameters `replicationProgress` and `rule-id`
2. Sign the request using OSS signature version 1 or 2
3. Send the HTTP GET request to the bucket endpoint
4. Receive an immediate XML response containing replication metrics (e.g., `Progress`, `HistoricalObjectCount`, `NewObjectCount`)
5. Parse the response to extract current replication status

No polling or async handling is required—results are returned in a single round trip.

## 参数参考

### 获取复制进度 (Get Replication Progress)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| rule-id | String | 是 | The ID of the data replication rule. You can call the GetBucketReplication operation to query the ID. |

## 代码示例

### Get Replication Progress - HTTP Request - All Regions

```http
GET /?replicationProgress&rule-id=test_replication_1 HTTP/1.1
Host: oss-example.oss-cn-hangzhou.aliyuncs.com
Date: Thu, 24 Sep 2015 15:39:15 GMT
Authorization: OSS qn6q**************:77Dv****************
```

### Get Replication Progress - Python (using oss2 SDK) - cn-hangzhou

```python
import oss2

# Initialize auth and bucket
auth = oss2.Auth('<your-access-key-id>', '<your-access-key-secret>')
bucket = oss2.Bucket(auth, 'https://oss-cn-hangzhou.aliyuncs.com', 'oss-example')

# Get replication progress for a specific rule
result = bucket.get_bucket_replication_progress('test_replication_1')
print(f"Progress: {result.progress}%")
print(f"Historical objects: {result.historical_object_count}")
print(f"New objects: {result.new_object_count}")
```

### Get Replication Progress - Java (using aliyun-sdk-oss) - cn-shanghai

```java
import com.aliyun.oss.OSS;
import com.aliyun.oss.OSSClientBuilder;
import com.aliyun.oss.model.ReplicationProgress;

public class GetReplicationProgressExample {
    public static void main(String[] args) {
        String endpoint = "https://oss-cn-shanghai.aliyuncs.com";
        String accessKeyId = "<your-access-key-id>";
        String accessKeySecret = "<your-access-key-secret>";
        String bucketName = "oss-example";

        OSS ossClient = new OSSClientBuilder().build(endpoint, accessKeyId, accessKeySecret);
        try {
            ReplicationProgress progress = ossClient.getBucketReplicationProgress(bucketName, "test_replication_1");
            System.out.println("Progress: " + progress.getProgress() + "%");
            System.out.println("Historical objects: " + progress.getHistoricalObjectCount());
            System.out.println("New objects: " + progress.getNewObjectCount());
        } finally {
            ossClient.shutdown();
        }
    }
}
```

### Get Replication Progress - Bash (curl) - cn-beijing

```bash
#!/bin/bash
# Note: Requires manual signature generation (simplified here for illustration)
BUCKET="oss-example"
REGION="oss-cn-beijing"
RULE_ID="test_replication_1"
DATE=$(date -u +"%a, %d %b %Y %H:%M:%S GMT")
HOST="$BUCKET.$REGION.aliyuncs.com"
RESOURCE="/?replicationProgress&rule-id=$RULE_ID"

# In practice, generate OSS signature using your AccessKeySecret
# This example assumes precomputed signature
AUTH_HEADER="Authorization: OSS <your-access-key-id>:<computed-signature>"

curl -H "Host: $HOST" \
     -H "Date: $DATE" \
     -H "$AUTH_HEADER" \
     "https://$HOST$RESOURCE"
```

## 常见问题

Q: How do I find the replication rule ID needed for `get_bucket_replication_progress`?
A: Call the `GetBucketReplication` API first, which returns all configured replication rules along with their IDs. The rule ID is specified when you initially set up replication via `PutBucketReplication`.

Q: What does the replication progress percentage represent?
A: The progress indicates the percentage of objects (by count) that have been successfully replicated from the source bucket to the destination bucket under the specified rule. It includes both historical and newly created objects.

Q: Can I monitor replication progress across multiple rules simultaneously?
A: No, each call to `GetBucketReplicationProgress` retrieves progress for one rule only. To monitor multiple rules, call the API once per rule ID obtained from `GetBucketReplication`.

Q: Is there a delay in replication progress updates?
A: Yes, progress metrics are updated periodically (typically every few minutes). The reported progress may lag behind real-time replication activity, especially during high-volume transfers.

Q: Which regions support bucket replication and progress tracking?
A: Bucket replication is supported in most Alibaba Cloud regions that offer OSS Standard or IA storage classes. Common regions include cn-hangzhou, cn-shanghai, cn-beijing, ap-southeast-1, and cn-shanghai. Verify regional availability in the official OSS documentation.