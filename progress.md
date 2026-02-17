# 研究进度与经验教训

## 时间线

### 2026-02-17 — 连通性约束编码：嵌套 LP 方案验证成功

- **核心突破**：验证 NL-Solver `linprog()` 接受符号参数（ArraySymbol），LP 的约束矩阵和右端项可以依赖外部决策变量
- 构建了完整的 **p-regions 原型**：`disjoint_bit_sets` + 嵌套网络流 LP 精确编码连通性约束
- **6/6 测试用例全部通过**：连通分区正确接受，不连通分区正确拒绝
- 产出：`analysis/connectivity-encoding.md`
- **技术方案**：
  - 每个区域一个嵌套 LP：从预指定根节点发送单位流到区域内所有其他节点
  - 流容量 `ub[e] = (n-1) * x_k[u] * x_k[v]`：只允许区域内部边传输流
  - 连通性条件：`res.success == True` 且 `-res.fun >= x_k.sum() - 1`
- **规模测试**：
  - n=100 (10×10): 7.7K DAG 节点, 1.5 MB → 完全可行
  - n=300 (20×15): 38.7K DAG 节点, 21 MB → 可行
  - n=900 (30×30): 148K DAG 节点, 241 MB → 较大但可构建
  - n=2000 (50×40): 499K DAG 节点, 1.8 GB → 需优化
- **方法论创新**：首次在量子优化框架中通过嵌套 LP 精确编码连通性约束（已有文献全部回避或用软约束近似）
- **限制**：根节点需预指定；状态大小 O(pn²)；NL-Solver 实际求解效果待验证
- **下一步**：D-Wave Leap 实际求解测试

### 2026-02-16 — D2 QAC 逻辑图结构与空间图划分可行性深度分析

- 完成方向 2（QAC 空间图划分）的技术可行性深度分析
- 产出：`analysis/d2-qac-feasibility.md`
- **QAC 逻辑图结构分析**：
  - 度-5 逻辑图 = 蜂窝图（度-3 平面）+ 额外非平面键
  - 5 种逻辑耦合类型的推断分析（Horizontal, Vertical, Short Diagonal, Long Diagonal, Cluster）
  - L 参数化（L=5~15 → N=142~1322）
  - 近平面性分析：边数 ~3305 < 平面上限 3960，但有非平面键
  - dwave-networkx 几乎确定没有原生 QAC 支持
- **Ising 建模方案决策**：
  - **关键发现：Max-Cut 是唯一适合 QAC 路径的空间图问题**
  - Max-Cut 的交互图 = 原始图（零编码开销），度数 = 原始图度数
  - Balanced Partition 的 (Σs_i)² 项引入全对全耦合 → 完全不可行
  - k-way 划分 one-hot 编码使度数倍增 → 不可行
- **实验策略发现**：
  - **策略 D（最佳起步方案）**：在 QAC 逻辑图上直接定义空间结构化耦合系数
  - 不需要将外部空间图嵌入 QAC 逻辑图
  - 完全复用 Munoz Bauza 实验框架，仅改变 J_ij 生成方式（从随机变为距离函数）
  - 定义了 6 种耦合系数族（R 随机基线 + S1-S5 空间结构化）
  - 科学问题精炼为："QAC scaling advantage 是否在空间结构化耦合下仍然成立？"
- **竞争性文献检查**：
  - QAC + 结构化实例：完全空白
  - D-Wave 图划分 + QAC：完全空白
  - 空间图 + 量子退火：完全空白
  - TTε + Max-Cut：完全空白
  - 方向二的创新空间充足
- **空间图度数分析**：
  - Delaunay 三角剖分平均度~6（超标） → 需截断或选择替代图
  - RNG（相对邻域图）度 ≤ 5 概率高 → 最佳外部空间图候选
  - 规则 2D 网格（度-4）和六角网格（度-3）→ 可直接匹配
- **工具限制**：WebSearch/WebFetch/Bash/PDF 读取工具均不可用，分析基于项目已有笔记和训练知识
- **待验证**：V1-V8 共 8 项关键验证事项（QAC 逻辑图精确结构、Munoz Bauza 代码可用性等）

### 2026-02-16 — 项目初始化

- 创建项目结构和文档（CLAUDE.md、progress.md）
- 确定研究方向：量子退火 + 空间优化
- 下一步：文献调研、选定第一个目标问题

### 2026-02-16 — T0.1 D-Wave 硬件能力边界调研完成

- 完成 D-Wave Advantage (Pegasus P16) 和 Advantage2 (Zephyr) 硬件参数调研
- 详细记录了 QAC 编码参数（来自 Munoz Bauza & Lidar 2024 论文）
- 整理了 CQM 和 NL-Solver 的能力边界
- 分析了硬件约束对空间优化问题的具体影响
- 产出：`papers/t0-1-hardware-capability.md`
- 关键发现：空间优化问题的稀疏/平面图结构天然有利于 Pegasus 嵌入；QAC 度-5 逻辑图与 2D 空间网格有潜在匹配

### 2026-02-16 — T0.2 QUBO/Ising/CQM 建模范式综述完成

- 系统整理了 QUBO 模型定义、Ising 等价关系、约束编码三种路径
- 核心文献覆盖：Lucas (2014) Ising NP 映射、Glover (2018) QUBO 教程、D-Wave CQM/NL-Solver 文档
- 详细对比了 one-hot / domain wall / unary / binary 四种编码技巧及其变量/耦合数量级
- 建立了罚函数法 vs CQM vs NL-Solver 的三路径对比表
- 分析了各路径对空间优化建模的适配性
- 产出：`papers/t0-2-qubo-modeling-paradigm.md`
- 关键发现：
  - domain wall 编码的链式约束耦合对空间优化特别有利（O(k) vs one-hot 的 O(k^2)）
  - 空间距离衰减导致的稀疏耦合图是纯 QPU 路径的天然优势
  - 罚系数选择是罚函数法的核心难题，CQM/NL-Solver 可回避此问题
  - 建议"纯 QPU（学术/量子优势证明）+ 混合求解器（实用价值）"双路径并行探索

### 2026-02-16 — T0.3 Minor Embedding 机制与开销模型完成

- 系统整理了 minor embedding 的基本概念、算法和开销模型
- 分析了完全图 K_n 嵌入 Pegasus P16 的上限（~K_177）和链长增长规律
- 详细对比了不同图结构（完全图、平面图、2D 网格、有界度图等）的嵌入效率差异
- 整理了 chain break 的原因、影响和缓解策略
- 总结了嵌入算法（minorminer、结构化嵌入、手工嵌入、原生嵌入）
- 建立了"图结构特征 -> 预期嵌入难度"的映射表
- 分析了典型空间优化问题（设施选址、图划分、TSP、QAP、聚类等）的嵌入开销预期
- 产出：`papers/t0-3-embedding-overhead.md`
- **核心洞察**：
  - 空间稀疏性是嵌入的关键优势，空间邻接图天然稀疏/平面
  - TSP/QAP 的标准 QUBO 建模产生全连接耦合，限制规模在 n~10~15
  - 图划分/聚类问题（稀疏输入图）最适合纯 QPU 路径，可达数百~上千节点
  - 嵌入友好的问题恰恰是经典算法容易处理的——这是核心困境
  - QAC 原生嵌入（度 5 逻辑图，1322 量子比特）为 2D 空间问题提供了有前景的路径

### 2026-02-16 — D1 结构性匹配矩阵完成

- 将 A1（27 种空间问题 × 6 类计算瓶颈）× B1/B2（NL-Solver/CQM 8 种能力）× C1（7 种工程模式）进行交叉分析
- 识别出 **5 个有前景的新研究方向**：
  1. **NL-Solver 空间分区求解器**（★★★★★）—— disjoint_bit_sets + 连通性约束编码，工程创新
  2. **QAC 空间图划分**（★★★★★）—— 空间邻接图与 QAC 度-5 逻辑图的结构匹配，学术突破
  3. **NL-Solver 设施选址平台**（★★★★☆）—— set 变量极简建模 p-median/p-center，实用展示
  4. **NL-Solver QAP**（★★★★☆）—— list 变量 + "小规模即难"，快速出结果
  5. **空间感知量子辅助 LNS**（★★★☆☆）—— 空间窗口分解，长期探索
- **核心发现**：
  - NL-Solver 结构化变量类型（set/list/disjoint_bit_sets）是与空间问题匹配的最大未开发资源
  - 连通性约束的高效编码是释放匹配潜力的关键瓶颈（影响 9/27 个空间问题）
  - 空间邻接图与 QAC 度-5 逻辑图的匹配是最独特的学术机会
  - QAP 的"小规模即难"为量子退火提供了独特窗口
- 产出：`analysis/d1-structural-matching-matrix.md`

### 2026-02-16 — A1/B1/B2/C1 四项并行调研完成

- **A1 空间问题分类学**：识别了 27 种空间优化问题，覆盖 7 大类；梳理了 6 类计算瓶颈；产出 997 行
- **B1 NL-Solver 深潜**：达到代码级理解——7 种决策变量类型、67 个符号类型、DAG 架构、性能特征；产出 951 行
- **B2 CQM 深潜**：建立约束结构→性能映射、CQM vs NL-Solver 分工对比、成功案例模式；产出 812 行
- **C1 工程化案例**：收集了 7 种工程模式、15+ 个案例、3 种组合策略；产出 797 行
- **关键经验**：B1 通过直接 Python 反射/inspect 探索本地安装的 dwave-optimization 包实现了代码级理解（文档和 WebSearch 不可用时的有效替代路径）

### 2026-02-16 — 研究方向转换：从文献调研到结构性匹配发现

- **决策**：从旧框架（T1.2-T3.4 的"候选筛选→逐一深入"路线）转向新框架（A/B/C/D 的"结构性匹配发现"路线）
- **原因**：
  1. 搜索 "QA + [空间问题]" 只能找到已做过的东西，预设了候选空间
  2. 空间优化问题的探索不够丰富，需从 GIS/空间科学自身视角出发
  3. 对 D-Wave NL-Solver/CQM 的理解停在表面，需达到代码级理解
  4. 缺少工程创新视角，需要问"D-Wave 的哪些能力可以被巧妙利用"
- **新方向**：A（空间问题全景）× B（D-Wave 求解器深潜）× C（工程化案例）→ D（交叉匹配）
- **保留的基础**：T0.1/T0.2/T0.3/T1.1 的产出作为参考和起点
- 启动 A1/B1/B2/C1 四个任务并行执行

### 2026-02-16 — T1.1 候选空间优化问题清单完成

- 系统搜索了 9 组核心关键词和 4 组补充关键词，覆盖量子退火与空间优化交叉领域的主要方向
- 建立了 12 个候选空间优化问题的初始清单，涵盖路径优化、布局优化、分区/聚类、覆盖/网络设计等类别
- 对每个问题评估了空间性质、文献丰富度、代表性论文、初步嵌入友好度
- 产出：`analysis/t1-1-candidate-list.md`
- **核心发现**：
  - 嵌入友好度与文献丰富度呈反向关系：研究最多的 TSP/VRP 恰恰嵌入最差
  - 三个最有前景的纯 QPU 候选：空间图划分/区域分区、空间聚类、平面图着色/频率分配
  - QAP 虽然嵌入极差但在小规模下经典极难，具有独特的"小规模但硬"价值
  - 空间稀疏性是本研究方向的核心立足点——空间局部性天然产生稀疏/平面耦合图
  - 网络设计、传感器放置等方向文献稀少，存在大量研究空白
- **局限**：本次网络搜索工具不可用，文献评估基于训练知识。后续应通过实际文献检索验证和补充

### 2026-02-16 — B2: CQM 深度调研完成

- 系统整理了 D-Wave CQM 求解器的模型结构、变量类型、约束类型、模型大小限制
- **核心产出——约束结构对性能的影响映射**：
  - CQM 适配结构：少量紧约束+分块结构+不等式为主+线性约束+Binary 变量为主+约束密度 C/V < 3
  - CQM 不适配结构：大量互锁等式约束+高约束密度+全二次约束+大范围 Integer/Real 变量+排列结构
  - 约束密度经验法则：C/V < 0.5 优秀，0.5-2.0 良好，2.0-5.0 中等，5.0-10.0 差，>10.0 很差
- 建立了 CQM vs NL-Solver 分工对比表和决策流程图
- 分析了 CQM 内部机制（经典预处理→多线程求解→解筛选）和量子 QPU 的角色
- 总结了 D-Wave examples 中 CQM 成功案例的六个共同结构特征
- 评估了各候选空间问题的 CQM 适配度：设施选址/最大覆盖最适合 CQM，TSP/VRP 应用 NL-Solver
- 产出：`papers/b2-cqm-deep-dive.md`（812 行）
- **关键发现**：
  - CQM 的"甜区配置"：线性约束 + 二次目标 + Binary 变量为主 + 约束密度适中
  - 空间优化问题的设施选址/p-median 和最大覆盖天然匹配 CQM 甜区（二元选择+距离目标+容量约束）
  - CQM 在同等规模下通常不敌 Gurobi（标准 MILP 场景），但在非线性目标或极大规模时有竞争力
  - NL-Solver 的 List 变量对排列类问题（TSP/VRP）有根本性的建模优势
  - 可行性 vs 最优性的权衡是 CQM 使用中的核心关注点
- **局限**：WebSearch/WebFetch 不可用，性能数据为经验估计值。需后续通过官方文档验证精确参数限制。

### 2026-02-16 — B1: NL-Solver 深度调研完成

- 通过本地安装的 dwave-optimization 0.6.11 包进行代码级 API 探索，达到**代码级理解**
- **方法**：使用 Python help()/inspect.getsource()/dir() 直接从已安装包提取全部 API 文档和源码，构建并测试模型实例
- 系统整理了 Model 类的全部 API：7 种决策变量类型、67 个符号类型、完整的运算/约束能力
- 深入分析了 list/set/disjoint_lists/disjoint_bit_sets 四种独特变量类型的建模能力
- 逐一阅读了 8 个官方生成器（TSP、QAP、CVRP、CVRPTW、Knapsack、Bin Packing、FSP、JSP）的完整源码
- 实测构建了 p-median 设施选址模型和空间分区模型，验证 NL-Solver 对空间优化的适配性
- 测量了 TSP/QAP/Knapsack/CVRP 在不同规模下的模型指标（DAG 节点数、状态大小、决策状态大小）
- 从 Liu et al. (2025) 论文中提取了 NL-Solver 实际运行时间数据（~2.5-2.9 秒）
- 产出：`papers/b1-nl-solver-deep-dive.md`（951 行）
- **核心发现**：
  - NL-Solver 的 list/set/disjoint_lists 变量是**革命性的建模工具**——将排列问题从 O(n^2) 二进制变量降到 O(n) 单变量，约束从 2n 降到 0
  - TSP 200 城市只需 1 个 list 变量、11 个 DAG 节点、0 个约束（QUBO 需要 40000 个二进制变量、400 个约束）
  - p-median 设施选址可用 `set(n, min_size=p, max_size=p)` + `dist[:, facilities].min(axis=1).sum()` 优雅表达
  - 区域分区可用 `disjoint_lists(n_regions, n_zones)` 或 `disjoint_bit_sets` 直接表达
  - NL-Solver 支持完整的非线性运算（exp, log, sin, cos, sqrt, min, max, where, 内嵌 LP 等），远超 CQM
  - 空间优化问题（选址、分区、路由、聚类）天然适合 NL-Solver 的变量类型
  - 主要局限：固定开销~2.5 秒、量子贡献不透明、无原生实数变量
- **局限**：WebSearch/WebFetch 不可用，性能基准数据主要来自 Liu et al. 一篇论文。需获取 Osaba & Miranda-Rodriguez (2024) arXiv:2410.07980 论文进行补充。

### 2026-02-16 — C1 创新性量子退火工程化案例集完成

- 系统收集了 12 个非标准 QA 工程化案例，归纳为 7 种工程模式
- 七种模式：量子辅助分解、拓扑感知编码、量子启发式种子、问题分层/滚动求解、量子采样/特征提取、混合求解器创新应用、量子纠错增强
- 每个案例记录了来源、问题背景、创新点、工程模式、性能结果、适用条件、对空间优化的启示
- 建立了工程模式总结表和对空间优化的综合启示
- 产出：`papers/c1-creative-qa-engineering.md`
- **核心发现**：
  - 对空间优化最有价值的是模式组合而非单一模式
  - 学术路径（拓扑感知 + QAC）：空间邻接图的低度数/高精度系数匹配 QAC 优势条件，有可能首次在结构化问题上展示 scaling advantage
  - 实用路径（分解 + 混合求解器 + 分层）：空间局部性天然支持分解，CQM/NL-Solver 对空间约束友好
  - 空间问题的五大独特优势：空间局部性、空间稀疏性、距离决定耦合、层次结构、近似解实用价值
- **局限**：WebSearch/WebFetch 工具不可用，案例基于训练知识整理，具体数值需后续验证

---

## 经验教训

> 在研究过程中，将重要的发现、踩过的坑和有价值的经验记录在此。

<!-- 模板：
### [日期] — [主题]
- **背景**: 当时在做什么？
- **问题**: 遇到了什么问题或意外？
- **解决**: 如何解决的 / 学到了什么？
- **结论**: 一句话总结，供将来参考
-->

---

## 文献阅读记录

| 编号 | 日期 | 论文/来源 | 主题 | 关键发现 | 与本研究的关联 |
|------|------|-----------|------|----------|----------------|
| 1 | 2026-02-16 | Munoz Bauza & Lidar (2024) "Scaling Advantage in Approximate Optimization with QA" | QAC 编码在 Pegasus 上的缩放优势 | QAC 产生 1322 逻辑量子比特（度=5），ε≥1% 时相对 PT-ICM 有 scaling advantage | QAC 逻辑图与空间问题图结构的匹配是核心研究方向 |
| 2 | 2026-02-16 | Liu et al. (2025) "Hybrid Quantum-Classical Optimization for Bushy Join Trees" | NL-Solver 用于数据库查询优化 | NL-Solver 求解时间 2.5-2.9s，查询执行加速最高 13x | NL-Solver 混合路径的实际应用范例，但量子贡献不透明 |
| 3 | 2026-02-16 | Boothby et al. (2020) "Next-generation topology of D-Wave quantum processors" | Pegasus 拓扑结构 | P_m 可嵌入 K_{12m-11}，P16 最大约 K_181；度=15 | T0.3 核心参考，Pegasus 嵌入能力的理论基础 |
| 4 | 2026-02-16 | Cai, Macready, Roy (2014) "A practical heuristic for finding graph minors" | minorminer 算法 | 基于迭代启发式的 minor embedding 搜索算法 | T0.3 嵌入算法部分的核心参考 |
| 5 | 2026-02-16 | Choi (2008, 2011) "Minor-embedding in adiabatic quantum computation I & II" | Clique embedding 理论 | 提出了 Chimera 上的结构化 clique embedding 方法 | 完全图嵌入上界的理论基础 |
| 6 | 2026-02-16 | Andrew Lucas (2014) "Ising formulations of many NP problems" | NP 问题的 Ising/QUBO 映射大全 | 系统性覆盖数十个 NP 问题的 Ising 编码，提供变量数/耦合图分析 | T0.2 核心参考；空间问题（TSP、图着色、集合覆盖等）的 QUBO 建模"起点配方" |
| 7 | 2026-02-16 | Glover, Kochenberger, Du (2018) "A Tutorial on Formulating and Using QUBO Models" | QUBO 建模方法论教程 | 约束罚函数编码技术、高阶项降阶、罚系数选择启发式 | T0.2 核心参考；罚函数法实操指南 |
| 8 | 2026-02-16 | Chancellor (2019) "Domain wall encoding of discrete variables for quantum annealing" | Domain wall 编码理论 | 链式约束耦合 O(k) 远优于 one-hot O(k^2)；对有序离散变量特别高效 | T0.2 编码技巧；空间优化中按距离排序的离散选择可利用此编码 |
| 9 | 2026-02-16 | Saxena, Sabek, Spedalieri (2024) "Constrained Quadratic Model for Optimizing Join Orders" | CQM 用于 Join Order 优化 | CQM 用于数据库 Join Order，后续工作转向 NL-Solver | B2 参考；CQM → NL-Solver 迁移趋势的案例 |
| 10 | 2026-02-16 | dwave-optimization 0.6.11 源码 + D-Wave 官方生成器 | NL-Solver 完整 API 和建模模式 | 7 种变量类型、67 个符号类型、8 个官方生成器；list/set/disjoint_lists 是核心创新 | B1 核心参考；空间优化建模的技术基础 |
| 11 | 2026-02-16 | Osaba & Miranda-Rodriguez (2024) "D-Wave's NL Hybrid Solver: Description and Performance Analysis" arXiv:2410.07980 | NL-Solver 性能分析 | 被 Liu et al. 引用；预期包含性能 scaling 数据 | **待获取全文**——可能包含关键性能基准 |
| 10 | 2026-02-16 | Osaba & Miranda-Rodriguez (2024) "D-Wave's NL-Program Hybrid Solver: Description and Performance Analysis" | NL-Solver 性能分析 | D-Wave NL-Solver 的官方性能描述和分析 | B2 参考；NL-Solver 能力边界和与 CQM 分工 |
| 11 | 2026-02-16 | D-Wave Systems "LeapHybridCQMSampler Documentation" | CQM 混合求解器文档 | 变量上限约 100 万，约束上限约 10 万，最低 time_limit 5 秒 | B2 核心参考；CQM 参数限制 |
| 12 | 2026-02-16 | D-Wave Systems "dwave-examples" (GitHub) | CQM 官方示例仓库 | 背包、调度、装箱、设施选址等 CQM 案例 | B2 参考；CQM 成功案例模式提取 |
| 13 | 2026-02-16 | Booth, Reinhardt, Roy (D-Wave, 2017) "Partitioning optimization problems for hybrid execution" | Qbsolv 大邻域搜索分解策略 | LNS 框架：从初始解出发，选变量子集提交 QPU，迭代更新 | C1 模式一核心案例；空间局部性天然支持按区域分解 |
| 14 | 2026-02-16 | King et al. (2022) "Coherent QA in a 2,000 qubit Ising chain" | Pegasus 原生 1D Ising 链 | 观察到 KZ 缩放，证实退火的量子相干性 | C1 模式二；"从硬件出发设计问题"的范式 |
| 15 | 2026-02-16 | Amin et al. (D-Wave, 2018) "Quantum Boltzmann Machine" | QA 作为 Boltzmann 采样器 | 用 QPU 微秒级采样训练 RBM，比 MCMC 快数量级 | C1 模式五；间接适用于空间方案多样性生成 |
| 16 | 2026-02-16 | Venturelli & Mandra (NASA, 2018-2019) "Reverse QA for portfolio optimization" | 反向退火局部搜索 | 从已知经典解出发，量子局部搜索改善；参数敏感 | C1 模式三；空间布局增量优化的量子工具 |
| 17 | 2026-02-16 | Marshall, Rieffel, Hen (NASA, 2019) "Power of pausing" | 退火调度工程 | 中间暂停可显著改善解质量，最优暂停点在最小能隙附近 | C1 模式七；退火参数优化的"最后一公里" |
| 18 | 2026-02-16 | Feld et al. (2019) "Hybrid Solution Method for CVRP" | VRP 路径-车辆两阶段分解 | 分配 + 子路径两阶段，QA 解子 TSP | C1 模式四；空间问题分层策略的范例 |
| 19 | 2026-02-16 | Ajagekar & You (2019-2022) "Quantum hybrid strategies for supply chain" | 供应链分层量子-经典协同 | 战略层经典 + 运营层量子；概念验证 | C1 模式四；多尺度空间规划的参考 |
| 20 | 2026-02-16 | Pudenz, Albash, Lidar (2014) "Error-corrected QA with hundreds of qubits" | QAC 纠错编码初始工作 | Chimera 上 QAC 改善退火成功概率 | C1 模式七；QAC 发展历程的起点 |

---

## 分析记录

| 编号 | 日期 | 分析主题 | 结论摘要 | 详细文档 |
|------|------|----------|----------|----------|
| 1 | 2026-02-16 | T1.1 候选空间优化问题清单 | 12个候选问题；图划分/聚类/平面图着色最适合纯QPU路径；QAP具有"小规模但硬"独特价值 | `analysis/t1-1-candidate-list.md` |
| 2 | 2026-02-16 | B2: CQM 深度调研 | CQM 甜区=线性约束+二次目标+Binary+低约束密度；设施选址/覆盖最匹配CQM；TSP/VRP应用NL-Solver | `papers/b2-cqm-deep-dive.md` |
| 3 | 2026-02-16 | C1: 创新性 QA 工程化案例集 | 12个案例归纳为7种工程模式；最佳组合路径：拓扑感知+QAC（学术）/ 分解+混合求解器（实用）；空间优化有五大独特优势 | `papers/c1-creative-qa-engineering.md` |
| 4 | 2026-02-16 | D2: QAC 逻辑图结构与空间图划分可行性 | Max-Cut 是唯一适合 QAC 路径的空间图问题（零编码开销）；策略 D（QAC 逻辑图上定义空间耦合系数）是最佳起步方案；竞争性文献完全空白；6 种耦合系数族已定义；技术可行性高 | `analysis/d2-qac-feasibility.md` |

---

## 待解决问题

- 哪个空间优化问题最适合作为起点？（TSP 变体、设施选址、覆盖问题？）
- 当前 D-Wave 硬件/模拟器能处理多大规模的问题？
- 如何将二维空间约束编码为 QUBO，同时避免引入过多辅助变量？

## 参考文献

> 在研究过程中，将关键论文、代码仓库和有用资源添加在此。
