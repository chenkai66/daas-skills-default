---
name: alinux-compiler
description: |
  This guide covers console-based installation and configuration steps for Alibaba Cloud Compiler on Alibaba Cloud Linux 3 to compile C++ applications with support for modern C++ features. It includes navigating the ECS instance management console, accessing development tools, and initiating compiler setup workflows through the web interface. 
  Trigger: 控制台,console,操作,界面,管理台,dashboard,页面,编译器,Compiler,安装,C++,应用程序,编译,Alibaba Cloud Compiler,C++20 Coroutines,Modules,yaLanTingLibs,serialization library,RPC library,HTTP library,ECS instance,Alibaba Cloud Linux 3,development tools,build tools
---

# Alibaba Cloud Linux 开发工具 (Development Tools) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 编译C++应用程序 (Compile C++ Application) | ECS Console > Instances & Images > Instances > [Instance ID] > Connect/Manage > Development Tools | An Elastic Compute Service (ECS) instance that runs Alibaba Cloud Linux 3 is created | Install and configure Alibaba Cloud Compiler via the web console to build C++ applications with C++20 Coroutines and Modules support |

## 操作步骤

### 编译C++应用程序 (Compile C++ Application)

**Navigation**: ECS Console > Instances & Images > Instances > [Select Target Instance] > Connect/Manage > Development Tools

**Prerequisites**:
- An Elastic Compute Service (ECS) instance that runs Alibaba Cloud Linux 3 is created
- The instance is in Running status
- You have permissions to access the instance management console

**Steps**:

1. In the **Instances** list, locate your Alibaba Cloud Linux 3 instance and click its **Instance ID** link.
   - Element: **Instance ID** (link) — in the main instances table row
   - Notes: Ensure the instance OS is "Alibaba Cloud Linux 3"

2. On the instance details page, scroll to the **Remote Connection** section and click **Connect/Manage**.
   - Element: **Connect/Manage** (button) — top-right area of the instance overview panel

3. In the pop-up management window, select the **Development Tools** tab.
   - Element: **Development Tools** (tab) — within the instance management dialog header

4. Click the **Install Alibaba Cloud Compiler** button to begin setup.
   - Element: **Install Alibaba Cloud Compiler** (button) — center of the Development Tools panel
   - Notes: This action triggers an automated installation script inside the instance

5. Wait for the installation progress bar to complete. A success message will appear when finished.
   - Element: **Installation Progress** (panel) — shows real-time status
   - Notes: Do not close the window during installation. The process typically takes 1–2 minutes.

6. After installation, click **Open Terminal** to launch a web-based shell session.
   - Element: **Open Terminal** (button) — appears after successful installation
   - Notes: The terminal runs inside your browser and is pre-configured with compiler environment variables

7. In the terminal, verify the compiler version by running: `alcc --version`
   - Element: **Terminal Input Area** (textarea) — bottom of the terminal panel
   - Notes: Expected output includes support for C++20 Coroutines and Modules

8. To compile a C++ application using Modules or Coroutines, use standard `alcc` commands (e.g., `alcc -std=c++20 app.cpp -o app`)
   - Notes: The compiler supports yaLanTingLibs, serialization library, RPC library, and HTTP library out of the box

**Form Fields**: —

## 常见问题

Q: Where can I access the Development Tools panel for my ECS instance?
A: Navigate to the ECS Console, go to Instances & Images > Instances, click your instance ID, then click Connect/Manage and select the Development Tools tab in the management dialog.

Q: What happens if I try to install Alibaba Cloud Compiler on an instance that is not running Alibaba Cloud Linux 3?
A: The "Install Alibaba Cloud Compiler" button will be disabled or hidden. This feature is only available for Alibaba Cloud Linux 3 instances.

Q: Can I modify compiler settings after installation through the console?
A: The console only handles initial installation. Post-installation configuration (e.g., flags, paths) must be done via the terminal using standard command-line tools.

Q: Does installing Alibaba Cloud Compiler require additional fees?
A: No, Alibaba Cloud Compiler is provided free of charge as part of the Alibaba Cloud Linux 3 development toolchain.

Q: What C++ features are supported by Alibaba Cloud Compiler?
A: It fully supports C++20 Coroutines and Modules, and includes optimized libraries such as yaLanTingLibs, serialization library, RPC library, and HTTP library for high-performance application development.