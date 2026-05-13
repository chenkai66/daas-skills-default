---
name: ecs-security
description: |
  This troubleshooting guide helps users diagnose and resolve common system security issues in ECS instances, particularly those related to SSH connectivity failures caused by SELinux enforcement. It covers symptoms such as "Permission denied" during login attempts and errors retrieving user shadow information. The guide provides step-by-step instructions to temporarily or permanently disable SELinux when it interferes with secure shell access. Solutions are based on documented procedures for Linux-based ECS instances.
  Trigger: 问题,troubleshoot,错误,error,FAQ,排查,诊断,故障,解决,报错,失败,SELinux,防火墙,安全策略,访问控制,权限管理,加密,认证,授权,审计,日志,入侵检测,漏洞修复,安全补丁,安全配置,SSH安全,密码策略
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [排查和修复远程连接问题](../../intent/ecs-troubleshoot-access/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# ECS 系统安全 (System Security) Troubleshooting Guide

## 问题索引 (Problem Index)

| 问题 | 症状 | 严重程度 | 解决方案概要 |
|------|------|---------|------------|
| SELinux 阻止 SSH 登录 | `Permission denied, please try again.` or `error: Could not get shadow infromation for root.` | High | 临时或永久关闭 SELinux 服务 |
| SSH 密钥认证失败（SELinux 上下文错误） | Public key authentication fails despite correct key setup | Medium | Restore default SELinux contexts for SSH files |
| 安全策略限制用户登录 | User cannot log in even with valid credentials | Medium | Adjust SELinux boolean settings for user domains |

## 问题详解 (Problem Details)

### Problem 1: SELinux 阻止 SSH 远程登录 (SELinux Blocks SSH Remote Login)

**症状 (Symptoms)**
- Error message: `Permission denied, please try again.`
- Error message: `error: Could not get shadow infromation for root.`
- Behavior: SSH login fails repeatedly even with correct username and password
- Context: Occurs after enabling or enforcing SELinux on a Linux ECS instance

**原因 (Root Cause)**
- SELinux is enabled and running in enforcing mode, which restricts access to system resources including the shadow password database required for authentication.
- The SSH daemon (`sshd`) lacks the necessary SELinux permissions to read user credential files.

**解决方案 (Solution)**
You can resolve this issue by either temporarily disabling SELinux for immediate access or permanently disabling it to prevent recurrence.

**Option 1: Temporarily disable SELinux**
```bash
sudo setenforce 0
```
This command switches SELinux to permissive mode without rebooting. Changes are lost after a restart.

**Option 2: Permanently disable SELinux**
1. Open the SELinux configuration file:
   ```bash
   sudo vi /etc/selinux/config
   ```
2. Locate the line:
   ```text
   SELINUX=enforcing
   ```
3. Change it to:
   ```text
   SELINUX=disabled
   ```
4. Save the file and reboot the instance:
   ```bash
   sudo reboot
   ```

**验证 (Verification)**
- After applying the fix, attempt to SSH into the instance using your credentials.
- Confirm SELinux status:
  ```bash
  getenforce
  ```
  Expected output: `Permissive` (for temporary fix) or `Disabled` (after reboot with permanent fix).
- Successful login without "Permission denied" errors confirms resolution.

### Problem 2: SSH 密钥认证因 SELinux 上下文错误失败 (SSH Key Authentication Fails Due to Incorrect SELinux Context)

**症状 (Symptoms)**
- Behavior: Public key authentication fails; password login may also be affected
- Log entry in `/var/log/secure` or `/var/log/auth.log`: `Authentication refused: bad ownership or modes for directory /home/<user>/.ssh`
- Context: Occurs after manually copying SSH keys or changing file permissions on an SELinux-enabled system

**原因 (Root Cause)**
- SELinux enforces strict file contexts. If `.ssh` directory or `authorized_keys` file has incorrect SELinux labels, `sshd` cannot access them, even if Unix permissions are correct.

**解决方案 (Solution)**
Restore the correct SELinux contexts for SSH-related files:

1. Reset context for the user’s home directory SSH folder:
   ```bash
   restorecon -Rv ~/.ssh
   ```
2. If the issue persists, apply system-wide SSH context rules:
   ```bash
   sudo restorecon -R /etc/ssh
   sudo restorecon -R /home/*/\.ssh
   ```

**验证 (Verification)**
- Check file contexts:
  ```bash
  ls -Z ~/.ssh/authorized_keys
  ```
  Expected context includes `ssh_home_t`.
- Attempt SSH login with key authentication. Success indicates proper context restoration.

### Problem 3: SELinux 用户域策略阻止普通用户登录 (SELinux User Domain Policy Blocks Regular User Login)

**症状 (Symptoms)**
- Behavior: Root can log in, but non-root users receive "Permission denied"
- Log message: `User <username> not allowed because none of the user's roles are authorized for the domain`
- Context: Common on systems with strict SELinux user mappings

**原因 (Root Cause)**
- SELinux maps Linux users to SELinux users with specific roles. By default, some distributions restrict non-root users from logging in via SSH under enforcing mode.

**解决方案 (Solution)**
Allow regular users to log in by adjusting SELinux user mappings:

1. List current mappings:
   ```bash
   sudo semanage login -l
   ```
2. Map all Linux users to the `unconfined_u` SELinux user (common workaround):
   ```bash
   sudo semanage login -a -s unconfined_u -r s0 __default__
   ```
   > Note: Requires `policycoreutils-python-utils` package. Install with `sudo yum install policycoreutils-python-utils` if missing.

**验证 (Verification)**
- Verify mapping:
  ```bash
  sudo semanage login -l | grep __default__
  ```
- Attempt SSH login as a non-root user. Successful access confirms fix.

## 常见问题 (FAQ)

**Q: How do I check if SELinux is causing my SSH connection issues?**  
A: Check the system logs (`/var/log/secure` or `/var/log/audit/audit.log`) for AVC (Access Vector Cache) denial messages. Run `ausearch -m avc -ts recent` or `grep "denied" /var/log/audit/audit.log`. Also, temporarily run `sudo setenforce 0`—if SSH works afterward, SELinux was the cause.

**Q: Is it safe to disable SELinux permanently on an ECS instance?**  
A: Disabling SELinux reduces system security by removing mandatory access controls. Only do so if you fully understand the risks and have alternative security measures (e.g., network ACLs, host-based firewall). For production systems, prefer configuring SELinux policies correctly rather than disabling it.

**Q: Where are SSH authentication logs located on Linux ECS instances?**  
A: On most Linux distributions (e.g., CentOS, Alibaba Cloud Linux), SSH logs are in `/var/log/secure`. On Ubuntu/Debian-based systems, check `/var/log/auth.log`. Use `journalctl -u sshd` for systemd-managed services.

**Q: How can I re-enable SELinux after troubleshooting?**  
A: To re-enable, edit `/etc/selinux/config` and set `SELINUX=enforcing`, then reboot. Before rebooting, ensure all file contexts are correct by running `sudo fixfiles onboot` or `sudo restorecon -R /`.

**Q: What SELinux booleans affect SSH behavior?**  
A: Key booleans include `ssh_sysadm_login` (allows sysadmin role SSH access) and `allow_ssh_keysign`. View current settings with `getsebool -a | grep ssh`. Modify with `setsebool -P <boolean> on/off`.