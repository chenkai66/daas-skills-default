---
name: cas-certificate_management-troubleshooting
description: |
  This troubleshooting guide covers common errors and issues in Certificate Management Service, including activation failures during SSL certificate purchase, domain validation errors, certificate renewal problems, CSR upload issues, private key password protection conflicts, outdated certificates on frontend devices, and domain monitoring status alerts. It provides actionable solutions for error messages like "Activation failed", "validation failure occurred due to the absence of the base domain name", "Domain status is At Risk", and browser security warnings after renewal. The guide also addresses prerequisites such as identity verification, RAM permissions, DNS configuration, and correct certificate deployment.
  Trigger: 问题,troubleshoot,错误,error,FAQ,排查,诊断,故障,报错,失败,certificate error,SSL error,activation failed,domain validation failed,certificate expired,certificate not working,CSR upload error,private key password,certificate renewal issue,wrong certificate type,security warning
---

# Certificate Management Service 证书管理 (Certificate Management) Troubleshooting Guide

## 问题索引 (Problem Index)

| 问题 | 症状 | 严重程度 | 解决方案概要 |
|------|------|---------|------------|
| Activation Failed During SSL Certificate Purchase | Error message: `Activation failed` | High | Complete identity verification, grant AliyunYundunCertFullAccess permission, or check free certificate quota |
| Domain Authorization Validation Push Fails | Error message: `Domain authorization validation configuration push fails` | Medium | Add required TXT record in Alibaba Cloud DNS and remove conflicting CNAME records |
| Domain Status Shows "At Risk" or "Failed" After Monitoring Enabled | Error message: `Domain status is At Risk` or `The status of a domain name changes to Failed after you enable domain name monitoring` | High | Verify public network accessibility, HTTPS port, DNS resolution, and certificate chain integrity |
| CSR Upload Fails Due to Missing Base Domain | Error message: `validation failure occurred due to the absence of the base domain name` | Medium | Recreate CSR with correct Common Name or use system-generated CSR |
| Website Shows Old or Expired Certificate After Renewal | Behavior: website displays security warning or old certificate | High | Deploy new certificate to web server or update frontend devices (SLB/CDN/WAF) |
| Private Key Password Protection Causes Service Failure | Error message: `decryption to fail` or `HTTPS service unavailable` | Medium | Remove password from private key using OpenSSL command |

## 问题详解 (Problem Details)

### Problem 1: Activation Failed During SSL Certificate Purchase

**症状 (Symptoms)**
- Error message: `Activation failed`
- Behavior: SSL certificate purchase process stops without completion
- Context: Occurs when purchasing a free or paid SSL certificate via the Certificate Management Service console

**原因 (Root Cause)**
- Alibaba Cloud account lacks completed identity verification
- RAM user lacks the `AliyunYundunCertFullAccess` permission
- User has reached the limit of 20 free certificates in the Yundun console

**解决方案 (Solution)**
1. Complete identity verification for your Alibaba Cloud account in the Account Management console.
2. If using a RAM user, attach the `AliyunYundunCertFullAccess` policy:
   - Navigate to **RAM Console > Users > [Your User] > Add Permissions**
   - Select the policy `AliyunYundunCertFullAccess`
3. Check your free certificate usage:
   - Go to **[Yundun Console](https://yundunnext.console.aliyun.com/?p=cas)**
   - Verify if you have already issued 20 free certificates; if so, purchase a paid certificate

**验证 (Verification)**
- Retry the SSL certificate purchase process
- Expected behavior: Certificate order proceeds to domain validation step without error

### Problem 2: Domain Authorization Validation Push Fails

**症状 (Symptoms)**
- Error message: `Domain authorization validation configuration push fails`
- Behavior: Certificate issuance stalls at domain validation stage
- Context: Domain is hosted on Alibaba Cloud DNS, but validation records cannot be automatically pushed

**原因 (Root Cause)**
- Conflicting CNAME record exists for the domain or subdomain
- Domain is not managed in Alibaba Cloud DNS
- Required TXT record for validation is missing

**解决方案 (Solution)**
1. Confirm the domain is hosted in **Alibaba Cloud DNS**:
   - Go to **[Domain Console](https://netcn.console.aliyun.com/core/domain/tclist)**
   - Select your domain and click **DNS Settings**
2. Temporarily remove any CNAME record that matches the validation domain (e.g., `_dnsauth.example.com`)
3. Add the TXT record provided by the Certificate Management Service:
   - Click **Add Record**
   - Type: `TXT`
   - Host: as specified in the validation instructions (e.g., `_dnsauth`)
   - Value: the validation token string
4. Wait 1–5 minutes for DNS propagation, then return to the Certificate Management Service console to retry validation
5. After certificate issuance, restore the original CNAME record and delete the TXT record

**验证 (Verification)**
- In Certificate Management Service console, certificate status changes to **Issued**
- Use `dig TXT _dnsauth.yourdomain.com` to confirm TXT record is present

### Problem 3: Domain Status Shows "At Risk" or "Failed" After Monitoring Enabled

**症状 (Symptoms)**
- Error message: `Domain status is At Risk` or `The status of a domain name changes to Failed after you enable domain name monitoring`
- Behavior: Domain monitoring dashboard shows warning or failure indicators
- Context: Occurs after enabling domain monitoring for an existing certificate

**原因 (Root Cause)**
- Server is not publicly accessible over the internet
- DNS resolution fails for the domain
- HTTPS service is not running on the specified port (typically 443)
- Certificate chain is incomplete or certificate is expired/near expiration

**解决方案 (Solution)**
1. Verify public network accessibility:
   - Ensure the server hosting the domain accepts inbound traffic on port 443
   - Test with `curl -I https://yourdomain.com`
2. Check DNS resolution:
   - Run `nslookup yourdomain.com` or `dig yourdomain.com A` to confirm correct IP
3. Validate certificate chain integrity:
   ```bash
   openssl s_client -connect yourdomain.com:443 -servername yourdomain.com
   ```
   - Look for "Verify return code: 0 (ok)" and complete chain output
4. If certificate is expired or near expiry:
   - Renew the certificate manually if within 30 days of expiration
   - Or purchase a new certificate if already expired
5. Re-enable domain monitoring after fixes are applied

**验证 (Verification)**
- Domain status in Certificate Management Service changes to **Normal**
- `openssl s_client` command returns full chain and verify code 0

### Problem 4: CSR Upload Fails Due to Missing Base Domain

**症状 (Symptoms)**
- Error message: `validation failure occurred due to the absence of the base domain name`
- Behavior: CSR file upload is rejected during certificate application
- Context: User uploads a custom CSR file during SSL certificate request

**原因 (Root Cause)**
- The Common Name (CN) field in the CSR does not contain a valid base domain (e.g., uses IP address, wildcard without base, or malformed name)

**解决方案 (Solution)**
1. Recreate the CSR with a valid base domain in the Common Name field:
   - Example valid CN: `www.example.com` or `example.com`
   - Avoid: `*.example.com` as sole CN (some CAs require base domain)
2. Alternatively, let the system auto-generate the CSR:
   - During certificate application, select **System Generated CSR**
   - Provide the correct domain name when prompted

**验证 (Verification)**
- CSR upload succeeds without error
- Certificate issuance proceeds to domain validation

### Problem 5: Website Shows Old or Expired Certificate After Renewal

**症状 (Symptoms)**
- Error message: `Website shows security warning` or `certificate status shows as expired`
- Behavior: Browser displays certificate mismatch or expiration warning despite renewal
- Context: Occurs after renewing a certificate or enabling certificate hosting

**原因 (Root Cause)**
- New certificate was issued but not deployed to the web server or frontend devices (SLB, CDN, WAF)
- Old certificate remains active on edge or load balancing services

**解决方案 (Solution)**
1. Confirm the new certificate is in **Issued** status in Certificate Management Service
2. Manually deploy the new certificate:
   - Download the certificate files (.crt and .key)
   - Install on your origin web server following the SSL installation guide
3. Update frontend devices:
   - For **SLB**: Go to SLB Console > Certificates > Replace certificate
   - For **CDN**: Go to CDN Console > Domain Management > HTTPS Settings > Update certificate
   - For **WAF**: Go to WAF Console > Website Configuration > SSL Certificate > Replace
4. If using automatic deployment, ensure the deployment task completed successfully

**验证 (Verification)**
- Visit `https://yourdomain.com` in browser
- Click padlock icon → Certificate → Verify issuer and validity dates match the new certificate

### Problem 6: Private Key Password Protection Causes Service Failure

**症状 (Symptoms)**
- Error message: `decryption to fail` or `HTTPS service unavailable`
- Behavior: Web server fails to start or serve HTTPS traffic after certificate installation
- Context: Private key file is encrypted with a password

**原因 (Root Cause)**
- Alibaba Cloud products require unencrypted private keys; password-protected keys cannot be loaded automatically

**解决方案 (Solution)**
1. Identify if the key is password-protected by inspecting its header:
   - Encrypted key starts with: `-----BEGIN ENCRYPTED PRIVATE KEY-----` or includes `Proc-Type: 4,ENCRYPTED`
2. Remove password using OpenSSL:
   ```bash
   openssl rsa -in encryptedprivate.key -out unencrypted.key
   ```
   - You will be prompted to enter the current password
3. Use the resulting `unencrypted.key` file for certificate deployment

**验证 (Verification)**
- Unencrypted key file starts with: `-----BEGIN RSA PRIVATE KEY-----`
- Web server starts successfully and serves HTTPS content without decryption errors

## 常见问题 (FAQ)

**Q: How do I check if my SSL certificate is properly installed and trusted?**
A: Use the `openssl s_client -connect yourdomain.com:443 -servername yourdomain.com` command. A successful output shows "Verify return code: 0 (ok)" and displays the full certificate chain. You can also use online SSL checkers that validate chain completeness and trust.

**Q: What permissions are required to manage certificates in Certificate Management Service?**
A: The RAM user must have the `AliyunYundunCertFullAccess` policy attached. Additionally, the Alibaba Cloud account must complete identity verification to purchase or activate certificates.

**Q: Why does my domain show 'At Risk' even though the certificate is valid?**
A: The 'At Risk' status may indicate network connectivity issues, incomplete certificate chain, or the certificate nearing expiration (within 30 days). Run the `openssl s_client` command to verify chain integrity and check if the domain is publicly accessible on port 443.

**Q: Can I use a wildcard domain as the only entry in my CSR's Common Name?**
A: Some certificate authorities require a base domain (e.g., `example.com`) in addition to wildcards. If you receive a "missing base domain" error, recreate your CSR with `example.com` as the Common Name and include `*.example.com` in the Subject Alternative Name (SAN) field.

**Q: How do I renew a certificate before it expires?**
A: You can manually renew a certificate up to 30 days before expiration. Go to the Certificate Management Service console, find the certificate, and click **Renew**. After renewal, remember to deploy the new certificate to your web server and any frontend devices (SLB/CDN/WAF).