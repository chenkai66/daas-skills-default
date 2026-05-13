---
name: airec-network_management
description: |
  This troubleshooting guide helps users diagnose and resolve issues related to AIRec network management, particularly focusing on in-band switch auto-configuration during bootstrap deployment. It covers problems such as switches failing to obtain configurations automatically, DHCP-related failures, missing script execution, and ZTP/POAP process errors. The guide provides step-by-step solutions for verifying configuration status, checking script execution, and validating network connectivity to the Apsara Infrastructure Management Framework.
  Trigger: 问题,troubleshoot,错误,error,FAQ,排查,诊断,故障,报错,失败,switch config,in-band switch,auto config,DHCP issue,network misconfiguration,switch not responding,configuration missing,network troubleshooting,connectivity issue,management plane,control plane,switch diagnostics,zero-touch provisioning,ZTP failure,config sync
---

# AIRec 网络管理 (Network Management) Troubleshooting Guide

## 问题索引 (Problem Index)

| 问题 | 症状 | 严重程度 | 解决方案概要 |
|------|------|---------|------------|
| In-band switch fails to auto-configure after reboot | Switch boots but remains unconfigured; no `bootstrap.py` or `u_launcher.py` executed | High | Verify DHCP acquisition and script download from Apsara Infrastructure Management Framework |
| DHCP failure during ZTP/POAP | Switch cannot obtain temporary IP address during bootstrap | High | Check physical connectivity, VLAN settings, and DHCP server availability |
| Missing `u_launcher.py` execution | Configuration scripts downloaded but switch remains unconfigured | Medium | Confirm successful execution of `u_launcher.py` after `bootstrap.py` download |

## 问题详解 (Problem Details)

### Problem 1: In-band switch fails to auto-configure after reboot

**症状 (Symptoms)**
- Behavior: After clearing configurations and rebooting, the switch does not apply any new configuration
- Context: Occurs during initial network bootstrap deployment using POAP/ZTP/Zero Configuration
- Observable sign: No evidence of `bootstrap.py` or `u_launcher.py` being fetched or run

**原因 (Root Cause)**
- The switch relies on DHCP to obtain a temporary IP address so it can reach the Apsara Infrastructure Management Framework and download `bootstrap.py`
- If DHCP fails, or if the framework is unreachable, the auto-configuration process halts before it begins
- Common triggers include incorrect network cabling, misconfigured DHCP options, or firewall rules blocking access to the management framework

**解决方案 (Solution)**
1. Physically verify that the switch is connected to the correct management network port
2. Confirm that a DHCP server is active on the management VLAN and offers IP leases
3. Ensure the DHCP response includes the correct bootfile name (`bootstrap.py`) and server IP pointing to the Apsara Infrastructure Management Framework
4. On the switch console, check boot logs for messages indicating DHCP success or failure:
   ```bash
   show log | include DHCP
   ```
5. If logs show successful DHCP but no script download, validate network connectivity to the framework:
   ```bash
   ping <Apsara_Infrastructure_Management_Framework_IP>
   ```

**验证 (Verification)**
- After applying fixes, reboot the switch and monitor console output
- Expected behavior: Switch obtains IP via DHCP, downloads `bootstrap.py`, executes it, and subsequently runs `u_launcher.py`
- Final confirmation: Switch applies full configuration and appears in AIRec network inventory

### Problem 2: DHCP failure during ZTP/POAP

**症状 (Symptoms)**
- Error message: `No DHCP offer received` or similar in switch boot logs
- Behavior: Switch repeatedly attempts DHCP discovery but never receives an IP
- Context: First stage of zero-touch provisioning; occurs immediately after power-on

**原因 (Root Cause)**
- The switch sends DHCPDISCOVER packets but receives no DHCPOFFER due to:
  - Missing or misconfigured DHCP server on the management VLAN
  - Network segmentation preventing broadcast/multicast traffic
  - Incorrect switchport VLAN assignment (e.g., assigned to data VLAN instead of management VLAN)
  - Physical layer issues (bad cable, disabled port)

**解决方案 (Solution)**
1. Verify the switchport connecting the device to the network is configured as an access port in the management VLAN
2. Confirm the DHCP server is running and has available addresses in the correct subnet
3. Ensure DHCP Option 66 (TFTP Server Name) or Option 67 (Bootfile Name) is correctly set to point to the Apsara Infrastructure Management Framework and `bootstrap.py`
4. Use a packet capture tool (e.g., tcpdump on a mirrored port) to confirm DHCP traffic flow:
   ```bash
   tcpdump -i eth0 port 67 or port 68
   ```
5. Temporarily connect a laptop to the same port and verify it can obtain an IP via DHCP

**验证 (Verification)**
- Reboot the switch and observe console logs
- Expected output: `DHCP client bound to IP <x.x.x.x>`
- Successful DHCP binding indicates the issue was resolved at the network layer

### Problem 3: Missing `u_launcher.py` execution

**症状 (Symptoms)**
- Behavior: `bootstrap.py` is downloaded and runs, but the switch remains unconfigured
- Context: Occurs after successful DHCP and script download
- Observable sign: Console logs show `bootstrap.py` execution but no subsequent `u_launcher.py` activity

**原因 (Root Cause)**
- The `bootstrap.py` script is responsible for downloading and invoking `u_launcher.py`, which applies the final switch configuration
- Failure may occur if:
  - The `bootstrap.py` script is corrupted or incomplete
  - Network connectivity drops after `bootstrap.py` download but before `u_launcher.py` fetch
  - The Apsara Infrastructure Management Framework does not serve `u_launcher.py` correctly

**解决方案 (Solution)**
1. Access the switch console during boot and inspect the execution log of `bootstrap.py`:
   ```text
   [BOOTSTRAP] Downloading u_launcher.py from http://<framework>/u_launcher.py
   [BOOTSTRAP] Executing u_launcher.py...
   ```
2. If download fails, verify the URL used by `bootstrap.py` is reachable:
   ```bash
   curl -v http://<Apsara_Infrastructure_Management_Framework_IP>/u_launcher.py
   ```
3. Ensure the web server hosting `u_launcher.py` permits access from the switch’s temporary IP
4. If the script exists but isn’t executed, check file permissions and shebang line in `u_launcher.py` (should start with `#!/usr/bin/env python`)

**验证 (Verification)**
- After fix, reboot and confirm both scripts execute:
  ```text
  ... bootstrap.py completed successfully
  ... u_launcher.py started
  ... Configuration applied
  ```
- Final state: Switch has full configuration and responds to management protocols (SSH, SNMP, etc.)

## 常见问题 (FAQ)

**Q: How do I check whether an in-band switch automatically obtained its configuration?**  
A: Monitor the switch console during boot. Look for logs showing DHCP IP acquisition, download of `bootstrap.py` from the Apsara Infrastructure Management Framework, and execution of `u_launcher.py`. Successful auto-configuration is confirmed when the switch applies its final configuration and becomes manageable.

**Q: What network prerequisites are required for ZTP/POAP to work?**  
A: The switch must be connected to a network segment with an active DHCP server that provides an IP lease and directs the switch to the Apsara Infrastructure Management Framework (typically via DHCP Option 66/67). The framework must host `bootstrap.py` and `u_launcher.py` and be reachable over HTTP/HTTPS from the switch’s temporary IP.

**Q: Where can I find logs for the auto-configuration process?**  
A: Boot-time logs are displayed on the switch console. After boot, use `show log` or `more /var/log/messages` (depending on switch OS) to review DHCP, TFTP/HTTP download, and script execution events. Look for keywords like "DHCP", "bootstrap", and "u_launcher".

**Q: Can I manually trigger the auto-configuration process?**  
A: Yes. If the switch boots into an unconfigured state, you can manually run `bootstrap.py` from the CLI if it was previously downloaded, or re-initiate the ZTP process by clearing the startup-config and rebooting.

**Q: What happens if the Apsara Infrastructure Management Framework is unreachable during boot?**  
A: The switch will fail to download `bootstrap.py` and remain in an unconfigured state. It may retry periodically or fall back to a minimal CLI prompt. Ensure network connectivity and framework availability before initiating bootstrap deployments.