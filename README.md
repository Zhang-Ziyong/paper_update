# 计算机视觉领域最新论文 (2026.12.08)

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
<tr><td>2026-12-07</td><td>FootAnchor: Gait-Grounded Metric Scale Refinement for Online 3D Mesh Recovery<br><a href='http://arxiv.org/pdf/2612.11369'>论文</a> | <a href='https://github.com/AdaptiveMotorControlLab/FootAnchor'>代码</a></td><td>论文针对在线单目视频世界坐标系人体网格恢复中SLAM尺度在初始化时固定、早期误差会持续存在的问题，观察到步态可作为尺度参考，即站立相脚跟和前脚掌短暂静止，脚相对相机的预测度量运动应抵消相机位移。
◆提出免训练模块FootAnchor，将上述约束转化为短因果窗口上的闭式尺度估计并在线融合，无需重跑深度或修改过去输出。
◆开发MotionAdapter，利用姿态条件图像特征和紧凑循环部件状态以恒定内存精炼逐帧姿态，提供时序连贯的身体与脚部几何。
在EMDB-2上，FootAnchor使世界坐标系关节误差降低31%、轨迹误差降低41%，并在不同管线、相机和四足平台上取得一致增益。
完整方法在3DPW、EMDB-1和EMDB-2上优于OnlineHMR，且代码已开源。</td></tr>
<tr><td>2026-12-07</td><td>RGB SLAM with Deep Flow Priors and Per-Pixel Planar Gaussian Representations<br><a href='http://arxiv.org/pdf/2612.11255'>论文</a> | <a href='https://machineperceptionlab.github.io/FlowPlanar-SLAM-Project'>代码</a></td><td>本文提出一种结合深度光流先验与逐像素平面高斯表示的RGB SLAM方法，旨在从RGB图像序列联合估计场景几何与相机位姿，并支持高质量新视角合成。
◆在跟踪阶段引入预训练光流先验估计深度图和相机位姿，缓解缺乏深度信息导致的位姿估计不稳定问题。
◆在映射阶段学习逐像素平面高斯函数，在有限内存下实现更高保真度的场景渲染。
◆利用光流先验估计的深度图桥接跟踪与映射，并将相关计算高度并行化以提升效率。
◆面向室内外环境增强鲁棒性，并通过常用基准上的数值与视觉对比验证设计有效性。
实验表明该方法在精度和鲁棒性上相较现有最先进方法具有明显优势。</td></tr>
<tr><td>2026-12-07</td><td>TSDF Surface Verification in Stereo SLAM<br><a href='http://arxiv.org/pdf/2612.11133'>论文</a></td><td>本文针对被动立体SLAM的TSDF表面验证，在相同立体测量、相机位姿和查询射线下比较五种融合变体，并采用校正交叉法线与保守表面圆盘投影边界进行评估。三个解析场景中完整交叉验证较均匀融合将5厘米内深度比例提高8.81至13.11个百分点，支持感知自由空间门控贡献主要增益；ETH3D注册位姿下该门控将同一指标从9.80%提至29.16%、从3.47%提至13.56%，额外表面支持可减少过早命中但略损精度与覆盖。EuRoC立体估计位姿下验证地图达到13.77%和16.82%的5厘米内深度精度、98.37%和94.90%覆盖率，与S2M2和HITNet的匹配比较表明验证能改善神经立体地图且收益随场景和前端变化。
◆提出统一输入下比较多种TSDF融合与可见性验证变体的评测框架。
◆设计基于校正交叉法线和保守表面圆盘投影的完整交叉验证及支持感知自由空间门控。
◆实证验证可提升解析场景、真实SLAM位姿和神经立体地图的深度可靠性，并量化精度与覆盖权衡。</td></tr>
<tr><td>2026-12-07</td><td>ROLLER: Unlocking 3D SLAM for Underwater Robots with a Rotating Forward Looking Sonar<br><a href='http://arxiv.org/pdf/2612.10819'>论文</a></td><td>ROLLER提出一种仅用前视声纳实现精确高效三维SLAM的新方法。
◆它引入受控横滚的主动重建策略，类似断层扫描，从二维FLS图像恢复散射体仰角。
◆它利用互补仰角弧约束并补偿单次扫描中的残余运动，同时按投影角多样性滤除弱约束体素。
◆它提取可配准的伪前视子图用于漂移校正，并将子图融入位姿图和TSDF地图实现在线SLAM。
◆它在仿真、测试水箱和室外淹水采石场中验证，与水下动捕和视觉SFM对比，能有效校正INS漂移。
实验表明对齐后轨迹误差至多11厘米、绝对误差低于0.6米，支持自然或人工水下结构的安全检测。</td></tr>
<tr><td>2026-12-06</td><td>EgoMax3D: Evidence-Guided Correction of High-Uncertainty Joints for Egocentric Full-Body 3D Reconstruction<br><a href='http://arxiv.org/pdf/2612.09386'>论文</a></td><td>EgoMax3D提出粗到细的自中心全身3D重建框架，利用独立证据定向修复回归姿态中高不确定性关节。
◆第一阶段从原生鱼眼图像回归全身姿态、姿态类别和逐关节不确定性，并通过姿态感知重采样缓解稀有姿态欠表示。
◆第二阶段将估计反演到浅噪声水平，借助流匹配先验，在2D关节检测和SLAM重力对齐地面引导下重采样，并用keep项保护已准确关节，随后进行短时序优化。
◆构建MaxFullBody真实自中心数据集，含289万帧、两类头戴设备、十类姿态标签、动捕SMPL-X真值和零地面SLAM，覆盖坐姿等多样日常姿态。
◆在MaxFullBody上多指标稳定优于现有方法，并在EMHI上验证该设计的有效性。</td></tr>
<tr><td>2026-12-04</td><td>Benchmarking Radio-Frequency Rendering with Large-Scale Multi-Band Real-World Measurements<br><a href='http://arxiv.org/pdf/2612.08298'>论文</a> | <a href='https://radio-atlas.github.io/benchmark/'>代码</a></td><td>本文提出一个统一的大规模、多频段、多模态真实世界RF渲染基准，用于公平比较物理模型、神经场和高斯类方法。  
◆首次将NIST此前未公开的28.5 GHz采集与60.5 GHz、83.5 GHz数据集整合，形成跨频段真实测量基准。  
◆基准同时提供RF测量、原始RGB图像、LiDAR扫描、接收机位姿和精化三维模型，支持多模态联合评估。  
◆在统一指标下系统评测代表性方法对空间谱和信道属性（含RSSI）的预测能力，并揭示场景、采样密度、空间泛化和频率对性能的显著影响。  
◆实验发现简单最近邻插值有时优于复杂模型，而部分几何感知方法能更接近实测主到达方向预测局部峰值。  
该基准还可支撑RF成像、定位、RF-SLAM和感知等更广泛应用。</td></tr>
<tr><td>2026-12-04</td><td>EventGS-SLAM: Event-Guided RGB-D Gaussian Splatting SLAM under Motion Blur and Low Illumination<br><a href='http://arxiv.org/pdf/2612.06921'>论文</a></td><td>本文提出EventGS-SLAM，一种事件引导的RGB-D高斯SLAM系统，用于缓解运动模糊和低照度下的跟踪与建图退化。
◆ 设计事件-图像重建网络估计潜在亮度，并将其作为亮度重建、跟踪与建图共享的结构观测。
◆ 在高斯建图中解耦亮度与色度监督：重建亮度监督渲染亮度，RGB提供色度，深度约束几何。
◆ 采用事件引导训练的基础模型跟踪网络预测跨视图相机运动，并用像素级亮度、色度和深度残差对活动高斯子图细化。
◆ 构建增量帧级位姿图融合顺序里程计、多基线约束和跨子图回环，并在轨迹校正后重搜重验回环，同时以校正位姿引导子图内高斯重优化，使轨迹修正传播到局部地图结构。
实验表明，该方法在运动模糊和低光照序列上提升了轨迹精度与稠密重建质量。</td></tr>
<tr><td>2026-12-03</td><td>OmniSVIn: Omnidirectional Underwater Visual-Inertial SLAM<br><a href='http://arxiv.org/pdf/2612.06509'>论文</a></td><td>本文提出OmniSVIn，据称是首个全向水下视觉惯性SLAM系统，可直接处理双对置鱼眼动作相机的原始图像并保持360度覆盖。
◆采用双球模型直接处理双对置鱼眼原始图像，实现无需重映射且无视场损失的全向覆盖。
◆提出延迟地标提升与有限地标保留策略，提高水下不确定观测下的地标持续性和鲁棒性。
◆设计对置鱼眼跟踪与关键帧选择策略及跨相机回环检测，利用互补视角稳定跟踪并提升全局地图一致性。
◆发布OmniAqua，首个水下全向视觉惯性SLAM数据集，包含数小时洞穴和沉船挑战序列。
在OmniAqua上，OmniSVIn保持不间断跟踪并输出全局一致轨迹和地标地图，证明单一紧凑、轻量、低成本全向动作相机可实现鲁棒水下SLAM。</td></tr>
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
</tbody>
</table>
</div>

<div align='right'><a href='#top'>↑ 返回顶部</a></div>

<h2 id='sfm'>SFM</h2>

<div class="table-container">
<table>
<thead><tr><th>日期</th><th>标题</th><th>摘要</th></tr></thead>
<tbody>
<tr><td>2026-12-07</td><td>Structure-from-Motion by Looping a Feedforward Transformer<br><a href='http://arxiv.org/pdf/2612.10865'>论文</a></td><td>论文揭示前馈式三维重建模型精度下降的根源在于固定深度：位姿信息仅在重叠视图图中局部传播，所需深度随视图图半径线性增长。  
◆提出一种架构无关的循环预训练前馈模型方法，在测试时复用原权重增加计算深度，让模型自我修正估计，并在每轮重注入图像编码作为锚点。  
◆设计随机深度训练策略，使模型仅凭单次前向的内存即可在远超训练范围时保持稳定，并能按输入自适应决定迭代次数。  
◆基于VGGT-Ω构建LoopMap，在23个数据集上平均优于所有前馈与优化基线，且在困难视图图和长序列上优势更明显。  
◆验证迭代即使最简单视图图也能提升精度，并展现无需专门训练的增量式、层级式和跨会话重建能力。  
◆开源模型权重与代码，推动可复现研究。</td></tr>
<tr><td>2026-12-07</td><td>ROLLER: Unlocking 3D SLAM for Underwater Robots with a Rotating Forward Looking Sonar<br><a href='http://arxiv.org/pdf/2612.10819'>论文</a></td><td>本文提出ROLLER，一种利用旋转前视声呐实现精确高效三维SLAM的新方法。
◆ 采用类似层析的主动横滚重建策略，从二维FLS图像恢复散射体俯仰角。
◆ 利用受控横滚产生互补高度弧约束，并补偿每次扫掠中的残余车辆运动。
◆ 通过投影角多样性过滤弱约束体素，提取可配准的伪前视子图以校正漂移。
◆ 将子图融入位姿图和TSDF表示，实现单台FLS的在线三维SLAM。
仿真、测试水池和户外采石场实验表明，ROLLER能有效校正INS漂移，对齐后轨迹误差至多11厘米、绝对误差低于0.6米，支持水下结构安全检测。</td></tr>
<tr><td>2026-12-07</td><td>MERLoc: Robust Robot Localization in Dynamic Environments with Pose-Based Retrieval over 3D Gaussian Splatting References<br><a href='http://arxiv.org/pdf/2611.34932'>论文</a></td><td>MERLoc将单次度量3D高斯泼溅扫描转化为稠密的功能参考记忆，用于动态环境中的鲁棒机器人定位。
◆在机器人可达空间按目标密度采样并离线渲染参考视角，预编码后使推理阶段无需参考编码器。
◆采用基于位姿的检索，按空间邻近和观察方向选择参考，而非外观匹配，从而在存在先验时规避视觉歧义。
◆渲染的参考记忆优于由Structure-from-Motion定位的真实图像缓存，减少对真实图像采集的依赖。
◆在仿真和真实动态场景、一个经典与四个学习定位后端上，位姿检索多数匹配或优于外观检索，真实数据中九个后端/划分组合将位置RMSE降低15-60%。
◆系统可在Jetson Orin NX上以5 Hz板载运行，并支持导航策略在有人员走动和物体挪动的走廊中成功通行。</td></tr>
<tr><td>2026-12-06</td><td>Unveiling the Quenching Mode of Dwarf Galaxies Beyond Redshift z = 1 with JWST Image Stacking<br><a href='http://arxiv.org/pdf/2612.09424'>论文</a></td><td>论文基于JWST与HST多波段成像，在五个CANDELS天区选取3405个质量低于10^9.5太阳质量、红移1.0—1.5的矮星系，按sSFR分为低于/高于主序的恒星形成矮星系和宁静矮星系，系统研究宇宙正午矮星系的增长与淬灭模式。  
◆ 构建了红移z&gt;1、大样本且多天区一致的矮星系样本，为统计研究早期矮星系淬灭提供基础。  
◆ 将图像堆叠技术用于UVJ颜色轮廓分析，提高信噪比并延伸至星系外围，克服单源外围信号弱的问题。  
◆ 发现三类矮星系的堆叠颜色轮廓总体近平坦，表明其平均增长和淬灭过程具有自相似性。  
◆ 揭示该自相似模式区别于低红移矮星系观测，为宇宙正午时期内外物理过程主导的淬灭机制讨论提供新约束。</td></tr>
<tr><td>2026-12-04</td><td>WireDiT: A Vertex-Slot Diffusion Transformer for 3D Wireframe Reconstruction<br><a href='http://arxiv.org/pdf/2612.08223'>论文</a> | <a href='https://jskvrna.github.io/WireDiT/'>代码</a></td><td>WireDiT提出一种从稀疏地面观测重建结构化3D建筑线框的扩散Transformer方法。
◆将重建表述为条件顶点集生成，绕过显式角点候选和边提案。
◆用Perceiver式场景编码器把场景池化为锚定真实3D点的条件token，保留语义证据与度量位置。
◆用流匹配DiT对64个顶点槽去噪，同时预测有效顶点和成对边logits。
◆设计全局粗估计、hull裁剪局部细化与medoid共识的两阶段推理，使随机采样在秒级实用。
在HoHo上取得HSS 0.654和最高顶点F1 0.791，并在Building3D验证，消融显示点锚定token与屋顶Gestalt语义是关键。</td></tr>
<tr><td>2026-12-04</td><td>The GECKOS survey: The Stars We Made Along the Way -- Star Formation Histories of Milky Way Analogues from the Magneticum Cosmological Simulations<br><a href='http://arxiv.org/pdf/2612.08192'>论文</a></td><td>本文利用Magneticum宇宙学模拟最高分辨率盒中120个银河系类似星系，按GECKOS巡天的恒星质量与z≈0恒星形成率选取样本，追踪其质量组装和恒星形成历史。研究发现并合历史很大程度上决定星系当今相对恒星形成主序（SFMS）的位置：主序上星系近4 Gyr无主并合且少次并合，主序上方星系可能近2 Gyr吸积了富气主并合，而z&gt;2无主并合者倾向快速形成并永久淬灭。质量组装还塑造星系大小，恒定低恒星形成率星系成为z≈0最大恒星形成星系，间歇恒星形成或沿主序增长者更致密。
◆首次在匹配GECKOS观测选择的模拟样本中系统连接并合历史与银河系类似星系在SFMS上的位置。
◆揭示约三分之二样本经历复兴循环并在z≈1前增长快于SFMS，强调间歇和复兴恒星形成的重要性。
◆表明恒星形成历史形态同时影响z≈0星系尺寸，且对主序上方星系半光半径影响最强。</td></tr>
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
<tr><td>2026-11-25</td><td>End-to-End Image-Goal Navigation for Agile Quadrotors via Recurrent State Distillation<br><a href='http://arxiv.org/pdf/2611.34046'>论文</a></td><td>本文提出首个面向未知三维环境的端到端图像目标导航策略，直接输出四旋翼推力与角速率，无需SLAM、VO、SfM等状态估计或独立速度控制器。
◆创新点一：将单目图像目标导航从平面动作空间推进到敏捷四旋翼低级控制，实现图像到推力/角速率的直接映射。
◆创新点二：设计四阶段训练流水线，融合几何与运动监督、特权教师蒸馏和端到端强化学习微调，训练递归视觉策略。
◆创新点三：在未见环境中验证零样本真机部署，兼顾大规模仿真评测与真实室内飞行。
在1000次未见环境飞行中达到82.3%成功率、成功飞行平均终端位置误差0.10米，真机未见室内25次试验零样本成功率84%。</td></tr>
<tr><td>2026-11-25</td><td>Revisiting Monocular In-Hand Object Scanning: Dataset, Pose Estimation, and Surface Reconstruction<br><a href='http://arxiv.org/pdf/2611.33824'>论文</a></td><td>本文针对单目手机视频的手持物体扫描（IHOS），提出数据集、位姿估计与表面重建一体化框架，以推动非专家用户的3D数字化。作者构建ToysRUs高质量数据集，包含4K超高清单目视频拍摄的多样小雕像，为IHOS提供真实基准。研究揭示IHOS中SfM面临连续帧基线小、大视角长程帧特征匹配稀疏及动态手部遮挡等关键挑战。
◆提出按足够角度间隔采样子序列分别做SfM，并迭代拼接子轨迹为统一全局轨迹的位姿估计方案。
◆提出遮挡感知2D Gaussian Splatting，通过不透明度渲染并在手部区域省略不透明度损失实现高保真表面重建。
定量与定性实验表明，该框架在几何精度和光度保真度上显著优于神经隐式表示和3D基础模型等现有方法。</td></tr>
</tbody>
</table>
</div>

<div align='right'><a href='#top'>↑ 返回顶部</a></div>

<h2 id='image-matching'>Image Matching</h2>

<div class="table-container">
<table>
<thead><tr><th>日期</th><th>标题</th><th>摘要</th></tr></thead>
<tbody>
<tr><td>2026-12-07</td><td>Punctum: Selective Token Extraction and Evidence Adaptation for AI-Generated Video Detection<br><a href='http://arxiv.org/pdf/2612.05684'>论文</a></td><td>Punctum针对AI生成视频检测中稠密读出处理全token网格会混入冗余场景内容、抬高下游成本并稀释判别证据的问题，提出可接入多种预训练图像/视频骨干的选择性token提取与证据适配框架。
◆设计时空token选择模块，利用相邻时间片局部特征匹配后的大残差定位并优先选取信息量高的token，以缓解空间位移影响。
◆设计上下文引导证据适应模块，精炼被选特征并借助全局视频上下文指导其跨编码层融合，从而强化时序线索。
◆在融合特征空间中用标注源视频学习视频表示并引入真实参考评分，将相对真实训练表示的局部偏差视为生成证据。
实验表明Punctum仅用1.4%的token进行下游读出，即可超过全token读出和同预算均匀采样，并在多种预训练视觉编码器上稳定提升检测性能。</td></tr>
<tr><td>2026-12-07</td><td>Mock Observations: Morphological Analysis of Galactic Bars in IllustrisTNG Simulations<br><a href='http://arxiv.org/pdf/2611.19884'>论文</a></td><td>论文利用IllustrisTNG的TNG100/TNG50生成匹配SDSS观测条件的合成r波段图像，并以统一的源分割、形态分类和等相椭圆拟合流程比较z~0.1星系棒的统计与性质。结果显示SDSS、TNG100、TNG50全局棒分数约为26.68%、24.96%、13.42%，TNG100在约10^10至10^11.2太阳质量与SDSS较一致但更高质量偏高，TNG50多数质量段偏低。
◆构建了从模拟图像、观测条件匹配到统一形态测量的可比框架，系统比较模拟与SDSS的星系棒。
◆揭示棒分数差异与核球集中度和盘尺度相关：TNG100高n核球偏少且大质量盘更延展，TNG50高n核球偏多。
◆量化了棒长定义的系统偏差，发现外椭圆率下降估计R0.85max系统大于椭圆率峰值估计。
◆强调观测条件、样本选择和棒识别方法对棒分数与棒长推断的影响，并指出SDSS分辨率可能低估棒分数。</td></tr>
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
</tbody>
</table>
</div>

<div align='right'><a href='#top'>↑ 返回顶部</a></div>

<h2 id='sensor-calibration'>Sensor Calibration</h2>

<div class="table-container">
<table>
<thead><tr><th>日期</th><th>标题</th><th>摘要</th></tr></thead>
<tbody>
<tr><td>2026-12-04</td><td>Cross-Calibration of the Effective Area of XRISM Instruments with NuSTAR, NICER, Swift, XMM-Newton, and Chandra Observatories Using PKS 2155-304 and G21.5-0.9<br><a href='http://arxiv.org/pdf/2612.07189'>论文</a></td><td>该研究利用PKS 2155-304点源和G21.5-0.9延展源，在Resolve阀门关闭状态下对XRISM仪器有效面积开展交叉定标，并将其与NuSTAR、NICER、Swift、XMM-Newton和Chandra进行系统比对。
◆ 首次系统构建XRISM与当前主流X射线天文台的交叉定标体系，同时覆盖点源和延展源两类目标。
◆ 完成XRISM内部Xtend与Resolve的一致性检验，2.3–8.0 keV对PKS 2155-304差异小于4%，2.3–12.0 keV对G21.5-0.9差异小于7%，但低于2.3 keV差异可达13%和18%。
◆ 定量揭示XRISM与各台站在不同能段的通量偏差，如PKS 2155-304与Swift在1–5 keV达31%，G21.5-0.9与NuSTAR、Swift、Chandra、XMM-Newton分别可达12%、8%、6%和19%。
◆ 发现上述偏差与以往X射线卫星间典型交叉定标偏移相当，为XRISM有效面积校准和未来联合观测提供关键参考。</td></tr>
<tr><td>2026-12-03</td><td>Bayesian In-Situ Joint-Torque Sensor Calibration for Robotic Hands via Self-Consistency under Contact Constraints<br><a href='http://arxiv.org/pdf/2612.06487'>论文</a></td><td>本文提出一种面向多指机械手的贝叶斯原位联合力矩传感器标定方法，可在数分钟内通过多构型下的指尖两两接触完成整手自主标定。
◆ 该方法利用低维接触力旋量对相关手指关节力矩施加的自洽约束，无需已知接触力旋量的真实值即可完成标定。
◆ 仅需增加一次外部参考测量即可恢复正确的度量尺度，显著降低对专用外部测量硬件和系统拆装的需求。
◆ 建立了完整贝叶斯公式，统一处理传感器与接触模型不确定性，并支持可选外部测量融合与全面可观测性分析。
◆ 在DLR Hand II上，自动化流程达到与需拆卸手部的手动基准相当的精度，指尖力误差仅0.39 N。</td></tr>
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
</tbody>
</table>
</div>

<div align='right'><a href='#top'>↑ 返回顶部</a></div>

<h2 id='robot-vlm'>Robot VLM</h2>

<div class="table-container">
<table>
<thead><tr><th>日期</th><th>标题</th><th>摘要</th></tr></thead>
<tbody>
<tr><td>2026-12-07</td><td>WorldGround3D: Any-Prompt Monocular 3D Grounding in the Wild<br><a href='http://arxiv.org/pdf/2612.11709'>论文</a></td><td>论文提出WorldGround3D，面向野外任意提示的单目3D grounding，可根据图像和自由语言查询识别所有目标并预测度量3D框。
◆ 构建WorldGround3D-Engine，将3D检测标注转化为带验证目标集的指代与推理查询，形成超100万训练查询的WorldGround3D-1M。
◆ 发布WorldGround3D-Bench，涵盖外观、空间指代、意图和组合推理，含1.7万条人工审核查询。
◆ 设计基于VLM的WorldGround3D模型，理解视觉与语言提示并并行解码完整目标集合。
实验表明其在WorldGround3D-Bench上领先最强基线11.0 ODS。
同时可泛化到常规3D检测，在Omni3D上与WildDet3D相当，并在WildDet3D-Bench及Argoverse 2、ScanNet零样本迁移上更优。</td></tr>
<tr><td>2026-12-07</td><td>SpaVLA: From Explicit 3D Spatial Understanding to Robotic Manipulation<br><a href='http://arxiv.org/pdf/2612.11628'>论文</a></td><td>SpaVLA提出空间增强的VLA模型，通过显式且与操作相关的3D空间理解连接几何感知与动作生成，弥补VLA在空间理解及动作引导上的不足。
◆构建ManiSpatial-565K轨迹对齐3D空间问答数据集，覆盖场景级几何与目标消歧操作指令，为操作相关空间理解提供监督。
◆设计3D感知模块将几何表示融合进VLM主干，并用渐进训练策略对齐空间理解与机器人控制。
◆执行时由VLM把空间指令解析为目标或目的地级显式答案，直接条件化动作专家。
◆提出SimplerEnv-Spatial 20任务基准，系统评估空间指代与推理对机器人操作的支持。
实验在MMSI-Bench和MindCube上取得48.6%和95.1%，在SimplerEnv Visual Matching和SimplerEnv-Spatial上取得83.1%和65.6%，并在真实重排、目的地迁移和光照变化中验证有效性，还可作为大模型规划器的System 1执行器。</td></tr>
<tr><td>2026-12-07</td><td>Aperture: A Zero-Streaming Edge-Cloud System for Open-World Video Queries<br><a href='http://arxiv.org/pdf/2612.10795'>论文</a></td><td>Aperture 是一种面向开放世界视频查询的零流式边缘云系统，录制时视频留在设备端，仅在查询到来后上传必要证据。实测发现上传检索帧成本高且易漏证据，而设备端紧凑模型生成的短稀疏字幕虽缺视觉细节，仍可用于回答与定位。◆在设备端以录制速度构建视觉与文本双索引并建立时间链接，使视觉检索可选字幕、字幕可引导检索对应帧。◆查询时云端先基于选中的字幕回答，并利用校准置信度决定是否升级到像素证据。◆升级查询复用字幕回答状态进行证据定位而无需重读字幕，同时用独立设备检索扩展搜索，并依据预测的设备、传输和推理时间在剩余延迟预算内决定上传帧数。在真实设备原型上，Aperture 于 CG-Bench 和 Video-MME 分别提升 3.2 与 3.1 点，并将每查询平均上行数据降低 44% 与 64%，且优势在测试的延迟预算、上行速率和云模型下均保持。</td></tr>
<tr><td>2026-12-07</td><td>ToaSt: Touch as a State for Agentic Robot Manipulation<br><a href='http://arxiv.org/pdf/2612.10533'>论文</a></td><td>本文针对接触丰富操作中VLM难以高效利用触觉的问题，提出ToaSt，将触觉图像经训练解释器转为紧凑物理状态，并以文本供VLM读取、供代码直接使用。
◆ 提出“触觉即状态”接口，把原始触觉图像压缩为可读、可编程的物理状态，避免VLM直接处理图像导致的高成本与代码难分支问题。
◆ 将ToaSt同时集成到直接动作智能体和Code-as-Policies智能体，使代码生成型机器人代理能直接评估和分支触觉状态。
◆ 在UniVTAC和OpenViTac的16个仿真任务上，CaP代理成功率由73.6%升至85.3%（GPT-6 Astra）、78.9%升至96.7%（Claude Fable 5.2），每回合成本分别降15%和31%。
◆ 在两个反应式任务中实现执行期间闭环触觉反馈，成功率由60%升至95%、0%升至85%，VLM调用分别减少3.0倍和2.4倍。</td></tr>
<tr><td>2026-12-07</td><td>e2RUA: Evaluating and Evolving Vision-Language Robot-Use Agents<br><a href='http://arxiv.org/pdf/2612.10501'>论文</a></td><td>论文提出e2RUA，一个面向VLM驱动机器人控制的基准与智能体评测框架，用于测量并改进执行能力。
◆构建覆盖24个双臂操作任务及分布内、视觉/语义/行为偏移和失败恢复的评测基准。
◆设计统一协议，将任务对齐视觉问答与在线执行交错，并把能力得分与环境接地任务进度结合，在同一回合评估感知、理解、规划、状态跟踪与动作执行。
◆引入智能体评测器，基于能力画像和执行轨迹自动修订执行脚手架，在固定执行器与协议下闭环改进。
实验显示五个VLM普遍“理解多于执行”，即使基础感知、理解和规划答案全对仍可能失败，准确2D指向也不能转化为可抓取3D定位。
五轮迭代使三个执行器任务进度提升13.8-18.9分、成功率从0%升至11-19%，并在未参与优化的任务上保持提升。</td></tr>
<tr><td>2026-12-07</td><td>End-Edge-Cloud Split Computing for LLMs, VLMs, VLAs, and Agentic AI: Systems, Orchestration, Challenges, and Emerging Directions<br><a href='http://arxiv.org/pdf/2612.10434'>论文</a></td><td>本文系统综述端边云分裂计算在LLM、VLM、VLA及智能体AI中的演进，提出统一分类体系，将传统模型推理划分扩展到感知、推理、记忆、规划、验证与动作执行协同。核心贡献是建立面向基础模型系统的端边云分裂计算框架，分析模型架构、计算资源、通信条件与应用需求间的耦合，并讨论模型划分、功能分解与运行时编排的联合决策。  
◆ 提出覆盖LLM/VLM/VLA/智能体的端边云分裂计算统一分类，拓展分裂计算设计空间。  
◆ 从计算放置、信息表示、状态管理、通信与执行协调等维度系统分析权衡及其跨任务演化。  
◆ 识别自适应分解与推理、语义通信与分布式状态、时序一致具身执行、跨层协同与韧性编排、应用中心评估等挑战与方向。  
最后，论文以系统视角揭示从分布式模型推理迈向自适应分层智能的演进路径。</td></tr>
<tr><td>2026-12-07</td><td>WorldBind: Binding Intent and Consequence for Vision-Language-Action Policies<br><a href='http://arxiv.org/pdf/2612.10297'>论文</a></td><td>WorldBind提出将“意图”与“物理后果”绑定到VLA动作生成中的控制框架，核心原则是Action=Intent+Consequence。它由VLM规划器生成语义计划token，并由耦合生成器在生成动作token的同时生成受真实未来观测监督的潜在世界转移token，从而避免显式渲染未来图像或把未来目标泄露给动作流。
◆将动作生成与潜在后果预测耦合训练，使策略在输出控制时同步学习“动作应实现的物理变化”，而非只追随语义目标。
◆提出RAMP可靠性感知运动先验，用过滤后的动作-状态记忆与高斯噪声混合初始化生成，在保持运动连续性的同时保留纠正陈旧历史的能力。
实验表明，WorldBind以紧凑VLA骨干在LIBERO上取得有竞争力表现，并在UR5e真实机器人绘画任务中成功部署。结果表明，后果感知的动作生成不仅提升任务执行，也改善机器人留下的物理轨迹。</td></tr>
<tr><td>2026-12-07</td><td>NeuRobot: Self-Discovery-Driven Policy Evolution for Robot Manipulation with a Fully Autonomous Practice Loop<br><a href='http://arxiv.org/pdf/2612.10197'>论文</a></td><td>NeuRobot提出一种面向机器人操作策略的全自主自我进化范式，将任务自发现、执行、自验证与策略优化耦合成“提议—行动—验证—改进”的认知闭环。
◆ 采用共享视觉语言模型同时担任任务提议者与执行验证者，从场景观察和模糊目标生成可执行任务，并基于视觉操作轨迹判断任务完成情况。
◆ 利用验证通过的轨迹作为学习信号驱动策略更新，使机器人内化交互经验并在无人工辅助下自动自我改进。
◆ 该范式兼容多种环境和策略架构。
仿真实验在ManiSkill与RoboTwin上结合OpenVLA、OpenVLA-OFT和π0，标准与开放式指令下平均成功率分别提升7.90-12.35%和5.76-13.70%。
真实机器人上π0.5在八项任务平均成功率相对提升34.5%，并扩展到分布外场景。</td></tr>
<tr><td>2026-12-06</td><td>NeuroSafeNav: Scene-Adaptive Neuro-Symbolic Navigation with Cascade Caching and Spatial Memory<br><a href='http://arxiv.org/pdf/2612.10030'>论文</a></td><td>针对VLA导航中地标误识别、障碍距离估计不准、重复推理延迟及安全间隙不足等问题，提出场景自适应框架NeuroSafeNav。该框架在DynaNav上实现更高成功率、更高SPL、更低碰撞率与更低延迟。  
◆ 神经符号场景 grounding 利用度量场景几何辅助视觉语言模型定位障碍并识别可通行空间。  
◆ 多级缓存与空间记忆通过复用运动计划和语义上下文减少冗余推理，按需刷新引导并保留视野外几何信息。  
◆ 安全感知重规划在观测自由空间内计算绕行或等待，反射盾在每步运动前检查间隙与停止可行性。</td></tr>
<tr><td>2026-12-06</td><td>RoboShadow: Benchmarking Bimanual Manipulation Policies in the Simulated Shadow of a Real Workbench<br><a href='http://arxiv.org/pdf/2612.09980'>论文</a></td><td>RoboShadow提出以真实双臂工作台校准影子为核心的仿真基准，用于检验通用操作策略的仿真到现实迁移与推理速度公平性。  
◆构建agentic real-to-sim流程，按记录轨迹逐帧重建真实任务，并用硬件一致关节限位保证仿真动作可在真实机械臂执行。  
◆设计51个双臂RS-Exam任务，覆盖17个任务族和三级难度，聚焦毫米精度、时限动态、语义、记忆、工具与可变形物，并将演示从50降至5再至0。  
◆采用仅基于物理状态且墙钟对齐的评测协议，把推理时间计入仿真时钟，首次配对比较前沿VLM与VLA/WAM策略。  
◆在9个RS-Real任务上六策略sim-real成功率相关r=0.98，RS-Shadow可预测RS-Exam（r=0.99）。  
◆实验揭示微调VLA/WAM仍远未解决基准，最佳仅12.6%、1.2%、0，而最佳零样本VLM达47.1%，且推理速度本身构成能力。</td></tr>
<tr><td>2026-12-06</td><td>Pinpointing Targets Beyond Line of Sight: Zero-Shot Wi-Fi Grounding for VLM Navigation<br><a href='http://arxiv.org/pdf/2612.09771'>论文</a></td><td>WiLingo-Nav提出一种零样本方法，让预训练视觉语言模型借助Wi-Fi信号完成超视距目标搜索与识别，无需仿真训练或机器人特定策略。  
◆将机器人对无线设备位置的信念与相机观测统一到同一空间坐标系，使VLM能理解视野外目标可能所在。  
◆用自然语言告知模型该位置信念的可信程度，使VLM在不理解无线信号的情况下也能安全利用它。  
◆通过规划器执行工具调用，包括主动Wi-Fi测量与位置验证工具，把无线信号 grounding 落实到动作层。  
◆该方法不依赖特定机器人平台，兼具零样本泛化和目标身份识别能力。  
在1009个仿真家庭任务中，同一VLM的目标到达并识别率从16.4%提升到55.7%，到达率64.2%超过训练Wi-Fi策略的50.2%，并在真实TurtleBot 4上验证成功。</td></tr>
<tr><td>2026-12-06</td><td>EVA: Geometry-Grounded Sparse Planning for Robotic Manipulation<br><a href='http://arxiv.org/pdf/2612.09399'>论文</a></td><td>EVA的核心是把VLM的多步操作推理落到机器人坐标系下的度量三维几何上，从而将高层决策转化为可执行运动。
◆ 从RGB-D观测中定位任务相关区域和点的机器人坐标系三维坐标，为VLM提供可执行几何依据。
◆ 让VLM每轮直接输出末端位姿与夹爪命令序列，由本地控制器执行并反馈结果用于验证和重规划。
◆ 采用多路点稀疏执行，受控消融中成功率由69%升至82%，并将VLM调用从10.2降至4.2次/回合。
◆ 在3000个LIBERO-PRO扰动场景中达到83.2%成功率，优于Guava的64.4%，并在五项物理任务上全部领先。
◆ 真实世界相比Guava实现5.2倍加速，平均试验时间由301秒降至58秒。</td></tr>
<tr><td>2026-12-06</td><td>STAROcc: Structural Semantic Attraction-Resistant Modeling for Indoor Open-Vocabulary Occupancy Prediction<br><a href='http://arxiv.org/pdf/2612.09356'>论文</a> | <a href='https://github.com/Leooncode/STAROcc'>代码</a></td><td>论文针对开放词汇室内占据预测中物体语义系统性偏向相邻墙面和地面的“结构语义吸引”问题，提出STAROcc框架。
◆ 语义锚定高斯扩展在估计表面两侧构建非对称射线几何支持，同时保留图像对齐的语义中心，以提升对单目深度不确定性的鲁棒性。
◆ 多视图吸引感知语义校准利用多视图一致性和区域级证据，在训练中重新校准受结构偏置影响的高斯响应。
◆ 对比集合值分类解码器通过对比选择语义支持集，提升细粒度语义覆盖和类间判别能力。
在Occ-ScanNet的Mini和Full规模上，STAROcc无需体素级3D语义监督即取得62.29占据IoU和25.23语义mIoU，并将结构吸引率从55.61%降至39.32%。
在ReplicaOcc上的零样本评估进一步表明，其对多个未见类别的语义预测有所提升。</td></tr>
<tr><td>2026-12-05</td><td>JEV-WAM: In-Context Learning from Human Ego Demonstrations<br><a href='http://arxiv.org/pdf/2612.09104'>论文</a></td><td>JEV-WAM研究仅凭一段裸手视频、在固定权重机器人上完成跨具身上下文模仿的问题，核心贡献是在动作空间而非像素空间弥合具身差距。
◆ 将人手与机器人演示统一编码为EGO，即事件自适应的虚拟夹爪位姿与开合序列，使上下文模仿可仅用独立机器人轨迹对学习，无需配对的人机数据。
◆ 将语义理解与物理执行解耦：对齐EGO的视觉语言模型JEV在闭环中选择下一段待模仿片段，世界动作模型预测未来帧并解码动作来执行该片段。
在RoboTwin 2.0上，未见场景成功率达63.1%、留出任务达36.4%，分别比最强演示条件基线高16.2和15.0个百分点。
在真实单臂机器人上，它零样本跟随未校准裸手视频，在无配对数据下保留90%的机器人演示成功率，而像素提示基线仅约三分之一。</td></tr>
<tr><td>2026-12-05</td><td>TRACE-J: Task-State Revision with Action-Conditioned Experience for Vision-and-Language Navigation<br><a href='http://arxiv.org/pdf/2612.08977'>论文</a></td><td>论文针对VLM-based VLN中候选航点选择面临的读出不可靠且昂贵、状态错误持续传播、验证成本高三类耦合挑战，提出TRACE-J框架。该框架旨在提升航点决策的可靠性、效率以及任务状态纠错能力。
◆ 提出Order-Calibrated Jev-like Decisions（OC-Jev），通过首token评分与顺序校准聚合缓解候选顺序偏差，并降低逐token推理延迟。
◆ 构建Revisable Experience Graph（REG），将子任务状态与其支持证据、前驱依赖关联，从而定位并修订受错误影响的后续任务状态。
◆ 设计Selective Completion Verification（SCV），调度定向审计并在触发撤回前确认矛盾证据，以较低开销实现选择性验证。
在R2R-CE和英文RxR-CE val-unseen全量划分上，TRACE-J分别达到54.2%和44.79%的SR，平均航点决策时间为0.43秒和0.45秒。</td></tr>
</tbody>
</table>
</div>

<div align='right'><a href='#top'>↑ 返回顶部</a></div>

<h2 id='robot-visual-semantic-recognition'>Robot Visual Semantic Recognition</h2>

<div class="table-container">
<table>
<thead><tr><th>日期</th><th>标题</th><th>摘要</th></tr></thead>
<tbody>
<tr><td>2026-12-05</td><td>Vision-based reinforcement learning framework for real-time control of extrusion-based bioprinting<br><a href='http://arxiv.org/pdf/2612.09139'>论文</a></td><td>本文提出一种基于分割的强化学习框架，将实时视觉感知与自主决策结合，用于挤出式生物打印的闭环过程控制。◆采用轻量级CNN对实时视频流进行语义分割，提取沉积宽度作为强化学习的紧凑状态表示。◆控制策略先在仿真中训练，再部署到嵌入式硬件实现实时推理，并在挤出式三维生物打印系统上完成硬件验证。◆系统基准测试Q-learning、PPO、TD3和SAC，发现SAC在精度、稳定性和收敛速度间取得最佳平衡。硬件实验中SAC使平均绝对挤出误差较无校正基线降低45.9%，TD3在欠挤出单条件下最大降低49.4%。该框架在仿真中还与传统P和PID控制器表现相当，验证了嵌入式视觉强化学习闭环控制的可行性。</td></tr>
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
</tbody>
</table>
</div>

<div align='right'><a href='#top'>↑ 返回顶部</a></div>

<h2 id='robot-vpr'>Robot VPR</h2>

<div class="table-container">
<table>
<thead><tr><th>日期</th><th>标题</th><th>摘要</th></tr></thead>
<tbody>
<tr><td>2026-12-06</td><td>Precision-Weighted Visual-Language Reranking for Visual Place Recognition: A Controlled Evaluation<br><a href='http://arxiv.org/pdf/2612.09360'>论文</a></td><td>论文系统评估了Precision-Weighted Fusion（PWF）——一种基于源校准的视觉语言重排序方法，用于视觉地点识别。
◆ 方法创新：利用视觉候选集内的视觉统计不确定性SU与类比语言不确定性LU，为每个查询动态生成视觉-语言权重，且不训练独立融合网络。
◆ 评估创新：参数仅在MSLS-val上校准并冻结，随后在MSLS保留集、AmsterTime和Nordland-aligned上，用EigenPlaces与CosPlace骨干进行受控跨数据集验证。
◆ 分析创新：通过事后目标oracle常量权重包络，检验自适应权重是否可被数据集特定常量权重匹配或逼近。
实验发现PWF仅在部分设置提升检索，未能稳定优于源调常量融合或调优sigmoid门控基线；LU在AmsterTime和MSLS可预测语言排序误差，但Nordland在控制候选集正例数后无对应关联。
总体结论是，在所评估配置中尚未建立基于不确定性的自适应加权或所提LU统计量的一致优势。</td></tr>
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
<tr><td><a href='https://github.com/hku-mars/FAST_LIO'>FAST_LIO</a></td><td>5455</td><td>A computationally efficient and robust LiDAR-inert</td></tr>
<tr><td><a href='https://github.com/hku-mars/FAST-LIVO2'>FAST-LIVO2</a></td><td>4953</td><td>FAST-LIVO2: Fast, Direct LiDAR-Inertial-Visual Odo</td></tr>
<tr><td><a href='https://github.com/hku-mars/r3live'>r3live</a></td><td>2499</td><td>A Robust, Real-time, RGB-colored, LiDAR-Inertial-V</td></tr>
<tr><td><a href='https://github.com/hku-mars/FAST-LIVO'>FAST-LIVO</a></td><td>1668</td><td>A Fast and Tightly-coupled Sparse-Direct LiDAR-Ine</td></tr>
<tr><td><a href='https://github.com/hku-mars/loam_livox'>loam_livox</a></td><td>1634</td><td>A robust LiDAR Odometry and Mapping (LOAM) package</td></tr>
<tr><td><a href='https://github.com/hku-mars/LiDAR_IMU_Init'>LiDAR_IMU_Init</a></td><td>1553</td><td>[IROS2022] Robust Real-time LiDAR-inertial Initial</td></tr>
<tr><td><a href='https://github.com/hku-mars/Point-LIO'>Point-LIO</a></td><td>1400</td><td>Point-LIO</td></tr>
<tr><td><a href='https://github.com/hku-mars/livox_camera_calib'>livox_camera_calib</a></td><td>1326</td><td>This repository is used for automatic calibration </td></tr>
<tr><td><a href='https://github.com/hku-mars/FAST-Calib'>FAST-Calib</a></td><td>1162</td><td>A Handy Extrinsic Calibration Tool for LiDAR-camer</td></tr>
<tr><td><a href='https://github.com/hku-mars/SUPER'>SUPER</a></td><td>1137</td><td>SUPER</td></tr>
<tr><td><a href='https://github.com/hku-mars/BALM'>BALM</a></td><td>959</td><td>An efficient and consistent bundle adjustment for </td></tr>
<tr><td><a href='https://github.com/hku-mars/ikd-Tree'>ikd-Tree</a></td><td>822</td><td>This repository provides implementation of an incr</td></tr>
<tr><td><a href='https://github.com/hku-mars/r2live'>r2live</a></td><td>788</td><td>R2LIVE: A Robust, Real-time, LiDAR-Inertial-Visual</td></tr>
<tr><td><a href='https://github.com/hku-mars/STD'>STD</a></td><td>753</td><td>A 3D point cloud descriptor for place recognition</td></tr>
<tr><td><a href='https://github.com/hku-mars/ImMesh'>ImMesh</a></td><td>749</td><td>ImMesh: An Immediate LiDAR Localization and Meshin</td></tr>
<tr><td><a href='https://github.com/hku-mars/VoxelMap'>VoxelMap</a></td><td>739</td><td>一种高效的概率自适应体素映射方法，用于激光雷达里程计，提升定位精度和效率。</td></tr>
<tr><td><a href='https://github.com/hku-mars/Voxel-SLAM'>Voxel-SLAM</a></td><td>712</td><td>Voxel-SLAM</td></tr>
<tr><td><a href='https://github.com/hku-mars/M-detector'>M-detector</a></td><td>684</td><td>M-detector</td></tr>
<tr><td><a href='https://github.com/hku-mars/mlcc'>mlcc</a></td><td>644</td><td>Fast and Accurate Extrinsic Calibration for Multip</td></tr>
<tr><td><a href='https://github.com/hku-mars/ROG-Map'>ROG-Map</a></td><td>640</td><td>ROG-Map</td></tr>
<tr><td><a href='https://github.com/hku-mars/HBA'>HBA</a></td><td>631</td><td>[RAL 2023] A globally consistent LiDAR map optimiz</td></tr>
<tr><td><a href='https://github.com/hku-mars/MARSIM'>MARSIM</a></td><td>603</td><td>MARSIM是一款轻量级、点云逼真的LiDAR无人机模拟器。</td></tr>
<tr><td><a href='https://github.com/hku-mars/IKFoM'>IKFoM</a></td><td>573</td><td>A computationally efficient and convenient toolkit</td></tr>
<tr><td><a href='https://github.com/hku-mars/GS-SDF'>GS-SDF</a></td><td>552</td><td>[IROS 2025] LiDAR-Augmented Gaussian Splatting and</td></tr>
<tr><td><a href='https://github.com/hku-mars/LTAOM'>LTAOM</a></td><td>519</td><td>LTAOM</td></tr>
<tr><td><a href='https://github.com/hku-mars/LIV_handhold_2'>LIV_handhold_2</a></td><td>494</td><td>LIV-Eye: A Low-Cost LiDAR-Inertial-Visual Fusion 3</td></tr>
<tr><td><a href='https://github.com/hku-mars/Swarm-LIO2'>Swarm-LIO2</a></td><td>474</td><td>[T-RO 24] Swarm-LIO2: Decentralized, Efficient LiD</td></tr>
<tr><td><a href='https://github.com/hku-mars/btc_descriptor'>btc_descriptor</a></td><td>380</td><td>btc_descriptor</td></tr>
<tr><td><a href='https://github.com/hku-mars/D-Map'>D-Map</a></td><td>351</td><td>D-Map provides an efficient occupancy mapping appr</td></tr>
<tr><td><a href='https://github.com/hku-mars/UMI-3D'>UMI-3D</a></td><td>283</td><td>UMI-3D SLAM and Data Processing Pipeline: https://</td></tr>
<tr><td><a href='https://github.com/hku-mars/M2Mapping'>M2Mapping</a></td><td>275</td><td>[ICRA 2025] Neural Surface Reconstruction and Rend</td></tr>
<tr><td><a href='https://github.com/hku-mars/IPC'>IPC</a></td><td>259</td><td>Integrated Planning and Control for Quadrotor Navi</td></tr>
<tr><td><a href='https://github.com/hku-mars/DALIO'>DALIO</a></td><td>248</td><td>Degeneracy-Aware, Efficient LiDAR-Inertial Odometr</td></tr>
<tr><td><a href='https://github.com/hku-mars/SLAM-HKU-MaRS-LAB'>SLAM-HKU-MaRS-LAB</a></td><td>246</td><td>In this repository, we present our research works </td></tr>
<tr><td><a href='https://github.com/hku-mars/SUPER-Hardware'>SUPER-Hardware</a></td><td>236</td><td>SUPER-Hardware</td></tr>
<tr><td><a href='https://github.com/hku-mars/dyn_small_obs_avoidance'>dyn_small_obs_avoidance</a></td><td>231</td><td>dyn_small_obs_avoidance</td></tr>
<tr><td><a href='https://github.com/hku-mars/BDM'>BDM</a></td><td>231</td><td>Memory-Efficient Boundary Map for Large-Scale Occu</td></tr>
<tr><td><a href='https://github.com/hku-mars/decentralized_loam'>decentralized_loam</a></td><td>223</td><td>decentralized_loam</td></tr>
<tr><td><a href='https://github.com/hku-mars/LAMM'>LAMM</a></td><td>218</td><td>LAMM</td></tr>
<tr><td><a href='https://github.com/hku-mars/iBTC'>iBTC</a></td><td>157</td><td>iBTC</td></tr>
<tr><td><a href='https://github.com/hku-mars/PULSAR'>PULSAR</a></td><td>149</td><td>PULSAR</td></tr>
<tr><td><a href='https://github.com/hku-mars/FAST-LIVO-RS'>FAST-LIVO-RS</a></td><td>139</td><td>FAST-LIVO-RS 是一种考虑卷帘快门效应的激光雷达-惯性-视觉里程计系统。</td></tr>
<tr><td><a href='https://github.com/hku-mars/LiDAR-UAV-Autonomy'>LiDAR-UAV-Autonomy</a></td><td>123</td><td>LiDAR-UAV-Autonomy</td></tr>
</tbody>
</table>
</div>

<h3>ETH-ASL (苏黎世自主系统实验室)</h3>

<div class="table-container">
<table>
<thead><tr><th>项目</th><th>Stars</th><th>简介</th></tr></thead>
<tbody>
<tr><td><a href='https://github.com/ethz-asl/maplab'>maplab</a></td><td>2899</td><td>A Modular and Multi-Modal Mapping Framework</td></tr>
<tr><td><a href='https://github.com/ethz-asl/voxblox'>voxblox</a></td><td>1694</td><td>A library for flexible voxel-based mapping, mainly</td></tr>
<tr><td><a href='https://github.com/ethz-asl/okvis'>okvis</a></td><td>1377</td><td>OKVIS: Open Keyframe-based Visual-Inertial SLAM.</td></tr>
<tr><td><a href='https://github.com/ethz-asl/segmap'>segmap</a></td><td>1099</td><td>A map representation based on 3D segments </td></tr>
<tr><td><a href='https://github.com/ethz-asl/lidar_align'>lidar_align</a></td><td>1069</td><td>A simple method for finding the extrinsic calibrat</td></tr>
<tr><td><a href='https://github.com/ethz-asl/hfnet'>hfnet</a></td><td>890</td><td>From Coarse to Fine: Robust Hierarchical Localizat</td></tr>
<tr><td><a href='https://github.com/ethz-asl/mav_active_3d_planning'>mav_active_3d_planning</a></td><td>715</td><td>Modular framework for online informative path plan</td></tr>
<tr><td><a href='https://github.com/ethz-asl/mav_trajectory_generation'>mav_trajectory_generation</a></td><td>675</td><td>Polynomial trajectory generation and optimization,</td></tr>
<tr><td><a href='https://github.com/ethz-asl/polygon_coverage_planning'>polygon_coverage_planning</a></td><td>671</td><td>Coverage planning in general polygons with holes.</td></tr>
<tr><td><a href='https://github.com/ethz-asl/dynablox'>dynablox</a></td><td>625</td><td>Real-time detection of diverse dynamic objects in </td></tr>
<tr><td><a href='https://github.com/ethz-asl/aerial_mapper'>aerial_mapper</a></td><td>624</td><td>Real-time Dense Point Cloud, Digital Surface Map (</td></tr>
<tr><td><a href='https://github.com/ethz-asl/wavemap'>wavemap</a></td><td>585</td><td>Fast, efficient and accurate multi-resolution, mul</td></tr>
<tr><td><a href='https://github.com/ethz-asl/mav_voxblox_planning'>mav_voxblox_planning</a></td><td>579</td><td>MAV planning tools using voxblox as the map repres</td></tr>
<tr><td><a href='https://github.com/ethz-asl/robust_point_cloud_registration'>robust_point_cloud_registration</a></td><td>571</td><td>Robust Point Cloud Registration Using Iterative Pr</td></tr>
<tr><td><a href='https://github.com/ethz-asl/voxgraph'>voxgraph</a></td><td>557</td><td>Voxblox-based Pose graph optimization</td></tr>
<tr><td><a href='https://github.com/ethz-asl/COIN-LIO'>COIN-LIO</a></td><td>528</td><td>🪙 COIN-LIO: Complementary Intensity-Augmented LiDA</td></tr>
<tr><td><a href='https://github.com/ethz-asl/hand_eye_calibration'>hand_eye_calibration</a></td><td>520</td><td>Python tools to perform time-synchronization and h</td></tr>
<tr><td><a href='https://github.com/ethz-asl/voxblox-plusplus'>voxblox-plusplus</a></td><td>466</td><td>A volumetric object-level semantic mapping framewo</td></tr>
<tr><td><a href='https://github.com/ethz-asl/mav_control_rw'>mav_control_rw</a></td><td>460</td><td>Control strategies for rotary wing Micro Aerial Ve</td></tr>
<tr><td><a href='https://github.com/ethz-asl/nbvplanner'>nbvplanner</a></td><td>456</td><td>A real-time capable exploration and inspection pat</td></tr>
<tr><td><a href='https://github.com/ethz-asl/BIEVR-LIO'>BIEVR-LIO</a></td><td>375</td><td>[RSS 2026] 🦫 BIEVR-LIO: Robust LiDAR-Inertial Odom</td></tr>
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
<tr><td><a href='https://github.com/ethz-asl/rio'>rio</a></td><td>158</td><td>Graph-based, sparse radar-inertial odometry estima</td></tr>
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
> 更新于: 2026.12.08
