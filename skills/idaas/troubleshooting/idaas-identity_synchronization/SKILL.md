---
name: idaas-identity_synchronization
description: |
  This troubleshooting guide helps users diagnose and resolve common issues with IDaaS identity synchronization, including user status sync failures, account provisioning errors, SCIM protocol misconfigurations, missing attributes, sync delays, and deprovisioning problems. It covers symptoms like users not being created, disabled accounts not syncing correctly, duplicate account handling, and group or attribute mapping errors. The guide provides step-by-step solutions based on documented behaviors for Microsoft Entra ID (AD) to IDaaS synchronization via SCIM.
  Trigger: error,错误, troubleshoot,排查, problem,问题, FAQ,诊断, failure,失败, sync errors,同步失败, SCIM error,SCIM错误, provisioning errors,账号配置, mapping error,映射错误, user not created,用户未创建, missing attributes,属性缺失, sync delay, sync conflict, deprovisioning errors, group sync issues, identity sync problems, cloud directory sync, account provisioning, attribute sync issues
---

# IDaaS 身份同步 (Identity Synchronization) Troubleshooting Guide

## 问题索引 (Problem Index)

| 问题 | 症状 | 严重程度 | 解决方案概要 |
|------|------|---------|------------|
| Disabled user not synced to IDaaS | User remains active in IDaaS after being disabled in Microsoft Entra ID | High | Ensure SCIM provisioning is configured to sync account status; verify enterprise app assignment |
| Deleted user still appears in IDaaS | User deleted in Microsoft Entra ID but still visible in IDaaS | Medium | Confirm user was removed from the enterprise application assignment, not just deleted from directory |
| Duplicate account name during provisioning | Account creation fails due to non-unique username | Medium | Use uniqueName attribute or ensure source system provides globally unique identifiers |
| User not created in IDaaS | New user in Microsoft Entra ID does not appear in IDaaS | High | Verify SCIM endpoint connectivity, provisioning scope, and required attribute mapping |
| Sync delay beyond expected window | Changes take longer than 40 minutes to reflect | Low | Check provisioning job status; understand default sync interval is up to 40 minutes |

## 问题详解 (Problem Details)

### Problem 1: Disabled User Status Not Synced to IDaaS

**症状 (Symptoms)**
- Behavior: A user disabled in Microsoft Entra ID remains in "Active" status in IDaaS
- Context: Occurs after disabling a user account in Microsoft Entra ID while using SCIM-based provisioning to IDaaS

**原因 (Root Cause)**
- Microsoft Entra ID only synchronizes user status changes (enable/disable) when the user is assigned to the enterprise application used for provisioning. If the user is disabled but still assigned, the `active` attribute in SCIM requests reflects the correct status. However, if provisioning is not properly configured to honor the `active` attribute, or if the user is unassigned before being disabled, the status change may not propagate.

**解决方案 (Solution)**
1. In Microsoft Entra ID, navigate to **Enterprise applications** > [Your IDaaS App] > **Users and groups**
2. Ensure the disabled user is still listed under assigned users (do not remove assignment solely to disable)
3. Confirm that the SCIM provisioning configuration includes mapping for the `active` attribute
4. In IDaaS console, verify that the identity provider configuration accepts and applies the `active` attribute from SCIM payloads

**验证 (Verification)**
- After reassigning (if needed) and waiting one sync cycle (up to 40 minutes), check the user’s status in IDaaS
- Expected behavior: User status in IDaaS matches the `active: false` state sent via SCIM

### Problem 2: Deleted User Still Appears in IDaaS

**症状 (Symptoms)**
- Behavior: A user deleted from Microsoft Entra ID directory still appears in IDaaS user list
- Context: User was deleted directly in Microsoft Entra ID without managing enterprise application assignment

**原因 (Root Cause)**
- Microsoft Entra ID does not send a SCIM delete request to IDaaS when a user is deleted from the directory unless the user was first unassigned from the provisioning enterprise application. Deletion in the directory alone does not trigger deprovisioning via SCIM. Only removal from the enterprise app assignment initiates the deprovisioning workflow.

**解决方案 (Solution)**
1. In Microsoft Entra ID, go to **Enterprise applications** > [Your IDaaS App] > **Users and groups**
2. If the user still appears in the assignment list, remove them explicitly
3. Wait for the next provisioning cycle (up to 40 minutes); Microsoft Entra ID will send a SCIM deactivate or delete request
4. Alternatively, if the user was already deleted from the directory, restore the user temporarily, assign them to the app, then immediately unassign to trigger deprovisioning

**验证 (Verification)**
- After unassignment and sync cycle, the user should be marked as deactivated or removed in IDaaS
- Check IDaaS audit logs for a SCIM `DELETE` or `PATCH` with `active: false` operation for the user

### Problem 3: Account Provisioning Fails Due to Duplicate Username

**症状 (Symptoms)**
- Error message: `Account with this username already exists`
- Behavior: New user provisioning fails even though the user is new in Microsoft Entra ID
- Context: Occurs when multiple users share the same username attribute value across different sources

**原因 (Root Cause)**
- IDaaS requires each application account to have a unique username within the same application. If the source system (e.g., Microsoft Entra ID) sends non-unique values for the mapped username attribute (e.g., `userName`), provisioning fails. IDaaS supports two methods: using a globally unique `uniqueName`, or ensuring the source provides distinct identifiers.

**解决方案 (Solution)**
1. In Microsoft Entra ID provisioning configuration, map the `userName` attribute to a guaranteed unique field such as `userPrincipalName` or `mail`
2. Alternatively, configure IDaaS to use the `uniqueName` attribute by ensuring the SCIM payload includes a `uniqueName` claim that is globally unique
3. If using custom mappings, validate that no two users share the same value for the target username attribute

```json
{
  "schemas": ["urn:ietf:params:scim:schemas:core:2.0:User"],
  "userName": "john.doe@example.com",
  "uniqueName": "a1b2c3d4-e5f6-7890-g1h2-i3j4k5l6m7n8"
}
```

**验证 (Verification)**
- Attempt to provision a test user with a known unique identifier
- Confirm in IDaaS console that the account is created without duplication errors
- Check SCIM request logs to ensure `userName` or `uniqueName` values are distinct

## 常见问题 (FAQ)

**Q: How long does it take for user changes in Microsoft Entra ID to sync to IDaaS?**
A: By default, Microsoft Entra ID performs provisioning syncs approximately every 40 minutes. Initial syncs or large changes may take longer. You can trigger an on-demand sync in the Microsoft Entra admin center under the provisioning tab of your enterprise application.

**Q: What permissions are required in Microsoft Entra ID to manage provisioning to IDaaS?**
A: You need to be a Global Administrator or Cloud Application Administrator in Microsoft Entra ID to configure and manage enterprise application provisioning settings, including attribute mappings and scoping filters.

**Q: Why doesn’t removing a user from Microsoft Entra ID delete them in IDaaS automatically?**
A: Deletion in the Microsoft Entra ID directory does not automatically trigger deprovisioning. The user must first be unassigned from the enterprise application used for provisioning. Only unassignment initiates the SCIM deprovisioning request to IDaaS.

**Q: How can I verify that SCIM provisioning is working correctly?**
A: In Microsoft Entra ID, go to your enterprise application > Provisioning > Review provisioning logs. Look for successful `Create`, `Update`, or `Delete` operations. In IDaaS, check audit logs for incoming SCIM requests and resulting user state changes.

**Q: Can I sync group memberships from Microsoft Entra ID to IDaaS via SCIM?**
A: Group synchronization support depends on the SCIM implementation. While user provisioning is fully supported, group sync requires explicit configuration and may not be enabled by default. Refer to your IDaaS documentation for group provisioning capabilities and required attribute mappings.