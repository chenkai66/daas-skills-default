---
name: es-error-handling
description: |
  This troubleshooting guide helps users diagnose and resolve common Elasticsearch API errors by providing detailed explanations of error codes, root causes, and step-by-step solutions. It covers internal system errors, authentication failures, quota limits, JSON parsing issues, field configuration problems, and request throttling. Use this guide when encountering error messages during indexing, querying, or administrative operations.
  Trigger: 问题,troubleshoot,错误,error,FAQ,排查,诊断,故障,报错,失败,error code,resolve errors,diagnose issues,Elasticsearch errors,API errors,error handling,troubleshooting,debug,fix errors,错误码,异常处理,服务报错,请求失败,配额超限
---

# Elasticsearch 错误处理 (Error Handling) Troubleshooting Guide

## 问题索引 (Problem Index)

| 问题 | 症状 | 严重程度 | 解决方案概要 |
|------|------|---------|------------|
| Internal System Error (Code 1000/7500) | Error message: `Internal system error` | High | Retry; if persistent, submit a support ticket |
| Invalid Sort Field in Text Features (Code 2112) | Error message: `In a sort expression, the 'field' in text features... must be a source field` | Medium | Ensure the field is included in the query's index source fields |
| API Push Frequency Limit Exceeded (Code 3007) | Error message: `The API push system has a frequency limit` | Medium | Reduce request rate and retry |
| Malformed JSON Input (Code 4003) | Error message: `Parsing fails if a JSON field contains double quotation marks...` | Medium | Escape quotes and remove non-printable characters |
| Authentication or Region Misconfiguration (Code 5001) | Error message: `The user is not found` | High | Verify AccessKey and regional domain name |
| LCU Quota Exceeded (Code 6015) | Error message: `The request was dropped because the computing resources (LCU) exceeded the purchased quota` | High | Scale out application specification in console |

## 问题详解 (Problem Details)

### Problem 1: Internal System Error (Error Codes 1000 and 7500)

**症状 (Symptoms)**
- Error message: `Internal system error. Retry the operation. If the error persists, submit a ticket.`
- Error message: `Internal system error. If you receive this error, submit a ticket.`
- Behavior: API requests fail unexpectedly with no clear client-side cause
- Context: Occurs during any API operation (indexing, search, configuration update)

**原因 (Root Cause)**
- These are server-side transient or persistent failures not caused by user input
- Code 1000 typically indicates a recoverable backend glitch; Code 7500 suggests a deeper infrastructure issue requiring engineering intervention

**解决方案 (Solution)**
1. Wait 10–30 seconds and retry the exact same request
2. If the error repeats more than 3 times, collect:
   - Full request payload
   - Timestamp (UTC)
   - Request ID (if available in response headers)
3. Submit a support ticket with the collected information

**验证 (Verification)**
- Successful API response (e.g., HTTP 200 with expected data)
- Absence of error code in subsequent identical requests

### Problem 2: Invalid Sort Field in Text Features (Error Code 2112)

**症状 (Symptoms)**
- Error message: `In a sort expression, the 'field' in text features such as 'text_relevance(field)' and 'fieldterm_proximity(field)' must be a source field included in the query's index.`
- Behavior: Search request returns error when using text-based ranking functions
- Context: Occurs when defining custom sort expressions in search queries

**原因 (Root Cause)**
- The specified field in `text_relevance()` or `fieldterm_proximity()` is not declared as a source field in the index schema
- Elasticsearch requires these fields to be stored and retrievable for relevance computation

**解决方案 (Solution)**
1. Check your index schema to confirm which fields are source fields:
   ```bash
   GET /your_index_name/_mapping
   ```
2. Ensure the field used in the sort expression appears under `"_source": { "includes": [...] }` or is not excluded
3. If missing, update the index mapping to include the field as a source field, or modify your query to use an existing source field

**验证 (Verification)**
- Re-run the search query — it should return results without error
- Confirm the field appears in `_source` of sample documents:
  ```json
  {
    "_source": {
      "your_field": "value"
    }
  }
  ```

### Problem 3: API Push Frequency Limit Exceeded (Error Code 3007)

**症状 (Symptoms)**
- Error message: `The API push system has a frequency limit. Control the frequency and retry the operation.`
- Behavior: Document indexing or bulk upload requests are rejected intermittently
- Context: Occurs during high-volume data ingestion

**原因 (Root Cause)**
- The Elasticsearch service enforces rate limits on write operations to protect cluster stability
- Exceeding the allowed requests per second (RPS) triggers this throttling mechanism

**解决方案 (Solution)**
1. Implement exponential backoff in your client:
   ```python
   import time
   import random

   def push_with_backoff(data, max_retries=5):
       for i in range(max_retries):
           response = send_to_elasticsearch(data)
           if response.status_code == 200:
               return response
           elif response.json().get('code') == '3007':
               wait = (2 ** i) + random.uniform(0, 1)
               time.sleep(wait)
           else:
               break
       raise Exception("Failed after retries")
   ```
2. Batch documents into larger requests to reduce total RPS
3. Monitor your usage against service quotas in the console

**验证 (Verification)**
- All documents are successfully indexed without 3007 errors
- Client logs show reduced retry attempts over time

### Problem 4: Malformed JSON Input (Error Code 4003)

**症状 (Symptoms)**
- Error message: `Parsing fails if a JSON field contains double quotation marks or non-printable characters. Escape or filter these characters and then retry the operation.`
- Behavior: Indexing or update requests fail with parsing errors
- Context: Occurs when ingesting user-generated content or uncleaned data

**原因 (Root Cause)**
- JSON payload contains unescaped double quotes (`"`) or control characters (e.g., `\x00`, `\n` outside strings)
- Elasticsearch’s JSON parser rejects invalid syntax per RFC standards

**解决方案 (Solution)**
1. Preprocess input data to escape quotes and remove non-printable characters:
   ```python
   import json
   import re

   def clean_json_string(s):
       # Remove non-printable characters except whitespace
       s = re.sub(r'[\x00-\x08\x0B\x0C\x0E-\x1F\x7F]', '', s)
       # Ensure proper JSON escaping
       return json.dumps(s)[1:-1]  # dumps adds quotes, so strip them
   ```
2. Validate JSON before sending:
   ```bash
   echo '{"field": "value with \"quote\""}' | python -m json.tool
   ```
3. Use structured logging to capture raw payloads for debugging

**验证 (Verification)**
- Requests succeed with HTTP 200/201 responses
- Indexed documents contain correctly escaped content

### Problem 5: Authentication or Region Misconfiguration (Error Code 5001)

**症状 (Symptoms)**
- Error message: `The user is not found. This is usually because the AccessKey information is incorrect or the wrong regional domain name is used.`
- Behavior: All API requests return 403 or 401-like errors
- Context: First-time setup or cross-region deployment

**原因 (Root Cause)**
- Incorrect AccessKey ID or secret provided in request signature
- Using a domain endpoint that doesn’t match the region where the instance is deployed

**解决方案 (Solution)**
1. Verify your AccessKey in the credentials management console
2. Confirm the correct regional endpoint format (e.g., `opensearch.<region>.aliyuncs.com`)
3. Regenerate signatures using the correct key and region:
   ```bash
   # Example using curl with proper signing (pseudo-code)
   export ACCESS_KEY_ID="your_id"
   export ACCESS_KEY_SECRET="your_secret"
   export REGION="cn-hangzhou"
   # Use official SDK or signing library to construct request
   ```

**验证 (Verification)**
- Simple health check succeeds:
  ```bash
  curl -H "Authorization: OSS ${ACCESS_KEY_ID}:${signature}" \
       https://opensearch.${REGION}.aliyuncs.com/v3/openapi/apps
  ```
- Returns list of applications instead of error 5001

### Problem 6: LCU Quota Exceeded (Error Code 6015)

**症状 (Symptoms)**
- Error message: `The request was dropped because the computing resources (LCU) exceeded the purchased quota.`
- Behavior: Search or indexing requests fail during peak load
- Context: Occurs after traffic spikes or when scaling down resources

**原因 (Root Cause)**
- Logical Compute Unit (LCU) consumption has surpassed the provisioned capacity
- Each query/index operation consumes LCUs based on complexity and data volume

**解决方案 (Solution)**
1. Log in to the Elasticsearch console
2. Navigate to your application → **Specifications** → **Scale Out**
3. Increase the LCU capacity according to projected workload
4. Alternatively, optimize queries to reduce LCU consumption:
   - Limit result size (`size` parameter)
   - Avoid expensive aggregations
   - Use filters instead of queries where possible

**验证 (Verification)**
- Requests succeed during previously failing periods
- Console monitoring shows LCU usage below quota threshold

## 常见问题 (FAQ)

**Q: How do I check if my Elasticsearch service is healthy?**
A: Perform a basic health check by calling the root endpoint or `_cluster/health`. A successful response with `"status":"green"` or `"yellow"` indicates operational status. Use `GET /_cat/health?v` for detailed node and shard info.

**Q: What permissions are required to perform indexing operations?**
A: Your AccessKey must be associated with an account that has write permissions on the target application. Ensure the RAM policy includes actions like `opensearch:PushDocument` and the resource ARN matches your instance.

**Q: How can I enable debug logging for failed requests?**
A: Most Elasticsearch clients support debug mode. For example, in the Python client: `es = Elasticsearch(..., sniff_on_start=True, sniff_on_connection_fail=True, logger=logging.getLogger('elasticsearch'))`. Also, capture full request/response bodies for error analysis.

**Q: What are the most common causes of timeout errors in Elasticsearch?**
A: Timeouts usually stem from: (1) complex queries on large datasets exceeding default timeout (default 10s), (2) insufficient LCU capacity causing queuing, or (3) network latency. Increase `timeout` parameter in requests and monitor LCU usage.

**Q: How do I roll back a failed schema change?**
A: Elasticsearch mappings are generally additive-only. If a field type was incorrectly set, you must reindex data into a new index with the correct mapping. Use the `_reindex` API to migrate data safely. Always test schema changes in a staging environment first.