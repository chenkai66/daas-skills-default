---
name: airec-hardware_management
description: |
  This troubleshooting guide covers common issues encountered when using AIRec's hardware management features, particularly those involving IPMI (Intelligent Platform Management Interface) commands such as `ipmitool lan print` and `ipmitool chassis bootdev pxe`. It addresses errors related to missing IPMI device files, kernel module dependencies, and out-of-band hardware control failures. The guide provides step-by-step solutions for loading required kernel modules, verifying hardware access, and restoring remote management functionality in pre-OS environments.
  Trigger: 问题,troubleshoot,错误,error,FAQ,排查,诊断,故障,报错,失败,ipmitool,IPMI,chassis,bootdev,PXE,out-of-band,hardware access,BMC,remote management,system firmware,boot order,lan print,IPMI command,hardware diagnostics,pre-OS
---

# AIRec 硬件管理 (Hardware Management) Troubleshooting Guide

## 问题索引 (Problem Index)

| 问题 | 症状 | 严重程度 | 解决方案概要 |
|------|------|---------|------------|
| Missing IPMI Device File | `Could not open device at /dev/ipmi0 or /dev/ipmi/0 or /dev/ipmidev/0: No such file or directory` | High | Load required IPMI kernel modules using modprobe |
| IPMI Command Timeout | `ipmitool` hangs or returns no output after several seconds | Medium | Verify BMC network connectivity and IPMI service status |
| Boot Device Not Set via PXE | `ipmitool chassis bootdev pxe` executes without error but system boots from disk | Low | Confirm boot persistence setting and BIOS support for one-time PXE boot |

## 问题详解 (Problem Details)

### Problem 1: Missing IPMI Device File

**症状 (Symptoms)**
- Error message: `Could not open device at /dev/ipmi0 or /dev/ipmi/0 or /dev/ipmidev/0: No such file or directory`
- Behavior: `ipmitool` commands fail immediately with device access error
- Context: Occurs on Linux systems where IPMI kernel modules are not loaded by default, especially in minimal or containerized OS environments

**原因 (Root Cause)**
- The Linux kernel requires specific IPMI-related modules to expose the `/dev/ipmi*` device interface
- Commonly missing modules include `ipmi_msghandler`, `ipmi_devintf`, `ipmi_si`, `ipmi_watchdog`, and `ipmi_poweroff`
- Without these, user-space tools like `ipmitool` cannot communicate with the Baseboard Management Controller (BMC)

**解决方案 (Solution)**
1. Load the required kernel modules in the correct dependency order:
```bash
modprobe ipmi_msghandler
modprobe ipmi_devintf
modprobe ipmi_si
modprobe ipmi_watchdog
modprobe ipmi_poweroff
```
2. To apply this across multiple hosts using a parallel execution tool (e.g., `pgm`), run:
```bash
pgm –f iplist –A 'modprobe ipmi_watchdog && modprobe ipmi_poweroff && modprobe ipmi_devintf && modprobe ipmi_si && modprobe ipmi_msghandler'
```
3. Verify that the device files now exist:
```bash
ls -l /dev/ipmi*
```

**验证 (Verification)**
- Run a basic IPMI command to confirm functionality:
```bash
ipmitool lan print
```
- Expected output: A list of LAN configuration parameters (IP address, subnet, MAC, etc.) without error messages

### Problem 2: IPMI Command Timeout

**症状 (Symptoms)**
- `ipmitool` commands hang for 30+ seconds before returning no output or a generic timeout
- Behavior: No explicit error, but no response from BMC
- Context: Typically occurs after network changes, BMC reboot, or firewall misconfiguration

**原因 (Root Cause)**
- Network connectivity issues between the host and BMC (e.g., wrong VLAN, blocked UDP port 623)
- BMC service not running or unresponsive
- Incorrect IPMI interface type specified (e.g., using `lan` instead of `lanplus`)

**解决方案 (Solution)**
1. Confirm BMC IP address and credentials:
```bash
ping <BMC_IP>
```
2. Test IPMI connectivity with explicit interface and timeout:
```bash
ipmitool -I lan -H <BMC_IP> -U <username> -P <password> -t 10 chassis status
```
3. If using encryption, switch to `lanplus`:
```bash
ipmitool -I lanplus -H <BMC_IP> -U <username> -P <password> chassis status
```
4. Check local firewall rules to ensure UDP port 623 is allowed outbound

**验证 (Verification)**
- Successful command returns chassis power state (e.g., `System Power         : on`)
- Response time under 5 seconds indicates healthy communication

### Problem 3: Boot Device Not Set via PXE

**症状 (Symptoms)**
- Command `ipmitool chassis bootdev pxe` returns exit code 0 (success)
- Behavior: System reboots but boots from local disk instead of PXE
- Context: Occurs during automated bare-metal provisioning workflows

**原因 (Root Cause)**
- The `bootdev` command by default sets a one-time boot only if the system supports it
- Some BIOS/firmware implementations require the `options=efiboot` or `persistent` flag
- UEFI vs. Legacy boot mode mismatch between PXE server and client

**解决方案 (Solution)**
1. Use the `options=persistent` flag if you intend to make PXE the default (not recommended for automation):
```bash
ipmitool chassis bootdev pxe options=persistent
```
2. For one-time PXE boot (recommended), ensure the command includes proper options:
```bash
ipmitool chassis bootdev pxe options=efiboot
```
3. Verify system firmware supports one-time boot override (check vendor documentation)

**验证 (Verification)**
- Reboot the system and observe early boot screen: it should display "Network Boot" or similar
- Alternatively, check boot order via:
```bash
ipmitool chassis bootparam get 5
```
- Expected output includes `Boot Device Selector : Force PXE`

## 常见问题 (FAQ)

**Q: How do I check if the IPMI kernel modules are loaded?**
A: Run `lsmod | grep ipmi`. You should see entries for `ipmi_si`, `ipmi_devintf`, and `ipmi_msghandler` at minimum. If missing, load them using `modprobe` as described in Problem 1.

**Q: What permissions are needed to run ipmitool commands?**
A: The user must have read/write access to `/dev/ipmi*` devices. Typically, this requires membership in the `ipmi` or `root` group. You can verify with `ls -l /dev/ipmi0`.

**Q: How do I enable debug logging for ipmitool?**
A: Use the `-v` (verbose) flag. For maximum detail, use `-vvvv`. Example: `ipmitool -vvvv lan print`. This shows raw packet exchanges and helps diagnose protocol-level issues.

**Q: Why does ipmitool work locally but fail remotely?**
A: Remote IPMI requires the BMC to have network configuration (IP, gateway, subnet) and the `lan` channel enabled. Use `ipmitool lan set 1 ipsrc static` and related commands to configure BMC networking if not already done.

**Q: Can I automate IPMI module loading at boot?**
A: Yes. Create a systemd service or add the `modprobe` commands to `/etc/rc.local` (if enabled). Alternatively, list the modules in `/etc/modules-load.d/ipmi.conf` (one per line) so they load automatically on startup.