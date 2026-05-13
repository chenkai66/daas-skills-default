---
name: cas-app
description: |
  This guide covers step-by-step console operations for deploying Django web applications using Nginx and uWSGI in the Certificate Management Service application deployment interface.
  It includes navigation paths, prerequisites, UI interaction steps, and configuration details for setting up a production-ready Django environment.
  Trigger: 控制台,console,操作,界面,管理台,dashboard,页面,指南,教程,步骤,如何,使用,配置,设置,向导,流程,Django,Nginx,uWSGI,部署,应用,Web,服务器,项目,安装,运行
---

# Certificate Management Service 应用部署 (Application Deployment) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 部署Django应用 (Deploy Django Application) | Console > Application Deployment > Deploy Django App | Python环境, Django项目文件, Nginx安装, uWSGI安装 | Deploy a Django web application using Nginx as the reverse proxy and uWSGI as the application server |

## 操作步骤

### 部署Django应用 (Deploy Django Application)

**Navigation**: Console > Application Deployment > Deploy Django App

**Prerequisites**:
- Python environment already configured
- Django project files uploaded or accessible
- Nginx installed on the target instance
- uWSGI installed on the target instance

**Steps**:

1. On the **Application Deployment** dashboard, click the **Deploy Django App** card to start the deployment wizard  
   - Element: **Deploy Django App** (panel) — center of the main panel

2. In the deployment configuration page, fill in the basic application information  
   - Element: **Application Name** (text_input) — top section of the form  
   - Notes: Must be unique within the current workspace

3. Specify the path to your Django project directory  
   - Element: **Project Directory** (text_input) — under "Source Configuration" section  
   - Notes: Provide the absolute path where your `manage.py` file is located

4. Configure the uWSGI settings  
   - Element: **uWSGI Socket Path** (text_input) — in "Application Server Settings"  
   - Element: **Number of Workers** (number_input) — same section  
   - Notes: Default socket path is `/tmp/django.sock`; adjust based on your security policy

5. Set up Nginx integration  
   - Element: **Nginx Config Template** (dropdown) — under "Web Server Settings"  
   - Options: default_django, custom  
   - Notes: Select **custom** only if you have a pre-defined Nginx configuration file

6. Review and deploy  
   - Element: **Deploy** (button) — bottom-right corner of the page  
   - Notes: After clicking **Deploy**, wait for the success message in the notification panel. The deployment may take 1–3 minutes.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Application Name | text_input | Yes | — | Unique identifier for your deployed application |
| Project Directory | text_input | Yes | — | Absolute path to the root directory containing manage.py |
| uWSGI Socket Path | text_input | Yes | — | Unix socket path for uWSGI communication (e.g., /tmp/django.sock) |
| Number of Workers | number_input | No | ≥1 | Number of uWSGI worker processes (default: 4) |
| Nginx Config Template | dropdown | Yes | default_django, custom | Predefined or custom Nginx configuration template |
| Enable HTTPS | checkbox | No | — | Automatically configure SSL termination via Certificate Management Service |
| Static Files URL | text_input | No | — | URL prefix for serving static files (e.g., /static/) |

## 常见问题

Q: Where do I upload my Django project files before deployment?
A: You must ensure your Django project files are already present on the target ECS instance at the specified **Project Directory** path. The console does not handle file uploads; use SCP, SFTP, or Git to place your code beforehand.

Q: Can I modify the uWSGI or Nginx configuration after deployment?
A: Yes. After deployment, you can access the instance directly to edit `/etc/nginx/sites-enabled/your_app` and the uWSGI `.ini` configuration file. However, changes made outside the console will not be reflected in the deployment record.

Q: What happens if I leave the "Static Files URL" field empty?
A: If left empty, static files will not be served by Nginx. You must either configure Django’s `STATIC_URL` correctly and collect static files, or manually set this field to match your project’s static URL pattern.

Q: Do I need a domain name to complete this deployment?
A: No. You can deploy using the instance’s public IP. However, if you enable HTTPS via the **Enable HTTPS** option, you must have a valid certificate associated with a domain name in the Certificate Management Service.

Q: Which versions of Django, Nginx, and uWSGI are supported?
A: The deployment process supports Django 2.2+, Nginx 1.14+, and uWSGI 2.0+. Ensure compatibility between your project dependencies and these versions before deployment.