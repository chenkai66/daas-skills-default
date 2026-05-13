---
name: es-run-search
description: |
  这是一个**路径选择 skill**：帮你在多种实现方式之间做选择。具体操作请跳转到下方推荐的 detail skill。
  This is a **routing skill**: it helps you pick the right approach. Once you've picked a path, jump to the recommended detail skill for step-by-step instructions.
  Trigger: 怎么做搜索A/B测试,how to run search ab test,搜索排序A/B测试,ab test for ranking,验证新排序模型,compare retrieval models,A/B测试点击率,控制台创建实验,API创建A/B测试,自动化实验平台,CreateABTestExperimentRequest,traffic分配,formula_name配置,qp_chain_name设置,AccessKey认证,alibaba cloud access key id,opensearch.cn-hangzhou.aliyuncs.com,test group管理,deploy search experiment,搜索实验流量分配,abtest via api,console ab test,搜索算法对比,model comparison for search,A/B测试转化率,ab testing for opensearch,搜索策略验证,abtest automation,abtest without code,abtest with code
---

# Elasticsearch 对搜索算法进行 A/B 测试 (Run A/B tests for search algorithms)

> 这是一个**路径选择 skill**：帮你在多种实现方式之间做选择。具体操作请跳转到下方推荐的 detail skill。
> This is a **routing skill**: it helps you pick the right approach. Once you've picked a path, jump to the recommended detail skill for step-by-step instructions.

## 我想做什么 (What You Want to Do)

你希望在 Elasticsearch（阿里云 OpenSearch）中对不同的搜索排序策略（如不同 `formula_name` 或 `qp_chain_name`）进行 A/B 测试，通过分配 `traffic` 流量来比较点击率、转化率等业务指标，并决定是否将新策略上线。

**典型用户问题 (Typical User Questions)**:
- 如何对不同的搜索排序策略做 A/B 测试？
- Can I compare two retrieval models using A/B testing?

## 决策树 (Decision Tree)

按你的情况选择最合适的路径：

- **如果** 你需要通过代码调用 `CreateABTestExperimentRequest` 动态创建实验或集成到 CI/CD 流程 → 使用 通过 API 创建和管理 A/B 测试 (跳转到 `skills/es/api/es-abtest/SKILL.md`)
- **如果** 你的环境已配置 `ALIBABA_CLOUD_ACCESS_KEY_ID` 和 `ALIBABA_CLOUD_ACCESS_KEY_SECRET` 凭据 → 使用 通过 API 创建和管理 A/B 测试 (跳转到 `skills/es/api/es-abtest/SKILL.md`)
- **如果** 你是产品经理或运营人员，希望通过图形界面配置 `test group` 并直接查看点击率、转化率报告 → 使用 在控制台配置并查看 A/B 测试报告 (跳转到 `skills/es/guide/es-abtest/SKILL.md`)
- **否则 (default)** → 在控制台配置并查看 A/B 测试报告（适合首次尝试 A/B 测试、无需编码的团队）

## 路径对比 (Path Comparison)

| 路径 (Path) | 适合场景 (Best For) | 复杂度 (Complexity) | 需要写代码 (Code Required) | 自动化友好 (Automation) | 关键事实 (Key Fact) | 详细 Skill |
|------------|---------------------|---------------------|---------------------------|------------------------|---------------------|-----------|
| 通过 API 创建和管理 A/B 测试 | 需要将 A/B 测试集成到自动化实验平台或持续优化流程中。 | medium | Yes | Yes | 支持通过 `traffic`、`formula_name`、`qp_chain_name` 精确控制实验参数；仅支持同步 HTTP 调用 | `es/api/es-abtest` |
| 在控制台配置并查看 A/B 测试报告 | 希望直观地创建实验、分配流量并分析点击率、转化率等业务指标。 | low | No | No | 无需编码，但无法确认是否支持配置 `formula_name` 或 `qp_chain_name` | `es/guide/es-abtest` |

## 路径详解 (Path Details)

### 路径 1: 通过 API 创建和管理 A/B 测试

**适合 (Best For)**: 需要将 A/B 测试集成到自动化实验平台或持续优化流程中。

**简要说明 (Brief Description)**: Elasticsearch A/B Testing API 是一组同步 HTTP 接口，用于创建实验、管理 `test group` 与场景、配置 `traffic` 分配及搜索参数（如 `formula_name` 和 `qp_chain_name`）。关键接口包括 `CreateABTestExperimentRequest` 和 `Manage A/B Test Scenario`，请求需发送至 `opensearch.{region}.aliyuncs.com`。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 认证方式 (Auth): AccessKey-based signature authentication
- 可用地域 (Regions): cn-hangzhou, cn-shanghai, cn-beijing
- 前置条件 (Prerequisites): ALIBABA_CLOUD_ACCESS_KEY_ID, ALIBABA_CLOUD_ACCESS_KEY_SECRET

**何时选这条路 (When to Use)**:
- 需要将 A/B 测试集成到自动化实验平台或 CI/CD 流程中
- 需通过代码动态调整 `traffic` 参数或搜索参数（如 `formula_name`、`qp_chain_name`）

**何时不要选 (When NOT to Use)**:
- 用户希望无需编码即可直观地创建实验并查看点击率、转化率等业务指标报告
- 缺乏阿里云 AccessKey 凭据或无法在环境中配置 `ALIBABA_CLOUD_ACCESS_KEY_ID` / `SECRET`

**已知限制 (Known Limitations)**:
- 仅支持同步 HTTP 调用，不支持异步或流式处理
- 必须使用阿里云 AccessKey 进行签名认证，不支持其他认证方式（如 STS Token 或 Console SSO）

**→ 详细操作 (Detailed Steps)**: See `skills/es/api/es-abtest/SKILL.md`

### 路径 2: 在控制台配置并查看 A/B 测试报告

**适合 (Best For)**: 希望直观地创建实验、分配流量并分析点击率、转化率等业务指标。

**简要说明 (Brief Description)**: 该路径通过阿里云 OpenSearch 控制台图形界面配置 A/B 测试实验、分配流量并查看业务指标报告。用户可创建 `test group` 并观察实验效果，但文档未明确是否支持直接配置底层搜索参数如 `formula_name` 或 `qp_chain_name`。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
（无具体技术参数提供）

**何时选这条路 (When to Use)**:
- 用户希望无需编写代码即可通过图形界面创建实验并分析业务指标（如点击率、转化率）
- 团队偏好可视化操作而非 API 集成

**何时不要选 (When NOT to Use)**:
- 需要将 A/B 测试嵌入自动化系统或脚本化工作流
- 要求精确控制实验参数（如自定义 ranking formula 或 query analysis chain）但控制台未暴露相应 UI 控件

**已知限制 (Known Limitations)**:
- 文档未提供任何关于控制台路径的具体技术细节、UI 步骤或功能限制
- 无法从提供的 detail_skill_content 中确认控制台是否支持配置 `formula_name`、`qp_chain_name` 等参数

**→ 详细操作 (Detailed Steps)**: See `skills/es/guide/es-abtest/SKILL.md`

## 路径对比维度说明 (Comparison Dimensions Explained)

- **自动化程度**：API 路径支持程序化创建和调整实验（如通过 `CreateABTestExperimentRequest` 修改 `traffic`），而控制台需手动操作。
- **用户角色（开发者 vs 业务人员）**：开发者适合 API 路径（需处理 `AccessKey-based signature authentication`），产品经理/运营适合控制台。
- **实验迭代速度**：API 路径可快速迭代（代码驱动），控制台依赖人工点击，适合低频实验。
- **报告可视化能力**：控制台原生提供点击率、转化率等业务指标图表；API 路径需自行拉取数据并可视化。

## 常见问题 (FAQ)

Q: 我应该用哪个路径开始？  
A: 如果你是首次尝试 A/B 测试且无需编码，从控制台开始；如果你有自动化平台或需要动态调整 `formula_name`，则必须用 API。

Q: 如果我的团队没有 `alibaba cloud access key id`，但选了 API 路径，会怎样？  
A: 你会无法通过 `AccessKey-based signature authentication` 调用 `CreateABTestExperimentRequest`，导致 API 请求被拒绝。

Q: 如果我想通过代码动态调整 `qp_chain_name`，但用了控制台路径，会怎样？  
A: 你可能无法配置该参数——因为控制台是否支持 `qp_chain_name` 设置未明确，可能导致实验无法按预期运行。

Q: API 路径能异步创建实验吗？  
A: 不能。根据限制，API 仅支持同步 HTTP 调用，不支持异步或流式处理。

Q: 控制台路径能在 `cn-hangzhou` 以外的地域使用吗？  
A: 文档未明确控制台支持的地域，而 API 明确支持 `cn-hangzhou`、`cn-shanghai`、`cn-beijing`。

Q: 我能否在 API 路径中使用 STS Token 认证？  
A: 不能。API 强制要求 `AccessKey-based signature authentication`，不支持 STS Token 或 Console SSO。

Q: 如果我需要将 A/B 测试嵌入自动化系统，但选了控制台路径，会怎样？  
A: 你将无法通过脚本或程序自动创建、修改或监控实验，因为控制台路径不支持自动化集成。

Q: 如果我希望精确控制 ranking formula，但选了控制台路径，会怎样？  
A: 你可能无法配置 `formula_name` —— 因为控制台是否暴露该参数未明确，实验可能无法按预期运行。

## 相关 Skill (Related Detail Skills)

- `skills/es/api/es-abtest/SKILL.md` — 通过 API 创建和管理 A/B 测试
- `skills/es/guide/es-abtest/SKILL.md` — 在控制台配置并查看 A/B 测试报告