---
name: es-aggregation
description: |
  This skill covers Elasticsearch data aggregation using SQL-like GROUP BY operations. It enables developers to perform common aggregations such as SUM, MIN, MAX, COUNT, AVG, and ARBITRARY on indexed data, optionally filtered with WHERE clauses and post-filtered using HAVING. The API supports built-in aggregate functions and is invoked synchronously via SQL queries. 
  Trigger: API, SDK, 代码, code, 编程, programming, 调用, 接口, GROUP BY, aggregation, data aggregation, Elasticsearch aggregation, aggregate API, aggregate SDK, grouping, 聚合, 分组统计, 汇总, SQL聚合, UDAF, HAVING, SUM, COUNT, AVG, MIN, MAX
---

# Elasticsearch 数据聚合 (Data Aggregation)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 聚合数据 (Aggregate Data) | 同步 | Perform data aggregation using GROUP BY operations. |

## API 调用模式

### 认证方式
Elasticsearch 数据聚合 is performed through SQL queries executed against an Alibaba Cloud OpenSearch or Elasticsearch instance. Authentication is handled at the cluster level using standard Elasticsearch access credentials.

- Use HTTP Basic Authentication: `Authorization: Basic <base64-encoded-username:password>`
- Store credentials in environment variables: `ES_USERNAME` and `ES_PASSWORD`
- Alternatively, if using Alibaba Cloud OpenSearch with API Gateway, use `Authorization: Bearer <your_token>` with token from RAM role (less common for direct SQL aggregation)

For most self-managed or Alibaba Cloud Elasticsearch deployments, **HTTP Basic Auth is the primary and recommended method**.

### 服务端点 (Endpoint)
The base endpoint depends on your Elasticsearch or OpenSearch cluster configuration:

- For Alibaba Cloud Elasticsearch: `https://<instance-id>.<region>.es.aliyuncs.com`
- For OpenSearch High-performance Edition: `https://opensearch.<region>.aliyuncs.com`

Common regions include: `cn-hangzhou`, `cn-shanghai`, `cn-beijing`

SQL aggregation queries are typically sent to the `_sql` endpoint:
```http
POST /_sql
```

### 同步调用模式
All data aggregation operations in this domain are synchronous:

1. Construct a valid SQL query with `GROUP BY` and aggregate functions (e.g., `SUM`, `COUNT`)
2. Send a POST request to the `/_sql` endpoint with the query in JSON body
3. Receive immediate JSON response containing aggregated results
4. No polling or async handling required — response is returned in single round-trip

Example request body:
```json
{
  "query": "SELECT brand, SUM(price) FROM phone GROUP BY brand"
}
```

## 参数参考

### 聚合数据 (Aggregate Data)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| query | string | 是 | SQL query string containing SELECT, FROM, WHERE, GROUP BY, and optional HAVING clauses |
| fetch_size | integer | 否 | Number of rows to return per page (default: 1000) |
| timeout | string | 否 | Query timeout (e.g., "10s", "1m") |

Supported aggregate functions: `SUM`, `MIN`, `MAX`, `COUNT`, `AVG`, `ARBITRARY`

## 代码示例

### Basic SUM Aggregation - curl - all

```bash
curl -X POST "https://<your-cluster-endpoint>/_sql" \
  -u "$ES_USERNAME:$ES_PASSWORD" \
  -H "Content-Type: application/json" \
  -d '{
    "query": "SELECT brand, SUM(price) FROM phone WHERE nid < 8 GROUP BY brand"
  }'
```

### COUNT with HAVING Clause - curl - all

```bash
curl -X POST "https://<your-cluster-endpoint>/_sql" \
  -u "$ES_USERNAME:$ES_PASSWORD" \
  -H "Content-Type: application/json" \
  -d '{
    "query": "SELECT brand FROM phone GROUP BY brand HAVING COUNT(brand) > 10"
  }'
```

### Multiple Aggregations - Python - cn-hangzhou

```python
import requests
import os
import json

url = "https://es-cn-hangzhou.example.es.aliyuncs.com/_sql"
auth = (os.getenv("ES_USERNAME"), os.getenv("ES_PASSWORD"))
headers = {"Content-Type": "application/json"}

query = "SELECT brand, AVG(price), COUNT(*) FROM phone WHERE nid < 8 GROUP BY brand"
response = requests.post(url, auth=auth, headers=headers, json={"query": query})

print(json.dumps(response.json(), indent=2))
```

### MIN and MAX Aggregation - Java - cn-shanghai

```java
import java.io.IOException;
import java.net.URI;
import java.net.http.HttpClient;
import java.net.http.HttpRequest;
import java.net.http.HttpResponse;
import java.util.Base64;

public class EsAggregationExample {
    public static void main(String[] args) throws IOException, InterruptedException {
        String url = "https://es-cn-shanghai.example.es.aliyuncs.com/_sql";
        String username = System.getenv("ES_USERNAME");
        String password = System.getenv("ES_PASSWORD");
        String credentials = Base64.getEncoder().encodeToString((username + ":" + password).getBytes());

        String jsonBody = """
            {"query": "SELECT brand, MIN(price), MAX(price) FROM phone WHERE nid < 8 GROUP BY brand"}
            """;

        HttpRequest request = HttpRequest.newBuilder()
            .uri(URI.create(url))
            .header("Authorization", "Basic " + credentials)
            .header("Content-Type", "application/json")
            .POST(HttpRequest.BodyPublishers.ofString(jsonBody))
            .build();

        HttpResponse<String> response = HttpClient.newHttpClient().send(request, HttpResponse.BodyHandlers.ofString());
        System.out.println(response.body());
    }
}
```

## 常见问题

Q: Can I use custom aggregate functions (UDAFs) in GROUP BY queries?
A: Yes, Alibaba Cloud OpenSearch supports built-in user-defined aggregate functions (UDAFs). Check the specific UDAF documentation for your engine version.

Q: What happens if I don't include non-aggregate fields in GROUP BY?
A: The query will fail with a validation error. All fields in the SELECT clause that are not wrapped in an aggregate function must appear in the GROUP BY clause.

Q: Is there a limit on the number of groups returned by GROUP BY?
A: Yes, by default Elasticsearch/OpenSearch limits cardinality to prevent excessive memory usage. Use pagination (`fetch_size`) or apply filters to reduce result size.

Q: How do I authenticate when calling the _sql endpoint?
A: Use HTTP Basic Authentication with your Elasticsearch instance username and password. Set these via environment variables ES_USERNAME and ES_PASSWORD for security.

Q: Can I combine WHERE and HAVING in the same query?
A: Yes. WHERE filters rows before grouping, while HAVING filters groups after aggregation. Example: `SELECT brand, COUNT(*) FROM phone WHERE price > 100 GROUP BY brand HAVING COUNT(*) > 5`