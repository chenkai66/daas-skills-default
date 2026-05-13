---
name: es-deployment
description: |
  This guide covers step-by-step console operations for deploying Django applications using Nginx and uWSGI in the Elasticsearch Application Management console. It includes navigation paths, UI element identification, form parameters, and common troubleshooting tips for deployment workflows.
  Trigger: 控制台,console,操作,界面,管理台,dashboard,页面,应用部署,Django部署,Nginx部署,uWSGI部署,项目部署,application management,Elasticsearch console,web deployment,GUI operation,deployment workflow,server configuration,framework setup,Python app,Django project,Nginx configuration,uWSGI setup
---

# Elasticsearch 应用管理 (Application Management) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 部署 Django 应用 (Deploy Django App) | Console > Application Management > Deployment Center > Django Deployment | Python环境, Django项目文件, Nginx安装, uWSGI安装 | Deploy a Django web application using Nginx as reverse proxy and uWSGI as application server |

## 操作步骤

### 部署 Django 应用 (Deploy Django App)

**Navigation**: Console > Application Management > Deployment Center > Django Deployment

**Prerequisites**:
- Python environment already configured
- Django project files uploaded or accessible via repository
- Nginx installed on target instance
- uWSGI installed on target instance

**Steps**:

1. Navigate to the **Deployment Center** page and click the **Deploy Django App** button to start the deployment wizard.  
   - Element: **Deploy Django App** (button) — located in the main action panel under "Supported Frameworks"
   - Notes: Ensure your account has permissions to create and configure application deployments.

2. On the configuration page, fill in the basic application information.  
   - Element: **Application Name** (text_input) — top section of the form
   - Element: **Project Source** (dropdown) — choose between "Upload ZIP", "Git Repository", or "Existing Path"

3. Configure the web server and application server settings.  
   - Element: **Web Server** (dropdown) — must be set to **Nginx**
   - Element: **App Server** (dropdown) — must be set to **uWSGI**
   - Notes: These options are pre-filtered based on the Django deployment template. Do not change unless you have custom requirements.

4. Specify the Django-specific parameters.  
   - Element: **Django Settings Module** (text_input) — e.g., `myproject.settings`
   - Element: **WSGI Entry Point** (text_input) — typically `myproject.wsgi:application`
   - Notes: Incorrect WSGI path will cause uWSGI startup failure.

5. Click **Review & Deploy** to proceed to the summary page.  
   - Element: **Review & Deploy** (button) — bottom-right corner of the form

6. On the review page, verify all settings and click **Confirm Deployment**.  
   - Element: **Confirm Deployment** (button) — appears after validation passes
   - Notes: A confirmation dialog appears — click **Confirm** to initiate deployment. The process may take 2–5 minutes. Wait for the success message before closing the page.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Application Name | text_input | Yes | — | Unique name for your Django application |
| Project Source | dropdown | Yes | Upload ZIP, Git Repository, Existing Path | Source location of your Django project files |
| Web Server | dropdown | Yes | Nginx | Reverse proxy server; must be Nginx for this deployment type |
| App Server | dropdown | Yes | uWSGI | Application server; must be uWSGI for Django |
| Django Settings Module | text_input | Yes | e.g., `myproject.settings` | Python module path to Django settings |
| WSGI Entry Point | text_input | Yes | e.g., `myproject.wsgi:application` | uWSGI entry point conforming to WSGI specification |
| Python Version | dropdown | Yes | 3.8, 3.9, 3.10, 3.11 | Must match the version used during development |
| Virtual Environment Path | text_input | No | — | Optional path to existing virtual environment |

## 常见问题

Q: Where do I find the Django deployment option in the console?
A: Go to Console > Application Management > Deployment Center, then look for the "Deploy Django App" button under supported frameworks. It only appears if your project type is compatible.

Q: What happens if I leave the WSGI Entry Point field empty?
A: The deployment will fail during uWSGI startup because it cannot locate the application callable. Always provide a valid WSGI entry point like `myproject.wsgi:application`.

Q: Can I modify the web server or app server after deployment?
A: No. The Nginx/uWSGI stack is fixed at deployment time. To change servers, you must redeploy the application with a new configuration.

Q: Do I need to manually install Nginx and uWSGI before using this console feature?
A: Yes. The console assumes these components are already installed on the target instance. The deployment process configures them but does not install the binaries.

Q: What permissions are required to deploy a Django application via the console?
A: Your account must have write access to the Application Management workspace and permission to create deployment resources (e.g., instances, configurations). Contact your administrator if the "Deploy Django App" button is disabled.