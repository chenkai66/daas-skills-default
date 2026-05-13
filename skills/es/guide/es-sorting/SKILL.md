---
name: es-sorting
description: |
  This guide covers console operations for managing custom sorting models, writing Cava-based sorting scripts, and configuring document sort policies in Elasticsearch (OpenSearch) Industry Algorithm Edition. It includes step-by-step instructions for feature registration, model creation, script upload, and sort policy configuration through the web interface.
  Trigger: 控制台,console,操作,界面,管理台,dashboard,页面,custom sorting,sorting script,Cava,自定义排序,排序脚本,排序模型,feature management,sort policy,model deployment,script editor,rough sort,fine sort,CTR model,embedding_columns,A/B test,MaxCompute table,system_item table
---

# Elasticsearch 模型与算法管理 (Model and Algorithm Management) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 创建自定义排序模型 (Create Custom Sorting Model) | Console > OpenSearch Industry Algorithm Edition > Feature Management | Field features starting with 'custom_' must be created; access to Industry Algorithm Edition console | Create and deploy a CTR-style custom sorting model using feature generators and model descriptions |
| 编写 Cava 排序脚本 (Write Cava Sorting Script) | Console > OpenSearch > Applications > Sorting Scripts | OpenSearch application created; schema with attribute fields defined | Write or upload a Cava sorting script implementing BasicSimilarityScorer for fine sorting |
| 配置文档排序 (Configure Document Sorting) | Console > OpenSearch > Applications > Create Sort Policy | OpenSearch application exists; fields configured as attributes | Define sort policies using built-in functions for rough or fine sort stages |

## 操作步骤

### 创建自定义排序模型 (Create Custom Sorting Model)

**Navigation**: Console > OpenSearch Industry Algorithm Edition > Feature Management

**Prerequisites**:
- Field features (e.g., custom_title, custom_tags) must be created on the Feature Management page
- Features must start with "custom_" prefix
- Access to OpenSearch Industry Algorithm Edition console
- Understanding of CTR model structure

**Steps**:

1. Navigate to **Feature Management**  
   - Element: **Feature Management** (tab) — top navigation panel  
   - Notes: Use the system_item table or register features from an external MaxCompute table.

2. Register multiple custom features using the feature generator  
   - Element: **Feature Generator** (button) — main content area  
   - Notes: Input features must start with "custom_" and already exist. This step enables batch feature registration.

3. Create a model description after feature setup  
   - Element: **Model Description** (text_input) — main content area  
   - Notes: Modify the embedding_columns parameter to specify which features the model uses.

4. Create the custom sorting model  
   - Element: **Create Custom Sorting Model** (button) — main content area  
   - Notes: After creation and training, the model can be referenced in Cava scripts like a standard CTR model.

5. Evaluate model performance via A/B testing  
   - Element: **A/B Test** (link) — main content area  
   - Notes: Run tests before publishing to production to validate ranking quality.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| ResourceType | dropdown | Yes | feature_generator | Specifies the resource type; must be "feature_generator" for this operation |
| Data | text_input | Yes | — | JSON array containing input features, generators, and output names for feature generation |

### 编写 Cava 排序脚本 (Write Cava Sorting Script)

**Navigation**: Console > OpenSearch > Applications > Sorting Scripts

**Prerequisites**:
- OpenSearch application already created
- Application schema includes attribute fields
- Access to OpenSearch console
- Familiarity with Cava syntax and OpenSearch feature library

**Steps**:

1. Go to the Sorting Scripts section  
   - Element: **Sorting Scripts** (link) — left navigation panel  

2. Start creating a new script  
   - Element: **Create Script** (button) — top-right corner  

3. Enter or upload the Cava script code  
   - Element: **Script Editor** (text_input) — main content area  
   - Notes: The package must be users.scorer and class name BasicSimilarityScorer. Do not alter method signatures (init, score). Alternatively, upload a .java file.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Script Name | text_input | Yes | — | Unique identifier for the sorting script |
| Description | text_input | No | — | Optional documentation of script purpose |
| Upload File | file_input | Yes | — | Single .java file in users.scorer package containing the Cava sorting logic |

### 配置文档排序 (Configure Document Sorting)

**Navigation**: Console > OpenSearch > Applications > Create Sort Policy

**Prerequisites**:
- OpenSearch application already created
- Schema fields configured as attribute fields
- Appropriate console permissions

**Steps**:

1. Initiate sort policy creation  
   - Element: **创建排序策略** (button) — top-right corner  

2. Select the sorting stage  
   - Element: **粗排阶段 / 细排阶段** (tab) — main content area  
   - Notes: Choose "粗排阶段" (Rough Sort) or "细排阶段" (Fine Sort) based on your use case.

3. Define the sorting expression  
   - Element: **表达式输入框** (text_input) — main content area  
   - Notes: Use built-in functions such as static_bm25(), text_relevance(), field_match_ratio(), if(), etc.

4. Configure sort clause in query settings  
   - Element: **排序条件** (text_input) — Query Configuration section  
   - Notes: Format examples: age;-RANK or -create_time;-RANK

5. Enable detailed sort diagnostics (optional)  
   - Element: **显示排序详情** (checkbox) — bottom of result panel  
   - Notes: When enabled, shows breakdown of rank scores and formulas used in results

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| 策略名称 | text_input | Yes | — | Name of the sort policy |
| 阶段 | dropdown | Yes | 粗排阶段, 细排阶段 | Specifies whether policy applies to rough or fine sort |
| 表达式 | text_input | Yes | — | Mathematical/logical expression using built-in functions |
| 排序条件 | text_input | No | — | Defines sort order; default is -RANK |

## 常见问题

Q: Where do I create custom features like custom_title or custom_tags?
A: Custom features must be created first on the Feature Management page under OpenSearch Industry Algorithm Edition. They must start with the "custom_" prefix and can be sourced from the system_item table or an external MaxCompute table.

Q: Can I modify a Cava sorting script after it’s uploaded?
A: Yes, you can edit or re-upload the script by navigating to Sorting Scripts, selecting the existing script, and clicking Edit or replacing the file. Changes take effect after saving and redeploying the application.

Q: What happens if I leave the “排序条件” field empty when creating a sort policy?
A: If left empty, the default value "-RANK" is used, which sorts documents by the computed relevance score in descending order. You can override this to sort by other fields like age or create_time.

Q: Do I need to run an A/B test before using a custom sorting model in production?
A: While not strictly mandatory, it is strongly recommended to run an A/B test via the A/B Test link to evaluate model performance and avoid degrading search quality before full deployment.

Q: Are there memory or execution limits for Cava sorting scripts?
A: Yes, Cava scripts are subject to memory limits and restrictions on loop iterations and function call depth to ensure performance and stability during fine sorting. Avoid complex computations or unbounded loops.