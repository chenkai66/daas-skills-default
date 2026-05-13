---
name: ecs-remote
description: |
  This troubleshooting guide helps users diagnose and resolve common issues with ECS Cloud Assistant (云助手), particularly focusing on Windows Remote Desktop Protocol (RDP) connection failures. It covers internal errors, encryption negotiation failures, certificate validation issues, account lockouts, protocol errors (e.g., 0x112f), session termination due to data encryption errors, and permission problems with machine keys. Solutions include registry modifications, certificate management, group policy adjustments, service restarts, and security group configurations.  
  Trigger: 问题,troubleshoot,错误,error,FAQ,排查,诊断,故障,解决,报错,失败,远程桌面,RDP,加密协商,SCHANNEL,SSL,注册表,计算机密钥,内部错误,连接终止,协议错误,身份验证,证书,Mac远程,Workbench,VNC,远程协助,端口冲突,凭据,账户锁定
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [排查和修复远程连接问题](../../intent/ecs-troubleshoot-access/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# ECS 云助手 (Cloud Assistant) Troubleshooting Guide

## 问题索引 (Problem Index)

| 问题 | 症状 | 严重程度 | 解决方案概要 |
|------|------|---------|------------|
| RDP加密协商失败导致“内部错误” | Error message: `出现了内部错误` during RDP connection | High | Modify registry settings for RDP security protocols |
| RDP计算机密钥权限异常 | Error message: `出现了内部错误`; VNC works but RDP fails | High | Fix permissions on MachineKeys folder and restart TermService |
| 协议错误 0x112f | Error message: `由于一个协议错误（代码: 0x112f），远程会话将被中断` | Medium | Increase instance memory or configure virtual memory |
| 数据加密错误导致会话结束 | Error message: `由于数据加密错误，这个会话将结束` | High | Delete corrupted RDP certificate and restart remote desktop service |
| Mac远程桌面身份验证失败 | Error message: `远程桌面连接无法验证您希望连接的计算机的身份` | Medium | Adjust local group policy to allow server authentication |

## 问题详解 (Problem Details)

### Problem 1: RDP加密协商失败导致“内部错误”

**症状 (Symptoms)**
- Error message: `出现了内部错误`
- Behavior: Remote Desktop Connection fails immediately after initiating; VNC login may still work
- Context: Occurs when client and server fail to negotiate RDP encryption during handshake

**原因 (Root Cause)**
- The Windows registry contains misconfigured or missing entries under SCHANNEL/SSL related to RDP security protocols
- Common after system updates or manual registry changes

**解决方案 (Solution)**
1. Use VNC to log in to the Windows ECS instance
2. On a working Windows machine, open Registry Editor (`regedit`)
3. Navigate to `HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL`
4. Export the `SCHANNEL` key as a `.reg` file
5. Transfer this `.reg` file to the affected instance via VNC
6. Double-click the `.reg` file and confirm import to restore default SCHANNEL settings

**验证 (Verification)**
- Attempt RDP connection again
- Expected behavior: Connection succeeds without “内部错误”

### Problem 2: RDP计算机密钥权限异常导致远程连接失败

**症状 (Symptoms)**
- Error message: `出现了内部错误`
- Behavior: VNC login works, but RDP fails with internal error
- Context: Occurs when SYSTEM or NETWORK SERVICE lacks permissions on machine key files

**原因 (Root Cause)**
- The `%ProgramData%\Microsoft\Crypto\RSA\MachineKeys` folder has incorrect ownership or missing permissions for critical system accounts

**解决方案 (Solution)**
1. Log in via VNC
2. Open File Explorer and navigate to `C:\ProgramData\Microsoft\Crypto\RSA\MachineKeys`
3. Right-click the folder → **Properties** → **Security** → **Advanced**
4. Click **Change** next to Owner, enter your admin username, and click OK
5. Check **Replace owner on subcontainers and objects**, then click OK
6. Back in **Advanced Security Settings**, ensure these permissions exist:
   - **SYSTEM**: Full control
   - **NETWORK SERVICE**: Read & execute
7. Click **OK** to apply all changes
8. Open Command Prompt as administrator and run:
```bash
net stop TermService /y
net start TermService
```

**验证 (Verification)**
- Try RDP connection again
- Expected result: Successful login without error

### Problem 3: 协议错误 0x112f due to insufficient memory

**症状 (Symptoms)**
- Error message: `由于一个协议错误（代码: 0x112f），远程会话将被中断。请重新跟远程计算机连接。`
- Behavior: RDP connection drops immediately after initiation
- Context: Common on low-memory Windows instances under load

**原因 (Root Cause)**
- The ECS instance lacks sufficient physical or virtual memory to initialize the RDP session

**解决方案 (Solution)**
Choose one of the following:

**Option A: Upgrade instance type**
1. Go to [ECS Console](https://ecs.console.aliyun.com)
2. Navigate to **Instances** > select your instance
3. Click **Change Configuration** and choose a larger instance type with more RAM

**Option B: Enable virtual memory**
1. Log in via VNC
2. Right-click **This PC** → **Properties** → **Advanced system settings**
3. Under **Performance**, click **Settings** → **Advanced** → **Change** (virtual memory)
4. Uncheck **Automatically manage paging file size**
5. Select **Custom size**, set initial and maximum size (e.g., 2048 MB each)
6. Click **Set** → **OK**, then restart the instance

**验证 (Verification)**
- After upgrade or virtual memory setup, attempt RDP connection
- Expected: Stable connection without 0x112f error

### Problem 4: 数据加密错误导致会话结束

**症状 (Symptoms)**
- Error message: `由于数据加密错误，这个会话将结束`
- Behavior: Connection establishes briefly then terminates
- Context: Occurs when RDP certificate is corrupted or mismatched

**原因 (Root Cause)**
- The self-signed RDP certificate in the local machine store is damaged or invalid

**解决方案 (Solution)**
1. Log in via VNC
2. Press **Win + R**, type `certlm.msc`, and press Enter
3. Navigate to **Remote Desktop** → **Certificates**
4. Right-click the certificate (usually issued to the computer name) → **Delete**
5. Open Command Prompt as administrator and run:
```powershell
net stop termservice /y
net start termservice
```
6. The system will auto-generate a new RDP certificate

**验证 (Verification)**
- Attempt RDP connection
- Expected: New session starts successfully; new certificate appears in certlm.msc

### Problem 5: Mac远程桌面身份验证失败

**症状 (Symptoms)**
- Error message: `远程桌面连接无法验证您希望连接的计算机的身份`
- Behavior: Mac RDP client blocks connection due to untrusted server certificate
- Context: Default Windows RDP uses self-signed certs not trusted by Mac clients

**原因 (Root Cause)**
- Local Group Policy enforces strict server authentication that rejects self-signed certificates

**解决方案 (Solution)**
1. Log in via VNC
2. Press **Win + R**, type `gpedit.msc`, and press Enter
3. Navigate to:  
   **Computer Configuration** → **Windows Settings** → **Security Settings** → **Local Policies** → **Security Options**
4. Find policy: **Network access: Allow anonymous SID/Name translation**
5. Also locate: **System cryptography: Use FIPS compliant algorithms for encryption...** — ensure it’s **Disabled**
6. More critically, adjust RDP security layer:
   - Open **Registry Editor** (`regedit`)
   - Go to `HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Terminal Server\WinStations\RDP-Tcp`
   - Set `SecurityLayer` (DWORD) to `1` (negotiate) or `0` (RDP security)
7. Run in Command Prompt:
```bash
gpupdate /force
```

**验证 (Verification)**
- Connect from Mac RDP client
- Expected: Connection proceeds (may show certificate warning, but allows override)

## 常见问题 (FAQ)

**Q: How do I check if Remote Desktop is enabled on my Windows ECS instance?**  
A: Log in via VNC, right-click **This PC** → **Properties** → **Remote settings**. Ensure **Allow remote connections to this computer** is checked under the Remote tab.

**Q: What permissions are required to fix RDP machine key issues?**  
A: You need administrative privileges on the Windows instance. Specifically, you must be able to take ownership of the `MachineKeys` folder and assign full control to SYSTEM and NETWORK SERVICE accounts.

**Q: Why does VNC work but RDP fails with the same credentials?**  
A: VNC bypasses Windows authentication and connects directly to the console session, while RDP requires proper user permissions, network-level authentication (NLA), and functional encryption/certificate infrastructure. Common causes include disabled RDP, account lockout, or certificate/registry issues.

**Q: How do I unlock a Windows user account locked due to too many failed RDP attempts?**  
A: Temporarily disable the RDP port (3389) in the instance’s security group, then log in via VNC using the correct password. Once logged in, the account automatically unlocks. Re-enable the security group rule afterward.

**Q: Where are RDP-related logs located for debugging?**  
A: Check Windows Event Viewer under **Windows Logs** → **System** and filter for events from source **TermDD** or **Microsoft-Windows-RemoteDesktopServices-RdpCoreTS**. These logs provide detailed error codes and failure reasons.