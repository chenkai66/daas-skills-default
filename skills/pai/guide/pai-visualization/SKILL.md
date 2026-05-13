---
name: pai-visualization
description: |
  This guide covers step-by-step console operations for visualizing data analysis results in Platform for AI (PAI) using built-in dashboard and TensorBoard tools. It explains how to access visual analytics from PAI Designer workflows, interact with visualization components, and manage TensorBoard sessions.  
  Trigger: 控制台,console,操作,界面,管理台,dashboard,页面,数据可视化,data visualization,visual analytics,workflow,PAI Designer,TensorBoard,dashboard,visualization tools,model training,data analytics,component,right-click menu,image icon,Run This Node,View TensorBoard,Start TensorBoard,Pipeline Data Storage
---

# Platform for AI (PAI) 数据可视化 (Data Visualization) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 可视化数据分析结果 (Visualize Data Analysis Results) | PAI Designer > Workflows > Dashboard/TensorBoard | A workflow that includes at least one component that supports TensorBoard; Pipeline Data Storage path configured | View dashboard or TensorBoard visualizations for workflow components |

## 操作步骤

### 可视化数据分析结果 (Visualize Data Analysis Results)

**Navigation**: Console > PAI Designer > Workflows > Dashboard/TensorBoard

**Prerequisites**:
- A workflow that includes at least one component that supports TensorBoard (e.g., Confusion Matrix, Binary Classification Evaluation)
- Pipeline Data Storage path configured

**Steps**:

1. **View all components**
   - Element: **Image icon** (button) — located above the canvas
   - Notes: Click the image icon to view visualizations for all components in the current workflow that support the dashboard.

2. **View a single component**
   - Element: **Visual Analysis** (menu item) — appears in the right-click context menu
   - Notes: Right-click the target component (such as Confusion Matrix or Binary Classification Evaluation) and select 'Visual Analysis'.

3. **Start or update TensorBoard after storage path change**
   - Element: **Run This Node** (menu item) — appears in the right-click context menu of the TensorBoard visualization node
   - Notes: If the Pipeline Data Storage path changes after starting TensorBoard, right-click the TensorBoard visualization node and select 'Run This Node' to update the storage path.

4. **View TensorBoard after workflow completion**
   - Element: **View TensorBoard** (menu item) — appears in the right-click context menu of the TensorBoard visualization component
   - Notes: After the workflow completes, right-click the TensorBoard visualization component and select 'View TensorBoard'.

5. **Launch TensorBoard interface**
   - Element: **Start TensorBoard** (button) — located in the TensorBoard interface
   - Notes: Click 'Start TensorBoard' to begin viewing model training results. The page may take a few seconds to load.

**Form Fields**: None

## 常见问题

Q: Where can I find the button to view all visualizations in my workflow?
A: Look for the **Image icon** above the workflow canvas in PAI Designer. Clicking it opens the dashboard showing visualizations for all compatible components.

Q: What should I do if my TensorBoard shows outdated data after changing the Pipeline Data Storage path?
A: Right-click the TensorBoard visualization node in your workflow and select **Run This Node** to refresh the storage path and reload the correct data.

Q: Can I visualize results from any component in PAI Designer?
A: Only components that explicitly support visualization (e.g., Confusion Matrix, Binary Classification Evaluation) will show the **Visual Analysis** option in their right-click menu.

Q: Do I need to wait for the entire workflow to finish before viewing TensorBoard?
A: For TensorBoard specifically, yes — you must wait until the workflow completes, then right-click the TensorBoard component and choose **View TensorBoard**.

Q: What permissions are required to use the data visualization features in PAI?
A: You need read access to the workflow and the associated Pipeline Data Storage location. Write access is required if you need to re-run nodes like TensorBoard after configuration changes.