---
name: cas-network_security
description: |
  This troubleshooting guide helps users diagnose and resolve common issues related to Certificate Management Service in the context of Network Security. It covers browser-specific errors (especially Chrome), SSL/TLS configuration problems on IIS servers, HTTPS binding misconfigurations, certificate transparency errors, and compatibility issues after certificate deployment. Solutions include cipher suite optimization, registry adjustments, site binding verification, and browser version guidance.
  Trigger: 问题,troubleshoot,error,错误,排查,FAQ,诊断,故障,报错,失败,Chrome error,IIS SSL issue,certificate transparency,TLS cipher suite,404 error,HTTPS binding,SSL configuration,browser compatibility,NET::ERR_CERTIFICATE_TRANSPARENCY_REQUIRED,SSL certificate installation,Chrome access failure,IIS cipher suite,HTTPS 404,server restart required
---

# Certificate Management Service 网络安全 (Network Security) Troubleshooting Guide

## 问题索引 (Problem Index)

| 问题 | 症状 | 严重程度 | 解决方案概要 |
|------|------|---------|------------|
| Certificate Transparency Error in Chrome | `NET::ERR_CERTIFICATE_TRANSPARENCY_REQUIRED` in Chrome or QQ Browser 9.5.1 | Medium | Upgrade Chrome to a version other than 53 or avoid affected QQ Browser |
| IIS Inaccessible from Chrome After SSL Install | Chrome fails to load IIS site after SSL certificate installation; other browsers work | High | Apply optimal TLS cipher suite using ITrusIIS tool or registry file, then restart server |
| HTTPS Binding Mismatch Causes 404 | Accessing HTTPS URL returns 404 error after certificate deployment in IIS | High | Verify that HTTPS (port 443) binding matches HTTP (port 80) site configuration |

## 问题详解 (Problem Details)

### Problem 1: Certificate Transparency Error in Chrome Browser

**症状 (Symptoms)**
- Error message: `NET::ERR_CERTIFICATE_TRANSPARENCY_REQUIRED`
- Behavior: HTTPS website fails to load in Chrome or QQ Browser
- Context: Occurs specifically with Chrome version 53 or QQ Browser version 9.5.1 (which uses Chrome 53 kernel)

**原因 (Root Cause)**
- A known bug in Chrome version 53 enforces certificate transparency requirements more strictly than intended, causing valid certificates to be rejected.
- QQ Browser 9.5.1 inherits this issue due to its use of the Chrome 53 rendering engine.

**解决方案 (Solution)**
1. Upgrade Google Chrome to any version **other than 53** (e.g., 52, 54, or later).
2. If using QQ Browser, avoid version 9.5.1 or update to a newer version that uses a different Chromium kernel.

> Note: No server-side fix is available—this is purely a client/browser issue.

**验证 (Verification)**
- After upgrading the browser, reload the HTTPS website.
- Expected behavior: Page loads successfully without certificate errors.

### Problem 2: IIS Service Inaccessible from Chrome After SSL Certificate Installation

**症状 (Symptoms)**
- Error message: "Google Chrome cannot access IIS service after SSL certificate installation"
- Behavior: Website loads in Firefox, Edge, or Safari but fails in Chrome
- Context: Occurs after installing an SSL certificate on an IIS server (including IIS 8, IIS 10)

**原因 (Root Cause)**
- The IIS server does not have a compatible TLS 1.2 cipher suite enabled by default.
- Chrome enforces stricter security standards and requires modern cipher suites that may be disabled on older Windows/IIS configurations.

**解决方案 (Solution)**
Choose **one** of the following methods:

**Option A: Use the ITrusIIS Cipher Suite Optimization Tool**
1. Download the `ITrusIIS.rar` file from the official support resource.
2. Decompress the archive.
3. Run the included application as Administrator.
4. Select **"Best configuration"**.
5. Click **"Apply"**.
6. Restart the Windows server.

**Option B: Apply Registry Configuration via IIS8 File**
1. Download the `IIS8.rar` file.
2. Decompress the archive.
3. Run the included executable (which modifies the Windows registry to enable secure cipher suites).
4. Restart the Windows server.

> Both methods configure the system to support TLS 1.2 with Chrome-compatible cipher suites.

**验证 (Verification)**
- After server restart, open Chrome and navigate to the HTTPS URL.
- Expected behavior: Site loads without connection errors.
- Optional: Use an online SSL testing tool (e.g., SSL Labs) to confirm TLS 1.2 and strong cipher support.

### Problem 3: HTTPS Binding Misconfiguration Causes 404 Error in IIS

**症状 (Symptoms)**
- Error message: `404报错` (404 error)
- Behavior: Accessing `https://example.com` returns "404 Not Found", even though `http://example.com` works
- Context: Occurs after deploying an SSL certificate and configuring HTTPS binding in IIS

**原因 (Root Cause)**
- The HTTPS binding (port 443) is configured for a different site or hostname than the working HTTP binding (port 80).
- Common mistakes include:
  - Incorrect host header (e.g., binding HTTPS to `www.example.com` but HTTP to `example.com`)
  - Different IP address assignments between HTTP and HTTPS bindings
  - Missing or mismatched site identifiers in IIS

**解决方案 (Solution)**
1. Open **Internet Information Services (IIS) Manager**.
2. In the left pane, select the target **site**.
3. Click **Bindings...** in the right-hand Actions panel.
4. Verify that:
   - An HTTPS binding exists on **port 443**
   - The **IP address** matches the HTTP (port 80) binding (usually "All Unassigned" or a specific IP)
   - The **Host name** exactly matches the domain used in the HTTP binding (e.g., both should be `example.com` or both `www.example.com`)
5. If discrepancies exist, edit the HTTPS binding to match the HTTP configuration.
6. Ensure the correct SSL certificate is selected in the HTTPS binding.

**验证 (Verification)**
- Access `https://<your-domain>` in a browser.
- Expected behavior: Same content as HTTP version, no 404 error.
- Use `curl -I https://<your-domain>` in terminal to check for HTTP 200 response.

## 常见问题 (FAQ)

**Q: Why does my website work in Firefox but not in Chrome after installing an SSL certificate on IIS?**  
A: Chrome requires modern TLS cipher suites (like those in TLS 1.2) that may be disabled by default on Windows Server. Use the ITrusIIS optimization tool or apply the IIS8 registry fix to enable compatible cipher suites, then restart the server.

**Q: What causes the NET::ERR_CERTIFICATE_TRANSPARENCY_REQUIRED error in Chrome?**  
A: This error is triggered by a bug in Chrome version 53 (and QQ Browser 9.5.1, which uses the same engine). It incorrectly enforces certificate transparency for certificates that don’t require it. The solution is to upgrade to a different Chrome version.

**Q: How can I verify that my IIS server supports TLS 1.2 with secure cipher suites?**  
A: After applying the cipher suite fix and restarting the server, use an external tool like SSL Labs’ SSL Test (https://www.ssllabs.com/ssltest/) to analyze your server’s configuration. Look for TLS 1.2 support and absence of weak/insecure ciphers.

**Q: Why do I get a 404 error only on HTTPS URLs in IIS after certificate installation?**  
A: This typically means the HTTPS binding (port 443) is not configured for the same site, IP address, or hostname as your working HTTP binding (port 80). Check IIS site bindings and ensure they are consistent between HTTP and HTTPS.

**Q: Is a server restart required after applying cipher suite changes in IIS?**  
A: Yes. Changes to TLS cipher suites via registry or optimization tools require a full Windows server restart to take effect, as these settings are loaded at the OS level during boot.