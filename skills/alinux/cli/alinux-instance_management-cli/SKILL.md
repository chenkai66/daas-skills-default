---
name: alinux-instance_management-cli
description: |
  This CLI reference covers command-line operations for managing Alibaba Cloud Linux instances, with a focus on OS migration from CentOS 7 to Alibaba Cloud Linux 2. It includes commands for installing the migration tool, executing the migration script, verifying the OS version, and rebooting the system. All examples are derived from official documentation for safe and reliable instance management.
  Trigger: command,CLI,命令,terminal,命令行,flag,option,ossutil,terraform,迁移,centos,yum,rpm,内核,磁盘,网络,migration,instance,ECS,操作系统,升级,转换,脚本,仓库,快照
---

# Alibaba Cloud Linux 实例管理 (Instance Management) CLI Reference

## 命令概览 (Command Overview)

| 命令 | 用途 | 语法 |
|------|------|------|
| wget | Download the migration repository file | `wget [URL] -O [path]` |
| yum | Install the migration package | `yum -y install [package]` |
| centos7toalinux2.py | Execute the OS migration script | `centos7toalinux2.py` |
| cat | Verify the current OS release information | `cat /etc/os-release` |
| reboot | Reboot the instance to complete migration | `reboot` |

## 命令详解 (Command Details)

### wget

**用途 (Purpose)**: Downloads the Alibaba Cloud Linux migration repository configuration file to enable access to migration packages.

**语法 (Syntax)**:
```bash
wget http://mirrors.aliyun.com/alinux/migration/alinux-migration.repo -O /etc/yum.repos.d/alinux-migration.repo
```

**参数 (Parameters)**:

| 参数 | 简写 | 类型 | 必选 | 说明 |
|------|------|------|------|------|
| URL | — | string | Yes | The source URL of the repository file |
| -O | — | path | Yes | Output file path where the repo file is saved |

**示例 (Examples)**:

```bash
# Download the migration repo file to YUM repositories directory
wget http://mirrors.aliyun.com/alinux/migration/alinux-migration.repo -O /etc/yum.repos.d/alinux-migration.repo
```

**输出示例 (Example Output)**:
```text
--2023-10-01 12:00:00--  http://mirrors.aliyun.com/alinux/migration/alinux-migration.repo
Resolving mirrors.aliyun.com... 116.196.128.10
Connecting to mirrors.aliyun.com|116.196.128.10|:80... connected.
HTTP request sent, awaiting response... 200 OK
Length: 345 [application/octet-stream]
Saving to: ‘/etc/yum.repos.d/alinux-migration.repo’
```

### yum

**用途 (Purpose)**: Installs the `centos7toalinux2` migration tool package from the configured repository.

**语法 (Syntax)**:
```bash
yum -y install centos7toalinux2
```

**参数 (Parameters)**:

| 参数 | 简写 | 类型 | 必选 | 说明 |
|------|------|------|------|------|
| -y | — | boolean | No | Automatically answer "yes" to all prompts |
| install | — | string | Yes | Subcommand to install a package |
| centos7toalinux2 | — | string | Yes | Name of the migration package |

**示例 (Examples)**:

```bash
# Install the migration tool without interactive confirmation
yum -y install centos7toalinux2
```

**输出示例 (Example Output)**:
```text
Installed:
  centos7toalinux2.x86_64 0:1.0-1.el7

Complete!
```

### centos7toalinux2.py

**用途 (Purpose)**: Runs the Python-based migration script that converts a CentOS 7 system to Alibaba Cloud Linux 2.

**语法 (Syntax)**:
```bash
centos7toalinux2.py
```

**参数 (Parameters)**:

| 参数 | 简写 | 类型 | 必选 | 说明 |
|------|------|------|------|------|
| (none) | — | — | No | This script takes no command-line arguments |

**示例 (Examples)**:

```bash
# Execute the migration script
centos7toalinux2.py
```

**输出示例 (Example Output)**:
```text
Starting migration from CentOS 7 to Alibaba Cloud Linux 2...
Checking system compatibility...
Replacing packages...
Migration completed successfully. Please reboot your system.
```

### cat

**用途 (Purpose)**: Displays the contents of `/etc/os-release` to verify the current operating system identity after migration.

**语法 (Syntax)**:
```bash
cat /etc/os-release
```

**参数 (Parameters)**:

| 参数 | 简写 | 类型 | 必选 | 说明 |
|------|------|------|------|------|
| /etc/os-release | — | path | Yes | Standard file containing OS identification data |

**示例 (Examples)**:

```bash
# Check OS version post-migration
cat /etc/os-release
```

**输出示例 (Example Output)**:
```text
NAME="Alibaba Cloud Linux"
VERSION="2.1903 LTS (Hunting Beagle)"
ID="alinux"
ID_LIKE="rhel fedora centos"
VERSION_ID="2.1903"
PRETTY_NAME="Alibaba Cloud Linux 2.1903 LTS (Hunting Beagle)"
ANSI_COLOR="0;31"
HOME_URL="https://www.aliyun.com/"
```

### reboot

**用途 (Purpose)**: Reboots the ECS instance to finalize the OS migration and load the new kernel and system environment.

**语法 (Syntax)**:
```bash
reboot
```

**参数 (Parameters)**:

| 参数 | 简写 | 类型 | 必选 | 说明 |
|------|------|------|------|------|
| (none) | — | — | No | No parameters required |

**示例 (Examples)**:

```bash
# Reboot the system after successful migration
reboot
```

**输出示例 (Example Output)**:
```text
Connection to [instance-ip] closed by remote host.
```

## 常用场景 (Common Scenarios)

### Scenario 1: Migrate CentOS 7 to Alibaba Cloud Linux 2
```bash
# Step 1: Add the migration repository
wget http://mirrors.aliyun.com/alinux/migration/alinux-migration.repo -O /etc/yum.repos.d/alinux-migration.repo

# Step 2: Install the migration tool
yum -y install centos7toalinux2

# Step 3: Run the migration script
centos7toalinux2.py

# Step 4: Verify the OS has changed (optional before reboot)
cat /etc/os-release

# Step 5: Reboot to complete the migration
reboot
```

### Scenario 2: Verify Migration Success After Reboot
```bash
# After system comes back online, confirm OS identity
cat /etc/os-release

# Optionally check kernel version (should be Alibaba Cloud Linux optimized)
uname -r
```

## 环境配置 (Environment Setup)

### Installation
The migration tool is installed via YUM after adding the official Alibaba Cloud migration repository. No separate CLI tool installation is required beyond standard system package management.

### Configuration
- **Prerequisites**: 
  - Create snapshots of your ECS instance before starting migration.
  - Ensure the CentOS 7 instance runs in text mode (no GUI).
- **Credentials**: No additional authentication is needed for local migration commands.
- **Region/Endpoint**: The repository URL (`mirrors.aliyun.com`) automatically resolves to the nearest region.

## 常见问题 (FAQ)

Q: Do I need to back up my instance before running the migration?
A: Yes. Alibaba Cloud strongly recommends creating snapshots of your ECS instance before initiating migration to allow rollback if needed.

Q: Can I run the migration on a CentOS 7 system with a graphical desktop environment?
A: No. The migration tool requires a minimal, non-GUI CentOS 7 environment. Systems with GNOME or other desktop environments are not supported.

Q: What happens if the migration script fails midway?
A: The system may become unstable. Always use a snapshot to restore the original CentOS 7 instance. Do not proceed without backup.

Q: How do I confirm the migration was successful after reboot?
A: Run `cat /etc/os-release` and verify that `NAME` shows "Alibaba Cloud Linux" and `ID` shows "alinux".

Q: Is there any downtime during migration?
A: Yes. The system must be rebooted to complete the migration, resulting in temporary service interruption. Schedule the operation during a maintenance window.