---
name: alinux-configure-compliance
description: |
  This skill helps users choose the right path to configure system security policies and compliance baselines. It covers 2 alternative approaches: [配置MLPS 2.0基线、CVE订阅与机密容器, 处理内核完整性检查等安全相关错误], comparing trade-offs in [配置 vs 故障修复, 合规驱动 vs 问题驱动, 是否涉及硬件级安全（如TDX）]. Use this skill BEFORE diving into implementation details — it routes you to the appropriate detail skill based on your situation.
  Trigger: 怎么配置等保三级, how to set up MLPS 2.0 Level 3, 配置安全基线, deploy confidential container, CVE订阅, 订阅安全公告, integrity error fix, 内核完整性报错, 安全合规配置, security compliance setup, MLPS 2.0 baseline, Baseline Check in Security Center, CVE announcement via RSS feed, Alibaba Cloud Linux 3.2104 LTS TDX, integrity: Unable to open file, x509_ima.der missing, IMA EVM warning, suppress dmesg integrity log, grub2-mkconfig for security, rsyslog filter kernel log, 配置Risk Governance策略, Policy Management in Security Center, 机密计算部署, 远程证明启用, 等保合规检查, 安全中心基线扫描, 如何处理(-2)错误, ENOENT integrity log, x509_evm.der not found, apply security policy, set compliance rules, how to meet MLPS Level 3, 怎么设置安全基线, can I deploy confidential container, Security Center Baseline Check, Risk Governance setup, deploye confidential container, 等保三级咋配, 搞安全合规, 弄好远程证明, enable IMA EVM, fix x509_ima.der error, 用Security Center做基线, MLPS 2.0 合规配置, confidential computing deploy, integrity log suppress, 安全基线怎么弄, how to enable remote attestation, remote attestation supported, is remote attestation supported, remote attestation available, does it support remote attestation, support remote attestation, remote attestation enabled, enable remote attestation, attestation supported, remote attestation capability
---

# Alibaba Cloud Linux 配置系统安全策略与合规基线 (Configure system security policies and compliance baselines)

> 这是一个**路径选择 skill**：帮你在多种实现方式之间做选择。具体操作请跳转到下方推荐的 detail skill。  
> This is a **routing skill**: it helps you pick the right approach. Once you've picked a path, jump to the recommended detail skill for step-by-step instructions.

## 我想做什么 (What You Want to Do)

你希望在 Alibaba Cloud Linux 上满足中国网络安全等级保护（等保）要求、订阅 CVE 安全公告，或部署基于硬件的机密计算环境；或者你已启用安全功能但遇到内核日志中的完整性检查警告需要诊断。

**典型用户问题 (Typical User Questions)**:
- 如何满足等保三级要求？
- 怎样执行安全更新？
- 内核完整性检查报错怎么处理？

## 决策树 (Decision Tree)

按你的情况选择最合适的路径：

- **如果** 你需要配置 **MLPS 2.0 Level 3** 合规基线、通过 **RSS feed** 订阅 **CVE announcement**，或在 **Alibaba Cloud Linux 3.2104 LTS** 上部署 **TDX confidential computing instance** → 使用 配置MLPS 2.0基线、CVE订阅与机密容器 (跳转到 `skills/alinux/guide/alinux-security/SKILL.md`)
- **如果** 你在 **dmesg** 或 **/var/log/messages** 中看到 **"integrity: Unable to open file: /etc/keys/x509_ima.der (-2)"** 类似的 **IMA/EVM** 警告 → 使用 处理内核完整性检查等安全相关错误 (跳转到 `skills/alinux/troubleshooting/alinux-system-security/SKILL.md`)
- **否则 (default)** → 如果你尚未启用任何安全策略且目标是合规或预防性加固，优先选择 **配置MLPS 2.0基线、CVE订阅与机密容器**，因为它提供主动防护和标准化基线。

## 路径对比 (Path Comparison)

| 路径 (Path) | 适合场景 (Best For) | 复杂度 (Complexity) | 需要写代码 (Code Required) | 自动化友好 (Automation) | 关键事实 (Key Fact) | 详细 Skill |
|------------|---------------------|---------------------|---------------------------|------------------------|---------------------|-----------|
| 配置MLPS 2.0基线、CVE订阅与机密容器 | 需要满足等保合规、启用远程证明或部署机密计算环境的用户。 | medium | No | Yes | 仅支持 **TDX confidential computing instance** 和 **Alibaba Cloud Linux 3.2104 LTS 64-bit** with Confidential VM option | `alinux/guide/alinux-security` |
| 处理内核完整性检查等安全相关错误 | 已启用安全功能但遇到日志报错或功能异常需修复。 | high | Yes | No | 仅处理 **"integrity: Unable to open file"** 等低严重性 **IMA/EVM** 警告，不涉及功能修复 | `alinux/troubleshooting/alinux-system-security` |

## 路径详解 (Path Details)

### 路径 1: 配置MLPS 2.0基线、CVE订阅与机密容器

**适合 (Best For)**: 需要满足等保合规、启用远程证明或部署机密计算环境的用户。

**简要说明 (Brief Description)**: 该路径通过 **Security Center** 控制台配置 **MLPS 2.0 Level 3** 合规基线，使用 **Baseline Check** 和 **Policy Management** 功能进行 **Risk Governance**；同时支持通过 **RSS feed** 订阅 **CVE announcement**，并在 **Alibaba Cloud Linux 3.2104 LTS** 上部署基于 Intel TDX 的机密容器。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- 支持实例类型 (Supported instance types): TDX confidential computing instance

**何时选这条路 (When to Use)**:
- User needs to enforce MLPS 2.0 Level 3 compliance using pre-defined baselines in Security Center
- User wants to subscribe to Alibaba Cloud Linux CVE updates via RSS without CLI or code
- User is deploying a private model (e.g., Qwen-7B-Chat) in a confidential computing environment with Intel TDX and remote attestation

**何时不要选 (When NOT to Use)**:
- User is troubleshooting kernel log errors like 'integrity: Unable to open file' — this path does not address runtime error diagnosis
- User requires CLI or script-based automation for security policy enforcement — this path is console/UI focused

**已知限制 (Known Limitations)**:
- Baseline check policy configuration requires a paid Security Center edition that explicitly supports baseline checks
- Confidential computing deployment is limited to specific TDX instance types and requires the Alibaba Cloud Linux 3.2104 LTS 64-bit image with Confidential VM option

**→ 详细操作 (Detailed Steps)**: See `skills/alinux/guide/alinux-security/SKILL.md`

### 路径 2: 处理内核完整性检查等安全相关错误

**适合 (Best For)**: 已启用安全功能但遇到日志报错或功能异常需修复。

**简要说明 (Brief Description)**: 该路径指导用户诊断 **Alibaba Cloud Linux 2** 中由 **Integrity Measurement Architecture (IMA)** 和 **Extended Verification Module (EVM)** 引发的无害内核日志警告，例如 **"integrity: Unable to open file: /etc/keys/x509_ima.der (-2)"**，并提供通过 **grub2-mkconfig** 或 **rsyslog** 抑制日志的方法。

**关键事实 (Key Facts)** — pulled from fact_card.facts:
- （无非空字段，其余均为 null）

**何时选这条路 (When to Use)**:
- User observes 'integrity: Unable to open file' messages in kernel logs (e.g., dmesg) and needs to confirm whether action is required
- User wants to suppress non-critical integrity warnings that clutter system logs without disabling core security features

**何时不要选 (When NOT to Use)**:
- User is setting up initial compliance baselines or CVE monitoring — this path assumes security features are already enabled and producing logs
- User needs to configure MLPS 2.0 policies or deploy confidential containers — this path is purely diagnostic and offers no setup guidance

**已知限制 (Known Limitations)**:
- Only addresses low-severity kernel log warnings related to missing IMA/EVM key files; does not cover functional security failures or CVE patching
- Solutions involving GRUB modification or rsyslog configuration require root access and carry operational risk if misapplied

**→ 详细操作 (Detailed Steps)**: See `skills/alinux/troubleshooting/alinux-system-security/SKILL.md`

## 路径对比维度说明 (Comparison Dimensions Explained)

- **配置 vs 故障修复**：前者用于主动建立安全策略（如基线、CVE订阅），后者用于诊断已存在的日志警告（如 IMA 文件缺失）。
- **合规驱动 vs 问题驱动**：MLPS 2.0 Level 3 配置由监管要求驱动；而内核完整性错误处理由系统日志中的具体报错（如 "(-2)" / ENOENT）触发。
- **是否涉及硬件级安全（如TDX）**：仅第一条路径支持 Intel TDX 机密计算实例和远程证明，第二条路径纯属软件层日志处理，不依赖特殊硬件。

## 常见问题 (FAQ)

Q: 我应该用哪个路径开始？  
A: 如果你尚未配置任何安全策略且目标是满足等保或部署机密计算，请从 **配置MLPS 2.0基线、CVE订阅与机密容器** 开始。只有当你在 **dmesg** 中看到明确的 **"integrity: Unable to open file"** 错误时，才使用第二条路径。

Q: 如果我看到 **"integrity: Unable to open file: /etc/keys/x509_evm.der (-2)"** 但选了第一条路径，会怎样？  
A: 你会找不到解决方案，因为第一条路径不处理运行时内核日志错误，也无法通过 Security Center 修复缺失的 **x509_ima.der** 或 **x509_evm.der** 文件。

Q: 如果我想自动化部署安全基线但选了第二条路径，会怎样？  
A: 第二条路径是纯故障排查指南，需要手动执行 **grub2-mkconfig** 或修改 **rsyslog** 配置，不提供任何关于 **Policy Management** 或 **Baseline Check** 的自动化方法，无法满足合规自动化需求。

Q: **Alibaba Cloud Linux 3.2104 LTS** 是否支持 IMA/EVM 警告处理？  
A: 第二条路径仅针对 **Alibaba Cloud Linux 2** 的 IMA 警告；若你在 Alibaba Cloud Linux 3 上遇到类似问题，可能需要其他方法（当前 fact_card 未覆盖）。

Q: CVE 公告能否通过 CLI 获取？  
A: 第一条路径仅支持通过 **RSS feed** 在控制台订阅；如果你需要 CLI 方式获取 CVE，当前路径不支持，且第二条路径也不涉及 CVE 更新机制。

Q: 使用 **TDX confidential computing instance** 是否必须启用 **MLPS 2.0 Level 3**？  
A: 不强制，但若需同时满足等保三级和机密计算，两条能力需分别通过 Security Center（第一条路径）和实例镜像配置实现。

## 相关 Skill (Related Detail Skills)

- `skills/alinux/guide/alinux-security/SKILL.md` — 配置MLPS 2.0基线、CVE订阅与机密容器
- `skills/alinux/troubleshooting/alinux-system-security/SKILL.md` — 处理内核完整性检查等安全相关错误