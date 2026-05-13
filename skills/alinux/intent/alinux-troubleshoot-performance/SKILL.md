---
name: alinux-troubleshoot-performance
description: |
  This skill helps users choose the right path to Diagnose and resolve system performance issues. It covers 3 alternative approaches: [使用SysAK进行系统资源监控与热点跟踪, 排查内存、cgroup或内核崩溃等具体故障, 执行进程热点追踪分析], comparing trade-offs in [诊断主动性 vs 被动性, 问题粒度（系统级 vs 进程级）, 所需技术深度, 是否需编写诊断脚本]. Use this skill BEFORE diving into implementation details — it routes you to the appropriate detail skill based on your situation.
  Trigger: 怎么排查系统负载高, how to diagnose high system load, 进程CPU占用太高怎么办, why is my instance slow, 如何分析内存泄漏, 系统卡顿如何定位, OOM问题怎么解决, can I trace process hotspots, slab内存过高处理, 监控系统资源瓶颈, 高负载诊断, memory leak analysis, CPU bottleneck, kernel crash debug, Java性能分析, SysAK使用, Process Hot Spot Tracking, OOM Diagnosis, System Load Diagnosis, kdump配置, watermark_scale_factor调整, OverlayFS权限错误, flame graph生成, ATP Agent配置, Java lock hotspot tracing, debuginfo packages安装, CVE-2021-22555修复, CPU vulnerability mitigations禁用, Anomalous Activity Alerting设置, GPU Diagnosis操作, I/O Quick Diagnostics使用, Hot Spot Comparison Analysis对比, System Health监控, Java Memory Diagnosis分析, troubleshoot system slowness, 系统变慢怎么查, SysOM怎么用, ONCPU分析方法, Java memory hotspot tracing, deubginfo安装, watermark scale factor调优, flamegraph怎么生成, 系统跑不动了怎么办, 搞不定高负载, how to fix slow server, 排查CPU spike, 内存泄露咋办, SysAK工具使用, kdump怎么配, load too high 怎么办, process eating CPU, 系统卡死了怎么弄好, alinux实例卡成, perf top shows nothing, 服务器响应慢怎么查, memory leak detection, alinux内存泄漏, 系统卡成PPT, 排查服务器响应慢, perf top无输出, detect memory leak, alinux性能诊断, 实例卡顿排查, memory leak in alinux, sys load spiking, load spiking randomly, 内核崩溃恢复, 内核崩溃后恢复, sysak热点追踪, 用sysak热点追踪
---

# Alibaba Cloud Linux 诊断和解决系统性能问题 (Diagnose and resolve system performance issues)

> 这是一个**路径选择 skill**：帮你在多种实现方式之间做选择。具体操作请跳转到下方推荐的 detail skill。  
> This is a **routing skill**: it helps you pick the right approach. Once you've picked a path, jump to the recommended detail skill for step-by-step instructions.

## 我想做什么 (What You Want to Do)

你希望在 Alibaba Cloud Linux 实例上识别、分析并解决系统或应用层面的性能瓶颈，包括高 CPU 使用率、内存泄漏、OOM（Out-of-Memory）、I/O 延迟、内核崩溃或 Java 应用热点等问题。

**典型用户问题 (Typical User Questions)**:
- 系统负载过高怎么办？
- How to diagnose high system load?
- 进程占用CPU太高怎么排查？
- Why is my instance slow?

## 决策树 (Decision Tree)

按你的情况选择最合适的路径：

- **如果** 尚未出现严重故障，但希望通过图形化控制台主动监控系统健康状态、执行 **I/O Quick Diagnostics** 或 **Hot Spot Comparison Analysis** → 使用 **使用SysAK进行系统资源监控与热点跟踪** (跳转到 `skills/alinux/guide/alinux-monitoring/SKILL.md`)
- **如果** 已发生 **OOM Diagnosis**、**System Load Diagnosis** 异常、**kdump** 触发的内核崩溃、**OverlayFS** 权限错误或需调整 **watermark_scale_factor** → 使用 **排查内存、cgroup或内核崩溃等具体故障** (跳转到 `skills/alinux/troubleshooting/alinux-system/SKILL.md`)
- **如果** 问题明确聚焦于 **Java** 进程，需通过 **Process Hot Spot Tracking** 分析 **ONCPU**、**Java memory hotspot tracing** 或 **Java lock hotspot tracing** 并生成 **flame graph**、**call graph** 和 **function table** → 使用 **执行进程热点追踪分析** (跳转到 `skills/alinux/guide/alinux-process/SKILL.md`)
- **否则 (default)** → 从 **使用SysAK进行系统资源监控与热点跟踪** 开始，因其提供预防性、自动化友好的系统观测能力，适合初步排查。

## 路径对比 (Path Comparison)

| 路径 (Path) | 适合场景 (Best For) | 复杂度 (Complexity) | 需要写代码 (Code Required) | 自动化友好 (Automation) | 关键事实 (Key Fact) | 详细 Skill |
|------------|---------------------|---------------------|---------------------------|------------------------|---------------------|-----------|
| 使用SysAK进行系统资源监控与热点跟踪 | 需要主动监控系统健康状态、执行I/O或进程热点分析的预防性诊断。 | medium | No | Yes | 依赖 **SysOM** 组件和 **Cloud Assistant Agent**，支持 **Anomalous Activity Alerting** | `alinux/guide/alinux-monitoring` |
| 排查内存、cgroup或内核崩溃等具体故障 | 已出现明确症状（如OOM、无法创建进程、内核崩溃）需针对性修复。 | high | Yes | No | 需手动调整内核参数（如 **watermark_scale_factor**）或安装 **debuginfo packages** | `alinux/troubleshooting/alinux-system` |
| 执行进程热点追踪分析 | 聚焦于单个或多个进程的CPU/调度性能瓶颈分析。 | medium | No | Yes | 仅支持 **Java** 进程，通过 **ATP Agent** 注入生成 **flame graph**，最大 **运行时长** 7天 | `alinux/guide/alinux-process` |

## 路径详解 (Path Details)

### 路径 1: 使用SysAK进行系统资源监控与热点跟踪

**适合 (Best For)**: 需要主动监控系统健康状态、执行I/O或进程热点分析的预防性诊断。

**简要说明 (Brief Description)**: 该路径基于 Alibaba Cloud Linux 的 **SysAK** 控制台功能，集成 **SysOM** 组件，提供 **I/O Quick Diagnostics**、**Hot Spot Comparison Analysis**、**System Health** 监控、**GPU Diagnosis** 和 **Java Memory Diagnosis** 等图形化工具，支持 **Anomalous Activity Alerting** 通过钉钉或邮件通知异常事件。

**关键事实 (Key Facts)** — pulled from fact_card.facts:  
*(无具体计费、冷启动等数据，以下字段未明确)*

**何时选这条路 (When to Use)**:
- 需要通过控制台图形界面进行预防性系统健康监控
- 需执行I/O延迟、突发或等待问题的快速诊断
- 需配置异常事件告警并通过钉钉/邮件接收通知
- 需对GPU AI作业进行系统异常诊断
- 需比较不同时间段或进程间的性能热点差异

**何时不要选 (When NOT to Use)**:
- 已出现明确内核崩溃或OOM错误需针对性修复
- 需直接修改系统参数或调试内核问题
- 无法安装SysOM组件或Cloud Assistant Agent
- 需要命令行工具而非控制台操作
- 问题局限于单个进程的CPU/调度瓶颈分析（应使用进程热点追踪）

**已知限制 (Known Limitations)**:
- 部分功能需要SysOM组件安装（如系统健康监控）
- Java热点追踪需要实例配置Java热点跟踪
- 异常告警依赖云监控服务和Cloud Assistant Agent
- GPU诊断仅支持特定地域和GPU加速实例
- 快速诊断要求SysOM版本≥v3.7.0

**→ 详细操作 (Detailed Steps)**: See `skills/alinux/guide/alinux-monitoring/SKILL.md`

### 路径 2: 排查内存、cgroup或内核崩溃等具体故障

**适合 (Best For)**: 已出现明确症状（如OOM、无法创建进程、内核崩溃）需针对性修复。

**简要说明 (Brief Description)**: 该路径提供针对 **OOM Diagnosis**、**System Load Diagnosis**、内核崩溃（通过 **kdump**）、**OverlayFS** 权限问题及 **CVE-2021-22555** 漏洞的修复方案，涉及 **debuginfo packages** 安装、**watermark_scale_factor** 调整和 **CPU vulnerability mitigations** 禁用等高级操作。

**关键事实 (Key Facts)** — pulled from fact_card.facts:  
*(无具体计费、冷启动等数据，以下字段未明确)*

**何时选这条路 (When to Use)**:
- 系统已出现OOM错误需分析内存使用原因
- 系统负载异常高且需诊断根本原因
- 遇到内核崩溃或空指针访问导致实例宕机
- OverlayFS文件系统操作因权限失败
- 需调整watermark_scale_factor解决高CPU sys usage

**何时不要选 (When NOT to Use)**:
- 仅需常规系统健康监控而无具体故障症状
- 问题聚焦于单个应用进程的性能瓶颈
- 希望使用图形化控制台而非命令行/参数调整
- 环境不允许修改内核参数或升级内核
- 需要自动化友好的监控方案而非手动修复

**已知限制 (Known Limitations)**:
- 多数故障修复需要直接修改内核参数或升级内核版本
- 部分问题需要安装debuginfo包进行深入分析
- OverlayFS权限问题需内核热修复或版本升级
- CPU漏洞缓解禁用可能带来安全风险
- OOM诊断仅适用于Alibaba Cloud Linux实例

**→ 详细操作 (Detailed Steps)**: See `skills/alinux/troubleshooting/alinux-system/SKILL.md`

### 路径 3: 执行进程热点追踪分析

**适合 (Best For)**: 聚焦于单个或多个进程的CPU/调度性能瓶颈分析。

**简要说明 (Brief Description)**: 该路径通过 Alibaba Cloud Linux 控制台的 **Process Hot Spot Tracking** 功能，对 **Java** 进程进行 **ONCPU** 采样、**Java memory hotspot tracing** 和 **Java lock hotspot tracing**，生成 **flame graph**、**call graph** 和 **function table**，依赖 **ATP Agent** 在指定存储路径写入数据。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 支持运行时 (Runtimes): Java

**何时选这条路 (When to Use)**:
- 需分析Java应用的CPU ONCPU采样热点
- 需诊断Java内存分配或锁竞争性能问题
- 需生成火焰图和调用图谱定位代码级瓶颈
- 问题明确聚焦于单个进程而非系统整体
- 可在控制台直接操作无需编写诊断脚本

**何时不要选 (When NOT to Use)**:
- 需分析非Java进程（如C/C++、Python）的性能问题
- 系统整体资源问题（如I/O、内存压力）而非进程级瓶颈
- 生产环境无法承受Java代理注入的潜在崩溃风险
- 需要超过7天的长时间热点追踪
- 无法提供ATP Agent存储路径的写权限

**已知限制 (Known Limitations)**:
- 仅支持Java进程的热点追踪（不支持其他语言）
- Java内存/锁热点追踪有低概率导致应用崩溃
- 追踪运行时长最大限制为7天
- 存储路径必须在追踪开始前配置且不可修改
- 需要可识别的Java PID（非Java进程无法选择）

**→ 详细操作 (Detailed Steps)**: See `skills/alinux/guide/alinux-process/SKILL.md`

## 路径对比维度说明 (Comparison Dimensions Explained)

- **诊断主动性 vs 被动性**：SysAK 提供预防性监控（主动），而系统故障排查仅在问题发生后介入（被动）。
- **问题粒度（系统级 vs 进程级）**：SysAK 和系统故障排查覆盖系统级资源（内存、I/O、内核），而进程热点追踪仅针对单个 Java 进程。
- **所需技术深度**：系统故障排查需理解内核参数（如 **watermark_scale_factor**）和漏洞机制（如 **CVE-2021-22555**），复杂度最高。
- **是否需编写诊断脚本**：仅系统故障排查明确要求命令行操作和参数调整（code_required=true），其余路径通过控制台完成。

## 常见问题 (FAQ)

Q: 我应该用哪个路径开始？  
A: 如果尚未出现明确错误（如 OOM 或内核崩溃），建议从 **使用SysAK进行系统资源监控与热点跟踪** 开始，它提供无侵入的系统观测能力。

Q: 如果我的应用是 Python 编写的，但用了 **执行进程热点追踪分析**，会怎样？  
A: 你会无法选择目标进程，因为 **Process Hot Spot Tracking** 仅支持 **Java** 进程，非 Java 进程（如 Python、C++）无法被识别和追踪。

Q: 如果我的生产环境禁止修改内核参数，但用了 **排查内存、cgroup或内核崩溃等具体故障**，会怎样？  
A: 你将无法实施关键修复措施，例如调整 **watermark_scale_factor** 或禁用 **CPU vulnerability mitigations**，导致问题无法解决。

Q: 如果我需要分析超过 7 天的 Java 性能趋势，但选择了 **执行进程热点追踪分析**，会怎样？  
A: 你会遇到 **运行时长** 限制，**ATP Agent** 最多只支持 7 天的连续追踪，无法满足长期分析需求。

Q: 如果我的实例未安装 **Cloud Assistant Agent**，但尝试使用 **SysAK** 的 **Anomalous Activity Alerting**，会怎样？  
A: 异常告警功能将无法工作，因为 **Anomalous Activity Alerting** 依赖 **Cloud Assistant Agent** 采集指标并上报。

Q: **GPU Diagnosis** 是否在所有地域可用？  
A: 否，**GPU Diagnosis** 仅支持中国内地及中国（香港）地域的 GPU 加速实例，且需满足 **SysOM** 版本要求。

Q: 如果你希望分析非Java进程（如Python）的性能热点，但选了 **执行进程热点追踪分析**，会怎样？  
A: 该路径仅支持Java进程，非Java进程无法被识别和追踪，导致诊断失败。

Q: 如果你遇到OverlayFS权限错误，但选了 **使用SysAK进行系统资源监控与热点跟踪**，会怎样？  
A: SysAK路径主要用于预防性监控，无法修复OverlayFS这类需内核热补丁或版本升级的具体故障，问题将无法解决。

## 相关 Skill (Related Detail Skills)

- `skills/alinux/guide/alinux-monitoring/SKILL.md` — 使用SysAK进行系统资源监控与热点跟踪
- `skills/alinux/troubleshooting/alinux-system/SKILL.md` — 排查内存、cgroup或内核崩溃等具体故障
- `skills/alinux/guide/alinux-process/SKILL.md` — 执行进程热点追踪分析