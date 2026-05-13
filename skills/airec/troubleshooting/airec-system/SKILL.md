---
name: airec-system
description: |
  This troubleshooting guide helps users diagnose and resolve common issues encountered during AIRec system and API deployment. It covers deployment failures, initialization errors, API publishing problems, timeout scenarios, configuration drift, and service readiness checks. The guide includes symptom identification, root cause analysis, step-by-step solutions, verification methods, and answers to frequently asked questions. Use this guide when you encounter errors during bootstrap, provisioning, endpoint activation, or state reconciliation in AIRec deployments.
  Trigger: problem,troubleshoot,error,错误,排查,FAQ,诊断,failure,hang,timeout,rollback,logs,readiness,provisioning,initialization,bootstrap,configuration drift,desired state,reconciliation,API deployment,system deployment,报错,故障,失败,问题
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [排查AIRec部署失败问题](../../intent/airec-troubleshoot-failure/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# AIRec 部署 (Deployment) Troubleshooting Guide

## 问题索引 (Problem Index)

| 问题 | 症状 | 严重程度 | 解决方案概要 |
|------|------|---------|------------|
| Deployment Failure During Bootstrap | Error message: `Error during cloud product deployment` | High | Check ASI service logs for detailed error context |
| API Endpoint Not Activating | API remains in "Pending" or "Inactive" state after publishing | Medium | Verify service readiness and reconcile desired state |
| Deployment Hang or Timeout | Deployment process stalls indefinitely or exceeds timeout threshold | Medium | Increase timeout settings and inspect infrastructure provisioning logs |

## 问题详解 (Problem Details)

### Problem 1: Deployment Failure During Bootstrap

**症状 (Symptoms)**
- Error message: `Error during cloud product deployment`
- Behavior: Deployment pipeline terminates early; no service endpoint is created
- Context: Occurs during initial system setup or CI/CD-triggered deployment

**原因 (Root Cause)**
- Underlying infrastructure provisioning failed due to missing dependencies, insufficient permissions, or misconfigured parameters
- The ASI (AI Service Infrastructure) component could not initialize properly, often reflected in internal service logs

**解决方案 (Solution)**
1. Locate and inspect the primary diagnostic logs:
   ```bash
   cat ASI/asi/logs/asi_service.log
   ```
2. Also check the secondary log file for additional context:
   ```bash
   cat ASI/asi/asi_service/logs/asi.log
   ```
3. Search for stack traces or explicit failure reasons near the timestamp of the deployment attempt
4. If permission-related errors are found (e.g., denied resource access), ensure the deployment role has required privileges for AIRec resource creation
5. If configuration values are invalid (e.g., unsupported region or instance type), correct the deployment manifest or template

**验证 (Verification)**
- Re-run the deployment command after applying fixes
- Confirm that both log files show successful initialization messages without `ERROR` or `FATAL` entries
- Expected behavior: Deployment completes with status "Succeeded" and service endpoint becomes active

### Problem 2: API Endpoint Not Activating

**症状 (Symptoms)**
- Behavior: Published API remains in "Pending" or "Inactive" state in the console
- Context: After successful deployment command execution, the API is not reachable

**原因 (Root Cause)**
- The system’s desired state (published API) has not been reconciled with the actual runtime state
- Backend service may not be ready to accept traffic due to delayed initialization or health check failures

**解决方案 (Solution)**
1. Check the current deployment status via the management console under **AIRec > Deployments > [Your Deployment]**
2. Verify that the underlying AIRec instance is in "Running" state
3. If the instance is running but API is still inactive, trigger a manual state reconciliation:
   ```bash
   # Using CLI (example)
   aliyun airec ReconcileDeployment --InstanceId your-instance-id --DeploymentId your-deployment-id
   ```
4. Ensure the API version matches the deployed model version and routing rules are correctly configured

**验证 (Verification)**
- Refresh the API status in the console — it should transition to "Active"
- Test the endpoint with a sample request:
  ```bash
  curl -X POST https://your-api-endpoint.example.com/predict -H "Content-Type: application/json" -d '{"user_id": "test"}'
  ```
- Expected response: HTTP 200 with valid prediction output

### Problem 3: Deployment Hang or Timeout

**症状 (Symptoms)**
- Behavior: Deployment process does not complete within expected time (e.g., >10 minutes)
- Context: Common in environments with network restrictions or during large-scale resource provisioning

**原因 (Root Cause)**
- Default timeout thresholds are too low for complex deployments
- Network latency or firewall rules block communication between control plane and worker nodes
- Resource quotas are exhausted, causing provisioning to stall

**解决方案 (Solution)**
1. Increase the deployment timeout in your CI/CD pipeline or CLI configuration:
   ```json
   {
     "timeoutInSeconds": 1200
   }
   ```
2. Check account-level resource quotas in the **Quotas Console** for AIRec-related services
3. Validate network connectivity between the deployment environment and AIRec backend services (e.g., VPC peering, security group rules)
4. If using private endpoints, ensure DNS resolution is correctly configured

**验证 (Verification)**
- Monitor deployment progress in real time via logs or console
- Deployment should complete within the new timeout window
- Final status should be "Succeeded" with all resources marked as "Ready"

## 常见问题 (FAQ)

**Q: Where can I find logs for AIRec deployment errors?**  
A: Deployment error logs are located in two primary files: `ASI/asi/logs/asi_service.log` and `ASI/asi/asi_service/logs/asi.log`. These contain detailed diagnostics for bootstrap and provisioning failures.

**Q: How do I check if my AIRec deployment is healthy?**  
A: Verify that the instance status is "Running" in the console, the API endpoint is "Active", and recent requests return successful responses. Additionally, inspect logs for absence of ERROR-level messages.

**Q: What permissions are required to deploy an AIRec system?**  
A: The deployment identity must have permissions to create and manage AIRec instances, configure APIs, manage VPC resources (if applicable), and write to associated logging and monitoring services. Refer to the AIRec RAM policy documentation for exact actions.

**Q: How can I enable debug-level logging during deployment?**  
A: Set the environment variable `LOG_LEVEL=DEBUG` in your deployment configuration or CI/CD job. This increases verbosity in `asi_service.log` and aids in diagnosing subtle initialization issues.

**Q: What should I do if a deployment fails and leaves resources in an inconsistent state?**  
A: Use the built-in rollback mechanism by redeploying the last known good version. Avoid manual deletion of partial resources unless instructed by support, as this may cause configuration drift.