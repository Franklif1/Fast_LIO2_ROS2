# Fast_LIO2_ROS2

原仓库：https://github.com/hku-mars/FAST_LIO

ROS2版仓库：https://github.com/Ericsii/FAST_LIO

基于 Ericsii / FAST_LIO_ROS2 增加了对 Livox HAP 通过 livox_ros_driver2 发布的 PointCloud2 点云格式（PointXYZRTLT）的支持。 

## 安装

### 安装Livox-SDK2

```bash
git clone https://github.com/Livox-SDK/Livox-SDK2.git livox_ws/src/Livox-SDK2
cd livox_ws/src/Livox-SDK2/
mkdir build
cd build
cmake .. && make -j
sudo make install
```

**（卸载）**

```bash
sudo rm -rf /usr/local/lib/liblivox_lidar_sdk_*
sudo rm -rf /usr/local/include/livox_lidar_*
```

### 安装livox_ros_driver2

```bash
git clone https://github.com/Ericsii/livox_ros_driver2.git livox_ws/src/livox_ros_driver2
colcon build --packages-select livox_ros_driver2 --symlink-install
```

之后运行时需`source livox_ws/install/setup.bash`，建议写入`~/.bashrc`

### 安装fast_lio2 ros2

```bash
cd fast_lio2/src # cd into a ros2 workspace folder
git clone https://github.com/Franklif1/Fast_LIO2_ROS2.git --recursive
cd ..
rosdep install --from-paths src --ignore-src -y
colcon build --packages-select fast_lio --symlink-install
```

## 运行

先修改配置文件

- 对于Livox自定义点云格式`livox_ros_driver2/CustomMsg`（使用`msg_HAP.launch`收集点云），设置`lidar_type` 为 `1`
- 对于通用的 PointCloud2 输入格式，设置`lidar_type` 为 `4` ，但不会进行点云去畸变。且此时代码逻辑`mid360_handler` 计算单个点相对时间偏移（`curvature`）的方式，是基于点所在的水平偏航角（yaw_angle）和雷达的旋转角速度（omega_l）。 这种计算方式**仅适用于 360 度机械旋转扫描的雷达**
- 对于Livox HAP的PointCloud2格式（使用`rviz_HAP.launch`收集点云，格式为PointXYZRTLT），设置`lidar_type` 为 `5`

```bash
source install/setup.bash

#ros2 launch fast_lio mapping.launch.py config_path:=<path_to_your_config_file> config_file:=m2.yaml
ros2 launch fast_lio mapping.launch.py config_path:=<path_to_your_config_file> config_file:=hap.yaml
```

**保存点云**
1. 在config.yaml中将`pcd_save_en`设为`true`
2. 在config.yaml中的`publish`加上一行`map_en: true`
3. 启动rqt,在Plugins->Services->Service Caller中，调用服务 /map_save
