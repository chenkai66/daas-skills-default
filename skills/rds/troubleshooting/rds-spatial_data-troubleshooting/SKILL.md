---
name: rds-spatial_data-troubleshooting
description: |
  This troubleshooting guide helps users diagnose and resolve common issues related to spatial data processing in ApsaraDB RDS for PostgreSQL with the GanosBase extension, particularly focusing on trajectory operations such as creating trajectories, appending points, and querying attribute values. It covers error scenarios, configuration requirements, and usage patterns based on documented best practices.
  Trigger: 问题,troubleshoot,错误,error,FAQ,排查,诊断,故障,报错,失败,trajectory,create trajectory,append points,query attributes,spatial data,GanosBase,ST_MakeTrajectory,ST_append,attribute query,array aggregation,PostgreSQL extension,SRID,timestamp alignment,unnest
---

# ApsaraDB RDS 空间数据 (Spatial Data) Troubleshooting Guide

## 问题索引 (Problem Index)

| 问题 | 症状 | 严重程度 | 解决方案概要 |
|------|------|---------|------------|
| Trajectory creation fails due to missing extension | Error: `function st_maketrajectory(...) does not exist` | High | Enable the `ganos_trajectory` extension with CASCADE |
| Attribute string values truncated or rejected | Unexpected NULLs or errors when inserting string attributes | Medium | Increase `ganos.trajectory.attr_string_length` GUC variable |
| Appending points to trajectory returns incorrect result | New points not reflected or timestamp misalignment | Medium | Ensure input arrays are ordered and timestamps are strictly increasing |
| Querying trajectory attributes returns empty or NULL | `unnest(st_trajAttrsAsInteger(...))` yields no rows | Low | Verify attribute name matches exactly and exists in trajectory metadata |

## 问题详解 (Problem Details)

### Problem 1: Trajectory Creation Fails Due to Missing Extension

**症状 (Symptoms)**
- Error message: `ERROR: function st_maketrajectory(leaftype, numeric[], numeric[], integer, timestamp[], text[], ...) does not exist`
- Behavior: SQL execution fails when calling `ST_MakeTrajectory`
- Context: Occurs when attempting to create a trajectory object without proper extension setup

**原因 (Root Cause)**
- The `ganos_trajectory` extension (part of GanosBase) is not installed in the database
- This extension provides the `TRAJECTORY` data type and associated functions like `ST_MakeTrajectory` and `ST_append`

**解决方案 (Solution)**
1. Connect to your ApsaraDB RDS for PostgreSQL instance using a privileged account
2. Run the following SQL command to install the required extension:
```sql
CREATE EXTENSION ganos_trajectory CASCADE;
```
3. Verify installation by checking available extensions:
```sql
SELECT * FROM pg_extension WHERE extname = 'ganos_trajectory';
```

**验证 (Verification)**
- After installation, re-run your `ST_MakeTrajectory` statement
- Expected behavior: trajectory object is created successfully without error
- Confirm with a simple test:
```sql
SELECT ST_MakeTrajectory('STPOINT'::leaftype, ARRAY[1.0], ARRAY[2.0], 4326, ARRAY['2023-01-01 00:00:00'::timestamp], ARRAY['speed'], NULL, ARRAY[100]::INT8[], NULL);
```

### Problem 2: Attribute String Values Truncated or Rejected

**症状 (Symptoms)**
- String attribute values appear as NULL in query results
- Error during insertion if string exceeds internal buffer limit
- Behavior: attribute appears missing even when provided in `ST_MakeTrajectory`

**原因 (Root Cause)**
- The GanosBase trajectory engine enforces a fixed maximum length for string-type attributes
- Default limit is 16 bytes; longer strings are either truncated or set to NULL
- Controlled by the GUC (Grand Unified Configuration) variable `ganos.trajectory.attr_string_length`

**解决方案 (Solution)**
1. Before creating or modifying trajectories with string attributes, set the string length limit:
```sql
SET ganos.trajectory.attr_string_length = 64;
```
2. Use a value sufficient for your longest expected string (e.g., 32, 64, 128)
3. Ensure this setting is active in the same session where trajectory operations occur

**验证 (Verification)**
- Create a trajectory with a known long string attribute:
```sql
WITH t AS (
  SELECT ST_MakeTrajectory(
    'STPOINT'::leaftype,
    ARRAY[1.0], ARRAY[1.0], 4326,
    ARRAY['2023-01-01 00:00:00'::timestamp],
    ARRAY['label'],
    NULL, NULL, NULL, NULL,
    ARRAY['this_is_a_long_test_label']::TEXT[]
  ) AS traj
)
SELECT unnest(st_trajAttrsAsText(traj, 'label')) FROM t;
```
- Expected output: `this_is_a_long_test_label` (not NULL or truncated)

### Problem 3: Appending Points to Trajectory Returns Incorrect Result

**症状 (Symptoms)**
- New points do not appear after calling `ST_append`
- Timestamps in resulting trajectory are out of order
- Error: implicit assumption that input points are time-ordered

**原因 (Root Cause)**
- `ST_append` expects the new trajectory segment to have timestamps strictly greater than the last point in the existing trajectory
- Input point arrays must be ordered by time; unordered or overlapping timestamps cause undefined behavior
- Aggregation via `array_agg(... ORDER BY ...)` is essential when sourcing from a table

**解决方案 (Solution)**
1. When aggregating points from a table, always order by timestamp or ID:
```sql
SELECT
  array_agg(x ORDER BY t) AS x,
  array_agg(y ORDER BY t) AS y,
  array_agg(t ORDER BY t) AS t,
  array_agg(speed ORDER BY t) AS s
FROM points WHERE id > last_known_id;
```
2. Ensure the first timestamp of the new segment is later than the last timestamp of the base trajectory
3. Use a CTE to construct the new segment before appending:
```sql
WITH new_segment AS (
  SELECT ST_MakeTrajectory('STPOINT'::leaftype, x, y, 4326, t, ARRAY['speed'], NULL, s, NULL) AS traj
  FROM (
    SELECT
      array_agg(x ORDER BY t) AS x,
      array_agg(y ORDER BY t) AS y,
      array_agg(t ORDER BY t) AS t,
      array_agg(speed ORDER BY t) AS s
    FROM points WHERE t > (SELECT end_time FROM traj_metadata WHERE id = 1)
  ) sub
)
UPDATE traj
SET traj = ST_append(traj.traj, new_segment.traj)
FROM new_segment
WHERE traj.id = 1;
```

**验证 (Verification)**
- Query the updated trajectory’s time range:
```sql
SELECT start_time(traj), end_time(traj) FROM traj WHERE id = 1;
```
- Expected: `end_time` should reflect the latest appended point’s timestamp
- Count points before and after append to confirm increase

### Problem 4: Querying Trajectory Attributes Returns Empty or NULL

**症状 (Symptoms)**
- `unnest(st_trajAttrsAsInteger(traj, 'speed'))` returns no rows or all NULLs
- Attribute appears defined during creation but inaccessible during query
- Behavior: inconsistent results across similar queries

**原因 (Root Cause)**
- Attribute name in query does not exactly match the name used during trajectory creation (case-sensitive)
- The requested attribute was not included in the `attrs_name` array during `ST_MakeTrajectory`
- Data type mismatch: querying integer attribute with `st_trajAttrsAsText` (or vice versa)

**解决方案 (Solution)**
1. Verify the exact attribute names stored in the trajectory:
```sql
SELECT jsonb_pretty(traj::jsonb) FROM traj LIMIT 1;
```
2. Ensure the attribute name in the query matches exactly (including case):
```sql
-- Correct if created with ARRAY['Speed']
SELECT unnest(st_trajAttrsAsFloat(traj, 'Speed')) FROM traj;
-- Incorrect (lowercase 'speed')
```
3. Use the correct type-specific accessor function:
   - `st_trajAttrsAsInteger` for INT8[] attributes
   - `st_trajAttrsAsFloat` for FLOAT4[] attributes
   - `st_trajAttrsAsText` for string attributes
   - `st_trajAttrsAsTimestamp` for TIMESTAMP[] attributes

**验证 (Verification)**
- After correction, run the attribute query again:
```sql
SELECT unnest(st_trajAttrsAsFloat(traj, 'speed')) AS speed_val FROM traj;
```
- Expected: non-NULL values matching original input array

## 常见问题 (FAQ)

**Q: How do I check if the GanosBase trajectory extension is properly installed?**
A: Run `SELECT * FROM pg_extension WHERE extname IN ('ganos_trajectory', 'ganos');`. You should see both extensions listed. If missing, install with `CREATE EXTENSION ganos_trajectory CASCADE;`.

**Q: What permissions are required to use trajectory functions in ApsaraDB RDS?**
A: The database user must have `USAGE` privilege on the `ganos_trajectory` extension and `CREATE` privilege on the target schema (usually `public`). In ApsaraDB RDS, the primary account typically has these by default.

**Q: Why do I get an error about array length mismatch when creating a trajectory?**
A: All input arrays (`x`, `y`, `timespan`, and any attribute arrays) must have identical lengths. For example, 4 points require 4 x-values, 4 y-values, 4 timestamps, and 4 values per attribute. Use `array_agg(... ORDER BY ...)` consistently to maintain alignment.

**Q: How can I debug trajectory structure if queries return unexpected results?**
A: Cast the trajectory to JSON for inspection: `SELECT traj::jsonb FROM traj_table;`. This reveals internal structure including SRID, timeline, spatial geometry, and attribute definitions with types and values.

**Q: Can I modify an existing trajectory’s attributes after creation?**
A: No, trajectory objects are immutable in GanosBase. To change attributes, you must create a new trajectory (e.g., by extracting points, modifying attributes, and reconstructing with `ST_MakeTrajectory`) or append a new segment with updated attributes using `ST_append`.