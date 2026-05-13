---
name: terraform-app
description: |
  This guide covers step-by-step console operations for deploying web applications using Terraform on Alibaba Cloud, including Django apps with Nginx/uWSGI, GitLab code hosting platform, and BT-Panel server management interface. It provides navigation paths, prerequisites, UI interaction steps, and form field details for each deployment scenario.
  Trigger: 控制台,console,操作,界面,管理台,页面,BT-Panel,CI/CD,Django,GitLab,Nginx,Python,code hosting,control panel,dashboard,deployment,framework,hosting,repository,server management,uWSGI,version control,web application,web interface
---

# Terraform 应用部署 (Application Deployment) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 部署 GitLab (Deploy GitLab) | Console > ECS > Instances > Create Instance | An ECS instance is created and meets the following requirements: Operating system: The ECS instance runs a Linux operating system. An inbound rule is added to a security group of the ECS instance to open ports 80, 443, and 22. The instance type of the ECS instance is suitable for the size of your team and the expected workload. | Deploy GitLab code hosting platform on an ECS instance |
| 部署 BT-Panel (Deploy BT-Panel) | Console > ECS > Instances > Manually deploy BT-Panel | ECS instance with public network access enabled, No other services deployed on the ECS instance or a reinitialized system disk, Ability to attach an EIP if public network access is not enabled | Manually deploy BT-Panel server management interface on Linux or Windows |
| 部署 Django 应用 (Deploy Django App) | — | Python环境, Django项目文件, Nginx安装, uWSGI安装 | Use Nginx and uWSGI to deploy a Django web application |

## 操作步骤

### 部署 GitLab (Deploy GitLab)

**Navigation**: Console > ECS > Instances > Create Instance

**Prerequisites**:
- An ECS instance is created and meets the following requirements: Operating system: The ECS instance runs a Linux operating system. An inbound rule is added to a security group of the ECS instance to open ports 80, 443, and 22. The instance type of the ECS instance is suitable for the size of your team and the expected workload.

**Steps**:

1. Click **Create Instance** to start the deployment process  
   - Element: **Create Instance** (button) — top-right corner  
   - Notes: This opens the instance creation wizard

2. Select a region for your GitLab server  
   - Element: **region dropdown** (dropdown) — left navigation panel  

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Public IP address of the GitLab server | text_input | Yes | — | The public IP address of the ECS instance on which you want to install GitLab. |

### 部署 BT-Panel (Deploy BT-Panel)

**Navigation**: Console > ECS > Instances > Manually deploy BT-Panel

**Prerequisites**:
- ECS instance with public network access enabled
- No other services deployed on the ECS instance or a reinitialized system disk
- Ability to attach an EIP if public network access is not enabled

**Steps**:

1. Remotely connect to the ECS instance using Workbench  
   - Element: **Log on to a Linux instance using Workbench** (link) — Documentation section  
   - Notes: For Linux instances, use Workbench for remote connection.

2. Run the installation command in the terminal  
   - Element: **Install BT-Panel for Linux** (button) — Command line interface  
   - Notes: Use the provided command in the terminal.

3. Confirm the installation when prompted  
   - Element: **Enter y as prompted** (text_input) — Terminal prompt  
   - Notes: Enter 'y' to confirm and proceed with the installation.

4. Record the login information displayed after installation  
   - Element: **Panel account login information** (section) — Installation output  
   - Notes: This section contains the username, password, and panel URLs.

5. Configure security group to allow BT-Panel traffic  
   - Element: **Add a security group rule** (link) — Security group settings  
   - Notes: Open the required port (default 8888) in the security group for external access.

6. Access BT-Panel in your browser  
   - Element: **External panel address** (text_input) — Browser address bar  
   - Notes: Enter the external panel address obtained during installation.

7. Enter your credentials on the login page  
   - Element: **Username and password fields** (text_input) — Login page  
   - Notes: Input the username and password recorded during installation.

8. Accept the user agreement to complete login  
   - Element: **I have read and agree to the User Agreement** (checkbox) — Login page  
   - Notes: Select this checkbox to proceed with the login.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Panel account login information | section | No | — | Contains the login details for BT-Panel. |
| External panel address | text | Yes | — | The public login URL for BT-Panel. |
| Internal panel address | text | Yes | — | The private login URL for BT-Panel. |
| username | text | Yes | — | The BT-Panel username. |
| password | password | Yes | — | The password for the BT-Panel username. |

### 部署 Django 应用 (Deploy Django App)

**Navigation**: —

**Prerequisites**:
- Python环境
- Django项目文件
- Nginx安装
- uWSGI安装

**Steps**:

1. Prepare your Django project directory on the server  
   - Notes: Ensure all dependencies are installed via `pip install -r requirements.txt`

2. Configure uWSGI to serve the Django application  
   - Notes: Create a `.ini` configuration file specifying module, virtualenv, and socket

3. Set up Nginx as a reverse proxy to forward requests to uWSGI  
   - Notes: Configure server block with location rules and proxy_pass to uWSGI socket

4. Start uWSGI and Nginx services  
   - Notes: Use systemctl or direct commands to launch both services

5. Verify deployment by accessing the public IP or domain  
   - Notes: Ensure security group allows HTTP/HTTPS traffic

**Form Fields**:  
— (This operation involves manual configuration files rather than console form inputs)

## 常见问题

Q: Where can I find the BT-Panel login credentials after installation?
A: The login credentials (username, password, and panel URLs) are displayed in the terminal output immediately after the installation completes. Make sure to copy them before closing the session.

Q: What ports need to be open in the security group for GitLab deployment?
A: You must open ports 22 (SSH), 80 (HTTP), and 443 (HTTPS) in the ECS instance's security group to allow GitLab access and administration.

Q: Can I deploy Django with Nginx/uWSGI through the console GUI?
A: No, this deployment requires manual configuration of uWSGI and Nginx configuration files on the ECS instance via SSH. The console is used only to provision the underlying ECS instance.

Q: Do I need a clean ECS instance to deploy BT-Panel?
A: Yes, it is strongly recommended to use a fresh ECS instance with no other web services running, or reinitialize the system disk to avoid port conflicts (especially on port 8888).

Q: What should I do if the BT-Panel login page doesn't load?
A: Verify that the security group rule allows inbound traffic on the BT-Panel port (default 8888), and confirm that the ECS instance has a public IP or EIP assigned.