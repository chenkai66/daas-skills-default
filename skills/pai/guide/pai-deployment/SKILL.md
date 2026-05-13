---
name: pai-deployment
description: |
  This guide covers step-by-step console operations for managing the model lifecycle in Platform for AI (PAI), including packaging models into pipelines, deploying single models or full pipelines as online services, and running predictions using trained models. It is intended for users performing GUI-based workflows in the PAI console without writing code.
  Trigger: console, dashboard, deploy, deploy pipeline, inference, machine learning deployment, model deployment, model prediction, online service, pipeline, prediction, 控制台, 操作, 机器学习部署, 模型部署, 模型预测, 界面, 管理台, 页面
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [部署模型用于在线推理](../../intent/pai-deploy-inference/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# Platform for AI (PAI) 模型生命周期管理 (Model Lifecycle Management) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 制作Pipeline模型 (Make Pipeline Model) | Machine Learning Designer > Components > Make Pipeline model | PAI is authorized to access OSS; required permissions granted for Machine Learning Designer | Package multiple models into a single pipeline model for EAS deployment |
| 部署模型 (Deploy Model) | Visualized Modeling (Designer) > Workflow > Model List > Deploy to EAS | Train and validate models in Designer before deployment | Deploy a single trained model as an online service in Elastic Algorithm Service (EAS) |
| 运行预测 (Run Prediction) | PAI Console > Machine Learning Designer > Pipeline Canvas > Prediction Component | A trained model exists; input table with expected feature columns prepared | Apply a trained model to new data and generate prediction results |
| 部署管道为在线服务 (Deploy Pipeline as Online Service) | Workspaces > Model Training > Visualized Modeling (Designer) | Successful run of a batch pipeline with paired training/prediction components | Deploy an end-to-end machine learning pipeline as a real-time online service |

## 操作步骤

### 制作Pipeline模型 (Make Pipeline Model)

**Navigation**: Console > Machine Learning Designer > Components > Make Pipeline model

**Prerequisites**:
- PAI is authorized to access Object Storage Service (OSS)
- Grant the permissions that are required to use Machine Learning Designer

**Steps**:

1. Open **Machine Learning Designer**
   - Element: **Machine Learning Designer** (link) — Console home page
   - Notes: Ensure you are in the correct workspace

2. Navigate to the **Make Pipeline model** component
   - Element: **Make Pipeline model** (panel) — Components library
   - Notes: Drag the component onto the canvas if building a workflow

3. Configure input ports
   - Element: **Input ports** (tab) — Component configuration panel
   - Notes: Connect training data and models to the input ports

4. Configure parameters on the **Parameter Setting** tab
   - Element: **Parameter Setting** (tab) — Component configuration panel
   - Notes: Required fields must be filled before proceeding

5. Deploy the pipeline model
   - Element: **Update EAS Service (Beta)** (button) — Output ports section
   - Notes: This integrates the pipeline model with Elastic Algorithm Service (EAS)

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| class Names | text_input | Yes | — | Specifies the type of the model that you want to package. |
| params array in string format | text_input | Yes | — | Specifies the inference parameters of the model that you want to package. |
| OSS Directory for Alink Model | text_input | No | — | Optional. If you do not specify the parameter, the data storage path for the pipeline is used. |
| the filename of Alink Model | text_input | No | — | Optional. If you do not specify the parameter, the system automatically generates a name based on the job ID. |
| Overwrite | checkbox | No | Yes, No | If you select this option, the generated model files overwrite the model files of the same names in the specified OSS path. |

### 部署模型 (Deploy Model)

**Navigation**: Console > Visualized Modeling (Designer) > Workflow > Model List > Deploy to EAS

**Prerequisites**:
- Train and validate models in Designer before deployment

**Steps**:

1. Navigate to the **Visualized Modeling (Designer)** console
   - Element: **Visualized Modeling (Designer)** (link) — console home page

2. Select your workspace and open the workflow containing your trained model
   - Element: **Workspace selector** (dropdown) — top navigation bar

3. Click **Model List** above the workflow canvas
   - Element: **Model List** (button) — top of workflow canvas

4. Select your model and click **Deploy to EAS**
   - Element: **Deploy to EAS** (button) — model list section

5. Configure deployment parameters and click **Deploy**
   - Element: **Deploy** (button) — Create Service page in EAS console
   - Notes: Wait until **Service Status** shows **Running**

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Model File | text_input | Yes | — | Automatically populated based on model type |
| Processor Type | text_input | Yes | — | Automatically populated based on model type |

### 运行预测 (Run Prediction)

**Navigation**: PAI Console > Machine Learning Designer > Pipeline Canvas > Prediction Component

**Prerequisites**:
- A trained model in Machine Learning Designer
- An input table with the feature columns the model expects

**Steps**:

1. Select the **Prediction component** on the pipeline canvas
   - Element: **Prediction component** (button) — Pipeline canvas

2. Configure parameters in the **Fields Setting** tab
   - Element: **Fields Setting tab** (tab) — Component configuration panel

3. Configure parameters in the **Tuning** tab
   - Element: **Tuning tab** (tab) — Component configuration panel

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Feature columns | text_input | No | — | Feature columns selected from the input table. |
| Reserved columns | text_input | No | — | Columns to carry through to the output table. |
| Output result column | text_input | No | — | Output column that contains the top prediction result. |
| Output score column | text_input | No | — | Output column that contains the probability of the top prediction result. |
| Output detail column | text_input | No | — | Output column that contains all possible results and their probabilities. |
| Sparse matrix | checkbox | No | true, false | Enable if the input data is in sparse format (key-value pairs). |
| KV delimiter | text_input | No | — | Delimiter between keys and values in sparse data. |
| KV pair delimiter | text_input | No | — | Delimiter between key-value pairs in sparse data. |
| Cores | number_input | No | — | Number of cores. Must be a positive integer. Use together with Memory size per core. |
| Memory size per core | number_input | No | — | Memory per core, in MB. Use together with Cores. |

### 部署管道为在线服务 (Deploy Pipeline as Online Service)

**Navigation**: Console > Workspaces > Model Training > Visualized Modeling (Designer)

**Prerequisites**:
- A batch data-processing pipeline that implements data pre-processing, feature engineering, and model prediction
- The pipeline must have been run successfully
- All paired training and prediction components in the pipeline must have completed successfully

**Steps**:

1. Log on to the Machine Learning Platform for AI console
   - Element: **Log on to the Machine Learning Platform for AI console** (link) — left-side navigation pane

2. Click the name of the workspace you want to manage
   - Element: **Workspaces** (menu) — left-side navigation pane

3. Choose **Model Training** > **Visualized Modeling (Designer)**
   - Element: **Model Training** (menu) — left-side navigation pane

4. Double-click the pipeline to open it
   - Element: **Pipelines** (tab) — top navigation bar

5. Select nodes that form a serial data processing link
   - Element: **Create Pipeline Model** (button) — top navigation bar of the canvas
   - Notes: Selecting a node that forms a serial link with its upstream or downstream nodes automatically selects those connected nodes.

6. Click **Next** to start packaging
   - Element: **Next** (button) — Create Pipeline Model dialog box
   - Notes: The system packages the data prediction link and its models into a pipeline model. A batch task whose name starts with 'model-combination-' is launched automatically.

7. Find the task and click **Model** in the Actions column
   - Element: **Model** (link) — Previous Tasks dialog box
   - Notes: This opens the EAS-Online Model Services page.

## 常见问题

Q: Where can I find the option to deploy a model after training it in Designer?
A: After training, go to the workflow canvas, click **Model List** at the top, select your model, and then click **Deploy to EAS**.

Q: What happens if I leave the "OSS Directory for Alink Model" field empty when making a pipeline model?
A: If left empty, the system uses the default data storage path associated with the pipeline job for saving the model files.

Q: Can I modify the deployment configuration (e.g., instance type, processor) after deploying a model to EAS?
A: Yes, you can update the service configuration in the EAS console by editing the deployed service, but some parameters may require redeployment.

Q: Do I need to manually specify the Processor Type when deploying a PMML or SavedModel?
A: No, for supported formats like PMML, TensorFlow SavedModel, or PyTorch TorchScript, the **Processor Type** is automatically populated based on the model type detected by PAI.

Q: What frameworks and model formats are supported for one-click deployment in PAI?
A: Supported formats include PMML, TensorFlow SavedModel, PyTorch TorchScript, and models from scikit-learn, XGBoost, LightGBM, and CatBoost. Frameworks such as TensorFlow, PyTorch, and PaddlePaddle are supported via appropriate processors like eas-blade or alink processor.