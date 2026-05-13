---
name: ess-tag
description: |
  This guide covers console-based operations for managing resource tags in Auto Scaling, including creating, editing, and applying tags to organize and categorize resources such as scaling groups, instances, launch templates, and scheduled actions. It provides step-by-step instructions for navigating the console, filling out tag forms, and understanding tagging constraints.  
  Trigger: 控制台,console,操作,界面,管理台,dashboard,页面,标签,tag,分类,组织,资源管理,cost allocation,标签策略,标签键,标签值,批量标签,标签筛选,标签搜索,标签规范,标签治理
---

# Auto Scaling 资源标签 (Resource Tagging) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 管理标签 (Manage Tags) | Console > Auto Scaling > Tags | User must have permissions to manage tags; Auto Scaling group must exist to apply tags | Create, edit, or delete tags for Auto Scaling resources like instances, scaling groups, and launch templates |

## 操作步骤

### 管理标签 (Manage Tags)

**Navigation**: Console > Auto Scaling > Tags

**Prerequisites**:
- User must have permissions to manage tags
- Auto Scaling group must exist to apply tags

**Steps**:

1. Navigate to the **Tags** page  
   - Element: **Tags** (link) — left navigation panel  
   - Notes: Ensure you are in the correct region where your Auto Scaling resources are deployed

2. Click the **Create Tag** button to start defining a new tag  
   - Element: **Create Tag** (button) — top-right corner  

3. Enter the tag key in the **Tag Key** field  
   - Element: **Tag Key** (text_input) — main content area  
   - Notes: Tag keys are case-sensitive and must be unique within a resource. Cannot exceed 128 characters.

4. Enter the tag value in the **Tag Value** field  
   - Element: **Tag Value** (text_input) — main content area  
   - Notes: Tag values can be up to 256 characters and support letters, digits, hyphens, underscores, periods, and colons.

5. Select the target **Resource Type** from the dropdown menu  
   - Element: **Resource Type** (dropdown) — main content area  
   - Notes: Options include: Instance, Launch Template, Scaling Group, Scheduled Action. The tag will only apply to resources of this type.

6. Click **Save** to create and apply the tag  
   - Element: **Save** (button) — bottom of form  
   - Notes: After saving, the new tag appears in the tag list. The page may take a few seconds to refresh.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Tag Key | text_input | Yes | — | The name of the tag. Must be unique within the resource type. Case-sensitive. Max 128 characters. |
| Tag Value | text_input | Yes | — | The value associated with the tag key. Can be any string up to 256 characters. |
| Resource Type | dropdown | Yes | Instance, Launch Template, Scaling Group, Scheduled Action | Specifies which type of resource the tag applies to. |

## 常见问题

Q: Where can I find the Tags page in the Auto Scaling console?  
A: In the left navigation panel of the Auto Scaling console, click the **Tags** link under the "Resources" or "Management" section.

Q: What happens if I leave the Tag Value field empty?  
A: The Tag Value field is required. You cannot save a tag without providing both a key and a value.

Q: Can I modify a tag after it has been created?  
A: Yes. You can edit existing tags by selecting the tag in the list and clicking **Edit**, or delete it using the **Delete** button. Changes apply immediately to associated resources.

Q: Do I need special permissions to manage tags in Auto Scaling?  
A: Yes. Your RAM user must have the `ess:TagResources`, `ess:UntagResources`, or `ess:ListTagResources` permissions (or equivalent) to perform tagging operations.

Q: Are tag keys case-sensitive in Auto Scaling?  
A: Yes. Tag keys are case-sensitive. For example, "Environment" and "environment" are treated as two different keys.