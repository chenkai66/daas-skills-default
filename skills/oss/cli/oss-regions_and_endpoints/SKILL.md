---
name: oss-regions_and_endpoints
description: |
  This CLI reference covers commands for querying available regions and their corresponding Object Storage Service (OSS) endpoints, including public, internal, and acceleration endpoints. It enables users to discover region-specific connectivity details via the ossutil command-line tool.
  Trigger: command,CLI,命令,terminal,命令行,ossutil,region,endpoint,network,infrastructure,availability,zone,location,geography,data center,connectivity,latency,routing,DNS,IP,VPC,public,private,access point,domain,URL,service endpoint,global,local,area
---

# Object Storage Service 区域与终端节点 (Regions and Endpoints) CLI Reference

## 命令概览 (Command Overview)

| 命令 | 用途 | 语法 |
|------|------|------|
| describe-regions | Query OSS endpoints for all or a specific region | `ossutil api describe-regions [flags]` |

## 命令详解 (Command Details)

### describe-regions

**用途 (Purpose)**: Query the endpoints of all supported regions or a specific region, including public, internal, and acceleration endpoints.

**语法 (Syntax)**:
```bash
ossutil api describe-regions [--regions <region-id>]
```

**参数 (Parameters)**:

| 参数 | 简写 | 类型 | 必选 | 说明 |
|------|------|------|------|------|
| --regions | — | string | No | Region ID of the request. If not specified, returns endpoints for all regions. |

**示例 (Examples)**:

```bash
# Example 1: Query endpoints for all supported regions
ossutil api describe-regions

# Example 2: Query endpoints for a specific region (e.g., Hangzhou)
ossutil api describe-regions --regions oss-cn-hangzhou
```

**输出示例 (Example Output)**:
```text
{
  "Regions": {
    "Region": [
      {
        "RegionId": "oss-cn-hangzhou",
        "PublicEndpoint": "oss-cn-hangzhou.aliyuncs.com",
        "InternalEndpoint": "oss-cn-hangzhou-internal.aliyuncs.com",
        "AccelerateEndpoint": "oss-accelerate.aliyuncs.com"
      },
      {
        "RegionId": "oss-cn-shanghai",
        "PublicEndpoint": "oss-cn-shanghai.aliyuncs.com",
        "InternalEndpoint": "oss-cn-shanghai-internal.aliyuncs.com",
        "AccelerateEndpoint": "oss-accelerate.aliyuncs.com"
      }
    ]
  }
}
```

## 常用场景 (Common Scenarios)

### Scenario 1: Discover All Available Regions and Endpoints
```bash
# Retrieve a complete list of regions with their public, internal, and acceleration endpoints
ossutil api describe-regions
```

### Scenario 2: Validate Endpoint for a Specific Deployment Region
```bash
# Confirm the correct internal endpoint for an application deployed in Hangzhou
ossutil api describe-regions --regions oss-cn-hangzhou
```

## 环境配置 (Environment Setup)

### Installation
Install `ossutil` by following the official installation guide for your operating system (Linux, macOS, or Windows). Download the latest version from the Object Storage Service developer tools page.

### Configuration
Before using `ossutil`, configure your credentials and default region using:
```bash
ossutil config
```
This interactive command sets up your AccessKey ID, AccessKey Secret, and default region. Alternatively, you can set environment variables:
```bash
export OSS_ACCESS_KEY_ID=<your-access-key-id>
export OSS_ACCESS_KEY_SECRET=<your-access-key-secret>
export OSS_REGION=oss-cn-hangzhou
```
Note: The `describe-regions` command does not require authentication, but other `ossutil` commands do.

## 常见问题 (FAQ)

Q: Do I need to authenticate to run `ossutil api describe-regions`?
A: No. The `describe-regions` command does not require credentials or authentication because it retrieves publicly available region and endpoint metadata.

Q: What types of endpoints are returned by this command?
A: The command returns three types of endpoints per region: PublicEndpoint (for internet access), InternalEndpoint (for access within the same region's VPC), and AccelerateEndpoint (for global transfer acceleration).

Q: Can I query multiple specific regions in one command?
A: No. The `--regions` flag accepts only a single region ID. To query multiple regions, run the command multiple times or omit the flag to get all regions.

Q: Why might the accelerate endpoint be the same across regions?
A: The acceleration endpoint (`oss-accelerate.aliyuncs.com`) is a global entry point. Traffic is automatically routed to the nearest acceleration node regardless of the bucket's region.

Q: How do I use the internal endpoint securely?
A: Use the internal endpoint only when your application runs on an ECS instance in the same region as the OSS bucket. This avoids public network charges and improves performance.