---
name: rds-spatial_data
description: |
  This guide covers console and desktop GIS application operations for ApsaraDB RDS spatial data features powered by GanosBase. It includes steps to connect GIS tools (OpenJump, QGIS, uDig), enable spatio-temporal parallel query, import vector and raster data, and optimize trajectory performance. Operations are performed via the Alibaba Cloud RDS console or external GIS software using connection parameters obtained from the console.
  Trigger: GanosBase, OpenJump, QGIS, access, best practices, connect, console, create, dashboard, enable, feature, geometry pyramid, import, load, optimize, parallel query, performance, raster, spatial, spatio-temporal, trajectory, uDig, usage notes, vector, 控制台, 操作, 界面, 管理台, 页面
---

# ApsaraDB RDS 空间数据 (Spatial Data) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前置条件 | 说明 |
|------|-----------|---------|------|
| 连接GIS应用程序 (Connect GIS Applications) | Console > ApsaraDB RDS > Instances > Instance Details | GanosBase instance running; endpoint, port, DB name, and credentials available; GIS app installed | Connect OpenJump, QGIS, or uDig to access spatial data in GanosBase |
| 启用时空并行查询 (Enable Spatio-Temporal Parallel Query) | Console > ApsaraDB RDS > Instances > Manage Database > Configure Parameters | GanosBase extension installed; permissions to modify DB parameters | Configure PostgreSQL settings to enable parallel execution for spatial-temporal queries |
| 导入矢量数据 (Import Vector Data) | RDS Console > Instances > Select Instance > Database Management > DB Manager (via QGIS) | GanosBase-enabled RDS PostgreSQL instance; ganos_geometry extension created | Use QGIS DB Manager to import shapefiles and other vector formats into the database |
| 创建几何金字塔 (Create Geometry Pyramid) | — | Spatial indexes on geometry fields; EPSG:3857 or EPSG:4326 coordinate system; unique ID field (uint4/uint8) | Follow usage notes to build geometry pyramids for visualization and performance (SQL-based, no console UI) |
| 加载栅格数据 (Load Raster Data) | — | Ganos_Raster extension installed; raster file accessible locally or via OSS in same region | Use ST_ImportFrom SQL function to load GeoTIFF and other raster formats (no console UI) |
| 优化轨迹性能 (Optimize Trajectory Performance) | — | None | Apply best practices like composite indexes and LZ4 compression via SQL (no console UI) |

## 操作步骤

### 连接GIS应用程序 (Connect GIS Applications)

**Navigation**: Console > ApsaraDB RDS > Instances > Instance Details

**Prerequisites**:
- A GanosBase database instance running on ApsaraDB RDS or PolarDB
- The endpoint (IP address or public network endpoint) and port number of your instance
- The database name and a valid database account
- OpenJump, QGIS, or uDig installed on your local machine

**Steps**:

1. In the **Alibaba Cloud RDS console**, navigate to your target instance and note the **Endpoint**, **Port**, **Database Name**, **Username**, and **Password**.
   - Element: **Endpoint** (text_input) — displayed in Instance Details page
   - Notes: Use the public endpoint if connecting from outside Alibaba Cloud VPC

2. Launch your GIS application (OpenJump, QGIS, or uDig) and initiate a new database connection.

#### For OpenJump:
3. Choose **File** > **Open** from the top navigation bar.
   - Element: **File** (menu) — top navigation panel

4. In the left-side pane, click **Data Store Layer**.
   - Element: **Data Store Layer** (link) — left-side navigation pane

5. In the **Connection Manager** dialog, click **Add**.
   - Element: **Add** (button) — Connection Manager dialog box

6. In the **Add Connection** dialog, fill in all required fields.
   - Element: **Add Connection** (dialog) — center of screen
   - Notes: Ensure values match those from the Alibaba Cloud console

7. Click **OK** to complete the connection.
   - Element: **OK** (button) — bottom of dialog
   - Notes: All layers will appear in the layer list upon success

#### For QGIS:
3. Open **Create a New PostGIS Connection** dialog.
   - Element: **Create a New PostGIS Connection** (dialog) — main content area

4. Fill in **Host**, **Port**, **Database**, and set **SSL mode** to **disable**.
   - Element: **Test Connection** (button) — bottom of the dialog
   - Notes: Host = public endpoint from console; SSL mode must be "disable"

5. After successful test, save and select the database from the layer list.
   - Element: **GanosBase database** (list) — left navigation panel
   - Notes: Double-click a layer to view geospatial data

#### For uDig:
3. Choose **Layer** > **Add Data** from the top menu.
   - Element: **Layer** (menu) — top navigation panel

4. Select **PostGIS** and click **Next**.
   - Element: **PostGIS** (radio) — dialog box

5. Enter **Host**, **Port**, **User Name**, **Password**, and select **Database**.
   - Element: **Host** (text_input) — main content area
   - Element: **Port** (text_input)
   - Element: **User Name** (text_input)
   - Element: **Password** (text_input)
   - Element: **Database** (dropdown)

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Name | text_input | No | — | Custom name for the connection (OpenJump/QGIS) |
| Driver | dropdown | Yes | PostGIS | Must be PostGIS for GanosBase (OpenJump) |
| Host | text_input | Yes | — | IP address or public endpoint from console |
| Port | text_input | Yes | — | Database port from console |
| Database | text_input / dropdown | Yes | — | Target database name |
| User / User Name | text_input | Yes | — | Database username |
| Password | text_input | Yes | — | Database password |
| SSL mode | dropdown | Yes | disable | Set to "disable" in QGIS |
| SSL Mode | dropdown | No | Disable, Allow, Prefer, Require | Encryption setting in QGIS DB Manager |

### 启用时空并行查询 (Enable Spatio-Temporal Parallel Query)

**Navigation**: Console > ApsaraDB RDS > Instances > Manage Database > Configure Parameters

**Prerequisites**:
- GanosBase module extension installed
- Permissions to modify database parameters
- Access to instance configuration

**Steps**:

1. In the RDS console, go to **Instances** and select your target instance.
   - Element: **Instances** (menu) — left navigation panel

2. Click the **Manage Database** tab, then select **Configure Parameters**.
   - Element: **Manage Database** (tab) — main content area

3. In the parameter search box, type the parameter name and update its value.
   - Element: **Parameter Name** (text_input) — parameter list table
   - Notes: Recommended values: `max_parallel_workers` = 8–32, `max_parallel_workers_per_gather` = 2–4, `force_parallel_mode` = **on**

4. Click **Apply Changes** to save.
   - Element: **Apply Changes** (button) — bottom of the page
   - Notes: The instance may require a restart for changes to take effect

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| max_parallel_workers | number_input | No | — | Total parallel workers across all queries; must be < max_worker_processes |
| max_parallel_workers_per_gather | number_input | No | — | Max workers per Gather node; must be < max_parallel_workers |
| force_parallel_mode | dropdown | No | off, on | Forces planner to use parallel execution regardless of cost |

### 导入矢量数据 (Import Vector Data)

**Navigation**: RDS Console > Instances > Select Instance > Database Management > DB Manager (via QGIS)

**Prerequisites**:
- A GanosBase-enabled RDS PostgreSQL instance
- The `ganos_geometry` extension created in your database

**Steps**:

1. In QGIS, right-click **PostgreSQL** in the **Browser** panel and select **New Connection...**.
   - Element: **New Connection...** (menu) — Browser panel

2. Fill in connection details: **Host** (public endpoint), **Port**, **Database**, **Username**, **Password**, and **SSL Mode**.
   - Element: **Host** (text_input) — Connection configuration dialog
   - Notes: Find endpoint and port in Alibaba Cloud RDS console

3. Click **Test Connection**, then enter credentials when prompted.
   - Element: **Test Connection** (button) — Connection configuration dialog

4. Click **OK** to save the connection.
   - Element: **OK** (button) — Connection configuration dialog

5. Go to **Database** > **DB Manager...** in the main menu.
   - Element: **DB Manager...** (menu) — Main menu bar

6. In DB Manager, select your database connection, then click **Import Layer/File...**.
   - Element: **Import Layer/File...** (button) — DB Manager interface

7. Choose your vector file (e.g., shapefile), configure options (SRID, FID, etc.), and click **OK**.
   - Element: **OK** (button) — Import dialog
   - Notes: Ensure spatial reference system matches your data

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Name | text_input | No | — | Display name for the connection |
| Host | text_input | Yes | — | Public endpoint from RDS console |
| Port | text_input | Yes | — | Default: 5432; verify in console |
| Database | text_input | Yes | — | Target database name |
| SSL Mode | dropdown | No | Disable, Allow, Prefer, Require | Encryption setting; default is Require |
| Username | text_input | Yes | — | Database account username |
| Password | text_input | Yes | — | Database account password |

> **Note**: The operations "创建几何金字塔", "加载栅格数据", and "优化轨迹性能" are performed via SQL commands in a database client (e.g., psql, DMS) and do not involve direct console UI interactions. Refer to the respective documentation for SQL syntax.

## 常见问题

Q: Where can I find the endpoint and port for my RDS instance to connect GIS applications?
A: In the Alibaba Cloud RDS console, go to Instances > click your instance ID > view the Endpoint and Port under Basic Information.

Q: Why does my QGIS connection fail even with correct credentials?
A: Ensure SSL mode is set to "disable" as specified in the GanosBase documentation. Also verify that the public endpoint is enabled and your IP is allowed in the security group.

Q: Can I enable spatio-temporal parallel query without restarting the instance?
A: Some PostgreSQL parameters (like max_parallel_workers) require a restart to take effect. The console will indicate if a restart is needed after applying changes.

Q: Do I need to create spatial indexes before importing vector data?
A: While not strictly required for import, creating spatial indexes (e.g., GiST on geometry columns) is strongly recommended for query performance, especially for large datasets.

Q: Is there a console UI to load raster or trajectory data?
A: No. Raster data loading uses the ST_ImportFrom SQL function, and trajectory optimization involves SQL-based index creation and parameter tuning. These are executed in a SQL client, not the web console.