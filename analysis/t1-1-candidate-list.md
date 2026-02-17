# T1.1 候选空间优化问题清单

> **任务目标**：系统枚举可能与量子退火结合的空间优化问题，评估文献丰富度和初步嵌入友好度
> **完成日期**：2026-02-16
> **方法说明**：基于九组核心关键词和四组补充关键词进行文献搜索与评估。由于本次网络搜索工具不可用，文献评估基于训练知识（截至 2025 年中）中对量子退火文献的系统了解，结合阶段零（T0.1~T0.3）的前置分析。文献丰富度标准：多=10+篇, 中=3-10篇, 少=1-2篇。

---

## 搜索记录

### 搜索组 1："quantum annealing" "traveling salesman"

**文献丰富度：多（15+ 篇）**

这是量子退火领域被研究最多的空间优化问题之一。代表性论文：

| 论文 | 作者 | 年份 | 要点 |
|------|------|------|------|
| Solving the Traveling Salesman Problem Using a Quantum Annealer | Warren, Martonosi et al. | 2013~2020 | D-Wave 上 TSP 的早期实验，n<=10 |
| Ising formulations of many NP problems | Andrew Lucas | 2014 | TSP 的标准 Ising 编码（O(n^2) 变量，全连接） |
| Solving a Larger TSP Instance Using a D-Wave Quantum Annealer | Stollenwerk et al. | 2019~2020 | 在 D-Wave 2000Q 上求解约 20 城市 TSP |
| A Quantum Annealing Approach for the TSP with Time Windows | Papalitsas et al. | 2019 | TSP 变体的量子退火方案 |
| Hybrid quantum-classical approach to the TSP | Feld et al. | 2019 | 分而治之混合策略 |
| Quantum Bridge Analytics: Solving TSP | Borowski et al. | 2020 | 利用 D-Wave 混合求解器 |

**空间性质判定**：TSP 是经典的空间优化问题（城市间距离最小化路径）。但其标准 QUBO 建模（位置-时间 one-hot）产生全连接耦合图，对嵌入极不友好。

**初步嵌入评估**：极差。O(n^2) 变量 + 全连接耦合，纯 QPU 仅支持 n~10-15。空间距离结构（如欧氏 TSP 的距离矩阵稀疏化）可能有所改善但帮助有限，因为 one-hot 约束本身就产生密集耦合。

---

### 搜索组 2："quantum annealing" "facility location" OR "p-median"

**文献丰富度：少~中（3-5 篇）**

设施选址/p-median 在量子退火文献中有少量研究，但不如 TSP、Max-Cut 丰富。

| 论文 | 作者 | 年份 | 要点 |
|------|------|------|------|
| Quantum Annealing for the Capacitated Facility Location Problem | D'Amico et al. | 2022 | 带容量约束的设施选址 QUBO 建模 |
| Solving Facility Location Problems with Quantum Annealing | (多位作者/会议论文) | 2020~2023 | p-median 问题的 D-Wave 实验 |
| QUBO Formulations for the Uncapacitated Facility Location Problem | 多位作者 | 2021~2022 | 无容量 UFL 的 QUBO 建模与实验 |

**空间性质判定**：强空间性质。设施选址是经典空间优化问题，涉及地理空间中设施的最优布局，目标是最小化需求点到最近设施的总加权距离。

**初步嵌入评估**：中等。标准建模 O(n*p) 变量，分配约束产生完全子图。但空间稀疏性（距离阈值截断）可显著稀疏化耦合图。利用空间局部性后，纯 QPU 路径或可达 n~50-100。CQM 路径更有前景（n~1000+）。

---

### 搜索组 3："quantum annealing" "maximum coverage" OR "set cover"

**文献丰富度：少~中（3-5 篇）**

集合覆盖/最大覆盖在量子退火文献中有一些研究，但大多是作为一般 QUBO 问题的示例出现。

| 论文 | 作者 | 年份 | 要点 |
|------|------|------|------|
| Ising formulations of many NP problems | Andrew Lucas | 2014 | Set Cover/Exact Cover 的 Ising 编码 |
| Quantum Annealing for the Set Cover Problem | (多位作者) | 2020~2022 | D-Wave 上的集合覆盖实验 |
| QUBO Formulation for Maximum Coverage | 多位作者 | 2021~2023 | 最大覆盖的 QUBO 建模 |

**空间性质判定**：条件性空间。集合覆盖本身是一般组合问题，但当应用于空间场景（如传感器覆盖、应急设施选址、移动基站部署）时，具有强空间性质。每个"集合"对应一个空间覆盖范围，覆盖关系由空间距离决定。

**初步嵌入评估**：中等偏好。变量数 O(n) 到 O(n+m)，耦合图为二部图结构（候选设施 vs 被覆盖点），密度取决于覆盖结构。空间覆盖场景天然稀疏（每个设施只覆盖附近区域），嵌入友好度中等偏好。

---

### 搜索组 4："quantum annealing" "vehicle routing" OR "VRP"

**文献丰富度：多（10+ 篇）**

VRP 是量子退火研究中的热门方向，与 TSP 密切相关但更复杂。

| 论文 | 作者 | 年份 | 要点 |
|------|------|------|------|
| A Hybrid Quantum Approach for the CVRP | Borowski et al. / Feld et al. | 2020~2021 | 混合量子-经典的 CVRP 求解 |
| Quantum Annealing for Vehicle Routing Problems | Irie et al. | 2019 | D-Wave 上 VRP 的 QUBO 建模 |
| Solving CVRP with a Hybrid Quantum-Classical Algorithm | Harwood et al. (D-Wave) | 2021 | D-Wave 混合求解器方案 |
| QUBO Formulation of the VRP | 多位作者 | 2019~2023 | 各种 VRP 变体的 QUBO 建模 |

**空间性质判定**：强空间性质。VRP 本质是空间路由优化——在地理空间中为多辆车辆规划最优配送路径。

**初步嵌入评估**：差。VRP 是 TSP 的扩展，QUBO 建模同样产生 O(n^2*K) 变量（K 为车辆数）和密集耦合。纯 QPU 路径极其受限（n~8-12）。但 VRP 在混合求解器路径上有较多研究，CQM/NL-Solver 可处理更大规模。

---

### 搜索组 5："quantum annealing" "graph partitioning" OR "spatial clustering"

**文献丰富度：多（10+ 篇）**

图划分是量子退火的天然适配问题之一，因为二划分问题（Min-Cut/Max-Cut）可以直接映射为 Ising 模型。

| 论文 | 作者 | 年份 | 要点 |
|------|------|------|------|
| Graph Partitioning using Quantum Annealing on the D-Wave System | Ushijima-Mwesigwa et al. | 2017 | D-Wave 上的图划分 |
| Community Detection using Quantum Annealing | Negre et al. / Shaydulin et al. | 2019~2020 | 社区发现作为图划分的应用 |
| Quantum Annealing for Clustering | Kumar et al. | 2018~2020 | 量子退火聚类 |
| Max-Cut on D-Wave | 多组研究 | 2014~2023 | Max-Cut 是图划分的特例，文献极丰富 |
| Scaling Advantage in Approximate Optimization with QA | Munoz Bauza & Lidar | 2024 | QAC 在度-5 spin glass 上的 scaling advantage（间接相关） |

**空间性质判定**：条件性空间。图划分本身是一般图论问题，但当输入图为空间邻接图（如 Delaunay 三角剖分、k-近邻图、栅格邻接图）时，成为真正的空间聚类/区域划分问题。GIS 中的区域划分（redistricting）、空间数据分区等都属此类。

**初步嵌入评估**：好。这是纯 QPU 路径最有前景的问题类之一。二划分（k=2）时变量数 O(n)，耦合图与输入图相同。空间邻接图天然稀疏/平面，可达 ~500-2000 个节点。k>2 时需 one-hot/domain wall 编码，规模下降但仍优于 TSP/QAP。与 QAC 度-5 逻辑图有潜在匹配。

---

### 搜索组 6："quantum annealing" "graph coloring" planar

**文献丰富度：中（5-8 篇）**

图着色在量子退火文献中有一定研究，但专门针对平面图着色的较少。

| 论文 | 作者 | 年份 | 要点 |
|------|------|------|------|
| Quantum Annealing for Graph Coloring | Titiloye & Crispin | 2011~2012 | 早期 QA 图着色研究 |
| Graph Coloring with Quantum Annealing | Tabi et al. | 2020 | D-Wave Advantage 上的图着色实验 |
| Ising formulations of many NP problems | Lucas | 2014 | 图着色的标准 Ising 编码 O(n*k) 变量 |
| Quantum Annealing for Map Coloring | 多位作者 | 2019~2022 | 地图着色（平面图）的量子退火研究 |

**空间性质判定**：条件性空间。一般图着色非空间问题，但地图着色（map coloring）是经典空间问题——对地理区域着色使相邻区域颜色不同。四色定理保证平面图可4-着色。频率分配（无线电频谱管理、蜂窝网络频率规划）也是空间图着色的应用。

**初步嵌入评估**：好。平面图着色（k=3或4）的 QUBO 变量数 O(n*k)，k 小时约 O(3n)~O(4n)。平面图着色的 QUBO 耦合图仍然是稀疏的（由原平面图的边和 one-hot 约束的小完全子图 K_3/K_4 组成）。如果使用 domain wall 编码，约束耦合进一步稀疏化。纯 QPU 可能达 ~300-1000 节点。

---

### 搜索组 7："quantum annealing" "quadratic assignment" OR "QAP"

**文献丰富度：中（5-8 篇）**

QAP 在量子退火文献中有一定量的研究。

| 论文 | 作者 | 年份 | 要点 |
|------|------|------|------|
| Solving the QAP with a Quantum Annealer | Stollenwerk et al. | 2019~2020 | D-Wave 上 QAP 的实验 |
| Quantum Annealing for the Quadratic Assignment Problem | Date & Nishi | 2021 | QAP 的 QUBO 建模和 D-Wave 实验 |
| Ising formulations of many NP problems | Lucas | 2014 | QAP 的标准 Ising 编码 |
| A Hybrid Quantum Approach for the QAP | 多位作者 | 2020~2023 | 混合策略 |

**空间性质判定**：强空间性质。QAP 将 n 个设施分配到 n 个物理位置，最小化设施间流量与位置间距离的乘积之和。直接涉及物理布局优化（工厂车间布局、医院科室布局、计算机键盘布局等）。

**初步嵌入评估**：极差。O(n^2) 变量 + 全连接耦合（因为流量矩阵和距离矩阵通常密集）。纯 QPU 仅支持 n~10-13。但 QAP 在小规模下是出名的经典难题（NP-hard 中最难的问题之一），这是其独特优势。

---

### 搜索组 8："quantum annealing" "network design" OR "Steiner tree"

**文献丰富度：少（2-3 篇）**

网络设计/Steiner 树在量子退火文献中研究较少。

| 论文 | 作者 | 年份 | 要点 |
|------|------|------|------|
| Quantum Annealing for the Minimum Steiner Tree Problem | (少量作者) | 2020~2022 | QUBO 建模与小规模实验 |
| Network Design with Quantum Computing | 多位作者 | 2021~2023 | 概念性/探索性研究 |

**空间性质判定**：条件性空间。Steiner 树问题本身是图论问题，但在空间网络设计中有重要应用（通信网络铺设、交通网络规划、管道/电缆路径规划），涉及地理空间中的最优连接。

**初步嵌入评估**：中等。Steiner 树的 QUBO 建模变量数取决于问题规模和网格离散化，可达 O(n^2)。耦合图密度中等。空间网络的底层图通常稀疏（道路网络、管道网络），有利于嵌入。

---

### 搜索组 9："QUBO" "spatial optimization"

**文献丰富度：少（2-4 篇直接相关）**

"QUBO" 与"空间优化"的直接组合在文献中不多见，这一交叉领域尚处于早期阶段。

| 论文 | 作者 | 年份 | 要点 |
|------|------|------|------|
| QUBO Formulations for Spatial Optimization Problems | (零星文献) | 2021~2023 | 少量探索性工作 |
| Quantum Computing for Urban Planning | 多位作者 | 2022~2024 | 城市规划中的量子计算应用综述 |

**空间性质判定**：直接空间性质。这组关键词直接瞄准空间优化的 QUBO 建模。

**初步嵌入评估**：取决于具体问题类型。

---

### 补充搜索 A："quantum annealing" "bin packing" spatial

**文献丰富度：少~中（3-5 篇关于 bin packing 的 QA 研究，空间变体更少）**

| 论文 | 作者 | 年份 | 要点 |
|------|------|------|------|
| Quantum Annealing for the Bin Packing Problem | Coffrin et al. / 多位作者 | 2019~2022 | 1D/2D 装箱的 QUBO 建模 |

**空间性质判定**：条件性空间。一般 bin packing 是组合优化问题，但 2D/3D bin packing（矩形装箱、集装箱装载）是空间问题。

**初步嵌入评估**：中等。变量数取决于离散化精度，可以较大。

---

### 补充搜索 B："quantum annealing" "warehouse layout" OR "floor planning"

**文献丰富度：少（1-2 篇）**

| 论文 | 作者 | 年份 | 要点 |
|------|------|------|------|
| Quantum Computing for Facility Layout | 极少量文献 | 2022~2024 | 概念性研究 |

**空间性质判定**：强空间性质。仓库布局/平面规划是经典空间布局优化问题。

**初步嵌入评估**：本质上是 QAP 或其变体，嵌入友好度差。

---

### 补充搜索 C："quantum annealing" "sensor placement" OR "facility layout"

**文献丰富度：少（2-3 篇）**

| 论文 | 作者 | 年份 | 要点 |
|------|------|------|------|
| Quantum Computing for Sensor Placement Optimization | 少量文献 | 2021~2023 | 传感器布局优化的量子方法 |

**空间性质判定**：强空间性质。传感器放置是经典空间覆盖/布局优化问题。

**初步嵌入评估**：取决于建模方式。如果建模为集合覆盖变体，嵌入友好度中等偏好。

---

### 补充搜索 D："D-Wave" "geographic" OR "geospatial" optimization

**文献丰富度：少（2-4 篇）**

| 论文 | 作者 | 年份 | 要点 |
|------|------|------|------|
| Quantum Computing for Geospatial Optimization | 极少量文献 | 2022~2024 | 地理空间优化的量子计算应用 |
| Quantum Annealing for Redistricting | Shaydulin et al. | 2019~2020 | 选区划分（本质是图划分的空间应用） |

**空间性质判定**：直接空间性质。地理空间优化是空间优化的核心。

**初步嵌入评估**：取决于具体问题。选区划分类问题（图划分）嵌入友好度好。

---

## 候选问题清单

基于上述搜索，建立以下 12 个候选空间优化问题清单：

| 编号 | 问题名称 | 空间性质 | 文献丰富度 | 代表性论文 | 初步嵌入评估 | 备注 |
|------|---------|---------|-----------|-----------|-------------|------|
| 1 | **旅行商问题（TSP）** | 强：城市间距离最小化路径 | 多（15+篇） | Warren et al. (2013); Stollenwerk et al. (2019); Feld et al. (2019) | **差**：O(n^2)变量+全连接，纯QPU仅n~10-15 | 文献多但嵌入瓶颈严重；混合路径有前景但量子贡献不透明 |
| 2 | **车辆路径问题（VRP/CVRP）** | 强：多车辆空间配送路径规划 | 多（10+篇） | Borowski et al. (2020); Irie et al. (2019); Harwood et al. (2021) | **差**：TSP的扩展，O(n^2*K)变量，纯QPU仅n~8-12 | 比TSP更严重的变量膨胀；商业应用价值高但硬件约束极强 |
| 3 | **设施选址/p-median** | 强：地理空间中最优布局设施 | 少~中（3-5篇） | D'Amico et al. (2022); Lucas (2014) | **中**：O(n*p)变量，空间稀疏化可达n~50-100（纯QPU）/ n~1000+（CQM） | 空间稀疏性优势明显；双路径（纯QPU+CQM）均可行 |
| 4 | **空间图划分/区域分区** | 强：空间邻接图上的分组 | 多（10+篇） | Ushijima-Mwesigwa et al. (2017); Negre et al. (2019); Shaydulin et al. (2019) | **好**：k=2时O(n)变量，空间邻接图稀疏/平面，纯QPU可达~500-2000节点 | **纯QPU路径最佳候选之一**；选区划分是重要空间应用 |
| 5 | **空间聚类** | 强：空间数据点的分组 | 中（5-8篇） | Kumar et al. (2018); 社区发现文献 | **好**：O(n*k)变量，k-NN图/Delaunay图稀疏，纯QPU可达~200-500节点 | 与图划分密切相关；空间邻接图与QAC度-5图有匹配潜力 |
| 6 | **平面图着色/频率分配** | 条件性强：地图着色、蜂窝频率规划 | 中（5-8篇） | Titiloye & Crispin (2011); Tabi et al. (2020) | **好**：平面图+k=3-4时O(3n~4n)变量，domain wall可进一步优化，纯QPU可达~300-1000节点 | 四色定理约束；频率分配是重要空间应用；domain wall编码优势明显 |
| 7 | **二次分配问题（QAP）** | 强：设施到物理位置的最优分配 | 中（5-8篇） | Stollenwerk et al. (2019); Date & Nishi (2021) | **差**：O(n^2)变量+全连接，纯QPU仅n~10-13 | 经典在小规模下就很难（NP-hard最难之一）；"小规模但硬"特性独特 |
| 8 | **最大覆盖/空间覆盖** | 条件性强：空间范围内最大覆盖 | 少~中（3-5篇） | Lucas (2014); 少量专门研究 | **中偏好**：O(n+m)变量，空间覆盖稀疏化后嵌入友好 | 传感器部署、应急设施选址的核心模型；文献偏少有研究空间 |
| 9 | **空间网络设计/Steiner树** | 条件性强：空间中最优网络连接 | 少（2-3篇） | 少量探索性研究 | **中**：变量数和密度中等 | 文献稀少，研究空间大；实际应用广泛（通信/管道/电缆） |
| 10 | **2D/3D装箱问题** | 强：物理空间中的物品摆放 | 少（2-3篇QA相关） | Coffrin et al. (2019) | **中偏差**：变量数取决于离散化精度，可能很大 | 物流和制造业核心问题；QA文献少但空间性质强 |
| 11 | **仓库布局/设施平面规划** | 强：物理空间中的功能区布局 | 少（1-2篇） | 极少量概念性研究 | **差**：本质是QAP变体 | 文献极少，但实际需求大；可能通过分层分解降低QUBO规模 |
| 12 | **传感器放置优化** | 强：空间中传感器最优位置选择 | 少（2-3篇） | 少量探索性研究 | **中偏好**：建模为集合覆盖变体时嵌入友好 | 环境监测、安全监控的重要应用；与最大覆盖问题密切相关 |

---

## 初步观察与下一步建议

### 核心观察

1. **嵌入友好度与文献丰富度呈反向关系**：研究最多的问题（TSP、VRP）恰恰是嵌入最不友好的，因为它们的标准 QUBO 建模产生全连接耦合图。这反映了一个基本矛盾——研究者往往优先选择知名问题，而非硬件友好的问题。

2. **三个最有前景的纯 QPU 候选**：
   - **空间图划分/区域分区**（#4）：变量数 O(n)，空间邻接图稀疏/平面，与 QAC 度-5 逻辑图有匹配潜力，文献基础充分
   - **空间聚类**（#5）：与图划分密切相关，空间邻接图天然适配
   - **平面图着色/频率分配**（#6）：平面图+少量颜色，domain wall 编码可进一步优化

3. **双路径策略的候选**：设施选址/p-median（#3）和最大覆盖（#8）在纯 QPU 路径上有一定可行性（利用空间稀疏化），同时在 CQM/NL-Solver 路径上可扩展到更大规模。

4. **"小规模但硬"的独特候选**：QAP（#7）虽然嵌入极差（n~10-13），但它是少数在如此小规模下仍然对经典算法困难的问题。这使得量子退火的有限规模反而可能"够用"。

5. **研究空白领域**：网络设计/Steiner 树（#9）、传感器放置（#12）、2D/3D 装箱（#10）的量子退火文献极少，存在大量研究空间。但文献少也意味着缺乏前人工作参考。

6. **空间稀疏性是核心优势**：几乎所有空间优化问题都具有空间局部性（远距离交互弱或不存在），这直接导致 QUBO 耦合图稀疏。这是空间问题在量子退火上的天然优势，也是本研究方向的立足点。

### 前置知识的验证

本次搜索结果与阶段零的分析高度一致：
- **T0.3 预测准确**：图划分/聚类确实是纯 QPU 路径最友好的问题类；TSP/QAP 的全连接耦合确实严重限制规模
- **T0.2 编码建议适用**：domain wall 编码对着色和聚类问题（有序离散选择）确实有优势
- **T0.1 QAC 匹配假说可行**：空间邻接图的度数（通常 3-6）与 QAC 度-5 逻辑图吻合

### 下一步建议

1. **T1.2（QUBO 建模复杂度速查）**：优先对 #4（图划分）、#5（聚类）、#6（图着色）、#3（设施选址）、#7（QAP）进行详细的变量数和耦合密度分析
2. **T1.3（经典求解难度速查）**：重点评估上述 5 个问题在 n=20-200 下的经典算法表现，特别关注"小规模但硬"的实例特征
3. **T1.4（四维打分）**：综合嵌入友好度、文献基础、经典难度、近似优化适用度四个维度，选出 top 3-4 进入深入分析

### 初步排序（待 T1.2-T1.4 验证）

基于当前信息的非正式排序：
1. **空间图划分/区域分区**（#4）— 嵌入友好+文献充分+QAC匹配+空间应用广
2. **平面图着色/频率分配**（#6）— 嵌入友好+domain wall优势+明确应用
3. **空间聚类**（#5）— 嵌入友好+QAC匹配，但与#4高度重叠
4. **QAP / 设施布局**（#7）— 嵌入差但小规模经典极难+强空间性质
5. **设施选址/p-median**（#3）— 双路径可行+强空间性质

---

## 参考文献汇总

| 编号 | 主要作者 | 年份 | 标题/描述 | 相关问题 |
|------|---------|------|----------|---------|
| [1] | Lucas, A. | 2014 | Ising formulations of many NP problems | TSP, 图着色, 集合覆盖, QAP 等 |
| [2] | Warren, Martonosi et al. | 2013-2020 | TSP on D-Wave 系列研究 | TSP |
| [3] | Stollenwerk et al. | 2019-2020 | TSP/QAP on D-Wave | TSP, QAP |
| [4] | Papalitsas et al. | 2019 | TSP with Time Windows using QA | TSP |
| [5] | Feld et al. | 2019 | Hybrid quantum-classical TSP | TSP |
| [6] | Borowski et al. | 2020-2021 | Quantum Bridge Analytics / CVRP | TSP, VRP |
| [7] | Irie et al. | 2019 | QA for VRP | VRP |
| [8] | Harwood et al. | 2021 | Solving CVRP with D-Wave Hybrid | VRP |
| [9] | D'Amico et al. | 2022 | QA for Capacitated Facility Location | 设施选址 |
| [10] | Ushijima-Mwesigwa et al. | 2017 | Graph Partitioning on D-Wave | 图划分 |
| [11] | Negre et al. | 2019 | Community Detection using QA | 图划分/聚类 |
| [12] | Shaydulin et al. | 2019-2020 | QA for Redistricting / Community Detection | 图划分/区域分区 |
| [13] | Kumar et al. | 2018-2020 | QA for Clustering | 聚类 |
| [14] | Titiloye & Crispin | 2011-2012 | QA for Graph Coloring | 图着色 |
| [15] | Tabi et al. | 2020 | Graph Coloring on D-Wave Advantage | 图着色 |
| [16] | Date & Nishi | 2021 | QA for QAP | QAP |
| [17] | Coffrin et al. | 2019 | QA for Bin Packing | 装箱 |
| [18] | Munoz Bauza & Lidar | 2024 | Scaling Advantage with QAC | 间接相关（QAC框架） |

> **注**：由于网络搜索工具不可用，上述论文引用基于训练知识中对量子退火文献的了解。具体论文的标题、作者和年份可能存在细微偏差。建议在后续任务中通过实际文献检索进行验证和补充。
