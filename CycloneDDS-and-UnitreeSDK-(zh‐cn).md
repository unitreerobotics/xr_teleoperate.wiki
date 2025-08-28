<div align="center">
  <h1 align="center">Cyclone DDS and Unitree SDK</h1>
</div>

## 0. **机器人控制需要好的通信**

现代机器人不是单芯片的小玩具，而是**多处理器/多传感器/多执行器**的复杂系统：感知在一处、决策在一处、执行在另一处，信息必须在这些地方**可靠、低延迟、可控**地流动。

在机器人系统里，我们发现：Socket 太原始、HTTP 太慢、MQTT 太轻。那么，有没有一种“现成的、被工业界验证过”的方案，能满足我们对 **实时性、可靠性、跨平台互通** 的需求呢？

这就引出了 **DDS（Data Distribution Service）** 。DDS 并不是为机器人专门设计的。它由 OMG 在 1990 年代提出，最初用于飞行控制、舰艇作战、工业自动化等对实时性和可靠性要求极高的分布式系统。正因为在这些严苛场景中被验证过，DDS 才自然成为机器人多传感器、多执行器通信的理想选择。

## 1. 什么是 DDS，CycloneDDS

数据分发服务（Data Distribution Service,  DDS）是一种面向数据的分布式通信中间件标准，定义了数据发布、订阅、过滤、传输和管理的 API 和通信语义。DDS 不仅仅是一个 **“发布-订阅”的消息传递机制**，它更像是一块**全局共享白板（Global Data Space）** ：所有节点都能在上面发布或读取数据，而不用关心对方在哪台机器上、用什么语言写的代码。

简而言之，DDS 是一种通信标准，它通过 **Domain（领域 ID）** 、**Topic（话题名称）** 、**数据类型（IDL 定义）**  和 **QoS 配置** 来唯一确定通信的 **数据内容** 和 **传输机制**，从而在分布式节点之间建立起符合需求的发布-订阅数据通道。通俗理解下，

- **Domain（领域 ID）** → 决定“在哪个会议室讨论”

  想象一下，不同的机器人应该在不同“会议室”里讨论：一个房间讨论 unitree g1，另一个房间讨论 unitree h1_2；一个房间讨论真机部署，另一个房间讨论虚拟仿真。从而（避免不同应用相同话题）数据之间互相干扰。

  Domain ID 就是房间号，这样即使在同一个二层广播域下，也保证不会把不同机器人的信息混在一起。

- **Topic （话题名称）**  → 决定“聊的主题是什么”

  是传感器数据、控制命令还是摄像头图像？

  只有认得同一个 Topic 的人，才会听懂并接收这段信息。
- **数据类型 （IDL 定义）** → 决定“这段信息的内容格式和结构”

  话题定好了，还要统一用什么语言交流：是字符串？数组？还是一个带多个字段的结构体？

  为了跨语言（C、C++、Python…）通信，DDS 使用 **IDL（接口描述语言）**  来定义数据结构。IDL 就像一份“多语言翻译字典”，规定好字段名称和类型，代码生成器会自动翻译成对应语言的类或结构
- **QoS 配置** → 决定“交流的规则和约束条件”

  最后，还得规定交流方式：是随意发送、严格确认，还是必须实时送达且不漏任何一条？

  这些就是 QoS（Quality of Service）配置，它让通信既能适应“传感器数据高频刷新”，也能应对“关键控制指令必须可靠送达”的需求。
<div align="center">
  <a href="https://www.dds-foundation.org/what-is-dds-3/" target="_blank">
    <img src="https://github.com/user-attachments/assets/7636dcc0-a431-4710-94c6-a266e05e02e3" alt="dds" width="50%">
  </a>
</div>

上述所说的 DDS 是**概念标准**，而 **Eclipse Cyclone DDS** 是一个非常高效且稳健的 [OMG ](https://www.omg.org/)合规数据分发服务（DDS）标准的**具体实现**。Eclipse Cyclone DDS 是 ROS2 官方支持的 RMW 之一，宇树科技机器人官方 SDK [unitree_sdk2](https://github.com/unitreerobotics/unitree_sdk2) 和 [unitree_sdk2_python](https://github.com/unitreerobotics/unitree_sdk2_python) 也选用了它作为通信机制。正因为使用了相同的通信中间件，所以宇树官方 SDK 可以在一些修改后与 ROS2 进行通信（请参考 [ros2_communication_routine](https://support.unitree.com/home/zh/G1_developer/ros2_communication_routine)）。

## 2. DDS 库之间的关系

前面我们已经知道：DDS 是一个通信标准，而 Eclipse Cyclone DDS 是它的一个具体实现。那么问题来了：要在机器人里真正用起来，我们到底需要哪些库？这些库之间又是什么关系？理解这些关系很重要，因为在编写代码、调用 API、或者配置 SDK 的时候，你会遇到 C++、Python 等多种不同语言的接口，如果不搞清楚，很容易混淆。

- [cyclonedds](https://github.com/eclipse-cyclonedds/cyclonedds)

  Eclipse Cyclone DDS 的 **核心 C 库。** 实现了 OMG DDS 标准，提供 C-API 供应用程序使用。同时包含 **idlc（IDL 编译器）** ，用于将 `.idl` 文件生成语言绑定代码，以及 **性能测试工具**，方便评估延迟、吞吐量等指标。
- [cyclonedds-cxx](https://github.com/eclipse-cyclonedds/cyclonedds-cxx)

  Eclipse Cyclone DDS 的 **C++ 绑定库。** 在核心 C 库基础上提供现代 C++ 接口（RAII、强类型封装等），让开发者可以用更符合 C++ 习惯的方式调用 DDS API。
- [cyclonedds-python](https://github.com/eclipse-cyclonedds/cyclonedds-python)

  Eclipse Cyclone DDS 的 **Python 绑定库。** 通过 Pythonic 的 API 访问 DDS 功能，适合快速原型开发、测试或脚本化机器人控制。
- [unitree_sdk2](https://github.com/unitreerobotics/unitree_sdk2)

  宇树科技官方 C++ 版本机器人通信控制库。该库的 `thirdparty` 代码目录下已经提供了 cyclonedds  **核心 C 库** 、**C++ API 绑定库** 及它们对应的头文件（版本为 0.10.2），另外也包含了宇树机器人控制需要的 **IDL 类型定义**头文件。因此，不需要自己手动去下载 cyclonedds **核心 C 库**以及 **C++ API 绑定库**即可正常使用。
- [unitree_sdk2_python](https://github.com/unitreerobotics/unitree_sdk2_python)

  宇树科技官方 Python 版本机器人通信控制库。该库的代码中使用 `from cyclonedds.xxx import xxx` 语句引用了 `cyclonedds` 库。因此克隆到本地后，如果想正常使用，还需要安装该依赖库。安装方式有两种：一种是使用  `pip install cyclonedds==0.10.2` 命令从 PyPI 直接安装宇树默认指定版本库；另一种是使用 3.3 Python Binding 一节开头提到的源码编译安装。
- [unitree_dds_wrapper](https://github.com/Agnel-Wang/unitree_dds_wrapper)

  宇树科技私人 Python 版本机器人通信控制库。与 unitree_sdk2_python 的作用等同。
- 即便不使用 unitree_sdk2_python，只使用 C++ 版本的 unitree_sdk2 的情况下，如果想要在终端中使用 `cyclonedds ps`, `cyclonedds subscribe topic_name` ​等命令，也需要按照 3.3 Python Binding 一节的方法来安装 Python 版本的 API 绑定库。

## 3. 安装

### 3.1 核心 C 库

[cyclonedds](https://github.com/eclipse-cyclonedds/cyclonedds)

```bash
cd ~
mkdir testdds & cd testdds
git clone https://github.com/eclipse-cyclonedds/cyclonedds.git
# 注意，为了避免使用c++/python的API库出兼容错误，尽可能保证核心C库和后续的C++和python库版本号一致
# 比如，此处切换至宇树科技使用的 0.10.2 版本
cd cyclonedds
git checkout tags/0.10.2
# 创建编译，安装目录
mkdir build install && cd build

# CMAKE_INSTALL_PREFIX用于指定编译后的安装路径，此处安装到手动创建的install目录
cmake .. -DCMAKE_INSTALL_PREFIX=../install
# 为方便，也可以安装到系统目录
cmake .. -DCMAKE_INSTALL_PREFIX=/usr/local/

# 如果在系统目录安装，下述命令可以添加 sudo 以提升写入权限
cmake --build . --target install

# 查看安装目录结构
cd ~/testdds/cyclonedds/install
tree -L 2
├── bin
│   ├── ddsperf      
│   └── idlc          # idl编译器，将`*.idl`文件编译生成为目标语言的源码（默认 C，若安装了 C++ 绑定则可生成 C++），链接到 lib/libddsc.so 和 lib/libcycloneddsidl.so.0
├── include
│   ├── dds           # 运行时/平台抽象（ddsrt）与内部实现（ddsi）头。多数应用不需要直接包含这些内部头，但打包时常会一起安装
│   ├── ddsc          # C语言公开 API 文件 dds.h，链接到 lib/libddsc.so
│   ├── idl           # IDL 抽象/工具层。业务代码不需要直接包含
│   └── idlc          # 编译器的接口/选项定义。业务代码不需要直接包含
├── lib
│   ├── cmake
│   ├── libcycloneddsidl.so -> libcycloneddsidl.so.0             # 编译期用
│   ├── libcycloneddsidl.so.0 -> libcycloneddsidl.so.0.10.2      # 运行阶段，主版本号
│   ├── libcycloneddsidl.so.0.10.2                               # idl实际库文件
│   ├── libddsc.so -> libddsc.so.0
│   ├── libddsc.so.0 -> libddsc.so.0.10.2
│   ├── libddsc.so.0.10.2                                        # C 运行库
│   ├── libdds_security_ac.so                                    # 按照 OMG DDS Security 规范的三个插件：访问控制（AccessControl）
│   ├── libdds_security_auth.so                                  # 认证（Authentication）
│   ├── libdds_security_crypto.so                                # 加解密（Cryptographic）
│   └── pkgconfig
└── share
    └── doc           # 文档
```

备注

> `-DCMAKE_INSTALL_PREFIX` 参数指定安装目录，即当你运行 `make install` 或 `cmake --build . --target install` 时，构建生成的文件将被安装到指定的目录。

从安装目录结构可以看出，分为 `bin,include,lib` 三个目录。主要编译产生了核心 C 共享库的 `libddsc.so`、`libcycloneddsidlc.so`、`libcycloneddsidl.so` 等文件。

### 3.2 C++ Binding

**[cyclonedds-cxx](https://github.com/eclipse-cyclonedds/cyclonedds-cxx)**

```bash
# c++ version
cd ~/testdds
git clone https://github.com/eclipse-cyclonedds/cyclonedds-cxx.git
cd cyclonedds-cxx
git checkout tags/0.10.2
mkdir build && cd build

# CMAKE_INSTALL_PREFIX用于指定编译后的安装路径，此处同样安装到核心 C 库的install目录，方便 idlc 命令做环境查找。
# 另外，DCMAKE_PREFIX_PATH 应为核心 C 库安装目录
cmake -DCMAKE_INSTALL_PREFIX="$HOME/testdds/cyclonedds/install" -DCMAKE_PREFIX_PATH="$HOME/testdds/cyclonedds/install" ..
# 为方便，也可以安装到系统目录。此处假设核心 C 库安装到系统路径
cmake -DCMAKE_INSTALL_PREFIX=/usr/local -DCMAKE_PREFIX_PATH=/usr/local ..

# 如果在系统目录安装，下述命令可以添加 sudo 以提升写入权限
cmake --build . --target install

# 下面是安装在install目录的文件结构信息
cd ~/testdds/cyclonedds/install/
tree -L 2
# 以下内容去除了原核心 C 库的安装文件
.
├── include
│   ├── ddscxx     # C++ API 的头文件目录 dds.hpp
├── lib
│   ├── cmake
│   ├── libcycloneddsidlcxx.so -> libcycloneddsidlcxx.so.0
│   ├── libcycloneddsidlcxx.so.0 -> libcycloneddsidlcxx.so.0.10.2
│   ├── libcycloneddsidlcxx.so.0.10.2       # IDL 编译器的 C++ 后端库
│   ├── libddscxx.so -> libddscxx.so.0
│   ├── libddscxx.so.0 -> libddscxx.so.0.10.2
│   ├── libddscxx.so.0.10.2                 # C++ 运行库
└── share
    └── doc
```

备注

`-DCMAKE_PREFIX_PATH` 用于指定一个或多个路径，这些路径将被添加到 CMake 的搜索路径中，用于查找依赖的库、包和其他项目。

错误说明

> 如果 c++ binding 安装时，没有安装到C库安装目录，那么使用 `~/testdds/cyclonedds/install/bin/idlc` 可执行命令并辅以 `-l cxx` 参数时，会出现：
>
> `Cannot load generator libcycloneddsidlcxx.so: libcycloneddsidlcxx.so: cannot open shared object file: No such file or directory idlc: cannot load generator cxx` ​错误。解决方法是手动添加该库目录到系统库路径环境变量中：
>
> `export LD_LIBRARY_PATH=~/testdds/cyclonedds-cxx/install/lib:$LD_LIBRARY_PATH`​

### 3.3 Python Binding

**[cyclonedds-python](https://github.com/eclipse-cyclonedds/cyclonedds-python)**

```bash
# 若用 PyPI 预编译包，通常无需本地C库。源码安装 python 绑定库要使用上述安装的核心C库，此处使用CYCLONEDDS_HOME环境变量来指定核心库的安装路径
# 故该路径应等同于 C++ Binding 安装时的 DCMAKE_INSTALL_PREFIX 的值
# 可以将该命令放入~/.bashrc文件中，否则在新的终端中cyclonedds可能因为寻找不到库文件而报错
export CYCLONEDDS_HOME="$HOME/testdds/cyclonedds/install"
# 如果在系统安装了核心C库，那么命令如下所示
export CYCLONEDDS_HOME="/usr/local/"

cd ~/testdds
# 源码安装Python binding for Eclipse Cyclone DDS, 指定宇树科技默认版本
pip install git+https://github.com/eclipse-cyclonedds/cyclonedds-python@0.10.2
# pypi安装，指定宇树科技默认版本
pip install cyclonedds==0.10.2
```

错误说明

> ```bash
> $ pip install git+https://github.com/eclipse-cyclonedds/cyclonedds-python
> Collecting git+https://github.com/eclipse-cyclonedds/cyclonedds-python
>   Cloning https://github.com/eclipse-cyclonedds/cyclonedds-python to /tmp/pip-req-build-qe39cinw
>   Running command git clone --filter=blob:none --quiet https://github.com/eclipse-cyclonedds/cyclonedds-python /tmp/pip-req-build-qe39cinw
>   Resolved https://github.com/eclipse-cyclonedds/cyclonedds-python to commit 82985936da79eab94d2e2db865b3d8cc2cf2ef31
>   Installing build dependencies ... done
>   Getting requirements to build wheel ... error
>   error: subprocess-exited-with-error
>   
>   × Getting requirements to build wheel did not run successfully.
>   │ exit code: 1
>   ╰─> [1 lines of output]
>       Could not locate cyclonedds. Try to set CYCLONEDDS_HOME or CMAKE_PREFIX_PATH
>       [end of output]
>   
>   note: This error originates from a subprocess, and is likely not a problem with pip.
> error: subprocess-exited-with-error
>
> × Getting requirements to build wheel did not run successfully.
> │ exit code: 1
> ╰─> See above for output.
>
> note: This error originates from a subprocess, and is likely not a problem with pip.
> ```
>
> 说明 `CYCLONEDDS_HOME` 未设置成功，可能会发生在 `export CYCLONEDDS_HOME=xx` 命令执行后，未在该终端下及时安装 pip 包，环境变量在切换终端后失效，导致安装时找不到核心 C 库路径。解决方法是再次设置该变量即可：
>
> `export CYCLONEDDS_HOME="<cyclonedds-install-location>"`​

### 3.4 命令行工具

Python Binding 还提供了一系列的终端高级命令供用户使用，详细内容可以参考该网页：[The cyclonedds command line tool](https://cyclonedds.io/docs/cyclonedds-python/latest/tools.html)。而在 Cyclone DDS 的 C 和 C++ 生态系统中，目前并没有提供类似 `cyclonedds` 的命令行工具。以下是 `cyclonedds` 几个常用子命令介绍：

|命令|介绍|
| :----: | :----------------------------------: |
|​`cyclonedds ls`​|显示 DDS 系统中的实体及其 QoS 设置|
|​`cyclonedds ps`​|列出 DDS 系统中的应用程序、话题|
|​`cyclonedds subscribe topic_name`​|动态订阅一个话题，并实时显示数据|

## 4. 网络配置

到这里，我们已经把 DDS 库之间的关系理清楚并成功安装完毕。不过，光有库还不够。要让分布在不同计算节点上的进程真正“说上话”，底层的 **网络配置** 也同样关键。毕竟 DDS 的通信机制依赖于自动发现和高效的数据传输，如果网络层没有配置好，即使 API 正常调用，节点之间也可能互相“听不见”。所以在进入具体编程之前，我们还需要先了解 CycloneDDS 在网络层面的通信原理和配置方法。

### 4.1 概念说明

|层号|层名称|主要作用|关键标识/寻址要素|举例|
| :--: | :--------: | :-------------------------------: | :----------------------: | :------------------------------: |
|5|应用层|定义应用协议和数据格式|应用协议|HTTP, DDS, MQTT|
|4|传输层|端到端进程通信，区分不同应用进程|端口号 (0–65535)|TCP 80(HTTP)，UDP 7400(DDS)|
|3|网络层|实现跨网寻址和转发，找到目标主机|IP 地址 (IPv4 / IPv6)|192.168.123.10 → 192.168.123.20|
|2|数据链路层|在同一二层网络内传输，点到点交付|MAC 地址 (48 位)|AA:BB:CC:DD:EE:FF|
|1|物理层|把 0/1 转换为电信号或无线电波传输|物理媒介 (网线/无线电波)|RJ45 网线，WiFi，光纤|

#### 4.1.1 自动发现

要让分布在不同计算节点上的进程建立 DDS 通信，第一步就是彼此能发现对方的存在。否则就好比两个人虽然在同一个房间，却根本不知道对方在讲话，自然也无法交换信息。这一步骤在 DDS 里被称为 **自动发现（Discovery）** 。一旦自动发现阶段失败，DDS 就不会建立通信，所以它是整个通信能否顺利进行的前提。Cyclone DDS 自动发现依赖于 **UDP 组播能否到达**。因此一般情况下，**只有处于同一个二层广播域（一般对应于同一 VLAN）的节点才能互相发现**（要么网络层已配置支持组播转发，或者配置 `Discovery/Peers` 列表（即“单播发现”）跨三层网络工作）。不同二层广播域之间天然存在**数据链路层**上的“**物理隔离**”：这种隔离是硬性边界，不经三层转发和组播路由配置是打不通的。

在同一二层广播域内，若所有应用共享同一通信域，那么不同用途的数据流可能会相互干扰。DDS 通过 **Domain ID** 提供**应用层**的**逻辑隔离**：只有 Domain ID 相同的节点才会互相发现与通信。Domain ID 是 DDS 的一个逻辑分区标识（受 65535 端口上限约束，`id` 落在 0–231 区间更稳妥），它类似一个“频道号”或“聊天室号”：

- **相同 Domain ID** → 在同一个逻辑分区，能够互相发现并传输数据；
- **不同 Domain ID** → 处于完全隔离的逻辑空间，即使在同一 二层广播域，也互相不可见。

这样就可以在不更改物理网络拓扑的情况下，把多个应用或机器人系统分成互不干扰的通信组。此处曾经有一个实用示例：

> 有一次在调试模式下进行机器人关节控制时，我们遇到一个严重的问题：电机关节出现了剧烈的抖动。经过排查后发现，根源并不在控制算法，而是出在网络环境。
>
> 一般情况下，使用 Unitree SDK 控制宇树机器人时的 Domain ID 都默认为 `0`，例如
>
> ```python
> # https://github.com/unitreerobotics/unitree_sdk2_python/blob/18b9ef8e57e69b73c5e9b301b8481fce16a44b9b/example/g1/low_level/g1_low_level_example.py#L195-L198
> if len(sys.argv)>1:
>    ChannelFactoryInitialize(0, sys.argv[1])
> else:
>    ChannelFactoryInitialize(0)
> ```
>
> 然而在同一个二层广播域内，其他人员当时也在进行仿真测试，他们同样在 Domain ID 为 `0` 的域内发布了 `rt/lowcmd` 话题。结果就是：物理机器人和仿真系统同时在域 `0` 向同一个话题发布控制指令。两个控制源互相叠加，最终导致关节产生了明显的冲突与抖动。为避免这种情况再次发生，我们将仿真环境的所有 DDS 数据通信迁移到 Domain ID 为 `1` 的域。这样一来，仿真数据与物理机器人数据被逻辑隔离，从而实现互不干扰：
>
> ```python
> # https://github.com/unitreerobotics/unitree_sim_isaaclab/blob/06ad02461781577276b85d451895794bc89bef9e/dds/dds_master.py#L55
> ChannelFactoryInitialize(1)
> # https://github.com/unitreerobotics/xr_teleoperate/blob/a347067941e8be8381480287e249d021d0e2a141/teleop/robot_control/robot_arm.py#L84-L87
> if self.simulation_mode:
>    ChannelFactoryInitialize(1)
> else:
>    ChannelFactoryInitialize(0)
> ```

#### 4.1.2 单播通信

自动发现完成后，Cyclone DDS **用户数据默认在能用单播时优先单播**（也可以按需启用组播或通过 `iceoryx` 本机共享内存）。这也是 Cyclone DDS 要求不同节点处于**同一三层子网**的重要原因：

- **同一二层广播域** 保证了发现阶段的组播报文可以互通；
- **同一三层子网** 则保证了自动发现完成后，点对点的单播报文能够正确路由。

换句话说，发现阶段解决的是“我知道你在”的问题，而单播通信阶段解决的是“我能把数据发到你那去”的问题。只满足其中一个条件，DDS 都无法真正工作。

> - 二层广播域（Layer 2 Broadcast Domain）  
>   - 能接收同一二层广播帧（如 ARP 请求）的所有设备集合，通常由交换机 VLAN 决定。广播不会被二层交换机阻断，但会被三层设备（路由器）隔离。同一二层广播域的含义是在数据链路层可以直接互相接收二层广播或组播帧，不经过三层转发。
>
> - 三层子网（Layer 3 Subnet）  
>   - 由 IP 地址和子网掩码定义的逻辑网段。同一三层子网的含义是两台主机的网络地址（IP 地址与子网掩码按位与的结果）相同。  
>
> - 举例对比  
>   - 192.168.123.161/24 和 192.168.123.164/24 在同一 VLAN 上  
>     它们属于同一个二层广播域，Cyclone DDS 的组播发现报文可以互通；同时两者的网络地址相同（192.168.123.0/24），处于同一子网，单播报文可以直达，不需要路由器转发。这是理想情况，发现和通信都能正常进行。  
>
>   - 192.168.123.161/24 和 192.168.1.10/24 在同一 VLAN 上  
>     它们同属一个二层广播域，Cyclone DDS 的组播发现报文仍然可以互通，节点能相互发现；但 IP 地址分属不同子网，单播报文无法直接路由，只能依赖三层网关，而 DDS 默认不支持自动跨路由。这就导致能发现对方，但单播通信失败。  
>
>   - 192.168.123.161/24 在 VLAN10，192.168.123.164/24 在 VLAN20  
>     由于 VLAN 隔离，它们不在同一二层广播域，Cyclone DDS 的组播发现报文无法互通，节点彼此都发现不了；即便 IP 地址配置在同一子网，单播通信也无从建立。这是既无法发现对方，也无法通信的情况。  


### 4.2 宇树机器人开发

知道了以上信息， [unitree_g1 机器人官方文档中心-快速开发一节](https://support.unitree.com/home/zh/G1_developer/quick_development) 的 IP 配置作用也就不难理解了：

> 将用户计算机与 Unitree G1 交换机接入同一网络。建议新用户使用网线与转接线将用户计算机接入 G1 交换机，并将与机器人通信的网卡设置在 `192.168.123.x` 网段下，推荐使用 `192.168.123.99`。对计算机网络知识有经验的用户，也可自行配置修改网络环境。
>
> 用网线的一端连接机器人，另一端连接用户电脑，并开启电脑的 USB Ethernet 后进行配置。机器人机载电脑的 IP 地地址为 `192.168.123.161`，故需将电脑 USB Ethernet 地址设置为与机器人同一网段，如在 Address 中输入 `192.168.123.222`。

机器人内部的运控计算单元 PC1 和用户开发计算单元 PC2 的 IP 地址官方已默认配置到 `192.168.123.x/24` 子网段，分别为 `192.168.123.161/24`、`192.168.123.164/24`。因此，要想使用 Cyclone DDS 向运控计算单元（`192.168.123.161`）发布控制消息或订阅状态消息，就需要按照上述文档中的要求进行配置。配置完成后，用户计算机（User PC）和机器人内部的 PC1 和 PC2 位于同一二层广播域、三层子网，双方才可进行 DDS 通信。

在遥操作或机器人控制调试中，若机器人无法进行控制运动，常见原因之一是 **DDS 通信未建立**。为快速定位问题，我们在代码中加入了 通信检测机制，可立即确认网络是否正常，从而避免把通信故障误判为控制逻辑错误。

```bash
# 例如，https://github.com/unitreerobotics/xr_teleoperate/blob/main/teleop/robot_control/robot_arm.py 的下述代码，
# 便是在检测用户电脑当前是否成功订阅到机器人的DDS话题数据
while not self.lowstate_buffer.GetData():
    time.sleep(0.1)
    logger_mp.warning("[G1_29_ArmController] Waiting to subscribe dds...")
```

在初始化 DDS 通道时，Unitree SDK 可以显式指定网卡地址（`networkInterface` 参数）。这是因为当设备存在多个网卡、且它们分属不同子网时，DDS 只会在所选网卡的子网内完成**自动发现与数据传输**。这样能确保通信始终发生在预期网络中，避免消息被错误地发送到无关子网。

```c++
// 例如，在 https://github.com/unitreerobotics/unitree_sdk2/blob/main/example/g1/high_level/g1_arm7_sdk_dds_example.cpp 代码中的参数 0
// 便是指定了双方通信的 Domain ID为 0. 而 argv[1] 参数，便是在接收用户指定的网卡接口名称。
unitree::robot::ChannelFactory::Instance()->Init(0, argv[1]);
// 同理，在 https://github.com/unitreerobotics/unitree_sdk2_python/blob/master/example/g1/low_level/g1_low_level_example.py 代码中的参数 0
// 指定双方通信的 Domain ID为 0. 而 sys.argv[1] 参数在指定进行通信时的网卡接口名称。
ChannelFactoryInitialize(0, sys.argv[1])
```

## 5. DDS 用法示例

在前面几章中，我们完成了安装和网络配置，并学会了通过 `ping`、`cyclonedds ps` 等工具确认 DDS 通信是否正常。这些步骤确保了“管道是通的”。从本章开始，我们将进入应用层开发：  
学习如何用 IDL 定义消息类型，并通过 C++ 或 Python 代码来发布和订阅消息。这样你就不仅能“看到别人的话题”，还可以“定义并发送你自己的数据”。本章的示例以电机控制指令为例，完整展示 DDS 应用开发流程。在进入具体示例前，先把 DDS 的 **开发与运行流程** 理一理：

- **开发阶段**：用户需要先使用 **IDL 文件**（Interface Definition Language，接口定义语言）来描述数据结构，它就像一份“通信协议说明书”，精确规定了消息里该有哪些字段、类型和含义。然后通过 **IDL 编译器 (idlc)**  把这份说明书翻译成不同语言的支持代码（C / C++ / Python），生成的数据类型和序列化函数就能直接在程序中使用。
- **运行阶段**：用户编写的应用程序会调用对应语言的类型支持代码，并链接 **Cyclone DDS 核心库**，实现消息的自动发现、序列化和传输。换句话说，程序员只管读写对应类型的消息。至于消息怎么打包、怎么在网络上传递，全由 DDS 库自动完成。

```bash
【开发阶段】
+--------------------+          +---------------------------------------+          +------------------------------------------------+
| 编写用户 IDL 文件    |    +     | IDL 编译器工具 (idlc) 命令示例           |  --->    |  生成类型支持代码                                 |
| (user_type.idl)    |          | - (C) idlc user_type.idl              |          |  - (C)      user_type.c, user_type.h           |
+--------------------+          | - (C++) idlc -l cxx user_type.idl     |          |  - (C++)    user_type.cpp, user_type.hpp       |
                                | - (Python) idlc -l py user_type.idl   |          |  - (Python) _user_type.py                      |
                                +---------------------------------------+          +------------------------------------------------+

【运行阶段】
+----------------------------+            +------------------------------+
| 用户应用程序                 |            | Cyclone DDS 核心库            |
| (app.c / app.cpp / app.py) |    <---    | - libddsc.so (C 核心库)       |
|                            |            | - libddscxx.so (C++)         |
| - 指定 Domain ID            |            | - cyclonedds-python (Py API) |
| - 创建 Participant          |            +------------------------------+
| - 定义 Topic (绑定IDL类型)   |
| - 创建 Publisher/Writer     |
| - 创建 Subscriber/Reader    |
| - 调用 write() / read()     |
+-------------+--------------+

【底层通信】
- 自动发现阶段：UDP 组播 (同一二层广播域内)
- 数据传输阶段：UDP 单播 (同一 IP 子网内)
- 可选：共享内存传输（同机进程间更快）
```

### 5.0 回顾配置

在第三章的默认安装配置中，

- C 核心库（0.10.2）安装在：`$HOME/testdds/cyclonedds/install`​
- C++ 绑定（0.10.2）安装在：`$HOME/testdds/cyclonedds/install`​
- Python 绑定（0.10.2）通过：`pip install git+https://github.com/eclipse-cyclonedds/cyclonedds-python@0.10.2` 安装

### 5.1 创建工作区

```bash
mkdir -p ~/motor_demo/{idl,cpp,py}
cd ~/motor_demo
export CYCLONEDDS_HOME="$HOME/testdds/cyclonedds/install"
# 添加库路径
export LD_LIBRARY_PATH=$HOME/testdds/cyclonedds/install/lib:$LD_LIBRARY_PATH
# （此处示例为单机，不需要此步骤）提示：如果需要跨机或多网卡时，建议用 CYCLONEDDS_URI 指定网卡
export CYCLONEDDS_URI='<CycloneDDS><Domain><General><Interfaces><NetworkInterface name="eth0"/></Interfaces></General></Domain></CycloneDDS>'
```

### 5.2 编写 IDL

IDL（Interface Definition Language，接口定义语言）是一种**与编程语言无关**的描述语言，用来统一定义数据结构和消息格式，它本身不是代码，而是“通信说明书”。通过 IDL 文件，开发者可以生成对应语言的支持代码（C / C++ / Python），确保不同语言的程序在通信时使用相同的数据格式，从而避免不兼容的问题。IDL 并不是 DDS 独有的，它最早在 CORBA 等分布式系统中提出，后来被 DDS 借用，用于跨语言、跨平台的消息定义与传输。换句话说，IDL 就像是一份“标准图纸”，让不同语言编写的模块能够按照统一规格进行数据交换。

你可以在 [Cyclone DDS 官网文档](https://cyclonedds.io/content/guides/supported-idl.html) 中查找 IDL 的语法和数据类型使用说明。下面我们仿照宇树科技官方 SDK 中的电机数据类型，**用 IDL 文件定义单个电机指令 (**​[`MotorCmd\_`](https://github.com/unitreerobotics/unitree_sdk2_python/blob/master/unitree_sdk2py/idl/unitree_go/msg/dds_/)​ **) 以及电机指令数组 (**​[`MotorCmds\_`](https://github.com/unitreerobotics/unitree_sdk2_python/blob/master/unitree_sdk2py/idl/unitree_go/msg/dds_/_MotorCmds_.py)​ **)** ，并为后续的 DDS 发布/订阅做准备。

```bash
cd idl
# 创建单个电机指令idl文件并保存
vim motor_cmd.idl 
# 输入以下内容
// motor_cmd.idl  -- Unitree-like motor command types
// This IDL defines a single motor command.

module unitree_go {
  module msg {
    module dds_ {
      @final
      struct MotorCmd_ {
        octet mode;                 // uint8
        float q;                    // float32
        float dq;                   // float32
        float tau;                  // float32
        float kp;                   // float32
        float kd;                   // float32
        unsigned long reserve[3];   // uint32[3]
      };
    };
  };
};

# 创建电机指令数组类型idl文件并保存
vim motor_cmds.idl
# 输入一下内容
// motor_cmds.idl  -- Unitree-like motor command types
// This IDL defines a bundle of 20 motors command commands.
#include "motor_cmd.idl"

module unitree_go {
  module msg {
    module dds_ {
      @final
      struct MotorCmds_ {
        MotorCmd_ motor_cmd[20];    // array of 20 MotorCmd_
      };
    };
  };
};

# 查看当前目录
~/motor_demo/idl$ ls
motor_cmd.idl  motor_cmds.idl
```

### 5.3 生成类型支持代码

在 DDS 中，IDL 文件只是数据结构的通用定义。要让应用程序真正使用这些数据，还需要通过 **IDL 编译器 (**​**​`idlc`​**​ **)**  将其转化为对应语言的 **类型支持代码**。这些代码包含了序列化、反序列化、Topic 绑定等底层逻辑，用户无需手写，直接调用即可。​`idlc` 的基本用法如下：

```bash
# idlc 基本用法
idlc -l <language> <idl文件>

# 其中 <language> 可选：
#   c    —— 生成 C 语言类型支持代码 (.c + .h)
#   cxx  —— 生成 C++ 语言类型支持代码 (.cpp + .hpp)
#   py   —— 生成 Python 类型支持代码 (包目录 + .py)
```

#### 5.3.1 C++ 类型

```bash
cd ~/motor_demo/cpp
~/testdds/cyclonedds/install/bin/idlc -l cxx ../idl/motor_cmd.idl
~/testdds/cyclonedds/install/bin/idlc -l cxx ../idl/motor_cmds.idl
# 此时路径下生成的文件
ls
motor_cmd.cpp  motor_cmd.hpp  motor_cmds.cpp  motor_cmds.hpp
```

**说明**：

- `.hpp` 文件：包含 C++ 类的声明（数据结构定义）。比如在应用中通过 `#include "motor_cmd.hpp"` ，即可使用 `MotorCmd_` 类型。
- `.cpp` 文件：实现了序列化、反序列化等底层逻辑。在构建应用时需要与 `.hpp` 一起编译并链接到最终可执行文件中。

#### 5.3.2 Python 类型

```bash
cd ~/motor_demo/py
~/testdds/cyclonedds/install/bin/idlc -l py ../idl/motor_cmd.idl
~/testdds/cyclonedds/install/bin/idlc -l py ../idl/motor_cmds.idl
# 此时路径下生成了头文件
~/motor_demo/py$ tree -L 4
.
└── unitree_go
    ├── __init__.py
    └── msg
        ├── dds_
        │   ├── __init__.py
        │   ├── _motor_cmd.py
        │   └── _motor_cmds.py
        └── __init__.py
```

**说明**：

- Python 版本生成的结果是一个标准的 Python 包结构。
- 使用时只需在脚本中 `from unitree_go.msg.dds_ import MotorCmd_` 即可直接实例化。

### 5.4 创建示例代码

在生成了类型支持代码之后，我们终于可以编写实际的 **发布者 (Publisher)**  和 **订阅者 (Subscriber)**  应用了。这里我们将分别展示 **C++**  和 **Python** 的实现，它们逻辑完全一致，只是语法不同。

DDS 应用程序通常包含以下几个步骤：

1. 创建 **DomainParticipant**（指定 Domain ID，确保通信范围一致）；
2. 定义 **Topic**（绑定我们在 IDL 中定义的类型）；
3. 创建 **DataWriter / DataReader**（对应发布和订阅）；
4. 发布端调用 `write()`，订阅端调用 `take()`，实现数据传输。

#### 5.4.1 C++ 类型

下面的代码演示如何用 **C++**  创建一个电机命令的发布者和订阅者。

1. 使用命令 `vim ~/motor_demo/cpp/motor_pub.cpp` 创建发布者文件，输入以下代码

    ```cpp
    // motor_pub.cpp  -- CycloneDDS isocpp2 accessor style publisher
    #include <chrono>
    #include <thread>
    #include <cstdint>
    #include <dds/dds.hpp>

    // Generated headers (from idlc -l cxx)
    #include "motor_cmd.hpp"
    #include "motor_cmds.hpp"

    using namespace dds::domain;
    using namespace dds::topic;
    using namespace dds::pub;

    int main(int, char**)
    {
      // Use the same Domain ID across all participants
      const int domain_id = 0;

      // 1) Create participant and publisher
      dds::domain::DomainParticipant dp(domain_id);
      dds::pub::Publisher pub(dp);

      // 2) Type aliases (match your generated namespaces and types)
      using Cmd  = unitree_go::msg::dds_::MotorCmd_;
      using Cmds = unitree_go::msg::dds_::MotorCmds_;

      // 3) Create topic and writer
      dds::topic::Topic<Cmds> topic(dp, "rt/motor_cmds");
      dds::pub::DataWriter<Cmds> writer(pub, topic);

      std::cout << "waiting discovery..." << std::endl;
      std::this_thread::sleep_for(std::chrono::seconds(2));
      std::cout << "start writing." << std::endl;

      // 4) Prepare one message: fill the fixed-size array of 20 MotorCmd_
      Cmds out{};
      auto& arr = out.motor_cmd();  // array-like reference (e.g., std::array or dds::core::array)
      for (std::size_t i = 0; i < arr.size(); ++i) {
        Cmd c{};
        // Accessor-style setters:
        c.mode(static_cast<std::uint8_t>(i == 0 ? 0x01 : 0x00)); // enable only motor 0
        c.q(0.5f);
        c.dq(0.0f);
        c.tau(0.0f);
        c.kp(20.0f);
        c.kd(2.0f);
        // reserve is a fixed-size array; set via the returned reference
        auto& r = c.reserve();       // array-like ref of size 3
        r[0] = r[1] = r[2] = 0u;

        arr[i] = c;                  // assign into the fixed-size array
      }

      // 5) Publish periodically
      std::cout<<"pub start."<<std::endl;
      for (int n = 0; n < 3; ++n) {
        writer.write(out);
        std::this_thread::sleep_for(std::chrono::milliseconds(10));
      }
      std::this_thread::sleep_for(std::chrono::seconds(1));
      std::cout<<"pub end."<<std::endl;
      return 0;
    }

    ```

2. 使用命令 `vim ~/motor_demo/cpp/motor_sub.cpp` 创建订阅者文件，输入以下代码

    ```cpp
    // motor_sub.cpp  -- CycloneDDS isocpp2 accessor style subscriber
    #include <iostream>
    #include <cstdint>
    #include <dds/dds.hpp>
    
    // Generated headers (from idlc -l cxx)
    #include "motor_cmd.hpp"
    #include "motor_cmds.hpp"
    
    using namespace dds::domain;
    using namespace dds::topic;
    using namespace dds::sub;
    
    int main(int, char**)
    {
      const int domain_id = 0;
    
      // 1) Create participant and subscriber
      dds::domain::DomainParticipant dp(domain_id);
      dds::sub::Subscriber sub(dp);
    
      using Cmds = unitree_go::msg::dds_::MotorCmds_;
    
      // 2) Create topic and reader
      dds::topic::Topic<Cmds> topic(dp, "rt/motor_cmds");
      dds::sub::DataReader<Cmds> reader(sub, topic);
    
      // 3) Poll and take samples (non-blocking loop for simplicity)
      std::cout<<"sub start."<<std::endl;
      while (true) {
        auto samples = reader.take();
        for (auto const& s : samples) {
          if (!s.info().valid()) continue;
    
          // Access data via isocpp2 accessors
          const auto& msg = s.data();
    
          // Loop through all 20 motors
          int idx = 0;
          for (auto const& motor : msg.motor_cmd()) {
            std::cout << "[C++] motor " << idx++ << ":"
                      << " mode=" << static_cast<int>(motor.mode())
                      << " q="    << motor.q()
                      << " dq="   << motor.dq()
                      << " tau="  << motor.tau()
                      << " kp="   << motor.kp()
                      << " kd="   << motor.kd()
                      << " reserve=[" << motor.reserve()[0]
                                      << "," << motor.reserve()[1]
                                      << "," << motor.reserve()[2] << "]"
                      << std::endl;
          }
          std::cout << std::string(50, '-') << std::endl;
        }
      }
    
      return 0;
    }
    ```

#### 5.4.1 Python 类型

与 C++ 类似，Python 版本的发布者和订阅者也遵循相同的流程。

1. 使用命令 `vim ~/motor_demo/py/motor_pub.py` 创建发布者文件，输入以下代码

    ```python
    # motor_pub.py
    # -*- coding: utf-8 -*-
    import time
    from cyclonedds.domain import DomainParticipant
    from cyclonedds.topic import Topic
    from cyclonedds.pub import DataWriter

    # Import generated Python types (from idlc -l py)
    from unitree_go.msg.dds_._motor_cmd import MotorCmd_
    from unitree_go.msg.dds_._motor_cmds import MotorCmds_

    def main():
        domain_id = 0

        # 1) Create participant, topic, and writer
        dp = DomainParticipant(domain_id)
        tp = Topic(dp, "rt/motor_cmds", MotorCmds_)
        dw = DataWriter(dp, tp)

        print("waiting discovery...")
        time.sleep(2.0)
        print("start publishing.")
    	
        # 2) Prepare one MotorCmds message with 20 MotorCmd_ elements
        print("pub start.")
        cmds = MotorCmds_(
            motor_cmd=[
                MotorCmd_(
                    mode=0x01, q=0.5, dq=0.0, tau=0.0,
                    kp=20.0, kd=2.0, reserve=[0, 0, 0]
                )
            ] + [
                MotorCmd_(
                    mode=0x00, q=0.0, dq=0.0, tau=0.0,
                    kp=0.0, kd=0.0, reserve=[0, 0, 0]
                )
                for _ in range(19)
            ]
        )

        # 3) Publish the message periodically (3 times)
        for _ in range(3):
            dw.write(cmds)
            time.sleep(0.01)
        print("pub end.")

    if __name__ == "__main__":
        main()
    ```

2. 使用命令 `vim ~/motor_demo/py/motor_sub.py` 创建订阅者文件，输入以下代码

    ```python
    # motor_sub.py
    # -*- coding: utf-8 -*-
    from cyclonedds.domain import DomainParticipant
    from cyclonedds.topic import Topic
    from cyclonedds.sub import DataReader
    
    # Import generated Python type
    from unitree_go.msg.dds_._motor_cmds import MotorCmds_
    
    def main():
        domain_id = 0
    
        # 1) Create participant, topic, and reader
        dp = DomainParticipant(domain_id)
        tp = Topic(dp, "rt/motor_cmds", MotorCmds_)
        dr = DataReader(dp, tp)
    
        print("sub start.")
    
        # 2) Continuously take samples from the reader
        while True:
            for sample in dr.take():   # sample is already a MotorCmds_ instance
                info = getattr(sample, "sample_info", None)
                if info is not None and not info.valid_data:
                    continue
                msg = getattr(sample, "data", sample)
                # 3) Iterate over 20 MotorCmd_ elements inside MotorCmds_
                for i, motor in enumerate(msg.motor_cmd):
                    print(f"[Py ] motor {i}: mode={int(motor.mode)} "
                          f"q={motor.q:.3f} dq={motor.dq:.3f} tau={motor.tau:.3f} "
                          f"kp={motor.kp:.3f} kd={motor.kd:.3f}")
                print("-" * 50)
    
    if __name__ == "__main__":
        main()
    ```

### 5.5 编译与运行

#### 5.5.1 编译

对于 **C++ 应用**，我们使用 CMake 来组织工程，并确保 Cyclone DDS 的库路径和头文件路径正确。

使用命令 `vim ~/motor_demo/cpp/CMakeLists.txt` 创建 cmake 构建文件，输入以下内容

```cmake
cmake_minimum_required(VERSION 3.16)
project(motor_demo LANGUAGES CXX)

find_package(CycloneDDS-CXX REQUIRED)
find_package(CycloneDDS REQUIRED)

add_library(motor_types SHARED
  motor_cmd.cpp
  motor_cmds.cpp
)
target_include_directories(motor_types PUBLIC ${CMAKE_CURRENT_SOURCE_DIR})
target_link_libraries(motor_types PUBLIC CycloneDDS-CXX::ddscxx CycloneDDS::ddsc)

# 两个可执行文件
add_executable(motor_pub motor_pub.cpp)
add_executable(motor_sub motor_sub.cpp)

target_link_libraries(motor_pub PRIVATE motor_types)
target_link_libraries(motor_sub PRIVATE motor_types)

set_property(TARGET motor_pub motor_sub PROPERTY CXX_STANDARD 11)

```

开始编译

```bash
cd ~/motor_demo/cpp
mkdir build && cd build
# 指定环境变量，避免找不到库文件
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$HOME/testdds/cyclonedds/install/lib
export CYCLONEDDS_HOME="$HOME/testdds/cyclonedds/install"
# 进行编译
cmake -DCMAKE_PREFIX_PATH="$CYCLONEDDS_HOME" ..
cmake --build . -j6
```

#### 5.5.2 运行

准备好之后，就可以在不同的终端中运行 **C++**  和 **Python** 的发布者、订阅者。

- 在 **终端 1** 和 **终端 2** 中分别运行 `motor_sub` (C++) 和 `motor_sub.py` (Python)，等待订阅数据；
- 在 **终端 3** 和 **终端 4** 中运行 `motor_pub` (C++) 和 `motor_pub.py` (Python)，负责发布数据；

此时，订阅端会输出从发布端接收到的电机控制指令，可以验证 **跨语言、跨进程通信** 是否正常。

```bash
# terminal 1
cd ~/motor_demo/cpp/build
./motor_sub
# terminal 2
cd ~/motor_demo/py
python motor_sub.py
# terminal 3
cd ~/motor_demo/cpp/build
./motor_pub
# terminal 4
cd ~/motor_demo/py
python motor_pub.py
```

### 5.6 命令行工具分析

#### 5.6.1 分析

```bash
silencht@unitree:~/motor_demo$ ps -ef | grep motor
# 进程 102724：./motor_sub，这是用 C++ 写的订阅程序。
# 进程 102756：python motor_sub.py，这是 Python 版本的订阅程序。
# 进程 103474：python motor_pub.py，这是 Python 版本的发布程序。
silencht   102724   37555 99 00:00 pts/2    00:04:26 ./motor_sub
silencht   102756  102734 99 00:01 pts/3    00:04:15 python motor_sub.py
silencht   103474  102775 10 00:05 pts/4    00:00:00 python motor_sub.py

$ ip addr
# 有线网卡 enp3s0 的 IPv4 地址是 10.0.7.70/22，处于可用状态。
# Cyclone DDS 的进程后续会使用该网卡作为通信接口，结合 UDP 组播地址（239.255.0.1:7400）来进行发现和通信。
2: enp3s0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether d8:bb:c1:xx:xx:xx brd ff:ff:ff:ff:ff:ff
    inet 10.0.7.70/22 brd 10.0.7.255 scope global dynamic noprefixroute enp3s0
       valid_lft 28451sec preferred_lft 28451sec
    inet6 fe80::507b:77cf:0000:fdb0/64 scope link noprefixroute 
       valid_lft forever preferred_lft forever

$ cyclonedds ps
# 这是 Cyclone DDS 自带的“进程扫描器”，它展示了当前域内的参与者（Participant） 和它们绑定的话题（Topic）。
# 结果显示：
# 	进程 102724 (motor_sub)：订阅了 rt/motor_cmds。
# 	进程 102756 (python)：订阅了 rt/motor_cmds。
# 	进程 103474 (python)：发布了 rt/motor_cmds。
# 符合我们的预期。
┏━━━━━━━━━┳━━━━━━━━━━━━━┳━━━━━━━━┳━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┳━━━━━━━━━━━━━━━┓
┃ Host    ┃ Application ┃ Pid    ┃ Participants                         ┃ Topics        ┃
┡━━━━━━━━━╇━━━━━━━━━━━━━╇━━━━━━━━╇━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━╇━━━━━━━━━━━━━━━┩
│ unitree │ motor_sub   │ 102724 │ 0110e7aa-0c4d-122f-e01a-a3b0000001c1 │ rt/motor_cmds │
│ unitree │ python      │ 102756 │ 0110f91d-e442-5e23-e045-6e0b000001c1 │ rt/motor_cmds │
│ unitree │ python      │ 103474 │ 01108509-f0de-31a8-e4b6-9628000001c1 │ rt/motor_cmds │
└─────────┴─────────────┴────────┴──────────────────────────────────────┴───────────────┘

$ cyclonedds ls
# 这是更详细的 Participant 检查工具，会显示 QoS、网络属性、进程名，以及每个 Topic 的订阅或发布详情。
# (1) motor_sub 进程（102724）
#   Topic：rt/motor_cmds
#   Typename：unitree_go::msg::dds_::MotorCmds_
#   角色：订阅者（Subscriptions）
#   QoS 策略：Reliability.BestEffort，说明它只是“尽力而为”，可能丢包。
# 这是一个 轻量级订阅者，适合快速接收但不保证数据完整性。
# 在 cyclonedds ls 的输出中，Typename 显示消息的 IDL 类型名称，而 XTypes Type ID 是该类型的哈希指纹（可理解为“类型的身份证”）。
# 它确保发布者和订阅者的类型定义完全一致，否则即便 Topic 名相同，也无法建立通信。
╭────────────────────────────────────────────── Participant 0110e7aa-0c4d-122f-e01a-a3b0000001c1 ──────────────────────────────────────────────╮
│                                                                                                                                              │
│ ╭──────────────────────────────────────────  QoS ──────────────────────────────────────────╮                                                 │
│ │ Liveliness.Automatic(lease_duration='10 seconds')                                        │                                                 │
│ │ Property(key='__Hostname', value='unitree')                                              │                                                 │
│ │ Property(key='__NetworkAddresses', value='udp/239.255.0.1:7400@2,udp/10.0.7.70:44226@2') │                                                 │
│ │ Property(key='__Pid', value='102724')                                                    │                                                 │
│ │ Property(key='__ProcessName', value='motor_sub')                                         │                                                 │
│ ╰──────────────────────────────────────────────────────────────────────────────────────────╯                                                 │
│                                                                                                                                              │
│ ╭───────────────────────────────────────────────────────────── rt/motor_cmds ──────────────────────────────────────────────────────────────╮ │
│ │ ╭───────────────────────────────────────────────────────────── Common QoS ─────────────────────────────────────────────────────────────╮ │ │
│ │ │ DataRepresentation(use_cdrv0_representation=True, use_xcdrv2_representation=True)                                                    │ │ │
│ │ │ Deadline(deadline='infinity')                                                                                                        │ │ │
│ │ │ DestinationOrder.ByReceptionTimestamp                                                                                                │ │ │
│ │ │ Durability.Volatile                                                                                                                  │ │ │
│ │ │ DurabilityService(cleanup_delay=0, history=History.KeepLast(depth=1), max_samples=-1, max_instances=-1, max_samples_per_instance=-1) │ │ │
│ │ │ History.KeepLast(depth=1)                                                                                                            │ │ │
│ │ │ IgnoreLocal.Nothing                                                                                                                  │ │ │
│ │ │ LatencyBudget(budget='zero')                                                                                                         │ │ │
│ │ │ Lifespan(lifespan='infinity')                                                                                                        │ │ │
│ │ │ Liveliness.Automatic(lease_duration='infinity')                                                                                      │ │ │
│ │ │ Ownership.Shared                                                                                                                     │ │ │
│ │ │ PresentationAccessScope.Instance(coherent_access=False, ordered_access=False)                                                        │ │ │
│ │ │ ReaderDataLifecycle(autopurge_nowriter_samples_delay='infinity', autopurge_disposed_samples_delay='infinity')                        │ │ │
│ │ │ Reliability.BestEffort                                                                                                               │ │ │
│ │ │ ResourceLimits(max_samples=-1, max_instances=-1, max_samples_per_instance=-1)                                                        │ │ │
│ │ │ TimeBasedFilter(filter_time='zero')                                                                                                  │ │ │
│ │ │ TransportPriority(priority=0)                                                                                                        │ │ │
│ │ │ TypeConsistency.DisallowTypeCoercion(force_type_validation=False)                                                                    │ │ │
│ │ ╰──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────╯ │ │
│ │ ┌────────────────┬───────────────────────────────────────┐                                                                               │ │
│ │ │ Typename       │     unitree_go::msg::dds_::MotorCmds_ │                                                                               │ │
│ │ │ XTypes Type ID │ COMPLETE 3D6FC5EAA483DD0A5B41620CCB2A │                                                                               │ │
│ │ └────────────────┴───────────────────────────────────────┘                                                                               │ │
│ │              Subscriptions                                                                                                               │ │
│ │ ┏━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┓                                                                                                 │ │
│ │ ┃ GUID                                 ┃                                                                                                 │ │
│ │ ┡━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┩                                                                                                 │ │
│ │ │ 0110e7aa-0c4d-122f-e01a-a3b000000204 │                                                                                                 │ │
│ │ └──────────────────────────────────────┘                                                                                                 │ │
│ ╰──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────╯ │
╰──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────╯
# (2) Python 订阅者（102756）
#   同样是 订阅 rt/motor_cmds。
#   QoS 也以 BestEffort 为主。
#   TypeConsistency 策略显示：AllowTypeCoercion，这意味着 Python 订阅端对类型检查更宽松，容忍一些类型边界不一致的情况。
# 它是一个 宽容型订阅者，主要保证能收到消息，而不是严格的数据契约。
╭────────────────────────────────── Participant 0110f91d-e442-5e23-e045-6e0b000001c1 ───────────────────────────────────╮
│                                                                                                                       │
│ ╭──────────────────────────────────────────  QoS ──────────────────────────────────────────╮                          │
│ │ Liveliness.Automatic(lease_duration='10 seconds')                                        │                          │
│ │ Property(key='__Hostname', value='unitree')                                              │                          │
│ │ Property(key='__NetworkAddresses', value='udp/239.255.0.1:7400@2,udp/10.0.7.70:58533@2') │                          │
│ │ Property(key='__Pid', value='102756')                                                    │                          │
│ │ Property(key='__ProcessName', value='python')                                            │                          │
│ ╰──────────────────────────────────────────────────────────────────────────────────────────╯                          │
│                                                                                                                       │
│ ╭────────────────────────────────────────────────── rt/motor_cmds ──────────────────────────────────────────────────╮ │
│ │ ╭───────────────────────────────────────────────── Common QoS ──────────────────────────────────────────────────╮ │ │
│ │ │ DataRepresentation(use_cdrv0_representation=True, use_xcdrv2_representation=True)                             │ │ │
│ │ │ Deadline(deadline='infinity')                                                                                 │ │ │
│ │ │ DestinationOrder.ByReceptionTimestamp                                                                         │ │ │
│ │ │ Durability.Volatile                                                                                           │ │ │
│ │ │ History.KeepLast(depth=1)                                                                                     │ │ │
│ │ │ IgnoreLocal.Nothing                                                                                           │ │ │
│ │ │ LatencyBudget(budget='zero')                                                                                  │ │ │
│ │ │ Liveliness.Automatic(lease_duration='infinity')                                                               │ │ │
│ │ │ Ownership.Shared                                                                                              │ │ │
│ │ │ PresentationAccessScope.Instance(coherent_access=False, ordered_access=False)                                 │ │ │
│ │ │ ReaderDataLifecycle(autopurge_nowriter_samples_delay='infinity', autopurge_disposed_samples_delay='infinity') │ │ │
│ │ │ Reliability.BestEffort                                                                                        │ │ │
│ │ │ ResourceLimits(max_samples=-1, max_instances=-1, max_samples_per_instance=-1)                                 │ │ │
│ │ │ TimeBasedFilter(filter_time='zero')                                                                           │ │ │
│ │ │ TransportPriority(priority=0)                                                                                 │ │ │
│ │ │ TypeConsistency.AllowTypeCoercion(                                                                            │ │ │
│ │ │     ignore_sequence_bounds=True,                                                                              │ │ │
│ │ │     ignore_string_bounds=True,                                                                                │ │ │
│ │ │     ignore_member_names=False,                                                                                │ │ │
│ │ │     prevent_type_widening=False,                                                                              │ │ │
│ │ │     force_type_validation=False                                                                               │ │ │
│ │ │ )                                                                                                             │ │ │
│ │ ╰───────────────────────────────────────────────────────────────────────────────────────────────────────────────╯ │ │
│ │ ┌────────────────┬───────────────────────────────────────┐                                                        │ │
│ │ │ Typename       │     unitree_go::msg::dds_::MotorCmds_ │                                                        │ │
│ │ │ XTypes Type ID │ COMPLETE 3D6FC5EAA483DD0A5B41620CCB2A │                                                        │ │
│ │ └────────────────┴───────────────────────────────────────┘                                                        │ │
│ │              Subscriptions                                                                                        │ │
│ │ ┏━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┓                                                                          │ │
│ │ ┃ GUID                                 ┃                                                                          │ │
│ │ ┡━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┩                                                                          │ │
│ │ │ 0110f91d-e442-5e23-e045-6e0b00000204 │                                                                          │ │
│ │ └──────────────────────────────────────┘                                                                          │ │
│ ╰───────────────────────────────────────────────────────────────────────────────────────────────────────────────────╯ │
╰───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────╯
# (3) Python 发布者（103474）
#   Topic：rt/motor_cmds
#   角色：发布者（Publications）
#   QoS 策略：Reliability.Reliable，相比订阅者的 BestEffort，这里保证数据可靠传输。
#   WriterDataLifecycle(autodispose=True)：数据写完后自动清理。
# 这是电机控制的 命令发布源，它保证消息可靠送达，但订阅者是否接收完全取决于自身 QoS 配置。
╭────────────────────────────────────────────── 01108509-f0de-31a8-e4b6-9628000001c1 ──────────────────────────────────────────────────────────╮
│                                                                                                                                              │
│ ╭──────────────────────────────────────────  QoS ──────────────────────────────────────────╮                                                 │
│ │ Liveliness.Automatic(lease_duration='10 seconds')                                        │                                                 │
│ │ Property(key='__Hostname', value='unitree')                                              │                                                 │
│ │ Property(key='__NetworkAddresses', value='udp/239.255.0.1:7400@2,udp/10.0.7.70:36393@2') │                                                 │
│ │ Property(key='__Pid', value='103474')                                                    │                                                 │
│ │ Property(key='__ProcessName', value='python')                                            │                                                 │
│ ╰──────────────────────────────────────────────────────────────────────────────────────────╯                                                 │
│                                                                                                                                              │
│ ╭───────────────────────────────────────────────────────────── rt/motor_cmds ──────────────────────────────────────────────────────────────╮ │
│ │ ╭───────────────────────────────────────────────────────────── Common QoS ─────────────────────────────────────────────────────────────╮ │ │
│ │ │ DataRepresentation(use_cdrv0_representation=True, use_xcdrv2_representation=True)                                                    │ │ │
│ │ │ Deadline(deadline='infinity')                                                                                                        │ │ │
│ │ │ DestinationOrder.ByReceptionTimestamp                                                                                                │ │ │
│ │ │ Durability.Volatile                                                                                                                  │ │ │
│ │ │ DurabilityService(cleanup_delay=0, history=History.KeepLast(depth=1), max_samples=-1, max_instances=-1, max_samples_per_instance=-1) │ │ │
│ │ │ History.KeepLast(depth=1)                                                                                                            │ │ │
│ │ │ IgnoreLocal.Nothing                                                                                                                  │ │ │
│ │ │ LatencyBudget(budget='zero')                                                                                                         │ │ │
│ │ │ Lifespan(lifespan='infinity')                                                                                                        │ │ │
│ │ │ Liveliness.Automatic(lease_duration='infinity')                                                                                      │ │ │
│ │ │ Ownership.Shared                                                                                                                     │ │ │
│ │ │ OwnershipStrength(strength=0)                                                                                                        │ │ │
│ │ │ PresentationAccessScope.Instance(coherent_access=False, ordered_access=False)                                                        │ │ │
│ │ │ Reliability.Reliable(max_blocking_time='100 milliseconds')                                                                           │ │ │
│ │ │ ResourceLimits(max_samples=-1, max_instances=-1, max_samples_per_instance=-1)                                                        │ │ │
│ │ │ TransportPriority(priority=0)                                                                                                        │ │ │
│ │ │ WriterDataLifecycle(autodispose=True)                                                                                                │ │ │
│ │ ╰──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────╯ │ │
│ │ ┌────────────────┬───────────────────────────────────────┐                                                                               │ │
│ │ │ Typename       │     unitree_go::msg::dds_::MotorCmds_ │                                                                               │ │
│ │ │ XTypes Type ID │ COMPLETE 3D6FC5EAA483DD0A5B41620CCB2A │                                                                               │ │
│ │ └────────────────┴───────────────────────────────────────┘                                                                               │ │
│ │               Publications                                                                                                               │ │
│ │ ┏━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┓                                                                                                 │ │
│ │ ┃ GUID                                 ┃                                                                                                 │ │
│ │ ┡━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┩                                                                                                 │ │
│ │ │ 011013af-4f50-e271-6313-fde600000203 │                                                                                                 │ │
│ │ └──────────────────────────────────────┘                                                                                                 │ │
│ ╰──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────╯ │
╰──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────╯
```

#### 5.6.2 小结

> **网络层**：进程通过 10.0.7.70 的物理网卡通信，发现机制使用 UDP 组播 (239.255.0.1:7400)。
>
> **话题层**：统一使用 `rt/motor_cmds`，这是 Unitree SDK 定义的电机控制消息 Topic。
>
> **进程层**：1 个发布者：Python 进程 103474，负责写入电机指令； 2 个订阅者：C++ 进程 102724 + Python 进程 102756，负责监听指令。
>
> **QoS 策略**：发布者：`Reliable` → 确保消息可靠投递； 订阅者：`BestEffort` → 不保证完整性，可能会丢包，但速度更快。

‍

## 6. Unitree SDK 介绍

在前面几章中，我们已经学习了 Cyclone DDS 的核心库安装、IDL 类型定义与代码生成，以及如何手动实现一个电机指令的 **发布 / 订阅** 示例。这些步骤帮助我们理解了 DDS 通信的底层机制。但在实际项目中，开发者通常不需要从零开始封装 DDS 类型和通信逻辑——因为宇树已经在其 **官方 SDK** 中完成了这些工作。Unitree SDK 就是对 Cyclone DDS 的二次封装，它提供了更高层次的 API，使用户能够直接操作机器人硬件（如电机、传感器、控制器），而不必关心底层的通信细节。下面我们分 **C++ 版本** 和 **Python 版本** 来介绍。

### 6.1 C++ 版本

C++ 版本的 SDK 是 [unitree_sdk2](https://github.com/unitreerobotics/unitree_sdk2)。它在构建时会自动依赖 Cyclone DDS 的核心 C 库，并把必要的 DDS 类型与封装接口打包好。

安装步骤：

```bash
cd ~
git clone https://github.com/unitreerobotics/unitree_sdk2
cd unitree_sdk2
mkdir build install
cd build
# CMAKE_INSTALL_PREFIX 指定安装路径
cmake .. -DCMAKE_INSTALL_PREFIX=../install
# 或者直接安装到系统路径
cmake .. -DCMAKE_INSTALL_PREFIX=/usr/local
sudo make install
# You can refer to example/cmake_sample on how to import the unitree_sdk2 into your CMake project.
```

安装后目录结构如下：

```bash
~/unitree_sdk2$ tree -L 2
.
├── cmake
│   ├── unitree_sdk2Config.cmake.in
│   └── unitree_sdk2Targets.cmake
├── CMakeLists.txt
├── example
├── include
│   └── unitree
│       ├── common    # 基础设施作用，其封装了 Cyclone DDS 的初始化流程，确保在 SDK 启动时创建唯一的 `DomainParticipant` 并设置网络接口等
│       ├── idl       # 封装了所有机器人通信所需的 IDL 数据类型，比如电机、灵巧手、传感器数据等
│       └── robot     # 按机器人系列分工封装 API，包含低层控制、高层 RPC 客户端、遥控、图像接口等模块
├── lib
│   ├── aarch64
│   │   └── libunitree_sdk2.a  # arm 架构的静态库文件，封装了头文件中的所有源码实现
│   └── x86_64
│       └── libunitree_sdk2.a  # x86 架构的静态库文件，封装了头文件中的所有源码实现
└── thirdparty                 # 预编译好的 Cyclone DDS 头文件和库文件（详见第3章）
    ├── CMakeLists.txt
    ├── include
    │   ├── dds
    │   ├── ddsc
    │   └── ddscxx
    └── lib
        ├── aarch64
        └── x86_64
```

从目录可以看出：

- **common** 模块屏蔽了 DDS 初始化细节；
- **idl** 模块集中定义了机器人所有通信数据结构；
- **robot** 模块则暴露了机器人控制的主要 API。

因此，使用 Unitree SDK 后，我们可以直接调用 `unitree::robot` 提供的接口，而不必自己维护 DDS 参与者、主题和读写器。

### 6.2 Python 版本

Python 版本 SDK 是 [unitree_sdk2_python](https://github.com/unitreerobotics/unitree_sdk2_python)。它本质上是基于前面 C++ SDK 的 Python 绑定，调用方式和封装风格非常类似。

安装步骤：

```bash
cd ~ 
git clone https://github.com/unitreerobotics/unitree_sdk2_python
cd unitree_sdk2_python
pip install -e .
```

错误说明（与第 3.3 节的错误相同）

```bash
(base) silencht@silencht-laptop:~/unitree_sdk2_python$ pip install -e .
Obtaining file:///home/silencht/unitree_sdk2_python
  Installing build dependencies ... done
  Checking if build backend supports build_editable ... done
  Getting requirements to build editable ... done
  Preparing editable metadata (pyproject.toml) ... done
Collecting cyclonedds==0.10.2 (from unitree_sdk2py==1.0.1)
  Downloading cyclonedds-0.10.2.tar.gz (156 kB)
  Installing build dependencies ... done
  Getting requirements to build wheel ... error
  error: subprocess-exited-with-error
  
  × Getting requirements to build wheel did not run successfully.
  │ exit code: 1
  ╰─> [1 lines of output]
      Could not locate cyclonedds. Try to set CYCLONEDDS_HOME or CMAKE_PREFIX_PATH
      [end of output]
  
  note: This error originates from a subprocess, and is likely not a problem with pip.
error: subprocess-exited-with-error

× Getting requirements to build wheel did not run successfully.
│ exit code: 1
╰─> See above for output.

note: This error originates from a subprocess, and is likely not a problem with pip.
```

Python 和 C++ 的 API 绑定库要使用上述安装的核心 C 库，故安装该库之前，要安装、编译核心 C 库，并使用 `CYCLONEDDS_HOME` 环境变量来指定核心 C 库的安装路径。有关详细信息，请参阅： https: [//pypi.org/project/cyclonedds/#installing-with-pre-built-binaries](https://pypi.org/project/cyclonedds/#installing-with-pre-built-binaries)。Cyclone DDS 核心 C 库安装方式请参考 3.1 节。

### 6.3 SDK 驱动开发

### 6.4 小结

到目前为止，前几章我们采用的是  **“原生方式”** ：自己编写 IDL、生成类型支持代码，并手动创建`DomainParticipant、Topic、Writer、Reader`等。这样做的好处是灵活度高，可以完整掌握 DDS 的底层通信原理，但学习曲线相对较陡，更适合教学、科研和定制化开发。

本章介绍的 Unitree SDK 则属于 **“高级 API 方式”：** 该 SDK 深度整合了所有必要的 DDS 初始化（包括创建唯一的 `DomainParticipant`、配置网络接口、管理通信资源），并预载了宇树机器人所需的 IDL 类型与 Topic 定义。开发者只需直接调用几行高层 API，就能快速实现宇树机器人的状态订阅与控制命令发布。这样的设计大幅降低使用门槛，让你在短时间内即可构建一个完整的机器人控制系统，是工程应用与快速迭代的利器。

## 7. DDS 通信问题

### 7.1 快速判断技巧

对于刚接触 Cyclone DDS / Unitree SDK 的新手来说，最常见的困惑就是：我的 PC 和机器人到底能不能发现彼此，从而建立 DDS 通信？以下是简单的确认方法。

1. **检查物理连接**

    看网线/USB 网卡指示灯是否常亮/闪烁；Wi-Fi 请确认连接的是机器人所在的同一个路由器/AP。

    有多网卡时，先想清楚用哪块网卡跑 DDS。

    若异常：换网线/接口，确认接到了机器人交换机或与之直连的路由器/交换机端口。
2. **是否在同一 IP 子网**

    在 **用户电脑** 上查看 IP 地址：

    ```bash
    ip addr  # or ifconfig
    ```

    计划用于 DDS 的那块网卡应在 `192.168.123.x/24` 段（与 PC1/PC2 一致）。

    若不在同一网段：把该网卡改到 `192.168.123.x/24`，或把路由器 LAN 段改到这个网段。
3. **测试网络连通性（Ping）**

    在用户电脑上，尝试 **ping 机器人 IP**：

    ```bash
    ping 192.168.123.161  # PC1
    ping 192.168.123.164  # PC2
    ```

    如果能收到 `64 bytes from 192.168.123.161/164: icmp_seq=xx ttl=xx time=x ms`，说明网络互通。

    若不通：大多是 IP / 子网掩码不对、接口未启用或没真正接到同一网段，先修正这一步。
4. **DDS 是否完成自动发现**

    根据第 3.4 节列出的命令行工具以及第 5.6 节的分析过程示例，可以查看当前网络中有哪些话题被发现：

    ```bash
    cyclonedds ps 
    # 如果能看到机器人发出的 rt/lowstate rt/lowcmd 等各种话题，则说明发现成功
    # 如果输出以下0个实体，则说明网络配置存在问题，无法进行 DDS 自动发现
    0:00:01 ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ Entities discovered: 0
    ┏━━━━━━┳━━━━━━━━━━━━━┳━━━━━┳━━━━━━━━━━━━━━┳━━━━━━━━┓
    ┃ Host ┃ Application ┃ Pid ┃ Participants ┃ Topics ┃
    ┡━━━━━━╇━━━━━━━━━━━━━╇━━━━━╇━━━━━━━━━━━━━━╇━━━━━━━━┩
    └──────┴─────────────┴─────┴──────────────┴────────┘
    # 常见原因与处理：
    #   不在同一二层广播域/VLAN：把 PC 接到机器人交换机，或与之同一 VLAN/AP。
    #   Domain ID 不一致：两端统一为相同的 Domain ID（Unitree 示例常用 0）。
    #   多网卡走错网段：DDS 通道初始化时指定正确网卡，或用环境变量固定接口，例如：
    export CYCLONEDDS_URI='<CycloneDDS><Domain><General><Interfaces><NetworkInterface name="eth0"/></Interfaces></General></Domain></CycloneDDS>'
    ```

### 7.2 开发判断技巧

在上述网络通信和DDS自动发现保证正常后，如果您正在开发 DDS 通信相关的驱动应用，以下内容可能对您排查 DDS 数据通信问题有所帮助。

- 订阅者能成功接收消息的前提条件

  1. **Domain ID 一致**：必须在同一个 Domain 内，否则无法互通。
  2. **Topic 名称一致**：Topic 名不一致时，消息不会路由。
  3. **IDL 类型一致**：Typename 和 Type ID 必须相同，字段定义也要完全匹配。
  4. **QoS 策略兼容**：QoS 的兼容规则为请求-提供，订阅方请求的策略不能高于发布方提供的能力，否则会匹配失败。如果用户没有手动特地更改 QoS 配置，一般此项不会存在问题。

- 调试技巧

  1. **确认参与者和话题是否出现**  
      使用 `cyclonedds ps` 或 `cyclonedds ls`，确认发布者和订阅者的 DomainParticipant 是否存在，以及是否声明了相同的 Topic。
  2. **检查 Domain 与 Topic**  
      确认 Domain ID 和 Topic 名是否匹配。
  3. **核对 Typename 与 Type ID**  
      如果 Topic 相同但 Type ID 不同，说明 IDL 定义不一致，需要统一 `.idl` 文件并重新生成代码。
  4. **排查 QoS 设置**  
      确认 QoS 是否兼容，特别是可靠性和持久性策略。但在大多数默认配置下，这通常不是主要问题。

总结来说，`cyclonedds ls` 就像 **DDS 调试放大镜**，帮助我们一步步缩小排查范围：先看有没有参与者，再看话题是否对齐，最后再比对类型和 QoS，从而快速锁定问题。

------
> 本教程由 宇树科技 [Silencht](https://github.com/silencht) 撰写，基于个人实践的理解与总结，难免有误，欢迎批评指正与交流。  📧 silencht@qq.com
‍
