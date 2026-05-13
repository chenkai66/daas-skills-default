---
name: idaas-app
description: |
  This skill covers the IDaaS Application Management APIs for managing applications, integrating SSO via OIDC, synchronizing user/group data via SCIM, handling address book events, verifying JWT signatures, and creating brand configurations. It includes synchronous API patterns for application templates, account provisioning, event processing, and brand management.
  Trigger: API, JWT verification, OIDC integration, SCIM API, SDK, SSO integration, Spring Boot, UI, account synchronization API, address book events, app management, application, application development API, brand, code, customization, event handling, experience, programming, provisioning API, template, token validation, user info API, 代码, 接口, 编程, 调用
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [为应用集成单点登录（SSO）](../../intent/idaas-integrate-application/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# IDaaS 应用管理 (Application Management)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 获取应用模板详情 (Get Application Template Details) | 同步 | Retrieves the details of an application template in IDaaS, including its ID, name, description, logo URL, help document link, creation and update times, sales information, service management status, and supported SSO protocols. |
| 通过OIDC集成SSO (Integrate SSO with OIDC) | 同步 | This document describes how to integrate custom applications with IDaaS's single sign-on (SSO) service using the OpenID Connect (OIDC) protocol, covering the authorization code flow and token exchange process. |
| 通过SCIM同步数据 (Synchronize Data via SCIM) | 同步 | This document describes the System for Cross-domain Identity Management (SCIM) 2.0 operations supported by Employee Identity and Access Management (EIAM), including endpoints, authentication methods, and sample requests and responses for user and group management. |
| 处理通讯录事件 (Handle Address Book Events) | 同步 | This document explains the event callback mechanism of Alibaba Cloud IDaaS for account synchronization, detailing test, incremental, and full events with their types, parameters, and example payloads. |
| 验证JWT并解密事件数据 (Verify JWT and Decrypt Event Data) | 同步 | This document describes how to connect Java applications to Identity as a Service (IDaaS) for account synchronization, including signature verification and optional decryption of encrypted event data. |
| 管理应用开发 (Manage Application Development) | 同步 | This document provides a reference for the Application Development API, detailing endpoints, parameters, and usage examples for programmatically managing application development workflows. |
| 集成账户同步 (Integrate for Account Synchronization) | 同步 | This document describes how to integrate applications with Alibaba Cloud IDaaS for account synchronization using an event callback mechanism. It covers subscribing to events, receiving and processing HTTP POST requests, verifying JWT signatures, decrypting encrypted data, and returning appropriate responses. |
| 创建品牌 (Create Brand) | 同步 | Creates a brand in the IDaaS service. This API allows users to define and register a new brand within their instance, returning a unique brand ID and request ID upon successful creation. |

## API 调用模式

### 认证方式
The primary authentication method is **Bearer Token** authentication.

- Include the header: `Authorization: Bearer <your_access_token>`
- Store your access token in the environment variable: `ALIBABA_CLOUD_ACCESS_TOKEN`
- Some APIs (like CreateBrand) may not require authentication when called through the Alibaba Cloud API gateway with proper RAM permissions, but Bearer Token is recommended for most application-facing endpoints.

### 服务端点 (Endpoint)
APIs use region-specific endpoints following the pattern: `https://{service}.{region}.aliyuncs.com`

Common regions include:
- `cn-hangzhou`
- `cn-shanghai`
- `cn-beijing`

For international regions, use `api.alibabacloud.com` instead of `api.aliyun.com`.

### 同步调用模式
All APIs in this domain follow a synchronous request-response pattern:

1. Send an HTTP request (GET/POST) to the appropriate endpoint
2. Include required headers (Content-Type, Authorization where needed)
3. Receive immediate JSON response with results or error details
4. Handle the response in your application logic

For OIDC flows, this includes the standard authorization code flow:
- Redirect user to authorization endpoint
- Receive authorization code at redirect_uri
- Exchange code for tokens at token endpoint
- Use access_token to call UserInfo endpoint

For SCIM operations, all CRUD operations return immediate responses with SCIM-compliant JSON payloads.

For event handling, your application must expose an HTTPS endpoint that:
- Receives POST requests with JWT-encoded event data
- Verifies JWT signature using public keys from IDaaS
- Optionally decrypts cipherData if encryption is enabled
- Returns a success/failure response in the specified format

## 参数参考

### 获取应用模板详情 (Get Application Template Details)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| ApplicationTemplateId | string | 是 | The ID of the application template. |

### 通过OIDC集成SSO (Integrate SSO with OIDC)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| client_id | string | 是 | The client_id obtained in the previous step. |
| scope | string | 是 | By default, the value is set to openid email profile for a custom application. This indicates that the application can obtain the ID, username, and email address of the logged-on account. |
| response_type | string | 是 | The value of this parameter is fixed as code. The value indicates that the authorization code mode is used. |
| redirect_uri | string | 是 | The redirect URL of the logon result that is returned by IDaaS to the application after the user logs on to the application. This URL is a relay address for the application to receive IDaaS parameters and can receive the authorization code. |
| state | string | 否 | A random string generated by the application. We recommend that you set a string with more than 32 characters in length. The state value is returned to the application in a subsequent step. The application verifies whether the state value is the same as the initial value the application sends to the authorization endpoint. This ensures the request comes from the same session to prevent the Cross-Site Request Forgery (XSRF) security vulnerability. |
| grant_type | string | 是 | Specifies the type of grant being requested. For authorization code flow, it must be 'authorization_code'. |
| code | string | 是 | The authorization code received from the authorization endpoint in the redirect URI. |
| client_secret | string | 是 | The client_secret obtained during application creation. |

### 通过SCIM同步数据 (Synchronize Data via SCIM)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| Authorization | string | 是 | Bearer token for authentication. Must be provided in the header. |
| content-type | string | 是 | MIME type of the request body. Should be 'application/scim+json'. |
| id | string | 否 | The unique identifier of a user or group. Required for GET /Users/{id} and DELETE /Groups/{id}. |
| filter | string | 否 | A URL-encoded filter to query specific users or groups. Supports eq and and operators. |
| startIndex | integer | 否 | The 1-based index of the first result to return. Used for pagination. |
| count | integer | 否 | The number of results to return per page. Maximum is 100. |

### 处理通讯录事件 (Handle Address Book Events)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| eventId | string | 是 | Unique identifier for the event. |
| eventType | string | 是 | Type of the event, such as urn:alibaba:idaas:app:event:ud:user:create. |
| eventTime | string | 是 | Timestamp of when the event occurred. |
| bizData | object | 是 | Business data associated with the event, containing user or organization details. |

### 集成账户同步 (Integrate for Account Synchronization)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| event | string | 是 | The event payload in JSON Web Token (JWT) format containing header and payload information. |
| Content-Type | string | 是 | Must be application/json;charset=utf-8 for the request body. |

### 创建品牌 (Create Brand)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| InstanceId | string | 是 | The instance ID. |
| BrandName | string | 是 | The brand name. |

## 代码示例

### 获取应用模板详情 - JSON - all

```json
{
  "RequestId": "0441BD79-92F3-53AA-8657-F8CE4A2B912A",
  "ApplicationTemplate": {
    "ApplicationTemplateId": "apt_ramintlrole_ixxxxx",
    "ApplicationTemplateName": "Alibaba Cloud ",
    "Description": "Alibaba Cloud SSO",
    "LogoUrl": "https://example.com/imgextra/i4/O1CN01xTLxLb1WtyKksHW1H_!!6000000002847-2-tps-xxx-xxx.png",
    "HelpDocumentUrl": "https://example.com/document_detail/409xxx.html",
    "CreateTime": 1730341123000,
    "UpdateTime": 1730341124000,
    "SaleInfo": {
      "AlwaysFree": true
    },
    "ServiceManaged": true,
    "ManagedServiceCode": "bastionhost",
    "ServiceConsoleUrl": "https://example.com/?p=bastion",
    "SsoTypes": [
      "saml2"
    ]
  }
}
```

### OIDC令牌交换 - HTTP - china

```http
POST /v2/<instance_id>/<app_id>/oauth2/token HTTP/1.0
Host: eiam-api-cn-hangzhou.aliyuncs.com
Content-Type: application/x-www-form-urlencoded

grant_type=authorization_code
  &code=n0esc3N*****5acc3f0ogp4
  &client_id=s6BhdR*****kqt3
  &client_secret=7Fjfp0ZBr1*****KtDRbnfVdmIw
  &redirect_uri=http%3A%2F%2Fwww.example.com%2Fsso%2Fcallback
```

### 验证JWT签名 - Java - all

```java
import org.jose4j.jwk.JsonWebKey;
import org.jose4j.jwk.JsonWebKeySet;
import org.jose4j.jwt.JwtClaims;
import org.jose4j.jwt.consumer.JwtConsumer;
import org.jose4j.jwt.consumer.JwtConsumerBuilder;

public class IdTokenTest {

    public static void main(String[] args) throws Exception {
        // EIAM's Issuer identifier (OIDC issuer URL)
        String issuer = "https://eiam-api-cn-hangzhou.aliyuncs.com/v2/idaas_padyrlux3mphrlsex4uonyqhxu/**********/oidc";
        // The unique identifier of the current application (obtained from EIAM)
        String appId = "app_mkif4*****pxpzbasqmu";
        // Please set the application public key for parsing as follows (JSON format, used to verify JWT signature)
        String jwkJson = "{\n" + "  \"keys\": [\n" + "    {\n" + "      \"kty\": \"RSA\",\n" + "      \"e\": \"AQAB\",\n" + "      \"use\": \"sig\",\n" + "      \"kid\": \"KEY2H82C2at57itnW4onT3p1ySjwH4nirjCk\",\n" + "      \"n\": \"w7Jl3fAUJp_9GuxV*****QsOA4lnXR5OD4kF4QbIeBiDiH8_MThrFi9k2MB6YMkSzf5JfIkpAS3JCqZ7k6Wooydp4pzaZNZAk3SGzdsa022RmAT\" + \"-Iayi4Yj6J9tSdTQCjwh2XkzzsIxA_Hla8rWiQ8Vhw1\" + 
            \"-7QArgObfe67nSR7LxD55MFLxk9FU0*****RlGhrQGE_0LUuGWtCJG1r1e6aKquyswfxxAr3Rvj8QGIeJrG0R1Pv8m8d1_5OdULhB7149VqjM6D98WFjab0U2SNv0UlREZXTcS4p-2QNm_1egYRRpJEY_00FZqNSYsmErMGepYhO_61KoGqd8cphWQ\"\n" + "    }\n" + "  ]\n" + "}";
        String jwt = "eyJraWQiOiJLRVkySDgyQzJhdD*****uaXJqQ2siLCJhbGciOiJSUzI1NiJ9.eyJzdWIiOiJ1c2Vy*****lmNjRjZjR3amFrbnBieGpjd3V1IiwianRpIjoiand0X2FhYWFkYWllYTc2eWg1cW0zcm11bnoyeGg0eHd5aTJzZHBoNjR6aSIsImlzcyI6Imh0dHBzOi8vZWlhbS1hcGktY24taGFuZ3pob3UuYWxpeXVuY3MuY29tL3YyL2lkYWFzX3BhZHlybHV4M21waHJsc2V4NHVvbnlxaHh1L2FwcF9ta2lmNGR3bHBlaDZkbnM0cHhwemJhc3FtdS9vaWRjIiwiaWF0IjoxNjUzNjMwMDQxLCJuYmYiOjE2NTM2MzAwNDEsImV4cCI6MTY1MzYzMDM0MSwiYXVkIjoiYXBwX21raWY0ZHdscGVoNmRuczRweHB6YmFzcW11IiwibmFtZSI6InRlc3QiLCJwcmVmZXJyZWRfdXNlcm5hbWUiOiJ0ZXN0IiwidXBkYXRlZF9hdCI6MTY1MzYyODU5MH0.pAsUNB8OkdpIxJMZRfLJ7Pa31tsJyl44a1jVIlvdQxwOtPULAwrFxnB0X3eQx89hUGCdvYWl9FO9o-5kT7L-RER0wJYz9YNKqrVNBnaRwINRZyeYLRVurWMMzODQz-V0ULd9raM1M_i2f_SoWFs1gPFtYh_ijUARHISi7Q3q93ZfAuY8Lq2Nq07QunmDbosvioUd5wJG7WCxW5XXZYDUQe9p5IEYd1MSvnWuTOLbg7rKn0Vm4dNYGWjz1WuoAyCsc_QxOCqpmQ_2czoqPeN-SvPJAQ2CykLk7DSnGpABw1aNrjDidLS9Beqsga9VDCth86sk_0lyTZOaORtUrfVTtQ";

        //Parse JWK public key set
        JsonWebKeySet jsonWebKeySet = new JsonWebKeySet(jwkJson);
        //Create JWT validator
        JwtConsumer jwtConsumer = createJwtConsumer(jsonWebKeySet, issuer, appId);
        //Execute signature verification and parse claims
        JwtClaims jwtClaims = jwtConsumer.processToClaims(jwt);
        // Signature verification is complete. The user information contained in id_token is output.
        System.out.println(jwtClaims);
    }

    // The method used by the signature verification tool
    public static JwtConsumer createJwtConsumer(JsonWebKeySet jsonWebKeySet, String issuer, String appId) {
        // Configure JWT validator using builder pattern
        final JwtConsumerBuilder jwtConsumerBuilder = new JwtConsumerBuilder();
        // Required field configuration
        jwtConsumerBuilder.setExpectedIssuer(issuer);
        jwtConsumerBuilder.setRequireIssuedAt();
        jwtConsumerBuilder.setRequireExpirationTime();
        jwtConsumerBuilder.setAllowedClockSkewInSeconds(60);
        jwtConsumerBuilder.setExpectedAudience(appId);
        // Set public key resolver (match JWK by kid)
        jwtConsumerBuilder.setVerificationKeyResolver((jws, nestingContext) - > {
            // Get kid from JWT header
            final String signKeyId = jws.getKeyIdHeaderValue();
            // Traverse JWK collection to find matching key
            for (JsonWebKey jsonWebKey: jsonWebKeySet.getJsonWebKeys()) {
                if (signKeyId.equals(jsonWebKey.getKeyId())) {
                    return jsonWebKey.getKey();
                }
            }
            throw new RuntimeException("Cannot find verification key: " + signKeyId);
        });
        // Build validator instance
        return jwtConsumerBuilder.build();
    }
}
```

### SCIM用户查询 - Bash - all

```bash
# Request all schemas
curl {baseUrl}/Schemas  --header "content-type:application/scim+json"
# Request the core User schema
curl {baseUrl}/Schemas/urn:ietf:params:scim:schemas:core:2.0:User  --header "content-type:application/scim+json"
# Request the core Group schema
curl {baseUrl}/Schemas/urn:ietf:params:scim:schemas:core:2.0:Group  --header "content-type:application/scim+json"
# Request the enterprise user extension schema
curl {baseUrl}/Schemas/urn:ietf:params:scim:schemas:extension:enterprise:2.0:User  --header "content-type:application/scim+json"
```

### 账户同步事件响应 - JavaScript - china

```javascript
/* Example of a successful response */
{
    "successEvents": [
        {
            "eventId": "Event ID",
            "eventCode": "SUCCESS",
            "eventMessage": "SUCCESS"
        }
    ],
    "skippedEvents": [
        {
            "eventId": "Event ID",
            "eventCode": "skip_code",
            "eventMessage": "skip_description"
        }
    ],
    "failedEvents": [
        {
            "eventId": "Event ID",
            "eventCode": "error_code",
            "eventMessage": "error_description"
        }
    ],
    "retriedEvents": [
        {
            "eventId": "Event ID",
            "eventCode": "error_code",
            "eventMessage": "error_description"
        }
    ]
}
```

### 创建品牌响应 - JSON - all

```json
{
  "RequestId": "0441BD79-92F3-53AA-8657-F8CE4A2B912A",
  "BrandId": "brand_xxxx"
}
```

## 常见问题

Q: How do I handle encrypted event data from IDaaS address book events?
A: When Business Data Encryption is enabled in your IDaaS configuration, the event payload will contain cipherData instead of plainData. You need to decrypt this using AES encryption with the key provided in your synchronization configuration. Use libraries like jose4j in Java to perform JWE decryption as shown in the code examples.

Q: What authentication method should I use for SCIM API calls?
A: Use Bearer Token authentication by including the header `Authorization: Bearer <your_scim_bearer_token>`. The bearer token is typically configured in your IDaaS application's SCIM settings and should be kept secure in your application configuration.

Q: How do I verify the JWT signature for OIDC id_tokens?
A: You need to fetch the JWK (JSON Web Key) set from your IDaaS application's public key endpoint, then use a JWT library to verify the signature using the RSA public key that matches the kid (key ID) in the JWT header. The examples show how to do this using the jose4j library in Java.

Q: What regions are supported for IDaaS Application Management APIs?
A: Common regions include cn-hangzhou, cn-shanghai, and cn-beijing for China regions. International regions use api.alibabacloud.com as the base endpoint. Always check your specific instance configuration in the IDaaS console for the correct regional endpoint.

Q: How do I handle rate limiting or retries for event callbacks?
A: IDaaS will retry failed event deliveries according to its retry policy. Your application should return proper HTTP status codes (200 for success, 4xx/5xx for failures) and implement idempotent processing since the same event might be delivered multiple times during retries.