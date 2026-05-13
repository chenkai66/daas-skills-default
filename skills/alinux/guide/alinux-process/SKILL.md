---
name: alinux-process
description: |
  This guide covers step-by-step console operations for Alibaba Cloud Linux Process Analysis, specifically focusing on Process Hotspot Tracing. It explains how to navigate to the feature, configure Java hotspot tracing, select instances and PIDs, set storage paths, define runtime duration, choose hotspot types (ONCPU, memory, lock), and execute tracing. The guide is intended for developers and system administrators using the web console to identify performance bottlenecks via flame graphs, function tables, and call graphs.
  Trigger: 控制台,console,操作,界面,管理台,dashboard,页面,进程,热点,追踪,分析,process,hotspot,tracing,performance,bottleneck,flame graph,call graph,function table,ONCPU,Java,内存,锁
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [诊断和解决系统性能问题](../../intent/alinux-troubleshoot-performance/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# Alibaba Cloud Linux 进程分析 (Process Analysis) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 进程热点追踪 (Process Hotspot Tracing) | 系统观测 > 进程热点追踪 | 实例ID选择, PID选择为Java | Perform hotspot tracing on a Java process to generate flame graphs and call graphs for performance bottleneck analysis |

## 操作步骤

### 进程热点追踪 (Process Hotspot Tracing)

**Navigation**: Console > 系统观测 > 进程热点追踪

**Prerequisites**:
- An Alibaba Cloud ECS instance running Alibaba Cloud Linux is available
- A Java process is running on the target instance (PID must be identifiable as Java)

**Steps**:

1. Navigate to the **系统观测** menu in the left navigation panel and click it to expand.
   - Element: **系统观测** (menu) — left navigation panel

2. Click the **执行热点追踪** button in the main operation area to start a new tracing session.
   - Element: **执行热点追踪** (button) — operation area

3. In the configuration dialog that appears, click the **配置Java热点追踪** button to begin Java-specific setup.
   - Element: **配置Java热点追踪** (button) — operation area
   - Notes: This feature has a low probability of causing application crashes; use with caution in production environments.

4. Select the target ECS instance from the **实例** dropdown.
   - Element: **实例** (dropdown) — configuration interface

5. Choose a Java process from the **PID** dropdown.
   - Element: **PID** (dropdown) — configuration interface

6. (Optional) Enable advanced Java tracing by checking the **开启Java内存/锁热点追踪功能** checkbox.
   - Element: **开启Java内存/锁热点追踪功能** (checkbox) — configuration interface

7. Enter a valid directory path in the **设置存储路径** field where ATP Agent and collected data will be stored.
   - Element: **设置存储路径** (text_input) — configuration interface
   - Notes: Ensure the user process has write permissions to this path.

8. Specify the **运行时长** for the tracing session (maximum 7 days).
   - Element: **运行时长** (text_input) — configuration interface
   - Notes: Value must be within allowed limits; exceeding 7 days will cause failure.

9. Select the desired **热点类型** from the dropdown: ONCPU, 内存, or 锁.
   - Element: **热点类型** (dropdown) — configuration interface

10. Choose a **时间范围** for historical data analysis if applicable.
    - Element: **时间范围** (dropdown) — configuration interface

11. Click the **执行热点追踪** button to start the tracing process.
    - Element: **执行热点追踪** (button) — configuration interface
    - Notes: After clicking, wait for the success confirmation message. Results including flame graphs, function tables, and call graphs will be generated and displayed upon completion.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| 实例 | dropdown | Yes | — | Select the ECS instance to analyze |
| PID | dropdown | Yes | — | Select the Java process ID to trace |
| 内存/锁热点追踪 | checkbox | No | — | Enable Java memory or lock hotspot tracing |
| 设置存储路径 | text_input | Yes | — | Directory to store ATP Agent and collected hotspot data; must be accessible by the user process |
| 运行时长 | text_input | Yes | — | Duration of Java memory/lock hotspot tracing (max 7 days) |
| 热点类型 | dropdown | Yes | ONCPU, 内存, 锁 | Type of hotspot to trace: ONCPU sampling, memory allocation, or lock contention |

## 常见问题

Q: Where can I find the Process Hotspot Tracing feature in the console?
A: Navigate to System Observation (系统观测) in the left-side menu of the ECS console, then select Process Hotspot Tracing (进程热点追踪).

Q: What should I do if the PID dropdown doesn’t show any Java processes?
A: Ensure a Java application is actively running on the selected ECS instance. The process must be detectable by the system’s process monitor.

Q: Can I change the storage path after starting a tracing session?
A: No, the storage path must be configured before executing the trace and cannot be modified once the session starts.

Q: Why is there a warning about application crashes when enabling Java memory/lock tracing?
A: The Java agent used for deep memory and lock analysis injects bytecode into the running JVM, which—though rare—can destabilize certain applications. Test in non-production environments first.

Q: How long does it take to generate flame graphs and call graphs after tracing completes?
A: Generation is typically immediate after data collection finishes, but may take a few seconds depending on data volume. Refresh the results panel if not visible right away.