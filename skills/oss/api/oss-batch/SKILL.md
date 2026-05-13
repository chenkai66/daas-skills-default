---
name: oss-batch
description: |
  This skill covers the Object Storage Service (OSS) Batch Operations API for managing large-scale object operations such as tagging, ACL updates, and restoration. It includes creating, listing, describing, updating priority, and controlling the status of batch jobs. All operations are synchronous REST API calls using XML payloads over HTTP/HTTPS. Use this skill to automate bulk object management tasks in OSS buckets with manifest-driven job definitions and detailed reporting.
  Trigger: API, SDK, async, batch, batch job, batch processing, code, job, list, operation, priority, programming, update, 代码, 优先级, 作业, 列出, 异步, 批量, 批量作业, 批量处理, 接口, 操作, 更新, 编程, 调用
---

# Object Storage Service 批量操作 (Batch Operations)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 管理批量作业 (Manage Batch Jobs) | 同步 | 创建、描述、列出、更新优先级和状态的批量作业。 |
| 列出批量作业 (List Batch Jobs) | 同步 | 列出所有的批量作业。 |
| 更新作业优先级 (Update Job Priority) | 同步 | 更新批量作业的优先级。 |

## API 调用模式

### 认证方式
The primary authentication method is **OSS Signature-based authorization** using the `Authorization` header.

- Header format: `Authorization: OSS <AccessKeyId>:<Signature>`
- Environment variable for credentials: `ALIBABA_CLOUD_ACCESS_KEY_ID` and `ALIBABA_CLOUD_ACCESS_KEY_SECRET`
- While other methods like STS tokens exist, signature-based auth is recommended for batch operations as shown in all official examples.

### 服务端点 (Endpoint)
The base endpoint follows the region-specific pattern:

`https://oss-<region>.aliyuncs.com`

Common regions include:
- `oss-cn-hangzhou.aliyuncs.com`
- `oss-cn-shanghai.aliyuncs.com`
- `oss-cn-beijing.aliyuncs.com`

All batch operation APIs are bucket-level operations and must be sent to the endpoint of the bucket's region.

### 同步调用模式
All batch operations use a **synchronous request-response** pattern over HTTP:

1. **CreateJob**: Send a `POST` request with an XML body to `/` with query parameter `?batchJob`. The response returns immediately with a `JobId`.
2. **DescribeJob / ListJobs**: Send a `GET` request to `/` with `?batchJob[&batchJobId=...]` or `?batchJob[&batchJobStatuses=...]`. Returns XML result immediately.
3. **UpdateJobPriority / UpdateJobStatus**: Send a `POST` request with query parameters only (no body) to `/` with `?batchJobPriority&batchJobId=...&targetPriority=...` or `?batchJobStatus&batchJobId=...&requestedJobStatus=...`.

No polling is required — each call returns the current state or confirmation instantly. However, note that job *execution* is asynchronous; these APIs manage job metadata and configuration, not real-time task progress.

## 参数参考

### 管理批量作业 (Manage Batch Jobs)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| ConfirmationRequired | boolean | false | Confirmation before the job is executed. |
| Operation | container | true | The type of operation to perform in the batch job. Supported operations include PutObjectTagging, AddObjectTagging, DeleteObjectTagging, PutObjectAcl, and RestoreObject. |
| Report | container | true | The configuration node for the output report. |
| ClientRequestToken | string | true | A unique identifier to ensure the idempotence of the request. |
| Manifest | container | false | The manifest file node. You must specify either this node or KeyPrefixManifestGenerator. |
| KeyPrefixManifestGenerator | container | false | Generates a manifest file based on a prefix. You must specify either this node or Manifest. |

### 列出批量作业 (List Batch Jobs)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| batchJobStatuses | String | false | The filter condition for job status. Valid values: Active, Cancelled, Cancelling, Complete, Completing, Failed, Failing, New, Paused, Pausing, Preparing, Ready, Suspended. Multiple values separated by `\|` (e.g., `Active\|Complete`). |
| max-keys | Integer | false | The maximum number of jobs to return (1–1000). Default: 100. |
| continuation-token | String | false | Pagination token for retrieving next page of results. |

### 更新作业优先级 (Update Job Priority)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| batchJobId | string | true | The ID of the batch operation job (44-character alphanumeric string). |
| targetPriority | Integer | true | Target priority (0 to 2147483647). Higher value = higher priority. |

### 更新作业状态 (Update Job Status)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| batchJobId | string | true | The ID of the batch operation job. |
| requestedJobStatus | string | true | Target status: `Cancelled` or `Ready`. |
| statusUpdateReason | string | false | Reason for status change (1–256 characters). Required if `requestedJobStatus` is `Cancelled`. |

## 代码示例

### Create a Tagging Batch Job - XML - China

```xml
POST /?batchJob HTTP/1.1
Host: oss-cn-hangzhou.aliyuncs.com
Authorization: SignatureValue
<?xml version="1.0" encoding="UTF-8"?>
<CreateJobRequest>
  <ConfirmationRequired>false</ConfirmationRequired>
  <Operation>
    <PutObjectTagging>
      <TagSet>
        <Tag>
          <Key>Environment</Key>
          <Value>Production</Value>
        </Tag>
      </TagSet>
    </PutObjectTagging>
  </Operation>
  <Report>
    <Bucket>report-bucket</Bucket>
    <Enabled>true</Enabled>
    <Prefix>batch-reports/</Prefix>
    <ReportScope>AllTasks</ReportScope>
  </Report>
  <ClientRequestToken>unique-token-123</ClientRequestToken>
  <Manifest>
    <Location>
      <ETag>d41d8cd98f00b204e9800998ecf8427e</ETag>
      <Bucket>manifest-bucket</Bucket>
      <Object>manifest.csv</Object>
    </Location>
    <Spec>
      <Fields>Bucket,Key</Fields>
      <Format>OSS_BatchOperations_CSV_20250611</Format>
    </Spec>
  </Manifest>
  <Description>Batch job to set object tags</Description>
  <Priority>10</Priority>
  <RoleArn>arn:acs:ram::uid:role/BatchOperationRole</RoleArn>
</CreateJobRequest>
```

### Describe a Batch Job - HTTP - All Regions

```http
GET /?batchJob&batchJobId=MzRjZGU2NGQ3YTY5NGRhMTkxZmZhYzY5OTM5YTcxYWU= HTTP/1.1
Host: oss-cn-hangzhou.aliyuncs.com
Authorization: SignatureValue
```

### List Completed Batch Jobs with Pagination - HTTP - All Regions

```http
GET /?batchJob&batchJobStatuses=Complete&max-keys=10&continuation-token=next-page-token-123 HTTP/1.1
Host: oss-cn-hangzhou.aliyuncs.com
Authorization: SignatureValue
```

### Update Job Priority - HTTP - All Regions

```http
POST /?batchJobPriority&batchJobId=MzRjZGU2NGQ3YTY5NGRhMTkxZmZhYzY5OTM5YTcxYWU=&targetPriority=20 HTTP/1.1
Host: oss-cn-hangzhou.aliyuncs.com
Authorization: SignatureValue
```

### Cancel a Batch Job - HTTP - All Regions

```http
POST /?batchJobStatus&batchJobId=MzRjZGU2NGQ3YTY5NGRhMTkxZmZhYzY5OTM5YTcxYWU=&requestedJobStatus=Cancelled&statusUpdateReason=User%20requested%20cancellation HTTP/1.1
Host: oss-cn-hangzhou.aliyuncs.com
Authorization: OSS LTAI4Fw2Nb3o4f5a3a1f****:2s98lj9n796c9kdc6b5f4l5b****
```

### DescribeJob Response Example - XML - All Regions

```xml
HTTP/1.1 200 OK
<?xml version="1.0" encoding="UTF-8"?>
<DescribeJobResult>
  <Job>
    <ConfirmationRequired>false</ConfirmationRequired>
    <CreationTime>1749983400</CreationTime>
    <JobId>MzRjZGU2NGQ3YTY5NGRhMTkxZmZhYzY5OTM5YTcxYWU=</JobId>
    <Operation>
      <RestoreObject>
        <Days>7</Days>
        <Tier>Standard</Tier>
      </RestoreObject>
    </Operation>
    <Report>
      <Bucket>report-bucket</Bucket>
      <Enabled>true</Enabled>
      <Prefix>reports/</Prefix>
      <ReportScope>AllTasks</ReportScope>
    </Report>
    <Manifest>
      <Location>
        <ETag>d41d8cd98f00b204e9800998ecf8427e</ETag>
        <Bucket>manifest-bucket</Bucket>
        <Object>manifest.csv</Object>
        <VersionId>3/L4kqtJlcpXroDTDmJ+rmSpXd3dIbrHY+MTRCxf3vjVBH40Nr8X8gdRQBpUMLUo</VersionId>
      </Location>
      <Spec>
        <Fields>Bucket,Key</Fields>
        <Format>OSS_BatchOperations_CSV_20250611</Format>
      </Spec>
    </Manifest>
    <Description>Batch restore archive objects job</Description>
    <Priority>10</Priority>
    <RoleArn>arn:acs:ram::uid:role/BatchOperationRole</RoleArn>
    <StatusUpdateReason>Task completed successfully</StatusUpdateReason>
    <ProgressSummary>
      <NumberOfTasksFailed>0</NumberOfTasksFailed>
      <NumberOfTasksSucceeded>1000</NumberOfTasksSucceeded>
      <Timers>
        <ElapsedTimeInActiveSeconds>3600</ElapsedTimeInActiveSeconds>
      </Timers>
      <TotalNumberOfTasks>1000</TotalNumberOfTasks>
    </ProgressSummary>
    <Status>Complete</Status>
    <TerminationDate>1749987000</TerminationDate>
  </Job>
</DescribeJobResult>
```

### ListJobs Response Example - XML - All Regions

```xml
HTTP/1.1 200 OK
<?xml version="1.0" encoding="UTF-8"?>
<ListJobsResult>
   <NextToken>next-page-token-456</NextToken>
   <Jobs>
      <JobListDescriptor>
         <CreationTime>1749983400</CreationTime>
         <Description>Batch job for setting object tags</Description>
         <JobId>MzRjZGU2NGQ3YTY5NGRhMTkxZmZhYzY5OTM5YTcxYWU=</JobId>
         <Operation>PutObjectTagging</Operation>
         <Priority>10</Priority>
         <ProgressSummary>
            <NumberOfTasksFailed>0</NumberOfTasksFailed>
            <NumberOfTasksSucceeded>1000</NumberOfTasksSucceeded>
            <Timers>
               <ElapsedTimeInActiveSeconds>3600</ElapsedTimeInActiveSeconds>
            </Timers>
            <TotalNumberOfTasks>1000</TotalNumberOfTasks>
         </ProgressSummary>
         <Status>Complete</Status>
         <TerminationDate>1749987000</TerminationDate>
      </JobListDescriptor>
   </Jobs>
</ListJobsResult>
```

## 常见问题

Q: What is the format of the manifest file for batch operations?
A: The manifest must be a CSV file stored in an OSS bucket, with fields specified in the `Manifest.Spec.Fields` (e.g., `Bucket,Key`). The format must be `OSS_BatchOperations_CSV_20250611`. Each row represents one object to process.

Q: How do I authenticate my batch operation requests?
A: Use OSS signature-based authentication. Construct the `Authorization` header as `OSS <AccessKeyId>:<Signature>`, where the signature is computed using your AccessKeySecret and the standard OSS signing algorithm.

Q: Can I update a job’s priority after it has started executing?
A: Yes, you can call `UpdateJobPriority` at any time while the job is in an active state (e.g., `Active`, `Preparing`, `Ready`). The new priority takes effect immediately for pending tasks.

Q: What job statuses can I filter by in ListJobs?
A: Valid statuses include: Active, Cancelled, Cancelling, Complete, Completing, Failed, Failing, New, Paused, Pausing, Preparing, Ready, and Suspended. You can combine multiple statuses using `\|` (e.g., `Active\|Complete`).

Q: Is there a limit to the number of batch jobs I can create?
A: Yes, Alibaba Cloud imposes quotas on batch jobs per bucket and account. Check the latest OSS documentation for current limits on concurrent jobs, total jobs, and manifest size.