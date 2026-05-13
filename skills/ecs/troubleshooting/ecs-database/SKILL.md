---
name: ecs-database
description: |
  This troubleshooting guide covers common issues encountered during MySQL database management on ECS, including password reset failures, data directory change errors, and permission-related problems. It provides step-by-step solutions for error messages such as "Permission denied", "File './binlog.index' not found", and "Your password does not satisfy the current policy requirements". The guide also addresses MySQL service startup failures and configuration missteps during deployment.
  Trigger: 问题,troubleshoot,错误,error,FAQ,排查,诊断,故障,报错,失败,MySQL,数据库,密码重置,数据目录,权限问题,部署,配置,连接,性能,reset,password,directory,permission,access denied,binlog,index not found,policy requirements
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [在ECS上管理数据库（如MySQL）](../../intent/ecs-manage-ecs/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# ECS 数据库管理 (Database Management) Troubleshooting Guide

## 问题索引 (Problem Index)

| 问题 | 症状 | 严重程度 | 解决方案概要 |
|------|------|---------|------------|
| MySQL密码策略不满足 | Error: `Your password does not satisfy the current policy requirements` | Medium | Set a stronger password or adjust MySQL password policy settings |
| 数据目录权限不足 | Error: `Permission denied` when starting MySQL after changing data directory | High | Fix ownership and permissions of the new data directory |
| Binlog index file missing | Error: `File './binlog.index' not found` after data directory change | High | Reinitialize binlog or restore from backup in correct location |

## 问题详解 (Problem Details)

### Problem 1: MySQL Password Policy Requirements Not Met

**症状 (Symptoms)**
- Error message: `Your password does not satisfy the current policy requirements`
- Behavior: Password reset or user creation fails even with seemingly valid credentials
- Context: Occurs during initial setup, password rotation, or user management in MySQL 5.7+

**原因 (Root Cause)**
- MySQL enforces password validation via the `validate_password` plugin by default
- The provided password lacks required complexity (e.g., missing numbers, special characters, or minimum length)
- Common when using simple passwords like `123456` or `password`

**解决方案 (Solution)**
1. Connect to MySQL as root:
   ```bash
   mysql -u root -p
   ```
2. Check current password policy:
   ```sql
   SHOW VARIABLES LIKE 'validate_password%';
   ```
3. Either:
   - **Option A (Recommended):** Use a compliant password (min 8 chars, mix of letters/numbers/symbols), or
   - **Option B:** Temporarily lower policy (for testing only):
     ```sql
     SET GLOBAL validate_password.policy = LOW;
     SET GLOBAL validate_password.length = 6;
     ```
4. Reset password with compliant value:
   ```sql
   ALTER USER 'root'@'localhost' IDENTIFIED BY 'NewP@ssw0rd!';
   ```

**验证 (Verification)**
- Attempt to log in with the new password:
  ```bash
  mysql -u root -p
  ```
- Expected behavior: Successful login without error

### Problem 2: Permission Denied After Changing MySQL Data Directory

**症状 (Symptoms)**
- Error message: `Permission denied`
- Behavior: MySQL service fails to start after modifying `datadir` in `my.cnf`
- Context: Occurs when moving MySQL data to a new path (e.g., `/mnt/data/mysql`) without proper permissions

**原因 (Root Cause)**
- The MySQL process (typically running as user `mysql`) lacks read/write access to the new data directory
- SELinux or AppArmor may block access if enabled
- Directory ownership is incorrect (not owned by `mysql:mysql`)

**解决方案 (Solution)**
1. Stop MySQL service:
   ```bash
   sudo systemctl stop mysqld
   ```
2. Ensure the new directory exists and copy data:
   ```bash
   sudo mkdir -p /new/data/path
   sudo rsync -av /var/lib/mysql/ /new/data/path/
   ```
3. Fix ownership and permissions:
   ```bash
   sudo chown -R mysql:mysql /new/data/path
   sudo chmod -R 750 /new/data/path
   ```
4. Update `datadir` in `/etc/my.cnf`:
   ```ini
   [mysqld]
   datadir=/new/data/path
   ```
5. If SELinux is enabled, restore context:
   ```bash
   sudo semanage fcontext -a -t mysqld_db_t "/new/data/path(/.*)?"
   sudo restorecon -R /new/data/path
   ```
6. Start MySQL:
   ```bash
   sudo systemctl start mysqld
   ```

**验证 (Verification)**
- Check service status:
  ```bash
  sudo systemctl status mysqld
  ```
- Expected output: `active (running)` with no permission errors in logs (`/var/log/mysqld.log`)

### Problem 3: Binlog Index File Not Found After Data Directory Change

**症状 (Symptoms)**
- Error message: `File './binlog.index' not found`
- Behavior: MySQL fails to start after data directory relocation
- Context: Binary logging is enabled, but the `binlog.index` file is missing or misplaced

**原因 (Root Cause)**
- The `binlog.index` file tracks active binary log files and must reside in the data directory
- During manual data migration, this file may be omitted or placed incorrectly
- MySQL expects it at `datadir/binlog.index` but cannot locate it

**解决方案 (Solution)**
1. Stop MySQL if running:
   ```bash
   sudo systemctl stop mysqld
   ```
2. Navigate to the new data directory:
   ```bash
   cd /new/data/path
   ```
3. Check if binary logs exist (e.g., `binlog.000001`, `binlog.000002`)
4. If binary logs exist but `binlog.index` is missing, recreate it:
   ```bash
   ls binlog.* | grep -E 'binlog\.[0-9]+$' > binlog.index
   sudo chown mysql:mysql binlog.index
   ```
5. If no binary logs are needed (e.g., fresh setup), disable binary logging temporarily in `my.cnf`:
   ```ini
   [mysqld]
   skip-log-bin
   ```
   Then start MySQL, re-enable later if needed.
6. Start MySQL:
   ```bash
   sudo systemctl start mysqld
   ```

**验证 (Verification)**
- Confirm MySQL starts successfully:
  ```bash
  sudo systemctl status mysqld
  ```
- Check that binary logging works (if enabled):
  ```sql
  SHOW BINARY LOGS;
  ```
- Expected: List of binary logs without errors

## 常见问题 (FAQ)

**Q: How do I check if MySQL is running and healthy?**
A: Use `systemctl status mysqld` to check service state. Review `/var/log/mysqld.log` for startup errors. Connect via `mysql -u root -p` and run `SHOW STATUS;` to verify operational metrics.

**Q: What permissions are required for the MySQL data directory?**
A: The data directory must be owned by the `mysql` user and group (`chown -R mysql:mysql`). Directory permissions should be `750`, and file permissions `640`. SELinux contexts must be set to `mysqld_db_t` if SELinux is enforcing.

**Q: How can I reset the root password if I’m locked out?**
A: Stop MySQL, start it with `--skip-grant-tables`, then update the password:
```bash
sudo systemctl stop mysqld
sudo mysqld_safe --skip-grant-tables &
mysql -u root
```
Then in MySQL:
```sql
FLUSH PRIVILEGES;
ALTER USER 'root'@'localhost' IDENTIFIED BY 'new_password';
```
Restart normally afterward.

**Q: Why does changing the data directory cause startup failures?**
A: MySQL requires consistent paths for all data files, including system tables, binary logs, and socket files. Moving only part of the data or misconfiguring `datadir`, `socket`, or `log-bin` paths leads to missing file errors. Always move the entire contents and update all relevant paths in `my.cnf`.

**Q: How do I disable strict password validation temporarily?**
A: Connect as root and run:
```sql
UNINSTALL PLUGIN validate_password;
```
To re-enable later, use:
```sql
INSTALL PLUGIN validate_password SONAME 'validate_password.so';
```
Note: Only do this in non-production environments.