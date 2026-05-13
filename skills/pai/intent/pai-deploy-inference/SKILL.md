---
name: pai-deploy-inference
description: |
  This skill helps users choose the right path to Deploy a model for online inference. It covers 3 alternative approaches: [Designer可视化部署, EAS REST API部署, 在线评估任务部署], comparing trade-offs in [是否需要编码, 自动化能力, 适用场景（生产服务 vs 评估）, 配置灵活性]. Use this skill BEFORE diving into implementation details — it routes you to the appropriate detail skill based on your situation.
  Trigger: deploy model, how to deploy, 部署模型, model deployment, serve model, 模型上线, deploy ML model, model serving, 推送模型上线, 怎么部署模型, 如何部署, can I deploy without code, Designer deploy, EAS deploy, deploy via API, 在线推理部署, 部署训练好的模型, make API from model, model as service, 模型变服务, deply, deploye, deploy 我的模型, PAI deploy, 部署大模型API, deploy LLM, 在线评估部署, publish model, 上线我的模型, how do I serve a model, 怎么把模型上线, 如何用EAS部署, Deploy to EAS, CreateService, ListInferenceJobs, modle deploy, 训陈模型部署, 上现模型, get my model running, 搞定模型部署, 弄好在线推理, deploy with PAI, 用 Designer 部署, EAS 部署大模型, deploy my LLM online, 怎么无代码部署, can I use EAS without coding, 模型部署成API, serve trained model, deploy on PAI, 部署后怎么调用, EAS部署需要, deplot model, PAI支持自动扩缩容, 用EAS部署要多久, 部署需要写Dockerfile, real-time inference, 自动扩缩容, 部署要多久, EAS部署需要写Dockerfile吗, deploy model for real-time
---

# Platform for AI (PAI) 部署模型用于在线推理 (Deploy a model for online inference)

> 这是一个**路径选择 skill**：帮你在多种实现方式之间做选择。具体操作请跳转到下方推荐的 detail skill。  
> This is a **routing skill**: it helps you pick the right approach. Once you've picked a path, jump to the recommended detail skill for step-by-step instructions.

## 我想做什么 (What You Want to Do)

You want to take a trained machine learning or large language model and expose it as an online inference endpoint—either for production serving, A/B testing, or automated evaluation—using Alibaba Cloud’s Platform for AI (PAI).

**典型用户问题 (Typical User Questions)**:
- How do I deploy my trained model as an API endpoint?
- Can I deploy a model without writing code?
- 怎样用EAS部署大模型？
- Designer能直接部署模型吗？

## 决策树 (Decision Tree)

按你的情况选择最合适的路径：

- **如果** 你希望使用拖拽式界面、无需编写代码，且模型来自 Model Gallery 或已通过 **Make Pipeline model** 组件打包 → 使用 **Designer可视化部署** (跳转到 `skills/pai/guide/pai-deployment/SKILL.md`)
- **如果** 你需要通过脚本或 CI/CD 自动创建服务，或需使用 **CreateService** API 精细控制配置 → 使用 **EAS REST API部署** (跳转到 `skills/pai/api/pai-model/SKILL.md`)
- **如果** 你的目标是基于生产环境中的 **PaiLLMTrace API** 数据对 LLM 应用进行效果评估，并使用 **pai-judge** 打分 → 使用 **在线评估任务部署** (跳转到 `skills/pai/api/pai-eval/SKILL.md`)
- **否则 (default)** → **Designer可视化部署** 是最安全的起点，适合快速验证和无代码用户。

## 路径对比 (Path Comparison)

| 路径 (Path) | 适合场景 (Best For) | 复杂度 (Complexity) | 需要写代码 (Code Required) | 自动化友好 (Automation) | 关键事实 (Key Fact) | 详细 Skill |
|------------|---------------------|---------------------|---------------------------|------------------------|---------------------|-----------|
| Designer可视化部署 | 通过拖拽组件构建Pipeline并一键部署，适合无代码偏好用户。 | medium | No | No | 仅支持 Model Gallery 一键部署；Pipeline 模型限 Flink ML/Alink 格式 | `pai/guide/pai-deployment` |
| EAS REST API部署 | 通过编程方式创建和管理模型服务，适合CI/CD集成和高级配置需求。 | medium | Yes | Yes | 使用 **Authorization: Bearer** 和 **JSON payload** 调用 **region-specific endpoints**（如 cn-hangzhou） | `pai/api/pai-model` |
| 在线评估任务部署 | 部署模型用于A/B测试或在线评估，支持Qwen、GPT等主流大模型。 | medium | Yes | Yes | 仅用于 **trace evaluation**，依赖 **SamplingFrequencyMinutes** 和 **EvaluationConfig** | `pai/api/pai-eval` |

## 路径详解 (Path Details)

### 路径 1: Designer可视化部署

**适合 (Best For)**: 通过拖拽组件构建Pipeline并一键部署，适合无代码偏好用户。

**简要说明 (Brief Description)**: This GUI-based workflow in **Machine Learning Designer** lets you use components like **Deploy to EAS**, **Make Pipeline model**, and **Model List** to package and deploy models without code. You can also use **Update EAS Service (Beta)** to modify existing services via the console. The workflow supports **Visualized Modeling** for pipeline construction.

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 自定义 Docker (Custom Docker): Yes

**何时选这条路 (When to Use)**:
- User prefers no-code interface with drag-and-drop components
- Deploying pipeline models packaged via **Make Pipeline model** component
- Quick prototyping without writing deployment scripts

**何时不要选 (When NOT to Use)**:
- Need CI/CD integration or automated deployment workflows
- Require custom Docker images with complex dependencies not covered by built-in processors
- Advanced configuration like precise resource quotas or custom health checks needed

**已知限制 (Known Limitations)**:
- Only supports models from Model Gallery for one-click deployment; OSS/custom training jobs require custom deployment
- Pipeline models limited to Flink ML/Alink formats
- No programmatic control — all operations require manual console interaction
- Cannot integrate with CI/CD pipelines due to lack of API/scripting support

**→ 详细操作 (Detailed Steps)**: See `skills/pai/guide/pai-deployment/SKILL.md`

### 路径 2: EAS REST API部署

**适合 (Best For)**: 通过编程方式创建和管理模型服务，适合CI/CD集成和高级配置需求。

**简要说明 (Brief Description)**: This programmatic approach uses the **CreateService** REST API with **Authorization: Bearer** header and a **JSON payload** to deploy models to Elastic Algorithm Service (EAS). It supports **synchronous API** calls and works with **region-specific endpoints** such as `cn-hangzhou`, `cn-shanghai`, and `cn-beijing`. You can list services using **ListInferenceJobs**.

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- regions_available: cn-hangzhou, cn-shanghai, cn-beijing
- auth_method: Bearer Token via Authorization header

**何时选这条路 (When to Use)**:
- Need CI/CD integration with scripted deployments
- Require programmatic management of model services (create/list/delete)
- Prefer infrastructure-as-code approaches over console UI
- Working in environments where console access is restricted

**何时不要选 (When NOT to Use)**:
- User lacks programming experience or prefers visual interfaces
- Model requires specific runtime configurations only documented in GUI paths
- Need to leverage built-in processors with auto-configured settings
- Deployment involves complex pipeline models requiring **Machine Learning Designer**-specific components

**已知限制 (Known Limitations)**:
- Does not specify supported model frameworks or runtimes in API documentation
- No direct mention of instance type configuration in API parameters
- Limited to synchronous request-response pattern with no async/job queuing
- Requires manual construction of JSON payloads for service configuration

**→ 详细操作 (Detailed Steps)**: See `skills/pai/api/pai-model/SKILL.md`

### 路径 3: 在线评估任务部署

**适合 (Best For)**: 部署模型用于A/B测试或在线评估，支持Qwen、GPT等主流大模型。

**简要说明 (Brief Description)**: This API-driven system creates **trace evaluation** tasks using **CreateOnlineEvalTask**, which samples production LLM application data via the **PaiLLMTrace API**. Evaluation uses judge models like **pai-judge**, **Qwen**, or **GPT**, configured through **EvaluationConfig** with parameters like **SamplingFrequencyMinutes**.

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- auth_method: Bearer Token via Authorization header

**何时选这条路 (When to Use)**:
- Need to evaluate LLM application performance using production trace data
- Require automated scoring with LLM-as-a-Judge (**Qwen/GPT/pai-judge**)
- Want to monitor model quality over time with scheduled evaluations
- Have existing trace instrumentation in LLM application

**何时不要选 (When NOT to Use)**:
- Deploying a model for standard inference (not evaluation)
- No trace data available from production application
- Need real-time inference endpoints rather than batch evaluation
- Working with non-LLM models (e.g., traditional ML classifiers)

**已知限制 (Known Limitations)**:
- Only evaluates LLM applications with existing trace data — cannot deploy standalone inference services
- Requires specific trace data format with query/answer/context fields
- Limited to evaluation scenarios — not for production inference serving
- Judge models (**pai-judge**, themis) are fixed — no custom evaluation model support

**→ 详细操作 (Detailed Steps)**: See `skills/pai/api/pai-eval/SKILL.md`

## 路径对比维度说明 (Comparison Dimensions Explained)

- **是否需要编码**: Designer可视化部署完全无需代码；其他两条路径均需编写代码调用 API。
- **自动化能力**: 仅 EAS REST API部署 和 在线评估任务部署 支持脚本化和 CI/CD 集成；Designer 依赖手动操作。
- **适用场景（生产服务 vs 评估）**: Designer 和 EAS API 用于生产推理服务；在线评估任务部署 专用于模型效果评测，不能提供实时 API。
- **配置灵活性**: EAS REST API部署 允许完全自定义 **JSON payload**；Designer 提供有限表单选项；在线评估任务部署 的 **EvaluationConfig** 仅控制评估参数。

## 常见问题 (FAQ)

Q: 我应该用哪个路径开始？  
A: 如果你是首次尝试部署且无编程经验，从 **Designer可视化部署** 开始。如果你已有 trace 数据并想评估 LLM 效果，选 **在线评估任务部署**。若需自动化或精细控制，直接使用 **EAS REST API部署**。

Q: 如果我的模型是传统分类器（非LLM），但用了 **在线评估任务部署**，会怎样？  
A: 你会失败——该路径 **仅支持 LLM 应用**，且要求输入数据来自 **PaiLLMTrace API**。非LLM模型无法被评估。

Q: 如果我需要在 CI/CD 中自动部署，但选了 **Designer可视化部署**，会怎样？  
A: 你会无法实现自动化——Designer **不提供 API 或 CLI**，所有操作必须手动在控制台完成，**无法集成到流水线**。

Q: **EAS REST API部署** 支持哪些区域？  
A: 目前支持 **cn-hangzhou**、**cn-shanghai** 和 **cn-beijing** 的 **region-specific endpoints**。

Q: 我能否用 **Designer可视化部署** 部署自定义训练的 PyTorch 模型？  
A: 可以，但需先将模型上传至 OSS 并授权 PAI 访问，且不能使用“一键部署”——必须通过自定义部署流程，不如 EAS API 灵活。

Q: **在线评估任务部署** 能替代生产推理服务吗？  
A: 不能。它只用于 **trace evaluation**，不提供 **synchronous API** 给用户调用。生产服务必须用 Designer 或 EAS API 部署。

Q: 如果我的 Pipeline 模型不是 Flink ML/Alink 格式，还能用 **Designer可视化部署** 吗？  
A: 不能。Designer 的 **Make Pipeline model** 组件 **仅支持 Flink ML/Alink 格式**，其他格式需改用 EAS API 部署。

Q: 如果我想用拖拽方式部署但模型不在 Model Gallery，会怎样？  
A: Designer可视化部署 对非 Model Gallery 模型（如 OSS 或自定义训练产出）**不支持一键部署**，需走自定义部署流程，体验不如 EAS API 直接。

Q: 如果我需要精确控制资源配额或健康检查策略，但选了 Designer可视化部署，会怎样？  
A: Designer **不支持高级配置如精确资源配额或自定义健康检查**，这类需求应使用 EAS REST API部署。

## 相关 Skill (Related Detail Skills)

- `skills/pai/guide/pai-deployment/SKILL.md` — Designer可视化部署
- `skills/pai/api/pai-model/SKILL.md` — EAS REST API部署
- `skills/pai/api/pai-eval/SKILL.md` — 在线评估任务部署