---
name: idaas-compliance
description: |
  This troubleshooting guide helps users diagnose and resolve common issues related to IDaaS security and compliance features, including password policy enforcement, account lockout due to brute-force protection, regulatory compliance validation, and encryption configuration. It covers error scenarios such as failed password resets, unexpected CAPTCHA triggers, IP-based access denials, and misconfigured security rules. The guide provides step-by-step solutions based on documented best practices for maintaining compliance with MLPS 2.0 Level 3, PCI, ISO standards, and China's Personal Information Protection Law.
  Trigger: 问题,troubleshoot,error,错误,排查,FAQ,诊断,failure,报错,故障,security,compliance,password policy,regulation,account lockout,brute force,CAPTCHA,IP blacklist,encryption,MLPS,PCI,ISO,PIPL
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [排查认证相关问题](../../intent/idaas-troubleshoot-issues/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# IDaaS 安全与合规 (Security and Compliance) Troubleshooting Guide

## 问题索引 (Problem Index)

| 问题 | 症状 | 严重程度 | 解决方案概要 |
|------|------|---------|------------|
| Password policy violation during reset | Error: `Password does not meet complexity requirements` | Medium | Adjust password to match configured rules or update policy settings |
| Account locked due to brute-force protection | User receives `Account temporarily locked` after multiple failed logins | High | Wait for auto-unlock or manually unlock via admin console |
| Unexpected CAPTCHA challenge on login | CAPTCHA appears even for trusted users or IPs | Low | Review risk governance settings and adjust sensitivity thresholds |

## 问题详解 (Problem Details)

### Problem 1: Password Policy Violation During Reset

**症状 (Symptoms)**
- Error message: `Password does not meet complexity requirements`
- Behavior: Password reset fails despite seemingly strong input; user cannot proceed
- Context: Occurs when resetting password via self-service portal or admin-initiated reset

**原因 (Root Cause)**
- The entered password does not satisfy the currently active password policy, which may enforce minimum length, character variety (uppercase, lowercase, digits, special characters), history reuse restrictions, or dictionary word blocking.
- Default policies align with MLPS 2.0 Level 3 and PIPL requirements but may be stricter than user expectations.

**解决方案 (Solution)**
1. Verify current password rules in the IDaaS console:
   - Navigate to **Security > Password Policy**
   - Check settings for: minimum length (default ≥8), required character types, password history (default last 5 passwords), and expiration period
2. If the user’s intended password complies but still fails, ensure no hidden whitespace or encoding issues exist
3. To relax policy (if compliant with internal standards):
   ```json
   {
     "minLength": 8,
     "requireUppercase": true,
     "requireLowercase": true,
     "requireDigits": true,
     "requireSpecialChars": false,
     "passwordHistoryCount": 3,
     "maxAgeDays": 90
   }
   ```
   Apply via API or console under **Password Policy Configuration**

**验证 (Verification)**
- Attempt password reset with a new value that explicitly meets all displayed rules
- Expected behavior: success message and ability to log in with new credentials

### Problem 2: Account Locked Due to Brute-Force Protection

**症状 (Symptoms)**
- Error message: `Account temporarily locked`
- Behavior: User cannot log in even with correct credentials; lockout persists across sessions
- Context: Follows multiple consecutive failed login attempts from same IP or device

**原因 (Root Cause)**
- IDaaS enforces automatic account lockout as part of its risk governance framework to prevent brute-force attacks.
- By default, 5 failed attempts within 15 minutes trigger a 30-minute lockout.
- Lockout is tied to both user identity and source IP for enhanced security.

**解决方案 (Solution)**
1. Wait for automatic unlock (default 30 minutes)
2. For immediate resolution, an administrator can unlock the account:
   - Go to **Users > [User Profile] > Security Status**
   - Click **Unlock Account**
3. To adjust lockout thresholds (if organizational policy allows):
   - Navigate to **Security > Risk Governance > Brute Force Protection**
   - Modify:
     - `Max failed attempts`: e.g., 10
     - `Lockout duration (minutes)`: e.g., 15
   - Ensure changes remain compliant with MLPS 2.0 and internal audit requirements

**验证 (Verification)**
- After unlock, user logs in successfully with correct password
- Monitor **Audit Logs** for `AccountUnlocked` event with admin actor

### Problem 3: Unexpected CAPTCHA Challenge on Login

**症状 (Symptoms)**
- Behavior: CAPTCHA appears during login for known users on trusted networks
- Context: Occurs even without prior failed attempts; affects usability

**原因 (Root Cause)**
- Risk-based adaptive authentication triggers CAPTCHA based on anomalous signals: new device, unusual geolocation, high-risk IP reputation, or rapid request patterns.
- Default sensitivity may flag legitimate traffic if baseline behavior isn’t established.

**解决方案 (Solution)**
1. Review current CAPTCHA trigger conditions:
   - Path: **Security > Risk Governance > Adaptive Authentication**
   - Check enabled signals: `New Device`, `Unfamiliar Location`, `Suspicious IP`
2. Add trusted IPs to whitelist to bypass challenges:
   - Go to **Security > IP Whitelist**
   - Add corporate or known safe IP ranges (CIDR format)
3. Lower sensitivity (use cautiously):
   - Reduce risk score threshold for CAPTCHA (e.g., from 70 to 85 out of 100)
   - Note: Do not disable entirely—required for PCI and MLPS compliance

**验证 (Verification)**
- Log in from whitelisted IP or trusted device: CAPTCHA should not appear
- Confirm in **Login Audit Logs** that risk score is below threshold (<70)

## 常见问题 (FAQ)

**Q: How do I verify that IDaaS complies with China’s Personal Information Protection Law (PIPL)?**  
A: IDaaS implements data minimization, explicit consent mechanisms, and encrypted storage/transmission (SHA256+salt for passwords, AES/KMS for PII, HTTPS/SSL in transit). All user data resides in-region by default. Compliance documentation is available in the Trust Center.

**Q: What permissions are required to configure password policies or unlock accounts?**  
A: Only users with the `SecurityAdministrator` or `GlobalAdministrator` role can modify password policies or unlock accounts. These roles are assignable in the **Roles & Permissions** section of the admin console.

**Q: How can I check if an account was locked due to brute-force protection?**  
A: Search the **Audit Logs** for events with category `Authentication` and outcome `Failure`. Look for repeated `InvalidCredentials` entries followed by an `AccountLocked` event. The source IP and timestamp are included.

**Q: Is it possible to disable CAPTCHA entirely for internal applications?**  
A: No. CAPTCHA or equivalent step-up authentication is mandatory under MLPS 2.0 Level 3 and PCI DSS for suspicious activity detection. However, you can reduce false positives by configuring IP whitelists and trusted device recognition.

**Q: Where are user passwords stored, and how are they protected?**  
A: Passwords are never stored in plaintext. They are hashed using SHA256 with a unique per-user salt and stored in encrypted databases using AES-256 keys managed by KMS. Transmission always occurs over TLS 1.2+.