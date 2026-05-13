---
name: opensearch-development
description: |
  This guide covers console-based operations for integrating OpenSearch SDKs and using the Download Hub to embed OpenSearch capabilities into applications. It includes navigation paths, UI interactions, and configuration steps for SDK setup via the web console.  
  Trigger: Download Hub, SDK configuration, SDK development, SDK documentation, SDK guide, SDK integration, SDK reference, SDK setup, SDK tutorial, application integration, console, dashboard, development tools, software development, 控制台, 操作, 界面, 管理台, 页面
---

# OpenSearch SDK与集成 (SDK and Integration) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 集成OpenSearch功能 (Integrate OpenSearch Features) | Console > Development Guide > Download Hub | 无 | Access SDKs and command-line tools for Cava-based plug-ins |
| SDK集成 (SDK Integration) | Console > Developer Guide > SDK Reference | 无 | View language-specific SDK documentation and installation guides |

## 操作步骤

### 集成OpenSearch功能 (Integrate OpenSearch Features)

**Navigation**: Console > Development Guide > Download Hub

**Prerequisites**:
- None

**Steps**:

1. Navigate to the **Download Hub** page from the left-side navigation menu under **Development Guide**.
   - Element: **Download Hub** (link) — located in the left navigation panel under "Development Guide"
   - Notes: This page lists available SDKs and tools for integration.

2. Review the list of downloadable resources, including SDKs for multiple programming languages and the command-line tool for Cava-based plug-ins.
   - Element: **SDK Downloads** (section) — main content area
   - Notes: Each entry includes a brief description and download or documentation link.

3. Click the relevant **Download** or **Documentation** link for your target language or tool.
   - Element: **Download** (button) or **Documentation** (link) — inline with each SDK/tool entry
   - Notes: These actions open external pages or initiate file downloads; no in-console configuration is required.

**Form Fields**: None

### SDK集成 (SDK Integration)

**Navigation**: Console > Developer Guide > SDK Reference

**Prerequisites**:
- None

**Steps**:

1. In the console, go to **Developer Guide** in the left navigation panel and select **SDK Reference**.
   - Element: **SDK Reference** (link) — under "Developer Guide" section
   - Notes: This page serves as a central reference for all supported SDKs.

2. Browse the list of supported programming languages: Java, PHP, Go, Python, C#, and TypeScript.
   - Element: **Language Tabs** (tab) — top of the content area
   - Notes: Selecting a tab displays language-specific installation instructions and code examples.

3. For your chosen language, review the dependency installation commands and sample code snippets.
   - Element: **Code Example Panel** (panel) — appears after selecting a language tab
   - Notes: The examples include usage of Swagger 2.0 and Swagger Codegen where applicable.

4. Use the provided links to access full SDK documentation or source repositories.
   - Element: **View Full Documentation** (link) — below each code example
   - Notes: These links lead to external documentation sites; no further console interaction is needed.

**Form Fields**: None

## 常见问题

Q: Where can I find the OpenSearch SDKs for my programming language?
A: You can find all supported SDKs in the console under **Developer Guide > SDK Reference**. The page provides tabs for Java, PHP, Go, Python, C#, and TypeScript with installation instructions and examples.

Q: Is there a command-line tool available for plug-in development?
A: Yes, the **Download Hub** (under **Development Guide**) provides access to a command-line tool specifically designed for Cava-based plug-ins.

Q: Do I need special permissions to access the SDK Reference or Download Hub pages?
A: No special permissions are required. These pages are part of the public developer documentation and are accessible to any user with console access.

Q: Can I download the SDK directly from the console?
A: The console provides download links or redirects to external repositories (e.g., GitHub, package managers). Actual downloads occur outside the console interface.

Q: Are Swagger 2.0 and Swagger Codegen mentioned in the SDK documentation?
A: Yes, the SDK Reference explicitly references **Swagger 2.0** and **Swagger Codegen** as part of the integration workflow for generating client libraries, particularly in the context of API compatibility.