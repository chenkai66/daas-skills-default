---
name: oss-object-property
description: |
  This CLI reference covers commands for managing object retention policies and other object properties in Object Storage Service, including setting compliance-mode retention, expiration dates, ACLs, storage classes, metadata, and tags. It provides syntax, parameters, and examples for ossutil commands related to immutable object storage and property management.
  Trigger: command,CLI,命令,terminal,命令行,ossutil,object,property,retention,policy,WORM,immutable,lock,governance,compliance,legal hold,expiration,duration,time,date,set,configure,modify,update,metadata,custom,user-defined,attribute,tag,label
---

# Object Storage Service 对象保留策略 (Object Retention) CLI Reference

## 命令概览 (Command Overview)

| 命令 | 用途 | 语法 |
|------|------|------|
| `ossutil api put-object-retention` | Set object-level retention policy for compliance or governance | `ossutil api put-object-retention [flags]` |
| `ossutil set-props` | Set object properties such as ACL, storage class, metadata, and tags | `ossutil set-props <oss://bucket/object> [flags]` |

## 命令详解 (Command Details)

### ossutil api put-object-retention

**用途 (Purpose)**: Sets an object retention policy to make an object immutable for a specified duration, supporting compliance and governance use cases.

**语法 (Syntax)**:
```bash
ossutil api put-object-retention --bucket <bucket> --key <object-key> --retention <policy> [--version-id <id>]
```

**参数 (Parameters)**:

| 参数 | 简写 | 类型 | 必选 | 说明 |
|------|------|------|------|------|
| --bucket | — | string | Yes | The bucket name. |
| --key | — | string | Yes | The full path of the object. |
| --retention | — | string | Yes | The retention policy configuration, provided as a file path (e.g., `file://retention.json`) or inline JSON/XML string. |
| --version-id | — | string | No | The version ID of the object. If omitted, applies to the current version. |

**示例 (Examples)**:

```bash
# Example 1: Set retention using an XML file
ossutil api put-object-retention --bucket examplebucket --key exampleobject --retention file://retention.xml

# Example 2: Set retention using a JSON file
ossutil api put-object-retention --bucket examplebucket --key exampleobject --retention file://retention.json

# Example 3: Set retention with inline JSON (COMPLIANCE mode until 2026-12-31)
ossutil api put-object-retention --bucket examplebucket --key exampleobject --retention "{\"Mode\":\"COMPLIANCE\",\"RetainUntilDate\":\"2026-12-31T00:00:00.000Z\"}"
```

**输出示例 (Example Output)**:
```text
Succeed: Total num: 1, OK num: 1.
```

### ossutil set-props

**用途 (Purpose)**: Modifies object properties including access control list (ACL), storage class, user-defined metadata, and tagging.

**语法 (Syntax)**:
```bash
ossutil set-props <oss://bucket/object> [--acl <value>] [--storage-class <class>] [--metadata <key=value>] [--tagging <key=value>] [-r, --recursive] [other flags]
```

**参数 (Parameters)**:

| 参数 | 简写 | 类型 | 必选 | 说明 |
|------|------|------|------|------|
| --acl | — | string | Yes* | The ACL of the object. Valid values: `private`, `public-read`, `public-read-write`, `default`. (*Required if no other property is set) |
| --storage-class | — | string | No | Storage class: `Standard`, `IA`, `Archive`, `ColdArchive`, `DeepColdArchive`. |
| --metadata | — | strings | No | User metadata in `key=value` format. Multiple entries allowed. |
| --tagging | — | strings | No | Object tags in `key=value` format. Multiple entries allowed. |
| -r, --recursive | -r | / | No | Apply recursively to all objects under a prefix. |

**示例 (Examples)**:

```bash
# Example 1: Set object ACL to private
ossutil set-props oss://examplebucket/exampleobject.txt --acl private

# Example 2: Change storage class to Archive
ossutil set-props oss://examplebucket/exampleobject.txt --storage-class Archive

# Example 3: Update content-type and metadata recursively for .txt files
ossutil set-props oss://bucket/prefix --content-type text/plain --include "*.txt" --metadata-directive update -r

# Example 4: Add a tag to an object
ossutil set-props oss://examplebucket/exampleobject.txt --tagging tag1=value1 --tagging-directive update
```

**输出示例 (Example Output)**:
```text
Succeed: Total num: 1, OK num: 1.
```

## 常用场景 (Common Scenarios)

### Scenario 1: Enforce Legal Hold with Compliance Retention
```bash
# Step 1: Define a retention policy in JSON (e.g., retention.json)
# {
#   "Mode": "COMPLIANCE",
#   "RetainUntilDate": "2027-01-01T00:00:00.000Z"
# }

# Step 2: Apply the retention policy to a critical legal document
ossutil api put-object-retention --bucket legal-docs-bucket --key contracts/nda_2024.pdf --retention file://retention.json
```

### Scenario 2: Bulk Update Object Properties for Archival
```bash
# Step 1: Change storage class to Archive and add archival tags for all logs
ossutil set-props oss://logs-bucket/2023/ --storage-class Archive --tagging retention=compliance --tagging environment=prod -r

# Step 2: Verify by listing object metadata (not shown here, but can be done via get-meta or ls -m)
```

## 环境配置 (Environment Setup)

### Installation
Install `ossutil` by downloading the latest version from the official Object Storage Service documentation site. Follow platform-specific instructions for Linux, macOS, or Windows.

### Configuration
Configure credentials and endpoint using the `ossutil config` command or by setting environment variables:

```bash
# Interactive configuration
ossutil config

# Or set environment variables
export OSS_ACCESS_KEY_ID=<your-access-key-id>
export OSS_ACCESS_KEY_SECRET=<your-access-key-secret>
export OSS_ENDPOINT=<region-endpoint>
```

Ensure the user has the following permissions:
- `oss:PutObjectRetention` for retention operations
- `oss:PutObjectAcl`, `oss:PutObjectTagging`, etc., for property updates

## 常见问题 (FAQ)

Q: How do I configure credentials for ossutil?
A: Run `ossutil config` to interactively set your AccessKey ID, AccessKey Secret, and endpoint. Alternatively, use environment variables (`OSS_ACCESS_KEY_ID`, `OSS_ACCESS_KEY_SECRET`, `OSS_ENDPOINT`).

Q: What is the difference between COMPLIANCE and GOVERNANCE retention modes?
A: In COMPLIANCE mode, no user—including root—can delete or modify the object until the retention period expires. In GOVERNANCE mode, users with specific permissions (e.g., `oss:BypassGovernanceRetention`) can override the policy.

Q: Can I apply retention to an object that doesn’t exist?
A: No. The object must already exist in a bucket that has Object WORM (Write Once Read Many) enabled. Attempting to set retention on a non-existent object will result in an error.

Q: How do I verify that a retention policy was applied successfully?
A: Use the corresponding API (e.g., `get-object-retention` via `ossutil api`) or check object immutability by attempting to delete or overwrite it—operations should fail during the retention period.

Q: Does `set-props` support batch operations?
A: Yes. Use the `-r` (recursive) flag with a prefix (e.g., `oss://bucket/logs/`) or provide a list file (e.g., `list://objects.txt`) to apply properties to multiple objects.