---
name: rds-account
description: |
  This skill covers the ApsaraDB RDS Account Management API, enabling developers to programmatically manage database accounts on Alibaba Cloud RDS instances. It supports operations such as creating, deleting, locking, unlocking, and resetting passwords for database accounts, as well as granting and revoking database permissions and modifying account descriptions. All operations are synchronous RESTful API calls using standard Alibaba Cloud authentication. Use this skill when working with RDS account lifecycle and access control via code or automation.
  Trigger: API, SDK, 代码, code, 编程, programming, 调用, 接口, account, database account, user account, permission, privilege, grant, revoke, reset password, lock account, unlock account, create account, delete account, 账号管理, 数据库账号, 权限管理
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [管理数据库账号与权限](../../intent/rds-manage-accounts/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# ApsaraDB RDS 账号管理 (Account Management)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 创建数据库账号 (Create Database Account) | 同步 | Create a new database account for accessing RDS instances. |
| 删除账号 (Delete Account) | 同步 | Remove a database account from an RDS instance. |
| 授权账号权限 (Grant Account Privilege) | 同步 | Grant specific database permissions to a database account. |
| 撤销数据库权限 (Revoke Database Permissions) | 同步 | Remove database access permissions from a database account. |
| 重置账号密码 (Reset Database Account Password) | 同步 | Change the password for a database account. |
| 锁定账号 (Lock Account) | 同步 | Temporarily disable a database account to prevent access. |
| 解锁账号 (Unlock Account) | 同步 | Restore access to a previously locked database account. |
| 修改账号描述 (Modify Account Description) | 同步 | Update the description field for a database account. |
| 查询账号列表 (Query Accounts) | 同步 | List all database accounts associated with an RDS instance. |

## API 调用模式

### 认证方式
The primary authentication method is **AccessKey-based signature authentication** (commonly referred to as "bearer token" in Alibaba Cloud documentation context). All requests must include signed common request parameters.

- Use the `Authorization` header implicitly via SDKs, or sign requests manually using your AccessKey ID and Secret.
- Store credentials in environment variables: `ALIBABA_CLOUD_ACCESS_KEY_ID` and `ALIBABA_CLOUD_ACCESS_KEY_SECRET`.
- While RAM roles and STS tokens are supported for advanced scenarios, AccessKey authentication is recommended for most programmatic use cases.

### 服务端点 (Endpoint)
All account management APIs use the same global endpoint pattern:

- Base URL: `https://rds.aliyuncs.com`
- This is a **global endpoint** — it automatically routes to the appropriate region based on the `DBInstanceId` provided in the request.
- Common regions include: `cn-hangzhou`, `cn-shanghai`, `cn-beijing`

> Note: Despite being a global endpoint, the RDS instance itself must be in a specific region, and the `DBInstanceId` encodes that region.

### 同步调用模式
All account management operations follow a **synchronous** request-response pattern:

1. Send an HTTP GET or POST request to `https://rds.aliyuncs.com/` with:
   - Required action-specific parameters (e.g., `Action=CreateAccount`)
   - Common request parameters (including signature)
2. The server processes the request immediately.
3. On success, returns a `200 OK` response with a JSON or XML body containing a `RequestId`.
4. On failure, returns an error code and message (e.g., `InvalidInstanceStatus`, `InvalidAccountName`).

No polling or async handling is required — the operation completes before the response is sent.

## 参数参考

### 创建数据库账号 (Create Database Account)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| Action | String | 是 | The operation to perform. Set the value to `CreateAccount`. |
| DBInstanceId | String | 是 | The instance ID. |
| AccountName | String | 是 | Account name. Must be unique, start with a letter, end with letter/digit, contain only lowercase letters, digits, underscores. Length varies by engine (e.g., MySQL 8.0: 2-32 chars). |
| AccountPassword | String | 是 | Password (8-32 chars, with at least 3 of: uppercase, lowercase, digits, special chars like `!@#$%^&*()_+-=`). |
| AccountDescription | String | 否 | Description (2-256 chars, starts with letter/Chinese char, no `http://` prefix). |
| AccountType | String | 否 | Account type: `Normal` (default) or `Super`. |

### 授权账号权限 (Grant Account Privilege)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| Action | String | 是 | Set to `GrantAccountPrivilege`. |
| DBInstanceId | String | 是 | The instance ID. |
| AccountName | String | 是 | The account name. |
| DBName | String | 是 | Database name(s), comma-separated if multiple. |
| AccountPrivilege | String | 是 | Permission level: `ReadWrite`, `ReadOnly`, `DDLOnly`, `DMLOnly`, or `DBOwner` (engine-dependent). |

### 重置账号密码 (Reset Database Account Password)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| Action | String | 是 | Set to `ResetAccountPassword`. |
| DBInstanceId | String | 是 | The instance ID. |
| AccountName | String | 是 | The account name. |
| AccountPassword | String | 是 | New password (8-32 chars, meets complexity requirements). |

### 查询账号列表 (Query Accounts)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| Action | String | 是 | Set to `DescribeAccounts`. |
| DBInstanceId | String | 是 | The instance ID. |
| AccountName | String | 否 | Filter by specific account name. |
| PageSize | Integer | 否 | Entries per page (30–100, default: 30). |
| PageNumber | Integer | 否 | Page number (starts at 1, default: 1). |

## 代码示例

### Create Database Account - Bash - Global

```bash
curl -X GET "https://rds.aliyuncs.com/?Action=CreateAccount&DBInstanceId=rm-uf6wjk5xxxxxxx&AccountName=test1&AccountPassword=Test123456&<Common request parameters>"
```

### Delete Account - Bash - Global

```bash
curl -X POST "https://rds.aliyuncs.com/" \
  --data-urlencode "Action=DeleteAccount" \
  --data-urlencode "DBInstanceId=rm-uf6wjk5xxxxxxx" \
  --data-urlencode "AccountName=test1" \
  --data-urlencode "<Common request parameters>"
```

### Grant Account Privilege - Bash - Global

```bash
curl -X GET "https://rds.aliyuncs.com/?Action=GrantAccountPrivilege&DBInstanceId=rm-uf6wjk5xxxxxxxxxx&AccountName=test1&DBName=testDB1&AccountPrivilege=ReadWrite&<Common request parameters>"
```

### Reset Account Password - JSON Response - Global

```json
{
  "RequestId": "D4D4BE8A-DD46-440A-BFCD-EE31DA81C9DD"
}
```

### Lock Account - Bash - Global

```bash
curl -X GET "https://rds.aliyuncs.com/?Action=LockAccount&AccountName=testaccount&DBInstanceId=pgm-bpxxxxx&<Common request parameters>"
```

### Unlock Account - XML Response - Global

```xml
<UnlockAccountResponse>
  <RequestId>AA65190D-852A-4C9B-88DA-E92698CAA350</RequestId>
</UnlockAccountResponse>
```

### Query Accounts - Bash - Global

```bash
curl -X GET "https://rds.aliyuncs.com/?Action=DescribeAccounts&DBInstanceId=rm-uf6wjk5xxxxxxx&<Common request parameters>"
```

### Modify Account Description - Bash - Global

```bash
curl -X POST "https://rds.aliyuncs.com/" \
  --data-urlencode "Action=ModifyAccountDescription" \
  --data-urlencode "AccountDescription=Test account A" \
  --data-urlencode "AccountName=test1" \
  --data-urlencode "DBInstanceId=rm-uf6wjk5xxxxxxxxxx" \
  --data-urlencode "<Common request parameters>"
```

## 常见问题

Q: What authentication method should I use for RDS account management APIs?
A: Use AccessKey-based signature authentication. Provide your `ALIBABA_CLOUD_ACCESS_KEY_ID` and `ALIBABA_CLOUD_ACCESS_KEY_SECRET` to sign requests. Most Alibaba Cloud SDKs handle signing automatically when these environment variables are set.

Q: Can I use these APIs with any RDS database engine?
A: Most operations support MySQL, MariaDB, PostgreSQL, and SQL Server, but some features have engine-specific limitations. For example, `LockAccount` and `UnlockAccount` are only available for ApsaraDB RDS for PostgreSQL with cloud disks. Always check engine compatibility in the official documentation.

Q: Why am I getting an "InvalidInstanceStatus" error?
A: The RDS instance must be in the **Running** state to perform account management operations. Ensure the instance is active and not in a transitional state (e.g., starting, restarting, or upgrading).

Q: How do I handle pagination when querying accounts?
A: Use the `PageSize` (30–100) and `PageNumber` (≥1) parameters in the `DescribeAccounts` request. Iterate through pages until the returned account list is smaller than `PageSize`.

Q: Are account names case-sensitive?
A: Yes, but account names must be in **lowercase letters** only (along with digits and underscores). Uppercase letters are not allowed in `AccountName`.