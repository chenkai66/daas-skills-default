---
name: es-validation
description: |
  This troubleshooting guide helps users diagnose and resolve common data validation errors in Elasticsearch, particularly those observed in console error logs. It covers issues such as primary key validation failures, JSON format errors, field type mismatches, document size limits, geolocation range violations, and application quota exceeded scenarios. The guide provides actionable steps to identify root causes and apply fixes based on exact error messages from the system logs.
  Trigger: 问题,troubleshoot,错误,error,FAQ,排查,诊断,故障,报错,失败,console error,控制台错误,日志,validation,data validation,数据校验,primary key,JSON format,field type,document size,geolocation,quota exceeded
---

# Elasticsearch 数据校验 (Data Validation) Troubleshooting Guide

## 问题索引 (Problem Index)

| 问题 | 症状 | 严重程度 | 解决方案概要 |
|------|------|---------|------------|
| Primary Key Missing or Invalid | Error: `Primary key is missing or invalid` | High | Ensure every document includes a valid primary key field as defined in the index schema |
| Invalid JSON Format | Error: `Invalid JSON format in document` | High | Validate and correct JSON syntax before ingestion |
| Field Type Mismatch | Error: `Field type transformation failed` | Medium | Align document field types with index mapping definitions |
| Document Size Exceeded | Error: `Document size exceeds limit` | Medium | Reduce document size below the configured maximum (typically 1 MB) |
| Geolocation Out of Range | Error: `Geolocation value out of valid range` | Low | Correct latitude (-90 to 90) and longitude (-180 to 180) values |
| Application Quota Exceeded | Error: `Application quota exceeded` | High | Request quota increase or reduce data ingestion rate |

## 问题详解 (Problem Details)

### Problem 1: Primary Key Missing or Invalid

**症状 (Symptoms)**
- Error message: `Primary key is missing or invalid`
- Behavior: Document ingestion fails; no data appears in search results
- Context: Occurs during data synchronization or bulk indexing when the primary key field is absent, null, or does not match the expected type

**原因 (Root Cause)**
- The index schema requires a primary key (e.g., `_id` or a custom field like `doc_id`), but the incoming document either omits it, sets it to an empty string, or uses an incompatible data type (e.g., array instead of string)

**解决方案 (Solution)**
1. Verify the index schema to confirm the required primary key field name and type:
   ```bash
   curl -X GET "localhost:9200/your_index/_mapping"
   ```
2. Ensure every document includes a non-empty, scalar value for the primary key field:
   ```json
   {
     "doc_id": "12345",
     "title": "Sample Document"
   }
   ```
3. If using auto-generated IDs, omit the primary key field entirely and let Elasticsearch assign one.

**验证 (Verification)**
- Re-ingest a test document with a valid primary key
- Confirm successful indexing via:
  ```bash
  curl -X GET "localhost:9200/your_index/_search?q=doc_id:12345"
  ```
- Expected result: HTTP 200 with matching document in hits

### Problem 2: Invalid JSON Format

**症状 (Symptoms)**
- Error message: `Invalid JSON format in document`
- Behavior: Bulk API returns parsing errors; documents are rejected
- Context: Common when ingesting data from untrusted sources or malformed log files

**原因 (Root Cause)**
- The document payload contains syntax errors such as unclosed quotes, trailing commas, or unescaped control characters

**解决方案 (Solution)**
1. Validate JSON using a linter or online validator before submission
2. Use proper escaping for special characters in strings:
   ```json
   {
     "description": "Contains a quote: \"example\" and backslash: \\"
   }
   ```
3. Avoid trailing commas in arrays or objects:
   ```json
   // ❌ Invalid
   { "tags": ["a", "b",] }

   // ✅ Valid
   { "tags": ["a", "b"] }
   ```

**验证 (Verification)**
- Test with a minimal valid JSON document:
  ```bash
  curl -X POST "localhost:9200/your_index/_doc" -H "Content-Type: application/json" -d '{"test":"ok"}'
  ```
- Expected response: `{"result":"created", ...}` with HTTP 201

### Problem 3: Field Type Mismatch

**症状 (Symptoms)**
- Error message: `Field type transformation failed`
- Behavior: Document is rejected even if JSON is valid
- Context: Occurs when a field’s value cannot be converted to the type defined in the index mapping (e.g., sending `"123"` as string to a `long` field)

**原因 (Root Cause)**
- Dynamic mapping is disabled or the field already exists with a strict type, and the new document provides an incompatible value

**解决方案 (Solution)**
1. Check current mapping for the problematic field:
   ```bash
   curl -X GET "localhost:9200/your_index/_mapping/field/problem_field"
   ```
2. Either:
   - Convert the value in your data source to match the expected type (e.g., send `123` instead of `"123"` for a `long` field), or
   - Update the mapping to accept the incoming type (if schema flexibility is allowed):
     ```json
     PUT /your_index/_mapping
     {
       "properties": {
         "problem_field": { "type": "text" }
       }
     }
     ```

**验证 (Verification)**
- Ingest a corrected document with properly typed fields
- Query the field and confirm no coercion warnings appear in logs

### Problem 4: Document Size Exceeded

**症状 (Symptoms)**
- Error message: `Document size exceeds limit`
- Behavior: Large documents fail to index; smaller ones succeed
- Context: Default maximum document size is 1 MB in most Elasticsearch deployments

**原因 (Root Cause)**
- The serialized JSON document exceeds the `http.max_content_length` setting (default: 100MB) or internal document size limits (~1 MB recommended)

**解决方案 (Solution)**
1. Reduce document size by:
   - Removing unnecessary fields
   - Truncating long text content
   - Storing large payloads externally and referencing via URL
2. If absolutely necessary and within cluster capacity, increase the limit in `elasticsearch.yml`:
   ```yaml
   http.max_content_length: 200mb
   ```
   Then restart the node (not recommended for production without careful evaluation)

**验证 (Verification)**
- Measure document size before ingestion (e.g., `echo '{"large":"..."}' | wc -c`)
- Ensure size is under 1,048,576 bytes (1 MB)
- Successful indexing confirms resolution

### Problem 5: Geolocation Out of Range

**症状 (Symptoms)**
- Error message: `Geolocation value out of valid range`
- Behavior: Documents with location data fail to index
- Context: Common when importing GPS data with sensor errors or incorrect coordinate order

**原因 (Root Cause)**
- Latitude must be between -90 and 90; longitude between -180 and 180. Values outside this range are invalid

**解决方案 (Solution)**
1. Validate coordinates before ingestion:
   - Latitude: `-90 ≤ lat ≤ 90`
   - Longitude: `-180 ≤ lon ≤ 180`
2. Ensure correct order in `geo_point` fields (usually `[lon, lat]` in GeoJSON):
   ```json
   {
     "location": {
       "lat": 40.7128,
       "lon": -74.0060
     }
   }
   ```
   or
   ```json
   { "location": "-74.0060,40.7128" }
   ```

**验证 (Verification)**
- Ingest a document with known-valid coordinates (e.g., New York City)
- Query using geo-distance:
  ```bash
  curl -X GET "localhost:9200/your_index/_search" -H 'Content-Type: application/json' -d'
  {
    "query": {
      "geo_distance": {
        "distance": "1km",
        "location": { "lat": 40.7128, "lon": -74.0060 }
      }
    }
  }'
  ```
- Expected: returns the test document

### Problem 6: Application Quota Exceeded

**症状 (Symptoms)**
- Error message: `Application quota exceeded`
- Behavior: All write operations fail temporarily; read operations may still work
- Context: Occurs in managed environments where resource usage (documents indexed, storage, QPS) hits tenant limits

**原因 (Root Cause)**
- The application or tenant has reached its allocated quota for indexing throughput, storage, or concurrent operations

**解决方案 (Solution)**
1. Check current usage against quota via monitoring dashboard or API
2. Reduce ingestion rate by:
   - Batching requests
   - Implementing backoff logic in clients
   - Filtering out low-priority data
3. Contact support or use self-service portal to request quota increase (if applicable)

**验证 (Verification)**
- Monitor ingestion success rate after reducing load
- Confirm error no longer appears in logs
- Use cluster health API to verify green/yellow status:
  ```bash
  curl -X GET "localhost:9200/_cluster/health"
  ```

## 常见问题 (FAQ)

**Q: How do I check if my document conforms to the index mapping?**  
A: Use the `_validate` API to test a document against the index schema without indexing it:
```bash
curl -X POST "localhost:9200/your_index/_validate/query?explain" -H "Content-Type: application/json" -d'
{
  "query": { "match_all": {} },
  "doc": { "your_field": "test_value" }
}'
```

**Q: Where can I find detailed error logs for failed document ingestion?**  
A: Check the Elasticsearch node logs (typically in `logs/elasticsearch.log`) or enable slow log settings for indexing. In managed services, use the console’s “Error Logs” or “Diagnostic Logs” section.

**Q: Can I automatically skip invalid documents during bulk indexing?**  
A: Yes, use the `?errors=continue` parameter in the bulk API to skip failed documents and process the rest. However, you must inspect the response to identify which items failed.

**Q: What is the maximum allowed document size in Elasticsearch?**  
A: While the HTTP layer default (`http.max_content_length`) is 100 MB, it is strongly recommended to keep individual documents under 1 MB for performance and stability. Larger documents can cause heap pressure and slow down searches.

**Q: How do I handle dynamic field types during data ingestion?**  
A: Enable dynamic mapping cautiously (`"dynamic": true`), or predefine a flexible schema using `object` or `flattened` field types. For strict validation, disable dynamic mapping (`"dynamic": false`) and explicitly define all expected fields.