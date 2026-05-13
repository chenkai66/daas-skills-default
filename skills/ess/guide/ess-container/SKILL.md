---
name: ess-container
description: |
  This guide covers step-by-step console operations for deploying container applications using Auto Scaling, Apsara DevOps, and Container Registry (ACR) Enterprise Edition. It includes creating image repositories, configuring CI/CD pipelines, and setting up ECI scaling groups for automated deployment and management of containerized services.
  Trigger: 控制台,console,操作,界面,管理台,dashboard,页面,UI,web interface,可视化,visual,步骤,step-by-step,how-to,manual,部署容器应用,Deploy Container Applications,Auto Scaling,Apsara DevOps,Container Registry,ECI,Scaling Group
---

# Auto Scaling Kubernetes管理 (Kubernetes Management) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前置条件 | 说明 |
|------|-----------|---------|------|
| 部署容器应用 (Deploy Container Applications) | Console > Container Registry > Instance List > Create Enterprise Edition Instance | You have an Alibaba Cloud account; Container Registry (ACR) Enterprise Edition, Auto Scaling, and Apsara DevOps are activated; RAM user has required permissions if applicable | Set up a complete CI/CD pipeline to build container images and deploy them via ECI scaling groups |

## 操作步骤

### 部署容器应用 (Deploy Container Applications)

**Navigation**: Console > Container Registry > Instance List > Create Enterprise Edition Instance

**Prerequisites**:
- You have an Alibaba Cloud account.
- You have activated Container Registry (ACR) Enterprise Edition.
- You have activated Auto Scaling.
- You have activated Apsara DevOps.
- If you use a RAM user, you must grant the RAM user permissions for Container Registry.

**Steps**:

1. Log on to the **Container Registry console** (link) — top navigation bar

2. On the Instance List page, click **Create Enterprise Edition Instance** (button)

3. Configure instance parameters and click **Buy Now** (button) — Container Registry page

4. On the Confirm Order page, click **Pay** (button)

5. After creation, go to the overview page by clicking the instance name **eci-autoscaling** (link) — Instance List

6. In the left navigation pane, go to Repository Management > Image Repositories, then click **Create Image Repository** (button)

7. On the Create Image Repository page, set **Code Source** to "Local Repository" and click **Create Image Repository** (button)

8. On the Basic Information page, click the link **Please enable the network entry for access control first** (link) to configure public endpoint access

9. On the Access Control page, switch to the **Public Network** tab and click **OK** (button)

10. Delete the default whitelist rule by clicking **Delete** (button) — Actions column

11. Log on to the **Apsara DevOps pipeline console** (link) — top navigation bar

12. On the My Pipelines page, click **New Pipeline** (button)

13. On the Select a Pipeline Template page, select **Java - Test, Build Image** (button)

14. Set the pipeline name and click **Add Pipeline Source** (button) — upper-left corner

15. In the Build Image section, remove the existing task by clicking **Alibaba Cloud Image Build (Personal)** (button)

16. In the New Stage section, add a new task by selecting **Alibaba Cloud Image Build (Enterprise)** (menu) — Deploy > Alibaba Cloud Image Build (Enterprise)

17. In the Run Configuration dialog box, click **Save and Run** (button)

18. After the pipeline runs, go to the image repository management page and click **Manage** (button) — Actions column

19. In the left navigation pane, click the **Image Versions** (tab) to verify the built image

20. Navigate to the Auto Scaling console and click **Create a scaling group** (button)

21. For **Instance Configuration Source**, select **Create from Scratch** (dropdown)

22. After creating the scaling group, click **Create a scaling configuration for ECI instances** (link) — Auto Scaling console

23. In Container Configuration > Image, click **Select Container Image** (button) to choose your built image

24. On the Scaling Group Details page, click **Enable** (button) to activate the scaling group

25. In the Instance List, click the **Automatically Created** (tab) to view deployed ECI instances

26. Return to the **Apsara DevOps pipeline console** (link) — top navigation bar

27. On the My Pipelines page, copy the existing pipeline via **Copy Pipeline** (menu)

28. Click **Edit** (button) — upper-right corner — to rename and modify the copied pipeline

29. In the New Stage section, click **New Task** (button)

30. Select **ESS ECI Deployment** (menu) — Deploy > ESS ECI Deployment

31. In the Edit panel, click **Edit** (button) to configure deployment parameters (e.g., scaling group, image version)

32. In the Run Configuration dialog box, click **Save and Run** (button)

33. After deployment, click **Release Order Details** (button) — Deployment section — to review deployment status

34. On the Elastic Container Instance page, click the **Events** (tab) to verify that the ECI instance image was updated successfully

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Instance Type | dropdown | No | Basic Edition | Select an instance type. |
| Instance Name | text_input | Yes | — | Enter an instance name. |
| Subscription Duration | dropdown | No | 1 Month, 2 months, 3 months, 6 months, 1 to 5 years | You can select 1 month, 2 months, 3 months, 6 months, or 1 to 5 years. |
| Namespace | text_input | Yes | — | If you have not created a namespace, create one first and then select it. |
| Repository Name | text_input | Yes | — | The name must be 2 to 120 characters in length and can contain lowercase letters, digits, and the following separators: underscores (_), hyphens (-), periods (.), and forward slashes (/). |
| Repository Type | dropdown | Yes | Public, Private | Public and Private repositories are supported. |
| Summary | text_input | No | — | Briefly describe the purpose of the image repository. |
| Code Source | dropdown | Yes | Local Repository | — |
| Pipeline Name | text_input | Yes | — | — |
| Programming Language | dropdown | Yes | JAVA | — |
| Scaling Group Name | text_input | Yes | — | — |
| Scaling Group Type | dropdown | Yes | ECS, ECI | ECS and ECI are supported. |
| Instance Configuration Source | dropdown | Yes | Create from Scratch | After you create the scaling group, you must create a scaling configuration. |
| Minimum Number of Instances | number_input | Yes | — | If the current number of instances is less than the minimum, Auto Scaling automatically adds instances to meet the minimum. |
| Maximum Number of Instances | number_input | Yes | — | If the current number of instances exceeds the maximum, Auto Scaling automatically removes instances to meet the maximum. |
| VPC | dropdown | Yes | — | Select an existing virtual private cloud (VPC). |
| Select VSwitch | dropdown | Yes | — | You must select a vSwitch after you select a VPC. |
| Image | dropdown | Yes | — | Select the image to run in the container. |
| Version | dropdown | Yes | — | Select the version of the image to run in the container. |

## 常见问题

Q: Where do I find the option to create an Enterprise Edition instance in Container Registry?
A: After logging into the Container Registry console, go to the Instance List page. The "Create Enterprise Edition Instance" button is located there.

Q: Can I use a Personal Edition ACR instance for this workflow?
A: No. This guide specifically requires Container Registry Enterprise Edition because the Apsara DevOps pipeline task "Alibaba Cloud Image Build (Enterprise)" only works with Enterprise Edition instances.

Q: What happens if I don’t delete the default whitelist rule in access control?
A: The default whitelist may block pipeline access to push images. Deleting it (or replacing it with appropriate rules) ensures the Apsara DevOps service can upload images to your repository.

Q: Do I need to manually enable the scaling group after creating the configuration?
A: Yes. After creating the ECI scaling configuration, you must explicitly click the "Enable" button on the Scaling Group Details page to start automatic deployment.

Q: Can I modify the container image or version after the scaling group is enabled?
A: Yes. You can update the image/version by editing the scaling configuration or by triggering a new deployment via the Apsara DevOps pipeline with the ESS ECI Deployment task, which will roll out the new version to your ECI instances.