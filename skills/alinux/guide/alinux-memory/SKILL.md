---
name: alinux-memory
description: |
  This guide covers console-based memory management operations for Alibaba Cloud Linux, focusing on using the Memory Panoramic Analysis feature to diagnose high memory consumption. It includes step-by-step instructions for navigating the ECS console, configuring diagnostic parameters, and viewing memory usage reports broken down by system memory, application memory, file cache, shared memory cache, JVM memory, and JNI memory. The guide supports both Node Diagnosis and Pod Diagnosis modes and requires compatible Linux distributions on x86 or ARM architectures with OpenJDK 1.8+.
  Trigger: 控制台,console,操作,界面,管理台,dashboard,页面,内存,全景分析,诊断,使用,OOM,slab,Memcg,memory,panorama,analysis,diagnosis,ECS,instance,report
---

# Alibaba Cloud Linux 内存管理 (Memory Management) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 诊断内存使用 (Diagnose Memory Usage) | Console > System Diagnosis > Memory Diagnosis > Memory Panorama | Supported operating systems: x86 and ARM architectures with specific Linux distributions; OpenJDK 1.8 or later versions | Perform memory panoramic analysis to identify sources of high memory consumption |

## 操作步骤

### 诊断内存使用 (Diagnose Memory Usage)

**Navigation**: Console > System Diagnosis > Memory Diagnosis > Memory Panorama

**Prerequisites**:
- Supported operating systems: x86 and ARM architectures with specific Linux distributions
- OpenJDK 1.8 or later versions

**Steps**:

1. Click on **System Diagnosis** in the left-side navigation pane  
   - Element: **System Diagnosis** (link) — left-side navigation pane  
   - Notes: Ensure you are in the correct region where your instance is deployed

2. Select **Memory Diagnosis** from the **Diagnostic Type** drop-down list  
   - Element: **Diagnostic Type** (dropdown) — main content area  

3. Select **Memory Panorama** from the **Diagnostic Item** drop-down list  
   - Element: **Diagnostic Item** (dropdown) — main content area  

4. Configure diagnostic parameters including **Instance ID**, **Diagnosis Mode**, and optional fields like **Cluster ID**, **Duration**, or **Process ID (PID)**  
   - Element: **Instance ID** (text_input) — main content area  
   - Element: **Diagnosis Mode** (dropdown) — main content area  
   - Notes: If **Pod Diagnosis** is selected, **Cluster ID** becomes relevant; **Duration** applies only to application memory profiling

5. Click **Run Diagnosis** to start the analysis  
   - Element: **Run Diagnosis** (button) — main content area  
   - Notes: The system scans the current memory state; this may take a few seconds

6. After the diagnosis completes, locate the record in the **Diagnostic Records** section and click **View Report** in the Actions column  
   - Element: **View Report** (link) — Diagnostic Records section  
   - Notes: The report displays memory usage breakdowns as pie charts and rankings for system memory, application memory, file cache, shared memory cache, JVM memory, and JNI memory

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Diagnostic Type | dropdown | Yes | Memory Diagnosis | Select the type of diagnosis to perform |
| Diagnostic Item | dropdown | Yes | Memory Panorama | Select the specific diagnostic item to analyze |
| Instance ID | text_input | Yes | — | Enter the ID of the instance to diagnose |
| Diagnosis Mode | dropdown | Yes | Node Diagnosis, Pod Diagnosis | Select the mode of diagnosis (node or pod) |
| Cluster ID | text_input | No | — | Enter the ID of the cluster for pod diagnosis |
| Duration | number_input | No | — | Set the application memory profiling duration in minutes |
| Process ID (PID) | text_input | No | — | Enter the process ID (PID) to profile a specific process |

## 常见问题

Q: Where can I find the Memory Panoramic Analysis feature in the console?
A: Navigate to the ECS console, then go to System Diagnosis > Memory Diagnosis > Memory Panorama in the left-side menu.

Q: What happens if I leave the Duration field empty during diagnosis?
A: If Duration is not specified, the system uses a default profiling period for application memory analysis; it only applies when profiling Java applications with JVM memory tracking.

Q: Can I run Memory Panorama on any ECS instance?
A: No, the instance must run a supported Linux distribution on x86 or ARM architecture and have OpenJDK 1.8 or later installed for full JVM/JNI memory analysis.

Q: Do I need special permissions to run a memory diagnosis?
A: Yes, your RAM user must have permissions for ecs:DescribeInstances and ecs:RunSystemEventOperations to access and execute diagnostics.

Q: Is it possible to diagnose memory usage for a specific process?
A: Yes, by entering the Process ID (PID) in the optional field, the diagnosis will focus on that specific process’s memory footprint.