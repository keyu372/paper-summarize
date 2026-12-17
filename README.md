# 具身智能论文笔记 · VLA 与世界动作模型

**39 篇文献 · 27 篇精读 · 7 个方向**　|　TKY License　|　[贡献指南](#贡献指南)

机器人从快速移动转入精细抓取时，应该在什么时候重新观察？新观测到达后，策略能多快给出修正动作？这份笔记沿着这两个问题，整理视觉–语言–动作模型（VLA）、扩散策略和世界动作模型（WAM）的研究。

每篇文献按主要研究问题归入一个方向。**（精读）** 表示已做过专题 PPT 或在合集里专门讲解过。点击英文题名可查看论文或研究报告，作者仅列第一作者，预印本按首次发布年份标注。

## 论文分类

| 研究方向 | 篇数 | 精读 | 核心问题 |
| --- | ---: | ---: | --- |
| [动作分块与执行时域](#动作分块与执行时域) | 11 | 10 | 预测一串动作后，先执行多少步？ |
| [模型轻量化与推理加速](#模型轻量化与推理加速) | 10 | 8 | 一次策略推理中，哪些计算可以省掉？ |
| [执行反馈与速度控制](#执行反馈与速度控制) | 4 | 3 | 动作已经开始执行，怎样应对变化？ |
| [动作生成与实时解码](#动作生成与实时解码) | 4 | 3 | 控制器怎样更快拿到连续可执行的动作？ |
| [世界模型与动作预测](#世界模型与动作预测) | 3 | 1 | 未来画面在训练和执行时各有什么用？ |
| [机器人智能体与技能调度](#机器人智能体与技能调度) | 4 | 1 | 高层规划器何时介入，何时把控制交给技能？ |
| [长时记忆与跨模态学习](#长时记忆与跨模态学习) | 3 | 1 | 策略怎样利用过去的经验和语言指令？ |
| **合计** | **39** | **27** | |

## 跨方向对照

| 研究问题 | 建议对照阅读 | 关键区别 |
| --- | --- | --- |
| 怎么判断动作块还能执行多久？ | PACE、DVAC、CA³C | 分别看轨迹速度、去噪稳定性和未来状态分歧。 |
| 执行到一半，目标突然移动怎么办？ | VLA-Corrector、VLA-Feedback、Tripwire | 分别在动作队列、单步动作和高层技能三个层级介入。 |
| 加速究竟省了什么？ | LightVLA、Sparse ActionGen、ChunkAct | 分别减少视觉 token、扩散计算和高层规划调用。比较任务总耗时还要考虑控制等待和失败重试。 |
| 训练时能看到未来，部署时还需要预测画面吗？ | Fast-WAM、Efficient-WAM | 对照只保留视频训练监督与执行时仍生成粗略画面两种方案。 |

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

### AnyH · 可指定执行长度

[AnyH: One Action-Chunking Policy for Any Execution Horizon](https://arxiv.org/abs/2612.04360)  
Guian Fang 等 · arXiv 2026 · [代码](https://github.com/Enderfga/AnyH)

把执行长度作为策略输入，在若干指定长度上训练动作前缀。部署时可单步生成训练范围内未见过的整数长度，外部调度器可根据延迟和场景速度提出请求。

### SparkVLA（精读） · 子任务终止

[SparkVLA: Stop-Aware Hierarchical VLA with Adaptive Action Chunking for Long-Horizon Manipulation](https://arxiv.org/abs/2608.16172)  
Xunyao Lei 等 · arXiv 2026

让“结束当前子任务”和不同长度的动作前缀共同参与排序。结合子任务起始状态与目标记忆，统一决定继续执行几步或切换任务。

> **延伸问题**　如果速度谷值已接近夹爪闭合，能否在机械臂从快速移动转入精细对齐时就触发重规划？可让固定时域基线与动态策略保持相近的平均执行长度，再比较接触前后的失败率。

[返回论文分类](#论文分类)

## 模型轻量化与推理加速

**一次策略推理中，哪些计算可以省掉？**

LightVLA、ADP、TIES、SCOPE 和 TEAM-VLA 选择或合并视觉 token。Eco-VLA 直接裁剪网络通道，Sparse ActionGen 复用去噪计算，SP-VLA 还会减少大模型调用。比较这些方法时，要分别看参数量、计算量和实测延迟。

### 高效 VLA 综述 · 模型、训练与数据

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

### EfficientVLA · 多环节压缩

[EfficientVLA: Training-Free Acceleration and Compression for Vision-Language-Action Models](https://arxiv.org/abs/2506.10100)  
Yantai Yang 等 · NeurIPS 2025

移除输入与输出高度相似的语言模型层，筛选与任务相关且彼此互补的视觉 token，并缓存扩散动作头的中间特征，同时处理三处冗余。

### SP-VLA（精读） · 模型调度

[SP-VLA: A Joint Model Scheduling and Token Pruning Approach for VLA Model Acceleration](https://arxiv.org/abs/2506.12723)  
Ye Li 等 · ICLR 2026 · [代码](https://github.com/ChildTang/SP-VLA) · [合集 PPT](paper/Beyond%20Attention%20%20SPVLA.pptx)

关键操作交给完整 VLA，规律运动由轻量生成器根据近期动作外推。调用 VLA 时再结合空间轮廓和语义重要性筛选视觉 token。

> **延伸问题**　换场景后，层间排名一致性还能判断注意力是否可靠吗？可以对照沿用原校准值和在新场景重新校准两种设置。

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

### FreeSpeed · 轨迹变速

[FreeSpeed: Training-Free Speed Control for Generative Robot Policies](https://arxiv.org/abs/2610.05734)  
Yuxuan Hu 等 · arXiv 2026 · [项目页](https://yuxuanhu9.github.io/FreeSpeed/)

按目标速度重采样动作块，再根据相邻动作的方向变化调节步长。方向变化剧烈的阶段更保守，平稳阶段则更接近期望速度。

[返回论文分类](#论文分类)

## 动作生成与实时解码

**控制器怎样更快拿到连续可执行的动作？**

名字相近的三篇工作解决了不同问题。FLASH Policy 用多项式表示连续轨迹，FlashVLA 并行推进不同动作块的去噪，Realtime-VLA FLASH 让小模型起草动作、主模型并行验证。评估时需区分首次输出的等待时间和持续运行时的更新频率。

### FLASH Policy · 连续轨迹表示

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

[返回论文分类](#论文分类)

## 世界模型与动作预测

**未来画面在训练和执行时各有什么用？**

Fast-WAM 和 Efficient-WAM 都希望保留视频预测对控制的帮助。前者只在训练时联合学习视频预测，后者在执行时也保留低成本的未来预测。比较两者时，可分别检查视频监督对训练的贡献、部署延迟和控制成功率。

### VLA 世界模型综述 · 世界模型的角色

[Towards Generalist Embodied AI: A Survey on World Models for VLA Agents](https://www.techrxiv.org/users/1019104/articles/1379248-towards-generalist-embodied-ai-a-survey-on-world-models-for-vla-agents)  
Wentao Tan 等 · TechRxiv 2026 · [资源库](https://github.com/FutureTwT/awesome-world-models-for-vla-agents)

按用途区分未来规划、联合预测动作与画面、合成训练数据和构造可交互环境。综述还讨论了物理一致性、长时程预测与失败建模等难点。

### Fast-WAM · 训练时联合预测

[Fast-WAM: Do World Action Models Need Test-time Future Imagination?](https://arxiv.org/abs/2603.16666)  
Tianyuan Yuan 等 · arXiv 2026 · [项目页](https://yuantianyuan01.github.io/FastWAM/)

通过对照实验拆开视频联合训练和部署时生成未来画面两项因素。在文中测试的设置下，去掉视频联合训练的影响更大，部署时可直接预测动作。

### Efficient-WAM（精读） · 低成本未来预测

[Efficient-WAM: A 1B-Parameter World-Action Model with Low-Cost Future Imagination](https://arxiv.org/abs/2606.10040)  
Jiajun Li 等 · arXiv 2026 · [项目页](https://efficientwam.github.io/)

使用小型视频专家和稀疏视频表示，给视频分支分配比动作分支更少的去噪步。保留粗略未来画面提供的控制线索，降低视频生成开销。

[返回论文分类](#论文分类)

## 机器人智能体与技能调度

**高层规划器何时介入，何时把控制交给技能？**

ChunkAct 合并可连续执行的技能，RA-RT 让规划和执行重叠，Tripwire 为外界干扰设置中断。这里的分块单位是技能或工具调用，和低层策略逐步输出的关节或末端动作分属两个层级。

### Astranomy（精读） · 控制角色对比

[Astranomy: An empirical study of GPT-6 Astra as a native robot policy](https://research.nvidia.com/labs/srl/projects/astranomy/)  
Jenai Xuning Yang 等 · CoRL 2026 LBR

比较通用模型直接出动作、在持久上下文中闭环决策、监督专用机器人策略三种方式。报告同时考察成功率、延迟和 token 开销，展示持续推理的收益与代价。评测在推理时暂停仿真，结果无法直接说明策略在持续变化的场景中能否及时反应。

### ChunkAct · 高层技能分块

[ChunkAct: Action Chunking for Agentic Robotics](https://arxiv.org/abs/2610.18874)  
Bingxin Xu 等 · arXiv 2026

离线把记忆中的常用流程整理成可调用的技能链，一次规划即可连续执行多个原语，失败时交还控制权。节省的是高层推理调用和上下文开销。

### RA-RT · 异步技能调度

[RA-RT: Robot Agents in Real Time via Learned Asynchronous Skill Scheduling](https://arxiv.org/abs/2611.40946)  
Chi Zhang 等 · arXiv 2026 · [项目页](https://research.beingbeyond.com/ra-rt)

执行当前技能时，规划器可提前安排后续技能、等待新观测或根据中间反馈调整。通过对齐推理延迟的模仿训练，让小型规划器学习何时做决定。

### Tripwire · 事件驱动中断

[Tripwire: Robot Agents that Program Their Own Interrupts under Human Disturbance](https://arxiv.org/abs/2611.27182)  
Sunli Chen 等 · arXiv 2026

智能体在调用底层策略时编写轻量监测程序。人员靠近或目标被移动等事件满足中断条件时，程序暂停策略并报告原因，让智能体重新决策。

> **延伸问题**　当 VLA 负责高频控制、通用模型负责规划和纠错时，哪些历史信息值得保留？可以同时记录介入次数、响应时间、每回合成本和任务成功率。

[返回论文分类](#论文分类)

## 长时记忆与跨模态学习

**策略怎样利用过去的经验和语言指令？**

RoboTTT 将历史压缩进会更新的权重，LA4VLA 单独训练语言与动作的对应关系，VG-LAW 让语言直接调节视觉特征提取。三者分别改变信息的存储、监督方式和感知过程。

### RoboTTT · 长时记忆

[RoboTTT: Context Scaling for Robot Policies](https://arxiv.org/abs/2607.15275)  
Yunfan Jiang 等 · arXiv 2026 · [项目页](https://research.nvidia.com/labs/gear/robottt/)

把快权重作为循环状态，在训练和推理期间通过梯度更新写入历史。后续决策可从权重中读取长程信息，论文将视觉运动上下文扩展到 8K 时间步。

### LA4VLA（精读） · 语言动作预训练

[LA4VLA: Learning to Act without Seeing via Language-Action Pretraining](https://arxiv.org/abs/2606.27295)  
Tao Lin 等 · arXiv 2026 · [代码](https://github.com/MINT-SJTU/LA4VLA)

将示范轨迹切成原子动作并配上文字描述。先让策略在无图像条件下学习语言与动作的联系，再与视觉监督结合，减少对特定场景外观的依赖。

### VG-LAW · 语言引导视觉定位

[Language Adaptive Weight Generation for Multi-task Visual Grounding](https://arxiv.org/abs/2306.04652)  
Wei Su 等 · CVPR 2023

根据指代表达生成动态权重，使视觉骨干在提取特征时就聚焦目标。共享的视觉表示可同时支持目标定位和分割，为任务相关感知提供参考。

[返回论文分类](#论文分类)

## 相关方法速查

下列方法作为背景知识单列，不计入上面的文献统计。

| 方法 | 核心思路 |
| --- | --- |
| LoRA | 冻结原模型权重，用低秩增量矩阵减少微调时需要更新的参数。 |
| 动态卷积分解（DCD） | 把输入相关的通道融合放在低维空间中，减少维护多组完整卷积核的开销。 |
| VLA 缓存 | 复用相邻帧静态区域的键值缓存，同时排除任务关键区域，降低误用旧特征的风险。 |
| VLA-Pruner | 结合语言相关性和过去的动作注意力，在预填充阶段估计当前应保留哪些视觉 token。 |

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
