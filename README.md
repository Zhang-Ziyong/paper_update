# 计算机视觉领域最新论文 (2026.12.23)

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
<tr><td>2026-12-22</td><td>Navigate on the Fly: Efficient Graph-Based Visual Navigation in Complex Scenes from Monocular Video Without a Map<br><a href='http://arxiv.org/pdf/2612.36778'>论文</a></td><td>本文提出一种低成本、纯视觉、基于图的复杂场景导航方法，无需GPS、地图和3D重建。◆以1–2 fps关键帧为节点、相对3D位姿为边构建导航图，建图时间随节点数线性增长。◆提出结合关键点匹配与单目深度估计的神经解析IBVS方法，快速准确估计边上的平移和旋转。◆导航时先用图像嵌入匹配最近节点并以IBVS估计初始3D运动，再用Dijkstra求最短路并沿预计算边运动至目标可见，偏离可在线调整。◆该流程能生成未见过但更优的3D轨迹，实现飞行中导航。◆在四个复杂迷宫无人机飞行实验中，方法相较外观极线、3D重建和SLAM取得良好路径最优性、显著更低计算与内存成本及更低估计碰撞率。</td></tr>
<tr><td>2026-12-22</td><td>Certified Evidence Reuse for 3D Scene Memory Under SLAM Pose Revisions<br><a href='http://arxiv.org/pdf/2612.36775'>论文</a></td><td>本文针对SLAM位姿修正会改变深度观测对表面存在性的证据、裁剪log-odds累积不可逆而无法简单相减纠正的问题，提出可认证证据复用机制，在保持与全量回放一致的同时减少重复比较。
◆认证区域—关键帧贡献的不变性，仅重算剩余部分再回放裁剪历史，避免全量replay。
◆面向固定表面几何，用八角投影边界和惰性多半径深度摘要检验局部不变性，并以保守数值包络约束认证条件，失败即重算。
◆5万次对抗试验中42,823个跳过贡献与全量回放完全一致，原生RTAB-Map的TUM RGB-D和ETH3D适配评测零差异。
◆十组密集TUM邻居评分下，聚合维护时间较优化全量回放降42.17%、较最快三精确基线降36.22%，并优于四种1 mm运动阈值。
◆ETH3D四套聚合加速1.250x–1.470x、15/16胜；两held-out上开发阈值与认证误删漏删一致但评分与子块分类有分歧。</td></tr>
<tr><td>2026-12-21</td><td>DMap: Efficient Dense Matching and Bundle Adjustment for Accurate 3D Reconstruction<br><a href='http://arxiv.org/pdf/2612.35478'>论文</a> | <a href='https://github.com/cvg/dmap'>代码</a></td><td>DMap是一个桥接冻结基础表示与高效密集优化的三维重建框架，旨在兼顾深度学习全局鲁棒性与经典优化的亚像素精度。◆从冻结多视图骨干的潜在特征中提取密集多视图对应，并摊销每视图表示计算，使每对解码仅需轻量粗特征匹配和局部卷积细化。◆以规则视图图上的规则二维像素网格替代不规则点轨迹，直接利用密集warp进行优化，避免关键点量化与轨迹合并。◆通过将轨迹锚定到源射线，在毫秒级并行边缘化百万级深度变量，缓解密集光束法平差的效率瓶颈。DMap在无序和序列基准上达到先进精度，ETH3D相对位姿AUC@1°提升至88.6%。</td></tr>
<tr><td>2026-12-21</td><td>RewriteSLAM: Rewriting Visual Memory for a Changing World<br><a href='http://arxiv.org/pdf/2612.34614'>论文</a></td><td>针对场景变化时稀疏新观测仅覆盖部分旧地图、现有SLAM易保留过时几何或误删有效结构的问题，RewriteSLAM提出通过原地重写历史视觉记忆来维护紧凑演化地图的视觉SLAM框架。
◆将新观测与相对位姿用于更新已存储视图特征，而非累积冗余关键帧，并保持图像编码器和SLAM骨干冻结。
◆重写后的视觉记忆无需重访历史视角即可持续支持定位与建图。
◆可同时更新稀疏观测中的新前景与暴露背景，提升变化区域重建和重访重定位。
实验表明，该方法以更少视图和更低内存优于完整关键帧累积。</td></tr>
<tr><td>2026-12-21</td><td>Multipath-Based SLAM With Gated Cross-Base-Station Extrinsic Feedback<br><a href='http://arxiv.org/pdf/2612.34506'>论文</a></td><td>本文针对现有多径SLAM中BP仅用预测代理状态进行单基站数据关联与地标更新/出生、代理更新单向且忽略环路外在反馈的问题，提出门控跨基站外在反馈多径SLAM算法。◆在中心代理节点汇聚多基站空间约束，并将外在消息反馈至各基站子图，以联合改善数据关联与地标更新和出生。◆设计跨基站外在反馈机制，利用代理节点与各基站子图形成的环路信息弥补单向调度缺陷。◆引入收敛门控，截断未收敛新地标因初始空间不确定性过大而产生的不稳定反馈。◆面向低成本一维观测场景，缓解密集杂波与代理机动下的数据关联模糊、地标更新/出生精度下降及一维地标收敛慢问题。仿真表明该算法显著降低定位与建图误差。</td></tr>
<tr><td>2026-12-21</td><td>HistGeo-SLAM: Reliable Historical Geometry Fusion for Underwater Gaussian Splatting SLAM<br><a href='http://arxiv.org/pdf/2612.34292'>论文</a></td><td>本文提出HistGeo-SLAM，一种面向水下场景的单目高斯泼溅SLAM系统，核心是解耦位姿更新与历史几何融合，以缓解跨视角深度不可靠导致的空洞和重复表面。
◆将位姿跟踪与历史几何融合分离，避免不一致深度直接污染高斯地图。
◆设计水下适配MASt3R前端，并利用协视记忆检索早期关键帧，以适配OmegaModel进行多视图深度推断。
◆在映射端将多视图深度对齐到跟踪尺度，仅当置信度、跨模型深度一致性和历史重投影检查均通过时接纳，否则保留前端有效深度。
◆用验证后的非水深度初始化高斯，并以校准冻结深度先验正则化渲染深度和相对表面顺序。
实验在四个SeaThru-NeRF场景和常见有效MIMIR-UW目标上取得优于基线的性能。</td></tr>
<tr><td>2026-12-21</td><td>Toward Autonomous Navigation for Agriculture Robots in Orchard Farming<br><a href='http://arxiv.org/pdf/2612.33983'>论文</a></td><td>本文设计并开发了面向果园自主导航与喷药辅助的农业机器人，并给出软硬件模块细节。◆提出基于双立体相机视觉信息的作物识别导航框架，用于果园行间自主导航。◆提出融合RTK-GNSS、视觉里程计和IMU的定位系统，以提升树冠遮挡和信号不稳定场景下的定位精度。◆提出基于动态窗口法DWA的新型混合控制器，可在定位信号中断或树木不可检测区域沿果树行高效跟随，无需切换行跟随与参考轨迹跟踪模式。系统在ROS2上实现，并通过复杂环境仿真和真实果园实验验证了有效性。整体贡献在于提升果园机器人导航对不均匀作物分布、环境障碍和信号不稳定等条件的适应能力。</td></tr>
<tr><td>2026-12-20</td><td>MPGS-SLAM: Robust Metric Gaussian Splatting SLAM from a Single Plenoptic Camera<br><a href='http://arxiv.org/pdf/2612.33696'>论文</a></td><td>本文提出MPGS-SLAM，首个面向单个聚焦光场相机的在线度量高斯泼溅SLAM，使位姿与可渲染稠密地图在各阶段均具度量尺度。
◆将光场深度作为度量锚引入度量束调整与学习式稠密束调整，并以每关键帧单尺度抑制深度误差弯曲轨迹。
◆对深度误差按结构分层建模：相机系统偏差一次标定、逐帧尺度误差在线对齐且保留先验绝对尺度、逐像素噪声作为权重。
◆采用带保护的束调整步骤，提升快速运动和低纹理场景下的跟踪稳定性。
◆在LiFMCR与SSPVO上显著降低度量轨迹误差，并提出LiFLab数据集，首次支持用参考深度传感器评估光场SLAM地图深度；其轨迹误差与未缩放深度误差均最低。</td></tr>
<tr><td>2026-12-19</td><td>Enhancing 3D Visual SLAM via Roadside Infrastructure and Cloud-aggregated References<br><a href='http://arxiv.org/pdf/2612.32457'>论文</a></td><td>本文提出VI-SLAM，利用分布式智能路侧基础设施为自动驾驶车辆提供全局参考，以纠正车端视觉SLAM的累积漂移，实现高精度定位与全局一致建图。
◆ 将路侧基础设施节点的场景测量作为全局参考，直接校正车辆局部地图误差。
◆ 提出弹性点云配准方法，针对累积漂移导致的非均匀变形，独立优化局部地图不同部分以精确对齐基础设施测量。
◆ 采用轻量因子图优化联合校正车辆轨迹并重建全局一致地图。
◆ 引入云层聚合历史车辆校正地图，在基础设施覆盖缺失或配准低置信时提供紧凑备份参考。
在真实路侧测试床和三辆车上采集17.6公里、44个节点、五类道路场景数据，验证消费级相机可达分米级定位建图精度，且云层在无基础设施区域保持可比精度。</td></tr>
<tr><td>2026-12-19</td><td>Inspect-IL: Memory-Augmented Imitation Learning for Autonomous Infrastructure Inspection<br><a href='http://arxiv.org/pdf/2612.32036'>论文</a></td><td>本文提出Inspect-IL，一种面向自主基础设施巡检的多模态模仿学习策略，可从专家遥操作演示中学习优先检查承重构件等关键区域的目标选择行为。
◆将当前观测与两类持久巡检状态结合，构建基于SLAM点云的空间记忆以保留场景几何信息。
◆维护进度记忆，记录已扫描表面与未探索空间，使策略具备巡检覆盖进度感知。
◆在预测动作块的同时预测应检查的缺陷，将目标选择与动作生成联合建模。
在两种仿真布局中，其缺陷召回率分别较最强基线提升25%和12%，并能复现专家的巡检时间分配，但记录的缺陷数量较少。
整体上，该方法把记忆增强模仿学习用于基础设施巡检，使自主平台从几何覆盖转向优先检查有后果损伤的关键构件。</td></tr>
<tr><td>2026-12-18</td><td>MiND-SLAM: A Microcontroller-deployable Neural Dense SLAM<br><a href='http://arxiv.org/pdf/2612.30703'>论文</a></td><td>MiND-SLAM提出首个可完全部署在超低功耗微控制器上的神经稠密SLAM系统，突破现有方法依赖GPU和数GB内存的限制。
◆ 基于Co-SLAM重构，引入高效关键帧选择与像素采样，显著压缩计算与存储开销。
◆ 采用无反向传播的位姿细化，降低训练与推理对算力和内存的需求。
◆ 引入量化感知学习，使神经地图表示适配MCU资源约束。
在TUM RGB-D、Replica和Synthetic上，内存最高降低437倍、每帧Ops最高减少417倍，轨迹与地图误差仅小幅增加。
部署于GWT GAP9 MCU后以1.9帧/秒运行、功耗仅56 mW，功耗包络比RTX4080 GPU峰值小约5700倍。</td></tr>
<tr><td>2026-12-17</td><td>Conscious Frontier Analysis Model: Learning-Based Path Planning for PointGoal Navigation<br><a href='http://arxiv.org/pdf/2612.29779'>论文</a></td><td>本文针对无先验地图下PointGoal导航的环境不确定性问题，提出基于部分可观测马尔可夫决策过程的conscious frontier analysis模型，以合成地图训练并选择已知与未知区域之间的前沿点进行路径规划。
◆ 将强化学习路径规划与基于信念的改进Bellman方程结合，评估到达目标失败成本并优先选择成本最低的前沿。
◆ 训练改进ResNet18识别各前沿的成本与价值属性，实现更高效的前沿筛选与探索。
◆ 模型支持3D Lidar、2D Lidar和RGB-D感知，并利用合成地图降低新环境采样偏差。
在Matterport3D/Habitat上达到90.7%成功率，较传统前沿方法、Active Neural SLAM和learning augmented模型分别提升27.9%、14.3%和2.8%。
部分路径归一化路径长度优于Habitat SOTA 3.6%，并在真实机器人上验证有效。</td></tr>
<tr><td>2026-12-17</td><td>MoM: Metric World Mapping on Maps<br><a href='http://arxiv.org/pdf/2612.28885'>论文</a></td><td>MoM提出利用标准清晰度2D街道地图作为通用几何与度量先验来支撑3D重建的框架。
◆采用多视图Transformer从图像与2D地图瓦片联合预测重力对齐的度量3D几何和3-DoF地图定位体积。
◆构建伪真值训练管线，融合神经地图匹配与SfM位姿校正GPS噪声，以支持大规模训练。
◆面向大规模在线建图，提出基于子图的位姿图优化与max-mixture模型，动态消解地图定位中的感知歧义。
实验表明MoM在大规模度量跟踪与重建上达到最先进水平，无需回环即可消除水平漂移。</td></tr>
<tr><td>2026-12-17</td><td>TokCap: All-in-Tokens Real-Time World-Grounded Video Motion Capture<br><a href='http://arxiv.org/pdf/2612.19271'>论文</a></td><td>TokCap提出一种面向流式单目视频动作捕捉的统一离散Token框架，可同时预测关节运动、根运动与体型。◆通过统一分类接口和硬Token索引跨窗口传递人体运动状态，并用分布解码重建连续动作。◆设计帧对齐掩码预测器，利用视频与Token历史在有限窗口内并行恢复目标帧。◆结合因果度量视觉里程计与基于图像对齐、脚接触的几何更新，将解码人体置于世界坐标。◆在3DPW和EMDB上实现领先的局部姿态精度、时间平滑性和世界轨迹保真度，端到端约52.11 FPS。◆核心两阶段离散Token生成器达1350 FPS，并建立同质离散监督范式，为下游强化学习提供Token策略空间基础。</td></tr>
<tr><td>2026-12-16</td><td>SpokeSLAM: GNSS-Denied SLAM using the Raw Polar Spokes of a Marine X-Band Radar<br><a href='http://arxiv.org/pdf/2612.26667'>论文</a></td><td>本文提出SpokeSLAM，一种面向GNSS拒止环境的船用X波段雷达SLAM系统，直接处理原始极坐标辐条而非固定距离设置的笛卡尔图像。
◆直接基于原始极坐标辐条构建SLAM，并结合固定滞后因子图平滑与逐辐条运动补偿。
◆采用原始极坐标图像密集扭曲、方位剖面包络互相关航向估计，以及在线估计船舶罗盘偏差。
◆引入圆形位置识别与可撤销分组闭环管理，以应对海上重复结构和错误闭环。
在REFRACT九次共241 km、17.6小时、400 m至27.5 km量程的航行中，雷达单独里程计在七次运行上漂移低于现有方法，加罗盘后九次均优于所有基线且唯一全程跟踪。
系统还可在无先验位置下跨运行重定位，半数起点在6.6 km内完成首次重定位，且未出现错误位置的首次重定位。</td></tr>
</tbody>
</table>
</div>

<div align='right'><a href='#top'>↑ 返回顶部</a></div>

<h2 id='sfm'>SFM</h2>

<div class="table-container">
<table>
<thead><tr><th>日期</th><th>标题</th><th>摘要</th></tr></thead>
<tbody>
<tr><td>2026-12-22</td><td>Identifying Semantic Changes Across Arbitrary Resolutions<br><a href='http://arxiv.org/pdf/2612.36230'>论文</a></td><td>本文首次提出任意分辨率下的双时相遥感语义变化检测任务，并构建统一框架以应对分辨率差异导致的语义不一致与变化失真。
◆提出语义融合模块SFM，将任务特定表征与分辨率一致的语义先验融合，缓解跨分辨率语义表征差异。
◆提出变化增强模块CEM，引入互补变化信息抑制分辨率诱导畸变并保留真实时序变化。
◆提出语义-变化校准模块SCCM，建立语义与变化表征双向交互，提升二者一致性以可靠识别语义变化。
三个语义变化检测基准在已知与未知分辨率变化下的实验表明该框架持续优于现有方法。</td></tr>
<tr><td>2026-12-20</td><td>Joint Global Camera Calibration and Gravity Refinement from Learned Priors<br><a href='http://arxiv.org/pdf/2612.33626'>论文</a></td><td>本文提出一个无需先构建结构的SfM前端，在跟踪与三角化前联合约束相机标定、重力与相对位姿的一致性，防止共享标定偏差在全局管线中传播。
◆将焦距与径向畸变的歧义解耦，以投影径向形状与欧氏焦距尺度分离建模来改善条件数。
◆把重力作为不确定性加权先验而非硬约束，并将度量相对旋转约化为偏航。
◆在多视图间强制标定、重力与相对位姿一致，同时将场景尺度、多相机外参和绝对位置留给下游重建。
在六个透视、鱼眼和多相机数据集上，该方法将GeoCalib重力不一致降低46-77%，在五个数据集取得最低全模型标定误差，并提升增量、全局和重力对齐SfM。</td></tr>
<tr><td>2026-12-20</td><td>ZIPP: Fast and Pixel-Precise Refinement of 3D Reconstructions<br><a href='http://arxiv.org/pdf/2612.33552'>论文</a></td><td>ZIPP提出一种快速、像素级精确的3D重建细化方法，将对应估计转化为局部对齐以服务自标定光束法平差。
◆利用初始重建预测的3D点投影已接近真实对应这一观察，把大范围搜索或多视图推理简化为几像素内的局部对齐。
◆设计小型CNN独立处理每张图像，并复用每张图像的特征金字塔，在所有重叠图像对上由粗到细细化采样点投影位置，获得精确对应。
◆对应估计避免昂贵多视图匹配，在ETH3D上将1°位姿AUC从23.3提升到87.1，精度接近密集双视图匹配而速度快300倍以上。
◆同一网络单GPU训练74分钟即可泛化到八种前馈模型，无需重训还能改进COLMAP及195°鱼眼相机。
整体细化耗时低于初始重建，并覆盖从物体到大型室内外、从少量到数千视图的广泛场景尺度。</td></tr>
<tr><td>2026-12-18</td><td>WebSfM: photogrammetry in a browser tab<br><a href='http://arxiv.org/pdf/2612.31255'>论文</a></td><td>WebSfM提出一套完全在浏览器标签页内运行的开源摄影测量流水线，无需安装软件或上传图像，即可从照片生成地理配准密集点云、DEM、正射影像和纹理网格。
◆以Rust编写核心内核并编译为WebAssembly，结合并行Web Worker和WebGPU实现浏览器内高性能计算。
◆在ETH3D等基准上与COLMAP、Metashape、OpenDroneMap及激光雷达、RTK、检查点等真值对比，验证相机精度、重复性和密集点云质量。
◆在低纹理室内场景密集点云领先Metashape，在多数开放室外场景略逊，但整体精度与稳定性具竞争力。
◆开箱即用整条无人机流程快于Metashape和OpenDroneMap，虽网格更小、正射影像更粗，却能在单一浏览器标签中处理1940张照片。
◆系统阐述浏览器资源限制下的流水线实现，并以WebSfM 1.0.0开源发布。</td></tr>
<tr><td>2026-12-17</td><td>Training Thermodynamic Language Models for Code by Semantic Mutational Learning<br><a href='http://arxiv.org/pdf/2612.29391'>论文</a></td><td>论文提出codeTLM，以冻结Qwen2.5-Coder-7B耦合40.2M可训练参数，用语义突变学习建模程序两体语义特异性，弥补单序列似然难辨规范满足与流畅幻觉。
◆ 提出热力学语言模型视角：softmax注意力对应Boltzmann分布、负对数概率对应自由能，从一体语法合理性转向两体语义特异性。
◆ 构建语义突变学习范式，用11,065个Python问题、1.24M候选程序、78.2M单token突变和12.9M组合变体在簇不交划分下训练，验证器误判率&lt;1%。
◆ 设计轻量模块化结构（Global Pair Head、Per-Test Head、Cross-Attention Decoder），仅训练40.2M参数，99.8 GPU小时完成，无需执行即可评分。
◆ 显著提升多任务指标：同生成器通过/失败准确率65.2%，首调用求解20.0%→56.2%，top-5%富集24倍，剪枝43%的LLM裁判调用且不损准确率，并预测编辑存活与破坏测试。
训练于6,222题时解码器生成95.1%非复制解，验证命中率较Qwen-7B高8.9倍且不饱和，给出约5×10^4 GPU小时的前沿路径。</td></tr>
<tr><td>2026-12-17</td><td>MoM: Metric World Mapping on Maps<br><a href='http://arxiv.org/pdf/2612.28885'>论文</a></td><td>MoM提出利用标清2D街道地图作为通用几何与度量先验，支撑大规模单目SLAM的3D重建与定位。
◆核心是多视角Transformer，联合从图像和2D地图瓦片预测重力对齐的度量3D几何与3自由度地图定位体。
◆提出伪真值流水线，融合神经地图匹配与SfM位姿以校正GPS噪声，实现大规模训练。
◆面向在线大尺度建图，设计基于子图的位姿图优化与max-mixture模型，动态消解地图定位的感知歧义。
◆实验表明其实现最先进的大规模度量跟踪与重建，无需回环即可消除水平漂移。</td></tr>
<tr><td>2026-12-17</td><td>IMA-XR: A Modular Architecture for Lifelong-Learning Motion Agents in XR<br><a href='http://arxiv.org/pdf/2612.28180'>论文</a></td><td>本文提出IMA-XR，一个面向XR终身学习运动智能体的模块化概念架构与研究议程，核心贡献在系统级架构整合而非完整实现验证。
◆ 以小型基础模型与持续个性化为核心，将多模态捕捉、场景感知推理、运动—语言处理、混合模块记忆和具身执行整合为闭环交互。
◆ 设计检索式上下文适应与参数高效权重学习相结合的持续学习机制，支持长期个性化更新。
◆ 将主动澄清和接触感知物理交互纳入架构能力，提升模糊指令处理与物理交互一致性。
◆ 覆盖手语辅助、人形机器人与装配、工业人因和医疗四类场景，并提出运动—语言质量、场景与接触一致性、实时性、持续适应和用户有效性评估维度。
论文明确其贡献为架构与概念层面，完整实现和实证验证仍属未来工作。</td></tr>
<tr><td>2026-12-17</td><td>RigiTree: Pose-Free 4D Reconstruction of Dynamic Urban Scenes from a Moving Camera Rig<br><a href='http://arxiv.org/pdf/2612.27727'>论文</a> | <a href='https://github.com/Irautak/Panoramic_rec4D'>代码</a></td><td>RigiTree仅利用标定移动相机rig的RGB图像，将动态城市场景重建为显式4D高斯，且不依赖外部相机位姿、LiDAR或目标标注。
◆提出rig-aware structure-from-motion，利用同一rig内相机共享体轨迹的约束进行位姿估计，显著降低位姿误差。
◆设计跨相机关联机制，使运动目标在不同相机视图间保持为同一轨迹。
◆引入自运动补偿的场景流测试，可检测沿行驶方向运动的车辆，缓解同向运动难区分问题。
◆构建ReplayDrive CARLA基准，用于评估远离训练路径的新视角合成。
实验在ReplayDrive单360相机和Argoverse2环绕rig上显示，位姿误差较单相机降低一个数量级；同深度输入下优于使用真值位姿与3D框的方法，真实数据held-out PSNR更高，证明rig几何是图像级4D重建的有力约束。</td></tr>
<tr><td>2026-12-15</td><td>AutoCOLMAP: An Agentic Harness for Tuning SfM in 3D Gaussian Splatting<br><a href='http://arxiv.org/pdf/2612.25372'>论文</a></td><td>本文提出AutoCOLMAP，一个面向3DGS中SfM调参的智能体式自动调参框架，可为每次采集自动优化COLMAP参数而非依赖默认配置或已有位姿。该方法先通过图像统计与采集元数据诊断场景，再设定初始配置和搜索空间，并由LLM智能体以短3DGS训练和留出视图评估闭环搜索候选配置。
◆ 提出按每次采集自动调优COLMAP的agentic harness，减少对默认参数或数据集/设备位姿的依赖。
◆ 引入基于图像统计和元数据的采集诊断机制，用于初始化配置并约束搜索空间。
◆ 设计LLM智能体驱动的配置搜索流程，以短3DGS训练和留出视图评分选择候选参数。
◆ 在ARKitScenes、ScanNet++、MuSHRoom等移动采集及五种3DGS骨干上验证，注册超过91%帧并取得最佳渲染质量。</td></tr>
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
</tbody>
</table>
</div>

<div align='right'><a href='#top'>↑ 返回顶部</a></div>

<h2 id='image-matching'>Image Matching</h2>

<div class="table-container">
<table>
<thead><tr><th>日期</th><th>标题</th><th>摘要</th></tr></thead>
<tbody>
<tr><td>2026-12-22</td><td>Navigate on the Fly: Efficient Graph-Based Visual Navigation in Complex Scenes from Monocular Video Without a Map<br><a href='http://arxiv.org/pdf/2612.36778'>论文</a></td><td>本文提出一种低成本、纯视觉、基于图的复杂场景导航方法，无需GPS、地图或三维重建即可从单目视频构建可导航图。◆以关键帧为节点、以相对三维位姿变化为边，图构建时间随节点数近似线性增长。◆提出结合关键点匹配与单目深度估计的神经解析IBVS方法，快速准确估计边上的相对三维运动。◆导航时先用图像嵌入匹配最近节点并用IBVS估计初始三维运动，再用Dijkstra求最短图路径并跟随预计算边运动，偏差可在线调整。◆无需全局地图和显式三维重建，并能生成连接已有节点但此前未见的最优三维轨迹。在四个复杂迷宫式无人机飞行场景中，该方法相比外观极线方法、三维重建和SLAM方法具有更好的路径最优性、更低计算与内存成本及更低估计碰撞率。</td></tr>
<tr><td>2026-12-21</td><td>One Object, Many Forms: Equivariant Object Representations in Vision Foundation Models via Post-Training<br><a href='http://arxiv.org/pdf/2612.35491'>论文</a></td><td>论文针对视觉基础模型在保持物体身份变换下等变性不足的问题，提出系统评估与后训练方法。  
◆构建ObjectIP-Bench基准，用成对图像系统评测位置、姿态、背景和场景组成等身份保持变换。  
◆发现DINO和V-JEPA等先进模型在中大变换下特征显著漂移，尤其姿态变化和场景杂乱。  
◆提出双目标后训练微调中的局部特征匹配损失，以约束稠密对应一致性。  
◆引入全局一致性损失，使池化物体表示在变换下保持稳定。  
虽仅用合成数据训练，微调模型在真实数据上的视频目标跟踪、对应估计和个性化表示学习等下游任务中均显著提升。</td></tr>
<tr><td>2026-12-21</td><td>Classifying Dark Ships in Sentinel-1 Imagery: How Much Does the Image Add Beyond Length, and Does It Hold in New Waters?<br><a href='http://arxiv.org/pdf/2612.35309'>论文</a></td><td>论文基于197,701个AIS匹配切片（16,098艘船、美国十区域）及丹麦2,995艘船，研究Sentinel-1影像对暗船货船/油船判别的增量价值，并按船舶划分、留出整区域测试。结果发现10米像素下多数靠泊船不可见（50米内仅22%，300米外86%），故仅评估开阔水域。
◆创新点一：以AIS船长作强基线，揭示98.8%船舶共享精确船长，使长度模型部分等价于设计查表。
◆创新点二：在暗船约10米长度误差下，量化CNN将AUC从81.3升至92.4（训练区）、76.5升至85.0（纽约）。
◆创新点三：发现增益脆弱，切萨皮克区影像模型降至65.8 AUC且加入后长度模型反降6.3，因学到停航船多为油船的伪相关。
◆创新点四：比较高分辨率Umbra/Capella跨传感器表现，并建议船型判别采用留出区域、分区报告和长度基线。</td></tr>
<tr><td>2026-12-21</td><td>Conformal Prediction Sets for Permutations as Bipartite Matching Graphs<br><a href='http://arxiv.org/pdf/2612.34712'>论文</a></td><td>本文提出用二分图完美匹配精确表示排列预测集，在保持一对一约束的同时避免阶乘级枚举。  
◆以最差选中边的瓶颈分数定义非一致性，使每个阈值下被接受的排列恰好对应可接受边二分图的完美匹配，图至多含n²条边。  
◆支持成员判定、可行性、代表分配、可行伙伴和定位查询，且无需枚举完美匹配。  
◆证明排列分数的所有阈值集可被该图精确表示当且仅当分数具有瓶颈形式，并用分裂共形校准保证交换性下完整分配的有限样本边际覆盖。  
合成、排序和冻结预训练关键点匹配实验显示近名义覆盖并揭示局部与全局歧义，排序中约149条边即可表示中位2.99×10¹²个接受排列。</td></tr>
<tr><td>2026-12-21</td><td>A foundation model for label-efficient analysis of ocular surface images<br><a href='http://arxiv.org/pdf/2612.33899'>论文</a></td><td>论文提出眼表基础模型OSDFM，在DINOv3基础上用7个成像域、123703张眼表图像继续自监督预训练，并在23项任务中与11个基础模型比较。
◆构建面向眼表多成像域的大规模自监督基础模型，弥补现有眼科基础模型偏重视网膜的不足。
◆冻结特征在线性探测和冻结分割中于12个模型中排名第一，显示表征质量领先。
◆仅用10%训练标签微调即达平均AUROC 0.805，高于DINOv3的0.726，体现标签高效性。
◆严重图像退化下冻结特征仍保留91%判别性能，高于DINOv3的79%，体现鲁棒性。
◆六名眼科医生阅读者研究中，模型辅助使角膜炎诊断准确率由46%提升至57%。
总体上，OSDFM实现了标签高效、鲁棒的眼表图像分析，全量微调后可匹配最强模型并辅助眼科医生诊断。</td></tr>
<tr><td>2026-12-18</td><td>SAGE: A Few-Shot Adaptive Model for Semantic-Geometric Scene Understanding<br><a href='http://arxiv.org/pdf/2612.30745'>论文</a></td><td>论文提出少样本多任务场景理解新设定，并推出SAGE模型，仅需少量标注图像即可适配新部署环境。  
◆ 首创该少样本多任务设定，单模型可从少量图像联合适配语义分割、深度与表面法线预测。  
◆ 采用共享查询架构与任务专用解码头，分割头基于CLIP目标类文本嵌入进行分类。  
◆ 先在Hypersim大规模合成数据上预训练以获取通用语义几何表示，再用LoRA高效适配且仅更新少量权重。  
◆ 在NYU Depth v2、Cityscapes、DIODE、KITTI和VKITTI2上，仅用24张标注图像即匹配或超越使用更多数据的现有最优方法。</td></tr>
<tr><td>2026-12-16</td><td>Cross-Modal Prior-Guided Training with Visual Foundation Models for Unsupervised LiDAR Point Cloud Registration<br><a href='http://arxiv.org/pdf/2612.26093'>论文</a></td><td>本文提出PROMOTER，一个面向户外稀疏不规则LiDAR且视觉仅部分覆盖场景的无监督点云配准教师-学生框架，旨在将视觉基础模型的几何先验迁移到LiDAR配准。
◆ 设计轻量自适应先验整合器，从模态与任务差距造成的混淆信号中解耦并整合VFM几何先验，构建增强教师模型。
◆ 提出感知-几何标注器，生成高质量伪标签以支撑无监督学生训练。
◆ 提出匹配性锚定训练策略，提升学生在噪声伪标签监督下的鲁棒性。
在KITTI和nuScenes上取得SOTA，并展现跨配准模型与VFM的可扩展性，且推理阶段不增加额外参数。</td></tr>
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
</tbody>
</table>
</div>

<div align='right'><a href='#top'>↑ 返回顶部</a></div>

<h2 id='sensor-calibration'>Sensor Calibration</h2>

<div class="table-container">
<table>
<thead><tr><th>日期</th><th>标题</th><th>摘要</th></tr></thead>
<tbody>
<tr><td>2026-12-22</td><td>FoVDet3D: Multi-Camera 3D Object Detection from UAVs without a Fixed 3D Output Region<br><a href='http://arxiv.org/pdf/2612.36624'>论文</a></td><td>FoVDet3D提出一种面向无人机多相机3D检测且不预先固定3D输出区域的方法，直接预测车辆3D框中心。
◆以每个查询预测中心在某相机中的图像投影及其相对参考平面的高度，并利用相机标定、姿态和高度沿视线确定3D中心，匹配与回归采用图像坐标和相对高度。
◆引入最终高分辨率特征细化阶段，调整预测图像点并按预测高度重新计算深度，显著改善远距离定位。
◆发现官方标签边界外仍有大量可见车辆，提出使用可见车标签并在全部可见车上评估，边界外mAP由0提升至0.607。
在UAV3D上单帧模型达到0.684验证mAP和0.678测试mAP，可见车测试集达0.733 mAP，优于官方DETR3D在双倍水平范围的最佳0.409。</td></tr>
<tr><td>2026-12-22</td><td>Raiden: Multi-Modal Data Collection and Digital-Twin Policy Evaluation for Bimanual YAMs<br><a href='http://arxiv.org/pdf/2612.36361'>论文</a></td><td>Raiden是面向双臂YAM的开源工具包，同时降低机器人学习的数据采集与策略评估成本。
◆数据采集端集成相机标定、多模态感知和遥操作。
◆评估端提供策略服务、受控初始条件、自动评分与统计严谨比较。
◆Raiden-Sim通过数字孪生复用同一流程，支持无硬件采集演示和自动策略评估。
◆发布已按真实站调校的孪生及九个双臂任务基准，每任务含200条遥操作演示。
◆在3150次真实rollout上验证两类VLA、两类WAM和一种agentic VLM，无仿真微调/协同训练时孪生与真实评估平均Pearson r达0.82（分布内）/0.86（分布外）且策略排序一致；孪生还能让慢速agent生成数据，微调VLA后真实成功率从13%升至30%、快9倍。</td></tr>
<tr><td>2026-12-21</td><td>Vision-Aided IMU Calibrator: Robust On-body IMU Calibration from a Single Video<br><a href='http://arxiv.org/pdf/2612.35134'>论文</a></td><td>VAIC提出一种视觉惯性校准方法，仅用几秒单目视频和未校准IMU流即可在任意用户动作下联合恢复传感器身体位置（SMPL顶点）、传感器到身体安装旋转及世界坐标系对齐，无需预定义姿势、固定传感器配置或预校准硬件。
◆将校准建模为优化问题，利用视频恢复的SMPL顶点运动学搜索最能解释实测IMU信号的传感器到顶点对齐。
◆支持任意传感器集合和自然动作，实现无需T-Pose或行走等人工流程的即插即用冷启动校准。
◆在TotalCapture的13个IMU上取得95.9%正确骨骼分配和5.8 cm位置RMSE，排除低激励运动后达97.9%和5.1 cm。
◆端到端朝向误差最高15.5°，优于T-Pose和行走等经典方法；已知位置时较T-Pose降低安装误差5.3°并改善整体身体朝向误差。
结果表明VAIC可为下游连续跟踪提供可靠初始化或补充，推动实用化即插即用惯性动捕。</td></tr>
<tr><td>2026-12-21</td><td>LEVEL: Calibrating the LiDAR Elevation Offset to Suppress Vertical Drift in LiDAR Odometry<br><a href='http://arxiv.org/pdf/2612.34621'>论文</a></td><td>本文针对旋转多光束LiDAR的垂直漂移，证明KITTI硬编码的0.205度本质上补偿所有光束共有的有效高程偏移，并量化其使平地成浅锥及每度偏移引起17至35 deg/km俯仰漂移的机制。
◆ 提出LEVEL插件，在不修改现有LiDAR odometry的前提下从输入中移除高程偏移，实现即插即用校正。
◆ 设计两级标定：传感器级无需位姿、惯性或真值，从地面锥估计偏移并检测不可估计或不可靠情形；宿主级用一条参考序列的两次运行针对特定odometry精化。
◆ 在KITTI上将常数恢复至0.006度内，把KISS-ICP和GenZ-ICP平均俯仰漂移从5.31/5.39降至0.21/0.27 deg/km，并验证26条Odyssey和Boreas-RT测试中高度误差显著下降。
◆ 揭示四种额外scan-to-map管线遵循同一漂移律，且无漂移值随路线变化约0.01度，给出常数校正精度的上界。</td></tr>
<tr><td>2026-12-21</td><td>The Bend Is in the Data: Apparent Beam Elevation Offsets in Six Public LiDAR Datasets, Estimated from Gravity<br><a href='http://arxiv.org/pdf/2612.28101'>论文</a></td><td>本文在统一协议下运行五种开源方法，发现多数公开LiDAR数据集的轨迹均逆重力弯曲，倾角随距离线性增长，且符号随LiDAR单元而非方法变化。
◆揭示公开点云等效于每束仰角存在0.075至0.24度的单元级常值偏移，使平地呈浅锥形。
◆提出无需真值轨迹、利用数据集自身加速度计测量轨迹弯曲并估计各LiDAR单元仰角校正的方法。
◆五种方法校正后弯曲收敛至中位数0.02度内（除一方法两单元），七个单元中六个在留出序列验证达0.02度；KITTI原始记录五方法零点为0.185至0.203度，留出为0.200度。
◆在有水平参考的留出序列上，校正使116/118个方法-序列对弯曲减小、90/119个绝对位置误差降低超3%（9个升高），垂直误差减半。
◆发布校正参数及可写回校正记录的开源工具。</td></tr>
<tr><td>2026-12-20</td><td>Joint Global Camera Calibration and Gravity Refinement from Learned Priors<br><a href='http://arxiv.org/pdf/2612.33626'>论文</a></td><td>本文提出一种结构无关的前端，在SfM建轨与三角化前联合约束标定、重力和相对位姿的一致性，以缓解全局流程中共享标定偏差的放大问题。
◆将投影径向形状与欧氏焦距尺度分离，改善焦距与径向畸变耦合下的条件性。
◆利用重力将度量相对旋转降为偏航，并以不确定性加权先验替代硬约束。
◆明确场景尺度、多相机外参和绝对相机位置仍留给下游重建处理。
在六个覆盖透视、鱼眼和多相机影像的数据集上，该方法将GeoCalib重力不一致降低46-77%，在五个数据集取得最低全模型标定误差，并改善增量、全局和重力对齐SfM。</td></tr>
<tr><td>2026-12-17</td><td>SAM-FoundationX: An Open-Source, End-to-End Perception Pipeline for Millimetre-Accurate Zero-Shot 6-DoF Pose Estimation<br><a href='http://arxiv.org/pdf/2612.29622'>论文</a></td><td>SAM-FoundationX提出一套开源、端到端的CAD-based 6-DoF物体姿态估计感知流水线，面向零件目录、相机配置和视觉条件可变的机器人工作单元，无需对目标物体进行神经网络微调。
◆ 将文本提示分割、立体深度与姿态配准等预训练模型系统集成，在固定预训练网络的前提下实现零样本6-DoF位姿估计。
◆ 采用SAM 3生成文本提示实例候选，并由FoundationPose将每个候选与CAD模型配准，形成可扩展的候选生成—配准流程。
◆ 通过FoundationStereo的可行性感知立体对选择提供度量深度，同时兼容已有实测深度输入，增强不同传感配置下的部署适应性。
◆ 引入几何反馈机制连接各阶段，包括可选CAD引导重分割、基于渲染的候选排序和跨视图姿态融合，以提升候选选择与位姿一致性。
在BOP数据集和真实AgileX Piper机械臂的相机标定与抓取放置流程中验证了流水线，并讨论了组件集成、标定、候选选择及位姿接入机器人系统的影响与要求。</td></tr>
<tr><td>2026-12-16</td><td>Learn Your Geometry: Camera Geometry-Aware Multi-View Transformers for View-Robust Robot Imitation Policies<br><a href='http://arxiv.org/pdf/2612.26913'>论文</a></td><td>本文提出Cam-GRIP，一种相机几何感知的多视图机器人模仿策略，用于提升相机配置变化下的视角泛化能力。
◆提出相对投影相机编码机制，利用标定内参和外参编码相机视锥间的投影关系。
◆将该编码融入多视图Transformer编码器，通过调制自注意力促进几何一致的跨视角特征聚合。
◆设计受控评估协议，系统评估策略对相机内参与外参分布外偏移的鲁棒性。
实验表明Cam-GRIP在标称和偏移相机配置下均持续优于现有基线。
核心贡献在于验证相对投影相机条件化对视角可泛化机器人模仿策略的有效性。</td></tr>
<tr><td>2026-12-16</td><td>Correlation Is Not Agreement: Rethinking World Models as Robot Policy Evaluators<br><a href='http://arxiv.org/pdf/2612.26425'>论文</a></td><td>本文指出动作条件世界模型的策略评估中“相关性不等于一致性”，仅凭排序或总体相关会掩盖个体判决错误。◆提出TwinTrial配对协议，在同一Franka DROID平台的419次真实试验初始帧上并行进行开环回放与闭环 rollout，并用与人工标签一致率达97.1%的判官评分。◆设计无需相机标定的Ego-100k，以自我中心人类视频预训练，并结合受控变体与Ctrl-World分离预训练、后训练长度和真实策略rollout的影响。研究发现世界模型可在策略排序上达到τ=1，却有46%判决错误并低估成功率43个百分点；闭环一致率仅48-52%，低于真实重复试验的71%，且错误多是真实成功被渲染为干净失败。人类视频预训练和更长后训练可减少假失败，真实策略rollout也能改善其来源场景的一致性。◆最后揭示单次rollout信任信号能识别退化视频和犹豫判决，却漏掉判官最自信的干净假失败，因此须按每个世界模型用真实结果验证。</td></tr>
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
</tbody>
</table>
</div>

<div align='right'><a href='#top'>↑ 返回顶部</a></div>

<h2 id='robot-vlm'>Robot VLM</h2>

<div class="table-container">
<table>
<thead><tr><th>日期</th><th>标题</th><th>摘要</th></tr></thead>
<tbody>
<tr><td>2026-12-22</td><td>Frontier Models are Strong Closed-Loop Drivers<br><a href='http://arxiv.org/pdf/2612.37685'>论文</a></td><td>论文系统评估了GPT-6.2-Astra、Claude Fable 5.2等前沿通用VLM作为独立闭环驾驶智能体的能力，无需驾驶微调或架构修改。其通过自然语言接口将视觉观测与导航指令转化为目标速度和几何路径，并在CARLA的Bench2Drive与Fail2Drive上评测。
◆ 首次证明前沿通用VLM的闭环驾驶性能可与专用模型SimLingo相当，且对新场景泛化更强。
◆ 发现通用VLM在场景表示、相机配置和图像模态变化下保持较强性能，而SimLingo显著退化。
◆ 通过反事实 rollout 揭示GPT-6.2-Sol碰撞避免优势主要源于纵向决策，但存在障碍物和路口附近长时间等待导致路线未完成的问题。
◆ 证明显式驾驶指令与actor-aware推理无需额外训练即可缓解上述失败，提升GPT和Claude模型的完成能力。</td></tr>
<tr><td>2026-12-22</td><td>Human-Inspired Perception Memory for Service Robots: Learning Places and Exit Views from a Single Guided Tour<br><a href='http://arxiv.org/pdf/2612.37427'>论文</a></td><td>论文提出一种受人类启发、仅需一次引导参观即可学习的服务机器人感知记忆，使机器人记住地点、可见物体及门通向何处。记忆节点保存决策点的360度图像和VLM生成的物体与通道文本，有向边保存离开邻居时应面向的出口视图，请求通过文本检索定位并用Dijkstra算法规划。边由参观顺序生成，出口视图由扩展焦点测试、深度线索及盲投票协议下的VLM判定获得。
◆ 创新在于将地点语义、物体文本和出口视图统一为可文本检索、可图搜索的一次性学习记忆。
◆ 创新在于用视觉语言模型盲投票结合几何线索恢复有向边和出口视图，减少对重复建图与里程计的依赖。
◆ 创新在于跨手机、仿真RGB-D和真实Husky平台验证，真实大场景128项任务成功100项、SPL 0.68，边精度达100%。</td></tr>
<tr><td>2026-12-22</td><td>TouchICL: Efficient and Evolving Tactile In-Context Learning for Contact-Rich Robot Manipulation<br><a href='http://arxiv.org/pdf/2612.37035'>论文</a></td><td>TouchICL针对现有触觉上下文学习在上下文密度、推理粒度和接触响应上的耦合瓶颈，提出一种无需训练、按三种物理角色组织触觉经验的闭环控制框架。◆提出接触感知上下文构建CCC，围绕触觉转换切分示范，保留关键接触信息并降低示范token开销。◆提出自适应推理粒度ARG，结合接触感知示范与实时观测动态调整动作粒度，在保持接触精度的同时减少冗余VLM调用。◆提出反应式中断与自进化触觉技能机制，用局部高频触觉监测对照完整示范，在动作块执行中打断异常，并通过自进化技能库主动探测与恢复。在GPT-6 Astra及UniVTAC、OpenViTac、TacMind和真实任务上，TouchICL在成功率、推理效率和物理可靠性上持续优于现有触觉ICL基线。</td></tr>
<tr><td>2026-12-22</td><td>HingeTrace: Learning Transferable 3D Motion Guidance for Articulated Object Manipulation<br><a href='http://arxiv.org/pdf/2612.36514'>论文</a></td><td>HingeTrace提出面向铰接物体操作的分层框架，以3D部件关键点轨迹作为可迁移运动引导，连接任务理解与执行。
◆构建高层预测器，融合RGB、语言指令、初始关键点和点云几何，预测目标部件在3D空间中的运动轨迹，并为下游执行策略提供空间引导。
◆提出Real-to-Sim管线HingeForge，将真实场景照片与可控铰接资产结合，生成视觉多样且具有精确3D运动标签、无需机器人动作标注的训练数据。
◆采用仿真与真实场景合成数据联合训练，使预测器在未见背景和资产外观的零样本测试中优于通用VLM基线。
◆实验表明3D轨迹监督较直接2D预测提升图像平面预测精度，点云输入进一步改善照片场景中的3D预测。
在RLBench闭环操作中，预测轨迹将ACT成功率从28.80%提升至43.47%，验证了学习到的3D物体运动引导对机器人执行的价值。</td></tr>
<tr><td>2026-12-22</td><td>FlashRobo: Your VLM is a Robot Policy via Real-Time Reasoning<br><a href='http://arxiv.org/pdf/2612.36461'>论文</a></td><td>针对开放VLM机器人策略推理token过多、延迟高的问题，论文提出通用框架FlashRobo，使开放VLM策略能够近实时推理与行动。
◆ 提出高效推理后训练配方，平均生成token降至基础策略的0.66倍，同时成功率提升4.4个百分点。
◆ 提出专用草稿模型训练配方以支持多token预测，将接受长度从3.2提升至4.06。
◆ 将解码megakernel扩展至双GPU，单步解码耗时4.6 ms，优于SGLang的8.2 ms。
三者结合将LIBERO每次决策思考时间从18.2 s降至1.3 s，约达1 Hz，且半数决策低于0.75 s并保留完整思维链。
论文发布完整流水线，可应用于任意开放VLM。</td></tr>
<tr><td>2026-12-22</td><td>RoamBench: What&#x27;s Next for VLMs in General Mobility Beyond Arrival?<br><a href='http://arxiv.org/pdf/2612.36406'>论文</a></td><td>RoamBench 提出面向自主配送与校园巡逻的长程移动闭环基准，用3D高斯泼溅重建90个真实场景，覆盖8类场地、逾95万平方米可步行空间和2720家标注商店。
◆ 构建按用户指定内容划分的12个子任务与四类请求体系，覆盖从路线到勘察区域。
◆ 设计可通行路线提交、基于自身记录的重访和固定路线回放等评测，检验VLM的长程导航与记忆能力。
◆ 在26个场景对8个模型进行1755次运行，累计使用超35亿token、估算运行4900小时，并在共享测试框架下比较7个模型。
结果显示最强模型无需导航微调即可到达远处目标，但7个模型均不能可靠处理全部四类请求；Astra与Argon单目标到店19/21，最短路线有效率75%与15%，Astra记忆重访仅7/15，最高平面图IoU为44.09%。</td></tr>
<tr><td>2026-12-22</td><td>ForceDuplex: Full-Duplex Force-Aware Robot Agents that Listen, Feel and Revise While Acting<br><a href='http://arxiv.org/pdf/2612.36391'>论文</a></td><td>ForceDuplex提出一种在运动与接触中同时融合语言、视觉和力反馈的全双工机器人操控代理，使新指令与接触证据可在执行中进入同一决策上下文。
◆ 设计语义—物理契约：VLM通过版本化、限时且可撤销的命令驱动快速本地控制器，实现生成中指令与力反馈交错。
◆ 支持可引用物体力历史的作用域目标修订，使代理能依据接触证据在线修正目标而非等待当前动作结束。
◆ 通过预热将场景编译为变长动作嵌入，并用2.6 MB力门控指针头在无固定动作词表下选择动作。
◆ 引入混合接触求解器，向代理报告停滞与不可行并触发撤退、重观察和再进入。
在432项配对MuJoCo任务中完成率达90.0%，显著高于半双工38.9%和导纳基线49.3%，并恢复48/48卡死插入、处理96/96运动中编辑，撤销中位时间4 ms；离线动作选择零样本准确率97.8%，硬件UR5验证了开放词汇未见物体抓放。</td></tr>
<tr><td>2026-12-22</td><td>Raiden: Multi-Modal Data Collection and Digital-Twin Policy Evaluation for Bimanual YAMs<br><a href='http://arxiv.org/pdf/2612.36361'>论文</a></td><td>Raiden是面向双臂YAM的开源工具包，同时降低演示数据采集与策略评估的工程成本。
◆统一数据采集流程，集成相机标定、多模态感知与遥操作，减少部署和采集负担。
◆提供标准化评估流程，包括策略服务、受控初始条件、评分与统计比较，使比较更严谨。
◆提出Raiden-Sim数字孪生，以同一流程在仿真中无硬件采集并自动评估，且发布已调好的孪生和九任务各200条演示基准。
◆在3150次真实rollout及同初始条件仿真中验证孪生与真实评估高度一致（Pearson r 0.82/0.86）并保持策略排序。
◆展示孪生可让慢速智能体生成训练数据，微调VLA后真实成功率由13%升至30%且快9倍。</td></tr>
<tr><td>2026-12-22</td><td>SkyWard: Learning Visual Lookahead Risk When Local Geometry Fails in UAV-VLN<br><a href='http://arxiv.org/pdf/2612.36200'>论文</a></td><td>论文针对UAV-VLN中局部3D几何训练诱发风险预测忽视RGB的多模态捷径，通过几何与视觉输入受控干预展开研究。提出SkyWard单次多头部策略，预测未来路径20m前瞻风险并以视觉风险门控改道，同时分离巡航控制与验证式着陆流程。
◆揭示并量化局部几何掩蔽RGB前瞻风险感知的多模态捷径。
◆设计单次多头部架构统一20m风险预测、视觉门控改道与巡航/着陆分离。
◆引入走廊dropout与跨轨迹冲突感知训练+CAT，提升几何掩蔽下高风险召回及假安全冲突鲁棒性。
◆在300个AirSim episodes实现73.3%验证着陆成功率与89.1ms中位决策延迟，并验证零重训中值滤波可恢复严重深度噪声下着陆表现。</td></tr>
<tr><td>2026-12-22</td><td>HomeBody: A Humanoid That Explores, Remembers, and Acts on Its Own<br><a href='http://arxiv.org/pdf/2612.36163'>论文</a></td><td>HomeBody提出一个让双足人形机器人在陌生环境中自主完成开放式任务的平台，无需任务专属训练或人工干预。
◆融合现成前沿VLM、自主采集的场景上下文与可复用机器人技能，实现跨任务和环境泛化。
◆通过自主探索与重建获取空间和语义上下文，并在后续任务中持续复用该理解。
◆按目标组合机器人技能，并利用执行反馈自适应调整计划。
在Unitree G1上验证了取药、持续整理厨房等真实多步任务，显示空间与语义上下文结合提升任务完成率，且比VLA基线泛化更好。
◆评估多种VLM揭示任务性能与推理成本权衡，并开源平台供社区扩展。</td></tr>
<tr><td>2026-12-21</td><td>Scaling by Structure: The Champion Solution to the 2026 BEHAVIOR Challenge<br><a href='http://arxiv.org/pdf/2612.35965'>论文</a></td><td>论文核心贡献是提出并验证具身智能可通过构建与精炼符号/程序结构实现缩放，并以HiPhys-RSI参加2026 BEHAVIOR挑战。该方法冻结VLM主干，让智能体用经典感知、规划与控制构建机器人流水线，并依据执行反馈和视频诊断失败、修订代码，再将知识沉淀为可复用过程、工具、约束与条件行为。
◆提出分层物理递归自我改进框架HiPhys-RSI，在冻结VLM下以代码作为策略实现可执行结构缩放。
◆建立执行反馈与视频驱动的失败诊断和代码修订闭环，使程序化机器人管线能持续自我改进。
◆通过知识积累与推理时路由，在可复用管线与VLA策略间选择，兼顾经典方法的可解释结构和学习策略能力。
◆用管线生成轨迹微调VLA，并与端到端VLA对比任务性能、泛化与反馈精炼，探索程序精炼支持学习策略改进。</td></tr>
<tr><td>2026-12-21</td><td>Pace Your Tokens: Efficient Embodied Search in Open-world Indoor Scenes<br><a href='http://arxiv.org/pdf/2612.35894'>论文</a></td><td>论文提出PacedNav，一种面向未知室内场景的具身搜索智能体，其核心是以持久场景记忆同时承担长期记忆与VLM接口。
◆将持久场景记忆统一为长期记忆和VLM交互接口，减少跨搜索需保留的证据负担。
◆让VLM仅在紧凑记忆视图上推理并按需检索细节，将高层动作组合成计划，并由智能体决定下一次调用时机。
◆以记忆表示和证据暴露方式为核心，实现语义推理能力与模型调用成本的有效解耦。
实验表明，PacedNav在GOAT-Bench四个VLM上以近最小token取得最高成功率，20倍便宜VLM仍超过昂贵VLM上的先前零样本智能体，并在HM3D-OVON未见类别上超过最强训练策略。</td></tr>
<tr><td>2026-12-21</td><td>Reactive Control for Discrete Action Vision-Language Navigation: Bridging CoT-VLN Planners and Safe Execution<br><a href='http://arxiv.org/pdf/2612.35640'>论文</a></td><td>本文针对离散VLN中规划器预测动作块而执行器逐步执行导致的规划执行鸿沟，提出在冻结VLM规划器FantasyVLN与Habitat模拟器之间插入学习型低层反应控制器。
◆ 构建分层架构，控制器在每个动作步接收深度观测与VLM命令，并决定执行、覆盖或保持位置，实现逐步反应式安全控制。
◆ 采用仅144K参数的紧凑CNN策略，以PPO和预录VLM序列的离线回放训练，消除单GPU训练时的VLM推理开销。
◆ 设计融合意图跟随、意图错失惩罚、碰撞惩罚与接近塑形的奖励函数，并通过消融证明碰撞惩罚和接近塑形均不可或缺。
◆ 在HM3D minival 100个回合中达到22%无碰撞导航、99%任务完成和86.6%意图率，显著优于原始VLM执行的6%无碰撞与100%停止率。
◆ 模块化设计可为任意离散VLN规划器提供每步反应式安全保障，移除碰撞惩罚会使碰撞增加96倍，移除接近塑形则导致71%前进命令被过度保守拒绝。</td></tr>
<tr><td>2026-12-21</td><td>Scaling Reinforcement Learning in World Models for Generalist Embodied Agents<br><a href='http://arxiv.org/pdf/2612.35592'>论文</a></td><td>本文研究在世界模型中扩展强化学习能否提升机器人策略对未见真实任务的泛化能力，核心是在预训练统一多模态模型Omni上微调，使其根据视觉历史和机器人动作预测多视角观测并支持新任务闭环rollout。
◆提出智能体驱动的任务构造流水线，将操作任务 grounding 到真实机器人视频，通过图像编辑扩展初始场景多样性，并用世界模型rollout验证候选任务。
◆构建基于世界模型的RL系统，在任务池中并行采集rollout，并利用VLM奖励模型反馈以PPO优化VLA策略。
◆验证任务规模扩展效应，从16个任务扩展到64、256、1024个任务并配合16384个初始场景，在228个未见真实机器人任务上取得一致提升。
实验显示成功率从RL前的41.58%提升到70.70%，同时改善指令跟随并加速执行，使VLA成为更可靠的长程具身智能体低级控制器。</td></tr>
<tr><td>2026-12-21</td><td>DexWLA: Scaling Embodied Foundation Models for Agentic Dexterous Manipulation<br><a href='http://arxiv.org/pdf/2612.35449'>论文</a></td><td>论文提出面向灵巧操作的“VLM语义推理+具身基础模型反应控制”两级代理架构，并实例化为DexWLA，以降低直接依赖VLM的计算开销和开环控制问题。
◆设计DexWLA支持多粒度语言与视觉指令跟随，覆盖多样化提示。
◆构建从第一人称视频到遥操作触觉记录的异构数据集成能力。
◆引入融合跨模态特权物理动态信息的全模态世界建模。
◆开发agentic harness，通过多模态提示与critic连接VLM和DexWLA，实现实时人机交互与闭环恢复。
在32k小时第一人称视频预训练下，DexWLA在灵巧手任务上展现更优缩放规律，仿真多基准达SOTA，真实平台25Hz运行、零样本成功率65%，微调后接触丰富任务最高超最强基线35%，扰动拼图完成92.1%而Code as Policy仅55.6%。</td></tr>
</tbody>
</table>
</div>

<div align='right'><a href='#top'>↑ 返回顶部</a></div>

<h2 id='robot-visual-semantic-recognition'>Robot Visual Semantic Recognition</h2>

<div class="table-container">
<table>
<thead><tr><th>日期</th><th>标题</th><th>摘要</th></tr></thead>
<tbody>
<tr><td>2026-12-20</td><td>Minimally Intrusive Distribution Regularization for End-to-End Latent World Models<br><a href='http://arxiv.org/pdf/2612.32733'>论文</a></td><td>针对端到端潜世界模型中分布正则化与动态预测冲突、弱约束导致塌缩而强约束干扰学习的问题，本文提出零可训练参数的模块化正则器MIGReg。
◆ 提出正交子空间分裂OSS，通过子空间正则减少全局过约束并保留预测器的表示自由度。
◆ 提出旋转正交框架ROF4d，以轻量代价提供稳定、低方差的正则化梯度。
◆ 从理论上建立正交子空间正则下的表示尺度守恒与有效维度界，并给出子空间维度匹配任务物理耦合的实用准则。
◆ 在四个视觉控制基准上持续提升零样本规划精度、跨种子稳定性和物理状态读出，且无额外内存开销。
◆ 方法可直接迁移到静态图像分类和语义分割任务。</td></tr>
<tr><td>2026-12-18</td><td>SAGE: A Few-Shot Adaptive Model for Semantic-Geometric Scene Understanding<br><a href='http://arxiv.org/pdf/2612.30745'>论文</a></td><td>本文提出少样本多任务场景理解新设定并推出SAGE模型，使单一模型仅凭少量标注图像即可适应新环境，并联合预测语义分割、深度和表面法线。
◆ 首次形式化少样本多任务场景理解设定，要求模型从少量标注图像快速适应新部署环境。
◆ 设计共享查询架构与任务专用解码头，语义分割头利用CLIP目标类别文本嵌入对查询进行分类。
◆ 采用Hypersim大规模合成数据预训练以获取通用语义—几何表示，再用LoRA高效适配并保留联合表示。
◆ 在NYU Depth v2、Cityscapes、DIODE、KITTI和VKITTI2上验证，仅用24张标注图像即可在三项任务上匹配或超越使用更多数据训练的最先进方法。</td></tr>
<tr><td>2026-12-18</td><td>PICS: a billion-scale 3D point cloud dataset of synthetic indoor environments<br><a href='http://arxiv.org/pdf/2612.30678'>论文</a> | <a href='https://merizetm.github.io/PICS/'>代码</a></td><td>PICS是面向室内住宅环境、完全由程序生成并自动标注的大规模3D点云数据集，旨在缓解室内点云获取与标注成本高的问题。  
◆ 采用程序化生成实现无人工输入的场景构建与标注，可生成近乎无限且多样的室内3D场景。  
◆ 基于虚拟TLS传感器和物理仿真生成高密度、含伪影与遮挡的真实感点云，贴近真实扫描特性。  
◆ 数据集覆盖超650亿点、10万平方米、80个语义类，是规模最大的室内合成点云实例与语义分割数据集。  
实验表明，PICS作为预训练数据在INLUT3D和3DSES上平均提升mIoU 3.6%，较从头训练平均提升14.3%并缩短训练时间。  
作者已公开发布标注点云及原始3D场景。</td></tr>
<tr><td>2026-12-18</td><td>ViRaD: Learning 4D Radar Semantics from Vision Foundation Model with Geometric Consistency<br><a href='http://arxiv.org/pdf/2612.29900'>论文</a></td><td>本文针对4D雷达点云稀疏噪声、标注稀缺导致逐点语义学习困难的问题，提出利用同步相机图像在训练时迁移视觉基础模型表示、推理时仅用雷达的方案。作者发现直接点对像素蒸馏即使跨数据集扩大预训练也难优于从头训练，根源是投影雷达回波与图像中同一物理表面区域存在几何不一致，导致视觉监督不可靠。◆ 提出ViRaD，首个在逐点粒度将视觉基础模型蒸馏到4D雷达的框架。◆ 设计基于单目度量深度的几何一致性过滤器，在预训练中剔除不可靠的雷达—图像对应。◆ 结合点保留稀疏雷达骨干与一致性过滤，缓解几何不一致引起的负迁移。在View-of-Delft和MAN TruckScenes上，ViRaD一致提升雷达仅语义分割，并以一半标注数据超过全监督基线。</td></tr>
<tr><td>2026-12-16</td><td>CoFields: Learning Continuous Co-Membership Fields for 3D Instance Segmentation<br><a href='http://arxiv.org/pdf/2612.26390'>论文</a></td><td>CoFields提出一种新的连续共成员场表示，将3D实例分割重构为学习连续场。其核心是在连续边空间建模对象关系，直接预测任意两个3D位置是否属于同一物体。
◆采用高斯基函数从多视图掩码学习该场，每个基联合建模两个空间邻域之间的关系。
◆高斯端点中心独立于场景重建所用高斯进行学习，使基能适应实例结构并连接空间分离的对象部件。
在ScanNet++和Replica上的实验表明，CoFields在类别无关3D实例分割上优于先前方法。
◆将恢复的实例与语言特征结合，可提升两个数据集上的开放词汇语义分割。</td></tr>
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
</tbody>
</table>
</div>

<div align='right'><a href='#top'>↑ 返回顶部</a></div>

<h2 id='robot-vpr'>Robot VPR</h2>

<div class="table-container">
<table>
<thead><tr><th>日期</th><th>标题</th><th>摘要</th></tr></thead>
<tbody>
<tr><td>2026-12-16</td><td>Conformal Prediction for Reliable Visual Place Recognition<br><a href='http://arxiv.org/pdf/2612.26890'>论文</a></td><td>本文提出基于保形预测的视觉位置识别不确定性量化方法，为定位预测构建可变大小的预测集。该方法在用户定义置信度下保证真实匹配包含于预测集中，从而显式刻画模型不确定性。作者在五种VPR技术和五个基准数据集上评估覆盖准确性与检索集合特征。实验表明不确定性感知预测优于阈值方法和传统最近邻top-k过度自信检索。
◆将保形预测框架引入VPR不确定性量化，并提供带置信保证的可变预测集。
◆通过多技术多数据集验证该方法，并展示其相对阈值与最近邻检索方法的优势。</td></tr>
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
<tr><td>2026-10-26</td><td>AnchorNav: Long-Horizon 3D Game Navigation with Persistent Memory and Waypoint-Conditioned Control<br><a href='http://arxiv.org/pdf/2612.27251'>论文</a> | <a href='https://tencent.github.io/AnchorNavPage/'>代码</a></td><td>AnchorNav提出面向真实感3D游戏长时导航的视觉-语言-导航框架，以局部视觉锚和持久全局锚协同应对开放地形、长时程与无特权定位问题。局部视觉锚将下一导航目标投影为当前视图中的2D航点，并与语言指令共同条件化视觉运动控制器，把路线级决策落实为短时动作。全局锚采用持久拓扑记忆，通过视觉位置识别周期性将视觉里程计重锚定到已建立位置，以维持长期空间一致性。
◆提出局部视觉锚与航点条件控制机制，实现路线决策到短时动作的视觉接地。
◆构建持久拓扑记忆与周期性视觉重锚机制，提升无特权定位下的长期空间一致性。
实验表明其在真实感3D游戏中可完成长时程导航，并在VLN-CE协议RxR上保持竞争力，且提供演示网站。</td></tr>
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
<tr><td><a href='https://github.com/hku-mars/FAST_LIO'>FAST_LIO</a></td><td>5512</td><td>A computationally efficient and robust LiDAR-inert</td></tr>
<tr><td><a href='https://github.com/hku-mars/FAST-LIVO2'>FAST-LIVO2</a></td><td>5000</td><td>FAST-LIVO2: Fast, Direct LiDAR-Inertial-Visual Odo</td></tr>
<tr><td><a href='https://github.com/hku-mars/r3live'>r3live</a></td><td>2502</td><td>A Robust, Real-time, RGB-colored, LiDAR-Inertial-V</td></tr>
<tr><td><a href='https://github.com/hku-mars/FAST-LIVO'>FAST-LIVO</a></td><td>1668</td><td>A Fast and Tightly-coupled Sparse-Direct LiDAR-Ine</td></tr>
<tr><td><a href='https://github.com/hku-mars/loam_livox'>loam_livox</a></td><td>1634</td><td>A robust LiDAR Odometry and Mapping (LOAM) package</td></tr>
<tr><td><a href='https://github.com/hku-mars/LiDAR_IMU_Init'>LiDAR_IMU_Init</a></td><td>1568</td><td>[IROS2022] Robust Real-time LiDAR-inertial Initial</td></tr>
<tr><td><a href='https://github.com/hku-mars/Point-LIO'>Point-LIO</a></td><td>1412</td><td>Point-LIO</td></tr>
<tr><td><a href='https://github.com/hku-mars/livox_camera_calib'>livox_camera_calib</a></td><td>1331</td><td>This repository is used for automatic calibration </td></tr>
<tr><td><a href='https://github.com/hku-mars/FAST-Calib'>FAST-Calib</a></td><td>1169</td><td>A Handy Extrinsic Calibration Tool for LiDAR-camer</td></tr>
<tr><td><a href='https://github.com/hku-mars/SUPER'>SUPER</a></td><td>1153</td><td>SUPER</td></tr>
<tr><td><a href='https://github.com/hku-mars/BALM'>BALM</a></td><td>965</td><td>An efficient and consistent bundle adjustment for </td></tr>
<tr><td><a href='https://github.com/hku-mars/ikd-Tree'>ikd-Tree</a></td><td>822</td><td>This repository provides implementation of an incr</td></tr>
<tr><td><a href='https://github.com/hku-mars/r2live'>r2live</a></td><td>788</td><td>R2LIVE: A Robust, Real-time, LiDAR-Inertial-Visual</td></tr>
<tr><td><a href='https://github.com/hku-mars/STD'>STD</a></td><td>754</td><td>A 3D point cloud descriptor for place recognition</td></tr>
<tr><td><a href='https://github.com/hku-mars/ImMesh'>ImMesh</a></td><td>752</td><td>ImMesh: An Immediate LiDAR Localization and Meshin</td></tr>
<tr><td><a href='https://github.com/hku-mars/VoxelMap'>VoxelMap</a></td><td>742</td><td>一种高效的概率自适应体素映射方法，用于激光雷达里程计，提升定位精度和效率。</td></tr>
<tr><td><a href='https://github.com/hku-mars/Voxel-SLAM'>Voxel-SLAM</a></td><td>715</td><td>Voxel-SLAM</td></tr>
<tr><td><a href='https://github.com/hku-mars/M-detector'>M-detector</a></td><td>689</td><td>M-detector</td></tr>
<tr><td><a href='https://github.com/hku-mars/ROG-Map'>ROG-Map</a></td><td>648</td><td>ROG-Map</td></tr>
<tr><td><a href='https://github.com/hku-mars/mlcc'>mlcc</a></td><td>646</td><td>Fast and Accurate Extrinsic Calibration for Multip</td></tr>
<tr><td><a href='https://github.com/hku-mars/HBA'>HBA</a></td><td>631</td><td>[RAL 2023] A globally consistent LiDAR map optimiz</td></tr>
<tr><td><a href='https://github.com/hku-mars/MARSIM'>MARSIM</a></td><td>608</td><td>MARSIM是一款轻量级、点云逼真的LiDAR无人机模拟器。</td></tr>
<tr><td><a href='https://github.com/hku-mars/IKFoM'>IKFoM</a></td><td>575</td><td>A computationally efficient and convenient toolkit</td></tr>
<tr><td><a href='https://github.com/hku-mars/GS-SDF'>GS-SDF</a></td><td>557</td><td>[IROS 2025] LiDAR-Augmented Gaussian Splatting and</td></tr>
<tr><td><a href='https://github.com/hku-mars/LTAOM'>LTAOM</a></td><td>519</td><td>LTAOM</td></tr>
<tr><td><a href='https://github.com/hku-mars/LIV_handhold_2'>LIV_handhold_2</a></td><td>499</td><td>LIV-Eye: A Low-Cost LiDAR-Inertial-Visual Fusion 3</td></tr>
<tr><td><a href='https://github.com/hku-mars/Swarm-LIO2'>Swarm-LIO2</a></td><td>478</td><td>[T-RO 24] Swarm-LIO2: Decentralized, Efficient LiD</td></tr>
<tr><td><a href='https://github.com/hku-mars/btc_descriptor'>btc_descriptor</a></td><td>383</td><td>btc_descriptor</td></tr>
<tr><td><a href='https://github.com/hku-mars/D-Map'>D-Map</a></td><td>352</td><td>D-Map provides an efficient occupancy mapping appr</td></tr>
<tr><td><a href='https://github.com/hku-mars/DALIO'>DALIO</a></td><td>296</td><td>Degeneracy-Aware, Efficient LiDAR-Inertial Odometr</td></tr>
<tr><td><a href='https://github.com/hku-mars/UMI-3D'>UMI-3D</a></td><td>286</td><td>UMI-3D SLAM and Data Processing Pipeline: https://</td></tr>
<tr><td><a href='https://github.com/hku-mars/M2Mapping'>M2Mapping</a></td><td>275</td><td>[ICRA 2025] Neural Surface Reconstruction and Rend</td></tr>
<tr><td><a href='https://github.com/hku-mars/IPC'>IPC</a></td><td>259</td><td>Integrated Planning and Control for Quadrotor Navi</td></tr>
<tr><td><a href='https://github.com/hku-mars/SLAM-HKU-MaRS-LAB'>SLAM-HKU-MaRS-LAB</a></td><td>247</td><td>In this repository, we present our research works </td></tr>
<tr><td><a href='https://github.com/hku-mars/SUPER-Hardware'>SUPER-Hardware</a></td><td>237</td><td>SUPER-Hardware</td></tr>
<tr><td><a href='https://github.com/hku-mars/BDM'>BDM</a></td><td>236</td><td>Memory-Efficient Boundary Map for Large-Scale Occu</td></tr>
<tr><td><a href='https://github.com/hku-mars/dyn_small_obs_avoidance'>dyn_small_obs_avoidance</a></td><td>231</td><td>dyn_small_obs_avoidance</td></tr>
<tr><td><a href='https://github.com/hku-mars/decentralized_loam'>decentralized_loam</a></td><td>223</td><td>decentralized_loam</td></tr>
<tr><td><a href='https://github.com/hku-mars/LAMM'>LAMM</a></td><td>220</td><td>LAMM</td></tr>
<tr><td><a href='https://github.com/hku-mars/FAST-LIVO-RS'>FAST-LIVO-RS</a></td><td>173</td><td>FAST-LIVO-RS 是一种考虑卷帘快门效应的激光雷达-惯性-视觉里程计系统。</td></tr>
<tr><td><a href='https://github.com/hku-mars/iBTC'>iBTC</a></td><td>158</td><td>iBTC</td></tr>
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
<tr><td><a href='https://github.com/ethz-asl/maplab'>maplab</a></td><td>2898</td><td>A Modular and Multi-Modal Mapping Framework</td></tr>
<tr><td><a href='https://github.com/ethz-asl/voxblox'>voxblox</a></td><td>1698</td><td>A library for flexible voxel-based mapping, mainly</td></tr>
<tr><td><a href='https://github.com/ethz-asl/okvis'>okvis</a></td><td>1376</td><td>OKVIS: Open Keyframe-based Visual-Inertial SLAM.</td></tr>
<tr><td><a href='https://github.com/ethz-asl/segmap'>segmap</a></td><td>1096</td><td>A map representation based on 3D segments </td></tr>
<tr><td><a href='https://github.com/ethz-asl/lidar_align'>lidar_align</a></td><td>1073</td><td>A simple method for finding the extrinsic calibrat</td></tr>
<tr><td><a href='https://github.com/ethz-asl/hfnet'>hfnet</a></td><td>890</td><td>From Coarse to Fine: Robust Hierarchical Localizat</td></tr>
<tr><td><a href='https://github.com/ethz-asl/mav_active_3d_planning'>mav_active_3d_planning</a></td><td>716</td><td>Modular framework for online informative path plan</td></tr>
<tr><td><a href='https://github.com/ethz-asl/mav_trajectory_generation'>mav_trajectory_generation</a></td><td>678</td><td>Polynomial trajectory generation and optimization,</td></tr>
<tr><td><a href='https://github.com/ethz-asl/polygon_coverage_planning'>polygon_coverage_planning</a></td><td>672</td><td>Coverage planning in general polygons with holes.</td></tr>
<tr><td><a href='https://github.com/ethz-asl/dynablox'>dynablox</a></td><td>628</td><td>Real-time detection of diverse dynamic objects in </td></tr>
<tr><td><a href='https://github.com/ethz-asl/aerial_mapper'>aerial_mapper</a></td><td>622</td><td>Real-time Dense Point Cloud, Digital Surface Map (</td></tr>
<tr><td><a href='https://github.com/ethz-asl/wavemap'>wavemap</a></td><td>586</td><td>Fast, efficient and accurate multi-resolution, mul</td></tr>
<tr><td><a href='https://github.com/ethz-asl/mav_voxblox_planning'>mav_voxblox_planning</a></td><td>579</td><td>MAV planning tools using voxblox as the map repres</td></tr>
<tr><td><a href='https://github.com/ethz-asl/robust_point_cloud_registration'>robust_point_cloud_registration</a></td><td>571</td><td>Robust Point Cloud Registration Using Iterative Pr</td></tr>
<tr><td><a href='https://github.com/ethz-asl/voxgraph'>voxgraph</a></td><td>557</td><td>Voxblox-based Pose graph optimization</td></tr>
<tr><td><a href='https://github.com/ethz-asl/COIN-LIO'>COIN-LIO</a></td><td>530</td><td>🪙 COIN-LIO: Complementary Intensity-Augmented LiDA</td></tr>
<tr><td><a href='https://github.com/ethz-asl/hand_eye_calibration'>hand_eye_calibration</a></td><td>521</td><td>Python tools to perform time-synchronization and h</td></tr>
<tr><td><a href='https://github.com/ethz-asl/voxblox-plusplus'>voxblox-plusplus</a></td><td>466</td><td>A volumetric object-level semantic mapping framewo</td></tr>
<tr><td><a href='https://github.com/ethz-asl/mav_control_rw'>mav_control_rw</a></td><td>461</td><td>Control strategies for rotary wing Micro Aerial Ve</td></tr>
<tr><td><a href='https://github.com/ethz-asl/nbvplanner'>nbvplanner</a></td><td>456</td><td>A real-time capable exploration and inspection pat</td></tr>
<tr><td><a href='https://github.com/ethz-asl/BIEVR-LIO'>BIEVR-LIO</a></td><td>390</td><td>[RSS 2026] 🦫 BIEVR-LIO: Robust LiDAR-Inertial Odom</td></tr>
<tr><td><a href='https://github.com/ethz-asl/panoptic_mapping'>panoptic_mapping</a></td><td>334</td><td>A flexible submap-based framework towards spatio-t</td></tr>
<tr><td><a href='https://github.com/ethz-asl/vgn'>vgn</a></td><td>314</td><td>Real-time 6 DOF grasp detection in clutter.</td></tr>
<tr><td><a href='https://github.com/ethz-asl/okvis_ros'>okvis_ros</a></td><td>305</td><td>OKVIS: Open Keyframe-based Visual-Inertial SLAM (R</td></tr>
<tr><td><a href='https://github.com/ethz-asl/versavis'>versavis</a></td><td>295</td><td>An Open Versatile Multi-Camera Visual-Inertial Sen</td></tr>
<tr><td><a href='https://github.com/ethz-asl/image_undistort'>image_undistort</a></td><td>278</td><td>A compact package for undistorting images directly</td></tr>
<tr><td><a href='https://github.com/ethz-asl/kitti_to_rosbag'>kitti_to_rosbag</a></td><td>259</td><td>Dataset tools for working with the KITTI dataset r</td></tr>
<tr><td><a href='https://github.com/ethz-asl/laser_slam'>laser_slam</a></td><td>246</td><td>This package provides an end-to-end system to lase</td></tr>
<tr><td><a href='https://github.com/ethz-asl/glocal_exploration'>glocal_exploration</a></td><td>224</td><td>Efficient local and global exploration on submap c</td></tr>
<tr><td><a href='https://github.com/ethz-asl/cblox'>cblox</a></td><td>209</td><td>Voxblox-based submapping</td></tr>
<tr><td><a href='https://github.com/ethz-asl/tsdf-plusplus'>tsdf-plusplus</a></td><td>209</td><td>TSDF++: A Multi-Object Formulation for Dynamic Obj</td></tr>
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
<tr><td><a href='https://github.com/ethz-asl/ssc_exploration'>ssc_exploration</a></td><td>113</td><td>Incremental 3D Scene Completion for Safe and Effic</td></tr>
<tr><td><a href='https://github.com/ethz-asl/active_grasp'>active_grasp</a></td><td>112</td><td>Closed-loop next-best view planning for grasp dete</td></tr>
<tr><td><a href='https://github.com/ethz-asl/waypoint_navigator'>waypoint_navigator</a></td><td>108</td><td>Stand-alone waypoint navigator</td></tr>
<tr><td><a href='https://github.com/ethz-asl/waverider'>waverider</a></td><td>107</td><td>RMPs on multi-resolution occupancy maps for effici</td></tr>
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
> 更新于: 2026.12.23
