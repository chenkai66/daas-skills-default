---
name: es-geospatial
description: |
  This skill covers Elasticsearch-based geospatial search capabilities in Alibaba Cloud OpenSearch, including calculating spherical distances between geographic points and extracting coordinates from GEO_POINT fields. It provides guidance on using the Cava SDK for custom scoring logic involving geographic data.
  Trigger: API, SDK, 代码, code, 编程, programming, 调用, 接口, distance, geo point, geospatial, 距离计算, 地理坐标, spherical distance, geographic coordinates, GEO_POINT, longitude, latitude, OpsGeoPoint, Distance function, custom scorer, Cava, OpenSearch
---

# Elasticsearch 地理空间搜索 (Geospatial Search)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 计算球面距离 (Calculate Spherical Distance) | 同步 | Calculates the spherical distance between two geographic points, one from a document field and another from a query request parameter. |
| 获取地理坐标 (Get Geopoint Coordinates) | 同步 | Extracts longitude and latitude values from an OpsGeoPoint object representing a GEO_POINT field in a document. |

## API 调用模式

### 认证方式
Authentication is handled implicitly through the OpenSearch Cava plugin execution environment. No explicit API key or token is required in user code when running within the OpenSearch scoring context. Credentials for accessing the OpenSearch instance itself are managed at the cluster level and not exposed in the Cava plugin code.

### 服务端点 (Endpoint)
These geospatial functions are used within **Cava plugins** deployed to an Alibaba Cloud OpenSearch cluster. There is no direct HTTP endpoint for these functions—they are invoked during query-time scoring inside the OpenSearch engine. The base OpenSearch service endpoints follow the pattern:
- `https://opensearch.{region}.aliyuncs.com`

Common regions include: `cn-hangzhou`, `cn-shanghai`, `cn-beijing`.

### 同步
Both functions operate synchronously within the Cava scoring lifecycle:
1. During plugin initialization (`init`), configure the `Distance` object with field and parameter names.
2. During scoring (`score`), call `.evaluate()` on the `Distance` instance or access `.getLongitude()` / `.getLatitude()` on an `OpsGeoPoint`.
3. Results are immediately available as return values or object properties—no polling or streaming is involved.

## 参数参考

### 计算球面距离 (Calculate Spherical Distance)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| params | OpsScorerInitParams | 是 | The input parameters for scoring. |
| longitudeAFieldName | CString | 是 | The name of the property field that contains the longitude of point A. This parameter must be a constant. |
| latitudeAFieldName | CString | 是 | The name of the property field that contains the latitude of point A. This parameter must be a constant. |
| longitudeBRequestKeyName | CString | 是 | The name of the custom parameter that contains the longitude of point B. This parameter must be a constant. |
| latitudeBRequestKeyName | CString | 是 | The name of the custom parameter that contains the latitude of point B. This parameter must be a constant. |
| outputName | CString | 否 | The name of the field in the document where the distance score is written. This parameter must be a constant. |
| defaultValue | float | 否 | The value to return if the input coordinates for point A or point B are invalid. |

### 获取地理坐标 (Get Geopoint Coordinates)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| longitude | double | 是 | The longitude of the location. |
| latitude | double | 是 | The latitude of the location. |

> Note: These parameters are used internally by the `OpsGeoPoint` constructor. In practice, users retrieve coordinates via `.getLongitude()` and `.getLatitude()` on an `OpsGeoPoint` instance obtained from `doc.docFieldGeoPoint(fieldName)`.

## 代码示例

### Basic Distance Calculation - Java - all

```java
package users.scorer;
import com.aliyun.opensearch.cava.framework.OpsScoreParams;
import com.aliyun.opensearch.cava.framework.OpsScorerInitParams;
import com.aliyun.opensearch.cava.framework.OpsRequest;
import com.aliyun.opensearch.cava.framework.OpsDoc;
import com.aliyun.opensearch.cava.features.Distance;

class BasicSimilarityScorer {
    Distance _distance;

    boolean init(OpsScorerInitParams params) {
        _distance = Distance.create(params, "longitudeInDoc", "latitudeInDoc", 
                                    "longitudeInRequest", "latitudeInRequest");
        return true;
    }

    double score(OpsScoreParams params) {
        return _distance.evaluate(params);
    }
}
```

### Distance with Output Field - Java - all

```java
package users.scorer;
import com.aliyun.opensearch.cava.framework.OpsScoreParams;
import com.aliyun.opensearch.cava.framework.OpsScorerInitParams;
import com.aliyun.opensearch.cava.framework.OpsRequest;
import com.aliyun.opensearch.cava.framework.OpsDoc;
import com.aliyun.opensearch.cava.features.Distance;

class BasicSimilarityScorer {
    Distance _distance;
    boolean init(OpsScorerInitParams params) {
        _distance = Distance.create(params, "longitudeInDoc", "latitudeInDoc", 
                                    "longitudeInRequest", "latitudeInRequest", "output");
        return true;
    }

    double score(OpsScoreParams params) {
        return _distance.evaluate(params);
    }
}
```

### Compact Distance Using GEO_POINT Field - Java - all

```java
package users.scorer;
import com.aliyun.opensearch.cava.framework.OpsScoreParams;
import com.aliyun.opensearch.cava.framework.OpsScorerInitParams;
import com.aliyun.opensearch.cava.framework.OpsRequest;
import com.aliyun.opensearch.cava.framework.OpsDoc;
import com.aliyun.opensearch.cava.features.Distance;

class BasicSimilarityScorer {
    Distance _distance;
    boolean init(OpsScorerInitParams params) {
        _distance = Distance.create(params, "location", "locationInRequest");
        return true;
    }

    double score(OpsScoreParams params) {
        return _distance.evaluate(params);
    }
}
```

### Extract Longitude from GEO_POINT - Java - all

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
        }
        return 0.0;
    }
}
```

### Extract Latitude from GEO_POINT - Java - all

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
            doc.trace("geopoint latitude: ", geopointValue.getLatitude());
        }
        return 0.0;
    }
}
```

### Distance with Default Value - Java - all

```java
package users.scorer;
import com.aliyun.opensearch.cava.framework.OpsScoreParams;
import com.aliyun.opensearch.cava.framework.OpsScorerInitParams;
import com.aliyun.opensearch.cava.framework.OpsRequest;
import com.aliyun.opensearch.cava.framework.OpsDoc;
import com.aliyun.opensearch.cava.features.Distance;

class BasicSimilarityScorer {
    Distance _distance;
    boolean init(OpsScorerInitParams params) {
        _distance = Distance.create(params, "location", "locationInRequest", "output", 100.0);
        return true;
    }

    double score(OpsScoreParams params) {
        return _distance.evaluate(params);
    }
}
```

## 常见问题

Q: Do I need to authenticate when using the Distance or OpsGeoPoint classes in Cava?
A: No. These classes run inside the OpenSearch engine during query processing. Authentication is handled at the cluster level, and your Cava plugin code does not require explicit credentials.

Q: What format should geographic coordinates be stored in the OpenSearch index?
A: Coordinates must be stored in a field of type `GEO_POINT`. This allows the `doc.docFieldGeoPoint()` method to correctly parse and return an `OpsGeoPoint` object.

Q: Can I use these geospatial functions outside of a Cava plugin?
A: No. The `Distance` class and `OpsGeoPoint` are part of the Cava framework and are only available within custom scorers or rerankers deployed to an OpenSearch cluster.

Q: What happens if a coordinate is invalid (e.g., latitude > 90)?
A: If you provide a `defaultValue` in the `Distance.create()` call, that value will be returned. Otherwise, the behavior is undefined—always validate input coordinates or supply a safe default.

Q: Are the distance calculations based on the Haversine formula?
A: Yes, the `Distance` function computes spherical distances using standard great-circle distance formulas (equivalent to Haversine), returning results in meters.