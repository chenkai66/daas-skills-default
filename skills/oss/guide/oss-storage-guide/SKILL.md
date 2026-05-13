---
name: oss-storage-guide
description: |
  This guide covers step-by-step console operations for managing Block Public Access settings for OSS buckets and access points in the Alibaba Cloud Object Storage Service (OSS) management console. It includes instructions for navigating to the correct settings pages, configuring public access restrictions, and understanding related UI controls.  
  Trigger: 控制台,console,操作,界面,管理台,dashboard,页面,指南,教程,how to,步骤,bucket,block public access,公共访问,阻止,配置,设置,管理,查看,开启,关闭
---

# Object Storage Service 存储桶管理 (Bucket Management) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 管理存储桶的公共访问阻止 (Manage Block Public Access for a Bucket) | Console > OSS > Buckets > [Bucket Name] > Permissions > Block Public Access | A valid Alibaba Cloud account, Access to the OSS console, A bucket already created | Configure public access blocking settings for a specific OSS bucket |
| 管理账户或资源级别的公共访问阻止 (Manage Block Public Access for OSS Resources) | Console > OSS > Bucket Settings > Block Public Access | An OSS bucket must be created, User must have appropriate permissions to modify bucket settings | Set block public access policies at the bucket or account level via centralized settings |
| 管理接入点的公共访问阻止 (Manage Block Public Access for an Access Point) | Console > Object Storage Service > Access Points > [Select Access Point] > Security Settings | An access point must be created, User must have appropriate permissions to modify access point settings | Enable or disable public access blocking for a specific OSS access point |

## 操作步骤

### 管理存储桶的公共访问阻止 (Manage Block Public Access for a Bucket)

**Navigation**: Console > OSS > Buckets > [Bucket Name] > Permissions > Block Public Access

**Prerequisites**:
- A valid Alibaba Cloud account
- Access to the OSS console
- A bucket already created

**Steps**:

1. In the left navigation panel, click the **Permissions** (tab) under your selected bucket.
   - Element: **Permissions** (tab) — left navigation panel
   - Notes: Ensure you are on the correct bucket details page before proceeding.

2. In the Permissions section, click the **Block Public Access** (link).
   - Element: **Block Public Access** (link) — Permissions section
   - Notes: This opens the current block public access configuration for the bucket.

3. Click the **Edit** (button) in the top-right corner of the Block Public Access section to modify settings.
   - Element: **Edit** (button) — top-right corner of the Block Public Access section
   - Notes: After clicking, you may see form fields to adjust access restrictions.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Block Public Access | toggle | No | Enabled, Disabled | Enable or disable block public access for the bucket |
| Public Access Restrictions | dropdown | No | None, Block All Public Access, Block Public Read Access, Block Public Write Access | Select the level of public access restrictions |

### 管理账户或资源级别的公共访问阻止 (Manage Block Public Access for OSS Resources)

**Navigation**: Console > OSS > Bucket Settings > Block Public Access

**Prerequisites**:
- An OSS bucket must be created
- User must have appropriate permissions to modify bucket settings

**Steps**:

1. Navigate to the OSS console by clicking **OSS Console** (link) in the top navigation bar.
   - Element: **OSS Console** (link) — top navigation bar
   - Notes: You will be redirected to https://oss.console.aliyun.com.

2. From the left navigation panel, select your target bucket using the **Bucket List** (dropdown).
   - Element: **Bucket List** (dropdown) — left navigation panel
   - Notes: Ensure the bucket is selected before proceeding.

3. In the top navigation bar, click **Bucket Settings** (menu).
   - Element: **Bucket Settings** (menu) — top navigation bar
   - Notes: This opens the bucket configuration panel.

4. Within the Settings panel, switch to the **Block Public Access** (tab).
   - Element: **Block Public Access** (tab) — Settings panel
   - Notes: The current status of public access blocking is displayed here.

5. Click the **Configure Settings** (button) in the Block Public Access section to adjust policies.
   - Element: **Configure Settings** (button) — Block Public Access section
   - Notes: Adjust settings according to your security requirements. After submission, changes take effect immediately.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Block Public Access | toggle | No | Enabled, Disabled | Enable or disable block public access for the bucket |
| Public Access Restrictions | dropdown | No | None, Block All Public Access, Block Public Read Access, Block Public Write Access | Select the level of public access restrictions |

### 管理接入点的公共访问阻止 (Manage Block Public Access for an Access Point)

**Navigation**: Console > Object Storage Service > Access Points > [Select Access Point] > Security Settings

**Prerequisites**:
- An access point must be created
- User must have appropriate permissions to modify access point settings

**Steps**:

1. On the access point details page, click the **Security Settings** (tab).
   - Element: **Security Settings** (tab) — access point details page
   - Notes: This tab contains security-related configurations for the access point.

2. Toggle the **Block Public Access** (toggle) in the Security settings section to enable or disable public access blocking.
   - Element: **Block Public Access** (toggle) — Security settings section
   - Notes: This setting controls whether public access to the access point is blocked. Changes apply immediately.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Block Public Access | toggle | No | Enabled, Disabled | Enables or disables public access blocking for the access point |

## 常见问题

Q: Where can I find the Block Public Access settings for my OSS bucket?
A: You can access these settings either through Console > OSS > Buckets > [Your Bucket] > Permissions > Block Public Access, or via Console > OSS > Bucket Settings > Block Public Access after selecting the bucket.

Q: What happens if I leave the "Public Access Restrictions" field as "None"?
A: If set to "None", no additional public access restrictions are applied beyond the base Block Public Access toggle. Public access may still be allowed depending on other bucket policies or ACLs.

Q: Can I modify Block Public Access settings after creating a bucket or access point?
A: Yes, you can update these settings at any time through the console as long as you have the necessary permissions (e.g., oss:PutBucketPublicAccessBlock).

Q: Do I need special permissions to configure Block Public Access?
A: Yes, you must have permissions such as oss:PutBucketPublicAccessBlock for buckets or equivalent actions for access points. Account owners typically have these by default.

Q: Is there a difference between disabling "Block Public Access" and setting "Public Access Restrictions" to "None"?
A: Disabling "Block Public Access" entirely turns off the feature, while "Public Access Restrictions = None" means the feature is enabled but not enforcing any specific restriction—actual access depends on other policies.