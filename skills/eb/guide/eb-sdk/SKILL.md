---
name: eb-sdk
description: |
  This guide covers step-by-step console and development environment setup operations for installing EventBridge SDKs in multiple programming languages including C++, PHP, and TypeScript. It includes navigation paths, prerequisites, UI interactions, and configuration details for software development workflows in the EventBridge console or associated package management interfaces.
  Trigger: C++, Go, Java, JavaScript, PHP, SDK, TypeScript, configure, console, dashboard, dependency, development, install, library, package, programming language, setup, 控制台, 操作, 界面, 管理台, 页面
---

# EventBridge 软件开发 (Software Development) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 安装SDK (Install SDK) | Console > Software Development > SDKs > C++ | 无 | Install EventBridge SDK for C++ development on Linux or Windows |
| 安装PHP SDK (Install PHP SDK) | Console > Software Development > SDKs > PHP | PHP is installed, Composer is installed | Set up EventBridge SDK for PHP applications using Composer |
| 安装TypeScript SDK (Install TypeScript SDK) | Console > Software Development > SDKs > TypeScript | Node.js 8.0 or later installed | Install EventBridge SDK for TypeScript development via npm |

## 操作步骤

### 安装SDK (Install SDK)

**Navigation**: Console > Software Development > SDKs > C++

**Prerequisites**:
- None

**Steps**:

1. Navigate to the **C++ SDK** installation page in the EventBridge console.
   - Element: **C++ SDK** (link) — under the "SDKs" section in the left navigation panel

2. Review the system requirements for your operating system (Linux or Windows).
   - Element: **Linux Installation** (tab) — top of the documentation panel
   - Element: **Windows Installation** (tab) — adjacent to Linux tab

3. If using Linux, ensure build tools and dependencies are available. Click **Download Source Code** to get the SDK package.
   - Element: **Download Source Code** (button) — in the Linux installation instructions section
   - Notes: The SDK uses CMake for building; ensure CMake ≥ 3.1 is installed

4. If using Windows, install Visual Studio with C++ support, then download the source code.
   - Element: **Visual Studio Requirements** (section) — lists required components
   - Notes: After downloading, extract and run CMake to generate build files

5. Follow the on-screen terminal commands to compile and install the SDK.
   - Notes: No interactive form is used—this operation guides command-line setup via console documentation

**Form Fields**: —

### 安装PHP SDK (Install PHP SDK)

**Navigation**: Console > Software Development > SDKs > PHP

**Prerequisites**:
- PHP is installed
- Composer is installed

**Steps**:

1. Go to the **PHP SDK** setup page in the EventBridge console.
   - Element: **PHP SDK** (link) — listed under SDKs in the navigation menu

2. Verify that your environment meets the prerequisites by checking the **Requirements** section.
   - Element: **Requirements** (section) — displays "PHP ≥ 7.0" and "Composer installed"

3. Open your terminal and run the provided Composer command to install the SDK.
   - Element: **Installation Command** (textarea) — shows `composer require alibabacloud/eventbridge`
   - Notes: Copy the exact command from this field; do not modify package name

4. Confirm successful installation by checking the `vendor/` directory or running a test script.
   - Notes: The console does not execute commands—it provides guidance only

**Form Fields**: —

### 安装TypeScript SDK (Install TypeScript SDK)

**Navigation**: Console > Software Development > SDKs > TypeScript

**Prerequisites**:
- Node.js 8.0 or later installed

**Steps**:

1. Access the **TypeScript SDK** installation guide from the console sidebar.
   - Element: **TypeScript SDK** (link) — under the SDKs category

2. Confirm Node.js version by reviewing the **Environment Preparation** section.
   - Element: **Environment Preparation** (section) — states "Node.js ≥ 8.0 required"

3. In your project directory, run the npm install command shown in the console.
   - Element: **npm install Command** (textarea) — displays `npm install @alicloud/eventbridge --save`
   - Notes: Ensure you are in the correct project root before running

4. Import and initialize the SDK in your TypeScript code as demonstrated in the example snippet.
   - Element: **Code Example** (panel) — shows import syntax and client initialization
   - Notes: The console provides sample code but does not validate your implementation

**Form Fields**: —

## 常见问题

Q: Do I need to use the EventBridge console to install SDKs, or can I just use package managers directly?
A: You can install SDKs directly using package managers (e.g., Composer, npm), but the console provides verified commands, version compatibility notes, and setup guidance tailored to your cloud account.

Q: What should I do if the SDK installation fails due to missing dependencies?
A: Refer to the **Requirements** or **Prerequisites** section on the SDK’s console page. For C++, ensure CMake and build tools are installed; for PHP, verify Composer is working; for TypeScript, confirm Node.js version.

Q: Can I install multiple language SDKs in the same project?
A: Yes, but each SDK must be managed by its respective package manager (e.g., npm for TypeScript, Composer for PHP). The console guides are language-specific and should be followed independently per runtime.

Q: Are there any IAM permissions required to access the SDK installation pages in the console?
A: No special permissions are needed—SDK documentation pages are publicly accessible to all authenticated users in the EventBridge console.

Q: Where can I find the latest version number of each SDK?
A: The console displays the current stable version in the installation command examples (e.g., in the `composer require` or `npm install` lines). Version tags are not configurable via UI forms.