---
name: rds-container
description: |
  This guide covers console operations for managing ACK Edge clusters and edge node pools in ApsaraDB RDS Custom, including cluster creation, node pool configuration, scaling, and deletion. It provides step-by-step instructions for navigating the RDS console, filling out forms, and performing key lifecycle actions. Designed for users and automation tools (e.g., Playwright) interacting with the web UI.
  Trigger: 控制台,console,操作,界面,管理台,dashboard,页面,ACK Edge,边缘集群,节点池,容器,Kubernetes,edge computing,RDS Custom,Custom Container Clusters,cluster management,node pool management,container runtime,manual scale-out,containerd,ACK Edge Clusters
---

# ApsaraDB RDS 边缘计算 (Edge Computing) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| Create an ACK Edge Cluster | RDS Custom > Custom Container Clusters | Container Service for Kubernetes (ACK), Auto Scaling (ESS), and Resource Access Management (RAM) activated | Creates a new ACK Edge cluster for use with RDS Custom |
| Create and Manage an Edge Node Pool | Console > RDS Custom > Custom Container Clusters > [Cluster ID] > Node Pools | Region selected; target cluster ID available | Configures, scales, or deletes edge node pools within a cluster |
| Delete an ACK Edge Cluster | RDS Custom > Custom 容器集群 | Correct region selected; understanding of deletion consequences | Deletes an ACK Edge cluster and optionally retains associated resources |

## 操作步骤

### Create an ACK Edge Cluster

**Navigation**: RDS Custom > Custom Container Clusters

**Prerequisites**:
- Container Service for Kubernetes (ACK) is activated
- Auto Scaling (ESS) is activated
- Resource Access Management (RAM) is activated

**Steps**:

1. Log on to the RDS Management Console  
   - Element: **RDS Management Console** (link) — top navigation bar

2. Navigate to the Custom Container Clusters page  
   - Element: **RDS Custom** (menu) — left navigation panel  
   - Then select **Custom Container Clusters** from the submenu  
   - Select your target region from the top navigation bar

3. Initiate cluster creation  
   - Element: **Create ACK Edge Cluster** (button) — main content area

**Notes**: After clicking **Create ACK Edge Cluster**, you will be redirected to the ACK console to complete cluster configuration. This guide covers only the initial launch from the RDS Custom interface.

---

### Create and Manage an Edge Node Pool

**Navigation**: Console > RDS Custom > Custom Container Clusters > [Cluster ID] > Node Pools

**Prerequisites**:
- Region selected in the top navigation bar
- Target cluster ID available on the ACK Edge Clusters page

**Steps**:

1. Log on to the RDS console  
   - Element: **RDS console** (link) — top navigation bar

2. Go to the Custom Container Clusters section  
   - Element: **RDS Custom** (menu) — left navigation panel

3. Open the target cluster details  
   - Element: **ACK Edge Clusters** (tab) — main content area  
   - Click the **ID** of your target cluster in the table row

4. Access the Node Pools page  
   - The **Node Pools** tab loads automatically after opening cluster details

5. Create a new edge node pool  
   - Element: **Create Edge Node Pool** (button) — top-right corner

6. Configure node pool parameters (see Form Fields below)

7. Complete payment to create the node pool  
   - Element: **[Payment Button]** (button) — bottom of form  
   - Notes: Payment is required; the exact button label may vary based on billing method

8. View node pool details  
   - Element: **Node Pools** (tab) — main content area  
   - Click the **ID** of the created node pool

9. View basic information  
   - Element: **Basic Information** (tab) — top navigation bar

10. Scale out the node pool  
    - Element: **Scale Out** (button) — row actions (in the node pool table)  
    - In the dialog, specify the number of RDS Custom nodes  
    - Element: **OK** (button) — bottom of dialog

11. Delete a node pool  
    - Element: **Delete** (button) — row actions  
    - Notes: If the node pool contains edge nodes, they must be removed first

12. Confirm deletion  
    - Element: **OK** (button) — bottom of dialog  
    - Warning: Do not delete via ACK console or APIs; use RDS Custom console only

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Node Pool Name | text_input | Yes | — | The name must be 1 to 63 characters in length and can contain digits, underscores (_), and hyphens (-). The name must start with a letter, a Chinese character, or a digit. |
| Container Runtime | dropdown | Yes | containerd | Edge 1.24 and later versions support only the containerd runtime. |
| Scale-out Mode | dropdown | Yes | Manual Scale-out | Currently, you can add nodes only using Manual Scale-out. |
| Number Of Instances | number_input | No | — | The number of nodes (RDS Custom instances) that are automatically created when you create the node pool. The default value is 0, which indicates that no nodes are automatically created when the node pool is created. |

---

### Delete an ACK Edge Cluster

**Navigation**: RDS Custom > Custom 容器集群

**Prerequisites**:
- Access to the RDS management console
- Correct region selected in the console
- Understanding of resources that will be deleted

**Steps**:

1. Log in to the RDS management console  
   - Element: **RDS管理控制台** (link) — top navigation bar

2. Navigate to the cluster list  
   - Element: **RDS Custom** (menu) — left navigation panel  
   - Element: **Custom 容器集群** (menu) — left navigation panel  
   - Ensure the correct region is selected in the top navigation bar

3. Initiate cluster deletion  
   - Element: **删除** (button) — main content area (next to target cluster row)

4. Confirm deletion in dialog  
   - Element: **我已知晓以上信息并确认删除集群** (checkbox) — dialog body  
   - Check this box to acknowledge risks  
   - Element: **确定** (button) — dialog footer  
   - Notes: Carefully read the 提示 information about resource deletion and billing rules before confirming

**Warning**: Cluster deletion is irreversible. Resources such as VPCs, disks, and SLBs may be deleted unless explicitly retained. Always review the deletion summary.

## 常见问题

Q: Where do I find the option to create an ACK Edge cluster in the RDS console?
A: Navigate to **RDS Custom > Custom Container Clusters** in the left menu. The **Create ACK Edge Cluster** button appears on the main page after selecting a region.

Q: What container runtimes are supported for edge node pools?
A: Only **containerd** is supported for edge node pools in ACK Edge clusters version 1.24 and later. The runtime is pre-selected and cannot be changed.

Q: Can I auto-scale my edge node pool?
A: No. The only available **Scale-out Mode** is **Manual Scale-out**. You must manually trigger scaling operations via the **Scale Out** button.

Q: What happens if I delete a node pool that still has edge nodes?
A: The deletion will fail or be blocked. You must first remove all edge nodes from the pool (e.g., by scaling down to zero) before deleting the node pool.

Q: Is it safe to delete an ACK Edge cluster from the ACK console instead of the RDS Custom console?
A: No. For clusters associated with RDS Custom, always use the **RDS Custom > Custom 容器集群** interface to delete. Using the ACK console or APIs may cause resource inconsistencies or billing issues.