# 具身智能论文笔记 · VLA 与世界动作模型

**合计 143 篇 · 其中 28 篇精读 · 13 个方向**　|　TKY License　|　[贡献指南](#贡献指南)

机械臂接近目标时，应该回看哪些画面？接下来连续执行几步？如果物体突然移动，怎样及时修正动作？这里按研究问题整理视觉–语言–动作模型（VLA）、世界动作模型（WAM）和机器人控制的相关工作。

- **（精读）** 表示做过专题 PPT 或在合集中专门讲解过。精读包含在合计中。
- **（讨论）** 标记讨论过方法或实验的工作。**（相关参考）** 标记用于背景、方法对照和实验设置的文献。**（已读）** 表示来自原阅读清单、未单独标记精读或讨论的文献。
- **收录范围** 包括读过的文献、讨论过的方法，以及用于实验对照和理论分析的相关工作。每篇只归入一个主方向。论文、预印本和代码指向同一工作时只计一次。
- **链接** 点击英文题名查看原文或研究报告。VTR 链接到公开项目页。作者列出第一作者或署名团队，arXiv 年份按首次提交时间标注。

## 论文分类

精读 28 篇，讨论 83 篇，已读 8 篇，相关参考 24 篇。四类互斥，合计 143 篇。

| 研究方向 | 合计 | 精读 | 核心问题 |
| --- | ---: | ---: | --- |
| [动作分块与执行时域](#动作分块与执行时域) | 21 | 11 | 预测一串动作后，先执行多少步？ |
| [模型轻量化与推理加速](#模型轻量化与推理加速) | 18 | 8 | 一次策略推理中，哪些计算可以省掉？ |
| [执行反馈与速度控制](#执行反馈与速度控制) | 8 | 3 | 动作已经开始执行，怎样应对变化？ |
| [动作生成与实时解码](#动作生成与实时解码) | 12 | 3 | 控制器怎样更快拿到连续可执行的动作？ |
| [世界模型与动作预测](#世界模型与动作预测) | 14 | 1 | 未来画面在训练和执行时各有什么用？ |
| [机器人智能体与技能调度](#机器人智能体与技能调度) | 6 | 1 | 高层规划器何时介入，何时把控制交给技能？ |
| [长时记忆与跨模态学习](#长时记忆与跨模态学习) | 9 | 1 | 策略怎样利用过去的经验和语言指令？ |
| [多帧观测与历史长度](#多帧观测与历史长度) | 12 | 0 | 模型实际读几帧，覆盖多长时间？ |
| [机器人关键帧与事件记忆](#机器人关键帧与事件记忆) | 10 | 0 | 哪些时刻值得写入记忆，决策时又该读哪些？ |
| [视频选帧与信息检索](#视频选帧与信息检索) | 11 | 0 | 在有限预算下，怎样兼顾相关性、覆盖度和多样性？ |
| [触觉感知与双臂操作](#触觉感知与双臂操作) | 10 | 0 | 如何感知接触变化，并协调两只手？ |
| [扩散与流匹配基础](#扩散与流匹配基础) | 8 | 0 | 生成过程中的哪些信号可用于判断预测可靠性？ |
| [评测基准与训练工具](#评测基准与训练工具) | 4 | 0 | 不同实验结果可以直接比较吗？ |
| **合计** | **143** | **28** | |

## 跨方向对照

| 研究问题 | 建议对照阅读 | 关键区别 |
| --- | --- | --- |
| 怎么判断动作块还能执行多久？ | PACE、DVAC、CA³C | 分别看轨迹速度、去噪稳定性和未来状态分歧。 |
| 执行到一半，目标突然移动怎么办？ | VLA-Corrector、VLA-Feedback、Tripwire | 分别在动作队列、单步动作和高层技能三个层级介入。 |
| 加速究竟省了什么？ | LightVLA、Sparse ActionGen、ChunkAct | 分别减少视觉 token、扩散计算和高层规划调用。比较任务总耗时还要考虑控制等待和失败重试。 |
| 训练时能看到未来，部署时还需要预测画面吗？ | Fast-WAM、Efficient-WAM | 对照只保留视频训练监督与执行时仍生成粗略画面两种方案。 |
| 需要多少历史，哪些历史值得保留？ | 4D-VLA、KEMO、CondenseVLA | 分别控制取样位置、事件写入和解码时的历史表示大小。 |
| 感知到接触变化后，双手怎样配合？ | FeelWorld、TouchWorld、Coordi-π | 分别关注接触预测、快速反馈和左右手动作的时序表示。 |

## 动作分块与执行时域

**预测一串动作后，先执行多少步？**

预测时域是策略一次生成的动作步数，执行时域是下次重新规划前实际执行的步数。AAC、AutoHorizon 和 DVAC 分别用动作熵、自注意力和去噪方差估计可执行长度。PACE 只需要输出轨迹，CA³C 则借助世界模型推演多种未来。AnyH 让同一策略支持外部指定的长度。

### 动作分块为何有效（精读） · 隐式集成

[Why Does Action Chunking Improve Behavioral Cloning Performance in Robotic Control?](https://arxiv.org/abs/2608.02547)  
Filippo Lazzati 等 · arXiv 2026 · [项目页](https://action-chunking.github.io)

用延迟观测的单步策略做对照，分离历史依赖和误差累积的影响。分块训练还让同一网络学习多种观测与动作的时间对应关系，形成隐式集成。

### AAC（精读） · 动作熵

[Adaptive Action Chunking at Inference-time for Vision-Language-Action Models](https://arxiv.org/abs/2604.04161)  
Yuanchang Liang 等 · arXiv 2026 · [项目页](https://lance-lot.github.io/adaptive-chunking.github.io/)

估计各个未来位置的动作熵，寻找不确定性明显上升的分界点。只执行分界点前的动作，兼顾运动连贯性和对新观测的响应。

### AutoHorizon（精读） · 动作自注意力

[VLA Knows Its Limits: Adaptive Execution Horizons for Robot Policies](https://arxiv.org/abs/2602.21445)  
Haoxuan Wang 等 · arXiv 2026 · [项目页](https://hatchetproject.github.io/autohorizon/)

分析动作块内各位置对首尾动作的依赖，用自注意力分布的变化估计预测极限，逐块确定下次观测时机。

### Knowing When to Stop（精读） · 跨模态注意力熵

[Knowing When to Stop: Adaptive Action Chunking via Internal Cross-Attention Dynamics in VLAs](https://arxiv.org/abs/2609.00908)  
Runze Xu 等 · arXiv 2026

跟踪动作对观测的交叉注意力。若注意力越来越分散，熵持续处于高位，说明当前观测对后续动作的约束减弱，策略便提前截断。

### DVAC（精读） · 去噪方差

[Denoising Tells When to Replan: Denoising-Variance Adaptive Chunking for Flow-Based Robot Policies](https://arxiv.org/abs/2606.03847)  
Xiangdong Feng 等 · arXiv 2026

在最后几步去噪中，对同一未来位置的干净动作估计计算方差。结合近期方差水平调整阈值，只执行估计稳定的连续前缀。

### PACE（精读） · 速度谷值

[PACE: Phase-Aware Chunk Execution for Robot Policies with Action Chunking](https://arxiv.org/abs/2606.00537)  
Junnan Nie 等 · arXiv 2026

把预测动作转为速度曲线，平滑后寻找显著的低速谷值。在可能发生接触或任务阶段切换的位置重新观测，无需读取模型内部特征。

### CA³C（精读） · 未来状态分歧

[Commit While Futures Agree: Consequence-Aware Adaptive Action Chunking for Robot Manipulation](https://arxiv.org/abs/2610.07949)  
Yuyan Li 等 · arXiv 2026

用相同噪声让世界模型预测多组候选动作的后果，找出未来状态开始分化的时刻。根据共识选执行方案，再用变化点确定执行长度。

### MoH（精读） · 多时域融合

[Mixture of Horizons in Action Chunking](https://arxiv.org/abs/2511.19433)  
Dong Jing 等 · arXiv 2025

共享一个动作网络并行预测不同长度的片段，用门控逐步融合长短期结果。推理时还可检测不同长度预测的分歧，在共识减弱处截断。

### HiPolicy（精读） · 多频率控制

[HiPolicy: Hierarchical Multi-Frequency Action Chunking for Policy Learning](https://arxiv.org/abs/2604.06067)  
Jiyao Zhang 等 · arXiv 2026 · [项目页](https://hipolicy.github.io)

按多个采样频率编码历史观测，同时生成粗粒度和细粒度动作序列。用动作熵决定执行哪组频率，兼顾远距离移动与局部精细控制。

### AnyH（讨论） · 可指定执行长度

[AnyH: One Action-Chunking Policy for Any Execution Horizon](https://arxiv.org/abs/2612.04360)  
Guian Fang 等 · arXiv 2026 · [代码](https://github.com/Enderfga/AnyH)

把执行长度作为策略输入，在若干指定长度上训练动作前缀。部署时可单步生成训练范围内未见过的整数长度，外部调度器可根据延迟和场景速度提出请求。

### SparkVLA（精读） · 子任务终止

[SparkVLA: Stop-Aware Hierarchical VLA with Adaptive Action Chunking for Long-Horizon Manipulation](https://arxiv.org/abs/2608.16172)  
Xunyao Lei 等 · arXiv 2026

让“结束当前子任务”和不同长度的动作前缀共同参与排序。结合子任务起始状态与目标记忆，统一决定继续执行几步或切换任务。

> **延伸问题**　如果速度谷值已接近夹爪闭合，能否在机械臂从快速移动转入精细对齐时就触发重规划？可让固定时域基线与动态策略保持相近的平均执行长度，再比较接触前后的失败率。

### VTR（精读） · 速度趋势

[VTR: Adaptive Action Chunking via Velocity Trends for Robotic Manipulation](https://github.com/VCL-HNU/VTR)  
VCL-HNU · 公开项目

根据预测动作中的速度趋势调整连续执行步数，在运动阶段切换时重新规划。项目提供 DP、π₀ 和 Fast-WAM 的评测实现。

### ACT（相关参考）

[Learning Fine-Grained Bimanual Manipulation with Low-Cost Hardware](https://arxiv.org/abs/2304.13705)  
Tony Z. Zhao 等 · arXiv 2023

用 Transformer 一次预测一段双臂关节动作，并对重叠时刻的预测做时间集成，缓解动作衔接不连续的问题。

### IGAC（讨论）

[How Far Next: Interaction-Guided Adaptive Action Chunking for Vision-Language-Action Policies](https://arxiv.org/abs/2612.16123)  
Ruoyu Wang 等 · arXiv 2026

结合归一化动作熵和运动学信息累计执行代价，并利用交互反馈调整动作块长度。可与 AAC 的熵差分界点对照。

### DUAC（讨论）

[Adaptive Action Horizon Selection via Flow-Field Uncertainty](https://arxiv.org/abs/2611.24178)  
Idan Ben-Ami 等 · arXiv 2026

利用流场散度与雅可比向量积，从一次生成的轨迹估计逐动作不确定性，避免为估计分歧重复采样整块动作。

### DEHP（讨论）

[Dynamic Execution Horizon Prediction for Chunk-based Robot Policies](https://arxiv.org/abs/2606.11408)  
Yuchi Zhao 等 · arXiv 2026

冻结已有的分块策略，用在线强化学习训练轻量分支，让它根据状态预测执行步数。

### BID（讨论）

[Bidirectional Decoding: Improving Action Chunking via Guided Test-Time Sampling](https://arxiv.org/abs/2408.17355)  
Yuejiang Liu 等 · arXiv 2024

每次重新采样多组候选动作，结合过去已执行的动作与原计划，选择既能响应变化又能接续轨迹的候选。

### Legato（讨论）

[Learning Native Continuation for Action Chunking Flow Policies](https://arxiv.org/abs/2602.12978)  
Yufeng Liu 等 · arXiv 2026

训练时把已知动作与噪声按时间位置混合，让流策略在生成新动作时自然接续已确定的动作前缀。

### 抓取运动时序（讨论）

[The Timing of Natural Prehension Movements](https://doi.org/10.1080/00222895.1984.10735319)  
Marc Jeannerod · Journal of Motor Behavior 1984

分析人手接近目标时的减速与手指张合时序。可用来提出机器人重规划假设，仍需在机器人轨迹上单独检验。

### 动作分块理论（相关参考）

[Action Chunking and Data Augmentation Yield Exponential Improvements in Behavior Cloning for Continuous Spaces](https://proceedings.iclr.cc/paper_files/paper/2026/hash/cd96cb9a239c37b39dbf34f3f5a4c56f-Abstract-Conference.html)  
Thomas T. Zhang 等 · ICLR 2026

在连续空间中分析动作分块和专家数据增强如何改变行为克隆的误差累积，理论保证取决于文中假设。

### EWMA（相关参考）

[Control Chart Tests Based on Geometric Moving Averages](https://doi.org/10.1080/00401706.1959.10489860)  
S. W. Roberts · Technometrics 1959

用指数衰减权重构造移动平均控制图。应用于速度趋势时，需权衡抑制瞬时波动与检测阶段切换的延迟。

[返回论文分类](#论文分类)

## 模型轻量化与推理加速

**一次策略推理中，哪些计算可以省掉？**

LightVLA、ADP、TIES、SCOPE 和 TEAM-VLA 选择或合并视觉 token。Eco-VLA 直接裁剪网络通道，Sparse ActionGen 复用去噪计算，SP-VLA 还会减少大模型调用。比较这些方法时，要分别看参数量、计算量和实测延迟。

### 高效 VLA 综述（已读） · 模型、训练与数据

[A Survey on Efficient Vision-Language-Action Models](https://arxiv.org/abs/2510.24795)  
Zhaoshu Yu 等 · arXiv 2025 · [项目页](https://evla-survey.github.io/)

从模型设计、训练和数据采集三个环节梳理效率问题。可据此区分部署时节省算力、训练时节约资源，以及降低机器人示范采集成本这三类目标。

### LightVLA（精读） · 可微视觉剪枝

[The Better You Learn, The Smarter You Prune: Towards Efficient Vision-Language-Action Models via Differentiable Token Pruning](https://arxiv.org/abs/2509.12594)  
Titong Jiang 等 · arXiv 2025 · [项目页](https://liauto-research.github.io/LightVLA/)

在视觉特征进入语言模型前，用动态查询给视觉 token 打分。借助 Gumbel-Softmax 让离散选择参与反向传播，由动作任务的训练目标决定保留哪些信息。

### ADP（精读） · 动作感知剪枝

[Action-Aware Dynamic Pruning for Efficient Vision-Language-Action Manipulation](https://arxiv.org/abs/2509.22093)  
Xiaohuan Pei 等 · ICLR 2026 · [项目页](https://chen7086.github.io/VLA-ADP/)

文本指导保留哪些视觉 token，近期动作轨迹决定保留多少。粗略移动时可多剪，精细操作时保留更多视觉细节。

### TIES（精读） · 层间排名一致性

[Beyond Attention Magnitude: Leveraging Inter-layer Rank Consistency for Efficient Vision-Language-Action Models](https://arxiv.org/abs/2603.24941)  
Peiju Liu 等 · arXiv 2026 · [合集 PPT](paper/Beyond%20Attention%20%20SPVLA.pptx)

观察到某些任务中高注意力区域会误导策略。用 Kendall τ 衡量不同层对视觉 token 排名的一致性，据此调节对高注意力筛选的依赖程度。

### SCOPE（精读） · 显著性与覆盖度

[SCOPE: Saliency-Coverage Oriented Token Pruning for Efficient Multimodel LLMs](https://arxiv.org/abs/2510.24214)  
Jinhong Deng 等 · NeurIPS 2025 · [代码](https://github.com/kinredon/SCOPE)

每次选择视觉 token 时，同时考虑显著性和新增的语义覆盖，减少重复选中相似区域的情况。原文在多模态理解任务上验证，迁移到机器人控制仍需评估。

### TEAM-VLA（精读） · 邻域扩展与合并

[Token Expand-Merge: Training-Free Token Compression for Vision-Language-Action Models](https://arxiv.org/abs/2512.09927)  
Yifan Ye 等 · IEEE RA-L 2026 · [代码](https://github.com/Jasper-aaa/TEAM-VLA)

先在注意力热点附近补入上下文，避免遗漏目标边缘和周边物体。再在深层根据动作相关性合并冗余 token，整个过程无需重新训练。

### Eco-VLA（精读） · 动态通道剪枝

[Environment-Aware Adaptive Pruning with Interleaved Inference Orchestration for Vision-Language-Action Models](https://arxiv.org/abs/2602.00780)  
Yuting Huang 等 · ICML 2026

根据相邻观测的变化决定何时更新通道剪枝方案，结合历史激活稳定重要性估计。让剪枝计算与动作生成并行，减少更新方案带来的等待。

### Sparse ActionGen（精读） · 去噪计算复用

[Sparse ActionGen: Accelerating Diffusion Policy with Real-time Pruning](https://arxiv.org/abs/2601.12894)  
Kangye Ji 等 · ICML 2026 · [项目页](https://sparse-actiongen.github.io)

用当前观测预测本轮扩散采样中哪些计算可以跳过，再跨去噪步和网络块复用缓存的激活。计算预算随机器人和环境的交互变化。

### EfficientVLA（已读） · 多环节压缩

[EfficientVLA: Training-Free Acceleration and Compression for Vision-Language-Action Models](https://arxiv.org/abs/2506.10100)  
Yantai Yang 等 · NeurIPS 2025

移除输入与输出高度相似的语言模型层，筛选与任务相关且彼此互补的视觉 token，并缓存扩散动作头的中间特征，同时处理三处冗余。

### SP-VLA（精读） · 模型调度

[SP-VLA: A Joint Model Scheduling and Token Pruning Approach for VLA Model Acceleration](https://arxiv.org/abs/2506.12723)  
Ye Li 等 · ICLR 2026 · [代码](https://github.com/ChildTang/SP-VLA) · [合集 PPT](paper/Beyond%20Attention%20%20SPVLA.pptx)

关键操作交给完整 VLA，规律运动由轻量生成器根据近期动作外推。调用 VLA 时再结合空间轮廓和语义重要性筛选视觉 token。

> **延伸问题**　换场景后，层间排名一致性还能判断注意力是否可靠吗？可以对照沿用原校准值和在新场景重新校准两种设置。

### LoRA（相关参考）

[LoRA: Low-Rank Adaptation of Large Language Models](https://arxiv.org/abs/2106.09685)  
Edward J. Hu 等 · arXiv 2021

冻结原始权重，只学习低秩增量矩阵，减少微调时需要更新的参数。部署延迟需另行测量。

### π₀ 的 LoRA 微调对照（讨论）

[On the Efficiency of LoRA Fine-Tuning for Vision-Language-Action Models in Industrial Robotic Manipulation](https://arxiv.org/abs/2607.10172)  
Finn Ferchau 等 · arXiv 2026

在精密装配任务中对比不同秩、适配位置和冻结策略。结果提示视觉编码器的适配能力也会影响精度。

### 动态卷积分解 DCD（相关参考）

[Revisiting Dynamic Convolution via Matrix Decomposition](https://arxiv.org/abs/2103.08756)  
Yunsheng Li 等 · arXiv 2021

用低维动态通道融合实现输入相关的卷积，减少多组完整卷积核带来的存储与优化负担。

### VLA-Cache（相关参考）

[VLA-Cache: Efficient Vision-Language-Action Manipulation via Adaptive Token Caching](https://arxiv.org/abs/2502.02175)  
Siyu Xu 等 · arXiv 2025

复用相邻帧中静态图像区域的键值缓存，再排除对任务重要的区域，以免旧特征影响当前控制。

### VLA-Pruner（相关参考）

[Bridging the Semantic-Action Gap in Visual Token Pruning for Efficient VLA Inference](https://arxiv.org/abs/2511.16449)  
Ziyan Liu 等 · arXiv 2025

把预填充阶段的语义相关性和历史动作注意力结合起来，在当前动作解码前估计视觉 token 的重要性。

### AWARE（讨论）

[AWARE: Action-Entropy-Weighted and Attention-Guided Retrieval of Observation Evidence for Vision-Language-Action Models](https://arxiv.org/abs/2602.18020)  
Jiabing Yang 等 · arXiv 2026

按层估计不同动作元素的熵，为高不确定性元素补充与指令相关的视觉证据。这里调整的是证据注入，和挑选整张历史帧有区别。

### SmolVLA（相关参考）

[SmolVLA: A Vision-Language-Action Model for Affordable and Efficient Robotics](https://arxiv.org/abs/2506.01844)  
Mustafa Shukor 等 · arXiv 2025

以紧凑视觉语言骨干和动作专家降低资源需求，并通过异步推理减少机器人等待。

### OpenVLA-OFT（相关参考）

[Fine-Tuning Vision-Language-Action Models: Optimizing Speed and Success](https://arxiv.org/abs/2502.19645)  
Moo Jin Kim 等 · arXiv 2025

联合研究并行解码、连续动作表示和动作分块的影响，比较微调后的控制成功率与运行速度。

[返回论文分类](#论文分类)

## 执行反馈与速度控制

**动作已经开始执行，怎样应对变化？**

SGAC 复核动作队列，VLA-Corrector 监测实际视觉变化，VLA-Feedback 在每一步执行前修正动作。FreeSpeed 另行调节机器人的运动速度，评价时要将运动速度和推理速度分开。

### SGAC（精读） · 动作队列更新

[Improving Generative Behavior Cloning via Self-Guidance and Adaptive Chunking](https://arxiv.org/abs/2510.12392)  
Junhyuk So 等 · arXiv 2025 · [代码](https://github.com/junhyukso/SGAC)

用历史观测做自引导，提高生成动作的一致性。执行时比较新预测与队列中的动作，二者接近就沿用原计划，差异明显时更新队列。

### VLA-Corrector（精读） · 视觉偏差触发

[VLA-Corrector: Lightweight Detect-and-Correct Inference for Adaptive Action Horizon](https://arxiv.org/abs/2607.01804)  
Yi Pan 等 · arXiv 2026 · [代码](https://github.com/ZJU-OmniAI/vla-corrector)

轻量监测器持续比较预期与实际视觉特征的变化。偏差持续时丢弃未执行的动作，再利用偏差产生的梯度引导新动作，主动修正轨迹。

### VLA-Feedback（精读） · 逐步反馈去噪

[Catch Me If You Can: Real-Time Feedback Denoising for Responsive VLAs](https://arxiv.org/abs/2609.21022)  
Yiheng Ji 等 · arXiv 2026 · [项目页](https://vla-feedback.github.io)

低频扩散规划器先生成接近完成的动作块，把最后一步去噪留给高频反馈模块。每个动作执行前都能结合最新图像做小幅修正。

### FreeSpeed（已读） · 轨迹变速

[FreeSpeed: Training-Free Speed Control for Generative Robot Policies](https://arxiv.org/abs/2610.05734)  
Yuxuan Hu 等 · arXiv 2026 · [项目页](https://yuxuanhu9.github.io/FreeSpeed/)

按目标速度重采样动作块，再根据相邻动作的方向变化调节步长。方向变化剧烈的阶段更保守，平稳阶段则更接近期望速度。

### VLA-FAIL（讨论）

[VLA-FAIL: Efficient Task Failure Detection for Finetuned Vision-Language-Action Models](https://arxiv.org/abs/2606.21386)  
Florian Seligmann 等 · arXiv 2026

联合检测末层特征偏离训练分布的程度，以及相邻动作块在重叠区间是否一致，用于在线发现任务失败。

### SEER（讨论）

[SEER: State-Estimated Event-Triggered Replanning for Frozen Robot Foundation Models](https://arxiv.org/abs/2612.09158)  
Jiaqian Zhu 等 · arXiv 2026

跟踪物体状态估计，以物理变化触发重新规划，减少固定频率反复调用冻结策略的开销。

### Kairos（讨论）

[Kairos: A Scalable Serving System for Physical AI](https://arxiv.org/abs/2605.11381)  
Yinwei Dai 等 · arXiv 2026

把动作生成和执行视为一个连续过程，调度多台机器人的模型请求，优化从任务开始到完成的总时间。

### FACT（讨论）

[FACT: Failure-Aware Causal Training for World-Action Models](https://arxiv.org/abs/2608.10232)  
Quanquan Peng 等 · arXiv 2026

利用失败轨迹训练世界动作模型，学习错误动作会产生怎样的画面和任务进度变化，为候选动作选择提供依据。

[返回论文分类](#论文分类)

## 动作生成与实时解码

**控制器怎样更快拿到连续可执行的动作？**

名字相近的三篇工作解决了不同问题。FLASH Policy 用多项式表示连续轨迹，FlashVLA 并行推进不同动作块的去噪，Realtime-VLA FLASH 让小模型起草动作、主模型并行验证。评估时需区分首次输出的等待时间和持续运行时的更新频率。

### FLASH Policy（已读） · 连续轨迹表示

[FLASH: Efficient Visuomotor Policy via Sparse Sampling](https://arxiv.org/abs/2605.15492)  
Jiaqi Bai 等 · arXiv 2026 · [项目页](https://b1ue-jay.github.io/FLASH)

用稀疏采样的示范拟合勒让德多项式轨迹，以历史系数初始化流匹配，支持单步生成。还可直接对多项式求导，为底层控制器提供速度前馈。

### IMLE-VLA（精读） · 单步生成

[IMLE-VLA: Fast Single-Step Action Generation for Vision-Language-Action Policies](https://arxiv.org/abs/2609.10915)  
Kian Hosseinkhani 等 · arXiv 2026 · [项目页](https://kianhk6.github.io/IMLE-VLA/)

用条件隐式最大似然估计训练动作头，让生成样本覆盖多种可行动作。部署时一次前向计算即可生成动作，省去迭代采样。

### FlashVLA（精读） · 流式解码

[FlashVLA: Streaming Action Decoding for Fast and Asynchronous VLA Inference](https://arxiv.org/abs/2608.27384)  
Zekai Li 等 · arXiv 2026 · [代码](https://github.com/z-lab/flashvla)

在缓冲区内同时推进多个噪声程度不同的动作块，用块间因果注意力维持连续性。预热后，每轮推理都能交付一个可执行动作块。

### Realtime-VLA FLASH（精读） · 草稿并行验证

[Realtime-VLA FLASH: Speculative Inference Framework for Diffusion-based VLAs](https://arxiv.org/abs/2605.13778)  
Jiahui Niu 等 · arXiv 2026 · [项目页](https://dexmal.github.io/realtime-vla-flash/)

轻量模型起草动作块，主模型在多个去噪时刻并行验证，接受各分支都认可的前缀。遇到夹爪切换或验证失败时退回完整推理。

### Diffusion Policy（讨论）

[Diffusion Policy: Visuomotor Policy Learning via Action Diffusion](https://arxiv.org/abs/2303.04137)  
Cheng Chi 等 · arXiv 2023 · [代码](https://github.com/real-stanford/diffusion_policy)

给定视觉观测，通过迭代去噪产生连续动作序列，并以滚动时域执行。研究历史输入时需区分观测窗口、预测长度和实际执行长度。

### A2A（讨论）

[Action-to-Action Flow Matching](https://arxiv.org/abs/2602.07322)  
Jindou Jia 等 · arXiv 2026

把近期本体动作序列编码为流匹配的起点，利用前后动作的连续性缩短从初始状态到目标动作的生成路径。

### Consistency Policy（讨论）

[Consistency Policy: Accelerated Visuomotor Policies via Consistency Distillation](https://arxiv.org/abs/2405.07503)  
Aaditya Prasad 等 · arXiv 2024

从多步扩散策略蒸馏出一致性模型，用较少的推理步骤生成动作。AnyH 将它作为可变执行长度的一种基础策略。

### FlowPolicy（讨论）

[FlowPolicy: Enabling Fast and Robust 3D Flow-based Policy via Consistency Flow Matching for Robot Manipulation](https://arxiv.org/abs/2412.04987)  
Qinglun Zhang 等 · arXiv 2024

以三维观测为条件，通过一致性流匹配学习快速动作生成，减少部署阶段迭代求解的开销。

### RTC（讨论）

[Real-Time Execution of Action Chunking Flow Policies](https://arxiv.org/abs/2506.07339)  
Kevin Black 等 · arXiv 2025

用已经进入执行队列的动作约束下一块的生成，使机器人在等待新预测时仍能运动，并减小块间跳变。

### ARP（讨论）

[Asynchronous Reasoning and Control for Efficient Robot Manipulation](https://arxiv.org/abs/2611.05155)  
Sombit Dey 等 · arXiv 2026

低频视觉语言模型更新语义缓存，高频动作专家结合最新画面和已有缓存持续控制。训练时考虑语义信息的延迟。

### Diffuser（讨论）

[Planning with Diffusion for Flexible Behavior Synthesis](https://arxiv.org/abs/2205.09991)  
Michael Janner 等 · arXiv 2022

把整条轨迹作为去噪对象，可通过目标和约束引导规划。与只预测短期动作序列的控制策略可对照阅读。

### Streaming Flow Policy（相关参考）

[Streaming Flow Policy: Simplifying diffusion/flow-matching policies by treating action trajectories as flow trajectories](https://arxiv.org/abs/2505.21851)  
Sunshine Jiang 等 · arXiv 2025

把动作轨迹直接建模为流轨迹，让控制与流的演化同步进行，缩短新观测进入动作生成的等待时间。

[返回论文分类](#论文分类)

## 世界模型与动作预测

**未来画面在训练和执行时各有什么用？**

Fast-WAM 和 Efficient-WAM 都希望保留视频预测对控制的帮助。前者只在训练时联合学习视频预测，后者在执行时也保留低成本的未来预测。比较两者时，可分别检查视频监督对训练的贡献、部署延迟和控制成功率。

### VLA 世界模型综述（已读） · 世界模型的角色

[Towards Generalist Embodied AI: A Survey on World Models for VLA Agents](https://www.techrxiv.org/users/1019104/articles/1379248-towards-generalist-embodied-ai-a-survey-on-world-models-for-vla-agents)  
Wentao Tan 等 · TechRxiv 2026 · [资源库](https://github.com/FutureTwT/awesome-world-models-for-vla-agents)

按用途区分未来规划、联合预测动作与画面、合成训练数据和构造可交互环境。综述还讨论了物理一致性、长时程预测与失败建模等难点。

### Fast-WAM（讨论） · 训练时联合预测

[Fast-WAM: Do World Action Models Need Test-time Future Imagination?](https://arxiv.org/abs/2603.16666)  
Tianyuan Yuan 等 · arXiv 2026 · [项目页](https://yuantianyuan01.github.io/FastWAM/)

通过对照实验拆开视频联合训练和部署时生成未来画面两项因素。在文中测试的设置下，去掉视频联合训练的影响更大，部署时可直接预测动作。

### Efficient-WAM（精读） · 低成本未来预测

[Efficient-WAM: A 1B-Parameter World-Action Model with Low-Cost Future Imagination](https://arxiv.org/abs/2606.10040)  
Jiajun Li 等 · arXiv 2026 · [项目页](https://efficientwam.github.io/)

使用小型视频专家和稀疏视频表示，给视频分支分配比动作分支更少的去噪步。保留粗略未来画面提供的控制线索，降低视频生成开销。

### DINO-WM（讨论）

[DINO-WM: World Models on Pre-trained Visual Features enable Zero-shot Planning](https://arxiv.org/abs/2411.04983)  
Gaoyue Zhou 等 · arXiv 2024

在预训练视觉特征空间学习动作条件动力学，测试时搜索能让预测状态接近目标图像特征的动作序列。

### V-JEPA 2（讨论）

[V-JEPA 2: Self-Supervised Video Models Enable Understanding, Prediction and Planning](https://arxiv.org/abs/2506.09985)  
Mido Assran 等 · arXiv 2025

通过预测缺失的视频表征学习时空结构。动作条件版本可在潜空间评估候选动作，与生成像素级未来视频的路线形成对照。

### LeWAM（讨论）

[Diffusion-Steering-Based MPC with a JEPA World Action Model](https://arxiv.org/abs/2610.12407)  
Shashank Hegde 等 · arXiv 2026

在共享潜空间学习正向、反向、逆动力学和策略预测，再用潜在动力学指导动作规划，无需先还原未来画面。

### JEPA-WAM（讨论）

[JEPA-WAM: Learning Vision-Language-Action Policies with Joint-Embedding World Modeling](https://arxiv.org/abs/2608.09381)  
Yihan Lin 等 · arXiv 2026

在预训练视觉表征空间联合学习当前与未来状态的关系及连续动作生成，让预测未来的训练信号直接参与策略学习。

### UWM（讨论）

[Unified World Models: Coupling Video and Action Diffusion for Pretraining on Large Robotic Datasets](https://arxiv.org/abs/2504.02792)  
Chuning Zhu 等 · arXiv 2025

在统一扩散模型中联合处理未来视频与机器人动作，通过改变条件和预测目标支持多种动力学与控制任务。

### Cosmos Policy（讨论）

[Cosmos Policy: Fine-Tuning Video Models for Visuomotor Control and Planning](https://arxiv.org/abs/2601.16163)  
Moo Jin Kim 等 · arXiv 2026

把视频生成模型微调为机器人策略，将动作和未来状态纳入预测过程，并利用未来结果辅助规划。

### DreamZero（讨论）

[World Action Models are Zero-shot Policies](https://arxiv.org/abs/2602.15922)  
Seonghyeon Ye 等 · arXiv 2026

利用视频模型的动态先验，联合生成动作和未来视频，研究机器人对新任务和环境的零样本泛化。

### PhysVAM（讨论）

[PhysVAM: Physics-oriented Future Value Action Model for Dynamic Object Manipulation](https://arxiv.org/abs/2611.26105)  
Yuxiang Yang 等 · arXiv 2026

根据历史和当前观测预测未来交互对任务进度的价值，用任务进展度量为动态物体操作提供前瞻信息。

### WorldVLA（相关参考）

[WorldVLA: Towards Autoregressive Action World Model](https://arxiv.org/abs/2506.21539)  
Jun Cen 等 · arXiv 2025

将图像和动作的理解与生成纳入同一自回归模型，让策略学习与环境动态预测共享表示。

### SUAVE（相关参考）

[SUAVE: Unified Video-Action Models via Masked Diffusion](https://arxiv.org/abs/2610.04009)  
Rhythm Syed 等 · arXiv 2026

统一表示语言、视频和动作的离散 token，使用掩码扩散补全缺失部分，通过切换掩码支持不同预测任务。

### τ₀-WM（相关参考）

[τ₀-WM: A Unified Video-Action World Model for Robotic Manipulation](https://arxiv.org/abs/2606.01027)  
Pengfei Zhou 等 · arXiv 2026

在视频扩散骨干上联合实现策略学习、视频预测与动作评估，将动作生成和后果比较放入同一模型。

[返回论文分类](#论文分类)

## 机器人智能体与技能调度

**高层规划器何时介入，何时把控制交给技能？**

ChunkAct 合并可连续执行的技能，RA-RT 让规划和执行重叠，Tripwire 为外界干扰设置中断。这里的分块单位是技能或工具调用，和低层策略逐步输出的关节或末端动作分属两个层级。

### Astranomy（精读） · 控制角色对比

[Astranomy: An empirical study of GPT-6 Astra as a native robot policy](https://research.nvidia.com/labs/srl/projects/astranomy/)  
Jenai Xuning Yang 等 · CoRL 2026 LBR

比较通用模型直接出动作、在持久上下文中闭环决策、监督专用机器人策略三种方式。报告同时考察成功率、延迟和 token 开销，展示持续推理的收益与代价。评测在推理时暂停仿真，结果无法直接说明策略在持续变化的场景中能否及时反应。

### ChunkAct（讨论） · 高层技能分块

[ChunkAct: Action Chunking for Agentic Robotics](https://arxiv.org/abs/2610.18874)  
Bingxin Xu 等 · arXiv 2026

离线把记忆中的常用流程整理成可调用的技能链，一次规划即可连续执行多个原语，失败时交还控制权。节省的是高层推理调用和上下文开销。

### RA-RT（已读） · 异步技能调度

[RA-RT: Robot Agents in Real Time via Learned Asynchronous Skill Scheduling](https://arxiv.org/abs/2611.40946)  
Chi Zhang 等 · arXiv 2026 · [项目页](https://research.beingbeyond.com/ra-rt)

执行当前技能时，规划器可提前安排后续技能、等待新观测或根据中间反馈调整。通过对齐推理延迟的模仿训练，让小型规划器学习何时做决定。

### Tripwire（已读） · 事件驱动中断

[Tripwire: Robot Agents that Program Their Own Interrupts under Human Disturbance](https://arxiv.org/abs/2611.27182)  
Sunli Chen 等 · arXiv 2026

智能体在调用底层策略时编写轻量监测程序。人员靠近或目标被移动等事件满足中断条件时，程序暂停策略并报告原因，让智能体重新决策。

> **延伸问题**　当 VLA 负责高频控制、通用模型负责规划和纠错时，哪些历史信息值得保留？可以同时记录介入次数、响应时间、每回合成本和任务成功率。

### Cracking Mobile Manipulation（讨论）

[Cracking Mobile Manipulation: From Failure Diagnosis to Agentic Robot System](https://arxiv.org/abs/2610.19600)  
Zixuan Wang 等 · arXiv 2026

从失败原因出发，为固定的子任务策略加入示范引导规划、视觉记忆、底盘调整和末端局部修正。

### MemER（讨论）

[MemER: Scaling Up Memory for Robot Control via Experience Retrieval](https://arxiv.org/abs/2510.20328)  
Ajay Sridhar 等 · arXiv 2025

高层策略从过往经历中检索和跟踪关键帧，结合当前观察生成下一条文字指令，再交给底层策略执行。

[返回论文分类](#论文分类)

## 长时记忆与跨模态学习

**策略怎样利用过去的经验和语言指令？**

RoboTTT 将历史压缩进会更新的权重，LA4VLA 单独训练语言与动作的对应关系，VG-LAW 让语言直接调节视觉特征提取。三者分别改变信息的存储、监督方式和感知过程。

### RoboTTT（讨论） · 长时记忆

[RoboTTT: Context Scaling for Robot Policies](https://arxiv.org/abs/2607.15275)  
Yunfan Jiang 等 · arXiv 2026 · [项目页](https://research.nvidia.com/labs/gear/robottt/)

把快权重作为循环状态，在训练和推理期间通过梯度更新写入历史。后续决策可从权重中读取长程信息，论文将视觉运动上下文扩展到 8K 时间步。

### LA4VLA（精读） · 语言动作预训练

[LA4VLA: Learning to Act without Seeing via Language-Action Pretraining](https://arxiv.org/abs/2606.27295)  
Tao Lin 等 · arXiv 2026 · [代码](https://github.com/MINT-SJTU/LA4VLA)

将示范轨迹切成原子动作并配上文字描述。先让策略在无图像条件下学习语言与动作的联系，再与视觉监督结合，减少对特定场景外观的依赖。

### VG-LAW（已读） · 语言引导视觉定位

[Language Adaptive Weight Generation for Multi-task Visual Grounding](https://arxiv.org/abs/2306.04652)  
Wei Su 等 · CVPR 2023

根据指代表达生成动态权重，使视觉骨干在提取特征时就聚焦目标。共享的视觉表示可同时支持目标定位和分割，为任务相关感知提供参考。

### Octo（讨论）

[Octo: An Open-Source Generalist Robot Policy](https://arxiv.org/abs/2405.12213)  
Octo Model Team · arXiv 2024 · [代码](https://github.com/octo-models/octo)

使用分块因果注意力融合观测历史和任务条件。用现有权重研究长历史时，需要核对预训练窗口和时间编码。

### π₀（讨论）

[π₀: A Vision-Language-Action Flow Model for General Robot Control](https://arxiv.org/abs/2410.24164)  
Kevin Black 等 · arXiv 2024 · [代码](https://github.com/Physical-Intelligence/openpi)

以视觉语言骨干表达任务语义，由流匹配动作专家生成连续动作块。多帧扩展会改变视觉前缀与动作条件。

### π₀.₅（讨论）

[π₀.₅: a Vision-Language-Action Model with Open-World Generalization](https://arxiv.org/abs/2504.16054)  
Physical Intelligence · arXiv 2025 · [代码](https://github.com/Physical-Intelligence/openpi)

结合异构数据与高层语义预测，让策略把通用知识用于陌生环境中的多阶段操作。

### GR00T N1（相关参考）

[GR00T N1: An Open Foundation Model for Generalist Humanoid Robots](https://arxiv.org/abs/2503.14734)  
NVIDIA · arXiv 2025

将慢速语义推理与快速动作生成结合，面向通用人形机器人控制。RoboTTT 讨论的具体版本另有更新。

### OpenVLA（相关参考）

[OpenVLA: An Open-Source Vision-Language-Action Model](https://arxiv.org/abs/2406.09246)  
Moo Jin Kim 等 · arXiv 2024

把连续控制量离散化为动作 token，用视觉语言模型自回归预测。对照多帧消融时需确认被改造的实际骨干。

### Dita（相关参考）

[Dita: Scaling Diffusion Transformer for Generalist Vision-Language-Action Policy](https://arxiv.org/abs/2503.19757)  
Zhi Hou 等 · arXiv 2025

使用 Transformer 联合处理多模态条件与连续动作去噪，研究扩展动作生成网络与多来源机器人数据的效果。

[返回论文分类](#论文分类)

## 多帧观测与历史长度

**模型实际读几帧，覆盖多长时间？**

历史帧数、覆盖跨度和输入策略的 token 数是三个不同的变量。比较帧数时可先固定采样规则，明确是否包含当前帧。比较采样间隔时再固定帧数。递归记忆、特征缓存和图像拼接的计算成本也应分开报告。

### 4D-VLA（讨论）

[4D-VLA: Spatiotemporal Vision-Language-Action Pretraining with Cross-Scene Calibration](https://arxiv.org/abs/2506.22242)  
Jiahui Zhang 等 · arXiv 2025

在历史窗口中用记忆库采样去除重复观测。对照实验需区分候选窗口长度、实际输入帧数和采样位置。

### HiF-VLA（讨论）

[HiF-VLA: Hindsight, Insight and Foresight through Motion Representation for Vision-Language-Action Models](https://arxiv.org/abs/2512.09928)  
Minghui Lin 等 · arXiv 2025

把历史帧之间的运动信息压缩成动态表征，减少直接叠加 RGB 图像带来的静态冗余。

### SeedPolicy（讨论）

[SeedPolicy: Horizon Scaling via Self-Evolving Diffusion Policy for Robot Manipulation](https://arxiv.org/abs/2603.05117)  
Youqiang Gui 等 · arXiv 2026 · [代码](https://github.com/Youqiang-Gui/SeedPolicy)

用自演化门控注意力递归更新潜在状态，把长历史压缩进固定容量的表示，避免反复拼接全部图像。

### CronusVLA（讨论）

[CronusVLA: Towards Efficient and Robust Manipulation via Multi-Frame Vision-Language-Action Modeling](https://arxiv.org/abs/2506.19816)  
Hao Li 等 · arXiv 2025

先学习单帧视觉动作表征，再引入多帧特征进行时序建模。不同模型对输入帧数的敏感性需要分别比较。

### CAGE（讨论）

[CAGE: Causal Attention Enables Data-Efficient Generalizable Robotic Manipulation](https://arxiv.org/abs/2410.14974)  
Shangning Xia 等 · arXiv 2024 · [代码](https://github.com/cage-policy/CAGE)

用因果注意力按时间顺序聚合观测，在扩散动作生成时提供具有时序结构的视觉条件。

### StreamPI（讨论）

[StreamPI: Streaming Multimodal Temporal Modeling for Vision-Language-Action Models](https://arxiv.org/abs/2608.26067)  
Zhe Liu 等 · arXiv 2026 · [代码](https://github.com/hku-sail/StreamPI)

按时间组织图像与指令的多模态上下文，以指令为锚点汇聚历史信息，使单帧策略具备流式时序建模能力。

### CondenseVLA（讨论）

[CondenseVLA: Learnable History Condensation for Efficient Multi-Frame VLA](https://arxiv.org/abs/2610.25927)  
Feiyang Hong 等 · arXiv 2026

缓存每帧视觉语言特征，在动作解码侧压缩为固定数量的槽位，限制历史对解码开销的影响。

### IntentVLA（讨论）

[IntentVLA: Short-Horizon Intent Modeling for Aliased Robot Manipulation](https://arxiv.org/abs/2605.14712)  
Shijie Lian 等 · arXiv 2026

把近期观测压缩为短期意图，区分当前画面相近但下一步动作不同的情形。AliasBench 用于评估这类歧义。

### FibVLA（讨论）

[FibVLA: An Efficient Temporal Vision-Language-Action Model with Fibonacci Sampling](https://arxiv.org/abs/2607.29596)  
Li Lin 等 · arXiv 2026

按斐波那契间隔组织历史采样，兼顾近期的细粒度变化与较远的上下文，并配合缓存复用。

### HERM-VLA（讨论）

[Hybrid Episodic-Recurrent Memory-Augmented Vision-Language-Action Models for Long-Horizon Manipulation](https://arxiv.org/abs/2612.14495)  
Jiacong Zhou 等 · arXiv 2026

用递归工作记忆跟踪任务进展，通过按需检索情景记忆补回细节，分别处理连续状态和稀疏事件。

### TTF-VLA（讨论）

[TTF-VLA: Temporal Token Fusion via Pixel-Attention Integration for Vision-Language-Action Models](https://arxiv.org/abs/2508.19257)  
Chenghao Liu 等 · arXiv 2025

联合像素变化与语义注意力，选择并融合历史和当前视觉 token，在不额外训练的条件下利用时间信息。

### STVLA（讨论）

[STVLA: Spatial-aware and Temporal-memory for Vision-Language-Action Models](https://arxiv.org/abs/2611.16589)  
Zhuo Han 等 · arXiv 2026

把视觉几何特征与外观信息一起写入时间记忆，利用历史场景结构补充遮挡或视角变化下的当前观测。

[返回论文分类](#论文分类)

## 机器人关键帧与事件记忆

**哪些时刻值得写入记忆，决策时又该读哪些？**

写入时可以看夹爪动作、任务进度或重规划事件。读取时则要判断历史证据能否补足当前观测。固定帧数比较选帧方法，才能单独衡量选对位置的收益。

### KEMO（讨论）

[KEMO: Event-Driven Keyframe Memory for Long-Horizon Robot Manipulation with VLA Policies](https://arxiv.org/abs/2606.23589)  
Yihan Zeng 等 · arXiv 2026

通过夹爪状态和末端运动等事件触发候选帧，再用视觉特征过滤冗余。发生重试时，事件位置可随任务进度移动。

### RePlanMem-VLA（讨论）

[When Plans Change, Remember: Replanning-Guided Visual Memory for Vision-Language-Action Models](https://arxiv.org/abs/2610.22556)  
Victoria Smelova 等 · arXiv 2026

比较相邻两次规划在重叠时间段对动作的预测，利用计划修订信号选择要写入记忆的观测。

### EventVLA（讨论）

[EventVLA: Event-Driven Visual Evidence Memory for Long-Horizon Vision-Language-Action Policies](https://arxiv.org/abs/2606.20092)  
Ganlin Yang 等 · arXiv 2026

保留初始与短期视觉上下文，同时预测未来哪些时刻可能出现关键证据，在对应时刻写入实际观测。

### KeyMemVLA（讨论）

[KeyMemVLA: Subtask-Guided Key Memory for Long-Horizon Robotic Manipulation](https://arxiv.org/abs/2611.32081)  
Yongwei Zhang 等 · arXiv 2026

根据子任务是否指示进展或提供后续决策证据，标注关键帧并监督策略在线写入记忆。

### S²Mem（讨论）

[S²Mem: From Sparse Cues to Decision-Relevant Memory in Vision-Language-Action Models](https://arxiv.org/abs/2612.06133)  
Jiahang Bai 等 · arXiv 2026

把近期观测和不同尺度的事件记忆结合起来，让策略在延迟决策时能找回短暂出现的线索。

### Keyframe-Chaining VLA（讨论）

[Non-Markovian Long-Horizon Robot Manipulation via Keyframe Chaining](https://arxiv.org/abs/2603.01465)  
Yipeng Chen 等 · arXiv 2026

学习区分状态转移的嵌入，检索并串联关键历史帧。其消融可用于区分改变帧数和改变采样间隔的影响。

### Divide-and-Remember（讨论）

[Divide-and-Remember: Recursive Action-Relevant Memory for Long-Horizon VLA Policies](https://arxiv.org/abs/2610.00982)  
Xuehui Yu 等 · arXiv 2026

递归压缩长历史，用动作学习目标保留当前画面无法提供、又能帮助预测动作的信息。

### Keyframe Mnemonics（讨论）

[Self-Supervised Keyframe Discovery for Horizon-Invariant Behavior Cloning](https://arxiv.org/abs/2610.10857)  
Prabin Kumar Rath 等 · arXiv 2026

通过随机历史子集训练代理动作预测器，用预测收益监督关键帧发现，再让行为克隆策略读取选中的观测。

### MomentMem（讨论）

[MomentMem: Memorizing Key Moments for Robot Manipulation](https://arxiv.org/abs/2611.26745)  
Guangyu Zhao 等 · arXiv 2026

由视觉语言记忆模块筛选关键时刻，再把选中帧交给执行策略，便于分别评估记忆选择和动作执行。

### BPP（讨论）

[BPP: Long-Context Robot Imitation Learning by Focusing on Key History Frames](https://arxiv.org/abs/2602.15010)  
Max Sobol Mark 等 · arXiv 2026

让视觉语言模型在不同执行轨迹中找出有意义的共同事件，使策略能在不同速度和时长下读取可比较的历史。

[返回论文分类](#论文分类)

## 视频选帧与信息检索

**在有限预算下，怎样兼顾相关性、覆盖度和多样性？**

视频摘要重视代表性，问答重视查询相关性，机器人控制还要关注短暂却影响后续动作的事件。例如，滑落可能只出现一帧，按画面出现频率挑选就可能漏掉它。

### TransNet V2（讨论）

[TransNet V2: An effective deep network architecture for fast shot transition detection](https://arxiv.org/abs/2008.04838)  
Tomáš Souček 等 · arXiv 2020

检测视频中的镜头切换，为分段和候选帧生成提供边界。连续机器人视频中仍要判断哪些变化与任务有关。

### VSUMM（讨论）

[VSUMM: A mechanism designed to produce static video summaries and a novel evaluation method](https://ic.unicamp.br/~sandra/publication/2011-avila-prl/)  
Sandra Avila 等 · Pattern Recognition Letters 2011

按外观把视频帧聚类，从各簇选取代表帧，再按时间排列成静态摘要。

### MMR（讨论）

[The Use of MMR, Diversity-Based Reranking for Reordering Documents and Producing Summaries](https://www.cs.cmu.edu/afs/cs/Web/People/jgc/publication/MMR_DiversityBased_Reranking_SIGIR_1998.pdf)  
Jaime Carbonell 等 · SIGIR 1998

重排时同时奖励与查询相关的候选，惩罚与已选项重复的候选。迁移到选帧时可以调节相关性和多样性的权重。

### MDP³（讨论）

[MDP³: A Training-free Approach for List-wise Frame Selection in Video-LLMs](https://arxiv.org/abs/2501.02885)  
Hui Sun 等 · arXiv 2025

用行列式点过程联合衡量整组候选帧的相关性和多样性，减少逐帧独立打分带来的重复选择。

### CSES（讨论）

[Coverage-Driven Adaptive Keyframe Selection for Video Understanding](https://arxiv.org/abs/2608.00714)  
Junyang Zhang 等 · arXiv 2026

根据帧与查询的相关性分布分配打分预算，再权衡语义覆盖、时间冗余和视觉冗余，自适应决定保留多少帧。

### SeViLA（讨论）

[Self-Chained Image-Language Model for Video Localization and Question Answering](https://arxiv.org/abs/2305.06988)  
Shoubin Yu 等 · arXiv 2023

先用视觉语言模型定位与问题有关的片段，再将选中的帧传给回答模块，分开处理证据定位与问答。

### DR-DSN（讨论）

[Deep Reinforcement Learning for Unsupervised Video Summarization with Diversity-Representativeness Reward](https://arxiv.org/abs/1801.00054)  
Kaiyang Zhou 等 · arXiv 2018

用强化学习优化摘要帧选择，奖励所选画面的多样性及其对整段视频的代表性。

### Frame-Voyager（讨论）

[Frame-Voyager: Learning to Query Frames for Video Large Language Models](https://arxiv.org/abs/2410.03226)  
Sicheng Yu 等 · arXiv 2024

借助下游视频模型的预测损失给不同帧组合排序，训练轻量选择器预估哪些组合最有用。

### FrameOracle（讨论）

[FrameOracle: Learning What to See and How Much to See in Videos](https://arxiv.org/abs/2510.03584)  
Chaoyu Li 等 · arXiv 2025

同时预测与问题相关的画面和所需帧数，逐步从弱相关性信号过渡到更强的选择监督。

### EcoFrame（讨论）

[When and Where to Look: Adaptive Visual Evidence Scheduling for Efficient Long Video Understanding](https://arxiv.org/abs/2608.03918)  
Ke Li 等 · arXiv 2026

根据视觉语言模型的推理反馈决定是否增补画面、去哪里找新证据，用可变帧预算处理长视频。

### ORB-SLAM（相关参考）

[ORB-SLAM: a Versatile and Accurate Monocular SLAM System](https://arxiv.org/abs/1502.00956)  
Raul Mur-Artal 等 · arXiv 2015

依据地图点跟踪质量、关键帧间隔与局部建图状态插入关键帧，再剔除重复观测。选帧目标是定位与几何重建。

[返回论文分类](#论文分类)

## 触觉感知与双臂操作

**如何感知接触变化，并协调两只手？**

主动探索研究怎样获得信息，触觉世界模型研究怎样预测接触和滑移，双臂策略还要决定左右手分工。评估时应分别考察正常完成、受到扰动和失败恢复三种情形。

### 主动触觉探索（讨论）

[Active Tactile Exploration for Rigid Body Pose and Shape Estimation](https://arxiv.org/abs/2510.13595)  
Ethan K. Gordon 等 · arXiv 2025

利用连续触碰和物理约束联合估计刚体的形状与位姿，研究视觉受限时怎样以较少运动获得有效几何信息。

### 触觉插入（讨论）

[Learning Tactile Insertion in the Real World](https://shanluo.github.io/ViTacWorkshops/content/ViTac2024_Paper_28.pdf)  
Daniel Palenicek 等 · ViTac 2024

用触觉与末端位置信息建模接触动力学，在真实机器人上学习插入任务，研究接触后的局部调整。

### TacVLA（讨论）

[TacVLA: Contact-Aware Tactile Fusion for Robust Vision-Language-Action Manipulation](https://arxiv.org/abs/2603.12665)  
Kaidi Zhang 等 · arXiv 2026

用接触感知门控控制触觉 token 的使用，让策略在接触发生时重点利用触觉反馈。

### TacEx（讨论）

[Tactile Curiosity Drives Robot Interaction](https://arxiv.org/abs/2609.40134)  
Klemens Iten 等 · arXiv 2026

分解不同感知模态的模型不确定性，把探索奖励集中到触觉通道，引导机器人主动发生有信息量的接触。

### DexTacWAM（讨论）

[DexTacWAM: A Visuo-Tactile World-Action Model for Dexterous Manipulation](https://arxiv.org/abs/2609.24976)  
Haoran Yuan 等 · arXiv 2026

分别编码各指尖触觉，再结合手指身份与位姿压缩为触觉表征，和视觉动态一起预测多指操作后果。

### FeelWorld（讨论）

[FeelWorld: Visuo-Tactile World Model for Hierarchical Contact Prediction and Planning](https://arxiv.org/abs/2607.24267)  
Wenxuan Ma 等 · arXiv 2026

分层预测接触状态、与受力有关的触觉特征和滑移状态，为比较候选动作的接触后果提供依据。

### TouchWorld（讨论）

[TouchWorld: A Predictive and Reactive Tactile Foundation Model for Dexterous Manipulation](https://arxiv.org/abs/2607.07287)  
Jianyi Zhou 等 · arXiv 2026

结合触觉世界模型与高频反应控制，让规划预测接触变化，执行时再根据实际触觉快速修正。

### PA-BiCoop（讨论）

[PA-BiCoop: A Primary-Auxiliary Cooperative Framework for General Bimanual Manipulation](https://arxiv.org/abs/2606.28192)  
Bai Qicheng 等 · arXiv 2026

根据任务动态分配主操作手与辅助手，学习双臂之间的角色切换和协作。

### Coordi-π（讨论）

[Coordi-pi: Coordination-Aware Dual-Hand Action Representation for Bimanual Dexterous Manipulation](https://arxiv.org/abs/2610.19753)  
Yiming Meng 等 · arXiv 2026

把左右臂和手的动作分别编码并交错排列，使模型可以显式表示双手身份以及时序配合。

### RDT-1B（相关参考）

[RDT-1B: a Diffusion Foundation Model for Bimanual Manipulation](https://arxiv.org/abs/2410.07864)  
Songming Liu 等 · arXiv 2024

使用扩散 Transformer 建模双臂操作的多模态动作分布，并统一处理不同机器人平台的状态与动作。

[返回论文分类](#论文分类)

## 扩散与流匹配基础

**生成过程中的哪些信号可用于判断预测可靠性？**

去噪步之间的变化、不同采样结果的分歧和输入是否偏离训练分布分别衡量不同现象。要用它们控制执行时域或历史长度，需要验证它们与实际动作误差和闭环表现的关系。

### DDPM（相关参考）

[Denoising Diffusion Probabilistic Models](https://arxiv.org/abs/2006.11239)  
Jonathan Ho 等 · arXiv 2020

学习反向去噪过程，从噪声中逐步恢复样本。分析动作生成稳定性时，需要考虑采样过程中额外随机噪声的影响。

### DDIM（相关参考）

[Denoising Diffusion Implicit Models](https://arxiv.org/abs/2010.02502)  
Jiaming Song 等 · arXiv 2020

通过不同的采样路径复用扩散模型，支持确定性采样。对照多种观测条件时可固定初始噪声以减少随机差异。

### DiT（讨论）

[Scalable Diffusion Models with Transformers](https://arxiv.org/abs/2212.09748)  
William Peebles 等 · arXiv 2022

以 Transformer 为扩散模型骨干，研究网络规模和条件注入机制。可用于区分注意力层数与采样迭代次数。

### Flow Matching（讨论）

[Flow Matching for Generative Modeling](https://arxiv.org/abs/2210.02747)  
Yaron Lipman 等 · arXiv 2022

学习概率路径上的速度场，通过积分把初始分布推向数据分布。流匹配策略可用该过程生成连续动作。

### MeanFlow（讨论）

[Mean Flows for One-step Generative Modeling](https://arxiv.org/abs/2505.13447)  
Zhengyang Geng 等 · arXiv 2025

学习时间区间上的平均速度，支持一步跨越整段生成路径，可与直接预测终点的动作生成器对照。

### Diffusion Forcing（讨论）

[Diffusion Forcing: Next-token Prediction Meets Full-Sequence Diffusion](https://arxiv.org/abs/2407.01392)  
Boyuan Chen 等 · arXiv 2024

允许序列各位置处于不同噪声水平，连接逐步预测与整段生成，帮助理解历史条件与去噪时间的区别。

### 高斯噪声下的条件均值（讨论）

[A General Derivative Identity for the Conditional Mean Estimator in Gaussian Noise and Some Applications](https://arxiv.org/abs/2104.01883)  
Alex Dytso 等 · arXiv 2021

建立条件均值对观测的导数与条件协方差等量之间的联系，为用去噪器敏感性估计不确定性提供理论依据。

### EigenScore（讨论）

[EigenScore: OOD Detection using Covariance in Diffusion Models](https://arxiv.org/abs/2510.07206)  
Shirin Shoushtari 等 · arXiv 2025

利用扩散模型后验协方差的特征值谱检测分布外样本。迁移到动作可信度判断时，还需验证它与控制误差的关系。

[返回论文分类](#论文分类)

## 评测基准与训练工具

**不同实验结果可以直接比较吗？**

先核对任务集合、观测形式、训练数据和成功率口径。专门考察记忆能力的任务与常规操作任务回答的问题不同，跨基准比较应保留各自的对照组。

### LIBERO（相关参考）

[LIBERO: Benchmarking Knowledge Transfer for Lifelong Robot Learning](https://arxiv.org/abs/2306.03310)  
Bo Liu 等 · arXiv 2023 · [代码](https://github.com/Lifelong-Robot-Learning/LIBERO)

通过多个机器人操作任务套件考察知识迁移和持续学习。比较消融时需要注明单个套件还是跨套件平均。

### Meta-World（相关参考）

[Meta-World: A Benchmark and Evaluation for Multi-Task and Meta Reinforcement Learning](https://arxiv.org/abs/1910.10897)  
Tianhe Yu 等 · arXiv 2019 · [代码](https://github.com/Farama-Foundation/Metaworld)

提供多任务和元强化学习机器人操作基准，便于比较不同任务下策略的泛化与执行表现。

### RoboMME（相关参考）

[RoboMME: Benchmarking and Understanding Memory for Robotic Generalist Policies](https://arxiv.org/abs/2603.04639)  
Yinpei Dai 等 · arXiv 2026

围绕历史依赖设计机器人记忆评测，考察策略能否借助过去事件解决计数、指代等当前画面难以消解的问题。

### LeRobot（相关参考）

[LeRobot: An Open-Source Library for End-to-End Robot Learning](https://arxiv.org/abs/2602.22818)  
Remi Cadene 等 · arXiv 2026

把机器人数据采集、存储、训练与推理接口放在同一开源框架中，便于复用策略权重和复现实验。

[返回论文分类](#论文分类)

## 贡献指南

欢迎通过 Pull Request 补充论文或更正笔记。请将论文放在对应研究方向下，注明题名、第一作者、会议或预印本年份、原文链接及可用的代码或项目页。用一两句话说明方法解决的问题和核心思路，并同步更新分类统计。

## 引用

引用具体方法或实验结果时，请使用对应论文。引用本笔记可使用以下 BibTeX 条目。

```bibtex
@misc{keyu372_paper_summarize,
  author = {{keyu372}},
  title = {具身智能论文笔记 · {VLA} 与世界动作模型},
  year = {2026},
  howpublished = {GitHub},
  url = {https://github.com/keyu372/paper-summarize}
}
```
