# 研究任务分解

## 核心问题

**哪些空间优化问题同时满足以下三个条件？**

1. **低嵌入开销** — 问题的 QUBO 图结构不需要过多 minor embedding 即可映射到量子硬件（Pegasus/Zephyr），不会因嵌入开销抵消量子优势
2. **小规模下经典难解** — 在量子硬件能处理的规模（几十到几百个逻辑变量）下，经典算法仍然表现不佳
3. **量子退火有优势空间** — 在上述约束下，量子退火有可能展现出竞争力或优势

---

## 阶段零：基础认知建立

> 三个任务相互独立，可并行推进。为后续所有分析提供知识基础。

### T0.1 D-Wave 硬件能力边界调研

- [ ] 完成

**目标**：明确当前 D-Wave 硬件的具体约束参数，建立量化基准。

**行动**：
- 搜索关键词：`"D-Wave Advantage" specifications`、`"Pegasus topology" qubit connectivity`、`"Zephyr topology" D-Wave`
- 阅读 D-Wave 官方技术文档（Advantage 系统规格、Pegasus P16 参数、Zephyr 预览）
- 记录关键参数：
  - 物理量子比特数 vs 逻辑量子比特数（嵌入后的有效规模）
  - Pegasus 度数（degree=15）、Zephyr 度数
  - 典型嵌入场景下的链长分布
  - CQM / NL Solver 的变量上限和约束类型支持

**产出**：`papers/t0-1-hardware-capability.md`

---

### T0.2 QUBO/Ising/CQM 建模范式综述

- [ ] 完成

**目标**：理解将组合优化问题映射为 QUBO 的通用方法论，重点关注约束处理策略。

**行动**：
- 搜索关键词：`"QUBO formulation" survey`、`"Ising formulations" NP problems`、`"constraint quadratic model" D-Wave`
- 重点文献：
  - Andrew Lucas (2014) "Ising formulations of many NP problems"
  - Fred Glover et al. QUBO 建模教程
  - D-Wave Ocean SDK 文档中 CQM 说明
- 梳理约束编码的三种路径：(a) 罚函数法 (b) CQM 原生约束 (c) 混合求解器
- 记录每种方法引入的额外变量数量级

**产出**：`papers/t0-2-qubo-modeling-paradigm.md`

---

### T0.3 Minor Embedding 机制与开销模型

- [ ] 完成

**目标**：建立"问题图结构 → 嵌入开销"的定性判断能力。

**行动**：
- 搜索关键词：`"minor embedding" Pegasus complexity`、`"chain length" embedding quality`、`"clique embedding" Pegasus`
- 重点关注：
  - 完全图 K_n 嵌入 Pegasus 的已知结果（n 上限、链长增长）
  - 稀疏图（平面图、有界度图、网格图）嵌入的优势
  - chain break 对解质量的影响
- 总结"图结构特征 → 预期嵌入难度"的映射规律

**产出**：`papers/t0-3-embedding-overhead.md`

---

## 阶段一：候选问题全景扫描

> 需要阶段零的基础认知，四个任务顺序递进。

### T1.1 候选空间优化问题清单

- [ ] 完成

**目标**：系统枚举可能与量子退火结合的空间优化问题。

**行动**：
- 分批搜索以下关键词组合：
  - `"quantum annealing" "traveling salesman"`
  - `"quantum annealing" "facility location" OR "p-median"`
  - `"quantum annealing" "maximum coverage" OR "set cover"`
  - `"quantum annealing" "vehicle routing" OR "VRP"`
  - `"quantum annealing" "graph partitioning" OR "spatial clustering"`
  - `"quantum annealing" "graph coloring" planar`
  - `"quantum annealing" "quadratic assignment" OR "QAP"`
  - `"quantum annealing" "network design" OR "Steiner tree"`
  - `"QUBO" "spatial optimization"`
- 每个方向浏览前 10-15 篇结果，判断文献丰富度（多/中/少/无）
- 建立 8-12 个候选问题的初始清单

**产出**：`analysis/t1-1-candidate-list.md`（候选清单表，含文献丰富度标注）

---

### T1.2 各问题 QUBO 建模复杂度速查

- [ ] 完成

**目标**：快速评估每个候选问题的 QUBO 变量数和耦合密度。

**行动**：
- 对每个候选问题搜索：`"[问题名]" QUBO formulation variables`
- 查找或推导每个问题的 QUBO 变量数量级（用问题规模 n 表示），例如：
  - TSP: O(n²) 变量，全互联耦合
  - p-median: O(n·p) 到 O(n²) 变量
  - 图着色: O(n·k) 变量（k 为颜色数）
  - QAP: O(n²) 变量，全互联耦合
- 记录约束数量和类型，评估罚函数引入的额外耦合

**产出**：更新 `analysis/t1-1-candidate-list.md`，增加"QUBO 变量数量级"和"耦合图密度"列

---

### T1.3 各问题经典求解难度速查

- [ ] 完成

**目标**：评估每个候选问题在 n=20~200 规模下的经典算法表现。

**行动**：
- 搜索：`"[问题名]" exact algorithm computational complexity`、`"[问题名]" benchmark small scale`
- 对每个问题回答：
  - 精确算法能在合理时间内处理多大规模？（例：TSP 的 Concorde 在 n=数千时仍可精确求解）
  - 在 n=20~200 下，经典启发式是否已经高效？
  - 是否存在"小规模但硬"的实例类别？（如图着色的相变区域、特定密度的 QAP）
- 特别关注空间结构（距离矩阵稀疏性、平面性）对经典算法难度的影响

**产出**：更新 `analysis/t1-1-candidate-list.md`，增加"经典难度@小规模"评级（易/中/难）

---

### T1.4 三维交叉打分与初步筛选

- [ ] 完成

**目标**：对候选问题综合评分排序，选出 top 3-4 进入深入分析。

**行动**：
- 建立三维评分矩阵（每维 1-5 分，附理由）：
  - **维度 A — 嵌入友好度**：QUBO 变量少、耦合图稀疏、与硬件拓扑匹配 → 高分
  - **维度 B — 小规模经典难度**：n=20~200 范围经典算法效果差 → 高分
  - **维度 C — 文献基础与研究空间**：已有相关研究但未饱和、存在改进空间 → 高分
- 按加权总分排序，选出 top 3-4

**产出**：`analysis/t1-4-screening-result.md`（评分矩阵、排名、top 候选列表）

---

## 阶段二：Top 候选深入分析

> 对筛选出的 top 3-4 个问题逐一执行以下四个子任务。以 X 代表问题编号。

### T2.X.1 QUBO 建模方案详细对比

- [ ] 完成（需对每个 top 问题各执行一次）

**目标**：全面了解该问题已有的 QUBO/CQM 建模方案，对比变量效率。

**行动**：
- 深度搜索：`"[问题名]" "QUBO" OR "Ising" OR "quantum annealing" formulation`
- 逐篇阅读（预计每问题 3-8 篇），记录：
  - 决策变量定义方式（binary / one-hot / domain wall encoding）
  - 约束处理方式（罚函数系数、slack 变量数量）
  - QUBO 矩阵规模 vs 问题规模 n 的关系
  - 实验规模和结果质量
- 关注是否有利用空间结构简化建模的方法

**产出**：`papers/t2-X-1-[问题名]-qubo-models.md`

---

### T2.X.2 嵌入实验数据收集

- [ ] 完成（需对每个 top 问题各执行一次）

**目标**：收集该问题在 D-Wave 硬件上的实际嵌入数据。

**行动**：
- 搜索：`"[问题名]" "D-Wave" embedding chain`
- 收集数据点：
  - Chimera/Pegasus/Zephyr 上实际嵌入过的最大规模
  - 平均链长和最大链长
  - chain break rate 及其对解质量的影响
  - 是否使用了特定嵌入策略（手工嵌入、结构化嵌入）
- 缺乏直接数据时，基于 T0.3 的框架进行估算

**产出**：追加到 `papers/t2-X-1-[问题名]-qubo-models.md` 或独立文件

---

### T2.X.3 量子退火 vs 经典基准对比

- [ ] 完成（需对每个 top 问题各执行一次）

**目标**：收集该问题上量子退火与经典算法的性能对比数据。

**行动**：
- 搜索：`"[问题名]" "quantum annealing" benchmark comparison classical`
- 关注维度：
  - **解质量**：最优解差距（optimality gap）
  - **求解时间**：含嵌入 + 退火 + 后处理的总 time-to-solution
  - **规模依赖**：性能差距如何随问题规模变化
  - **实例类型依赖**：哪类实例上量子退火相对较好/较差
- 特别关注 time-to-target (TTS) 指标
- 记录经典对手身份（CPLEX、Gurobi、模拟退火、遗传算法等）

**产出**：`analysis/t2-X-3-[问题名]-benchmark.md`

---

### T2.X.4 "甜区"综合分析

- [ ] 完成（需对每个 top 问题各执行一次）

**目标**：判断该问题是否存在量子退火的"甜区"（sweet spot）。

**行动**：
- 综合分析三维交叉约束：
  - 嵌入限制下的问题规模上限 → 此上限内经典算法是否已足够好？
  - 经典算法仍困难的区间 → 量子退火在实验中是否展现竞争力？
  - 是否存在特定实例类别/参数区间，三条件同时满足？
- 识别关键开放问题和研究缺口

**产出**：`analysis/t2-X-4-[问题名]-sweet-spot.md`

---

## 阶段三：横向比较与综合收敛

### T3.1 候选问题横向对比矩阵

- [ ] 完成

**目标**：在统一框架下对比所有深入分析过的问题，生成最终排名。

**行动**：
- 建立横向对比表，维度：QUBO 变量效率、耦合密度与拓扑匹配度、可嵌入最大规模、该规模经典难度、现有 QA 最佳结果、文献成熟度与剩余空间
- 标准化评分，生成最终排名

**产出**：`analysis/t3-1-cross-comparison.md`

---

### T3.2 硬件拓扑利用策略专题

- [ ] 完成

**目标**：探索是否有专门利用 Pegasus/Zephyr 拓扑来降低空间问题嵌入开销的方法。

**行动**：
- 搜索：`"native embedding" Pegasus`、`"topology-aware" QUBO`、`"hardware-efficient" formulation D-Wave`
- 关注：
  - 直接在硬件拓扑上设计问题编码（而非先建模再嵌入）的研究
  - Pegasus/Zephyr 局部结构是否天然匹配某些空间问题的图结构

**产出**：`papers/t3-2-topology-aware-strategies.md`

---

### T3.3 CQM/混合求解器路径补充评估

- [ ] 完成

**目标**：评估 CQM 和 Hybrid Solver 是否改变候选排名。

**行动**：
- 搜索：`"constrained quadratic model" D-Wave performance`、`"hybrid solver" D-Wave benchmark`
- 分析差异：变量规模更大、原生约束支持、量子成分占比
- 重新评估：使用 CQM 路径后排名是否变化

**产出**：`analysis/t3-3-cqm-hybrid-assessment.md`

---

### T3.4 最终综合报告

- [ ] 完成

**目标**：回答核心研究问题，形成完整结论。

**行动**：
- 综合所有阶段分析，撰写报告：
  - **结论**：最有可能落在"甜区"的空间优化问题排名及理由
  - **证据链**：支持结论的关键文献和数据
  - **不确定性**：哪些判断缺乏充分证据
  - **研究建议**：从文献走向实验验证的推荐起步方案
  - **文献地图**：核心论文分类表

**产出**：`analysis/t3-4-final-report.md`，同步更新 `progress.md`

---

## 任务依赖关系

```
阶段零（并行）:  T0.1 ─┐
                  T0.2 ─┼──→ 阶段一（顺序）: T1.1 → T1.2 → T1.3 → T1.4
                  T0.3 ─┘                                          │
                                                                    ↓
阶段二（每个 top 问题）:  T2.X.1 → T2.X.2 → T2.X.3 → T2.X.4
                          （3-4 个问题可部分并行）
                                        │
                                        ↓
阶段三（顺序）:  T3.1 → T3.2 → T3.3 → T3.4
```
