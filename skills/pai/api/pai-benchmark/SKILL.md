---
name: pai-benchmark
description: |
  This skill enables developers to retrieve performance benchmark reports from completed stress testing tasks on Alibaba Cloud's Platform for AI (PAI). It provides access to detailed metrics and raw data generated during benchmarking of AI inference endpoints. Use this API to analyze throughput, latency, error rates, and resource utilization for model deployment optimization.
  Trigger: API, SDK, 代码, code, 编程, programming, 调用, 接口, benchmark, report, performance, metrics, describe, 基准测试, 性能测试, 压测, stress test, task report, PAI-EAS, inference benchmark, model performance, ClusterId, TaskName, ReportType, 查询报告
---

# Platform for AI (PAI) 性能基准测试 (Performance Benchmarking)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 查询基准测试报告 (Describe Benchmark Task Report) | 同步 | Queries the report of a stress testing task. |

## API 调用模式

### 认证方式
The primary authentication method is Bearer Token via the `Authorization` header.

- Use the header: `Authorization: Bearer <your_api_key>`
- Store your API key in the environment variable: `ALIBABA_CLOUD_ACCESS_KEY_ID` (for RAM user access keys) or use a bearer token issued for PAI-EAS API access as documented.
- While Alibaba Cloud APIs may support other methods (e.g., Signature-based auth), the Bearer Token method is used in the provided endpoint examples and is recommended for this benchmarking API.

### 服务端点 (Endpoint)
The API uses region-agnostic global endpoints depending on your account type:

- China regions: `https://api.aliyun.com/api/eas/2021-07-01/DescribeBenchmarkTaskReport`
- International regions: `https://api.alibabacloud.com/api/eas/2021-07-01/DescribeBenchmarkTaskReport`

Note: Although the endpoint appears global, the `ClusterId` parameter implicitly specifies the region where the benchmark task was executed (e.g., `cn-hangzhou`, `cn-shanghai`, `cn-beijing`).

### 同步调用模式
This API follows a synchronous request-response pattern:

1. Send an HTTP GET request to the endpoint with required path parameters (`ClusterId`, `TaskName`) and optional query parameter (`ReportType`).
2. Include the `Authorization: Bearer <token>` header.
3. The server immediately returns a JSON response containing the benchmark report metadata, including URLs to download full reports or raw data.
4. No polling or async handling is needed—results are returned in the initial response.

## 参数参考

### 查询基准测试报告 (Describe Benchmark Task Report)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| ClusterId | string | 是 | The ID of the region where the stress testing task is performed. |
| TaskName | string | 是 | The name of the stress testing task. For more information about how to query the name of a stress testing task, see ListBenchmarkTask. |
| ReportType | string | 否 | The report type of the stress testing task. Valid values: RAW and Report. |

## 代码示例

### Query Benchmark Report - Bash - All Regions

```bash
GET /api/v2/benchmark-tasks/{ClusterId}/{TaskName}/report HTTP/1.1
```

### Retrieve Full Benchmark Report - Python - cn-hangzhou

```python
import requests
import os

cluster_id = "cn-hangzhou"
task_name = "my-stress-test-001"
report_type = "Report"

url = f"https://api.aliyun.com/api/eas/2021-07-01/DescribeBenchmarkTaskReport"
params = {
    "ClusterId": cluster_id,
    "TaskName": task_name,
    "ReportType": report_type
}
headers = {
    "Authorization": f"Bearer {os.getenv('ALIBABA_CLOUD_ACCESS_KEY_ID')}"
}

response = requests.get(url, headers=headers, params=params)
print(response.json())
```

### Fetch Raw Benchmark Data - curl - International

```bash
curl -X GET \
  "https://api.alibabacloud.com/api/eas/2021-07-01/DescribeBenchmarkTaskReport?ClusterId=ap-southeast-1&TaskName=benchmark-resnet50&ReportType=RAW" \
  -H "Authorization: Bearer $ALIBABA_CLOUD_ACCESS_KEY_ID"
```

### Get Benchmark Report Metadata - Java - cn-shanghai

```java
import java.io.IOException;
import java.net.URI;
import java.net.http.HttpClient;
import java.net.http.HttpRequest;
import java.net.http.HttpResponse;

public class BenchmarkReportClient {
    public static void main(String[] args) throws IOException, InterruptedException {
        String clusterId = "cn-shanghai";
        String taskName = "eas-benchmark-task-2024";
        String reportType = "Report";
        String apiKey = System.getenv("ALIBABA_CLOUD_ACCESS_KEY_ID");

        String url = String.format(
            "https://api.aliyun.com/api/eas/2021-07-01/DescribeBenchmarkTaskReport?ClusterId=%s&TaskName=%s&ReportType=%s",
            clusterId, taskName, reportType
        );

        HttpRequest request = HttpRequest.newBuilder()
            .uri(URI.create(url))
            .header("Authorization", "Bearer " + apiKey)
            .GET()
            .build();

        HttpClient client = HttpClient.newHttpClient();
        HttpResponse<String> response = client.send(request, HttpResponse.BodyHandlers.ofString());
        System.out.println(response.body());
    }
}
```

## 常见问题

Q: What regions are supported for benchmark tasks?
A: Benchmark tasks can be run in any region where PAI-EAS is available, such as cn-hangzhou, cn-shanghai, cn-beijing, and ap-southeast-1. The `ClusterId` parameter must match the region ID of the deployed EAS service.

Q: How do I obtain the TaskName for a completed benchmark?
A: Use the `ListBenchmarkTask` API to retrieve a list of all benchmark tasks in a cluster, which includes their names and statuses.

Q: What is the difference between ReportType=RAW and ReportType=Report?
A: `Report` returns a structured summary with key performance indicators (e.g., QPS, latency percentiles), while `RAW` provides access to the full raw telemetry data collected during the stress test, typically in downloadable format.

Q: Do I need special permissions to call DescribeBenchmarkTaskReport?
A: Yes, your Alibaba Cloud RAM user must have the `pai:DescribeBenchmarkTaskReport` permission or a broader policy like `AliyunPAIFullAccess`.

Q: Is the API rate-limited?
A: Yes, like all Alibaba Cloud APIs, it is subject to default rate limits. For high-frequency polling, consider caching results or using asynchronous notification mechanisms if available.