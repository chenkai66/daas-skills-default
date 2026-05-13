---
name: ecs-license
description: |
  This guide covers console operations for managing Microsoft licenses and Software Assurance in the ECS Database Management context, including selecting licensed images and configuring bring-your-own-license (BYOL) settings during instance creation or custom image import. It explains how to apply License Mobility under Software Assurance for eligible Microsoft products on Alibaba Cloud ECS.
  Trigger: 控制台,console,操作,界面,管理台,dashboard,页面,指南,教程,步骤,许可证,微软许可证,软件保障,许可移动性,授权,激活,合规,订阅,BYOL,SPLA,ECS实例,自定义镜像,License Mobility,Software Assurance,Microsoft License
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [在ECS上管理数据库（如MySQL）](../../intent/ecs-manage-ecs/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# ECS 数据库管理 (Database Management) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 微软许可证与软件保障管理 (Microsoft License and Software Assurance Management) | Console > ECS > Instances > Create Instance | 拥有微软许可证, 了解软件保障条款 | Configure Microsoft licensing options when creating an ECS instance or importing a custom image |
| 申请许可移动性 (Apply for License Mobility) | Not applicable (pre-provisioning eligibility check) | 有效的微软软件保障合同, 支持许可移动性的微软软件产品, 适用的批量许可计划, 非客户端操作系统或桌面应用程序的许可证 | Verify eligibility for License Mobility under Microsoft Software Assurance before deployment |

## 操作步骤

### 微软许可证与软件保障管理 (Microsoft License and Software Assurance Management)

**Navigation**: Console > ECS > Instances > Create Instance

**Prerequisites**:
- You already own valid Microsoft licenses
- You understand the terms of Microsoft Software Assurance

**Steps**:

1. On the **Create Instance** page, select a Windows-based operating system or SQL Server database image that includes Microsoft licensing.
   - Element: **镜像选择** (dropdown) — located in the "Image" section of the instance configuration panel
   - Notes: Choose an image labeled as including genuine Microsoft authorization to use Alibaba Cloud-provided licenses

2. If you are importing a custom image instead of using a public image, navigate to the custom image import page and set the license type.
   - Element: **许可证类型** (dropdown) — appears during custom image import workflow
   - Notes: Select **自带许可** only if you intend to use your own Microsoft licenses under BYOL; otherwise, keep default

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| 许可证类型 | dropdown | Yes | 阿里云提供的许可证, 自带许可 | Choose whether to use Microsoft licenses provided by Alibaba Cloud or bring your own license (BYOL). Default is 阿里云提供的许可证. |

### 申请许可移动性 (Apply for License Mobility)

**Navigation**: Not applicable — this is a pre-deployment eligibility verification step with no console UI

**Prerequisites**:
- Valid Microsoft Software Assurance contract
- Microsoft software product eligible for License Mobility (e.g., SQL Server, Windows Server)
- Enrollment in an applicable Microsoft Volume Licensing program
- License is not for client OS or desktop applications (e.g., Windows 10, Office)

**Steps**:

1. Confirm your Microsoft license qualifies for License Mobility through Software Assurance.
   - Element: N/A (external verification)
   - Notes: License Mobility is only available for server workloads such as SQL Server and Windows Server under active Software Assurance. Desktop OS and application licenses (e.g., Windows Client, Microsoft Office) are **not eligible**.

2. Ensure your deployment scenario complies with Microsoft’s License Mobility terms.
   - Element: N/A
   - Notes: You may deploy eligible licenses on Alibaba Cloud ECS instances or dedicated hosts without additional Microsoft licensing fees, provided Software Assurance is active.

3. Proceed to create an ECS instance using **自带许可** only after confirming eligibility.
   - Element: **许可证类型** (dropdown) — during instance creation or image import
   - Notes: Misrepresenting license eligibility may result in non-compliance. Alibaba Cloud does not validate license status — this is the customer’s responsibility.

**Form Fields**:  
— (No form fields; this operation involves eligibility validation prior to console interaction)

## 常见问题

Q: Where do I select my Microsoft license type when creating an ECS instance?
A: During instance creation, in the **镜像选择** dropdown, choose a Windows Server or SQL Server image. The license model is implicitly tied to the image type. For custom images, explicitly set **许可证类型** to **自带许可** during import.

Q: Can I change the license type after the ECS instance is created?
A: No. The license type is determined at instance creation or image import time and cannot be modified afterward. To switch models, you must create a new instance with the desired license configuration.

Q: What Microsoft products support License Mobility through Software Assurance on Alibaba Cloud?
A: Eligible products include SQL Server and Windows Server. Products like Windows 10, Windows 11, Microsoft Office, and other client/desktop applications are **not eligible** for License Mobility, even with Software Assurance.

Q: Do I need to upload proof of my Microsoft license to the Alibaba Cloud console?
A: No. Alibaba Cloud does not require or accept license documentation in the console. Customers are responsible for maintaining compliance with Microsoft licensing terms independently.

Q: What happens if I select “自带许可” without having a valid Microsoft license?
A: You assume full legal and financial liability for non-compliance with Microsoft’s licensing terms. Alibaba Cloud provides the technical option but does not verify or enforce license validity.