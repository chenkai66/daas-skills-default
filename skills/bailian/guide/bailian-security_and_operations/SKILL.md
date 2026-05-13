---
name: bailian-security_and_operations
description: |
  本指南涵盖百炼平台安全与运维相关的控制台操作，包括API密钥管理、私有链接配置、区域IP设置、VPC内网访问、AI内容审核、工作区权限管理、MSE网关配置及VPC资源部署等关键安全功能。
  支持的操作包括：导出API密钥为环境变量、创建私有链接连接、配置区域IP地址、通过VPC访问模型API、启用AI输入输出审核、管理工作区权限、配置MSE云原生网关、在VPC中配置OSS/ADB/Elasticsearch资源。
  Trigger: 控制台,console,操作,dashboard,界面,页面,指南,教程,how-to,security and operations,安全与运维,ACL,API安全,API key,API密钥,content moderation,permission management,vpc access,zone IP,网络安全,内容审核,权限管理,私有链接,区域IP,内网访问,安全配置,实例管理,工作区,审核策略,网络隔离,敏感内容,风险控制
---

# 百炼 安全与运维 (Security and Operations) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 导出API密钥为环境变量 (Export API Key as Environment Variable) | Console > Model Studio > API Keys > Export API Key | Model Studio已开通，API密钥已创建 | 将DashScope API密钥安全配置为系统环境变量 |
| 私有链接 (Configure Endpoints and Establish Connections) | Workspace Management > Create Workspace > Configure Endpoint | 已申请并激活百炼安全存储工作区；VPC位于北京地域且跨G/H/L任意两可用区；各可用区至少一个vSwitch；安全组无其他组件且无规则 | 配置反向终端节点并建立PrivateLink连接 |
| 区域IP配置 (Configure Zone IP Addresses) | Workspace Management > Secure Storage Workspace > Configure Zone IPs | 百炼安全存储工作区已激活；终端节点已配置并发起连接 | 通过MSE网关和NLB获取VIP并配置区域IP地址 |
| VPC API访问 (Access APIs over VPC) | Console > VPC > Interface Endpoint > Create Endpoint | VPC已创建；已知Model Studio服务地域；已获取API密钥 | 创建VPC接口终端节点以通过内网安全访问API |
| AI审核 (Input and Output AI Guardrail) | Security management > Content Moderation Settings | 已配置DASHSCOPE_API_KEY环境变量；已授权服务关联角色(SLR) | 启用AI内容审核功能，对输入输出进行合规扫描 |
| 工作区权限 (Permission Management) | Console > Model Studio > Workspace Management | 阿里云账号或具备权限的RAM用户；可访问RAM控制台 | 创建和管理工作区，分配不同角色权限 |
| MSE网关配置 (Configure MSE Cloud-native Gateway) | Console > MSE > Cloud-native Gateways > Gateway List > [Gateway Name] > Route Management > Services > Create Service | 网关已创建；私网资源已配置 | 配置MSE云原生网关的服务与路由，支持安全存储工作区 |
| VPC资源配置 (Configure Resources in a VPC) | Console > Workspaces > Manage Secure Storage Workspace > Resource Configuration | 区域IP地址已配置 | 在VPC中配置OSS、AnalyticDB和Elasticsearch资源 |

## 操作步骤

### 导出API密钥为环境变量 (Export API Key as Environment Variable)

**Navigation**: Console > Model Studio > API Keys > Export API Key

**Prerequisites**:
- Model Studio activated
- API key created

**Steps**:

1. 按 Win+Q，搜索 **Edit the system environment variables** 并打开系统属性窗口
   - Element: **Edit the system environment variables** (link) — location description: search box

2. 在系统属性窗口中，点击 **Environment Variables**，然后在系统变量部分点击 **New**
   - Element: **Environment Variables** (button) — location description: System Properties window
   - Element: **New** (button) — location description: System Variables section

3. 输入变量名为 **DASHSCOPE_API_KEY**，变量值为您的实际API密钥
   - Element: **Variable name** (text_input) — location description: New System Variable dialog
   - Element: **Variable value** (text_input) — location description: New System Variable dialog

4. 点击所有对话框上的 **OK** 保存更改
   - Element: **OK** (button) — location description: all dialog boxes

5. 打开CMD或PowerShell，运行 `echo %DASHSCOPE_API_KEY%` 或 `echo $env:DASHSCOPE_API_KEY` 验证变量是否设置成功
   - Element: **CMD** (text_input) — location description: command line
   - Notes: 截图显示输出确认信息

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Variable name | text | Yes | — | Enter DASHSCOPE_API_KEY exactly as shown |
| Variable value | text | Yes | — | Enter your actual DashScope API key |

### 私有链接 (Configure Endpoints and Establish Connections)

**Navigation**: Workspace Management > Create Workspace > Configure Endpoint

**Prerequisites**:
- Requested and activated an Alibaba Cloud Model Studio Secure Storage workspace
- Existing VPC with PrivateLink access to Alibaba Cloud Model Studio
- VPC must be in China (Beijing) region and span any two of zones G, H, and L
- Each zone must have at least one vSwitch
- Security group should not contain other cloud components and requires no outbound/inbound rules

**Steps**:

1. 进入工作区管理页面
   - Element: **Workspace Management** (link) — location description: top navigation panel

2. 点击 **Add a Business Space** 创建新工作区
   - Element: **Add a Business Space** (button) — location description: main content area

3. 输入自定义工作区名称，并将空间类型设置为 **Secure Storage**
   - Element: **Space Type** (dropdown) — location description: modal form
   - Notes: 从下拉选项中选择 'Secure Storage'

4. 点击 **OK** 进入终端节点配置页面
   - Element: **OK** (button) — location description: bottom of modal

5. 点击 **Add Now** 创建反向终端节点
   - Element: **Add Now** (button) — location description: Endpoint Configuration page

6. 登录终端节点控制台
   - Element: **Endpoint console** (link) — location description: top menu bar
   - Notes: 导航至 https://vpc.console.aliyun.com/endpoint/cn-beijing/reverseEndpoints

7. 在顶部菜单栏选择 **China (Beijing)** 地域
   - Element: **China (Beijing)** (dropdown) — location description: top menu bar

8. 在左侧导航栏点击 **Endpoint**
   - Element: **Endpoint** (menu) — location description: left navigation panel

9. 点击 **Reverse Endpoint** 标签页
   - Element: **Reverse Endpoint** (tab) — location description: top of page

10. 如果是首次使用，请激活PrivateLink服务
    - Element: **Activate PrivateLink Service** (button) — location description: dialog box
    - Notes: 在确认对话框中再次点击 Activate PrivateLink Service

11. 点击 **Create Endpoint** 并配置参数
    - Element: **Create Endpoint** (button) — location description: top of page

12. 选择地域为 **China (Beijing)**
    - Element: **Region** (dropdown) — location description: form fields

13. 输入符合命名规范的节点名称
    - Element: **Node Name** (text_input) — location description: form fields
    - Notes: 推荐使用 'Alibaba Cloud Model Studio Secure Storage PrivateLink'

14. 设置终端节点类型为 **Reverse Endpoint**
    - Element: **Endpoint Type** (dropdown) — location description: form fields

15. 选择 **Other Endpoint Services** 并验证地址
    - Element: **Other Endpoint Services** (dropdown) — location description: form fields
    - Notes: 首次激活场景

16. 选择该账号下可用的终端节点服务
    - Element: **Select Available Service** (button) — location description: form fields
    - Notes: 非首次场景

17. 根据前提条件配置VPC、安全组、可用区和vSwitch
    - Element: **Vpc** (text_input) — location description: form fields
    - Notes: 使用前提条件中指定的值

18. 点击 **Confirm Creation** 完成终端节点创建
    - Element: **Confirm Creation** (button) — location description: bottom of form

19. 返回工作区管理页面
    - Element: **Workspace Management** (link) — location description: top navigation panel

20. 找到已创建工作区，点击 **Manage Bailian Secure Storage Space**
    - Element: **Manage Bailian Secure Storage Space** (button) — location description: Operations column

21. 点击 **Connection** 建立PrivateLink连接
    - Element: **Connection** (button) — location description: Endpoint list

22. 等待连接状态变为 **Connected**
    - Element: **Status** (label) — location description: status indicator
    - Notes: 连接可能需要几秒钟建立

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Region | dropdown | Yes | China (Beijing) | Select the region where the endpoint will be created. For public cloud, only China (Beijing) is supported. |
| Node Name | text | No | — | Custom name for the endpoint. Use a standardized naming convention to identify its purpose. |
| Endpoint Type | dropdown | Yes | Reverse Endpoint | Type of endpoint to create. Must be set to Reverse Endpoint. |
| Endpoint Service | dropdown | Yes | Other Endpoint Services, Select Available Service | Choose between creating a new service or selecting an existing one. |
| Vpc | form_field | Yes | — | Virtual private cloud (VPC) to associate with the endpoint. Must match the VPC specified in prerequisites. |
| Security Group | form_field | Yes | — | Security group to use. Should not contain other cloud components and require no rules. |
| Zone and Switch | form_field | Yes | — | Zones and vSwitches within the VPC. Must include at least one vSwitch per selected zone. |

### 区域IP配置 (Configure Zone IP Addresses)

**Navigation**: Workspace Management > Secure Storage Workspace > Configure Zone IPs

**Prerequisites**:
- Model Studio secure storage workspace activated
- Endpoint configured and connection initiated

**Steps**:

1. 登录MSE网关管理控制台
   - Element: **MSE Gateway Management Console** (link) — location description: top navigation bar

2. 导航至云原生网关 > 网关列表
   - Element: **Cloud-native Gateway** (menu) — location description: left navigation pane

3. 选择 **China (Beijing)** 地域
   - Element: **China (Beijing)** (dropdown) — location description: top menu bar

4. 在网关列表页面左上角点击 **Create Gateway**
   - Element: **Create Gateway** (button) — location description: upper-left corner of Gateway List page

5. 配置网关参数，包括产品类型、地域、网关名称、实例类型、节点数量、硬件加速、资源组、VPC、网关入口类型、计费方式、可用区位置、可用区和vSwitch、网络访问类型
   - Element: **Gateway Configuration Form** (text_input) — location description: cloud-native gateway purchase page
   - Notes: 其他未列出参数保持默认值

6. 点击 **Buy Now** > **Enable Now** 创建网关
   - Element: **Buy Now** (button) — location description: bottom of configuration form

7. 返回网关列表页面，点击已创建网关的名称
   - Element: **Gateway List** (link) — location description: top navigation bar

8. 在网关入口标签页，点击 **Network Load Balancer (NLB)** 类型的实例ID
   - Element: **Network Load Balancer (NLB)** (link) — location description: Gateway Entrypoint tab
   - Notes: 截图显示NLB详情，包括VIP和vSwitch信息

9. 从NLB详情中获取该可用区的VIP
   - Element: **VIP** (text_input) — location description: NLB details panel

10. 点击vSwitch ID获取所有vSwitch的CIDR块
    - Element: **vSwitch ID** (link) — location description: NLB details panel
    - Notes: 截图显示vSwitch CIDR块

11. 进入工作区管理页面
    - Element: **Workspace Management** (link) — location description: top navigation bar

12. 找到百炼安全存储工作区，在操作列点击 **Manage**
    - Element: **Manage** (button) — location description: Actions column

13. 在终端节点配置页面，点击 **Next Step** 进入区域IP配置页面
    - Element: **Next Step** (button) — location description: top of page

14. 选择步骤1中使用的相同可用区，并输入步骤2中获取的VIP作为区域IP地址
    - Element: **Zone IP Configuration** (text_input) — location description: main content area

15. 点击 **Save** 完成配置
    - Element: **Save** (button) — location description: far right of form

16. 在安全组中，找到与反向终端节点关联的安全组
    - Element: **Security Groups** (link) — location description: top navigation bar

17. 点击安全组名称进入安全组详情页面
    - Element: **Security Group Details** (link) — location description: top navigation bar

18. 在入方向标签页，点击 **Manually Add** 配置新规则
    - Element: **Manually Add** (button) — location description: Inbound tab

19. 设置端口范围与目的为 **All (1/65535)**
    - Element: **All (1/65535)** (radio) — location description: Port Range & Destination section

20. 在源中输入步骤2中获取的VIP，多个VIP用逗号分隔
    - Element: **Source** (text_input) — location description: Source field

21. 点击当前行最右侧的 **Save**
    - Element: **Save** (button) — location description: far right of row

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Product Type | dropdown | No | Subscription, Pay-as-you-go | Supports Subscription and Pay-as-you-go billing models. |
| Region | dropdown | Yes | China (Beijing) | Select China (Beijing), the region where Alibaba Cloud Model Studio is deployed. |
| Gateway Name | text | Yes | — | Enter a custom name. Use a descriptive name to easily identify the purpose of the gateway. |
| Gateway Instance Type | dropdown | Yes | 2-core 4 GB | Select 2-core 4 GB instance type. |
| Number of Gateway Nodes | dropdown | Yes | 2 | Select 2 gateway nodes. |
| Hardware Acceleration | dropdown | Yes | Enable TLS Hardware Acceleration | Select Enable TLS Hardware Acceleration. |
| Resource Group | dropdown | No | — | Select a resource group. |
| VPC | dropdown | Yes | — | Select the same virtual private cloud (VPC) as the reverse endpoint. |
| Gateway Entrypoint Type | dropdown | Yes | Network Load Balancer (NLB) | Select Network Load Balancer (NLB). |
| Gateway Entrypoint Billing Method | dropdown | Yes | Pay-by-usage | Select Pay-by-usage billing method. |
| Zone Location | dropdown | Yes | — | Select the zones and vSwitches that are consistent with the VPC. Select at least two zones. |
| Network Access Type | dropdown | Yes | Private Network | Select Private Network access type. |

### VPC API访问 (Access APIs over VPC)

**Navigation**: Console > VPC > Interface Endpoint > Create Endpoint

**Prerequisites**:
- VPC already created
- Model Studio service region known
- API key obtained
- Enterprise identity verification completed (for cross-region connections between Chinese mainland and other regions)

**Steps**:

1. 登录终端节点控制台
   - Element: **Endpoint console** (link) — location description: top navigation bar

2. 选择您的Model Studio服务所在地域
   - Element: **Region** (dropdown) — location description: top navigation bar
   - Notes: 可用地域：China (Beijing), Singapore

3. 在接口终端节点标签页点击 **Create Endpoint**
   - Element: **Create Endpoint** (button) — location description: Interface Endpoint tab

4. 配置终端节点参数，包括地域、终端节点名称、终端节点类型、终端节点服务、VPC、可用区和vSwitch、安全组
   - Element: **Endpoint Name** (text_input) — location description: form fields
   - Notes: 其他参数使用默认值

5. 选择 **Alibaba Cloud Service** 并搜索 **com.aliyuncs.dashscope**
   - Element: **com.aliyuncs.dashscope** (menu) — location description: search box

6. 选择要访问Model Studio的VPC
   - Element: **VPC** (dropdown) — location description: form fields

7. 为高可用性选择至少两个不同可用区的vSwitch
   - Element: **Zone and vSwitch** (dropdown) — location description: form fields
   - Notes: 防止单个可用区故障导致服务中断

8. 选择一个安全组与终端节点ENI关联
   - Element: **Security Group** (dropdown) — location description: form fields
   - Notes: 确保允许80端口(HTTP)和443端口(HTTPS)的入站访问

9. 点击 **Create** 完成创建
   - Element: **Create** (button) — location description: bottom of form

10. 从详情页面获取终端节点服务域名
    - Element: **Default Domain Name** (text_input) — location description: details page
    - Notes: 对于HTTPS，请使用自定义域名

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Region | dropdown | Yes | China (Beijing), Singapore | Based on your Model Studio service region |
| Endpoint Name | text | Yes | — | Enter a custom name, such as modelstudio-privatelink-endpoint |
| Endpoint Type | radio | Yes | Interface Endpoint | Select Interface Endpoint |
| Endpoint Service | menu | Yes | Alibaba Cloud Service | Search for and select com.aliyuncs.dashscope |
| VPC | dropdown | Yes | — | Select the VPC from which you want to access Model Studio |
| Zone and vSwitch | dropdown | Yes | — | Select vSwitches in at least two different zones for high availability |
| Security Group | dropdown | Yes | — | Select a security group to associate with the endpoint ENI |

### AI审核 (Input and Output AI Guardrail)

**Navigation**: Security management > Content Moderation Settings

**Prerequisites**:
- API key configured (DASHSCOPE_API_KEY environment variable)
- Service-linked role (SLR) permissions granted
- Access to the Model Studio console

**Steps**:

1. 进入购买页面并创建套餐
   - Element: **Purchase** (link) — location description: top navigation panel

2. 点击 **Buy Now** 激活服务
   - Element: **Buy Now** (button) — location description: purchase page

3. 导航至安全管理页面
   - Element: **Security management** (link) — location description: left navigation panel

4. 点击 **Deauthorization** 按钮以启用内容审核设置
   - Element: **Deauthorization** (button) — location description: main content area
   - Notes: 如果页面显示授权确认，可跳过此步骤

5. 确认授权
   - Element: **Confirm** (button) — location description: confirmation dialog

### 工作区权限 (Permission Management)

**Navigation**: Console > Model Studio > Workspace Management

**Prerequisites**:
- An Alibaba Cloud account or RAM user with appropriate permissions
- Access to the RAM console
- Workspace creation requires root account or super administrator privileges

**Steps**:

1. 登录Model Studio控制台
   - Element: **Alibaba Cloud Model Studio console** (link) — location description: upper-right corner

2. 选择目标地域并进入工作区管理页面
   - Element: **Workspace Management** (link) — location description: upper-right corner

3. 在右上角点击 **Add Workspace**
   - Element: **Add Workspace** (button) — location description: upper-right corner

4. 在对话框中输入工作区名称
   - Element: **Workspace name input field** (text_input) — location description: dialog box

5. 点击 **OK** 确认创建工作区
   - Element: **OK** (button) — location description: dialog box

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Workspace name | text | Yes | — | The name of the new workspace to be created |

### MSE网关配置 (Configure MSE Cloud-native Gateway)

**Navigation**: Console > MSE > Cloud-native Gateways > Gateway List > [Gateway Name] > Route Management > Services > Create Service

**Prerequisites**:
- Created a gateway
- Configured resources in a private network

**Steps**:

1. 登录MSE网关管理控制台
   - Element: **MSE Gateway Management Console** (link) — location description: top of page

2. 导航至网关列表并选择已创建的网关
   - Element: **Cloud-native Gateways** (menu) — location description: left navigation panel

3. 从云原生网关菜单中选择 **Gateway List**
   - Element: **Gateway List** (menu) — location description: left navigation panel

4. 点击网关名称打开其详情
   - Element: **[Gateway Name]** (link) — location description: main content area

5. 进入路由管理部分
   - Element: **Route Management** (tab) — location description: left navigation panel

6. 在服务标签页点击 **Create Service**
   - Element: **Create Service** (button) — location description: top-right corner

7. 输入服务配置详情，包括服务来源、名称、端口、域名和TLS模式
   - Element: **Service source** (dropdown) — location description: form fields
   - Notes: 服务来源必须设置为 DNS domain name

8. 完成表单并点击 **OK** 保存
   - Element: **OK** (button) — location description: bottom of form
   - Notes: 健康检查可能需要时间；等待状态显示 Healthy

9. 在路由标签页，点击 **Create Route**
   - Element: **Create Route** (button) — location description: top-right corner

10. 配置路由参数，包括路由名称、域名、路径、路由引导和后端服务
    - Element: **Route name** (text_input) — location description: form fields

11. 点击 **Save and Publish** 激活路由
    - Element: **Save and Publish** (button) — location description: bottom of form

12. 登录阿里云百炼
    - Element: **Alibaba Cloud Model Studio** (link) — location description: top of page

13. 进入工作区管理页面
    - Element: **Workspace Management** (link) — location description: top of page

14. 找到安全存储工作区并点击 **Manage**
    - Element: **Manage** (button) — location description: Operations column

15. 反复点击 **Next Step** 直到到达资源配置页面
    - Element: **Next Step** (button) — location description: bottom of page

16. 确认Elasticsearch、ADB和OSS配置并点击 **Activate**
    - Element: **Activate** (button) — location description: bottom of page
    - Notes: 等待确认消息：Activated Successfully

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Service source | dropdown | Yes | DNS domain name | Determines how the backend service endpoint is resolved. Select DNS domain name to use DNS resolution. |
| Service name | text | Yes | — | Custom name for the service. Use a consistent naming convention to identify the service purpose. |
| Service port | text | Yes | — | The port number of your Elasticsearch instance. Obtain from the Elasticsearch Instances page. |
| Domain name list | text | Yes | — | The domain name of your Elasticsearch instance. Obtain from the secure storage workspace configuration. |
| TLS mode | dropdown | Yes | Close | Set to Close to disable TLS encryption. |
| Route name | text | Yes | — | Custom name for the route. Use a consistent naming convention to identify the route purpose. |
| Domain name | text | Yes | — | Enter the domain name of your Elasticsearch instance. Click Create Domain Name to add it. |
| Path | text | Yes | / | The path to match for routing. Enter / for root path. |
| Routing guide | text | Yes | Single service | Specifies that this route forwards to a single backend service. |
| Backend service | dropdown | Yes | — | Select the service and port previously created. |

### VPC资源配置 (Configure Resources in a VPC)

**Navigation**: Console > Workspaces > Manage Secure Storage Workspace > Resource Configuration

**Prerequisites**:
- Zone IP addresses have been configured

**Steps**:

1. 登录OSS控制台
   - Element: **OSS console** (link) — location description: top-right corner

2. 在左侧导航栏点击 **Buckets**
   - Element: **Buckets** (menu) — location description: left navigation panel

3. 在创建Bucket面板点击 **Create Bucket**
   - Element: **Create Bucket** (button) — location description: main content area

4. 输入Bucket名称和地域
   - Element: **Bucket name** (text_input) — location description: Create Bucket panel
   - Notes: 输入 'bailian-safe-workspace-oss-access' 作为Bucket名称；选择 'China (Beijing)' 作为地域

5. 点击 **Complete creation**
   - Element: **Complete creation** (button) — location description: Create Bucket panel

6. 点击Bucket名称 **bailian-safe-workspace-oss-access**
   - Element: **bailian-safe-workspace-oss-access** (link) — location description: Buckets page

7. 导航至Bucket配置 > Bucket标签
   - Element: **Bucket tags** (menu) — location description: left navigation panel

8. 点击 **Create tag**
   - Element: **Create tag** (button) — location description: Bucket tags page

9. 添加标签，键为 **bailian-safe-workspace-oss-access**，值为 **ReadAndWrite**
   - Element: **Tag key** (text_input) — location description: Create tag form
   - Notes: 使用代码格式: <code>bailian-safe-workspace-oss-access</code> 和 <code>ReadAndWrite</code>

10. 点击 **Save** 完成配置
    - Element: **Save** (button) — location description: Create tag form

11. 进入工作区页面
    - Element: **Workspaces** (link) — location description: top navigation bar

12. 在操作列点击 **Manage Secure Storage Space**
    - Element: **Manage Secure Storage Space** (button) — location description: Workspace list

13. 点击 **Next Step** 两次到达资源配置页面
    - Element: **Next Step** (button) — location description: top-right corner

14. 通过点击 **Authorize** 授权百炼访问OSS
    - Element: **Authorize** (button) — location description: OSS configuration section

15. 选择Bucket **bailian-safe-workspace-oss-access**
    - Element: **bailian-safe-workspace-oss-access** (dropdown) — location description: OSS configuration section

16. 点击 **Save** 完成OSS配置
    - Element: **Save** (button) — location description: bottom of the page

17. 登录AnalyticDB for PostgreSQL控制台
    - Element: **AnalyticDB for PostgreSQL console** (link) — location description: top-right corner

18. 点击 **Buy instance**
    - Element: **Buy instance** (button) — location description: upper-right corner

19. 配置实例参数，包括地域、可用区、数据库引擎版本、实例版本、向量引擎优化、VPC和vSwitch
    - Element: **Region and zone** (dropdown) — location description: Purchase form
    - Notes: 选择 China (Beijing)；选择 Beijing Zone G, H, 或 I 之一；使用 High-availability Edition；启用 Vector engine optimization；选择与之前配置相同的VPC和vSwitch

20. 点击 **Buy Now** 创建ADB实例
    - Element: **Buy Now** (button) — location description: bottom of purchase form

21. 等待状态变为 **Running**
    - Element: **Running** (label) — location description: ADB instance details

22. 返回工作区页面并管理安全存储工作区
    - Element: **Workspaces** (link) — location description: top navigation bar

23. 点击 **Next Step** 两次到达资源配置页面
    - Element: **Next Step** (button) — location description: top-right corner

24. 通过点击 **Authorize** 授权百炼访问ADB
    - Element: **Authorize** (button) — location description: ADB configuration section

25. 选择ADB实例ID
    - Element: **ADB instance ID** (dropdown) — location description: ADB configuration section

26. 点击 **Save** 完成ADB配置
    - Element: **Save** (button) — location description: bottom of the page

27. 登录阿里云Elasticsearch控制台
    - Element: **Alibaba Cloud Elasticsearch console** (link) — location description: top-right corner

28. 在左侧导航栏点击 **Elasticsearch instances**
    - Element: **Elasticsearch instances** (menu) — location description: left navigation panel

29. 点击 **Create** 开始实例创建
    - Element: **Create** (button) — location description: top-right corner

30. 配置实例参数，包括地域、可用区、可用区数量、VPC、vSwitch、实例类型、Elasticsearch版本、用户名和密码
    - Element: **Region and Zones** (dropdown) — location description: Create instance form
    - Notes: 选择 China (Beijing)；选择两个可用区；使用 Kernel-enhanced Edition；设置Elasticsearch版本为 7.10；安全记录密码

31. 点击 **Buy Now** 创建Elasticsearch实例
    - Element: **Buy Now** (button) — location description: bottom of purchase form

32. 等待状态显示 **Normal**
    - Element: **Normal** (label) — location description: Elasticsearch instance details

33. 打开Elasticsearch实例详情页面
    - Element: **Elasticsearch instance name** (link) — location description: Elasticsearch instances page

34. 导航至安全配置 > VPC内网白名单
    - Element: **VPC internal-facing whitelist** (menu) — location description: left navigation panel

35. 点击 **Modify** 编辑白名单
    - Element: **Modify** (button) — location description: VPC internal-facing whitelist page

36. 点击 **Add IP whitelist group** 并输入vSwitch CIDR块
    - Element: **Add IP whitelist group** (button) — location description: VPC internal-facing whitelist page
    - Notes: 使用之前步骤获取的CIDR块

37. 返回工作区页面并管理安全存储工作区
    - Element: **Workspaces** (link) — location description: top navigation bar

38. 点击 **Next Step** 到达资源配置页面
    - Element: **Next Step** (button) — location description: top-right corner

39. 输入Elasticsearch实例ID、用户名和密码
    - Element: **Instance ID** (text_input) — location description: Elasticsearch configuration section
    - Notes: 输入实例ID；使用 'elastic' 作为用户名；输入创建时设置的密码

40. 点击 **Save** 完成Elasticsearch配置
    - Element: **Save** (button) — location description: bottom of the page

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Bucket name | text | Yes | — | The name of the OSS bucket to be created. Must be unique across all buckets in Alibaba Cloud. |
| Region | dropdown | Yes | China (Beijing) | The geographical location where the OSS bucket will be hosted. |
| Tag key | text | Yes | — | The key for the bucket tag used to authorize Model Studio access. |
| Tag value | text | Yes | — | The value for the bucket tag used to authorize Model Studio access. Must be 'ReadAndWrite'. |
| Origin | text | Yes | — | The origin domain that is allowed to access OSS resources via CORS. Use '*bailian.console.aliyun.com'. |
| Allowed methods | checkbox | Yes | GET, POST, PUT, DELETE | The HTTP methods allowed for cross-origin requests to OSS. |
| Product type | dropdown | No | — | The product type for AnalyticDB instance based on business needs. |
| Region and zone | dropdown | Yes | China (Beijing), Beijing Zone G, Beijing Zone H, Beijing Zone I | The region and availability zone for the AnalyticDB instance. |
| Database engine version | dropdown | Yes | 6.0 Standard Edition | The version of the database engine to use. |
| Instance edition | dropdown | No | High-availability Edition | The edition of the instance. We recommend High-availability Edition. |
| Vector engine optimization | dropdown | Yes | Enabled | Whether vector engine optimization is enabled for the instance. |
| Virtual private cloud (VPC) | dropdown | Yes | — | The VPC to which the ADB instance belongs. Must match the VPC used in previous steps. |
| vSwitch | dropdown | Yes | — | The vSwitch within the VPC to which the ADB instance belongs. |
| Regions and Zones | dropdown | Yes | China (Beijing), Beijing Zone H, Beijing Zone G, Beijing Zone L | The region and availability zone for the Elasticsearch instance. |
| Number of zones | dropdown | Yes | Two zones | The number of availability zones for high availability. |
| Instance type | dropdown | Yes | Kernel-enhanced Edition | The type of Elasticsearch instance to create. |
| Elasticsearch version | dropdown | Yes | 7.10 | The version of Elasticsearch to use. |
| Username | text | Yes | elastic | The username for logging into the Elasticsearch instance. |
| Password | text | Yes | — | The password for logging into the Elasticsearch instance. Must be recorded securely. |
| Instance ID | text | Yes | — | The unique identifier of the Elasticsearch instance. |
| Account | text | Yes | elastic | The account name for accessing the Elasticsearch instance. |

## 常见问题

Q: 如何在Windows系统中验证API密钥环境变量是否设置成功？
A: 打开命令提示符(CMD)或PowerShell，输入 `echo %DASHSCOPE_API_KEY%`（CMD）或 `echo $env:DASHSCOPE_API_KEY`（PowerShell），如果返回您的API密钥值，则表示设置成功。

Q: 私有链接连接状态长时间显示“连接中”怎么办？
A: 请检查VPC配置是否符合要求（北京地域、跨G/H/L任意两可用区、各可用区至少一个vSwitch），确认安全组无其他组件且无规则，同时确保终端节点服务已正确激活。

Q: 区域IP配置时如何获取正确的VIP地址？
A: 需要先在MSE网关管理控制台创建网关，然后在网关入口标签页点击NLB实例ID，在NLB详情面板中查看VIP地址。该VIP必须与配置区域IP时选择的可用区一致。

Q: AI内容审核服务是否会产生额外费用？
A: 是的，AI内容审核服务采用按量计费模式，请求不足1000 tokens按1000 tokens计费，每日结算。如未使用则不产生费用。

Q: 工作区创建后能否修改其类型（如从普通工作区改为安全存储工作区）？
A: 不能。工作区类型在创建时确定，创建后无法修改。如需安全存储功能，必须在创建工作区时选择“Secure Storage”类型。

## 计费说明

### 计费模式
- 导出API密钥为环境变量：免费
- 私有链接：免费（但依赖安全存储工作区激活）
- 区域IP配置：按量付费（pay-by-usage）
- VPC API访问：使用PrivateLink、CEN和Private Zone可能产生额外费用
- AI审核：按token计费（per_token）
- 工作区权限：按请求计费（per_request），每月100万tokens免费额度
- MSE网关配置：免费（但依赖安全存储工作区激活）
- VPC资源配置：按实例小时计费（per_instance_hour）

### 价格参考
| 服务 | 计费项 | 价格 |
|------|--------|------|
| 区域IP配置 | 标准实例 | See Standard instance billing overview |
| VPC API访问 | PrivateLink/CEN/Private Zone | Additional fees apply |
| AI审核 | 标准层 | 不足1000 tokens按1000 tokens计费 |
| 工作区权限 | 默认层 | 0.002 元/千tokens（输入和输出） |
| VPC资源配置 | OSS/ADB/Elasticsearch | 按量计费，具体价格参考官网 |

### 免费额度
- AI审核：无免费额度
- 工作区权限：每月100万tokens免费
- VPC资源配置：无免费额度

### 计费注意事项
- AI审核服务每日结算，未使用不收费
- VPC资源配置创建后按实际使用时长计费，停止服务仍需支付费用直至释放
- 工作区API密钥在2026年3月25日后创建的将归属于阿里云账号
- Gateway计费方式为按量付费，详情参考标准实例计费概述