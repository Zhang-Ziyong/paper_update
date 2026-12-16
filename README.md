# 计算机视觉领域最新论文 (2026.12.16)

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
<tr><td>2026-12-15</td><td>Anneal: Hand Pose, Camera Trajectory, and Action Language from a Single World Model for Egocentric Video<br><a href='http://arxiv.org/pdf/2612.24835'>论文</a></td><td>Anneal是面向自我中心视频的统一标注器，通过参数高效适配单个冻结的Cosmos 3 MoT世界模型，一次前向联合预测动作语言、双手3D姿态和度量头相机轨迹。
◆用单一世界模型统一多任务标注，替代分离的检测器、SLAM、深度估计和VLM管线，减少遮挡丢失、尺度漂移与跨模态不同步。
◆利用双向时序上下文和预训练世界先验实现隐式补全，无需手部检测器即可应对遮挡。
◆生成塔回归连续3D手骨架和度量相机运动并条件于相机内参，理解塔输出宏观活动及双手时间线。
◆以单次前向动作读出摊销15.2B骨干，16秒片段单GPU约6.7秒完成，并支持单目与同步双目输入。
在ARCTIC、HOT3D、EgoStandard上取得高精度手部姿态与原生度量相机轨迹，AnnealBench总体69.33（较未适配Cosmos 3高7.47），且2万小时训练使腕部和手指误差分别降低61%和48%。</td></tr>
<tr><td>2026-12-15</td><td>CROSS 2: Multi-Session Mapping with Change-Robust Relocalization<br><a href='http://arxiv.org/pdf/2612.23926'>论文</a></td><td>CROSS 2提出面向多会话建图的变化鲁棒重定位系统，在CROSS拓扑记忆与多SE(3)位姿假设时序过滤基础上实现跨会话地图复用和跟踪失败快速恢复。
◆ 使用并微调几何基础模型VGGT-X进行跨会话配准与共视预测，在传统特征匹配失效场景提出候选配准。
◆ 从机载测量恢复每次前向传播的度量尺度，并对配准进行统计验证后才写入地图。
◆ 引入基于机器人运动与地图一致性的时序验证，剔除感知别名环境中的高置信错误配准。
在ROVER跨14个月夜间试验中，结合里程计重定位成功率达95%至96%，显著高于特征匹配76%、CROSS 53%及其他SLAM至多33%，真实数据返回位姿94%至96%正确。
系统每轮建图最终保持单一地图，而ORB-SLAM3近半地图碎片化或失败；四足机器人1.5 km室内外路线207次试验重定位率达96%至99.5%。</td></tr>
<tr><td>2026-12-14</td><td>TTRG-Planner: A Robust Multi-Story Global Path Planner<br><a href='http://arxiv.org/pdf/2612.22667'>论文</a> | <a href='https://eth-pbl.github.io/TTRG-Planner/'>代码</a></td><td>本文提出TTRG-Planner，一种面向多楼层环境的鲁棒全局路径规划器，将点云断层扫描与采样规划框架结合，实现基于原始车载SLAM点云的直接跨楼层规划。
◆ 创新点一：无需人工清理，可直接处理原始车载SLAM点云。
◆ 创新点二：通过自动高程分层与通行风险图连接，实现多楼层全局规划。
◆ 创新点三：鲁棒采样规划框架在噪声点云中仍保持高成功率。
仿真表明无噪声时成功率≥97%可匹配最佳基线，噪声点云下成功率&gt;70%而现有方法完全失败。
真实世界实验验证了仅靠LiDAR、深度相机和IMU等机载传感即可完成多楼层规划与执行。</td></tr>
<tr><td>2026-12-14</td><td>SemBridge: Shared Semantic Mapping for Navigation across Heterogeneous Robots<br><a href='http://arxiv.org/pdf/2612.22314'>论文</a></td><td>本文提出SemBridge，一种面向异构多机器人导航的共享语义地图框架，使机器人能够跨平台复用探索经验。
◆ 将视觉观测与运动记录压缩为语义地点、地标和拓扑关系，形成紧凑且平台无关的探索记忆。
◆ 接收机器人通过当前观测匹配共享地标，并利用视觉语言模型结合共享经验与自身运动能力生成高层导航决策。
◆ 采用重复观测与重规划闭环，支持历史经验复用和异步更新的实时协同探索，降低对源机器人控制参数和精确轨迹的依赖。
在100次模拟救援导航中成功率达80%，较Segment-Based高32个百分点，地图存储1.32 MB、较SLAM参考低约94.6%；60次协同搜索中平均覆盖率提高15个百分点、重访率降低15个百分点。
初步真实机器人路径复现实验进一步验证了跨平台经验复用的可行性。</td></tr>
<tr><td>2026-12-13</td><td>StereoHOI: Metric 3D Hand-Object Interaction Recovery from Egocentric Stereo Videos<br><a href='http://arxiv.org/pdf/2612.21135'>论文</a> | <a href='https://eacsai.github.io/StereoHOI-page/'>代码</a></td><td>本文提出StereoHOI，面向第一人称立体视频直接恢复物理度量空间中的3D手物交互，避免单目尺度缺失和昂贵测试时优化。
◆ 设计交替跨视角注意力框架，将冻结手基础模型的单目手先验与相机参数编码为条件特殊token，隐式利用双目视差直接预测度量手腕平移和姿态残差。
◆ 无需额外拟合立体深度估计即可获得度量手部，降低手物物理对齐难度。
◆ 构建无模板视频管线，融合双目SLAM、立体尺度物体重建及并行时空手部与6D物体优化，将手和度量物体网格放入统一度量坐标系。
该方法简化手物对齐并支持视频级交互恢复。</td></tr>
<tr><td>2026-12-13</td><td>Journey Dataset: Connecting Scenes and Motion Along a 400km Walk<br><a href='http://arxiv.org/pdf/2612.12714'>论文</a></td><td>本文提出Journey，一个面向移动观察者空间智能的大规模行人数据集，首次将第一视角视频与同步采集的360度全景大规模配对。
◆ 设计低成本轻量采集装置，在单一路线覆盖430公里城市与自然、路上与路下环境，包含103小时视频和3.7万张高分辨率全景，兼顾场景与运动多样性及长时空覆盖。
◆ 构建专用处理管线，通过时间同步与空间配准对齐视频、全景和GPS等多传感器流，实现观察者视角、运动与周围场景的时空对齐。
◆ 在三个任务上验证价值：支持世界模型在真实地点和长未见过轨迹上的视频生成，评估长时与地形相关SLAM性能，并揭示和缓解地理定位中的道路与城市偏差。
该数据集将公开匿名数据与代码，为空间智能中的定位、导航与动作后果预测提供新基准。</td></tr>
<tr><td>2026-12-12</td><td>MonoS6VO: Efficient Mamba-Based Monocular Visual Odometry for Forest Environments<br><a href='http://arxiv.org/pdf/2612.20047'>论文</a></td><td>针对森林冠层下GNSS不可用、重复纹理与光照突变导致单目视觉里程计易受干扰，且现有学习匹配器自注意力随关键点二次增长、平移尺度不确定的问题，论文提出MonoS6VO。
◆ SelectiveGlue用基于Mamba-3思想的状态空间模型完全替代图像内自注意力，在保留图像间交叉注意力的同时使图像内上下文聚合对关键点数呈线性复杂度。
◆ Fourier Pose Decoder将对应关系视为无序集合，通过注意力池化降低离群点影响，并把平移解耦为方向和幅值以直接回归度量运动。
在TartanAir森林场景上，相比ForestVO平均绝对轨迹误差由11.86 m降至7.32 m，匹配精度更高，帧率提升1.38倍且内存减少36%。
论文还发布真实无人机森林飞行数据集，实验显示MonoS6VO在所有指标上持续优于现有方法，轨迹误差低于商业VO方案。</td></tr>
<tr><td>2026-12-12</td><td>AnyGSLoc: Primitive-Decoupled Visual Localization from Prebuilt Gaussian Scenes<br><a href='http://arxiv.org/pdf/2612.19983'>论文</a></td><td>AnyGSLoc提出从预构建高斯场景直接生成独立 landmark 地图，用于无需原始建图图像的单阶段视觉定位，避免查询时在线渲染及高斯中心/深度导出的位置偏差。  
◆ 采用原语解耦重建：在渲染视图间对已验证特征轨迹进行三角化，不继承原语耦合的三维位置。  
◆ 利用渲染RGB结构、不透明度和深度先过滤不可靠检测后再匹配，并以视角均衡融合降低视点采样偏差。  
◆ 设计定位导向选择策略，联合考虑单个 landmark 可靠性与视角覆盖、6-DoF位姿信息的边际增益。  
◆ 地图仅存储三维坐标和描述子，从而支持全局2D-3D匹配与PnP-RANSAC，定位时无需在线渲染。  
◆ 在24个公开和5个新户外场景上取得SOTA精度与更低存储、延迟，Cambridge上达8.54 cm中位/19.74 cm平均误差、25.4 MB地图和74.2 ms，并验证跨高斯表示、特征提取器、跨设备定位及VO漂移抑制。</td></tr>
<tr><td>2026-12-12</td><td>MobileRUA: An Agent Framework for Household Mobile Manipulation<br><a href='http://arxiv.org/pdf/2612.14377'>论文</a></td><td>MobileRUA提出面向家庭移动操作的通用机器人使用智能体框架，用空间提示、离线语言先验和两层原语把跨房间搜索与双臂操作统一到一个M-LLM驱动循环中。该方法针对自视角可达性受限、M-LLM推理慢和局部视图缺少房间上下文三个障碍给出系统化设计。
◆将单臂可达性掩码投影到头视图，辅助机器人选择站姿和操作手臂。
◆通过SLAM在线构建截断符号距离场地图，为导航与操作补充房间级空间上下文。
◆用目标级与运动级原语配对减少M-LLM查询次数，同时保留高频低层控制能力。
在无需逐任务训练或路由的情况下，MobileRUA在BEHAVIOR-1K的100项任务上取得0.5485 Q-score和42.00%成功率，超过RoboHarness V2，并在RobotAgentBench的37项任务上取得70.5五维平均分，超过Codex/Astra 6.2的62.3。</td></tr>
<tr><td>2026-12-11</td><td>Phoenix: Cooperative CPU-GPU Scheduling with Automatic Deadline Discovery for Reliable Physical AI Pipelines<br><a href='http://arxiv.org/pdf/2612.19468'>论文</a></td><td>Phoenix是首个面向Physical AI截止期流水线的CPU-GPU协作调度器，解决deadline需人工设定以及CPU与GPU调度器各自为政、依赖固定优先级两大难题。
◆ 离线自动发现deadline：在仿真中暂停流水线进程并注入最大可容忍暂停，利用“注入暂停对任务成功的代价不低于同等延迟的共运行负载”这一性质，每条流水线只需profiling一次。
◆ 在线以每条流水线的松弛度替代固定优先级：deadline管理器据此在CPU上安排线程优先级、节流内存密集型best-effort线程并推迟best-effort GPU内核，实现CPU-GPU协同执行。
在边缘服务器上运行VLA、SLAM与best-effort负载的评估中，SLAM迟到或丢帧由40-44%降至1.8-2.0%，任务成功率由86.7%升至95.5%，自动发现的deadline达到与人工设定相同的成功率。
Phoenix无需修改OS内核、GPU驱动或机器人框架，可用于机器人、边缘服务器或云端。</td></tr>
<tr><td>2026-12-11</td><td>TokCap: All-in-Tokens Real-Time World-Grounded Video Motion Capture<br><a href='http://arxiv.org/pdf/2612.19271'>论文</a></td><td>TokCap提出一种面向流式单目视频动作捕捉的统一离散Token框架，可同时预测关节运动、根运动与体型。◆通过统一分类接口和硬Token索引跨窗口传递人体运动状态，并用分布解码重建连续动作。◆设计帧对齐掩码预测器，利用视频与Token历史在有限窗口内并行恢复目标帧。◆结合因果度量视觉里程计与基于图像对齐、脚接触的几何更新，将解码人体置于世界坐标。◆在3DPW和EMDB上实现领先的局部姿态精度、时间平滑性和世界轨迹保真度，端到端约52.11 FPS。◆核心两阶段离散Token生成器达1350 FPS，并建立同质离散监督范式，为下游强化学习提供Token策略空间基础。</td></tr>
<tr><td>2026-12-11</td><td>Dash3R: Learning and Evaluating In-the-wild Dashcam Odometry<br><a href='http://arxiv.org/pdf/2612.18840'>论文</a></td><td>本文提出Dash3R与Dash3R-Bench，将视觉里程计扩展到既无训练标签也无评测真值的野外行车视频场景。
◆Dash3R是前馈度量视觉里程计模型，联合有位姿标签驾驶数据和2400万无标签行车片段训练，并通过DINOv3特征上的潜在动作世界建模让自监督塑造位姿表示。
◆Dash3R-Bench构建超越仪器化采集的自车运动公开基准，配对1000个精选车队场景的RTK/INS真值与1000段在线行车视频。
◆该基准采用无标签轨迹重投影误差TRE作为代理指标进行评估。
◆公开基准片段、真值轨迹、预计算轨迹和评测代码。
◆Dash3R在车队驾驶数据的Sim(3)对齐轨迹误差上达到最先进水平，并在野外行车数据上取得最低TRE。</td></tr>
<tr><td>2026-12-11</td><td>Training-Free Open-Vocabulary Dense Mapping with Exchanged Semantic-Geometric Proposal-Verification<br><a href='http://arxiv.org/pdf/2612.17922'>论文</a> | <a href='https://ori-drs.github.io/SAGE-Map'>代码</a></td><td>本文提出训练免费的开放词汇密集语义建图系统SAGE-Map，将语义与几何解耦并实现可控交换。系统以SLAM提供度量位姿、多视图深度恢复几何，并将视觉语言特征融合为语义体素图。
◆提出训练免费的解耦式开放词汇建图框架，兼顾几何精度、语义泛化与长序列可扩展性。
◆提出提案-验证交换机制，用位姿与深度先验生成经语义相似性过滤的对应关系校正深度尺度，并以语义排序提议重访进行几何验证闭环。
◆提出完成感知IoU分解为标注、覆盖与放置，发布含精确轨迹、语义标签和点云的parkland数据集并完成嵌入式部署。
实验表明该方法在TartanAir上恢复深度精度、在EuRoC-MH上将轨迹误差减半，并在室内外基准上达到或超过近期方法的三维语义地图质量。</td></tr>
<tr><td>2026-12-10</td><td>Quantised GBP: Information Theoretic Compression For Multi-Robot Communication<br><a href='http://arxiv.org/pdf/2612.17096'>论文</a></td><td>本文针对多机器人SLAM中高斯置信传播连续消息高度相关、通信冗余显著的问题，提出一种仅依赖本地信息的在线量化压缩方案。◆ 利用预测分布对消息进行在线预测与量化，使每个传输比特逐步细化消息预测，从而细粒度控制量化误差。◆ 结合参数白化和比特分配技术，在本地信息约束下优化量化资源分配。◆ 在合成多机器人定位问题和公开二维位姿图优化数据集上验证了方法的有效性。实验表明，该方法相对标准GBP减少98%的传输比特，且精度损失很小。该工作为通信受限多机器人系统中的分布式因子图优化提供了高效的信息论压缩思路。</td></tr>
<tr><td>2026-12-09</td><td>SCALE: Correcting Scale Drift with Contamination-Agnostic Loop Closure in Geometric Foundation-Model SLAM<br><a href='http://arxiv.org/pdf/2612.14392'>论文</a></td><td>本文针对几何基础模型SLAM中由分块Sim(3)对齐引发的尺度漂移，提出无需训练、对错误回环污染不敏感的回环闭合方法SCALE。其核心发现是假回环存在尺度—位姿不对称性：假回环可使位姿误差接近环境尺度，但因外观相似地点物理尺寸相近，对尺度影响较小。
◆ 利用该不对称性，不再过滤不可信回环，而是对所有回环候选以闭式解校正尺度漂移，并给出有界的污染偏差。
◆ 在校正尺度后，仅用与校正尺度一致的回环候选构建位姿图修正位姿，从而兼顾鲁棒性与精度。
◆ 方法无需训练，可统一处理室内房间到数公里驾驶等大范围重复环境中的回环污染。
在七个基准、77个序列上取得最先进精度，并且是唯一完成全部77个序列的系统。</td></tr>
</tbody>
</table>
</div>

<div align='right'><a href='#top'>↑ 返回顶部</a></div>

<h2 id='sfm'>SFM</h2>

<div class="table-container">
<table>
<thead><tr><th>日期</th><th>标题</th><th>摘要</th></tr></thead>
<tbody>
<tr><td>2026-12-15</td><td>On-the-Fly S3D: Online Open-Vocabulary Semantic 3D Reconstruction from UAV Imagery<br><a href='http://arxiv.org/pdf/2612.24560'>论文</a></td><td>论文提出On-the-Fly S3D，一个面向无人机RGB影像的在线近实时开放词汇语义3D重建框架。
◆ 利用在线SfM约束将单目深度预测对齐到全局统一尺度，实现增量TSDF稠密重建。
◆ 将新图像经开放词汇分割得到的2D语义分数图投影到重建的3D几何上。
◆ 在多视角语义融合中引入深度一致性与局部可见性约束，抑制深度误差和遮挡噪声。
在三个大规模STPLS3D场景上，其语义精度显著优于现有在线基线。
同时具有更高处理速度，更好兼顾几何精度、3D语义准确性与计算效率。</td></tr>
<tr><td>2026-12-15</td><td>DeCo: Training-Free Basis Maps for Depth Correction<br><a href='http://arxiv.org/pdf/2612.24222'>论文</a></td><td>前馈深度预测虽能生成密集深度，但常缺乏多视图一致性，逐图像仿射校正因误差非线性且随区域变化而不足，密集细化或训练专用低维深度基又代价高。DeCo提出无需训练地从现成深度网络末层输入特征中提取深度基：这些网络通常将log深度表示为该特征的线性组合，对其降维即可得到紧凑、空间变化的深度参数化。  
◆无需训练，直接从现成深度网络末层特征提取低维空间变化深度基。  
◆用特征降维构建DeCo参数化，替代逐图仿射、密集细化或专用训练网络。  
◆可即插即用集成到深度补全及EPO、MP-SfM、BLASt3R等管线，每图仅少量参数。  
实验表明，DeCo在多个单目深度模型和上述重建系统中均提升深度精度与多视图一致性。</td></tr>
<tr><td>2026-12-14</td><td>JADES: Influence of Environmental Overdensity on Variations from the Star-Forming Main-Sequence between 1&lt;z&lt;8<br><a href='http://arxiv.org/pdf/2612.23236'>论文</a></td><td>该研究利用JWST JADES DR5中GOODS-S/N的72646个星系，在1&lt;z&lt;8系统分析局域环境密度对恒星形成主序偏离的影响。
◆采用第五近邻投影距离构建连续局域环境密度，并识别出6386个密度约为宇宙均值4倍的过密环境星系，实现大样本跨红移环境测量。
核心结果发现位于SFMS上的星系其典型恒星形成率不随局域密度变化。
◆在SFMS下方，最高恒星质量（&gt;10^10 M⊙）和最低红移（1&lt;z&lt;1.5）的过密星系比场星系表现出过去约300 Myr更强的恒星形成抑制。
◆这种环境影响可延伸至z~5，低于SFMS星系相对SFMS群体显著偏向高过密（p&lt;0.05），而5&lt;z&lt;8过密与场星系恒星形成历史相似。
这些结果为局域环境密度在星系演化中发挥重要作用提供了进一步证据。</td></tr>
<tr><td>2026-12-14</td><td>PoseSpecGS: Pose-Aligned Multimodal Gaussian Splatting with Spectrum-Response Rendering<br><a href='http://arxiv.org/pdf/2612.22300'>论文</a></td><td>PoseSpecGS面向多模态新视角合成，旨在解决模态相关外观差异与相机位姿不准确导致的紧凑可复用表征学习难题。
◆提出Spectrum-Response Rendering，利用紧凑的模态-通道响应算子从alpha合成的共享高斯光谱特征合成模态特定图像。
◆提出Cross-Modal Alignment，将辅助模态相机注册到RGB SfM骨干，并以RGB引导的重投影一致性联合优化位姿与场景参数，无需已知rig外参或同步帧对应。
◆构建支持静态与时间条件多模态重建的统一表示，并利用跨场景预训练的共享响应算子实现仅RGB监督下的零样本一对多模态迁移。
实验表明该方法在评测基准上取得最先进重建质量，同时降低模型存储并减少训练迭代次数。</td></tr>
<tr><td>2026-12-14</td><td>Boltzmann Is All You Need<br><a href='http://arxiv.org/pdf/2612.22072'>论文</a></td><td>本文把统计力学与深度学习统一为计算热力学框架，用神经网络估计单序列能量景观，并以竞争选择定义分子与语义特异性。
◆ 将softmax注意力视为Boltzmann分布、序列负对数概率视为自由能，建立可计算的能量与自由能统一语言。
◆ 把分子特异性定义为竞争与不确定性下最低自由能配对，把语义特异性定义为验证器判定下最低语义自由能，并作为智能的操作定义。
◆ 提出统一架构：预训练模型提供单序列景观，对比编码器以对称InfoNCE计算成对能量，交叉注意力解码器合成目标条件候选。
◆ 由SFM扩展到TLM，提出语义工程：生成器提议、验证器筛选、TLM选择与生成，类似免疫正负选择。
该工作以验证器耦合的TLM偏好已验证答案并拒绝离靶响应，从而统一分子与语义特异性。</td></tr>
<tr><td>2026-12-11</td><td>Edge-based Pose Optimization for 3D Foundation Models Revisited<br><a href='http://arxiv.org/pdf/2612.18375'>论文</a> | <a href='https://github.com/mattiadurso/EPO'>代码</a></td><td>论文核心贡献是重新审视基于边缘的3D基础模型位姿优化，在无需关键点匹配或轨迹的情况下，通过解决边缘歧义、离散化和条件问题，缩小3DFM相机位姿与经典SfM的差距。  
◆ 提出亚像素边缘对齐的联合优化方法，在粗到细调度下同时优化冻结3DFM的相机与深度。  
◆ 方法统一支持离线重建、在线重建和视觉重定位，无需关键点匹配或轨迹。  
◆ 可即插即用于六种3DFM，并保持高效运行。  
实验显示ETH3D上VGGT-Ω的AUC@1从23.1升至86.4（特征度量阶段87.4），离线位姿基准匹配或超越COLMAP+LoMa且最高16倍加速，在线在八个数据集中的六个取得最低轨迹误差，重定位匹配或超越现有最优。</td></tr>
<tr><td>2026-12-11</td><td>Wide Area VISTA Extragalactic Survey (WAVES): photometric redshift catalogue and target selection for spectroscopy<br><a href='http://arxiv.org/pdf/2612.18367'>论文</a></td><td>本文面向4MOST WAVES巡天约200万条星系光谱的目标预选需求，基于WAVES ugriZYJHKs测光构建了测光红移星表，并说明其在WAVES光谱目标选择中的应用。研究采用SFM、GPz、TOPz和XGBoost四种方法估计测光红移，再通过对数池化融合各方法后验，并利用DESI DR1光谱红移在WAVES星等限内验证，表明融合方法具有最低的离群率和散射，校准/训练与验证表现相当，Wide和Deep区域目标选择完备度均超过98%。
◆ 构建了面向WAVES大规模光谱目标预选的测光红移星表，并给出基于测光红移的目标选择流程。
◆ 采用对数池化融合四种异构测光红移方法的后验分布，缓解单方法系统偏差并提升测光红移精度。
◆ 在DESI DR1验证中实现最低离群率和散射，并在Wide与Deep区域达到超过98%的目标选择完备度。</td></tr>
<tr><td>2026-12-11</td><td>Enabling VGGT for Pose-Free Sparse-View 3D Gaussian Splatting<br><a href='http://arxiv.org/pdf/2612.17828'>论文</a></td><td>本文针对无位姿稀疏视图新视角合成中SfM脆弱、3DGS初始化敏感的问题，提出利用VGGT联合预测相机与稠密几何的初始化流程。
◆针对3DGS光栅化器固定近平面裁剪与VGGT非度量预测不兼容的尺度不变性限制，提出尺度自适应近平面以恢复近平面裁剪的尺度等变性。
◆采用结合RoMa-v2匹配的GGPT缓解VGGT残余多视图不一致，并重新校准使其优先保障渲染质量而非点云精度。
在Tanks &amp; Temples、MVImgNet和LLFF的3、6、12视图设置下，与无位姿稀疏视图基线比较渲染质量和位姿精度。
整体贡献是打通VGGT用于无位姿稀疏视图3DGS初始化的可用路径，并提升该场景下的重建表现。</td></tr>
<tr><td>2026-12-10</td><td>Adapting Speech Foundation Models for Target-Speaker ASR via Prefix-Based Enrollment-Mixture Attention<br><a href='http://arxiv.org/pdf/2612.17066'>论文</a></td><td>论文系统追问“何种预训练语音基础模型天然适合目标说话人ASR”，并围绕该问题开展适配与评测。  
◆提出FAME框架，将语音基础模型适配为目标说话人条件表示生成器，并交由冻结大语言模型解码，结构简单有效。  
◆提出PEMA机制，将注册语音帧前置到混合语音帧，复用预训练自注意力完成双向跨序列交互，且不引入新参数。  
◆系统比较HuBERT、WavLM、Whisper和AuT，发现WavLM在不同条件方法下稳定优于其他骨干（包括Whisper），并揭示冻结表示效果差、必须适配。  
◆提出基于转写的说话人错误率SER，与WER互补评估目标说话人选择。  
实验显示FAME-WavLM在LibriMix和LibriSpeechMix上取得4.64% WER和0.45% SER，六个测试条件WER最低，并在AMI-SDM和NOTSOFAR-1真实会议场景中表现有竞争力。</td></tr>
<tr><td>2026-12-10</td><td>Unlocking 3D in Video DiTs: Camera Adapters with SfM Supervision<br><a href='http://arxiv.org/pdf/2612.16999'>论文</a></td><td>本文证明大规模视频扩散Transformer蕴含的3D空间先验可被显式用于新视角合成，并以极轻量方式解锁其相机几何能力。
◆提出并行相机注意力适配器，通过相机感知位置编码把相对相机几何直接注入注意力计算。
◆提出稀疏对应损失，利用已知相机极线几何验证的稀疏SIFT对应，以InfoNCE目标直接监督适配器的查询—键投影。
该方法仅在冻结的1.3B参数视频DiT上增加2.7%可训练参数，即可单次端到端从一张或多张输入图像生成最多20个任意角度且几何一致的新视角。
在SeVA基准的三项划分中两项超越此前所有方法，最高达28.1 dB PSNR，且比专用新视角合成模型更参数高效。
生成视图的几何一致性还足以支持下游3D高斯泼溅，从单张照片重建3D场景表示。</td></tr>
<tr><td>2026-12-09</td><td>Learning to find printed layers in concrete point clouds<br><a href='http://arxiv.org/pdf/2612.14293'>论文</a></td><td>该论文针对3D混凝土打印逐层质量评估，提出利用已有手动高度记录和监督学习从对齐SfM点云中识别水平层边界。  
◆构建含96次扫描、26个试件、141条内部边界的数据集，并将层边界识别建模为已知层数下的学习任务。  
◆使用点云形状剖面与人工高度记录训练Extra-Trees模型，实现打印层边界的自动定位。  
◆在留出试件上系统评估边界误差、Dice一致性及其对厚度测量的影响。  
给定层数时，Extra-Trees将边界MAE较均值基线降低31.8%，26个留出试件中23个改善，Dice为95.42%对93.47%。  
该方法支持重复层测量，但物理尺度与曲线接缝精度尚未验证，且更小边界误差不总带来更优厚度测量。</td></tr>
<tr><td>2026-12-09</td><td>Geometric quality assessment of 3D-printed concrete using structure from motion point clouds<br><a href='http://arxiv.org/pdf/2612.14292'>论文</a></td><td>本文提出一种面向3D打印混凝土几何质量评估的点云工作流，将SfM与多视图立体重建的点云与统一CAD参考对齐比较。该工作流同时报告表面距离、表面法向方向差异和空间分布图，以描述打印形状与设计的偏差程度及其发生位置。九件试件案例表明，较小平均距离并不必然意味着整体更一致，需结合距离分布和空间图判读。
◆提出连接整体形状评估与局部偏差定位及范围的点云评估流程。
◆融合表面距离、法向方向差异和空间图的多指标偏差描述方法。
◆利用距离分布与空间图联合区分广泛形状差异和局部集中偏差，并指导后续重点检查。</td></tr>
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
</tbody>
</table>
</div>

<div align='right'><a href='#top'>↑ 返回顶部</a></div>

<h2 id='image-matching'>Image Matching</h2>

<div class="table-container">
<table>
<thead><tr><th>日期</th><th>标题</th><th>摘要</th></tr></thead>
<tbody>
<tr><td>2026-12-11</td><td>Edge-based Pose Optimization for 3D Foundation Models Revisited<br><a href='http://arxiv.org/pdf/2612.18375'>论文</a> | <a href='https://github.com/mattiadurso/EPO'>代码</a></td><td>论文针对多视图3D基础模型相机位姿精度不足，提出无需关键点匹配或轨迹、仅靠边缘对齐的位姿优化框架，在离线/在线重建与视觉重定位中弥合与经典SfM的差距。
◆ 将图像边缘与子像素残差对齐，显式处理边缘歧义、离散化和条件数问题，避免关键点匹配与轨迹依赖。
◆ 在冻结3DFM上联合优化相机位姿与深度，无需微调基础模型。
◆ 采用由粗到细调度实现稳定收敛，并统一服务于离线重建、在线重建和视觉重定位。
◆ 方法可原样应用于六种3DFM，展现跨模型通用性。
实验显示ETH3D上VGGT-Ω的AUC@1从23.1升至86.4（加特征度量阶段87.4），离线匹配或超过COLMAP+LoMa且最高16倍加速，在线八数据集六项最低轨迹误差并重定位达SOTA。</td></tr>
<tr><td>2026-12-09</td><td>Match Ambiguity as a Pre-Render Warning of Panorama Stitching Failure on Retail Shelves<br><a href='http://arxiv.org/pdf/2612.14912'>论文</a></td><td>论文针对零售货架全景拼接中重复产品导致“无缝但错位”失败难以检测的问题，提出在渲染前利用可用信号进行预警，并构建五项置信启发式逐项评估。◆提出以匹配歧义作为核心预渲染预警信号，判断每幅图是有一个明显最佳邻图还是两个相近候选，从而在拼接前识别错误匹配风险。◆系统评估五项预渲染信号及固定组合，发现在RemRetail100 v2域偏移场景中匹配歧义单独达到AUC 0.829，其余信号贡献有限。◆利用207个序列的盲人判断验证信号有效性，并在开发集训练简单逻辑回归检测器，留出测试集一次评估达到AUC 0.855。◆与三种现有失败检查对比，揭示依赖匹配强度的检查会把错误全景评得更可信，而学习型图像对分类器性能接近匹配歧义但需像素和GPU。总体贡献在于将失败检测前移到渲染前，并提供轻量、可泛化的零售货架拼接失败预警方案。</td></tr>
<tr><td>2026-12-09</td><td>A Spatially Composable Visual Magnitude Direction Enables Causal Control of Quantity Decisions in Vision-Language Models<br><a href='http://arxiv.org/pdf/2612.14485'>论文</a></td><td>本文识别并验证了视觉数量判断中的可复用近似数量坐标VMF，并据此提供无需训练即可因果控制视觉语言模型数量决策的接口。
◆ 发现早期多模态层中存在一维视觉数量纤维VMF，可组织带符号的区域数量差异。
◆ VMF仅用500个合成点阵估计，却能无需重拟合迁移到渲染图像、自然图像和新空间比较。
◆ 在计数与紧凑性最强冲突下，VMF有98.7%跟随真实计数，而直接回答仅51.3%，推理提示也只恢复到68.8%。
◆ 空间平衡的激活添加可因果控制模型判断哪一区域数量更多，自然图像目标成功率达92.3%，随机和正交方向接近随机。
◆ 移除VMF使CountBench-Hard准确率下降16.8点且基本保留非数量行为，效应跨模型复现，并不成比例地削弱推理提示优势。</td></tr>
<tr><td>2026-12-09</td><td>Sample&amp;Fuse: Enhancing Feed-Forward 3D Gaussian Splatting Renders with Per-Ray Depth Distributions<br><a href='http://arxiv.org/pdf/2612.13496'>论文</a></td><td>本文针对前馈3D高斯泼溅新视角渲染细节不足、现有增强器易产生幻觉或依赖不可靠单深度的问题，提出利用每条目标射线上高斯合成权重形成的逐射线深度分布来指导增强。  
◆ 利用逐射线深度分布定位输入视图中的候选细节，比单一深度或图像匹配更可靠。  
◆ 设计单次前馈增强器Sample&amp;Fuse，沿多个候选深度采样输入视图并逐像素学习融合采样颜色与原始渲染。  
◆ 同一网络无需重训即可提升未见前馈骨干模型，并可零样本迁移到新数据集和4K渲染。  
在相同渲染上，Sample&amp;Fuse取得所评估增强器中最高的PSNR。  
六输入视图下LPIPS平均降低38%，显示出强泛化与实用价值。</td></tr>
<tr><td>2026-12-08</td><td>CLORB: Augmenting ORB with Self-Generated Global Context<br><a href='http://arxiv.org/pdf/2612.12536'>论文</a></td><td>论文提出CLORB，通过自生成全局上下文增强ORB描述子，以提高关键点匹配性能。
◆从初始ORB匹配的关键点之间连接虚拟线，自生成线对应关系，为描述子提供全局上下文。
◆利用线对应计算CLAD二值描述子，并将其与原始ORB描述子拼接，形成同时包含局部与全局信息的增强描述子。
◆基于增强描述子迭代更新关键点对应关系，使匹配性能逐步提升。
◆在HPatches和TUM RGB-D数据集上验证了该方法能在少量迭代内获得更好匹配效果，同时保持适合实时应用的计算效率。</td></tr>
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
</tbody>
</table>
</div>

<div align='right'><a href='#top'>↑ 返回顶部</a></div>

<h2 id='sensor-calibration'>Sensor Calibration</h2>

<div class="table-container">
<table>
<thead><tr><th>日期</th><th>标题</th><th>摘要</th></tr></thead>
<tbody>
<tr><td>2026-12-14</td><td>Development of a Low-Cost 3D-Printed Four-Degree-of-Freedom Delta Robot as a Multidisciplinary Engineering Education Platform<br><a href='http://arxiv.org/pdf/2612.22352'>论文</a></td><td>本文提出并实验验证了一套低成本4自由度3D打印Delta机器人平台，重点面向多学科工程教育。◆构建了融合增材制造机械结构、带编码器步进电机、Raspberry Pi、可编程电机驱动和相机检测的低成本软硬件系统。◆集成并实验研究了正逆运动学、工作空间约束、前馈反馈控制、相机标定与视觉引导抓取—旋转—放置操作。◆提出脚手架式学习框架，使学生可参与机械设计、制造装配、运动建模、控制编程、计算机视觉和系统集成。◆以约800至1000加元制造成本展示了对商用机器人教学设备的可及替代潜力。实验结果验证了部分技术性能，课堂实施与学习成效评估被列为未来工作。</td></tr>
<tr><td>2026-12-12</td><td>AlignTac: Learning Precise Contact Geometry and Pose from Sparse Labels<br><a href='http://arxiv.org/pdf/2612.20198'>论文</a></td><td>AlignTac提出用少量标定触觉图像监督未标定接触，学习精确接触几何与位姿。
◆将每个标定触觉图与物体网格的多组扰动位姿配对，训练对齐器恢复已知接触状态，从而免去额外运动学标定。
◆由对齐网格提供深度、法线和平面位姿标签，仅用少量标定触摸即可跨会话和跨物体监督。
◆针对配准误差对接触重建影响更大的问题，用所有对齐触摸监督位姿，仅在渲染与观测触觉图高度一致时监督深度和法线。
◆利用未标定重装图像和测试时复用对齐器，提升直接位姿预测与最终成功率。
重装后每物体仅25次标定触摸（原标签8%）即优于全量标签预测器，加入未标定图像使2°内直接位姿成功率由24.5%升至39.5%，测试时复用对齐器达91.6%。</td></tr>
<tr><td>2026-12-11</td><td>Action-Free Spatial Supervision Boosts Hand-Eye Generalization<br><a href='http://arxiv.org/pdf/2612.19323'>论文</a></td><td>本文提出Spatially Aligned Policy（SAP），用无动作的相机帧末端执行器位姿监督显式将视觉表示锚定到机器人空间构型，从而提升手眼泛化。◆ SAP通过共享视觉表示同时预测相机EEF位姿并条件化动作专家，使动作块预测获得空间对齐的视觉特征。◆ 相机EEF标签可独立于动作演示获取，借助高保真仿真的运动学与相机几何为额外视角和目标本体渲染图像提供空间监督，突破动作数据覆盖的视角和本体限制。◆ 部署时仅需RGB图像和本体感知，无需深度或相机标定，即可实现空间对齐策略。实验显示RoboSuite留出视角成功提升31%、目标本体提升15%，RoboTwin五本体平均新本体成功从47.3%升至64.6%，双手机器人和实机视角偏移下一致提升。此外，SAP仅用目标本体相机EEF监督即可从YAM迁移到Flexiv而无需目标动作演示，平均任务进度较行为克隆提升11%。</td></tr>
<tr><td>2026-12-10</td><td>DebrisBench: Evaluating and Improving Robotic Grasping and Sorting of Construction and Demolition Waste<br><a href='http://arxiv.org/pdf/2612.16100'>论文</a></td><td>本文提出DebrisBench，用1400个保留仿真场景、真实照片识别和识别误差注入仿真，系统评测建筑拆除垃圾的抓取、材料识别与分拣。评测发现零样本视觉语言模型单件/堆叠识别最高仅77.5%/66.4%，家用与几何训练的抓取规划器对垃圾清除率最高仅69.6%/88.1%，远低于oracle的96.8%。为此作者提出一种深度仅抓取规划方法，加入失败尝试记忆、仿真训练的成功预测网络，并从抓取中在线推断夹爪摩擦和手眼标定误差。该方法把清除率从84.8%提升至94.3%，加网络后达95.6%；拒绝高风险抓取时以98%成功率清除90.9%，复杂条件下接受抓取成功率从65%升至92%，真机清除84件中的83件。
◆构建首个面向建筑拆除垃圾堆的抓取—识别—分拣一体化评测基准DebrisBench，并量化识别误差对分拣的影响。
◆提出融合失败记忆、仿真成功预测与在线参数推断的深度仅抓取规划改进方法，显著提升复杂垃圾堆中的清除率和抓取成功率。</td></tr>
<tr><td>2026-12-09</td><td>Rig Attention: Training-Free Multi-Camera Video Generation<br><a href='http://arxiv.org/pdf/2612.14551'>论文</a></td><td>本文提出Rig Attention（RigAttn），一种无需训练的多相机视频生成机制，将相机标定作为生成输入，解决文生视频扩散模型缺乏多相机rig概念、跨视角不一致的问题。
◆ 每个相机运行冻结模型副本，并在自注意力中读取相邻相机token，将其RoPE位置按光线在当前相机画面的落点重新分配并延伸到边界外。
◆ 该设计使每个视角保持全分辨率视频和独立prompt或条件，同时即使相机间无共享像素也能形成统一场景。
◆ 在不共享像素的rig上，它是唯一能连接各视角且保持接近骨干模型单视角质量的方法，指标与用户研究均排名第一。
在nuScenes上取得测试汽车生成器中最低跨视角误差MEt3R 0.306，并保持有竞争力的保真度；该机制还可迁移到文生图和文生音频模型。</td></tr>
<tr><td>2026-12-09</td><td>RayWrist: Geometry-Guided Wrist-Token Completion for Frozen Vision-Language-Action Models<br><a href='http://arxiv.org/pdf/2612.14342'>论文</a></td><td>RayWrist针对预训练VLA部署时手腕视图可能缺失的问题，提出一种在冻结预训练视觉编码器和策略的前提下补全缺失手腕特征的学习型适配器。
◆利用机器人-相机几何选取以工具为中心的裁剪，并将局部交互线索组织到工具坐标系网格中。
◆设计学习式读出模块，沿手腕相机射线聚合空间证据，以补全策略原生的手腕token。
◆仅依赖保留的RGB观测、机器人状态和相机标定进行部署，无需深度或额外相机，并可按需启用适配器使同一策略兼容全视图与缺失手腕设置。
◆在适配器训练中引入全视图条件对齐，使补全特征与完整视图条件对齐。
实验表明，在LIBERO无手腕RGB时，RayWrist相对原生微调分别提升π0.5和GR00T N1.7达7.7和5.15个百分点，并在RoboTwin 2.0、双臂真实机器人及RoboCasa头相机学习上验证有效性。</td></tr>
<tr><td>2026-12-08</td><td>Spatiotemporal Synchronisation of an Onboard Multisensor System for Railway Perception and Mapping<br><a href='http://arxiv.org/pdf/2612.12579'>论文</a></td><td>本文提出一套机车载相机、LiDAR、惯性与导航多传感器铁路感知与建图系统，实现按时间戳关联并在Livox Avia坐标系中配准。
◆ 采用PTP将相机和LiDAR时钟同步至GNSS时间基准，并将独立导航单元时间戳转换为UTC，实现多源数据稳定关联。
◆ 设计机器人臂棋盘格相机内参与扫描匹配双LiDAR标定流程，并利用轨距约束获得LiDAR-相机初始变换。
◆ 提出仅165万参数的LightCalibNet，通过多尺度跨模态匹配和置信加权几何优化精化外参，在KITTI和OSDaR23上取得厘米级与亚度级精度。
◆ 在约15公里重载机车实地试验中验证时间同步性能，相机和LiDAR与惯导的95分位时间差低于2.4毫秒，相机-LiDAR为43.3至47.8毫秒，并重建铁路走廊密集彩色点云地图。
该系统为铁路感知与建图提供了可复现的时空同步、标定与多传感器融合方案。</td></tr>
<tr><td>2026-12-07</td><td>One-VIO: Intrinsics and Extrinsics Calibration-Free Learned Visual-Inertial Odometry for Any Lens<br><a href='http://arxiv.org/pdf/2612.12068'>论文</a> | <a href='https://rvp-group.github.io/one-vio/'>代码</a></td><td>One-VIO提出一种无需相机内参和相机-IMU外参标定的学习式视觉惯性里程计，可在任意镜头上从零开始并在线估计参数。  
◆采用单一相机模型直接处理未校正图像，模型在超过180度视场下仍有效，从而支持任意镜头。  
◆从一万余次真实镜头标定中学习镜头先验，以缓解焦距与畸变之间的歧义。  
◆利用相机与IMU同步旋转的约束，在相机-IMU旋转未知时先用陀螺仪约束焦距。  
◆设计惯性后端，从单位初值估计相机-IMU旋转、杆臂和时间偏移。  
实验表明，有官方标定时其精度接近最佳VIO且失败序列更少；无标定时其成功跟踪的留出序列数超过最佳方法两倍，准确率仍具竞争力。</td></tr>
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
</tbody>
</table>
</div>

<div align='right'><a href='#top'>↑ 返回顶部</a></div>

<h2 id='robot-vlm'>Robot VLM</h2>

<div class="table-container">
<table>
<thead><tr><th>日期</th><th>标题</th><th>摘要</th></tr></thead>
<tbody>
<tr><td>2026-12-15</td><td>PokeBot: Physics-Ready Digital Twins from a Phone and a Poke<br><a href='http://arxiv.org/pdf/2612.25144'>论文</a></td><td>PokeBot提出一种低成本、易获取的框架，利用人类戳击的力读数与单手机/平板LiDAR深度捕获，将真实物体转化为富含交互物理属性的仿真资产，服务于real2sim2real操作。
◆仅用20美元力探针和手机LiDAR，无需动作捕捉、多轴力/力矩传感器或机器人，即可完成单力传感器系统辨识。
◆利用基础视觉模型从手机彩色视频与深度恢复物体几何和运动，并借助人类交互直觉选择信息量大的推击。
◆可扩展到复杂环境和物体，结合单目智能体场景重建生成含滑动与铰接物体的结构化场景，如厨房台面和办公桌。
在35个物体及铰接部件、3个扫描场景共404个留出戳击上，拟合孪生将未见戳击的运动预测误差较VLM猜测物理资产降低58-72%。
并在三种机器人形态的129次真实机器人rollout中验证了PokeBot资产的sim2real迁移。</td></tr>
<tr><td>2026-12-15</td><td>NavMoments: Benchmarking Open-World Navigation Reasoning in Vision-Language Models<br><a href='http://arxiv.org/pdf/2612.25045'>论文</a></td><td>论文提出NavMoments，将开放世界机器人导航评估从回合级成功率转向可定位的步级决策诊断。
◆把导航拆解为“当前可去哪、下一步该去哪、是否仍在正确路径”三个核心问题，形成六类任务、逾1万道题的真实录制与室内仿真混合基准。
◆为不依赖参考轨迹评估开放式路径规划，对约2万帧真实图像标注可通行地形、具身相关障碍物和遮挡地面的分层图像空间掩码。
◆系统评测16个专有与开放权重视觉语言模型，揭示仿真虽大体保留模型排名，却掩盖真实场景中的关键失败模式。
◆在真实场景中仅6个模型在所有任务上超过图像盲基线，最强开放权重模型仍落后领先专有模型14至38个百分点。
结果还显示顶尖模型常在部分遮挡路径上失败，单次决策估计需6至110秒，凸显开放世界推理精度与实时部署挑战。</td></tr>
<tr><td>2026-12-15</td><td>Mind the Cache: Agentic KV Memory Control for World Action Models<br><a href='http://arxiv.org/pdf/2612.24836'>论文</a></td><td>本文针对记忆依赖操作中后期所需信息先于使用而从视野消失的问题，提出面向世界动作模型的智能体KV记忆控制方法AMiND。核心思想是不再由智能体用语言、点或框指示策略，而是让推理智能体直接写入并操控WAM动作专家所注意的原生KV缓存，从而把智能体推理与WAM执行直连。
◆ 以VLM作为智能体维护文本长期记忆，通过任务模式落地确定记什么，并通过步骤成功验证决定何时更新。
◆ 每个动作块前，智能体基于长期记忆生成当前步工作记忆，并分三部分写入原生KV：文本编码的进度、过去帧的WAM自身KV关键帧、当前帧KV上的区域标记。
◆ 动作专家以自身注意力像读取当前观测一样读取该工作记忆，从而保留精确视觉细节并直接指导执行。
方法在RMBench和RoboTwin-MeM上分别达到95.8%和92.1%的平均成功率。</td></tr>
<tr><td>2026-12-15</td><td>Anneal: Hand Pose, Camera Trajectory, and Action Language from a Single World Model for Egocentric Video<br><a href='http://arxiv.org/pdf/2612.24835'>论文</a></td><td>Anneal通过参数高效适配单一冻结的Cosmos 3 MoT世界模型，将第一视角视频一次性转换为双手3D姿态、头相机度规轨迹和逐手动作语言，避免多模型串联的遮挡丢失、尺度漂移与跨模态不同步。
◆以单次前向统一输出三类帧对齐监督，生成塔回归连续3D手骨架与相机运动，理解塔输出宏观活动及双槽逐手时间线。
◆利用双向时序上下文和预训练世界先验实现遮挡下的隐式补全，无需手部检测器，并以相机内参条件化保证度规相机轨迹。
◆在ARCTIC、HOT3D和EgoStandard上取得1.000/0.992/1.000手帧准确率与15.33/15.22/9.19 mm MP-p误差，相机弧长比0.941/0.987，翻译RPE 14.4/13.3 mm。
◆提出AnnealBench（49个第一视角操作片段），总体69.33，较未适配Cosmos 3提升7.47，接近GPT-6.3 Astra的72.39，过渡精度0.820最高。
◆训练数据扩至2万小时使腕部误差降61%（57.9至22.5 mm）、手指误差降48%（12.7至6.6 mm），呈无饱和对数线性缩放。</td></tr>
<tr><td>2026-12-15</td><td>HROD: Hazard-Relevant Out-of-Distribution Detection via Semantic Variable Selection<br><a href='http://arxiv.org/pdf/2612.24829'>论文</a> | <a href='https://hazard-relevant-ood-detection.github.io/'>代码</a></td><td>本文提出HROD框架，借助视觉语言模型离线识别任务特定危险并选择少量需监控观测变量，实现对危险相关OOD的优先检测。
◆将危险相关性引入OOD检测，减少对与物理安全无关分布偏移的误报警和不必要干预。
◆用VLM完成任务特定危险识别与语义变量选择，仅监控小规模观测子空间。
◆针对每个危险，在选定子空间中基于安全专家轨迹构建k近邻OOD检测器。
◆用保形预测校准阈值，在专家数据分布内提供限制误报的统计保证，且VLM仅离线使用避免在线延迟。
在推土机、挖掘机和装载机仿真任务中，该方法优先检出危险相关OOD并降低无关变量OOD报警。</td></tr>
<tr><td>2026-12-15</td><td>Benchmarking vision-language models for surgical action anticipation<br><a href='http://arxiv.org/pdf/2612.24762'>论文</a></td><td>本文提出STABench，这是首个要求视觉语言模型根据前序视频帧和工作流历史预测下一手术片段中完整并发动作集合的基准，包含来自腹腔镜胆囊切除和机器人辅助根治性前列腺切除的7120个样本。
◆构建了覆盖两类手术、基于两个公开数据集的完整动作预测基准，强调同时预测全部并发动作而非单一动作。
◆系统评测15个通用与医学视觉语言模型，发现无一明显优于仅依赖工作流历史的简单规则，且许多错误涉及高风险临床动作。
◆分析揭示模型过度依赖工作流历史、对当前动作感知不足是关键瓶颈，并发现任务特定微调收益最大而思维链和上下文学习帮助有限。
这些结果表明，可靠的手术动作预判需要能准确感知手术视频并理解术式进程的视觉语言模型。</td></tr>
<tr><td>2026-12-15</td><td>How Do Large Language and Vision-Language Models Pack a Box? Evaluating AI Models for Grocery Packing Sequences<br><a href='http://arxiv.org/pdf/2612.24717'>论文</a></td><td>本文核心贡献是构建杂货装箱序列评估，检验大语言模型与视觉语言模型能否复现人类隐含装箱原则，并为机器人部署提供依据。作者对OpenAI GPT、Google Gemini和Anthropic Claude的模型在纯文本、纯图像及图文联合三种提示模态下开展基准比较，分析首尾物品选择、与人类偏好序列的对齐度及无清单时的幻觉。
◆创新性地跨三大AI提供商和三种输入模态系统评估装箱序列，揭示前沿模型仅在全局层面部分复现人类启发式、在序列边界出现系统性失败。
◆发现视觉输入对强模型有增益但对弱模型反而降级，提出能力不对称及其对稳健部署的启示。
◆指出输出可靠性与序列质量是相互独立的评估维度，二者均需在真实集成中检验，并强调约束执行与人工监督对物理安全仍不可少。</td></tr>
<tr><td>2026-12-15</td><td>Done or Gone Wrong, at a Glance: An Online Judge for Closed-Loop Embodied Agents<br><a href='http://arxiv.org/pdf/2612.24607'>论文</a></td><td>本文提出Glancer，一个策略无关的4B在线裁判，将“当前子任务是否完成”和“是否出错”统一为单一概率接口，并以流式推理在单GPU上达到29.0 ms/次（34.5 FPS）。
◆ 统一完成与故障检测的在线概率裁判接口，兼顾快速响应与策略无关性。
◆ 构建跨11种机器人与第一视角来源的2.8M子任务完成查询、超50K时序失败事件（规模超此前30倍）及匹配成功轨迹，并融合空间、因果和纯文本判断数据，支持跨本体迁移。
◆ 通过流式推理加速实现单GPU高频监控，在离线基准上优于前沿决策API、大型开放VLM和专用机器人奖励模型，且不损通用推理并零样本迁移真机。
闭环部署中，Glancer桥接慢速高层推理与快速在线反应，在Code-as-Policy故障恢复和实时动态操作中显著优于慢速周期检查。
这表明高频视觉监控对可靠闭环具身智能体至关重要，作者将开源模型权重、失败数据集、评测套件和加速推理代码。</td></tr>
<tr><td>2026-12-15</td><td>Knowing Where to Go: Generalizing Mobile Manipulation to Unseen Environments from a Single Video<br><a href='http://arxiv.org/pdf/2612.24470'>论文</a> | <a href='https://pairlab.github.io/know-where-to-go'>代码</a></td><td>本文针对当前视觉语言动作模型在新多房间布局中泛化差的问题，发现提供oracle空间引导可显著避免性能退化。
◆提出层次化移动操作框架，由高层策略从单段陌生环境视频导览中推断子任务与导航目标相对位置，并驱动冻结VLA复用已有导航与操作技能。
◆系统比较视频导览空间表示，发现显式预测环境3D结构比分布内更准确的表示具有更强跨环境泛化能力。
在十个仿真移动操作任务中，该方法在最具挑战的未见布局上使两种SOTA VLA性能提升一倍以上。
以XR-1为低层策略时，任务成功率由4.0%升至18.5%，完成物体放置比例由19.5%升至49.6%，匹配oracle空间引导并超过零样本GPT-6 Astra规划器两倍以上。
总体贡献在于将空间结构推断与冻结VLA技能复用结合，实现从单视频到未见环境的移动操作泛化。</td></tr>
<tr><td>2026-12-15</td><td>ARISE: Rehearsing Robot Actions with a Self-Evolving Stage-Structured Skill Tree<br><a href='http://arxiv.org/pdf/2612.24235'>论文</a></td><td>ARISE针对机器人操作中VLM规划虽准但动作提案不精确、事后干预难挽回不可逆失败的问题，提出执行前动作预演框架。系统让VLM结合图像与按需3D点查询检查TCP轨迹的预期物理后果，并决定原样执行或修订。
◆将自然语言指令组织为阶段结构化技能树，跨任务共享物理阶段模块，明确检查内容、修正方式与阶段完成条件。
◆通过离线递归自改进从日志自动构建并演化技能树，将失败归因到因果阶段、合并重复修正并选择性验证修订。
◆技能树以更紧凑的共享模块支持执行前预演，并可零样本迁移到未见动作源和前沿VLM自提案场景。
三轮RSI后，ARISE在RoboTwin 2.0 Hard将冻结π0.5提升至94.2%（+17.4 pp），在RoboDojo将InternW0-Δ提升至58.1%（+34.1 pp），同时技能树词数仅为等价扁平提示的42%。</td></tr>
<tr><td>2026-12-15</td><td>Knowing How Far Is Not Knowing Which Way: Robotics Progress Ranking Model for Test-Time Steering<br><a href='http://arxiv.org/pdf/2612.23627'>论文</a></td><td>论文指出现有测试时进度模型多估计全局轨迹推进，难以区分共享历史下局部候选动作，存在粒度错配。◆提出RoboPRM架构无关框架，统一全局进度估计与细粒度局部候选排序。◆通过从示范中间状态分叉并多尺度扰动动作合成反事实rollout，以模拟器子目标结果标注，使训练对齐测试时分支评分行为。◆在视觉语言模型和轻量视频潜变量Q-Former上验证，LIBERO局部排序准确率较最佳进度模型提升15.7点。作为即插即用评分器，RoboPRM在LIBERO、LIBERO-Plus和RoboTwin 2.0上使多种策略闭环成功率最高提升7.2点。</td></tr>
<tr><td>2026-12-14</td><td>Semi-Privileged Critics for Real-World RL<br><a href='http://arxiv.org/pdf/2612.23433'>论文</a></td><td>本文提出半特权评论家强化学习SPC，将前沿视觉语言模型同时用于中间奖励与评论家状态条件化，面向真实世界离策略强化学习。
◆利用前沿VLM在子任务验证完成时提供二值中间奖励，缩短TD自举时域以简化信用分配。
◆将任务进展相关的高层文本状态属性仅附加到评论家输入，以非对称特权信息简化价值估计。
在长时程、接触丰富的真实操作任务中，SPC提升成功率并将平均执行吞吐提高2.64倍。
该方法不改变执行器观测，却通过半特权评论家有效改善真实机器人强化学习。</td></tr>
<tr><td>2026-12-14</td><td>What Should a Planner Tell an Action Model? An Empirical Study of Context Conditioning in Vision-Language-Action Models<br><a href='http://arxiv.org/pdf/2612.23105'>论文</a></td><td>该论文系统拆解VLM规划器传给VLA的上下文为感知、知识、记忆、预测四层，并在6个VLA家族和3个基准上做单因素控制实验，回答“规划器该告诉动作模型什么”。◆发现可见细节无效，只有经训练注入的未观察信息才有帮助。◆发现VLA仍会编码无用文本，逐层探针显示零增益文本也进入动作预测。◆发现冗余上下文并非免费：长改写和替代格式无一致增益，但移除后成功率最高可降91点。◆在RoboMME七任务上，用9B/27B规划器完整输出训练VLA比仅指令提升15–35点；仅传当前子目标时，用真值子目标训练的VLA也受益。论文据此建议传递简洁、动作相关且策略不可见或不可推断的信息，并让训练上下文匹配部署上下文。</td></tr>
<tr><td>2026-12-14</td><td>Track Action Model: Repurposing a 3D Point Tracker as a Generalizable Manipulation Policy<br><a href='http://arxiv.org/pdf/2612.22942'>论文</a></td><td>本文提出Track Action Model（TAM），将预训练视频扩散3D点跟踪器重用作通用可泛化的机器人操作策略。
◆把视频扩散3D点跟踪器从感知预测工具转化为操作策略骨架，实现跨任务策略重用。
◆仅凭单张RGB-D观测和语言指令，预测锚定初始场景的密集3D场景运动，而非生成视频。
◆动作头读取任务相关点的运动潜变量，直接输出完整机器人位姿序列和夹爪命令。
◆仅在合成数据训练即可零样本迁移到含遮挡、干扰物和倒水等真实任务，优于视频生成流程及仿真训练VLM策略。
◆十次示范即可学习新任务并适应所有基线失败的布局，且保留密集跟踪监督能同时提升运动预测精度和任务成功率。</td></tr>
<tr><td>2026-12-14</td><td>Scaling Native Robot Control in Foundation Models from Pre-Training to Real-Time Deployment<br><a href='http://arxiv.org/pdf/2612.22941'>论文</a></td><td>本文提出SPAR全流程训练范式与实时推理系统，覆盖持续预训练、多任务多模态Co-SFT、多轮Agentic RL及亚100 ms边缘部署。
◆构建闭环物理数据引擎，将约50万条真实机器人轨迹（7平台、约160亿独特机器人token、7仿真套件）转为可回放验证的多轮动作对话。
◆在原生token空间直接输出末端位姿目标，无需外部harness或连续动作头，并以两阶段具身CPT、278K上下文Co-SFT和KL正则FDPO完成多轮RL。
◆全生命周期训练将3D空间控制从System 2内化到System 1，使zero-CoT优于Think，并在单张RTX 5090D上达92.0 ms/步（&gt;10 Hz、12.3倍加速）。
实验表明SPAR-9B以PEAR-27B三分之一参数在LIBERO达99.55%/99.15%、LIBERO-Plus 89.71%、OOD LIBERO-Pro 80.25%（+27.0 pp），RoboDojo 12.27%且24/54任务非零，16项VLM基准提升5.09 pp。
扩展至Qwen3.8-27B后RoboDojo达16.20%、26/54任务非零，VLM准确率76.85%（+6.18 pp）。</td></tr>
</tbody>
</table>
</div>

<div align='right'><a href='#top'>↑ 返回顶部</a></div>

<h2 id='robot-visual-semantic-recognition'>Robot Visual Semantic Recognition</h2>

<div class="table-container">
<table>
<thead><tr><th>日期</th><th>标题</th><th>摘要</th></tr></thead>
<tbody>
<tr><td>2026-12-15</td><td>Navigating Experts, Merging Online: LoRA Retrieval and Fusion for Continual Adaptation in Semantic Segmentation<br><a href='http://arxiv.org/pdf/2612.24711'>论文</a></td><td>针对开放词汇语义分割在机器人室内跨域移动时精度下降，现有持续测试时适应需昂贵在线微调且易过拟合，而模型合并又忽略数据流时序相关性。本文提出免训练的持续测试时适应框架NEMO。
◆ 构建域特定LoRA专家库，并通过多描述符索引在每帧检索最相关适配器。
◆ 设计持续合并策略，随时间动态融合检索到的适配器而非逐帧独立选择专家。
◆ 利用机器人数据流的时间相关性，在无需在线微调下实现跨域持续适应。
在ScanNet、ScanNet++及两种OVSS架构上均优于先进模型合并基线，并用真实机器人RGB-D相机生成的场景图验证了部署有效性。</td></tr>
<tr><td>2026-12-14</td><td>RoboMo: Bridging Humanoid Motion Generation and Whole-Body Dynamics via a Motion-Tracker-Guided Differentiable World Model<br><a href='http://arxiv.org/pdf/2612.06159'>论文</a></td><td>本文提出RoboMo，一个条件驱动的全身运动生成与控制框架，旨在从高层任务指令实现自主稳定的类人机器人全身运动，减少对预规划轨迹或遥操作的依赖。
◆采用模态特定表示分别提取文本语义与音乐分层时序特征，并以其引导潜在空间条件扩散模型去噪生成潜在运动序列。
◆设计运动掩码机制统一条件运动生成与运动预测，从而支持长时程全身运动生成。
◆提出语义分解与上下文条件运动预测，将长文本指令拆分为局部语义段，并生成具有平滑过渡的连续运动段。
◆构建由运动跟踪策略引导的可微机器人世界模型，对生成运动进行动力学rollout，并将跟踪误差反传以把运动分布优化至动态可行区域。
文本驱动运动与音乐驱动舞蹈实验验证了方法能生成多样、长时程全身运动，仿真和真机结果进一步表明物理反馈优化提升了生成运动的物理可执行性。</td></tr>
<tr><td>2026-12-12</td><td>LapDiGS: Real-Time Anatomy-Consistent Laparoscopic Simulation via Video Diffusion and Relightable Gaussian Splatting<br><a href='http://arxiv.org/pdf/2612.19636'>论文</a></td><td>本文提出LapDiGS，一种结合视频扩散与可重光照高斯溅射的腹腔镜sim-to-real框架，在保持几何一致性的同时提升合成视觉真实感并支持实时交互。
◆将视频扩散模型适配到真实腹腔镜视频，并引入深度、边缘、光流和语义分割四个控制分支以生成多视角观测。
◆利用生成的多视角观测联合优化组织特定高斯表示、材质属性与光照参数。
◆将高斯绑定到模拟器网格，使学习到的组织外观随组织形变和光照变化而更新，无需重复扩散推理。
◆在长期点跟踪上取得七种方法中最高精度，48帧后84.97%连续可见点平均PCK@3px，且渲染图像COLMAP重建Chamfer距离最低。
框架在单/四张RTX A6000上分别达17.57/30.28 FPS，为机器人学习提供具真实视觉与几何真值的实时仿真环境。</td></tr>
<tr><td>2026-12-11</td><td>ZETA-NAV: Zero-Shot Traversability-Aware Navigation for Uncertain Off-Road Environments<br><a href='http://arxiv.org/pdf/2612.18174'>论文</a></td><td>本文提出ZETA-NAV，一种面向不确定越野环境的零样本可通行性感知导航框架，无需领域特定训练即可估计地形可通行性。
◆ 融合视觉语言模型与开放词汇语义分割，由VLM提供地形类别和可通行性先验，经分割定位后结合LiDAR观测构建导航代价地图。
◆ 设计不确定性驱动反馈机制，持续监控规划路径并在检测到不确定区域时重新查询VLM，而非固定间隔查询。
◆ 支持导航过程中利用新识别地形类别在线更新地形词汇，并保留先前地形先验。
在六个越野仿真环境、五种基线的150次/方法试验中实现100%成功、零碰撞和0.95次/运行VLM重查询，较固定间隔查询减少90.2%，消融显示分割质量、VLM预测一致性和先验保留均影响性能；真实RGB相机与LiDAR实验也实现无碰撞导航。</td></tr>
<tr><td>2026-12-09</td><td>Towards Safe Robotic Perception: A Black-Box Defense Against Typographic and Visual Jailbreak Attacks in LVLMs<br><a href='http://arxiv.org/pdf/2612.14241'>论文</a></td><td>本文提出VLMPurifier，一种面向LVLM视觉感知安全的黑盒、免训练、推理时防御方法，无需访问模型参数、梯度、logits或内部表示。
◆ 设计双锚对比分数，将输入与原始LVLM响应及最小构造文本变体对照，检测视觉—语言不一致以识别受污染输入。
◆ 采用语义分割定位可疑区域，并通过反事实修复抑制排版攻击、视觉越狱和后门触发等内容，同时保留任务相关场景语义。
◆ 以“检测—定位—净化”的选择性干预替代全局处理，减少对良性内容的无谓失真，适配专有模型和资源受限机器人。
在MM SafetyBench、FigStep、JailBreakV-28K、SCAM及具身机器人场景中，方法最高达0.95 AUROC、约2.2秒开销，将攻击成功率最低降至0%，并保持干净准确率高于96%。</td></tr>
<tr><td>2026-12-05</td><td>Vision-based reinforcement learning framework for real-time control of extrusion-based bioprinting<br><a href='http://arxiv.org/pdf/2612.09139'>论文</a></td><td>本文提出一种基于分割的强化学习框架，将实时视觉感知与自主决策结合，用于挤出式生物打印的闭环过程控制。◆采用轻量级CNN对实时视频流进行语义分割，提取沉积宽度作为强化学习的紧凑状态表示。◆控制策略先在仿真中训练，再部署到嵌入式硬件实现实时推理，并在挤出式三维生物打印系统上完成硬件验证。◆系统基准测试Q-learning、PPO、TD3和SAC，发现SAC在精度、稳定性和收敛速度间取得最佳平衡。硬件实验中SAC使平均绝对挤出误差较无校正基线降低45.9%，TD3在欠挤出单条件下最大降低49.4%。该框架在仿真中还与传统P和PID控制器表现相当，验证了嵌入式视觉强化学习闭环控制的可行性。</td></tr>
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
<tr><td><a href='https://github.com/hku-mars/FAST_LIO'>FAST_LIO</a></td><td>5496</td><td>A computationally efficient and robust LiDAR-inert</td></tr>
<tr><td><a href='https://github.com/hku-mars/FAST-LIVO2'>FAST-LIVO2</a></td><td>4981</td><td>FAST-LIVO2: Fast, Direct LiDAR-Inertial-Visual Odo</td></tr>
<tr><td><a href='https://github.com/hku-mars/r3live'>r3live</a></td><td>2503</td><td>A Robust, Real-time, RGB-colored, LiDAR-Inertial-V</td></tr>
<tr><td><a href='https://github.com/hku-mars/FAST-LIVO'>FAST-LIVO</a></td><td>1669</td><td>A Fast and Tightly-coupled Sparse-Direct LiDAR-Ine</td></tr>
<tr><td><a href='https://github.com/hku-mars/loam_livox'>loam_livox</a></td><td>1634</td><td>A robust LiDAR Odometry and Mapping (LOAM) package</td></tr>
<tr><td><a href='https://github.com/hku-mars/LiDAR_IMU_Init'>LiDAR_IMU_Init</a></td><td>1564</td><td>[IROS2022] Robust Real-time LiDAR-inertial Initial</td></tr>
<tr><td><a href='https://github.com/hku-mars/Point-LIO'>Point-LIO</a></td><td>1408</td><td>Point-LIO</td></tr>
<tr><td><a href='https://github.com/hku-mars/livox_camera_calib'>livox_camera_calib</a></td><td>1330</td><td>This repository is used for automatic calibration </td></tr>
<tr><td><a href='https://github.com/hku-mars/FAST-Calib'>FAST-Calib</a></td><td>1165</td><td>A Handy Extrinsic Calibration Tool for LiDAR-camer</td></tr>
<tr><td><a href='https://github.com/hku-mars/SUPER'>SUPER</a></td><td>1143</td><td>SUPER</td></tr>
<tr><td><a href='https://github.com/hku-mars/BALM'>BALM</a></td><td>965</td><td>An efficient and consistent bundle adjustment for </td></tr>
<tr><td><a href='https://github.com/hku-mars/ikd-Tree'>ikd-Tree</a></td><td>822</td><td>This repository provides implementation of an incr</td></tr>
<tr><td><a href='https://github.com/hku-mars/r2live'>r2live</a></td><td>789</td><td>R2LIVE: A Robust, Real-time, LiDAR-Inertial-Visual</td></tr>
<tr><td><a href='https://github.com/hku-mars/STD'>STD</a></td><td>754</td><td>A 3D point cloud descriptor for place recognition</td></tr>
<tr><td><a href='https://github.com/hku-mars/ImMesh'>ImMesh</a></td><td>752</td><td>ImMesh: An Immediate LiDAR Localization and Meshin</td></tr>
<tr><td><a href='https://github.com/hku-mars/VoxelMap'>VoxelMap</a></td><td>740</td><td>一种高效的概率自适应体素映射方法，用于激光雷达里程计，提升定位精度和效率。</td></tr>
<tr><td><a href='https://github.com/hku-mars/Voxel-SLAM'>Voxel-SLAM</a></td><td>713</td><td>Voxel-SLAM</td></tr>
<tr><td><a href='https://github.com/hku-mars/M-detector'>M-detector</a></td><td>687</td><td>M-detector</td></tr>
<tr><td><a href='https://github.com/hku-mars/mlcc'>mlcc</a></td><td>646</td><td>Fast and Accurate Extrinsic Calibration for Multip</td></tr>
<tr><td><a href='https://github.com/hku-mars/ROG-Map'>ROG-Map</a></td><td>644</td><td>ROG-Map</td></tr>
<tr><td><a href='https://github.com/hku-mars/HBA'>HBA</a></td><td>631</td><td>[RAL 2023] A globally consistent LiDAR map optimiz</td></tr>
<tr><td><a href='https://github.com/hku-mars/MARSIM'>MARSIM</a></td><td>605</td><td>MARSIM是一款轻量级、点云逼真的LiDAR无人机模拟器。</td></tr>
<tr><td><a href='https://github.com/hku-mars/IKFoM'>IKFoM</a></td><td>574</td><td>A computationally efficient and convenient toolkit</td></tr>
<tr><td><a href='https://github.com/hku-mars/GS-SDF'>GS-SDF</a></td><td>555</td><td>[IROS 2025] LiDAR-Augmented Gaussian Splatting and</td></tr>
<tr><td><a href='https://github.com/hku-mars/LTAOM'>LTAOM</a></td><td>519</td><td>LTAOM</td></tr>
<tr><td><a href='https://github.com/hku-mars/LIV_handhold_2'>LIV_handhold_2</a></td><td>497</td><td>LIV-Eye: A Low-Cost LiDAR-Inertial-Visual Fusion 3</td></tr>
<tr><td><a href='https://github.com/hku-mars/Swarm-LIO2'>Swarm-LIO2</a></td><td>476</td><td>[T-RO 24] Swarm-LIO2: Decentralized, Efficient LiD</td></tr>
<tr><td><a href='https://github.com/hku-mars/btc_descriptor'>btc_descriptor</a></td><td>381</td><td>btc_descriptor</td></tr>
<tr><td><a href='https://github.com/hku-mars/D-Map'>D-Map</a></td><td>351</td><td>D-Map provides an efficient occupancy mapping appr</td></tr>
<tr><td><a href='https://github.com/hku-mars/DALIO'>DALIO</a></td><td>283</td><td>Degeneracy-Aware, Efficient LiDAR-Inertial Odometr</td></tr>
<tr><td><a href='https://github.com/hku-mars/UMI-3D'>UMI-3D</a></td><td>279</td><td>UMI-3D SLAM and Data Processing Pipeline: https://</td></tr>
<tr><td><a href='https://github.com/hku-mars/M2Mapping'>M2Mapping</a></td><td>275</td><td>[ICRA 2025] Neural Surface Reconstruction and Rend</td></tr>
<tr><td><a href='https://github.com/hku-mars/IPC'>IPC</a></td><td>259</td><td>Integrated Planning and Control for Quadrotor Navi</td></tr>
<tr><td><a href='https://github.com/hku-mars/SLAM-HKU-MaRS-LAB'>SLAM-HKU-MaRS-LAB</a></td><td>247</td><td>In this repository, we present our research works </td></tr>
<tr><td><a href='https://github.com/hku-mars/SUPER-Hardware'>SUPER-Hardware</a></td><td>236</td><td>SUPER-Hardware</td></tr>
<tr><td><a href='https://github.com/hku-mars/BDM'>BDM</a></td><td>236</td><td>Memory-Efficient Boundary Map for Large-Scale Occu</td></tr>
<tr><td><a href='https://github.com/hku-mars/dyn_small_obs_avoidance'>dyn_small_obs_avoidance</a></td><td>231</td><td>dyn_small_obs_avoidance</td></tr>
<tr><td><a href='https://github.com/hku-mars/decentralized_loam'>decentralized_loam</a></td><td>223</td><td>decentralized_loam</td></tr>
<tr><td><a href='https://github.com/hku-mars/LAMM'>LAMM</a></td><td>219</td><td>LAMM</td></tr>
<tr><td><a href='https://github.com/hku-mars/FAST-LIVO-RS'>FAST-LIVO-RS</a></td><td>163</td><td>FAST-LIVO-RS 是一种考虑卷帘快门效应的激光雷达-惯性-视觉里程计系统。</td></tr>
<tr><td><a href='https://github.com/hku-mars/iBTC'>iBTC</a></td><td>157</td><td>iBTC</td></tr>
<tr><td><a href='https://github.com/hku-mars/PULSAR'>PULSAR</a></td><td>149</td><td>PULSAR</td></tr>
<tr><td><a href='https://github.com/hku-mars/LiDAR-UAV-Autonomy'>LiDAR-UAV-Autonomy</a></td><td>123</td><td>LiDAR-UAV-Autonomy</td></tr>
</tbody>
</table>
</div>

<h3>ETH-ASL (苏黎世自主系统实验室)</h3>

<div class="table-container">
<table>
<thead><tr><th>项目</th><th>Stars</th><th>简介</th></tr></thead>
<tbody>
<tr><td><a href='https://github.com/ethz-asl/maplab'>maplab</a></td><td>2897</td><td>A Modular and Multi-Modal Mapping Framework</td></tr>
<tr><td><a href='https://github.com/ethz-asl/voxblox'>voxblox</a></td><td>1697</td><td>A library for flexible voxel-based mapping, mainly</td></tr>
<tr><td><a href='https://github.com/ethz-asl/okvis'>okvis</a></td><td>1376</td><td>OKVIS: Open Keyframe-based Visual-Inertial SLAM.</td></tr>
<tr><td><a href='https://github.com/ethz-asl/segmap'>segmap</a></td><td>1096</td><td>A map representation based on 3D segments </td></tr>
<tr><td><a href='https://github.com/ethz-asl/lidar_align'>lidar_align</a></td><td>1069</td><td>A simple method for finding the extrinsic calibrat</td></tr>
<tr><td><a href='https://github.com/ethz-asl/hfnet'>hfnet</a></td><td>890</td><td>From Coarse to Fine: Robust Hierarchical Localizat</td></tr>
<tr><td><a href='https://github.com/ethz-asl/mav_active_3d_planning'>mav_active_3d_planning</a></td><td>716</td><td>Modular framework for online informative path plan</td></tr>
<tr><td><a href='https://github.com/ethz-asl/mav_trajectory_generation'>mav_trajectory_generation</a></td><td>676</td><td>Polynomial trajectory generation and optimization,</td></tr>
<tr><td><a href='https://github.com/ethz-asl/polygon_coverage_planning'>polygon_coverage_planning</a></td><td>671</td><td>Coverage planning in general polygons with holes.</td></tr>
<tr><td><a href='https://github.com/ethz-asl/dynablox'>dynablox</a></td><td>628</td><td>Real-time detection of diverse dynamic objects in </td></tr>
<tr><td><a href='https://github.com/ethz-asl/aerial_mapper'>aerial_mapper</a></td><td>622</td><td>Real-time Dense Point Cloud, Digital Surface Map (</td></tr>
<tr><td><a href='https://github.com/ethz-asl/wavemap'>wavemap</a></td><td>586</td><td>Fast, efficient and accurate multi-resolution, mul</td></tr>
<tr><td><a href='https://github.com/ethz-asl/mav_voxblox_planning'>mav_voxblox_planning</a></td><td>579</td><td>MAV planning tools using voxblox as the map repres</td></tr>
<tr><td><a href='https://github.com/ethz-asl/robust_point_cloud_registration'>robust_point_cloud_registration</a></td><td>571</td><td>Robust Point Cloud Registration Using Iterative Pr</td></tr>
<tr><td><a href='https://github.com/ethz-asl/voxgraph'>voxgraph</a></td><td>557</td><td>Voxblox-based Pose graph optimization</td></tr>
<tr><td><a href='https://github.com/ethz-asl/COIN-LIO'>COIN-LIO</a></td><td>529</td><td>🪙 COIN-LIO: Complementary Intensity-Augmented LiDA</td></tr>
<tr><td><a href='https://github.com/ethz-asl/hand_eye_calibration'>hand_eye_calibration</a></td><td>520</td><td>Python tools to perform time-synchronization and h</td></tr>
<tr><td><a href='https://github.com/ethz-asl/voxblox-plusplus'>voxblox-plusplus</a></td><td>466</td><td>A volumetric object-level semantic mapping framewo</td></tr>
<tr><td><a href='https://github.com/ethz-asl/mav_control_rw'>mav_control_rw</a></td><td>460</td><td>Control strategies for rotary wing Micro Aerial Ve</td></tr>
<tr><td><a href='https://github.com/ethz-asl/nbvplanner'>nbvplanner</a></td><td>456</td><td>A real-time capable exploration and inspection pat</td></tr>
<tr><td><a href='https://github.com/ethz-asl/BIEVR-LIO'>BIEVR-LIO</a></td><td>385</td><td>[RSS 2026] 🦫 BIEVR-LIO: Robust LiDAR-Inertial Odom</td></tr>
<tr><td><a href='https://github.com/ethz-asl/panoptic_mapping'>panoptic_mapping</a></td><td>334</td><td>A flexible submap-based framework towards spatio-t</td></tr>
<tr><td><a href='https://github.com/ethz-asl/vgn'>vgn</a></td><td>312</td><td>Real-time 6 DOF grasp detection in clutter.</td></tr>
<tr><td><a href='https://github.com/ethz-asl/okvis_ros'>okvis_ros</a></td><td>305</td><td>OKVIS: Open Keyframe-based Visual-Inertial SLAM (R</td></tr>
<tr><td><a href='https://github.com/ethz-asl/versavis'>versavis</a></td><td>295</td><td>An Open Versatile Multi-Camera Visual-Inertial Sen</td></tr>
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
<tr><td><a href='https://github.com/ethz-asl/rio'>rio</a></td><td>159</td><td>Graph-based, sparse radar-inertial odometry estima</td></tr>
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
> 更新于: 2026.12.16
