---
name: rds-text_search
description: |
  This skill covers text search capabilities in ApsaraDB RDS for PostgreSQL, including Chinese full-text search using the zhparser extension and fuzzy text matching via the pg_bigm extension. It provides guidance on enabling word segmentation, creating GIN indexes, performing semantic or approximate queries, and managing custom dictionaries or similarity thresholds. These features are implemented through standard SQL commands executed directly on the RDS instance—no external API calls or AI models are involved. Developers interact with these capabilities by running SQL statements after enabling the required PostgreSQL extensions.
  Trigger: text search, full-text search, fuzzy, search, zhparser, pg_bigm, word segmentation, Chinese, code, API, SDK, programming, 调用, 接口, 代码, 编程, 文本搜索, 全文检索, 模糊查询, 中文分词, 扩展, GIN索引, tsvector, tsquery, LIKE
---

# ApsaraDB RDS 文本搜索 (Text Search)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 启用中文全文搜索 (Enable Chinese Full-Text Search) | 同步 | Use zhparser extension for Chinese word segmentation in full-text search. |
| 执行模糊搜索 (Perform Fuzzy Search) | 同步 | Use pg_bigm extension for fuzzy text queries. |

## API 调用模式

### 认证方式
Authentication is handled at the database connection level. No additional API key or token is required beyond standard PostgreSQL credentials.

- Connect to your RDS instance using a PostgreSQL client (e.g., `psql`, JDBC, psycopg2) with valid username and password.
- The credential environment variables depend on your application framework (e.g., `PGUSER`, `PGPASSWORD` for libpq-based tools).
- Ensure your RDS instance’s IP whitelist allows your client’s IP address.

### 服务端点 (Endpoint)
Text search operations are performed directly on your ApsaraDB RDS for PostgreSQL instance.

- Endpoint format: `postgres://<username>:<password>@<rds-endpoint>:<port>/<database>`
- The RDS endpoint follows the pattern: `<instance-id>.<region>.rds.aliyuncs.com`
- Common regions: `cn-hangzhou`, `cn-shanghai`, `cn-beijing`

### 同步 (Synchronous)
All text search operations are synchronous SQL commands executed within a database session:

1. Connect to your RDS PostgreSQL instance.
2. Enable the required extension (`zhparser` or `pg_bigm`) once per database.
3. Create a text search configuration (for `zhparser`) or GIN index (for `pg_bigm`).
4. Execute `SELECT`, `INSERT`, or `CREATE INDEX` statements using built-in functions like `to_tsvector`, `to_tsquery`, `LIKE`, or `=%`.
5. Results are returned immediately in the same session—no polling or async handling needed.

## 参数参考

### pg_bigm 配置参数

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| pg_bigm.enable_recheck | boolean | No | Controls whether a recheck is performed after a GIN index scan. Keep this set to `on` to return accurate results. |
| pg_bigm.gin_key_limit | integer | No | The maximum number of 2-gram elements used during a full-text search. Set to 0 to use all elements. Reduce this value if using all elements degrades performance. |
| pg_bigm.similarity_limit | float | No | The similarity threshold for similarity search. Only tuples with a similarity score above this threshold are returned. |
| pg_bigm.last_update | read-only timestamp | No | The last update date of the extension. Read-only. |

## 代码示例

### 启用中文全文搜索 - SQL - all

```sql
CREATE EXTENSION zhparser;
CREATE TEXT SEARCH CONFIGURATION testzhcfg (PARSER = zhparser);
ALTER TEXT SEARCH CONFIGURATION testzhcfg ADD MAPPING FOR n,v,a,i,e,l WITH simple;
-- Optional: enable short-word compounding for more granular segmentation
ALTER ROLE CURRENT_ROLE SET zhparser.multi_short=on;
```

### 创建中文全文索引并查询 - SQL - all

```sql
-- Replace t1 and name with your actual table name and column name
CREATE INDEX idx_t1 ON t1 USING gin (to_tsvector('testzhcfg', upper(name)));

SELECT * FROM t1 WHERE to_tsvector('testzhcfg', upper(t1.name)) @@ to_tsquery('testzhcfg', '(防火)');
```

### 添加自定义分词并生效 - SQL - all

```sql
-- Check the current segmentation result
SELECT to_tsquery('testzhcfg', '保障房资金压力');

-- Add the new word segment
INSERT INTO pg_ts_custom_word VALUES ('保障房资');

-- Sync the dictionary to apply the change
SELECT zhprs_sync_dict_xdb();

-- Reconnect to the database (the new session picks up the updated dictionary)
\c

-- Verify the new segmentation result
SELECT to_tsquery('testzhcfg', '保障房资金压力');
```

### 启用模糊搜索 (pg_bigm) - SQL - all

```sql
CREATE EXTENSION pg_bigm;

CREATE TABLE pg_tools (tool text, description text);
INSERT INTO pg_tools VALUES ('pg_bigm', 'Tool that provides 2-gram full text search capability in PostgreSQL');

-- Single-column GIN index
CREATE INDEX pg_tools_idx ON pg_tools USING gin (description gin_bigm_ops);
```

### 使用相似度搜索 - SQL - all

```sql
SET pg_bigm.similarity_limit TO 0.2;
SELECT tool FROM pg_tools WHERE tool =% 'bigm';
```

### 辅助函数示例：生成 LIKE 模式和计算相似度 - SQL - all

```sql
-- Generate a safe LIKE pattern
SELECT likequery('pg_bigm has improved the full text search performance by 200%');

-- Show 2-gram decomposition
SELECT show_bigm('full text search');

-- Compute bigram similarity
SELECT bigm_similarity('full text search', 'text similarity search');
```

## 常见问题

Q: Do I need to call an external Alibaba Cloud API to use zhparser or pg_bigm?
A: No. These are PostgreSQL extensions installed and used directly within your RDS instance via standard SQL commands. No external HTTP API calls are involved.

Q: What PostgreSQL versions support zhparser and pg_bigm in ApsaraDB RDS?
A: Both extensions require PostgreSQL 10 or later. For zhparser, the minor engine version must be 20230830 or later (20241030+ for PostgreSQL 17). For pg_bigm, PostgreSQL 10–15 require 20230830+, PostgreSQL 16 has no restriction, and PostgreSQL 17 requires 20250830 or later.

Q: Why isn’t my custom word in zhparser taking effect immediately?
A: After inserting into `pg_ts_custom_word`, you must call `zhprs_sync_dict_xdb()` and reconnect to the database session so the parser loads the updated dictionary.

Q: Can I use both zhparser and pg_bigm in the same database?
A: Yes. They serve different purposes—zhparser for semantic Chinese full-text search, pg_bigm for fuzzy/substring matching—and can coexist in the same RDS instance.

Q: How do I troubleshoot poor fuzzy search performance with pg_bigm?
A: Consider lowering `pg_bigm.gin_key_limit` to reduce the number of 2-grams scanned, ensure `FASTUPDATE=off` for large write-heavy tables, and verify that your GIN index uses `gin_bigm_ops`. Also, keep `pg_bigm.enable_recheck=on` for correctness.