---
name: alinux-system-security
description: |
  This troubleshooting guide helps users diagnose and resolve common security and compliance issues in Alibaba Cloud Linux, particularly those related to kernel integrity checks, system logging, and file access errors. It covers symptoms such as "integrity: Unable to open file" messages in kernel logs, explains their root causes, and provides actionable solutions or guidance on whether the issue can be safely ignored. The guide also includes verification steps and answers to frequently asked diagnostic questions.
  Trigger: 问题,troubleshoot,错误,error,FAQ,排查,诊断,故障,解决,内核日志,完整性,integrity,Unable to open file,kernel log,security,compliance,system security,configuration error,file not found,Alibaba Cloud Linux,ECS instance,trust system,x509_ima.der,x509_evm.der
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [配置系统安全策略与合规基线](../../intent/alinux-configure-compliance/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# Alibaba Cloud Linux 安全与合规 (Security and Compliance) Troubleshooting Guide

## 问题索引 (Problem Index)

| 问题 | 症状 | 严重程度 | 解决方案概要 |
|------|------|---------|------------|
| 内核完整性检查报错 | `integrity: Unable to open file: /etc/keys/x509_ima.der (-2)` in kernel logs | Low | This is a harmless configuration warning; no action required |
| 内核完整性检查报错（EVM密钥） | `integrity: Unable to open file: /etc/keys/x509_evm.der (-2)` in kernel logs | Low | Safe to ignore; indicates missing optional EVM key file |
| 可信系统配置缺失警告 | Repeated integrity-related warnings during boot or runtime | Low | Verify if IMA/EVM is intentionally enabled; otherwise, suppress or configure keys |

## 问题详解 (Problem Details)

### Problem 1: 内核日志中出现 integrity: Unable to open file: /etc/keys/x509_ima.der (-2)

**症状 (Symptoms)**
- Error message: `integrity: Unable to open file: /etc/keys/x509_ima.der (-2)`
- Behavior: The message appears in kernel logs (`dmesg` or `/var/log/messages`) but system functions normally
- Context: Typically observed on Alibaba Cloud Linux 2 ECS instances after boot or during routine operations

**原因 (Root Cause)**
- The kernel’s Integrity Measurement Architecture (IMA) is enabled by default in Alibaba Cloud Linux 2 for enhanced security
- IMA attempts to load an X.509 certificate from `/etc/keys/x509_ima.der` to verify file integrity
- However, this file is not provided by default unless explicitly configured by the user
- The error code `(-2)` corresponds to `-ENOENT` (No such file or directory), indicating the expected key file is missing
- This is a **configuration-level warning**, not a functional failure

**解决方案 (Solution)**
1. Confirm that your workload does not require strict IMA enforcement (most general-purpose workloads do not)
2. If IMA is not needed, you can safely ignore the message — **no system impact occurs**
3. (Optional) To eliminate the log noise, you may disable IMA at boot by modifying the kernel command line:
   ```bash
   # Edit GRUB configuration
   sudo sed -i 's/ima_appraise=fix //g' /etc/default/grub
   sudo grub2-mkconfig -o /boot/grub2/grub.cfg
   ```
   > Note: Only perform this if you understand the security implications of disabling integrity appraisal.

4. (Advanced) If you require IMA with custom keys, generate and place the `x509_ima.der` file in `/etc/keys/` following IMA documentation

**验证 (Verification)**
- After confirming the system operates normally, check kernel logs again:
  ```bash
  dmesg | grep integrity
  ```
- The absence of new errors is not required — the key point is that **no functional degradation occurs**
- System services, file access, and application behavior should remain unaffected

### Problem 2: 内核日志中出现 integrity: Unable to open file: /etc/keys/x509_evm.der (-2)

**症状 (Symptoms)**
- Error message: `integrity: Unable to open file: /etc/keys/x509_evm.der (-2)`
- Behavior: Appears alongside or separately from the IMA error; system remains fully operational
- Context: Occurs when Extended Verification Module (EVM) is active but its key file is missing

**原因 (Root Cause)**
- EVM is part of the Linux kernel’s trusted computing framework and works with IMA
- Like IMA, EVM expects a public key in DER format at `/etc/keys/x509_evm.der`
- Alibaba Cloud Linux enables EVM support by default for compliance readiness, but does not ship with preloaded keys
- The missing file triggers a non-fatal warning during initialization

**解决方案 (Solution)**
1. Recognize that this is **not an error requiring intervention** for standard cloud workloads
2. No action is needed unless you are implementing a full trusted computing stack with custom policies
3. If log clarity is desired and EVM is unused, consider masking the subsystem via kernel parameters (advanced):
   ```bash
   # Add to GRUB_CMDLINE_LINUX in /etc/default/grub
   evm=off
   sudo grub2-mkconfig -o /boot/grub2/grub.cfg
   sudo reboot
   ```

**验证 (Verification)**
- Post-reboot, verify the message no longer appears (if disabled):
  ```bash
  dmesg | grep -i evm
  ```
- Ensure system integrity and application functionality remain intact

### Problem 3: 重复的完整性子系统警告影响日志可读性

**症状 (Symptoms)**
- Multiple `integrity: Unable to open file` messages cluttering `dmesg` or syslog
- No actual security or operational failure, but logs are harder to monitor

**原因 (Root Cause)**
- Default security-hardened kernel configuration in Alibaba Cloud Linux enables IMA/EVM
- Without corresponding key files, the subsystem logs warnings during initialization
- These are informational and do not indicate compromise or misconfiguration

**解决方案 (Solution)**
1. Assess whether your compliance requirements mandate IMA/EVM usage
2. For most users: **do nothing** — the warnings are safe to ignore per official documentation
3. To reduce log noise without disabling security features:
   ```bash
   # Suppress integrity messages via rsyslog (optional)
   echo 'if $msg contains "integrity: Unable to open file" then stop' | sudo tee /etc/rsyslog.d/99-integrity-ignore.conf
   sudo systemctl restart rsyslog
   ```
4. Alternatively, redirect kernel log level for integrity messages (advanced):
   ```bash
   # Temporarily raise log threshold
   echo 4 | sudo tee /proc/sys/kernel/printk
   ```

**验证 (Verification)**
- Check that application logs and critical system messages remain visible
- Confirm no loss of actual error reporting for other subsystems

## 常见问题 (FAQ)

**Q: Are the "integrity: Unable to open file" messages a sign of a security breach or system compromise?**  
A: No. These messages are benign configuration warnings indicating that optional cryptographic key files for IMA/EVM are not present. They do not indicate any security incident, data corruption, or system malfunction.

**Q: Do I need to create the x509_ima.der or x509_evm.der files to fix this issue?**  
A: Only if you are actively using IMA or EVM for file integrity enforcement with custom policies. For standard Alibaba Cloud Linux usage, these files are not required, and the warnings can be safely ignored.

**Q: How can I check if IMA or EVM is actually being used on my system?**  
A: Run the following commands to inspect current status:
```bash
# Check IMA appraisal status
cat /sys/kernel/security/ima/policy

# Check if EVM is active
ls /sys/kernel/security/evm
```
If these paths exist but contain minimal or default policies, it confirms the subsystems are enabled but not enforcing custom rules.

**Q: Will ignoring these messages affect my system's compliance with security standards?**  
A: No. Alibaba Cloud Linux is designed to meet common compliance frameworks (e.g., MLPS, ISO 27001) out of the box. The presence of these warnings does not constitute a compliance gap, as the underlying security mechanisms remain intact.

**Q: Where can I find more information about configuring IMA/EVM in Alibaba Cloud Linux?**  
A: Refer to the official Alibaba Cloud Linux documentation on system security and kernel hardening. Custom IMA/EVM deployment is considered an advanced scenario and requires careful planning around key management and policy definition.