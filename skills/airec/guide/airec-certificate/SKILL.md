---
name: airec-certificate
description: |
  This guide covers console-based operations for managing HTTPS certificates in AIRec, including creating certificates, deploying them to services, integrating with customer-owned CA systems, and exporting certificate-service mapping files. It provides step-by-step instructions for navigating the AIRec and Apsara Stack Deployment Planner consoles, configuring certificate parameters, and preparing deployment artifacts.  
  Trigger: certificate, SSL, TLS, HTTPS certificate, certificate management, certificate deployment, certificate issuance, certificate mapping, console, 控制台, 操作, 管理台, 界面, 页面, API security, CA, CSR, PKI, private CA, self-signed, trust chain, web security, secure communication, identity verification, encryption, service binding, browser trust, dashboard
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [管理AIRec的HTTPS证书](../../intent/airec-manage-certificates/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# AIRec 证书管理 (Certificate Management) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 创建HTTPS证书 (Create HTTPS Certificate) | Console > AIRec > Network Security > HTTPS Certificates > Create Certificate | Valid domain name, AIRec console access, admin privileges | Generate new HTTPS certificates for securing web services |
| 部署HTTPS证书 (Deploy HTTPS Certificate) | Local computer (using certificate_info.xlsx) | Certificate generated and verified, mapping file exported | Configure certificate names in the mapping file for deployment |
| 使用自有CA系统签发证书 (Issue Certificate Using Customer-Owned CA) | Command-line (cert-tool) — no console steps | Apsara Stack Deployment Planner planning completed | Use customer’s private CA to issue and validate certificates |
| 导出证书与服务映射文件 (Export Certificate-Service Mapping File) | Console > Apsara Stack Deployment Planner > Manage Cloud > Display Version List > Server Software List > HTTPS Certificate Requirement Table | Planning in Apsara Stack Deployment Planner completed | Export the certificate_info.xlsx file that maps certificates to services |

## 操作步骤

### 创建HTTPS证书 (Create HTTPS Certificate)

**Navigation**: Console > AIRec > Network Security > HTTPS Certificates > Create Certificate

**Prerequisites**:
- A valid domain name registered and verified
- Access rights to the AIRec console
- Administrative privileges for certificate management

**Steps**:

1. Click on the **Create Certificate** button in the top-right corner of the HTTPS Certificates page  
   - Element: **Create Certificate** (button) — top-right corner  
   - Notes: Ensure you are in the correct project context before proceeding.

2. Select the certificate type from the dropdown menu  
   - Element: **Certificate Type** (dropdown) — main content area  
   - Notes: Options include 'Single Domain', 'Wildcard', and 'Multi-Domain'. Choose based on your domain requirements.

3. Enter the domain name in the provided text field  
   - Element: **Domain Name** (text_input) — main content area  
   - Notes: For wildcard certificates, use the format *.example.com.

4. Upload a private key file if using a custom certificate  
   - Element: **Upload Private Key** (button) — advanced settings section  
   - Notes: Only required when importing an existing certificate. The file must be in PEM format.

5. Review the configuration and click **Confirm** to submit the request  
   - Element: **Confirm** (button) — bottom of the form  
   - Notes: The system will validate the input and initiate certificate issuance.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Certificate Type | dropdown | Yes | Single Domain, Wildcard, Multi-Domain | Defines the scope of domains covered by the certificate. |
| Domain Name | text_input | Yes | — | The domain or wildcard domain for which the certificate is issued. |
| Private Key File | file_upload | No | — | Optional: Upload a previously generated private key for custom certificate import. |

### 部署HTTPS证书 (Deploy HTTPS Certificate)

**Navigation**: Local computer (using certificate_info.xlsx file)

**Prerequisites**:
- The HTTPS certificate has been generated and the verification is successful.
- You have exported a file that provides the mapping between certificates and services.
- If the certificate sources for the internal domain name and the external domain name are different, you must confirm which products, services, and server roles are for internal use and which ones are for external use based on the certificate_info.xlsx file.

**Steps**:

1. Open the **certificate_info.xlsx** file on your local computer  
   - Element: **certificate_info.xlsx** (link) — local computer  
   - Notes: This file was exported from Apsara Stack Deployment Planner.

2. Enter **Certificate Name Provided By Customer** (with no suffix) based on the customer-provided certificate and the actual project condition  
   - Element: **Certificate Name Provided By Customer** (text_input) — in the certificate_info.xlsx file  
   - Notes: For Scenario 1: both domain names use the same certificate source. For Scenario 2: internal domain uses self-signed, external uses purchased or HSM-issued.

3. Click **Save** after the preceding configurations  
   - Element: **Save** (button) — in the certificate_info.xlsx file  
   - Notes: The file does not need to be converted to .csv format.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Certificate Name Provided By Customer | text_input | Yes | — | Enter the certificate name provided by the customer without the file extension (e.g., CN___example_20180604141146). |
| Root Certificate Name | text_input | No | — | Required only if using different certificate sources for internal and external domains. Otherwise, leave as '-'. |

### 导出证书与服务映射文件 (Export Certificate-Service Mapping File)

**Navigation**: Console > Apsara Stack Deployment Planner > Manage Cloud > Display Version List > Server Software List > HTTPS Certificate Requirement Table

**Prerequisites**:
- The planning in Apsara Stack Deployment Planner has been completed

**Steps**:

1. Log on to Apsara Stack Deployment Planner  
   - Element: **Log on to Apsara Stack Deployment Planner** (link) — top of the page  
   - Notes: Use your enterprise account credentials.

2. Find the target cloud instance and click **Manage Cloud**  
   - Element: **Manage Cloud** (button) — in the cloud instance management panel  
   - Notes: Ensure you select the correct cloud environment.

3. Find the target project from the project list and click **Display Version List**  
   - Element: **Display Version List** (button) — in the project list section  
   - Notes: This shows all baseline versions for the project.

4. On the Server Software List page, click **HTTPS Certificate Requirement Table**  
   - Element: **HTTPS Certificate Requirement Table** (button) — on the Server Software List page  
   - Notes: This opens the certificate mapping table.

5. Save the Excel file as **certificate_info.xlsx**  
   - Element: **Save the Excel file** (text_input) — file download dialog  
   - Notes: The file does not need to be converted to .csv format.

### 使用自有CA系统签发证书 (Issue Certificate Using Customer-Owned CA)

> **Note**: This operation does not involve GUI/console steps. It is performed via command-line using the `cert-tool` and `check_cert.sh` script. No Playwright automation is applicable. Refer to the documentation for CLI usage.

**Prerequisites**:
- The deployment planning in Apsara Stack Deployment Planner is completed and the final-state file of Apsara Stack Deployment Planner is obtained.

**Key Concepts**:
- Uses **san_domains file** to specify domain names
- Requires **public key** and **private key** verification
- Validates certificate integrity using the **check_cert.sh script**
- Supports extensive domain name configurations

## 常见问题

Q: Where can I find the option to create a new HTTPS certificate in the AIRec console?
A: Navigate to Console > AIRec > Network Security > HTTPS Certificates, then click the **Create Certificate** button in the top-right corner of the page.

Q: What should I enter in the "Certificate Name Provided By Customer" field during deployment?
A: Enter the exact certificate name provided by the customer, without any file extension (e.g., CN___example_20180604141146). Do not include .pem, .crt, or other suffixes.

Q: Can I modify the certificate mapping after exporting certificate_info.xlsx?
A: Yes, you can edit the **certificate_info.xlsx** file locally before using it in the deployment process. However, ensure the format and column structure remain unchanged to avoid errors.

Q: Do I need to convert certificate_info.xlsx to CSV format for deployment?
A: No. The deployment process requires the file to remain in **.xlsx** format. Do not convert it to CSV.

Q: Is there a console interface for issuing certificates using my own CA system?
A: No. Certificate issuance using a customer-owned CA is performed via command-line tools (e.g., `check_cert.sh` in the `cert-tool` directory), not through the web console.