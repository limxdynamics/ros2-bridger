<p align="center">
  <img src="doc/banner.png" alt="ros2-bridger: robot data flowing from a LimX robot to a ROS 2 view of it on a laptop" width="100%">
</p>

<p align="center">
  <b>English</b> | <a href="README_cn.md">中文</a>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-Apache--2.0-2f6feb" alt="License: Apache-2.0"></a>
  <img src="https://img.shields.io/badge/ROS%202-Foxy%20%7C%20Humble%20%7C%20Jazzy%20%7C%20Lyrical-2f6feb" alt="ROS 2 Foxy | Humble | Jazzy | Lyrical">
  <img src="https://img.shields.io/badge/arch-x86__64%20%7C%20aarch64-2f6feb" alt="x86_64 | aarch64">
  <img src="https://img.shields.io/badge/mrosbridger-0.9.7-2f6feb" alt="mrosbridger 0.9.7">
</p>

# ros2-bridger

ros2_bridger connects development machines to LimX robot networks for cross-network ROS 2 communication. This repository ships prebuilt packages for x86_64 (amd64) and aarch64, covering ROS 2 Foxy, Humble, Jazzy, and Lyrical.

> **Scope:** prebuilt packages only; the bridge's source code is not part of
> this repository. You run it on your development machine, next to an
> existing ROS 2 installation in `/opt/ros/<distro>`.

## Highlights

- **No build step.** Source two setup files and launch; nothing to compile.
- **Eight ready builds.** x86_64 and aarch64, each for ROS 2 Foxy, Humble,
  Jazzy and Lyrical.
- **Robot topics in your ROS 2 tools.** Topics, services and actions from the
  robot's MROS network appear in `ros2 topic list`, rviz2 and your own nodes.
- **Two directions, filtered.** MROS → ROS 2 is on by default, ROS 2 → MROS
  can be switched on, and each direction takes include / exclude lists.
- **LimX interfaces included.** Message and service packages for arms, hands,
  upper body, teleoperation and TRON2 manipulation ship alongside the bridge.

## Supported platforms

| Architecture | ROS 2 | Ubuntu | Setup file to source |
|---|---|---|---|
| x86_64 | Foxy | 20.04 | `amd64/foxy/install/setup.bash` |
| x86_64 | Humble | 22.04 | `amd64/humble/install/setup.bash` |
| x86_64 | Jazzy | 24.04 | `amd64/jazzy/install/setup.bash` |
| x86_64 | Lyrical | 26.04 | `amd64/lyrical/install/setup.bash` |
| aarch64 | Foxy | 20.04 | `aarch64/foxy/install/setup.bash` |
| aarch64 | Humble | 22.04 | `aarch64/humble/install/setup.bash` |
| aarch64 | Jazzy | 24.04 | `aarch64/jazzy/install/setup.bash` |
| aarch64 | Lyrical | 26.04 | `aarch64/lyrical/install/setup.bash` |

Ubuntu versions are each ROS 2 distribution's Tier 1 platform; the Python
packages in each build match them (3.8, 3.10, 3.12, 3.14).

## How it works

<p align="center">
  <img src="doc/bridge_en.png" alt="Your laptop running ROS 2 and ros2_bridger on the left, the LimX robot on the right: robot data flows MROS to ROS 2 by default, ROS 2 to MROS on request, over a wired or Wi-Fi link on the same subnet" width="100%">
</p>

## Quick start

On an x86_64 machine with ROS 2 Humble, connected to the robot network.
The bridge binaries are stored with Git LFS, so install `git-lfs` before
cloning:

```bash
git clone https://github.com/limxdynamics/ros2-bridger.git
cd ros2-bridger
export MROS_IP_LIST=10.192.1.x
source /opt/ros/humble/setup.bash
source amd64/humble/install/setup.bash
ros2 launch mrosbridger mrosbridger.launch.py
```

Then run `ros2 topic list` in another terminal. Other architectures and
distributions: pick the setup file from [Supported platforms](#supported-platforms).

## Complete usage steps

<p align="center">
  <img src="doc/setup_en.png" alt="Five setup steps: join the robot network, raise socket buffers, set MROS_IP_LIST, source the two setup files, launch and verify" width="100%">
</p>

### 1. Network Connection and Verification

- Connect to the Robot Network: Access the robot's local area network via wired or wireless connection (ensure it is on the same network segment as the target device).

- Network Connectivity Test:

  ```bash
  # Test connectivity to the target device (10.192.1.2)
  ping 10.192.1.2
  ```

- Adjust network buffer (improves communication performance; safe to run more than once):

  ```bash
  echo -e "net.core.wmem_max=12582912\nnet.core.rmem_max=12582912" | sudo tee /etc/sysctl.d/60-ros2-bridger.conf
  sudo sysctl --system
  ```

### 2. Configure ros2_bridger Connection Parameters

- Set the ros2_bridger communication address:

  ```bash
  export MROS_IP_LIST=10.192.1.x
  ```

### 3. Launch ros2_bridger

Select the corresponding commands based on the local device architecture and ROS 2 distribution.

<p align="center">
  <img src="doc/packages_en.png" alt="Packages in each install directory: the mrosbridger bridge, LimX interface packages, customised std_msgs and std_srvs that override the system packages, and test actions" width="100%">
</p>

> **Note:** The `install/` directories in this repository contain customized `std_msgs` and `std_srvs` packages that override the system packages of the same name once sourced. Run ros2_bridger in a **dedicated terminal**, and do not build or run your own ROS 2 workspace in the same terminal.

#### 3.1 x86_64 Architecture

- ROS2 Foxy

  ```bash
  # Load ROS environment
  source /opt/ros/foxy/setup.bash

  # Load ros2_bridger installation environment
  source amd64/foxy/install/setup.bash

  # Launch the bridge node
  ros2 launch mrosbridger mrosbridger.launch.py
  ```

- ROS2 Humble

  ```bash
  # Load ROS environment
  source /opt/ros/humble/setup.bash

  # Load ros2_bridger installation environment
  source amd64/humble/install/setup.bash

  # Launch the bridge node
  ros2 launch mrosbridger mrosbridger.launch.py
  ```

- ROS2 Jazzy

  ```bash
  # Load ROS environment
  source /opt/ros/jazzy/setup.bash

  # Load ros2_bridger installation environment
  source amd64/jazzy/install/setup.bash

  # Launch the bridge node
  ros2 launch mrosbridger mrosbridger.launch.py
  ```

- ROS2 Lyrical

  ```bash
  # Load ROS environment
  source /opt/ros/lyrical/setup.bash

  # Load ros2_bridger installation environment
  source amd64/lyrical/install/setup.bash

  # Launch the bridge node
  ros2 launch mrosbridger mrosbridger.launch.py
  ```

#### 3.2 aarch64 Architecture

- ROS2 Foxy

  ```bash
  # Load ROS environment
  source /opt/ros/foxy/setup.bash

  # Load ros2_bridger installation environment
  source aarch64/foxy/install/setup.bash

  # Launch the bridge node
  ros2 launch mrosbridger mrosbridger.launch.py
  ```

- ROS2 Humble

  ```bash
  # Load ROS environment
  source /opt/ros/humble/setup.bash

  # Load ros2_bridger installation environment
  source aarch64/humble/install/setup.bash

  # Launch the bridge node
  ros2 launch mrosbridger mrosbridger.launch.py
  ```

- ROS2 Jazzy

  ```bash
  # Load ROS environment
  source /opt/ros/jazzy/setup.bash

  # Load ros2_bridger installation environment
  source aarch64/jazzy/install/setup.bash

  # Launch the bridge node
  ros2 launch mrosbridger mrosbridger.launch.py
  ```

- ROS2 Lyrical

  ```bash
  # Load ROS environment
  source /opt/ros/lyrical/setup.bash

  # Load ros2_bridger installation environment
  source aarch64/lyrical/install/setup.bash

  # Launch the bridge node
  ros2 launch mrosbridger mrosbridger.launch.py
  ```

#### 3.3 Launch Arguments (Optional)

Append `name:=value` to the launch command to adjust bridging behavior, for example:

```bash
ros2 launch mrosbridger mrosbridger.launch.py bridge_ros2mros:=true
```

| Argument | Default | Description |
| --- | --- | --- |
| `bridge_mros2ros` | `true` | Bridge MROS servers/publishers to ROS clients/subscribers |
| `bridge_ros2mros` | `false` | Bridge ROS servers/publishers to MROS clients/subscribers |
| `mros2ros_include` | empty | MROS→ROS topics, services, and actions to include; separate names with `;` |
| `mros2ros_execlude` | empty | MROS→ROS topics, services, and actions to exclude; separate names with `;` |
| `ros2mros_include` | empty | ROS→MROS topics, services, and actions to include; separate names with `;` |
| `ros2mros_execlude` | empty | ROS→MROS topics, services, and actions to exclude; separate names with `;` |

> Note: `execlude` is the actual spelling used by the current release; use it exactly as shown.

### 4. Verify the Bridge Works

- Check that the node starts normally:

  ```bash
  # Open a new terminal and list active nodes
  ros2 node list
  ```

- Test topic communication:

  ```bash
  # List bridged topics
  ros2 topic list
  ```

## License

The repository is licensed under the Apache License 2.0; see [`LICENSE`](LICENSE).
[`NOTICE`](NOTICE) lists the shipped packages; each package's own license is
recorded in its `package.xml`.
