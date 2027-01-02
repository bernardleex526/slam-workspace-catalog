# 机器人论文与代码跟踪

常用算法与跨领域选型先看 [机器人算法导航](../robotics/README.md)。本页保留具体论文与待发布代码的追踪记录。

最新检索日期：2027-01-02；旧条目保留原核验日期，新条目日期见小节。这里记录研究线索，不是评测排名；代码状态是当日快照。
首次补录包含近期论文和较早但目录尚未收录的算法，不等于全部在本日发布。

## 稠密视觉 SLAM / 3D 基础模型（核验 2026-11-17）

| 工作 | 论文日期 / 出处 | 分类与核心思路 | 官方代码状态 | 目录处理 |
|---|---|---|---|---|
| [Map2SLAM](https://arxiv.org/abs/2611.11169) | 2026-11-08，arXiv v1 | 以冻结的 LingBot-Map 进行流式观测，并维护可被回环修正的 SLAM 状态 | [官方仓库](https://github.com/robbyant-research/Map2SLAM) 当前仅 README，说明代码将发布；[项目页](https://robbyant-research.github.io/Map2SLAM/) | 等待代码，不创建 manifest |
| [Spade-SLAM](https://arxiv.org/abs/2611.01937) | 2026-11-01，arXiv v1 | 自监督稠密视觉 SLAM，使用稀疏对应约束辅助训练 | [官方仓库](https://github.com/JulianPSchmitt/Spade-SLAM) 明确 Code coming soon | 等待代码，不创建 manifest |
| [VGGT-SLAM 2.0](https://arxiv.org/abs/2601.19887) | 2026-01-27 首发，2026-01-30 v2；上游标注 RSS 2026 | RGB 稠密 SLAM，子图对齐、回环验证与因子图优化 | [官方代码](https://github.com/MIT-SPARK/VGGT-SLAM) 已有 main.py、main_realtime.py、setup.sh；main 为 2.0 | 已加入 [standalone](../standalone/README.md)，custom 安装；未本地运行验证 |
| [MASt3R-SLAM](https://arxiv.org/abs/2412.12392) | CVPR 2025，首次目录研究补录 | 利用 3D 重建先验的稠密视觉 SLAM | [官方代码](https://github.com/rmurai0610/MASt3R-SLAM) 已发布，需 CUDA/PyTorch 和权重；[许可](https://github.com/rmurai0610/MASt3R-SLAM/blob/main/LICENSE.md) 为 CC BY-NC-SA 4.0 | 仅研究索引；属于有非商业限制的源码可用项目，不标作无此限制的开源项目 |

VGGT-SLAM 2.0 的 arXiv 摘要仍写代码将发布，但当前官方仓库已有实现和安装流程，
因此代码状态以核验到的仓库为准。其核心代码为 BSD-2-Clause，依赖和模型许可须单独检查。
本文不复制论文中的性能排名，不将作者实验等同于本仓库测得结果。

## LiDAR / LiDAR-inertial（核验 2026-11-18）

| 工作 / 作者 | 论文日期 / 出处 | 分类与核心思路 | 官方代码状态 | 目录处理 |
|---|---|---|---|---|
| [GenZ-LIO: Generalizable LiDAR-Inertial Odometry Beyond Confined--Open Boundaries](https://arxiv.org/abs/2603.16273)，Daehan Lee 等 | 2026-03-17 v1；2026-10-06 v3，arXiv 标注已被 IEEE T-FR 接收 | LiDAR+IMU 里程计；适应狭窄到开阔环境的尺度变化，结合自适应体素与混合残差 | [作者代码](https://github.com/cocel-postech/genz-lio)，GPL-2.0；官方 Noetic/Humble/Jazzy 接口 | 加入 ROS1/ROS2 `genz_lio`，均为 custom；保留完整 checkout；未编译/运行 |
| [LIN-SLAM: Lightweight LiDAR--Inertial Neural SLAM for Real-Time Onboard Navigation](https://arxiv.org/abs/2610.21199)，Shiqi Che、Wenxin Liu、Yijie Liu、Shuo Wang、Lei Guo（v2） | 2026-10-15 v1（RA-L 投稿）；2026-12-31 [v2](https://arxiv.org/abs/2610.21199v2)，TIM 投稿预印本，2027-01-02 复核 | IESKF 几何 LIO 前端与神经 SDF 后端、异步关键帧和因果位姿输出结合 | v1 表示接收后发布代码；本轮仍未核实完整官方公开实现 | 仅论文追踪；[v2 表 VII](https://arxiv.org/html/2610.21199v2)报告 Go2/XT16/Orin NX 16 GB：位姿 40 Hz，神经后端 1.25–1.49 Hz，稳态点云到位姿 P95 42.5–45.9 ms，峰值 7.32 GiB。闭合两条路线在线首尾差 0.132/0.050 m，无独立轨迹真值，非 ATE 或其他传感器、8 GB 板卡及本仓库实测。 |

## Visual-inertial（核验 2026-11-18）

| 工作 / 作者 | 论文日期 / 出处 | 分类与核心思路 | 官方代码状态 | 目录处理 |
|---|---|---|---|---|
| [sqrtVINS-Based 360 Visual-Inertial SLAM Systems: Hilti-Trimble SLAM Challenge 2026 Entry](https://arxiv.org/abs/2611.20568)，Jungwoo Lee、Hogyun Kim、Jiwon Choi、Jinyong Jeong、Younggun Cho | 2026-11-16 v1，挑战赛技术报告 / arXiv 预印本 | 双鱼眼+IMU，sqrtVINS 前端、视觉回环与 GTSAM 因子图后端 | 本轮未核实完整参赛系统的官方公开仓库；底层 sqrtVINS 不等于完整系统 | 仅论文追踪；[正文](https://arxiv.org/html/2611.20568v1)说明后续观测会修改历史位姿，导出轨迹是非因果的，不据此宣称在线实时性能 |

## VLN / 世界模型与动作策略（核验 2026-11-19）

| 工作 / 作者 | 日期 / 状态 | 核心贡献与适用方向 | 代码与验证边界 |
|---|---|---|---|
| [Learning and Verifying Progress: Closed-Loop Agentic Planning with Progress-Enhanced Execution for Long-Horizon Vision-Language Navigation（LeaP-VLN）](https://arxiv.org/abs/2611.20676)，Kangjie Zhou 等 | 2026-11-16 v1，arXiv 预印本 | 将进度感知执行器和独立进度验证结合，在计划、执行、验证、恢复闭环中处理长程导航误差；[原文](https://arxiv.org/html/2611.20676v1) | 本轮未核实完整官方公开实现与代码许可，先作论文链接；作者仿真/真机结果未在本目录复现 |
| [Progress Predicts Policy（PPP）](https://arxiv.org/abs/2611.22491)，Licheng Zhong、Gim Hee Lee | 2026-11-17 v1，arXiv 预印本 | 将语言条件进度场与共享世界模型组合，用梯度读取连续动作、有限差分读取离散动作，研究不依赖独立动作头的操作策略；[原文](https://arxiv.org/html/2611.22491v1) | 本轮未核实完整官方公开代码与许可；进度梯度没有稳定性或物理进展保证，不能将论文结果推断为安全控制保证 |

本轮以论文提交日期为准，不将聚合站的收录日期当作发表日期。以上仅收录研究链接，不创建 manifest。

## 多传感器里程计与建图（核验 2026-11-20）

| 工作 | 论文日期 / 出处 | 核心思路 | 官方代码状态 | 验证边界 |
|---|---|---|---|---|
| [SE(3)-LIVOM: Adaptive Multi-LiDAR-Inertial-Visual Odometry and Mapping](https://arxiv.org/abs/2611.22047)，Gunhee Shin 等 | 2026-11-17 v1，挑战赛技术报告 / arXiv 预印本 | 多 LiDAR、相机与 IMU 融合，自适应降采样、子图平面优化及增量位姿图 | [官方代码](https://github.com/url-kaist/se3-livom-comfort)已公开，GPL-2.0，有 ROS 1 Noetic Docker 回放流程 | IROS 2026 COMFORT 挑战赛冠军；[论文](https://arxiv.org/html/2611.22047v1)报告 GrandTour 6 个测试场景平均 ATE 为 1.40 cm。CON-4 有 10 帧扫描超过 100 ms、峰值内存 16.7 GB；不能据此保证其他硬件实时。 |
| [Pelorus: Resource-Aware Lidar-Inertial Odometry](https://arxiv.org/abs/2611.22850)，Charlotte Sieh、Mario Porrmann | 2026-11-17 v1，arXiv 预印本 | 固定容量多分辨率局部地图、按相关性淘汰体素与等变状态估计；含 CUDA、Vulkan、Metal 后端 | [官方代码](https://codeberg.org/stelzo/pelorus)已公开，MIT 或 Apache-2.0；[作者 ROS 2 文档](https://pelorus.steado.tech/docs/ros/) | [论文](https://arxiv.org/html/2611.22850v1)表 II：Orin NX 单个 HeLiPR town02:ouster 序列，CUDA 加 4 个 CPU 线程处理 100% 扫描，p95 处理时长 78.1 ms、p95 端到端延迟 173 ms。LIO 不等于带回环的全局 SLAM。 |

## 语义导航 / ObjectNav（核验 2026-11-20）

| 工作 | 论文日期 / 出处 | 核心思路 | 官方代码与验证边界 |
|---|---|---|---|
| [Sim-to-Real Room-Mediated Object-Goal Navigation with ROS 2 and Nav2](https://arxiv.org/abs/2611.19720)，Matthew Chua、Adam Scicluna、Gavin Paul | 2026-11-15 v1；作者标注 ACRA 2026 已接收 | 既有 RPV 策略的实机迁移：房间语义对探索边界打分并向 Nav2 提交导航目标，不输出电机指令 | [ROS 2 桥接](https://github.com/Matthew-K-Chua/rpv-ros2-bridge)与[策略](https://github.com/Matthew-K-Chua/rpv-sim2real-policy)已公开，源码 MIT；SAM 3/YOLOE 等外部权重另核。[论文](https://arxiv.org/html/2611.19720v1)报告 Spot 在单一场地 30/66 次成功，TurtleBot 4 是独立迁移演示。默认启动与论文实验的感知配置不同。 |

## VLA / 潜空间世界模型（核验 2026-11-20）

| 工作 | 论文日期 / 出处 | 核心思路 | 官方代码状态与边界 |
|---|---|---|---|
| [Z-sight: Unifying Vision-Language-Action and Latent World Modeling](https://arxiv.org/abs/2611.24940)，Junjie Ye 等 | 2026-11-18 v1，arXiv 预印本 | 在 VLM 自身视觉表示空间共同预测未来视觉 token 和连续动作，不生成像素视频 | [作者项目页](https://junjieye.com/Z-sight/)提供演示，所指代码链接在本轮核验返回 404，代码、权重和许可未核实，仅追踪[论文](https://arxiv.org/html/2611.24940v1)；作者真机结果未复现。 |

本轮均为链接收录，不新增 manifest，不构建或运行上游算法。

## 世界动作模型、腿式导航与离线建图（核验 2026-11-21）

| 工作 | 论文 / 发布日期 | 核心思路 | 官方代码、许可与验证边界 |
|---|---|---|---|
| [WAM-Policy: World Action Models with On-Policy Distillation for Quadrupedal Loco-Manipulation](https://arxiv.org/abs/2611.24011)，Junlin Long 等 | 2026-11-18 v1，arXiv 预印本 | 将 LingBot-VA 适配四足机器人，先在策略分布上自蒸馏，再用强化学习专家与多教师蒸馏改进操作 | [训练及评估代码](https://github.com/AIGeeksGroup/WAM-Policy)和[作者权重](https://huggingface.co/AIGeeksGroup/WAM-Policy)分别为 Apache-2.0；[QLM-Bench 基准分支许可](https://raw.githubusercontent.com/AIGeeksGroup/WAM-Policy/qlm-bench/LICENSE)与[数据](https://huggingface.co/datasets/AIGeeksGroup/QLM-Bench)另用 CC BY-NC 4.0。[原文](https://arxiv.org/html/2611.24011v1)报告第二阶段在 10 个仿真任务得 85.0%；第一阶段 Go2 Air 真机 3 个任务共成功 7/30。真机采样 0.159 s/段，含观测编码的闭环为 0.66 s，不是同一时延。 |
| [ROAM: Bridging vision-language reasoning and learned control for legged navigation in the wild](https://arxiv.org/abs/2611.25215)，Takahiro Miki 等 | Science Robotics 2026；作者版 2026-11-18 提交 arXiv | VLM 推断语义地形风险，开放词汇分割生成像素图并融合进高程图，供学习型局部导航及运动策略使用 | [官方 MIT 仓库](https://github.com/leggedrobotics/roam)覆盖 VLM、分割与 ROS 接口，不包含实验整套学习控制系统。[原文](https://arxiv.org/html/2611.25215v1)记录云端 VLM 依赖及人工干预，不能据此推定所有地形无干预可通行。 |
| [lidar_slam v0.12.0](https://github.com/rsasaki0109/lidar_slam/releases/tag/v0.12.0)，Ryohei Sasaki 等维护 | 2026-11-17 发布，本轮补录 | RKO-LIO、离线位姿图与地图导出；新增无需 ROS 2 即可处理 rosbag2 的离线核心预览 | 仓库代码 BSD-2-Clause；[PyPI](https://pypi.org/project/lidarslam/0.12.0/)提供 Linux x86_64/aarch64 的 Python 3.10–3.13 wheel。[发布说明](https://rsasaki0109.github.io/lidar_slam/releases/v0.12.0.html)注明仍有一项精度场景未测，不据此宣称所有数据通过验证。 |
| [Vision-Language Grounded Semantic Navigation for Autonomous Mobile Robots](https://arxiv.org/abs/2611.20558)，Ravindran Vasoor Saravanan 等 | 2026-11-16 v1，arXiv 预印本 | Grounding DINO、深度定位、边界探索和 Nav2 组合；用规则解析物体级短指令，不是长程指令式 VLN | [作者仓库](https://github.com/Ravindran127/Vision-Language-Grounded-Semantic-Navigation-for-Autonomous-Mobile-Robots)可访问，但当前缺核心源码、启动及配置目录，暂作论文追踪。[原文](https://arxiv.org/html/2611.20558v1)只报告单一 Gazebo 场景，检测 3/5 目标、成功执行 2/2 条测试指令，未验证真机。 |

新增条目均为链接，不安装或运行上游算法。

## 腿式状态估计、多机配准与仿真基准（核验 2026-11-22）

| 工作 | 论文 / 发布日期 | 核心思路 | 官方代码与验证边界 |
|---|---|---|---|
| [LocoMuJoCo: A Comprehensive Imitation Learning Benchmark for Whole-Body Control](https://arxiv.org/abs/2611.26293)，Firas Al-Hafez 等 | 2026-11-19 v1，arXiv 预印本；v1.2.0 发布于 2026-11-18 | 统一 MuJoCo CPU、MJX 与 MjWarp GPU 接口开展全身控制实验；新版本加入用可微世界模型训练策略的 SuperMimicJax | [官方版本](https://github.com/robfiras/loco-mujoco/releases/tag/v1.2.0)与 [PyPI 包](https://pypi.org/project/loco-mujoco/1.2.0/)已公开；代码 MIT，AMASS、SMPL 模型等依赖需单独核验条款。未复现训练或验证真机。 |
| [I See You: Initial Multi-Robot LiDAR Registration with Mutual-Observation Checks](https://arxiv.org/abs/2611.26276)，Jonathan Lichtenfeld、Oskar von Stryk | 2026-11-19 v1；作者标注 IEEE SSRR 2026 接收终稿 | 任务前集中式静止配准，通过互相观测检查拒绝不合理的位姿候选 | [MIT 实现](https://github.com/tu-darmstadt-ros-pkg/i-see-you-registration)提供 ROS 2 Jazzy 示例。[原文](https://arxiv.org/html/2611.26276v1)在四机器人实验中报告，含错误位姿的团队配准次数相对减少 38%，不代表所有场景均适用。数据由作者另发，目录未核实下载与许可。 |
| [Proprioceptive Simultaneous Base and Terrain Elevation Estimation for Legged Robot Locomotion（SBEE）](https://arxiv.org/abs/2611.24310)，Michael Maravgakis、Stylianos Piperakis、Panos Trahanias | 2026-11-18 v1，arXiv 预印本 | 将浮动基座左不变 EKF 与足端接触高程图双向耦合，抑制垂直漂移；不提供绝对全局位置与航向 | [原文](https://arxiv.org/html/2611.24310v1)报告 296 m ANYmal-D GrandTour 数据上 ATE 为 1.062 m，较最强本体感知对照低 22.1%。正文写明接收后发布实现，现仅追踪论文。 |

链接收录不等于独立复现或部署验证。

## 地图定位、本体感知与采集质量（核验 2026-11-23）

| 工作 | 论文或更新日期 | 核心思路 | 官方代码与验证边界 |
|---|---|---|---|
| [lidar_localization_ros2](https://github.com/rsasaki0109/lidar_localization_ros2) | 2026-11-22 上游主分支修复，晚于 [v1.11.0](https://github.com/rsasaki0109/lidar_localization_ros2/releases/tag/v1.11.0) | 既有点云地图定位。在需要里程计的离线运行中，等待对应 TF 再启动，并阻止未启用里程计的运行计分 | [维护者报告](https://github.com/rsasaki0109/lidar_localization_ros2/pull/347)：Jazzy 上每例前 40 秒、15 例各运行两次，28 次正确初始化、2 次需手动、0 次错误初始化。这只验证启动，不是全程精度或实机验证。等待器取首个匹配 TF，使用时应隔离回放环境并核对实际发布者。[JEPLO 数据](https://huggingface.co/datasets/ASIG-Lab/JEPLO-Dataset)单独许可，未下载或回放。 |
| [SG-ODOM: Event-Driven Proprioceptive State Estimation with Stability-Gated Contact Updates for Legged Robots](https://arxiv.org/abs/2611.20710)，Francesco Iotti 等 | 2026-11-16 v1，arXiv 预印本 | 高频 IMU 传播，确认足端接触或超时时作运动学修正；有不变 EKF 和固定滞后平滑两个实现 | [官方源码](https://github.com/ori-drs/SG-ODOM)已公开。[原文](https://arxiv.org/html/2611.20710v1)的固定滞后模式在 7 条 ANYmal-D GrandTour 序列上的平均平移 RPE 为 0.157 m（按 1 m 路段），较机载对照低约 25%。不是全局 ATE 或其他平台的实测结果。 |
| [A Practical Proprioceptive Data Collection Utility for the Unitree Go1](https://arxiv.org/abs/2611.26146)，Jack Anders Smitterberg、Tan Chen | 2026-11-19 v1，arXiv 预印本 | 区分主机轮询与传感器实际状态更新，避免用重叠窗口随机分割高估分类性能 | [原文](https://arxiv.org/html/2611.26146v1)报告旧记录器以 500 Hz 轮询，但 51 段记录的不同状态更新速率中位数为 49.9 Hz（依据相邻状态比对，不是设备时间戳）。本轮未核实作者实现和数据，仅收录论文。 |

未安装或运行上游算法；没有更改安装清单。

## 触觉执行、ROS 2 确定性仿真与运动规划（核验 2026-11-24）

| 工作 | 论文日期 | 核心思路 | 官方代码与验证边界 |
|---|---|---|---|
| [FORTH: Grounding Tactile VLA Execution via Forward-Only Proxy-Control Pairing](https://arxiv.org/abs/2611.26744)，Junde Li 等 | 2026-11-19 v1，arXiv 预印本 | 将前向触觉表征、零阶适配与抓握力控制的各阶段目标对应到可测物理量 | [作者仓库](https://github.com/Jordanlllll/FORTH)公开 MIT 的 NumPy 提取实现与部分记录复算示例，不包含论文的完整仿真、VLA 策略或训练权重；不能将复算视为独立重跑或真机结果。 |
| [One Behavior, Out of Order: Deterministic Execution and Parallel Simulation of ROS 2 Applications](https://arxiv.org/abs/2611.26676)，Chengzi Huang 等 | 2026-11-19 v1，arXiv 预印本 | 固定回调读写时间，通过任务依赖关系并行执行，保持同一输入下的模拟输出一致 | [let_ros 源码](https://github.com/ChengziHuang/let_ros)为 Apache-2.0，文档提供 Jazzy 示例和受控节点图配置。[原文](https://arxiv.org/html/2611.26676v1)的加速来自特定负载与硬件，不据此推定普通双机或既有 bag 回放的行为或性能。 |
| [Search-Informed MPPI for Kinodynamic Motion Planning via Monte Carlo Tree Expansion（SI-MPPI）](https://arxiv.org/abs/2611.26763)，Ihab S. Mohamed、Lantao Liu | 2026-11-19 v1，arXiv 预印本 | 蒙特卡洛树扩展选择搜索方向，MPPI 并行生成符合运动约束的局部扩展 | [作者项目页](https://ihabmohamed.github.io/SI-MPPI/)标记代码待发布，先追踪论文。[原文](https://arxiv.org/html/2611.26763v1)评估的是已知静态栅格仿真，不代表动态障碍或实机性能，也不保证最短路线。 |

## 异步动作策略、人形运动与导航可靠性（核验 2026-11-25）

| 工作 / 作者 | 论文日期 / 状态 | 核心思路与适用方向 | 官方代码、许可与验证边界 |
|---|---|---|---|
| [DelayOPSD: On-Policy Self-Distillation from a Synchronous Teacher for Real-time Asynchronous Policies](https://arxiv.org/abs/2611.30534)，Hyeonjae Kim 等 | 2026-11-23 v1，arXiv 预印本 | 在异步策略自身的延时 rollout 上，用执行时刻的同步教师监督读取较早观测和待执行动作的学生；不是给任意现成策略即插即用的修补。 | [官方实现](https://github.com/present091/DelayOPSD)含训练、评估及 YAM 推理流程，代码 Apache-2.0。作者的蒸馏权重尚待发布，YAM 示范及 rollout 数据未公开。[原文](https://arxiv.org/html/2611.30534v1)的 LIBERO/Kinetix 与 YAM 结果均未在本目录复现。 |
| [Motion Mamba 2.0: Autoregressive Diffusion Mamba for Long-Horizon Humanoid Control](https://arxiv.org/abs/2611.29897)，Yue Huang 等 | 2026-11-23 v1，arXiv 预印本 | 通过分阶段扩散与循环记忆，流式生成符合语言和目标约束的人形参考运动；低层执行需要独立控制栈。 | [官方代码](https://github.com/AIGeeksGroup/MotionMamba2.0) Apache-2.0，含训练、评估与仿真桥接；[权重](https://huggingface.co/AIGeeksGroup/MotionMamba2.0)和[数据](https://huggingface.co/datasets/AIGeeksGroup/MotionMamba2.0)有独立发布入口，许可不从代码推定。作者有 Unitree G1 演示，本目录未运行仿真或验证真机。 |
| [Confidently Lost: Silent Failure and Edge Deployment of Dense Visual SLAM under Photon Starvation](https://arxiv.org/abs/2611.30173)，Shrikrishna Bhagirath Rajule、Srinath Neelamagam、Aniket Bera | 2026-11-23 v1，arXiv 预印本 | 分析 MASt3R-SLAM 低照度下的静默失效：正常帧率、高匹配置信度或没有报错，并不代表地图有效。适合作为低光回归测试参考，不是新的 SLAM 系统。 | [原文](https://arxiv.org/html/2611.30173v1)中，在六条 ETH3D 低光序列中，替换为低光适配权重后，满足跟踪工作量条件的轨迹由 1 条增至 5 条，误差仍为米级；Spot 采集后在载荷 AGX Orin 回放，不是在线导航闭环。诊断信号并非通用阈值；作者拟发布代码与权重合并方法，本轮未核实独立发布。 |
| [SuperNav-1.5: Structured Spatial Memory For Agentic Navigation Systems](https://arxiv.org/abs/2611.29912)，Jiarui Guo 等 | 2026-11-23 v1，arXiv 预印本 | 在分区占据图上写入语义记忆节点，在多会话导航中由智能体给出区域先验，再使用几何匹配重定位。 | [原文](https://arxiv.org/html/2611.29912v1)的室内 Unitree Go2 是定性演示，依赖可靠的 LiDAR/深度与里程计；未核实完整官方公开实现与许可，文中引用的 DimOS 不等同于该系统源码。 |

仅收录官方链接与研究说明，不增设安装清单。

## 四足定位、单板机感知与导航仿真（核验 2026-11-26）

| 工作 / 作者 | 论文日期 / 状态 | 核心思路与适用方向 | 官方代码、许可与验证边界 |
|---|---|---|---|
| [AirLeg: A Robust and Accurate Self-Supervised Visual-Inertial-Leg SLAM System](https://arxiv.org/abs/2611.32523)，Kuan Xu 等 | 2026-11-24 v1，arXiv 预印本 | 双窗口融合双目、IMU 与腿部里程计，仿真预训练后用未标注实机数据适配；在线估计可接 bag 回放，全局回环是可选离线阶段。 | [作者仓库](https://github.com/sair-lab/AirLeg)含 ROS 2 Humble 实现和检查点，主体 GPL-3.0，Fast-FoundationStereo 仅限非商业研究。[项目页](https://sairlab.org/AirLeg_homepage/)报告 17 条 GrandTour 测试序列的平均 ATE 0.19 m（无回环）；另用 D455、机身 IMU、关节等信号和 AGX Orin 在 Go2 上测试，约 0.6% 平均终点漂移，不是同一指标。未下载 Go2 数据、编译或回放。 |
| [Seeing to Drive on a Single Board: Attention-Free Depth for Onboard Robot Navigation（DANIEL）](https://arxiv.org/abs/2611.32718)，Itai Mizlish、Boaz Ben-Moshe | 2026-11-24 v1，arXiv 预印本 | 将 Depth Anything V2-Large 蒸馏到无注意力的轻量模型并在 Hailo-8L 上做 INT8 推理，结合相机与地面接触几何估计障碍距离。 | [源码](https://github.com/itaim18/DANIEL) MIT；[发布模型](https://huggingface.co/itaimizlish/daniel-student-depth)和数据 CC BY-NC 4.0。[原文](https://arxiv.org/html/2611.32718v1)的 27.1 FPS 是特定分辨率的深度推理速度；闭环导航主要在仿真庭院中测试，含真实计算板卡的硬件在环，不是四足自主巡检实测。 |
| [GOLD-SLAM: Gaussian-splatting Omnidirectional LiDAR-Depth SLAM](https://arxiv.org/abs/2611.32335)，Weicong Zhang 等 | 2026-11-24 v1，arXiv 预印本 | 在球面域融合全景视觉与 LiDAR/IMU，利用深度指导高斯地图的扩展和裁剪；面向三维重建，不直接生成全覆盖路线。 | [原文](https://arxiv.org/html/2611.32335v1)的 WHOLE 采集用全景双鱼眼相机与 MID360S；Orin NX 16 GB 的降配实现以 1 倍速回放 37 条序列，其中 4 条内存不足。未核实完整官方实现与 WHOLE 下载许可，仅追踪论文。 |
| [Does Research-Paper Context Improve LLM-Generated Quadruped Navigation? An Exploratory Simulation Study](https://arxiv.org/abs/2611.32381)，Barnabas Juhasz、Rolf Pfister | 2026-11-24 v1，arXiv 预印本 | 固定语言模型和步态策略，比较有无论文上下文生成的 Go2 导航控制器，检查理想运动学与物理仿真的差别。 | [原文](https://arxiv.org/html/2611.32381v1)中，一个中途封路任务下，Isaac Sim 物理仿真完成全部四趟的控制器为有上下文 2/8、无上下文 7/8。该结果限于小样本和指定任务，不代表论文上下文或增量重规划普遍有害；未核实可运行的官方代码，未做真机测试。 |

本轮只加入链接与说明，不新增安装清单。

## LiDAR 里程计、四足导航与仿真（核验 2026-11-27）

| 工作 / 作者 | 论文日期 / 状态 | 核心思路与适用方向 | 官方代码、许可与验证边界 |
|---|---|---|---|
| [xFORM: Accelerating Fixed-Lag LiDAR Odometry with Exact Factor Compression](https://arxiv.org/abs/2611.34053)，Ruogu Li、Easton R. Potokar、Michael Kaess | 2026-11-25 v1，arXiv 预印本 | 将固定匹配数据压缩成因子摘要，每对扫描以 34 个标量残差保持原目标和高斯–牛顿系统在精确算术下等价；面向固定时滞 LiDAR 里程计。 | [原文](https://arxiv.org/html/2611.34053v1)在三个数据集的 15 条完整序列上，相对 FORM 报告 CPU 版端到端快 1.1–1.4 倍、GPU 版快 2.0–4.0 倍；不等同于对其他 LIO 或 MID-360L 的比较，也不含全局回环验证。未核实 xFORM 的官方公开实现。 |
| [Autonomous Vineyard Exploration using LiDAR Sensing: A Field Evaluation on Legged-Wheeled Quadruped Robot](https://arxiv.org/abs/2611.34246)，Spencer Sweeney 等 | 2026-11-25 v1；作者标注 ICRA 2026 农业机器人研讨会 | 用 MID-360、FAST-LIO、CMU 局部导航、RANSAC 行线检测和状态机跑 Go2-W；D435i 仅用于记录。 | [原文](https://arxiv.org/html/2611.34246v1)报告单日试验中一次约 370 m 的同一行往返无需干预，但未实现可靠的自主换行；横向偏差相对估计行中心线，并非外部真值。上游为 ROS Noetic / Ubuntu 20.04；完整系统代码未核实，不能据此承诺室内覆盖或普通四足兼容。 |
| [FOCI: Trajectory Optimization on Gaussian Splats for Gaussian Robots](https://arxiv.org/abs/2611.33380)，Mario Gomez Andreu 等 | 2026-11-24 v1，arXiv 预印本；较早版本见 IROS 2025 | 在已有 3D 高斯场景中，同时考虑机器人体形与朝向做轨迹优化。 | [作者实现](https://github.com/leggedrobotics/foci)源码 MIT，公开示例需要继续核对 MA27 和外部场景授权。[原文](https://arxiv.org/html/2611.33380v1)含 ANYmal 真机演示，但明确软碰撞代价偶尔产生碰撞轨迹，不能代替独立碰撞检查。 |
| [livox_gz_sim](https://github.com/mathaimp/livox_gz_sim)，Mathai | [作者公告](https://discourse.openrobotics.org/t/livox-gz-sim-livox-mid-360-and-hap-simulation-for-gazebo-harmonic/59418) 2026-11-01，本轮补录 | 用录制的扫描图样、逐点时间和噪声模型为 Gazebo 场景生成类 Livox 数据，适合在真机前检查消息类型、点时序及仿真接口。 | 源码和引用的 Livox 扫描图样均标 MIT；上游报告在移动仿真传感器上测试 FAST-LIO 的 ROS 2 分支。不是新 SLAM 算法；不保证真实材质、遮挡或 MID-360L 一致性。 |

仅加入链接与说明，不新增安装清单。

## Real-to-Sim 评估与导航记忆（核验 2026-11-28）

本轮核验时 arXiv Robotics 最新公告仍为 11 月 26 日；以下日期是论文首次提交时间。

| 工作 / 作者 | 论文日期 / 状态 | 核心思路与适用方向 | 官方代码、许可与验证边界 |
|---|---|---|---|
| [Real2SimLab: A Unified Platform for Real-to-Simulation Transfer](https://arxiv.org/abs/2611.34849)，Yongchang Zhang 等 | 2026-11-25 v1，arXiv 预印本 | 以可执行仿真程序为统一产物，对接多种方法和基准，使用原基准评分器；可导出训练任务和评分，提供训练集与评估集重叠检查。 | [作者实现](https://github.com/Real2SimHub/Real2SimLab) Apache-2.0，外部数据逐项看条款。[原文](https://arxiv.org/html/2611.34849v1)报告支持 6 套已有基准；上游未附带通用训练器或权重，不代表自动得到经过真值验证的数字孪生。 |
| [MERLoc: Robust Robot Localization in Dynamic Environments with Pose-Based Retrieval over 3D Gaussian Splatting References](https://arxiv.org/abs/2611.34932)，Michael Baumgartner 等 | 2026-11-25 v1，arXiv 预印本 | 在已有米制 3D 高斯地图离线渲染并预编码参考视图，定位时依靠位姿先验与视角检索，再使用现有相对定位后端。 | [原文](https://arxiv.org/html/2611.34932v1)报告作者机器人在动态走廊演示中，Jetson Orin NX 上只有采用 4 个参考视图的传统后端达到定位约 5 Hz；无位姿先验的初始化或恢复退回外观匹配。未核实作者完整实现和许可，仅论文追踪。 |
| [Memory Is Not Ground Truth: Revising Navigation Authority under Unreliable VLM Evidence for Persistent Semantic Navigation](https://arxiv.org/abs/2611.34915)，Sumukh Shrote 等 | 2026-11-25 v1，arXiv 预印本 | 对相关的重复漏检不重复计证；缺乏支持的历史记忆可暂停作为直接导航目标，但不会被删除或当作物体不存在。 | [原文](https://arxiv.org/html/2611.34915v1)的 Spot 室内实验中，三个共享同一历史的配对决策场景均由旧记忆改选语义探索边界；不是三次独立成功率，也未量化端到端导航收益。未核实完整官方公开实现，仅论文追踪。 |

仅加入链接与说明，不新增安装清单。

## ROS 2 局部控制与航点跟踪（核验 2026-11-29）

核验时 [arXiv Robotics](https://arxiv.org/list/cs.RO/new) 最新公告仍为 11 月 26 日，本轮收录有独立工程价值的公开代码与版本说明。

| 工作 / 作者 | 公告或版本日期 | 核心思路与适用方向 | 官方代码、许可与验证边界 |
|---|---|---|---|
| [DWARL](https://github.com/nobleo/dwarl)，Nobleo Technology | [项目公告](https://discourse.openrobotics.org/t/introducing-dwarl-a-fast-reinforcement-learning-based-local-controller-for-nav2/60319)：2026-11-27，不等同于仓库首次提交 | 用 PPO 学习差速底盘局部控制，保留 Nav2 的全局规划；在 MuJoCo 训练，提供 Gazebo 测试与 ONNX 部署路径。 | Apache-2.0 源码已公开，不附预训练导航策略；作者说明奖励函数仍可能导致行驶抖动。[Gazebo 文档](https://nobleo.github.io/dwarl/gazebo/)默认使用仿真真值定位来隔离控制误差；要测定位误差对导航的影响，须切换外部定位并保证只有一个 map→odom 发布源。 |
| [MRPT Navigation 2.9.0](https://github.com/mrpt-ros-pkg/mrpt_navigation/releases/tag/2.9.0)，MRPT 维护者 | 2026-11-14 上游发布，本轮补录 | TPS-A* 航点序列可连续行驶，并用 wait_if_blocked 在阻挡时等待而非绕行；点云管线可用 max_input_age 检测任一输入停止。 | 规划器包标 BSD；上游记录了障碍数据过期停驶、恢复后续航的集成测试。这是特定管线与跟踪器配置的行为，不能推断任意底盘兼容或替代独立急停；本目录未运行。 |

仅加入链接与说明，不新增安装清单。

## VLA：用物体轨迹引导冻结策略（核验 2026-11-30）

| 工作 / 作者 | 论文日期 / 状态 | 核心思路与适用方向 | 官方代码、许可与验证边界 |
|---|---|---|---|
| [Cairn: Object-Centric 3D Trajectory Priors for Steering Frozen VLAs](https://arxiv.org/abs/2611.34914)，Agelos Kratimenos、Kostas Daniilidis、Evangelos Chatzipantazis | 2026-11-25 v1，arXiv 预印本 | 根据场景与手持物体点云、抓取位姿和指令生成物体的 6 自由度轨迹；在推理时引导冻结 π₀.₅ 的动作去噪，不更新策略权重。 | [原文](https://arxiv.org/html/2611.34914v1)报告：在 1,941 个改变物体位置或加入障碍的 LIBERO 留出场景中，成功率由 24.5% 升至 95.1%；在独立 LIBERO-PRO 上全量为 27.3% → 38.0%。另有 Franka 放置演示，不代表通用真机避障。作者计划公开源码、权重与数据，本轮未核实公开实现或许可。 |

仅论文追踪，不加入可运行算法目录或安装清单。

## 多四足任务与运动规划（核验 2026-12-01）

| 工作 / 作者 | 论文日期 / 状态 | 核心思路与适用方向 | 官方代码、许可与验证边界 |
|---|---|---|---|
| [CoTAMP: Cooperative Task and Motion Planning for Quadruped Robots with Large Language Models](https://arxiv.org/abs/2611.33911)，Woojin Kim、Jemin Hwangbo | 2026-11-25 v1，arXiv 预印本，本轮补录 | 语言模型为两台四足机器人生成任务步骤和运动关键帧；传统模块检查、插值并组合动作，再用轨迹优化校验动力学可行性。适合作为研究高层协作规划与低层约束分工的参考。 | [原文](https://arxiv.org/html/2611.33911v1)在 3 条仿真路线共 30 次试验中报告运动学参考有效、轨迹优化收敛；运动学参考平均生成耗时每条路线 13.5–15.3 分钟。优化收敛不等于真机执行通过，不是实时控制器。未核实完整公开实现或许可，仅论文追踪。 |

## 足式主动视觉与 VLA 迁移诊断（核验 2026-12-02）

| 工作 / 作者 | 论文日期 / 状态 | 核心思路与适用方向 | 官方代码、许可与验证边界 |
|---|---|---|---|
| [LoGo: Look-to-Go via Task-Aware Active Perception for End-to-End Legged Mobility](https://arxiv.org/abs/2611.39475)，Dapeng Jia 等 | 2026-11-29 v1，arXiv 预印本 | 根据短时本体状态、空间记忆和当前深度观测，用单个强化学习策略联合控制视线与全身运动。 | [原文](https://arxiv.org/html/2611.39475v1)包含人形与四足仿真；真机为 T800 人形，同一城市环境的 3 条路线各 10 次均完成。未评估不连续地形或低净空场景；不代表四足真机或固定相机兼容。未核实完整官方实现或许可。 |
| [Robot-to-Robot Transfer of Public VLA Checkpoints: Policy-Specific Failure Modes and Training-Free Corrections](https://arxiv.org/abs/2611.41730)，Jae Hun Hwang、Yechan Seo、Hong-In Won | 2026-11-30 v1，arXiv 预印本 | 在 LIBERO 仿真中分别改变夹爪外观与物理属性，诊断五种公开 VLA 检查点的迁移失败；对相对动作策略，用六个探测动作估计校正映射。 | [原文](https://arxiv.org/html/2611.41730v1)明确尚无真机迁移验证；夹爪纠正的诊断结论在四个复核配对中有一个翻转。[作者附件](https://arxiv.org/src/2611.41730v1/anc/release/README.txt)含逐回合结果、配置及表格复算脚本；不当作完整的可运行迁移系统，代码许可未核实。 |

仅新增研究索引和来源链接，不增加安装清单。

## 越野导航：风险感知 MPPI（核验 2026-12-03）

| 工作 / 作者 | 论文日期 / 状态 | 核心思路与适用方向 | 官方代码、许可与验证边界 |
|---|---|---|---|
| [Risk-Aware Off-Road Obstacle Avoidance With Coherent Gaussian-Process Sampling](https://arxiv.org/abs/2612.02311)，Nobuaki Aoki、Hojin Lee、Stefan Sosnowski、Sandra Hirche | 2026-12-01 v1，arXiv 预印本 | 用高斯过程学习地形相关的动力学残差，并在同一条 MPPI 预测轨迹中复用采样得到的残差函数；对整条轨迹的障碍净距风险使用 CVaR 等指标。可用于设计持续漂移与独立扰动的对照测试。 | [原文消融](https://arxiv.org/html/2612.02311v1#S5.SS2)在相同 CVaR 设置和配对场景下，相干采样与逐步独立采样分别有 130/180 和 118/180 次无碰撞到达，各有 2 次碰撞；改善主要来自更少因找不到无碰撞动作而终止的试验。仅越野车辆仿真，不能当作 Nav2 插件或轮足真机结果。未核实官方实现或代码许可。 |

## 运动控制：四足伺服延迟与估计偏差（核验 2026-12-03）

| 工作 / 作者 | 论文日期 / 状态 | 核心思路与适用方向 | 官方代码、许可与验证边界 |
|---|---|---|---|
| [Diagnosing and Characterizing Actuator Latency and Estimation Mismatch in Low-Cost Servo-Actuated Quadruped Locomotion](https://arxiv.org/abs/2612.01882)，Chaitanya Parate、Akash Kumar、Jagadeesh Kadiyam | 2026-12-01 v1，arXiv 预印本 | 按策略实际读取观测的时刻计算关节估计误差，并把策略请求、限幅后的伺服指令和实际关节反馈分开分析。适合作为仿真策略上机前的诊断参考。 | [原文](https://arxiv.org/html/2612.01882v1)在 ROSpug 台架上观察到新估计器误差下降，但 4 个种子共 36 次真机行走未检出明确收益；后腿 PWM 限幅削弱了策略输出的平滑化效果。结果不代表其他电机或总线；未核实官方实现或代码许可。 |

仅新增研究索引和来源链接，不增加安装清单。

## 视觉惯性稠密重建与机器人操作（核验 2026-12-04）

| 工作 / 作者 | 论文日期 / 状态 | 核心思路与适用方向 | 官方代码、许可与验证边界 |
|---|---|---|---|
| [VIStream: Visual-Inertial Fusion with Streaming 3D Model for Robust Tracking and Dense Reconstruction](https://arxiv.org/abs/2612.04142)，Yuantai Zhang、Artem Voronov、Hongjia Zhai、Xingxing Zuo | 2026-12-02 v1，arXiv 预印本 | 在统一因子图中融合流式 3D 模型输出和视觉惯性估计；共享几何对齐与逐帧深度尺度用于吸收预测漂移，输出具备公制尺度的稠密重建。 | 作者报告 Oxford Spires 10 cm 阈值下重建 F1 从 0.16 到 0.45。[项目页](https://rcl-robotics.github.io/VIStream/)可访问，论文说明源码将发布，本轮未核实公开实现或代码许可；不是 LiDAR 里程计基线。 |
| [Neso: Unlocking Robot-Use Capability in LLMs Efficiently via Reinforcement Learning](https://arxiv.org/abs/2612.02557)，Kehan Li、Kun Xiang、Zesen Cheng 等 | 2026-12-01 v1，arXiv 预印本 | 从指令、RGB 和机器人状态生成末端控制指令并利用反馈闭环执行；27B 在仿真中通过强化学习后训练，4B 从成功轨迹蒸馏后继续强化学习。 | [官方仓库](https://github.com/molinx-ai/Neso)提供推理与评估实现，仓库代码许可未核实；[4B](https://huggingface.co/molinx-ai/Neso-4B)和[27B](https://huggingface.co/molinx-ai/Neso-27B)公开权重均标 Apache-2.0。论文的 27B 在四项 OpenArm 真机任务合计成功 12/40；不是 B601 或 4B 真机结果，本目录未运行。 |

仅新增链接和说明，不增加安装清单。

## 轻量激光惯性里程计、社交导航与 VLA 预警（核验 2026-12-05）

| 工作 / 作者 | 论文日期 / 状态 | 核心思路与适用方向 | 官方代码、许可与验证边界 |
|---|---|---|---|
| [Super-LIO](https://arxiv.org/abs/2509.05723)，Liansheng Wang 等 | 2025-09-06 v1，2025-12-26 v2；IEEE RA-L 2026，本轮补录 | OctVox 与局部邻域搜索，适合做资源受限 LiDAR/IMU 里程计对照。建议同包比较轨迹误差、每扫描处理延时及峰值内存，区分建图与先验地图重定位。 | [官方实现](https://github.com/Liansheng-Wang/Super-LIO)，GPL-3.0，提供 ROS 1/2 分支；上游有 ARM 实验，但非 S100 或 MID-360L 实测。 |
| [RoboLINE: Learning Interaction-Aware Navigation from Egocentric Human Videos](https://arxiv.org/abs/2612.06297)，Mingfei Chen 等 | 2026-12-03 v1，arXiv 预印本 | 从第一视角视频和空间音频学习朝向说话者，并在规划中处理限时转头指令；在重建场景中做仿真后训练。 | [官方项目页](https://research.nvidia.com/labs/amri/projects/RoboLINE/)提供演示；作者在 Social-MP3D 零样本仿真报告加入转头要求后成功率 53.47% → 52.08%。G1 展示为仿真，不是真机证据；未核实公开实现或代码许可。 |
| [Introspective Features for Failure Prediction in Vision-Language-Action Models](https://arxiv.org/abs/2612.06308)，Ziyao Shangguan、Ann Song、Tesca Fitzgerald | 2026-12-03 v1，arXiv 预印本 | WAIT 从注意力、隐状态及其时序关系构造失败预测特征，以回合结果监督预警；适合研究任务不重叠的评估。 | 评估覆盖三类 VLA 与 LIBERO 仿真。作者在目标回合误报率 10% 的阈值下，对正确检出的失败回合首次预警平均出现在进度 13.0%–13.6%；不等于所有失败均检出或真机安全保证。未核实公开实现或代码许可。 |

## 退化场景里程计与四足执行感知导航（核验 2026-12-06）

| 工作 / 作者 | 论文日期 / 状态 | 核心思路与适用方向 | 官方代码、许可与验证边界 |
|---|---|---|---|
| [TRaIL-Odom](https://arxiv.org/abs/2609.03561)，Chiyun Noh 等 | 2026-09-03 v1；作者标注 IEEE RA-L 2026 接收，本轮补录 | 连续时间 B 样条融合异步雷达、IMU 和 LiDAR；按 LiDAR 退化方向重加权 Doppler 观测。 | [ROS 2 实现](https://github.com/ChiyunNoh/TRaIL-Odom)为 MIT；[项目数据入口](https://chiyunnoh.github.io/TRaIL-Odom/#dataset)列出 6 段 ANYmal/Boxi 实测与全站仪棱镜位置参考。可选 Airfield1 作对照、BikeTunnel2 作退化压力场景；作者表中 FAST-LIO2 ATE 分别为 0.681 m 和 66.072 m。评估应对齐棱镜参考点和时间；未下载数据、核实数据许可或复跑。 |
| [Learning Visual Navigation Policies through Differentiable Motion Prediction](https://arxiv.org/abs/2612.04842)，Longrui Yang 等 | 2026-12-03 v1，arXiv 预印本 | 用记录的底盘执行响应学习可微预测器，冻结后训练深度视觉 PointGoal 策略，显式考虑命令与实际运动的差异。 | [论文](https://arxiv.org/html/2612.04842v1#S4.SS5)的困难仿真组（750 个配对回合）中，目标区域内比例从 92.93% 到 95.20%，碰撞回合从 41 到 31；另有 Go2 + Jetson Orin NX 的 4 次真机记录。输出仅为前向速度与偏航角速度，未验证横移或轮步切换；未核实公开实现或代码许可。 |

## 自研平台运动迁移与 LiDAR 回环（核验 2026-12-07）

| 工作 / 作者 | 论文日期 / 状态 | 核心思路与适用方向 | 官方代码、许可与验证边界 |
|---|---|---|---|
| [What Matters for Sim-to-Real Locomotion on Your Newly Built Humanoid](https://arxiv.org/abs/2612.03747)，Ariel Bowen Hu 等 | 2026-12-02 v1，arXiv 预印本；作者标注已投稿 RA-L | 在自研 Asimov 1 上先对齐并联关节传动、IMU 所在连杆和控制时序，再根据测量设置随机化。 | [Cyclotron](https://github.com/menloresearch/cyclotron)提供 BSD-3-Clause 训练评估代码。[论文](https://arxiv.org/html/2612.03747v1)报告同一策略在 3 台独立组装的同型人形上无需逐台调参；悬挂测得约 13 ms 的命令到运动起始延时不含无线链路，不能直接作为其他机器的延时配置。 |
| [Efficiently Closing Loops in LiDAR-Based SLAM Using Point Cloud Density Maps](https://arxiv.org/abs/2501.07399)，Saurabh Gupta 等 | 2025-01-13 v1，2026-04-22 v2；作者仓库标注 IJRR 2026，本轮补录 | 地面对齐后将局部点云投影成保留密度信息的俯视图，以 ORB 检索并抑制重复结构造成的混淆。 | [MapClosures](https://github.com/PRBonn/MapClosures)为 MIT，提供 C++、Python 与可选位姿图优化。比较时固定里程计和关键帧，分别报告正确回环、误回环、地图变化；未验证 MID-360L 或与 SC-PGO 的接口。 |

## 非完整约束路径规划与世界动作模型（核验 2026-12-08）

| 工作 / 作者 | 论文日期 / 状态 | 核心思路与适用方向 | 官方代码、许可与验证边界 |
|---|---|---|---|
| [Kinematically Constrained Marching](https://arxiv.org/abs/2612.07939)，Ibrahim Ibrahim、Wilm Decré、Jan Swevers | 2026-12-04 v1；arXiv 12-07 公告；IEEE T-RO 2026 接收稿 | 在二维栅格上按可见性传播 Reeds–Shepp 距离，使用连续航向和运动原语生成局部最优路径。 | [C++20 实现](https://github.com/IbrahimSquared/reeds-shepp-marching)为 Apache-2.0；主分支加入几何碰撞检查，与[论文原版](https://github.com/IbrahimSquared/reeds-shepp-marching/tree/8a41670a873f9b4abbfd707dca9283d37fa185ba)不同。与 Smac Hybrid 比较需固定起终位姿、转弯半径及碰撞判定；点机器人结果不等于车体安全，也不覆盖全向运动。 |
| [A Simple World Action Model](https://arxiv.org/abs/2612.07966)，Haodong Li 等 | 2026-12-04 v1；arXiv 12-07 公告，预印本 | FAR 冻结预训练视觉编码器，以 L1 监督单次前向预测动作块，不在推理中预测未来画面。 | [论文](https://arxiv.org/html/2612.07966v1)的 Unitree G1 移动杯抓取实验中，传送带速度 6 cm/s 时 I-JEPA 版本为 12/20，两项对照各 0/20；这不是 B601 结果，也不是未见任务泛化证据。未核实公开训练实现或权重许可。 |

## 后续分类与纳入标准

- 扩展方向：VLN、VLA、世界模型、导航规划、定位、运动控制；默认只加官方链接及说明，保留代码/模型/数据许可边界。
- SLAM 方向：LiDAR / LiDAR-inertial、visual / visual-inertial、RGB-D、multi-sensor、
  dense / neural / Gaussian mapping、multi-agent、loop closure / relocalization。
  无已核实条目的方向暂不创建空表，也不把视觉论文误归入 LiDAR 类。
- 每项至少保留论文或官方来源、传感器/任务类别、论文日期、官方代码链接与发布状态、核验日期。
- 有正式源码、可识别分支和安装说明后，再按官方 ROS1 / ROS2 支持或 standalone 分类。
  新 workspace 项目需对应 manifest，并注明依赖、构建模式和许可限制。
- 仅公告、占位仓库、许可不明和社区移植先追踪；不宣称可复现、不伪造 exact lock。
- 按论文标识和官方仓库去重；版本更新修改原条目，不重复加入。
- 每轮修改后运行 `bash tests/smoke.sh`；它只验证目录和管理脚本，不编译或运行上游算法。

## 作物行语义建图与四足视觉导航（核验 2026-12-09）

| 工作 / 作者 | 论文日期 / 状态 | 核心思路与适用方向 | 官方代码、许可与验证边界 |
|---|---|---|---|
| [SANA-map：From Words to Rows](https://arxiv.org/abs/2612.11650)，Travimadox Webb 等 | SATNAC 2026 会议论文；arXiv 2026-12-07 v1，12-08 公布 | 用文本提示分割植物，将 RGB-D 与位姿融合为米制俯视语义图；可在固定轨迹下评估作物行距和位姿漂移对地图的影响。 | [作者代码](https://github.com/Travimadox/SANA-map)为 [MIT](https://github.com/Travimadox/SANA-map/blob/main/LICENSE)，公开版不含导航策略或评估代码。[项目页](https://travimadox.github.io/sana-map-page/)报告：室内成功恢复 12/15 次，成功子集行间距 MAE 为 0.062 m；室外位姿连贯的 3/5 次报告床内间距 MAE 为 0.134 m。两者口径不同，不是全试次精度。 |
| [GEAR-Nav](https://arxiv.org/abs/2612.11564)，Yohan Abeysinghe 等 | 2026-12-07 v1，12-08 公布；arXiv 预印本 | 用第一视角视频离线重建几何，监督模型迭代修正局部路点；推理用 RGB 图像和目标，不需要重建同一张距离场。 | 未核实作者公开代码。[论文](https://arxiv.org/html/2612.11564v1)报告四足真机在无接触、无安全干预下到达 52/60，VEGA 为 54/60；GEAR-Nav 有 4 次接触或干预。三个场景分别使用语言、路点和目标图像，不能合并解读为纯语言导航成功率；未验证轮足双模或 Nav2 接入。 |

## 极低照度 SLAM 与端侧 VLA 闭环评估（核验 2026-12-10）

| 工作 / 作者 | 论文日期 / 状态 | 核心思路与适用方向 | 官方代码、许可与验证边界 |
|---|---|---|---|
| [AERIS-SLAM](https://arxiv.org/abs/2612.13533)，Nathan Shankar 等 | 2026-12-08 v1，12-09 公布；arXiv 预印本 | 抑制主动红外投影点，改跟踪深度场景边界，辨别低照下的假静止。 | 未核实公开实现。[论文](https://arxiv.org/html/2612.13533v1)在 6 段有 Vicon 真值的室内记录报告刚体对齐 ATE 0.033–0.120 m；原版 ORB-SLAM3 在该输入上仍报告跟踪，却只估出 0.18–0.45 m 位移，实际路径为 7.9–26.4 m。是特定主动红外配置的证据，不是 G33L 或 LiDAR 验证。 |
| [VLA-HIL](https://arxiv.org/abs/2612.13613)，Chen Wu 等 | 2026-12-08 v1，12-09 公布；arXiv 预印本 | Jetson Orin NX 真板运行 SmolVLA，Isaac Sim 执行抓取和推物，闭环记录推理延时、能耗、任务成功与碰撞。 | [论文](https://arxiv.org/html/2612.13613v1)给出匿名代码入口，本次访问返回 HTTP 401，未核实代码与许可，暂仅追踪。实体是计算板，机器人和接触仍在仿真；并非 B601 抓取或 S100 推理证据。 |

## 跨传感器语义感知与农业视角选择（核验 2026-12-11）

| 工作 / 作者 | 论文日期 / 状态 | 核心思路与适用方向 | 官方代码、许可与验证边界 |
|---|---|---|---|
| [Learn from Color, Deploy without it](https://arxiv.org/abs/2612.14063)，Shenbagaraj Kannapiran 等 | 2026-12-08 v1，12-10 公布；arXiv 预印本 | 训练阶段用彩色 LiDAR 生成伪标签和语言对齐特征；部署仅用距离、反射率及扫描束标定对文本查询输出点云掩膜。 | [作者仓库](https://github.com/k-shenbagaraj/learn-from-color)提供 Ouster 录包和 ROS 2 Jazzy 推理，不含训练代码。本次未找到代码许可证，暂不作为可复用开源实现；数据和权重另核。论文跨数据集 mIoU 对应共享五类，不代表任意提示效果。未核实 Livox MID-360L 兼容；语义分割不提供里程计或避障保证。 |
| [Geometry-Aware 3D Scene Graphs](https://arxiv.org/abs/2612.15420)，Aurora Rossi 等 | 2026-12-09 v1，12-10 公布；arXiv 预印本 | 用与重力对齐的果实局部几何给遮挡叶片排序，以选择下一个观测视角。 | 未核实官方代码。[论文](https://arxiv.org/html/2612.15420v1)在真实番茄扫描的离线遮挡叶片排序报告 NDCG@3 为 0.939；另在 160 个合成场景按真值器官实例评估，三次选择后约 96.9% 果实找到低于 20% 遮挡的视角。后者不是温室真机巡检或采摘成功率。 |

## 回环后地图修正／高度图运控／学习动力学（核验 2026-12-12）

| 工作 | 论文日期 / 出处 | 分类与核心思路 | 代码与验证边界 |
|---|---|---|---|
| [WarpVox](https://arxiv.org/abs/2612.16897)，Jixian Tang 等 | 2026-12-10 v1，12-11 公布；arXiv 标注 IEEE RA-L 已接收 | 使用已修正的关键帧位姿变形当前表面，再重建可继续融合的 Voxblox TSDF，不全量重放。 | [官方仓库](https://github.com/giltchcity/WarpVox)仅 README，待发布代码。[论文](https://arxiv.org/html/2612.16897v1)在 Kimera-Multi 和 KITTI 的 51 次回环中报告数据集平均 F@25 与全量重融合相差不超过 0.32 个百分点；48 倍平均更新时间加速限 RGB-D 序列。面向静态场景，不负责回环检测，表面指标不替代自由空间或导航验证。 |
| [BriLL](https://arxiv.org/abs/2612.16671)，Yiwen Wang 等 | 2026-12-10 v1，12-11 公布；arXiv 预印本 | 将 FAST-LIO2 去畸变点云以 10 Hz 融合，按当前位姿以 100 Hz 生成局部高度图；去均值抑制统一高度偏差，结合本体感觉训练运控策略。 | 未核实官方代码。[论文](https://arxiv.org/html/2612.16671v1)的 DR02 人形真机实验中，0.5 m 平台成功 18/20，关闭高频更新时 16/20。100 Hz 指地图重新对齐更新，不是 LiDAR 新观测频率；不是轮足真机或 MID-360L 验证。 |
| [FACT](https://arxiv.org/abs/2612.17272)，Apurba Bose 等 | 2026-12-10 v1，12-11 公布；arXiv 预印本 | 用一段可信的目标平台轨迹识别与目标动力学不一致的训练日志，筛选后重训 MPPI 使用的模型。 | [作者仓库](https://github.com/soovadeep/few-crash-curation)有实验源码与结果，未找到本仓库代码许可证；仅研究追踪。NeuroBEM 日志拟合的仿真螺旋桨故障案例中，碰撞率由 98.9% 降到 3.1%；真实 Crazyflie 日志的电池故障案例中，单靠筛选无效。闭环测试均为仿真，不是 Nav2 MPPI 插件或真机安全验证。 |

## 轮足故障恢复／跨本体运动跟踪（核验 2026-12-13）

| 工作 | 论文日期 / 出处 | 分类与核心思路 | 代码与验证边界 |
|---|---|---|---|
| [ReLimb](https://arxiv.org/abs/2612.08960)，Zong Chen 等 | 2026-12-05 v1；早期预印本，本轮补录 | 用带在线标志的电机反馈及最近 0.1 s 本体感知驱动单一轮足策略；左右镜像约束用于把单侧训练推广到另一侧。 | 未核实官方代码。[论文](https://arxiv.org/html/2612.08960v1)报告单台轮足平台 22 次特定真机故障试验均未跌倒，验证的是受测条件下的前后移动，不是横移、常态双模切换或通用安全保证；依赖电机在线标志，不等于能识别仍在线但反馈陈旧的关节。 |
| [CanonMimic](https://arxiv.org/abs/2612.17317)，Gaoxiang Zhao 等 | 2026-12-10 v1，12-11 公布；arXiv 预印本 | 先统一动作尺度、参考坐标系与默认姿态的表达，再让带形态条件的运动跟踪策略学习连杆、质量、驱动等物理差异。 | [项目页](https://canonmimic.github.io/)有浏览器演示，标注代码待发布。[论文](https://arxiv.org/html/2612.17317v1)在 16 个训练未见的人形模型上报告 94.4% 跟踪成功率，同训练本体的基线为 69.9%；16 个模型中 8 个用于训练方案选择，另 8 个未用于方法开发。全部为仿真，不是 16 台真机或轮足迁移验证。 |

两项是研究入口，不新增 workspace manifest。迁移别的底盘参数时，可借鉴先对齐信号语义、单位和坐标系，再比较物理限值与训练效果的顺序；不能直接套用论文结论。

## 轮足横移、端侧语义感知与农业建图（核验 2026-12-22）

| 工作 | 日期 / 状态 | 核心贡献 | 代码与证据边界 |
|---|---|---|---|
| [FLORES](https://doi.org/10.1109/LRA.2026.3688384)，Zhicheng Song 等 | IEEE RA-L 2026；补录，不是当日发布 | 轮足四足借助前髋偏航改变轮向，作者真机侧向实验的指令为 0.5 m/s，前轮滚动、后腿迈步。[作者稿](https://arxiv.org/html/2507.22345v1) | [作者仓库](https://github.com/ZhichengSong6/FLORES)有训练配置、控制示例和机械资料，项目许可证未核实；仅作研究入口。固定路径 PID 示例不等于 Nav2 部署，也不是低速纯步行横移验证。 |
| [SCOUT](https://arxiv.org/html/2612.18078v1) | 2026-12-11 v1；arXiv 预印本 | 分开评估开放词汇检测质量、端侧部署和闭环行为。作者在 Jetson Orin Nano 上的 YOLO-World-S FP16 达到 6.67 Hz、p95 136.9 ms；FP32 的 p95 更低，但有效更新频率约 3.79 Hz。 | 未核实完整官方实现或许可证。FP16 在作者受控 AgileX LIMO 真机试验中成功 11/20；满足感知频率门槛不等于导航可靠，也不是轮足平台结果。 |
| [Go2 Edu 葡萄园 LiDAR–RGB 走廊感知](https://www.mdpi.com/2079-9292/15/24/5962) | 2026-12-18；期刊论文 | 用遥控采集与离线回放做彩色重建及走廊几何估计。配对帧保留 839/1,676，保留帧中 802/839 通过几何门槛；一帧通过时仍比人工标注偏 −30.6°。 | 标注出自同一传感器数据和累计地图，不是独立真值；未验证闭环自主导航或板载实时性。数据需向作者索取，未核实公开代码或数据下载。 |

## 执行反馈 VLN、导航基准与地形规划（核验 2026-12-23）

| 工作 | 日期 / 状态 | 核心贡献 | 代码与证据边界 |
|---|---|---|---|
| [Canvas-VLN](https://arxiv.org/abs/2612.29957)，Hansheng Liang 等 | 2026-12-18 v1；arXiv 预印本 | 将实际执行轨迹估计重投影到历史图像供后续语言导航决策；[匹配 RxR-CE 可达子集实验](https://arxiv.org/html/2612.29957v1#A2)中，缩短名义前进段 1.0→0.5 m，成功率 56.61%→62.24%，平均每集策略调用 32.93→59.93 次。 | [作者代码 MIT](https://github.com/Haidarshow/Canvas-VLN)，模型权重与 ROS 部署未核实。作者差速平台真实实验 31/48，判据为停在目标 3 m 内且目标可见，不是精确到达或侧移证据。 |
| [Nav2 vs Alpamayo 室内导航基准](https://arxiv.org/abs/2612.31680)，Pablo Valle 等 | 2026-12-18 v1；arXiv 预印本；复现仓库近期更新 | 对比模块化导航与视觉语言动作策略；同一默认相机 Go2 仿真 60 例，Nav2 50/60、Alpamayo 3/60、Alpamayo 加反应式避障 3/60 通过静止到达（0.60 m 内、至少 3 秒）、无障碍接触且不进入禁区的判据。 | [复现资料 MIT](https://github.com/pablovalle/nav2-vs-alpamayo)（外部组件及模型另核）；[数据字典](https://github.com/pablovalle/nav2-vs-alpamayo/blob/dad8fff63b9ab7f739fd9efc4eaeb5b687d31e98/data/DATA_DICTIONARY.md)列 540 条 10 Hz 归档轨迹约 22.67 MB，可先离线分析无需 GPU；G1 benchmark 相机实际 512×512 而非论文所列 720×720。Go2 基线 Point-LIO、AMCL、NavFn、RPP，并非 MPPI Omni；Alpamayo 使用地图导出的路线提示。全是作者仿真，不代表所有避障配置或实体平台。 |
| [TerraPlan](https://arxiv.org/abs/2612.34900)，Zhenfeng Gan 等 | 2026-12-21 v1，12-22 公布；arXiv 预印本 | 从经历学习地形通行成本，保留坡度信息并根据探测结果重新规划。作者在用于模型选择的 272 个履带车仿真目标上报告 PF-Policy 93.75%、几何规划 87.50%、强化学习 92.28%。 | 未核实官方公开代码或许可；所列 272 目标并非独立盲测，履带策略不等于轮足平台或 Nav2 插件。 |
| [GradPlanner / I2G](https://arxiv.org/abs/2612.31010)，Anton Pollak 等 | 2026-12-18 v1；arXiv 预印本 | 从优化器轨迹学习辅助代价，改善困难地形局部规划；作者展示 ANYmal-D 的 U 形与 S 形两个案例。 | [作者项目页](https://acpoll.github.io/research/learning-based-cost-functions/)标注代码待发布，报告 Orin 上约 0.45 Hz，对比该研究的 MPPI 约 0.7 Hz；不是 Nav2 实时频率或轮足性能保证。 |

## IMU 学习、LiDAR 数据修正、共享语义导航与机械臂动力学（核验 2026-12-24）

| 工作 / 作者 | 论文日期 / 状态 | 核心思路与适用方向 | 官方代码、许可与验证边界 |
|---|---|---|---|
| [KISS-IMU: Self-supervised Inertial Odometry with Motion-balanced Learning and Uncertainty-aware Inference](https://arxiv.org/abs/2603.06205)，Jiwon Choi 等 | 2026-03-06 v1，作者标注 ICRA 2026；本次补录 [main 7807066](https://github.com/sparolab/KISS-IMU/tree/7807066b995634da6c7f806dfab4ff8e75b92a31)（2026-11-30） | 以 LiDAR 里程计提供伪标签，自监督去噪 IMU；在线版本按运动分布重权，在轨迹中途接入修正 IMU | [BSD-3-Clause 源码](https://github.com/sparolab/KISS-IMU/blob/7807066b995634da6c7f806dfab4ff8e75b92a31/LICENSE)，原论文复现用 [icra2026](https://github.com/sparolab/KISS-IMU/tree/icra2026) 分支。在线版 README 的 DiTer Forest_new 单序列（310 m、471 s），原始 IMU+PGO 对齐 ATE 0.295 m、按测得训练耗时在 171 s 切换为 0.250 m；复用该序列首 30 s 训练出的 checkpoint 在 30 s 切换为 0.180 m。后者非独立训练或跨场景验证；该次作者测得训练耗时为 141 s，不能忽略。权重及数据许可、MID-360L 接入未核实。 |
| [The Bend Is in the Data: Apparent Beam Elevation Offsets in Six Public LiDAR Datasets, Estimated from Gravity](https://arxiv.org/abs/2612.28101v3)，Jose Luis Blanco-Claraco | 2026-12-17 v1，2026-12-21 v3，arXiv 预印本 | 将旋转式 LiDAR 仰角偏置作为数据侧误差，用重力约束估计校正量；相同修正点云可供不同 LIO 对照回放 | [MOLAorg/lidar_bag_correction](https://github.com/MOLAorg/lidar_bag_correction) 的 [5477b6d](https://github.com/MOLAorg/lidar_bag_correction/tree/5477b6d237aeffd925c36606fc6f442d14df25e8)（12-06）为 BSD-3-Clause，输出独立 bag 副本保留消息时间；只修仰角，不修整套时空标定。作者在有水平参考的留出序列上改善 116/118 方法-序列的弯曲；119 对的绝对位置误差有 90 对降幅超过 3%、9 对升幅超过 3%；其中 FoMo 的 GNSS 参考精度未知，同一序列的多方法对照不独立。不能将数据集偏置直接套用到非重复扫描 MID-360L。 |
| [SemBridge: Shared Semantic Mapping for Navigation across Heterogeneous Robots](https://arxiv.org/abs/2612.22314)，Yaxuan Wang 等 | 2026-12-14 v1，arXiv 预印本 | 共享语义地点、地标与拓扑关系，接收机器人以自身观测重规划，不直接重放源机器人控制 | [原文](https://arxiv.org/html/2612.22314v1)报告 100 次模拟救援中 SemBridge 80 次成功、Segment-Based 48 次；G1→Go2 办公室路径复用是独立初步真机实验，不是同组成功率。[作者匿名代码入口](https://anonymous.4open.science/r/Crist)未核实文件树及许可，只追踪论文。共享地标在接收端仍须检查地图版本、局部障碍和实际通行情况，不代表已实现多机路权。 |
| [RAC-Nav: Benchmarking and Improving Social Robot Navigation in Dynamic Human Environments](https://arxiv.org/abs/2612.28726)，Mengyang Li 等 | 2026-12-17 v1，arXiv 预印本 | 将到达、无接触和规则遵从分开评估，异步缓冲与预测守卫处理云端推理延迟 | 作者的 Astra 配对基准中，阻塞执行在暂停仿真时的无接触到达率为 17.2%，实时运行时 6.3%；异步缓冲加守卫的实时结果为 32.8%。不是 M20 真机结果。作者[项目页](https://rac-nav.github.io/)本轮未能核实代码及许可；仅论文追踪。闭环仿真应在注入延迟时继续步进，暂停仿真单独作为对照。 |
| [reBot-DM Parameter Identification & Dynamics Control](https://wiki.seeedstudio.com/rebot_arm_b601_dm_parameter_identification/)，Seeed Studio 工程文档 | 官方 Wiki 标记 2026-12-20 更新，非论文 | B601-DM 静态与两阶段动力学辨识、重力补偿、轨迹前馈和物理可行 URDF 导出，适合运控建模研究 | [文档关联实现](https://github.com/hopcan/Parameter-Identification)含静态、动态源码，仓库许可未核实，暂作工程资料链接，不加入安装清单。先离线核查轨迹、关节 ID/正方向/限位及时间戳；硬件采集、重力补偿与返零行为涉及真实运动，须独立安全验收。未下载权重、采集数据或试运行。 |

本轮仅核验链接、源码目录与作者说明；不复制源码、不训练、不操作或评测真机。MOLA 工具是数据处理配套，不是新增 SLAM 算法；KISS-IMU 当前主分支与论文版要分开评估。

## 多机器人 SLAM、轮足控制、世界动作模型与验证基准（核验 2026-12-28）

本轮补更 12 月 24 日之后漏掉的维护。下列既有 12 月 25 日 arXiv 新列表文章，也有此前发表但未收录的可复用资料；数据集及工程基准不是独立算法。

| 工作 / 作者 | 论文日期 / 状态 | 核心思路与适用方向 | 官方代码、许可与验证边界 |
|---|---|---|---|
| [NeuROAM: A Dataset for Large-Scale, Heterogeneous, Multi-Robot SLAM with Real Communication Measurements](https://arxiv.org/abs/2612.40204)，Aniket Gupta 等 | 2026-12-24 v1，12-25 列出；arXiv 预印本 | 五种机器人同步采集，67 序列、12.7 km、14 层、28 次电梯；8 种单机 SLAM 与 2 种协作 SLAM 对照，检验跨楼层误回环、通信退化。 | [作者项目页](https://neufieldrobotics.github.io/NeuROAM/)、[数据 CC BY 4.0](https://huggingface.co/datasets/NEUFR/NeuROAM)、[采集驱动/文档](https://github.com/neufieldrobotics/NeuROAM)。并非新 SLAM 算法。全量 1.74 TB；先下载不含 MCAP 的索引、标定与参考轨迹（作者示例 P2 约 8 MB），核查真值建图来源和共同时钟；传感器 header 与 MCAP 接收时间不同，无 header 的无线电报告用 MCAP 时间。无线电记录缺失不是已确认断连，Ouster IMU 真值坐标系不是 MID-360L/外部 IMU。 |
| [LiZARD](https://arxiv.org/abs/2612.39901)，Matthew McDermott | 2026-12-23 v1，12-25 列出；arXiv 预印本 | 以非雕刻无符号距离先验与局部概率场表示薄表面、植被及回波缺失；子图可随回环位姿更新，适合结构化与非结构化场景隐式重建比较。 | 作者[代码链接](https://github.com/mcdermatt/LiZARD)本轮无法公开读取，许可未核实。论文报告 5 个真实场景重建结果，相比所选多模态基线地图小 4.4–13.7 倍、训练快 11.8–47.0 倍；不是完整定位、实时 Nav2 或 M20 实测。仅论文追踪。 |
| [SwiftRTC](https://arxiv.org/abs/2612.39884)，Jiaming Tan 等 | 2026-12-23 v1，12-25 列出；arXiv 预印本 | 加速世界动作模型推理时的实时分块控制，通过冻结与动作无关的上下文及跨步骤重叠，避免重新训练。 | [作者正文](https://arxiv.org/html/2612.39884v1)在 RTX PRO 6000 与 H800 的四种模型报告相对 CUDA Graph 优化 RTC 1.71–2.40 倍加速；AgileX PiPER 双臂 30 Hz 传送带抓取 86.7%，相同 checkpoint 普通异步 53.3%、推理时 RTC 13.3%。这是作者硬件及任务结果，不代表 B601-DM 或边缘 GPU；完整公开代码/许可未核实，仅论文追踪。 |
| [BENI Parkour](https://arxiv.org/abs/2612.19655)，Xuerui Wang、Bingyixuan Dong | 2026-12-12 v1；补录 | 用深度与本体状态驱动轮足机器人高层技能选择，低层跳跃与爬行策略冻结。 | [公开源码/策略](https://github.com/Xuerui-Wang-oss/BENI_PARKOUR)，[版本说明](https://github.com/Xuerui-Wang-oss/BENI_PARKOUR/blob/03e832f2ce68d75ccad7422d09a95e52b67d19c9/README.md)。代码 MIT，权重/依赖另核。54/80 为 16 条道路各 5 集，布局未训练但参与 checkpoint 选择；需另留未参与选模的验收集。作者仿真，不是实体轮足过障或横移验证。 |
| [Navigate By Abstraction](https://arxiv.org/abs/2612.19473)，Yuanjie Lu 等 | 2026-12-11 v1；补录 | 根据地形及步态预测全身位姿和关节，再选择高风险连杆进行碰撞检查；适合窄通道粗糙地形研究。 | [论文 Table II](https://arxiv.org/html/2612.19473v1#S5.T2)在两种 Go2 策略上共 7/8 初步真机到达，两个基线各 0/4；55% 碰撞率降幅是仿真，21% 是实机开环位置预测改善。作者网站代码按钮未开放，未核实实现/许可；非 M20 或通用安全验证。 |
| [SJTU 轮足 SLAM 数据](https://zhanghan-tc.github.io/legged_wheel_dataset/) / [地形建模 LIO 论文](https://doi.org/10.1109/JSEN.2026.3760793)，Shen 等 | 2026-12-14 实验室发布论文消息；配套数据补录 | 8 个阶梯、人工坡地及其他场景序列，含明确命名的 DeepRobotics Lynx M20 Half-Stair Stress Test。 | 数据页 CC BY 4.0；M20 半阶梯为不同前向 LiDAR 配置、无 RTK 真值，只适合定性地图/跟踪连续性，不能报告 ATE/RPE。其他平台的 LiDAR 坐标轴文字描述可能产生反射，须核验外参及左右地标。完整代码与许可未核实；未下载 bag。 |
| [Open Navigation Robotics Workload Benchmark](https://open-navigation.github.io/opennav_robotics_workload_benchmark/methodology/) | 2026 年公开基准，非当日新发布 | 单独主机 Gazebo，板卡执行 Nav2、VLM 和模型化驱动负载；15 分钟记录。 | [Apache-2.0 代码及数据](https://github.com/open-navigation/opennav_robotics_workload_benchmark)。警告日志只覆盖超过阈值的事件，若比较规划延迟须记录全部动作请求及结果；分开同运行时与厂商优化路径，不将模拟叉车等同真机或 PPO 吞吐。 |
| [Greenhouse Robotics Benchmark](https://arxiv.org/abs/2602.15162)，University of Almería | 2026 年论文及 v1.2.0 工程基准补录 | Category 3 固定先验地图比较全局规划；Category 2 直接发送参考路径，只能比较控制跟踪。 | [源码 BSD-3-Clause](https://github.com/FerCanAra/robotics_benchmark_greenhouse/tree/v1.2.0)，批量使用模拟定位。复用结果路径时需核验参数/地图/镜像及 run 质量，避免旧结果掩盖新测试；需另算平滑后的扫掠足迹与通行间隙。 |
| [AGHRI](https://doi.org/10.24385/lincoln.32982638)，University of Lincoln | 2024 采集、公开数据及工具补录 | 标准 MID-360、ZED 与鱼眼记录农业人员遮挡，支持 2D/3D 感知比较。 | [公开基准 Apache-2.0](https://github.com/LCAS/AGHRI-dataset-benchmark)、[转换工具 MIT](https://github.com/LCAS/AGHRI-dataset-tools)、[数据 CC BY 4.0](https://agri-opencore.org/software-stacks/datasets/)。原生记录与 XYZ 视图不可混同；先选单片段，标注独立于推理输入；不是闭环停车能力验证。 |
| [Go2 MID-360 Navigation](https://github.com/max-niuniu/go2-mid360-navigation)，Tianwei Niu | 2026-10 初始公开版本，工程参考补录 | 桌面操作面板、独立 RViz 与建图/定位/导航任务管理。 | [BSD-3-Clause](https://raw.githubusercontent.com/max-niuniu/go2-mid360-navigation/5e45b10a167b9519364279e4ff08ee8516dd571b/LICENSE)；DWB 和平滑器限制 y=0，UI 低速死区可能掩盖真实速度；分离任务取消、最终指令与独立运动反馈。Humble/Gazebo Classic 仿真，未运行。 |

本轮仅核验公开来源及源码/许可入口；未复制、下载数据、训练或运行上游实现，未测试 M20、B601-DM 或其他真机。

## 农业定位、跨会话语义建图与世界动作模型（核验 2026-12-29）

| 工作 / 作者 | 论文 / 版本日期 | 核心思路 | 官方代码、许可与验证边界 |
|---|---|---|---|
| [VineSLAM](https://github.com/INESCTEC/vineslam)，INESC TEC，原论文 [Aguiar 等](https://doi.org/10.1016/j.robot.2021.103725) | 原论文 2021；上游版本记录 v3.0.0 2026-12-11，本轮补录 | 重复作物行中用粒子滤波保持多假设，扫描与关键帧地图配准，SLAM 模式可用 GTSAM 做回环和全局校正。 | [GPL-3.0-or-later](https://github.com/INESCTEC/vineslam/blob/master/LICENSE)，ROS 2 Humble。作者 CitrusFarm VLP-16/轮里程计/IMU 序列 05 的 865m 路径位置 ATE RMSE 0.26m；GNSS 未作输入，RTK 为独立参考，属于作者离线公开数据结果。v2 地图虽能加载，但不能获得完整 v3 scan-to-map 校正。状态 OK/WARN/ERROR 是导航辅助信号，不代替独立定位真值和停车验证。 |
| [Seasoned Place](https://arxiv.org/abs/2612.41439)，Jonguk Cheon、Jeonghwa Heo 等 | 2026-12-24 v1，arXiv 预印本 | 两个真实房间 180 个按时间排序会话、362 个物体，提供 RGB-D、LiDAR、IMU 及跨会话身份、位姿和事件。Preseasoned-SLAM 处理单会话建图和跨会话匹配两个基本任务。 | [论文项目页](https://seasoned-place.github.io/)、[SLAM 代码 MIT](https://github.com/tentothepowerof3/preseasoned_slam)、[评估代码 MIT](https://github.com/JeonghwaHeo/seasoned-place)、[数据 CC BY-NC-SA 4.0](https://huggingface.co/datasets/Y-Jang/seasoned-place)。整包 854 GB，排除评估不用的 SEMI 部分仍约 443 GB；先挑一对会话。作者 LLM 在时间/事件失配条件下用事件信息把变化物体的容器预测准确率从 39.5% 提升至 79.9%，不代表 SLAM 定位精度或导航成功率。公开 SLAM 依赖模型许可独立，作者 12–18 GB 显存，不保证 5070 12GB 适配。 |
| [WAM Beats VLA on Most Tasks in a Controlled Comparison](https://arxiv.org/abs/2612.41454)，Ying Wu 等 | 2026-12-24 v1，arXiv 预印本 | 比较 Wan2.2-TI2V-5B（含冻结文本编码器）与 Qwen3-VL-8B；独立训练相同结构的动作专家，对齐示范与训练日程。 | [MIT 代码](https://github.com/iPPLab/WAM-vs-VLA)，[仿真 checkpoint](https://huggingface.co/ipplab/WAM-vs-VLA)。114 个模拟任务中 W-WAM 胜 62、平 20、负 32；去除未来视频监督后六组设置均落后于 Q-VLA。Franka 干扰组各 120 次，成功率 40% 对 26.67%，是作者特定真机任务，非全部 VLA/WAM 的普适排名；实体策略/示范未发布。 |
| [Motion World Models for Robot Control](https://arxiv.org/abs/2612.41448)，Xiang Li 等 | 2026-12-24 v1，arXiv 预印本 | 从当前 RGB 条件学习未来 RGB、密集运动、相对深度，动作专家直接读取视频模型特征而非在控制时解码视频。 | [项目页](https://lostxine.github.io/MWMs/)、[MIT 代码](https://github.com/LostXine/MWMs)、[CALVIN 权重 MIT](https://huggingface.co/variante/MWMs-CALVIN)。CALVIN ABC→D 的 1000 条五任务链，作者最佳 MWMs-Plus 平均完成 4.74 个任务，最终 checkpoint 跨种子为 4.69±0.06。发布 checkpoint 需旧版 VAE 归一化顺序；缓存与实时文本两种显存/时延计量须分开。作者 A1X/xArm7 演示非发布的 CALVIN 权重或 B601 适配。 |
| [PLATO: A Unified World-State Representation for VLA Perception and Prediction](https://arxiv.org/abs/2612.34276)，Yuyin Yang 等 | 2026-12-21 v1，arXiv 预印本 | 多视角状态 token 用几何、语义和双向动力学监督训练；当前状态作条件、未来离散状态作预测目标，动作分支不能直接读取真实未来。 | [项目页](https://yuyinyang3y.github.io/PLATO/)、[Apache-2.0 代码](https://github.com/yuyinyang3y/PLATO)、[权重入口](https://huggingface.co/yuyinyang3y/PLATO)。作者公开版 Wall-OSS LIBERO-Plus 从 81.25% 提至 88.82%，加连续当前上下文到 89.88%；论文 RoboTwin 的运行 seed 不同于发布权重。离散当前状态的插花实验不在公开版，真机策略和训练数据未发布；不可用未来观测做动作输入。 |

以上均核验公开论文、官方仓库与声明的许可和发布范围，未下载模型/数据、运行算法或测试真实机器人；不新增 manifest。

## 轮足数据、定位建图与交互式机器人代理（核验 2026-12-30）

| 工作 / 作者 | 论文 / 版本日期 | 核心思路 | 官方代码、许可与验证边界 |
|---|---|---|---|
| [SmartPNT-WLR / WLR-LIVO](https://arxiv.org/abs/2612.33859)，Yanlai Yan 等 | 2026-12-21 v1，arXiv 预印本 | DEEP Robotics LYNX M20 Pro、标准 MID-360、双鱼眼、12 腿关节与 4 轮反馈；17 条路线共 12.54 km。利用接触轮速和腿运动学约束 LIVO，并处理落地冲击。 | [作者项目仓库](https://github.com/yanyanlai/WLR-LIVO/tree/b9ea0e876fd040715a38b7a3fd343de898d12616)是静态数据站，不是算法实现；共享网盘文件、许可与下载清单未核实。对齐 ROS 1 数据共 246.70 GB，超 100–200 GB 预算。200 Hz POSMind 室内参考使用独立 RS30 测绘图及扫描匹配/惯性平滑，不是直接真值。作者 17 路线平均对齐 RMSE 降 71.5%，11 条改善；Building 01 图像断档 11.655 s，IMU 传播不等于新鲜融合建图。先核一条楼梯路线、点云绝对纳秒字段、IMU g/m/s²、JointsData 和时钟，分离有效观测时间与结果可用时间。非 MID-360L 或 Orbbec 实测。仅论文/数据追踪。 |
| [Gravity-Anchored Tilt Correction](https://arxiv.org/abs/2612.44508)，Lingtong Zhong 等 | 2026-12-28 v1，arXiv 预印本 | 将输出轨迹的重力锚定与前置 LEVEL 仰角修正分开，利用 IMU 与里程计速度的同时间窗及在线偏差估计抑制高程漂移。 | [论文](https://arxiv.org/html/2612.44508v1)作者 37 路段 161 km 的 FAST-LIO2 累积高程误差均值 81.4→1.36 m，全轨迹对齐后 11.1→0.56 m；内部地图仍倾斜，需用修正轨迹重建。Livox IMU 组启用陀螺仪反而 2.76→5.21 m；不直接迁移到足式/短程场景或 MID-360L，未核实公开实现/许可。 |
| [CRISP-SLAM](https://arxiv.org/abs/2612.44390)，Guoqing Chen 等 | 2026-12-28 v1，arXiv 预印本 | 单目前馈几何先验、多视图旋转共识及因子图联合尺度、内参与旋转偏差；只在回环提供充分信息时更新内参。 | [正文](https://arxiv.org/html/2612.44390v1)作者 KITTI/KITTI-360 回环后平均 RMSE 2.17/8.62 m，无回环为 5.48/17.90 m；实时在线含回环 4.51/15.23 m，不能混用。RTX 4090 27.2 FPS、峰值 6.1 GB，未核实公开代码及许可，非室内/轮足验证。 |
| [SLALOM](https://arxiv.org/abs/2612.42257)，Tom Fischer 等 | 2026-12-25 v1，arXiv 预印本 | RGB 短窗口预测相机位姿、三维物体框和语义特征，以跨窗口物体关联联合优化轨迹与持久地图。 | [项目页](https://fischer-tom.github.io/projects/slalom/)作者 ScanNetV2 100 个测试场景 Sim(3) ATE 10.2 cm、保尺度 SE(3) ATE 16.9 cm；H100 16 FPS。CA-1M 物体 AP15/AP25 20.7/14.2，MapDet3D 使用真值位姿；不是闭环定位导航，代码与许可未核实。 |
| [MimicDuo](https://arxiv.org/abs/2612.45358)，Yufei Jia 等 | 2026-12-28 v1，arXiv 预印本 | 固定 G1 拓扑的可微物理 MotrixGrad，长时域前向筛选失稳状态，短窗口梯度训练策略，不依赖学习世界模型。 | [公开仓库](https://github.com/mimicduo/MimicDuo)使用自定义 [MITNC-1.0](https://raw.githubusercontent.com/mimicduo/MimicDuo/main/LICENSE)，限制特定主体使用，不是标准 MIT/无区别开源许可；引擎含预编译 wheel、数据条款另核，仅研究追踪。作者单 RTX 5090 峰值训练显存 19.1 GiB，约 15.3 min 后三种子在 129,514 个训练库动作的独立模拟评估零标准失败；不是整个未见动作库、真机全量动作或 M20 5070 12GB 结果。 |
| [ApexNav](https://arxiv.org/abs/2504.14478)，Mingjie Zhang 等 | RA-L 2025，ICRA 2026；ROS 2 Jazzy 新分支 2026-12-21 | 目标语义融合及自适应探索，按类别 ObjectNav。 | [Jazzy 固定说明](https://raw.githubusercontent.com/Robotics-STAR-Lab/ApexNav/ca557e100cd85b6602a0a1c48eb0c35c390ae825/README.md)、[Lite 固定说明](https://raw.githubusercontent.com/Robotics-STAR-Lab/ApexNav/1c7e14a65c4d3d731c587b38e039fb92838ba531/README.md)、GPL-3.0。PlanStep 重复请求与缓存、episode/step/传感器时间戳校验适合研究导航回放；默认 28 示例，完整 HM3Dv2 需额外数据授权，真值语义模式不作为实际模型成绩。 |
| [ORA](https://arxiv.org/abs/2612.45193)，Yuanbo Yang 等 | 2026-12-28 v1，arXiv 预印本；v0.1 早期发布补录 | 可编程动作抽象和校准 3D 观测的零样本模型工具循环。 | [Apache-2.0 实现](https://github.com/fast-rua/ORA)，作者 DeepSeek-V4.1-Flash 仿真 LIBERO-Pro 87.5%（800）、RoboTwin 79.6%（235）、RoboDojo 39.9%（198）按决策预算；RoboDojo 在模拟步数限制内仅 10.6%。不同预算不混排。双臂作者演示不是 B601 适配。 |
| [OmniRUA](https://arxiv.org/abs/2612.45239)，Yixiang Zhu 等 | 2026-12-28 v1，arXiv 预印本 | 双语音频桥加早退视觉监听和异步缓存，允许任务中断再规划。 | [Apache-2.0 实现](https://github.com/boss-server-ops/OmniRUA)、[9B 模型卡](https://huggingface.co/heart666888/OmniRUA-9B)。作者 9B RTX 5090 在六个实体桌面任务报告 167/180 成功、发出停臂命令 57–85 ms；只能算作者指令延迟，机械停止需独立测量，不是物理急停保证。9B BF16 约 21.7 GB，未验证 12 GB 卡。 |

本轮为链接和来源核验；无上游下载、训练、运行及真机测试。

## 地图与环境差异、语义建图、策略评分及运控（核验 2026-12-31）

| 工作 / 作者 | 论文 / 版本日期 | 核心思路 | 官方代码、许可与验证边界 |
|---|---|---|---|
| [MapNavBench](https://arxiv.org/abs/2612.45578)，Muxin Zhou、Lechen Zhang、Dezhen Song | 2026-12-28 v1，arXiv 预印本 | 75 张逐级抽象地图、68 个环境及统一 MCP 导航工具；隔离地图表达、位姿信息、通路封闭对导航的影响。 | [MIT 源码](https://github.com/muxin-zhou/MapNavBench/tree/c5b7d04a34471be48db0561e38cf661c4acd8285)、[项目及数据入口](https://muxin-zhou.github.io/MapNavBench/)。作者 1,120 回合主要为参考载体的地图阶梯和封路探针；无位姿 M1/M5 成功率 90%/52%，每步告知位姿 M5 为 98%，不是自主定位成绩。闭门场景仍可能进入死路；区分地图过期和定位失败，不把模拟点载体当作实体轮足。 |
| [SurfInst-GS](https://arxiv.org/abs/2612.45777)，Zhenzhong Cao 等 | 2026-12-29 v1，arXiv 预印本 | RGB-D 表面对齐高斯、12 维实例表示、异步语义关键帧与离线净化，支持多平面编辑。 | [MIT 主仓库](https://github.com/zhenzhongcao/SurfInst-GS/tree/6a2b43cac44e7ed3da77f096227426fdc84d1eb9)，[正文](https://arxiv.org/html/2612.45777v1)表 I：Replica 8 场景 G-102 mIoU 在线 0.2468、离线净化后 0.3219；作者在 RTX 5090 D 的 room0 上在线双进程峰值 15.97 GB。约 30 FPS 建图不等于每帧语义刷新；净化和编辑另耗时。第三方模型、CUDA 子模块许可另核；未本地复现。 |
| [Selection Regret](https://arxiv.org/abs/2612.47170)，Dongda Li、Senem Velipasalar | 2026-12-29 v1，arXiv 预印本 | 以选择后悔值和不确定性审计自动评估器，区分排序一致性、选中策略及实际差距。 | [MIT 代码及派生数据](https://github.com/dongdongbh/selection-regret/tree/c237530f4021dbe6cf63d8a44da1877110c20674)（作者派生数据 CC BY 4.0）。作者 ArmnetBench 对比中相近排序系数的两种评估器选中不同策略，后者低 12.5 成功百分点；不是 PPO 或普适结论。用已有评分 CPU 重算，保留每回合结果和人工参考，重评另需视频与 GPU。 |
| [WoRV-0](https://arxiv.org/abs/2612.47164)，Suhwan Choi 等 | 2026-12-29 v1，技术报告；12-30 推理代码发布 | 单轮文本输出记忆、推理和多关键位姿指令，执行器按计划完成或期限触发下次观测。 | [Apache-2.0 推理和 RoboMME 评估代码](https://github.com/worv-ai/WoRV-0/tree/469e6be1f089e98f646222cebb95abcc3bc0ad90)，[9B 权重](https://huggingface.co/worv-ai/WoRV-0-9B) CC BY-NC 4.0。作者 26k 仿真示范、401 H200 GPU 小时训练，RoboMME 800 回合 93.1% 成功，LIBERO-PRO 8,000 回合 71.5%；非实体 B601 或低层伺服证明。BF16 权重约 18 GB，另需上下文缓存。 |
| [VGN](https://arxiv.org/abs/2612.43132)，Md. Al-Masrur Khan 等 | 2026-12-27 v1，arXiv 预印本 | 以视觉基础模型及经典规划器构造单目可通行性和目标条件代价伪标签，输出图像空间规划表征。 | [公开训练、ROS 1 仿真及 ROS 2 部署仓库](https://github.com/Masrur02/VGN/tree/934f368001c06fb2902db304866832bd9bdeae24)，根许可证未核实，不按开源基线收录。[论文](https://arxiv.org/html/2612.43132v1)作者 Go2 端侧 RGB 到局部路径平均 716.3 ms（1.40 Hz），未显式建模深度、车体轮廓及足端相互作用；不是碰撞安全保证。 |
| [Narua-0](https://arxiv.org/abs/2612.42510)，Xiao Liu 等 | 2026-12-26 v1，技术报告 | 9B VLM 配拓扑记忆、真实错误回放训练与独立 PointGoal 控制器，在语言导航中规划、观测、回溯。 | [作者仓库](https://github.com/Evoverse-Lab/Narua-0)发布路线图仍将代码、权重及训练管线标为待发布；作者 R2R-CE/RxR-CE 模拟成功率 71.5%/73.3%，另有四足定性实机演示，不当作自主导航可运行基线。 |
| [eRFFKooP](https://arxiv.org/abs/2612.46728)，Evelyn D’Elia 等 | 2026-12-29 v1，审稿中预印本 | 等变随机傅里叶特征与闭式 Koopman 近似提供训练特权状态预测，对 actor/critic 引入对称约束。 | [正文](https://arxiv.org/html/2612.46728v1)作者在两种四足、四任务评估，其中一项为 Go2 真机；镜像任务零样本迁移，双足平衡任务相对 Koopman 自编码方法训练时间少 11%。[项目页](https://erffkoop.github.io/)代码入口当前未给出实际仓库；不保证 M20 横移、轮足切换或训练提速。 |
| [InstantWAM](https://arxiv.org/abs/2612.46840)，Guiyi Wu、Siyuan Xu | 2026-12-29 v1，作者标注 ICLR 2027 接收 | 不反复从噪声生成整段轨迹，而把未执行动作后缀带入下一次生成、按观测进行单步修正。 | [正文](https://arxiv.org/html/2612.46840v1)作者平均网络调用 10→1.62，规划调用加速 3.19 倍、按回合规划加速 2.47 倍，RoboTwin 成功率 91.27% 对 10 步 FastWAM 91.83%。不是电机闭环端到端延迟；官方公开代码及许可未核实。 |

**复现及评分补注**：VineSLAM 的 [06_14B_Jackal 公共数据回放脚本](https://github.com/INESCTEC/vineslam/blob/9d6667d925af1188050d65affcaee0b5903915dc/benchmarks/README.md)在 12-29 核验的 release 快照之后加入；用一致的 checkout 与安装 overlay，按[数据清单](https://github.com/UCR-Robotics/Citrus-Farm-Dataset/blob/main/dataset_file_list.yaml)仅选 base bag、odom bag 与 RTK CSV。保持 GNSS 禁用，RTK 天线位置评分独立；[上游 coverage](https://github.com/INESCTEC/vineslam/blob/9d6667d925af1188050d65affcaee0b5903915dc/benchmarks/evaluate.py#L158-L189)是首末估计覆盖范围，不限制内部插值间隔。另报带最大插值间隔的全参考覆盖率和最长位姿间隔。ApexNav Jazzy 的[轨迹接口](https://github.com/Robotics-STAR-Lab/ApexNav/blob/ca557e100cd85b6602a0a1c48eb0c35c390ae825/src/planner/trajectory_manager/src/traj_server.cpp#L337-L348)固定 linear.y 为零，不能作为横移验证基线。

**轮足评分参考（补录旧源码）**：[Go2-W goal driving 示例](https://github.com/darshmenon/quadruped-robotics-stack/blob/9ea406a430a9ca8ff154d98569cff49521d7e61b/training/wheeled/README.md)（2026-12-24 固定版本）为平地 MuJoCo、固定腿姿态、前进和转向双动作；作者两训练种子在同一 30 个评估种子上分别到达 29/30、25/30，跌倒 1/30、4/30。[环境判定](https://github.com/darshmenon/quadruped-robotics-stack/blob/9ea406a430a9ca8ff154d98569cff49521d7e61b/training/wheeled/go2w_goal_env.py#L34-L45)允许到达与跌倒重叠，也可同时超时，不能将到达数直接当作直立完成数。模型资产未随 MIT wrapper 发布许可，不列可运行基线。以上均为源码或文献核验，未安装、训练、运行上游，未新增 manifest。

## 运控训练、时钟诊断、动态导航与 WAM 回放（核验 2027-01-01）

本轮查阅 [arXiv Robotics](https://arxiv.org/list/cs.RO/new) 与 [Computer Vision](https://arxiv.org/list/cs.CV/new) 2026-12-31 公告。首次提交日按论文记录，配套工程与数据为补录。

| 工作 / 作者 | 论文 / 版本日期 | 核心思路与适用方向 | 官方代码、许可与验证边界 |
|---|---|---|---|
| [QMimic: Simple and Fast Humanoid Motion Tracking with Model-Free Off-Policy Reinforcement Learning](https://arxiv.org/abs/2612.49114)，Thomas Bi、Carmelo Sferrazza、Raffaello D’Andrea | 2026-12-30 v1，预印本 | 将 HE-FastSAC 扩展至 32,768 并行环境和约 32M 回放样本，以训练内失败和跟踪误差调整动作采样；无需世界模型或仿真器梯度。 | [Apache-2.0 源码](https://github.com/thomasbi1/qmimic/tree/3f7f03092df3e9f2b1d3e2eb74a2768044b54737)，[项目页](https://thomasbi.me/qmimic/)；作者 RTX 5090 的 10 个种子均在 10 分钟内首次训练内自测无失败；固定版本 README 的独立 MuJoCo Warp 评估在 12.6 分钟 checkpoint 为 10/10，无失败，评估约另需四分钟/检查点，且后续仍有偶发失败。训练使用同一动作集，不是未见动作或硬件测试。BONES-SEED 非商业学术条款；32 GB GPU。 |
| [Pain as a Common Interface Between Failure Models and Robot Policies](https://arxiv.org/abs/2612.47391)，Andrey Morozov | 2026-12-29 v1，预印本 | 将不同关节退化和瞬时危险载荷转为统一观测，供 RL、模仿或优化控制器研究故障适应。 | [BSD-3-Clause 自身代码、策略及结果](https://github.com/SafeAutonomousIntelligence/pain-policy/tree/31ce387b07020046fa438eccb2ab3d50f27bd4c8)，机器人模型许可另计。作者六种机器人、八种故障模型均为仿真，退化过程人为加速，任务准确性和碰撞表现有代价；不能替代实体独立保护。 |
| [OpenMotion: Open Infrastructure for Building and Benchmarking Legged Controllers](https://arxiv.org/abs/2612.47947)，Philip Niu、Xiaofeng Han、Sylvie Pan、Yang Wang | 2026-12-30 v1，预印本 | 将本体、控制器、动作语义、时钟和任务完成标准做成可检查接口；分开存活与任务完成，用相同初始条件比较。 | [Apache-2.0 核心](https://github.com/Philip-Niu/OpenMotion/tree/d13e33f4a00a74a9b6366a86a4d079888b54500c)，支持 CPU 示例和已归档 90 个统计单元的复算；作者 8 种双足、15 配置、6 任务各 50 起点，共 4,500 次仿真。全量重跑需第三方模型、权重与运行时，不能将归档复算视为重新训练。 |
| [gaitos](https://github.com/juanscelyg/gaitos/tree/20d8acd7f24721882cb0035181ad60fad83d7ca7) | [作者公告](https://discourse.openrobotics.org/t/gaitos-a-ros-2-framework-for-legged-robots-go2-r1-nao-with-mujoco-gazebo-vendor-interface-emulation-and-learned-policies/61303)，本轮补录固定 Jazzy 版本 | 标准腿式 Go2 的 MuJoCo/Gazebo 与 ONNX 控制接口参考，代码 Apache-2.0，资产另计。 | [教程](https://github.com/juanscelyg/gaitos/blob/20d8acd7f24721882cb0035181ad60fad83d7ca7/docs/tutorials/go2_rl.md)只有正向 0.4 m/s 横移；[判定](https://github.com/juanscelyg/gaitos/blob/20d8acd7f24721882cb0035181ad60fad83d7ca7/gaitos_rl/gaitos_rl/sim2sim.py#L161-L203)只以高度、倾角和活跃模式判断失败，打印跟踪误差不代表通过该指标；[Go2 配置](https://github.com/juanscelyg/gaitos/blob/20d8acd7f24721882cb0035181ad60fad83d7ca7/gaitos_description/robots/go2_description/config/go2.yaml#L153-L174)默认站立加 Twist 转经典控制，验证学习策略须显式选择 locomotion_rl；[CI 脚本](https://github.com/juanscelyg/gaitos/blob/20d8acd7f24721882cb0035181ad60fad83d7ca7/.github/scripts/smoke.py#L109-L131)仅前进命令，未核验 CI 实际通过。 |
| [Glass-LIO](https://github.com/Tim-HW/glass-lio/tree/d6539c525dd4c1fd73d4e4495e66bd6461bcbaa7) | 本轮补录固定实现，教学工程 | 逐点 gyro 去畸变、体素平面 ICP、SE(3) Gauss–Newton；[测试包脚本](https://github.com/Tim-HW/glass-lio/blob/d6539c525dd4c1fd73d4e4495e66bd6461bcbaa7/scripts/download_bag.sh#L19-L27)指向 Koide [Zenodo 14841855](https://zenodo.org/records/14841855) 数据 CC BY 4.0。 | 代码 MIT；[PointCloud2 格式](https://github.com/Tim-HW/glass-lio/blob/d6539c525dd4c1fd73d4e4495e66bd6461bcbaa7/include/glasslio/livox_point.hpp)为绝对纳秒，内置 IMU 标定不能直接套用外置 IMU。[同步端点门槛](https://github.com/Tim-HW/glass-lio/blob/d6539c525dd4c1fd73d4e4495e66bd6461bcbaa7/src/lio/sync.cpp#L33-L76)可漏掉扫描内部缺采样；另记录点时间范围及最大 IMU 间隔。上游测试包没有独立轨迹真值。 |
| [UoSM-Campus LF-02-N](https://huggingface.co/datasets/lsk950329/UoSM-Campus/tree/main/LF-02-N) | [数据上传版本](https://huggingface.co/datasets/lsk950329/UoSM-Campus/commit/5a32113e2ef0af47bc208de724504e258c550b20)，[数据卡版本](https://huggingface.co/datasets/lsk950329/UoSM-Campus/commit/54a019b6e1d30dedc641c7b10c29e9a7758d61a7)，本轮补录 | 数据卡报告原 ZED 双目、IMU 在约 53 s 处共同中断 2.86 s，原 Livox 持续；另有 ZED-only SVO 重导出。 | MIT 元数据，研究使用及引用要求。[原包 YAML](https://huggingface.co/datasets/lsk950329/UoSM-Campus/blob/main/LF-02-N/rosbag_20260118_133722/metadata.yaml) 130.432 s/58,631 条，每路 3,455 图像；[重导出 YAML](https://huggingface.co/datasets/lsk950329/UoSM-Campus/blob/main/LF-02-N/rosbag_svo_reexport/metadata.yaml) 127.938 s/59,459 条，每路 3,836 图像。相差 381（非 2.86 s 的约 86 个名义帧槽），IMU、QoS 与 SDK 时钟也不同。不能把二者当单变量对照。验证时钟后，在同一 intact 输入上控制删段，分别报连续覆盖、最长间隔和恢复；FAST-LIVO2+LVBA 同源参考非独立真值。 |
| [When Two Wrongs Almost Make a Right: Systematic Errors in the KITTI Odometry Benchmark](https://arxiv.org/abs/2612.47511)，José Luis Blanco-Claraco | 2026-12-30 v1，预印本 | 分析旋转式 LiDAR 方位角、GPS/INS 外参 yaw、投影及参考轨迹问题；区分数据误差与算法误差。 | [正文](https://arxiv.org/html/2612.47511v1)有 arXiv 附属复算脚本与数据，指向已收录的 [lidar_bag_correction](https://github.com/MOLAorg/lidar_bag_correction)。作者估算 KITTI 周期性方位误差约 0.035°；更正单项可能让分数变差，不代表该角度适用非重复扫描 Livox 或其他设备。此处仅论文追踪，未更改旧工具固定版本或复算。 |
| [VON-LIO](https://arxiv.org/abs/2612.47951)，Jeongsang Ryu、Hangyo Cho、Cheolhyeon Kwon | 2026-12-30 v1，投稿中预印本 | 利用法向方向及其置信度抑制薄墙两侧错误关联，地图保留双面法向。 | [正文](https://arxiv.org/html/2612.47951v1)在 Newer College、GEODE 17 个序列作纯里程计比较，GEODE 楼梯序列 ATE 较 FAST-LIO2 低约 43%，主要改善薄板遮挡，非一般 SLAM 或 MID-360L 的精度承诺；未核实官方代码。 |
| [ST-Planner](https://arxiv.org/abs/2612.48026)，Jiadong Yang 等 | 2026-12-30 v1，预印本 | 将预测动态占据纳入时空 ESDF，自适应采样运动原语并优化路径形状与时间。 | [原文](https://arxiv.org/html/2612.48026v1)作者用 MID-360、FAST-LIO2、NUC 11 的差速平台在三个场景各 10 次，规划 P95 17.37–24.70 ms，另有感知与执行耗时；113 m 场景使用人工指定航点。代码待发布，不是轮足侧移或安全认证。 |
| [RG-VLN / HiNav](https://arxiv.org/abs/2612.47997)，Jiaru Zhong 等 | 2026-12-30 v1，预印本 | 用相同轨迹、路线释义和欠指定请求区分词汇变化及目标推断难度；请求推理器输出分层文本指引供 VLN 执行。 | [原文](https://arxiv.org/html/2612.47997v1)含 MP3D/HM3D 6,000+ 回合；Go2 真机为 D435 + Jetson 通信 + RTX 4090 服务端的演示，平均每步 457 ms、离散动作，不是板端连续轨迹或动态重规划验证。未核实完整代码及数据的公开许可。 |
| [Do Successful World Model Rollouts Survive Action Replay?](https://arxiv.org/abs/2612.47436)，Bojun Long 等 | 2026-12-29 v1，预印本 | 固定初始状态，将 WoVR 视觉反馈下生成的动作序列在 LIBERO 回放，并对照可实时获取模拟器观测的原策略。 | [正文](https://arxiv.org/html/2612.47436v1)表 1：视觉接受 3,207/4,500，其中 865/3,207 回放失败（27.0%）；这些失败对应状态下 617/865 闭环成功。保存状态非完整内部变量，不是现实执行失败率。未核实完整公开实现；不要以生成视频完成代替物理验证。 |
| [TideWAM](https://arxiv.org/abs/2612.47704)，Wanruo Zhang 等 | 2026-12-30 v1，预印本 | 1B 世界动作模型，用压缩记忆及动作条件路由分别处理空间参考、交互记忆和未来预测。 | 作者摘要报告 RMBench 85.56% 平均成功及双臂测试，未核实公开代码/权重、运行显存；代码声明接收后发布。小参数量不等于端侧达标。 |
| [WeaveWAM](https://arxiv.org/abs/2612.48085)，Guanjie Chen 等 | 2026-12-30 v1，技术报告 | 用公开人类/机器人数据预训练、中训练，约 31B 因果 WAM 稀疏视觉目标与闭环动作解耦。 | [项目页](https://guanjiechen118.github.io/WeaveWAM/)作者 RoboTwin 10,000 回合 96.37%，实体双臂两项任务 18/20、16/20；W4A16 RTX 5090 峰值 25.30 GiB，并非 12 GB GPU 或 B601 验证。RoboDojo 含内部示范及评估集推理配置选择，属探索性；未核实公开代码和权重许可。 |

仅核验链接、文档、源码与小元数据；未下载大型权重或数据、未安装或运行上游、未新增 workspace manifest。

## 批量运动规划、语义目标重查、感知诊断与世界模型（核验 2027-01-02）

本轮查阅 [arXiv Robotics](https://arxiv.org/list/cs.RO/new) 与 [Computer Vision](https://arxiv.org/list/cs.CV/new) 2027-01-01 公告（按首次提交或修订日期标注）；LingBot-Navi 与 FieldStraw6D 为较早工作的补录。

| 工作 / 作者 | 论文 / 版本日期 | 核心思路与适用方向 | 官方代码、许可与验证边界 |
|---|---|---|---|
| [tenkai: Throughput-Oriented Batched Sampling-Based Motion Planning on GPUs](https://arxiv.org/abs/2612.49310)，Hirokazu Ishida | 2026-12-30 v1，技术报告 | 针对机械臂构型空间大量问题的 GPU 批量 RRT-Connect；当前固定源码还支持 ERT-Connect。 | [MIT 源码](https://github.com/HiroIshida/tenkai/tree/c40bbf438a8b8ce4b1eeadbdde5c3be8e92b88a4)。[论文](https://arxiv.org/html/2612.49310v1)用 v0.2.0 测试 1,048,576 查询批次，Panda 重复查询 RTX 5090 作者报告约 220 万成功规划/秒、异场景集较单线程 VAMP 160.5 倍；API 时间含传输、不含编译，全部问题可行，采样与直接路径启发不同。吞吐不等于单次规划耗时，不代表在线控制或其他机器人。 |
| [Scene-aware Navigation with Spatial Memory（LingBot-Navi）](https://arxiv.org/abs/2611.35914)，Huanhang Hu 等 | 2026-11-26 v1，补录 | 以空间记忆完成多模态目标定位、视点与路径预测、局部执行。物体搬移后更新语义有效性，而非只看旧目标到达。 | [固定代码](https://github.com/Robbyant/lingbot-navi/tree/303673236642d44c9786ad8b924b6d9b9fe56c69)与[权重](https://huggingface.co/robbyant/lingbot-navi) Apache-2.0；[完整数据](https://huggingface.co/datasets/robbyant/LingBot-Navi)需同意条款，[测试集](https://huggingface.co/datasets/robbyant/LingBot-Navi-Test)均 CC BY-NC-SA 4.0，第三方物体另核。36 个重建场景、360 静态回合、150 搬移链；Habitat Y-up、XYZW、source_to_habitat，非实机 bag。[论文](https://arxiv.org/html/2611.35914v1)参考执行与学习局部执行分开；搬移重查三策略软件版本不同，不是单因素因果比较。评分需核对完整 scene/episode 键及失败分母，[summarizer](https://github.com/Robbyant/lingbot-navi/blob/303673236642d44c9786ad8b924b6d9b9fe56c69/close_loop_test/summarize.py)数量相同不保证成员正确，episode-equal 子任务率不同于 pooled 或整回合成功。 |
| [The Weight of Intelligence: How Many Experts Does a Robot Need?](https://arxiv.org/abs/2612.51082)，Zaijia Yang 等 | 2026-12-31 v1，预印本；WoI-RUA | 在机器人使用代理上保留调用最多的 MoE 专家，以减少参数驻留和模型加载负担，保留原路由计算。 | [固定 Apache-2.0 工程](https://github.com/NVlabs/USDCraft/tree/c53aa8e3659e173bbace94bd12f21953c8867fb2)。[论文](https://arxiv.org/html/2612.51082v1)DeepSeek V4.1 Flash 384→128 专家，500 个 RoboTwin 回合成功率 57.6%→56.0%，进一步到 64 为 11.0%；不能推广到其他任务或 MoE。作者单卡 5090 测的是模型服务 29.8 GiB 显存峰值，另需模拟器/感知和模型下载，非真机控制时延。 |
| [From Simulation to the Real-World: An In-Field 6D Pose Dataset and Baseline for Robotic Strawberry Harvesting（FieldStraw6D）](https://arxiv.org/abs/2606.11381)，Woojung Son 等 | 2026-06-09 v1、09-08 v4；11-30 数据 v1.1 修正，本轮补录 | 通过 PnP、COLMAP 度量重建和人工 3D 框得到田间成熟草莓 RGB/位姿标注；每株植物数据同属一个拆分。 | [CC BY 4.0 数据卡](https://huggingface.co/datasets/WoojungSon/FieldStraw6D)及[固定 v1.1 修正](https://huggingface.co/datasets/WoojungSon/FieldStraw6D/commit/dd22d0b6431d4e7406cdc67fcd162b78eed4a83c)消除局部 x 镜像，保留中心和 stem +z；错误转置仍可给出单位轴，需分别核验 determinant、行向量约定与坐标变换。[test 目录](https://huggingface.co/datasets/WoojungSon/FieldStraw6D/tree/dd22d0b6431d4e7406cdc67fcd162b78eed4a83c/test)含小元数据，无需全量 5.49 GB。[作者 pipeline](https://github.com/wjson2435/FieldStraw6D-pipeline/blob/2f3961b4baee4c9b425e19d53b6a4b856fb7e239/05_build_dataset.py#L66-L95)已包含 v1.1 旋转约定，代码许可未核实；非机械手接触、抓取成功或其他作物真值。 |
| [NYU-FrodoBots-27K](https://arxiv.org/abs/2612.50803)，Jiahao Ren 等 | 2026-12-31 v1，预印本 | 真实小型人行道机器人日志，按事件与跨日期路线组织；用因果视觉窗口评分翻倒预警，对比同地点其他经过。 | [官方项目与预览](https://ai4ce.github.io/NYU-FrodoBots-27K/)数据仅非商业，未核实全量下载或训练实现。[论文](https://arxiv.org/html/2612.50803v1)作者冻结 V-JEPA 2 特征训练探针，按机器人留出，一秒提前 AUROC 0.732，不能当真实报警准确率；报警匹配、误报、延迟需独立报告。候选事件只在子集检测，真实视频不是新闭环导航/制动实测。 |
| [Frozen Reflexes and Episodic Subgoals: Zero-Shot Hierarchical Control with a Compact JEPA](https://arxiv.org/abs/2612.49238)，Olivier Sagit | 2026-12-30 v1，预印本；OS-JEPA | 在 MiniGrid 独立训练预测、局部反射与情景子目标图；检测各模块是否真的参与控制。 | [公开实现及归档结果](https://github.com/osagit/OS-JEPA/tree/1386e67e586e3e2ea37ef4c5359bd892c40b4a5a65754cda4d13efb44b1f7e74)，CC BY-NC 4.0，非商业。作者五个新训练种子、九个任务共用开发期布局；八任务成功率 100%，FourRooms 符号/RGB 64.0%/66.8%。[论文](https://arxiv.org/html/2612.49238v1)参考版不调用预测器，预测先验反有错误障碍判断；格子撞墙只损失一步，不可外推硬件避障或比较全部 PPO。 |
| [Test-Batch Leakage in Cross-Image Visual Place Recognition](https://arxiv.org/abs/2612.49549)，Azwad Raza Chowdhury | 2026-12-31 v1，预印本 | 检测跨图像注意力模型测试时 query/database 批次因对应顺序匹配而引入的泄漏；区分冷启动与真实时序上下文。 | [论文](https://arxiv.org/html/2612.49549v1)只打乱 query 顺序，三种模型在 AmsterTime/SPED/Nordland Recall@1 下降 2–19 个百分点；Nordland 亦含路线上下文，不能判定所有跨图注意力无效。匿名代码数据链接本次 HTTP 401，未确认公开许可/实现；仅研究追踪。 |
| [QR-DOV: A DeepONet-Aided Unscented Kalman Filter for Quadrupedal Robot Navigation](https://arxiv.org/abs/2612.50035)，Gal Versano、Itzik Klein | 2026-12-31 v1，预印本 | 从关节、足端接触及 IMU 估计连续体速度，以速度约束更新误差状态 UKF。 | [原文](https://arxiv.org/html/2612.50035v1)用 ANYmal-D GrandTour/室内 Go2 已有记录交叉验证，作者平均 PRMSE 较腿里程计低 43.9%；推理阶段将预测绝对横向速度小于 0.04 m/s、垂向小于 0.02 m/s 清零，可能压掉真实低速横移，阈值系 GrandTour 试调后迁移。不是横移验收、绝对航向参考或在线实机验证，未核实代码。 |
| [SCGNav](https://arxiv.org/abs/2612.49811)，Wei Li 等 | 2026-12-31 v1，预印本 | 将目标语义优先级与方位、可见性、路径约束结合选择 frontier；复查锁定实例类别/一致性/距离，失败回到探索。 | 作者使用固定预训练 Qwen3-VL-8B-Instruct，HM3D-v2 SR/SPL 78.50%/40.10%，MP3D 47.56%/22.29%；基准数据并非实体机器人运行，未核实官方公开实现、模型接入和时延。 |
| [OGAM-VO: Real-Time Stereo Visual Odometry with Learned Stereo Edges on Sparse Patches](https://arxiv.org/abs/2612.50580)，Tolga Demirdal 等 | 2026-12-31 v1，预印本 | 扩展稀疏 patch 跟踪，采用专门极线相关编码器、同帧右目匹配恢复度量尺度；固定图结构与自适应迭代。 | [论文](https://arxiv.org/html/2612.50580v1)在 16 个 M3ED 腿式机器人序列平均 ATE 0.166 m，Jetson AGX Orin 作者报告实时；双目标定和数据处理具体，KITTI 榜单另用九次轨迹平均，非相同在线计算。作者[代码入口](https://github.com/shadymeowy/ogam-slam)本次为空仓库，等待实现与权重。 |
| [EchoLoco](https://arxiv.org/abs/2612.50194)，Siyuan Fan 等 | 2026-12-31 v1，预印本 | 用执行模型估计冻结全身跟踪器实际完成的平面位移、预测与反馈修正运动规划误差；不重训原规划器或 tracker。 | [原文](https://arxiv.org/html/2612.50194v1)三跟踪器 MuJoCo，20 ms 未建模执行延时需额外仿真再拟合；G1 每方法 21 个真机试验、100 个校准短片另分，动捕用于真值及校准。关节反馈不可观测无关节信号的滑移，长时漂移仍累积；不是轮足模型、真机自主避障或完整 ROS 导航；未核实官方代码。 |
| [RoGE: Benchmarking Robot Adaptation in a Changing World](https://arxiv.org/abs/2612.49708)，Xuanya Zhu 等 | 2026-12-31 v1，预印本 | 从同一策略的已执行共享状态分叉，交叉原/新目标与三种环境状态，检查过去完成的动作是否仍有效。 | [论文](https://arxiv.org/html/2612.49708v1)RoboCasa365 六种厨房活动、36 设置、540 配置，每种子六分支共 3,240 试验；需区分未到达分叉和分叉后失败，非导航实机。作者[仓库](https://github.com/12xyzz/RoGE)本次为空，项目页未可用；只追踪。 |
| [OpenLAM](https://arxiv.org/abs/2612.49308)，Zuojin Tang 等 | 2026-12-30 v1，技术报告 | 从两帧无动作标注视频提取潜动作表征，辅助世界模型与多本体 WAM/VLA。 | [公开训练/适配代码](https://github.com/primotion-ai/OpenLAM/tree/19f41bcebdd25d62e324b33838c9ae9af8d47db8)与[模型卡](https://huggingface.co/primotion-ai/OpenLAM)；根目录与包配置未确认明确主体代码许可，模型及修改 Gemma 权重有各自上游条款，不按无限制开源收录。作者 21,968 h 视频、1–14B；预训练参考 48 B200×48 h，CPU 特征提取不等于完整部署。 |
| [LaFree World Model](https://arxiv.org/abs/2612.51122)，Ciem Cornelissen、Sam Leroux、Pieter Simoens | 2026-12-31 v1，预印本 | 先用无动作标签视频学离散潜动作与动态模型，再用少量真实动作标注训练输入层；视觉变化监督避免背景捷径。 | [原文](https://arxiv.org/html/2612.51122v1)四个模拟基准 1% 标注平均 75%；动作 grounding 仍需标签，作者明确未做物理系统验收，最终论文计划发布代码/配置。 |
| [PiVLA](https://arxiv.org/abs/2612.49205)，Hongyu Lan 等 | 2026-12-30 v1，预印本 | 将视觉、语言、接触融合为物理交互 token，利用安全示范分布及相互作用原型约束动作策略。 | 作者报告六类易损农产品与外观相同、负载不同纸盒两组实体操作，安全成功不等于通用抓取保护；接触和力反馈条件须匹配硬件，不能推断其他作物/夹具效果。代码待接收后发布，未核实公开实现。 |

**评估提示**：将几何路径完成、当前语义目标有效、物体可观测性和最终任务成功分开；缺少当前观测不是目标已搬移的证据。对分叉或重播基准同时核对回合精确键、失败分母及协议。以上只核验官方入口、论文与源码/小元数据，不下载权重或大型数据、不执行上游、不更改 workspace manifest。

## 更新记录

- 2026-11-17：首次建立研究索引；记录 2 篇 2026 年 11 月论文的待发布代码状态，
  补录 VGGT-SLAM 2.0 工作区条目，并单独注明 MASt3R-SLAM 的非商业许可限制。

- 2026-11-18：新增 11 月 16 日的 360 视觉惯性技术报告；补录 GenZ-LIO 和 LIN-SLAM。GenZ-LIO 同步加入 ROS1/ROS2 清单，不将较早工作称为今日新发布。

- 2026-11-19：新增 LeaP-VLN 与 PPP 研究链接；在机器人导航中补录 LeRobot v0.7.0。保留原条目，不把所有领域强行凑成每日新增。

- 2026-11-20：新增 SE(3)-LIVOM、Pelorus、RPV ObjectNav 公开代码及论文入口；新增 Z-sight 论文追踪（代码未核实）。

- 2026-11-21：新增 WAM-Policy、ROAM、lidar_slam v0.12.0 及一项语义导航论文追踪；区分仿真、真机及代码开放范围。

- 2026-11-22：新增 LocoMuJoCo v1.2.0 和 I See You 的论文与代码入口；仅论文追踪 SBEE。

- 2026-11-23：新增 lidar_localization_ros2、SG-ODOM 官方入口与 Go1 采集质量论文，区分启动回归、离线指标与真实硬件验证。

- 2026-11-24：新增 FORTH 与 let_ros 的论文和公开代码链接；仅论文追踪 SI-MPPI。未运行上游实现或更改安装清单。

- 2026-11-25：新增 DelayOPSD、Motion Mamba 2.0 公开代码入口，并追踪 Confidently Lost 与 SuperNav-1.5；未运行上游实现。

- 2026-11-26：新增 AirLeg 和 DANIEL 的代码入口，以及 GOLD-SLAM 和 Go2 导航仿真研究；区分公开实现、论文结果和本目录的验证范围。

- 2026-11-27：新增 FOCI 与 livox_gz_sim 的代码入口，另追踪 xFORM 与 Go2-W 单行自主导航实地评估。

- 2026-11-28：新增 Real2SimLab 代码入口；MERLoc 与导航记忆可靠性研究均为论文追踪。

- 2026-11-29：新增 DWARL 与 MRPT Navigation 2.9.0 的代码入口，区分真值定位下的控制测试与外部定位集成。

- 2026-11-30：仅论文追踪 Cairn，区分改造 LIBERO、独立 LIBERO-PRO 与真机演示。

- 2026-12-01：仅论文追踪 CoTAMP，区分运动学、动力学优化与真机执行证据。

- 2026-12-02：追踪 LoGo 与 VLA 跨机器人迁移诊断，明确人形真机证据和仿真分析附件的范围。

- 2026-12-03：追踪越野 MPPI 不确定性传播与四足伺服延迟诊断，区分仿真消融、真机行走结果与代码状态。

- 2026-12-04：新增 Neso 的公开权重和推理评估入口；仅论文追踪 VIStream。

- 2026-12-05：补录 Super-LIO 公开实现；仅论文追踪 RoboLINE 与 WAIT，区分仿真、预警统计口径和实现公开状态。

- 2026-12-06：补录 TRaIL-Odom 开源实现；仅论文追踪四足执行响应视觉导航，区分配对仿真与真机演示。

- 2026-12-07：新增 Cyclotron 与 MapClosures 的代码入口，区分人形真机证据与轮足适配、回环模块与完整 SLAM。

- 2026-12-08：新增 Reeds–Shepp Marching 实现，区分论文原版和几何检查更新；仅论文追踪 FAR。

- 2026-12-09：新增 SANA-map 建图实现；仅论文追踪 GEAR-Nav，区分成功子集与全部试次、混合目标接口与纯语言导航。

- 2026-12-10：仅论文追踪 AERIS-SLAM 与 VLA-HIL；同步记录 MOLA LiDAR Odometry 版本变化与 SANA-map 掩膜复用限制。

- 2026-12-11：追踪两项语义感知研究，区分已公开推理和未核实许可、真实离线点云与合成视角测试。

- 2026-12-12：追踪 WarpVox、BriLL 与 FACT；无新增已核实开源实现，不更改分类目录或安装清单。

- 2026-12-13：补录 ReLimb 与 CanonMimic；未核实可复用的官方开源实现，分类目录与安装清单不变。
- 2026-12-22：追踪 FLORES、SCOUT 与 Go2 Edu 葡萄园离线感知；分别注明真机实验、代码状态和离线证据边界。

- 2026-12-23：收录 Canvas-VLN 公开评估代码，追踪 Nav2/Alpamayo 归档仿真基准、TerraPlan 与 GradPlanner；未运行上游实现。

- 2026-12-24：补录 KISS-IMU 在线版和 LiDAR 仰角数据修正工具；追踪 SemBridge、RAC-Nav 与 B601-DM 动力学辨识工程资料，区分训练成本、模拟评估、实机演示及许可状态。

- 2026-12-28：补录 BENI Parkour，4 项配套基准或工具，以及 NeuROAM、LiZARD、SwiftRTC、Navigate By Abstraction、SJTU 轮足数据等研究资料；区分代码、数据、论文、仿真和真实采集证据。

- 2026-12-29：新增 VineSLAM v3、Preseasoned-SLAM、WAM-vs-VLA、MWMs 与 PLATO 公开实现的链接，记录农业公开数据误差、跨会话评估与世界动作模型对照的证据边界。

- 2026-12-30：补录 ApexNav Jazzy、ORA、OmniRUA 源码；追踪 SmartPNT-WLR、Gravity-Anchored Tilt Correction、CRISP-SLAM、SLALOM、MimicDuo，区分公开实现和研究数据、受限许可及在线证据。

- 2026-12-31：新增 MapNavBench、SurfInst-GS、Selection Regret、WoRV-0 公开实现；追踪 VGN、Narua-0、eRFFKooP、InstantWAM，补充两项已有目录限制和轮足评分旧源码参考。

- 2027-01-01：新增 QMimic、Pain Policy 以及 OpenMotion、gaitos、Glass-LIO、UoSM-Campus 配套入口；追踪 7 项近期论文及研究限制，没有宣称完成上游复现。

- 2027-01-02：新增 tenkai、LingBot-Navi、WoI-RUA、FieldStraw6D、NYU-FrodoBots-27K、OS-JEPA；追踪 9 项近期论文，并在既有 LIN-SLAM 条目更新 v2 设备、速率和误差定义。仅来源核验。
