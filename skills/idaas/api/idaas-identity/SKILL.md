---
name: idaas-identity
description: |
  This skill covers the IDaaS (Identity as a Service) Identity Management API for Alibaba Cloud.
  It enables developers to programmatically manage cloud accounts, applications, users, groups,
  roles, authentication sources, brands, custom fields, and provisioning configurations.
  The APIs support operations like create, delete, update, get, list, enable, disable,
  authorize, and configure across various identity management resources.
  Authentication is typically done via Bearer tokens with instance-level scoping.
  Trigger keywords include both English and Chinese terms for identity management concepts.
  Trigger: API, CSV, SDK, account, add user, attribute, brand, bulk import, cloud account, code, create, credential, custom field, delete, disable, enable, extension, file import, generate, get, group, identity, list, management, member, membership, organization, profile, programming, remove user, role, schema, template, update, upload, user, user group, 代码, 接口, 编程, 调用
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是以下路径选择 skill 的一种实现路径。如果你不确定该用哪条路径，先查看对应的 routing skill：

> - [管理应用访问权限](../../intent/idaas-manage-access/SKILL.md)
> - [排查认证相关问题](../../intent/idaas-troubleshoot-issues/SKILL.md)


# IDaaS 身份管理 (Identity Management)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 管理云账号 (Manage Cloud Account) | 同步 | Create, delete, update, and retrieve cloud account information. |
| 管理应用高级配置 (Manage Application Advanced Configuration) | 同步 | Get and update advanced configuration settings for applications. |
| 管理客户端密钥 (Manage Client Secret) | 同步 | Create, delete, enable, disable, list, and obtain application client secrets. |
| 管理应用账号 (Manage Application Account) | 同步 | Add, remove, and list application accounts for users. |
| 管理应用令牌 (Manage Application Token) | 同步 | Create, delete, enable, disable, list, and obtain application tokens. |
| 管理联合凭证 (Manage Federated Credential) | 同步 | Create, delete, enable, disable, get, list, and update federated credentials for applications. |
| 授权应用 (Authorize Application) | 同步 | Authorize or revoke applications for users, groups, and organizational units. |
| 管理应用角色 (Manage Application Role) | 同步 | Create, delete, get, list, and update application roles. |
| 管理应用 (Manage Application) | 同步 | Create, delete, enable, disable, get, list, and update applications and their basic information. |
| 管理应用自动分配 (Manage Application Provisioning) | 同步 | Enable, disable, configure, and manage application provisioning settings and scope. |
| 管理单点登录 (Manage Single Sign-On) | 同步 | Enable, disable, get, and set SSO configuration for applications. |
| 管理认证源 (Manage Authentication Source) | 同步 | Enable and disable internal authentication sources. |
| 管理WebAuthn认证器 (Manage WebAuthn Authenticator) | 同步 | Delete WebAuthn authenticators and configure WebAuthn settings. |
| 管理TOTP认证器 (Manage TOTP Authenticator) | 同步 | Unbind TOTP authenticators from user accounts. |
| 管理品牌 (Manage Brand) | 同步 | Create, delete, enable, disable, get, list, and update brand configurations. |
| 管理云账号角色 (Manage Cloud Account Role) | 同步 | Create and delete roles associated with cloud accounts. |
| 管理用户账号 (Manage User Account) | 同步 | Perform management operations on user accounts. |
| 管理用户组 (Manage Group) | 同步 | 创建、删除、更新、获取和列出用户组及其描述。 |
| 管理组成员 (Manage Group Members) | 同步 | 向组中添加用户、从组中移除用户，以及列出组内用户或用户所属的组。 |
| 管理自定义字段 (Manage Custom Field) | 同步 | 创建、删除、启用、禁用和获取自定义字段信息。 |
| 生成文件导入工件 (Generate File Import Artifacts) | 同步 | 生成文件导入模板和上传凭证，用于批量导入数据。 |

## API 调用模式

### 认证方式
The primary authentication method for IDaaS Identity Management APIs is Bearer token authentication.

- Use the header: `Authorization: Bearer <your_api_key>`
- Store your credential in the environment variable: `ALIBABA_CLOUD_ACCESS_TOKEN`

### 服务端点 (Endpoint)
The IDaaS Identity Management APIs use region-specific endpoints with the following pattern:

`https://api.aliyun.com/api/Eiam/2021-12-01/{Action}` (for China regions)
`https://api.alibabacloud.com/api/Eiam/2021-12-01/{Action}` (for international regions)

Common regions include:
- cn-hangzhou
- cn-shanghai
- cn-beijing

### 同步调用模式
All APIs in the IDaaS Identity Management domain follow a synchronous calling pattern:

1. Make an HTTP request (typically POST, sometimes GET) to the appropriate endpoint
2. Include required headers, especially the Authorization header with your Bearer token
3. Provide required parameters in the request body (for POST) or query string (for GET)
4. Receive an immediate JSON response with the operation result
5. Handle the response, which typically includes a RequestId and operation-specific data

For POST requests, set the Content-Type header to `application/json`.
For GET requests, parameters are passed as query string parameters.

## 参数参考

### 管理云账号 (Manage Cloud Account)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| InstanceId | string | true | The ID of the instance. |
| CloudAccountName | string | false | The name of the cloud account. |
| CloudAccountVendorType | string | true | The type of the cloud account. Valid value: alibaba_cloud: Alibaba Cloud |
| CloudAccountExternalId | string | true | The external unique ID of the cloud account. |
| CloudAccountProviderName | string | false | The name of the identity provider. |
| Description | string | false | The description of the cloud account. |
| ClientToken | string | true | A client token that is used to ensure the idempotence of the request. You can use the client to generate a token, but you must make sure that the token is unique among different requests. The token can contain only ASCII characters and cannot exceed 64 characters in length. |

### 管理应用 (Manage Application)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| InstanceId | string | true | The ID of the EIAM instance. |
| ApplicationName | string | true | The name of the application. |
| Description | string | false | A description of the application. |
| LogoUrl | string | false | The URL of the application logo. |
| ApplicationSourceType | string | true | The source type for creating the application. Valid values: urn:alibaba:idaas:app:source:template, urn:alibaba:idaas:app:source:standard. |
| SsoType | string | true | The SSO protocol. Valid values: saml2, oidc. |
| ApplicationTemplateId | string | false | The ID of the application template. Required only when ApplicationSourceType is set to urn:alibaba:idaas:app:source:template. |
| ApplicationIdentityType | string | false | The identity type of the application. Default value: application. Valid values: application, agent. |

### 管理用户组 (Manage Group)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| InstanceId | string | true | The instance ID. |
| GroupName | string | true | The name of the group. The name can be up to 64 characters in length. |
| GroupExternalId | string | false | The external ID of the group, which can be used to associate the group with an external system. By default, the external ID is the group ID. The value can be up to 64 characters in length. |
| Description | string | false | The description of the group. The value can be up to 256 characters in length. |

### 管理自定义字段 (Manage Custom Field)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| InstanceId | string | true | The instance ID. |
| EntityType | string | true | The entity to which the field belongs. Valid value: user: an account. |
| FieldName | string | true | The name of the field. The name can be up to 40 characters in length and can contain lowercase letters and underscores (_). It cannot start with an underscore (_). |
| FieldDisplayName | string | true | The display name of the field. The display name can be up to 64 characters in length. |
| FieldDisplayType | string | true | The display type of the field. Valid values: input (text box), select (drop-down list), checkbox (check box). |
| FieldDataType | string | true | The data type of the field. Valid values: string, number, boolean. |
| DefaultValue | string | false | The default value of the field. If the field has configuration items, the default value must be one of the enabled configuration items. The default value can be up to 1024 characters in length. |
| Unique | boolean | false | Indicates whether the field value is unique. If you set this parameter to true, the value of this field must be unique for the specified entity type. |
| Encrypted | boolean | false | Indicates whether to encrypt the field value. If you set this parameter to true, the system encrypts the data value before storing it. |
| Required | boolean | false | Indicates whether the field is required. |
| UserPermission | string | false | The permission on the field in the portal. Valid values: hide, read_only, read_write. |
| Description | string | false | The description of the field. The description can be up to 512 characters in length. |

### 管理应用自动分配 (Manage Application Provisioning)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| InstanceId | string | true | The instance ID. |
| ApplicationId | string | true | The application ID. |
| ProvisionProtocolType | string | true | The account synchronization protocol. Valid values: idaas_callback, scim2. |
| CallbackProvisioningConfig | object | false | The application event callback synchronization configuration. This parameter is required when ProvisionProtocolType is set to idaas_callback. |
| ScimProvisioningConfig | object | false | The IDaaS SCIM protocol synchronization configuration parameters. This parameter is required when ProvisionProtocolType is set to scim2. |

## 代码示例

### 配置应用自动分配 - Python - all

```python
import requests
import json

url = "https://api.aliyun.com/api/Eiam/2021-12-01/SetApplicationProvisioningConfig"
headers = {
    "Content-Type": "application/json",
    "Authorization": "Bearer YOUR_ACCESS_TOKEN"
}

payload = {
    "InstanceId": "eiam-111ccc1111",
    "ApplicationId": "app_mkv7rgt4d7i4u7zqtzev2mxxxx",
    "ProvisionProtocolType": "idaas_callback",
    "CallbackProvisioningConfig": {
        "CallbackUrl": "https://example.com/event/callback",
        "EncryptKey": "ad3b248**************************b3561a73d7",
        "EncryptRequired": True,
        "ListenEventScopes": ["urn:alibaba:idaas:app:event:ud:user:create"]
    }
}

response = requests.post(url, headers=headers, data=json.dumps(payload))
print(response.json())
```

### 获取SSO配置 - Python - all

```python
import requests

url = "https://api.aliyun.com/api/Eiam/2021-12-01/GetApplicationSsoConfig"
headers = {
    "Authorization": "Bearer <your-access-token>",
    "Content-Type": "application/json"
}
params = {
    "InstanceId": "idaas_ue2jvisn35ea5lmthk267xxxxx",
    "ApplicationId": "app_mkv7rgt4d7i4u7zqtzev2mxxxx"
}

response = requests.get(url, headers=headers, params=params)
print(response.json())
```

### 创建用户组 - curl - all

```bash
curl -X POST https://api.aliyun.com/api/Eiam/2021-12-01/CreateGroup \
-H "Content-Type: application/json" \
-H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
-d '{
  "InstanceId": "idaas_ue2jvisn35ea5lmthk267xxxxx",
  "GroupName": "Developers",
  "Description": "Development team group"
}'
```

### 批量授权应用给用户 - curl - all

```bash
curl -X POST https://api.aliyun.com/api/Eiam/2021-12-01/AuthorizeApplicationToUsers \
-H "Content-Type: application/json" \
-H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
-d '{
  "InstanceId": "idaas_ue2jvisn35ea5lmthk267xxxxx",
  "ApplicationId": "app_mkv7rgt4d7i4u7zqtzev2mxxxx",
  "UserIds": ["user_1", "user_2", "user_3"]
}'
```

### 创建自定义字段 - curl - all

```bash
curl -X POST https://api.aliyun.com/api/Eiam/2021-12-01/CreateCustomField \
-H "Content-Type: application/json" \
-H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
-d '{
  "InstanceId": "idaas_ue2jvisn35ea5lmthk267xxxxx",
  "EntityType": "user",
  "FieldName": "department",
  "FieldDisplayName": "Department",
  "FieldDisplayType": "select",
  "FieldDataType": "string",
  "FieldDataConfig": {
    "Items": [
      {"DisplayName": "Engineering", "Value": "engineering", "Status": "enabled"},
      {"DisplayName": "Marketing", "Value": "marketing", "Status": "enabled"}
    ]
  },
  "Required": true,
  "Description": "User department"
}'
```

### 生成文件导入模板 - curl - all

```bash
curl -X POST https://api.aliyun.com/api/Eiam/2021-12-01/GenerateFileImportTemplate \
-H "Content-Type: application/json" \
-H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
-d '{
  "InstanceId": "idaas_ue2jvisn35ea5lmthk267xxxxx",
  "TargetType": "user"
}'
```

### 创建云账号 - curl - all

```bash
curl -X POST https://api.aliyun.com/api/Eiam/2021-12-01/CreateCloudAccount \
-H "Content-Type: application/json" \
-H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
-d '{
  "InstanceId": "idaas_ue2jvisn35ea5lmthk267xxxxx",
  "CloudAccountName": "Production Account",
  "CloudAccountVendorType": "alibaba_cloud",
  "CloudAccountExternalId": "123456789012",
  "ClientToken": "unique-client-token-12345"
}'
```

### 管理用户账号 - curl - all

```bash
curl -X POST "https://api.example.com/api/bff/v1.2/developer/ciam/management/user" \
-H "Content-Type: application/json" \
-H "Authorization: Bearer <your-access-token>" \
-d '{
  "username": "pftest125",
  "password": "Test123456",
  "phoneNumber": "178****1215",
  "email": "855******@qq.com",
  "externalId": "125",
  "dataDictionaries": [
    {
      "dictionaryCode": "languages",
      "value": "en"
    },
    {
      "dictionaryCode": "sex",
      "value": "male"
    }
  ]
}'
```

## 常见问题

Q: How do I authenticate with the IDaaS Identity Management APIs?
A: Use Bearer token authentication by including the header `Authorization: Bearer <your_access_token>` in your requests. Your access token should be stored securely, preferably in an environment variable like `ALIBABA_CLOUD_ACCESS_TOKEN`.

Q: What is the difference between InstanceId and ApplicationId?
A: InstanceId refers to your IDaaS Enterprise Identity and Access Management (EIAM) instance, which is the top-level container for all your identity resources. ApplicationId refers to a specific application registered within that instance. Most API calls require both identifiers to scope the operation correctly.

Q: How do I handle pagination in list operations?
A: List operations use either page-based pagination (with PageNumber and PageSize parameters) or cursor-based pagination (with NextToken parameter). Check the specific API documentation to determine which pagination method is used. For page-based pagination, increment PageNumber to get subsequent pages. For cursor-based pagination, use the NextToken value from the previous response in your next request.

Q: Can I use these APIs to manage users from external identity providers?
A: Yes, the IDaaS Identity Management APIs support managing users, groups, and other resources regardless of the authentication source. You can create, update, and manage user accounts that authenticate through various methods including username/password, social logins, and enterprise identity providers.

Q: What is the purpose of the ClientToken parameter in some APIs?
A: The ClientToken parameter ensures idempotence of requests, meaning that retrying the same request multiple times will have the same effect as making it once. This is important for create operations that might be retried due to network issues. Generate a unique token for each distinct request and reuse the same token if you need to retry.