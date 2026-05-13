---
name: opensearch-vector
description: |
  This skill covers vector similarity search and geospatial query capabilities in Alibaba Cloud OpenSearch, including listing vector query results, checking if a point lies within a polygon, querying locations inside user-defined polygons, calculating spherical distances between coordinates, and retrieving geographic data via OpsGeoPoint. It supports embedding-based semantic search, ANN (approximate nearest neighbor) retrieval, and location-aware filtering/sorting for applications like delivery radius checks and local search.
  Trigger: ANN, API, SDK, approximate nearest neighbor, code, coordinates, distance, embedding search, geo point, geospatial, in_polygon, location, polygon, programming, semantic search, similarity search, spatial data, vector retrieval, vector search, 代码, 地理, 多边形, 接口, 编程, 调用, 距离
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [配置地理空间搜索](../../intent/opensearch-configure-search/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# OpenSearch 向量与地理空间搜索 (Vector and Geospatial Search)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 列出向量查询结果 (List Vector Query Result) | 同步 | Retrieves the results of a vector query test in Vector Search Edition. |
| 检查点是否在多边形内 (Check Point in Polygon) | 同步 | Determines if a geographic point is within a specified polygon area, commonly used for delivery radius validation. |
| 检查查询多边形内的位置 (Check Geolocation in Query Polygon) | 同步 | Checks whether document locations fall within dynamically provided polygon regions in the query. |
| 计算距离 (Calculate Distance) | 同步 | Computes spherical distance between two geographic points for location-based sorting and filtering. |
| 获取地理坐标 (Retrieve Geo Coordinates) | 同步 | Accesses longitude and latitude from GEO_POINT fields using the OpsGeoPoint class in Cava plugins. |

## API 调用模式

### 认证方式
The primary authentication method for OpenSearch APIs is **Bearer Token** via the `Authorization` header.

- Use the header: `Authorization: Bearer <your_access_token>`
- Store your token in the environment variable: `OPENSEARCH_ACCESS_TOKEN`
- Some management APIs (e.g., vector query endpoints) require this token; geospatial functions used in search queries (e.g., `in_polygon`, `distance`) are embedded in query strings and do not require explicit auth in the request body.

### 服务端点 (Endpoint)
OpenSearch APIs use region-specific endpoints:

- Base URL pattern: `https://opensearch.{region}.aliyuncs.com`
- Common regions: `cn-hangzhou`, `cn-shanghai`, `cn-beijing`

For vector query operations, the endpoint is:
```http
POST /openapi/ha3/instances/{instanceId}/vector-query
```

Geospatial functions (`in_polygon`, `in_query_polygon`, `distance`) are **not standalone REST APIs**—they are used as expressions within OpenSearch query strings (e.g., in `filter` or `sort` clauses).

### 同步调用模式
All supported functions in this domain use **synchronous** execution:

- **Vector Query**: Send a POST request to `/openapi/ha3/.../vector-query` with instance ID and query body. The response contains ranked results immediately.
- **Geospatial Functions**: Embed function calls directly in the search query string (e.g., `filter=in_polygon(coordinates,120.3,39.2)>0`). The OpenSearch engine evaluates these during query processing and returns results in the same HTTP response.
- No polling or async handling is required—results are returned in the initial response.

## 参数参考

### 列出向量查询结果 (List Vector Query Result)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| instanceId | string | 是 | The instance ID. |
| queryType | string | 否 | The query type. Valid values: vector, primary_key, and vector_text. |
| vectorQueryType | string | 否 | The vector query type. Valid values: vector, image, and text. |
| body | object | 否 | The request body containing vector data and search parameters. |

### 检查点是否在多边形内 (Check Point in Polygon)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| polygon_field | string | 是 | The name of the field that indicates the delivery radius of merchants. The field must be of the DOUBLE_ARRAY type. |
| user_x_coordinate | double | 是 | The x-coordinate (longitude) of a user. |
| user_y_coordinate | double | 是 | The y-coordinate (latitude) of a user. |
| has_multi_polygons | boolean | 否 | Indicates whether the polygon_field contains multiple independent polygons. Default: false. |

### 检查查询多边形内的位置 (Check Geolocation in Query Polygon)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| polygon_key | string | 是 | The key defined in the kvpairs clause storing polygon vertex coordinates. |
| doc_point | string | 是 | The name of the GEO_POINT field in the document to evaluate. |

### 计算距离 (Calculate Distance)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| longitude_a | string | 是 | Longitude of Point A (can be a field name or literal value). |
| latitude_a | string | 是 | Latitude of Point A (can be a field name or literal value). |
| longtitude_b | string | 是 | Longitude of Point B (can be a field name or value from kvpairs). |
| latitude_b | string | 是 | Latitude of Point B (can be a field name or value from kvpairs). |
| outputname | string | 否 | Optional name to expose the computed distance in results. |

### 获取地理坐标 (Retrieve Geo Coordinates)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| longitude | double | 是 | The longitude of the point. |
| latitude | double | 是 | The latitude of the point. |

## 代码示例

### 列出向量查询结果 - HTTP - all

```http
POST /openapi/ha3/instances/{instanceId}/vector-query HTTP/1.1
Host: opensearch.cn-hangzhou.aliyuncs.com
Authorization: Bearer YOUR_ACCESS_TOKEN
Content-Type: application/json

{
  "queryType": "vector",
  "vectorQueryType": "text",
  "body": {
    "vector": [0.1, 0.2, 0.3, ...],
    "topk": 10
  }
}
```

### 检查点是否在多边形内 - SQL - all

```sql
query=default:'Foods'&&filter=in_polygon(coordinates, 120.307234, 39.294245)>0
```

### 检查查询多边形内的位置 - SQL - all

```sql
query=default: 'Grandma's House'&&filter=in_query_polygon("polygons", point)>0&&kvpairs=polygons:xA\,yA\,xB\,Yb\,xC\,Yc;xD\,yD\,xE\,yE\,xF\,yF\,xG\,yG
```

### 计算距离用于排序 - SQL - all

```sql
query=default:'KFC'&&
filter=distance(lon,lat,"120.34256","30.56982")<10&&
sort=+distance(lon,lat,"120.34256","30.56982")
```

### 使用 kvpairs 传递用户坐标并计算距离 - SQL - all

```sql
kvpairs=longtitude_in_query:120.34256, latitude_in_query:30.56982
distance(longitude_in_doc, latitude_in_doc, longtitude_in_query, latitude_in_query, distance_value)
```

### 获取地理坐标 - Java - all

```java
package users.scorer;
import com.aliyun.opensearch.cava.framework.OpsScoreParams;
import com.aliyun.opensearch.cava.framework.OpsScorerInitParams;
import com.aliyun.opensearch.cava.framework.OpsRequest;
import com.aliyun.opensearch.cava.framework.OpsDoc;
import com.aliyun.opensearch.cava.framework.OpsGeoPoint;
class BasicSimilarityScorer {
    boolean init(OpsScorerInitParams params) {
        return params.getDoc().requireAttribute("location");
    }
    double score(OpsScoreParams params) {
        OpsDoc doc = params.getDoc();
        OpsGeoPoint geopointValue = doc.docFieldGeoPoint("location");
        if (geopointValue == null) {
            doc.trace("geopoint is null");
        } else {
            doc.trace("geopoint longitude: ", geopointValue.getLongitude());
            doc.trace("geopoint latitude: ", geopointValue.getLatitude());
        }
        return 0.0;
    }
}
```

## 常见问题

Q: Do I need to enable any special feature to use vector search in OpenSearch?
A: Yes, you must use the **Vector Search Edition** of OpenSearch and configure vector fields with appropriate indexing settings (e.g., HNSW) during schema design.

Q: Can I combine vector search with geospatial filters in one query?
A: Yes. You can include both vector similarity ranking and geospatial filters (e.g., `in_polygon` or `distance`) in the same query by using the vector query API and adding filter clauses.

Q: What coordinate system does OpenSearch use for geospatial functions?
A: OpenSearch uses the **WGS84** coordinate system (EPSG:4326), where longitude is the x-coordinate and latitude is the y-coordinate, in decimal degrees.

Q: Why is my `in_polygon` filter returning no results?
A: Ensure the `polygon_field` is of type `DOUBLE_ARRAY` and stores coordinates in the correct order (x1,y1,x2,y2,...,xn,yn,x1,y1 to close the polygon). Also verify that the point coordinates are within valid ranges (longitude: -180 to 180, latitude: -90 to 90).

Q: How do I pass dynamic polygon data from my application into a search query?
A: Use the `kvpairs` clause in your query string to inject polygon coordinates as a key-value pair, then reference that key in `in_query_polygon()`. Escape commas in the coordinate list with backslashes (`\,`).