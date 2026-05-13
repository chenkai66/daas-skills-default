---
name: alinux-deploy-model
description: |
  This skill helps users choose the right path to Deploy AI models for inference or training. It covers 3 alternative approaches: [通过AI增强镜像部署模型（Qwen/DeepSeek）, 在ACK中运行AI容器（如PyTorch训练）, 部署受Intel TDX保护的机密AI模型], comparing trade-offs in [部署复杂度, 安全级别, 是否支持自动化, 适用硬件环境]. Use this skill BEFORE diving into implementation details — it routes you to the appropriate detail skill based on your situation.
  Trigger: deploy model, model deployment, serve model, model serving, publish model, 上线模型, 部署模型, 模型上线, 推送模型上线, 怎么部署模型, 如何部署, how to deploy, can I deploy, deploy ML model, 部署AI模型, deploy ai model, Qwen部署, DeepSeek部署, ACK部署模型, TDX部署, deply, modle, make API from model, 模型变服务, deploy 我的模型, 用ACK跑训练, 部署机密模型, confidential AI deploy, run model, launch model, put model online, 让模型上线, how do I deploy, 怎样部署, 能不能部署, 部署怎么做, Qwen-7B-Chat部署, DeepSeek-R1部署, ACK cluster部署, kubectl部署模型, deplloy, moddel, 训炼, 上線, get model running, 让AI跑起来, 搞掂模型部署, 弄好AI上线, deploy with EAS, 用PAI部署, Bailian部署模型, deploy on Alibaba Cloud Linux, GPU跑模型, secure model deploy, 用K8s跑AI, K8s跑AI容器, 跑AI容器, 配置K8s跑模型, K8s部署AI, AI容器配置, 怎么用K8s跑, K8s运行AI模型, 在K8s上跑AI
---

# Alibaba Cloud Linux 部署AI模型用于推理或训练 (Deploy AI models for inference or training)

> 这是一个**路径选择 skill**：帮你在多种实现方式之间做选择。具体操作请跳转到下方推荐的 detail skill。  
> This is a **routing skill**: it helps you pick the right approach. Once you've picked a path, jump to the recommended detail skill for step-by-step instructions.

## 我想做什么 (What You Want to Do)

在阿里云Linux（Alibaba Cloud Linux 3.2104 LTS）环境中，将AI模型（如Qwen-7B-Chat、DeepSeek-R1或自定义PyTorch模型）部署为可运行的推理或训练服务，可能涉及GPU加速、容器编排或硬件级安全保护。

**典型用户问题 (Typical User Questions)**:
- 如何在阿里云Linux上部署Qwen-7B模型？
- Can I deploy a private AI model with TDX protection?

## 决策树 (Decision Tree)

按你的情况选择最合适的路径：

- **如果** 你要部署的是 **Qwen-7B-Chat、DeepSeek-R1 或 ChatGLM3-6B**，且希望使用图形化控制台快速启动 → 使用 **通过AI增强镜像部署模型（Qwen/DeepSeek）** (跳转到 [`skills/alinux/guide/alinux-ai/SKILL.md`](skills/alinux/guide/alinux-ai/SKILL.md))
- **如果** 你已在 **ACK cluster** 中运行工作负载，并通过 **kubectl create -f** 提交任务（如使用 **pytorch-training-cpu.yaml**） → 使用 **在ACK中运行AI容器（如PyTorch训练）** (跳转到 [`skills/alinux/guide/alinux-container/SKILL.md`](skills/alinux/guide/alinux-container/SKILL.md))
- **如果** 你的模型属于敏感资产，需满足 **MLPS 2.0 Level 3** 合规要求，并在 **Intel TDX** 可信执行环境中运行 → 使用 **部署受Intel TDX保护的机密AI模型** (跳转到 [`skills/alinux/guide/alinux-security/SKILL.md`](skills/alinux/guide/alinux-security/SKILL.md))
- **否则 (default)** → **通过AI增强镜像部署模型（Qwen/DeepSeek）** 是最通用的起点，适用于主流大模型的单机GPU/CPU部署，无需Kubernetes或机密计算前提。

## 路径对比 (Path Comparison)

| 路径 (Path) | 适合场景 (Best For) | 复杂度 (Complexity) | 需要写代码 (Code Required) | 自动化友好 (Automation) | 关键事实 (Key Fact) | 详细 Skill |
|------------|---------------------|---------------------|---------------------------|------------------------|---------------------|-----------|
| 通过AI增强镜像部署模型（Qwen/DeepSeek） | 需要在GPU或分布式环境中快速部署主流大模型（如Qwen、DeepSeek）的用户。 | medium | No | Yes | 支持实例类型包括 ecs.gn6i-c4g1.xlarge、ecs.g8a.4xlarge、ecs.g8i.4xlarge | `alinux/guide/alinux-ai` |
| 在ACK中运行AI容器（如PyTorch训练） | 已在Kubernetes（ACK）环境中，希望通过容器化方式运行AI工作负载的用户。 | medium | Yes | Yes | 需授权 AliyunSysomFullAccess 策略以启用 Pod Diagnosis 和 Memory Panoramic Analysis | `alinux/guide/alinux-container` |
| 部署受Intel TDX保护的机密AI模型 | 对模型隐私和数据安全有高要求，需使用机密计算技术的场景。 | high | Yes | No | 仅在北京I区等特定区域支持 ecs.g8i.4xlarge TDX实例，需开放22/9090/7860/50005端口 | `alinux/guide/alinux-security` |

## 路径详解 (Path Details)

### 路径 1: 通过AI增强镜像部署模型（Qwen/DeepSeek）

**适合 (Best For)**: 需要在GPU或分布式环境中快速部署主流大模型（如Qwen、DeepSeek）的用户。

**简要说明 (Brief Description)**: 使用阿里云AI容器（AC2 container）镜像在ECS实例上部署Qwen-7B-Chat或DeepSeek-R1，通过控制台选择Alibaba Cloud Linux 3.2104 LTS镜像、指定GPU实例（如ecs.gn6i-c4g1.xlarge）、配置Assign Public IPv4 Address和至少100 GiB数据盘即可启动。支持Slow Node Detection功能用于诊断分布式训练性能问题。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 计费 (Billing): 按量付费（带宽计费方式为按使用流量）
- 支持运行时 (Runtimes): Qwen-7B-Chat, DeepSeek-R1, ChatGLM3-6B
- 支持实例类型: ecs.gn6i-c4g1.xlarge

**何时选这条路 (When to Use)**:
- 需要快速部署Qwen-7B-Chat等主流大模型且无需修改模型代码
- 用户偏好图形化控制台操作而非命令行
- 已有明确GPU/CPU实例规格需求（如ecs.gn6i-c4g1.xlarge）
- 需要使用Slow Node Detection功能排查分布式训练性能问题

**何时不要选 (When NOT to Use)**:
- 需要部署非Qwen/DeepSeek/ChatGLM系列的自定义模型
- 要求自动化CI/CD流水线部署（此路径需手动控制台操作）
- 需要Kubernetes原生调度能力（应选择ACK容器路径）
- 模型需要Intel TDX机密计算保护（应选择安全路径）

**已知限制 (Known Limitations)**:
- 仅支持特定大模型（Qwen、DeepSeek、ChatGLM），不支持任意自定义模型
- 需要手动创建ECS实例并配置网络存储，无法自动扩缩容
- DeepSeek-R1分布式部署无直接控制台步骤，需额外配置NFS文件系统
- 慢节点诊断功能依赖已知训练任务Pod名称和NCCL版本信息

**→ 详细操作 (Detailed Steps)**: See `skills/alinux/guide/alinux-ai/SKILL.md`

### 路径 2: 在ACK中运行AI容器（如PyTorch训练）

**适合 (Best For)**: 已在Kubernetes（ACK）环境中，希望通过容器化方式运行AI工作负载的用户。

**简要说明 (Brief Description)**: 在ACK cluster中使用AC2 images运行PyTorch训练任务，通过kubectl create -f提交pytorch-training-cpu.yaml定义的任务。需预先安装kubectl、获取kubeconfig，并为RAM用户授权AliyunSysomFullAccess以启用Pod Diagnosis和Memory Panoramic Analysis等深度诊断功能。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 支持运行时 (Runtimes): PyTorch
- 认证方式 (Auth): 未明确 (not specified)
- 权限要求: 未明确 (not specified)

**何时选这条路 (When to Use)**:
- 已在使用ACK Kubernetes集群管理AI工作负载
- 需要通过kubectl命令集成到现有CI/CD流程
- 要求容器化PyTorch训练任务与集群其他服务统一编排
- 需要使用Pod内存全景分析等深度诊断功能

**何时不要选 (When NOT to Use)**:
- 无Kubernetes使用经验或未部署ACK集群
- 需要图形化界面一键部署模型（应选择AI增强镜像路径）
- 模型需Intel TDX机密计算保护（此路径无相关支持）
- 仅需单机推理无需容器编排（过度复杂化）

**已知限制 (Known Limitations)**:
- 必须预先创建ACK集群，无法直接从零开始部署
- 实际训练任务通过kubectl命令行执行，无图形化训练作业提交界面
- Pod诊断功能仅支持ACK托管集群/Serverless集群/ACS集群
- 需要手动编写YAML文件定义训练任务（如pytorch-training-cpu.yaml）

**→ 详细操作 (Detailed Steps)**: See `skills/alinux/guide/alinux-container/SKILL.md`

### 路径 3: 部署受Intel TDX保护的机密AI模型

**适合 (Best For)**: 对模型隐私和数据安全有高要求，需使用机密计算技术的场景。

**简要说明 (Brief Description)**: 在支持Intel TDX的实例上，启用Confidential VM选项，使用Alibaba Cloud Linux 3.2104 LTS镜像部署Qwen-7B-Chat模型。需配置安全组开放22/9090/7860/50005端口，并通过Security Center执行MLPS 2.0 Level 3基线检查以满足合规要求。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 支持实例类型: 未明确 (not specified)
- 区域可用性: 未明确 (not specified)
- 镜像要求: Alibaba Cloud Linux 3.2104 LTS 64-bit
- 合规标准: MLPS 2.0 Level 3

**何时选这条路 (When to Use)**:
- 模型涉及敏感数据需Intel TDX硬件级加密保护
- 合规要求满足MLPS 2.0三级等保基线检查
- 需在可信执行环境（TEE）中运行私有Qwen-7B-Chat模型
- 要求远程证明（Remote attestation）验证运行环境完整性

**何时不要选 (When NOT to Use)**:
- 无机密计算需求（普通部署更简单高效）
- 模型非Qwen-7B-Chat（文档未提及其他模型支持）
- 所在区域无TDX实例（如非北京I区）
- 无法开放安全组所需端口（如企业严格网络策略）

**已知限制 (Known Limitations)**:
- 仅支持特定区域（如北京I区）的TDX实例
- 仅明确提及Qwen-7B-Chat模型支持，未提及其他模型兼容性
- 需要手动配置安全组规则开放多个特定端口
- 依赖Confidential VM功能，普通ECS实例无法使用

**→ 详细操作 (Detailed Steps)**: See `skills/alinux/guide/alinux-security/SKILL.md`

## 路径对比维度说明 (Comparison Dimensions Explained)

- **部署复杂度**: 指从零开始到模型运行所需的步骤数量和技术门槛。AI增强镜像路径仅需控制台点击；ACK路径需YAML和kubectl；TDX路径需安全组和合规配置。
- **安全级别**: 普通部署无硬件隔离；TDX路径提供Intel TDX可信执行环境，满足MLPS 2.0 Level 3等保要求。
- **是否支持自动化**: AI增强镜像和ACK路径可通过API或脚本集成到CI/CD；TDX路径依赖手动控制台操作，自动化友好性低。
- **适用硬件环境**: AI增强镜像支持多种GPU实例（如ecs.gn6i-c4g1.xlarge）；ACK路径依赖集群节点类型；TDX路径仅限ecs.g8i.4xlarge等TDX实例。

## 常见问题 (FAQ)

Q: 我应该用哪个路径开始？  
A: 如果你部署的是Qwen-7B-Chat或DeepSeek-R1且无特殊安全要求，优先选择“通过AI增强镜像部署模型”路径，它提供最简控制台体验。

Q: 如果我的模型是自定义PyTorch模型但用了AI增强镜像路径，会怎样？  
A: 你会遇到限制：该路径仅支持Qwen、DeepSeek、ChatGLM系列模型，无法加载自定义模型，必须改用ACK容器路径。

Q: 如果我在非北京区域尝试部署TDX保护模型，会怎样？  
A: 你会失败，因为TDX实例（如ecs.g8i.4xlarge）仅在特定区域（如北京I区）可用，其他区域无法创建Confidential VM。

Q: 如果我已有ACK集群但选择AI增强镜像路径部署Qwen-7B-Chat，有什么损失？  
A: 你将失去Kubernetes的弹性调度、服务发现和统一监控能力，且无法使用Pod Diagnosis或Memory Panoramic Analysis进行深度诊断.

Q: 部署DeepSeek-R1时能否自动扩缩容？  
A: 不能。AI增强镜像路径需手动创建ECS实例，无法自动扩缩容；若需弹性能力，应考虑将模型容器化后部署到ACK集群。

Q: 使用ACK路径是否需要额外授权？  
A: 是的，RAM用户必须被授予AliyunSysomFullAccess和AliyunECSReadOnlyAccess策略，否则无法使用Pod Diagnosis等系统诊断功能。

Q: 如果我部署的是非Qwen-7B-Chat模型但选择了TDX路径，会怎样？  
A: 你会遇到限制：该路径仅明确支持Qwen-7B-Chat模型，其他模型兼容性未提及，可能导致部署失败或功能异常。

Q: 如果我无ACK集群但选择了ACK容器路径，会怎样？  
A: 你会无法继续：该路径要求必须预先创建ACK集群，否则无法提交kubectl任务或使用诊断功能。

## 相关 Skill (Related Detail Skills)

- `skills/alinux/guide/alinux-ai/SKILL.md` — 通过AI增强镜像部署模型（Qwen/DeepSeek）
- `skills/alinux/guide/alinux-container/SKILL.md` — 在ACK中运行AI容器（如PyTorch训练）
- `skills/alinux/guide/alinux-security/SKILL.md` — 部署受Intel TDX保护的机密AI模型