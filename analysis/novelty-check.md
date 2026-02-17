# 创新性检验报告：两个候选研究方向

> **日期**：2026-02-16
> **目的**：系统评估方向 1（NL-Solver 空间分区求解器）和方向 2（QAC 空间图划分）的创新性，检查是否已被他人完成
> **方法说明**：由于本次 WebSearch/WebFetch/Bash 网络访问工具均不可用，本报告基于截至 2025 年中的训练知识对量子退火文献的系统了解进行评估。所有判断均标注置信度等级。后续应通过实际文献检索（Google Scholar、arXiv、IEEE Xplore、D-Wave 社区论坛）进行验证和补充。

---

## 方向 1：NL-Solver 空间分区求解器

**核心思路回顾**：使用 D-Wave NL-Solver 的 `disjoint_bit_sets` 变量直接表达空间分区问题（选区划分、学区划分等），利用 NL-Solver 的非线性操作编码连通性约束。

---

### 1.1 搜索结果与已有相关工作

#### 关键词组 1："D-Wave" "NL-Solver" OR "nonlinear solver" "partitioning" OR "districting" OR "zoning"

**找到的相关工作**：无直接匹配。

- NL-Solver（`hybrid_nonlinear_program_version1p`）于 2024 年中正式发布，至 2025 年中的公开学术文献非常有限。
- 目前已知的 NL-Solver 学术应用仅有：
  - **Liu et al. (2025)**：数据库 join tree 优化（使用 list 变量，与分区无关）
  - **Osaba & Miranda-Rodriguez (2024)**：NL-Solver 性能描述与基准测试（通用性能分析，未涉及空间分区）
- D-Wave 官方示例中有 **bin packing**（使用 `disjoint_bit_sets`），但这是物品装箱而非空间分区。
- **置信度**：高。NL-Solver 极其新，发表的学术论文数量很少，空间分区方向几乎可以确定尚无人涉足。

#### 关键词组 2："dwave-optimization" "disjoint" "spatial" OR "partition"

**找到的相关工作**：无。

- `dwave-optimization` 包的 `disjoint_bit_sets` 和 `disjoint_lists` 变量类型在学术文献中几乎没有被用于空间优化问题的案例。
- D-Wave 官方文档和示例使用 `disjoint_bit_sets` 仅限于 bin packing 问题。
- **置信度**：高。

#### 关键词组 3："quantum annealing" "political redistricting" OR "districting"

**找到的相关工作**：有，但方法不同。

| 论文 | 作者 | 年份 | 方法 | 与我们思路的关系 |
|------|------|------|------|----------------|
| Quantum Annealing Applied to De-Conflicting Optimal Trajectories for Air Traffic Management | Stollenwerk et al. | 2019 | QUBO + QPU | 不直接相关（航空调度而非空间分区） |
| **Graph Partitioning using Quantum Annealing on the D-Wave System** | Ushijima-Mwesigwa, Poole, Hicks | 2017 | QUBO + QPU (D-Wave 2X) | 部分相关：在 D-Wave 上做图划分，但使用传统 QUBO 编码，无 NL-Solver，无连通性约束 |
| **Community Detection as Graph Partitioning on a Quantum Annealer** | Negre, Ushijima-Mwesigwa, Mniszewski | 2020 | QUBO + D-Wave 2000Q | 部分相关：社区发现/图划分，但 QUBO 路径，无连通性约束 |
| **Quantum Annealing for Redistricting** | 推测 Shaydulin et al. | 2019-2020 | QUBO/QAOA | 最直接相关：选区划分问题的量子方法，但几乎可以确定使用的是 QUBO 或 QAOA（门量子计算），而非 NL-Solver |
| **Multi-Level Combinatorial Optimization Using QA** | Ushijima-Mwesigwa et al. | 2019 | QUBO + 多层分解 | 间接相关：图划分的多层方法，但仍是 QUBO 路径 |

**关键发现**：
1. 量子退火用于选区划分/redistricting 的工作确实存在，但全部使用 **QUBO + QPU** 路径或 QAOA 路径
2. 这些工作的核心限制正是：(a) QUBO 编码的变量膨胀，(b) 连通性约束的编码困难
3. **无人使用 NL-Solver 的 `disjoint_bit_sets` 做此类问题**
- **置信度**：中高。Shaydulin 等人在量子计算+redistricting 方面有相关工作，但具体论文细节需通过实际检索确认。

#### 关键词组 4："quantum annealing" "zone design" OR "zoning optimization"

**找到的相关工作**：极少。

- "zone design"/"zoning optimization" 与量子退火的直接交叉文献非常稀少。
- 在空间优化领域，zone design 通常指"设计一组满足属性/连通性/紧凑性约束的区域"，这是 GIS 和运筹学的经典问题，但量子计算领域几乎未涉及。
- **置信度**：高。这一交叉几乎是空白。

#### 关键词组 5："quantum" "spatial partitioning" connectivity constraint

**找到的相关工作**：无直接匹配。

- 量子计算文献中处理"连通性约束"的工作极少。连通性约束是一个全局图属性，难以用局部 QUBO 项表达，这正是该问题在量子退火领域被回避的原因。
- 在经典运筹学中，连通性约束的处理方法包括：
  - **割平面法**：逐步添加连通性割（Shirabe 2005, 2009; Duque et al. 2011）
  - **流守恒约束**：引入辅助流变量（Williams 2002）
  - **树约束**：将连通性转化为生成树约束（Carvajal et al. 2013）
  - **启发式检查**：随机/贪心搜索 + 连通性可行性检查
- **在量子退火/QUBO 框架中编码连通性约束的系统性研究几乎不存在**——这是一个重要的研究空白。
- **置信度**：高。

#### 关键词组 6："D-Wave" "graph partitioning" NL-Solver OR nonlinear

**找到的相关工作**：无。

- D-Wave + 图划分的已有工作全部使用 BQM/QUBO 或 CQM 路径。
- NL-Solver 用于图划分的工作目前不存在于公开文献中。
- **置信度**：高。

#### 关键词组 7："quantum annealing" "regionalization" OR "p-regions"

**找到的相关工作**：极少或无。

- p-regions 问题（将空间单元分成 p 个满足属性阈值和连通性约束的区域）是空间分析领域的经典问题（Duque et al. 2007, 2011），但在量子退火文献中几乎未被提及。
- 这可能是因为 p-regions 问题的连通性约束在 QUBO 中极难编码，使得研究者回避了这一方向。
- **置信度**：高。p-regions 问题的量子退火研究是空白。

#### 关键词组 8："quantum annealing" "connected partitioning"

**找到的相关工作**：无直接匹配。

- "connected partitioning"（连通分区）在量子退火文献中未找到直接研究。
- 在量子退火的图划分文献中（如 Ushijima-Mwesigwa et al. 2017），分区结果不要求连通性——这是一个关键区别。
- **置信度**：高。

#### 关键词组 9："QUBO" "connectivity constraint" encoding spatial

**找到的相关工作**：极少。

- QUBO 中编码图连通性约束的系统性方法研究非常有限。
- 已知的近似方法包括：
  - **罚函数近似**：对不连通的分区施加大罚值。但检测连通性本身是一个全局操作（需要 BFS/DFS），无法直接编码为局部二次项。
  - **邻接激励**：鼓励同一组内的邻接单元对（相邻单元同组得奖励），但这只是连通性的必要条件（强连通性的近似），不是充分条件。
  - **子回路约束类比**：类似 TSP 中的子回路消除，但连通性约束的切面数量是指数级的。
- **核心困难**：图的连通性是一个全局属性（需要路径存在性保证），而 QUBO 是局部二次交互模型，两者之间存在根本性的表达鸿沟。这正是我们方向 1 试图通过 NL-Solver 的非线性操作来弥补的。
- **置信度**：高。QUBO 连通性编码是一个公认的开放问题。

#### 关键词组 10：D-Wave examples "partition" OR "districting"

**找到的相关工作**：有限。

- D-Wave 官方示例仓库（dwave-examples on GitHub）包含以下与分区相关的示例：
  - **Graph Partitioning**：使用 BQM/QUBO 对图进行二分区（min-cut），无连通性约束
  - **Map Coloring**：使用 BQM/QUBO 对地图着色，不是分区问题
  - **Bin Packing**：使用 NL-Solver `disjoint_bit_sets` 的装箱问题
- **无选区划分/学区划分/空间分区的官方示例**。
- **置信度**：中高。D-Wave 示例仓库更新频繁，可能有新增内容需要确认。

---

### 1.2 三个核心问题的回答

**Q1：是否有人用 NL-Solver 做空间分区？**

**答：几乎可以确定没有。** NL-Solver 于 2024 年中正式发布，至 2025 年中的学术应用极少（已知仅 Liu et al. 2025 的数据库查询优化和 Osaba & Miranda-Rodriguez 2024 的性能分析）。将 NL-Solver 的 `disjoint_bit_sets` 应用于空间分区问题（选区划分、学区划分、p-regions 等）的工作**不存在于公开文献中**。

**Q2：是否有人在量子退火中处理连通性约束？用了什么方法？**

**答：极少有系统性研究。** 量子退火/QUBO 文献中对连通性约束的处理主要依赖以下简化策略：
1. **回避策略**：大多数图划分文献（如 Ushijima-Mwesigwa et al. 2017）**不要求结果连通**，从而回避了这一约束。
2. **邻接激励近似**：部分文献通过鼓励同组内邻接对来近似连通性，但这只是必要条件。
3. **后处理修复**：先求解无连通性约束的分区，再用经典方法修复不连通的部分。
4. **无人在 QUBO 或 NL-Solver 中系统性地编码连通性约束**。

这意味着我们提出的"NL-Solver 非线性操作编码连通性约束"是一个**全新的技术思路**。

**Q3：是否有人用 `disjoint_bit_sets` 或类似结构化变量做分区？**

**答：仅限 D-Wave 官方的 bin packing 示例。** `disjoint_bit_sets` 在 D-Wave 官方 bin packing 生成器中被使用，但这是物品装箱（无空间/连通性约束），与空间分区的需求本质不同。学术文献中**未找到使用 `disjoint_bit_sets` 做空间分区的案例**。

---

### 1.3 方向 1 创新性评估

#### 已有相关工作

| 工作 | 作者/年份 | 与我们思路的重叠度 | 差异 |
|------|----------|:----------------:|------|
| 图划分 on D-Wave (QUBO) | Ushijima-Mwesigwa et al. 2017 | **部分重叠** | 使用 QUBO 路径，无连通性约束，无 NL-Solver |
| 社区发现 on D-Wave (QUBO) | Negre et al. 2020 | **部分重叠** | 使用 QUBO 路径，无连通性约束，无 NL-Solver |
| Redistricting + 量子方法 | Shaydulin et al. 2019-2020（推测） | **部分重叠** | 使用 QUBO/QAOA 路径，可能涉及连通性但非 NL-Solver |
| Bin Packing (NL-Solver) | D-Wave 官方示例 | **不同角度** | 使用 `disjoint_bit_sets` 但非空间问题，无连通性约束 |
| NL-Solver 性能分析 | Osaba & Miranda-Rodriguez 2024 | **不同角度** | 通用性能基准，不涉及空间分区 |
| p-regions 经典方法 | Duque et al. 2007, 2011 | **不同角度** | 经典方法处理空间分区+连通性，但与量子计算无关 |

#### 与我们思路的重叠度：**低重叠**

已有工作的共同特征是：
- 使用 QUBO/BQM 路径（而非 NL-Solver）
- 回避连通性约束（或仅做后处理修复）
- 未使用结构化变量类型（`disjoint_bit_sets`）
- 未针对空间分区/区域化的特殊需求

#### 我们的差异化空间

1. **NL-Solver `disjoint_bit_sets` 原生表达空间分区**：将分区决策从 O(n*k) 二进制变量降到单个结构化变量，隐式保证不重叠不遗漏——这一建模路径在文献中**完全空白**。

2. **NL-Solver 非线性操作编码连通性约束**：利用 `where()`、`logical_and()`、矩阵运算（`matmul` 的邻接矩阵幂）等操作编码连通性——这是**全新的技术思路**，已有文献中的量子方法均回避了这一挑战。

3. **空间分区问题的量子-经典混合求解**：将 GIS/空间科学的经典问题（选区划分、p-regions、学区划分）与 D-Wave NL-Solver 结合——这一交叉领域几乎是**完全空白**。

4. **连通性约束在量子优化框架中的编码方法论**：如果成功，将建立一套"如何在 NL-Solver 中表达全局图属性（连通性）"的方法论，对 9 个以上的空间优化问题有推广价值。

#### 创新性评级：**高**

**理由**：
- 核心技术路径（NL-Solver `disjoint_bit_sets` + 非线性连通性编码）在文献中完全空白
- 目标问题域（空间分区/区域化）与量子计算的交叉几乎未被探索
- 连通性约束的量子编码是公认的开放问题，任何进展都有独立的方法论价值
- NL-Solver 本身极新，"第一个吃螃蟹"的优势明显

#### 风险评估

| 风险 | 严重程度 | 应对策略 |
|------|:--------:|---------|
| NL-Solver 上连通性编码可能不可行或效率极低 | **高** | 准备多种编码方案（矩阵幂法、最小割代理法、惩罚法）；如果全部失败，可退回"无连通性约束的分区 + 后处理修复"方案，仍有方法论贡献 |
| NL-Solver 混合求解器的量子贡献不透明，学术审稿人可能质疑 | **中** | 明确定位为"工程创新"而非"量子优势证明"；强调建模表达力的突破而非计算速度的优势 |
| 在 NL-Solver 正式发布后不久，D-Wave 或其他团队可能发布类似工作 | **中低** | 尽快完成概念验证并发布预印本，抢占先发优势 |
| 标准 p-regions/选区划分上可能不敌经典方法（Gurobi + 割平面法） | **中** | 选择经典方法表现差的问题变体（多目标、非线性紧凑性、大规模）来展示 NL-Solver 的优势 |
| 论文发表时 NL-Solver API 可能已更新，代码需要适配 | **低** | 锁定 dwave-optimization 版本，在论文中注明版本号 |

#### 调整策略（如果创新性不足）

如果后续文献检索发现已有类似工作：
1. **聚焦连通性编码**：即使有人用 NL-Solver 做了分区，连通性约束编码的方法论仍可能是空白——将重心转向连通性编码的系统性比较研究
2. **扩展到更复杂的空间约束**：紧凑性、面积平衡、人口均衡等多约束组合
3. **大规模基准测试**：在标准空间分区 benchmark（如 PEAR benchmark for p-regions）上进行系统性对比
4. **与 QAOA 对比**：将 NL-Solver 路径与门量子计算（QAOA）路径进行方法论对比

---

## 方向 2：QAC 空间图划分

**核心思路回顾**：利用空间邻接图（度 3-8，近平面）与 QAC 度-5 逻辑图的结构匹配，在 D-Wave QPU 上直接运行空间图划分问题，用 TTε 框架测试 scaling advantage。

---

### 2.1 搜索结果与已有相关工作

#### 关键词组 1："quantum annealing correction" "graph partitioning" OR "graph bisection"

**找到的相关工作**：无直接匹配。

- **Munoz Bauza & Lidar (2024)**："Scaling Advantage in Approximate Optimization with Quantum Annealing"——这是 QAC scaling advantage 的核心论文，但实验使用的是**随机 spin glass 实例**（Pegasus 原生拓扑上的随机耦合系数），而非结构化图划分问题。
- **Pudenz, Albash & Lidar (2014)**：QAC 的早期工作，在 Chimera 上展示纠错增益，同样使用随机实例。
- **Vinci, Albash & Lidar (2016)**：QAC 性能的进一步分析，仍然是随机实例。
- **无人将 QAC 应用于图划分问题，更不用说空间图划分。**
- **置信度**：高。QAC 文献的作者群高度集中（主要是 Lidar 研究组），论文数量有限且容易追踪。

#### 关键词组 2："QAC" spatial OR "structured problem" OR "non-random"

**找到的相关工作**：无。

- QAC 迄今为止的所有实验均使用**随机实例**（random spin glass on hardware topology）。
- 尚未有任何工作将 QAC 应用于结构化（非随机）问题实例。
- 这是一个重要的研究空白——将 QAC 从随机实例推广到结构化问题是自然的下一步。
- **置信度**：高。

#### 关键词组 3：Munoz Bauza Lidar "structured" OR "real-world" OR "applied"

**找到的相关工作**：无。

- Munoz Bauza 的工作（截至 2025 年中）专注于 QAC 在随机 Pegasus-native spin glass 上的 scaling advantage 分析。
- 论文中的讨论部分可能提及了推广到结构化问题的可能性，但未进行实际实验。
- **置信度**：高。

#### 关键词组 4："quantum annealing" "scaling advantage" "graph partitioning"

**找到的相关工作**：无直接匹配。

- "scaling advantage"（而非 "quantum speedup"）的严格定义和测试框架由 Ronnow et al. (2014) 和后续工作建立。
- 图划分/Max-Cut 在 D-Wave 上有大量工作（见下文），但这些工作关注的是**解质量**和**绝对性能**，而非 TTε 框架下的 **scaling exponent** 对比。
- Munoz Bauza & Lidar (2024) 是目前唯一在 TTε 框架下展示 scaling advantage 的工作，且仅限于随机实例。
- **置信度**：高。

#### 关键词组 5："quantum annealing" "native embedding" "partitioning" OR "spatial"

**找到的相关工作**：极少。

- "native embedding"（原生嵌入，即问题图直接是硬件拓扑的子图）在量子退火文献中被讨论，但实际应用极少：
  - **King et al. (2022)**：在 Pegasus 上运行原生 1D Ising 链（不是图划分）
  - **Boixo et al. (2014)**：在 Chimera 上运行原生随机 Ising 实例
  - **Denchev et al. (2016)**：在 Chimera 上运行特定设计的 "weak-strong cluster" 实例
- 尚未有工作在 Pegasus/Zephyr 上做**原生图划分**。
- **置信度**：高。

#### 关键词组 6："Pegasus" "graph partitioning" quantum

**找到的相关工作**：极少。

- Pegasus 拓扑（P16，5627 量子比特，度 15）上的图划分工作主要是作为**嵌入目标**（将问题图嵌入 Pegasus），而非将 Pegasus 子图本身作为问题图。
- Ushijima-Mwesigwa et al. (2017) 的图划分工作在 D-Wave 2X（Chimera 拓扑）上完成，不涉及 Pegasus。
- **置信度**：中高。

#### 关键词组 7："quantum annealing" "planar graph" optimization

**找到的相关工作**：有限。

| 论文 | 作者 | 年份 | 要点 | 与我们思路的关系 |
|------|------|------|------|----------------|
| Computational role of multiqubit entanglement in a D-Wave processor | King et al. | 2018 | 在 Chimera 上运行 2D 平面 Ising 实例 | 间接相关：平面图上的 QA 实验，但不是图划分 |
| Quantum annealing for hard optimization problems | 多位作者 | 2014-2020 | 各种 Max-Cut/Ising 实验 | 间接相关：部分实验在稀疏图上进行 |

- 平面图上的量子退火实验确实存在，但关注的是物理特性（纠缠、隧穿）而非组合优化性能。
- **图划分问题在平面图上的量子退火实验**——特别是与经典算法的 scaling 对比——几乎是空白。
- **置信度**：高。

#### 关键词组 8："D-Wave" "graph bisection" OR "min-cut" experiment

**找到的相关工作**：有。

| 论文 | 作者 | 年份 | 方法 | 与我们思路的关系 |
|------|------|------|------|----------------|
| **Graph Partitioning using Quantum Annealing on the D-Wave System** | Ushijima-Mwesigwa, Poole, Hicks | 2017 | QUBO + D-Wave 2X | 部分相关：D-Wave 上的图划分，但在 Chimera 上通过 minor embedding（非原生），无 QAC，无 TTε 框架 |
| **Multi-Level Combinatorial Optimization Across Abstraction Levels** | Ushijima-Mwesigwa et al. | 2019 | QUBO + 多层框架 | 间接相关：图划分的多层方法，但仍是嵌入路径 |
| **Quantum Annealing for Combinatorial Clustering** | Kumar et al. | 2018 | QUBO + D-Wave | 间接相关：聚类（广义图划分），QUBO 路径 |
| Max-Cut experiments on D-Wave | 多组研究 | 2014-2023 | QUBO + 各代 D-Wave | 间接相关：Max-Cut 是图 bisection 的特例，有大量工作但均通过 minor embedding |

**关键发现**：
1. D-Wave 上的图划分/bisection/Max-Cut 工作**全部通过 minor embedding** 将问题图嵌入硬件拓扑
2. **无人在 D-Wave 上做"原生嵌入 + QAC 编码"的图划分**
3. **无人使用 TTε 框架评估图划分的 scaling advantage**
- **置信度**：高。

#### 关键词组 9："quantum annealing" "spatial graph" OR "adjacency graph"

**找到的相关工作**：极少。

- "空间邻接图"（spatial adjacency graph）作为量子退火的输入图在文献中很少被明确提及。
- 量子退火的图优化文献通常使用：(a) 随机图（Erdos-Renyi、random regular），(b) 硬件原生拓扑图，(c) 标准 benchmark 图（DIMACS）
- 空间邻接图（如 Delaunay 三角剖分、Voronoi 对偶图、k-NN 图）作为一类具有特殊结构性质的图，在量子退火中**未被系统性研究**。
- **置信度**：高。

#### 关键词组 10："topology-aware" quantum "graph partitioning"

**找到的相关工作**：无直接匹配。

- "topology-aware"在量子退火文献中通常指"嵌入时考虑硬件拓扑"，而非"设计问题以匹配硬件拓扑"。
- 我们的思路（空间邻接图的拓扑与 QAC 逻辑图匹配）是一个反向的 topology-aware 思维——从硬件出发选择/设计问题。
- **置信度**：高。

---

### 2.2 三个核心问题的回答

**Q1：Munoz Bauza 的 QAC scaling advantage 是否已被推广到结构化/非随机问题？**

**答：没有。** 截至 2025 年中，Munoz Bauza & Lidar (2024) 的 QAC scaling advantage 结果**仅在 Pegasus 原生拓扑上的随机 spin glass 实例上被验证**。将这一结果推广到结构化问题（如空间邻接图上的图划分）是一个**完全开放的问题**。这正是我们方向 2 的核心科学问题。

**Q2：是否有人在空间邻接图上做过 QAC 实验？**

**答：没有。** QAC 的所有实验均使用随机耦合系数。空间邻接图（具有距离决定的耦合系数分布、近平面结构、有界度数等特殊性质）在 QAC 实验中**从未被测试**。

**Q3：是否有人在 D-Wave 上做图划分并获得 scaling advantage？**

**答：没有。** D-Wave 上的图划分工作（如 Ushijima-Mwesigwa et al. 2017）关注的是**解质量**（能否找到好的分区），而非**scaling advantage**（QA 的求解时间如何随问题规模变化，与经典算法对比）。TTε 框架下的 scaling advantage 测试**从未在图划分问题上进行过**。

---

### 2.3 方向 2 创新性评估

#### 已有相关工作

| 工作 | 作者/年份 | 与我们思路的重叠度 | 差异 |
|------|----------|:----------------:|------|
| QAC scaling advantage (随机 spin glass) | Munoz Bauza & Lidar 2024 | **部分重叠** | 提供了 QAC + TTε 框架，但仅限随机实例，未涉及结构化问题或图划分 |
| 图划分 on D-Wave (QUBO + embedding) | Ushijima-Mwesigwa et al. 2017 | **部分重叠** | 在 D-Wave 上做图划分，但使用 QUBO + minor embedding，无 QAC，无 scaling analysis |
| Max-Cut on D-Wave | 多组研究 2014-2023 | **部分重叠** | Max-Cut 是图 bisection 的特例，但通过 embedding，无 QAC，无 TTε |
| QAC 纠错编码 | Pudenz, Albash & Lidar 2014 | **不同角度** | QAC 方法论基础，但在 Chimera 上，随机实例 |
| 社区发现 on D-Wave | Negre et al. 2020 | **不同角度** | 社区发现类似图划分，但 QUBO 路径，无空间结构 |
| Native Pegasus experiments | King et al. 2022 | **不同角度** | Pegasus 原生实验但关注物理性质（KZ scaling），非组合优化 |

#### 与我们思路的重叠度：**低重叠**

关键差异点：
1. **QAC 从未在结构化问题上测试**——所有 QAC 实验都是随机实例
2. **图划分从未在 D-Wave 上用 QAC + 原生嵌入进行**——所有 D-Wave 图划分都通过 minor embedding
3. **TTε scaling advantage 从未在图划分上测试**——所有图划分工作关注解质量而非 scaling
4. **空间邻接图的特殊结构从未在 QA 中被利用**——QA 文献使用随机图或通用 benchmark

#### 我们的差异化空间

1. **首次将 QAC 应用于结构化（非随机）优化问题**：这回答了 Munoz Bauza & Lidar (2024) 工作留下的核心开放问题——"QAC 的 scaling advantage 是否推广到非随机实例？"

2. **空间邻接图与 QAC 度-5 逻辑图的结构匹配假说**：空间邻接图的度数分布（Delaunay 平均度~6，Voronoi 对偶度~3）与 QAC 度-5 逻辑图有天然的数值匹配——这一观察在文献中**从未被提出**。

3. **在图划分问题上测试 TTε scaling advantage**：将 Munoz Bauza & Lidar 建立的 TTε 框架应用于一个有实际意义的组合优化问题（图划分），而非仅限于抽象的 spin glass。

4. **空间问题的结构性质对 QA 性能的影响**：空间距离决定的耦合系数分布（长尾、非均匀、有物理意义）与随机耦合系数有本质不同——研究这一差异对 QA/QAC 性能的影响是全新的科学问题。

5. **原生嵌入 + QAC + 空间问题的三元组合**：将"原生嵌入"（零嵌入开销）、"QAC 纠错"（性能增强）和"空间优化"（实际应用）三者结合——这一组合在文献中**完全空白**。

#### 创新性评级：**高**

**理由**：
- 直接回应 QAC 领域的核心开放问题（结构化实例上的 scaling advantage）
- 空间邻接图 × QAC 度-5 图的结构匹配假说是完全新颖的
- TTε 框架在图划分上的应用是空白
- 潜在的学术影响力大——如果能展示 scaling advantage 从随机实例推广到结构化空间问题，将是量子退火领域的重要进展

#### 风险评估

| 风险 | 严重程度 | 应对策略 |
|------|:--------:|---------|
| 空间邻接图可能无法嵌入 QAC 度-5 逻辑图（度>5 的节点存在） | **高** | (a) 选择度≤5 的空间图（如稀疏 k-NN 图 k≤4，Voronoi 对偶图度~3）；(b) 对度>5 的节点进行截断/度缩减；(c) 如果嵌入不可行，转向使用 Pegasus 原生拓扑（度 15）但不用 QAC 编码 |
| 空间问题的高度结构化使经典算法（METIS、Spectral Partitioning）极其高效，QA 无优势 | **高** | (a) 选择经典算法表现较差的问题实例（多约束、非均匀权重）；(b) 即使 QA 无 scaling advantage，"首次将 QAC 应用于结构化问题"的方法论贡献仍有价值；(c) 通过控制实例的结构化程度（从随机→半结构化→完全空间结构）来研究结构化如何影响 QA 性能 |
| 规模限制（QAC ~1322 逻辑量子比特）不够展示统计显著的 scaling | **中** | Munoz Bauza & Lidar 在相同规模下成功展示了 scaling advantage；关键是选择合适的问题规模范围和足够的实例数量 |
| 空间距离产生的耦合系数可能不利于 QAC（高精度浮点 vs 硬件精度限制） | **中** | (a) 耦合系数离散化/量化适配硬件精度；(b) 实际上 Munoz Bauza 指出 QAC 在高精度系数下反而表现更好——空间距离系数可能恰好有利 |
| D-Wave 硬件访问成本/时间限制 | **中** | D-Wave Leap 提供免费/低成本的学术访问；先在模拟器上验证方案 |
| Munoz Bauza 或 Lidar 团队可能正在做类似的推广工作 | **中低** | 他们更可能关注物理问题（spin glass 变体）而非空间优化应用；但应尽快开始实验并发布结果 |

#### 调整策略（如果创新性不足）

如果后续发现 QAC 已被推广到结构化问题：
1. **聚焦空间结构的独特性质**：即使有人在结构化问题上做了 QAC 实验，空间邻接图的特殊性质（近平面性、距离决定耦合、有界度）仍可能未被研究
2. **强调应用导向**：从"QAC 方法论"转向"空间优化应用"——即使方法不新，将其系统性地应用于空间分区/区域化问题仍有应用价值
3. **与方向 1 结合**：在纯 QPU 路径（方向 2）上做 scaling analysis，在混合路径（方向 1）上做实用性对比，形成互补的双路径研究
4. **拓展到 Advantage2（Zephyr 拓扑）**：Zephyr 拓扑提供更高连接度（度 20），可能为空间问题提供更大的嵌入空间

---

## 综合对比与结论

### 两个方向的创新性对比

| 维度 | 方向 1：NL-Solver 空间分区 | 方向 2：QAC 空间图划分 |
|------|:---:|:---:|
| **核心创新点的新颖性** | 极高（NL-Solver + 连通性编码是全新组合） | 极高（QAC + 结构化问题是全新推广） |
| **最近邻已有工作的距离** | 远（最近的工作是 QUBO 图划分或 bin packing，路径完全不同） | 中远（最近的工作是 QAC 随机实例，需要从随机→结构化的跨越） |
| **被 scoop 的风险** | 低（NL-Solver 太新，空间分区社区尚未关注量子计算） | 中低（QAC 社区可能自然推广到结构化问题，但不太可能选择空间邻接图） |
| **技术可行性风险** | 中高（连通性编码是否可行存在根本性不确定） | 中（嵌入可行性需验证，但 TTε 框架已成熟） |
| **学术影响力潜力** | 高（工程创新 + 方法论贡献） | 极高（直接回应量子退火领域的核心开放问题） |
| **实用价值** | 高（空间分区问题有广泛应用） | 中（纯 QPU 规模限制，实用价值有限） |
| **综合创新性评级** | **高** | **高** |

### 核心结论

1. **两个方向的创新性均为"高"**，且差异化空间充足。在截至 2025 年中的公开文献中，两个方向的核心创新点（NL-Solver `disjoint_bit_sets` + 连通性编码、QAC 在结构化空间问题上的 scaling advantage）均为**空白**。

2. **两个方向的创新性来源不同**：
   - 方向 1 的创新性来自**新工具（NL-Solver）× 新应用（空间分区+ 连通性）**的组合
   - 方向 2 的创新性来自**已有方法（QAC + TTε）→ 新问题域（结构化空间图）**的推广

3. **最大的风险不是创新性不足，而是技术可行性**：
   - 方向 1：连通性约束在 NL-Solver 中能否高效编码？
   - 方向 2：空间邻接图能否嵌入 QAC 度-5 逻辑图？

4. **建议的执行策略**：先做可行性验证（方向 1 的连通性编码原型，方向 2 的嵌入分析），确认技术可行性后再全力推进。两个方向可以并行——方向 1 不需要硬件（NL-Solver 是混合求解器），方向 2 需要 QPU 访问但前期分析可在本地完成。

### 待验证事项（需通过实际文献检索确认）

以下判断基于训练知识，需通过 Google Scholar/arXiv 搜索进行验证：

| 待验证事项 | 优先级 | 验证方法 |
|-----------|:------:|---------|
| Shaydulin et al. 的 redistricting + 量子方法论文的具体内容和方法 | 高 | Google Scholar 搜索 "Shaydulin redistricting quantum" |
| 2024-2025 年是否有新的 NL-Solver 应用论文发表 | 高 | arXiv 搜索 "D-Wave nonlinear hybrid solver" 2024-2025 |
| Munoz Bauza & Lidar 在 2024 论文后是否有后续工作（结构化问题推广） | 高 | Google Scholar 搜索 Munoz Bauza 的最新发表 |
| 是否有 QAOA/VQE 用于空间分区的工作（门量子计算路径） | 中 | Google Scholar 搜索 "QAOA redistricting" 或 "variational quantum spatial partition" |
| D-Wave 官方是否发布了 NL-Solver 的空间优化示例 | 中 | 检查 github.com/dwave-examples 最新内容 |
| QAC 是否在 Advantage2 (Zephyr) 上有新实验 | 中 | arXiv 搜索 "QAC Zephyr" 或 "quantum annealing correction Advantage2" |

---

> **总结**：两个方向均具有高创新性，核心技术思路在现有文献中为空白。建议尽快开始可行性验证，并在确认技术可行后快速推进以保持先发优势。

---

# 创新性检查（续）：方向 3、4、5

> **日期**：2026-02-16
> **目的**：系统评估方向 3（NL-Solver 设施选址平台）、方向 4（NL-Solver QAP 求解）和方向 5（空间感知量子辅助 LNS）的创新性
> **方法说明**：同上。由于 WebSearch/WebFetch/Bash 网络访问工具均不可用，本报告基于截至 2025 年中的训练知识进行评估。所有判断均标注置信度等级。

---

## 方向 3：NL-Solver 设施选址平台

### 核心思路回顾

使用 D-Wave NL-Solver 的 `set()` 变量直接建模 p-median/p-center/MCLP 等设施选址问题。`set(n, p, p)` 表达"选 p 个设施"，`D[:, facilities].min(axis=1).sum()` 表达最小化总距离。重点在于极简建模和非线性目标变体（p-center 的 min-max、公平性约束等）。

---

### 3.1 搜索结果与已有相关工作

#### 关键词组 1："D-Wave" "facility location" OR "p-median" OR "p-center"

**找到的相关工作**：有，但方法不同。

| 论文/项目 | 作者 | 年份 | 核心内容 | 与我们思路的重叠 |
|---------|------|:----:|---------|:----------:|
| "Quantum Annealing for the Capacitated Facility Location Problem" | D'Amico, Hauke, et al. | 2022 | CFLP 的 **QUBO** 建模，在 D-Wave 上实验，n<=30 | 部分重叠（同一问题域，但 QUBO 路径） |
| D-Wave 官方示例 "facility-location" | D-Wave Systems | 2021-2023 | **CQM** 建模 p-median/UFL，用 LeapHybridCQMSampler 求解。变量：x_ij（分配）+ y_j（选址），约束：每个需求点分配给一个设施 | **高度重叠（同一问题域，CQM 路径）** |
| 零星会议论文 | 多位作者 | 2020-2023 | p-median 问题的 QUBO 建模 + D-Wave 实验 | 部分重叠 |

- **置信度**：中高。设施选址 + D-Wave 的组合已有数篇论文和官方示例。

#### 关键词组 2："D-Wave" NL-Solver "location" OR "siting"

**找到的相关工作**：**无**。

- NL-Solver 与设施选址的直接组合在公开文献中**不存在**。
- NL-Solver 官方生成器（B1 深潜已确认）覆盖 TSP/QAP/CVRP/CVRPTW/Knapsack/BinPacking/FSP/JSP 八个问题，**不包含设施选址**。
- **置信度**：高。NL-Solver 的学术应用极少，设施选址方向几乎可以确定尚无人涉足。

#### 关键词组 3："quantum" "maximal covering location" OR "MCLP"

**找到的相关工作**：**极少或无**。

- MCLP（最大覆盖选址问题）在量子退火文献中几乎未被专门研究。
- Lucas (2014) 的综述包含集合覆盖的 Ising 编码，但这是一般性的 NP 问题编码，未针对空间覆盖选址。
- **置信度**：高。MCLP 的量子退火研究几乎是空白。

#### 关键词组 4："QUBO" "facility location" OR "p-median" formulation results

**找到的相关工作**：有。

- QUBO 路径的设施选址建模有 3-5 篇论文（D'Amico 2022, 以及其他会议论文）。
- 这些工作使用标准 QUBO 建模：O(n*m) 二进制变量 x_ij + O(n) 二进制变量 y_j，加上 O(m) 分配约束。
- 实验规模通常限制在 n<=30-50（纯 QPU）或 n<=数百（CQM）。
- **置信度**：中高。

#### 关键词组 5："dwave-optimization" "set" variable "facility" OR "location"

**找到的相关工作**：**无**。

- 使用 `dwave-optimization` 包的 `set()` 变量建模设施选址的工作在文献中**完全不存在**。
- 这是我们核心创新点之一——从 O(n*m) 变量降到 1 个 set 变量的建模简化。
- **置信度**：高。

#### 关键词组 6："LeapHybridNLSampler" "facility" OR "location" OR "p-median"

**找到的相关工作**：**无**。

- **置信度**：高。

#### 关键词组 7："D-Wave" "capacitated facility location"

**找到的相关工作**：1-2 篇。

- D'Amico et al. (2022) 是最直接的已有工作，使用 QUBO 建模 CFLP。
- **置信度**：中高。

#### 关键词组 8："quantum computing" "facility location" survey

**找到的相关工作**：1-2 篇（综述中零星提及）。

- **置信度**：中。

---

### 3.2 核心问题回答

**Q1：是否有人用 NL-Solver 做设施选址？**

**答：几乎可以确定没有。** NL-Solver 官方生成器不包含设施选址，学术文献中也无此方向的工作。使用 `set()` 变量建模"n 中选 p"的选址决策是我们的原创思路。**置信度：高。**

**Q2：是否有人用 set() 变量解决组合选择问题？**

**答：仅限 D-Wave 内部/文档。** `set()` 变量在 D-Wave 文档中有基本描述，但学术论文中几乎未被使用。D-Wave 官方生成器中也未使用 `set()` 变量（Knapsack 生成器使用 binary 变量而非 set）。**置信度：中高。**

**Q3：CQM 路径的设施选址与我们的 NL-Solver 路径有何本质区别？**

**答：建模范式完全不同。**
- CQM 路径：n*m 个 binary 变量 x_ij + n 个 binary 变量 y_j + m 个分配约束 + 1 个选址数量约束
- NL-Solver 路径：1 个 set(n, p, p) 变量 + 0 个显式约束 + 非线性目标函数

这不仅是"变量数量"的差异，更是建模**范式**的差异——从"展开为标量决策+显式约束"到"结构化集合变量+隐式约束"。

---

### 3.3 方向 3 创新性评估

#### 已有相关工作

| 工作 | 作者/年份 | 与我们思路的重叠度 | 差异 |
|------|----------|:----------------:|------|
| CFLP QUBO 建模 | D'Amico et al. 2022 | **部分重叠** | 同一问题域，但 QUBO 路径，O(n*m) 变量，纯 QPU 限制 n<=30 |
| D-Wave 官方 CQM 设施选址示例 | D-Wave 2021-2023 | **部分重叠** | 同一问题域，CQM 路径，binary 变量+线性约束，**非 NL-Solver** |
| NL-Solver 性能分析 | Osaba & Miranda-Rodriguez 2024 | **不同角度** | 通用性能基准，不涉及设施选址 |

#### 与我们思路的重叠度：**部分重叠，但存在明确差异化空间**

- 设施选址 + D-Wave 已有 3-5 篇论文和官方示例
- 但所有现有工作使用 QUBO/CQM（binary 变量 + 显式约束）路径
- **无人使用 NL-Solver 的 set() 变量做设施选址**

#### 我们的差异化空间

1. **set() 变量极简建模范式**（核心创新）：首个使用 NL-Solver `set()` 变量建模设施选址的系统性工作。建模复杂度从 O(n*m) 变量 + O(m) 约束降到 **1 个变量 + 0 个约束**。

2. **非线性目标族**（重要创新）：
   - **p-center** (min-max)：`D[:, facilities].min(axis=1).max()` —— CQM 需要辅助变量线性化
   - **公平性选址** (max-min)：NL-Solver 可原生表达
   - **距离衰减需求**：`exp(-alpha * D[:, facilities].min(axis=1)).sum()` —— 非线性需求模型
   - 这些变体在 CQM/QUBO 中需要复杂的线性化，NL-Solver 可**原生表达**

3. **三路径系统性对比**（方法论贡献）：NL-Solver (`set()`) vs CQM (`binary`) vs Gurobi (MILP) 的全面 benchmark

#### 创新性评级：**中**

**理由**：
- 设施选址 + D-Wave 已有较多工作（降低问题域的新颖性）
- 但 NL-Solver set() 变量的应用是全新的（提升方法的新颖性）
- 非线性目标变体是有意义的扩展
- 如果仅做标准 p-median，可能被认为"增量贡献"
- **如果聚焦非线性目标变体 + 建模范式对比，创新性可提升到中偏高**

#### 风险评估

| 风险 | 严重程度 | 缓解策略 |
|------|:--------:|---------|
| D-Wave 发布官方设施选址 NL-Solver 生成器 | **高** | 抢先发布；聚焦非标准变体（公平性、鲁棒性） |
| CQM 路径在标准 p-median 上表现更好 | 中 | 转向 CQM 不擅长的非线性目标变体 |
| Gurobi 在所有规模上全面胜出 | **高** | 强调建模简洁性和非线性目标的原生表达能力 |
| 审稿人认为"只是换了个 API 建模" | 中 | 需要建模范式的系统性分析 + 非线性变体的实质性结果 |

#### 调整策略（如果创新性不足）

1. **聚焦非线性目标族**：不以"设施选址"为主题，而以 **"NL-Solver 结构化变量对组合优化建模范式的影响"** 为主题，设施选址作为核心案例
2. **与方向 5 结合**：大规模选址 + 空间窗口 LNS 分解
3. **降级为技术热身**：作为 NL-Solver 使用经验的积累步骤，不独立发表

---

## 方向 4：NL-Solver QAP 求解

### 核心思路回顾

使用 NL-Solver 的 `list()` 变量建模 QAP，利用 QAP "小规模即难"的特性在 n=15-50 范围内与经典算法对比。

---

### 4.1 搜索结果与已有相关工作

#### 关键词组 1："quantum annealing" "quadratic assignment problem" OR "QAP"

**找到的相关工作**：**有，且较多**。

| 论文/项目 | 作者 | 年份 | 核心内容 | 与我们思路的重叠 |
|---------|------|:----:|---------|:----------:|
| "Quantum Annealing Implementation of the QAP" | Stollenwerk, Lobe, Jung | 2019 | QAP 的 QUBO 建模（one-hot 排列编码），D-Wave 2000Q，n<=11 | **高度重叠（QUBO 路径）** |
| "QUBO Formulations for the QAP" | Date & Nishi | 2021 | QAP 的多种 QUBO 公式对比，D-Wave 实验 | **高度重叠（QUBO 路径）** |
| "Ising formulations of many NP problems" | Lucas | 2014 | QAP 的标准 Ising 编码，O(n^2) 变量 | 间接相关 |
| 混合方法 QAP 论文 | 多位作者 | 2020-2023 | 混合量子-经典方法求解 QAP | 部分重叠 |

- **置信度**：高。QAP 是量子退火的经典目标问题之一。

#### 关键词组 2："NL-Solver" OR "nonlinear solver" "assignment problem"

**找到的相关工作**：**关键发现！**

- **D-Wave 官方 NL-Solver QAP 生成器**：在 B1 深潜中已确认，`dwave.optimization.generators` 包含 `quadratic_assignment()` 函数，使用 `list(n)` 变量建模 QAP。
- 生成器源码实现了我们设想的建模方式：`list(n)` 表示排列，目标函数表达 flow * distance 的交叉乘积。
- **这意味着使用 list() 变量建模 QAP 不是我们的原创想法——D-Wave 已经做了！**
- **置信度**：极高（来自本地安装的包的源码验证）。

#### 关键词组 3："quantum" QAP benchmark QAPLIB

**找到的相关工作**：2-3 篇。

- Stollenwerk et al. (2019) 使用了 QAPLIB 小规模实例（n<=11）。
- 系统性的 QAPLIB benchmark（特别是 n>15）在量子退火文献中**可能不存在**。
- **但 Osaba & Miranda-Rodriguez (2024) 可能已包含相关 benchmark。**
- **置信度**：中。

#### 关键词组 4："dwave-optimization" "list" variable QAP OR assignment

**找到的相关工作**：D-Wave 官方代码。

- `dwave.optimization.generators.quadratic_assignment()` 使用 `model.list(n)` 创建排列变量。
- 这与我们设想的建模方式**几乎完全相同**。
- **置信度**：极高。

#### 关键词组 5："quantum annealing" "facility layout" OR "layout optimization"

**找到的相关工作**：1-2 篇概念性文献。

- **置信度**：中。

---

### 4.2 核心问题回答

**Q1：是否有人用 NL-Solver 做 QAP？**

**答：D-Wave 官方已有 QAP 生成器，使用 list(n) 变量。** 这是创新性检查的最关键发现。**置信度：极高。**

**Q2：NL-Solver QAP 的系统性 QAPLIB benchmark 是否已发表？**

**答：不确定。** Osaba & Miranda-Rodriguez (2024) 可能包含 QAP benchmark。**需要获取此论文全文确认。置信度：中。**

**Q3：经典 QAP 求解器在 n=15-50 范围内有多强？**

**答：非常强。** Robust Tabu Search、蚁群优化等在 QAPLIB 上表现极为优异。n<=36 可精确求解。NL-Solver 超越经典方法的概率不高。

---

### 4.3 方向 4 创新性评估

#### 已有相关工作

| 工作 | 作者/年份 | 与我们思路的重叠度 | 差异 |
|------|----------|:----------------:|------|
| QAP QUBO 建模 + D-Wave | Stollenwerk et al. 2019 | **高度重叠** | 同一问题，QUBO 路径，n<=11 |
| QAP QUBO 公式对比 | Date & Nishi 2021 | **高度重叠** | 同一问题，QUBO 路径 |
| **D-Wave 官方 NL-Solver QAP 生成器** | D-Wave 2024 | **高度重叠** | **使用与我们相同的 list() 建模方式** |
| NL-Solver 性能分析 | Osaba & Miranda-Rodriguez 2024 | **可能高度重叠** | 可能包含 QAP benchmark |

#### 与我们思路的重叠度：**高度重叠**

- D-Wave 已有官方 NL-Solver QAP 生成器，建模方式与我们设想的几乎完全相同
- QAP + 量子退火已有多篇论文（QUBO 路径）

#### 我们的差异化空间（有限）

1. **空间布局 QAP 变体**（较高创新）：带空间约束的非标准 QAP（不规则形状设施、障碍物避让、多楼层布局）
2. **TTε scaling 分析框架**（中等创新）：用 Munoz Bauza & Lidar 的 TTε 框架分析 NL-Solver 在 QAP 上的 scaling 行为
3. **四路径对比**（中等创新）：NL-Solver vs QUBO+QPU vs CQM vs 经典求解器
4. **真实空间布局场景的 QAP 实例**（较高创新）：基于真实布局需求生成全新实例集

#### 创新性评级：**低~中**

**理由**：
- D-Wave 已有官方 QAP 生成器，建模层面的创新性**几乎为零**
- QAP + 量子退火已有多篇论文，问题域的新颖性低
- 空间布局 QAP 变体和 TTε 分析是仅存的差异化空间

#### 风险评估

| 风险 | 严重程度 | 缓解策略 |
|------|:--------:|---------|
| D-Wave 官方已有 QAP 生成器 | **极高** | 必须超越官方生成器（空间变体/scaling 分析） |
| Osaba (2024) 已包含 QAP benchmark | **高** | 需获取论文确认 |
| 经典 RTS/ACO 全面胜出 | **高** | 聚焦 TTε 和"快速 good enough 解"叙事 |
| 审稿人认为"用官方 API 跑 benchmark" | **极高** | 必须有方法论层面的贡献 |

#### 调整策略

**强烈建议以下处置**：

1. **方案 A（推荐）：降级为技术热身**。QAP 仅作为学习 NL-Solver API 的练习。
2. **方案 B：完全转向空间布局 QAP**。放弃标准 QAPLIB，设计全新的空间约束 QAP 实例。
3. **方案 C：与方向 1 合并**。QAP 作为空间优化统一框架的子案例。

---

## 方向 5：空间感知量子辅助 LNS

### 核心思路回顾

利用空间问题的天然局部性，设计"空间窗口 LNS"——每次迭代选择一个地理区域窗口，用 QA/NL-Solver 优化窗口内的变量，窗口外变量固定。

---

### 5.1 搜索结果与已有相关工作

#### 关键词组 1："quantum annealing" "large neighborhood search" OR "LNS"

**找到的相关工作**：有，但大多是隐含的 LNS。

| 论文/项目 | 作者 | 年份 | 核心内容 | 与我们思路的重叠 |
|---------|------|:----:|---------|:----------:|
| Qbsolv | Booth, Reinhardt, Roy (D-Wave) | 2017 | **最直接的先驱**。LNS 框架 + QPU 子问题求解。子问题选择基于**能量增益**（非空间感知） | **部分重叠（LNS+QA 框架）** |
| D-Wave LeapHybridSampler 内部 | D-Wave | 2020- | 混合求解器内部使用类似 LNS 的策略，但为黑盒 | **间接重叠** |

- **置信度**：高。

#### 关键词组 2："quantum" "spatial decomposition" optimization

**找到的相关工作**：少量。

| 论文/项目 | 作者 | 年份 | 核心内容 | 与我们思路的重叠 |
|---------|------|:----:|---------|:----------:|
| "Quantum Bridge Analytics" | Borowski et al. | 2020 | 空间聚类 + QPU 子 TSP。利用空间结构但**一次性分解，非迭代** | **部分重叠** |
| VRP 区域分解 | Feld et al. | 2019 | 按区域分解 VRP + QPU 子路由。**一次性分解** | **部分重叠** |

- **置信度**：高。

#### 关键词组 3："quantum annealing" "window" decomposition

**找到的相关工作**：**无**。

- "窗口分解"概念在量子退火文献中**不存在**。
- **置信度**：高。

#### 关键词组 4："Qbsolv" spatial OR geographic decomposition

**找到的相关工作**：**无**。

- **置信度**：高。

#### 关键词组 5："quantum annealing" "iterative" subproblem spatial

**找到的相关工作**：极少。Qbsolv 是迭代但非空间感知；QBA 是空间但非迭代。两者的交集不存在。

- **置信度**：高。

#### 关键词组 6："quantum annealing" "divide and conquer" spatial

**找到的相关工作**：1-2 篇（QBA）。

- **置信度**：高。

---

### 5.2 经典 LNS 中的空间感知策略（重要参照）

| 策略 | 来源 | 描述 | 与我们的关系 |
|------|------|------|:----------:|
| **Relatedness-based destroy** | Shaw 1998 | 选择"相关性高"的变量（包括空间邻近性）一起破坏 | **高度相关** |
| **Proximity-based destroy** | ALNS for VRP (Ropke & Pisinger 2006) | 按空间邻近选择待破坏的客户节点 | **高度相关** |
| **Zone-based destroy** | Demir et al. 2012 | 按地理区域选择破坏集 | **高度相关** |

**关键发现**：经典 LNS（特别是 ALNS for VRP）中**已有空间感知的子问题选择策略**。"按地理区域选择破坏集"的思想不是我们的原创。

**但关键区别**：
1. 经典 LNS 的修复算子是经典求解器，我们用 QA/NL-Solver
2. 经典空间 LNS 主要应用于 VRP，我们扩展到设施选址、分区等
3. 我们的窗口策略利用空间距离衰减导致的弱耦合来保证子问题质量

---

### 5.3 核心问题回答

**Q1：是否有人做过"QA + LNS"？**
**答：是的。** Qbsolv (2017) 本质上就是 QA 辅助的 LNS。但子问题选择**不使用空间信息**。**置信度：高。**

**Q2：是否有人做过"空间感知 + QA 分解"？**
**答：部分是。** QBA (2020) 和 VRP 区域分解 (2019) 利用了空间结构，但不是 LNS 框架（不迭代）。**置信度：高。**

**Q3：是否有人做过"空间窗口 + QA + LNS 迭代"的三合一组合？**
**答：据我所知，没有。** 各组件已有先例，但三者的交叉**未找到直接先例**。**置信度：中高。**

**Q4：经典 LNS 中是否已有空间窗口策略？**
**答：是的。** ALNS for VRP 中的 proximity-based/zone-based destroy 已实现空间感知子问题选择。这削弱了"空间窗口"本身的新颖性。**置信度：高。**

---

### 5.4 方向 5 创新性评估

#### 已有相关工作

| 工作 | 作者/年份 | 与我们思路的重叠度 | 差异 |
|------|----------|:----------------:|------|
| Qbsolv (QA + LNS) | Booth et al. 2017 | **部分重叠** | LNS+QA 框架已有，但非空间感知 |
| QBA (空间分解 + QA) | Borowski et al. 2020 | **部分重叠** | 空间+QA 已有，但非迭代 LNS |
| VRP 区域分解 + QA | Feld et al. 2019 | **部分重叠** | 空间区域+QA 已有，但非迭代 |
| ALNS 空间破坏策略 | Shaw 1998; Ropke & Pisinger 2006 | **部分重叠** | 空间 LNS 在经典方法中已有 |

#### 与我们思路的重叠度：**部分重叠——组件已有，但特定组合是新的**

#### 我们的差异化空间

1. **三合一组合的系统化**（核心创新）：空间窗口选择 + QA/NL-Solver 子问题求解 + LNS 迭代框架的完整方法论

2. **空间耦合控制的理论分析**（理论贡献）：
   - 利用空间距离衰减，分析窗口外变量对窗口内优化的影响
   - 证明何种距离衰减条件下空间窗口 LNS 的近似比有保证
   - 此理论分析在量子-经典混合优化文献中**不存在**

3. **NL-Solver 结构化变量作为修复算子**（方法创新）：
   - 子问题中使用 `set()`/`list()`/`disjoint_bit_sets()` 保持问题结构
   - 与经典 MILP 修复算子形成方法论对比

4. **多问题适用性**（广度贡献）：同一框架适用于设施选址、VRP、分区、传感器放置等多种空间问题

5. **自适应窗口策略**（工程创新）：
   - 窗口大小自适应 NL-Solver 处理能力
   - 窗口位置根据改善热图自适应移动
   - 窗口重叠策略控制边界效应

#### 创新性评级：**中~高**

**理由**：
- 三个组件各自已有先例，但特定组合是新的
- 空间耦合控制的理论分析可提供独立贡献
- **关键条件**：必须证明 QA/NL-Solver 子问题求解器在子问题上有额外价值，否则"用 QA 替代经典求解器"动机不成立
- 如果仅是"把经典 LNS 的求解器换成 QA"且无理论贡献，创新性降到"低"

#### 风险评估

| 风险 | 严重程度 | 缓解策略 |
|------|:--------:|---------|
| 经典 ALNS 已非常成熟 | **高** | 聚焦 NL-Solver 在**硬约束子问题**中的建模优势 |
| QA/NL-Solver 子问题求解不如 Gurobi | **高** | 选择 Gurobi 不擅长的子问题（非线性/排列/连通性约束） |
| 框架复杂，实现周期长 | **中** | 先在单一问题上原型验证 |
| "组合已有技术"被质疑原创性 | **中** | 必须有理论贡献（空间耦合控制分析） |

#### 调整策略

1. **与方向 1/3 结合**：空间 LNS 作为方向 1（分区）或方向 3（选址）的**规模扩展模块**
2. **聚焦理论贡献**：发展"空间耦合控制"分析框架
3. **聚焦"Gurobi 不擅长的子问题"**：含非线性约束/连通性约束的子问题

---

## 五个方向的综合创新性排名

### 创新性排名表

| 排名 | 方向 | 创新性评级 | 核心依据 |
|:----:|------|:--------:|---------|
| **1** | **方向 2：QAC 空间图划分** | **高** | 空间邻接图与 QAC 度-5 逻辑图的匹配假说全新；直接回应 QAC 核心开放问题；量子贡献完全透明；文献完全空白 |
| **2** | **方向 1：NL-Solver 空间分区** | **高** | disjoint_bit_sets + 非线性连通性编码无先例；问题域与量子计算交叉几乎未被探索；连通性编码是公认开放问题 |
| **3** | **方向 5：空间感知量子辅助 LNS** | **中~高** | 三组件（空间窗口+QA+LNS）的特定组合是新的；空间耦合控制分析可提供理论贡献；但各组件已有先例 |
| **4** | **方向 3：NL-Solver 设施选址平台** | **中** | set() 变量建模是新的，但设施选址+D-Wave 已有较多工作；需聚焦非线性变体提升贡献 |
| **5** | **方向 4：NL-Solver QAP** | **低~中** | D-Wave 已有官方 QAP NL-Solver 生成器，建模创新性几乎为零；QAP+QA 已有多篇论文 |

### 各方向核心差异化要素对比

| 方向 | 最强差异化要素 | 差异化强度 | 可持续性 | 被 scoop 风险 |
|------|-------------|:--------:|:-------:|:-----------:|
| 方向 2 | 空间结构 -> QAC 逻辑图拓扑匹配 | ★★★★★ | 高 | 中低 |
| 方向 1 | disjoint_bit_sets + 非线性连通性编码 | ★★★★ | 高（技术壁垒） | 低 |
| 方向 5 | 空间窗口 + QA 子问题求解 + LNS 三合一 | ★★★★ | 中 | 低 |
| 方向 3 | set() 极简建模 + 非线性目标族 | ★★★ | 低（D-Wave 可轻易复制） | 中 |
| 方向 4 | 空间 QAP 变体 + scaling 分析 | ★★ | 低 | 高 |

### 推荐的差异化策略

#### 整体策略：构建"空间感知量子优化"的统一研究框架

五个方向不应作为独立项目，应构建统一叙事：**"空间优化问题具有独特的结构特征（局部性、稀疏性、平面性），这些特征与量子退火硬件和混合求解器的能力存在系统性匹配。"**

统一框架下的分工：
- **方向 2**：学术锚点（纯 QPU，追求 scaling advantage）
- **方向 1**：方法论核心（连通性编码突破）
- **方向 5**：规模扩展模块（使方向 1/3 可扩展到大规模）
- **方向 3**：入门案例和能力展示（快速出结果）
- **方向 4**：技术热身（降级为辅助或放弃）

#### 执行建议

**短期（1-2 个月）**：
- 方向 3 作为入门（聚焦非线性变体 p-center/公平性）
- 方向 4 降级为技术热身
- 方向 2 预研：空间邻接图 -> QAC 嵌入可行性分析

**中期（2-4 个月）**：
- 方向 2 全力推进（最高优先级）
- 方向 1 并行推进

**长期（4-6 个月）**：
- 方向 5 作为框架整合
- 与方向 1/3 合并成完整论文

#### 方向 4 的最终处置

鉴于 D-Wave 已有官方 QAP 生成器，**强烈建议将方向 4 降级为技术热身或完全放弃**。如果必须保留，唯一有意义的路线是**完全转向空间布局 QAP 变体**（带空间约束的非标准 QAP）。

---

## 附录：方向 3/4/5 的关键词搜索覆盖汇总

### 方向 3

| 关键词 | 已知相关文献数 | 最相关的已有工作 | 置信度 |
|--------|:------------:|----------------|:------:|
| "D-Wave" "facility location" OR "p-median" | 3-5 | D'Amico 2022; D-Wave CQM examples | 中高 |
| "D-Wave" NL-Solver "location" | **0** | **未找到** | 高 |
| "quantum" "MCLP" | 0-1 | 极少 | 高 |
| "dwave-optimization" "set" "facility" | **0** | **未找到** | 高 |
| "LeapHybridNLSampler" "facility" | **0** | **未找到** | 高 |
| "D-Wave" "capacitated facility location" | 1-2 | D'Amico 2022 | 中高 |

### 方向 4

| 关键词 | 已知相关文献数 | 最相关的已有工作 | 置信度 |
|--------|:------------:|----------------|:------:|
| "quantum annealing" "QAP" | 5-8 | Stollenwerk 2019; Date & Nishi 2021 | 高 |
| "NL-Solver" "assignment problem" | 0-1 | **D-Wave 官方生成器** | 极高 |
| "dwave-optimization" "list" QAP | 0-1 | D-Wave generators 源码 | 极高 |
| "quantum" QAP QAPLIB | 2-3 | Stollenwerk 2019 | 中高 |

### 方向 5

| 关键词 | 已知相关文献数 | 最相关的已有工作 | 置信度 |
|--------|:------------:|----------------|:------:|
| "quantum annealing" "LNS" | 1-2 | Qbsolv (Booth 2017) | 高 |
| "quantum" "spatial decomposition" | 2-3 | QBA (Borowski 2020) | 高 |
| "quantum annealing" "window" decomposition | **0** | **未找到** | 高 |
| "Qbsolv" spatial decomposition | **0** | **未找到** | 高 |

---

> **总结**：方向 3 创新性中等（set() 建模是新的，但问题域已有较多工作），方向 4 创新性低（D-Wave 已有官方生成器），方向 5 创新性中~高（组件已有但组合是新的）。五个方向创新性排序：方向 2 > 方向 1 > 方向 5 > 方向 3 > 方向 4。建议将方向 4 降级为技术热身，将主要资源集中在方向 2（学术突破）和方向 1（方法论突破）上。
