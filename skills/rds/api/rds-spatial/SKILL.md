---
name: rds-spatial
description: |
  ApsaraDB RDS 空间数据 (Spatial Data) API enables geospatial analysis, trajectory processing, 3D scene management, point cloud operations, and raster analytics using Ganos extensions. Supports geometry formats (WKT, WKB, EWKT, EWKB), grid systems (GeomGrid, H3), vector pyramids (MVT), and spatial relationships (ST_Contains, ST_Intersects). Includes functions for trajectory compression, resampling, similarity comparison, and external storage (OSS). Also handles 3D models (GLB, GLTF, OSGB, IFC), volume meshes (VOMesh), and mesh optimization. Trigger keywords include spatial, GIS, geometry, trajectory, raster, point cloud, 3D, mesh, pyramid, H3, GeomGrid, ST_, WKT, WKB, MVT, PNG, LOD, SRID, OSS, AK, SQL.
  Trigger: spatial, GIS, geometry, trajectory, raster, point cloud, 3D, mesh, pyramid, H3, GeomGrid, ST_, WKT, WKB, MVT, PNG, LOD, SRID, OSS, AK, SQL, 空间, 地理空间, 轨迹, 栅格, 点云, 三维, 网格, 几何, 函数, 接口, 时空, 模型, 可视化, 细节层次, 存储, 编程, 文本, 二进制, 代码, 调用, 格式, 优化, 处理, 反序列化, 序列化
---

# ApsaraDB RDS 空间数据 (Spatial Data)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 转换网格格式 (Convert Grid Formats) | 同步 | Convert between binary, text, integer, and geometry representations of grids and H3 cells. |
| 查询空间关系 (Query Spatial Relationships) | 同步 | Check containment, intersection, and distance relationships between spatial objects. |
| 查询H3网格 (Query H3 Grids) | 同步 | Perform H3-specific queries including disk, distance, path, and ring operations. |
| 管理几何金字塔 (Manage Geometry Pyramids) | 同步 | Build, update, delete, and configure rules for vector pyramids. |
| 生成矢量瓦片 (Generate Vector Tiles) | 同步 | Create MVT tiles and render them as PNG images. |
| 执行空间操作 (Perform Spatial Operations) | 同步 | Execute various spatial operations like boundary extraction, envelope calculation, and coordinate dimension analysis. |
| 创建与构造点云 (Create and Construct Point Cloud) | 同步 | 基于点数组或模式创建点云补丁（PCPatch）或点（PCPoint）。 |
| 按属性过滤点云 (Filter Point Cloud by Attribute) | 同步 | 根据点云属性值范围或等值条件过滤点云数据。 |
| 查询与检查点云 (Query and Inspect Point Cloud) | 同步 | 获取点云的属性值、点数、摘要信息、排序状态或边界框。 |
| 点云模式与转换 (Point Cloud Schema and Transform) | 同步 | 更改点云的模式 ID 或在不同模式间转换点云数据。 |
| 点云统计聚合 (Point Cloud Statistical Aggregation) | 同步 | 计算点云补丁中属性的平均值、最大值、最小值等统计量。 |
| 栅格代数与重分类 (Raster Algebra and Reclassification) | 同步 | 使用代数表达式合并栅格或将像素值重新分类。 |
| 元数据与属性查询 (Metadata and Property Query) | 同步 | 查询栅格的波段数、像素类型、尺寸、时间范围、名称等属性。 |
| 统计与直方图 (Statistics and Histogram) | 同步 | 计算或获取栅格的直方图、百分位数、分位数、统计数据等。 |
| 场景序列化 (Scene Serialization) | 同步 | 将3D场景对象转换为不同格式的序列化表示 |
| 场景创建 (Scene Creation) | 同步 | 从不同格式的文件或数据创建3D场景对象 |
| 场景属性管理 (Scene Properties Management) | 同步 | 获取和设置3D场景对象的属性，如SRID、LOD级别、存储类型等 |
| 模型优化 (Model Optimization) | 同步 | 对3D模型进行简化、合并网格和纹理等优化操作 |
| 模型可视化 (Model Visualization) | 同步 | 为3D模型生成可视化相关的数据，如视锥体、阴影分析等 |
| 创建轨迹 (Create Trajectory) | 同步 | 从原始点序列或外部格式构建轨迹对象。 |
| 提取轨迹属性 (Extract Trajectory Attributes) | 同步 | 获取轨迹的属性值、名称、类型、长度等元信息。 |
| 修改轨迹 (Modify Trajectory) | 同步 | 向轨迹追加点、添加事件、排序或合并轨迹。 |
| 压缩轨迹 (Compress Trajectory) | 同步 | 对轨迹进行压缩以减少存储空间或提高处理效率。 |
| 重采样与分割轨迹 (Resample and Split Trajectory) | 同步 | 对轨迹进行重采样或按条件分割成多个子轨迹。 |
| 清洗轨迹 (Clean Trajectory) | 同步 | 去除轨迹中的重复点、漂移点等噪声数据。 |
| 分析轨迹 (Analyze Trajectory) | 同步 | 计算轨迹的长度、速度、曲率、停留点、密度等分析指标。 |
| 比较轨迹 (Compare Trajectories) | 同步 | 计算轨迹间的相似度、距离、交叉点等关系。 |
| 裁剪与相交轨迹 (Clip and Intersect Trajectory) | 同步 | 根据几何和时间范围裁剪轨迹或计算轨迹与几何的交集。 |
| 检查轨迹关系 (Check Trajectory Relations) | 同步 | 判断轨迹之间的包含、相交、距离等空间或时空关系。 |
| 管理存储位置 (Manage Storage Location) | 同步 | 查询、设置或更改轨迹数据的存储位置（如OSS）。 |
| 配置访问密钥 (Configure Access Keys) | 同步 | 为轨迹数据的外部存储设置访问密钥ID和Secret。 |
| 导入导出轨迹 (Import/Export Trajectory) | 同步 | 从OSS导入轨迹数据或将轨迹数据导出到OSS。 |
| 导入3D模型 (Import 3D Models) | 同步 | 从OSS或文件导入IFC、OBJ、OSGB、GLB、GLTF等3D模型格式。 |
| 创建包围盒 (Create Bounding Box) | 同步 | 创建2D/3D时空包围盒用于空间查询。 |
| 检查包围盒关系 (Check Bounding Box Relations) | 同步 | 判断包围盒之间的包含、相交等关系。 |
| 管理空间参考系 (Manage Spatial Reference System) | 同步 | 获取或设置几何对象的空间参考系ID（SRID）并进行坐标转换。 |
| 转换几何格式 (Convert Geometry Format) | 同步 | 在WKT、WKB、EWKT、EWKB、Binary等格式之间转换几何对象。 |
| 检查3D几何关系 (Check 3D Geometry Relations) | 同步 | 判断3D对象之间的包含、相交、分离等空间关系。 |
| 计算3D距离 (Calculate 3D Distance) | 同步 | 计算两个3D对象之间的空间距离。 |
| 处理体网格 (Process Volume Mesh) | 同步 | 提取体网格的几何信息、属性或子网格。 |
| 分析网格属性 (Analyze Mesh Attributes) | 同步 | 获取网格属性的最小值、最大值或范围。 |
| 计算3D最短路径 (Calculate 3D Shortest Path) | 同步 | 在3D网格中计算两点间的最短路径。 |
| 配置路径成本 (Configure Path Cost) | 同步 | 为3D网格中的单元格设置或合并遍历成本。 |
| 查询网格中心 (Query Mesh Center) | 同步 | 使用 ST_Center 函数查询网格对象的中心点。 |
| 计算顶点数 (Calculate Vertex Count) | 同步 | 使用 ST_VertexCount 函数计算网格中的顶点数量。 |
| 计算网格单元格数 (Count Mesh Cells) | 同步 | 使用 ST_CellCount 函数计算网格中的单元格数量。 |
| 在 WKT 中定义 VOMesh 对象 (Define VOMesh Object in WKT) | 同步 | 了解如何使用 WKT 格式定义 VOMesh 对象。 |

## API 调用模式

### 认证方式
ApsaraDB RDS 空间数据 functions are executed via standard SQL queries within a PostgreSQL database session. Authentication is handled at the database connection level.

- Use standard PostgreSQL connection credentials (username/password)
- Set the environment variable `PGPASSWORD` for password-based authentication in CLI tools
- For applications, use your PostgreSQL driver's standard authentication mechanism (e.g., connection string with credentials)

### 服务端点 (Endpoint)
The spatial functions are accessed through your ApsaraDB RDS for PostgreSQL instance endpoint.

- Endpoint format: `postgres://{username}:{password}@{instance-id}.{region}.rds.aliyuncs.com:{port}/{database}`
- Common regions: cn-hangzhou, cn-shanghai, cn-beijing
- Ensure your instance has Ganos extension enabled

### 同步调用模式
All spatial functions follow a synchronous calling pattern:

1. Establish a PostgreSQL database connection to your ApsaraDB RDS instance
2. Enable the Ganos extension if not already active: `CREATE EXTENSION IF NOT EXISTS ganos;`
3. Execute SQL queries that call spatial functions (e.g., `SELECT ST_AsText(ST_GeomFromText('POINT(1 1)'));`)
4. Process the immediate result returned by the database

No asynchronous polling or streaming is required — all functions return results directly in the SQL response.

## 参数参考

### 转换网格格式 (Convert Grid Formats)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| binary | bytea | true | The binary structure of the grid to convert. |
| XYCode | string | true | The 2D grid code in string format. |
| ZCode | string | false | The height code in 3D grid split encoding. |
| lat | float | true | The latitude. |
| lng | float | true | The longitude. |
| level | integer | false | The layer of the grid. Default: 15 |
| h3code | text | true | The H3-encoded grid object to convert. |
| grid | geomgrid or h3grid | true | The grid object to convert. Accepts GeomGrid and H3Grid data types. |
| precision | integer | false | The precision level for the output. Valid values: 1–32. The value -1 uses the precision level of the input grid. |
| separated | bool | false | Specifies whether to use split encoding. Applicable to 3D GeoSpatial Grid Encoding Rule (GGER) grids. |
| standard | text | false | The encoding standard to apply. Currently supports GGER, developed by the Ministry of Natural Resources of the People's Republic of China. |
| geom | geometry | true | The input geometry. |
| degenerated | boolean | false | Specifies whether to use a degenerated grid. Default: false. |

### 查询空间关系 (Query Spatial Relationships)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| grid | geomgrid | true | The grid whose spatial relationship you want to query. |
| geom | geometry | true | The geometry whose spatial relationship you want to query. Must use the CGC2000 spatial reference system (SRID 4490). |
| gridcode | geomgrid | true | The geographic grid object. |
| geom3d | geometry, meshgeom, sfmesh, or vomesh | true | The 3D geometry. Must use CGC2000 (SRID=4490). |

### 轨迹管理 (Trajectory Management)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| type | STPOINT | true | The type of the trajectory. Only STPOINT is supported. |
| spatial | geometry | true | The spatial geometry object, described as a LineString or Point. |
| srid | integer | true | The spatial reference identifier (SRID) of the trajectory. Required. |
| timespan | tsrange | false | The time range of the trajectory. A closed interval that includes both the start and end time. |
| timeline | timestamp[] | false | The trajectory timeline. The number of timestamps must equal the number of points in the LineString. |
| attrs_json | cstring | false | The trajectory attributes and events in JSON format. Accepts null. |
| new_path | text | true | The path of the OSS folder in which the trajectory object's data is stored. Format: 'OSS://<AccessKey ID>:<AccessKey secret>@<Endpoint>/<Bucket>/<Directory>' |
| akid | text | true | The AccessKey ID used to access the OSS bucket. |
| aksecret | text | true | The AccessKey secret used to access the OSS bucket. |

### 3D场景与网格 (3D Scene and Mesh)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| sceneObject | scene | true | The scene object to convert. |
| glb | bytea | true | The GLB object in binary representation. |
| osgb | bytea | true | The OSG object in binary representation. |
| url | cstring | true | The path to the object in an Object Storage Service (OSS) bucket. |
| srid | integer | false | The spatial reference identifier. Default value: 0. |
| lod | integer | false | The LOD level. Default value: 0. |
| affine | float8[] | false | An array of affine transformation values. Must contain exactly 12 or 16 elements. |
| vomeshObject | VOMesh | true | The VOMesh object. |
| box3dObject | box3d | true | The box3d object. |

## 代码示例

### 转换几何格式为WKT - Python - cn-hangzhou

```python
import psycopg2

# Connect to ApsaraDB RDS instance
conn = psycopg2.connect(
    host="your-instance.rds.aliyuncs.com",
    port=5432,
    database="your_db",
    user="your_user",
    password="your_password"
)

cur = conn.cursor()

# Convert geometry to WKT
cur.execute("SELECT ST_AsText(ST_GeomFromText('POINT(116.4 39.9)'))")
wkt_result = cur.fetchone()[0]
print(f"WKT: {wkt_result}")

conn.close()
```

### 创建轨迹对象 - SQL - cn-shanghai

```sql
-- Create a trajectory from points and timestamps
SELECT ST_makeTrajectory(
    'STPOINT'::leaftype,
    ST_GeomFromText('LINESTRING(116.4 39.9, 116.5 40.0)'),
    '[2020-01-01 10:00:00, 2020-01-01 11:00:00]'::tsrange,
    '{"leafcount":2,"attributes":{"velocity":{"type":"integer","length":2,"nullable":true,"value":[10,20]}}}'::cstring
);
```

### 查询H3网格邻域 - SQL - cn-beijing

```sql
-- Get all H3 grids within distance 2 from a central grid
WITH center_grid AS (
    SELECT ST_H3FromLatLng(39.9, 116.4, 10) AS h3_center
)
SELECT ST_AsText(ST_GridDisk(h3_center, 2)) 
FROM center_grid;
```

### 导入3D模型从OSS - SQL - cn-hangzhou

```sql
-- Import GLB model from OSS
SELECT ST_ImportGLB(
    'my_glb_table',
    'OSS://<ak_id>:<ak_secret>@oss-cn-hangzhou.aliyuncs.com/my-bucket/models/model.glb',
    NULL,
    'model_001',
    '{}'
);
```

### 管理轨迹存储位置 - Python - cn-shanghai

```python
import psycopg2

conn = psycopg2.connect(
    host="your-instance.rds.aliyuncs.com",
    port=5432,
    database="your_db",
    user="your_user",
    password="your_password"
)

cur = conn.cursor()

# Set external storage location for trajectory
cur.execute("""
    SELECT ST_SetStorageLocation(
        traj_column,
        'OSS://<ak_id>:<ak_secret>@oss-cn-shanghai.aliyuncs.com/my-bucket/trajectories/'
    )
    FROM trajectory_table
    WHERE id = %s
""", (123,))

conn.commit()
conn.close()
```

### 分析轨迹停留点 - SQL - cn-beijing

```sql
-- Detect stay points in a trajectory
SELECT ST_StayPoint(
    traj,
    '1 minute'::interval,  -- resampling interval
    50.0,                  -- spatial radius threshold (meters)
    '10 minutes'::interval, -- time window threshold
    5.0                    -- minimum points threshold
)
FROM trajectory_table
WHERE id = 456;
```

### 处理体网格属性 - SQL - cn-hangzhou

```sql
-- Get minimum and maximum values of a mesh attribute
SELECT 
    ST_Min(vomesh_col, 'temperature') as min_temp,
    ST_Max(vomesh_col, 'temperature') as max_temp
FROM vomesh_table
WHERE id = 789;
```

### 生成矢量瓦片PNG - Python - cn-shanghai

```python
import psycopg2

conn = psycopg2.connect(
    host="your-instance.rds.aliyuncs.com",
    port=5432,
    database="your_db",
    user="your_user",
    password="your_password"
)

cur = conn.cursor()

# Render vector tile as PNG
cur.execute("""
    SELECT ST_AsPng(
        'my_pyramid',
        '12_1234_5678',
        NULL
    )
""")

png_data = cur.fetchone()[0]
with open('tile.png', 'wb') as f:
    f.write(png_data)

conn.close()
```

## 常见问题

Q: How do I enable Ganos spatial extensions in my ApsaraDB RDS instance?
A: Connect to your database and run `CREATE EXTENSION IF NOT EXISTS ganos;`. This enables all spatial functions including geometry, trajectory, raster, and point cloud capabilities.

Q: What spatial reference systems (SRS) are supported for trajectory and geometry operations?
A: The system supports standard EPSG codes. For Chinese geospatial data, CGC2000 (SRID 4490) is commonly used. You can set SRID using `ST_SetSRID()` and transform between systems using `ST_Transform()`.

Q: How do I handle large trajectory datasets that exceed database storage limits?
A: Use external storage with OSS. Configure storage location with `ST_SetStorageLocation()` and access keys with `ST_SetAccessKey()`. The trajectory metadata remains in the database while actual data is stored in OSS.

Q: Can I perform 3D spatial queries on volume meshes (VOMesh)?
A: Yes, you can perform 3D containment (`ST_3DContains`), intersection (`ST_3DIntersects`), distance calculations, and pathfinding operations on VOMesh objects using the provided spatial functions.

Q: What formats are supported for 3D model import and export?
A: Supported import formats include GLB, GLTF, OSGB, OBJ, and IFC from OSS or binary content. Export formats include GLB, GLTF, OSGB, B3DM, and binary/text representations via serialization functions.