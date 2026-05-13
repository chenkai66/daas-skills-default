---
name: idaas-deploy
description: |
  This guide provides step-by-step instructions for deploying Django applications through the IDaaS web console using Nginx and uWSGI. It covers navigation, configuration, and deployment workflows for web server-based application hosting.
  Trigger: 控制台,console,操作,界面,管理台,dashboard,页面,deployment,Django,Nginx,uWSGI,web server,应用部署,application deployment,部署,hosting,configuration,setup,management UI,GUI,web app,Python,server configuration
---

# IDaaS 应用部署 (Application Deployment) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 部署Django应用 (Deploy Django App) | Console > Application Deployment > Web Applications > Django Deployment | Python环境, Django项目文件, Nginx安装, uWSGI安装 | Deploy a Django web application using Nginx as reverse proxy and uWSGI as application server |

## 操作步骤

### 部署Django应用 (Deploy Django App)

**Navigation**: Console > Application Deployment > Web Applications > Django Deployment

**Prerequisites**:
- A ready Django project package (including `manage.py`, `wsgi.py`, and `requirements.txt`)
- Python runtime environment already configured on the target instance
- Nginx and uWSGI installed and accessible in the deployment environment
- Valid access permissions to the Application Deployment module

**Steps**:

1. On the **Django Deployment** page, click the **Create Deployment** button to start a new deployment task  
   - Element: **Create Deployment** (button) — located in the top-left action bar  
   - Notes: Ensure you are in the correct region/project workspace before proceeding

2. In the deployment configuration panel, upload your Django application package  
   - Element: **Upload Application Package** (button) — under "Application Source" section  
   - Notes: Supported formats include `.zip` or `.tar.gz`; the root must contain `manage.py`

3. Configure the web server integration settings  
   - Element: **Web Server Type** (dropdown) — select **Nginx + uWSGI**  
   - Notes: This option enables the required proxy and WSGI handler setup automatically

4. Specify the WSGI entry point for your Django project  
   - Element: **WSGI Module Path** (text_input) — e.g., `myproject.wsgi`  
   - Notes: Must match the Python import path to your `wsgi.py` file relative to the project root

5. Set the listening port for the uWSGI process  
   - Element: **uWSGI Port** (number_input) — default is `8001`  
   - Notes: Ensure this port does not conflict with other services on the instance

6. Review and confirm the Nginx configuration template  
   - Element: **Nginx Config Preview** (panel) — shows auto-generated server block  
   - Notes: The system auto-configures proxy_pass to the uWSGI socket/port; manual edits are not allowed in this view

7. Click **Deploy** to initiate the deployment process  
   - Element: **Deploy** (button) — bottom-right of the configuration dialog  
   - Notes: After clicking, wait for the success message; the page may take 10–30 seconds to reflect status

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Application Name | text_input | Yes | — | Unique name for your deployed app (alphanumeric and hyphens only) |
| Web Server Type | dropdown | Yes | Nginx + uWSGI | Selects the web server stack; only one option currently supported |
| WSGI Module Path | text_input | Yes | — | Python module path to the WSGI application callable (e.g., `mysite.wsgi`) |
| uWSGI Port | number_input | Yes | 1024–65535 | TCP port for uWSGI to listen on; must be unused |
| Auto-restart on Failure | toggle | No | On / Off | Enables process monitoring and automatic restart if uWSGI crashes |
| Environment Variables | textarea | No | — | Key-value pairs (one per line, e.g., `DEBUG=False`) injected into Django runtime |

## 常见问题

Q: Where do I find the Django deployment feature in the console?
A: Navigate to Console > Application Deployment > Web Applications, then select the "Django Deployment" card or tab.

Q: What happens if I leave the WSGI Module Path field empty?
A: The deployment will fail during validation. This field is required and must point to a valid WSGI entry module in your project.

Q: Can I modify the Nginx configuration after deployment?
A: Not directly through the console. The Nginx config is managed by the deployment system. To customize it, you must use advanced deployment modes or SSH into the instance (if permitted by your security policy).

Q: Do I need to pre-install Django in the environment?
A: No—your `requirements.txt` file (included in the uploaded package) will be used to install dependencies, including Django, during deployment.

Q: What permissions are required to perform this operation?
A: You need the `ApplicationDeployment.Create` and `Instance.Access` permissions, typically granted via roles like "Application Operator" or "Deployment Administrator".