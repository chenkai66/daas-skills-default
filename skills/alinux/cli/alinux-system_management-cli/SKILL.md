---
name: alinux-system_management-cli
description: |
  This CLI reference covers essential system management commands for Alibaba Cloud Linux, including cgroup version switching, curl installation, page cache clearing, and memory configuration for page cache. It provides syntax, parameters, examples, and common workflows for terminal-based system administration.
  Trigger: command,CLI,命令,terminal,命令行,flag,option,ossutil,terraform,cgroup,curl,drop_caches,内存,readahead,kdump,systemd,grubby,reboot,yum,sysctl,page cache,memory reclamation,anonymous pages,OOM,cache thrashing
---

# Alibaba Cloud Linux 系统管理 (System Management) CLI Reference

## 命令概览 (Command Overview)

| 命令 | 用途 | 语法 |
|------|------|------|
| grubby | 更新内核启动参数以切换 cgroup 版本 | `grubby --update-kernel=... --args="..."` |
| reboot | 重启系统使 cgroup 配置生效 | `reboot` |
| yum | 安装实验性软件包（如新版 curl） | `sudo yum install -y <package>` |
| source | 启用新版 curl 环境 | `source /opt/rh/httpd24/enable` |
| sh -c 'echo ...' | 直接写入内核参数以清除或配置页缓存 | `sudo sh -c 'echo <value> > /proc/sys/vm/<param>'` |
| sysctl | 动态配置内核虚拟内存参数 | `sudo sysctl -w vm.<param>=<value>` |

## 命令详解 (Command Details)

### grubby

**用途 (Purpose)**: 更新指定内核的启动参数，用于在 Alibaba Cloud Linux 4 中切换 cgroup 版本

**语法 (Syntax)**:
```bash
grubby --update-kernel=<kernel_path> --args="<kernel_arguments>"
```

**参数 (Parameters)**:

| 参数 | 简写 | 类型 | 必选 | 说明 |
|------|------|------|------|------|
| --update-kernel | — | string | Yes | 指定要更新的内核路径，通常为 `/boot/vmlinuz-$(uname -r)` |
| --args | — | string | Yes | 要添加的内核启动参数，例如 `"systemd.unified_cgroup_hierarchy=0 systemd.legacy_systemd_cgroup_controller"` |

**示例 (Examples)**:

```bash
# 切换到 cgroup v1：禁用统一层级并启用传统控制器
grubby --update-kernel=/boot/vmlinuz-$(uname -r) --args="systemd.unified_cgroup_hierarchy=0 systemd.legacy_systemd_cgroup_controller"
```

**输出示例 (Example Output)**:
```text
# No output on success; error messages appear if kernel path is invalid
```

### reboot

**用途 (Purpose)**: 重启系统以应用新的内核参数（如 cgroup 版本切换）

**语法 (Syntax)**:
```bash
reboot
```

**参数 (Parameters)**:

| 参数 | 简写 | 类型 | 必选 | 说明 |
|------|------|------|------|------|
| — | — | — | No | 无参数；立即重启系统 |

**示例 (Examples)**:

```bash
# 应用 grubby 修改后的内核参数
reboot
```

### yum

**用途 (Purpose)**: 安装 Alibaba Cloud Linux 实验性仓库中的软件包（如新版 curl）

**语法 (Syntax)**:
```bash
sudo yum install -y <package_name>
```

**参数 (Parameters)**:

| 参数 | 简写 | 类型 | 必选 | 说明 |
|------|------|------|------|------|
| install | — | — | Yes | 安装指定软件包 |
| -y | — | flag | No | 自动确认安装，无需交互 |

**示例 (Examples)**:

```bash
# 安装实验性仓库元数据
sudo yum install -y alinux-release-experimentals

# 安装新版 curl 及其开发库
sudo yum install -y httpd24-curl
sudo yum install -y httpd24-libcurl-devel
```

### source

**用途 (Purpose)**: 加载环境变量脚本以启用新版 curl（来自 Software Collections）

**语法 (Syntax)**:
```bash
source <path_to_enable_script>
```

**参数 (Parameters)**:

| 参数 | 简写 | 类型 | 必选 | 说明 |
|------|------|------|------|------|
| <path_to_enable_script> | — | path | Yes | 启用脚本路径，如 `/opt/rh/httpd24/enable` |

**示例 (Examples)**:

```bash
# 启用 httpd24 软件集合环境（包含新版 curl）
source /opt/rh/httpd24/enable

# 验证 curl 版本
curl --version
```

### sh -c 'echo ...'

**用途 (Purpose)**: 以 root 权限向内核接口写入值，用于清除页缓存或配置内存保留

**语法 (Syntax)**:
```bash
sudo sh -c 'echo <value> > /proc/sys/vm/<parameter>'
```

**参数 (Parameters)**:

| 参数 | 简写 | 类型 | 必选 | 说明 |
|------|------|------|------|------|
| <value> | — | integer | Yes | 写入的数值（如 1, 2, 3 用于 drop_caches；KB 数用于 min_cache_kbytes） |
| <parameter> | — | string | Yes | 内核参数名，如 `drop_caches` 或 `min_cache_kbytes` |

**示例 (Examples)**:

```bash
# 清除 page cache（保留 dentries 和 inodes）
sudo sh -c 'echo 1 > /proc/sys/vm/drop_caches'

# 清除 dentries 和 inodes（保留 page cache）
sudo sh -c 'echo 2 > /proc/sys/vm/drop_caches'

# 清除所有三种缓存
sudo sh -c 'echo 3 > /proc/sys/vm/drop_caches'

# 保留 512 MB（524288 KB）内存给页缓存
sudo sh -c 'echo 524288 > /proc/sys/vm/min_cache_kbytes'
```

### sysctl

**用途 (Purpose)**: 动态读取或修改内核运行时参数，特别是虚拟内存相关设置

**语法 (Syntax)**:
```bash
sudo sysctl -w vm.<parameter>=<value>
```

**参数 (Parameters)**:

| 参数 | 简写 | 类型 | 必选 | 说明 |
|------|------|------|------|------|
| -w | — | flag | Yes | 写入新值到指定参数 |
| vm.<parameter> | — | string | Yes | 虚拟内存参数名，如 `drop_caches` 或 `min_cache_kbytes` |
| <value> | — | integer | Yes | 要设置的数值 |

**示例 (Examples)**:

```bash
# 使用 sysctl 清除 page cache
sudo sysctl -w vm.drop_caches=1

# 配置最小页缓存保留内存为 256 MB（262144 KB）
sudo sysctl -w vm.min_cache_kbytes=262144
```

**输出示例 (Example Output)**:
```text
vm.drop_caches = 1
```

## 常用场景 (Common Scenarios)

### Scenario 1: 切换到 cgroup v1 并验证
```bash
# Step 1: 检查当前 cgroup 挂载情况
mount | grep cgroup

# Step 2: 更新内核参数以使用 cgroup v1
grubby --update-kernel=/boot/vmlinuz-$(uname -r) --args="systemd.unified_cgroup_hierarchy=0 systemd.legacy_systemd_cgroup_controller"

# Step 3: 重启系统使更改生效
reboot

# After reboot, verify again with: mount | grep cgroup
```

### Scenario 2: 安装并启用新版 curl
```bash
# Step 1: 安装实验性仓库
sudo yum install -y alinux-release-experimentals

# Step 2: 安装新版 curl 及其依赖
sudo yum install -y httpd24-curl httpd24-libcurl-devel

# Step 3: 启用新环境
source /opt/rh/httpd24/enable

# Step 4: 验证版本（应显示 7.61.1 或更高）
curl --version
```

### Scenario 3: 安全清除页缓存并配置内存保留
```bash
# Step 1: 同步文件系统（推荐在清除缓存前执行）
sync

# Step 2: 清除所有缓存类型
sudo sh -c 'echo 3 > /proc/sys/vm/drop_caches'

# Step 3: 为页缓存保留 1 GB 内存（防止 thrashing）
sudo sysctl -w vm.min_cache_kbytes=1048576
```

## 环境配置 (Environment Setup)

### Installation
The commands referenced (`grubby`, `yum`, `sysctl`, `sh`) are pre-installed in Alibaba Cloud Linux. No additional CLI tool installation is required.

### Configuration
- **Kernel Parameters**: Modified via `grubby` for persistent changes or `sysctl` for runtime changes.
- **Software Collections**: Enabled via `source /opt/rh/<collection>/enable` after installing packages like `httpd24-curl`.
- **Permissions**: Most system management operations require `sudo` privileges.

## 常见问题 (FAQ)

Q: 如何验证 cgroup 版本是否已成功切换到 v1？
A: 运行 `mount | grep cgroup`。如果输出中包含多个挂载点（如 `cgroup on /sys/fs/cgroup/cpu type cgroup (rw,...)`），则为 v1；若仅有一个统一挂载点（如 `cgroup2 on /sys/fs/cgroup type cgroup2`），则为 v2。

Q: 为什么清除页缓存前要先运行 `sync`？
A: `sync` 强制将脏页写入磁盘，确保数据一致性。虽然 `drop_caches` 不会丢弃脏页，但先同步可避免潜在的数据丢失风险，并使缓存清除更彻底。

Q: `vm.drop_caches` 的值 1、2、3 分别代表什么？
A: 
- `1`: 仅释放 page cache
- `2`: 仅释放 dentries 和 inodes
- `3`: 释放 page cache、dentries 和 inodes（全部）

Q: `vm.min_cache_kbytes` 设置后是否持久化？
A: 否。通过 `sysctl -w` 或 `/proc` 接口设置的值在重启后会丢失。如需持久化，请将配置写入 `/etc/sysctl.conf` 或 `/etc/sysctl.d/` 下的配置文件。

Q: 安装新版 curl 后，为什么在新终端中又变回旧版本？
A: 因为 `source /opt/rh/httpd24/enable` 仅影响当前 shell 会话。要永久启用，请将该命令添加到用户 shell 配置文件（如 `~/.bashrc`）中。