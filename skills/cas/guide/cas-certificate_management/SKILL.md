---
name: cas-certificate_management
description: |
  This guide covers step-by-step console operations for Alibaba Cloud Certificate Management Service (证书管理), including applying for SSL/TLS certificates, creating CSRs, deploying certificates to ECS or Simple Application Server, installing root/SSL certificates on various platforms, managing private certificates, revoking CAs, authorizing service access, enabling one-click HTTPS, and viewing certificate overview. It is intended for users performing GUI-based workflows in the web console.
  Trigger: 控制台, console, 操作, 界面, 管理台, dashboard, 页面, certificate console, SSL certificate console, apply certificate in console, deploy certificate in console, install certificate, certificate workflow, certificate lifecycle management, manage private certificates, revoke CA, authorize access, domain monitoring, one-click deployment
---

# Certificate Management Service 证书管理 (Certificate Management) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前置条件 | 说明 |
|------|-----------|---------|------|
| 申请证书 (Apply for Certificate) | Console > Certificate Management Service > Certificates > Apply for Certificate | Valid domain name; identity verification completed; certificate purchased (for some types) | Submit application for DV/OV/EV SSL/TLS certificates with domain validation |
| 创建CSR (Create CSR) | Console > Certificate Management Service > CSR Management > Create CSR | Verified domain name; organization details ready | Generate Certificate Signing Request (CSR) with optional private key |
| 部署证书 (Deploy Certificate) | Console > Certificate Management Service > Certificates > Deploy Certificate | Issued certificate; target ECS/Simple Application Server running in same region | One-click deploy certificate to Alibaba Cloud compute resources |
| 安装根证书 (Install Root Certificate) | Console > Certificate Management Service > Certificates > Install Root Certificate | Root or intermediate certificate file downloaded | Install trust anchor in browsers (Chrome, Firefox, Edge, IE) or OS (Windows, macOS, Linux) |
| 管理私有证书 (Manage Private Certificates) | Console > Certificate Management Service > Private Certificates | Private CA or compliance CA purchased and enabled | Full lifecycle management of internal PKI: assign, request, download, install, revoke |
| 吊销CA (Revoke CA) | Console > Certificate Management Service > Private CA / Compliance CA | CA is enabled and has issued no certificates | Revoke root or intermediate private/compliance CA before expiration |
| 授权访问 (Authorize Access) | Console > Certificate Management Service > [Actions requiring authorization] | Alibaba Cloud account with permissions | Grant Certificate Management Service access to other cloud resources via RAM role |
| 查看证书概览 (View Certificate Overview) | Console > Certificate Management Service > Overview | None | View dashboard with reminders, expiring certificates, and quick actions |

## 操作步骤

### 申请证书 (Apply for Certificate)

**Navigation**: Console > Certificate Management Service > Certificates > Apply for Certificate

**Prerequisites**:
- A valid domain name to bind to the certificate
- Contact information for the applicant
- Company information and business license (for OV/EV certificates)
- CSR file for certificate signing request
- For CFCA EV certificates: legal documents such as notarized letters, lawyer credentials, and identity proofs

**Steps**:

1. Click **Apply for Certificate** (button) — main content area

2. Select the certificate type from **Certificate Type** (dropdown) — top-right corner  
   - Options include Domain Validated (DV), Organization Validated (OV), Extended Validation (EV)

3. Enter the domain name in **Domain Name** (text_input) — main form field  
   - Notes: Wildcard domains must use `*.example.com` format. IP addresses only allowed for specific GlobalSign OV certificates.

4. Choose domain ownership verification method from **Domain Verification Method** (dropdown) — form section

5. Fill in **Contact Information** (text_input) — form section

6. Provide **Company Information** (text_input) — form section  
   - Notes: Required only for OV and EV certificates.

7. Upload the CSR file using **CSR File** (file_upload) — form section

8. For CFCA EV certificates, select document type from **Document Type** (dropdown) and upload scanned file via **Upload Scanned Document** (file_upload)  
   - Notes: Supported formats: PNG or JPEG, under 500 KB.

9. Click **Submit** (button) — bottom of the panel  
   - Notes: For DV certificates, DNS validation enables faster issuance. For OV/EV, respond promptly to phone/email verification.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Certificate Type | dropdown | Yes | Domain Validated (DV), Organization Validated (OV), Extended Validation (EV) | Specifies validation level |
| Domain Name | text_input | Yes | — | Domain to secure (e.g., example.com or *.aliyundoc.com) |
| Domain Verification Method | dropdown | Yes | — | Method to prove domain ownership (DNS/HTTP/Email) |
| Contact Information | text_input | Yes | — | Email and phone for CA communications |
| Company Name | text_input | No | — | Legal entity name (required for OV/EV) |
| Business License Number | text_input | No | — | Business registration ID (required for OV/EV) |
| CSR File | file_upload | Yes | — | Certificate Signing Request file in PEM format |
| Document Type | dropdown | Yes (CFCA EV only) | Application Form, Lawyer Certificate, Letter of Authorization, Applicant ID Proof | Legal document type for EV verification |
| Upload Scanned Document | file_upload | Yes (CFCA EV only) | — | Scanned proof (PNG/JPEG, <500 KB) |

### 创建CSR (Create CSR)

**Navigation**: Console > Certificate Management Service > CSR Management > Create CSR

**Prerequisites**:
- Verified domain name in your account
- Organization legal name, city, and country
- Ability to generate or provide a private key

**Steps**:

1. Click **创建 CSR** (button) — top-right corner of CSR Management page

2. Select domain from **域名选择** (dropdown) — main content area  
   - Notes: Only domains verified under your account appear.

3. Enter organization details in **组织信息** (text_input) — main content area  
   - Include legal name, department (optional), city, and country.

4. Choose private key generation method via **私钥生成方式** (radio) — bottom section  
   - Options: 自动生成 (auto-generate) or 上传现有私钥 (upload existing)

5. If uploading, ensure file is in PEM format.

6. Click **提交** (button) — bottom of form  
   - Notes: After submission, CSR becomes available for download or use in certificate applications.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| 域名 | text_input | Yes | — | Domain name for the certificate request |
| 组织名称 | text_input | Yes | — | Legal organization name |
| 部门 | text_input | No | — | Department or division |
| 城市 | text_input | Yes | — | City of organization |
| 国家 | dropdown | Yes | 中国, 美国, 德国, 日本, 英国 | Country of legal registration |
| 私钥生成方式 | radio | Yes | 自动生成, 上传现有私钥 | How the private key is created |

### 部署证书 (Deploy Certificate)

**Navigation**: Console > Certificate Management Service > Certificates > Deploy Certificate

**Prerequisites**:
- Certificate status is "Issued"
- Target Simple Application Server or ECS instance is running
- Instance is in the same region as the certificate
- User has deployment permissions

**Steps**:

1. Navigate to **Certificate Management Service** (link) — left navigation panel

2. Go to **Certificates** (menu) — top navigation bar

3. Find your issued certificate and click **Deploy** (button) — right side of certificate row

4. In the deployment dialog, select **Server Type** (dropdown) — choose between Simple Application Server or ECS Instance

5. Choose the specific **Instance** (dropdown) — only instances in the same region are listed

6. Click **Confirm** (button) — bottom of dialog  
   - Notes: Deployment may take a few minutes. Do not close the window during this process.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Server Type | dropdown | Yes | Simple Application Server, ECS Instance | Target server platform |
| Instance | dropdown | Yes | — | Specific compute instance to deploy to |

### 安装根证书 (Install Root Certificate)

**Navigation**: Console > Certificate Management Service > Certificates > Install Root Certificate

**Prerequisites**:
- Root or intermediate certificate file downloaded from console

**Steps**:

1. Open browser or OS certificate manager (procedure varies by platform)

2. For **Chrome on Windows**:
   - Go to Settings > Privacy and security > Manage Certificates Imported From Windows
   - Switch to **Trusted Root Certification Authorities** (tab)
   - Click **Import** (button) and follow prompts to select certificate file

3. For **macOS**:
   - Open **Launchpad** (button) — top-left screen
   - Search and open **Keychain Access** (link)
   - Click **Certificates** (tab)
   - Drag certificate file into main area
   - Right-click certificate > **Get Info** (context_menu_item)
   - Expand Trust section and select **Always Trust** (checkbox)

4. For **Windows (MMC)**:
   - Press Win+R, type `mmc`, click OK
   - File > Add/Remove Snap-in > select **Certificates** (checkbox) > Add
   - Choose **Computer Account** (radio) > **Local computer** (radio) > Finish
   - Right-click **Certificates (Local Computer)** (folder) > All Tasks > Import
   - Follow wizard to import into **Trusted Root Certification Authorities** or **Intermediate Certification Authorities**

5. Restart browser or system if required.

**Notes**: This operation is client-side and does not involve console UI elements beyond initial download. The console provides the certificate file; installation occurs locally.

### 管理私有证书 (Manage Private Certificates)

**Navigation**: Console > Certificate Management Service > Private Certificates

**Prerequisites**:
- Private CA or compliance CA purchased and in "Enabled" state
- Remaining certificate quota available on root CA

**Steps**:

1. Navigate to **Certificate Management Service** (link) — top navigation panel

2. Click **Private CA** (tab) — main content area

3. Locate target root CA and click **Assign private certificates** (button) — operating column

4. In the panel, select subordinate CA and set certificate count, then click **Apply** (button)

5. Go to **Intermediate CA** tab and click **Request private certificates** (button)

6. Configure certificate details in **Request private certificates** (panel):
   - Set **Common Name**, **Validity Period**, **Subject Alternative Name (SAN)**
   - Choose **Key Container**: Alibaba Cloud manages keys or USBKey (Windows only for USBKey)

7. Click **Submit** (button) — bottom of panel

8. After issuance, go to certificate list and click **Download** (button) or **Install certificate** (button)  
   - Notes: SM2 + USBKey certificates cannot be downloaded directly; use "Install Certificate" which checks USBKey presence.

9. To revoke, click **Revoke** (button) in operating column  
   - Notes: Irreversible action. Certificate cannot be recovered.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Certificate type | dropdown | Yes | Server certificate, Client certificate | Usage purpose |
| Common Name | text_input | Yes | — | Subject common name (e.g., server.internal) |
| Validity Period | number_input | Yes | — | Duration in days/months (depends on PCA purchase) |
| Subject Alternative Name (SAN) | text_input | No | — | Additional names (up to 10: DNS, IP, email, URI) |
| Key Container | radio | Yes | Alibaba Cloud manages keys, USBKey | Private key storage location |
| Account ID | text_input | No | — | Required only for console login certificates |

### 吊销CA (Revoke CA)

**Navigation**: Console > Certificate Management Service > Private CA / Compliance CA

**Prerequisites**:
- CA is in "Enabled" state
- CA has not issued any certificates

**Steps**:

1. Click **Private CA** (tab) or **Compliance CA** (tab) — top navigation panel

2. Find the CA with status "Enabled"

3. Click **Revoke** (button) — Actions column  
   - Notes: Must revoke intermediate CA before its root CA.

4. In confirmation dialog, click **Revoke** (button)  
   - Notes: Status changes to "Revoked". You may delete it afterward.

### 授权访问 (Authorize Access)

**Navigation**: Console > Certificate Management Service > [Actions requiring authorization]

**Prerequisites**:
- Alibaba Cloud account with appropriate permissions

**Steps**:

1. When performing an action requiring cross-service access (e.g., deploy to ECS), an authorization dialog appears.

2. Click **Confirm** (button) — Authorization dialog box

3. On the authorization page, click **Authorize** (button)  
   - Notes: This creates the `AliyunCASDefaultRole` RAM role trusted by Certificate Management Service.

### 查看证书概览 (View Certificate Overview)

**Navigation**: Console > Certificate Management Service > Overview

**Prerequisites**:
- None

**Steps**:

1. Log on to **Certificate Management Service console** (link) — via https://yundunnext.console.aliyun.com/?p=cas

2. The **Overview** (tab) loads by default

3. Handle reminders:
   - Click **Buy Now** (button) if no certificates exist
   - Click **Process Now** (button) for pending applications or expiring certificates

4. Deploy certificates: click **Deploy Now** (button) in "Deployable cloud products" section

5. Purchase add-ons: click **Buy Now** (button) for Domain Name Monitoring or **Process Now** (button) for expiring Website Proxy

## 常见问题

Q: Where do I find the option to apply for an OV or EV certificate in the console?
A: Navigate to Console > Certificate Management Service > Certificates > Apply for Certificate. During the application flow, select "Organization Validated (OV)" or "Extended Validation (EV)" from the Certificate Type dropdown. Ensure you have company documentation ready.

Q: Can I modify the domain name after submitting a certificate application?
A: No. Once submitted to the CA, the domain name cannot be changed. You must cancel the application (if still pending) and create a new one with the correct domain.

Q: What happens if I leave the SAN field empty when requesting a private certificate?
A: The certificate will only be valid for the Common Name specified. If you need to secure multiple hostnames or IPs, you must enter them in the Subject Alternative Name (SAN) field, separated by commas (up to 10 entries).

Q: Do I need special permissions to deploy a certificate to an ECS instance?
A: Yes. Your RAM user must have permissions to both manage certificates (`cas:DeployCertificate`) and manage ECS instances (`ecs:DescribeInstances`, `ecs:ModifyInstanceAttribute`). The one-click deployment feature also requires the AliyunCASDefaultRole to be authorized.

Q: Why can't I see the "Deploy" button next to my certificate?
A: The "Deploy" button only appears when: (1) the certificate status is "Issued", (2) you have compatible cloud resources (ECS/Simple Application Server) in the same region, and (3) the necessary RAM role authorization has been granted. Check these conditions in order.