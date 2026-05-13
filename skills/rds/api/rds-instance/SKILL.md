---
name: rds-instance
description: |
  This skill covers the ApsaraDB RDS Instance Management API, enabling developers to programmatically create, configure, query, modify, restart, migrate, renew, change billing, and release RDS database instances. It supports all major relational database engines (MySQL, PostgreSQL, SQL Server, MariaDB) and includes operations for instance lifecycle management, specification changes, network configuration, and resource cleanup. Use this skill when working with RDS infrastructure automation, provisioning scripts, or cloud management tools.
  Trigger: API, SDK, 代码, code, 编程, programming, 调用, 接口, instance, create instance, delete instance, modify instance, query instance, RDS API, database instance, manage instance, configure instance, instance lifecycle, instance specification, instance topology
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [管理数据库实例](../../intent/rds-manage-instance/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# ApsaraDB RDS 实例管理 (Instance Management)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 创建RDS实例 (Create RDS Instance) | 同步 | Create a new ApsaraDB RDS instance with specified configurations. |
| 修改实例规格 (Modify Instance Specifications) | 同步 | Change the specifications of an existing RDS instance such as CPU, memory, or storage. |
| 重启实例 (Restart Instance) | 同步 | Restart an ApsaraDB RDS instance to apply changes or recover from issues. |
| 释放实例 (Release Instance) | 同步 | Permanently delete and release an RDS instance and its associated resources. |
| 跨可用区迁移实例 (Migrate Instance Across Zones) | 同步 | Move an RDS instance from one availability zone to another within the same region. |
| 变更计费方式 (Change Billing Method) | 同步 | Switch between subscription and pay-as-you-go billing methods for an RDS instance. |
| 续费实例 (Renew Instance) | 同步 | Manually renew a subscription-based RDS instance before expiration. |
| 查询实例详情 (Query Instance Details) | 同步 | Retrieve detailed information about a specific RDS instance including status, configuration, and endpoints. |
| 查询实例列表 (Query Instances) | 同步 | List all RDS instances in your account with filtering options. |
| 管理RDS实例 (Manage RDS Instance) | 同步 | Perform general instance management operations like listing, describing, and managing RDS instances. |

## API 调用模式

### 认证方式
The primary authentication method is **AccessKey-based signature authentication** using Alibaba Cloud's RPC-style signing process.

- Include these parameters in every request:
  - `AccessKeyId`: Your Alibaba Cloud AccessKey ID
  - `SignatureMethod`: Set to `HMAC-SHA1`
  - `SignatureVersion`: Set to `1.0`
  - `Timestamp`: Current UTC time in ISO 8601 format (e.g., `2023-07-28T17:28:32Z`)
  - `SignatureNonce`: A unique random string per request
  - `Signature`: The computed HMAC-SHA1 signature

- Store credentials in environment variables:
  - `ALIBABA_CLOUD_ACCESS_KEY_ID`
  - `ALIBABA_CLOUD_ACCESS_KEY_SECRET`

> **Note**: While bearer token authentication is mentioned in some docs, the actual RDS API examples consistently use AccessKey signature authentication. Use the official Alibaba Cloud SDKs (e.g., `aliyunsdkcore`) which handle signing automatically.

### 服务端点 (Endpoint)
All RDS Instance Management APIs use a single global endpoint:

- Base URL: `https://rds.aliyuncs.com/`

This endpoint is **region-agnostic** — you specify the target region using the `RegionId` parameter in each request (e.g., `cn-hangzhou`, `cn-shanghai`, `cn-beijing`).

Common region IDs:
- `cn-hangzhou` (China Hangzhou)
- `cn-shanghai` (China Shanghai)
- `cn-beijing` (China Beijing)

### 同步调用模式
All RDS Instance Management operations follow a **synchronous request-response pattern**:

1. **Construct the request**: Send a POST or GET request to `https://rds.aliyuncs.com/` with:
   - Required action parameter (e.g., `Action=CreateDBInstance`)
   - All operation-specific parameters
   - Common authentication parameters

2. **Sign the request**: Compute the `Signature` using HMAC-SHA1 over the canonical request string

3. **Send and receive**: The API returns an immediate JSON or XML response with:
   - `RequestId`: Unique identifier for troubleshooting
   - Operation-specific result data (e.g., `DBInstanceId`, `OrderId`)
   - Error details if the request fails

4. **Handle responses**: Check the HTTP status code (200 = success) and parse the response body. No polling is required since all operations are synchronous.

> **Important**: Despite some operations (like instance creation) taking minutes to complete internally, the API itself returns immediately with a success/failure status. The actual resource provisioning happens asynchronously on the backend, but the API call is synchronous.

## 参数参考

### 创建RDS实例 (CreateDBInstance)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| Action | String | true | The required parameter. Set the value to CreateDBInstance. |
| RegionId | String | true | The region ID. You can call the DescribeRegions operation to query the available regions. |
| Engine | String | true | The database type. Valid values: MySQL, SQLServer, PostgreSQL, MariaDB. To create a serverless instance, set this parameter to MySQL. |
| EngineVersion | String | true | The database engine version. Valid values vary by engine type. To create a serverless instance, set this parameter to 8.0. |
| DBInstanceClass | String | true | The instance type. For more information, see Primary instance types. To create a serverless instance, set this parameter to mysql.n2.serverless.1c. |
| DBInstanceStorage | Integer | true | The storage capacity of the instance. Unit: GB. The storage capacity increases in increments of 5 GB. |
| DBInstanceNetType | String | true | The network connectivity type of the instance. Valid values: Internet (public network connection), Intranet (internal network connection). |
| PayType | String | true | The billing method of the instance. Valid values: Postpaid (pay-as-you-go), Prepaid (subscription), Serverless (serverless). This billing method is supported only for MySQL instances. |
| SecurityIPList | String | true | The IP address whitelist of the instance. Separate multiple IP addresses with commas (,). Each entry must be unique. You can specify up to 1,000 entries. |
| DBInstanceStorageType | String | true | The storage class of the instance. Valid values: local_ssd (local SSD), cloud_ssd (standard SSD), cloud_essd (PL1 ESSD), cloud_essd2 (PL2 ESSD), cloud_essd3 (PL3 ESSD). |
| DBInstanceDescription | String | false | The name of the instance. The name must be 2 to 255 characters in length. It must start with a Chinese character or a letter and can contain digits, Chinese characters, letters, underscores (_), and hyphens (-). |
| ZoneId | String | false | The zone ID of the primary node. If you specify a VPC and a vSwitch, you must set this parameter to the zone ID of the vSwitch. |
| VPCId | String | false | The VPC ID. This parameter takes effect only when you set InstanceNetworkType to VPC. |
| VSwitchId | String | false | The virtual switch ID. The vSwitch must be in the same zone as the one specified by ZoneId. |
| StorageAutoScale | String | false | The switch for automatic storage expansion. Valid values: Enable, Disable. |
| Tag.N.Key | String | false | The tag key. Specify this parameter to attach a tag to the instance. |
| Tag.N.Value | String | false | The tag value that corresponds to the tag key. |

### 修改实例规格 (ModifyDBInstanceSpec)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| Action | String | true | The operation that you want to perform. Set the value to ModifyDBInstanceSpec. |
| DBInstanceId | String | true | The ID of the instance. |
| PayType | String | true | The billing method of the instance. Valid values: Postpaid (pay-as-you-go) and Prepaid (subscription). |
| DBInstanceClass | String | false | The new instance type of the instance. |
| DBInstanceStorage | Integer | false | The new storage capacity of the instance. Unit: GB. |
| EffectiveTime | String | false | The time when you want the change to take effect. Valid values: Immediate, MaintainTime. |
| Direction | String | false | The type of the change. Valid values: Up (upgrade), Down (downgrade), TempUpgrade (elastic specification change). |
| ServerlessConfiguration | Object | false | Configuration for changing specifications of an RDS MySQL Serverless instance. |

### 查询实例详情 (DescribeDBInstanceAttribute)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| Action | String | true | The operation that you want to perform. Set the value to DescribeDBInstanceAttribute. |
| DBInstanceId | String | true | The ID of the instance. You can specify up to 30 instance IDs in a single request. |
| Expired | String | false | Specifies whether the instance expires. Valid values: True, False. |

### 查询实例列表 (DescribeDBInstances)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| Action | String | true | The operation that you want to perform. Set the value to DescribeDBInstances. |
| RegionId | String | true | The ID of the region in which the instances reside. |
| Engine | String | false | The database engine. Valid values: MySQL, SQLServer, PostgreSQL, MariaDB. |
| DBInstanceStatus | String | false | The status of the instances. |
| PageSize | Integer | false | The number of entries to return on each page. Valid values: 1 to 100. Default: 30. |
| PageNumber | Integer | false | The number of the page to return. Default: 1. |
| Tags | String | false | The tags added to the instance in JSON format: {"key1":"value1","key2":"value2"...}. |
| NextToken | String | false | The token used to display the next page for pagination. |
| MaxResults | Integer | false | Alternative pagination parameter (1-100). Overrides PageSize/PageNumber. |

## 代码示例

### Create RDS Instance - Python - cn-hangzhou

```python
import json
from aliyunsdkcore.client import AcsClient
from aliyunsdkrds.request.v20140815.CreateDBInstanceRequest import CreateDBInstanceRequest

# Initialize the client
client = AcsClient(
    '<your-access-key-id>',
    '<your-access-key-secret>',
    'cn-hangzhou'
)

# Create the request
request = CreateDBInstanceRequest()
request.set_Action('CreateDBInstance')
request.set_Engine('MySQL')
request.set_EngineVersion('5.7')
request.set_DBInstanceClass('rds.mysql.s1.small')
request.set_DBInstanceStorage(100)
request.set_DBInstanceNetType('Internet')
request.set_PayType('Postpaid')
request.set_DBInstanceDescription('test_database')
request.set_SecurityIPList('10.10.XX.XX/24')
request.set_DryRun(False)

# Send the request
response = client.do_action_with_exception(request)
print(json.loads(response))
```

### Create RDS Instance - Bash - All Regions

```bash
curl -X POST https://rds.aliyuncs.com/ \
-H 'Content-Type: application/x-www-form-urlencoded' \
-d 'Action=CreateDBInstance' \
-d 'RegionId=cn-hangzhou' \
-d 'Engine=MySQL' \
-d 'EngineVersion=5.7' \
-d 'DBInstanceClass=rds.mysql.s1.small' \
-d 'DBInstanceStorage=100' \
-d 'DBInstanceNetType=Internet' \
-d 'PayType=Postpaid' \
-d 'DBInstanceDescription=test_database' \
-d 'SecurityIPList=10.10.XX.XX/24' \
-d 'DryRun=false' \
-d 'AccessKeyId=YOUR_ACCESS_KEY_ID' \
-d 'SignatureMethod=HMAC-SHA1' \
-d 'SignatureVersion=1.0' \
-d 'SignatureNonce=1234567890' \
-d 'Timestamp=2023-07-28T17:28:32Z' \
-d 'Format=JSON' \
-d 'Version=2014-08-15'
```

### Query RDS Instances - Python - All Regions

```python
import requests
import hashlib
import hmac
import base64
import time
import urllib.parse

def sign_request(params, secret_key):
    # Sort parameters alphabetically
    sorted_params = sorted(params.items())
    # Create query string
    query_string = '&'.join([f'{k}={urllib.parse.quote(str(v))}' for k, v in sorted_params])
    # Create string to sign
    string_to_sign = f'GET&{urllib.parse.quote("/")}&{urllib.parse.quote(query_string)}'
    # Sign with HMAC-SHA1
    signature = hmac.new((secret_key + "&").encode('utf-8'), string_to_sign.encode('utf-8'), hashlib.sha1).digest()
    # Base64 encode
    return base64.b64encode(signature).decode('utf-8')

def describe_db_instances(region_id, page_size=30, page_number=1, access_key_id='your-access-key-id', secret_key='your-secret-key'):
    url = "https://rds.aliyuncs.com"
    params = {
        'Action': 'DescribeDBInstances',
        'RegionId': region_id,
        'PageSize': page_size,
        'PageNumber': page_number,
        'AccessKeyId': access_key_id,
        'SignatureMethod': 'HMAC-SHA1',
        'SignatureVersion': '1.0',
        'Timestamp': time.strftime('%Y-%m-%dT%H:%M:%SZ', time.gmtime()),
        'SignatureNonce': '123456'
    }
    
    # Sign the request
    signature = sign_request(params, secret_key)
    params['Signature'] = signature
    
    # Make the request
    response = requests.post(url, data=params)
    return response.json()

# Example usage
result = describe_db_instances(region_id='cn-hangzhou', page_size=30, page_number=1)
print(result)
```

### Restart RDS Instance - Bash - All Regions

```bash
curl -X GET "https://rds.aliyuncs.com/?Action=RestartDBInstance&DBInstanceId=rm-uf6wjk5xxxxxxxxxx&AccessKeyId=YOUR_ACCESS_KEY_ID&SignatureMethod=HMAC-SHA1&SignatureVersion=1.0&Timestamp=2023-07-28T17%3A28%3A32Z&SignatureNonce=1234567890&Format=JSON&Version=2014-08-15&Signature=YOUR_COMPUTED_SIGNATURE"
```

### Change Billing Method - Curl - All Regions

```bash
curl -X GET "https://rds.aliyuncs.com/?Action=TransformDBInstancePayType&DBInstanceId=rm-uf6wjk5xxxxxx&PayType=Prepaid&UsedTime=3&Period=Month&AccessKeyId=YOUR_ACCESS_KEY_ID&SignatureMethod=HMAC-SHA1&SignatureVersion=1.0&Timestamp=2023-07-28T17%3A28%3A32Z&SignatureNonce=1234567890&Format=JSON&Version=2014-08-15&Signature=YOUR_COMPUTED_SIGNATURE"
```

### Query Instance Details - JSON Response - All Regions

```json
{
  "RequestId": "1AD222E9-E606-4A42-BF6D-8A4442913CEF",
  "Items": [
    {
      "DBInstanceId": "rm-uf6wjk5*****",
      "DBInstanceDescription": "Test database",
      "Engine": "MySQL",
      "EngineVersion": "5.5",
      "DBInstanceClass": "rds.mys2.small",
      "DBInstanceMemory": 4096,
      "DBInstanceCPU": "2",
      "DBInstanceStorage": 10,
      "DBInstanceNetType": "Internet",
      "PayType": "Postpaid",
      "DBInstanceStatus": "Running",
      "ConnectionString": "rm-uf6wjk5*****.mysql.rds.aliyuncs.com",
      "Port": "3306",
      "ZoneId": "cn-hangzhou-a",
      "RegionId": "cn-hangzhou ",
      "VpcId": "vpc-*****",
      "VSwitchId": "vsw-*****",
      "SecurityIPList": "192.168.XX.XX/24",
      "MaintainTime": "00:00Z-02:00Z",
      "CreationTime": "2011-05-30T12:11:04Z"
    }
  ]
}
```

## 常见问题

Q: What authentication method should I use for RDS API calls?
A: Use AccessKey-based signature authentication with HMAC-SHA1. The official Alibaba Cloud SDKs (like aliyunsdkcore for Python) handle the complex signing process automatically. Store your credentials in ALIBABA_CLOUD_ACCESS_KEY_ID and ALIBABA_CLOUD_ACCESS_KEY_SECRET environment variables.

Q: Are RDS API operations synchronous or asynchronous?
A: All RDS Instance Management API operations are synchronous from the client perspective — they return an immediate response with success/failure status. However, some operations (like instance creation) may take minutes to complete on the backend. The API doesn't require polling; it returns once the request is accepted or rejected.

Q: How do I handle pagination when querying many RDS instances?
A: Use either PageSize/PageNumber (traditional pagination) or MaxResults/NextToken (token-based pagination). For large result sets, MaxResults/NextToken is recommended as it's more efficient. Set MaxResults to 1-100 and use the NextToken from the response in subsequent requests.

Q: Can I create multiple RDS instances in a single API call?
A: Yes, for MySQL instances you can create 1-20 instances in one call using the Amount parameter (default: 1) with CreateDBInstance. Use CreateStrategy to control batch behavior: Atomicity (all succeed or all fail) or Partial (independent creation).

Q: What regions are supported for RDS instances?
A: RDS is available in all Alibaba Cloud regions. Common regions include cn-hangzhou, cn-shanghai, cn-beijing, cn-shenzhen, ap-southeast-1 (Singapore), and eu-central-1 (Frankfurt). Use DescribeRegions API to get the complete, up-to-date list for your account.