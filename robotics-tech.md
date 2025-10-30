# 机器人相关技术综述（实用版）

本文面向工程实践与系统入门，按“硬件—软件—算法—系统—应用”的路径概览机器人核心技术与常用栈，并给出学习路线与资料。

## 1. 机器人按场景与形态分类

- 移动机器人：
  - 轮式（差速、阿克曼、全向麦克纳姆/瑞士轮）
  - 履带式（强通过性）
  - 足式（双足/四足/多足，地形适应强，控制难度高）
- 工业机器人：
  - 机械臂（串联/并联，六轴主流，协作臂更安全）
  - SCARA、Delta（高速拣选）
- 服务/专用：
  - 仓储（AMR/AGV）、餐饮配送、清洁、巡检、农业、医疗、特种（矿山/消防）
- 空海平台：
  - UAV/无人机、USV/水面、AUV/水下

## 2. 硬件栈（Sensors-Actuators-Computing）

- 传感器：
  - 几何感知：2D/3D LiDAR、RGB/RGB-D 相机、立体相机、事件相机
  - 运动/定位：IMU（陀螺+加计）、轮速计、里程计、UWB、RTK-GNSS、磁罗盘
  - 接触/力：力矩传感器、六维力传感器、触觉皮肤
  - 环境/状态：超声、红外、温湿度、电流/电压、温度、关节编码器
- 执行器：
  - 电机：BLDC/PMSM（带编码器），步进（成本低、易失步）
  - 传动：减速器（谐波/行星/摆线）、丝杠、皮带、链条
  - 其他：液压、气动、直线电机、柔性致动器（SEA）
- 计算与通信：
  - 主控：x86 工控机、NVIDIA Jetson、NPU/FPGA 协处理
  - 从控：MCU（STM32、ESP32）、驱动板（CAN、EtherCAT）
  - 通信：CAN/CAN-FD、EtherCAT、RS485、以太网、WIFI/5G、UWB
- 供电与安全：
  - 电池（18650/21700/LiPo）、BMS、DC-DC
  - 急停、硬件限位、保险丝/电子熔丝、接地/EMC

## 3. 软件基础与操作系统

- 实时控制：
  - MCU 实时循环（PID/FoC），RTOS（FreeRTOS/Zephyr）
  - 硬实时 over EtherCAT，Linux PREEMPT_RT 软实时
- 机器人操作系统：
  - ROS1（melodic/noetic）：生态丰富，单主节点架构，维护状态为稳定但更少新特性
  - ROS2（foxy/humble/iron/jazzy）：基于 DDS，原生多机/实时/安全支持，推荐新项目
  - 关键概念：节点、话题、服务、动作、参数、TF/TF2、Launch、消息定义（.msg/.srv/.action）
  - 中间件：rmw、CycloneDDS、FastDDS；可替换为 Zenoh/RMF 等生态
- 仿真与可视化：
  - Gazebo/Ignition、Webots、Isaac Sim（NVIDIA）、CoppeliaSim
  - RViz/RViz2（传感与地图可视化）、Foxglove Studio、PlotJuggler（数据回放）

## 4. 运动学、动力学与控制

- 刚体运动学：
  - 正/逆运动学（FK/IK），Denavit–Hartenberg（DH）参数化
  - SE(3)/SO(3) 李群李代数表示，Twist/Adjoint
- 动力学：
  - 欧拉-拉格朗日、牛顿-欧拉，递归牛顿-欧拉算法（RNEA）
  - 质量矩阵 M(q)、科氏/离心 C(q, qdot)、重力 G(q)
- 轨迹与规划：
  - 时间/路径规划（五次多项式、样条、S曲线、梯形加减速）
  - 机器人臂轨迹：MoveIt/OMPL（RRT*/BIT*/PRM）、Tesseract、TrajOpt
- 控制：
  - 低层：PID/FoC；力矩控制；阻抗/导纳控制（交互/柔顺）
  - 最优控制：LQR/iLQR、MPC（约束控制）、滑模、自适应
  - 足式：接触序列、ZMP/Centroidal MPC、全身控制（WBIC/WBC）

## 5. 感知与定位（SLAM/VO/融合）

- 视觉与几何：
  - 特征法（ORB-SLAM2/3、VINS-Fusion）、直接法（DSO/Direct Sparse Odometry）
  - 多传感器融合：VIO/VINS（IMU+视觉），LIO（LiDAR+IMU，LIO-SAM、FAST-LIO）
- 建图：
  - 2D 栅格：GMapping、Cartographer
  - 3D：OctoMap、Voxblox、NVBlox、TSDF/ESDF
- 全局定位：
  - 回环检测（DBoW2、Scan Context）、图优化（g2o、Ceres、GTSAM）
  - GNSS/RTK 与 UWB 融合，因子图/UKF/ESKF 融合框架

## 6. 路径规划与导航（移动机器人）

- 局部规划：DWA、TEB、MPPI/MPC、Pure Pursuit
- 全局规划：A*/D* Lite、Theta*、Hybrid A*（车体约束）、采样/图搜索混合
- 代价地图：静态地图+障碍层+膨胀层+动态障碍
- 多目标与任务级：行为树（BehaviorTree.CPP）、任务规划（PDDL）、拓扑图
- ROS2 导航栈：Nav2（Planner/Controller/BT Navigator/Recovery/Costmap）

## 7. 机器学习在机器人中的应用

- 感知：
  - 目标检测/分割（YOLO、Detectron2、Segment Anything）、深度估计、语义地图
- 决策与控制：
  - 强化学习（SAC/TD3/PPO）、模仿学习（BC/GAIL/Dagger）
  - 模型学习与MPC结合（MBRL）、策略蒸馏、Sim2Real（随机化/域适配）
- 大模型与多模态：
  - VLA/LLM 作为高层任务理解与代码生成（行为树/操作脚本），语言条件的技能调用
  - 视觉-触觉-力的多模态融合（Diffusion Policy、RT-X 系列）

## 8. 多机器人系统（MRS）

- 通信与协同：
  - 去中心化（分布式最优/一致性算法）、局部通信（UWB/专网）
  - 地图融合（多主体 SLAM）、任务分配（拍卖、分布式优化）
- 车队与调度：
  - 仓储 AMR 任务管理（RMF、Fleet Adapter）、路径冲突消解（CBS/优先级/时间窗）

## 9. 工程化与系统落地

- 软件工程：
  - 组件化：驱动层（drivers）—算法层（perception/locomotion）—决策层（planner/mission）—应用层
  - 构建与部署：colcon、CMake、Docker（含 GPU/实时内核）、CI/CD（GitHub Actions/GitLab CI）
  - 日志与回放：rosbag2、MCAP；数据版本管理（DVC）
  - 配置与参数：YAML 参数化、动态参数、诊断与健康监控
- 实时性与安全：
  - 优先级/CPU 绑核、内存锁定、零拷贝通信、调度策略（SCHED_FIFO）
  - 急停链路、冗余传感、看门狗、故障检测与降级（Fallback/Recovery 行为）
- 校准与标定：
  - 外参/内参（相机-IMU、相机-LiDAR、基座-传感器）、轮径/基距、力矩传感器零偏
- 测试与评估：
  - 仿真-半实物-实车分级；指标：成功率、跟踪误差、能耗、MTBF、鲁棒性

## 10. 常用开源项目与工具（精选）

- ROS 生态：ROS2、Nav2、MoveIt2、ros2_control、rclcpp/rclpy
- SLAM/定位：ORB-SLAM3、VINS-Fusion、LIO-SAM、FAST-LIO、Cartographer、GTSAM
- 规划/控制：OMPL、Tesseract、TrajOpt、CasADi、Acados、Drake
- 感知：OpenCV、PCL、Open3D、NVBlox、Detectron2、YOLOv8/YOLOv10
- 仿真：Gazebo/Ignition、Isaac Sim、Webots、CoppeliaSim、DrakeSim
- 可视化/调试：RViz2、Foxglove Studio、PlotJuggler、rqt 工具集

## 11. 快速上手建议（AMR/轮式）

1) 硬件：差速底盘 + LiDAR + IMU + 深度相机 + Jetson Orin
2) 系统：Ubuntu 22.04 + ROS2 Humble/Iron + CycloneDDS
3) 定位：FAST-LIO/LIO-SAM（室内 LiDAR 主）、外部回环（Scan Context）
4) 地图：NVBlox/OctoMap（3D），Nav2 代价地图（2D）
5) 规划：全局 Hybrid A*，局部 TEB/MPPI；BT 行为树组织任务
6) 控制：外环速度/曲率 MPC，内环 PID/FoC；急停与安全区域
7) 工程：Docker 容器化、rosbag2 记录、PlotJuggler 分析

## 12. 学习路线（12 周建议）

- 第 1-2 周：ROS2 基础（话题/服务/动作/参数/TF/Launch），RViz2 与 Nav2 demo
- 第 3-4 周：SLAM/定位（VIO/LIO 基本原理 + 运行 LIO-SAM），标定流程
- 第 5-6 周：路径规划（A*/Hybrid A*、DWA/TEB），代价地图与恢复行为
- 第 7-8 周：MoveIt2 与机械臂轨迹规划，基础控制（PID/MPC）
- 第 9-10 周：仿真（Gazebo/Isaac Sim）、数据集采集与回放、性能评估
- 第 11-12 周：工程化（Docker、CI/CD、日志）、安全与冗余设计，项目实战

## 13. 术语速查

- FK/IK：正/逆运动学；SE(3)/SO(3)：位姿/姿态李群
- MPC：模型预测控制；VIO/LIO：视觉/激光-惯导里程计
- TSDF/ESDF：截断有符号距离场/欧氏距离场
- BT：行为树；RMF：ROS 多机器人协调框架

## 14. 参考资料（精选）

- 课程/书籍：
  - Probabilistic Robotics（Thrun）
  - Modern Robotics（Kevin Lynch）
  - State Estimation for Robotics（Barfoot）
  - Underactuated Robotics（Tedrake，MIT OpenCourseWare）
- 文档与站点：
  - ROS2 官方文档（docs.ros.org）
  - Nav2、MoveIt2 文档
  - GTSAM、Ceres、OMPL 文档
  - NVIDIA Isaac ROS/NVBlox 文档
  - Foxglove/PlotJuggler 指南
- 数据集：
  - KITTI、EuRoC、TUM VI、Apollo、nuScenes、M2DGR

—— 完 ——


