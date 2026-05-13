---
name: airec-instance_management-troubleshooting
description: |
  This troubleshooting guide helps users diagnose and resolve common issues in AIRec instance management, including deployment failures, services not reaching desired states, and installation progress stalls. It covers error messages like resource conflicts, dependency failures, rolling task errors, and installation hangs at specific percentages. Solutions include checking cluster operation logs, verifying server role status, validating network and disk configurations, and resolving ownership or version mismatches.
  Trigger: error,错误,troubleshoot,排查,diagnose,诊断,failure,失败,FAQ,问题,OPS issue,deployment error,service failure,status check,timeout,network timeout,permission denied,rollback,installation stuck,percentage hang,disk space,dependency error,desired state not reached,rolling task failed
---

# AIRec 实例管理 (Instance Management) Troubleshooting Guide

## 问题索引 (Problem Index)

| 问题 | 症状 | 严重程度 | 解决方案概要 |
|------|------|---------|------------|
| Deployment fails due to resource ownership conflict | `CheckOwner failed, because dns type resource[...] newOwner[...] != oldOwner[...]` | High | Reconcile resource ownership or reassign DNS resource to correct cluster/service |
| Service fails to reach desired state | Service instance shows warning/error in console; rolling task failed | High | Use console to inspect cluster job logs, service instance details, and server role status |
| Installation progress stalls at specific percentage | "Installation progress stops at 16%", "35%", "82%", "85%", or "92%" | Medium | Check diskless system connectivity, IP assignment, hard drive health, or restart PXE |
| Dependency assurance failure during upgrade | `Dependency Assure: AssureServerRole SRDependency of [...] failed` | High | Verify dependent server role is healthy and in good state on target machine |
| Post-check failure after deployment | `PostCheckDetail: ExitedCode is 1` | Medium | Review post-check script output and fix underlying configuration or runtime issue |

## 问题详解 (Problem Details)

### Problem 1: Resource Ownership Conflict During Deployment

**症状 (Symptoms)**
- Error message: `PrepareResource failed, new resource Invalid check failed, service[serviceA] serverRole[serverroleA#] app[appA] resourceID[dns.tjv3yaochi] detail: CheckOwner failed, because dns type resource[dns.tjv3yaochi] newOwner[ClusterA.serviceA.serverroleA.appA.dns] != oldOwner[ClusterB.serviceB.serverroleB.appB.dns]`
- Behavior: Deployment fails during resource preparation phase
- Context: Occurs when redeploying or migrating services that share DNS or other global resources

**原因 (Root Cause)**
- The DNS (or similar) resource is already claimed by another cluster/service instance
- The system enforces strict ownership to prevent accidental overwrites or conflicts

**解决方案 (Solution)**
1. Identify the conflicting resource from the error message (`dns.tjv3yaochi` in this example)
2. Determine whether the old owner (`ClusterB.serviceB...`) still requires this resource:
   - If no longer needed, release it via the Apsara Infrastructure Management Framework console
   - If still active, coordinate with the owning team to reassign or create a new resource
3. In the deployment configuration, either:
   - Assign a new unique DNS resource ID, or
   - Explicitly transfer ownership through approved operational procedures

**验证 (Verification)**
- Rerun the deployment task
- Confirm the error no longer appears in operation logs
- Verify the service instance reaches "Running" state in the console

### Problem 2: Service Fails to Reach Desired State

**症状 (Symptoms)**
- Error message: `sr[serviceNameA.serverroleNameA#]'s rolling failed because resource process failed` or general service status mismatch
- Behavior: Service instance shows red warning icon; rolling update halts
- Context: After deployment or upgrade, one or more machines do not achieve expected configuration

**原因 (Root Cause)**
- Underlying issues such as failed dependencies, misconfigured parameters, or machine-level failures
- The system cannot reconcile current state with target version

**解决方案 (Solution)**
1. Log on to the [Apsara Infrastructure Management Framework console](https://ais.console.aliyun.com)
2. Navigate to **Operations > Cluster Operations**
3. Click the cluster name to open the **Cluster Dashboard**
4. From the **Operation Menu** dropdown, select **Operation Logs** to review recent job failures
5. In the **Service Instances** section, locate the problematic service and click **Details**
6. On the **Service Instance Information Dashboard**, go to **Server Role List**
7. For any machine not in desired state, click **Details** in the Actions column
8. In the **Machine Information** section, note:
   - Target version vs. current version
   - Error message (if any)
   - Service state (e.g., "Starting", "Failed", "Running")
9. Based on findings:
   - If dependency-related, ensure prerequisite services are healthy
   - If configuration-related, correct parameters and retry deployment
   - If machine-specific, consider replacing the faulty machine

**验证 (Verification)**
- After applying fixes, monitor the service instance status
- Expected behavior: green checkmark and "Running" state across all machines
- Confirm target version matches deployed version in Machine Information

### Problem 3: Installation Progress Stalls at Specific Percentage

**症状 (Symptoms)**
- Error message: `Installation progress stops at 16%`, `35%`, `82%`, `85%`, or `92%`
- Behavior: Installation appears frozen; no further progress for extended period
- Context: During initial system provisioning or diskless node setup

**原因 (Root Cause)**
- Different percentages indicate distinct failure points:
  - **16%**: Network or PXE boot issue
  - **35% / 82%**: Hard drive failure or I/O error
  - **85% / 92%**: DNS API or final configuration step failure

**解决方案 (Solution)**
1. **For stalls at 16%**:
   - Verify physical network connections to the diskless system
   - Ensure DHCP/PXE services are reachable
   - Restart PXE boot process

2. **For stalls at 35% or 82%**:
   - Log on to the diskless system (via serial console or out-of-band access)
   - Run the following command to check for disk errors:
     ```bash
     dmesg | grep -i error
     ```
   - Replace faulty hard drive if errors are reported

3. **For stalls at 85% or 92%**:
   - Validate DNS API connectivity and correctness
   - Ensure domain records and service endpoints are properly configured

4. **General check**:
   - Confirm assigned IP address matches expected network segment
   - Validate no IP conflict exists

**验证 (Verification)**
- Restart installation process after applying fix
- Monitor progress beyond the previously stuck percentage
- Successful completion shows "Installation completed" status

### Problem 4: Dependency Assurance Failure During Upgrade

**症状 (Symptoms)**
- Error message: `fail to update target version for ****#, because sysenv state of not done, details: Dependency Assure: AssureServerRole SRDependency of serviceNameA.serverroleNameA# failed, err: Dependency IsSRReady: serverrole state of serviceNameB.serverroleNameB # on kvm** is not good`
- Behavior: Cluster upgrade task fails before completing
- Context: Upgrading a service that depends on another server role

**原因 (Root Cause)**
- The dependent server role (`serviceNameB.serverroleNameB`) is not in a healthy ("good") state on the specified machine (`kvm**`)
- The upgrade process requires all dependencies to be ready before proceeding

**解决方案 (Solution)**
1. Identify the dependent service from the error (`serviceNameB.serverroleNameB`)
2. Follow the steps in **Problem 2** to inspect its deployment status
3. Resolve any issues with the dependent service (e.g., restart failed processes, fix config)
4. Once the dependent server role shows "Running" and "Good" state, retry the original upgrade task

**验证 (Verification)**
- Rerun the cluster upgrade task
- Confirm it progresses past the dependency check phase
- Final status should show "The upgrade result of a cluster upgrade task is successful"

### Problem 5: Post-Check Failure After Deployment

**症状 (Symptoms)**
- Error message: `PostCheckDetail: ExitedCode is 1`
- Behavior: Deployment completes but marks as failed due to post-check script
- Context: Occurs after resource provisioning and service startup

**原因 (Root Cause)**
- Custom or built-in post-deployment validation script returned non-zero exit code
- Common causes: service not listening on expected port, missing files, or failed health probe

**解决方案 (Solution)**
1. Access the operation logs for the deployment job (via **Operations > Operation Logs**)
2. Locate the full output of the post-check script
3. Identify the specific failing condition (e.g., `curl localhost:8080/health` returns 503)
4. Fix the underlying issue:
   - Adjust service configuration
   - Ensure required ports are open
   - Validate data dependencies are loaded
5. Optionally, temporarily disable post-check (if allowed by policy) for debugging

**验证 (Verification)**
- Rerun deployment with corrected configuration
- Confirm post-check exits with code 0
- Service should be marked as successfully deployed

## 常见问题 (FAQ)

**Q: How do I check if an AIRec service has reached its desired state?**  
A: Log in to the Apsara Infrastructure Management Framework console, navigate to Operations > Cluster Operations, select your cluster, and review the Service Instances section. A green checkmark and "Running" status indicate the desired state has been achieved.

**Q: What permissions are required to troubleshoot instance management issues?**  
A: You need permissions to view cluster operation logs, access service instance details, and inspect server role deployment status in the Apsara Infrastructure Management Framework console. Typically, this requires at least read access to operations and deployment modules.

**Q: Where can I find detailed error logs for a failed deployment?**  
A: Go to the Apsara Infrastructure Management Framework console, open the cluster dashboard, and select Operation Logs from the Operation Menu dropdown. Failed jobs will show detailed error messages, including post-check output and dependency failures.

**Q: What should I do if installation is stuck and I can't access the machine?**  
A: Use out-of-band management (e.g., IPMI or serial console) to access the diskless system. Run `dmesg | grep -i error` to check for hardware issues, verify network connectivity, and confirm correct IP assignment. Restarting PXE often resolves transient boot issues.

**Q: How can I verify that a resource conflict has been resolved?**  
A: After reassigning or releasing the conflicting resource (e.g., DNS entry), attempt to redeploy the service. Successful deployment without the `CheckOwner failed` error and a "Running" service status confirm resolution.