<p align="center">
  <img src="doc/banner.png" alt="ros2-bridger：机器人数据流向笔记本上的 ROS 2 视图" width="100%">
</p>

<p align="center">
  <a href="README.md">English</a> | <b>中文</b>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-Apache--2.0-2f6feb" alt="License: Apache-2.0"></a>
  <img src="https://img.shields.io/badge/ROS%202-Foxy%20%7C%20Humble%20%7C%20Jazzy%20%7C%20Lyrical-2f6feb" alt="ROS 2 Foxy | Humble | Jazzy | Lyrical">
  <img src="https://img.shields.io/badge/arch-x86__64%20%7C%20aarch64-2f6feb" alt="x86_64 | aarch64">
  <img src="https://img.shields.io/badge/mrosbridger-0.9.7-2f6feb" alt="mrosbridger 0.9.7">
</p>

# ros2-bridger

ros2_bridger 用于将开发机接入 LimX 机器人网络，实现跨网络的 ROS 2 通信。本仓库提供 x86_64（amd64）与 aarch64 两种架构、ROS 2 Foxy / Humble / Jazzy / Lyrical 四个发行版的预编译包。

> **适用范围：** 本仓库只提供预编译包，不包含桥接程序的源代码。它运行在你的开发机上，
> 依赖已安装在 `/opt/ros/<distro>` 的 ROS 2。

## 亮点

- **无需编译。** source 两个环境文件就能启动。
- **八套现成构建。** x86_64 与 aarch64，各覆盖 ROS 2 Foxy、Humble、Jazzy、Lyrical。
- **用熟悉的 ROS 2 工具看机器人数据。** 机器人 MROS 网络上的话题、服务和动作会出现在
  `ros2 topic list`、rviz2 和你自己的节点里。
- **双向可选，带过滤。** MROS → ROS 2 默认开启，ROS 2 → MROS 可按需打开，两个方向都支持包含 / 排除列表。
- **附带 LimX 接口包。** 机械臂、灵巧手、上半身、遥操作和 TRON2 操作相关的消息与服务包随桥接一起提供。

## 支持的平台

| 架构 | ROS 2 | Ubuntu | 需要 source 的文件 |
|---|---|---|---|
| x86_64 | Foxy | 20.04 | `amd64/foxy/install/setup.bash` |
| x86_64 | Humble | 22.04 | `amd64/humble/install/setup.bash` |
| x86_64 | Jazzy | 24.04 | `amd64/jazzy/install/setup.bash` |
| x86_64 | Lyrical | 26.04 | `amd64/lyrical/install/setup.bash` |
| aarch64 | Foxy | 20.04 | `aarch64/foxy/install/setup.bash` |
| aarch64 | Humble | 22.04 | `aarch64/humble/install/setup.bash` |
| aarch64 | Jazzy | 24.04 | `aarch64/jazzy/install/setup.bash` |
| aarch64 | Lyrical | 26.04 | `aarch64/lyrical/install/setup.bash` |

Ubuntu 版本取各 ROS 2 发行版的 Tier 1 平台；各构建中的 Python 包版本与之对应（3.8、3.10、3.12、3.14）。

## 工作原理

<p align="center">
  <img src="doc/bridge_zh.png" alt="左边是运行 ROS 2 与 ros2_bridger 的电脑，右边是 LimX 机器人：数据默认从 MROS 桥接到 ROS 2，按需从 ROS 2 桥接到 MROS，两者通过有线或无线接入同一网段" width="100%">
</p>

## 快速开始

以接入机器人网络、装有 ROS 2 Humble 的 x86_64 机器为例。桥接程序用 Git LFS 存储，克隆前请先安装 `git-lfs`：

```bash
git clone https://github.com/limxdynamics/ros2-bridger.git
cd ros2-bridger
export MROS_IP_LIST=10.192.1.x
source /opt/ros/humble/setup.bash
source amd64/humble/install/setup.bash
ros2 launch mrosbridger mrosbridger.launch.py
```

然后在另一个终端运行 `ros2 topic list`。其他架构和发行版请按[支持的平台](#支持的平台)选择对应的环境文件。

## 完整使用步骤

<p align="center">
  <img src="doc/setup_zh.png" alt="五个步骤：接入机器人网络、调大套接字缓冲、设置 MROS_IP_LIST、加载两个环境、启动并验证" width="100%">
</p>

### 1. 网络连接与验证

- 连接机器人网络：通过有线或无线方式接入机器人所在局域网（确保与目标设备在同一网段）。

- 网络连通性测试：

  ```bash
  # 测试与目标设备（10.192.1.2）的连通性
  ping 10.192.1.2
  ```

- 调整网络缓冲区（提升通信性能，只需执行一次，重复执行不会产生重复配置）：

  ```bash
  echo -e "net.core.wmem_max=12582912\nnet.core.rmem_max=12582912" | sudo tee /etc/sysctl.d/60-ros2-bridger.conf
  sudo sysctl --system
  ```

### 2. 配置 ros2_bridger 连接参数

- 设置 ros2_bridger 通信地址：

  ```bash
  export MROS_IP_LIST=10.192.1.x
  ```

### 3. 启动 ros2_bridger

根据本地设备架构和 ROS 2 发行版选择对应命令。

<p align="center">
  <img src="doc/packages_zh.png" alt="每个 install 目录中的包：mrosbridger 桥接程序、LimX 接口包、会覆盖系统同名包的定制版 std_msgs 与 std_srvs，以及测试用动作" width="100%">
</p>

> **注意：** 本仓库的 `install/` 目录中包含定制版的 `std_msgs` 与 `std_srvs`，source 之后会覆盖系统自带的同名包。建议在**单独的终端**中运行 ros2_bridger，不要在同一终端中编译或运行您自己的 ROS 2 工作空间。

#### 3.1 x86_64 架构

- ROS2 Foxy

  ```bash
  # 加载 ROS 环境
  source /opt/ros/foxy/setup.bash

  # 加载 ros2_bridger 安装环境
  source amd64/foxy/install/setup.bash

  # 启动桥接节点
  ros2 launch mrosbridger mrosbridger.launch.py
  ```

- ROS2 Humble

  ```bash
  # 加载 ROS 环境
  source /opt/ros/humble/setup.bash

  # 加载 ros2_bridger 安装环境
  source amd64/humble/install/setup.bash

  # 启动桥接节点
  ros2 launch mrosbridger mrosbridger.launch.py
  ```

- ROS2 Jazzy

  ```bash
  # 加载 ROS 环境
  source /opt/ros/jazzy/setup.bash

  # 加载 ros2_bridger 安装环境
  source amd64/jazzy/install/setup.bash

  # 启动桥接节点
  ros2 launch mrosbridger mrosbridger.launch.py
  ```

- ROS2 Lyrical

  ```bash
  # 加载 ROS 环境
  source /opt/ros/lyrical/setup.bash

  # 加载 ros2_bridger 安装环境
  source amd64/lyrical/install/setup.bash

  # 启动桥接节点
  ros2 launch mrosbridger mrosbridger.launch.py
  ```

#### 3.2 aarch64 架构

- ROS2 Foxy

  ```bash
  # 加载 ROS 环境
  source /opt/ros/foxy/setup.bash

  # 加载 ros2_bridger 安装环境
  source aarch64/foxy/install/setup.bash

  # 启动桥接节点
  ros2 launch mrosbridger mrosbridger.launch.py
  ```

- ROS2 Humble

  ```bash
  # 加载 ROS 环境
  source /opt/ros/humble/setup.bash

  # 加载 ros2_bridger 安装环境
  source aarch64/humble/install/setup.bash

  # 启动桥接节点
  ros2 launch mrosbridger mrosbridger.launch.py
  ```

- ROS2 Jazzy

  ```bash
  # 加载 ROS 环境
  source /opt/ros/jazzy/setup.bash

  # 加载 ros2_bridger 安装环境
  source aarch64/jazzy/install/setup.bash

  # 启动桥接节点
  ros2 launch mrosbridger mrosbridger.launch.py
  ```

- ROS2 Lyrical

  ```bash
  # 加载 ROS 环境
  source /opt/ros/lyrical/setup.bash

  # 加载 ros2_bridger 安装环境
  source aarch64/lyrical/install/setup.bash

  # 启动桥接节点
  ros2 launch mrosbridger mrosbridger.launch.py
  ```

#### 3.3 启动参数（可选）

可在启动命令后追加 `参数名:=值` 来调整桥接行为，例如：

```bash
ros2 launch mrosbridger mrosbridger.launch.py bridge_ros2mros:=true
```

| 参数 | 默认值 | 说明 |
| --- | --- | --- |
| `bridge_mros2ros` | `true` | 是否将 MROS 端的服务/发布者桥接给 ROS 端的客户端/订阅者 |
| `bridge_ros2mros` | `false` | 是否将 ROS 端的服务/发布者桥接给 MROS 端的客户端/订阅者 |
| `mros2ros_include` | 空 | MROS→ROS 方向仅桥接的话题、服务和动作，多个名称用 `;` 分隔 |
| `mros2ros_execlude` | 空 | MROS→ROS 方向排除的话题、服务和动作，多个名称用 `;` 分隔 |
| `ros2mros_include` | 空 | ROS→MROS 方向仅桥接的话题、服务和动作，多个名称用 `;` 分隔 |
| `ros2mros_execlude` | 空 | ROS→MROS 方向排除的话题、服务和动作，多个名称用 `;` 分隔 |

> 注：参数名中的 `execlude` 为当前版本的实际拼写，请按原样使用。

### 4. 验证桥接是否生效

- 查看节点是否正常启动：

  ```bash
  # 新开终端，查看活跃节点
  ros2 node list
  ```

- 测试话题通信：

  ```bash
  # 查看桥接的话题列表
  ros2 topic list
  ```

## 许可证

本仓库采用 Apache License 2.0，见 [`LICENSE`](LICENSE)。[`NOTICE`](NOTICE) 列出了随仓提供的各个包；
每个包自身的许可证记录在其 `package.xml` 中。
