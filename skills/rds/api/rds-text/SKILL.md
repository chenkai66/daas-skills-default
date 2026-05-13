---
name: rds-text
description: |
  This skill covers the use of the fuzzystrmatch extension in ApsaraDB RDS for PostgreSQL to compute string similarity using algorithms like Soundex, Levenshtein, Metaphone, and Double Metaphone. It enables phonetic matching, typo tolerance, and fuzzy text search directly via SQL functions. Developers can perform tasks such as finding similar names, detecting typos, or implementing fuzzy search in database queries.
  Trigger: API, SDK, 代码, code, 编程, programming, 调用, 接口, fuzzystrmatch, string similarity, 模糊匹配, 字符串相似度, Soundex, Levenshtein, Metaphone, Double Metaphone, phonetic matching, typo detection, fuzzy search, PostgreSQL extension, RDS text analysis, string distance, edit distance, similarity score, text processing
---

# ApsaraDB RDS 领域专用分析 (Domain-Specific Analytics)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 计算字符串相似度 (Calculate String Similarity) | 同步 | 使用 fuzzystrmatch 扩展计算两个字符串之间的相似度。 |

## API 调用模式

### 认证方式
No explicit API authentication is required beyond standard ApsaraDB RDS database credentials. Access is granted through your PostgreSQL connection using standard username/password or IAM-based database authentication configured in Alibaba Cloud RDS.

- Use your RDS instance’s master username and password when connecting via `psql`, JDBC, or other PostgreSQL clients.
- Store credentials securely using environment variables such as `RDS_USERNAME` and `RDS_PASSWORD` in application code.
- For enhanced security, use Alibaba Cloud’s temporary security tokens or RAM role-based access when running applications on ECS or Function Compute.

### 服务端点 (Endpoint)
The functionality is accessed directly through your ApsaraDB RDS for PostgreSQL instance endpoint:

- Endpoint format: `postgres://{username}:{password}@{rds-endpoint}:{port}/{database}`
- The RDS endpoint follows the pattern: `{instance-id}.{region}.rds.aliyuncs.com`
- Common regions: `cn-hangzhou`, `cn-shanghai`, `cn-beijing`

> Note: This is a database extension, not a REST API. All operations are performed via SQL queries executed on the RDS instance.

### 同步 (Synchronous)
All string similarity functions are synchronous SQL functions that return results immediately:

1. Enable the `fuzzystrmatch` extension in your database (once per database):
   ```sql
   CREATE EXTENSION fuzzystrmatch;
   ```
2. Call one of the provided functions (`soundex`, `difference`, `levenshtein`, `metaphone`, etc.) in a `SELECT` statement.
3. The result is returned directly in the query response—no polling or async handling needed.
4. Functions operate entirely within the PostgreSQL engine; no external HTTP calls are made.

Key SQL functions:
- `soundex(text)` → phonetic code
- `difference(text, text)` → similarity score (0–4)
- `levenshtein(source, target[, costs])` → edit distance
- `metaphone(source, max_output_length)` → phonetic encoding
- `dmetaphone(source)` / `dmetaphone_alt(source)` → primary/secondary Double Metaphone codes

## 参数参考

### 计算字符串相似度 (Calculate String Similarity)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| source | text | Yes | The source string. Cannot be empty; maximum 255 characters. |
| target | text | Yes | The target string. Cannot be empty; maximum 255 characters. |
| ins_cost | int | No | The cost of inserting a character. |
| del_cost | int | No | The cost of deleting a character. |
| sub_cost | int | No | The cost of substituting a character. |
| max_output_length | int | No | The maximum length of the returned Metaphone code. If the code exceeds this length, it is truncated. |
| max_d | int | No | The maximum distance to consider. |

> Note: Not all parameters apply to every function. For example, `max_output_length` is only used by `metaphone()`, while `ins_cost`, `del_cost`, and `sub_cost` are specific to `levenshtein()`.

## 代码示例

### Enable and Use Soundex - SQL - all

```sql
-- Enable
CREATE EXTENSION fuzzystrmatch;

-- Disable
DROP EXTENSION fuzzystrmatch;
```

### Phonetic Matching with Soundex and Difference - SQL - all

```sql
SELECT soundex('hello world!');
SELECT soundex('Anne'), soundex('Andrew'), difference('Anne', 'Andrew');
SELECT soundex('Anne'), soundex('Margaret'), difference('Anne', 'Margaret');

CREATE TABLE s (nm text);
INSERT INTO s VALUES ('john');
INSERT INTO s VALUES ('joan');
INSERT INTO s VALUES ('wobbly');
INSERT INTO s VALUES ('jack');

-- Exact phonetic match
SELECT * FROM s WHERE soundex(nm) = soundex('john');

-- Similar-sounding names (difference score > 2)
SELECT * FROM s WHERE difference(s.nm, 'john') > 2;
```

### Levenshtein Edit Distance - SQL - all

```sql
SELECT levenshtein('GUMBO', 'GAMBOL');
SELECT levenshtein('GUMBO', 'GAMBOL', 2, 1, 1);
SELECT levenshtein_less_equal('extensive', 'exhaustive', 2);
SELECT levenshtein_less_equal('extensive', 'exhaustive', 4);
```

### Fuzzy Customer Name Search - SQL - all

```sql
CREATE TABLE customers (id INT, name TEXT);
INSERT INTO customers VALUES
  (1, 'John Smith'),
  (2, 'Jon Smythe'),
  (3, 'Jane Doe'),
  (4, 'Jonathan Smithson');

-- Find customers whose names are close to 'Jon Smithe' (distance <= 3)
SELECT * FROM customers
WHERE levenshtein(lower(name), lower('Jon Smithe')) <= 3;
```

### Metaphone and Double Metaphone - SQL - all

```sql
SELECT metaphone('GUMBO', 4);
SELECT dmetaphone('gumbo');
SELECT dmetaphone_alt('gumbo');
```

## 常见问题

Q: Do I need to install anything to use fuzzystrmatch in ApsaraDB RDS for PostgreSQL?
A: No external installation is needed. The `fuzzystrmatch` extension is pre-installed in supported RDS PostgreSQL versions. You only need to enable it in your database using `CREATE EXTENSION fuzzystrmatch;`.

Q: What PostgreSQL versions support the fuzzystrmatch extension in ApsaraDB RDS?
A: The extension is available in ApsaraDB RDS for PostgreSQL 10 and later. Confirm your instance version in the Alibaba Cloud console.

Q: Can I use these functions in read-only replicas?
A: Yes, once the extension is enabled on the primary instance, all functions are available on read-only replicas since schema changes (like `CREATE EXTENSION`) are replicated.

Q: Are there performance considerations when using levenshtein on large tables?
A: Yes. Levenshtein computations are CPU-intensive. Avoid full-table scans on large datasets; consider limiting searches with filters or using trigram indexes (via the `pg_trgm` extension) for scalable fuzzy search.

Q: What is the difference between `levenshtein` and `levenshtein_less_equal`?
A: `levenshtein_less_equal` stops computation early if the distance exceeds `max_d`, returning `max_d + 1`. This improves performance when you only care about strings within a small edit distance.