---
name: idaas-sync
description: |
  This guide covers step-by-step console operations for synchronizing identity data from an Active Directory (AD) domain to DingTalk using Alibaba Cloud IDaaS. It includes creating an IDaaS instance, binding AD, configuring field mapping, setting up outbound synchronization to DingTalk, and managing sync settings.  
  Trigger: 控制台,console,操作,界面,管理台,dashboard,页面,user guide,sync console,AD sync,DingTalk sync,directory sync,user sync,group sync,attribute sync,provisioning,deprovisioning,delta sync,full sync,sync schedule,sync rules,mapping rules,conflict resolution,sync status,sync logs,AD domain,domain data
---

# IDaaS 身份同步 (Identity Synchronization) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 同步AD到钉钉 (Synchronize AD to DingTalk) | Console > IDaaS > Create Instance > Quick Start > Bind AD > Select Scenario > Field Mapping > Save and Push | - Accessible AD domain with read permissions<br>- DingTalk Open Platform account with CorpId/AppKey/AppSecret<br>- Network connectivity between IDaaS, AD, and DingTalk | Configures end-to-end identity synchronization from Active Directory to DingTalk via IDaaS |

## 操作步骤

### 同步AD到钉钉 (Synchronize AD to DingTalk)

**Navigation**: Console > IDaaS > Create Instance > Quick Start > Bind AD > Select Scenario > Field Mapping > Save and Push

**Prerequisites**:
- An Active Directory (AD) domain with accessible server
- Administrator account with read permissions for AD
- DingTalk Open Platform account with application creation rights
- CorpId and AppKey/AppSecret from DingTalk Open Platform
- Network access from IDaaS to AD and DingTalk endpoints

**Steps**:

1. Go to the Alibaba Cloud IDaaS Management Console  
   - Element: **Alibaba Cloud IDaaS Management Console** (link) — top navigation bar

2. Click **Create Instance** to start setup  
   - Element: **Create Instance** (button) — main content area

3. Enter an instance name and accept the Alibaba Cloud Product Terms of Service, then click **Create**  
   - Element: **Create** (button) — bottom of form

4. On the **Quick Start** page, click **Bind AD**  
   - Element: **Bind AD** (button) — Quick Start section

5. On the **Connect To AD** page, enter your AD server details  
   - Element: **Connect To AD** (page title) — top of page  
   - Notes: Provide Server Address, enable LDAPS/StartTLS if needed, and input Administrator Account and Password

6. In the **Select a scenario** section, choose required capabilities  
   - Element: **Select a scenario** (section) — main content area  
   - Notes: Options include Synchronization Direction, Incremental Synchronization, Delegated Authentication, and Automatic Password Update

7. Navigate to the **Field Mapping** tab to configure attribute mapping between AD and IDaaS  
   - Element: **Field Mapping** (tab) — left navigation panel

8. Click **Save and Push** to initiate a full synchronization  
   - Element: **Save and Push** (button) — bottom of page  
   - Notes: Alternatively, use **Save Only** and trigger sync later via **Push/Pull Now**

9. In the left navigation menu under **IdPs**, click **Bind DingTalk**  
   - Element: **Bind DingTalk** (button) — left navigation panel

10. Select **Outbound** as the synchronization direction  
    - Element: **Outbound** (radio) — setup mode selection

11. Fill in the **Create Application** form with DingTalk credentials  
    - Element: **Create Application** (panel) — main content area  
    - Notes: Obtain Display Name, CorpId, AppKey, AppSecret, Callback Domain Name, and Application Homepage Address from DingTalk Open Platform

12. Add the listed **Server Outbound IP** addresses to your DingTalk app’s IP whitelist  
    - Element: **Server Outbound IP** (text_input) — Development Management section  
    - Notes: IPs include 112.124.239.96, 112.124.239.101, and others provided in console

13. In DingTalk’s **Permission Management**, grant all permissions under Address Book Management and Application Management  
    - Element: **Permission Management** (section) — application details page  
    - Notes: Set authorization scope to **All Employees**

14. In the **Select a scenario** section for DingTalk, choose synchronization options  
    - Element: **Select a scenario** (section) — main content area

15. Use the **Field Mapping** tab to map IDaaS user attributes to DingTalk fields  
    - Element: **Field Mapping** (tab) — left navigation panel  
    - Notes: Click **Add Field** to map custom attributes like office location

16. Click **Save and Push Now** to execute immediate full synchronization to DingTalk  
    - Element: **Save and Push Now** (button) — bottom of page  
    - Notes: If uncertain, select **Save Only, Do Not Push For Now** and trigger manually later

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Instance Name | text_input | Yes | — | A unique name for the IDaaS instance |
| Display Name | text_input | Yes | — | The name visible to users when logging into or using IDaaS |
| Server Address | text_input | Yes | — | The address of the AD server (e.g., 127.0.0.1:389) |
| LDAPS/StartTLS | checkbox | No | — | Enables secure connection to AD; recommended for improved security |
| Outbound IP | text_input | No | — | Whitelist IP addresses allowed to connect to AD from IDaaS |
| Administrator Account | text_input | Yes | — | Account used by IDaaS to read AD data; supports UPN or DN format |
| Administrator Password | text_input | Yes | — | Password for the administrator account |
| CorpId | text_input | Yes | — | Unique identifier obtained from DingTalk Open Platform |
| AppKey | text_input | Yes | — | Application key obtained from DingTalk Open Platform |
| AppSecret | text_input | Yes | — | Application secret obtained from DingTalk Open Platform |
| Callback Domain Name | text_input | Yes | — | Required for DingTalk QR code login; must be configured in DingTalk app |
| Application Homepage Address | text_input | Yes | — | URL users access after signing in via single sign-on |
| Target Node | text_input | Yes | — | DingTalk department ID where synchronized data will be imported; root department ID is 1 by default |
| Mapping Identifier | dropdown | No | mobile, email, userid, employee_id | Field used to match IDaaS accounts with existing DingTalk users |

## 常见问题

Q: Where do I find the CorpId, AppKey, and AppSecret for DingTalk?
A: These are obtained from the DingTalk Open Platform when you create an enterprise internal application. Navigate to your app’s details page to view them.

Q: What happens if I leave the Target Node field empty?
A: The field is required. If omitted, synchronization will fail. By default, use "1" to sync to the root department in DingTalk.

Q: Can I modify field mappings after saving the configuration?
A: Yes. You can return to the **Field Mapping** tab at any time to update attribute mappings before triggering another sync.

Q: Do I need to reconfigure everything if I want to switch from full sync to incremental sync later?
A: No. You can edit the **Select a scenario** section and enable **Incremental Synchronization** without recreating the entire setup.

Q: What permissions does the AD administrator account need?
A: The account must have read access to user and group objects in the AD domain. It does not require write permissions unless enabling features like automatic password update.