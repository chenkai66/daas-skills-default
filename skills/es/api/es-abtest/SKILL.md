---
name: es-abtest
description: |
  This skill covers the Elasticsearch A/B Testing API for managing experiments, test groups, and test scenarios in Alibaba Cloud OpenSearch.
  It includes capabilities to create and manage A/B test experiments, define traffic allocation, configure ranking formulas, query analysis chains,
  and manage the lifecycle of test groups and scenarios. Use this skill when working with search experimentation, traffic splitting,
  or evaluating different search configurations via controlled experiments.
  Trigger: A/B testing, AB test, experiment, scenario, test group, Elasticsearch experiment, A/B group, A/B scenario, AB test group, AB test scene, experiment API, experiment SDK, group API, group SDK, scenario API, scenario SDK, test scenario, test group, code, programming, 接口, 代码, 编程, 调用
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [对搜索算法进行 A/B 测试](../../intent/es-run-search/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# Elasticsearch A/B 测试 (A/B Testing)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 创建A/B测试实验 (Create A/B Test Experiment) | 同步 | Create a new A/B test experiment with traffic distribution and search parameters. |
| 管理A/B测试组 (Manage A/B Test Group) | 同步 | Manage A/B test groups including name and status configuration. |
| 管理A/B测试场景 (Manage A/B Test Scenarios) | 同步 | Manage A/B test scenarios with identifiers and activation status. |
| 获取A/B测试组详情 (Get A/B Test Group Details) | 同步 | Retrieve detailed information about an existing A/B test group. |
| 创建A/B测试场景 (Create A/B Test Scenario) | 同步 | Define A/B test scenarios for search experimentation with custom identifiers. |

## API 调用模式

### 认证方式
The primary authentication method for Elasticsearch A/B Testing APIs is **AccessKey-based signature authentication** using Alibaba Cloud credentials.

- Include the standard Alibaba Cloud request headers such as `Authorization`, `x-acs-signature-method`, and `x-acs-accesskey-id`.
- Set your credentials via environment variables:
  - `ALIBABA_CLOUD_ACCESS_KEY_ID`
  - `ALIBABA_CLOUD_ACCESS_KEY_SECRET`
- While other methods may exist, AccessKey signature is the recommended and most commonly used approach in SDKs and API examples.

### 服务端点 (Endpoint)
APIs use region-specific endpoints following the pattern:

`https://opensearch.{region}.aliyuncs.com`

Common regions include:
- `cn-hangzhou`
- `cn-shanghai`
- `cn-beijing`

### 同步调用模式
All A/B testing operations use synchronous HTTP requests:
1. Send a POST/PUT/GET request to the appropriate endpoint with JSON payload (for creation/update) or query parameters (for retrieval).
2. The server processes the request immediately and returns a JSON response with result or error.
3. No polling or streaming is required — the response contains the full result upon completion.

Headers typically include:
- `Content-Type: application/json`
- Standard Alibaba Cloud authentication headers

## 参数参考

### 创建A/B测试实验 (Create A/B Test Experiment)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| name | string | true | The alias of the experiment. |
| traffic | integer | true | The percentage of traffic for experiment bucketing. Valid values: 0 to 100. |
| online | boolean | true | The status of the experiment. |
| params | object | false | The parameters of the experiment. |
| params.first_formula_name | string | false | Coarse ranking formula name. |
| params.formula_name | string | false | Fine-grained Ranking formula name. |
| params.qp_chain_name | string | false | The name of the query analysis chain. |
| params.cate_predict_model | string | false | The name of the category prediction model. |

### 管理A/B测试组 (Manage A/B Test Group)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| name | string | true | The alias of the test group. |
| status | integer | true | The status of the test group. Valid values: 0 (not in effect), 1 (in effect). |

### 管理A/B测试场景 (Manage A/B Test Scenarios)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| name | string | true | The alias of the test scenario. |
| values | array | true | The ID or identifier of the test scenario. |
| status | integer | true | The status of the test scenario. Valid values: 0 (not in effect), 1 (in effect). |

### 创建A/B测试场景 (Create A/B Test Scenario)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | string | false | The scenario ID. |
| name | string | false | The alias of the scenario. |
| status | integer | false | The status of the scenario. 0: stopped, 1: started. |
| created | integer | false | Creation timestamp (Unix time). |
| updated | integer | false | Last updated timestamp (Unix time). |
| values[] | string | false | Scenario Identifier (array of strings). |

## 代码示例

### A/B Test Experiment Example - JSON - all

```json
{
    "id": "12888",
    "name": "test1",
    "params": {
        "first_formula_name": "default",
        "formula_name": "default",
        "qp_chain_name": "test",
        "cate_predict_model": "test"
    },
    "created": 1588842080,
    "updated": 1588842080,
    "online": true,
    "traffic": 30
}
```

### A/B Test Group Details - JSON - all

```json
{
    "id": "13466",
    "name": "Group_2020-5-7_15:23:3",
    "status": 1,
    "created": 1588839490,
    "updated": 1588839490
}
```

### A/B Test Scenario Example - JSON - all

```json
{
    "id": "20614",
    "name": "test",
    "status": 0,
    "created": 1596527691,
    "updated": 1596527691,
    "values": [
        "test"
    ]
}
```

### Create A/B Test Experiment via Python SDK - Python - cn-hangzhou

```python
from aliyunsdkcore.client import AcsClient
from aliyunsdkopensearch.request.v20171225 import CreateABTestExperimentRequest

client = AcsClient('<access_key_id>', '<access_key_secret>', 'cn-hangzhou')

request = CreateABTestExperimentRequest.CreateABTestExperimentRequest()
request.set_accept_format('json')
request.set_Name("experiment_example")
request.set_Traffic(50)
request.set_Online(True)
request.set_Params({
    "first_formula_name": "default",
    "formula_name": "custom_rank_v1",
    "qp_chain_name": "standard_qp"
})

response = client.do_action_with_exception(request)
print(response)
```

### List A/B Test Groups via Java SDK - Java - cn-shanghai

```java
import com.aliyuncs.DefaultAcsClient;
import com.aliyuncs.IAcsClient;
import com.aliyuncs.opensearch.model.v20171225.ListABTestGroupsRequest;
import com.aliyuncs.opensearch.model.v20171225.ListABTestGroupsResponse;
import com.aliyuncs.profile.DefaultProfile;

public class ABTestExample {
    public static void main(String[] args) throws Exception {
        DefaultProfile profile = DefaultProfile.getProfile("cn-shanghai", "<accessKeyId>", "<accessKeySecret>");
        IAcsClient client = new DefaultAcsClient(profile);

        ListABTestGroupsRequest request = new ListABTestGroupsRequest();
        request.setAcceptFormat("JSON");

        ListABTestGroupsResponse response = client.getAcsResponse(request);
        System.out.println(new Gson().toJson(response));
    }
}
```

## 常见问题

Q: How do I allocate traffic between control and treatment groups in an A/B test?
A: Use the `traffic` parameter when creating an experiment. It defines the percentage of total traffic assigned to the experimental variant (e.g., 30 means 30% to the test, 70% to baseline).

Q: Can I update an active A/B test experiment?
A: Yes, you can update parameters like `traffic`, `online` status, and `params` (e.g., ranking formulas) while the experiment is running, provided the API supports PATCH or PUT updates.

Q: What happens if I set `online: false` on an experiment?
A: The experiment becomes inactive — no traffic will be routed to it, but its configuration is preserved for future reactivation.

Q: Are A/B test scenarios tied to specific indexes or applications?
A: Yes, A/B testing in OpenSearch is scoped to a specific application instance. Scenarios and groups apply only within that context.

Q: How are timestamps represented in the API responses?
A: All timestamps (`created`, `updated`) are Unix epoch times in seconds (e.g., 1588842080 corresponds to 2020-05-07T15:01:20Z).