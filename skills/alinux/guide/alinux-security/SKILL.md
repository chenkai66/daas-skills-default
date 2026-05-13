---
name: alinux-security
description: |
  This guide covers console operations for Alibaba Cloud Linux Security and Compliance, including configuring baseline check policies for MLPS 2.0 Level 3 compliance, subscribing to CVE announcements via RSS, setting up data encryption, configuring access control rules, and applying security best practices through the RAM and cloud product consoles. It provides step-by-step instructions for navigating the Security Center, RAM, and other management dashboards to enforce system hardening, data protection, and workload security.
  Trigger: CVE, Docker, Inclavare, MLPS, RBAC, YUM, console, dashboard, 保护, 公告, 加密, 合规, 基线, 安全, 安全容器, 安全更新, 容器, 工作负载, 控制台, 操作, 敏感, 数据, 最佳实践, 机密, 机密容器, 机密计算, 权限, 界面, 等保, 策略, 管控, 管理台, 补丁, 计算, 订阅, 访问控制, 远程证明, 配置, 隐私, 页面
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是以下路径选择 skill 的一种实现路径。如果你不确定该用哪条路径，先查看对应的 routing skill：

> - [部署AI模型用于推理或训练](../../intent/alinux-deploy-model/SKILL.md)
> - [配置系统安全策略与合规基线](../../intent/alinux-configure-compliance/SKILL.md)


# Alibaba Cloud Linux 安全与合规 (Security and Compliance) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 配置基线检查策略 (Configure Baseline Check Policy) | Security Center > Risk Governance > Baseline Check > Policy Management | You have purchased a Security Center edition that supports baseline checks | Configure a baseline check policy for MLPS 2.0 Level 3 compliance on Alibaba Cloud Linux 3 instances |
| 订阅CVE公告 (Subscribe to CVE Announcements) | Browser with RSS Feed Reader extension | A web browser (Google Chrome or Microsoft Edge) and internet connection | Subscribe to Alibaba Cloud Linux 2 CVE security advisories via RSS feed |
| 数据安全 (Data Security) | Product Console > Data Security | Need a KMS key created for certain encryption features; appropriate permissions granted | Enable data-at-rest encryption, TLS transport encryption, and anti-leakage digital watermarking |
| 配置访问控制 (Configure Access Control) | Cloud Product Console > Access Control | Cloud product is activated; user has required permissions | Set source IP allowlists, anti-hotlinking domains, and resource tagging for access control |
| 安全最佳实践 (Security Best Practices) | RAM Console > Users/Roles > Permissions | Alibaba Cloud account created; RAM management permissions granted | Apply least-privilege access using RAM users, roles, and temporary STS credentials |

## 操作步骤

### 配置基线检查策略 (Configure Baseline Check Policy)

**Navigation**: Security Center > Risk Governance > Baseline Check

**Prerequisites**:
- You have purchased a Security Center edition that supports baseline checks
- Different editions of Security Center provide different levels of support for baseline checks

**Steps**:

1. Log on to the **Security Center console**
   - Element: **Security Center console** (link) — upper-right corner
   - Notes: Use the URL https://yundun.console.aliyun.com/?p=sas

2. In the left navigation pane, choose **Risk Governance** > **Baseline Check**
   - Element: **Risk Governance** (menu) — left navigation pane

3. On the Baseline Check page, click **Policy Management** in the upper-right corner
   - Element: **Policy Management** (button) — upper-right corner of the Baseline Check page

4. In the Policy Management panel, click the **Add Standard Policy** tab
   - Element: **Add Standard Policy** (tab) — Policy Management panel

5. In the Baseline Check Policy panel, configure the policy parameters and click **OK**
   - Element: **OK** (button) — Baseline Check Policy panel
   - Notes: Enter policy name, select detection period, start time, baseline name, and applicable servers

6. In the Policy Management panel, select **High** and **Medium** for Baseline Check Level
   - Element: **High** (checkbox) — Policy Management panel bottom section

7. In the Baseline Check Policy section, select your policy from the dropdown and click **Scan Now**
   - Element: **Scan Now** (button) — Baseline Check Policy section
   - Notes: View scan progress and details after initiation

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Policy Name | text_input | Yes | — | Enter a name for the policy |
| Detection Period | dropdown | Yes | 1 day, 3 days, 7 days, 30 days | Select a detection period for the check |
| Start Time | dropdown | Yes | 00:00-06:00, 06:00-12:00, 12:00-18:00, 18:00-24:00 | Select a start time for the check |
| Baseline Name | menucascade | Yes | Classified Protection Compliance > MLPS Level 3-Alibaba Cloud Linux 3 Compliance Baseline Check | Select the baseline name for the check |
| Applicable Servers | dropdown | Yes | Ungrouped | Select the asset groups to which you want to apply the policy |

### 订阅CVE公告 (Subscribe to CVE Announcements)

**Navigation**: Not applicable (browser-based RSS subscription)

**Prerequisites**:
- A web browser (Google Chrome or Microsoft Edge)
- Internet connection

**Steps**:

1. Install an RSS Feed Reader extension from the **Chrome Web Store**
   - Element: **Chrome Web Store** (link) — upper-left corner of the store page
   - Notes: Search for "rss feed reader" and install a highly rated extension like Feeder

2. Navigate to the Alibaba Cloud Linux 2 CVE feed page and click the **RSS icon**
   - Element: **RSS icon** (icon) — upper-right corner of http://mirrors.aliyun.com/alinux/cve/alinux2.xml
   - Notes: A subscription dialog will appear

3. In the dialog, click **Subscribe**
   - Element: **Subscribe** (button) — RSS subscription dialog
   - Notes: The feed will be added to your RSS reader

4. View announcements by clicking the **Feeder - RSS Feed Reader** extension icon
   - Element: **Feeder - RSS Feed Reader** (extension icon) — upper-right corner of the browser
   - Notes: Select "Alibaba Cloud Linux 2.1903 Security Advisories" to view latest CVEs

### 数据安全 (Data Security)

**Navigation**: Console > <Product Name> > Data Security

**Prerequisites**:
- Need to create a key in KMS to enable certain encryption features
- Must have permissions to configure encryption and isolation settings

**Steps**:

1. Open the **Create Data Table** dialog
   - Element: **创建数据表** (button) — main interface

2. Enable data-at-rest encryption by checking **是否加密**
   - Element: **是否加密** (checkbox) — Create Data Table dialog
   - Notes: Once enabled, this cannot be disabled—proceed with caution

3. Configure TLS transport encryption via **TLS配置**
   - Element: **TLS配置** (link) — Network Settings page
   - Notes: Manual configuration is required for TLS to take effect

4. Enable anti-leakage digital watermarking
   - Element: **防泄漏数字水印功能** (toggle) — DMS console
   - Notes: Can be manually toggled on or off as needed

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| 是否加密 | checkbox | Yes | 开启, 关闭 | Enable or disable data-at-rest encryption |
| TLS配置 | dropdown | Yes | 开启TLS, 关闭TLS | Choose whether to enable TLS transport encryption |
| 防泄漏数字水印功能 | toggle | No | 开启, 关闭 | Enable or disable anti-leakage digital watermarking |

### 配置访问控制 (Configure Access Control)

**Navigation**: Console > <cloud_product_name> > Access Control

**Prerequisites**:
- Cloud product is activated
- User has required permissions

**Steps**:

1. Go to the cloud product console via the top navigation bar
   - Element: **云产品名称** (link) — top navigation bar

2. In the left navigation panel, select **访问控制**
   - Element: **访问控制** (menu) — left navigation panel

3. Click **源IP黑名单** to configure allowed source IPs
   - Element: **源IP黑名单** (button) — Access Control page
   - Notes: Input IP addresses that are permitted to access resources

4. Click **防盗链** to set allowed referrer domains
   - Element: **防盗链** (button) — Access Control page
   - Notes: Enter domains that are authorized to link to your resources

5. Click **标签分类** to add resource tags
   - Element: **标签分类** (button) — Access Control page
   - Notes: Input tag name and optional description for classification

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| 源IP地址 | text_input | Yes | — | Input IP addresses allowed to access |
| 域名 | text_input | Yes | — | Input domains allowed for hotlinking |
| 标签名称 | text_input | Yes | — | Input tag name for resource classification |
| 标签描述 | text_input | No | — | Input optional tag description |

### 安全最佳实践 (Security Best Practices)

**Navigation**: Console > RAM > Users/Roles > Permissions

**Prerequisites**:
- Alibaba Cloud account created
- Possess RAM user or role management permissions

**Steps**:

1. Access the **RAM** console from the top navigation bar
   - Element: **RAM** (link) — top navigation bar
   - Notes: URL is https://ram.console.aliyun.com

2. In the left navigation panel, select **用户** or **角色**
   - Element: **用户/角色** (menu) — left navigation panel

3. On the user or role details page, go to the **权限策略** tab
   - Element: **权限策略** (tab) — user or role details page
   - Notes: Attach custom or system policies following the principle of least privilege

## 常见问题

Q: Where can I find the baseline check policy for MLPS Level 3 compliance?
A: In the Security Center console, navigate to Risk Governance > Baseline Check > Policy Management. Under Baseline Name, select "Classified Protection Compliance > MLPS Level 3-Alibaba Cloud Linux 3 Compliance Baseline Check".

Q: Can I modify the data encryption setting after creating a data table?
A: No. Once "是否加密" (data-at-rest encryption) is enabled during table creation, it cannot be disabled. This is a one-way operation for security reasons.

Q: What permissions do I need to configure access control rules for a cloud product?
A: You need the cloud product's built-in access control management permissions, typically granted via RAM policies such as <ProductName>:UpdateAccessControl or similar actions. Check the specific product's documentation for exact permission requirements.

Q: How do I verify that my confidential container is running in a TEE?
A: While deployment uses command-line tools (not covered here), remote attestation via Inclavare Containers requires verifying the enclave quote against the Enclave Attestation Architecture (EAA). This involves backend validation and is not performed through a console UI.

Q: Why don’t I see the "MLPS Level 3" baseline option in Security Center?
A: Your Security Center edition must support baseline checks for classified protection compliance. Basic editions may not include this feature. Upgrade to a higher edition (e.g., Enterprise or Ultimate) to access MLPS-specific baselines.