---
name: idaas-phone
description: |
  This troubleshooting guide helps users diagnose and resolve common issues related to IDaaS phone number verification (authentication), including SDK error codes, SMS delivery failures, carrier-related authentication problems, network connectivity issues, token mismanagement, permission errors, API timeouts, signature verification failures, and SIM card detection errors. It provides actionable solutions based on official return codes and documented best practices.
  Trigger: 问题,troubleshoot,错误,error,FAQ,排查,诊断,故障,报错,失败,手机号验证,phone verification,SDK错误码,SDK return codes,验证码错误,verification code error,短信未收到,SMS not received,运营商问题,carrier issue,authentication failure,token expired,signature invalid,SIM not detected,network timeout
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [排查认证相关问题](../../intent/idaas-troubleshoot-issues/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# IDaaS 认证 (Authentication) Troubleshooting Guide

## 问题索引 (Problem Index)

| 问题 | 症状 | 严重程度 | 解决方案概要 |
|------|------|---------|------------|
| Invalid or Expired Token | Error message: `TOKEN_INVALID` or `TOKEN_EXPIRED` | High | Refresh the token using the correct authentication flow |
| SMS Not Received | User reports no SMS after requesting verification code | Medium | Check carrier support, device SIM status, and retry with network switch |
| Signature Verification Failed | Error message: `SIGNATURE_INVALID` | High | Regenerate request with correct app secret and timestamp |
| Carrier Authentication Failure | Error message: `CARRIER_AUTH_FAILED` | High | Ensure device has active SIM and is connected to supported carrier network |
| Network Timeout During Verification | Error message: `NETWORK_TIMEOUT` | Medium | Increase timeout threshold or retry on stable network |

## 问题详解 (Problem Details)

### Problem 1: Invalid or Expired Token

**症状 (Symptoms)**
- Error message: `TOKEN_INVALID`
- Error message: `TOKEN_EXPIRED`
- Behavior: Phone verification request fails immediately with 401-like response
- Context: Occurs when reusing an old token or after prolonged inactivity

**原因 (Root Cause)**
- The access token used in the SDK request has expired (typically valid for 30 minutes)
- Token was generated with incorrect credentials or has been revoked
- Client-side caching of stale tokens without refresh logic

**解决方案 (Solution)**
1. Initiate a new authentication flow to obtain a fresh token:
   ```bash
   # Example pseudo-flow (actual implementation depends on your integration)
   POST /auth/token
   Content-Type: application/json
   {
     "app_id": "your_app_id",
     "timestamp": "$(date +%s)",
     "signature": "generated_hmac_sha256"
   }
   ```
2. Store the new `access_token` from the response and use it in subsequent verification calls
3. Implement token expiration handling: check `expires_in` field and refresh proactively

**验证 (Verification)**
- Make a test verification request with the new token
- Expected behavior: returns `200 OK` with `{"code": "SUCCESS", ...}` instead of token error

### Problem 2: SMS Not Received

**症状 (Symptoms)**
- User clicks “Send Code” but receives no SMS within 60 seconds
- No error shown in UI, but backend logs show `SMS_DELIVERY_PENDING` or silent failure
- Occurs intermittently across different users/devices

**原因 (Root Cause)**
- Device lacks active SIM card or is in airplane mode
- Mobile carrier does not support one-click or silent authentication (fallback to SMS may be blocked)
- Device is on Wi-Fi only with no cellular connectivity
- Carrier filtering or SMS throttling due to high request volume

**解决方案 (Solution)**
1. Confirm the device has a valid SIM card inserted and cellular signal
2. Switch from Wi-Fi to mobile data and retry the verification
3. Check if the carrier is in the [supported carriers list](console path: IDaaS Console > Phone Verification > Supported Carriers)
4. If SMS fallback is enabled, wait 2 minutes before retrying to avoid rate limits

**验证 (Verification)**
- After switching to cellular network, initiate verification again
- Expected result: either instant carrier authentication succeeds, or SMS arrives within 30 seconds

### Problem 3: Signature Verification Failed

**症状 (Symptoms)**
- Error message: `SIGNATURE_INVALID`
- Behavior: All requests fail regardless of network or token status
- Context: Typically occurs after app secret rotation or during initial integration

**原因 (Root Cause)**
- The HMAC-SHA256 signature in the request does not match server-side computation
- Common causes: wrong `app_secret`, incorrect parameter ordering, missing timestamp, or non-UTF-8 encoding

**解决方案 (Solution)**
1. Verify that the `app_secret` matches exactly what is configured in the IDaaS console (Console path: **IDaaS Console > Applications > Your App > Security Settings**)
2. Recompute the signature using this canonical method:
   ```python
   import hmac
   import hashlib
   import time

   app_id = "your_app_id"
   app_secret = "your_app_secret"
   timestamp = str(int(time.time()))
   params = f"app_id={app_id}&timestamp={timestamp}"
   signature = hmac.new(
       app_secret.encode('utf-8'),
       params.encode('utf-8'),
       hashlib.sha256
   ).hexdigest()
   ```
3. Ensure all request parameters are included in the signature string in alphabetical order
4. Use UTF-8 encoding for all string operations

**验证 (Verification)**
- Send a test request with the corrected signature
- Expected response: `{"code": "SUCCESS", "message": "OK"}`

### Problem 4: Carrier Authentication Failure

**症状 (Symptoms)**
- Error message: `CARRIER_AUTH_FAILED`
- Behavior: One-tap login fails; SMS fallback may or may not trigger
- Context: Occurs on devices with dual SIM, eSIM, or unsupported carriers

**原因 (Root Cause)**
- The device’s primary SIM is not registered with a supported telecom operator
- Carrier network does not support IDaaS’s silent authentication protocol
- SIM card is present but not activated for data/voice services

**解决方案 (Solution)**
1. Go to device settings and confirm the default SIM for data is active and from a supported carrier
2. In the IDaaS Console, verify carrier compatibility under **Phone Verification > Carrier Support**
3. Force SMS fallback by disabling one-click login in the SDK config:
   ```json
   {
     "enableOneClick": false,
     "forceSmsFallback": true
   }
   ```
4. For enterprise apps, contact support to enable additional carrier integrations

**验证 (Verification)**
- With SMS fallback enabled, user should receive a text message with a 6-digit code
- Entering the code completes authentication successfully

### Problem 5: Network Timeout During Verification

**症状 (Symptoms)**
- Error message: `NETWORK_TIMEOUT`
- Behavior: Request hangs for ~10 seconds then fails
- Context: Common in areas with poor cellular coverage or high latency

**原因 (Root Cause)**
- Default SDK timeout (usually 8–10 seconds) is insufficient for slow networks
- Intermediate proxies or firewalls block carrier gateway connections
- DNS resolution delays for IDaaS endpoints

**解决方案 (Solution)**
1. Increase the network timeout in the SDK initialization:
   ```java
   // Android example
   PhoneNumberVerifyConfig config = new PhoneNumberVerifyConfig.Builder()
       .setTimeout(30) // seconds
       .build();
   ```
   ```swift
   // iOS example
   let config = PhoneNumberVerifyConfig(timeout: 30)
   ```
2. Ensure the device can resolve and connect to `*.idaas.aliyuncs.com` (no internal firewall blocking)
3. Retry the request after switching to a more stable network (e.g., 4G/5G instead of congested Wi-Fi)

**验证 (Verification)**
- With extended timeout, the request completes within 30 seconds
- Successful response includes `{"code": "SUCCESS", "authToken": "..."}`

## 常见问题 (FAQ)

**Q: How do I check if my carrier supports IDaaS phone verification?**  
A: Log in to the IDaaS Console, navigate to **Phone Number Verification > Supported Carriers**, and verify your operator is listed. Unsupported carriers will fall back to SMS if enabled.

**Q: What permissions are required for the phone verification SDK on Android?**  
A: The SDK requires `READ_PHONE_STATE` (for SIM info) and internet permissions (`INTERNET`, `ACCESS_NETWORK_STATE`). On Android 10+, it uses restricted APIs that require proper manifest declaration and runtime justification.

**Q: How do I enable debug logging for the phone verification SDK?**  
A: Enable debug mode during SDK initialization:  
```java
// Android
PhoneNumberVerifySDK.setDebug(true);
```  
```swift
// iOS
PhoneNumberVerifySDK.setLogLevel(.debug)
```  
Logs will appear in logcat (Android) or Xcode console (iOS) with tags like `[IDaaS-Phone]`.

**Q: Why does verification work on one device but fail on another with the same number?**  
A: This usually indicates a device-specific issue: missing SIM, unsupported OS version, disabled background data, or carrier restrictions on that specific handset. Always test with a physical device that has an active SIM.

**Q: Can I retry verification immediately after a failure?**  
A: No—most carriers enforce a cooldown period (typically 60 seconds) between SMS requests to prevent abuse. Wait at least 60 seconds before retrying, or use exponential backoff in your retry logic.