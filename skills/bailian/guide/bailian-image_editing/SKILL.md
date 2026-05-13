---
name: bailian-image_editing
description: |
  本指南介绍如何在百炼控制台中使用可视化工具执行图像编辑操作，包括导航路径、操作步骤和界面交互说明。
  支持的编辑功能涵盖图像修复、局部重绘、背景替换等常见场景。
  Trigger: 控制台,console,操作,界面,管理台,dashboard,页面,用户指南,图像编辑,如何编辑图片,在线编辑,可视化工具,image editing,Bailian platform,edit image,console operation,GUI guide,web interface,management console,visual editor
---

# 百炼 图像编辑 (Image Editing) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 编辑图像 (Edit Image) | Console > Bailian > Image Editing | 无 | 使用可视化工具上传原图与蒙版，执行图像编辑任务 |

## 操作步骤

### 编辑图像 (Edit Image)

**Navigation**: Console > Bailian > Image Editing

**Prerequisites**:
- 无

**Steps**:

1. 登录百炼控制台并导航至 **Image Editing** 页面  
   - Element: **Image Editing** (link) — 位于左侧导航菜单中  
   - Notes: 首次访问时页面将加载空白编辑画布

2. 上传原始图像  
   - Element: **Upload Original Image** (button) — 位于画布左侧区域  
   - Notes: 支持 JPG、PNG 格式，文件大小不超过 10MB

3. 上传蒙版图像（用于指定编辑区域）  
   - Element: **Upload Mask Image** (button) — 紧邻原始图像上传按钮下方  
   - Notes: 蒙版需为黑白 PNG 图像，白色区域表示待编辑部分；若未上传蒙版，系统将提示“Mask is required”

4. 在文本输入框中描述期望的编辑效果  
   - Element: **Prompt** (textarea) — 位于页面右侧参数面板顶部  
   - Notes: 例如输入“将天空替换为晴朗蓝天”或“修复人物面部瑕疵”

5. （可选）调整高级参数  
   - Element: **Advanced Settings** (toggle) — 位于 Prompt 输入框下方  
   - Notes: 展开后可配置采样步数、引导强度等参数

6. 提交编辑任务  
   - Element: **Run** (button) — 位于页面右上角  
   - Notes: 点击后系统开始处理，结果将在几秒至数十秒内显示于右侧预览区

7. 查看或下载结果图像  
   - Element: **Download Result** (button) — 出现在结果图像下方  
   - Notes: 结果图像自动保存至浏览器会话，刷新页面将丢失，请及时下载

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Prompt | textarea | Yes | — | 描述期望的图像编辑内容，如“添加一只猫”或“移除背景” |
| Strength | number_input | No | 0.0–1.0 | 控制编辑强度，值越高变化越显著，默认 0.8 |
| Steps | number_input | No | 1–100 | 采样步数，影响生成质量与耗时，默认 30 |
| Seed | number_input | No | 整数 | 随机种子，用于复现结果，默认随机 |

## 常见问题

Q: 是否必须提供蒙版图像？
A: 是的。蒙版用于精确指定需要编辑的区域，白色部分为编辑区域，黑色为保留区域。若未上传蒙版，系统将无法执行编辑操作。

Q: 支持哪些图像格式？
A: 原始图像支持 JPG 和 PNG 格式；蒙版图像仅支持黑白 PNG 格式，且必须与原始图像尺寸一致。

Q: 编辑结果可以保存到云端吗？
A: 当前版本仅支持在浏览器中预览和下载结果图像，不支持直接保存至阿里云OSS或其他存储服务。

Q: Prompt 描述越详细效果越好吗？
A: 是的。清晰、具体的描述（如“将左侧的红色汽车替换为蓝色特斯拉Model 3”）通常能获得更符合预期的结果。

Q: 编辑任务失败可能是什么原因？
A: 常见原因包括：蒙版与原图尺寸不匹配、Prompt为空、图像超过10MB限制，或服务端资源繁忙。请检查输入并重试。

## 计费说明

### 计费模式
按请求次数计费（per_request）

### 计费注意事项
每次点击 **Run** 按钮提交编辑任务即计为一次有效请求，无论成功与否均会计费。