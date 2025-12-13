# 创乐博机械臂自动抓取上位机代码

本项目基于ROS2+MoveIt+MTC建立，旨在接收相机识别到的目标点，进行自动路径规划与决策完成自动抓取，目前只应用于仿真平台rviz2

## 目录结构与功能

****

源代码位于`src/`:

- `src/arm5dof_description`:用于存放机械臂的描述文件
- `src/arm5dof_movegroup`:（占位）测试使用的仿真相机识别节点和move_group节点
- `src/arm5dof_moveit_config`:Moveit2生成的配置文件和启动文件
- `src/arm5dof_moveit_ikfast_plugin`:ikfast配置包
- `src/srm5dof_mtc`:MTC实现代码
- `src/arm5dof_target_detect`:自定义消息包，用于目标位置传递

## 运行依赖

****

建议环境：Ubuntu 22.04 + ROS 2 Humble。

- ROS 基础与可视化：`ros-humble-desktop`、`ros-humble-robot-state-publisher`、`ros-humble-rviz2`、`ros-humble-joint-state-publisher-gui`
- MoveIt 2：`ros-humble-moveit`
- MTC：`moveit_task_constructors`
- OpenCV（用于 `detect_node`）：`libopencv-dev`

## 构建与启动

****

1）构建

```bash
colcon build --cmake-args -DCMAKE_EXPORT_COMPILE_COMMANDS=ON
```

2）启动测试文件

```bash
source install/setup.bash
ros2 launch arm5dof_mtc mtc0.launch.py
```

启动后：

- RViz 会显示机械臂（名称：arm5dof）模型，自动执行任务（从初始状态运动到目标点并放置到目标位置后回退到安全位置）；

## 主要节点与话题

****

- robot_state_publisher
  - 订阅：`/robot_description`
  - 发布：TF（用于 RViz 展示）
- move_group（MoveIt 2）
  - 参数：由 `arm5dof_moveit_config/config` 提供（SRDF/OMPL/KDL 等）
  - 
- arm5dof_mtc（MTC）
  - 发布：任务结构
  - 参数：move_config.to_moveit_configs()

## 参数与配置

****



## 代码空间结构

****

master分支
用于提交功能成熟，运行时终端不报错的代码

beta分支
用于备份，提交功能基本实现，但仍然有漏洞的代码
test：可以使用mtc，但是抓取位置偏离，且终端有报错