# 计算机视觉领域最新论文 (2026.12.06)

> 每日自动更新计算机视觉领域的最新arXiv论文

> 使用说明: [点击查看](./docs/README.md#usage)

<details>
<summary>分类目录</summary>
<ol>
<li><a href='#slam'>SLAM</a></li>
<li><a href='#sfm'>SFM</a></li>
<li><a href='#image-matching'>Image Matching</a></li>
<li><a href='#sensor-calibration'>Sensor Calibration</a></li>
<li><a href='#robot-vlm'>Robot VLM</a></li>
<li><a href='#robot-visual-semantic-recognition'>Robot Visual Semantic Recognition</a></li>
<li><a href='#robot-vpr'>Robot VPR</a></li>
<li><a href='#archive'>归档</a></li>
</ol>
</details>

<h2 id='slam'>SLAM</h2>

<div class="table-container">
<table>
<thead><tr><th>日期</th><th>标题</th><th>摘要</th></tr></thead>
<tbody>
<tr><td>2026-12-03</td><td>Cluster-Robust Information Fusion for RGB-D Gaussian Splatting SLAM in Degenerate Scenes<br><a href='http://arxiv.org/pdf/2612.06255'>论文</a></td><td>针对弱纹理或几何退化场景中3DGS SLAM跟踪不可靠、Hessian分析可能过度自信的问题，论文提出CR-GS SLAM。该方法在Gauss-Newton框架下联合优化鲁棒G-ICP残差、地图到帧光度项和匀速运动先验来估计相机位姿。
◆ 采用基于图像分块的聚类鲁棒三明治估计器校正各信息项，降低相关残差影响方向上的置信度。
◆ 通过配准估计与运动先验之间的新息检验处理整帧共享误差，避免分块统计漏检。
◆ 让每类信息按估计的方向可靠性自适应贡献约束，提升退化场景下的融合鲁棒性。
在TUM RGB-D和OpenLORIS上，该方法在无结构、自相似及走廊场景中降低ATE RMSE，OpenLORIS走廊较GS-ICP SLAM最高降69%、较Spectral GS-SLAM降21%，ANEES约降2.3倍，并以27 FPS运行。</td></tr>
<tr><td>2026-12-03</td><td>SLAM3R-V2: Globally Consistent Dense SLAM from Monocular RGB Videos<br><a href='http://arxiv.org/pdf/2612.05911'>论文</a> | <a href='https://github.com/PKU-VCL-3DV/SLAM3R-V2'>代码</a></td><td>本文提出SLAM3R-V2，以纯前馈方式从单目RGB视频实现全局一致的稠密SLAM，解决长轨迹中因缺乏全局回环而累积漂移的问题。
◆ 设计Global-to-Closure（G2C）模块，在回环发生时通过分层细化机制纠正潜在漂移，并平衡全局几何一致性与计算效率。
◆ 对Image-to-Points（I2P）和Local-to-World（L2W）模块进行最小必要升级，支持快速锚点初始化以及在线跟踪与建图。
◆ 在统一Transformer骨干上采用模块特定适配，将局部重建与全局细化无缝耦合为完整流程。
实验表明，SLAM3R-V2在多种数据集上的相机跟踪精度和场景重建质量均优于现有稠密SLAM方法。</td></tr>
<tr><td>2026-12-03</td><td>UC-SLAM: A Multimodal SLAM Framework Integrating 4-D Millimeter-Wave Radar and LiDAR for Adverse Weather and Complex Road Conditions<br><a href='http://arxiv.org/pdf/2612.05393'>论文</a></td><td>本文提出环境自适应的多模态SLAM框架UC-SLAM，融合4D毫米波雷达与LiDAR，以应对复合恶劣天气、低照度和复杂路面造成的几何、视觉与惯性退化。
◆提出统一雪干扰抑制策略USP，以距离一致的静态雷达支持优先否决多普勒运动与自由空间/隔离拒绝，并通过帧级保护调节雷达点集。
◆提出仅残差雷达平面细化RAPR，将雷达支持与LiDAR平面法线融合用于位姿残差评估，同时在持久地图中保留LiDAR平面参数。
◆提出天气自适应雷达加权WARW，依据静态回波比例构造自质量因子缩放雷达残差，在静态支持不足时将其影响降至数值下限。
◆利用视觉语言模型根据RGB图像选择场景相关传感器设置。
在14个DIDLM序列和6个NTU4DRadLM常规序列上验证，DIDLM平均平移ATE RMSE为7.86 m，优于Fast-LiVO2的9.32 m，并生成更清晰的雨天地图。</td></tr>
<tr><td>2026-12-03</td><td>CoKIO: Command-Conditioned Kinematic-Inertial Odometry with Visual Fusion for Quadruped Robots<br><a href='http://arxiv.org/pdf/2612.04854'>论文</a></td><td>论文提出CoKIO，一种面向四足机器人的命令条件化运动学-惯性里程计框架，并支持与视觉融合。针对接触不可靠和视觉退化，它把标称运动与学习到的残差修正显式结合，以兼顾命令先验和执行偏差。方法上用命令积分提供平移先验、陀螺积分提供旋转先验，并用循环网络基于关节观测和运动历史递归输出6DoF轨迹修正。
◆创新点一：将运动命令先验与本体反馈驱动的残差学习结合，提升四足机器人KIO在复杂接触下的鲁棒性。
◆创新点二：把CoKIO的相对平移和旋转估计构造为视觉光束法平差中的运动因子，为单目视觉锚定尺度并提供互补约束。
◆创新点三：在GrandTour和Go2上取得先进KIO性能，且与VO/VIO后端融合显著降低轨迹漂移。</td></tr>
<tr><td>2026-12-03</td><td>FAST-LIVO-RS:Rolling-Shutter Aware LiDAR-Inertial-Visual Odometry<br><a href='http://arxiv.org/pdf/2611.40722'>论文</a></td><td>本文提出FAST-LIVO-RS，一种滚动快门感知的直接LiDAR-惯性-视觉里程计，用于消除RS图像按全局快门处理时产生的行相关几何不一致，并改善快速运动下的光度优化、点云着色与鲁棒性。
◆在序贯ESIKF中引入自适应状态增广，依据角/线加速度在IMU传播中动态插入克隆状态，形成运动自适应分段线性轨迹以刻画帧内运动。
◆提出行一致直接视觉更新，通过固定点行时间投影并将雅可比分配至克隆段端点，使每个光度残差在正确的行特定相机位姿处线性化。
◆设计RS一致的视觉地图管理，使patch维护与参考帧更新遵循行特定RS几何而非单一末端位姿假设。
在自采RS数据集和四个GrandTour任务上，结合同步RS/GS相机对比与三维重建验证，行时间建模提升了RS序列鲁棒性，定位与重建质量可与同步GS相机下的FAST-LIVO2相当。</td></tr>
<tr><td>2026-12-02</td><td>WildFlow: Monocular Dynamic SLAM via Online Flow Residual Learning<br><a href='http://arxiv.org/pdf/2612.03881'>论文</a></td><td>WildFlow提出一种仅依赖单目RGB、无需预定义语义类别的动态SLAM流程，通过在线学习光流逐像素不确定性来降低动态物体对相机跟踪的干扰。  
◆ 在线从光流残差学习逐像素不确定性，而非预先划分动态区域或依赖语义类别。  
◆ 鲁棒拟合刚性流并与观测光流作差得到残差，利用多关键帧的噪声残差训练以预训练视觉特征为条件的预测器，使相似视觉特征像素能借助其他关键帧的运动证据。  
◆ 将预测不确定性用于重缩放光束法平差中的对应置信度，从而提升动态环境下的跟踪鲁棒性。  
在Bonn、TUM、Wild-SLAM和DROID-W上，WildFlow取得对比方法中最佳的平均相机跟踪精度。  
消融表明从光流残差学习不确定性比直接使用残差跟踪误差更低，且系统在评估的室内基准上约10 FPS运行。</td></tr>
<tr><td>2026-12-02</td><td>GyroViBA: Gyroscope-Guided Correspondence and Differentiable Bundle Adjustment for Visual Odometry<br><a href='http://arxiv.org/pdf/2612.03749'>论文</a></td><td>针对剧烈相机运动导致运动模糊、BA难以恢复丢失运动信息的问题，论文提出陀螺仪引导的自监督视觉里程计框架GyroViBA。
◆ 前端利用陀螺仪帧间旋转预测特征位置，并结合视觉匹配、预测残差与陀螺仪不确定性自适应调整搜索半径、图像金字塔和块大小。
◆ 后端将陀螺仪旋转约束与视觉重投影因子在可微BA中联合优化，使几何梯度可在无真值位姿和对应标注下监督特征学习。
该框架充分挖掘陀螺仪旋转信息与视觉观测的互补性，提升模糊和高角运动场景下的特征对应与几何学习能力。
在UZH-FPV和VCU-RVI Motion上，相比最强基线平均ATE和ARE分别降低15.5%和23.3%；在VCU-RVI Motion上相比KLT分别降低39.2%和23.1%。
自采GoPro序列实验进一步验证了陀螺仪辅助对应预测与旋转约束学习的互补贡献，尤其在高角运动下有效。</td></tr>
<tr><td>2026-12-01</td><td>RACE: Real-Time Adaptive Camera Calibration via Control Theory<br><a href='http://arxiv.org/pdf/2612.02807'>论文</a></td><td>RACE提出一种基于控制理论的实时自适应相机内参在线标定框架，可直接从流式视觉观测中持续更新内参。  
◆ 将在线相机标定建模为自适应估计问题，设计Lyapunov稳定的自适应律，在已知几何、无噪声观测和持续激励条件下保证全局指数收敛并恢复真实参数。  
◆ 无需训练数据、光束法平差或微调，区别于传统批优化、启发式自标定和学习型方法，直接处理流式数据。  
◆ 与ORB-SLAM3耦合形成RACE+VSLAM系统，并通过小增益输入输出分析刻画耦合系统的稳定性。  
◆ 在仿真及EuRoC、TUM RGB-D、EuRoC-Raw等基准上验证快速收敛、对内参漂移鲁棒和实时连续标定能力；EuRoC上初始扰动时中位ATE最多降低23.58%，飞行中扰动时最多降低47.18%。  
这些结果展示了RACE通过连续内参自适应支持长期自主运行、减少人工重标定的潜力。</td></tr>
<tr><td>2026-12-01</td><td>Metrically Biased, Visually Consistent: The Error Structure of Depth-Lifted Dynamic Points in Monocular-Inertial SLAM<br><a href='http://arxiv.org/pdf/2612.01853'>论文</a></td><td>本文系统研究单目惯性SLAM中利用学习度量深度将动态点提升至三维时的误差结构，核心贡献是区分图像一致性与度量精度。
◆ 在六个动态SLAM序列上发现行人点重投影残差仅0.7至2.2像素，但距真值仍有0.31至0.80米，表明高图像一致性不保证度量准确。
◆ 证明两关键帧共享平移模型存在一参数gauge族，缩放端点深度可保持全部图像方位不变却改变包括共享平移在内的度量配置。
◆ 误差分解揭示同一行人点在各关键帧存在共享误差分量，打乱对应控制还表明剩余点特定误差具有时间依赖性。
◆ 表明空间平均难以有效抑制该误差，而短间隔差分可抵消相当部分误差乃至完整三维位移，且以静态SLAM地图校准深度会把参考误差转移至行人深度。
结论强调动态对象前端的表示与度量参考决定单目深度误差传播，应分别评价图像一致性与度量精度。</td></tr>
<tr><td>2026-12-01</td><td>Invariant EKF Based Active SLAM for 3D Exploration with Frontier-Guided Uncertainty-Aware Action Selection<br><a href='http://arxiv.org/pdf/2612.01506'>论文</a></td><td>本文提出一种面向未知三维障碍环境的基于右不变扩展卡尔曼滤波（RIEKF）的主动SLAM框架，旨在平衡环境覆盖与定位建图精度。
◆ 将RIEKF同时用于在线SLAM估计和候选动作协方差预测，缓解传统EKF因线性化误差导致的不确定性低估问题。
◆ 设计前沿引导的全局规划与逐步不确定性感知局部动作选择机制，先按候选动作与当前子目标的接近程度筛选，再选择预测协方差迹最小的动作。
◆ 构建面向三维探索的主动SLAM整体框架，在障碍环境中兼顾探索覆盖、估计精度与规划效率。
MATLAB多环境多噪声实验表明其估计精度和一致性优于EKF方法，规划策略在探索完成度上具有竞争力，Gazebo与实物地面机器人实验验证了实际适用性。</td></tr>
<tr><td>2026-12-01</td><td>PhysMap: Online Gaussian Splatting Mapping of Physical Parameters for Interactive Scenes<br><a href='http://arxiv.org/pdf/2612.01495'>论文</a> | <a href='https://github.com/Lab-of-AI-and-Robotics/PhysMap'>代码</a></td><td>PhysMap是一种在线高斯泼溅SLAM系统，可同时建图、跟踪并估计场景中每个物体的密度、杨氏模量和泊松比。
◆利用DINOv3外观特征在线回归物理参数，并将每个估计的标准差与识别类别的先验融合，在模糊和部分视角下仍保持可靠。
◆把交互测得的物理量视为与相机帧同类的建图观测，通过高斯过程传播到相似物体，并由其选择下一个待测物体。
◆将物理参数嵌入在线地图，使开放词汇查询、物理属性估计与后续仿真在同一表示中完成。
在Replica和ScanNet上，其密度误差较仅外观方法降低一半以上、刚度误差至少降低20%，每场景耗时不到2秒且跟踪达15 FPS，并在ABO-500和真实称重物体上取得最低质量误差；每场景仅测3个高斯过程选择的物体即可使其余物体误差再降25%以上。</td></tr>
<tr><td>2026-12-01</td><td>Anchorless Robot SLAM with UWB Radar: Per-Reflection AoA and Metric Loop Closure<br><a href='http://arxiv.org/pdf/2612.01307'>论文</a></td><td>本文提出一种无锚点UWB雷达SLAM系统，面向视觉退化环境下的机器人定位与建图。系统使用五个现成Qorvo IEEE802.15.4z收发器，每个接收器测量单次反射的距离与到达角，前端融合为概率占据子地图。
◆ 提出逐反射AoA估计与融合方法，无需定制天线阵列或依赖平台运动即可获得反射方位，并提升闭环有效性与地图精度。
◆ 提出基于相关网格匹配的度量闭环检测，利用最佳竞争对齐的得分裕度接受重访，提高闭环可靠性。
◆ 将闭环产生的度量约束加入位姿图优化，有效约束里程计累积漂移。
在454秒带MoCap真值和注入里程计噪声的数据上，最高噪声下闭环将ATE中位数从1.562米降至0.138米，闭环精度达98.4%，相对位姿误差为6.5厘米和2.7度。</td></tr>
<tr><td>2026-12-01</td><td>WorldClave: Extending Enclave Boundaries to Devices for Trusted Robotic Workloads<br><a href='http://arxiv.org/pdf/2612.00754'>论文</a></td><td>WorldClave提出基于RISC-V WorldGuard的TEE，将设备直接纳入单个软件节点的保护域，而非整台VM或两个世界，从而保护节点数据在DRAM和DMA路径中的明文暴露。
◆以统一命名空间下的World ID把节点代码与其设备绑定到该节点内存，实现节点级细粒度隔离。
◆虚拟化硬件32个WID以支持多节点，并揭示总线级身份回收必须跨核缓存撤销且不破坏共享区域主机与设备权限。
◆在开源WorldGuard实现中发现并修复缓存错误传播WID的三处缺陷，识别并硬件关闭驱逐通道，强调规范需明确TEE依赖的缓存行为。
◆在FPGA和QEMU上结合ROS 2验证，可在enclave内运行DDS并让节点与设备无主机共享内存，阻止被攻陷主机、未授权enclave和未注册设备，等待节点唤醒比Keystone快5倍。
◆以DMA设备驱动的SLAM与规划流水线在未改ROS 2客户端栈、单线程ROS 2子集下运行。</td></tr>
<tr><td>2026-11-28</td><td>KV-SLAM: Real-Time SLAM via Flexible KV Caching<br><a href='http://arxiv.org/pdf/2612.00050'>论文</a></td><td>KV-SLAM提出一种基于灵活键值缓存与现成几何模型的实时单目稠密SLAM系统，兼顾持续定位与建图规模控制。
◆采用有界局部缓存支持帧级跟踪，并用持久化全局关键帧地图保留更长历史。
◆当局部缓存几何支持不足时，从全局地图中选择视图，若视图足够则重建缓存。
◆若所选视图不足，则将当前帧加入关键帧，并由当前帧与全局视图共同构建缓存。
该机制使系统能在已建图区域持续定位，同时抑制关键帧无限增长。
系统在室内外基准上取得领先性能，并在单消费级GPU上于7-Scenes达到约35 FPS端到端实时运行。</td></tr>
<tr><td>2026-11-28</td><td>5th Workshop on Maritime Computer Vision (MaCVi): Challenge Overview<br><a href='http://arxiv.org/pdf/2611.38779'>论文</a></td><td>论文系统总结了第五届MaCVi研讨会中Diver3D、EURS和LOOKOUT三个海事视觉挑战的赛题、数据集、评分协议、基线方法与最终排名，并说明各赛道的验证方式。
◆ Diver3D构建3D声纳潜水员检测基准，最佳参赛者得分0.7602，揭示精确框重叠与方向估计仍是难点。
◆ EURS在Jetson AGX Orin的模型大小和算力约束下联合评估水下图像恢复与分割，突出嵌入式部署场景。
◆ LOOKOUT提出基于船载视频的单目视觉里程计挑战，最佳合格方案在20个测试片段上平均漂移9.15%，显著优于恒速参考的28.02%。
◆ 论文进一步分析测试标签暴露、排行榜反馈和部分复现对结果解释的影响，提升挑战结果的可信度与可复现性讨论。</td></tr>
</tbody>
</table>
</div>

<div align='right'><a href='#top'>↑ 返回顶部</a></div>

<h2 id='sfm'>SFM</h2>

<div class="table-container">
<table>
<thead><tr><th>日期</th><th>标题</th><th>摘要</th></tr></thead>
<tbody>
<tr><td>2026-11-30</td><td>Scaffold3D: SfM-Conditioned Pointmap Prediction for Multi-View 3D Reconstruction<br><a href='http://arxiv.org/pdf/2611.41905'>论文</a> | <a href='https://ethz-vlg.github.io/scaffold3d'>代码</a></td><td>论文提出Scaffold3D，一个以SfM为条件的多视图三维重建框架，将全局一致的SfM脚手架传播到稠密几何预测中。  
◆ 将图像patch对齐的SfM点token注入成对前馈pointmap预测器，在保留图像token推理能力的同时用显式SfM结构条件化稠密预测。  
◆ 针对成对pointmap在局部坐标系中预测的特点，采用全局对齐与SfM锚定项进行融合，提升多视图几何一致性。  
◆ 把SfM脚手架条件化确立为连接学习式pointmap预测与经典几何优化的实用接口。  
在ScanNet++、ETH3D、Tanks&amp;Temples及域外MV-dVRK上整体优于前馈重建、点token传播、深度补全和近期几何条件模型，低重叠与无重叠区域提升尤其明显。  
结果表明该方法在标准基准和跨域场景中均具竞争力，并为多视图三维重建提供了有效的SfM条件化范式。</td></tr>
<tr><td>2026-11-30</td><td>DesignOrbit: Exploring the Unseen Sides of a Design in Context from a Single Image<br><a href='http://arxiv.org/pdf/2611.41904'>论文</a></td><td>该论文针对建筑可视化中现有视频模型不足的问题，提出从单图及文本提示生成建筑在预期环境中360°轨道预可视化的DesignOrbit。  
◆ 系统提炼ArchVis输出需求，并据此设计新的训练流程。  
◆ 提出适合建筑师迭代设计流程的输入方式与上下文轨道视频生成模型。  
◆ 实现几何一致的未见侧面揭示，SfM评估中完整360°轨道成功率超最强基线3倍以上。  
◆ 真实建筑师用户研究中，DesignOrbit在超过90%的比较中被偏好。  
总体贡献在于将生成视频能力对齐实际ArchVis工作流，提升建筑方案快速原型与预可视化的可用性。</td></tr>
<tr><td>2026-11-30</td><td>Beyond Pairwise Similarity: Efficient Token Compression via Spatiotemporal Basis Construction in Video Large Language Models<br><a href='http://arxiv.org/pdf/2611.41374'>论文</a></td><td>论文指出仅靠token相似性不足以识别视频冗余，低相似token仍可能由其他token联合重构。为此提出免训练的MTRC压缩框架，通过构建紧凑时空基集合尽量保留视频信息。
◆ 设计时间选择模块TSM，用前帧保留token重构当前帧，并将难以重构的token加入候选池。
◆ 引入空间过滤模块SFM，用少量同帧token联合重构候选token，移除可共同表示的冗余内容。
◆ 通过TSM与SFM协同实现更高效压缩，且无需训练即可适配VLLM。
在四个基准和两个VLLM骨干上验证有效性与泛化性，LLaVA-OneVision上仅保留15%视觉token仍达未压缩模型100.2%平均准确率，并带来5.7倍LLM预填充加速。</td></tr>
<tr><td>2026-11-29</td><td>PerturbGS: Fast and Scalable Gaussian Splatting via Camera Perturbations<br><a href='http://arxiv.org/pdf/2611.39362'>论文</a></td><td>PerturbGS提出一种不依赖视角数量的快速可扩展3DGS重建框架，面向无位姿输入的稠密与稀疏视角。  
◆ 核心创新是将相机扰动作为暴露几何歧义的统一机制，在3DGS训练前和训练中均可使用。  
◆ 提出基于相机扰动的初始化CPI，通过扰动识别深度不一致点云并与重复点云一并剔除，获得紧凑初始化。  
◆ 提出基于相机扰动的自适应密度控制CPA，在输入与扰动视角下剪除低渲染贡献高斯，并按组致密化以抑制冗余增长。  
该框架在稠密视角下避免GPU显存耗尽，在稀疏视角下减少SfM配准失败及位姿和深度误差带来的伪影，生成更清晰的新视角。</td></tr>
<tr><td>2026-11-28</td><td>Keystone: Proper Refinement Matters More Than Accurate SfM Initialization<br><a href='http://arxiv.org/pdf/2611.39121'>论文</a> | <a href='https://keystone-refine.github.io/'>代码</a></td><td>论文提出Keystone，一个简单而通用的相机位姿精化框架，从任意方法（如VGGT等前馈重建网络）获得初始位姿，再利用局部特征匹配进行多轮三角化和Bundle Adjustment迭代优化。对于超出单次前馈处理范围的大场景，它将场景分成两组交叠块交替预测，并通过共享图像上的相似变换平均对齐到统一坐标系后整体精化。论文的核心发现是前馈位姿虽有噪声但已足够作为初始化，恰当的精化比追求高精度SfM初始化更重要。
◆ 以多轮三角化和Bundle Adjustment统一精化前馈、经典及混合初始化，显著缩小不同初始化间的精度差距。
◆ 设计交叠分块预测与相似变换平均对齐策略，使大场景和长视频能在统一框架中整体优化。
◆ 证明含噪前馈位姿足以支撑高精度重建，并在镜头畸变、长视频等挑战场景中优于经典SfM和更复杂的混合流水线，为后续研究提供强基线。</td></tr>
<tr><td>2026-11-26</td><td>LiteCalib: Fast, Model-Agnostic Single-View Camera Calibration<br><a href='http://arxiv.org/pdf/2611.36291'>论文</a> | <a href='https://kocurvik.github.io/litecalib'>代码</a></td><td>本文提出LiteCalib，一种快速且模型无关的单视图相机标定方法，核心是仅预测稀疏中间表示即可完成标定。
◆ 发现稀疏中间表示足以拟合相机模型参数，替代已有方法依赖的稠密逐像素场，从而显著提升速度并保持精度。
◆ 构建CommonsPano数据集，包含9891张宽松许可的公开全景图，并结合现有数据扩大训练规模。
◆ 在直接标定精度以及相对位姿估计、SfM和三维重建等下游任务上系统评估，验证方法较此前最优方法更快且更准确。
◆ 公开代码与数据集，便于复现和后续研究。</td></tr>
<tr><td>2026-11-26</td><td>Observability limits of nonrigidity screening in structure from motion<br><a href='http://arxiv.org/pdf/2611.30769'>论文</a></td><td>论文针对稀疏SfM默认静态场景、但变形仍可能产生看似合理重建的问题，指出现有重投影误差汇总忽略了误差在点与视角间的排列信息。
◆提出基于投影重投影残差的非刚性筛查诊断，先剔除可由小点/相机调整及随时间变化的简单空间趋势解释的成分，再衡量残差与固定时空模式的对齐。
◆该诊断仅使用一次估计的SfM重建，定位为筛查证据而非物理变形估计。
在四组合成管状数据中，它检出全部8个预设运动采集，而误差幅度汇总仅检出5或6个；每族阈值取其他三族最高静态分数，因此最高静态样本也会阳性。
在20个外观与流程变化的重建变体中，同阈值下保持19个阳性、1个数值弃权。
结果表明误差排列能揭示幅度汇总遗漏的不一致，可用估计相机、3D点和图像观测标记需进一步检查的合理重建。</td></tr>
<tr><td>2026-11-25</td><td>MERLoc: Robust Robot Localization in Dynamic Environments with Pose-Based Retrieval over 3D Gaussian Splatting References<br><a href='http://arxiv.org/pdf/2611.34932'>论文</a></td><td>MERLoc将单次度量3D高斯泼溅扫描转化为稠密的功能参考记忆，用于动态环境中的鲁棒机器人定位。
◆在机器人可达空间按目标密度采样并离线渲染参考视角，预编码后使推理阶段无需参考编码器。
◆采用基于位姿的检索，按空间邻近和观察方向选择参考，而非外观匹配，从而在存在先验时规避视觉歧义。
◆渲染的参考记忆优于由Structure-from-Motion定位的真实图像缓存，减少对真实图像采集的依赖。
◆在仿真和真实动态场景、一个经典与四个学习定位后端上，位姿检索多数匹配或优于外观检索，真实数据中九个后端/划分组合将位置RMSE降低15-60%。
◆系统可在Jetson Orin NX上以5 Hz板载运行，并支持导航策略在有人员走动和物体挪动的走廊中成功通行。</td></tr>
<tr><td>2026-11-25</td><td>End-to-End Image-Goal Navigation for Agile Quadrotors via Recurrent State Distillation<br><a href='http://arxiv.org/pdf/2611.34046'>论文</a></td><td>本文提出首个面向未知三维环境的端到端图像目标导航策略，直接输出四旋翼推力与角速率，无需SLAM、VO、SfM等状态估计或独立速度控制器。
◆创新点一：将单目图像目标导航从平面动作空间推进到敏捷四旋翼低级控制，实现图像到推力/角速率的直接映射。
◆创新点二：设计四阶段训练流水线，融合几何与运动监督、特权教师蒸馏和端到端强化学习微调，训练递归视觉策略。
◆创新点三：在未见环境中验证零样本真机部署，兼顾大规模仿真评测与真实室内飞行。
在1000次未见环境飞行中达到82.3%成功率、成功飞行平均终端位置误差0.10米，真机未见室内25次试验零样本成功率84%。</td></tr>
<tr><td>2026-11-25</td><td>Revisiting Monocular In-Hand Object Scanning: Dataset, Pose Estimation, and Surface Reconstruction<br><a href='http://arxiv.org/pdf/2611.33824'>论文</a></td><td>本文针对单目手机视频的手持物体扫描（IHOS），提出数据集、位姿估计与表面重建一体化框架，以推动非专家用户的3D数字化。作者构建ToysRUs高质量数据集，包含4K超高清单目视频拍摄的多样小雕像，为IHOS提供真实基准。研究揭示IHOS中SfM面临连续帧基线小、大视角长程帧特征匹配稀疏及动态手部遮挡等关键挑战。
◆提出按足够角度间隔采样子序列分别做SfM，并迭代拼接子轨迹为统一全局轨迹的位姿估计方案。
◆提出遮挡感知2D Gaussian Splatting，通过不透明度渲染并在手部区域省略不透明度损失实现高保真表面重建。
定量与定性实验表明，该框架在几何精度和光度保真度上显著优于神经隐式表示和3D基础模型等现有方法。</td></tr>
<tr><td>2026-11-24</td><td>ST-SfM: Spatio-Temporal Structure-from-Motion for Initialising 4D Gaussian Splatting<br><a href='http://arxiv.org/pdf/2611.32231'>论文</a></td><td>本文提出ST-SfM，一种面向同步标定多相机视频的稀疏时空SfM方法，为4D高斯泼溅提供包含运动信息的初始化。
◆ 将场景分为静态与动态两分支，分别估计静态三维结构和动态四维点。
◆ 静态分支在每相机时序中值图像上检测结构，经时序稳定性门控后沿极线匹配。
◆ 动态分支以视频体中的时空兴趣点为候选，用HOG3D描述，并仅在极线与时间均一致的候选间匹配。
◆ 采用拒绝不一致合并的并查集跟踪，并用RANSAC跨所有视角对三角化，得到静态3D点和含亚帧时间的动态4D点。
用ST-SfM所得稀疏4D点云初始化4D高斯泼溅。
在N3DV场景上，相较随机初始化，方法在PSNR、SSIM和LPIPS上均取得提升。</td></tr>
<tr><td>2026-11-23</td><td>Depth Completion as In-Context Tabular Regression<br><a href='http://arxiv.org/pdf/2611.38013'>论文</a></td><td>本文把深度补全重新表述为上下文表格回归，提出无需补全专用训练、无参数更新的TabDepth，从图像与少量深度测量逐像素预测深度。
◆仅用像素位置、颜色和自监督图像特征（均未见过深度），在NYUv2 500测量下取得0.117 m RMSE，接近零样本OMNI-DC的0.111 m并优于经典回归的0.168 m。
◆可融合现成单目深度网络输出，在NYUv2、VOID及四个未见数据集的20种合成模式设置上超过OMNI-DC。
◆无需任务特定改动即可处理深度超分辨和缺失区域。
◆揭示精度取决于测量对场景的覆盖与一致性，并解释OMNI-DC在真实LiDAR和SfM输入上仍更准。</td></tr>
<tr><td>2026-11-23</td><td>InitFree-SfM: When Initialization-Free Bundle Adjustment meets Learned Structure-from-Motion<br><a href='http://arxiv.org/pdf/2611.31516'>论文</a></td><td>本文针对无初始化BA从随机初始化联合恢复位姿与结构时优化目标与重建精度不匹配的问题，指出现有InitFree BA在现代SfM基准上难以获得准确重建，并表明引入学习度量深度可显著提升实用性。
◆提出完整无初始化SfM流程InitFree-SfM，融合学习对应、度量深度、深度一致轨迹构建与联合度量优化。
◆提出深度增强OSE目标dOSE，在OSE方向约束之外增加地标沿视线方向的定位约束。
实验表明该方法大幅优于现有InitFree BA，并在包括低重叠图像集的挑战场景中达到与成熟SfM流程相当的精度。
分析进一步挑战以往对代理目标的过度强调，揭示几何约束对准确重建起核心作用，OSE优化带来额外提升。</td></tr>
<tr><td>2026-11-19</td><td>SGAR: Feed-Forward 3D Reconstruction via Sparse Geometry-Guided Attention<br><a href='http://arxiv.org/pdf/2611.26493'>论文</a></td><td>论文针对前馈三维重建中密集全局注意力随视图数平方增长的问题，提出从运动恢复结构视角看多数密集计算并不必要，因为三维结构源于二维几何匹配区域。
◆提出SGAR，用几何相似性引导的稀疏注意力替代密集全局注意力，使每个patch token仅关注其他视图中少量相关token。
◆设计轻量级可学习key选择模块，预测跨视图token的三维邻近关系，从而为稀疏注意力选取几何相关token。
◆该方法具有通用性，可通过微调应用于不同前馈重建模型。
实验表明SGAR在稠密和稀疏方法中速度最快、稀疏方法中最准确，在1000视图下比密集注意力快至多12倍并保持稳定位姿精度，同等时间预算下重建更完整几何。</td></tr>
<tr><td>2026-11-19</td><td>Reference-Twist-Based Velocity-Domain Spatiotemporal Calibration for mmWave Radar, Event Camera, and IMU<br><a href='http://arxiv.org/pdf/2611.26083'>论文</a></td><td>论文针对毫米波雷达、事件相机与IMU跨模态标定中目标、特征、点云或位姿关联难以建立的问题，提出参考twist条件下的速度域时空标定框架。该方法利用刚性套件共享运动，将雷达多普勒、事件法向流和惯性测量回归到同一可信参考体twist，联合估计相对旋转、杆臂、时间偏移及传感器偏置与尺度，无需人工靶标、运动恢复结构或跨模态点云配准。
◆ 将参考体twist作为条件输入而非待标定传感器，建立参考条件化的速度域跨模态标定模型。
◆ 对比联合估计与参考条件估计，推导条件可辨识性、CRLB级协方差和偏差界，并明确条件信息有效的工况。
◆ 利用室内和森林轴分离运动数据系统评估初始化、时间对齐、运动退化、参考输入敏感性和残差一致性。
由于参考不增加物理可观性，估计仍受参考精度、同步、运动激励和投影多样性约束。</td></tr>
</tbody>
</table>
</div>

<div align='right'><a href='#top'>↑ 返回顶部</a></div>

<h2 id='image-matching'>Image Matching</h2>

<div class="table-container">
<table>
<thead><tr><th>日期</th><th>标题</th><th>摘要</th></tr></thead>
<tbody>
<tr><td>2026-12-03</td><td>Punctum: Selective Token Extraction and Evidence Adaptation for AI-Generated Video Detection<br><a href='http://arxiv.org/pdf/2612.05684'>论文</a></td><td>Punctum针对AI生成视频检测中稠密读出处理全token网格会混入冗余场景内容、抬高下游成本并稀释判别证据的问题，提出可接入多种预训练图像/视频骨干的选择性token提取与证据适配框架。
◆设计时空token选择模块，利用相邻时间片局部特征匹配后的大残差定位并优先选取信息量高的token，以缓解空间位移影响。
◆设计上下文引导证据适应模块，精炼被选特征并借助全局视频上下文指导其跨编码层融合，从而强化时序线索。
◆在融合特征空间中用标注源视频学习视频表示并引入真实参考评分，将相对真实训练表示的局部偏差视为生成证据。
实验表明Punctum仅用1.4%的token进行下游读出，即可超过全token读出和同预算均匀采样，并在多种预训练视觉编码器上稳定提升检测性能。</td></tr>
<tr><td>2026-12-02</td><td>MicroGlue: Local Feature Matching and Translation Estimation for Stitching Materials Micrographs<br><a href='http://arxiv.org/pdf/2612.03910'>论文</a></td><td>针对材料显微图像拼接中通用匹配器不适配、重复或弱纹理及光度差异易导致误匹配的问题，论文提出MicroGlue框架，用于相邻图块局部特征匹配与相对平移估计，以支撑大视野拼接和后续三维重建与定量表征。
◆ 将SuperPoint特征提取、经监督微调的LightGlue匹配器与位移分箱估计相结合，专门面向以平移为主的材料显微图块配准。
◆ 构建由普通COCO图像和材料显微图像生成的平移图像对，并用dark增强引入光度退化、用micro增强模拟显微成像暗角，提升训练数据对真实退化的适应性。
◆ 采用候选位移分箱而非直接回归来估计相邻图块间相对平移，增强平移配准的稳健性。
在600对独立采集的真实材料显微图块测试集上，MicroGlue较原始SuperPoint+LightGlue基线将SR@8和SR@13分别提升31.17和31.33个百分点。
结果表明该方法在材料显微图像平移配准上优于基线，为宽场显微拼接及后续分析提供了可行方案。</td></tr>
<tr><td>2026-12-01</td><td>Accurate and robust 3D reconstruction of wind turbine blade leading edges from high-resolution images<br><a href='http://arxiv.org/pdf/2612.01372'>论文</a></td><td>本文面向风电叶片前缘侵蚀监测，提出一种基于高分辨率图像的三维重建方法，以应对无纹理表面、背景运动和图像重叠有限等导致现有方法失效的挑战。该方法将单目深度估计与稠密图像匹配融入稀疏重建框架，显著提升了前缘三维重建的精度与鲁棒性。实验表明，其重投影误差较商业和开源稀疏三维重建软件至少降低38%。  
◆ 提出融合单目深度估计与稠密图像匹配的稀疏重建框架，提升无纹理、低重叠条件下的重建鲁棒性。  
◆ 实现优于商业和开源稀疏重建软件的精度，重投影误差至少降低38%。  
◆ 提出面向高斯泼溅的损失项，实现无缺失块的稠密重建并保留精细表面细节。  
总体而言，该工作为风电叶片前缘侵蚀监测提供了更准确、稳健且细节完整的三维重建手段。</td></tr>
<tr><td>2026-12-01</td><td>Booster++: Structured Context Learning for Local Descriptor Enhancement<br><a href='http://arxiv.org/pdf/2612.01161'>论文</a></td><td>针对局部描述子在大视角与光照变化、重复纹理下区分性下降，且现有描述子增强方法上下文聚合过于简化的问题，论文提出轻量级增强器Booster++。
◆ 将局部特征组织为紧凑且图像自适应的上下文原语，并显式建模原语间交互，从而为描述子提供更丰富的结构化上下文。
◆ 利用特征到原语的关联，为每个描述子选择性检索最相关上下文，在不改变下游匹配流程的前提下提升描述子区分性。
◆ 在多种局部描述子上实现一致性能提升，并支持资源受限设备上的实时增强，精度和计算效率优于现有描述子增强方法。
实验表明Booster++可作为一种轻量插件增强现有局部描述子，兼顾鲁棒性、实时性与集成便利性。</td></tr>
<tr><td>2026-12-01</td><td>UniMedMICS: Generalizing Training-free Universal Multimodal In-Context 3D Medical Image Segmentation<br><a href='http://arxiv.org/pdf/2612.01001'>论文</a> | <a href='https://github.com/ucsdbiag/UniMedMICS'>代码</a></td><td>UniMedMICS提出一个无需训练的通用多模态三维医学图像上下文分割框架，核心是将上下文先验生成与最终掩码预测解耦。
◆ 它先聚合互补上下文线索，再将其转化为稠密提示，交给现成交互式分割模型，而非直接迁移支持-查询对应关系。
◆ 它融合测试时优化配准的结构先验、局部特征匹配的域不变语义对应，以及视觉语言与空间上下文模型的解剖感知全局先验。
◆ 它引入轻量质量控制机制，在融合前对不可靠上下文分支打分并过滤，以提升严重分布偏移下的鲁棒性。
◆ 它将融合上下文转为多轴正负涂鸦和边界框提示，用nnInteractive完成全分辨率三维推理。
在CT、MRI及腹部、心脏、盆腔等七个数据集上，该方法在域内、跨域和跨模态（含CT-MRI）分割中达到最先进性能，提供了可扩展的标注高效方案。</td></tr>
<tr><td>2026-11-28</td><td>Keystone: Proper Refinement Matters More Than Accurate SfM Initialization<br><a href='http://arxiv.org/pdf/2611.39121'>论文</a> | <a href='https://keystone-refine.github.io/'>代码</a></td><td>论文提出Keystone，从任意方法获得的初始相机位姿出发，利用局部特征匹配进行多轮三角化和光束法平差迭代精化，核心观点是“正确精化比准确SfM初始化更重要”。
◆ 以通用的“初始位姿加多轮三角化与BA精化”替代日益复杂的经典SfM与前馈网络混合管线。
◆ 对大场景采用两个交错重叠分块预测，并通过共享图像估计的相似变换平均统一坐标系后整体精化。
◆ 同一简单框架可显著提升前馈、经典和混合初始化，并使三者精度趋于接近。
◆ 即使从前馈网络含噪位姿出发，Keystone在镜头畸变和长视频等挑战场景中也超过经典SfM及更复杂的混合管线。
因此，Keystone以简单且强性能成为精确3D重建和实用SfM系统的重要基线。</td></tr>
<tr><td>2026-11-28</td><td>OfficeTwin: Realizing 3D Reconstruction of Redundant Scenes through Partial Viewpoint Perception<br><a href='http://arxiv.org/pdf/2611.10241'>论文</a></td><td>OfficeTwin提出一种面向机器人原生采集的部分视角感知框架，可将不完整单目观测转化为可用于仿真的数字孪生。
◆它先施加度量与结构约束，为重建提供稳定的物理尺度与场景结构先验。
◆它利用办公室重复隔间的结构冗余，将重复实例配准到共享规范帧，并通过互补观测恢复单视角中被遮挡的几何，避免生成式幻觉。
◆它面向仿真就绪资产，输出每个隔间独立、水密且具有度量尺度的实体模型。
在真实办公室扫描中，该方法成功恢复每个隔间，优于前馈重建和生成式基线。</td></tr>
<tr><td>2026-11-26</td><td>BRIEF Parameter Analysis and the Colour Extension for Texture Classification<br><a href='http://arxiv.org/pdf/2611.36688'>论文</a></td><td>本文系统分析并将BRIEF适配于纹理分类，指出BRIEF可视为局部二值模式（LBP）的泛化形式，并据此研究其在纹理分类中的行为。
◆ 发现固定图像块尺寸下，当强度测试过载时BRIEF能取得更好的分类结果。
◆ 提出颜色扩展描述子C-BRIEF，可同时捕获纹理与颜色信息，且直方图长度短于其他描述子。
◆ 在RoTeB上与FV-CNN结果相当，并在CUReT、KTH-TIPS2-b和Outex_TC12数据集上取得最佳分类分数。
◆ C-BRIEF兼具快速、轻量特点，适合纹理分类应用。
总体而言，论文为BRIEF用于纹理分类提供了参数分析依据和颜色扩展新方法。</td></tr>
<tr><td>2026-11-26</td><td>HotSpotter to HardSpotter: Animal Re-Identification from Local Matches Above Chance<br><a href='http://arxiv.org/pdf/2611.36112'>论文</a></td><td>HardSpotter提出一种无需个体标签、且内在可解释的局部特征动物重识别方法，在精度上缩小了与传统监督端到端模型的差距。  
◆ 使用通用HesAffNet特征与HardNet8描述子，避免依赖大量已标注个体数据。  
◆ 通过为每个物种构建描述子库并拟合可逆归一化流，将描述子映射到近似正态分布，从而计算匹配的偶然水平以区分真实匹配与巧合。  
◆ 引入DINOv3局部token校验匹配特征是否来自同一身体部位，提升匹配可靠性。  
◆ 图像对聚合分数为所有被接受匹配的简单求和，保持方法可解释且易于可视化。  
在WildlifeDatasets的29个动物重识别数据集上，HardSpotter无需个体标签即取得显著更高的平均Top-1准确率，超过所有测试的监督与无监督方法，仅比监督方法WildFusion低不到1%。</td></tr>
<tr><td>2026-11-25</td><td>Automated open-set multi-view seahorse re-identification from underwater photograph sequences<br><a href='http://arxiv.org/pdf/2610.39857'>论文</a></td><td>论文提出面向水下照片序列的自动化开放集多视角海马重识别方法，并在35914张照片、474只野生海马的数据集上训练与评估。
◆ 构建大规模野生海马照片序列数据集，并统一处理物种分类、性别判定和开放集重识别任务。
◆ 将一次观察中的多张照片聚合起来，显著提升物种、性别和重识别性能。
◆ 物种与性别分类采用DINOv3嵌入的线性探针逐图分类，再对观察内照片的logits取平均。
◆ 重识别先用微调MiewID描述子检索候选，并用学习到的相关性分数对照片加权，再以ALIKED与LightGlue局部匹配和RANSAC几何校验重排候选。
◆ 用逻辑模型估计个体是否已在图库，并通过最大后验规则在最佳匹配身份与新个体之间决策。
观察级物种和性别平衡准确率分别达0.97和0.90；开放集重识别归一化准确率在图库含全部历史观察时为0.90，仅含一次观察时为0.83。</td></tr>
<tr><td>2026-11-24</td><td>Learning Agent States for Latent Action Modeling<br><a href='http://arxiv.org/pdf/2611.32017'>论文</a> | <a href='https://github.com/Mid-Push/Agent-State-LAM'>代码</a></td><td>论文指出，潜在动作模型若在纠缠智能体物理状态与背景、持续外观等视觉上下文的空间中推断动作和预测转移，潜变量会编码与动作无关的信息。为此提出Agent-State LAM，联合学习紧凑的智能体状态表示和建模其转移的潜在动作。
◆联合学习紧凑智能体状态与潜在动作，使动作推断和前向预测共享同一紧凑状态空间。
◆提出空间匹配时间判别SMTD，利用冻结局部视觉特征进行空间灵活匹配，并按最强局部匹配为帧打分以区分源帧与邻近帧。
◆通过让背景和持续外观在帧间仍可匹配而降低其判别性，促使表示聚焦智能体不断演化的物理状态。
实验在干扰控制任务和六个真实机器人视频数据集上验证了动作恢复、下游控制与世界模型预测的改进。</td></tr>
<tr><td>2026-11-22</td><td>Separating Action Allocation from Image Matching in Visual Token Routing<br><a href='http://arxiv.org/pdf/2611.29477'>论文</a></td><td>论文将视觉token路由中的“动作分配”与“图像匹配”两个因素拆开评估，以解释平均分提升究竟来自更优匹配还是更频繁使用高分辨率。  
◆ 提出在每类任务内固定动作计数，并将路由分配与同动作、同图像的随机配对比较，从而分离匹配收益与动作频率影响。  
◆ 发现在ChartQA和TextVQA等权设置下，Qwen2.5-VL-3B/7B均从匹配中获益，但相对任务表的动作频率带来更大损失，7B上分别为1.71点增益和3.95点损失。  
◆ 通过替换CARES选择的连续分辨率进行检验，发现这种外部选择在7B上也会降低质量。  
◆ 当请求带有任务标签时，任务表比离散路由器高1.92点，并在完整7B请求上平均节省31.76毫秒。  
◆ 核心创新是揭示路由收益的关键分解，并说明任务级动作分配表在带标签场景下更有效且更省时。</td></tr>
<tr><td>2026-11-20</td><td>Which Dwarf Is This? Doppeldwarf-306 and Near-Identical Instance Retrieval<br><a href='http://arxiv.org/pdf/2611.27490'>论文</a></td><td>论文发布Doppeldwarf-306：波兰弗罗茨瓦夫306尊青铜小矮人雕像的1691张开放许可照片，多数属同风格系列且记录摄影师，为近似相同实例检索提供新基准。
◆ 构建视觉高度相似的小雕塑细粒度检索数据集与留一查询协议，补充以地标为主的实例检索评测。
◆ 无训练冻结DINOv2最近邻首名准确率达93.1%，13个骨干最佳94.7%，并发现候选翻倍仅约降0.8个百分点。
◆ 证实按用户附近雕像过滤会被随机子采样高估；位置作权重可在25米模拟用户下把DINOv2从93.4%提至98.7%。
◆ 隐藏摄影师后局部特征匹配将DINOv2从81.8%提至85.5%并改善DINOv3；比较前两名候选在90%已知接受率下把未知误接受率从38.3%降至19.6%。</td></tr>
<tr><td>2026-11-19</td><td>LBW-NPS: A Local Band-Weighted Noise Power Spectrum Loss for Texture-Preserving Low-Dose CT Denoising<br><a href='http://arxiv.org/pdf/2611.25548'>论文</a></td><td>本文提出一种面向低剂量CT去噪的局部频带加权噪声功率谱损失LBW-NPS，在抑制噪声的同时更好地保留参考图像局部纹理。  
◆ 以重叠Hann窗局部patch内谱能量比较替代全局池化谱匹配，缓解区域纹理差异被平均忽略的问题。  
◆ 每个有效patch对三个频带的加权平方对数能量差进行约束，并与L1重建项联合训练。  
◆ 该方法无需组织特异性损失条件，且不改变原有U-Net去噪架构。  
◆ 通过patch尺度消融及肺、软组织、骨区域评估，验证局部频带功率匹配的有效性。  
实验表明，在220张测试切片上，LBW-NPS使64×64评估窗内相关局部谱差距较池化频带加权NPS降低31.9%，PSNR无统计显著变化，并在未参与损失的平均NPS频率和GLCM指标上降低均匀软组织误差。  
因此，其核心贡献是提升区域纹理一致性而不牺牲去噪架构与整体保真度。</td></tr>
<tr><td>2026-11-15</td><td>Mock Observations: Morphological Analysis of Galactic Bars in IllustrisTNG Simulations<br><a href='http://arxiv.org/pdf/2611.19884'>论文</a></td><td>论文利用IllustrisTNG的TNG100/TNG50生成匹配SDSS观测条件的合成r波段图像，并以统一的源分割、形态分类和等相椭圆拟合流程比较z~0.1星系棒的统计与性质。结果显示SDSS、TNG100、TNG50全局棒分数约为26.68%、24.96%、13.42%，TNG100在约10^10至10^11.2太阳质量与SDSS较一致但更高质量偏高，TNG50多数质量段偏低。
◆构建了从模拟图像、观测条件匹配到统一形态测量的可比框架，系统比较模拟与SDSS的星系棒。
◆揭示棒分数差异与核球集中度和盘尺度相关：TNG100高n核球偏少且大质量盘更延展，TNG50高n核球偏多。
◆量化了棒长定义的系统偏差，发现外椭圆率下降估计R0.85max系统大于椭圆率峰值估计。
◆强调观测条件、样本选择和棒识别方法对棒分数与棒长推断的影响，并指出SDSS分辨率可能低估棒分数。</td></tr>
</tbody>
</table>
</div>

<div align='right'><a href='#top'>↑ 返回顶部</a></div>

<h2 id='sensor-calibration'>Sensor Calibration</h2>

<div class="table-container">
<table>
<thead><tr><th>日期</th><th>标题</th><th>摘要</th></tr></thead>
<tbody>
<tr><td>2026-12-03</td><td>Skip the Calibration Dance: Targetless Multi-Eye Hand-Eye Calibration from Routine Robot Motion<br><a href='http://arxiv.org/pdf/2612.06050'>论文</a></td><td>论文提出MEMS-HEC，用日常机器人运动实现无标靶多眼多尺度手眼标定，解决短运动片段尺度独立未知、难以单独标定的问题。
◆ 将多眼多尺度短片段汇聚到相对位姿图中联合估计，实现无需标定靶标的常规运动标定。
◆ 设计旋转半正定松弛、平移与尺度精确凸规划的两阶段求解器，并在每阶段检查最优性。
◆ 给出秩与零空间可辨识性测试，明确剩余歧义仅为刚体平移或绕运动固定点的尺度放大。
实验表明，相较各数据集更优的单尺度基线，方法将平均旋转误差降低73%至78%，平移误差在Gazebo降低98%、EuRoC降低72%、AUTOLab 01降低9%。
在AUTOLab 01上旋转SDP以数值精度认证全局最优，同时发现局部求解器100次随机启动中有3次陷入严格次优极小。</td></tr>
<tr><td>2026-12-02</td><td>Rehearse Before You Act: Closed-Loop Scene Reconstruction for Robotic Manipulation<br><a href='http://arxiv.org/pdf/2612.04330'>论文</a> | <a href='https://github.com/yy-yi/StageCraft'>代码</a></td><td>提出免训练的智能体框架StageCraft，让机器人在执行前先“排练”动作，从而把隐含的空间假设变为可检查对象。
◆ 构建可重置的铰接3D场景沙盒，支持基于RGB、深度、掩码、相机标定和机器人状态的任务相关场景迭代重建。
◆ 设计闭环排练机制，排练失败后检查原因并修正动作或场景，再重新规划。
◆ 在执行前审查轨迹是否满足任务准则，并校验源观测时效与速度限制，执行观测再反馈更新场景。
◆ 用排练与执行证据持续保留和精炼可复用场景资产、铰接模型与技能。
在34类任务46个实例上成功21个（45.65%），排练占控制步骤61.6%，共享成功下较Agent-as-Policy减少55.7%手臂动作命令和12.0%原生步骤。</td></tr>
<tr><td>2026-12-02</td><td>Checkerboard No More: Camera Self-Calibration from Robot Kinematics<br><a href='http://arxiv.org/pdf/2611.41721'>论文</a></td><td>本文提出HECK机器人-相机自校准方法，摆脱传统棋盘格和人工标定流程，可直接用于已记录数据。  
◆仅需深度图像、关节配置和机器人模型，无需棋盘格或真实标注数据。  
◆通过渲染候选变换下的机器人模型并与观测深度比较，用全仿真训练网络估计相机外参。  
◆利用机器人不同构型下变换固定而形状变化的特点，跨多个关节配置验证候选变换。  
◆训练强化学习策略在机器人可移动时主动选择信息量更高的构型，提高标定效率。  
◆完全无需真实训练数据，在三种真实设置中取得低于2厘米的中位误差，AUC较最强RGB基线提升8至29点。  
实机同等观测预算下，HECK使76%的25个相机放置误差低于2厘米，而棋盘格流程仅为40%。</td></tr>
<tr><td>2026-12-02</td><td>A 360 Vision Dataset for Two-Wheeler-Centric Autonomous Driving in Mixed Traffic<br><a href='http://arxiv.org/pdf/2611.35802'>论文</a></td><td>本文提出Indi2Go，一个面向两轮车视角印度混合交通的360度视觉数据集，由电动滑板车搭载六个标定外部RGB相机采集前后侧及后方场景。  
◆构建约九小时原始录制筛选出的1080个场景、69段独立录制、59657个六相机时间戳关键帧和143万张图像，并包含中间扫描帧。  
◆提供相机标定、基于GPS/IMU/视觉惯性里程计的时间戳自车位姿，以及按录制不相交划分的训练、验证和测试集。  
◆给出自车运动预测基准：利用两秒离线位姿历史的多层感知机将三秒平均位移误差从恒速基线的3.684米降至3.327米。  
◆提出位姿历史分类器进行横向运动预判，宏F1达0.643，显著高于恒转弯率基线的0.394。  
◆建立38类、200场景人工核验2D检测基准，并评估单目深度一致性和车训练检测与规划模型的零样本迁移。</td></tr>
<tr><td>2026-12-01</td><td>RACE: Real-Time Adaptive Camera Calibration via Control Theory<br><a href='http://arxiv.org/pdf/2612.02807'>论文</a></td><td>本文提出RACE框架，用于从流式视觉观测中连续在线估计相机内参，以应对热效应、机械扰动、变焦对焦等引起的内参漂移。
◆将在线相机标定建模为自适应估计问题，并给出严格的稳定性与收敛性保证。
◆提出基于Lyapunov稳定的自适应更新律，在已知几何、无噪声和持续激励条件下实现全局指数收敛并恢复真值。
◆不同于批量优化、启发式自标定和学习方法，RACE直接处理流式数据，无需训练数据、光束法平差或微调。
◆将RACE与ORB-SLAM3耦合，并通过小增益输入输出分析刻画联合系统稳定性。
在EuRoC、TUM RGB-D和EuRoC-Raw等实验中，RACE收敛快且抗内参漂移，耦合系统在初始扰动和中途扰动下分别最多降低中位ATE 23.58%和47.18%。</td></tr>
<tr><td>2026-11-29</td><td>SoftCorr: Differentiable Local Correlation for Single-Frame Targetless LiDAR-Camera Calibration<br><a href='http://arxiv.org/pdf/2611.39839'>论文</a> | <a href='https://github.com/yuhyun00/SoftCorr'>代码</a></td><td>论文针对单帧无目标LiDAR-相机标定中固定分块局部相关目标粗糙、依赖搜索且初始化敏感的问题，指出粗糙性源于分块划分而非相关统计量本身。
◆提出SoftCorr，将局部相关转化为每点六个充分统计量的连续累积，通过双线性splatting和可分离核在每像素放置可估计单元，使目标几乎处处可微并将标定转为下降优化。
◆方法仅需在KITTI固定一组常数，即可零调整迁移到四个基准，显著提升收敛成功率。
◆控制实验表明性能增益最大来源是可微目标本身，而非额外网络或场景重建。
在KITTI 400次单帧标定中SoftCorr收敛365次，优于复跑先验工作的238次；从22.33度初始位姿开始为310次对121次。
代码已开源。</td></tr>
<tr><td>2026-11-27</td><td>UniFoS: Unifying 3D Foundation Priors with Stereo Geometry for Real-Time Human Gaussian Splatting<br><a href='http://arxiv.org/pdf/2611.37087'>论文</a></td><td>UniFoS提出一个前馈框架，将3D基础模型先验与立体几何统一，用于标定和未标定场景下2K实时人体高斯泼溅，兼顾几何保真、跨视角一致性与渲染效率。
◆ 利用冻结的3D基础模型获取粗深度与相机预测，并可选用输入相机位姿作为条件，为后续重建提供全局几何初始化。
◆ 设计轻量迭代深度细化模块，以显式立体约束将过度平滑的基础深度转化为细节保留且跨视角一致的几何。
◆ 针对未标定场景提出相机自校正策略，无需真值相机监督即可提升极线一致性。
◆ 构建轻量高分辨率高斯渲染模块，预测像素对齐高斯图以实现逼真人体的实时渲染。
实验在合成与真实上半身人体数据上验证了领先性能，并在沉浸式显示系统中实现2K下标定与未标定分别30 FPS和15 FPS渲染。</td></tr>
<tr><td>2026-11-26</td><td>LiteCalib: Fast, Model-Agnostic Single-View Camera Calibration<br><a href='http://arxiv.org/pdf/2611.36291'>论文</a> | <a href='https://kocurvik.github.io/litecalib'>代码</a></td><td>本文提出LiteCalib，一种快速且模型无关的单视图相机标定方法，核心是证明仅预测稀疏中间表示即可替代稠密逐像素场，在保持精度的同时显著提升速度。
◆ 用稀疏中间表示完成标定，避免稠密逐像素场预测，从而大幅提高推理效率并保持精度。
◆ 构建并公开CommonsPano数据集，包含9891张宽松许可全景图，并结合现有数据扩大训练规模。
◆ 在直接标定精度及相对位姿估计、SfM、三维重建等下游任务上系统评估，验证方法显著更快且更准确。
实验表明该方法在速度和精度上均优于此前最先进方法。代码和数据集已公开。</td></tr>
<tr><td>2026-11-25</td><td>Most of the Way There: Turning a Strong Video Prior into an Action-Conditioned World Model<br><a href='http://arxiv.org/pdf/2611.34435'>论文</a></td><td>论文提出Dianjing，用最小适配把强视频先验转化为动作条件世界模型，解决视频生成语义合理但不保证具体动作物理后果的问题。
◆采用统一物理动作条件，将机器人动作直接注入强视频先验。
◆只在决定运动与布局的高噪声层集中训练，并保留原生历史条件。
◆冻结33B MiniMax H3骨干，仅训练0.34%参数，用约65小时双 embodiment 机器人视频且无需额外机器人预训练或相机标定。
消融表明，噪声级训练分配比动作进入网络的方式更关键。
在WorldOracle上五条评测中四条最佳、AgiBot-Long第二，说明强视频先验已走完大部分路，轻量动作接地即可释放真实预测潜力。</td></tr>
<tr><td>2026-11-24</td><td>Reading Geometric Anchors: Viewpoint Generalization in Imitation Learning for Robotic Manipulation with RGB-Only Deployment<br><a href='http://arxiv.org/pdf/2611.32162'>论文</a></td><td>本文提出ReGeoAnch几何锚定模仿学习框架，旨在仅用RGB部署时提升机器人操作策略的视角泛化能力。
◆构建机器人基座坐标系下的全局锚与夹爪坐标系下的局部锚，为不同视角提供共享物理参考。
◆提出解耦外观引导几何读出，通过点到锚聚合在锚周围获得可比且稳定的几何表示，超越逐点对应。
◆设计锚到策略读出模块，以视角不变的机器人状态查询视角相关外观并选择任务相关锚，仅用几何值形成最终策略读出。
◆引入跨视角读出一致性，对齐源视图与合成目标视图的策略读出方向。
在MetaWorld和ManiSkill3的12个操作任务上，该方法相较基线提升了视角泛化性能。</td></tr>
<tr><td>2026-11-23</td><td>FGSCalib: Targetless Camera-LiDAR Extrinsic Calibration from Foreground Segmentation<br><a href='http://arxiv.org/pdf/2611.30935'>论文</a></td><td>论文提出FGSCalib，一种无需标定靶标的相机-LiDAR外参标定方法，可利用场景中任意运动物体对固定安装的相机-LiDAR对进行周期重标定，避免靶标导致设备停用。
◆ 不依赖物体类别，仅通过各传感器分离运动前景与静态背景，并利用正确外参下LiDAR前景点应投影到相机前景的一致性进行标定。
◆ 将相机掩膜转化为边界邻近场，采用两阶段模拟退火在选定帧对上搜索外参，无需测量初始外参，随机初始化也能得到相近结果。
◆ 方法同时适用于旋转式和非重复扫描LiDAR，并在21个仿真场景和72个真实场景（9组相机-LiDAR、8个场景）上验证。
仿真中位误差为5.3 cm和0.19°；真实数据中位误差为9.5 cm和0.9°，五轮取最低成本时72个场景中51个满足18 cm/1.8°容差，优于多数基线并接近单次人工标定。</td></tr>
<tr><td>2026-11-23</td><td>Active Observation for Robust Visual Servoing in Robotic Manipulation<br><a href='http://arxiv.org/pdf/2611.30658'>论文</a></td><td>论文提出面向双臂机器人抓取的主动观察视觉伺服框架，由一臂携带RGB-D相机作为主动观察者、另一臂执行抓取，以缓解接近阶段遮挡对闭环控制的干扰。观察者在可行共享视图工作空间内重定位，以保持或恢复目标与夹爪同时可见的共享视图，并在可见性下降时暂停工作臂进行恢复。
◆提出两阶段主动视点策略，将高精度RGB-D轴与任务相关误差分量对齐，提高初始伺服精度。
◆设计遮挡触发的探索模块，暂停工作臂并按观察质量评分候选视点，以恢复共享目标-夹爪视图。
◆利用单幅RGB-D图像同时检测目标与夹爪并构造相对伺服误差，避免对两个独立变换估计做差分带来的误差放大。
在双6-DoF Piper平台使用开放词汇检测器和文本提示、无需任务微调或演示，每物体50次随机试验取得94%抓取成功率，优于反应式视点基线76%和固定相机64%，严重遮挡触发后平均1.8±0.6秒恢复。</td></tr>
<tr><td>2026-11-23</td><td>StereoVLM: Binocular Vision-Language Models for Metric 3D Spatial Reasoning<br><a href='http://arxiv.org/pdf/2611.27915'>论文</a></td><td>本文提出StereoVLM，首个几何感知双目视觉语言模型，面向标定双目观测下的度量3D空间推理。
◆ 设计从跨视图对应与视差估计到标定条件度量深度感知、再到语义空间推理的分层学习范式，使模型直接学习可迁移的3D表征。
◆ 发现视差监督在未见环境中的泛化显著优于直接双目深度监督，为几何监督选择提供依据。
◆ 构建Stereo3D-Bench三级基准，覆盖点级几何到物体级空间推理，StereoVLM-8B取得95.17%深度δ1和66.98物体级均分。
◆ 干预实验证明性能提升依赖有效跨视图几何而非额外视觉token或语义先验，且分层几何监督在五个空间基准平均提升3.54分、RoboCasa操作成功率提升4.3个百分点。</td></tr>
<tr><td>2026-11-20</td><td>Quantitative Measurement of Pavement Distress based on Vehicle Camera and Perspective Correction<br><a href='http://arxiv.org/pdf/2611.27728'>论文</a></td><td>本文提出一种无需现场相机标定的车载相机路面病害定量测量方法，可直接从车辆图像获取长度、面积等指标。  
◆ 基于车道检测识别四边形感兴趣区域并构建透视变换矩阵，实现车载图像透视校正。  
◆ 利用道路标线比例和指定尺度进行尺寸校正，并可估计所选区域的实际宽度。  
◆ 将校正图像与目标检测算法结合，在无需现场标定下直接输出病害定量测量，并支持同一相机图像的低人工批量处理。  
该方法仅依靠图像信息完成车辆相机标定，避免额外现场实验，适合大规模车载图像数据处理。  
实测路面修补长度与路面摩擦数据趋势一致，为车联网产生的大量未标定道路图像提供了实用解决方案。</td></tr>
<tr><td>2026-11-20</td><td>GGDriver: Glance at What Is Shared, Gaze at What Differs for Perception-Free Planning<br><a href='http://arxiv.org/pdf/2611.27330'>论文</a></td><td>GGDriver提出“共享初看、差异凝视”的端到端规划机制，使每个候选轨迹选择与自身相关的视觉证据，而非所有轨迹共用同一压缩场景表示。
◆以全局共享场景特征生成轨迹假设，实现高效初看。
◆将每条轨迹投影为相机视图中的走廊掩码，在骨干原生分辨率上关注路径对齐的patch特征，用于轨迹细化与评分，且仅依赖预测轨迹和相机标定。
◆在评分阶段再次按最终提案投影，并沿自身路径取证排序；消融表明该凝视用于排序的增益大于仅用于细化，路径对齐patch优于随机或全patch注意力。
该方法可接入学习寄存器、感知监督BEV网格和粗粒度图像token网格三类规划器，并稳定提升规划分数。
在ViT-S骨干且无感知标签下，于WOD-E2E、NAVSIM-v1/v2和Bench2Drive分别取得8.110、94.2 PDMS、48.6 EPDMS和72.18闭环驾驶分数。</td></tr>
</tbody>
</table>
</div>

<div align='right'><a href='#top'>↑ 返回顶部</a></div>

<h2 id='robot-vlm'>Robot VLM</h2>

<div class="table-container">
<table>
<thead><tr><th>日期</th><th>标题</th><th>摘要</th></tr></thead>
<tbody>
<tr><td>2026-12-03</td><td>Agentic Policies: A Tutorial<br><a href='http://arxiv.org/pdf/2612.06301'>论文</a></td><td>本文提出“智能体策略”教程，主张不依赖大规模机器人数据训练基础模型，而是把现成语言或视觉语言模型与设计者构建的执行框架结合，让模型在闭环中凭常识推理决定感知与动作。
◆形式化智能体策略及其运行循环，明确设计者需提供模型、工具、提示和运行时等组件。
◆给出仿真Push-T任务上的最小实现与逐步代码，并提供在线交互版本供读者构建和测试自己的策略。
◆系统梳理复杂智能体策略的三大挑战：物理世界接地、不重训模型下的持续学习、黑盒系统安全性，并用代码扩展展示不足与设计权衡。
◆总结尚未解决的设计张力和后续步骤，包括可在线将智能体策略应用于仿真机械臂的网站。
该教程降低了构建机器人策略的门槛，并提供了可复现、可扩展的实验路径。</td></tr>
<tr><td>2026-12-03</td><td>S$^2$Mem: From Sparse Cues to Decision-Relevant Memory in Vision-Language-Action Models<br><a href='http://arxiv.org/pdf/2612.06133'>论文</a></td><td>针对长时程机器人操作中关键视觉线索短暂、动作监督稀疏且易依赖当前视野的双稀疏问题，论文提出记忆框架S²Mem，使VLA策略能够保留、解释并主动利用历史视觉证据。
◆ 多尺度事件记忆：融合近期视觉窗口、DCT编码的本体历史与动态关键帧库，在驱逐时依据视觉线索和回溯运动保留关键帧。
◆ 表征保持适配：用LoRA约束VLM更新、同时充分适配动作专家，以保留历史读出，且无需辅助VQA或子任务文本监督。
◆ 掩码过去事件重建：训练记忆查询恢复冻结DINOv2特征所编码的掩码历史事件，以补偿稀疏动作监督。
在RoboTwin-MeM、RMBench及两个双臂平台七个真实场景中取得SOTA，成功率分别为96.3%、85.3%和80.9%，显著优于EventVLA等基线。
反事实视觉历史干预达到92.0%目标切换准确率，证实模型在闭环中确实依赖过去视觉证据。</td></tr>
<tr><td>2026-12-03</td><td>ADLIB: Agentic Motion Adaptation on Demand for Humanoid Loco-Manipulation with Improvised Behaviors<br><a href='http://arxiv.org/pdf/2612.05833'>论文</a></td><td>ADLIB提出一种按需推理的人形移动操作运动自适应系统，核心是让机器人判断何时只需调整当前运动、何时必须重新决策。  
◆ 将“做什么”与“怎么做、何时做”解耦：语言代理从运动库选择运动，快速非生成式视觉语言决策模型负责在线编辑并触发重想。  
◆ 决策模型在场景变化时静默重编辑运动以适配环境，仅当无可适配编辑时才请求语言代理重新规划，避免每步调用慢速语言模型。  
◆ 系统仅依赖机载RGB-D感知且无需任务特定训练，可直接部署到真实人形。  
在15个含移动目标、多步策略和快速动态的仿真任务中成功率达80.7%，显著高于两类近期智能体策略的最高36.7%。  
消融表明静默重编辑贡献主要优势，而无编辑可行时重想仍必要；真实人形上完成抓取摆动香蕉、桌下取玩具和将瓶子放到人持盘子等即兴行为。</td></tr>
<tr><td>2026-12-03</td><td>What Transfers to Action: Linking VLM Capabilities to VLA Performance<br><a href='http://arxiv.org/pdf/2612.05699'>论文</a></td><td>本文提出VLM-VLA系统研究框架，检验VLM能力是否以及如何传递到下游VLA策略性能。作者构建VLM-VLA-Bench评估与操作相关的VLM能力，并用VLM-VLA-Analysis的相关与干预分析连接基准表现和闭环成功率，发现更高VLM得分可对应更高下游成功率。
◆ 提出面向操作相关能力的VLM-VLA-Bench基准及VLM-VLA系统分析框架。
◆ 结合相关分析与干预分析，证明VLM基准表现可帮助预测下游VLA闭环性能。
◆ 通过激活修补发现反事实骨干特征会使VLA动作预测向反事实对应偏移，揭示能力持续影响动作的机制。
◆ 发现VLM能力相关通道位置可通过简单线性映射部分预测动作敏感VLA通道位置。</td></tr>
<tr><td>2026-12-03</td><td>When Does a Small VLA Pay Off? A Controlled Study of SmolVLA and Diffusion Policy on PushT<br><a href='http://arxiv.org/pdf/2612.05650'>论文</a></td><td>本文在消费级GPU和单一窄任务PushT上受控比较SmolVLA与Diffusion Policy，揭示小VLA的价值取决于控制变量与配置方式。
◆ 采用固定起点100回合评估、3个训练种子和配对显著性检验，系统比较两种策略的成功率、鲁棒性与计算成本。
◆ 发现在等训练步数下SmolVLA明显优于Diffusion Policy（42%对10%），且所需演示更少。
◆ 指出SmolVLA默认冻结视觉编码器的配方在像素噪声和缺失训练指令时会崩溃，而等训练计算下Diffusion Policy可与之匹敌。
◆ 证明仅适配视觉编码器即可让SmolVLA成为最准确、最鲁棒策略（68%成功率，扰动下54%至61%），等计算下至少不逊于Diffusion Policy。
◆ 表明Diffusion Policy的表观推理成本可用10步DDIM采样消除，笔记本GPU上每动作块仅212毫秒。
论文还发布代码、配置和逐回合结果以支持复现。</td></tr>
<tr><td>2026-12-03</td><td>NavBrain-VLN: A Self-Evolving and Collaborative System for Vision-Language Navigation<br><a href='http://arxiv.org/pdf/2612.05398'>论文</a></td><td>NavBrain-VLN提出面向连续室内环境的视觉语言导航系统，将训练期自进化学习与决策时可选协作推理相结合。  
◆ 采用难度引导监督学习、策略执行纠错和路线感知在线强化学习，形成自进化训练流程。  
◆ 构建含970,209条指令条件决策样本的多源语料，覆盖HM3D、MP3D、R2R、RxR和ScaleVLN。  
◆ 推理时导航策略默认执行，并可请求冻结通用VLM验证缓存提案或进行最多三个高层像素目标决策的有界修正。  
◆ 在R2R-CE val-unseen达79.3%/82.5%，RxR-CE达83.8%/87.7%，并展示仅仿真训练后离线机载单前视策略30次试验26次成功。</td></tr>
<tr><td>2026-12-03</td><td>UC-SLAM: A Multimodal SLAM Framework Integrating 4-D Millimeter-Wave Radar and LiDAR for Adverse Weather and Complex Road Conditions<br><a href='http://arxiv.org/pdf/2612.05393'>论文</a></td><td>本文提出UC-SLAM，一种面向复合恶劣天气、低照度和路面冲击的环境自适应多传感器SLAM框架，通过雷达与LiDAR可靠性协同提升定位建图鲁棒性。
◆提出统一雪剔除策略USP，将距离一致的静态雷达支持设为最高优先否决权，并结合帧级保护调节点集。
◆提出仅残差雷达平面细化RAPR，融合雷达支持与LiDAR平面法向评估位姿残差，同时在持久地图中保留LiDAR平面参数。
◆提出天气自适应雷达加权WARW，用静态回波比自质量因子缩放雷达残差，静态支持不足时降至数值下限。
◆引入视觉语言模型VLM，根据RGB图像选择场景相关传感器设置。
实验在14个DIDLM序列和6个NTU4DRadLM常规序列验证，DIDLM平均平移ATE RMSE为7.86m，优于Fast-LiVO2的9.32m，并生成更清晰雨景地图。</td></tr>
<tr><td>2026-12-03</td><td>Robots Should Not Start Over<br><a href='http://arxiv.org/pdf/2612.05284'>论文</a></td><td>论文提出SnowBall框架，核心贡献是让机器人把过去执行记录转化为可复用经验，而不是每个新任务从零开始。◆记忆代理将执行记录转化为条件案例和可复用知识，为冻结VLM提供适用条件与支持证据。◆VLM依据这些上下文判断历史经验如何应用于当前场景，并在需要时进行新测量以调整动作。◆动作反馈会驱动记忆代理修订经验，形成“经验指导执行、执行精炼经验”的递归闭环。仿真和真实机器人评估显示，SnowBall在RoboDojo平均成功率达56.50%，固定经验库使held-out任务平均成功率从27.3%提升到35.5%。结果还表明后续成功Franka试验控制决策更少，并支持跨任务、跨具身复用，说明机器人不应在新任务中反复从头开始。</td></tr>
<tr><td>2026-12-03</td><td>From Visual Questions to Execution: Learning Embodied Agents via Evidence-Grounded Agentic Post-Training<br><a href='http://arxiv.org/pdf/2612.05163'>论文</a></td><td>本文提出EviPilot，一个通过统一代码式训练框架连接视觉推理与环境交互的VLM，使智能体能主动获取并利用视觉证据执行任务。
◆ 构建持久Python工作区，让模型可组合感知与空间工具、对工具输出进行计算并复用中间结果。
◆ 采用冷启动监督微调加可验证答案奖励驱动的智能体强化学习，训练模型何时调用工具、如何整合输出并依据反馈修正。
◆ 训练时保持视觉输入固定但推理过程交互化，模型执行代码、检查反馈并迭代修正计算，从而学习证据使用能力。
◆ 无需训练期模拟器rollout即可迁移至VIGIL和EmbodiedBench，在12个视觉基准和闭环具身评估中优于同一框架下的基座VLM。
轨迹分析显示任务依赖的工具使用、反馈引导修正和基于更新观察的证据获取；在VIGIL任务上额外RL还能继续提升性能。</td></tr>
<tr><td>2026-12-03</td><td>Post-Grasp Retrieval in Cluttered Scenes via Zero-Shot VLM-guided Spatial Reasoning and Active Perception<br><a href='http://arxiv.org/pdf/2612.04919'>论文</a> | <a href='https://github.com/HFTshoon/post-grasp-retrieval.git'>代码</a></td><td>论文提出一种面向杂乱场景的抓取后扰动感知取出框架，在目标已接触、支撑或受约束于周围物体时选择安全的3D取出方向。
◆ 创新性地将抓取后取出建模为扰动感知的方向选择问题，减少对周边物体的意外干扰并避免过度保守规划。
◆ 设计体素主动感知模块获取信息量更高的视角，并利用VLM聚合把图像级方向推理转化为3D取出方向场。
◆ 结合TSDF几何评分筛选方向，在语义合理性与几何可行性之间取得平衡，并提升对不完整几何的鲁棒性。
实验表明该方法在仿真和真实场景中均降低环境扰动并保持高抓取后成功率，相比cuRobo在不完整几何下平移和旋转扰动分别降低48.9%和37.8%，相比FetchBench模仿学习基线分别降低56.8%和51.3%。</td></tr>
<tr><td>2026-12-03</td><td>PAT: A Local Physical Agent That Teaches Its Own VLA<br><a href='http://arxiv.org/pdf/2612.04896'>论文</a> | <a href='https://lukelin-web.github.io/pat-website/'>代码</a></td><td>PAT提出一种本地物理智能体，在“视觉语言编排器—VLA执行器”的分层框架内训练自身的VLA，以应对模糊或知识密集型指令、多步任务与恢复问题。
◆执行器自举：让VLA通过完成编排器给出的子目标进行自我提升。
◆编排器蒸馏：训练本地视觉语言模型承担编排器角色，从而无需云API。
实验在三个仿真器的八个基准上显示，PAT相对单独VLA最高提升21.5个百分点。
使用同一蒸馏编排器时，自举在新生成任务上相对冻结VLA提升8.0至13.1个百分点，在无仿真成功信号时提升7.8个百分点。
核心创新在于分层智能体可仅凭自身成功经验改进VLA，无需新增专家示范。</td></tr>
<tr><td>2026-12-03</td><td>Repair2Skill: A Vision-Language-Action Framework for Robotic Furniture Repair<br><a href='http://arxiv.org/pdf/2612.04796'>论文</a></td><td>论文提出Repair2Skill，一个面向机器人家具维修的视觉-语言-动作框架，聚焦维修规划与基于仿真的执行验证。针对维修任务所需的故障定位、反向依赖推理和安全交互，系统将轻量感知、依赖建模与受约束语言模型规划相结合。
◆ 采用轻量SSDLite-MobileNetV3检测器，并基于程序化生成的合成损伤数据训练，实现损坏部件检测与可靠的部件-损伤关联。
◆ 构建面向维修的依赖图，并利用受约束大语言模型在固定动作词汇和严格JSON模式下生成结构化维修计划，保证确定性解析与可行性。
◆ 在PyBullet仿真环境中用运动学动作原语验证并可视化计划，实现动作顺序与依赖消解的可解释验证。
实验表明真实图像达到76.8% mAP、严格约束下100%有效计划生成，并在多样维修场景中稳定完成仿真验证，说明轻量受约束的视觉语言管道可支撑有限域自主维修规划。</td></tr>
<tr><td>2026-12-02</td><td>LangSteer: Inference-Time Steering of Generative Policies with Language-Derived Value Maps<br><a href='http://arxiv.org/pdf/2612.04646'>论文</a> | <a href='https://github.com/MIT-CLEAR-Lab/LangSteer'>代码</a></td><td>LangSteer针对语言条件操作将语义理解与运动生成耦合、面对新场景或新表述需重训且泛化差的问题，提出将语义任务指定与低层运动生成解耦。它用视觉语言模型在推理时把每条指令转换为3D场景上的价值图，并将价值图梯度注入生成策略的去噪循环来引导动作，无需修改或微调原策略。在CALVIN上，该方法对π0.5和3DDA在四类系统指令扰动下成功率最多仅降3.1个百分点，而语言条件基线最多降50.4个百分点、最难轴低至16.3%，仿真与真机实验也验证了空间和旋转偏好满足能力。创新点包括：
◆ 解耦语义任务指定与低层运动生成，使指令解析不损害动作生成。
◆ 用视觉语言模型生成3D场景价值图，把语言偏好落地为场景约束。
◆ 在策略去噪循环中注入价值图梯度，实现免重训的推理时策略转向。</td></tr>
<tr><td>2026-12-02</td><td>OrganizeIt: Compiling Generated Images into Tidy Tabletop Arrangements<br><a href='http://arxiv.org/pdf/2612.04581'>论文</a></td><td>本文提出 OrganizeIt，用视觉与常识先验完成开放式桌面整理：VLM 把简短指令转为逐物体计划，图像生成器渲染整洁预览，系统据此执行。
◆ 关键洞察是整洁性同时取决于物体间空间关系和单体放置与位姿，独立配准只恢复后者，未耦合误差会导致行列和对齐不齐。
◆ 设计双通道解析预览：VLM 通道将关系结构编译为带开放度量参数的安排程序，感知通道用重建网格配准填充间距、偏移和离轴朝向等参数。
◆ 评估完整程序可联合求解所有目标位姿，使放置与关系按构造成立，并由同一程序驱动执行。
◆ 构建数据集，含 1000 个人工验证的杂乱-整洁配对，覆盖 74 种活动、100 类物体和 766 个资产，并提出开放式成对评估协议。
◆ 三个独立 VLM 评审均方向性偏好 OrganizeIt，整洁度至少领先 SG-Bot 17.8 分且获人类研究支持；相对单通道消融的整洁胜率至少高 32.9 分，并在四个桌面域完成真实机器人试验。</td></tr>
<tr><td>2026-12-02</td><td>CASC: Cross-Attention Safety Critic for Failure Prediction and Mitigation<br><a href='http://arxiv.org/pdf/2612.04466'>论文</a></td><td>本文针对通用驾驶策略在高不确定性和延迟下碰撞率远高于人类、且现有方法把失败简单视为成功二元补集的问题，研究VLA能否从底层VLM潜状态预测自身安全失败。作者提出交叉注意力安全评论器CASC，用于预测下游动作专家的失败分布并评估候选轨迹安全值。
◆ 将安全失败预测建模为下游动作专家失败分布与候选轨迹安全值的联合预测，而非简单二分类。
◆ 把VLM的键值缓存确立为预测和缓解不安全行为的可用资源。
实验表明CASC的失败预测强于基础模型基线、探测方法及VLA自身VLM。仅增加一次候选采样并用CASC对动作专家动作排序选择，即可将失败率降低15%，实现主动预测与缓解。</td></tr>
</tbody>
</table>
</div>

<div align='right'><a href='#top'>↑ 返回顶部</a></div>

<h2 id='robot-visual-semantic-recognition'>Robot Visual Semantic Recognition</h2>

<div class="table-container">
<table>
<thead><tr><th>日期</th><th>标题</th><th>摘要</th></tr></thead>
<tbody>
<tr><td>2026-12-03</td><td>RoboMo: Bridging Humanoid Motion Generation and Whole-Body Dynamics via a Motion-Tracker-Guided Differentiable World Model<br><a href='http://arxiv.org/pdf/2612.06159'>论文</a></td><td>本文提出RoboMo，一个条件驱动的全身运动生成与控制框架，旨在从高层任务指令实现自主稳定的类人机器人全身运动，减少对预规划轨迹或遥操作的依赖。
◆采用模态特定表示分别提取文本语义与音乐分层时序特征，并以其引导潜在空间条件扩散模型去噪生成潜在运动序列。
◆设计运动掩码机制统一条件运动生成与运动预测，从而支持长时程全身运动生成。
◆提出语义分解与上下文条件运动预测，将长文本指令拆分为局部语义段，并生成具有平滑过渡的连续运动段。
◆构建由运动跟踪策略引导的可微机器人世界模型，对生成运动进行动力学rollout，并将跟踪误差反传以把运动分布优化至动态可行区域。
文本驱动运动与音乐驱动舞蹈实验验证了方法能生成多样、长时程全身运动，仿真和真机结果进一步表明物理反馈优化提升了生成运动的物理可执行性。</td></tr>
<tr><td>2026-12-02</td><td>Efficient Multi-View 3D Perception by Dynamic Layer Selection (DLS3D)<br><a href='http://arxiv.org/pdf/2612.03469'>论文</a></td><td>针对多视角3D感知中ViT主干计算量大、现有token选择仍保留全部层的问题，论文提出DLS3D。
◆ 通过分析ViT各层特征表示，揭示显著层间冗余，将效率优化从token级扩展到层选择级。
◆ 提出相似性感知的动态层选择方法，在推理时按任务相关性选择层，减少激活参数与计算量。
在3D目标检测中，DLS3D在三种方法上降低激活参数34%至42%、GFLOPs 9%至22%、推理延迟19%至22%，性能与SOTA token选择方法相当。
在BEV语义分割中，它降低激活参数27%、推理延迟24%，mIoU保持相当。
总体而言，该方法无需改变现有架构即可加速多视角3D感知，为高效部署提供了新思路。</td></tr>
<tr><td>2026-12-01</td><td>Investigating the Robustness of Multi-Model Driving Perception to a Joint Physical Patch<br><a href='http://arxiv.org/pdf/2612.02676'>论文</a></td><td>本文提出并演示一种面向多任务驾驶感知的物理对抗贴片系统，证明单个可打印路面伪影能同时破坏光流、单目深度估计和语义分割。作者在扩散模型潜空间优化贴片，使其外观自然可打印并保持跨任务对抗效果，同时用机器人小车实时展示三类模型输出与同步感知失效。
◆ 提出单一物理贴片跨任务联合攻击多模型感知流水线。
◆ 利用扩散模型潜空间优化兼顾视觉合理性与可打印性。
◆ 构建实时机器人演示验证光流、深度和分割同步失效。
◆ 强调从多任务系统层面而非孤立模型评估物理对抗鲁棒性。</td></tr>
<tr><td>2026-12-01</td><td>What and Where: Side-Decoupled Language-Image Pre-Training<br><a href='http://arxiv.org/pdf/2612.02243'>论文</a></td><td>论文针对CLIP式视觉编码器在物理世界中语义与空间能力相互牵制的问题，提出受生物视觉“what/where”分离通路启发的SdLIP视觉基础模型。
◆ 在单一编码器内将视觉表示解耦为完整patch tokens与少量可学习composer tokens，避免语义和空间信息在同一token中相互挤占。
◆ 让composer tokens与patch tokens交互，并通过图文对上的captioning监督与语言对齐，承担语义“what”表示。
◆ 保留patch tokens并通过与预训练SSL backbone进行空间对齐，维持空间“where”信息。
该方法在深度估计和语义分割上超过DINOv3，在通用VQA上匹配SigLIP2，并取得最佳整体空间智能且显著提升机器人智能。
这些结果表明，在一个编码器内将“what”和“where”解耦到互补token集合，是面向物理智能增强视觉表示的有效路径。</td></tr>
<tr><td>2026-11-29</td><td>Filtering Framework for Aircraft Localization During Taxiing Using Semantic Segmentation<br><a href='http://arxiv.org/pdf/2611.40163'>论文</a></td><td>本文提出面向机场滑行阶段的视觉定位端到端框架，将语义分割与贝叶斯滤波结合，为不依赖卫星导航的备份定位提供概率化绝对位置估计和校准不确定性。
◆ 创新性地先用主成分分析压缩高维分割掩码，再送入滤波器，降低维度并保留关键信息。
◆ 采用事后多元Student-t分布迁移对位置估计进行概率校准，使报告的不确定性更可靠。
◆ 发布首个公开的基于视觉的机场场面定位数据集，包含1万对静态图像-掩码和120条轨迹。
◆ 在60条模拟测试轨迹上取得中位横向误差0.07米、纵向误差1.95米和期望校准误差0.045，验证了精度与校准性能。</td></tr>
<tr><td>2026-11-28</td><td>TriLICT: Native LiDAR Image and Camera Fusion for Robust Semantic Segmentation<br><a href='http://arxiv.org/pdf/2611.38897'>论文</a></td><td>论文提出TriLICT，一种面向鲁棒语义分割的原生LiDAR图像与相机融合框架。
◆创新性地系统探索原生多通道LiDAR图像与RGB图像的融合语义分割，突破传统3D点云到2D图像投影的局限。
◆提出TriLICT双流Transformer架构，通过并行编码器分别处理三通道LiDAR图像和相机RGB输入，实现有效的密集预测融合。
◆系统训练并评估不同模态组合及昼夜场景，验证LiDAR主动感知在夜间RGB退化时具有显著互补优势。
◆构建并公开一个同步RGB与多通道LiDAR图像的标注语义分割数据集，促进多模态感知研究。
实验表明，在ViT-Base/16骨干下夜间mIoU由52.6%提升至74.0%，白天性能与RGB基线相当。</td></tr>
<tr><td>2026-11-27</td><td>Perception Modules Meet End-to-End Driving<br><a href='http://arxiv.org/pdf/2611.38219'>论文</a></td><td>本文提出一种连接模块化与端到端自动驾驶的方法，将感知模块作为训练阶段的教师，把视觉骨干网络token压缩为紧凑且面向驾驶的表示，从而在不增加推理时感知模块的情况下提升端到端驾驶模型。
其核心机制是利用感知监督蒸馏驾驶相关视觉信息，并保持方法对驾驶模型骨干的通用性。
◆ 语义分割引导：采用门控自编码器从图像patch token中去除与驾驶无关的背景成分。
◆ 目标检测引导：将检测对象和规划轨迹相似的场景级register token在表示空间中拉近。
作者在ViT和ResNet-34六种端到端模型上验证方法有效性，NAVSIM实验显示所有模型一致提升，如DrivoR提升1.4 EPDMS、DiffusionDrive提升1.0 EPDMS。
同时，该方法推理开销极小，说明感知教师可在训练期增强端到端模型而无需部署时额外感知计算。</td></tr>
<tr><td>2026-11-26</td><td>CoHiD: Confidence-Aware Hyperbolic Image-to-LiDAR Distillation for LiDAR Representation Learning<br><a href='http://arxiv.org/pdf/2611.38061'>论文</a></td><td>CoHiD提出一种面向LiDAR表征学习的置信度感知双曲图像到LiDAR蒸馏框架，在不依赖密集3D标注的情况下，将预训练视觉基础模型的语义知识迁移到LiDAR表征中。
◆ 创新性地将跨模态特征嵌入单位Poincaré球的双曲空间，并以双曲径向距离作为置信度代理，从而突出信息量高的教师信号、抑制不确定监督。
◆ 设计像素到点、超像素到超点以及全局对齐三种互补尺度的蒸馏，实现细粒度、区域级和场景级语义知识的选择性结构化迁移。
◆ 通过超像素到超点对齐降低对单点对应误差的敏感性，增强跨模态语义一致性与蒸馏鲁棒性。
在五个大规模自动驾驶基准设置上的实验表明，CoHiD提升了下游LiDAR语义分割性能，并在数据损坏和跨域偏移下表现出更强鲁棒性。</td></tr>
<tr><td>2026-11-25</td><td>Ask to Land: Learning a Mask-Conditioned Open-Vocabulary Landing Policy via Differentiable Physics<br><a href='http://arxiv.org/pdf/2611.34020'>论文</a></td><td>本文提出Ask to Land，一种掩码条件框架，使四旋翼能根据自然语言描述降落到静态或随机运动的各类平台。  
◆ 将冻结的开放词汇感知前端YOLO-World与MobileSAM同可微物理学习控制策略集成，实现语言提示到闭环降落的端到端衔接。  
◆ 以实时、任务无关的语义分割掩码作为策略输入，不依赖文本嵌入或类别标签，无需目标特定微调即可选择并降落到提示目标。  
◆ 利用BPTT优化控制策略，并设计兼顾视觉对齐、高度自适应下降速度和稳定控制的奖励函数。  
◆ 策略在下降过程中持续跟踪动态目标运动，支持随机移动平台的闭环着陆。  
真实世界部署验证了方法对多种用户指定静态与移动物体的有效着陆能力。</td></tr>
<tr><td>2026-11-24</td><td>A 3D Simulator for Passive SPAD Imaging<br><a href='http://arxiv.org/pdf/2611.33498'>论文</a></td><td>本文提出面向被动SPAD成像的3D仿真管线，可生成带相机运动与语义标签的真实光子探测数据，为低光感知模型提供合成训练来源。
◆ 将可控场景几何与运动同传感器观测模型耦合，显式建模光子散粒噪声、暗计数和空间串扰。
◆ 通过标定光子计数比较和三项下游任务的零样本仿真到真实迁移，验证仿真管线的有效性。
◆ 仅用合成SPAD数据训练的分类器在低于2 lux真实低光记录上无需微调即达高精度；仅用仿真相机扫掠训练的模型在0.5和5.0 lux、20度和30度真实旋转估计中平均绝对旋转误差小于1度；合成稠密标签训练的语义分割模型可直接用于真实低光记录。
该模拟器因此为真实SPAD感知提供了实用的带标注训练数据来源。</td></tr>
<tr><td>2026-11-18</td><td>Does the Action Matter? Probing Action-Conditioned Semantic Forecasting as a World Model for Autonomous Driving<br><a href='http://arxiv.org/pdf/2611.24840'>论文</a> | <a href='https://github.com/binayksingh/does-action-matter'>代码</a></td><td>论文核心贡献是提出并检验动作条件语义预测是否真正依赖动作，而非仅评估预测精度与规划性能。作者比较特征级与输入级动作条件模型和无动作输入的相同模型，用测试时动作干预和分割指标量化动作依赖性，并在合成环境、Cityscapes、BDD100K及跨车辆平台上验证。实验表明执行动作带来的mIoU提升有限，而错误动作会显著降低性能甚至低于无动作模型；真实数据上特征级条件比输入级条件更依赖动作约1.6倍，说明精度增益不能代表动作依赖强度。
◆提出以测试时动作干预衡量动作条件世界模型依赖性的评估框架。
◆系统比较特征级与输入级动作条件方式，并揭示真实数据与合成环境中的依赖差异。
◆发现预测精度与动作依赖强度解耦，为自动驾驶世界模型评估提供新准则。</td></tr>
<tr><td>2026-11-18</td><td>ALIVE: Bring Foundation Features to Life with Events<br><a href='http://arxiv.org/pdf/2611.24579'>论文</a></td><td>论文提出ALIVE，一种基于事件的方法，在两次图像观测之间增量更新视觉基础模型特征，避免反复运行昂贵的图像编码器。
◆ 利用后续事件对冻结DINOv3编码器提取的多层锚点图像特征进行传输与校正，实现基础模型特征的持续刷新。
◆ 设计轻量级特征更新器，仅用合成数据端到端训练，无需下游任务监督，并可零适配直接迁移到真实事件流。
◆ 在检测、语义分割和深度估计等五个任务-数据集设置中，ALIVE在所有指标上均优于所有评估的基于事件方法。
在DSEC上，当锚点帧已过时200ms，ALIVE使检测提升30.9 mAP、分割提升11.6 mIoU、深度AbsRel改善15.9%。
相比图像重编码，ALIVE减少82.4% FLOPs并将延迟降低2.5倍。</td></tr>
<tr><td>2026-11-10</td><td>HiPFuse: Real-Time LiDAR Semantic Segmentation for Robotic Perception on Edge Devices<br><a href='http://arxiv.org/pdf/2611.14025'>论文</a> | <a href='https://github.com/haiyang2022/HiPFuse'>代码</a></td><td>本文提出HiPFuse，一种面向边缘设备机器人实时感知的点-BEV融合LiDAR语义分割框架，在单帧扫描中兼顾点级细节与二维空间上下文。
◆ 设计跨水平尺度的点与高度划分BEV特征交换机制，减少BEV列内不同标签表面混合。
◆ 采用固定高度分配保留独立垂直聚合组，并用同一3D单元目标对初始BEV特征进行辅助监督。
◆ 引入双尺度BEV上下文模块，从更粗网格获取更广空间上下文。
在SemanticKITTI和MCD上分别达到63.7%和62.5% mIoU，Jetson AGX Orin上达14.2和22.4 FPS，超过10 Hz扫描率，并验证室内适用性。
仅替换固定机器人系统中的基线语义前端，即可使两个室外序列ATE RMSE平均降低10.6%，SemanticKITTI闭环召回提升8.7个百分点，语义地图道路标注更连续。</td></tr>
<tr><td>2026-11-06</td><td>ATLAS: A Multi-Procedure Benchmark and Context-Aware Model for Surgical Anatomy Segmentation<br><a href='http://arxiv.org/pdf/2611.10182'>论文</a> | <a href='https://github.com/TimJaspers0801/ATLAS'>代码</a></td><td>本文针对微创手术解剖识别受限于小型单术式数据集和自然场景分割方法的问题，提出跨术式数据集与上下文感知视频分割模型。
◆ 构建ATLAS-120k数据集：含100段手术视频、121,018帧、14种腹腔镜与机器人辅助术式及41类，标注流程融合人工标注、跟踪传播和外科医生审核。
◆ 提出ATLAS模型：基于域内基础模型嵌入，加入术式与手术阶段上下文查询，并用帧间查询传播形成短期记忆。
实验表明ATLAS在分割精度和时序一致性上优于自然图像及域内基础模型，ViT-L达Dice 0.70且76.2 FPS实时；消融验证上下文查询提升精度、查询传播提升时序一致性。
它还能零样本在CholecSeg8k上匹配专用模型，并在AutoLaparo阶段识别上优于SurgeNet初始化，相关权重、标注和工具已开源。</td></tr>
<tr><td>2026-11-03</td><td>Role-based Effectiveness of an Epistemic Uncertainty Estimate in Training Models for Semantic Segmentation of 3D LiDAR Point Clouds<br><a href='http://arxiv.org/pdf/2611.05569'>论文</a></td><td>本文系统研究认知不确定性估计在3D LiDAR点云语义分割训练中的多重作用，而不仅将其用于提升精度。
◆首次将显式建模的认知不确定性同时作为额外输入特征和逐样本置信权重引入分割训练，比较其不同角色效果。
◆在四个跨机载与移动采集的大规模LiDAR基准上，采用空间不相交训练测试划分，并对比PointNet++、RandLA-Net及其不确定性增强版本进行统一评估。
◆实验表明不确定性感知建模可提升平均IoU，并恢复基线完全漏判的少数类。
◆在一半配置中，该方法还改善了预测误差与估计不确定性之间的对齐，以Patch Accuracy versus Patch Uncertainty衡量。
总体贡献是揭示不确定性可作为分割流程中的多角色信息，而不仅是精度提升装置。</td></tr>
</tbody>
</table>
</div>

<div align='right'><a href='#top'>↑ 返回顶部</a></div>

<h2 id='robot-vpr'>Robot VPR</h2>

<div class="table-container">
<table>
<thead><tr><th>日期</th><th>标题</th><th>摘要</th></tr></thead>
<tbody>
<tr><td>2026-11-27</td><td>Localization Is Sufficient for GPS-Denied Aerial Navigation<br><a href='http://arxiv.org/pdf/2611.37888'>论文</a></td><td>论文将无GPS无人机闭环导航形式化为连续POMDP，在未知起点、无预设航线、定位链无惯性里程计且无训练条件下，仅凭序列观测和预获取参考图到达已知目标。
◆提出有限样本信念集中界，揭示定位精度由地形显著性与参考图陈旧性之差决定，控制器只能通过选择裕度采样位置影响收敛速率。
◆给出匹配下界，证明裕度近均匀时绕行收益受地图决定因子限制、陈旧性主导时绕行完全无效，并指出裕度剧变区间可能受益但现有基准未覆盖。
◆实证表明定位是约束瓶颈，提出以现成基础模型描述子加权粒子滤波并直接指向目标的零训练方案，在SwissView和xBD上达到0.91/0.60，优于最强RL基线0.76/0.36和SLAM+A流程的0.51/0.08，且地图老化时优势扩大。
◆发现四种主动定位机制在两基准上无提升且常降低效率，支持理论预测。</td></tr>
<tr><td>2026-11-26</td><td>LAPSE: An Egocentric Indoor Benchmark for Continual Visual Place Recognition across Scenes and Illumination<br><a href='http://arxiv.org/pdf/2611.35750'>论文</a></td><td>LAPSE是一个面向室内跨场景与跨光照的自我中心持续视觉位置识别基准，弥补室内VPR评测不足。作者用四足机器人自主采集五个日常场景，其中四个场景分别有亮/暗两次遍历，另有一条仅亮走廊；真值由每次遍历重定位到先验LiDAR地图获得，并用独立AprilTag参考验证轨迹精度。对2016—2026年十三种方法的评测显示，同场景同条件检索结果紧密聚集，而亮到暗跨会话检索精度更低且方法间差异扩大一倍以上；数据集和评测代码将发布。
◆ 提出面向室内跨场景与跨光照的自我中心持续VPR基准LAPSE。
◆ 构建四足机器人自主采集的亮/暗配对遍历与仅亮走廊多场景数据。
◆ 采用LiDAR地图重定位真值并用AprilTag独立验证，支持以场景和光照为序列轴的持续VPR评测。</td></tr>
<tr><td>2026-11-18</td><td>What Should Visual Place Recognition Be Invariant To? Rethinking Condition Invariance in Visual Place Recognition<br><a href='http://arxiv.org/pdf/2608.06847'>论文</a></td><td>这篇论文针对长期视觉位置识别（VPR）中的关键问题展开研究，指出当前VPR方法在匹配过程中容易受光照、天气、季节等条件信息干扰，可能依据条件相似性而非地点身份进行检索。

◆ 提出Distractor-Augmented Recall（DAR）评估指标，通过向数据库注入干扰图像来分离和量化干扰物的影响，揭示现有方法在标准Recall@1下的排名与DAR@1排名存在显著差异。

◆ 提出对VPR描述子进行条件抑制，采用INLP和LEACE方法去除描述子中编码的照明、天气、季节等条件信息。

◆ 在11种VPR方法和6个数据集上的实验表明，条件抑制普遍提升DAR@1性能而不降低标准R@1，证实抗干扰鲁棒性与标准检索性能是相互独立的维度。

该研究的核心贡献在于揭示了VPR模型&quot;识别地点还是识别条件&quot;这一被忽视的问题，为构建更鲁棒的VPR系统提供了新的评估框架和解决方案。</td></tr>
<tr><td>2026-11-16</td><td>Beyond Appearance: Where Forest Visual Place Recognition Actually Fails<br><a href='http://arxiv.org/pdf/2611.21996'>论文</a></td><td>本文在WildCross基准上以MegaLoc为外观基线，系统评估时序、语言、结构与几何上下文能否超越纯外观森林视觉位置识别，并分析各表示的失效边界。
◆ 构建统一评估框架，联合考察score/descriptor序列匹配、视觉语言描述与重排、场景图及LiDAR深度茎干图等多类上下文表示。
◆ 发现同向重访中score-space序列匹配在高精度区显著优于单帧基线，100%精度下召回率由50.9%升至71.6%，而descriptor-space反而降至36.5%。
◆ 揭示其余上下文缺乏稳定增益：描述地点判别力有限、重排受初始候选表约束、茎干图即使有LiDAR深度仍较弱。
结论表明森林VPR的瓶颈不仅在外观相似，更在于上下文表示的判别力与候选覆盖不足。</td></tr>
<tr><td>2026-11-14</td><td>Breaking Déjà Vu: Independent Auditing of Visual Place Recognition through Vision-Language Reasoning<br><a href='http://arxiv.org/pdf/2607.12818'>论文</a></td><td>本文针对真实部署中VPR匹配阈值依赖标注验证数据、环境变化下不可靠的问题，提出独立的后检索验证框架Visual Place Recognition Auditing。
◆ 将视觉语言模型引入VPR验证，通过联合推理查询图像与候选图像实现实例级匹配审核，而非依赖传统置信度或固定阈值。
◆ 该方法无需架构特定置信度、数据集相关阈值或部署环境先验知识，可作为独立模块对现有VPR方法进行事后验证。
◆ 在六个基准数据集上结合五种先进VPR方法和四种视觉语言模型进行系统评估。
结果显示，该方法相较先进方法平均提升recall@1 13.6%，将误接受率降至12%，同时保持精度高于95%、覆盖率高于75%。
这提升了环境变化和安全关键场景下VPR部署的可靠性。</td></tr>
<tr><td>2026-11-03</td><td>Sparse Anchors for Visual Multi-Session Registration in Changing Environments<br><a href='http://arxiv.org/pdf/2611.05084'>论文</a></td><td>论文面向变化环境下的视觉多会话注册，将新查询会话轨迹对齐到已有参考地图，解决显著视觉与结构变化导致跨会话对应仅部分可用的问题。  
◆提出以稀疏但可靠的绝对位姿锚点结合会话内相对位姿约束，通过鲁棒位姿图优化完成整条查询轨迹的注册。  
◆利用视觉地点识别、局部特征匹配和几何验证生成绝对对齐假设，并用序列一致性剔除不一致假设以保留锚点。  
◆采用高斯特征场上的特征度量对齐对锚点进行细化，提高绝对约束精度。  
◆在HILTI26的15个跨会话实验上验证，1米召回率达94.4%、5米召回率达100.0%，优于独立图像定位和直接SfM几何注册。  
总体贡献是证明即使仅部分查询会话存在可靠跨会话对应，稀疏可靠锚点也能实现准确且完整的轨迹注册。</td></tr>
<tr><td>2026-10-26</td><td>VPR-Space: A Benchmark for Visual Place Recognition in Space Analog Domains<br><a href='http://arxiv.org/pdf/2610.35642'>论文</a> | <a href='https://github.com/rfechner/VPR-Space}$'>代码</a></td><td>论文提出VPR-Space，一个面向地外表面及太空模拟域的视觉地点识别新基准，用于评估VPR在特征贫乏环境中的能力。
◆收集了16个基于太空模拟域现有数据的VPR数据库-查询数据集，覆盖环境、视角变化和光照条件等多类挑战。
◆提出一种面向下游SLAM价值的VPR真值生成方法，利用先进相对位姿估计器集成性能构建GT矩阵，替代固定位姿阈值判定。
◆系统评估了9种先进VPR方法，结果显示现有方法仍有较大提升空间，并为未来研究指明方向。
该工作还公开了数据集预发布版本，为月球或火星等极端环境下的VPR与SLAM研究提供评测基础。</td></tr>
<tr><td>2026-10-12</td><td>Removing the Compute Bottleneck for Event-based Visual Place Recognition with Spiking Neural Networks<br><a href='http://arxiv.org/pdf/2610.16022'>论文</a></td><td>本文针对事件视觉地点识别下游仍采用稠密类帧计算、丢失低延迟优势的问题，提出在普通CPU上数十微秒内完成查询的稀疏脉冲神经网络方案。
◆ 采用加性STDP训练两层SNN，使权重矩阵形成强双峰分布，便于激进幅度剪枝。
◆ 推理时仅读取查询活跃像素对应的剪枝权重，避免稠密计算和无效访存。
◆ 由于存活权重幅度接近均匀，神经元打分简化为匹配突触的整数计数，而非加权求和，从而降低单查询延迟。
◆ 该稀疏计算规模小到可常驻CPU片上高速缓存，支持低延迟执行。
在三个事件VPR基准上，该方法召回超过LENS，延迟降低5.5至6.2倍至数十微秒，并匹配稠密版本和SAD基线召回，同时读取权重少10倍，表明事件输入与学习权重的稀疏性已可用于传统处理器低延迟推理。</td></tr>
<tr><td>2026-10-07</td><td>Fast and Robust Teach-and-Repeat Navigation Using MixVPR Visual Place Recognition*<br><a href='http://arxiv.org/pdf/2610.09631'>论文</a></td><td>本文针对现有深度学习 teach-and-repeat 导航计算量大、实际部署受限的问题，提出了基于 MixVPR 视觉地点识别的新型导航系统。该系统面向长期移动机器人导航，可在非结构化和动态环境中完成定位与重复路径跟踪。  
◆ 将现代视觉地点识别方法 MixVPR 引入 teach-and-repeat 框架，实现快速且鲁棒的视觉定位。  
◆ 在保持与先进系统相当的导航精度和鲁棒性同时，显著降低计算与硬件需求。  
◆ 通过真实室内外环境测试验证了系统的通用性，使其适合多种机器人平台和实际应用。  
实验表明，该系统兼具高精度、强鲁棒性和低部署门槛，为实用化 teach-and-repeat 导航提供了高效方案。</td></tr>
<tr><td>2026-09-28</td><td>MarsLab: A Martian Rover Simulator for Planetary Rover Autonomous Navigation<br><a href='http://arxiv.org/pdf/2609.34702'>论文</a> | <a href='https://kimhoyun-robotair.github.io/MarsLab/'>代码</a></td><td>MarsLab是面向火星车自主导航的开源ROS2原生模拟器，用于在部署前研究非结构化地形、光照变化、大气尘埃和通信受限等条件。  
◆ 它将HiRISE衍生地形与程序化地形结合，并支持岩石、陨石坑、太阳光照和大气尘埃等参数化定制。  
◆ 它在NVIDIA Isaac Sim中运行毅力号级火星车，并通过标准ROS2话题发布RGB、深度、RGB-D点云、LiDAR、IMU、轮式里程计和GT位姿。  
◆ 它提供统一SLAM基准，覆盖不同传感模态、尘埃水平、场景几何和路线长度。  
◆ 它提供VPR基准，在重复火星基地遍历中考察光照与尘埃变化下的地点识别。  
最后，它用共享GT轨迹在同一模拟器中比较轨迹级估计与图像级地点识别，并开源项目页面。</td></tr>
<tr><td>2026-09-23</td><td>Geometry-Conditioned Visual Place Recognition in Natural Environments<br><a href='http://arxiv.org/pdf/2609.27370'>论文</a></td><td>本文提出面向自然环境的视觉地点识别方法，利用几何结构比视觉外观更持久的特性，应对重复植被、稀疏地标和显著视角变化。
◆ 提出Depth-Aware Distillation，用几何基础模型推断几何并条件化视觉基础模型的token表示，且无需深度传感器。
◆ 不把几何作为额外输入模态，而是将图像对齐深度投影到VFM token空间，通过通道式几何条件调制视觉表示。
◆ 设计两阶段教师引导学习，先将几何条件表示锚定到预训练外观空间，再精炼以增强地点判别能力。
在WildCross基准上，DAD将平均跨序列Recall@1从61.41%提升至66.37%，Recall@5从65.86%提升至72.49%，逆序和长期外观变化下增益最大。
结果表明，GFM派生几何能在外观不可靠时为VPR提供持久的结构先验。</td></tr>
<tr><td>2026-09-22</td><td>TM-APR: Thermal Temporal-Memory Localization via Analytic Online Adaptation<br><a href='http://arxiv.org/pdf/2609.26766'>论文</a></td><td>本文提出TM-APR，面向热视觉位置识别实现鲁棒域不变地点识别与在线自适应定位。
◆ 首次将解析类增量学习ACIL与域不变VPR结合，发现无梯度矩阵更新可构成优于传统微调的强基线。
◆ 建立ACIL与现代控制理论的代数等价关系，突破其线性假设对极端非线性热波动的脆弱性。
◆ 将无迹传播U-ACIL、高斯混合划分GMM-ACIL与极小极大H∞优化H∞-ACIL直接嵌入ACIL更新循环。
◆ 保证O(1)闭式矩阵更新并绕过反向传播，使在线学习延迟严格低于传感器采集间隔。
该框架消除实时SLAM轨迹跳变，为热VPR在线部署提供高效、鲁棒的新范式。</td></tr>
<tr><td>2026-09-22</td><td>Route-MHT: Multimodal Transformer Guardrails for Thermal Visual Place Recognition<br><a href='http://arxiv.org/pdf/2607.04745'>论文</a></td><td>本文针对热红外视觉位置识别（TIR-VPR）在分布外条件下产生的过度自信强制匹配失败问题，提出了一种名为轨迹锚定优化（TAO）的新型后端处理方法。TAO将传统多假设跟踪（MHT）中指数级复杂度的并行轨迹评估问题，转化为批量化SE(2) Procrustes对齐问题，通过张量级向量化与单次调用的批量SVD计算，绕开动态树扩展过程，实现了严格的每帧O(KN)实时性能。在零泄漏评估协议下，论文揭示了一个关键发现：在5米以下的微观尺度，由于局部视觉歧义性，被动几何后端无法数学分离度量定位误差与连贯性幻觉；而在宏观尺度上，K=100条分散假设会打破滑动窗口内的刚性时序共视约束，使联合优化残差急剧上升。TAO由此构建了一个10米的宏观收敛盆地，能够可靠地隔离灾难性拓扑断裂并抑制关键误接受。

◆ 提出TAO框架，将多假设跟踪的组合爆炸问题转化为批量化SE(2) Procrustes对齐，实现O(KN)严格实时的每帧执行复杂度。
◆ 揭示了5米微观尺度下几何一致性的固有盲区，明确界定10米宏观收敛盆地为幻觉检测的有效工作区间。
◆ 在零泄漏评估协议下，证明了多视图几何一致性可作为高效的失效安全滤波器，有效抑制过自信的误匹配。</td></tr>
<tr><td>2026-09-18</td><td>Multi-viewpoint Geo-localization with Event Cameras<br><a href='http://arxiv.org/pdf/2609.21219'>论文</a> | <a href='https://github.com/AdamDHines/megaevent'>代码</a></td><td>本文提出MegaEvent，一个面向多视角变化的事件相机视觉位置识别系统，旨在解决事件定位器视角鲁棒性不足与相关数据集稀缺问题。
◆ 将五个大规模带地理标签的帧式定位数据集通过Image-to-Event转换为合成事件流，用于预训练事件ViT骨干的微调。
◆ 采用多损失函数训练，使MegaEvent学习对视角变化鲁棒的场所识别特征。
◆ 提出Springfield-Event-VPR数据集，包含3.7km步行路线、三种相机朝向，总计11.1km，用于挑战多视角定位。
◆ 在三个事件定位数据集上取得平均82% Recall@1，领先次优事件方法20个召回点，并优于帧式VPR直接用于事件帧8至26个召回点；在新数据集上领先最强基线9个召回点。
代码已开源。</td></tr>
<tr><td>2026-09-15</td><td>HuMemSLAM: Efficient Human-Inspired Semantic Place Recognition for Robust Visual SLAM<br><a href='http://arxiv.org/pdf/2609.17168'>论文</a></td><td>本文提出 HuMemSLAM，将受人类记忆与感知启发的语义地点识别方法 HuMem-VPR 集成到 ORB-SLAM3，以增强视觉 SLAM 在感知歧义和感知变化下的鲁棒性。
◆ 提出 HuMem-VPR，利用自下而上感知证据与自上而下上下文推理的双向关系，实现高层地点理解。
◆ 将 HuMem-VPR 与 ORB-SLAM3 结合为 HuMemSLAM，面向实时部署同时追求高检索精度和低延迟。
◆ 在真实图像基准上取得最高聚合检索精度，在 CARLA 基准上保持竞争力，延迟约为所评估 SOTA VPR 方法的二到三分之一。
◆ 在多个数据集族和在线实验中，HuMemSLAM 较 ORB-SLAM3 原生检索显著提升 integrated Recall@1，并减少提交给几何后端的候选提议。
总体而言，该方法在鲁棒性、精度与效率之间取得了良好平衡。</td></tr>
</tbody>
</table>
</div>

<div align='right'><a href='#top'>↑ 返回顶部</a></div>

<h2 id='archive'>归档</h2>

> [点击查看所有历史论文归档](./docs/archive.md)


<h2>GitHub 实验室仓库监控</h2>

<h3>HKU-MARS (港大火星实验室)</h3>

<div class="table-container">
<table>
<thead><tr><th>项目</th><th>Stars</th><th>简介</th></tr></thead>
<tbody>
<tr><td><a href='https://github.com/hku-mars/FAST_LIO'>FAST_LIO</a></td><td>5449</td><td>A computationally efficient and robust LiDAR-inert</td></tr>
<tr><td><a href='https://github.com/hku-mars/FAST-LIVO2'>FAST-LIVO2</a></td><td>4949</td><td>FAST-LIVO2: Fast, Direct LiDAR-Inertial-Visual Odo</td></tr>
<tr><td><a href='https://github.com/hku-mars/r3live'>r3live</a></td><td>2498</td><td>A Robust, Real-time, RGB-colored, LiDAR-Inertial-V</td></tr>
<tr><td><a href='https://github.com/hku-mars/FAST-LIVO'>FAST-LIVO</a></td><td>1667</td><td>A Fast and Tightly-coupled Sparse-Direct LiDAR-Ine</td></tr>
<tr><td><a href='https://github.com/hku-mars/loam_livox'>loam_livox</a></td><td>1633</td><td>A robust LiDAR Odometry and Mapping (LOAM) package</td></tr>
<tr><td><a href='https://github.com/hku-mars/LiDAR_IMU_Init'>LiDAR_IMU_Init</a></td><td>1552</td><td>[IROS2022] Robust Real-time LiDAR-inertial Initial</td></tr>
<tr><td><a href='https://github.com/hku-mars/Point-LIO'>Point-LIO</a></td><td>1400</td><td>Point-LIO</td></tr>
<tr><td><a href='https://github.com/hku-mars/livox_camera_calib'>livox_camera_calib</a></td><td>1326</td><td>This repository is used for automatic calibration </td></tr>
<tr><td><a href='https://github.com/hku-mars/FAST-Calib'>FAST-Calib</a></td><td>1158</td><td>A Handy Extrinsic Calibration Tool for LiDAR-camer</td></tr>
<tr><td><a href='https://github.com/hku-mars/SUPER'>SUPER</a></td><td>1134</td><td>SUPER</td></tr>
<tr><td><a href='https://github.com/hku-mars/BALM'>BALM</a></td><td>958</td><td>An efficient and consistent bundle adjustment for </td></tr>
<tr><td><a href='https://github.com/hku-mars/ikd-Tree'>ikd-Tree</a></td><td>822</td><td>This repository provides implementation of an incr</td></tr>
<tr><td><a href='https://github.com/hku-mars/r2live'>r2live</a></td><td>788</td><td>R2LIVE: A Robust, Real-time, LiDAR-Inertial-Visual</td></tr>
<tr><td><a href='https://github.com/hku-mars/STD'>STD</a></td><td>753</td><td>A 3D point cloud descriptor for place recognition</td></tr>
<tr><td><a href='https://github.com/hku-mars/ImMesh'>ImMesh</a></td><td>748</td><td>ImMesh: An Immediate LiDAR Localization and Meshin</td></tr>
<tr><td><a href='https://github.com/hku-mars/VoxelMap'>VoxelMap</a></td><td>739</td><td>一种高效的概率自适应体素映射方法，用于激光雷达里程计，提升定位精度和效率。</td></tr>
<tr><td><a href='https://github.com/hku-mars/Voxel-SLAM'>Voxel-SLAM</a></td><td>712</td><td>Voxel-SLAM</td></tr>
<tr><td><a href='https://github.com/hku-mars/M-detector'>M-detector</a></td><td>684</td><td>M-detector</td></tr>
<tr><td><a href='https://github.com/hku-mars/mlcc'>mlcc</a></td><td>643</td><td>Fast and Accurate Extrinsic Calibration for Multip</td></tr>
<tr><td><a href='https://github.com/hku-mars/ROG-Map'>ROG-Map</a></td><td>640</td><td>ROG-Map</td></tr>
<tr><td><a href='https://github.com/hku-mars/HBA'>HBA</a></td><td>629</td><td>[RAL 2023] A globally consistent LiDAR map optimiz</td></tr>
<tr><td><a href='https://github.com/hku-mars/MARSIM'>MARSIM</a></td><td>602</td><td>MARSIM是一款轻量级、点云逼真的LiDAR无人机模拟器。</td></tr>
<tr><td><a href='https://github.com/hku-mars/IKFoM'>IKFoM</a></td><td>573</td><td>A computationally efficient and convenient toolkit</td></tr>
<tr><td><a href='https://github.com/hku-mars/GS-SDF'>GS-SDF</a></td><td>552</td><td>[IROS 2025] LiDAR-Augmented Gaussian Splatting and</td></tr>
<tr><td><a href='https://github.com/hku-mars/LTAOM'>LTAOM</a></td><td>519</td><td>LTAOM</td></tr>
<tr><td><a href='https://github.com/hku-mars/LIV_handhold_2'>LIV_handhold_2</a></td><td>492</td><td>LIV-Eye: A Low-Cost LiDAR-Inertial-Visual Fusion 3</td></tr>
<tr><td><a href='https://github.com/hku-mars/Swarm-LIO2'>Swarm-LIO2</a></td><td>474</td><td>[T-RO 24] Swarm-LIO2: Decentralized, Efficient LiD</td></tr>
<tr><td><a href='https://github.com/hku-mars/btc_descriptor'>btc_descriptor</a></td><td>379</td><td>btc_descriptor</td></tr>
<tr><td><a href='https://github.com/hku-mars/D-Map'>D-Map</a></td><td>351</td><td>D-Map provides an efficient occupancy mapping appr</td></tr>
<tr><td><a href='https://github.com/hku-mars/UMI-3D'>UMI-3D</a></td><td>283</td><td>UMI-3D SLAM and Data Processing Pipeline: https://</td></tr>
<tr><td><a href='https://github.com/hku-mars/M2Mapping'>M2Mapping</a></td><td>275</td><td>[ICRA 2025] Neural Surface Reconstruction and Rend</td></tr>
<tr><td><a href='https://github.com/hku-mars/IPC'>IPC</a></td><td>259</td><td>Integrated Planning and Control for Quadrotor Navi</td></tr>
<tr><td><a href='https://github.com/hku-mars/SLAM-HKU-MaRS-LAB'>SLAM-HKU-MaRS-LAB</a></td><td>246</td><td>In this repository, we present our research works </td></tr>
<tr><td><a href='https://github.com/hku-mars/SUPER-Hardware'>SUPER-Hardware</a></td><td>235</td><td>SUPER-Hardware</td></tr>
<tr><td><a href='https://github.com/hku-mars/dyn_small_obs_avoidance'>dyn_small_obs_avoidance</a></td><td>231</td><td>dyn_small_obs_avoidance</td></tr>
<tr><td><a href='https://github.com/hku-mars/BDM'>BDM</a></td><td>230</td><td>Memory-Efficient Boundary Map for Large-Scale Occu</td></tr>
<tr><td><a href='https://github.com/hku-mars/DALIO'>DALIO</a></td><td>226</td><td>Degeneracy-Aware, Efficient LiDAR-Inertial Odometr</td></tr>
<tr><td><a href='https://github.com/hku-mars/decentralized_loam'>decentralized_loam</a></td><td>223</td><td>decentralized_loam</td></tr>
<tr><td><a href='https://github.com/hku-mars/LAMM'>LAMM</a></td><td>218</td><td>LAMM</td></tr>
<tr><td><a href='https://github.com/hku-mars/iBTC'>iBTC</a></td><td>157</td><td>iBTC</td></tr>
<tr><td><a href='https://github.com/hku-mars/PULSAR'>PULSAR</a></td><td>149</td><td>PULSAR</td></tr>
<tr><td><a href='https://github.com/hku-mars/FAST-LIVO-RS'>FAST-LIVO-RS</a></td><td>129</td><td>FAST-LIVO-RS 是一种考虑卷帘快门效应的激光雷达-惯性-视觉里程计系统。</td></tr>
<tr><td><a href='https://github.com/hku-mars/LiDAR-UAV-Autonomy'>LiDAR-UAV-Autonomy</a></td><td>123</td><td>LiDAR-UAV-Autonomy</td></tr>
</tbody>
</table>
</div>

<h3>ETH-ASL (苏黎世自主系统实验室)</h3>

<div class="table-container">
<table>
<thead><tr><th>项目</th><th>Stars</th><th>简介</th></tr></thead>
<tbody>
<tr><td><a href='https://github.com/ethz-asl/maplab'>maplab</a></td><td>2898</td><td>A Modular and Multi-Modal Mapping Framework</td></tr>
<tr><td><a href='https://github.com/ethz-asl/voxblox'>voxblox</a></td><td>1693</td><td>A library for flexible voxel-based mapping, mainly</td></tr>
<tr><td><a href='https://github.com/ethz-asl/okvis'>okvis</a></td><td>1377</td><td>OKVIS: Open Keyframe-based Visual-Inertial SLAM.</td></tr>
<tr><td><a href='https://github.com/ethz-asl/segmap'>segmap</a></td><td>1099</td><td>A map representation based on 3D segments </td></tr>
<tr><td><a href='https://github.com/ethz-asl/lidar_align'>lidar_align</a></td><td>1068</td><td>A simple method for finding the extrinsic calibrat</td></tr>
<tr><td><a href='https://github.com/ethz-asl/hfnet'>hfnet</a></td><td>890</td><td>From Coarse to Fine: Robust Hierarchical Localizat</td></tr>
<tr><td><a href='https://github.com/ethz-asl/mav_active_3d_planning'>mav_active_3d_planning</a></td><td>715</td><td>Modular framework for online informative path plan</td></tr>
<tr><td><a href='https://github.com/ethz-asl/mav_trajectory_generation'>mav_trajectory_generation</a></td><td>675</td><td>Polynomial trajectory generation and optimization,</td></tr>
<tr><td><a href='https://github.com/ethz-asl/polygon_coverage_planning'>polygon_coverage_planning</a></td><td>671</td><td>Coverage planning in general polygons with holes.</td></tr>
<tr><td><a href='https://github.com/ethz-asl/dynablox'>dynablox</a></td><td>625</td><td>Real-time detection of diverse dynamic objects in </td></tr>
<tr><td><a href='https://github.com/ethz-asl/aerial_mapper'>aerial_mapper</a></td><td>623</td><td>Real-time Dense Point Cloud, Digital Surface Map (</td></tr>
<tr><td><a href='https://github.com/ethz-asl/wavemap'>wavemap</a></td><td>585</td><td>Fast, efficient and accurate multi-resolution, mul</td></tr>
<tr><td><a href='https://github.com/ethz-asl/mav_voxblox_planning'>mav_voxblox_planning</a></td><td>579</td><td>MAV planning tools using voxblox as the map repres</td></tr>
<tr><td><a href='https://github.com/ethz-asl/robust_point_cloud_registration'>robust_point_cloud_registration</a></td><td>571</td><td>Robust Point Cloud Registration Using Iterative Pr</td></tr>
<tr><td><a href='https://github.com/ethz-asl/voxgraph'>voxgraph</a></td><td>557</td><td>Voxblox-based Pose graph optimization</td></tr>
<tr><td><a href='https://github.com/ethz-asl/COIN-LIO'>COIN-LIO</a></td><td>528</td><td>🪙 COIN-LIO: Complementary Intensity-Augmented LiDA</td></tr>
<tr><td><a href='https://github.com/ethz-asl/hand_eye_calibration'>hand_eye_calibration</a></td><td>520</td><td>Python tools to perform time-synchronization and h</td></tr>
<tr><td><a href='https://github.com/ethz-asl/voxblox-plusplus'>voxblox-plusplus</a></td><td>466</td><td>A volumetric object-level semantic mapping framewo</td></tr>
<tr><td><a href='https://github.com/ethz-asl/mav_control_rw'>mav_control_rw</a></td><td>460</td><td>Control strategies for rotary wing Micro Aerial Ve</td></tr>
<tr><td><a href='https://github.com/ethz-asl/nbvplanner'>nbvplanner</a></td><td>456</td><td>A real-time capable exploration and inspection pat</td></tr>
<tr><td><a href='https://github.com/ethz-asl/BIEVR-LIO'>BIEVR-LIO</a></td><td>367</td><td>[RSS 2026] 🦫 BIEVR-LIO: Robust LiDAR-Inertial Odom</td></tr>
<tr><td><a href='https://github.com/ethz-asl/panoptic_mapping'>panoptic_mapping</a></td><td>334</td><td>A flexible submap-based framework towards spatio-t</td></tr>
<tr><td><a href='https://github.com/ethz-asl/vgn'>vgn</a></td><td>312</td><td>Real-time 6 DOF grasp detection in clutter.</td></tr>
<tr><td><a href='https://github.com/ethz-asl/okvis_ros'>okvis_ros</a></td><td>307</td><td>OKVIS: Open Keyframe-based Visual-Inertial SLAM (R</td></tr>
<tr><td><a href='https://github.com/ethz-asl/versavis'>versavis</a></td><td>294</td><td>An Open Versatile Multi-Camera Visual-Inertial Sen</td></tr>
<tr><td><a href='https://github.com/ethz-asl/image_undistort'>image_undistort</a></td><td>278</td><td>A compact package for undistorting images directly</td></tr>
<tr><td><a href='https://github.com/ethz-asl/kitti_to_rosbag'>kitti_to_rosbag</a></td><td>259</td><td>Dataset tools for working with the KITTI dataset r</td></tr>
<tr><td><a href='https://github.com/ethz-asl/laser_slam'>laser_slam</a></td><td>246</td><td>This package provides an end-to-end system to lase</td></tr>
<tr><td><a href='https://github.com/ethz-asl/glocal_exploration'>glocal_exploration</a></td><td>224</td><td>Efficient local and global exploration on submap c</td></tr>
<tr><td><a href='https://github.com/ethz-asl/cblox'>cblox</a></td><td>209</td><td>Voxblox-based submapping</td></tr>
<tr><td><a href='https://github.com/ethz-asl/tsdf-plusplus'>tsdf-plusplus</a></td><td>208</td><td>TSDF++: A Multi-Object Formulation for Dynamic Obj</td></tr>
<tr><td><a href='https://github.com/ethz-asl/aslam_cv2'>aslam_cv2</a></td><td>203</td><td>aslam_cv2</td></tr>
<tr><td><a href='https://github.com/ethz-asl/terrain-navigation'>terrain-navigation</a></td><td>188</td><td>Implementation for safe low altitude navigation in</td></tr>
<tr><td><a href='https://github.com/ethz-asl/hierarchical_loc'>hierarchical_loc</a></td><td>185</td><td>Deep image retrieval for efficient 6-DoF localizat</td></tr>
<tr><td><a href='https://github.com/ethz-asl/odom_predictor'>odom_predictor</a></td><td>177</td><td>Integrates an IMU to predict future odometry readi</td></tr>
<tr><td><a href='https://github.com/ethz-asl/orb_slam_2_ros'>orb_slam_2_ros</a></td><td>175</td><td>ROS interface for ORBSLAM2!!</td></tr>
<tr><td><a href='https://github.com/ethz-asl/grid_map_geo'>grid_map_geo</a></td><td>171</td><td>Geolocalization for grid map using GDAL. </td></tr>
<tr><td><a href='https://github.com/ethz-asl/mav_dji_ros_interface'>mav_dji_ros_interface</a></td><td>168</td><td>Interface of DJI autopilot based on its OSDK (3.2)</td></tr>
<tr><td><a href='https://github.com/ethz-asl/lidar_undistortion'>lidar_undistortion</a></td><td>160</td><td>Catkin package that provides lidar motion undistor</td></tr>
<tr><td><a href='https://github.com/ethz-asl/rio'>rio</a></td><td>157</td><td>Graph-based, sparse radar-inertial odometry estima</td></tr>
<tr><td><a href='https://github.com/ethz-asl/sl_sensor'>sl_sensor</a></td><td>144</td><td>基于ROS的开源结构光传感器，实现实时高精度测量，适用于建筑机器人领域。</td></tr>
<tr><td><a href='https://github.com/ethz-asl/depth_segmentation'>depth_segmentation</a></td><td>139</td><td>A collection of segmentation methods working on de</td></tr>
<tr><td><a href='https://github.com/ethz-asl/data-driven-dynamics'>data-driven-dynamics</a></td><td>135</td><td>Data Driven Dynamics Modeling for Aerial Vehicles</td></tr>
<tr><td><a href='https://github.com/ethz-asl/neuralblox'>neuralblox</a></td><td>133</td><td>Real-time Neural Representation Fusion for Robust </td></tr>
<tr><td><a href='https://github.com/ethz-asl/phaser'>phaser</a></td><td>132</td><td>A robust pointcloud registration pipeline based on</td></tr>
<tr><td><a href='https://github.com/ethz-asl/ssc_exploration'>ssc_exploration</a></td><td>112</td><td>Incremental 3D Scene Completion for Safe and Effic</td></tr>
<tr><td><a href='https://github.com/ethz-asl/active_grasp'>active_grasp</a></td><td>112</td><td>Closed-loop next-best view planning for grasp dete</td></tr>
<tr><td><a href='https://github.com/ethz-asl/waypoint_navigator'>waypoint_navigator</a></td><td>108</td><td>Stand-alone waypoint navigator</td></tr>
<tr><td><a href='https://github.com/ethz-asl/waverider'>waverider</a></td><td>108</td><td>RMPs on multi-resolution occupancy maps for effici</td></tr>
<tr><td><a href='https://github.com/ethz-asl/navrep'>navrep</a></td><td>107</td><td>navrep</td></tr>
<tr><td><a href='https://github.com/ethz-asl/reinmav-gym'>reinmav-gym</a></td><td>106</td><td>Reinforcement Learning framework for MAVs using th</td></tr>
<tr><td><a href='https://github.com/ethz-asl/unreal_airsim'>unreal_airsim</a></td><td>105</td><td>Simulation interface to Unreal Engine 4 based on t</td></tr>
<tr><td><a href='https://github.com/ethz-asl/eth_supermegabot'>eth_supermegabot</a></td><td>102</td><td>Instructions for ETH center for robotics summer sc</td></tr>
<tr><td><a href='https://github.com/ethz-asl/3d_vsg'>3d_vsg</a></td><td>102</td><td>3D可变场景图，用于长期语义场景变化预测。</td></tr>
</tbody>
</table>
</div>

---
> 本列表自动生成 | [反馈问题](https://github.com/your-repo/issues)
> 更新于: 2026.12.06
