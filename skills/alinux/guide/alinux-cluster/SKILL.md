---
name: alinux-cluster
description: |
  This guide covers step-by-step console operations for managing Alibaba Cloud Linux clusters via the ACK and SysOM consoles. It includes enabling GPU resource topology, performing canary deployments, configuring RBAC permissions, and setting up anomaly alerting policies. Operations are performed through web UIs such as Component Management, Security Management, and Alert Policy pages.
  Trigger: 控制台,console,操作,界面,管理台,dashboard,页面,ACK,集群,组件,Canary,GPU拓扑,RBAC,告警,诊断,Cluster Management,Component Management,Security Management,Alerting,Policy Management,SysOM,Cloud Monitor,Node Labels,Grayscale Deployment,Anomaly Detection
---

# Alibaba Cloud Linux 集群管理 (Cluster Management) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 启用GPU资源拓扑 (Enable GPU Resource Topology) | Component Management > Resource Management > Managed | ACK GPU Cluster, SysOM component version 3.9.1 or later | Enables unified GPU monitoring and communication analysis in distributed training |
| 金丝雀部署 (Canary Deployment) | Console > ACK > Clusters > Component Management | Access to the ACK cluster, RBAC access permissions for ACK | Deploys components incrementally using node labels with OR relationship |
| 配置RBAC权限 (Configure RBAC Permissions) | Console > Security Management > Roles > Cluster Role | Access to the ACK console, Knowledge of Kubernetes RBAC concepts | Configures ClusterRole for grayscale deployment support via YAML editing |
| 配置异常告警 (Configure Anomaly Alerting) | Anomalous Activity Alerting > Policy Management | Cloud Monitor enabled, ECS instance Running with Cloud Assistant Agent installed | Sets up alert policies and subscription rules for node/pod anomalies |

## 操作步骤

### 启用GPU资源拓扑 (Enable GPU Resource Topology)

**Navigation**: SysOM Console > Component Management > Resource Management > Managed

**Prerequisites**:
- ACK GPU Cluster
- SysOM component version 3.9.1 or later

**Steps**:

1. Log on to the **SysOM Console**
   - Element: **Component Management** (menu) — left navigation pane

2. Click **Create Configuration**
   - Element: **Create Configuration** (button) — main content area

3. Enter a descriptive name in the configuration panel
   - Element: **Configuration Name** (text_input) — Create Configuration panel
   - Notes: Use a name like 'GPU Resource Topology'

4. Enable the GPU topology feature
   - Element: **Enable GPU Topology** (checkbox) — Create Configuration panel
   - Notes: Enabling this increases the SysOM Agent memory limit by 100 MB

5. Confirm the configuration template creation
   - Element: **OK** (button) — Create Configuration panel

6. Navigate to the managed resource view
   - Element: **Resource Management** (menu) — left navigation pane

7. Initiate component change
   - Element: **Change Component** (button) — Actions column

8. Select your created configuration template
   - Element: **Configuration Template** (dropdown) — Component Management page
   - Notes: Choose the template such as 'GPU Resource Topology'

9. Submit the change
   - Element: **Submit** (button) — Component Management page

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Configuration Name | text_input | Yes | — | Enter a descriptive name for the configuration |
| Enable GPU Topology | checkbox | No | — | Enable or disable the GPU Resource Topology feature |

### 金丝雀部署 (Canary Deployment)

**Navigation**: ACK Console > Clusters > Component Management

**Prerequisites**:
- Access to the ACK cluster
- RBAC access permissions for ACK

**Steps**:

1. Select the target cluster
   - Element: **Cluster** (dropdown) — Main content area

2. Set operation type and method
   - Element: **Component Operation** (dropdown) — Main content area
   - Notes: Set to "Install"; also set **Operation Method** to "Cluster"

3. Enable canary deployment strategy
   - Element: **Canary Deployment** (checkbox) — Advanced options section
   - Notes: Node labels have an OR relationship — a node is selected if it matches any label

4. Execute the installation
   - Element: **Execute** (button) — Bottom of the page

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Component Operation | dropdown | Yes | Install, Uninstall | Select the operation to perform on the component |
| Operation Method | dropdown | Yes | Cluster, Node | Select the method to perform the operation |
| Canary Deployment | checkbox | No | Enabled, Disabled | Enable or disable canary deployment strategy |

### 配置RBAC权限 (Configure RBAC Permissions)

**Navigation**: ACK Console > Security Management > Roles > Cluster Role

**Prerequisites**:
- Access to the ACK console
- Knowledge of Kubernetes RBAC concepts

**Steps**:

1. Log on to the ACK console
   - Element: **ACK console** (link) — top navigation bar
   - Notes: Open in a new tab

2. Navigate to your target cluster
   - Element: **Cluster List** (menu) — left navigation pane
   - Notes: Click the name of the target cluster

3. Access the Cluster Role section
   - Element: **Security Management > Roles > Cluster Role** (menu) — left navigation pane

4. Search for the specific ClusterRole
   - Element: **Search box** (text_input) — top of the page
   - Notes: Enter 'sysom-aliyunserviceroleforsysom-clusterrole'

5. Edit the ClusterRole definition
   - Element: **Edit YAML** (button) — Actions column
   - Notes: Add required annotation and remove unnecessary rules as per documentation

**Form Fields**:  
*(No form fields — operation involves YAML editing)*

### 配置异常告警 (Configure Anomaly Alerting)

**Navigation**: Cloud Monitor Console > Anomalous Activity Alerting > Policy Management

**Prerequisites**:
- The Cloud Monitor service is enabled
- The ECS instance is in the Running state, and the Cloud Assistant Agent is installed

**Steps**:

1. Navigate to policy management
   - Element: **Anomalous Activity Alerting > Policy Management** (menu) — left navigation pane

2. Create a new alert policy
   - Element: **Create Policy** (button) — Policy Management page

3. Name the policy
   - Element: **Policy Name** (text_input) — Policy Management page

4. Select a managed cluster
   - Element: **Cluster Name** (dropdown) — Policy Management page

5. Choose anomaly detection items
   - Element: **Add anomalous events for nodes and pods** (checkbox) — Policy Management page
   - Notes: Select items such as "node breakdown detection"

6. Save and activate the policy
   - Element: **Save** (button) — Policy Management page
   - Notes: "Take Effect Immediately" is selected by default

7. Set up alert contacts
   - Element: **Alert Contacts** (link) — left navigation pane
   - Then click **Create Contact** (button) to add recipients

8. Create a contact group
   - Element: **Contact Groups** (link) — left navigation pane
   - Then click **Create Contact Group** (button) and add contacts

9. Navigate to event subscription
   - Element: **Event Subscription** (menu) — left sidebar

10. Create a subscription policy
    - Element: **Create Subscription Policy** (button) — Event Subscription page

11. Set subscription type
    - Element: **Subscription Type** (dropdown) — Subscription Policy page
    - Notes: Must be set to "System Event"

12. Specify the product
    - Element: **Product** (text_input) — Subscription Policy page
    - Notes: Enter "sysom" and select the matching product from suggestions

13. Configure notification
    - Element: **Create Notification Configuration** (button) — Notification Configuration section
    - Notes: Select the previously created **Contact Group**

14. Submit the subscription
    - Element: **Submit** (button) — Subscription Policy page

15. (Optional) Debug the subscription
    - Element: **Debug Event Subscription** (button) — Event Subscription page
    - In the dialog, enter **Product** = "sysom" and select your **Subscription Policy**

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Policy Name | text_input | Yes | — | Enter a name for the policy |
| Cluster Name | dropdown | Yes | — | Select a managed cluster |
| Add anomalous events for nodes and pods | checkbox | No | node breakdown detection, other anomaly items | Select multiple items for anomaly detection |
| Name | text_input | Yes | — | Enter a name for the subscription policy |
| Subscription Type | dropdown | Yes | System Event | Set the subscription type to 'System Event' |
| Product | text_input | Yes | — | Enter 'sysom' and select the appropriate product |
| Contact Group | dropdown | Yes | — | Select the contact group for notifications |

## 常见问题

Q: Where can I find the GPU Resource Topology feature in the console?
A: It is available in the SysOM Console under Component Management > Resource Management > Managed. You must first create a configuration template with "Enable GPU Topology" checked.

Q: What happens if I enable Canary Deployment without specifying node labels?
A: The deployment will apply to all nodes in the cluster. Node labels are optional but recommended to control rollout scope.

Q: Can I modify RBAC permissions after creating a ClusterRole?
A: Yes, you can edit the ClusterRole YAML at any time via the ACK console under Security Management > Roles > Cluster Role.

Q: Why isn’t my anomaly alert triggering even after setup?
A: Ensure the ECS instance is running, the Cloud Assistant Agent is installed, and the alert policy has "Take Effect Immediately" enabled. Also verify the subscription policy targets the correct "sysom" product.

Q: Do I need separate permissions to configure alert contacts and policies?
A: Yes, you need appropriate RAM permissions for Cloud Monitor, including `cms:CreateAlertContact`, `cms:CreateAlertContactGroup`, and `cms:CreateEventRule`.