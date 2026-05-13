---
name: rds-gpu
description: |
  This guide provides step-by-step instructions for installing and managing GPU drivers (Tesla), CUDA, and cuDNN on ApsaraDB RDS Custom AI nodes through the Alibaba Cloud console. It covers connecting to the instance, uninstalling existing components, downloading and installing new versions, enabling Persistence-M mode, and verifying installations. The guide is intended for users performing manual operations via the web console or browser automation tools like Playwright.
  Trigger: 控制台,console,操作,界面,管理台,dashboard,页面,GPU,Tesla驱动,CUDA,cuDNN,AI节点,加速库,深度学习,driver installation,compute acceleration,RDS Custom AI,Alibaba Cloud Linux 3,nvidia-smi,Persistence-M,NVIDIA Persistence Daemon,model acceleration,ML infrastructure
---

# ApsaraDB RDS 计算加速 (Compute Acceleration) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 安装GPU驱动 (Install GPU Drivers) | Console > RDS > Instances > RDS Custom AI > Manage GPU Components | An RDS Custom AI node instance is created | Install or reinstall Tesla drivers, CUDA, and cuDNN to meet specific version requirements |

## 操作步骤

### 安装GPU驱动 (Install GPU Drivers)

**Navigation**: Console > RDS > Instances > RDS Custom AI > Manage GPU Components

**Prerequisites**:
- An RDS Custom AI node instance is created

**Steps**:

1. Connect to the RDS Custom instance  
   - Element: **Connect to the RDS Custom instance** (link) — main content area  
   - Notes: This opens a terminal session to the AI node running Alibaba Cloud Linux 3

2. Uninstall the existing Tesla driver by running the uninstall script  
   - Element: **/usr/bin/nvidia-uninstall** (text_input) — terminal/command line

3. Remove all CUDA-related packages and configuration files  
   - Element: **dnf remove 'cuda\*'** (text_input) — terminal/command line

4. Check for any remaining cuDNN packages  
   - Element: **rpm -qa \| grep cudnn** (text_input) — terminal/command line

5. Download the Tesla driver installation package from NVIDIA  
   - Element: **wget https://cn.download.nvidia.com/tesla/575.57.08/NVIDIA-Linux-x86_64-575.57.08.run** (text_input) — terminal/command line  
   - Notes: Use the China URL (`cn.download.nvidia.com`) for mainland China regions; use `download.nvidia.com` for international regions

6. Grant execution permission and install the Tesla driver  
   - Element: **sudo chmod +x NVIDIA-Linux-x86_64-xxxx.run** (text_input) — terminal/command line  
   - Notes: Replace `xxxx` with the actual version number; then run `sudo sh NVIDIA-Linux-x86_64-xxxx.run`

7. Verify the Tesla driver installation  
   - Element: **nvidia-smi** (text_input) — terminal/command line  
   - Notes: Confirm the output shows driver version, GPU details, and no errors

8. Enable Persistence-M mode by starting the NVIDIA Persistence Daemon  
   - Element: **sudo nvidia-persistenced --user username** (text_input) — terminal/command line  
   - Notes: Replace `username` with your actual system user account name

9. Confirm Persistence-M is active  
   - Element: **nvidia-smi** (text_input) — terminal/command line  
   - Notes: The output should show "Persistence-M" as **On**

10. Obtain the CUDA installation package from the official archive  
    - Element: **CUDA Toolkit Archive** (link) — web browser  
    - Notes: Navigate to https://developer.nvidia.com/cuda-toolkit-archive and select the desired version (e.g., 12.9.0)

11. Install CUDA using package manager commands  
    - Element: **wget https://developer.download.nvidia.com/compute/cuda/12.9.0/local_installers/cuda-repo-rhel8-12-9-local-12.9.0_575.51.03-1.x86_64.rpm** (text_input) — terminal/command line  
    - Notes: Follow with `sudo rpm -i cuda-repo-*.rpm` and `sudo dnf clean all && sudo dnf -y install cuda`

12. Configure CUDA environment variables system-wide  
    - Element: **echo 'export PATH=/usr/local/cuda/bin:$PATH' \| sudo tee /etc/profile.d/cuda.sh** (text_input) — terminal/command line

13. Verify CUDA compiler installation  
    - Element: **nvcc -V** (text_input) — terminal/command line  
    - Notes: Output must display the correct CUDA release version (e.g., release 12.9)

14. Test CUDA functionality using the deviceQuery sample  
    - Element: **./deviceQuery** (text_input) — terminal/command line  
    - Notes: Run from `/usr/local/cuda/extras/demo_suite/`; expected result is **Result=PASS**

15. Download the cuDNN library from NVIDIA Developer site  
    - Element: **Download cuDNN Library** (button) — web browser  
    - Notes: Requires NVIDIA Developer Program login; select version compatible with your CUDA version (e.g., cuDNN for CUDA 12.x)

16. Install cuDNN via package manager  
    - Element: **sudo dnf -y install cudnn-cuda-12** (text_input) — terminal/command line  
    - Notes: Ensure the package matches your CUDA major version (e.g., `cudnn-cuda-12` for CUDA 12.x)

17. Create symbolic links for cuDNN headers and libraries  
    - Element: **ln -s /usr/include/cudnn.h /usr/local/cuda/include/cudnn.h** (text_input) — terminal/command line  
    - Notes: Also link libraries: `sudo ln -s /usr/lib64/libcudnn* /usr/local/cuda/lib64/`

18. Verify cuDNN installation version  
    - Element: **cat /usr/local/cuda/include/cudnn_version.h \| grep CUDNN_MAJOR -A 2** (text_input) — terminal/command line  
    - Notes: Expected output includes `CUDNN_MAJOR 9`, `CUDNN_MINOR 10`, `CUDNN_PATCHLEVEL 2` (or matching installed version)

**Form Fields**: —

## 常见问题

Q: Where can I find the "Manage GPU Components" option in the RDS console?
A: After navigating to your RDS Custom AI instance in the RDS console, look for a section labeled "GPU Management" or "AI Node Settings" in the left-side navigation panel. The exact label may vary slightly by region.

Q: Can I skip uninstalling old drivers if I'm upgrading to a newer version?
A: No. The documentation requires complete removal of existing Tesla drivers, CUDA, and cuDNN before installing new versions to avoid conflicts and ensure stability.

Q: What happens if I don't enable Persistence-M mode after installing the Tesla driver?
A: Without Persistence-M, the GPU driver context may reset during idle periods, causing performance degradation or failures in long-running AI workloads. Enabling it via `nvidia-persistenced` maintains GPU state.

Q: Do I need special permissions to perform these operations?
A: Yes. You must have administrative (root or sudo) access to the RDS Custom AI node, which is granted when you connect via the console's built-in terminal. Your Alibaba Cloud account also needs the `AliyunRDSFullAccess` or equivalent custom policy.

Q: How do I confirm compatibility between Tesla driver, CUDA, and cuDNN versions?
A: Always refer to NVIDIA’s official compatibility matrix. For example, CUDA 12.9 requires Tesla driver version >= 535.86.05, and cuDNN 9.10.2 is validated for CUDA 12.x. The guide uses versions that are mutually compatible.