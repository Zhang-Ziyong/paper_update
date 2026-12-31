# 计算机视觉领域最新论文 (2026.12.31)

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
<tr><td>2026-12-30</td><td>Seeing Is Not Believing: Object Permanence for Online Zero-Shot 3D Segmentation in a Changing World<br><a href='http://arxiv.org/pdf/2612.47963'>论文</a></td><td>论文针对在线零样本3D实例分割中物体被移动导致地图出现“幽灵”、新位置物体被误删或误认的问题，提出IDEM框架。作者指出仅凭掩码识别身份会因同一物体不同部位而频繁误迁移，因此将移动视为待检验假设而非身份识别结果。
◆ 提出身份与运动解耦的IDEM，用学习网络判断掩码是另一物体、原位同物体还是移动后的同物体，仅当移动假设更能解释掩码时才迁移。
◆ 针对旧位置可能延迟变空或永不空置，引入固定滞后的开放身份维护，并通过将新物体与久未出现物体匹配来恢复身份。
◆ 在Aria Digital Twin、3RScan及静态ScanNet++上验证，显著提升移动物体恢复率、身份保持率和AP50，并将静态场景误迁移从数百次降至约一次。</td></tr>
<tr><td>2026-12-29</td><td>Event-based Optical Flow Using Spatio-temporal Registration<br><a href='http://arxiv.org/pdf/2612.46195'>论文</a></td><td>本文提出一种基于时空配准的事件相机逐事件光流估计框架，在保持低延迟的同时提升精度并实现实时处理。
◆提出时空配准框架，将全局时空信息融入逐事件光流估计，弥补局部估计忽略全局信息造成的精度损失。
◆提出双重算法加速方法与实时实现策略，缓解计算开销随事件率增长的问题。
◆在MVSEC上取得逐事件算法最优结果并接近批处理方法，且能高效处理高分辨率DSEC，是唯一完全实时运行的逐事件算法。
◆构建面向非自动驾驶场景的移动物体数据集，用于评估所提光流算法的通用性。
在ECD、M3ED等数据集上的定性实验验证了该方法的有效性与效率。</td></tr>
<tr><td>2026-12-29</td><td>Separating Look-Alike Places and Aligning Revisits in Feed-Forward 3D Reconstruction<br><a href='http://arxiv.org/pdf/2612.46116'>论文</a></td><td>针对外观相似房间易被合并、重访易因漂移错位，提出里程计引导的前馈3D重建方法Odo3R，学习调和外观与运动线索。
◆ 用冻结的π3在连续帧重叠窗口估计视觉里程计，并通过共享帧链式拼接局部轨迹。
◆ 设计可训练位姿注入块，将尺度归一化的相对里程计位姿注入稀疏关键帧的全局注意力。
◆ 构造同时暴露“相似但不同房间”和“重访未对齐”冲突的训练序列，使模型由稀疏关键帧及里程计位姿一次前向预测相机位姿与稠密点图。
◆ 提出HotelTwins渲染与真实酒店基准，并验证方法可泛化到Pi3X、VGGT和MapAnything等基座模型。
在HotelTwins-Real上，Odo3R将基座π3的联合成功AUC从0.03提升至0.79，并能同时分离房间和对齐重访。</td></tr>
<tr><td>2026-12-29</td><td>OSM-VSLAM: A General OpenStreetMap-Aided Framework for On-Road Stereo Visual SLAM<br><a href='http://arxiv.org/pdf/2612.46086'>论文</a></td><td>本文提出OSM-VSLAM，一种通用OpenStreetMap辅助的道路立体视觉SLAM框架，使地图仅约束其确知信息，并仅依赖里程计相对位姿以支持前端替换。
◆实时层不将车辆拉向中心线，而利用道路方向、远距离路点弦长和单侧行驶走廊约束，并从地图估计里程计尺度。
◆引入独立路上约束，仅逐步修正发布位姿而不扰动估计器。
◆并行建图层重复求解截至当前全程轨迹，使后续弯道、回环或形状匹配能回改历史路径，并跟随生成彩色稠密地图。
◆前端改进SOFT2，以远点估计的立体偏移替代自由外参。
在十个KITTI序列上，实时与最终水平误差由4.99 m降至2.33 m和1.45 m，走廊外帧占比由36.5%降至0.7%，并可将ORB-SLAM3误差由8.55 m降至3.53 m。</td></tr>
<tr><td>2026-12-29</td><td>SurfInst-GS: Surface-Aligned Contrastive Instance Gaussian Splatting SLAM with Lightweight Semantic Purification and Multi-Plane Editing<br><a href='http://arxiv.org/pdf/2612.45777'>论文</a> | <a href='https://github.com/zhenzhongcao/SurfInst-GS'>代码</a></td><td>提出解耦的RGB-D 3DGS SLAM框架SurfInst-GS，统一表面对齐实例建图、轻量语义净化和多平面交互编辑。
◆在线建图结合最小轴表面平整正则、12维单位球对比实例场与语义梯度高斯分裂，实现约30 FPS建图和0.33秒闭式可见性提升。
◆离线无需MLLM，通过Top-3 SigLIP2裁剪、双空间Z-score融合、亲和合并及3D连通分量双边CRF，在4.07秒内净化对象语义。
◆采用正交1-3支撑平面分解，实现2-3秒交互式多平面3DGS修补。
在Replica上达到37.37 dB PSNR、0.3219 Global-102 mIoU、55.13%单查询mAcc，建图约快30倍，孔洞alpha填充达96.57%，验证了实时开放词汇实例理解与可编辑性。</td></tr>
<tr><td>2026-12-28</td><td>CRISP-SLAM: Calibration-Free Rotation-Consistent Feed-Forward-Guided Monocular SLAM for Kilometer-Scale Driving<br><a href='http://arxiv.org/pdf/2612.44390'>论文</a></td><td>本文针对无标定里程级驾驶单目SLAM中前馈几何模型旋转偏差主导漂移的问题，提出CRISP-SLAM框架。
◆ 利用网络深度过滤违反静态视差的运动车辆轨迹，并以中值共识融合稠密几何、静态几何与神经旋转流，抑制交通离群值。
◆ 构建统一因子图联合优化关键帧位姿、度量尺度、共享相机内参与系统性网络旋转偏差。
◆ 针对平面运动下焦距误差与旋转偏差局部耦合，仅在回环提供充分全局几何信息时精修相机内参。
◆ 在约160公里公开与真实驾驶路线无先验标定评测中优于几何和前馈SLAM，KITTI平均RMSE 2.17米、KITTI-360 8.62米，较最强基线降69%和74%，真实路线几何平均误差降54%。</td></tr>
<tr><td>2026-12-28</td><td>EgoTUI: Egocentric Tactile Universal Interface from Human to Humanoid<br><a href='http://arxiv.org/pdf/2612.44148'>论文</a></td><td>EgoTUI提出面向从人到人形机器人的第一视角触觉通用接口与采集基础设施，在不牺牲第一视角视觉观察和裸手操作灵巧性的前提下获取高维触觉信号。
◆ 设计共享坐标系的同构触觉模块，分别安装于人类与机器人手指，消除跨传感器异质性，同时保留手掌和指干裸露以维持自然灵巧性与裸肤视觉线索。
◆ 构建物理约束触觉建模方法，通过电动定位台校准和有限元数据增强，将原始触觉图像映射为空间分辨的三维位移场、接触力场及合力。
◆ 开发Imprint Workbench数据处理平台，将原始FeelHub记录转换为经校验、去标识、带语义描述和三维空间标注的多模态数据集。
◆ 融合立体几何与SLAM，在严重遮挡下恢复世界坐标中的三维手部姿态，并保持遮挡期间的连续视觉—触觉流，仅在几何验证后导出三维轨迹。
总体而言，该工作为接触丰富任务提供了人机硬件一致、可扩展且高维触觉感知的数据采集与处理范式。</td></tr>
<tr><td>2026-12-27</td><td>PanoGS-SLAM: Globally Consistent 3D Gaussian SLAM for Panoramic Streams<br><a href='http://arxiv.org/pdf/2612.43588'>论文</a></td><td>本文提出PanoGS-SLAM，面向无位姿全景流实现相机位姿估计与全局一致3D高斯地图重建，解决现有针孔模型3DGS-SLAM难以刻画球面相机几何并导致长序列位姿与尺度漂移的问题。
◆ 设计全景循环前端，在重叠360°图像窗口上结合前馈初始化与循环渲染反馈，高效完成局部子图精化。
◆ 提出球形光束法平差，在视球切空间最小化残差，抑制球面变化畸变对窗口内位姿与几何的影响。
◆ 构建全局Sim(3)因子图后端，将局部子图配准到全局地图并向相机位姿和高斯地图传播校正，限制长序列漂移。
在合成与真实室内外基准上的实验验证了该方法具有准确的相机跟踪和高质量新视角合成能力。</td></tr>
<tr><td>2026-12-25</td><td>DIVE-Mapping: Metric-Divergence-Guided Large-Scale Multi-Session LiDAR Mapping<br><a href='http://arxiv.org/pdf/2612.41852'>论文</a></td><td>本文提出DIVE-Mapping，一种面向大规模多会话LiDAR建图的度量散度引导框架，核心是在配准点云上构建可解释的几何准则，联合优化轨迹对齐与地图一致性。
◆ 提出度量散度及其位姿信息矩阵，直接基于配准点云刻画对齐证据强度与方向可观性，可跨异质LiDAR和不同优化阶段使用。
◆ 从粗对齐轨迹中提取并验证连续重叠区域，利用BA前信息将大区域拆分为尺寸受控、强耦合的子问题以执行局部空间BA。
◆ 利用BA后信息加权全局PGO因子，将局部精化跨会话传播，实现无需逐数据集调参的全局一致融合。
◆ 在五类LiDAR的公共与自采数据集上以单一参数集统一运行，优于多会话SLAM、地图合并和BA基线。
◆ 实验显示平均绝对轨迹误差降低51.5%，较分层BA最高提速6.0倍并减少59.7%峰值内存，同时提升地图质量与全局重定位。</td></tr>
<tr><td>2026-12-25</td><td>HippoMapping: A Hippocampal-Inspired Cognitive Mapping<br><a href='http://arxiv.org/pdf/2612.41645'>论文</a></td><td>HippoMapping是一种受海马导航系统启发的免训练单目RGB拓扑认知地图架构，可在无IMU、GPS和离线训练条件下支持定位与闭环。
◆ 融合网格细胞、头方向细胞、边界细胞和视觉位置细胞，实现路径积分、全局朝向、场景几何与观测—位置关联。
◆ 在每个地图节点绑定视觉、边界和航向线索，并依据航向置信度动态调整里程计与记忆的贡献。
◆ 同时利用视觉新颖性和空间新颖性决定是否创建新节点，以适应外观变化和部分观测。
◆ 引入保持质心的图松弛步骤，在纠正累计漂移的同时维持拓扑地图结构。
◆ 在AI2-THOR和KITTI Odometry上验证了外观变化与有限传感下的稳定建图能力，并计划公开实现以支持复现。</td></tr>
<tr><td>2026-12-25</td><td>Khronos-2: Lifelong Spatio-Temporal Metric-Semantic SLAM with Bounded Memory<br><a href='http://arxiv.org/pdf/2612.41628'>论文</a></td><td>本文提出Khronos-2，面向动态环境的终身时空度量语义SLAM，将地图规模由运行时长约束转为由场景空间范围约束，以持续保持场景演化的最新信念。
◆ 提出将机器人位姿从变形图中近似边缘化的方法，并针对纯平移图模型证明该边缘化精确且具有闭式解。
◆ 证明控制点间耦合随观测时间间隔指数衰减，从而无需构造稠密边缘化即可构建图。
◆ 设计终身建图模块，可在存档地图中注册重访、无机器人轨迹地原地修正漂移，并融合冗余几何同时保留变化证据。
◆ 在仿真及轮式、足式、手持平台，结合RGB-D与激光雷达、室内外场景中验证，几乎全部指标匹配或超过Khronos。
◆ 近一小时重访实验中地图尺寸减少84.9%，并在与未融合地图精度匹配下实现有界内存。</td></tr>
<tr><td>2026-12-24</td><td>GeoMo: Geometry Is Enough for Camera-Motion Recognition<br><a href='http://arxiv.org/pdf/2612.41154'>论文</a></td><td>本文提出GeoMo，指出微调VLM间接使用3D工具仍易混淆仅由视差区分的相机运动，因而转向直接几何测量。
◆ 放弃语言模型，直接测量光流、点轨迹和冻结3D模型DA3的相机轨迹，并用一个时间卷积完成识别。
◆ 将三类几何线索统一读取，避免VLM对pan与truck等视差孪生运动的语义混淆。
◆ 在仅视差不同的渲染对上验证，混淆率降至12.1%，表明几何信息对相机运动识别已足够。
GeoMo在四个基准上优于十一个VLM：ShotBench 87.8（+15.6）、CineTechBench 88.9（+13.6）、CameraBench 82.7 mAP（+29.0）。
其参数量比VLM少9至22倍，兼具更高精度与更低模型规模。</td></tr>
<tr><td>2026-12-24</td><td>HyViGS-SLAM: Hybrid Gaussian Splatting SLAM with Classical Visual-Inertial Estimation and Geometric Foundation Model<br><a href='http://arxiv.org/pdf/2612.41122'>论文</a> | <a href='https://geneta2580.github.io/HyViGS-SLAM.io/'>代码</a></td><td>本文提出HyViGS-SLAM，一种将经典视觉惯性估计与几何基础模型相结合的混合高斯泼溅SLAM系统，旨在平衡定位精度、渲染质量与计算效率。
◆采用异步架构，由经典视觉惯性估计器提供实时位姿，几何基础模型以前馈方式预测稠密几何先验。
◆高斯建图器利用这些几何先验增量构建并优化地图，弥补经典稀疏SLAM几何先验不足的问题。
◆在批处理层面组织高斯地图扩展与优化，并将密度控制与优化迭代次数解耦，以提升建图效率。
◆实验表明该系统在保持有竞争力定位精度和高质量渲染的同时降低计算与内存需求，ORI R03-R05帧率达VINGS-Mono和VIGS-SLAM的2.36至3.02倍，峰值GPU内存降低57.9%至71.8%。</td></tr>
<tr><td>2026-12-24</td><td>AdaFF-SLAM: Dense Monocular SLAM with Adaptive Feed-forward Mapping<br><a href='http://arxiv.org/pdf/2612.41073'>论文</a></td><td>论文提出AdaFF-SLAM，一种通过在线自适应前馈模型提升稠密单目SLAM精度与全局一致性的框架，以缓解预训练模型域差距和连续预测不一致问题。
◆ 首次利用稀疏视觉SLAM估计的相机位姿、稀疏3D地标及已知相机内参，为前馈模型在线自适应提供几何监督。
◆ 引入LoRA实现参数高效的在线微调，使前馈模型能够随目标场景渐进式精化。
◆ 设计稀疏SLAM、局部稠密建图和FFM自适应三模块协同框架，兼顾实时位姿估计、局部稠密地图生成与全局一致性提升。
实验表明AdaFF-SLAM在几何重建质量上优于现有先进方法。</td></tr>
<tr><td>2026-12-24</td><td>Semi-Supervised Inverse Dynamics Models: Labeling Human Videos with Robot Actions<br><a href='http://arxiv.org/pdf/2612.40520'>论文</a> | <a href='https://semi-supervised-idm.github.io/'>代码</a></td><td>本文提出半监督逆动力学模型Semi-Supervised IDM，利用未标注人类视频辅助恢复机器人可执行动作标签。
◆先仅用机器人数据训练教师IDM，为人类视频生成伪动作，再与机器人动作联合训练学生IDM，实现半监督训练。
◆在多种人类视频任务上，该方法预测动作比仅用机器人数据训练的IDM更接近跟踪器真值，并优于潜在动作和视觉SLAM基线。
◆将预测动作回放到真实机器人可直接复现演示任务，验证了标签的可用性。
◆仅用IDM标注人类视频训练的基于流的策略，真实双臂操作性能接近用机器人演示微调的策略。
◆该方法把无标注人类视频转化为更实用、可扩展的机器人学习数据源，并发布1万小时带IDM动作标签的人类演示数据。</td></tr>
</tbody>
</table>
</div>

<div align='right'><a href='#top'>↑ 返回顶部</a></div>

<h2 id='sfm'>SFM</h2>

<div class="table-container">
<table>
<thead><tr><th>日期</th><th>标题</th><th>摘要</th></tr></thead>
<tbody>
<tr><td>2026-12-30</td><td>City-Mesh3R-v2: Efficient and High-Quality City-Scale 3D Mesh Reconstruction<br><a href='http://arxiv.org/pdf/2612.48892'>论文</a></td><td>本文提出City-Mesh3R-v2，面向城市尺度多视角RGB图像实现高效、高质量且可仿真的3D网格重建。
◆ 设计三阶段混合优化框架，联合提升收敛性、几何保真度与表面规则性，同时保留细粒度城市细节。
◆ 引入细节感知表面正则损失，有效抑制局部网格噪声与几何畸变等伪影。
◆ 提出边界感知分区优化与冻结边界支持带，增强城市尺度重建可扩展性并稳定网格细化，使细化最高加速3倍。
实验表明，该方法在大规模城市重建基准上取得更高几何精度和更优网格质量，完整流程的平均端到端运行时间为对比方法中最快。
这些结果验证了其面向可扩展、高效、可仿真城市级3D网格重建的有效性。</td></tr>
<tr><td>2026-12-30</td><td>Lightning-GS: Geometry-Guided LiDAR-Camera 3D Gaussian Splatting for Novel View Synthesis<br><a href='http://arxiv.org/pdf/2612.48734'>论文</a></td><td>Lightning-GS提出一种离线3DGS框架，将LiDAR几何贯穿重建过程，以缓解依赖SfM初始化及光度优化导致高斯偏离实测表面的问题。
◆ 自适应局部表面几何进行高斯采样，并对高斯中心位移施加方向相关边界约束。
◆ 将地图投影到训练视图以校正语义掩码，并排除遮挡点用于深度监督。
◆ 引入时空自校准，联合处理共享外参与时序误差以及帧特定轨迹误差。
公开数据集和多样平台真实数据实验表明，该方法提升了新视角合成质量、表面覆盖度与几何一致性。</td></tr>
<tr><td>2026-12-30</td><td>What Honest Evaluation Changes in Few-View Gaussian Splatting: Poses, Protocols and Geometry<br><a href='http://arxiv.org/pdf/2612.47553'>论文</a></td><td>论文在LLFF、Mip-NeRF 360和DTU上进行4244次受控实验，系统检验few-view Gaussian Splatting评估使用全图COLMAP位姿（含测试视图）所掩盖的问题。
◆提出“诚实评估”控制变量协议，仅用训练图像估计位姿，并匹配初始点云与测试时位姿优化以隔离位姿差异。
◆量化前馈位姿估计代价：误差不随视图数增长但性能代价增长，从3视图几乎无损失到9视图LLFF 0.93 dB、DTU 1.84 dB、48视图Mip-NeRF 360 3.07 dB，DTU Chamfer从0.25升至0.50 mm。
◆揭示常规协议隐藏成本：无测试位姿优化时成本扩大2至4倍，稀疏SfM初始化在3视图翻转符号，半图评分消除诚实位姿的3视图优势，训练位姿优化可恢复约三分之二。
◆指出仅训练图COLMAP在可配准场景至多损失0.6 dB，但在Mip-NeRF 360仅7个场景中的1或2个可配准。
发布代码、数据划分及逐次运行结果，并给出少视图结果应如何报告的建议。</td></tr>
<tr><td>2026-12-28</td><td>Spin Waves in Dipolarly Coupled Synthetic Magnetic Nanostripes<br><a href='http://arxiv.org/pdf/2612.45516'>论文</a></td><td>本文通过仅由偶极相互作用耦合的双层CoFeB纳米条，系统研究合成铁磁和合成反铁磁构型下的自旋波动力学，并仅靠改变条端几何的场序列在零场获得两种磁态。
◆揭示横向量子化与偶极钉扎可在零纵向波矢维持层间动态耦合，从而产生声学模和光学模，区别于均匀延伸薄膜中耦合消失的情形。
◆结合数值模拟与解析双层模型，定量阐明条宽、条厚和间隔层厚度对多模谱及A-O劈裂的调控规律，发现厚间隔层下劈裂仍大，而厚SFM条的高阶模可被抑制。
◆发现SAF中非互易偶极作用导致横向模剖面不对称并伴随跨条宽连续相位变化。
◆通过极化分辨铁磁共振计算证明两种构型偏好不同模族，且SAF的对称破缺使反对称模在均匀激发下可见。
总体表明单个双层纳米条的磁态可同时调控自旋波谱与共振响应。</td></tr>
<tr><td>2026-12-28</td><td>Inferring Purpose from Visual Gaze<br><a href='http://arxiv.org/pdf/2612.45369'>论文</a></td><td>论文受Yarbus启发，基于209名被试、2430次试验的眼动数据，探究人在3D物理视空间任务中注视序列的目的性。◆提出从短注视序列推断具体算法目的，如解决对齐退化、计算运动结构，并在数据中识别出数千实例。◆将发现的多种注视行为归纳为移动注视、注视调整、目标导向和累积注视四类。◆构建融合生物、计算与机器人控制模型的统一控制网络框架，说明多种注视行为如何整合。◆检验十种替代解释均不足以说明数据，从而支持注视序列与认知计算相关。这些结果为理解看与见的序列是否连接、是否执行计算提供了可能路径。</td></tr>
<tr><td>2026-12-28</td><td>Subsecond Structure from Motion: From Photos to Trained Gaussians in About One Second<br><a href='http://arxiv.org/pdf/2612.45186'>论文</a> | <a href='https://github.com/harryzhangzhx/FlashSfM'>代码</a></td><td>论文提出亚秒级结构光运动系统，将照片解码到光束法平差几乎全部计算以大批量方式放在单GPU上运行。
◆全流程GPU批处理：从照片解码、特征匹配到光束法平差均在同一GPU上批量执行，显著压缩传统SfM串行瓶颈。
◆纯经典组件无学习：采用SIFT、粗特征投票选对、五点算法、旋转平均、凸位置估计和密集Schur补光束法平差，不依赖学习模块。
◆面向快速位姿估计的系统集成：在Mip-NeRF 360九个场景上平均0.42秒从照片文件恢复相机位姿（RTX 4090）。
◆与InstantGS衔接实现端到端秒级建模：13个标准场景平均0.95秒从照片训练到高斯模型，高质量设置1.81秒。
实验表明该方法远快于现有SfM流程，使照片到训练高斯模型的整体时间进入约一秒量级。</td></tr>
<tr><td>2026-12-28</td><td>Semantic-ATDOM: Open-Vocabulary Semantic Active TDOM Generation from UAV Imagery<br><a href='http://arxiv.org/pdf/2612.40864'>论文</a></td><td>Semantic-ATDOM提出面向UAV影像的开放词汇语义主动TDOM生成框架，可在影像采集过程中近实时生成2D语义全景图。
◆ 集成在线SfM、增量3D高斯泼溅优化与2D开放词汇分割，形成主动低延迟语义建图流程。
◆ 设计层次化增量3D高斯优化，并以可靠性加权映射将基础模型像素级语义标签传播至3D高斯。
◆ 引入多视图融合机制，利用历史与新增图像上下文增量更新高斯语义状态，缓解跨视角标签不一致。
◆ 采用启发式策略剔除尺度异常和视向支持不足的高斯，提升正射语义输出的稳健性。
实验表明其在室内场景具竞争力，并在大规模UAV场景的语义精度和单图延迟上持续优于现有方法。</td></tr>
<tr><td>2026-12-27</td><td>CoReSep: Input Composition for Unifying Speech Separation and Target Speaker Extraction with a Pretrained Speech Foundation Model<br><a href='http://arxiv.org/pdf/2612.43705'>论文</a> | <a href='https://github.com/Toujours777/CoReSep'>代码</a></td><td>本文提出CoReSep，一个基于预训练语音基础模型的统一语音分离与目标说话人提取系统。
◆利用预训练SFM的上下文先验进行分离，使源归属约束超越纯声学证据。
◆提出输入组合机制，通过复制混合表示形成多流联合解码实现SS，通过前缀注册表示锚定目标说话人实现TSE，无需修改标准单流SFM架构。
◆引入条件流匹配模块，以分离表示和混合Mel谱图为条件恢复声学细节，再经声码器重建波形。
实验表明其在SS和TSE的语言完整性上优于任务特定及统一系统，并保持有竞争力的感知质量。
在Libri2Mix、三/四说话人混合及EchoSet上均取得领先或更优结果。</td></tr>
<tr><td>2026-12-24</td><td>GeoMo: Geometry Is Enough for Camera-Motion Recognition<br><a href='http://arxiv.org/pdf/2612.41154'>论文</a></td><td>论文针对VLM相机运动识别依赖间接3D线索、易混淆仅视差不同运动对的问题，提出几何信息已足够的GeoMo。
◆ 放弃语言模型，直接测量光流、点轨迹及冻结3D模型DA3的相机轨迹。
◆ 用单一时间卷积读取几何运动特征，构建轻量相机运动识别器。
◆ 在仅视差不同的渲染对上将混淆率降至12.1%。
相比11个VLM，GeoMo在四个基准最佳，ShotBench 87.8、CineTechBench 88.9、CameraBench 82.7 mAP。
其参数量比VLM少9至22倍。</td></tr>
<tr><td>2026-12-23</td><td>Memor: Scaling Flexible Memory Decoding for Spatial Intelligence<br><a href='http://arxiv.org/pdf/2612.38632'>论文</a></td><td>Memor提出用姿态与几何预训练构建统一潜在场景记忆，使不同空间智能任务能用各自查询读取同一记忆。◆统一记忆接口：同一套权重支持3D点、相机光线、语言及噪声token等查询，并可离线处理全部视图或在线随视图到达构建记忆。◆规模化能力：6B参数下成为离线与在线最准确的前馈重建模型，无需光束法平差即可在最多2048视图上匹配或超越SfM。◆高效任务适配：冻结骨干仅训练任务解码器，以少量预训练GPU时长在4D跟踪、3D语言定位、机器人导航及静态动态新视角合成中媲美或超越专用方法。◆可扩展验证：四类任务均随预训练所见图像增多而提升，表明姿态与几何预训练可产生通用可迁移记忆。作者将发布模型、基准与训练配方。</td></tr>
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
</tbody>
</table>
</div>

<div align='right'><a href='#top'>↑ 返回顶部</a></div>

<h2 id='image-matching'>Image Matching</h2>

<div class="table-container">
<table>
<thead><tr><th>日期</th><th>标题</th><th>摘要</th></tr></thead>
<tbody>
<tr><td>2026-12-30</td><td>S$^2$VPR: A Universal Framework for UAV Visual Place Recognition through Single to Sequence Inference<br><a href='http://arxiv.org/pdf/2612.48060'>论文</a></td><td>S²VPR提出一种无需额外训练、骨干无关的无人机视觉位置识别通用推理框架，将单张查询图转为重叠裁剪的伪序列，并用冻结VPR骨干提取裁剪与地图描述子。  
◆ 将单张全图查询转化为重叠裁剪伪序列，以多裁剪描述子缓解视角、外观和尺度变化导致的单图匹配歧义。  
◆ 利用裁剪与地图描述子的相似度构造测量似然，并由裁剪中心已知位移定义确定性地平面运动，支持全地图蒙特卡洛定位。  
◆ 框架不依赖特定骨干且无需再训练，可跨多种VPR骨干和地图配置通用部署。  
实验在11种通用VPR骨干上平均R@1在MHFlight和AnyVisLoc分别提升20.58和10.41个百分点，并以单地图尺度优于多尺度单图检索且大幅降低地图存储。</td></tr>
<tr><td>2026-12-27</td><td>3DPoV: Improving 3D understanding via Patch Ordering on Videos<br><a href='http://arxiv.org/pdf/2612.43730'>论文</a> | <a href='https://github.com/Ioana-Simion/3DPoV'>代码</a></td><td>该论文提出自监督方法3DPoV，旨在利用视频中的丰富3D信息提升视觉基础模型的三维理解能力，尤其是多视角语义一致性和跨视角对应关系。
◆ 引入时序最近邻一致性损失，在视频帧间寻找对应点并约束其最近邻特征保持一致。
◆ 采用参考引导的排序机制，要求patch级特征不仅具有表达力，还要保持稳定的对齐关系。
◆ 构建面向上述目标的视频数据集混合，以更充分地挖掘视频中的三维结构信息。
实验表明3DPoV在视角变化下的关键点匹配、深度估计和表面法线估计上达到最先进性能，并能持续改进包括DINOv3在内的多种骨干模型。</td></tr>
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
</tbody>
</table>
</div>

<div align='right'><a href='#top'>↑ 返回顶部</a></div>

<h2 id='sensor-calibration'>Sensor Calibration</h2>

<div class="table-container">
<table>
<thead><tr><th>日期</th><th>标题</th><th>摘要</th></tr></thead>
<tbody>
<tr><td>2026-12-30</td><td>From Mixed Readings to Reliable NO2 Estimates: Mechanism-Informed Historical Contribution Modeling for Mobile Sensor Calibration<br><a href='http://arxiv.org/pdf/2612.48127'>论文</a></td><td>针对移动低功耗NO2传感器受响应滞后、车辆运动和历史暴露混合影响且参考标签有限的问题，论文提出机制知情的MobiRIN校准框架。◆从电极信号构建上下文条件表观响应，并用移动自适应Mamba2在不规则采样与车辆运动下显式建模传感器动力学，估计有限记忆窗口内历史总体影响及近期观测相对贡献。◆引入掩码电极预训练，从无标签轨迹中学习传感器动力学与移动模式，避免把混合浓度读数误作参考目标。◆结合有界精化与异方差不确定性估计，提升校准灵活性并刻画样本相关可靠性。在广州车辆轨迹预训练与协同测量评估中，MobiRIN取得MAE 7.86 ppb、RMSE 9.97 ppb、sMAPE 0.22，较最强基线分别提升5.76%、4.50%、4.35%。敏感性、消融和结果支持机制知情历史贡献建模在有限参考监督下对移动传感器校准的有效性。</td></tr>
<tr><td>2026-12-28</td><td>CRISP-SLAM: Calibration-Free Rotation-Consistent Feed-Forward-Guided Monocular SLAM for Kilometer-Scale Driving<br><a href='http://arxiv.org/pdf/2612.44390'>论文</a></td><td>CRISP-SLAM提出一种无相机标定、旋转一致的单目SLAM框架，用多视角几何观测约束前馈视觉几何先验，以解决公里级驾驶中的系统性旋转偏置和轨迹漂移。
◆ 利用网络深度过滤违反静态场景视差的运动车辆轨迹，从源头剔除动态交通干扰。
◆ 融合稠密几何、静态几何和神经旋转流，并通过中值共识抑制交通导致的异常观测。
◆ 构建统一因子图，联合优化关键帧位姿、度量尺度、共享相机内参和网络系统性旋转偏置。
◆ 针对平面运动下焦距误差与旋转偏置的局部耦合，仅在回环提供充分全局几何信息时细化相机内参。
在约160 km公开与真实驾驶路线无先验标定评测中，KITTI平均RMSE达2.17 m、KITTI-360达8.62 m，较最强基线降低69%和74%，真实路线几何平均误差降低54%。</td></tr>
<tr><td>2026-12-27</td><td>Correlation Is Not Agreement: Rethinking World Models as Robot Policy Evaluators<br><a href='http://arxiv.org/pdf/2612.26425'>论文</a></td><td>本文指出动作条件世界模型的策略评估中“相关性不等于一致性”，仅凭排序或总体相关会掩盖个体判决错误。◆提出TwinTrial配对协议，在同一Franka DROID平台的419次真实试验初始帧上并行进行开环回放与闭环 rollout，并用与人工标签一致率达97.1%的判官评分。◆设计无需相机标定的Ego-100k，以自我中心人类视频预训练，并结合受控变体与Ctrl-World分离预训练、后训练长度和真实策略rollout的影响。研究发现世界模型可在策略排序上达到τ=1，却有46%判决错误并低估成功率43个百分点；闭环一致率仅48-52%，低于真实重复试验的71%，且错误多是真实成功被渲染为干净失败。人类视频预训练和更长后训练可减少假失败，真实策略rollout也能改善其来源场景的一致性。◆最后揭示单次rollout信任信号能识别退化视频和犹豫判决，却漏掉判官最自信的干净假失败，因此须按每个世界模型用真实结果验证。</td></tr>
<tr><td>2026-12-26</td><td>CRANE: Training-Free Robot Manipulation with a VLM Agent, One Wrist Camera, and One Demonstration per Object<br><a href='http://arxiv.org/pdf/2612.42946'>论文</a> | <a href='https://github.com/sunnyraj10411/CRANE'>代码</a></td><td>CRANE提出一种无需训练的操作框架，用现成VLM经agent harness控制低成本机械臂，将关节级控制封装为少量高层函数，从而绕过大规示范微调。
◆ 由VLM负责任务规划、基于视觉反馈引导夹爪并检查进度，确定性代码处理逆运动学、安全运动和示范物体交互回放。
◆ 仅需单个腕部相机，无需外参相机、深度传感器或相机标定，且每个物体只需一次示范。
◆ 安全限制来自对机器人工作空间的短时手引导录制，不针对具体场景学习。
◆ 因此系统可迁移到新地点或换用另一台机器人而无需重训。
在VLA-REPLICA的SO-101十任务上成功120/150（0.80），优于最佳微调VLA的0.53并在九项最高；第二台SO-101不同腕相机七共享任务27/35，搬至厨房后41/50（0.82）对比原址65/80（0.81）。</td></tr>
<tr><td>2026-12-24</td><td>ProDigi: Towards Generalized Dexterous Manipulation with Agentic Policies<br><a href='http://arxiv.org/pdf/2612.41434'>论文</a></td><td>ProDigi提出面向双臂灵巧操作的智能体策略，用大模型规划并借视觉反馈协调手臂、手与躯干多关节。
◆一次性准备阶段在未见任务前，利用机器人模型、相机标定和运动检查工具自主编写并测试感知、运动规划与抓取代码。
◆任务执行中根据相机图像和关节测量，逐秒规划Proception 1全部57个关节并观察结果，形成闭环调整。
◆构建RoboLab-Dex，将仿真Proception 1嵌入RoboLab-120的120项任务，提供受控评测基准。
ProDigi解决110项（91.7%），评分修正后113项（94.2%），超过原单臂平行夹爪机器人最佳已发表结果89.2%。
消融表明准备阶段和可移动腰部贡献最大，更新模型比增加推理更有效；实机五任务零样本成功12/15。</td></tr>
<tr><td>2026-12-23</td><td>BevGAN: Generative Fisheye Cross-View Transformers<br><a href='http://arxiv.org/pdf/2612.39462'>论文</a></td><td>BevGAN针对IPM依赖刚性几何变换导致变高物体表示不准及环视拼接不自然的问题，提出几何引导的条件生成对抗网络。◆ 采用融合鱼眼相机标定与注意力机制的Transformer生成器，隐式建模跨视角几何变换。◆ 设计多尺度判别器以提升生成图像的保真度与质量。◆ 在合成停车和驾驶场景中较IPM取得PSNR +6.2dB、MS-SSIM +170%的提升，并优于现有跨视角图像生成方法。◆ 通过真实鱼眼图像上的零样本推理验证了模型的泛化能力。</td></tr>
<tr><td>2026-12-23</td><td>What Makes a Good Harness for Robot-Use Agents?<br><a href='http://arxiv.org/pdf/2612.38661'>论文</a></td><td>本文提出机器人使用智能体的harness设计原则：程序应负责无法等待模型下一次回复的修正，难撤销动作则让模型借程序在执行前检查计划。作者构建Robo-Pi，一个在持久Python工作区中运行模型代码的简单可扩展harness，为研究良好harness提供共同基线。
◆核心可在模型推理时调度控制器读取传感器并调整指令，实现模型调用间的实时纠偏。
◆在执行运动命令前，程序可利用保存的深度图和相机标定检查规划路径碰撞。
◆用纯文本技能指导检查选择，并允许程序把学习到的控制策略作为工具调用。
在GPT-6.1 Sol高推理努力下，Robo-Pi在481个EFE Standard核心任务上成功率接近Codex，且每试次输入token减少48.8%。</td></tr>
<tr><td>2026-12-23</td><td>Outlier Rejection for 3D Imaging Sonar via Isotonic Regression<br><a href='http://arxiv.org/pdf/2612.38246'>论文</a></td><td>本文针对水下3D成像声呐易受多径和旁瓣离群污染、现有方法依赖精确里程计或额外3D传感器的问题，提出一种仅利用单目RGB相机一致性的单视角声呐离群点剔除框架。
◆设计同时可见于声呐与相机的定制标定板及圆心定位算法，实现鲁棒自动的声呐-相机外参标定，并将声呐点转换到相机坐标系。
◆利用深度学习单目深度估计网络预测顺序一致的场景结构，为跨模态一致性提供依据。
◆提出鲁棒保序回归模型，在离群点存在下将MDE值映射为度量声呐深度，并通过动态规划对离散化目标全局最优求解。
仿真和真实泳池实验表明，该框架能够实现准确的外参标定和有效的离群点剔除。</td></tr>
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
</tbody>
</table>
</div>

<div align='right'><a href='#top'>↑ 返回顶部</a></div>

<h2 id='robot-vlm'>Robot VLM</h2>

<div class="table-container">
<table>
<thead><tr><th>日期</th><th>标题</th><th>摘要</th></tr></thead>
<tbody>
<tr><td>2026-12-30</td><td>Who Decides the Next Move? Phase-Aware Decision Allocation for Efficient Robot-Use Agents<br><a href='http://arxiv.org/pdf/2612.48877'>论文</a></td><td>论文提出PhaseRUA阶段感知决策分配框架，核心是判断VLM何时应介入以及需要决定什么，从而避免对局部反馈可解决的连续运动调整频繁调用VLM。
◆阶段感知决策分配：VLM在线生成动作阶段计划，并用阶段目标与工具约束聚焦当前操作推理。
◆局部控制与关键决策回传：将运动修正交给局部控制器，仅在释放物体等关键决策时把控制权交还VLM。
◆任务理解与局部操作解耦：学习可复用的无语言操作技能，VLM选定目标区域后技能可在单次调用中结合视觉与本体反馈连续做几何决策。
◆零下游适配的合成训练：技能仅在独立于评测任务的随机合成场景中训练，整个框架无需下游训练或微调。
实验表明该框架降低VLM调用频率与单次推理开销，在保持高任务成功率的同时显著提升执行效率。</td></tr>
<tr><td>2026-12-30</td><td>SPINE: A 3D-Stacked, Private Near-Memory Architecture for On-Robot Multi-Rate VLA Inference<br><a href='http://arxiv.org/pdf/2612.48608'>论文</a></td><td>针对双系统VLA在单GPU上并行时共享DRAM带宽争用、S1反复流式读取全部权重且难以消除S2更新间视觉上下文陈旧的问题，论文提出SPINE。SPINE是一种3D堆叠私有近存架构，按速率类别划分内存，将S2留在GPU及其DRAM，把S1权重与S2交接上下文隔离到专用高带宽的混合键合3D堆叠DRAM中。
◆按速率类别进行私有近存内存分区，隔离S1权重和S2交接上下文，避免与S2争用共享DRAM带宽。
◆在逻辑裸片上集成数据流规模化的权重流式矩阵tile与向量单元，本地执行完整S1调用并采用截止时间驱动的多头调度。
◆协同设计低秩视觉刷新算法，在同一引擎上用新相机帧更新交接上下文，消除重复S2计算与陈旧视觉上下文。
基于在Jetson AGX Thor上验证的仿真器，SPINE将调用速率提升3.8至7.0倍、每次调用能耗降低3.0至6.9倍，动态任务成功率最高提升21.4%。</td></tr>
<tr><td>2026-12-30</td><td>CR-VLA: Compression-Robust Vision-Language-Action Models for Remote Deployment<br><a href='http://arxiv.org/pdf/2612.48262'>论文</a></td><td>论文提出面向远程部署的压缩鲁棒视觉-语言-动作模型CR-VLA，旨在低带宽视觉压缩下快速适应不同压缩等级并保持操作性能。
◆ 设计两阶段压缩适配器，由压缩先验提取CPE和压缩感知调制CAM组成，从压缩输入提取紧凑先验并对齐视觉token尺度。
◆ CAM利用压缩先验细化视觉token，使模型感知适应压缩变化。
◆ 训练中引入辅助头对齐中间VLM特征与干净特征，提升压缩下的感知与理解。
◆ 将压缩先验注入动作专家，引导正确动作生成以增强操作鲁棒性。
仿真和真实实验表明，CR-VLA在不同压缩等级下保持稳健性能，并显著减少任务特定训练迭代次数。</td></tr>
<tr><td>2026-12-30</td><td>WeaveWAM: Weaving Public Human and Robotic Data into a Causal World Action Model<br><a href='http://arxiv.org/pdf/2612.48085'>论文</a></td><td>WeaveWAM提出约31B、完全基于公开人类与机器人数据预训练和中训练的因果世界动作模型，旨在将第一人称人类、手持与机器人视频统一为通用操作基础。  
◆架构上采用稀疏视频骨干与紧凑动作专家，并以非对称块因果注意力分离自生成视觉目标与动作条件未来动态，实现稀疏目标复用和无视频闭环更新。  
◆机制上将自生成目标锚定于序列原点且无需预先给定任务时长，使预测时域与刷新率解耦，统一回合终点与周期性局部引导，并通过噪声和丢弃训练容忍不完美目标。  
◆数据上构建数据引擎处理6万+小时第一人称视频，结合相机跳变过滤、3D手-相机重建、VLM审核的反后见字幕与径向tanh PRoPE，并桥接手到夹爪、统一机器人日志为观测末端轨迹。  
下游在RoboTwin 2.0达96.37%，RoboDojo探索性评测28.53%（低触发明31.48%），真实双臂在单张RTX 5090 W4A16下达90.0%/80.0%成功率。</td></tr>
<tr><td>2026-12-30</td><td>RG-VLN: Benchmarking Underspecified Request Grounding in Vision-Language Navigation<br><a href='http://arxiv.org/pdf/2612.47997'>论文</a></td><td>本文提出Request Grounding VLN新任务，要求智能体仅凭信息不完整的请求，结合在线观测完成目标 grounding、空间推理与路径规划。  
◆ 构建RG-VLN基准，覆盖MP3D和HM3D场景、超6000条episode，包含VLM生成与人工撰写的请求。  
◆ 数据集将轨迹与详细路线指令、保持路线的改写及逐步减少路线信息的欠指定请求关联，支持对导航信息量的受控分析。  
实验表明，用欠指定请求替代详细指令会使代表性VLN方法成功率下降68.5%–74.3%，而保持路线的改写影响较小，且导航细节密度越低性能越差。  
◆ 提出HiNav分层框架，通过闭环、场景落地的文本引导连接请求推理与导航执行，消解请求歧义并使现有VLN策略可即插即用。  
HiNav在所有RG-VLN划分上取得最高成功率，相对最强基线提升7.2%–21.2%。</td></tr>
<tr><td>2026-12-30</td><td>RoboMurphy: Benchmarking Closed-Loop Recovery of Robot-Use Agents under Chained Physical Traps<br><a href='http://arxiv.org/pdf/2612.47970'>论文</a></td><td>RoboMurphy是面向机器人使用智能体的闭环恢复基准，检验其能否在连续控制中检测物理陷阱、推断成因并完成恢复。
◆ 构建101个双臂桌面任务和202个Isaac Sim 5.1场景，覆盖四档难度、五个能力支柱与五类室内主题。
◆ 设计1至4个链式物理陷阱，并为每个陷阱场景配对无陷阱反事实，支持因果诊断与恢复能力评估。
◆ 强调纯连续控制下的闭环物理推理与动力学感知恢复，而非标称操作或离散动作规避。
◆ 建立886个Trap与Normal回合的评测协议，并对五个模型进行评估，其中四个覆盖全部101个任务。
结果显示，四个全量模型在单陷阱Easy任务上平均成功率64.4%，到四陷阱Pro任务降至27.0%，总体均值45.5%，暴露了显著的闭环物理推理与恢复挑战。</td></tr>
<tr><td>2026-12-30</td><td>Reflex-RUA: Fast and Cost-Effective Robot Use Agents via Co-Evolved Wrappers and Mixture-of-Policies<br><a href='http://arxiv.org/pdf/2612.47935'>论文</a></td><td>本文提出Reflex-RUA，一种由快慢混合策略与轻量VLM封装器协同演化的高效分层机器人使用代理，旨在降低闭环节制中的VLM调用延迟与成本并改善新场景失败恢复。
◆设计快慢混合策略：常规操作路由至基于156万细粒度子任务训练的ReflexWAM世界动作模型，遇错误、停滞或精度关键步骤切换至慢速VLM驱动的3D接地分支。
◆引入两个轻量VLM组成的可学习封装器：顾问提供分布内子任务表述以减少重试，快速裁判在线监控并仅在必要时唤醒System 2。
◆提出离线递归协同演化：外部代理诊断失败以优化执行框架和诊断流程，数据飞轮利用闭环rollout重训两个封装器模型。
系统提供Turbo和Flash两种模式，Turbo由System 2决定分支以追求峰值精度，Flash默认快分支仅在执行错误、失败或停滞时转慢分支。
在RoboDojo上，Turbo达80.1%成功率和83.5进度分，相较RoboProbe降API成本86.9%、相较HexaShell降31.9%；Flash达71.5%成功率和77.6进度分，相较HexaShell降API成本69.7%和运行时间31.6%。</td></tr>
<tr><td>2026-12-30</td><td>PreMo: Decoding Motion Trajectory from Frozen Vision Language Models for Robot Manipulation<br><a href='http://arxiv.org/pdf/2612.47921'>论文</a></td><td>本文核心贡献是证明冻结视觉语言模型在解码前，其隐藏状态已编码预期机械臂轨迹，从而绕开慢且粗的文本命令生成。  
◆提出PreMo-Tok，一种前缀可执行、由粗到细的B样条轨迹分词表示，任意前缀均可解码为完整轨迹。  
◆通过该表示探测发现，深层隐藏状态同时捕获运动目的地与全局路径，直接执行轨迹在LIBERO上可达与模型文本命令相当的成功率。  
◆提出PreMo框架，以单次prefill读取粗轨迹，并由轻量几何条件策略续接同一token序列以补足细粒度层级。  
在LIBERO上，PreMo较同VLM文本生成智能体成功率提升8.8个百分点，并将成功时间缩短54%。  
该方法还可零样本迁移到未见任务与环境，在真实机器人四任务上达到93.3%成功率。</td></tr>
<tr><td>2026-12-30</td><td>RoGeTA: A Hierarchical Real-to-Sim-to-Real Agentic AI Framework for General-Purpose Robotic Tasks<br><a href='http://arxiv.org/pdf/2612.47917'>论文</a></td><td>RoGeTA提出面向通用机器人任务的分层Real-to-Sim-to-Real智能体AI框架，贯通任务数据采集、物理场景虚拟化与物理落地执行。
◆以任务提取、场景虚拟化、任务执行三模块构成闭环，将真实Living Lab与可关节化、域随机化的数字孪生连接。
◆用LLM/VLM负责高层识别、规划与监控，并以智能体物理护栏保障执行安全与适配。
◆构建混合基元技能库，融合导航、运动学、运动规划等传统机器人与VLA/IL/RL学习策略。
◆放弃单一端到端策略决定所有决策，通过分层分解缓解长时程复合误差并兼顾感知与执行适应性。
仿真表明分层分解在可靠性和效率上显著优于端到端视觉运动策略，物理双臂移动机器人上多类长时程任务成功率超90%。</td></tr>
<tr><td>2026-12-30</td><td>Why does $π_0$ forget to speak? Model stitching locates different captioning failures in $π_0$ and $π_{0.5}$<br><a href='http://arxiv.org/pdf/2612.47722'>论文</a></td><td>论文针对VLM微调为VLA后语言输出丧失的问题，比较π0、π0-FAST和π0.5，追问语言能力损失发生在网络何处。作者以PaliGemma为固定读取器做功能diffing，将后代模型输出层换入并对中间隐状态做线性映射，再用预注册COCO测试探测图像内容。结果发现π0的输出层仍能从PaliGemma隐状态生成caption，但其图像token的对象内容线性可解码性下降，损失位于读出上游。π0.5则相反，PaliGemma经一次重缩放即可从其中层状态生成caption，但π0.5输出头不再读取PaliGemma状态，损失位于头部和提示。◆提出模型缝合与功能diffing的损失定位策略，能区分上游表征损失和头部/提示损失。◆通过预注册COCO探测并证明稀疏crosscoder特征计数无法作出该区分，表明损失归因独立于训练选择。</td></tr>
<tr><td>2026-12-29</td><td>What Clean Demonstrations Cannot Teach: Identifiability, Variance, and Contact Stability in Source-Only Bimanual Manipulation<br><a href='http://arxiv.org/pdf/2612.47340'>论文</a></td><td>论文针对仅用干净白桌示范训练的VLA流策略在未见纹理、耦合光照、3D杂乱和支撑高度变化下退化的问题，提出保持VLM架构不变的源域双机械臂流与控制框架HY-VLA-Geo，并剖析可识别性、条件方差与接触稳定性失败。
◆ 引入训练时度量3D损失与最小扰动立体支撑高度迁移，缓解高度不敏感和立体视差缺失。
◆ 采用10步Euler轨迹蒸馏，跨桌面外观和已验证3D杂乱提升轨迹鲁棒性。
◆ 设计共享噪声跨chunk对齐，抑制重叠块独立采样造成的接缝差异。
◆ 提出事件触发预接触horizon切换，降低跟踪偏差对预接触误差协方差的二次影响。
在RoboTwin 2.0 Clean2Random的50任务、2500共享目标状态且无目标域示范设置下，成功率由66.40%升至79.08%（+12.68 pp，42/50任务提升），采样轨迹占全部300状态结果方差的43.1%、历史匹配分叉的73.6%。</td></tr>
<tr><td>2026-12-29</td><td>WoRV-0: Native Robot Control with Memory and Reasoning from Simulated Demonstrations<br><a href='http://arxiv.org/pdf/2612.47164'>论文</a> | <a href='https://worv-ai.github.io/worv-0'>代码</a></td><td>WoRV-0提出一个紧凑9B视觉语言模型，在仿真演示中联合学习记忆、推理与机器人控制，弥补开放权重机器人控制VLM在RoboMME上仅2.6%至18.5%的零样本差距。
◆ 构建数据引擎，记录专家在演示中的观察、记忆与决策，为记忆、推理和行动三种能力提供统一监督。
◆ 提出Adaptive Keypose文本动作表示，明确“如何移动”和“何时请求反馈”，让模型通过原生文本接口控制机器人。
◆ 以26K仿真演示和401个H200 GPU小时训练单一检查点，实现RoboMME 93.1%、Mind2Act World Clean验证集33.8和LIBERO-PRO 71.5%成功率。
相比PEAR，其机器人训练GPU小时约为1/82，LIBERO-PRO单回合模型时间约为1/84，展示高训练与推理效率。
模型权重、代码和数据已开源，支持复现与后续研究。</td></tr>
<tr><td>2026-12-29</td><td>RoboX: Scaffolding End-to-End Training for Robot Manipulation Agents<br><a href='http://arxiv.org/pdf/2612.46910'>论文</a></td><td>RoboX是面向机器人操作智能体端到端强化学习设计的脚手架，核心是将感知到动作的决策保留在单一可训练VLM中。
◆ 提出面向RL的机器人操作脚手架，避免将关键决策外置给专家模型或运动原语。
◆ 融合闭环规划、批处理几何工具与反馈驱动技能，改善RL冷启动和rollout效率。
◆ 设计交接对齐的分段机制，支持长轨迹训练并保持端到端可学习性。
◆ 在四个仿真器和真实机器人上显著提升零样本成功率，分别由75.8%升至90.0%、由60.0%升至88.0%。
与Claude Code相比，RoboX的端到端RL在分布内和未见类别任务上分别带来21.6和7.4个百分点增益，而后者仅为8.5和2.9个百分点。</td></tr>
<tr><td>2026-12-29</td><td>DuoRUA: Full-Duplex Human-Robot Interaction While Acting<br><a href='http://arxiv.org/pdf/2612.46803'>论文</a></td><td>论文提出DuoRUA，一种让机器人在行动中主动预告下一步、同时听取并响应用户异议的全双工机器人使用代理。
◆ 口、耳、手共享同一时钟和由视觉语言模型编写的步骤议程，每个步骤带独立版本与不可返回点。
◆ 机器人一确定下一步就说出，边说话边移动边听，并只修改用户回答所指的步骤。
◆ 引入全双工监听机制，使用户在机器人说话时插话也能及时改变正在执行的选择。
实验显示，错误首选后主动预告将按时成功率从44.0%提至67.8%，接近完美听觉，且说话时关麦损失46.1点、仅在步骤间监听无法撤回执行中决策。
◆ 同一交互层使Fast-RUA可中断，120个变更请求中44个按时完成而非1个，并揭示预告收益取决于时间压力与代理速度。</td></tr>
<tr><td>2026-12-29</td><td>Robota-PD: Compressing Reasoning and Accelerating Training in Robot-Use Agents via Privileged Distillation<br><a href='http://arxiv.org/pdf/2612.46308'>论文</a></td><td>Robota-PD提出一种在纯强化学习中运行的特权蒸馏方法，用于同时压缩机器人使用智能体的推理链并降低训练成本。其核心机制是让学生与冻结教师从同一VLM家族和同一状态出发，教师凭更高推理努力或仿真真值提供特权，并仅通过奖励与优势影响学生。
◆Robota-PD-Fast通过特权蒸馏缩短现有智能体推理，低推理努力下LIBERO成功率由13.3%升至46.3%，零样本RoboDojo由17.7%升至29.3%，每轮思考token减少2.5-2.7倍。
◆Robota-PD-Lite借助显式感知harness从RGB训练新智能体，LIBERO三套达72.7%仅用4k+ GPU小时，四套达71.3%仅用6k+，显著低于PEAR的13k+和20k+训练成本。
此外，它还将PEAR在真实图像上的3D定位误差从3.30降至2.85厘米，并保持基座模型的通用能力。</td></tr>
</tbody>
</table>
</div>

<div align='right'><a href='#top'>↑ 返回顶部</a></div>

<h2 id='robot-visual-semantic-recognition'>Robot Visual Semantic Recognition</h2>

<div class="table-container">
<table>
<thead><tr><th>日期</th><th>标题</th><th>摘要</th></tr></thead>
<tbody>
<tr><td>2026-12-30</td><td>RVWNet: Range-View Wavelet Networks for LiDAR Semantic Segmentation<br><a href='http://arxiv.org/pdf/2612.47798'>论文</a></td><td>针对距离图像观测覆盖不均和轴向拓扑差异导致的多尺度特征聚合不可靠问题，论文提出RVWNet语义分割框架，以充分挖掘距离图像观测与空间结构。  
◆ 提出显式占用编码，表示距离图像单元的有效观测并为特征传播提供观测支持约束。  
◆ 设计掩码感知小波细化机制，依据局部有效观测比例自适应调节子带更新并约束残差注入位置。  
◆ 构建各向异性小波上下文模块，使多尺度上下文聚合与扫描拓扑对齐并增强跨尺度交互。  
在SemanticKITTI和nuScenes验证集上分别取得70.4%和78.3%的mIoU，优于现有先进方法。  
整体上，RVWNet通过观测有效性建模与小波上下文设计提升了距离图像语义分割的可靠性和竞争力。</td></tr>
<tr><td>2026-12-30</td><td>AppiaDet: A Deployable Drivable Area Detection Network with Interpretable Geometric Feature Transformation and Infusion<br><a href='http://arxiv.org/pdf/2612.47790'>论文</a></td><td>本文提出AppiaDet，一种面向实际部署的单源可行驶区域检测网络，旨在摆脱多源融合对高精度同步、标定和校正的依赖，并兼顾精度与效率。
◆ 设计轻量级无监督单目深度估计分支，并引入可解释的几何特征变换与注入机制，以隐式捕捉平面特性。
◆ 构建Appia-DAD数据集，由轮式双足机器人在多样且具挑战性的环境中采集，用于补充实际部署场景评测。
◆ 在KITTI、Appia-DAD、nuScenes、ORFD和农业越野数据上开展实验，并在Cityscapes上零样本评估，验证其检测与多类语义分割优势。
与现有先进方法比较及目标导向导航实验表明，AppiaDet具有更高计算效率和实际应用潜力。
整体贡献在于提出可部署的单源检测范式、可解释几何特征利用方式及面向机器人场景的数据集。</td></tr>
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
</tbody>
</table>
</div>

<div align='right'><a href='#top'>↑ 返回顶部</a></div>

<h2 id='robot-vpr'>Robot VPR</h2>

<div class="table-container">
<table>
<thead><tr><th>日期</th><th>标题</th><th>摘要</th></tr></thead>
<tbody>
<tr><td>2026-12-30</td><td>S$^2$VPR: A Universal Framework for UAV Visual Place Recognition through Single to Sequence Inference<br><a href='http://arxiv.org/pdf/2612.48060'>论文</a></td><td>S2VPR提出一种无需额外训练、骨干无关的UAV视觉位置识别通用推理框架，用于缓解视角、外观和尺度变化造成的单图匹配歧义。
◆将单张查询图转换为由重叠裁剪组成的伪序列，并用冻结VPR骨干分别为每个裁剪和地图图像提取描述子。
◆利用裁剪—地图描述子相似度构建测量似然，并以裁剪中心间已知位移定义确定性地面运动，从而在全地图上执行蒙特卡洛定位。
◆框架不依赖特定骨干且无需训练，可即插即用于多种通用VPR模型和地图配置。
实验在11个通用VPR骨干上平均R@1分别提升20.58和10.41个百分点，单地图尺度下超过多尺度单图检索11.37和6.26点，同时地图存储分别减少92.86%和70.65%。</td></tr>
<tr><td>2026-12-30</td><td>From Events to Places: Learning to Localize with Events in RGB Maps<br><a href='http://arxiv.org/pdf/2612.47977'>论文</a></td><td>本文提出首个由位置监督块匹配驱动的共享模板聚合方法，用于事件查询在RGB地图中的跨模态视觉位置识别。

◆ 用位置标签训练局部特征，使其偏好能区分地点的跨模态匹配。
◆ 引导共享模板在事件与RGB模态中独立选择并池化内容，从而支持事件查询检索预计算RGB地图。
◆ 设计局部重排序器，利用事件-RGB对应关系区分聚合内容相似的候选。
◆ 建立覆盖Brisbane、ViViD++和NSA​​VP十二种查询条件及留出路线评测的基准。
结合重排序后，系统在Brisbane和NSAVP上较适配SelaVPR++的R@1分别提升13.64和17.01个百分点，在ViViD++上较适配Pair-VPR提升32.01个百分点。</td></tr>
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
<tr><td><a href='https://github.com/hku-mars/FAST_LIO'>FAST_LIO</a></td><td>5537</td><td>A computationally efficient and robust LiDAR-inert</td></tr>
<tr><td><a href='https://github.com/hku-mars/FAST-LIVO2'>FAST-LIVO2</a></td><td>5019</td><td>FAST-LIVO2: Fast, Direct LiDAR-Inertial-Visual Odo</td></tr>
<tr><td><a href='https://github.com/hku-mars/r3live'>r3live</a></td><td>2502</td><td>A Robust, Real-time, RGB-colored, LiDAR-Inertial-V</td></tr>
<tr><td><a href='https://github.com/hku-mars/FAST-LIVO'>FAST-LIVO</a></td><td>1667</td><td>A Fast and Tightly-coupled Sparse-Direct LiDAR-Ine</td></tr>
<tr><td><a href='https://github.com/hku-mars/loam_livox'>loam_livox</a></td><td>1635</td><td>A robust LiDAR Odometry and Mapping (LOAM) package</td></tr>
<tr><td><a href='https://github.com/hku-mars/LiDAR_IMU_Init'>LiDAR_IMU_Init</a></td><td>1571</td><td>[IROS2022] Robust Real-time LiDAR-inertial Initial</td></tr>
<tr><td><a href='https://github.com/hku-mars/Point-LIO'>Point-LIO</a></td><td>1415</td><td>Point-LIO</td></tr>
<tr><td><a href='https://github.com/hku-mars/livox_camera_calib'>livox_camera_calib</a></td><td>1331</td><td>This repository is used for automatic calibration </td></tr>
<tr><td><a href='https://github.com/hku-mars/FAST-Calib'>FAST-Calib</a></td><td>1178</td><td>A Handy Extrinsic Calibration Tool for LiDAR-camer</td></tr>
<tr><td><a href='https://github.com/hku-mars/SUPER'>SUPER</a></td><td>1155</td><td>SUPER</td></tr>
<tr><td><a href='https://github.com/hku-mars/BALM'>BALM</a></td><td>967</td><td>An efficient and consistent bundle adjustment for </td></tr>
<tr><td><a href='https://github.com/hku-mars/ikd-Tree'>ikd-Tree</a></td><td>822</td><td>This repository provides implementation of an incr</td></tr>
<tr><td><a href='https://github.com/hku-mars/r2live'>r2live</a></td><td>788</td><td>R2LIVE: A Robust, Real-time, LiDAR-Inertial-Visual</td></tr>
<tr><td><a href='https://github.com/hku-mars/STD'>STD</a></td><td>756</td><td>A 3D point cloud descriptor for place recognition</td></tr>
<tr><td><a href='https://github.com/hku-mars/ImMesh'>ImMesh</a></td><td>754</td><td>ImMesh: An Immediate LiDAR Localization and Meshin</td></tr>
<tr><td><a href='https://github.com/hku-mars/VoxelMap'>VoxelMap</a></td><td>743</td><td>一种高效的概率自适应体素映射方法，用于激光雷达里程计，提升定位精度和效率。</td></tr>
<tr><td><a href='https://github.com/hku-mars/Voxel-SLAM'>Voxel-SLAM</a></td><td>719</td><td>Voxel-SLAM</td></tr>
<tr><td><a href='https://github.com/hku-mars/M-detector'>M-detector</a></td><td>693</td><td>M-detector</td></tr>
<tr><td><a href='https://github.com/hku-mars/ROG-Map'>ROG-Map</a></td><td>649</td><td>ROG-Map</td></tr>
<tr><td><a href='https://github.com/hku-mars/mlcc'>mlcc</a></td><td>647</td><td>Fast and Accurate Extrinsic Calibration for Multip</td></tr>
<tr><td><a href='https://github.com/hku-mars/HBA'>HBA</a></td><td>633</td><td>[RAL 2023] A globally consistent LiDAR map optimiz</td></tr>
<tr><td><a href='https://github.com/hku-mars/MARSIM'>MARSIM</a></td><td>611</td><td>MARSIM是一款轻量级、点云逼真的LiDAR无人机模拟器。</td></tr>
<tr><td><a href='https://github.com/hku-mars/IKFoM'>IKFoM</a></td><td>575</td><td>A computationally efficient and convenient toolkit</td></tr>
<tr><td><a href='https://github.com/hku-mars/GS-SDF'>GS-SDF</a></td><td>558</td><td>[IROS 2025] LiDAR-Augmented Gaussian Splatting and</td></tr>
<tr><td><a href='https://github.com/hku-mars/LTAOM'>LTAOM</a></td><td>520</td><td>LTAOM</td></tr>
<tr><td><a href='https://github.com/hku-mars/LIV_handhold_2'>LIV_handhold_2</a></td><td>504</td><td>LIV-Eye: A Low-Cost LiDAR-Inertial-Visual Fusion 3</td></tr>
<tr><td><a href='https://github.com/hku-mars/Swarm-LIO2'>Swarm-LIO2</a></td><td>480</td><td>[T-RO 24] Swarm-LIO2: Decentralized, Efficient LiD</td></tr>
<tr><td><a href='https://github.com/hku-mars/btc_descriptor'>btc_descriptor</a></td><td>383</td><td>btc_descriptor</td></tr>
<tr><td><a href='https://github.com/hku-mars/D-Map'>D-Map</a></td><td>353</td><td>D-Map provides an efficient occupancy mapping appr</td></tr>
<tr><td><a href='https://github.com/hku-mars/DALIO'>DALIO</a></td><td>306</td><td>Degeneracy-Aware, Efficient LiDAR-Inertial Odometr</td></tr>
<tr><td><a href='https://github.com/hku-mars/UMI-3D'>UMI-3D</a></td><td>286</td><td>UMI-3D SLAM and Data Processing Pipeline: https://</td></tr>
<tr><td><a href='https://github.com/hku-mars/M2Mapping'>M2Mapping</a></td><td>275</td><td>[ICRA 2025] Neural Surface Reconstruction and Rend</td></tr>
<tr><td><a href='https://github.com/hku-mars/IPC'>IPC</a></td><td>260</td><td>Integrated Planning and Control for Quadrotor Navi</td></tr>
<tr><td><a href='https://github.com/hku-mars/SLAM-HKU-MaRS-LAB'>SLAM-HKU-MaRS-LAB</a></td><td>247</td><td>In this repository, we present our research works </td></tr>
<tr><td><a href='https://github.com/hku-mars/SUPER-Hardware'>SUPER-Hardware</a></td><td>238</td><td>SUPER-Hardware</td></tr>
<tr><td><a href='https://github.com/hku-mars/BDM'>BDM</a></td><td>238</td><td>Memory-Efficient Boundary Map for Large-Scale Occu</td></tr>
<tr><td><a href='https://github.com/hku-mars/dyn_small_obs_avoidance'>dyn_small_obs_avoidance</a></td><td>231</td><td>dyn_small_obs_avoidance</td></tr>
<tr><td><a href='https://github.com/hku-mars/decentralized_loam'>decentralized_loam</a></td><td>223</td><td>decentralized_loam</td></tr>
<tr><td><a href='https://github.com/hku-mars/LAMM'>LAMM</a></td><td>222</td><td>LAMM</td></tr>
<tr><td><a href='https://github.com/hku-mars/FAST-LIVO-RS'>FAST-LIVO-RS</a></td><td>179</td><td>FAST-LIVO-RS 是一种考虑卷帘快门效应的激光雷达-惯性-视觉里程计系统。</td></tr>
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
<tr><td><a href='https://github.com/ethz-asl/maplab'>maplab</a></td><td>2899</td><td>A Modular and Multi-Modal Mapping Framework</td></tr>
<tr><td><a href='https://github.com/ethz-asl/voxblox'>voxblox</a></td><td>1698</td><td>A library for flexible voxel-based mapping, mainly</td></tr>
<tr><td><a href='https://github.com/ethz-asl/okvis'>okvis</a></td><td>1376</td><td>OKVIS: Open Keyframe-based Visual-Inertial SLAM.</td></tr>
<tr><td><a href='https://github.com/ethz-asl/segmap'>segmap</a></td><td>1096</td><td>A map representation based on 3D segments </td></tr>
<tr><td><a href='https://github.com/ethz-asl/lidar_align'>lidar_align</a></td><td>1073</td><td>A simple method for finding the extrinsic calibrat</td></tr>
<tr><td><a href='https://github.com/ethz-asl/hfnet'>hfnet</a></td><td>889</td><td>From Coarse to Fine: Robust Hierarchical Localizat</td></tr>
<tr><td><a href='https://github.com/ethz-asl/mav_active_3d_planning'>mav_active_3d_planning</a></td><td>716</td><td>Modular framework for online informative path plan</td></tr>
<tr><td><a href='https://github.com/ethz-asl/mav_trajectory_generation'>mav_trajectory_generation</a></td><td>678</td><td>Polynomial trajectory generation and optimization,</td></tr>
<tr><td><a href='https://github.com/ethz-asl/polygon_coverage_planning'>polygon_coverage_planning</a></td><td>672</td><td>Coverage planning in general polygons with holes.</td></tr>
<tr><td><a href='https://github.com/ethz-asl/dynablox'>dynablox</a></td><td>630</td><td>Real-time detection of diverse dynamic objects in </td></tr>
<tr><td><a href='https://github.com/ethz-asl/aerial_mapper'>aerial_mapper</a></td><td>622</td><td>Real-time Dense Point Cloud, Digital Surface Map (</td></tr>
<tr><td><a href='https://github.com/ethz-asl/wavemap'>wavemap</a></td><td>586</td><td>Fast, efficient and accurate multi-resolution, mul</td></tr>
<tr><td><a href='https://github.com/ethz-asl/mav_voxblox_planning'>mav_voxblox_planning</a></td><td>579</td><td>MAV planning tools using voxblox as the map repres</td></tr>
<tr><td><a href='https://github.com/ethz-asl/robust_point_cloud_registration'>robust_point_cloud_registration</a></td><td>571</td><td>Robust Point Cloud Registration Using Iterative Pr</td></tr>
<tr><td><a href='https://github.com/ethz-asl/voxgraph'>voxgraph</a></td><td>556</td><td>Voxblox-based Pose graph optimization</td></tr>
<tr><td><a href='https://github.com/ethz-asl/COIN-LIO'>COIN-LIO</a></td><td>531</td><td>🪙 COIN-LIO: Complementary Intensity-Augmented LiDA</td></tr>
<tr><td><a href='https://github.com/ethz-asl/hand_eye_calibration'>hand_eye_calibration</a></td><td>521</td><td>Python tools to perform time-synchronization and h</td></tr>
<tr><td><a href='https://github.com/ethz-asl/voxblox-plusplus'>voxblox-plusplus</a></td><td>466</td><td>A volumetric object-level semantic mapping framewo</td></tr>
<tr><td><a href='https://github.com/ethz-asl/mav_control_rw'>mav_control_rw</a></td><td>461</td><td>Control strategies for rotary wing Micro Aerial Ve</td></tr>
<tr><td><a href='https://github.com/ethz-asl/nbvplanner'>nbvplanner</a></td><td>455</td><td>A real-time capable exploration and inspection pat</td></tr>
<tr><td><a href='https://github.com/ethz-asl/BIEVR-LIO'>BIEVR-LIO</a></td><td>397</td><td>[RSS 2026] 🦫 BIEVR-LIO: Robust LiDAR-Inertial Odom</td></tr>
<tr><td><a href='https://github.com/ethz-asl/panoptic_mapping'>panoptic_mapping</a></td><td>333</td><td>A flexible submap-based framework towards spatio-t</td></tr>
<tr><td><a href='https://github.com/ethz-asl/vgn'>vgn</a></td><td>314</td><td>Real-time 6 DOF grasp detection in clutter.</td></tr>
<tr><td><a href='https://github.com/ethz-asl/okvis_ros'>okvis_ros</a></td><td>305</td><td>OKVIS: Open Keyframe-based Visual-Inertial SLAM (R</td></tr>
<tr><td><a href='https://github.com/ethz-asl/versavis'>versavis</a></td><td>296</td><td>An Open Versatile Multi-Camera Visual-Inertial Sen</td></tr>
<tr><td><a href='https://github.com/ethz-asl/image_undistort'>image_undistort</a></td><td>278</td><td>A compact package for undistorting images directly</td></tr>
<tr><td><a href='https://github.com/ethz-asl/kitti_to_rosbag'>kitti_to_rosbag</a></td><td>258</td><td>Dataset tools for working with the KITTI dataset r</td></tr>
<tr><td><a href='https://github.com/ethz-asl/laser_slam'>laser_slam</a></td><td>246</td><td>This package provides an end-to-end system to lase</td></tr>
<tr><td><a href='https://github.com/ethz-asl/glocal_exploration'>glocal_exploration</a></td><td>223</td><td>Efficient local and global exploration on submap c</td></tr>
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
<tr><td><a href='https://github.com/ethz-asl/active_grasp'>active_grasp</a></td><td>113</td><td>Closed-loop next-best view planning for grasp dete</td></tr>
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
> 更新于: 2026.12.31
