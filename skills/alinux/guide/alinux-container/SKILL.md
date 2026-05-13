---
name: alinux-container
description: |
  This guide covers step-by-step console operations for Alibaba Cloud Linux Container Management, including Pod diagnosis in ACK/ACS clusters and running PyTorch training workloads using AC2 images. It details navigation paths, UI interactions, form configurations, and prerequisites for performing these tasks through the web console.  
  Trigger: 控制台,console,操作,界面,管理台,dashboard,页面,容器,Pod,ACK,AC2,诊断,最佳实践,集群管理,系统诊断,内存全景分析,OOM诊断,共享内存泄漏,kubectl,PyTorch训练,AC2镜像,Alibaba Cloud AI Containers,容器编排
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [部署AI模型用于推理或训练](../../intent/alinux-deploy-model/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# Alibaba Cloud Linux 容器管理 (Container Management) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前置条件 | 说明 |
|------|-----------|---------|------|
| Pod诊断 (Pod Diagnosis) | Console > Operating System > System Diagnosis | RAM user must have AliyunECSReadOnlyAccess and AliyunSysomFullAccess policies; console service enabled | Diagnose memory or OOM issues for a specific pod in an ACK/ACS cluster by namespace and name |
| 运行PyTorch训练 (Run PyTorch Training) | Console > ACK > Clusters > Create Cluster | ACK cluster with at least one available node; kubectl installed locally | Deploy and manage a PyTorch training job using AC2 container images via kubectl commands |

## 操作步骤

### Pod诊断 (Pod Diagnosis)

**Navigation**: Console > Operating System > System Diagnosis

**Prerequisites**:
- RAM user must have attached **AliyunECSReadOnlyAccess** and **AliyunSysomFullAccess** system policies
- Console permissions must be enabled for the user
- First-time users must enable the Operating System Console service

**Steps**:

1. Navigate to the **Operating System Console - System Diagnosis** page  
   - Element: **Operating System Console - System Diagnosis** (link) — upper-left corner of the page  
   - Notes: You may be redirected to enable the service on first access

2. Select the pod diagnosis mode  
   - Element: **Select the pod diagnosis mode** (dropdown) — main content area  

3. Enter required parameters: Cluster ID, Diagnosis Type, Pod Namespace, and Pod Name  
   - Element: **Run Diagnosis** (button) — form submission area  
   - Notes: This example uses the **Memory Panoramic Analysis** diagnosis item; ensure the cluster is an ACK managed cluster, ACK Serverless cluster, or ACS cluster

4. Wait for the diagnosis to complete, then view the report  
   - Element: **View Report** (button) — diagnosis results area  
   - Notes: After clicking **Run Diagnosis**, wait for the job to finish before the **View Report** button becomes active

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Cluster ID | text_input | Yes | — | Enter the cluster ID for the pod you want to diagnose |
| Diagnosis Type | dropdown | Yes | Memory Panoramic Analysis, Other Types | Select the type of diagnosis to perform |
| Pod Namespace | text_input | Yes | — | Enter the Kubernetes namespace of the pod |
| Pod Name | text_input | Yes | — | Enter the name of the pod to diagnose |

### 运行PyTorch训练 (Run PyTorch Training)

**Navigation**: Console > ACK > Clusters > Create Cluster

**Prerequisites**:
- An ACK cluster already created with at least one available node
- **kubectl** tool installed on your local machine
- Access to the cluster’s kubeconfig file (obtainable from the ACK console)

**Steps**:

1. Create an ACK cluster if not already done  
   - Element: **创建集群** (button) — 集群管理页面 (Clusters Management page)  
   - Notes: Ensure the cluster has at least one worker node ready for scheduling

2. Connect to the ACK cluster using kubectl  
   - Element: **kubectl工具** (link) — 集群详情页面 (Cluster Details page)  
   - Notes: Click this link to download the kubeconfig file and follow instructions to configure kubectl locally

3. Create a Pod YAML file for PyTorch training  
   - Element: **vim pytorch-training-cpu.yaml** (text_input) — terminal  
   - Notes: The file should specify the AC2 PyTorch CPU or GPU image (e.g., `registry.cn-hangzhou.aliyuncs.com/ac2/pytorch:2.1-cpu`)

4. Deploy the training Pod  
   - Element: **kubectl create -f pytorch-training-cpu.yaml** (text_input) — terminal  
   - Notes: Execute this command in your terminal; successful creation returns "pod/pytorch-training-cpu created"

5. Monitor Pod status until it reaches **Running**  
   - Element: **kubectl get pods** (text_input) — terminal  
   - Notes: Repeat this command until the STATUS column shows **Running**

6. View training logs  
   - Element: **kubectl logs pytorch-training-cpu** (text_input) — terminal  
   - Notes: This displays real-time output from the PyTorch training process

7. Clean up the Pod after training completes  
   - Element: **kubectl delete pods pytorch-training-cpu** (text_input) — terminal  
   - Notes: Always clean up resources to avoid unnecessary charges

**Form Fields**:  
— (This operation uses terminal commands rather than a web form)

## 常见问题

Q: Where can I find the Pod Diagnosis feature in the console?  
A: Navigate to **Console > Operating System > System Diagnosis**. The Pod Diagnosis option appears as a mode selection in the main panel.

Q: What permissions are required to run Pod Diagnosis?  
A: Your RAM user must have the **AliyunECSReadOnlyAccess** and **AliyunSysomFullAccess** system policies attached, and console access must be explicitly enabled.

Q: Can I diagnose Pods in any Kubernetes cluster?  
A: No. Pod Diagnosis supports only **ACK managed clusters**, **ACK Serverless clusters**, and **ACS clusters** in supported regions (e.g., cn-hangzhou).

Q: Do I need to use the web console to run PyTorch training with AC2?  
A: The console is used only to create and manage the ACK cluster. Actual training deployment uses **kubectl** commands from your local terminal with AC2-provided PyTorch container images.

Q: What happens if I leave the Pod Name field empty in Pod Diagnosis?  
A: The **Run Diagnosis** button will remain disabled. All four fields (Cluster ID, Diagnosis Type, Pod Namespace, Pod Name) are required and must be valid.