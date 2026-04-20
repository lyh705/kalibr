![Kalibr](https://raw.githubusercontent.com/wiki/ethz-asl/kalibr/images/kalibr_small.png)

# Kalibr 中文说明

Kalibr 是一个多传感器标定工具箱，主要支持以下标定任务：

1. 多相机标定：支持多相机系统的内参和外参标定，支持多种相机模型。
2. 相机-IMU 联合标定（CAM-IMU）：估计 IMU 相对相机系统的空间外参、时间偏移和 IMU 内参。
3. IMU-IMU 联合标定（IMU-IMU）：估计多个 IMU 之间的空间外参、时间偏移和 IMU 内参（需要至少一个辅助相机）。
4. Rolling Shutter 相机标定：支持滚动快门相机的投影、畸变和快门参数标定。

原项目主页与文档：

- 仓库主页：https://github.com/ethz-asl/kalibr
- 安装说明：https://github.com/ethz-asl/kalibr/wiki/installation
- Wiki 文档：https://github.com/ethz-asl/kalibr/wiki

## 适用环境（推荐）

以下是目前最稳的环境组合：

- Ubuntu 20.04
- ROS Noetic
- Python 3（建议 3.8）
- CMake 3.16+
- GCC/G++ 9+

说明：

- Ubuntu 20.04 + Noetic 是 Kalibr 社区最常用组合。
- Ubuntu 24.04 下直接安装 ROS1 Noetic 不官方支持，容易出现依赖问题。
- 如果你的主机不是 20.04，推荐使用 Docker 运行 20.04 环境。

## 系统依赖（Ubuntu 20.04 + ROS Noetic）

先配置 ROS 源（若已配置可跳过）：

```bash
sudo apt update
sudo apt install -y curl gnupg2 lsb-release
sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros1-latest.list'
curl -s https://raw.githubusercontent.com/ros/rosdistro/master/ros.asc | sudo apt-key add -
sudo apt update
```

安装基础依赖：

```bash
sudo apt install -y \
  build-essential cmake git wget \
  python3-setuptools python3-rosinstall python3-rosinstall-generator python3-vcstool \
  python3-pip python3-catkin-tools python3-numpy python3-scipy python3-matplotlib python3-yaml python3-termcolor \
  python3-opencv python3-ipython python3-git \
  libeigen3-dev libboost-all-dev libopencv-dev libpoco-dev \
  libtbb-dev libblas-dev liblapack-dev libsuitesparse-dev libv4l-dev \
  doxygen \
  ros-noetic-desktop-full ros-noetic-cmake-modules \
  ros-noetic-vision-opencv ros-noetic-image-transport-plugins
```

可选 Python 包：

```bash
pip3 install --user catkin-tools empy
```

## 编译步骤（源码方式）

以下示例假设工作空间在 home 目录下：

```bash
mkdir -p ~/kalibr_ws/src
cd ~/kalibr_ws/src
git clone https://github.com/ethz-asl/kalibr.git --recursive

cd ~/kalibr_ws
source /opt/ros/noetic/setup.bash
catkin config --extend /opt/ros/noetic --cmake-args -DCMAKE_BUILD_TYPE=Release
catkin build
```

编译成功后，加载环境：

```bash
source ~/kalibr_ws/devel/setup.bash
```

## 快速自检

验证 ROS 包可见：

```bash
apt-cache policy ros-noetic-cmake-modules
apt-cache policy ros-noetic-vision-opencv
```

验证 Kalibr 命令：

```bash
which kalibr_calibrate_cameras
which kalibr_calibrate_imu_camera
```

如果命令找不到，请确认已经执行：

```bash
source ~/kalibr_ws/devel/setup.bash
```

## 常见问题

1. 找不到 python-xxx 包
- 原因：这是 Python2 时代包名，Noetic 需要 python3-xxx。
- 解决：将 python-pip、python-scipy、python-matplotlib、python-rosinstall 等替换为 python3 对应包名。

2. 找不到 ros-melodic-xxx 包
- 原因：你当前环境是 Noetic，不是 Melodic。
- 解决：把 ros-melodic-* 改成 ros-noetic-*。

3. 报 C++ 标准相关错误
- 原因：依赖库（如 ceres）要求更高 C++ 标准。
- 解决：确保工程使用 C++14 或更高（建议 C++14/C++17）。

4. Docker 容器里无法安装 ROS 包
- 原因：容器未配置 ROS 软件源。
- 解决：先执行“系统依赖”章节中的 ROS 源配置步骤。

## Docker 建议

如果你宿主机不是 Ubuntu 20.04，建议使用容器：

1. 基础镜像选择 Ubuntu 20.04。
2. 在容器内安装 ROS Noetic 和上述依赖。
3. 将数据集目录挂载到容器中，避免反复复制数据。

## 参考文献

Kalibr 的方法来源于原 README 中列出的论文，学术使用请引用对应文献：

- Rehder et al., ICRA 2016
- Furgale et al., IROS 2013
- Furgale et al., ICRA 2012
- Maye et al., IVS 2013
- Oth et al., CVPR 2013

## 许可协议

本项目遵循 BSD 许可协议。详细条款请参考原项目 README 中的 License 部分。# calibration
# calibration
