---
name: es-geospatial_search
description: |
  This guide covers console-based configuration of geospatial search features in Elasticsearch (OpenSearch), specifically for setting up "search people nearby" functionality using GEO_POINT fields, geographic analyzers, and data processing plug-ins. It includes step-by-step instructions for schema configuration, field mapping, and analyzer selection through the web console.
  Trigger: 控制台,console,操作,界面,管理台,dashboard,页面,search nearby,附近搜索,people nearby,查找附近的人,地理空间搜索,geospatial search,OpenSearch console,GEO_POINT,Geographic Location Analyzer,StringCatenateExtractor,spatial search,distance sorting,circle radius search,kvpairs clause
---

# Elasticsearch 地理空间搜索 (Geospatial Search) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 搜索附近的人 (Search People Nearby) | Console > OpenSearch > Applications > Configure Application Schema | An OpenSearch application already created, Access to the OpenSearch console, Understanding of field mapping and data processing plug-ins | Configure GEO_POINT fields and geographic analyzers to enable location-based proximity search |

## 操作步骤

### 搜索附近的人 (Search People Nearby)

**Navigation**: Console > OpenSearch > Applications > Configure Application Schema

**Prerequisites**:
- An OpenSearch application already created
- Access to the OpenSearch console
- Understanding of field mapping and data processing plug-ins

**Steps**:

1. In the **Applications** list, locate your target application and click **Configure** in the Actions column.
   - Element: **Configure** (button) — located in the Actions column of the applications table
   - Notes: Ensure you are in the correct region/project if multiple environments exist.

2. Navigate to the schema configuration section by clicking the **Application Schema** tab.
   - Element: **Application Schema** (tab) — in the top navigation panel
   - Notes: This step opens the field definition interface for your application.

3. Add three fields: **lon** and **lat** as DOUBLE type fields, and **company_lon_lat** as a GEO_POINT type field.
   - Element: Field input area (text_input) — in the schema editor panel
   - Notes: The **company_lon_lat** field will store concatenated longitude and latitude values for spatial indexing.

4. For the **company_lon_lat** field, set its analysis method to **Geographic Location Analyzer**.
   - Element: **Geographic Location Analyzer** (dropdown) — in the Index Schema step under Analysis Method
   - Notes: This analyzer is required to interpret the field as a geographic coordinate.

5. Configure the data processing plug-in for the **company_lon_lat** field by selecting **StringCatenateExtractor**.
   - Element: **StringCatenateExtractor** (dropdown) — in the Field Mapping section
   - Notes: Use a space as the delimiter to combine **lon** and **lat** into "lon lat" format. The mapping field can be ignored.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| lon | text_input | No | — | Longitude value for the geographic coordinate |
| lat | text_input | No | — | Latitude value for the geographic coordinate |
| company_lon_lat | text_input | No | — | Field of GEO_POINT type used for storing concatenated longitude and latitude |
| Analysis Method | dropdown | Yes | Standard Analyzer, Chinese Analyzer, Geographic Location Analyzer | Specifies the analysis method for the geo-location field |

## 常见问题

Q: Where do I configure the GEO_POINT field for geospatial search?
A: You configure it in the OpenSearch console under Applications > [Your App] > Configure > Application Schema tab, by adding a field of type GEO_POINT and assigning it the Geographic Location Analyzer.

Q: What data processing plug-in is required to combine longitude and latitude into a single GEO_POINT field?
A: The **StringCatenateExtractor** plug-in must be used with a space delimiter to concatenate the **lon** and **lat** fields into the format "longitude latitude" for the GEO_POINT field.

Q: Can I use standard text analyzers for GEO_POINT fields?
A: No. You must select **Geographic Location Analyzer** from the Analysis Method dropdown; standard or Chinese analyzers will not enable spatial search functionality.

Q: Do I need to define both lon/lat and company_lon_lat fields?
A: Yes. The **lon** and **lat** fields (of DOUBLE type) provide raw coordinates, while **company_lon_lat** (GEO_POINT type) is used for spatial indexing and queries. Both are necessary for proper setup.

Q: Is it possible to modify the GEO_POINT field configuration after the application is deployed?
A: Schema changes including field types and analyzers typically require reindexing or recreation of the application in OpenSearch. It's recommended to finalize geospatial settings before ingesting production data.