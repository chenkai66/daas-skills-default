---
name: alinux-ai
description: |
  This guide covers step-by-step console operations for deploying AI models (including Qwen-7B-Chat, DeepSeek-R1, and ChatGLM3-6B), optimizing AI training performance, diagnosing slow nodes in distributed training, and securely deploying private models using confidential computing on Alibaba Cloud Linux. It includes instructions for creating GPU- or CPU-accelerated ECS instances, configuring networking and storage, and using the AI container deployment and slow node detection features in the web console.
  Trigger: AI, AMD, Alinux3, ChatGLM, DeepSeek, GPU, Intel, Intel TDX, NVIDIA, Qwen, R1, console, dashboard, vLLM, 保护, 全量, 分布式, 增强, 安全部署, 实践, 性能, 性能优化, 慢节点, 控制台, 推理, 操作, 机密AI, 模型, 界面, 私有, 管理台, 训练, 诊断, 部署, 页面
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [部署AI模型用于推理或训练](../../intent/alinux-deploy-model/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# Alibaba Cloud Linux AI计算与模型部署 (AI Computing and Model Deployment) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 部署AI模型 (Deploy AI Model) | Console > ECS > Instances > Create Instance | Alibaba Cloud Linux 3.2104 LTS 64-bit image, GPU/CPU instance type, public IP configuration | Deploy Qwen-7B-Chat on NVIDIA GPU or ChatGLM3-6B on AMD CPU using AI container images |
| 部署私有模型 (Deploy Private Model) | Console > ECS > Instances > Create Instance | TDX confidential computing instance support, security group rules | Deploy Intel TDX-protected private Qwen-7B-Chat model using Confidential AI solution |
| 诊断慢节点 (Diagnose Slow Nodes) | Console > ECS > Instances > Slow Node Detection | Training task pod name, NCCL version info | Detect and analyze slow nodes affecting distributed training performance |
| 部署DeepSeek-R1 (Deploy DeepSeek-R1) | — | GPU instances with ≥1400 GB total GPU memory, NFS file system, Alibaba Cloud Linux 3 | Distributed deployment of full DeepSeek-R1 using vLLM container image (no direct console steps) |
| AI训练性能优化 (AI Training Performance Optimization) | — | Docker installed, network configured | Use Alibaba Cloud Linux 3 AI Extension Edition with PyTorch, CUDA, open_clip, BEVFormer (no direct console steps) |

## 操作步骤

### 部署AI模型 (Deploy AI Model)

**Navigation**: Console > ECS > Instances > Create Instance

**Prerequisites**:
- Alibaba Cloud Linux 3.2104 LTS 64-bit image
- For NVIDIA GPU: instance type with at least 16 GiB GPU memory (e.g., ecs.gn6i-c4g1.xlarge)
- For AMD CPU: instance type such as ecs.g8a.4xlarge
- Public IP address with pay-by-traffic billing
- At least 100 GiB data disk

**Steps**:

1. Go to the instance creation page  
   - Element: **instance buy page** (link) — top navigation panel  
   - Notes: Navigate to https://ecs-buy.aliyun.com/wizard/

2. Configure instance type  
   - Element: **Instance** (dropdown) — main content area  
   - Notes: Select **ecs.gn6i-c4g1.xlarge** for NVIDIA GPU or **ecs.g8a.4xlarge** for AMD CPU

3. Select operating system image  
   - Element: **Image** (dropdown) — main content area  
   - Notes: Choose **Alibaba Cloud Linux 3.2104 LTS 64-bit**

4. Enable public IP address  
   - Element: **Assign Public IPv4 Address** (checkbox) — network settings section  
   - Notes: Also set bandwidth billing method to **Pay-by-traffic** and maximum bandwidth to **100**

5. Configure data disk size  
   - Element: **Data Disk** (text_input) — storage settings section  
   - Notes: Enter **100 GiB** or higher

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Instance | dropdown | Yes | ecs.gn6i-c4g1.xlarge, ecs.g8a.4xlarge, other instance types | Select an instance type with sufficient GPU/CPU and memory for Qwen-7B-Chat or ChatGLM3-6B |
| Image | dropdown | Yes | Alibaba Cloud Linux 3.2104 LTS 64-bit | Operating system image required for AI container compatibility |
| Public IP Address | checkbox | Yes | Assign Public IPv4 Address | Enables remote access to the deployed model |
| Bandwidth Billing Method | dropdown | Yes | Pay-by-traffic | Recommended for cost efficiency during inference |
| Maximum Bandwidth | number_input | Yes | — | Set to 100 Mbps for adequate throughput |
| Data Disk | text_input | Yes | — | Minimum 100 GiB to store model weights and dependencies |

### 部署私有模型 (Deploy Private Model)

**Navigation**: Console > ECS > Instances > Create Instance

**Prerequisites**:
- Access to TDX confidential computing instances
- Security group allowing inbound traffic on ports 22, 9090, 7860, and 50005
- Alibaba Cloud Linux 3.2104 LTS 64-bit image with Confidential VM support

**Steps**:

1. Create a new ECS instance  
   - Element: **Create Instance** (button) — top-right corner  
   - Notes: Select **China (Beijing) Zone I**, instance type **ecs.g8i.4xlarge**, and ensure **Confidential VM** is enabled

2. Configure security group rules  
   - Element: **Security Group Configuration** (link) — left navigation panel  
   - Notes: Add rules to allow TCP traffic on ports **22** (SSH), **9090**, **7860**, and **50005** for model inference and attestation

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Region and Zone | dropdown | Yes | China (Beijing) Zone I | Only specific zones support Intel TDX confidential instances |
| Instance Type | dropdown | Yes | ecs.g8i.4xlarge | Provides sufficient memory for encrypted Qwen-7B-Chat model loading |
| Image | dropdown | Yes | Alibaba Cloud Linux 3.2104 LTS 64-bit | Must be used with Confidential VM option for Intel TDX protection |

### 诊断慢节点 (Diagnose Slow Nodes)

**Navigation**: Console > ECS > Instances > Slow Node Detection

**Prerequisites**:
- Active or completed distributed training job
- Knowledge of the training task’s pod name (used as Training Task ID)
- NCCL version used in training (for context, though not entered in UI)

**Steps**:

1. Enter training task identifier  
   - Element: **训练任务ID** (text_input) — top of diagnosis page  
   - Notes: Input the pod name of your training job (e.g., `training-job-abc123`)

2. Specify diagnosis duration  
   - Element: **运行时长** (text_input) — next to training task ID  
   - Notes: Enter duration in seconds (e.g., `300` for 5 minutes of profiling)

3. Submit and view results  
   - Element: **Submit** (button) — after filling fields  
   - Notes: After submission, wait for analysis to complete. A new **分析ID** appears in the history table.

4. Review diagnosis report  
   - Element: **分析ID** (link) — in historical results section  
   - Notes: Click to view detailed perfetto-based report identifying slow nodes and bottlenecks

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| 训练任务ID | text_input | Yes | — | The pod name of your distributed training job |
| 运行时长 | number_input | Yes | — | Duration (in seconds) for which to collect performance traces |

## 常见问题

Q: Where can I find the Slow Node Detection feature in the console?
A: Navigate to Console > ECS > Instances, then look for the "Slow Node Detection" tab or section in the instance management page. It may appear under AI diagnostics or performance tools.

Q: Can I modify the instance type or image after creating an ECS instance for AI deployment?
A: No, core configurations like instance type and OS image cannot be changed after creation. You must create a new instance if changes are needed.

Q: What permissions are required to deploy models using Confidential AI with Intel TDX?
A: Your RAM user must have permissions to create ECS instances in TDX-supported zones, manage security groups, and access KMS for key management (if used). The primary account typically has these by default.

Q: Why is a 100 GiB data disk recommended for Qwen-7B-Chat deployment?
A: The Qwen-7B-Chat model weights, Docker layers, and runtime dependencies require significant storage. 100 GiB ensures sufficient space for smooth operation and avoids disk-full errors during inference.

Q: Do I need to manually install Docker when using the AI container deployment method?
A: No, the Alibaba Cloud Linux 3.2104 LTS 64-bit image used in these guides comes preconfigured with Docker and NVIDIA container runtime for GPU instances, enabling immediate container deployment.