---
name: cas-webserver
description: |
  This guide covers step-by-step console and system configuration operations required to prepare an Nginx web server for SSL certificate one-click deployment via the Certificate Management Service. It includes file edits, service configuration, and environment setup on supported Linux distributions.  
  Trigger: 控制台,console,操作,界面,管理台,dashboard,页面,Nginx,web server,SSL configuration,certificate deployment,server setup,HTTPS setup,TLS configuration,web server guide,Nginx SSL,Apache SSL,一键部署,证书部署,Web服务器配置
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [部署SSL证书到服务器](../../intent/cas-deploy-certificate/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# Certificate Management Service Web服务器配置 (Web Server Configuration) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 配置Nginx支持SSL部署 (Configure Nginx for SSL Deployment) | Console > ECS > Instances > Deploy SSL Certificate | - 已安装支持的Nginx版本（Alibaba Cloud Linux 3.x: 1.18.0-2.1.al8 ~ 1.20.1-1.0.5.al8；Ubuntu 22.04: 从apt源安装）<br>- 未使用自行构建的Nginx，仅支持包管理器安装（yum/apt）<br>- 已完成部署任务的前提条件检查 | Configure Nginx to support one-click SSL certificate deployment using PKCS#11 and ACM integration |

## 操作步骤

### 配置Nginx支持SSL部署 (Configure Nginx for SSL Deployment)

**Navigation**: Console > ECS > Instances > Deploy SSL Certificate

**Prerequisites**:
- Nginx installed via package manager (yum or apt) on Alibaba Cloud Linux 3.x or Ubuntu 22.04 within supported version ranges
- Access to the instance via SSH or terminal with root/sudo privileges
- Certificate Management Service one-click deployment task initiated and prerequisites validated

**Steps**:

1. Open the Nginx main configuration file **/etc/nginx/nginx.conf**
   - Element: **/etc/nginx/nginx.conf** (text_input) — located in the file system at `/etc/nginx/`
   - Notes: Use a text editor like `vi` or `nano` with sufficient permissions (e.g., `sudo vi /etc/nginx/nginx.conf`)

2. Add the line **ssl_engine pkcs11;** immediately after the line `pid /run/nginx.pid;`
   - Element: **ssl_engine pkcs11;** (text_input) — inside the main context of the configuration file
   - Notes: Do not include comment symbols (`#`). This enables the PKCS#11 engine for SSL operations.

3. Locate the commented block labeled **Settings for a TLS enabled server** and uncomment it. Inside the `server { ... }` block, add the directive **include "/etc/acm/ssl/nginx-acm.conf";**
   - Element: **include "/etc/acm/ssl/nginx-acm.conf"** (text_input) — within the `server` block
   - Notes: Ensure the path is enclosed in double quotes and ends with a semicolon.

4. Edit the systemd service file **/usr/lib/systemd/system/nginx.service**
   - Element: **/usr/lib/systemd/system/nginx.service** (text_input) — located in the systemd unit directory
   - Notes: If the file is not found at this path, use `sudo find / -name "nginx.service"` to locate it.

5. In the **[Service]** section of the nginx.service file, add two environment variables:
   - **Environment="P11_KIT_SERVER_ADDRESS=unix:path=/etc/acm/ssl/acm-p11-kit.sock"**
   - **Environment="OPENSSL_CONF=/etc/acm/ssl/openssl-acm.cnf"**
   - Element: **Environment="P11_KIT_SERVER_ADDRESS=unix:path=/etc/acm/ssl/acm-p11-kit.sock"** (text_input) — under the [Service] section
   - Notes: Both lines must be added exactly as shown. These configure OpenSSL to use ACM-managed PKCS#11 resources.

6. Reload the systemd daemon to apply the service changes by running the command **systemctl daemon-reload**
   - Element: **systemctl daemon-reload** (text_input) — executed in the terminal command line
   - Notes: After this step, restart Nginx (`sudo systemctl restart nginx`) to apply all configuration changes. Wait for the service to become active before proceeding with certificate deployment.

**Form Fields**: None

## 常见问题

Q: Where can I find the nginx.service file if it's not in /usr/lib/systemd/system/?
A: Use the command `sudo find / -name "nginx.service"` to locate the correct path. Common alternative locations include `/lib/systemd/system/` on some Ubuntu systems.

Q: What happens if I skip adding ssl_engine pkcs11; to nginx.conf?
A: The Nginx server will not be able to access private keys stored via the PKCS#11 interface used by the Certificate Management Service, causing SSL deployment to fail during the one-click process.

Q: Can I modify the Nginx configuration after deploying the certificate?
A: Yes, but avoid removing or altering the `include "/etc/acm/ssl/nginx-acm.conf";` line or the `ssl_engine pkcs11;` directive, as these are required for ongoing certificate management and renewal.

Q: Do I need to restart Nginx after editing the configuration files?
A: Yes. After modifying both nginx.conf and nginx.service, run `sudo systemctl daemon-reload` followed by `sudo systemctl restart nginx` to ensure all changes take effect.

Q: Is Apache supported for one-click SSL deployment in this workflow?
A: No. This specific guide and the underlying one-click deployment mechanism currently only support Nginx configured with PKCS#11 integration as described. Apache is listed in trigger keywords for discoverability but is not covered by this operation.