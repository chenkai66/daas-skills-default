---
name: opensearch-geo
description: |
  This guide covers console operations for configuring and executing vector and geospatial search in OpenSearch, including setting up geographic fields, applying spatial analyzers, and using data processing plug-ins to enable location-based queries such as "search for people nearby". It details navigation paths, UI interactions, form configurations, and prerequisites within the OpenSearch management console.
  Trigger: 控制台,console,操作,界面,管理台,dashboard,页面,附近的人,地理位置,LBS,location,geospatial,vector search,spatial index,GEO_POINT,circle(),distance(),data processing plug-in,StringCatenateExtractor,OpenSearch application
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [配置地理空间搜索](../../intent/opensearch-configure-search/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# OpenSearch 向量与地理空间搜索 (Vector and Geospatial Search) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 搜索附近的人 (Search for People Nearby) | Console > OpenSearch > Applications > [Application Name] > Index Schema | An OpenSearch application with access to the OpenSearch console; A data source that includes separate longitude and latitude fields | Configure a GEO_POINT field and use a data processing plug-in to enable circular range queries based on geographic proximity |

## 操作步骤

### 搜索附近的人 (Search for People Nearby)

**Navigation**: Console > OpenSearch > Applications > [Application Name] > Index Schema

**Prerequisites**:
- An OpenSearch application with access to the OpenSearch console
- A data source that includes separate longitude and latitude fields

**Steps**:

1. Navigate to the **Index Schema** tab to define searchable fields.
   - Element: **Index Schema** (tab) — located in the left navigation panel
   - Notes: You must be viewing an existing OpenSearch application.

2. Add a new field to represent geographic coordinates (e.g., `company_lon_lat`).
   - Element: **Field** (text_input) — in the schema configuration form
   - Element: **Type** (dropdown) — select **GEO_POINT**
   - Element: **Purpose** (text_input) — describe the field’s role (e.g., "Geographic location of company")

3. Set the newly created GEO_POINT field as an attribute field and assign the **Geographic Location Analyzer**.
   - Notes: This enables spatial indexing and distance-based ranking.

4. Go to the data processing configuration to combine raw longitude and latitude fields into the GEO_POINT format.
   - Element: **Data Processing Plug-ins** (link) — in the main content area
   - Notes: The source data must contain separate numeric fields for longitude and latitude.

5. Apply the **StringCatenateExtractor** plug-in to concatenate the longitude and latitude fields into the target GEO_POINT field (e.g., `company_lon_lat`).
   - Notes: Ensure the concatenated value follows the "lon,lat" format required by OpenSearch for GEO_POINT.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Field | text_input | Yes | — | Name of the field to be added to the application schema |
| Type | dropdown | Yes | DOUBLE, GEO_POINT | Data type of the field |
| Purpose | text_input | Yes | — | Description of the field's purpose |

## 常见问题

Q: Where do I configure the geographic analyzer for a location field?
A: In the **Index Schema** tab of your OpenSearch application, after adding a field of type **GEO_POINT**, you must set its analyzer to **Geographic Location Analyzer** and mark it as an attribute field.

Q: What format should my longitude and latitude data be in before processing?
A: Your source data must contain two separate numeric fields (e.g., `company_lon` and `company_lat`). These will be concatenated into a single string in "lon,lat" format using the **StringCatenateExtractor** plug-in.

Q: Can I perform a "nearby search" without using the Data Processing Plug-ins?
A: No. OpenSearch requires the geographic coordinates to be stored in a single **GEO_POINT** field. If your data source provides longitude and latitude separately, you must use a plug-in like **StringCatenateExtractor** to combine them during ingestion.

Q: Is the GEO_POINT field type required for circle() and distance() queries?
A: Yes. The **circle()** range query and **distance()** sorting functions in OpenSearch only work on fields explicitly defined as **GEO_POINT** with a spatial index enabled via the Geographic Location Analyzer.

Q: Can I modify the GEO_POINT field configuration after data has been indexed?
A: Modifying the field type or analyzer after indexing may require reindexing your data. It is recommended to configure the schema correctly before initial data ingestion.