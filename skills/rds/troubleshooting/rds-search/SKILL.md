---
name: rds-search
description: |
  This troubleshooting guide helps users diagnose and resolve common issues with full-text search functionality in ApsaraDB RDS for MySQL. It covers problems related to parameter configuration, index creation and rebuilding, query behavior differences (e.g., LIKE vs MATCH...AGAINST), and token size limitations for both MyISAM and InnoDB tables. The guide provides actionable steps to verify settings, adjust system variables, and validate search results.
  Trigger: 问题,troubleshoot,error,错误,排查,FAQ,诊断,故障,报错,失败,全文搜索,full-text search,MySQL搜索,索引,match,against
---

# ApsaraDB RDS 文本搜索 (Text Search) Troubleshooting Guide

## 问题索引 (Problem Index)

| 问题 | 症状 | 严重程度 | 解决方案概要 |
|------|------|---------|------------|
| Full-text search returns no results for short words | Queries using `MATCH ... AGAINST` return empty result sets for terms shorter than expected | Medium | Adjust `ft_min_word_len` (MyISAM) or `innodb_ft_min_token_size` (InnoDB) and rebuild the index |
| Query expansion returns too few results | `WITH QUERY EXPANSION` yields incomplete matches despite relevant data | Medium | Increase `ft_query_expansion_limit` and rebuild the full-text index |
| Full-text index not working after table changes | Newly inserted or updated rows are not found by full-text queries | High | Rebuild the full-text index using `ALTER TABLE ... DROP KEY` followed by `ADD FULLTEXT KEY` |

## 问题详解 (Problem Details)

### Problem 1: Full-text search returns no results for short words

**症状 (Symptoms)**
- Error message: No explicit error; query returns empty result set
- Behavior: `SELECT * FROM table WHERE MATCH(col) AGAINST('abc')` returns no rows even when `'abc'` exists in the column
- Context: Occurs after inserting short words (e.g., 2–3 characters) into a column with a full-text index on MyISAM or InnoDB tables

**原因 (Root Cause)**
- By default, MySQL ignores words shorter than the minimum token length during indexing:
  - For **MyISAM**: controlled by `ft_min_word_len` (default = 4)
  - For **InnoDB**: controlled by `innodb_ft_min_token_size` (default = 3)
- Words below these thresholds are not indexed, so they cannot be matched by full-text searches.

**解决方案 (Solution)**
1. Check current token length settings:
   ```sql
   SHOW GLOBAL VARIABLES LIKE 'ft_min_word_len';
   SHOW GLOBAL VARIABLES LIKE 'innodb_ft_min_token_size';
   ```
2. If using **MyISAM**, modify `ft_min_word_len` via the RDS console under **Parameter Settings** (requires restart).
3. If using **InnoDB**, modify `innodb_ft_min_token_size` via the RDS console under **Parameter Settings** (requires restart).
4. After changing the parameter, **rebuild the full-text index**:
   ```sql
   -- Replace 'my_table' and 'idx_ft_col' with your table and index names
   ALTER TABLE my_table DROP KEY idx_ft_col;
   ALTER TABLE my_table ADD FULLTEXT KEY idx_ft_col (col);
   ```

**验证 (Verification)**
- Run the same full-text query again:
  ```sql
  SELECT * FROM my_table WHERE MATCH(col) AGAINST('abc');
  ```
- Expected behavior: Rows containing `'abc'` should now appear in the result set.

### Problem 2: Query expansion returns too few results

**症状 (Symptoms)**
- Error message: No explicit error
- Behavior: `SELECT ... MATCH(col) AGAINST('term' WITH QUERY EXPANSION)` returns fewer results than expected
- Context: Occurs when relevant documents exist but are not included due to internal match limits

**原因 (Root Cause)**
- The `ft_query_expansion_limit` parameter (MyISAM only) controls how many top matches are used to expand the query during the second pass of query expansion.
- Default value is 20; if more than 20 relevant rows exist, additional matches may be ignored, reducing recall.

**解决方案 (Solution)**
1. Check current limit:
   ```sql
   SHOW GLOBAL VARIABLES LIKE 'ft_query_expansion_limit';
   ```
2. Increase the value via the RDS console under **Parameter Settings** (e.g., set to 50 or 100). Note: This parameter applies **only to MyISAM tables**.
3. Rebuild the full-text index to ensure consistent behavior:
   ```sql
   ALTER TABLE my_table DROP KEY idx_ft_col;
   ALTER TABLE my_table ADD FULLTEXT KEY idx_ft_col (col);
   ```

**验证 (Verification)**
- Execute a query with query expansion:
  ```sql
  SELECT * FROM my_table WHERE MATCH(col) AGAINST('sunwukong' WITH QUERY EXPANSION);
  ```
- Compare result count before and after the change; more relevant rows should now appear.

### Problem 3: Full-text index not working after table changes

**症状 (Symptoms)**
- Error message: No explicit error
- Behavior: New or updated rows are not returned by full-text searches, even though they contain matching terms
- Context: Common after bulk inserts, updates, or DDL operations on tables with full-text indexes

**原因 (Root Cause)**
- In some cases—especially after parameter changes or inconsistent index states—the full-text index may become stale or incomplete.
- Unlike regular indexes, full-text indexes in MySQL (particularly in older versions or under certain conditions) may not automatically reflect all recent data changes until rebuilt.

**解决方案 (Solution)**
1. Drop and recreate the full-text index:
   ```sql
   -- Example for table 'my_ft_test_01' and column 'name'
   ALTER TABLE my_ft_test_01 DROP KEY idx_ft_name;
   ALTER TABLE my_ft_test_01 ADD FULLTEXT KEY idx_ft_name (name);
   ```
2. Ensure the underlying parameter settings (`ft_min_word_len`, etc.) are appropriate before rebuilding.

**验证 (Verification)**
- Insert a test row with a known searchable term:
  ```sql
  INSERT INTO my_ft_test_01 (name) VALUES ('testsearchword');
  ```
- Query it using full-text search:
  ```sql
  SELECT * FROM my_ft_test_01 WHERE MATCH(name) AGAINST('testsearchword');
  ```
- Expected: The new row appears in results.

## 常见问题 (FAQ)

**Q: How do I check if full-text search is enabled and properly configured?**  
A: Run `SHOW GLOBAL VARIABLES LIKE 'ft_%';` for MyISAM or `SHOW GLOBAL VARIABLES LIKE 'innodb_ft%';` for InnoDB to view current full-text parameters. Also verify that your table has a `FULLTEXT` index using `SHOW CREATE TABLE your_table;`.

**Q: Why does `LIKE '%word%'` work but `MATCH ... AGAINST` does not?**  
A: `LIKE` performs pattern matching on raw strings and doesn’t rely on indexes, while `MATCH ... AGAINST` uses a pre-built full-text index that excludes short words, stop words, or tokens outside the configured size range. Ensure your search term meets the token length requirements and that the index is up to date.

**Q: Do I need to rebuild the full-text index every time I change a parameter like `ft_min_word_len`?**  
A: Yes. Changing token length parameters affects how words are indexed, but existing indexes retain the old tokenization rules. To apply the new settings, you must drop and re-add the full-text index.

**Q: Are there any limitations when using full-text search with InnoDB vs MyISAM?**  
A: Yes. InnoDB supports transactional full-text indexes but has different parameters (`innodb_ft_min_token_size` instead of `ft_min_word_len`) and does not support `ft_query_expansion_limit`. MyISAM offers more tuning options for query expansion but lacks crash recovery and transactions.

**Q: How can I test if my full-text index includes a specific word?**  
A: Use a direct `MATCH ... AGAINST` query with that word in natural language mode. If it returns no results, check the token size settings and consider rebuilding the index. You can also inspect indexed words indirectly by querying against known valid terms and comparing results before/after index rebuilds.