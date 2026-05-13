---
name: bailian-data-processing
description: |
  本指南介绍如何在百炼控制台中执行文件与数据处理操作，包括创建数据流任务、配置数据清洗（Data Cleansing）和数据增强（Data Enhancement）节点、发布数据流并运行任务。适用于准备SFT文本生成训练集的用户。
  支持的数据格式包括SFT-ChatML，支持的操作包括敏感信息掩码、特殊内容移除、相似度过滤、样本生成等。
  Trigger: 控制台,console,操作,界面,管理台,dashboard,页面,数据处理,data processing,数据清洗,data cleansing,数据增强,data enhancement,数据流,data stream,数据准备,数据预处理,数据质量,数据治理,数据转换,数据标准化,数据去重,数据填充,数据格式化,数据验证,数据管道,ETL,数据工程,数据管理
---

# 百炼 文件与数据处理 (File and Data Processing) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 数据流任务 (Data Cleansing and Enhancement) | Console > Model Data > Data Management > Data Stream Task List | - 训练集 ≥1,000 条样本<br>- 训练集为 SFT-ChatML 格式<br>- 已登录 Model Studio 控制台 | 创建包含数据清洗与增强节点的数据流任务，用于优化微调训练集 |

## 操作步骤

### 数据流任务 (Data Cleansing and Enhancement)

**Navigation**: Console > Model Data > Data Management > Data Stream Task List

**Prerequisites**:
- 训练集包含至少 1,000 条样本
- 训练集必须为 SFT-ChatML 格式
- 已获得 Model Studio 控制台访问权限

**Steps**:

1. 在左侧导航面板中点击 **Create a Data Stream** (button)
   - Element: **Create a Data Stream** (button) — left navigation panel
   - Notes: 此操作将打开新建数据流对话框

2. 在弹出的对话框中填写数据流名称和描述，然后点击底部的 **OK** (button)
   - Element: **OK** (button) — dialog bottom
   - Notes: 数据流名称为必填项

3. 在主画布区域拖入 **Data Cleansing** 节点，并启用“mask sensitive information”选项
   - Element: **Data Cleansing** (panel) — main content area
   - Notes: 建议每个节点仅启用一个操作算子，便于调试

4. 将 **Start** 节点连接至 **Data Cleansing** 节点
   - Element: (connector) — main content area
   - Notes: 使用鼠标拖拽连线完成连接

5. 在主画布区域拖入 **Data Enhancement** 节点，并根据需求配置参数
   - Element: **Data Enhancement** (panel) — main content area
   - Notes: 需选择场景类型（如 General、Text Classification 等）

6. 将 **Data Cleansing** 节点连接至 **Data Enhancement** 节点，再将其连接至 **End** 节点
   - Element: (connector) — main content area
   - Notes: 确保数据流形成完整链路：Start → Cleansing → Enhancement → End

7. 点击右上角的 **Publish** (button) 发布数据流
   - Element: **Publish** (button) — top-right corner
   - Notes: 发布后数据流状态由 Draft 变为 Published；未发布的数据流无法用于创建任务

8. 返回 **Data Stream Task List** 页面，点击右上角菜单中的 **Create a Task from the** (menu)
   - Element: **Create a Task from the** (menu) — top-right corner
   - Notes: 若数据流未发布，此选项不可用

9. 在任务创建对话框中输入任务名称，并从下拉列表中选择待处理的训练集，点击 **OK** (button)
   - Element: **OK** (button) — dialog bottom
   - Notes: 若未显示训练集，点击 **Manage** 按钮进行数据源管理

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Data Stream Name | text_input | Yes | — | 数据流的名称 |
| Description | text_input | No | — | 数据流的可选描述 |
| Task Name | text_input | Yes | — | 数据流任务的名称 |
| DataSource | dropdown | Yes | Model Data | 训练集来源，当前仅支持 Model Data |
| Scenario Selection | dropdown | Yes | General, Text Classification, Text Extraction, Text Creation | 选择数据增强的场景类型 |
| Prompt sample count | number_input | No | — | 附加到提示中的种子样本数量，必须小于输入数据量 |
| Generated sample count | number_input | No | — | 每次运行生成的新样本数（General 最多 2,000；Text Classification/Extraction 最多 500；Text Creation 最多 200） |
| Filter similarity threshold | number_input | No | — | 相似度过滤阈值（0.1–1.0），值越低过滤越严格，默认 0.5 |

## 常见问题

Q: 数据流任务支持哪些训练集格式？
A: 仅支持 SFT-ChatML 格式的训练集，且样本数量不得少于 1,000 条。

Q: 为什么无法创建数据流任务？
A: 请确认数据流已成功发布（状态为 Published）。未发布的数据流无法用于创建任务。

Q: 数据增强任务最多能生成多少条新数据？
A: 根据场景不同有上限：General 场景最多 2,000 条，Text Classification 和 Text Extraction 最多 500 条，Text Creation 最多 200 条。

Q: 能否在数据清洗节点中同时启用多个操作（如掩码敏感信息 + 移除特殊内容）？
A: 技术上可以，但文档建议每个节点仅启用一个操作算子，以便于问题排查和调试。

Q: 任务运行过程中能否手动终止？
A: 不能。任务一旦启动将自动运行至完成，无法手动终止，执行时间因数据量而异。

## 计费说明

### 计费模式
免费使用，无单独计费项。

### 免费额度
未明确说明独立定价，可能已包含在 Model Studio 订阅服务中。

### 计费注意事项
- 任务无法手动终止，执行时间不可控
- 未提供详细的账单或用量明细
- 所有操作均在控制台内完成，不涉及额外资源费用