---
name: cas-network
description: |
  This guide covers step-by-step console operations for Certificate Management Service 网络安全 (Network Security), including verifying SSL certificates in browsers, deleting service-linked roles for domain monitoring, and configuring origin servers after enabling one-click HTTPS. It provides navigation paths, UI element identification, and form details for browser automation or manual execution.
  Trigger: 控制台,console,操作,界面,管理台,dashboard,页面,verify SSL certificate,check certificate in browser,domain monitoring role,service-linked role,HTTPS configuration,TLS configuration,SSL验证,证书检查,一键HTTPS,域名监控,服务关联角色,网络安全,CAS,阿里云证书管理
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [排查SSL/TLS证书问题](../../intent/cas-troubleshoot-issues/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# Certificate Management Service 网络安全 (Network Security) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前置条件 | 说明 |
|------|-----------|---------|------|
| 验证SSL证书 (Verify SSL Certificate) | Browser address bar | Domain bound to an SSL certificate | Check if an SSL certificate is properly deployed by visiting the site via HTTPS and looking for the security lock icon |
| 删除服务关联角色 (Delete Service-Linked Role) | Console > Certificate Management Service > Domain Name Monitoring > Alibaba Cloud VPC Domain Names | A monitoring instance must be created and reset | Delete the AliyunServiceRoleForCasMonitor role used by Domain Name Monitoring |
| 启用一键HTTPS后源站调整 (Enable One-Click HTTPS) | Console > CDN > Domain Management > Configure HTTPS | One-click HTTPS enabled; origin server accessible | Adjust origin server settings to support X-Forwarded-For and avoid mixed content after enabling one-click HTTPS |

## 操作步骤

### 验证SSL证书 (Verify SSL Certificate)

**Navigation**: Browser address bar (no console login required)

**Prerequisites**:
- The domain must be bound to a valid SSL certificate
- The website must be publicly accessible over HTTPS

**Steps**:

1. Enter the domain name with the `https://` prefix in the browser's address bar  
   - Element: (text_input) — browser address bar  
   - Notes: For example, enter `https://www.aliyun.com`. Ensure the domain matches the one covered by your SSL certificate.

2. Press Enter to load the webpage  
   - Element: (keyboard action) — press Enter key  
   - Notes: If the page loads successfully and a **security lock icon** appears in the address bar, the SSL certificate is correctly deployed and trusted by the browser.

### 删除服务关联角色 (Delete Service-Linked Role)

**Navigation**: Console > Certificate Management Service > Domain Name Monitoring > Alibaba Cloud VPC Domain Names

**Prerequisites**:
- A monitoring instance must be created and configured
- The monitoring instance must be reset before deleting the role

**Steps**:

1. Log on to the Certificate Management Service console  
   - Element: **Log on to the Certificate Management Service console** (link) — top of the page  
   - Notes: The console URL differs by region (e.g., China vs. international). Use the appropriate regional console.

2. Navigate to the Domain Name Monitoring page and select the **Alibaba Cloud VPC Domain Names** tab  
   - Element: **Alibaba Cloud VPC Domain Names** (tab) — top navigation panel  
   - Notes: This tab displays monitoring instances for domains in Alibaba Cloud VPCs.

3. Find the target monitoring instance and click **Reset** in the Actions column  
   - Element: **Reset** (button) — Actions column in the instance table  
   - Notes: After resetting, all monitored domain names are permanently deleted and cannot be recovered.

4. Delete the **AliyunServiceRoleForCasMonitor** service-linked role  
   - Element: **Delete a service-linked role** (link) — bottom of the page  
   - Notes: Clicking this link opens the RAM console. Follow the linked help documentation to complete deletion. Ensure no other services depend on this role.

### 启用一键HTTPS后源站调整 (Enable One-Click HTTPS)

**Navigation**: Console > CDN > Domain Management > Configure HTTPS

**Prerequisites**:
- One-click HTTPS service enabled for the domain
- Origin server hosting the website content is accessible and under your control

**Steps**:

1. Navigate to the domain configuration page  
   - Element: **Domain Management** (menu) — left navigation panel  
   - Notes: Select the correct domain from the list if multiple domains are managed.

2. Select the domain and click **Edit HTTPS settings**  
   - Element: **Edit HTTPS settings** (button) — main content area  
   - Notes: Ensure one-click HTTPS is already enabled. This operation does not change HTTPS settings but confirms the configuration context for origin adjustments.

**Important Post-Configuration Actions (Not in Console)**:
- Update all resource links (CSS, JS, images) in your web pages to use relative paths or `https://` to avoid **mixed content** warnings.
- Configure your origin server to retrieve the client IP address from the **X-Forwarded-For** HTTP header instead of the direct connection IP, as traffic now passes through the CDN proxy.

## 常见问题

Q: How can I tell if my SSL certificate is working correctly?
A: Visit your site using `https://yourdomain.com` in a browser. If the page loads without security warnings and a lock icon appears in the address bar, the certificate is valid and properly installed.

Q: Why can't I delete the AliyunServiceRoleForCasMonitor role directly?
A: The role can only be deleted after resetting the associated Domain Name Monitoring instance. Resetting removes all monitored domains and releases the role dependency.

Q: Do I need to modify my origin server after enabling one-click HTTPS?
A: Yes. You must update your origin server to read the client IP from the X-Forwarded-For header and ensure all embedded resources (images, scripts) use HTTPS to prevent mixed content issues.

Q: Where is the "Edit HTTPS settings" button located?
A: After selecting your domain in the CDN Domain Management page, look for the "Edit HTTPS settings" button in the main content area under the domain’s configuration section.

Q: What permissions are required to reset a monitoring instance?
A: You need the `cas:ResetMonitoringInstance` permission and sufficient RAM permissions to manage service-linked roles, typically granted via the `AliyunCASFullAccess` policy or custom policies.