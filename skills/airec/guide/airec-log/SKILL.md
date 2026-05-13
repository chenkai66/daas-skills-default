---
name: airec-log
description: |
  This guide covers step-by-step console operations for changing the display language of the Kibana log visualization interface in AIRec Observability. It details navigation through the Apsara Infrastructure Management Framework to access Kibana container nodes and modify the i18n.locale setting via TerminalService. The process involves cluster and service inspection, role selection, and terminal-based configuration file editing.
  Trigger: 控制台,console,操作,界面,管理台,dashboard,页面,Kibana,log UI,language setting,visualization,logging,observability,ELK,log dashboard,UI customization,localization,internationalization,user preference,log analysis,monitoring UI
---

# AIRec 可观测性 (Observability) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 更改Kibana语言 (Change Kibana Language) | Products > Product List > Apsara Stack O&M > Apsara Infrastructure Management Framework | - The URL of the Apsara Stack Operations console is obtained<br>- Google Chrome browser is recommended<br>- logservicelite-elk has reached the desired state | Switch the Kibana UI language by modifying i18n.locale in kibana.yml.tpl via terminal access |

## 操作步骤

### 更改Kibana语言 (Change Kibana Language)

**Navigation**: Console > Products > Product List > Apsara Stack O&M > Apsara Infrastructure Management Framework

**Prerequisites**:
- The URL of the Apsara Stack Operations console is obtained
- Google Chrome browser is recommended
- logservicelite-elk has reached the desired state

**Steps**:

1. Navigate to the Apsara Infrastructure Management Framework  
   - Element: **Products** (menu) — left-side navigation pane

2. Select Apsara Stack O&M and then Apsara Infrastructure Management Framework  
   - Element: **Apsara Stack O&M** (link) — Product List page

3. Go to Cluster Operations and find the tianji cluster  
   - Element: **Operations > Cluster Operations** (menu) — left-side navigation pane

4. Click the cluster name to access cluster details  
   - Element: **tianji** (link) — Cluster Operations page

5. Search for logservicelite-elk service and click its name  
   - Element: **logservicelite-elk** (link) — Services tab of Cluster Details

6. Click the logservicelite-elk.Kibana# server role and select Terminal in Actions column  
   - Element: **logservicelite-elk.Kibana#** (link) — machine list  
   - Notes: The Terminal option appears in the Actions column for the selected role

7. Click the machine in the left-side navigation pane to log on via TerminalService  
   - Element: **Terminal** (button) — TerminalService page  
   - Notes: After clicking, you will be connected to the Kibana container node where you can edit the kibana.yml.tpl file to set `i18n.locale: "en"` for English or `"zh-CN"` for Chinese

**Form Fields**: None

## 常见问题

Q: Where can I find the Kibana language configuration file?
A: The configuration file is kibana.yml.tpl, located on each Kibana container node. You must access the node via TerminalService through the Apsara Infrastructure Management Framework to edit it.

Q: Do I need to restart Kibana after changing the i18n.locale setting?
A: Yes, after modifying kibana.yml.tpl, you typically need to restart the Kibana service for the language change to take effect. Follow your deployment’s standard restart procedure.

Q: Can I change the Kibana language directly from the Kibana web UI?
A: No, in this deployment model, the language is controlled by the i18n.locale setting in kibana.yml.tpl and cannot be changed through the Kibana user interface itself.

Q: What permissions are required to access TerminalService for Kibana nodes?
A: You need administrative access to the Apsara Infrastructure Management Framework and appropriate O&M permissions to view cluster details and use TerminalService on service roles.

Q: Is the language setting applied globally or per user?
A: The i18n.locale setting in kibana.yml.tpl applies globally to all users of that Kibana instance, as it is a server-side configuration.