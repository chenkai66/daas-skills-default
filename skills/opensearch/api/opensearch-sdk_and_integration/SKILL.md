---
name: opensearch-sdk_and_integration
description: |
  This skill covers SDK usage and API integration for Alibaba Cloud OpenSearch, including constructing authenticated requests, pushing behavioral data (clicks, purchases, likes), and integrating with Go, C#, Python, and TypeScript. It provides code examples, parameter references, and authentication guidance for developers building search-powered applications.
  Trigger: API, API integration, SDK, SDK request, analytics data, behavioral analysis, behavioral data, behavioral tracking, click data, code, demo code, impression data, programming, request building, search relevance, user behavior, user interaction, 代码, 接口, 编程, 调用
---

# OpenSearch SDK与集成 (SDK and Integration)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 构建SDK请求 (Construct SDK Request) | 同步 | Create properly formatted SDK requests for OpenSearch APIs. |
| 集成OpenSearch与Go (Integrate OpenSearch with Go) | 同步 | Set up Go dependencies and client integration for OpenSearch. |
| 推送行为数据 (Push Behavioral Data) | 同步 | Push user behavioral data (e.g., clicks, buys) to optimize search relevance. |

## API 调用模式

### 认证方式
The primary authentication method is **AccessKey-based signing** using `ALIBABA_CLOUD_ACCESS_KEY_ID` and `ALIBABA_CLOUD_ACCESS_KEY_SECRET`.

- Include the `Authorization` header signed with your AccessKey pair:  
  `Authorization: <signature>`
- Set credentials via environment variables:
  - `ALIBABA_CLOUD_ACCESS_KEY_ID`
  - `ALIBABA_CLOUD_ACCESS_KEY_SECRET`
- For temporary credentials (RAM + STS), also provide `SecurityToken` via the `X-Opensearch-Security-Token` header.

### 服务端点 (Endpoint)
OpenSearch APIs use region-specific endpoints in the format:  
`https://opensearch-{region}.aliyuncs.com`

Common regions include:
- `cn-hangzhou`
- `cn-qingdao`
- `cn-shanghai`

For behavioral data push, the endpoint pattern is:  
`https://opensearch-{region}.aliyuncs.com/v3/openapi/app-groups/{appName}/data-collections/{collectionName}/data-collection-type/BEHAVIOR/actions/bulk`

### 同步
All OpenSearch SDK and integration APIs in this domain use **synchronous** calling:
1. Construct a POST or GET request with required headers (`Date`, `host`, `X-Opensearch-Nonce`, `Content-MD5` for POST).
2. Sign the request using your AccessKey ID and secret.
3. Send the request to the region-specific endpoint.
4. Receive an immediate JSON response; handle 4xx/5xx errors as exceptions.

No asynchronous polling or streaming is used in these APIs.

## 参数参考

### 构建SDK请求 (Construct SDK Request)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| method | string | 是 | HTTP method (e.g., GET, POST) |
| pathname | string | 是 | API endpoint path |
| query | dictionary | 否 | Query parameters |
| headers | dictionary | 否 | HTTP headers |
| body | object | 否 | Request body content |
| runtime | object | 是 | Runtime options for retries and timeouts |

### 推送行为数据 (Push Behavioral Data)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| item_id | string | 是 | Primary key of the item returned in search results |
| user_id | string | 是 | Unique user ID (logged-in user ID or cookie ID for anonymous PC users) |
| bhv_type | string | 是 | Behavior type: cart, collect, like, comment, buy, click |
| reach_time | integer / string | 是 | UNIX timestamp (seconds) when server receives the data |
| trace_info | string | 是 | ops_request_misc value from search results |
| rn | string | 是 | request_id from search results |
| biz_id | string | 否 | Numeric business ID for mobile/client apps |
| sdk_type | string | 是 | Fixed value: `opensearch_sdk` |
| sdk_version | string | 是 | OpenSearch SDK version (e.g., `3.2.0`) |
| trace_id | string | 是 | Fixed value: `ALIBABA` |
| item_type | string | 是 | Fixed value: `item` |
| bhv_detail | string | 否 | Behavior details in `key=value{,key=value}` format (for like/comment/buy) |
| bhv_value | string | 否 | Numerical behavior info (e.g., purchase quantity) |
| cmd | string | 是 | Document operation: `ADD` or `add` |

## 代码示例

### Push Behavioral Data - Python - cn-hangzhou

```python
# -*- coding: utf-8 -*-

import time, os
from typing import Dict, Any

from Tea.exceptions import TeaException
from Tea.request import TeaRequest
from alibabacloud_tea_util import models as util_models

from BaseRequest import Config, Client


class opensearch:
    def __init__(self, config: Config):
        self.Clients = Client(config=config)
        self.runtime = util_models.RuntimeOptions(
            connect_timeout=10000,
            read_timeout=10000,
            autoretry=False,
            ignore_ssl=False,
            max_idle_conns=50,
            max_attempts=3
        )
        self.header = {}

    def behaviorBulk(self, app_name: str, collections_name: str, doc_content: list) -> Dict[str, Any]:
        try:
            response = self.Clients._request(method="POST",
                                             pathname=f'/v3/openapi/app-groups/{app_name}/data-collections/{collections_name}/data-collection-type/BEHAVIOR/actions/bulk',query={},headers = self.header,
                                             body=doc_content, runtime=self.runtime)
            return response
        except Exception as e:
            print(e)

if __name__ == "__main__":

    # Specify the OpenSearch API endpoint.
    endpoint = "opensearch-cn-hangzhou.aliyuncs.com"

    # Specify the request protocol. Valid values: HTTPS and HTTP.
    endpoint_protocol = "HTTP"

    # Read credentials from environment variables.
    # Set the environment variables before running this code (see "Set up environment variables" above).
    access_key_id = os.environ.get("ALIBABA_CLOUD_ACCESS_KEY_ID")
    access_key_secret = os.environ.get("ALIBABA_CLOUD_ACCESS_KEY_SECRET")

    # Specify the authentication method.
    # Valid values: access_key (default), sts (RAM + STS authentication).
    auth_type = "access_key"

    # Required only for STS authentication.
    # Call the AssumeRole operation of Alibaba Cloud RAM to get an STS token.
    security_token = ""

    # Configure common request parameters.
    Configs = Config(endpoint=endpoint, access_key_id=access_key_id, access_key_secret=access_key_secret,
                     security_token=security_token, type=auth_type, protocol=endpoint_protocol)

    # Create an OpenSearch instance.
    ops = opensearch(Configs)
    app_name = "app_name"

    # --------------- Push behavior logs ---------------

    # item_id: the primary key ID returned in search results.
    item_id = "358713"

    # ops_request_misc: the request miscellaneous information returned in search results.
    ops_request_misc = "%7B%22request%5Fid%22%3A%22161777635816780357273903%22%2C%22scm%22%3A%2220140713.130149759..%22%7D"

    # bhv_type: the user action that triggered this event.
    # Valid values: expose, cart, collect, like, comment, buy, click
    bhv_type = "click"

    # request_id: the request ID returned in search results.
    request_id = "161777635816780357273903"

    # reach_time: when the server receives the event. Use a UNIX timestamp accurate to the second.
    reach_time = "1709708439"

    # user_id: the unique ID of the user who triggered the event.
    # Use the logged-in user ID; use the cookie ID for unauthenticated users on PC clients.
    user_id = "a7a0d37c824b659f36a5b9e3b819fcdd"
    behavior_fields1 = {
        "item_id": item_id,
        "sdk_type": "opensearch_sdk",
        "sdk_version": "3.2.0", # Current OpenSearch SDK for Python version: 3.2.0
        "trace_id": "ALIBABA", # Service provider.
        "trace_info": ops_request_misc,
        "bhv_type": bhv_type,
        "item_type": "item",
        "rn": request_id,
        "biz_id":"<biz_id>", # Numerical ID for differentiating business across mobile apps or clients. Can be linked to OpenSearch applications and Artificial Intelligence Recommendation (AIRec) instances.
        "reach_time": reach_time,
        "user_id": user_id,
    }

    behavior_documents = [{"cmd": "add", "fields": behavior_fields1}]
    res6 = ops.behaviorBulk(app_name=app_name, collections_name=app_name, doc_content=behavior_documents)
    print(res6)
```

### Push Behavioral Data - Go - all regions

```go
// This file is auto-generated, don't edit it. Thanks.
package main

import (
  "fmt"
  "os"
  util "github.com/alibabacloud-go/tea-utils/service"
  "github.com/alibabacloud-go/tea/tea"
  opensearch "main/client"
)

func main() {
  // Configure the client with your endpoint and credentials from environment variables.
  // endpoint: the OpenSearch API endpoint for your region.
  config := &opensearch.Config{
      Endpoint:        tea.String("opensearch-cn-hangzhou.aliyuncs.com"),

      // Read credentials from environment variables set in the "Configure environment variables" section.
      AccessKeyId:     tea.String(os.Getenv("ALIBABA_CLOUD_ACCESS_KEY_ID")),
      AccessKeySecret: tea.String(os.Getenv("ALIBABA_CLOUD_ACCESS_KEY_SECRET")),
  }

  client, _clientErr := opensearch.NewClient(config)
  if _clientErr != nil {
      fmt.Println(_clientErr)
      return
  }

  // item_id: the primary key of the item returned in search results.
  itemId := "358713"

  // trace_info: the ops_request_misc value returned in search results.
  opsRequestMisc := "%7B%22request%5Fid%22%3A%22161777635816780357273903%22%2C%22scm%22%3A%2220140713.130149759..%22%7D"

  // bhv_type: the behavior type. Valid values: cart, collect, like, comment, buy, click.
  bhvType := "click"

  // rn: the request ID returned in search results.
  requestId := "161777635816780357273903"

  // reach_time: UNIX timestamp (seconds) when the server receives the data.
  reachTime := "1709708439"

  // user_id: the unique ID of the user.
  // For logged-in users, use the user ID. For anonymous PC users, use the cookie ID.
  user_id := "a7a0d37c824b659f36a5b9e3b819fcdd"

  behavior_fields := map[string]interface{}{
      "item_id":     itemId,
      "sdk_type":    "opensearch_sdk",
      "sdk_version": "1.0.0",  // OpenSearch SDK for Go version number.
      "trace_id":    "ALIBABA",        // Service provider identifier.
      "trace_info":  opsRequestMisc,
      "bhv_type":    bhvType,
      "item_type":   "item",
      "rn":          requestId,
      "biz_id":      "<biz_id>",       // Numeric business ID for mobile or application clients.
      "reach_time":  reachTime,
      "user_id":     user_id,
  }

  behavior_document := map[string]interface{}{
      "cmd":    "ADD",
      "fields": behavior_fields,
  }

  requestBody := []interface{}{behavior_document}

  // Specify the parameters that are used to configure the request and connection pool.
  runtime := &util.RuntimeOptions{
      ConnectTimeout: tea.Int(5000),
      ReadTimeout:    tea.Int(10000),
      Autoretry:      tea.Bool(false),
      IgnoreSSL:      tea.Bool(false),
      MaxIdleConns:   tea.Int(50),
  }

  // appName: the name of the OpenSearch application (not the version name).
  // dataCollectionName: the name of the data collection in the application.
  appName := "app_name"
  dataCollectionName := "app_name"

  // dataCollectionType: set to BEHAVIOR for behavioral data.
  dataCollectionType := "BEHAVIOR"

  _response, _request_err := client.Request(
      tea.String("POST"),
      tea.String("/v3/openapi/app-groups/"+appName+"/data-collections/"+dataCollectionName+"/data-collection-type/"+dataCollectionType+"/actions/bulk"),
      nil,
      nil,
      requestBody,
      runtime)

  if _request_err != nil {
      fmt.Println(_request_err)
      return
  }

  fmt.Println(_response)
}
```

### Build SDK Request - C# - cn-qingdao

```csharp
using System;
using System.Collections.Generic;
using System.Text;
using Aliyun.Acs.Core;
using Aliyun.Acs.Core.Profile;
using Aliyun.Acs.Core.Exceptions;
using Aliyun.Acs.Core.Http;
using Aliyun.Acs.Core.Auth;

namespace CommonRequestDemo
{
    class Program
    {
        static void Main(string[] args)
        {
           // Specify your AccessKey pair.
            // Obtain the AccessKey ID and AccessKey secret from environment variables. 
            // You must configure environment variables before you run this code. For more information, see the "Configure environment variables" section in this topic.
            Environment.GetEnvironmentVariable("ALIBABA_CLOUD_ACCESS_KEY_ID"), 
            Environment.GetEnvironmentVariable("ALIBABA_CLOUD_ACCESS_KEY_SECRET"));
            /* use STS Token
            AlibabaCloudCredentialsProvider provider = new StsCredentialProvider("<your-access-key-id>", "<your-access-key-secret>", "<your-sts-token>");
            */
            IClientProfile profile = DefaultProfile.GetProfile("cn-qingdao");
            DefaultAcsClient client = new DefaultAcsClient(profile);
            CommonRequest request = new CommonRequest();
            request.Method = MethodType.POST;
            request.Domain = "opensearch.cn-qingdao.aliyuncs.com";
            request.Version = "2017-12-25";
            request.UriPattern = "/v4/openapi/intervention-dictionaries/huan/entries/actions/bulk";
            // request.Protocol = ProtocolType.HTTP;

            request.AddHeadParameters("Content-Type", "application/json");
            String requestBody = "[{\"word\":\"asdf\",\"cmd\":\"add\",\"tokens\":[{\"weight\":7,\"token\":\"asdf\"}]}]";
            request.SetContent(Encoding.UTF8.GetBytes(requestBody), "utf-8", FormatType.JSON);

            try {
                CommonResponse response = client.GetCommonResponse(request);
                Console.WriteLine(response.Data);
            }
            catch (ServerException e)
            {
                Console.WriteLine(e);
            }
            catch (ClientException e)
            {
                Console.WriteLine(e);
            }
        }
    }
}
```

### Initialize Go Dependencies - Bash - all

```bash
go mod init main
go get github.com/alibabacloud-go/tea@v1.1.15
go get github.com/alibabacloud-go/tea-utils@v1.3.9
```

## 常见问题

Q: How do I authenticate my OpenSearch API requests?
A: Use your Alibaba Cloud AccessKey ID and secret stored in environment variables `ALIBABA_CLOUD_ACCESS_KEY_ID` and `ALIBABA_CLOUD_ACCESS_KEY_SECRET`. The SDK automatically signs requests using these credentials. For temporary credentials, also provide a SecurityToken.

Q: What behavioral event types are supported for search relevance optimization?
A: Supported `bhv_type` values include: `click`, `buy`, `cart` (add to cart), `collect` (favorite), `like`, and `comment`. Each helps train ranking models differently.

Q: Which regions support OpenSearch behavioral data APIs?
A: The behavioral data push API is available in all Alibaba Cloud regions that support OpenSearch, including `cn-hangzhou`, `cn-qingdao`, and `cn-shanghai`. Use the endpoint `opensearch-{region}.aliyuncs.com`.

Q: Why am I getting a 403 error when pushing behavioral data?
A: A 403 error typically indicates invalid or missing credentials. Ensure your AccessKey pair is correctly set in environment variables and that the RAM user has the necessary OpenSearch permissions (`AliyunOpenSearchFullAccess` or custom policy).

Q: Do I need to URL-decode the `ops_request_misc` field before sending it?
A: No. The `ops_request_misc` value should be sent exactly as returned in the search response (it is already URL-encoded). Do not decode or modify it.