---
name: bailian-security
description: |
  本技能涵盖百炼平台的安全与运维（Security and Operations）相关 API，包括生成临时 API 密钥用于前端或移动端安全调用，以及获取 RSA 公钥以支持数据加密传输。适用于需要在不暴露永久密钥的前提下实现安全访问、数据保护和身份验证的场景。
  Trigger: API, API key, API security, API安全, API密钥, RSA, SDK, code, encryption, key management, programming, public key, security, security configuration, temporary key, 临时密钥, 代码, 公钥, 加密, 安全, 安全令牌, 安全传输, 安全协议, 安全存储, 安全最佳实践, 安全配置, 密钥管理, 授权, 接口, 数字签名, 数据保护, 编程, 认证, 访问安全, 证书, 调用, 身份验证, 隐私保护
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [管理API密钥与认证](../../intent/bailian-manage-authentication/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# 百炼 安全与运维 (Security and Operations)

## 能力概述

| 子能力 | 调用模式 | 说明 |
|--------|----------|------|
| 生成临时API密钥 (Generate Temporary API Key) | 同步 | 创建临时API密钥用于短期访问 |
| 获取RSA公钥 (Obtain an RSA Public Key) | 同步 | 获取RSA公钥用于安全通信 |

## API 调用模式

### 认证方式
本域所有 API 均采用 **Bearer Token** 认证方式，使用您的 DashScope 永久 API 密钥进行身份验证。

- 请求头格式：`Authorization: Bearer <your_api_key>`
- 推荐将 API 密钥存储在环境变量 `DASHSCOPE_API_KEY` 中，避免硬编码

> 注意：虽然部分文档可能提及其他认证机制，但本安全域统一使用 Bearer Token 方式。

### 服务端点 (Endpoint)
API 端点根据部署区域有所不同：

- 中国内地（China）：`https://dashscope.aliyuncs.com`
- 国际站（International）：`https://dashscope-intl.aliyuncs.com`

常用区域包括：`cn-hangzhou`、`cn-shanghai`、`cn-beijing`（实际调用时无需显式指定区域，通过域名区分即可）。

### 同步调用模式
所有安全与运维 API 均为同步调用：
1. 客户端发送 HTTP 请求（POST 或 GET）
2. 服务端立即返回 JSON 响应
3. 无异步任务或流式响应，无需轮询或处理事件流

请求需包含有效的 `Authorization` 头，响应中包含 `request_id` 用于问题追踪。

## 参数参考

### 生成临时API密钥 (Generate Temporary API Key)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| expire_in_seconds | integer | 否 | 自定义有效期（秒），取值范围 1–1800，默认为 1800 秒（30 分钟） |

### 获取RSA公钥 (Obtain an RSA Public Key)

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| Authorization | string | 是 | Bearer Token 格式的 API 密钥，用于身份认证 |

> 注：`Authorization` 为 HTTP 请求头，非 JSON body 参数。

## 代码示例

### 生成临时API密钥 - Bash - 中国内地

```bash
curl -X POST "https://dashscope.aliyuncs.com/api/v1/tokens?expire_in_seconds=1800" \
-H "Authorization: Bearer $DASHSCOPE_API_KEY"
```

### 生成临时API密钥 - Bash - 国际站

```bash
curl -X POST "https://dashscope-intl.aliyuncs.com/api/v1/tokens?expire_in_seconds=1800" \
-H "Authorization: Bearer $DASHSCOPE_API_KEY"
```

### 获取RSA公钥 - Bash - 所有区域

```bash
curl -X GET 'https://dashscope.aliyuncs.com/api/v1/public-keys/latest' \
--header 'Authorization: Bearer xxx'
```

### RSA公钥响应示例 - JSON

```json
{
    "request_id": "bcb3***",
    "data": {
        "public_key": "MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAnojrB579xgPQN5f46SvoRAiQBPWBaPzWh7hp51fWI+OsQk7KqH0qMcw8i0eK5rfOvJIPujOQgnes1ph9/gKAst9NzXVIl9JJYUSPtzTvOabhp4yvS3KBf9g3xHYVjYgW33SOY74Ue/tgbCXn717rV6gXb4sVvq9XK/1BrDcGbEOQEZEgBTFkm/g3lpWLQtACwwqHffoA9eQtkkz15ZFKosAgbR8LedfIvxAl2zk15REzxXiRcFgc9/tLF0U1t2Sxt9FkQefxYwn6EZawTsRJvf4kqF3MaPdTcDbOp0iSNvCl2qzPSf/F+Oll2CUM1tFAEu81oa4l0WaDR3UtvqOtyQIDAQAB",
        "public_key_id": "1"
    }
}
```

## 常见问题

Q: 临时 API 密钥的有效期最长是多少？
A: 最长为 1800 秒（30 分钟），可通过 `expire_in_seconds` 参数设置更短时间，但不能超过此上限。

Q: 为什么获取 RSA 公钥时返回 401 错误？
A: 请检查 `Authorization` 请求头是否正确设置了有效的永久 API 密钥，格式必须为 `Bearer <your_key>`，且该密钥具备调用权限。

Q: 临时密钥能否用于所有百炼模型调用？
A: 可以。生成的临时密钥具有与永久密钥相同的模型调用权限，但仅在有效期内可用，适合嵌入浏览器或移动 App 等不可信环境。

Q: RSA 公钥多久更新一次？是否需要缓存？
A: 公钥由系统定期轮换，建议每次加密前调用 `/public-keys/latest` 获取最新公钥及对应的 `public_key_id`，并在加密数据中携带该 ID 供服务端解密使用。

Q: 这些安全 API 是否计入模型调用次数或产生额外费用？
A: 这些 API 属于基础设施安全服务，按请求次数计费，但目前不消耗模型 token 配额。具体计费请参考官方定价页面。

## 计费说明

### 计费模式
按请求次数计费（per-request），每次成功调用 `generate_temporary_api_key` 或 `get_rsa_public_key` 均计为一次请求。

### 用量限制
- 临时密钥生成接口：单个永久密钥每分钟最多调用 10 次
- RSA 公钥获取接口：无严格 QPS 限制，但建议合理缓存避免高频调用

> 注：当前未提供免费额度信息，具体配额以阿里云控制台为准。