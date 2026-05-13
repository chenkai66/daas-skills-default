---
name: idaas-federation
description: |
  This skill covers the IDaaS 身份联合 (Identity Federation) API for managing federated identity credentials and identity providers (IdPs). It includes capabilities for creating and retrieving application federated credentials, managing IdPs (create, update, delete, list), configuring authentication and user directory synchronization (inbound/outbound), checking IdP status via metadata resolution and health checks, and listing IdPs by network endpoint. Supported protocols include OIDC, SAML, LDAP, and integrations with DingTalk, WeCom, and Lark. All APIs are synchronous REST calls using bearer token authentication.
  Trigger: API, IdP, OIDC, SAML, SDK, SSO, authentication, code, configuration, credential, federation, identity provider, job, metadata, programming, status, sync, synchronization, 代码, 接口, 编程, 调用
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [为应用集成单点登录（SSO）](../../intent/idaas-integrate-application/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# IDaaS 身份联合 (Identity Federation)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 创建应用联合凭证 (Create Application Federated Credential) | 同步 | Creates an application federated credential in the IDaaS service. This API allows users to configure federated credentials for applications with specified attributes and mappings. |
| 获取应用联合凭证 (Get Application Federated Credential) | 同步 | Retrieves the federated credential for an application, including detailed information such as instance ID, application ID, credential type, status, and attribute mappings. |
| 管理身份提供商 (Manage Identity Provider) | 同步 | Creates an identity provider (IdP) in IDaaS, supporting various synchronization types including inbound and outbound configurations for platforms like DingTalk, WeCom, Lark, AD, LDAP, and OIDC. |
| 配置身份提供商认证 (Configure Identity Provider Authentication) | 同步 | Enables authentication for an identity provider in the IDaaS service. This API allows users to activate an identity provider after it has been configured, enabling user authentication through that provider. |
| 配置身份提供商用户目录同步 (Configure Identity Provider User Directory Sync) | 同步 | Sets the inbound synchronization configuration for an Identity Provider (IdP) in IDaaS, allowing control over user and group synchronization, incremental callbacks, deletion thresholds, and periodic sync schedules. |
| 检查身份提供商状态 (Check Identity Provider Status) | 同步 | Creates a status check job for an identity provider in the IDaaS service. This API allows users to initiate a background job to verify the health and connectivity of an identity provider instance. |
| 列出网络接入点的身份提供商 (List Identity Providers for Network Endpoint) | 同步 | Retrieves information about Identity Providers (IdPs) associated with a specific network access endpoint in the IDaaS service. |

## API 调用模式

### 认证方式
The primary authentication method is **Bearer Token**.

- Use the header: `Authorization: Bearer <your-access-token>`
- Store your access token in the environment variable: `ALIBABA_CLOUD_ACCESS_TOKEN`
- While some endpoints may not require authentication in documentation examples, production usage requires a valid bearer token with appropriate RAM permissions (e.g., `eiam:GetIdentityProvider`, `eiam:CreateApplicationFederatedCredential`).

### 服务端点 (Endpoint)
APIs use region-specific endpoints under the `Eiam` product namespace:

- China regions: `https://api.aliyun.com/api/Eiam/2021-12-01/{Action}`
- International regions: `https://api.alibabacloud.com/api/Eiam/2021-12-01/{Action}`

Common regions include:
- `cn-hangzhou`
- `cn-shanghai`
- `cn-beijing`

Replace `{Action}` with the specific API name (e.g., `CreateIdentityProvider`, `GetApplicationFederatedCredential`).

### 同步调用模式
All APIs in this domain follow a **synchronous request-response pattern**:

1. Send an HTTP request (POST or GET) to the endpoint with required parameters in the body (for POST) or query string (for GET).
2. Include the `Authorization: Bearer <token>` header.
3. Receive an immediate JSON response containing either:
   - Success data (e.g., created resource ID, configuration details)
   - Error object with `Code` and `Message` fields
4. All operations complete within the HTTP request lifecycle—no polling or async job tracking is needed except for explicit status check jobs (which still return job IDs synchronously).

Note: Even "job"-related APIs like `CreateIdentityProviderStatusCheckJob` return a job ID immediately; use `GetIdentityProviderStatusCheckJob` to fetch results later.

## 参数参考

### 创建应用联合凭证 (Create Application Federated Credential)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| InstanceId | string | 是 | The instance ID. |
| ApplicationId | string | 是 | The application ID. |
| FederatedCredentialProviderId | string | 是 | The ID of the federated credential provider. |
| ApplicationFederatedCredentialType | string | 是 | The type of the application federated credential. |
| ApplicationFederatedCredentialName | string | 是 | The name of the application federated credential. |
| VerificationCondition | string | 否 | The verification condition. |
| Description | string | 否 | The description. |
| AttributeMappings | array<object> | 否 | The attribute mappings. |

### 管理身份提供商 (Manage Identity Provider)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| InstanceId | string | 是 | The instance ID. |
| IdentityProviderName | string | 是 | The name of the IdP. |
| IdentityProviderType | string | 是 | The synchronization type of the IdP. Supported values include: urn:alibaba:idaas:idp:alibaba:dingtalk:pull, urn:alibaba:idaas:idp:alibaba:dingtalk:push, urn:alibaba:idaas:idp:tencent:wecom:pull, urn:alibaba:idaas:idp:bytedance:lark:pull, urn:alibaba:idaas:idp:microsoft:ad:pull, urn:alibaba:idaas:idp:unknown:ldap:pull, urn:alibaba:idaas:idp:standard:oidc, urn:alibaba:idaas:idp:alibaba:sase. |
| UdPushConfig | object | 否 | The outbound synchronization configurations. |
| UdPullConfig | object | 否 | The inbound synchronization configurations. |

### 配置身份提供商用户目录同步 (Configure Identity Provider User Directory Sync)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| InstanceId | string | 是 | The instance ID. |
| IdentityProviderId | string | 是 | The identity provider ID. |
| IncrementalCallbackStatus | string | 是 | The status of incremental callback. Valid values: disabled, enabled. |
| GroupSyncStatus | string | 否 | The group synchronization status. Valid values: disabled, enabled. |
| UdSyncScopeConfig | object | 否 | The inbound synchronization configuration. |
| PullProtectedRule | object | 否 | The inbound synchronization protection rule. |
| LdapUdPullConfig | object | 否 | The configurations of LDAP synchronization. |
| PeriodicSyncStatus | string | 否 | The status of scheduled check. Valid values: disabled, enabled. |
| PeriodicSyncConfig | object | 否 | The scheduled synchronization configuration. |

### 检查身份提供商状态 (Check Identity Provider Status)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| InstanceId | string | 是 | The instance ID. |
| OidcIssuer | string | 是 | The OpenID Connect (OIDC) issuer URL. |
| NetworkAccessEndpointId | string | 否 | The network endpoint ID. |
| IdentityProviderId | string | 否 | The ID of the IdP in IDaaS. |

## 代码示例

### Create Identity Provider - Python - all

```python
import requests
import json

# API endpoint
url = "https://api.aliyun.com/api/Eiam/2021-12-01/CreateIdentityProvider"

# Request headers
headers = {
    "Authorization": "Bearer <your-access-token>",
    "Content-Type": "application/json"
}

# Request body
payload = {
    "InstanceId": "idaas_ue2jvisn35ea5lmthk267xxxxx",
    "IdentityProviderName": "test",
    "IdentityProviderType": "urn:alibaba:idaas:idp:alibaba:dingtalk:push",
    "UdPushConfig": {
        "PeriodicSyncStatus": "disabled",
        "IncrementalCallbackStatus": "disabled",
        "UdSyncScopeConfigs": [
            {
                "SourceScopes": ["ou_lyhyy6p7yf7mdrdiq5xxxx"],
                "TargetScope": "ou_lyhyy6p7yf7mdrdiq5xxxx"
            }
        ],
        "PeriodicSyncConfig": {
            "PeriodicSyncType": "cron",
            "PeriodicSyncCron": "0 45 1 * * ?",
            "PeriodicSyncTimes": [3]
        }
    },
    "UdPullConfig": {
        "GroupSyncStatus": "disabled",
        "IncrementalCallbackStatus": "disabled",
        "PeriodicSyncStatus": "disabled",
        "UdSyncScopeConfig": {
            "SourceScopes": ["ou_lyhyy6p7yf7mdrdiq5xxxx"],
            "TargetScope": "ou_lyhyy6p7yf7mdrdiq5xxxx"
        }
    }
}

# Make the request
response = requests.post(url, headers=headers, data=json.dumps(payload))

# Print response
print(response.status_code)
print(response.json())
```

### Get Identity Provider Details - Python - all

```python
import requests
import json

# Set up the API endpoint and headers
url = "https://api.aliyun.com/api/Eiam/2021-12-01/GetIdentityProvider"
headers = {
    "Authorization": "Bearer <your-access-token>",
    "Content-Type": "application/json"
}

# Request parameters
params = {
    "InstanceId": "idaas_ue2jvisn35ea5lmthk267xxxxx",
    "IdentityProviderId": "idp_my664lwkhpicbyzirog3xxxxx"
}

# Make the API request
response = requests.post(url, headers=headers, data=json.dumps(params))

# Check the response
if response.status_code == 200:
    result = response.json()
    print(json.dumps(result, indent=2))
else:
    print(f"Error: {response.status_code} - {response.text}")
```

### Create Identity Provider - curl - all

```bash
curl -X POST https://api.aliyun.com/api/Eiam/2021-12-01/CreateIdentityProvider \
-H "Authorization: Bearer <your-access-token>" \
-H "Content-Type: application/json" \
-d '{
  "InstanceId": "idaas_ue2jvisn35ea5lmthk267xxxxx",
  "IdentityProviderName": "test",
  "IdentityProviderType": "urn:alibaba:idaas:idp:alibaba:dingtalk:push",
  "UdPushConfig": {
    "PeriodicSyncStatus": "disabled",
    "IncrementalCallbackStatus": "disabled",
    "UdSyncScopeConfigs": [
      {
        "SourceScopes": ["ou_lyhyy6p7yf7mdrdiq5xxxx"],
        "TargetScope": "ou_lyhyy6p7yf7mdrdiq5xxxx"
      }
    ],
    "PeriodicSyncConfig": {
      "PeriodicSyncType": "cron",
      "PeriodicSyncCron": "0 45 1 * * ?",
      "PeriodicSyncTimes": [3]
    }
  },
  "UdPullConfig": {
    "GroupSyncStatus": "disabled",
    "IncrementalCallbackStatus": "disabled",
    "PeriodicSyncStatus": "disabled",
    "UdSyncScopeConfig": {
      "SourceScopes": ["ou_lyhyy6p7yf7mdrdiq5xxxx"],
      "TargetScope": "ou_lyhyy6p7yf7mdrdiq5xxxx"
    }
  }
}'
```

### Update Identity Provider with Multiple Configs - Python - all

```python
import requests
import json

# Set up the API endpoint
url = "https://api.aliyun.com/api/Eiam/2021-12-01/UpdateIdentityProvider"

# Set up headers with authentication
headers = {
    "Authorization": "Bearer <your-access-token>",
    "Content-Type": "application/json"
}

# Request body
payload = {
    "InstanceId": "idaas_ue2jvisn35ea5lmthk267xxxxx",
    "IdentityProviderId": "idp_my664lwkhpicbyzirog3xxxxx",
    "IdentityProviderName": "test",
    "LdapConfig": {
        "AdministratorUsername": "DC=example,DC=com",
        "AdministratorPassword": "xxxxxx",
        "LdapServerHost": "123.xx.xx.89",
        "LdapServerPort": 636,
        "LdapProtocol": "ldap",
        "StartTlsStatus": "enabled",
        "CertificateFingerprintStatus": "enabled",
        "CertificateFingerprints": ["ahshssakjdhaksjdhasjdha"]
    },
    "DingtalkAppConfig": {
        "AppKey": "49nyeaqumk7f",
        "AppSecret": "86nozWFL2CxgwnhKiXaG8dN4keLPkUNc5xxxx",
        "EncryptKey": "VkdWw91mdkrjVFr3ObNwefap21dfxxxx",
        "VerificationToken": "myDingApp_VerifyTokenxxxxx",
        "DingtalkLoginVersion": "new_version"
    },
    "WeComConfig": {
        "AgentId": "1237403",
        "AuthorizeCallbackDomain": "https://xxx.aliyunidaas.com/xxxxx",
        "CorpSecret": "CSEHDddddddxxxxuxkJEHPveWRXBGqVqRsxxxx",
        "TrustableDomain": "https://xxx.aliyunidaas.com"
    },
    "OidcConfig": {
        "AuthnParam": {
            "AuthnMethod": "client_secret_basic"
        }
    }
}

# Make the API request
response = requests.post(url, headers=headers, data=json.dumps(payload))

# Print response
print(response.status_code)
print(response.json())
```

### Resolve OIDC Metadata - JSON Response - all

```json
{
  "RequestId": "0441BD79-92F3-53AA-8657-F8CE4A2B912A",
  "IdentityProviderMetadata": {
    "OidcOpenIdConfiguration": {
      "Issuer": "https://demo.com/fe974231-3454-4b70-9326-70fb71e41bce/v2.0/",
      "AuthorizationEndpoint": "https://demo.com/oauth2/default/v1/authorize",
      "JwksUri": "https://demo.com/oauth2/v1/keys",
      "TokenEndpoint": "https://demo.com/api/bff/v1.2/developer/oidc/token",
      "UserinfoEndpoint": "https://demo.com/api/bff/v1.2/developer/oidc/userinfo"
    }
  }
}
```

### Get Application Federated Credential - JSON Response - all

```json
{
  "RequestId": "0441BD79-92F3-53AA-8657-F8CE4A2B912A",
  "ApplicationFederatedCredential": {
    "InstanceId": "idaas_ue2jvisn35ea5lmthk267xxxxx",
    "ApplicationFederatedCredentialId": "afc_aaaaa1111",
    "ApplicationId": "app_mkv7rgt4d7i4u7zqtzev2mxxxx",
    "FederatedCredentialProviderId": "fcp_asda1dasdxxxx",
    "ApplicationFederatedCredentialType": "oidc",
    "ApplicationFederatedCredentialName": "test",
    "Status": "enabled",
    "Description": "test",
    "CreateTime": 1758785994982,
    "UpdateTime": 1758785994982,
    "LastUsedTime": 1758785994982,
    "AttributeMappings": [
      {
        "SourceValueExpression": "Append(client.applicationFederatedCredentialId, \":\", cert.subject.CN, \":\", cert.serialNumber)",
        "TargetField": "client.activeSubjectUrn \n"
      }
    ],
    "VerificationCondition": "Equals(cert.subject.CN, \"test\")"
  }
}
```

## 常见问题

Q: What authentication method should I use for IDaaS 身份联合 APIs?
A: Use Bearer Token authentication with a valid Alibaba Cloud access token. Include the header `Authorization: Bearer <your-access-token>` in all requests. Ensure your token has the necessary RAM permissions for the specific API actions.

Q: Are these APIs asynchronous or synchronous?
A: All APIs in this domain are synchronous. They return results immediately in the HTTP response. Even status check jobs (e.g., `CreateIdentityProviderStatusCheckJob`) return a job ID synchronously—you must call `GetIdentityProviderStatusCheckJob` separately to retrieve results.

Q: How do I handle different identity provider types like DingTalk, LDAP, or OIDC?
A: Specify the correct `IdentityProviderType` URN when creating an IdP (e.g., `urn:alibaba:idaas:idp:standard:oidc` for OIDC). Then use the corresponding configuration object (`OidcConfig`, `LdapConfig`, `DingtalkAppConfig`, etc.) in update operations to set protocol-specific parameters.

Q: What regions are supported for these APIs?
A: Use `https://api.aliyun.com` for China regions (e.g., cn-hangzhou, cn-shanghai) and `https://api.alibabacloud.com` for international regions. The API version is fixed as `2021-12-01` across all regions.

Q: Why am I getting permission errors even with a valid token?
A: Ensure your Alibaba Cloud RAM user or role has the required permissions for IDaaS actions (e.g., `eiam:CreateIdentityProvider`, `eiam:GetApplicationFederatedCredential`). Also verify that your IDaaS instance ID is correct and that the instance is active.