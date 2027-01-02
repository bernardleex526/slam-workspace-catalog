# 机器人算法导航：从感知到行动

最近维护：**2027-01-02**；初始条目核验于 2026-11-18，新增条目的核验日期见更新记录。这是以官方链接为主的选型入口，不下载、不复制第三方仓库，也不会自动安装模型或依赖。

来源与版本依据见 [核验快照](SOURCES.md)。

## 如何使用这份目录

- **常用 / 热门不是性能排名**：结合官方工程生态、代表性研究路线、公开实现和社区关注度选取。既保留成熟基线，也收录近期具身模型；不宣称覆盖全部“最火”项目。
- 每行的项目名称跳转到官方仓库、项目页或数据入口，上游文档提供论文、安装、模型或示例资料。先看任务与输入，再看接入限制，最后按上游指定版本运行。
- **代码公开 ≠ 权重、数据可自由商用**。许可是本次核验快照；商业使用、分发和训练数据须逐项检查上游 LICENSE、模型卡和数据条款。
- 本仓库只核验来源、目录和文档，**没有编译、训练、运行或评测下列上游项目**。论文中的成功率、速度和真机结果都是作者报告，不是本目录的验证。
- 本页是 **link-only** 导航，不要求 `.repos` manifest；既有 [ROS 1](../ros1/) / [ROS 2](../ros2/) / [standalone](../standalone/) 工作区保持不变。已存在的项目这里只做跨领域导览，不重复复制源码。

## 快速选型

| 你要做什么 | 建议先看的入口 | 不能省略的工作 |
|---|---|---|
| 机器狗离线 LiDAR/IMU 建图 | FAST-LIO2、FAST-LIVO2、GLIM；轻量 LIO 可对比 Super-LIO | 时间同步、标定、数据格式及漂移评估 |
| 无 LiDAR 的四足定位研究 | AirLeg | 双目与 IMU 同步、关节及足端信号、机型运动学适配 |
| Gazebo 中模拟 Livox 数据接口 | livox_gz_sim | 区分 MID-360 和 MID-360L；仿真接通不能代替真机时间戳和遮挡验证 |
| ROS 2 地图定位与避障 | SLAM Toolbox / RTAB-Map + Nav2 + robot_localization | TF、地图坐标、底盘接口与安全停车 |
| 根据自然语言找房间/目标 | NaVILA、StreamVLN、InternNav | 语义决策与局部避障分层，平台适配 |
| 机械臂视觉语言操作 | OpenVLA、openpi、GR00T | 动作空间、相机、控制频率、数据微调 |
| 学习预测环境与规划 | DreamerV3、V-JEPA 2-AC、Cosmos | 区分潜在动力学与视频生成，验证预测误差 |
| 四足/人形行走与动作模仿 | Unitree RL Gym、OCS2、ASAP | 先仿真，核查关节限位、力矩与故障保护 |

## 分类目录

- [建图与 SLAM](#建图与-slam)
- [定位与状态估计](#定位与状态估计)
- [导航与运动规划](#导航与运动规划)
- [VLN：视觉语言导航](#vln视觉语言导航)
- [VLA：视觉语言动作](#vla视觉语言动作)
- [世界模型](#世界模型)
- [运动控制与运动学习](#运动控制与运动学习)
- [配套仿真与训练平台](#配套仿真与训练平台)

## 建图与 SLAM

建图生成环境表示，SLAM 同时估计位姿与地图；LIO/VIO 里程计不一定含全局回环。

| 项目 / 官方入口 | 适用任务与为什么看它 | 许可快照 | 使用前提与限制 |
|---|---|---|---|
| [SurfInst-GS](https://github.com/zhenzhongcao/SurfInst-GS) | RGB-D 高斯稠密 SLAM，以表面约束和紧凑实例特征建图，另做离线语义净化与场景编辑。 | [主体 MIT](https://github.com/zhenzhongcao/SurfInst-GS/blob/6a2b43cac44e7ed3da77f096227426fdc84d1eb9/LICENSE)；CUDA 子模块、模型和数据另核 | [固定版本](https://github.com/zhenzhongcao/SurfInst-GS/tree/6a2b43cac44e7ed3da77f096227426fdc84d1eb9)使用两个 Conda 环境、Replica RGB-D；作者 RTX 5090 D 上 room0 双进程显存峰值 15.97 GB，非 12 GB 卡实测。在线建图和离线语义结果分开，不是 LiDAR 或 ROS 2 导航替代。 |
| [VineSLAM v3](https://github.com/INESCTEC/vineslam) | 农业重复行场景的粒子滤波、6DoF 扫描到地图校正和可选位姿图；支持建图后长期定位及 2D 栅格输出。 | [GPL-3.0-or-later](https://github.com/INESCTEC/vineslam/blob/master/LICENSE)；商业许可另询上游 | 主支持 Humble，需 3D LiDAR 与轮里程计，IMU/GNSS 可选；GTSAM 用于回环。v2 地图不能直接获得 v3 完整配准，宜重新建图。优先选 [06_14B_Jackal benchmark](https://github.com/INESCTEC/vineslam/blob/9d6667d925af1188050d65affcaee0b5903915dc/benchmarks/README.md)（较 release 快照更新的版本）；GNSS 禁用，RTK 天线位置仅用于评分。[覆盖率](https://github.com/INESCTEC/vineslam/blob/9d6667d925af1188050d65affcaee0b5903915dc/benchmarks/evaluate.py#L158-L189)仅看首末时间戳，另报限间隔覆盖率和最长位姿输出间隔。不假定 MID-360L 或温室重复行实测效果。 |
| [Preseasoned-SLAM](https://github.com/tentothepowerof3/preseasoned_slam) | RGB-D 单会话语义 SLAM 与跨会话实例关联，输出物体身份、位姿及新增/移除/移动变化；适合长期语义地图。 | [主体 MIT](https://github.com/tentothepowerof3/preseasoned_slam/blob/main/LICENSE)；YOLOE/Ultralytics AGPL-3.0、DINOv3 等另核 | Ubuntu 22.04/Python 3.11/CUDA，作者报告 SLAM 使用 12–18 GB 显存；跨会话匹配约 5 GB。配套 [Seasoned Place](https://huggingface.co/datasets/Y-Jang/seasoned-place) 数据 CC BY-NC-SA 4.0、854 GB，不同于商用许可；先选一对会话，不是自主导航控制器。 |
| [FAST-LIO2](https://github.com/hku-mars/FAST_LIO) | LiDAR + IMU；迭代滤波式 LIO，适合作为实时里程计/建图基线。 | GPL-2.0 | 已有工作区；不能把里程计误当作带全局回环的完整 SLAM，检查雷达点时间和 IMU。 |
| [SANA-map](https://github.com/Travimadox/SANA-map) | 文本提示指定作物类别，把 RGB-D 与外部位姿融合成米制多通道俯视语义图；适合温室作物行与障碍层研究。 | [代码 MIT](https://github.com/Travimadox/SANA-map/blob/main/LICENSE)；依赖另核 | 示例需 CUDA 和 ZED SDK，可用 ZED 2i 或录制的 SVO。公开实现不含论文导航策略或评估代码；位姿漂移会扭曲地图。[当前代码](https://github.com/Travimadox/SANA-map/blob/main/sana_map/run.py#L819-L878)按邻帧平移小于 1 cm 复用掩膜，不检查偏航或掩膜年龄；慢移和原地转向先做新鲜掩膜对照。不替代 SLAM 或局部避障。 |
| [MapClosures](https://github.com/PRBonn/MapClosures) | 对齐地面后的 LiDAR 点云密度图回环；提供 C++ API 与 Python 会话内/跨会话工具，适合作为 Scan Context 一类方法的离线对照。 | [MIT](https://github.com/PRBonn/MapClosures/blob/main/LICENSE) | 接入时需明确局部子图、里程计和位姿图约束接口；重复走廊需测误回环，不是完整 LIO。 |
| [TRaIL-Odom](https://github.com/ChiyunNoh/TRaIL-Odom) | 毫米波雷达 + IMU + LiDAR 的连续时间里程计；LiDAR 几何约束弱时，按方向调整雷达 Doppler 约束。附隧道、开阔地等实测数据入口。 | [主体 MIT](https://github.com/ChiyunNoh/TRaIL-Odom/blob/main/LICENSE)；数据和依赖另核 | 上游测试 ROS 2 Humble / Zenoh。完整方法需要带 Doppler 的毫米波雷达；仅有 LiDAR + IMU 可考虑复用配套数据做对照，不是即插即用的单 LiDAR 方案。 |
| [Super-LIO](https://github.com/Liansheng-Wang/Super-LIO) | LiDAR + IMU；OctVox 紧凑地图与邻域搜索，适合和 FAST-LIO2 对比离线回放的漂移、CPU 与内存；官方另提供先验地图重定位入口。 | [GPL-3.0](https://github.com/Liansheng-Wang/Super-LIO/blob/ros2/LICENSE) | ROS 2 分支列出 Humble/Jazzy/Lyrical，依赖 `livox_ros_driver2` 消息接口并提供 MID-360 示例；未验证 MID-360L、S100 或构建运行，不是全局回环基线。 |
| [FAST-LIVO2](https://github.com/hku-mars/FAST-LIVO2) | LiDAR + IMU + 相机，直接法多传感器融合；研究纹理与几何互补。 | GPL-2.0 | 已有工作区；需要更严格的相机/雷达/IMU 标定和同步。 |
| [ORB-SLAM3](https://github.com/UZ-SLAMLab/ORB_SLAM3) | 单目/双目/RGB-D 与视觉惯性多地图 SLAM；经典视觉基线。 | GPL-3.0 | 查看官方数据集示例；视觉退化、初始化及外部 ROS wrapper 需单独核验。 |
| [GLIM](https://github.com/koide3/glim) | 点云因子图定位建图，可选 GPU 加速；适合高质量 3D 地图工作流。 | MIT | 已有 ROS 2 工作区；GTSAM/gtsam_points、CUDA 与扩展模块需按版本匹配。 |
| [RTAB-Map](https://github.com/introlab/rtabmap) | RGB-D/双目/LiDAR 图优化 SLAM，多会话与定位工作流。 | BSD（见 LICENSE） | ROS 接口在 rtabmap_ros；不要把核心库安装等同于完整机器人集成。 |
| [SLAM Toolbox](https://github.com/SteveMacenski/slam_toolbox) | 2D LiDAR 位姿图 SLAM、继续建图及定位；ROS 2 地面导航入口。 | LGPL-2.1 | 已有工作区；不是 3D SLAM，长期建图模式的资源和实验性限制看上游。 |
| [SE(3)-LIVOM](https://github.com/url-kaist/se3-livom-comfort) | 双 LiDAR、相机与 IMU 融合，结合自适应降采样与在线位姿图后端；适合比较腿式机器人离线包回放结果。 | [GPL-2.0](https://github.com/url-kaist/se3-livom-comfort/blob/master/LICENSE) | 上游提供 GrandTour 与 ROS 1 Noetic Docker 流程；不是 ROS 2 Humble 工作区，需注意峰值内存。 |
| [lidar_slam v0.12.0](https://github.com/rsasaki0109/lidar_slam/releases/tag/v0.12.0) | 以 RKO-LIO 和离线图优化将 rosbag2 转为 Autoware 兼容点云地图。 | [项目代码 BSD-2-Clause](https://raw.githubusercontent.com/rsasaki0109/lidar_slam/v0.12.0/LICENSE)；依赖另计 | 上游支持 ROS 2 Humble/Jazzy；[无需 ROS 2 的离线核心](https://pypi.org/project/lidarslam/0.12.0/)是预览，官方 wheel 为 Linux。 |
| [AirLeg](https://github.com/sair-lab/AirLeg) | 融合双目、IMU 与腿部本体感知实现四足定位和视觉建图；支持已录制 ROS 2 bag。 | [主体 GPL-3.0](https://github.com/sair-lab/AirLeg/blob/main/LICENSE.md)；随附 Fast-FoundationStereo 仅限非商业研究 | 上游测试 Ubuntu 22.04 / ROS 2 Humble 与 NVIDIA CUDA/TensorRT；新机型须核对相机同步、关节/足端信号及运动学。[适配说明](https://github.com/sair-lab/AirLeg/blob/main/docs/ADD_ROBOT.md)。不是 LiDAR 建图或覆盖巡检。 |

## 定位与状态估计

区分连续状态融合、已有地图上的定位、视觉全局重定位。

| 项目 / 官方入口 | 适用任务与为什么看它 | 许可快照 | 使用前提与限制 |
|---|---|---|---|
| [KISS-IMU（在线版）](https://github.com/sparolab/KISS-IMU) | 由当前序列的 LiDAR 里程计生成伪标签，按运动模式均衡训练 IMU 去噪器，再接入滑窗 LiDAR-IMU 位姿图；适合比较原始与学习修正 IMU 的里程计。 | [代码 BSD-3-Clause](https://github.com/sparolab/KISS-IMU/blob/7807066b995634da6c7f806dfab4ff8e75b92a31/LICENSE)；数据与权重另核 | 上游 [main](https://github.com/sparolab/KISS-IMU/blob/7807066b995634da6c7f806dfab4ff8e75b92a31/README.md) 与 ICRA 2026 论文分支不同，先用 DiTer 的 Ouster+IMU 文件回放；需适配点云、IMU 单位、外参及时间偏移。30 秒是取样窗口，不是训练耗时；未验证 MID-360L 或真机实时性能。 |
| [robot_localization](https://github.com/cra-ros-pkg/robot_localization) | EKF/UKF 融合轮速、IMU、GNSS/里程计；估计机器人状态。 | BSD（见 LICENSE） | 已有 ROS 2 工作区；不生成地图，必须配置协方差、坐标系和时间戳。 |
| [AMCL（Nav2）](https://github.com/ros-navigation/navigation2/tree/main/nav2_amcl) | 粒子滤波的 2D 激光地图定位；适合已有栅格地图。 | 按包 LICENSE/package.xml | Nav2 的组成模块，不是另一个独立导航栈；检查初始位姿和激光模型。 |
| [Hierarchical Localization / hloc](https://github.com/cvg/Hierarchical-Localization) | 图像检索、局部特征匹配及几何定位；用于视觉重定位研究。 | Apache-2.0 | 需参考图像/重建地图；特征模型及权重条款独立，不是开箱即用的在线里程计。 |
| [Pelorus](https://codeberg.org/stelzo/pelorus) | 固定容量局部地图的 LIO，适合评估嵌入式资源开销；不含全局回环。 | [MIT](https://codeberg.org/stelzo/pelorus/raw/branch/main/LICENSE-MIT) 或 [Apache-2.0](https://codeberg.org/stelzo/pelorus/raw/branch/main/LICENSE-APACHE) | 上游提供 [ROS 2 入口](https://pelorus.steado.tech/docs/ros/)，声明支持 Humble/Jazzy/Lyrical；也有独立 MCAP 回放，未实测。 |
| [I See You](https://github.com/tu-darmstadt-ros-pkg/i-see-you-registration) | 多机器人任务前静止 LiDAR 配准，利用彼此观测排除不可信位姿；不是持续多机 SLAM。 | [代码 MIT](https://raw.githubusercontent.com/tu-darmstadt-ros-pkg/i-see-you-registration/main/LICENSE)；数据另核 | 上游在 Ubuntu 24.04 / ROS 2 Jazzy 测试；需重力对齐扫描与不同机器人坐标帧。未复现。 |
| [lidar_localization_ros2](https://github.com/rsasaki0109/lidar_localization_ros2) | 在已有点云地图上做 ROS 2 三维 LiDAR 定位，可向 Nav2 提供位姿；不生成地图。 | [BSD-2-Clause](https://raw.githubusercontent.com/rsasaki0109/lidar_localization_ros2/f500a59787ac5f154ff4e6a859a63ac5221396f4/LICENSE) | [v1.11.0 后的回放修复](https://github.com/rsasaki0109/lidar_localization_ros2/commit/f500a59787ac5f154ff4e6a859a63ac5221396f4)等待预期里程计的 TF，在模式缺失时不计分；仍须核对发布者、坐标帧与时间戳。 |
| [SG-ODOM](https://github.com/ori-drs/SG-ODOM) | 足式机器人本体感知里程计；以稳定足端接触触发运动学修正，支持不变 EKF 和固定滞后平滑。 | [项目代码 BSD-3-Clause](https://raw.githubusercontent.com/ori-drs/SG-ODOM/b628c670287e8532777fb79db703045e723ef44f/LICENSE)；第三方消息另计 | 上游测试 Ubuntu 24.04 / ROS 2 Jazzy；其构建使用 GTSAM 开发版，另需对应机器人消息和模型。本目录未运行。 |

## 导航与运动规划

导航决策与局部避障仍需底盘执行；机械臂运动规划不等同于移动底盘导航。

| 项目 / 官方入口 | 适用任务与为什么看它 | 许可快照 | 使用前提与限制 |
|---|---|---|---|
| [tenkai](https://github.com/HiroIshida/tenkai/tree/c40bbf438a8b8ce4b1eeadbdde5c3be8e92b88a4) | 将 URDF 编译为机器人专用 GPU 内核，以大量并发 RRT-Connect/ERT-Connect 求解机械臂运动路径，可用于采样规划、示范生成或批量碰撞检查。 | [自身代码 MIT](https://github.com/HiroIshida/tenkai/blob/c40bbf438a8b8ce4b1eeadbdde5c3be8e92b88a4/LICENSE)，模型与第三方依赖另核 | Alpha；Linux/Python 3.12+，CUDA Toolkit 或 wave32 ROCm。[论文](https://arxiv.org/html/2612.49310v1)评估的是 v0.2.0 大批可行查询的吞吐，排除编译，不是单次延迟、实时底盘或实机避障验收。 |
| [ApexNav（ROS 2 Jazzy）](https://github.com/Robotics-STAR-Lab/ApexNav/tree/ros2-jazzy-latest) | 零样本按物体类别寻目标，语义融合与自适应探索边界；逐观察调用 PlanStep，检查 episode、步数和时间戳，重复相同请求返回缓存动作。 | [GPL-3.0](https://raw.githubusercontent.com/Robotics-STAR-Lab/ApexNav/ros2-jazzy-latest/LICENSE)；模型和数据另核 | 官方 12-21 新分支，[Lite](https://github.com/Robotics-STAR-Lab/ApexNav/tree/ros2-jazzy-lite) 使用 YOLOE、MobileCLIP/CLIP。Ubuntu 24.04 x86-64、Docker、NVIDIA GPU；28 个公开示例回合不等于完整 HM3Dv2，真值掩膜诊断与实际模型推理分开；非 Nav2 插件或多步语言指令；Habitat PlanStep 输出离散动作，独立[轨迹控制器](https://github.com/Robotics-STAR-Lab/ApexNav/blob/ca557e100cd85b6602a0a1c48eb0c35c390ae825/src/planner/trajectory_manager/src/traj_server.cpp#L337-L348)仅发前进/转向，linear.y 固定为 0，不作为 Nav2 横移基线。 |
| [Reeds–Shepp Marching](https://github.com/IbrahimSquared/reeds-shepp-marching) | 在二维占据栅格上为可前进、倒车且受最小转弯半径约束的底盘生成路径；C++20，规划方向不量化。 | [主体 Apache-2.0](https://github.com/IbrahimSquared/reeds-shepp-marching/blob/main/LICENSE)；第三方依赖另核 | 非 Nav2 即插即用插件；仅检查中心轨迹与栅格相交，不自动膨胀地图，也不验证车体轮廓。适合和 Smac Hybrid 做离线对照，不支持横移。 |
| [Nav2（Smac / MPPI / RPP）](https://github.com/ros-navigation/navigation2) | ROS 2 导航系统，整合全局规划、控制器、行为树和恢复；工程选型入口。 | 多许可，按包核验 | Smac、MPPI、Regulated Pure Pursuit 是不同插件路线；需要地图/定位、costmap、TF 和底盘接口。 |
| [MoveIt 2](https://github.com/moveit/moveit2) | 机械臂运动规划、运动学与碰撞检测框架；连接规划器和控制器。 | BSD-3-Clause（依赖另计） | 选择对应 ROS 发行版分支；需要 URDF/SRDF、关节约束和控制器。 |
| [cuRobo](https://github.com/NVlabs/curobo) | CUDA 加速的机器人运动生成，适合并行 IK、碰撞感知轨迹规划。 | Apache-2.0（当前主分支） | 需要兼容 NVIDIA GPU/CUDA 与机器人碰撞模型；不是完整导航/底层伺服栈。 |
| [RPV ObjectNav 桥接](https://github.com/Matthew-K-Chua/rpv-ros2-bridge) / [策略](https://github.com/Matthew-K-Chua/rpv-sim2real-policy) | 以房间语义给探索边界打分，生成 Nav2 目标；是按物体类别搜索，不是跟随多步语言指令或直接控制电机。 | 两个仓库源码 MIT；模型权重与外部依赖另核 | 作者采用 ROS 2 Humble / Nav2 / SLAM Toolbox 和外部 GPU；Spot 有试验，TurtleBot 4 为迁移演示，未在本目录复现。 |
| [ROAM](https://github.com/leggedrobotics/roam) | 用 VLM 分析地形，再以开放词汇分割生成风险与可通行图，供腿式导航使用。 | [公开代码 MIT](https://github.com/leggedrobotics/roam#license)；模型依赖另计 | 公开仓库覆盖语义感知及 ROS 接口，不是论文整套运动控制栈；上游实地测试使用云端 VLM。 |
| [DANIEL](https://github.com/itaim18/DANIEL) | 在树莓派 5 + Hailo-8L 上推理轻量单目相对深度，以地面接触几何转换障碍距离，并做建图与局部规划。 | [代码 MIT；发布权重、数据 CC BY-NC 4.0](https://raw.githubusercontent.com/itaim18/DANIEL/main/LICENSE) | 依赖相机和地面条件，上游提供 ONNX 视频回放及硬件在环例程；不等同于四足机身起伏或真实复杂场景的导航验证。 |
| [FOCI](https://github.com/leggedrobotics/foci) | 用高斯表示机器人及环境，以重叠积分作为碰撞代价，优化带朝向的轨迹。 | [源码 MIT](https://raw.githubusercontent.com/leggedrobotics/foci/main/LICENSE)；场景资产与 MA27 求解器许可另核 | 上游示例需要现成的高斯场景和 MA27 授权。碰撞是软代价，不保证无碰撞；不是 Nav2 栅格地图的直接替代品。 |
| [DWARL](https://github.com/nobleo/dwarl) | 差速底盘的实验性 Nav2 局部控制器：MuJoCo 训练，可在 Gazebo 测试并导出 ONNX。 | [代码 Apache-2.0](https://raw.githubusercontent.com/nobleo/dwarl/main/LICENSE)；不附训练好的导航策略 | [上游环境](https://nobleo.github.io/dwarl/ros/)为 Linux x86-64、ROS 2 Jazzy、Gazebo Harmonic。只替换局部控制器，不负责全局规划、定位或四足步态。 |
| [MRPT Navigation 2.9.0](https://github.com/mrpt-ros-pkg/mrpt_navigation/releases/tag/2.9.0) | 独立 ROS 2 导航组件，提供 TPS-A* 与路径跟踪；支持多航点连续行驶与可选遇障等待。 | [规划器包标 BSD](https://raw.githubusercontent.com/mrpt-ros-pkg/mrpt_navigation/2.9.0/mrpt_tps_astar_planner/package.xml)；其余包及依赖逐项核对 | 本轮补录既有版本。障碍数据过期停驶依赖点云管线与跟踪器配置；不是 Nav2 插件，也不替代硬件保护。 |

## VLN：视觉语言导航

VLN 解决“根据语言去哪里、下一步怎么走”；应与可靠定位、避障和执行控制组合。

| 项目 / 官方入口 | 适用任务与为什么看它 | 许可快照 | 使用前提与限制 |
|---|---|---|---|
| [LingBot-Navi](https://github.com/Robbyant/lingbot-navi/tree/303673236642d44c9786ad8b924b6d9b9fe56c69) | 用场景空间记忆定位对象、选择目标与路线并单独执行，研究目标搬移后的重查；旧路线到达不等于目标仍有效。 | [代码 Apache-2.0](https://github.com/Robbyant/lingbot-navi/blob/303673236642d44c9786ad8b924b6d9b9fe56c69/LICENSE)、[两类权重 Apache-2.0](https://huggingface.co/robbyant/lingbot-navi)；[测试数据 CC BY-NC-SA 4.0](https://huggingface.co/datasets/robbyant/LingBot-Navi-Test)，物体资产另核 | [论文](https://arxiv.org/html/2611.35914v1)区分参考 pathfinder 与学习型局部执行；[示例](https://github.com/Robbyant/lingbot-navi/blob/303673236642d44c9786ad8b924b6d9b9fe56c69/README.md#5-local-route-execution)为运动学更新、无碰撞物理。测试包约 188 GB，demo.ply 5.81 GB；非 Nav2 或轮足真机验证。 |
| [NaVILA](https://github.com/AnjieCheng/NaVILA) | 腿式机器人视觉语言动作导航；机器狗语言指令执行的代表研究。 | 代码 Apache-2.0；底座/权重另核 | 官方实现和模型入口；按上游部署流程适配，不能假定任意机器狗直接可用。 |
| [StreamVLN](https://github.com/InternRobotics/StreamVLN) | 连续视频与长时记忆的在线 VLN；提供 Go2 部署资料。 | CC-BY-NC-SA-4.0，非商业 | 源码可用但有非商用限制；Habitat、LLaVA-Video 与数据条款另计。 |
| [InternNav](https://github.com/InternRobotics/InternNav) | 包含 InternVLA-N1、NavDP 等的导航平台，适合比较与闭环评估。 | 代码 MIT；InternData-N1 非商业 | 不是单一算法；部分模块标 coming soon，不能把整个平台视为全部已发布。 |
| [Canvas-VLN](https://github.com/Haidarshow/Canvas-VLN) | 将未来像素轨迹的短段执行结果回写到历史视觉记忆，研究长程语言导航中的执行反馈。 | [项目代码 MIT](https://github.com/Haidarshow/Canvas-VLN/blob/main/LICENSE)；模型、权重与 Habitat/Matterport3D 数据另核 | 已公开评估源码和固定依赖配置；权重下载与许可、完整 ROS 部署未核实。作者真机为双 D455、差速底盘及 RTX 5090，不是轮足横移验证。 |

## VLA：视觉语言动作

VLA 将视觉、语言映射到动作策略，多用于操作；动作语义、频率和安全边界须与机器人一致。

| 项目 / 官方入口 | 适用任务与为什么看它 | 许可快照 | 使用前提与限制 |
|---|---|---|---|
| [PLATO](https://github.com/yuyinyang3y/PLATO) | 用 128 个多视角状态 token 为 VLA 提供当前几何语义上下文或未来状态监督；后者仅训练使用。 | [代码 Apache-2.0](https://github.com/yuyinyang3y/PLATO/blob/main/LICENSE)；[权重入口](https://huggingface.co/yuyinyang3y/PLATO)及各模型条款另核 | Python 3.10/3.11、CUDA、VGGT-Omega；优先用单张图像检查 tokenizer，再比较动作维度与归一化。公开版 π₀.₅ 采用连续上下文及离散未来监督，未覆盖论文离散上下文插花实验；未发布真机策略和原训练数据。 |
| [OpenVLA](https://github.com/openvla/openvla) | 7B 视觉语言动作模型；操作任务微调与跨平台动作适配的代表基线。 | 代码 MIT；模型/底座另核 | 官方微调和评估流程；仍需目标机器人数据及动作规范。 |
| [openpi（π₀ / π₀-FAST / π₀.₅）](https://github.com/Physical-Intelligence/openpi) | 官方通用操作策略库，涵盖 flow-matching 与自回归动作路线。 | 代码 Apache-2.0；Gemma/权重另核 | 提供 checkpoint 和微调示例；π₀.₅ 当前为 flow-matching head，不保证跨硬件零样本成功。 |
| [Isaac GR00T N1.7](https://github.com/NVIDIA/Isaac-GR00T) | 当前官方通用机器人 VLA 入口，含人形/操作任务适配和微调流程。 | 代码 Apache-2.0；权重 NVIDIA Open Model License | N1.7 为本次主分支版本；Cosmos-Reason2-2B 等底座有访问与许可要求。 |
| [FORTH](https://github.com/Jordanlllll/FORTH) | 用于触觉抓握执行的前向代理、零阶更新和 SlipGuard 控制核心，不是完整视觉语言动作策略。 | [公开代码 MIT](https://raw.githubusercontent.com/Jordanlllll/FORTH/main/LICENSE)；权重另核 | NumPy 核心可独立查阅；公开仓库未包含完整 VLA、训练权重或论文仿真实验环境。 |
| [DelayOPSD](https://github.com/present091/DelayOPSD) | 为异步执行的流式 VLA 训练延时适配策略：学生用较早观测，同步教师用执行时观测，在策略自己的 rollout 上蒸馏。 | [代码 Apache-2.0](https://raw.githubusercontent.com/present091/DelayOPSD/main/LICENSE)；基础模型与示范数据另核 | 有 π₀.₅、SmolVLA、Kinetix 和 YAM 代码路径；作者的蒸馏权重尚未发布，不能直接复用论文权重。 |
| [Neso](https://github.com/molinx-ai/Neso) | 闭环视觉语言操作，直接输出末端控制指令。有 4B/27B 两档，适合比较推理成本与任务表现。 | [4B](https://huggingface.co/molinx-ai/Neso-4B) / [27B](https://huggingface.co/molinx-ai/Neso-27B) 权重均标 Apache-2.0；仓库代码许可未核实 | 有官方推理及评估代码；[论文](https://arxiv.org/abs/2612.02557)的 27B 真机实验是 OpenArm，不代表 B601 或 4B 兼容。 |

### VLA 配套训练与部署生态

| 项目 / 官方入口 | 适用任务与为什么看它 | 许可快照 | 使用前提与限制 |
|---|---|---|---|
| [WoI-RUA](https://github.com/NVlabs/USDCraft/tree/c53aa8e3659e173bbace94bd12f21953c8867fb2) | 精简稀疏 MoE 的专家权重，配合可编程机器人代理评估；用于比较显存、任务完成率与端到端推理开销，不是低层 VLA 控制器。 | [自身代码 Apache-2.0](https://github.com/NVlabs/USDCraft/blob/c53aa8e3659e173bbace94bd12f21953c8867fb2/LICENSE)，DeepSeek 权重等第三方按[通知](https://github.com/NVlabs/USDCraft/blob/c53aa8e3659e173bbace94bd12f21953c8867fb2/THIRD_PARTY_NOTICES.md)核对 | [上游配置](https://github.com/NVlabs/USDCraft/blob/c53aa8e3659e173bbace94bd12f21953c8867fb2/README.md)需约 252 GB 模型下载，5090 服务峰值 29.8 GiB VRAM、46.6 GiB RSS；另需 RoboTwin/SAM3、隔离生成代码。不可据此推断单张 12 GB GPU 可跑完整栈或真机实时性。 |
| [WoRV-0](https://github.com/worv-ai/WoRV-0) | 9B VLM 通过对话保留历史，输出文本关键位姿及反馈期限，独立执行器将其转换为关节目标；没有独立动作头。 | [代码 Apache-2.0](https://github.com/worv-ai/WoRV-0/blob/469e6be1f089e98f646222cebb95abcc3bc0ad90/LICENSE)；[9B 权重](https://huggingface.co/worv-ai/WoRV-0-9B)为 CC BY-NC 4.0，非商业 | 12-30 发布推理与 RoboMME 评估代码。BF16 权重约 18 GB，另需 KV 缓存；作者 80 GB H100/H200 仿真评估，20 Hz 执行器不是 VLM 推理频率。非完整底层控制器或 B601 真机适配。 |
| [ORA（Open Robot-Use Agents）](https://github.com/fast-rua/ORA) | 可编程机器人使用代理，通用语言模型写短程序或调用感知、规划工具，记录可回放轨迹；不需要训练 VLA。 | [Apache-2.0](https://github.com/fast-rua/ORA/blob/main/LICENSE)；第三方通知、模型与数据另核 | 作者建议单卡 32 GB 以上，模型 API 另计费；先用合成机器人或仿真。RoboDojo 决策预算成功率 39.9% 与遵守模拟步数上限的 10.6% 不同；不是独立安全控制器。 |
| [OmniRUA](https://github.com/boss-server-ops/OmniRUA) | 全双工语音与持续视觉监控的机器人使用代理，早退、异步 KV 补全及中断回滚；用于语言交互和重规划，不是低层 VLA 伺服。 | [Apache-2.0 代码](https://github.com/boss-server-ops/OmniRUA/blob/main/LICENSE)；[9B 权重](https://huggingface.co/heart666888/OmniRUA-9B)标 Apache-2.0，其他条款另核 | 9B BF16 作者约 21.7 GB 显存、RTX 5090；发布代码与模型需按接口适配。发出停止命令的时延不等于机械停止时间，先离线事件回放，独立保留物理急停。 |
| [LeRobot v0.7.0](https://github.com/huggingface/lerobot/releases/tag/v0.7.0) | Hugging Face 的机器人学习工具库，不是单一算法；整合数据、策略训练、交互式 rollout 与远程推理 | [代码 Apache-2.0](https://github.com/huggingface/lerobot/blob/v0.7.0/LICENSE)；具体模型/数据另核 | [官方发布说明](https://huggingface.co/blog/lerobot/lerobot-release-v070) 发布于 2026-11-05，本轮为补录；包含数据流式训练和 world-action-model 接口，不代表所有模型或硬件已在本仓库运行 |

## 世界模型

这里分清潜在动力学、动作条件预测与生成式视频模型；“世界模型”不自动意味着物理精确或可安全控制。

| 项目 / 官方入口 | 适用任务与为什么看它 | 许可快照 | 使用前提与限制 |
|---|---|---|---|
| [WAM-vs-VLA](https://github.com/iPPLab/WAM-vs-VLA) | 同示范数据、训练日程与动作专家结构下比较 W-WAM 和 Q-VLA；标准 W-WAM 只在训练时预测未来视频。 | [原创代码 MIT](https://github.com/iPPLab/WAM-vs-VLA/blob/main/LICENSE)；[模型卡](https://huggingface.co/ipplab/WAM-vs-VLA)及底座/数据另核 | JAX/Flax NNX，公开十个仿真策略入口，未发布实体机器人 checkpoint 或示范。先用 CPU 配置检查，再固定模拟器、初始状态和执行协议单回合；不代表全部 WAM 优于全部 VLA。 |
| [Motion World Models (MWMs)](https://github.com/LostXine/MWMs) | 将 RGB、像素运动和相对深度的未来监督融合进视频模型，以内部特征直接预测动作块。 | [主体 MIT](https://github.com/LostXine/MWMs/blob/main/LICENSE)，适配代码 Apache-2.0；[CALVIN 权重](https://huggingface.co/variante/MWMs-CALVIN) MIT，Wan 底座另计 | CUDA PyTorch；官方 CALVIN checkpoint 评估需 `--legacy_calvin_normalization`。作者 RTX 5090 缓存文本为 10.85 GiB 峰值，实时编码为 21.43 GiB，不保证 12GB 卡可跑完整闭环；发布实现为 CALVIN，非 B601 真机控制。 |
| [DreamerV3](https://github.com/danijar/dreamerv3) | 学习潜在动力学并在想象轨迹中优化策略；世界模型强化学习基线。 | MIT | 官方训练实现与配置；不是现成通用机器狗策略，训练与评估任务须自行定义。 |
| [V-JEPA 2 / 2-AC / 2.1](https://github.com/facebookresearch/vjepa2) | 视频预测表征；2-AC 是动作条件潜在模型，用于研究操作规划。 | 主体 MIT；部分文件 Apache-2.0 | 按模型卡选择；普通视频编码器、2-AC 与 2.1 的功能不同，不能混写成一个控制器。 |
| [NVIDIA Cosmos 3](https://github.com/NVIDIA/cosmos) | 面向物理 AI 的世界基础模型平台，提供预测、生成与推理工作流。 | 当前代码/模型 OpenMDW-1.1 | 这是当前主入口，不沿用旧 Predict2 许可；第三方安全过滤器/模型条款另核。 |
| [WAM-Policy](https://github.com/AIGeeksGroup/WAM-Policy) | 将机械臂世界动作模型迁移到四足机器人的行走与前足操作，蒸馏为少步策略。 | 代码和[发布权重](https://huggingface.co/AIGeeksGroup/WAM-Policy) Apache-2.0；QLM-Bench 代码和数据 CC BY-NC 4.0 | 高层动作交由全身控制器执行；作者的 85% 是仿真成绩，不是真机结果。 |

## 运动控制与运动学习

算法输出最终必须服从机器人关节、接触、力矩与实时控制约束。真机前先做仿真和限幅验证。

| 项目 / 官方入口 | 适用任务与为什么看它 | 许可快照 | 使用前提与限制 |
|---|---|---|---|
| [QMimic](https://github.com/thomasbi1/qmimic) | 扩大 HE-FastSAC 的并行环境、回放池和网络，并根据失败/跟踪误差重采样；用模型无关离策略强化学习训练人形参考动作跟踪。 | [代码 Apache-2.0](https://github.com/thomasbi1/qmimic/blob/3f7f03092df3e9f2b1d3e2eb74a2768044b54737/LICENSE)；[BONES-SEED 数据](https://huggingface.co/datasets/bones-studio/seed)学术非商业、不可再分发，资产另核 | [固定版本](https://github.com/thomasbi1/qmimic/tree/3f7f03092df3e9f2b1d3e2eb74a2768044b54737)需 Linux/JAX、CUDA 12、32 GB 显存、64 GB 内存；作者 10 分钟是 G1 仿真训练内自测首次无失败，独立评估 12.6 分钟 checkpoint 另计评估时间，不是实机或 12 GB GPU 训练证明。 |
| [Pain Policy](https://github.com/SafeAutonomousIntelligence/pain-policy) | 将关节退化与当下有害载荷分别映射为两类统一观测，以同一控制策略适应模拟的过热、疲劳等故障；提供控制器、策略和逐次记录。 | [自身代码和策略 BSD-3-Clause](https://github.com/SafeAutonomousIntelligence/pain-policy/blob/31ce387b07020046fa438eccb2ab3d50f27bd4c8/LICENSE)；[机器人模型另有许可](https://github.com/SafeAutonomousIntelligence/pain-policy/blob/31ce387b07020046fa438eccb2ab3d50f27bd4c8/LICENSES.md) | [固定版本](https://github.com/SafeAutonomousIntelligence/pain-policy/tree/31ce387b07020046fa438eccb2ab3d50f27bd4c8)Python 3.11，CPU 演示；作者模拟故障加速且幅值为指定范围。不是实机故障检测/安全控制器，不能替代独立电流、温度、碰撞或急停保护。 |
| [BENI Parkour](https://github.com/Xuerui-Wang-oss/BENI_PARKOUR) | 基于深度图和本体状态的高层 PPO 选择行驶、低姿态穿越和跳跃技能；公开训练/评估代码和模型入口。 | [主体代码 MIT](https://raw.githubusercontent.com/Xuerui-Wang-oss/BENI_PARKOUR/03e832f2ce68d75ccad7422d09a95e52b67d19c9/LICENSE)；模型及第三方条款另核 | [固定版本](https://github.com/Xuerui-Wang-oss/BENI_PARKOUR/tree/03e832f2ce68d75ccad7422d09a95e52b67d19c9)只验证作者的 BENI 仿真；54/80 的布局曾用于 checkpoint 选择，不是完全独立盲测。不是 M20、Go2-W 或 Nav2 控制器。 |
| [Unitree RL Gym](https://github.com/unitreerobotics/unitree_rl_gym) | Unitree 官方强化学习训练与部署入口，适合四足/人形平台适配。 | BSD-3-Clause | 按机器人型号配置，检查 SDK/仿真版本；不是所有机型共享一个可直接上机策略。 |
| [legged_gym + RSL-RL](https://github.com/leggedrobotics/legged_gym) | 并行仿真 + PPO 的腿式运动经典基线，适合理解 RL locomotion。 | legged_gym BSD-3-Clause；RSL-RL 另见上游 | 上游已迁向 Isaac Lab，旧仓库有限维护；[RSL-RL](https://github.com/leggedrobotics/rsl_rl) 版本需配套。 |
| [Cyclotron / Asimov 1](https://github.com/menloresearch/cyclotron) | Asimov 1 人形步态的 Isaac Lab 训练、评估与导出实现，使用 PPO 和对抗式动作先验（AMP），可参考仿真与真机接口对齐。 | [主体 BSD-3-Clause](https://github.com/menloresearch/cyclotron/blob/main/LICENSE)；资产和依赖另核 | 上游提供固定依赖环境；人形并联踝、电机与动作接口不等同于 12+4 轮足，不能直接复用策略或训练参数。 |
| [OCS2](https://github.com/leggedrobotics/ocs2) | 切换系统最优控制与 MPC；适合接触切换、腿式及移动操作控制研究。 | BSD-3-Clause | 需要动力学、约束和求解器调参；不是可直接代替电机驱动的通用控制器。 |
| [ASAP](https://github.com/LeCAR-Lab/ASAP) | 对齐仿真与真实物理的人形敏捷全身技能学习，RSS 2025 代表路线。 | MIT（资产/数据另核） | 动作数据、机器人参数及部署依赖须准备；作者真机演示不等于本仓库安全验证。 |
| [Motion Mamba 2.0](https://github.com/AIGeeksGroup/MotionMamba2.0) | 根据语言、历史动作及空间约束生成连续的人形参考运动；适合研究长时段运动生成。 | [代码 Apache-2.0](https://raw.githubusercontent.com/AIGeeksGroup/MotionMamba2.0/main/LICENSE)；权重和数据另核 | 上游说明使用 Linux、Python 3.11 与 NVIDIA CUDA；互动仿真另需 SONIC 和资产。不等同于可独立上机的低层控制器。 |

## 配套仿真与训练平台

以下是实验基础设施、教学实现及配套数据入口，不应计作独立已验证的 SLAM/VLA 算法，也不等同于世界模型。

| 项目 / 官方入口 | 适用任务与为什么看它 | 许可快照 | 使用前提与限制 |
|---|---|---|---|
| [FieldStraw6D](https://huggingface.co/datasets/WoojungSon/FieldStraw6D) | 果实 6D 姿态及坐标约定诊断数据：12,040 RGB 图像、16,037 成熟草莓标注，按植物分组拆分。 | 数据 CC BY 4.0；[采集及标注 pipeline](https://github.com/wjson2435/FieldStraw6D-pipeline/tree/2f3961b4baee4c9b425e19d53b6a4b856fb7e239)公开可读但未发现明确代码许可 | [v1.1 修正](https://huggingface.co/datasets/WoojungSon/FieldStraw6D/commit/dd22d0b6431d4e7406cdc67fcd162b78eed4a83c)局部 x 反射（det 从 −1 到 +1），框、中心与 stem +z 未变；行向量约定、checkerboard 世界系非重力对齐。仅姿态/标注诊断，非抓取或其他作物真值。 |
| [NYU-FrodoBots-27K](https://ai4ce.github.io/NYU-FrodoBots-27K/) | 道路机器人真实日志的危险事件预警、人工核验与跨日期同地点对照，提供公开项目预览及事件浏览入口。 | 项目页明确数据仅非商业用途；模型与原始资产另核 | [预印本](https://arxiv.org/html/2612.50803v1)约 27,534 h、160,123 次记录；区分候选事件与人工标注、排名 AUROC 与报警时间，真实采集不等于闭环控制验证。全量下载、训练代码可用性未核实。 |
| [OS-JEPA](https://github.com/osagit/OS-JEPA/tree/1386e67e586e3e2ea37ef4c5359bd892c40b4a5a65754cda4d13efb44b1f7e74) | MiniGrid 中冻结反射、紧凑表征和情景子目标图的教学对照，观察分层规划与预测器贡献。 | [源码 CC BY-NC 4.0](https://github.com/osagit/OS-JEPA/blob/1386e67e586e3e2ea37ef4c5359bd892c40b4a5a65754cda4d13efb44b1f7e74/LICENSE)，仅非商业研究，非无商用限制开源 | Python 3.11，作者提供 CPU 小样例及归档 JSON；[论文](https://arxiv.org/html/2612.49238v1)参考控制器在控制时不调用预测器，五个新训练种子仍使用开发期测试布局。离散格子世界，不是物理 SLAM/导航、真实避碰或世界模型控制收益证明。 |
| [OpenMotion](https://github.com/Philip-Niu/OpenMotion) | 统一腿式机器人本体、动作语义、控制/物理时钟和任务判据；支持可移植日志、回放及离线对照。 | [核心 Apache-2.0](https://github.com/Philip-Niu/OpenMotion/blob/d13e33f4a00a74a9b6366a86a4d079888b54500c/LICENSE)；第三方模型、策略、运行时另核 | [固定版本](https://github.com/Philip-Niu/OpenMotion/tree/d13e33f4a00a74a9b6366a86a4d079888b54500c)含 CPU 示例和 [4,500 回合归档统计](https://github.com/Philip-Niu/OpenMotion/blob/d13e33f4a00a74a9b6366a86a4d079888b54500c/benchmarks/six_tasks/README.md)复算；重新跑全部仿真需外部资产。8 种双足的六任务结果不等于轮足、真机或所有目录机型验证。 |
| [gaitos](https://github.com/juanscelyg/gaitos/tree/20d8acd7f24721882cb0035181ad60fad83d7ca7) | ROS 2 Jazzy 下以插件统一 Go2 等腿式机器人 MuJoCo/Gazebo 控制与 ONNX 策略接口；作为 sim-to-sim 参考。 | [代码 Apache-2.0](https://github.com/juanscelyg/gaitos/blob/20d8acd7f24721882cb0035181ad60fad83d7ca7/LICENSE)，机器人模型及资产另核 | [上游横移示例](https://github.com/juanscelyg/gaitos/blob/20d8acd7f24721882cb0035181ad60fad83d7ca7/docs/tutorials/go2_rl.md#L211-L234)只有 +0.4 m/s，未验证双向低速；[runner](https://github.com/juanscelyg/gaitos/blob/20d8acd7f24721882cb0035181ad60fad83d7ca7/gaitos_rl/gaitos_rl/sim2sim.py#L161-L203)的 OK 不设跟踪误差门槛，需核对实际启用 RL 模式。Jazzy CI 定义仅前进冒烟，不代表轮足 Go2-W/M20、Nav2 或真机验收。 |
| [Glass-LIO](https://github.com/Tim-HW/glass-lio/tree/d6539c525dd4c1fd73d4e4495e66bd6461bcbaa7) | 可阅读的 Livox 视觉无关 LiDAR-IMU 扫描到地图里程计，适合检查 SE(3)、点面配准、逐点去畸变与有限差分。 | [MIT 代码](https://github.com/Tim-HW/glass-lio/blob/d6539c525dd4c1fd73d4e4495e66bd6461bcbaa7/LICENSE)；外部数学子模块与 [Koide 数据](https://zenodo.org/records/14841855)许可分别核对 | ROS 2/Jazzy；[点格式](https://github.com/Tim-HW/glass-lio/blob/d6539c525dd4c1fd73d4e4495e66bd6461bcbaa7/include/glasslio/livox_point.hpp#L13-L33)要求 PointCloud2 FLOAT64 绝对纳秒 timestamp，[同步](https://github.com/Tim-HW/glass-lio/blob/d6539c525dd4c1fd73d4e4495e66bd6461bcbaa7/src/lio/sync.cpp#L33-L76)端点覆盖不排除内部 IMU 大间隔；内置 IMU profile 不等于外置 IMU 标定。教学包无独立轨迹真值，非完整回环 SLAM。 |
| [UoSM-Campus](https://huggingface.co/datasets/lsk950329/UoSM-Campus) | 手持 MID-360、ZED 2i、HikRobot 的 ROS 2 MCAP 配套数据；LF-02-N 原包 ZED 双目及 IMU 共同掉帧约 2.86 s，Livox 继续。 | 数据卡标 MIT，要求研究使用及引用；外部数据条款另核 | 只选 [原包 8.10 GB](https://huggingface.co/datasets/lsk950329/UoSM-Campus/tree/main/LF-02-N/rosbag_20260118_133722) 和 [ZED 重导出 7.09 GB](https://huggingface.co/datasets/lsk950329/UoSM-Campus/tree/main/LF-02-N/rosbag_svo_reexport)。重导出时钟、采样及总帧数不同，非原生单变量 A/B；FAST-LIVO2+LVBA 为同源伪参考，非独立真值。 |
| [MapNavBench](https://github.com/muxin-zhou/MapNavBench) | 地图抽象与环境变化的独立对照，统一 MCP 观察、动作、定位提示和通路封闭探针，适合作为地图过期／重定位诊断参考。 | [代码 MIT](https://github.com/muxin-zhou/MapNavBench/blob/c5b7d04a34471be48db0561e38cf661c4acd8285/LICENSE)；[数据与第三方资产](https://muxin-zhou.github.io/MapNavBench/)各自许可，GRScenes 含非商用限制 | Python 3.13；可先 CPU conformance（无需 GPU/API key），完整 3D 场景另需 Isaac Sim 5.1、检查点和模型 API。1,120 回合主要是参考载体的地图阶梯和封路探针，非九种机器人真机验证；已知位姿是诊断特权。 |
| [Selection Regret](https://github.com/dongdongbh/selection-regret) | 审核评估器选出的机器人策略与人工参考最优策略的差距，而不是只看排序相关性；输出选择后悔值、置信区间与并列情况。 | [代码 MIT](https://github.com/dongdongbh/selection-regret/blob/c237530f4021dbe6cf63d8a44da1877110c20674/LICENSE)，[作者派生数据 CC BY 4.0](https://github.com/dongdongbh/selection-regret/blob/c237530f4021dbe6cf63d8a44da1877110c20674/LICENSE-DATA)；外部数据另核 | Python 3.12；已有评分可用 CPU 重算，重评图像需要原数据、权重与大显存。先冻结同组回合、成功定义与人工参考；不是直接适配轮足的 PPO 评价器。 |
| [Open Navigation Robotics Workload Benchmark](https://github.com/open-navigation/opennav_robotics_workload_benchmark) | 将 Gazebo 传感器仿真与待测板卡分离，对 Nav2、VLM、模拟驱动负载并发测量，提供日志和分析代码。 | [代码与数据 Apache-2.0](https://open-navigation.github.io/opennav_robotics_workload_benchmark/methodology/) | [固定版本](https://github.com/open-navigation/opennav_robotics_workload_benchmark/tree/432745c821e944dcddf3b606cf9dd0419f809016)；15 分钟模拟叉车，不是物理机器人或 GB10/Orin NX 测试；同后端与平台优化版本须分别比较，不能用仅超时警告统计代表全量规划延迟。 |
| [Greenhouse Robotics Benchmark v1.2.0](https://github.com/FerCanAra/robotics_benchmark_greenhouse/tree/v1.2.0) | 温室固定先验地图的 Nav2 全局规划及控制对照，Category 3 提供 Lazy Theta*、Smac 2D、NavFn。 | [BSD-3-Clause](https://raw.githubusercontent.com/FerCanAra/robotics_benchmark_greenhouse/v1.2.0/LICENSE)；资产另核 | ROS 2 Humble + MVSim；批量测试使用模拟定位。相同输出目录可能复用旧参数的结果；A/B 需冻结参数、地图、镜像及种子，并使用独立目录。不是温室真机测评。 |
| [Go2 MID-360 Navigation](https://github.com/max-niuniu/go2-mid360-navigation) | FAST-LIO、ICP 定位、Nav2 和桌面进程管理面板；参考建图/定位/导航模式、日志和地图保存交互。 | [主体 BSD-3-Clause](https://raw.githubusercontent.com/max-niuniu/go2-mid360-navigation/5e45b10a167b9519364279e4ff08ee8516dd571b/LICENSE)；模型与依赖另核 | [固定版本](https://github.com/max-niuniu/go2-mid360-navigation/tree/5e45b10a167b9519364279e4ff08ee8516dd571b)为 Humble/Gazebo Classic 仿真；DWB 与平滑器的 y 速度均为零，手动横移不代表自主横移。界面速度有滤波、死区与四舍五入，不用于验收。 |
| [AGHRI 感知基准](https://github.com/LCAS/AGHRI-dataset-benchmark) / [ROS 2 数据工具](https://github.com/LCAS/AGHRI-dataset-tools) | 农业场景中人的检测、跟踪、相机与 LiDAR 融合，以及标注数据转换。 | [基准 Apache-2.0](https://raw.githubusercontent.com/LCAS/AGHRI-dataset-benchmark/4970efd334ea2cc0d4038af5d98a1555e4e833c2/LICENSE)、[工具 MIT](https://raw.githubusercontent.com/LCAS/AGHRI-dataset-tools/555e1842a1e0258fe8ddd517a2f751a6ee2c1c27/LICENSE)、[数据 CC BY 4.0](https://agri-opencore.org/software-stacks/datasets/) | 65 序列约 70 GB，先选单个遮挡片段。标准 MID-360，不是 MID-360L；[固定转换代码](https://github.com/LCAS/AGHRI-dataset-tools/blob/555e1842a1e0258fe8ddd517a2f751a6ee2c1c27/ros2bag/check_and_make_rosbag2.py)从 PCD 输出 XYZ 点云，示例 identity TF 不是实测运动；不直接用于原始 LIO 或闭环停车验证。 |
| [lidar_bag_correction](https://github.com/MOLAorg/lidar_bag_correction) | 离线复制 ROS 1 bag、ROS 2 MCAP/SQLite3 记录，并修正指定 PointCloud2 的旋转式 LiDAR 光束仰角；统一输入，便于多种 LIO 公平比较。 | [BSD-3-Clause](https://github.com/MOLAorg/lidar_bag_correction/blob/5477b6d237aeffd925c36606fc6f442d14df25e8/LICENSE) | [上游说明](https://github.com/MOLAorg/lidar_bag_correction/blob/5477b6d237aeffd925c36606fc6f442d14df25e8/README.md)要求传感器坐标系、float32 XYZ；按 ring 修正需对应字段。先小窗口 dry-run，留原始包并独立检查时间戳/TF；非零起始窗口可能缺 /tf_static。不是 SLAM 或通用 MID-360L 标定方案。 |
| [Isaac Lab](https://github.com/isaac-sim/IsaacLab) | 机器人强化/模仿学习的统一仿真训练框架；新腿式学习项目的重要入口。 | 主体 BSD-3-Clause；mimic 扩展 Apache-2.0；仿真器/资产另计 | 检查后端、GPU、操作系统及资产依赖；不能把训练成功当作 sim-to-real 已通过。 |
| [MuJoCo Playground](https://github.com/google-deepmind/mujoco_playground) | 基于 MuJoCo 的机器人学习环境及仿真/真实示例。 | Apache-2.0（外部资产另计） | 按官方示例准备加速与模型依赖；任务和真机适配覆盖不是普适保证。 |
| [LocoMuJoCo v1.2.0](https://github.com/robfiras/loco-mujoco/releases/tag/v1.2.0) | 全身控制的模仿与强化学习基准，覆盖人形、骨骼模型与四足；提供 MuJoCo、MJX、MjWarp 后端。 | [项目代码 MIT](https://raw.githubusercontent.com/robfiras/loco-mujoco/v1.2.0/LICENSE)；数据和模型另核 | 该版本新增 SuperMimicJax，支持 MuJoCo 4；MjWarp 不支持逐环境写入高度场。不是现成真机控制器。 |
| [let_ros](https://github.com/ChengziHuang/let_ros) | 在固定节点图内用模拟时钟和明确的回调/通信延时，对 ROS 2 应用做确定性模拟、并行测试与输出对照。 | [Apache-2.0](https://raw.githubusercontent.com/ChengziHuang/let_ros/main/LICENSE) | 上游示例使用 Ubuntu 24.04 / ROS 2 Jazzy；需配置节点图和时序。不是对任意 DDS 节点或 rosbag 自动提供确定性。 |
| [livox_gz_sim](https://github.com/mathaimp/livox_gz_sim) | 社区 Gazebo Harmonic 插件，模拟 Livox MID-360/HAP 非重复扫描和逐点时间，发布与驱动格式对齐的 CustomMsg 或 PointCloud2。 | [源码 MIT](https://raw.githubusercontent.com/mathaimp/livox_gz_sim/main/LICENSE)；上游注明扫描图样另保留 Livox MIT 许可 | 文档目标为 ROS 2 Jazzy，依赖 OpenGL GPU；仅模拟单回波，动态物体按扫描分片采样。未核实支持 MID-360L 或 Humble，不替代真机回放。 |
| [Real2SimLab](https://github.com/Real2SimHub/Real2SimLab) | 为视频到可执行仿真任务提供统一评估入口，运行提交的程序并沿用各基准原有评分器。 | [平台源码 Apache-2.0](https://raw.githubusercontent.com/Real2SimHub/Real2SimLab/main/LICENSE)；外部基准与数据按原条款 | Python 3.11+，按上游要求在 Docker 等隔离环境内运行；不附带学习训练器或权重，不是 SLAM 或 Gazebo 导航验收基准。 |
| [spot_ros2_ws](https://github.com/AlaaRadhwan/spot_ros2_ws) | Spot 类四足的 PPO 步态与 ROS 2 Jazzy/Gazebo 集成参考，串接 ros2_control、SLAM Toolbox、AMCL 和 Nav2 MPPI Omni。 | [项目自身代码 Apache-2.0](https://github.com/AlaaRadhwan/spot_ros2_ws/blob/77a94508bfdb3489f8c0613b35511274df3c876e/LICENSE)；外部部件、资产和模型按各自条款 | 作者仅在仿真展示侧移和导航，未在实体机器人验证。[示例配置](https://github.com/AlaaRadhwan/spot_ros2_ws/blob/77a94508bfdb3489f8c0613b35511274df3c876e/src/spot_navigation/config/spot_nav2.yaml#L69-L119)支持横向速度，但仍要求 10 秒内移动超过 0.5 m；0.04 m/s 的直线横移在 10 秒只走 0.40 m，不能照搬进低速横移验收。 |

## 持续维护规则

1. 每日覆盖上述领域，优先查官方论文、项目页、作者代码仓库；新增和重大版本变更都可纳入。
2. 每项记录核验日期、任务类别、官方入口、可用性与许可边界。先看已有条目，按论文 ID / 官方仓库去重。
3. 新发现但代码未公开的工作放入 [研究索引](../research/README.md)，不把模型公告或占位 README 当作可运行代码。
4. 默认新增链接和说明，不增加 workspace manifest；只有明确需要按需构建、且安装分类已核实，才扩展原工作区清单。
5. 不依靠 star 数判定效果，不复制排行榜为“最强”；对热点项目同时保留成熟对照基线。
6. 保留旧条目与来源，按事实更新版本、归档/停止维护和许可变化。每日新收录不等于当天新发布。

## 本次更新

2026-11-18：扩展为机器人跨领域导航，共 **27 个入口**（其中 2 个为配套仿真平台）。
保留原 SLAM 工作区；本次只新增本导航文档、来源快照并更新入口说明，不下载第三方源码。

2026-11-19：补录 LeRobot v0.7.0 工具生态入口，当时共 **28 个入口**（含 2 个配套仿真平台）。这是 11 月 5 日发布的版本，不是今日新发布。

2026-11-20：新增 SE(3)-LIVOM、Pelorus、RPV ObjectNav 共 3 个项目入口，当时共 **31 个入口**（含 2 个配套仿真平台）。论文日期、验证条件与代码状态见 [研究索引](../research/README.md)。

2026-11-21：加入 WAM-Policy、ROAM、lidar_slam v0.12.0，当时共 **34 个入口**（含 2 个配套仿真平台）。未新增 workspace manifest。

2026-11-22：加入 LocoMuJoCo v1.2.0 和 I See You，当时共 **36 个入口**（含 3 个配套仿真平台）。

2026-11-23：加入 lidar_localization_ros2 与 SG-ODOM，当时共 **38 个入口**（含 3 个配套仿真平台）。

2026-11-24：加入 FORTH 与 let_ros，当时共 **40 个入口**（含 4 个配套仿真、训练或测试工具）。

2026-11-25：加入 DelayOPSD 与 Motion Mamba 2.0，当时共 **42 个入口**（含 4 个配套仿真、训练或测试工具）。论文及发布范围见 [研究索引](../research/README.md)。

2026-11-26：加入 AirLeg 与 DANIEL，当时共 **44 个入口**（含 4 个配套仿真、训练或测试工具）。见 [研究索引](../research/README.md)。

2026-11-27：加入 FOCI 和 livox_gz_sim，当时共 **46 个入口**（含 5 个配套仿真、训练或测试工具）。见 [研究索引](../research/README.md)。

2026-11-28：加入 Real2SimLab，当时共 **47 个入口**（含 6 个配套仿真、训练或测试工具）。见 [研究索引](../research/README.md)。

2026-11-29：加入 DWARL 与 MRPT Navigation 2.9.0，当前共 **49 个入口**（含 6 个配套仿真、训练或测试工具）。见 [研究索引](../research/README.md)。

2026-12-04：加入 Neso，当时共 **50 个入口**（含 6 个配套仿真、训练或测试工具）。VIStream 仅在[研究索引](../research/README.md)追踪。

2026-12-05：补录 Super-LIO，当时共 **51 个入口**（含 6 个配套仿真、训练或测试工具）。这是已发表的工程基线，不是今日新发布。

2026-12-06：补录 TRaIL-Odom，当时共 **52 个入口**（含 6 个配套仿真、训练或测试工具）。四足视觉导航预印本仅见[研究索引](../research/README.md)。

2026-12-07：新增 Cyclotron / Asimov 1 和 MapClosures，当时共 **54 个入口**（含 6 个配套仿真、训练或测试工具）。

2026-12-08：加入 Reeds–Shepp Marching，当时共 **55 个入口**（含 6 个配套仿真、训练或测试工具）。FAR 仅见[研究索引](../research/README.md)。

2026-12-09：加入 SANA-map，当前共 **56 个入口**（含 6 个配套仿真、训练或测试工具）。GEAR-Nav 仅见[研究索引](../research/README.md)。

2026-12-10：补充 SANA-map 的掩膜复用限制；目录仍为 **56 个入口**。ROS 2 的 MOLA 条目只更新上游版本说明。

2026-12-22：补录 spot_ros2_ws 仿真集成参考，共 **57 个入口**（含 7 个配套仿真、训练或测试工具）。未新增 workspace manifest。

2026-12-23：新增 Canvas-VLN 公开评估代码入口，共 **58 个入口**（含 7 个配套仿真、训练或测试工具）。未新增 workspace manifest。

2026-12-24：补录 KISS-IMU 在线版与 lidar_bag_correction 离线数据校正工具，共 **60 个入口**（含 8 个配套仿真、训练或测试工具）。其余论文及机械臂工程资料只见[研究索引](../research/README.md)，不新增 workspace manifest。

2026-12-28：补更 BENI Parkour 与 4 项配套仿真、数据处理、验证工具，共 **65 个入口**（含 12 个配套仿真、训练或测试工具）。另见[研究索引](../research/README.md)的近几日论文与数据集跟踪；未新增工作区安装清单。

2026-12-29：新增 VineSLAM v3、Preseasoned-SLAM、WAM-vs-VLA、MWMs 与 PLATO，共 **70 个入口**（含 12 个配套仿真、训练或测试工具）。均为链接收录，出处与硬件边界见[研究索引](../research/README.md)。

2026-12-30：新增 ApexNav Jazzy、ORA 与 OmniRUA，共 **73 个入口**（含 14 个配套仿真、训练、部署或测试工具）；另见[研究索引](../research/README.md)的 M20 Pro 数据与近期论文，未新增 manifest。

2026-12-31：新增 SurfInst-GS、WoRV-0、MapNavBench 和 Selection Regret，共 **77 个入口**（按现有分区统计，含 18 个配套仿真、训练、部署或测试工具）；补充 ApexNav 横移限制及 VineSLAM CitrusFarm 复现入口。研究跟踪见[研究索引](../research/README.md)，未新增 manifest。

2027-01-01：新增 QMimic、Pain Policy 及 OpenMotion、gaitos、Glass-LIO、UoSM-Campus 四项配套入口，共 **83 个入口**（按现有分区统计，含 22 个配套仿真、训练、部署、教学或测试工具和数据）。新增论文跟踪见[研究索引](../research/README.md)，未新增 manifest。

2027-01-02：新增 tenkai、LingBot-Navi 与 WoI-RUA、FieldStraw6D、NYU-FrodoBots-27K、OS-JEPA 四项配套入口，共 **89 个入口**（按现有分区统计，含 26 个配套仿真、训练、部署、教学或测试工具和数据）；更新 LIN-SLAM v2 研究记录并追踪近期论文。仅链接及文档核验，未新增 manifest。
