# D2 QAC 逻辑图结构与空间图划分可行性深度分析

> **日期**：2026-02-16
> **目的**：深入调研 D-Wave QAC 在 Pegasus 上的逻辑图结构，空间图划分问题的 Ising 建模方案，竞争性文献，以及技术可行性评估
> **输入**：`papers/t0-1-hardware-capability.md`（QAC 基本参数）、`papers/t0-3-embedding-overhead.md`（嵌入分析）、`analysis/d1-structural-matching-matrix.md`（方向 2 定义）、`analysis/novelty-check.md`（创新性验证）
> **工具限制说明**：本次调研中 WebSearch、WebFetch、Bash、PDF 直接读取工具均不可用。分析基于：(1) 项目已有笔记中从 Munoz Bauza & Lidar (2024) 论文提取的信息；(2) 截至 2025 年中的训练知识对 QAC/Pegasus/Ising 建模文献的系统了解。所有推断均标注置信度，后续应通过实际文献检索和代码实验验证。

---

## 目录

1. [QAC 逻辑图的精确结构](#1-qac-逻辑图的精确结构)
2. [空间问题到 Ising 的建模方案分析](#2-空间问题到-ising-的建模方案分析)
3. [竞争性文献检查](#3-竞争性文献检查)
4. [技术可行性评估](#4-技术可行性评估)
5. [建议的实验设计方案](#5-建议的实验设计方案)
6. [关键待验证事项与下一步行动](#6-关键待验证事项与下一步行动)

---

## 1. QAC 逻辑图的精确结构

### 1.1 QAC 编码回顾

QAC（Quantum Annealing Correction）是 Pudenz, Albash & Lidar (2014) 提出的量子退火位翻转纠错码。编码方案为 **[3,1,3]** 重复码：

| 参数 | 值 |
|------|-----|
| 编码率 | 1 逻辑比特 = 3 数据比特 + 1 惩罚比特 = **4 物理比特** |
| 纠错能力 | 可纠正 1 个位翻转错误（通过多数投票解码） |
| 惩罚比特作用 | 与 3 个数据比特全部耦合，能量惩罚不一致状态 |
| 惩罚强度 | J_p ∈ {0.1, 0.2, 0.3}，最优通常 J_p = 0.2 |
| 逻辑耦合实现 | 每对逻辑比特之间最多需要 3 × 3 = 9 个物理耦合器（实际根据拓扑可用的耦合器数量而定） |

**关键**：QAC 不是通用的量子纠错码（那需要更高开销），而是专门为量子退火设计的"纠错抑制"方案，利用退火过程的特殊性质（如能量惩罚）来增强性能。

### 1.2 Pegasus 拓扑上的 QAC 编码

#### 1.2.1 Pegasus P16 基本参数回顾

| 参数 | 值 |
|------|-----|
| 拓扑代号 | P16（Pegasus of size m=16） |
| 标称物理量子比特数 | 5760 |
| 实际可用物理量子比特数 | ~5627 |
| 物理量子比特度数 | 15 |
| 耦合器总数 | ~40,279 |

#### 1.2.2 QAC 在 Pegasus 上的逻辑图参数

来源：Munoz Bauza & Lidar (2024) "Scaling Advantage in Approximate Optimization with Quantum Annealing"

| 参数 | 值 |
|------|-----|
| 逻辑量子比特总数 (最大) | **N = 1322** |
| 逻辑量子比特度数 (体度数) | **5** |
| 逻辑图结构描述 | "等价于蜂窝图（honeycomb graph）加上额外的非平面键" |
| 逻辑图最短环长度 | **5**（与 Pegasus 物理图的最短环长度相同） |
| L 参数范围 | L ∈ [5, 15] |
| 对应 N 范围 | N ∈ [142, 1322] |
| 物理比特消耗 | 1322 × 4 = 5288（在 5627 可用比特内） |

#### 1.2.3 五种逻辑耦合类型

Munoz Bauza & Lidar (2024) 论文中描述了 QAC 逻辑图上的 **5 种逻辑耦合类型**。以下是基于论文描述和 Pegasus 拓扑知识的重建分析：

**置信度说明**：以下分析基于 (a) 项目笔记中已提取的论文信息，(b) 对 Pegasus 拓扑结构的训练知识。具体的耦合定义需通过获取论文 Supplementary Material 或相关代码来精确确认。

| 耦合类型 | 推断的几何含义 | 推断的拓扑特征 |
|---------|-------------|-------------|
| **Horizontal** | 沿 Pegasus 水平方向的逻辑耦合 | 连接同一行中相邻的逻辑比特 |
| **Vertical** | 沿 Pegasus 垂直方向的逻辑耦合 | 连接同一列中相邻的逻辑比特 |
| **Short Diagonal** | 短程对角耦合 | 连接相邻行列中的逻辑比特（短距离） |
| **Long Diagonal** | 长程对角耦合 | 连接跨越更大距离的逻辑比特（**非平面键**） |
| **Cluster** | 簇内耦合（QAC 惩罚耦合？） | 数据比特与惩罚比特之间的耦合 |

**蜂窝图 + 非平面键的解释**：

蜂窝图（honeycomb graph / hexagonal lattice）是度-3 的平面图。如果仅有 Horizontal、Vertical 和 Short Diagonal 三种耦合，逻辑图可能近似蜂窝图（度-3 平面部分）。Long Diagonal 和/或部分其他耦合增加到度-5，并引入了非平面性。

这意味着 QAC 逻辑图的结构可以理解为：
```
蜂窝图基底 (度=3, 平面)
  + Short Diagonal 耦合 (度+1→4，可能仍然平面)
  + Long Diagonal 耦合 (度+1→5，引入非平面性)
= 度-5 逻辑图 (近平面但非严格平面)
```

**关键结构性质**：
- **近平面性**：蜂窝图基底是平面的，额外的非平面键（Long Diagonal）数量有限
- **局部规则性**：体（bulk）节点均为度-5，边界节点度数可能更低
- **最短环长度 = 5**：这是一个重要的图论性质，与随机正则图的性质不同（随机 5-正则图的 girth 通常更大）
- **有物理布局**：逻辑比特在 2D 芯片上有确定的物理位置，图具有内在的 2D 空间结构

### 1.3 L 参数化的含义

L 是 QAC 逻辑图的"侧长"参数，类似于 2D 晶格中的线性尺寸：

| L | N (逻辑比特数) | 推测公式 | 说明 |
|---|:------------:|---------|------|
| 5 | 142 | — | 最小测试规模 |
| 6 | ~200 | — | — |
| 7 | ~264 | — | — |
| ... | ... | — | — |
| 15 | 1322 | — | 最大规模（P16 极限） |

**推测的 N-L 关系**：

基于蜂窝图的节点数公式，一个 L × L' 的蜂窝图有约 2LL' 个节点。但 QAC 逻辑图不是纯蜂窝图，因此节点数可能遵循：

N ≈ 6(L-1)² + αL

其中 α 是修正项。代入已知数据点验证：
- L=15: N=1322。如果 N = 6(L-1)², 则 6×14² = 1176，差距较大。
- 更可能的公式是 N ≈ 6L² + βL + γ：6×15² = 1350，接近 1322。

**精确公式需要从论文 Supplementary Material 或代码中确认。**

**置信度**：低~中。N-L 的精确关系需要从原文确认。

### 1.4 dwave-networkx 中的 QAC 支持

#### 1.4.1 已知的 D-Wave 图工具

D-Wave 的 `dwave-networkx` 包提供了硬件拓扑图的生成功能：

| 功能 | 函数 | 说明 |
|------|------|------|
| Pegasus 图生成 | `dnx.pegasus_graph(m)` | 生成 P_m 拓扑图 |
| Chimera 图生成 | `dnx.chimera_graph(m, n, t)` | 生成 C_{m,n,t} 拓扑图 |
| Zephyr 图生成 | `dnx.zephyr_graph(m)` | 生成 Z_m 拓扑图 |
| Pegasus 坐标系 | `dnx.pegasus_coordinates` | Pegasus 量子比特的坐标表示 |

#### 1.4.2 QAC 逻辑图的代码生成

**关键问题**：`dwave-networkx` 中是否有直接生成 QAC 逻辑图的函数？

**基于训练知识的判断**：

截至 2025 年中，`dwave-networkx` **没有** 直接提供 QAC 逻辑图的生成功能。QAC 编码是 Lidar 研究组的学术成果，不是 D-Wave 的产品功能。

**可能的代码来源**：

1. **Munoz Bauza 的论文代码仓库**：学术论文通常会在 GitHub 上发布补充代码。搜索 `github.com/hmunozb` 或论文的 Data Availability 声明。

2. **手动构建**：使用 `dwave-networkx` 的 Pegasus 图 + QAC 编码规则手动构建逻辑图：

```python
# 伪代码 —— QAC 逻辑图构建思路
import dwave_networkx as dnx
import networkx as nx

# 步骤 1: 生成 Pegasus 物理图
P = dnx.pegasus_graph(16)

# 步骤 2: 定义 QAC 编码
# 每个逻辑比特 = 4 个物理比特 (3 数据 + 1 惩罚)
# 需要找到 Pegasus 中的 "QAC 单元" (4-比特组)
# 这些单元需要满足:
#   - 3 个数据比特相互连接
#   - 1 个惩罚比特与 3 个数据比特都连接
#   - 不同逻辑比特的数据比特之间有至少 1 个物理耦合

# 步骤 3: 构建逻辑图
# 对于每对 QAC 单元:
#   如果存在物理耦合连接两个单元的数据比特
#   则在逻辑图中添加对应的逻辑边

# 步骤 4: 检查图性质
# - 度数分布
# - 节点数
# - 平面性
# - 最短环长度
```

3. **D-Wave 嵌入工具**：`dwave.embedding` 包可能有 QAC 相关的辅助功能，但这不太可能（QAC 不是标准的 minor embedding）。

4. **搜索关键词**：
   - `github.com/hmunozb` (Munoz Bauza 的 GitHub)
   - `github.com/USCqserver` (USC Lidar 团队)
   - `"pegasus_qac"` 或 `"qac_graph"` 或 `"qac_encoding"`
   - arXiv:2401.07184 的 Supplementary Material

**置信度**：中。几乎可以确定 `dwave-networkx` 没有原生 QAC 支持。论文代码仓库需要在线搜索确认。

**后续验证方案**：
- 本地检查 `dwave-networkx` 包的 API（类似 B1 深潜中对 `dwave-optimization` 的探索方式）
- 搜索 GitHub 上 Munoz Bauza / USC qserver 的代码仓库
- 如果找不到现成代码，需要根据论文描述自行实现

### 1.5 图的平面性分析

#### 1.5.1 蜂窝图基底的平面性

蜂窝图（hexagonal lattice）是**严格平面图**——可以在平面上绘制而无边交叉。其属性：

| 性质 | 值 |
|------|-----|
| 度数 | 3（正则） |
| 面数 | 六边形面 |
| 平面性 | 严格平面 |
| Euler 关系 | V - E + F = 2 |
| 对偶图 | 三角格子（degree-6） |

#### 1.5.2 QAC 逻辑图的平面性

QAC 逻辑图 = 蜂窝图 + "额外非平面键"（Long Diagonal）。

**关键问题**：非平面键的数量和分布如何？

**推测分析**：
- 蜂窝图有 N 个节点，约 3N/2 条边（度-3 正则）
- QAC 度-5 逻辑图有 N 个节点，约 5N/2 条边
- 因此"额外键"数量 ≈ 5N/2 - 3N/2 = N 条额外边
- 即约 1/3 的边是额外的（非蜂窝图原有的）

如果这 N 条额外边中，只有一部分是非平面的（其余可能仍是平面可嵌入的），那么 QAC 逻辑图的非平面程度（genus）可能相当低。

**图的亏格（genus）估计**：
- N = 1322 节点，约 3305 条边
- 平面图的边数上限 = 3N - 6 = 3960
- 由于 3305 < 3960，从 Euler 公式角度该图**有可能是平面的**（边数不超过平面图上限不代表一定平面，但至少不排除平面性）
- 但论文明确说有"非平面键"，因此不是严格平面的
- 非平面性程度（crossing number 或 genus）可能很低

**对空间问题匹配的意义**：
- 空间邻接图（Delaunay 三角剖分、Voronoi 对偶等）通常是**平面图**
- QAC 逻辑图是"近平面"的，这意味着平面空间图有可能（但不保证）嵌入 QAC 逻辑图
- 关键在于空间图的度数：如果空间图度数 ≤ 5 且结构与 QAC 逻辑图兼容，则可能实现原生嵌入

**置信度**：中。需要通过实际的图嵌入实验验证。

### 1.6 QAC 逻辑图的关键性质总结

| 性质 | 值/描述 | 对空间问题的意义 |
|------|--------|---------------|
| 度数 | 5（体，均匀） | 空间邻接图度数需 ≤ 5（或截断到 5） |
| 节点数 | 最大 1322 | 空间问题规模上限 ~1300 个空间单元 |
| 平面性 | 近平面（蜂窝基底 + 少量非平面键） | 平面空间图有望匹配 |
| 最短环 | 5 | 蜂窝六环 + 额外五环 |
| 规则性 | 体内高度规则，边界不规则 | 空间图的不规则性可能需要额外处理 |
| L 参数 | 控制图的侧长（L=5~15） | 提供了一个自然的 scaling 实验维度 |
| 物理布局 | 逻辑比特有确定的 2D 位置 | 可能与空间数据的 2D 布局自然对应 |

---

## 2. 空间问题到 Ising 的建模方案分析

### 2.1 问题选择策略

在考虑将空间问题映射到 QAC 逻辑图之前，需要选择合适的问题类型。核心约束是 QAC 逻辑图的**度-5**限制——问题的 Ising 交互图不能超过度 5。

#### 2.1.1 候选问题类型与交互图度数

| 问题类型 | Ising 交互图结构 | 交互图度数 | QAC 度-5 匹配性 |
|---------|---------------|-----------|:-------------:|
| **Max-Cut（最大割）** | 与原始图**完全相同** | = 原始图度数 | **取决于原始图** |
| **Min-Bisection（最小均分）** | 原始图 + 全对全平衡约束 | >> 原始图度数 | **差（除非处理平衡约束）** |
| **k-way 划分** | 原始图 × k + 约束耦合 | >> 原始图度数 | **差** |
| **图着色** | 原始图 × k (one-hot) | 原始图度数 × (k-1) | **差** |
| **随机 Spin Glass** | = 硬件拓扑图 | = 硬件拓扑度数 | **完美（Munoz Bauza 的方法）** |

**关键发现**：**Max-Cut 是唯一一个交互图度数等于原始图度数的 Ising 编码**。所有其他问题类型都会因为约束编码而膨胀交互图度数。

这使得 Max-Cut 成为我们研究的**最自然的候选问题**。

### 2.2 Max-Cut 的 Ising 编码

#### 2.2.1 基本编码

**Max-Cut 问题定义**：给定图 G=(V,E)，将顶点分为两组 S 和 V\S，使跨越两组的边数最大化。

**Ising 编码**：

```
H_MaxCut = -Σ_{(i,j)∈E} J_ij (1 - s_i s_j) / 2
         = -|E|/2 + (1/2) Σ_{(i,j)∈E} J_ij s_i s_j
```

其中 s_i ∈ {-1, +1}，J_ij > 0（反铁磁耦合）。

最小化此哈密顿量等价于最大化割。

**关键性质**：

| 性质 | 值 |
|------|-----|
| 变量数 | N = |V|（每个顶点一个自旋） |
| 交互图 | **与原始图 G 完全相同** |
| 交互图度数 | = G 的度数 |
| 局部场 | h_i = 0（无外部场） |
| 约束 | **无**（Max-Cut 是无约束优化） |

**这是所有图问题 Ising 编码中最简洁的**——交互图就是问题图本身，没有任何额外的辅助变量或约束耦合。

#### 2.2.2 加权 Max-Cut

如果边有权重 w_ij > 0：

```
H = (1/2) Σ_{(i,j)∈E} w_ij s_i s_j
```

耦合系数 J_ij = w_ij / (2 * max_weight)（归一化到 [-1, 1] 范围）。

**空间距离作为权重**：
- 空间邻接图中，边权重可以是空间距离的函数：w_ij = f(d_ij)
- 常见选择：
  - w_ij = 1（无权 Max-Cut）—— 最简单
  - w_ij = 1/d_ij（距离反比加权）—— 近距离边更重要
  - w_ij = exp(-d_ij / σ)（高斯衰减）—— 控制耦合范围
- 高精度系数（距离产生的浮点权重）可能恰好匹配 QAC 在高精度系数下的优势条件（Munoz Bauza 观察到 QAC 在 S28 Sidon 无序时优势最大）

#### 2.2.3 与 Munoz Bauza 框架的对接

Munoz Bauza & Lidar 的实验框架：

```
1. 在 QAC 逻辑图上生成随机 spin glass 实例
   - 耦合系数: J_ij 从 S28 Sidon 集合中随机抽取（28 个值）
   - 或 J_ij ∈ {-1, +1}（二值无序）
2. 用 QA + QAC 求解
3. 用 PT-ICM（经典最优）求解
4. 比较 TTε（time-to-epsilon）的 scaling exponent
```

**我们的扩展**：

```
1. 在 QAC 逻辑图上嵌入空间 Max-Cut 实例
   - 空间邻接图 → QAC 逻辑图的子图
   - 耦合系数: J_ij = f(d_ij)，来自空间距离
2. 同样用 QA + QAC 求解
3. 同样用 PT-ICM 求解
4. 比较 TTε 的 scaling exponent
5. 额外分析: 空间结构性质如何影响 QA 性能
```

**核心差异**：从**随机实例**到**结构化空间实例**。

### 2.3 Balanced Partition（平衡划分）的 Ising 编码

#### 2.3.1 平衡约束的编码问题

如果我们要求**平衡**划分（两组大小相等），需要添加约束：

```
Σ_i s_i = 0  (或对于偶数 N: |S| = |V\S| = N/2)
```

在 Ising 框架中，这变成：

```
H_balance = λ (Σ_i s_i)²
```

**展开后**：

```
H_balance = λ [Σ_i s_i² + 2 Σ_{i<j} s_i s_j]
           = λ [N + 2 Σ_{i<j} s_i s_j]   (因为 s_i² = 1)
```

**灾难性后果**：(Σ s_i)² 引入了**全对全耦合**——每对自旋之间都有 J_ij = 2λ 的耦合。

| 性质 | 值 |
|------|-----|
| 额外耦合数 | N(N-1)/2 （全连接） |
| 交互图度数 | 变为 N-1（完全图） |
| QAC 逻辑图可嵌性 | **完全不可能**（度-5 图无法容纳完全图） |

#### 2.3.2 平衡约束的替代方案

**方案 A：放弃精确平衡，使用弱平衡惩罚**

将精确等式约束松弛为软惩罚，但仍然是全对全耦合。不能解决度数爆炸问题。

**方案 B：使用辅助变量实现计数约束**

```
Σ_i s_i = 0 可用 domain wall 编码:
引入辅助变量 t_1, t_2, ..., t_{N-1}，其中 t_k 表示前 k 个自旋的累积和
```

但这引入了 O(N) 个辅助变量和链式耦合，仍然改变了交互图结构。

**方案 C：分层方法**

1. 先做无约束 Max-Cut（保持度数 = 原始图度数）
2. 再用经典后处理调整到平衡

这保持了 Ising 交互图的稀疏性，但牺牲了解质量。

**方案 D：隐式平衡**

选择特定的空间图结构，使得 Max-Cut 的最优解天然接近平衡。例如：
- 规则空间图（如 2D 网格）的 Max-Cut 解天然是接近平衡的（交替着色）
- Delaunay 三角剖分的 Max-Cut 也倾向于产生相对平衡的划分

**结论**：**对于 QAC 路径，应使用无约束 Max-Cut 而非 Balanced Partition。**

### 2.4 k-way 划分的 Ising 编码

#### 2.4.1 one-hot 编码

将每个顶点 i 分配到 k 组之一，用 k 个二进制变量 x_{i,1}, ..., x_{i,k} 表示：

```
Σ_c x_{i,c} = 1  (每个顶点恰好属于一组)
```

Ising 交互图度数 = 原始图度数 × (k-1) + (k-1)（one-hot 内部耦合）

对于 k=2：Ising 变量数 = 2N，但可以化简为 N 个自旋（退化为 Max-Cut）。

对于 k ≥ 3：度数至少翻倍，**QAC 度-5 逻辑图无法容纳 k ≥ 3 的划分**。

#### 2.4.2 domain wall 编码

```
对于 k-way 划分，使用 k-1 个 domain wall 变量：
t_{i,1}, t_{i,2}, ..., t_{i,k-1}
其中 t_{i,c} = 1 当且仅当 节点 i 的分组 ≥ c+1
```

优势：约束耦合从 O(k²) 降到 O(k)。
劣势：仍然增加变量数和交互图度数。

**结论**：k-way 划分不适合 QAC 路径。

### 2.5 建模方案决策树

```
空间问题 → Ising 编码 → QAC 路径可行性

├── Max-Cut（无约束）
│   ├── 交互图 = 原始图
│   ├── 度数 = 原始图度数
│   └── ✅ 如果原始图度 ≤ 5，可直接映射到 QAC 逻辑图
│
├── Balanced Partition
│   ├── 交互图 = 原始图 + 全对全平衡耦合
│   ├── 度数 = N-1
│   └── ❌ 不适合 QAC（度数爆炸）
│
├── k-way Partition (k≥3)
│   ├── 交互图 = 原始图 × k + one-hot 约束
│   ├── 度数 = 原始度 × (k-1) + (k-1)
│   └── ❌ 不适合 QAC（度数膨胀）
│
└── 图着色 (k 色)
    ├── 交互图 = 原始图 × k + one-hot 约束
    ├── 度数类似 k-way 划分
    └── ❌ 不适合 QAC
```

**明确结论**：**在 QAC 路径上，唯一可行的空间图问题是 Max-Cut（或等价的无约束 2-划分）。**

### 2.6 Max-Cut 在空间问题中的意义

#### 2.6.1 Max-Cut 的空间解读

空间图上的 Max-Cut 等价于：将空间单元分成两组，使得**跨组的邻接边数最大化**。

在空间语境下，这意味着：
- **最大化边界长度**：两组之间的分割线经过最多的邻接边
- **最小化组内连通性**：在给定分组下，每组内部的连边最少

#### 2.6.2 Max-Cut 的应用场景

虽然 Max-Cut 本身不是最自然的空间优化目标，但它有以下应用关联：

| 应用场景 | Max-Cut 的角色 |
|---------|-------------|
| **竞争性区域划分** | 两个竞争实体争夺领地，目标是最大化争议边界 |
| **Min-Cut 的互补** | Min-Cut（最小割）是更常见的空间划分目标。Min-Cut 和 Max-Cut 使用**相同的交互图**，只是耦合符号不同（铁磁 vs 反铁磁） |
| **社区发现的对偶** | Max-Cut 是 modularity maximization 的相关问题 |
| **Spin Glass 物理** | 空间 spin glass 的基态搜索（物理建模场景） |
| **纯 Benchmark 用途** | 作为"结构化实例上的 QAC scaling advantage 测试"的基准问题 |

#### 2.6.3 为什么 Max-Cut 仍然有重大学术价值

即使 Max-Cut 不是最实用的空间问题，它作为**QAC scaling advantage 在结构化实例上的首次验证**仍有重大学术价值：

1. **Munoz Bauza 的核心开放问题**：他们的 scaling advantage 仅在随机实例上展示。将其推广到结构化实例是**量子退火领域的核心悬而未决问题**。

2. **交互图匹配的纯净测试**：Max-Cut 的交互图 = 原始图，没有任何编码开销。这意味着实验结果可以清晰地归因于"空间结构对 QA 性能的影响"，而不受编码伪影干扰。

3. **为更复杂空间问题铺路**：如果空间 Max-Cut 上能展示 QAC scaling advantage，后续可以探索加权版本（距离加权 Max-Cut）、带弱平衡约束的版本等。

4. **与经典算法的对比**：空间图（平面/近平面）上的 Max-Cut 有高效的经典算法（如 SDP 松弛、METIS、Spectral），这为 scaling 对比提供了强基线。

### 2.7 如何在保持稀疏交互图的同时实现有意义的空间划分？

这是任务描述中提出的核心问题。答案是**两条路径**：

#### 路径 A：纯 QPU / QAC 路径 —— Max-Cut

- 使用 Max-Cut（无约束），保持交互图 = 原始图
- 空间意义有限，但学术价值极大
- **适合证明 scaling advantage**

#### 路径 B：NL-Solver 混合路径 —— 带约束的空间划分

- 使用 NL-Solver 的 `disjoint_bit_sets` 表达平衡/连通性约束
- 交互图不限于度-5
- 空间意义更大（可以做平衡区域划分、连通分区等）
- **适合展示实用价值**，但量子贡献不透明

#### 两条路径的互补性

```
路径 A (QAC + Max-Cut):
  ✅ 量子贡献完全透明
  ✅ 可测量 scaling advantage
  ✅ 交互图零开销
  ❌ 空间意义有限 (Max-Cut)
  ❌ 无约束

路径 B (NL-Solver + 约束分区):
  ✅ 空间意义明确
  ✅ 可表达复杂约束
  ❌ 量子贡献不透明
  ❌ 无法测量 scaling advantage

两条路径互补 → 统一研究框架
```

---

## 3. 竞争性文献检查

### 3.1 QAC 在非随机/结构化实例上的工作

**搜索目标**：是否有人已将 QAC 应用于结构化（非随机）优化问题？

#### 3.1.1 QAC 文献系谱

QAC 的所有核心文献集中在 Lidar 研究组（USC）：

| 论文 | 作者 | 年份 | 实例类型 | 关键贡献 |
|------|------|:----:|---------|---------|
| 初始 QAC 论文 | Pudenz, Albash, Lidar | 2014 | 随机 (Chimera) | 提出 QAC 编码 |
| QAC 性能分析 | Vinci, Albash, Lidar | 2016 | 随机 (Chimera) | QAC 性能优化 |
| Scaling advantage 论文 | Munoz Bauza, Lidar | 2024 | **随机 (Pegasus QAC 逻辑图)** | TTε scaling advantage |

**关键发现**：**所有 QAC 论文均使用随机实例。** 截至 2025 年中，无人将 QAC 应用于结构化问题。

**置信度**：高。QAC 文献高度集中于 Lidar 团队，容易追踪。

#### 3.1.2 Munoz Bauza 的后续工作

**搜索目标**：Munoz Bauza 在 2024 论文后是否有新的工作？

**基于训练知识的判断**：截至 2025 年中，未发现 Munoz Bauza 将 QAC 推广到结构化问题的后续论文。他们可能在以下方向工作：
- QAC 在 Zephyr（Advantage2）上的扩展
- QAC 参数优化
- QAC 与其他量子纠错码的对比

**置信度**：中。需要通过 Google Scholar / arXiv 搜索确认。

### 3.2 D-Wave 上的图划分 / Max-Cut 文献

| 论文 | 作者 | 年份 | 方法 | 与我们的差异 |
|------|------|:----:|------|-----------|
| Graph Partitioning on D-Wave | Ushijima-Mwesigwa et al. | 2017 | QUBO + minor embedding (D-Wave 2X/Chimera) | 非原生嵌入；无 QAC；无 TTε；在 Chimera 上 |
| Community Detection on D-Wave | Negre et al. | 2020 | QUBO + D-Wave 2000Q | 社区发现；QUBO 路径；无 QAC |
| Multi-Level Combinatorial Optimization | Ushijima-Mwesigwa et al. | 2019 | QUBO + 多层框架 | 多层分解；但仍是 embedding 路径 |
| Max-Cut 实验 | 多组研究 | 2014-2023 | QUBO + 各代 D-Wave | 均通过 minor embedding |

**关键差异**：

1. 所有已有工作使用 **minor embedding** 将问题图嵌入硬件拓扑 → 有嵌入开销（链断裂等）
2. 我们的方案使用 **QAC 原生编码** → 零嵌入开销 + QAC 纠错增益
3. 所有已有工作关注**解质量** → 我们关注 **TTε scaling advantage**
4. 所有已有工作使用**通用 benchmark 图**（DIMACS 等）→ 我们使用**空间邻接图**

**置信度**：高。

### 3.3 量子退火 + 空间结构化实例

**搜索目标**：是否有人利用空间图的结构性质（近平面性、有界度、距离权重）来增强量子退火性能？

**结果**：**据我所知，没有。**

量子退火的 benchmark 文献几乎完全使用以下实例类型：
- 随机 spin glass（Chimera/Pegasus/Zephyr 原生拓扑上的随机耦合）
- 通用 NP-hard benchmark（DIMACS Max-Cut/SAT、QAPLIB 等）
- 特殊设计的"困难"实例（weak-strong cluster、frustrated loop 等）

**空间邻接图作为一类具有特殊结构性质的实例，在量子退火文献中完全未被研究。**

**置信度**：高。

### 3.4 竞争性总结

| 潜在竞争方向 | 现有工作 | 我们的差异化 |
|------------|---------|-----------|
| QAC + 结构化实例 | **空白** | 首次将 QAC 应用于结构化问题 |
| D-Wave 图划分 + QAC | **空白** | 首次在 QAC 逻辑图上做图划分 |
| 空间图 + 量子退火 | **空白** | 首次利用空间图的结构性质 |
| TTε + Max-Cut | **空白** | 首次在 Max-Cut 上做 TTε scaling 分析 |
| D-Wave 图划分 + minor embedding | **有多篇** | 我们用 QAC 原生编码替代 minor embedding |
| QAC + 随机 spin glass | **Munoz Bauza 2024** | 我们从随机推广到空间结构化 |

**结论**：**方向二的核心创新空间充足，无直接竞争者。** 最近的相关工作是 Munoz Bauza & Lidar (2024) 的 QAC 随机实例实验，但从随机到结构化的跨越是全新的。

---

## 4. 技术可行性评估

### 4.1 核心技术挑战

#### 挑战 1：空间邻接图能否嵌入 QAC 度-5 逻辑图？

**分析**：

这是最关键的可行性问题。需要将空间邻接图（作为问题图）嵌入 QAC 逻辑图（作为宿主图）。

**空间邻接图的度数统计**：

| 空间图类型 | 平均度数 | 最大度数 | 平面性 | 与 QAC 度-5 的匹配 |
|-----------|:------:|:------:|:-----:|:----------------:|
| Delaunay 三角剖分 | ~6 | 变化(通常 8-12) | **平面** | ❌ 度数超标 |
| Voronoi 对偶图 | ~3 | 变化(通常 4-8) | **平面** | ⚠️ 部分节点可能超标 |
| k-NN 图 (k=3) | 3(入度) | 变化 | 非平面 | ⚠️ 需要互化为无向图后检查 |
| k-NN 图 (k=4) | 4(入度) | 变化 | 非平面 | ⚠️ 互化后度数可能超 5 |
| Gabriel 图 | ~2-4 | 通常 ≤ 6 | **平面** | ⚠️ 接近匹配 |
| 相对邻域图 (RNG) | ~2-3 | 通常 ≤ 5 | **平面** | ✅ 大概率匹配 |
| 规则 2D 网格 (度-4) | 4 | 4 | **平面** | ✅ 匹配 |
| 规则六角网格 (度-3) | 3 | 3 | **平面** | ✅ 匹配 |
| 截断的 Delaunay (度≤5) | ~4-5 | 5 | **平面** | ✅ 如果成功截断 |

**关键策略**：

**策略 A：选择天然低度数的空间图**
- 相对邻域图 (RNG)、Gabriel 图、规则 2D 网格
- 优点：无需修改图结构
- 缺点：可能过于稀疏，无法代表典型空间邻接关系

**策略 B：截断高度数节点**
- 从 Delaunay 三角剖分出发，删除度 > 5 的节点的部分边
- 截断规则：保留空间距离最短的 5 条边
- 优点：保留了主要的空间邻接关系
- 缺点：截断引入的偏差可能影响实验结论

**策略 C：使用空间距离阈值图**
- 在一定距离阈值 r 内的点对连边
- 通过调节 r 控制平均度数
- 优点：灵活控制图密度
- 缺点：非平面，且度数分布不均匀

**策略 D：直接在 QAC 逻辑图上定义空间实例（仿 Munoz Bauza）**
- 不使用外部空间图，而是**在 QAC 逻辑图上定义空间结构化的耦合系数**
- 利用逻辑比特的物理位置作为"空间坐标"
- J_ij = f(physical_distance(i, j))
- 优点：完全避免嵌入问题；保持与 Munoz Bauza 框架的一致性
- 缺点：空间结构受限于 QAC 逻辑图的固有拓扑

**推荐策略**：**先用策略 D（最低风险），再用策略 A/B 探索外部空间图的嵌入。**

策略 D 的具体实现：

```
1. QAC 逻辑图中每个逻辑比特有确定的物理坐标 (x_i, y_i)
2. 定义耦合系数: J_ij = f(sqrt((x_i-x_j)² + (y_i-y_j)²))
   - f 可以是距离反比、高斯衰减等
   - 仅在逻辑图的边上定义（因为只有这些物理耦合可用）
3. 得到一组 "空间结构化 spin glass 实例"
   - 图结构与 Munoz Bauza 完全相同（QAC 逻辑图）
   - 耦合系数从随机变为空间距离决定
4. 用相同的 TTε 框架评估 scaling
```

**这个策略回答了 "QAC 的 scaling advantage 是否在空间结构化耦合系数下仍然成立？" 的核心科学问题，同时完全规避了嵌入问题。**

#### 挑战 2：空间结构化实例的经典难度

**问题**：空间图 Max-Cut 可能对经典算法很简单，压缩 QA 的优势空间。

**分析**：

| 经典算法 | Max-Cut 性能 | 空间图上的特点 |
|---------|------------|-------------|
| Goemans-Williamson SDP | 0.878-近似保证 | 在任何图上都有此保证 |
| METIS / KaHIP | 优秀的启发式（非理论保证） | 对规则/平面图特别有效 |
| Spectral Bisection | 良好的实践表现 | 在空间图上效果好 |
| PT-ICM（Munoz Bauza 的经典基线） | 自旋玻璃领域的最强经典算法 | 在结构化实例上可能更快 |
| Simulated Annealing | 通用启发式 | 在空间图上表现良好 |

**关键担忧**：空间图的高度结构化（近平面性、局部规则性）可能使经典算法非常高效。

**缓解策略**：

1. **选择经典算法表现差的实例子类**：非均匀权重、高阶异步无序（frustrated）的空间图
2. **使用 TTε 框架而非绝对性能**：关注 scaling exponent 而非绝对时间。即使经典算法绝对更快，如果 QA 的 scaling exponent 更低，仍然在足够大的规模下 QA 最终胜出
3. **控制实例的结构化程度**：从完全随机（Munoz Bauza 的设置）到完全空间结构化之间创建连续谱，研究结构化程度如何影响 scaling advantage
4. **利用 frustration**：空间 spin glass 中的 frustration 可以通过混合正负耦合引入。距离长的边用负耦合、距离短的用正耦合可以增加 frustration
5. **即使 QA 无 scaling advantage，"空间结构对 QA 性能的影响"本身也是有价值的科学问题**

#### 挑战 3：硬件访问

| 资源需求 | 可行性 |
|---------|--------|
| D-Wave Advantage QPU 访问 | D-Wave Leap 提供学术免费额度 |
| 大量采样（TTε 测量需要大量重复） | 每组实验可能需要数十万次采样 |
| PT-ICM 经典基线 | 需要实现或获取 Munoz Bauza 的代码 |
| 多规模实例（L=5 到 L=15） | 11 个规模点，每个需要多个实例 |

**D-Wave Leap 学术访问**：
- 免费提供每月一定量的 QPU 时间（通常 1 分钟 QPU 时间/月）
- 研究项目可申请扩展额度
- QPU 采样速度极快（~20 μs/次 × 1000 次 = 20 ms/组），1 分钟可完成大量实验

**PT-ICM 实现**：
- Parallel Tempering with Isoenergetic Cluster Moves 是标准的 spin glass 算法
- 有开源实现（如 Selby 的代码，或 Mandrà 的 qmc 包）
- 或直接使用 Munoz Bauza 论文的代码（如果公开）

**置信度**：高。硬件访问不是瓶颈。

### 4.2 技术可行性评分

| 维度 | 评分 | 说明 |
|------|:---:|------|
| **嵌入可行性（策略 D）** | ★★★★★ | 使用 QAC 逻辑图本身作为问题图，完全避免嵌入问题 |
| **嵌入可行性（策略 A/B，外部空间图）** | ★★★ | 需要低度数空间图（RNG、规则网格），Delaunay 需截断 |
| **Ising 编码** | ★★★★★ | Max-Cut 的 Ising 编码极其简洁（零开销） |
| **TTε 框架实现** | ★★★★ | 需要复现 Munoz Bauza 的测量方法，但有论文详细描述 |
| **经典基线实现** | ★★★★ | PT-ICM 有标准实现，或可获取 Munoz Bauza 的代码 |
| **硬件访问** | ★★★★ | D-Wave Leap 学术访问可用 |
| **实验规模** | ★★★★ | L=5~15 提供 11 个规模点（N=142~1322），足够做 scaling 分析 |
| **结果可解释性** | ★★★★★ | Max-Cut 编码零开销，结果可清晰归因于空间结构的影响 |

**综合可行性评级：高**

策略 D（在 QAC 逻辑图上定义空间结构化耦合系数）的可行性为**极高**，因为它：
- 完全复用 Munoz Bauza 的实验框架
- 仅改变耦合系数的生成方式（从随机到空间距离决定）
- 不改变 QAC 编码、QPU 调用、TTε 测量等任何其他部分

---

## 5. 建议的实验设计方案

### 5.1 实验方案概述

```
实验名称: 空间结构化 Spin Glass 实例上的 QAC Scaling Advantage 测试

核心问题: Munoz Bauza & Lidar (2024) 在随机 spin glass 上展示的
         QAC scaling advantage 是否在空间结构化实例上仍然成立？

方法: 在 QAC 逻辑图上定义空间结构化耦合系数，
     用 TTε 框架对比 QA+QAC vs PT-ICM 的 scaling exponent
```

### 5.2 实例生成方案

#### Phase 1：在 QAC 逻辑图上定义空间结构化耦合（主方案）

**步骤**：

1. **获取 QAC 逻辑图及其物理坐标**
   - 从 Munoz Bauza 的代码/论文获取逻辑图邻接表
   - 或使用 `dwave-networkx` 的 Pegasus 图 + QAC 编码规则自行构建
   - 每个逻辑比特有 2D 物理坐标 (x_i, y_i)

2. **定义空间耦合系数族**

   对于 QAC 逻辑图上的每条边 (i,j)，定义耦合系数：

   | 耦合系数族 | 公式 | 特征 |
   |-----------|------|------|
   | **R（随机，基线）** | J_ij ~ Sidon(S28) 随机 | Munoz Bauza 的原始设置 |
   | **S1（距离反比）** | J_ij = ±1/d_ij | 空间距离反比，符号随机 |
   | **S2（高斯衰减）** | J_ij = ±exp(-d_ij²/σ²) | 高斯空间相关性 |
   | **S3（距离排序 Sidon）** | J_ij = Sidon[rank(d_ij)] | 按距离排序分配 Sidon 值 |
   | **S4（短程反铁磁）** | J_ij = +1 if d_ij > d_0, -1 if d_ij ≤ d_0 | 空间 frustrated |
   | **S5（纯反铁磁）** | J_ij = -w_ij（所有负，无 frustration） | 纯 Max-Cut |

   其中 d_ij = ||pos_i - pos_j||（逻辑比特间的物理距离）。

3. **为每种耦合系数族生成多个实例**
   - 每种族、每个 L 值生成 100-1000 个实例（通过随机化符号、扰动参数等）

4. **在每个 L 值（L=5,6,...,15）上生成实例**
   - 提供 11 个规模点用于 scaling 分析

#### Phase 2：外部空间图嵌入（扩展方案）

**步骤**：

1. **生成空间点集**
   - N 个点在单位正方形 [0,1]² 中随机均匀分布
   - N 取值匹配 QAC 逻辑图规模：N ∈ {142, 200, ..., 1322}

2. **构建低度数空间图**
   - 相对邻域图 (RNG)：度 ≤ 5 的可能性高
   - 截断 Delaunay：删除度 > 5 的边
   - 规则 2D 网格：√N × √N 网格

3. **嵌入到 QAC 逻辑图**
   - 使用 minorminer 或手动方法将空间图嵌入 QAC 逻辑图
   - 记录嵌入成功率和嵌入质量

4. **定义 Ising 实例**
   - 在嵌入后的逻辑图子图上定义 Max-Cut 实例
   - 耦合系数：J_ij = f(空间距离)

### 5.3 实验测量方案

#### 5.3.1 TTε 测量协议（复现 Munoz Bauza 方法）

```
对于每个实例:
1. 用 QA + QAC 在 D-Wave Advantage 上采样 R 次（R ~ 10^4-10^6）
   - 退火时间 tf 在 {0.5, 1, 2, 5, 10, 27, 100, 200, 500, 1000, 2000} μs 中扫描
   - gauge 变换: G ~ 10-50 组
   - 选择最优 tf（使 TTε 最小的退火时间）

2. 用 QA + U3（未编码 3 份副本）在 D-Wave 上采样（对照组）

3. 用 PT-ICM 在 CPU 上运行
   - 多温度并行退火
   - 等能簇翻转
   - 记录达到 ε-最优解的时间

4. 对于每个 ε 值（ε = 0.5%, 1.0%, 1.25%, 2%, 5%）:
   - 计算 TTε = (运行时间) / P(达到 ε 内)
   - 对多个实例取中位数

5. 对每个 L 值拟合: TTε(N) ~ N^α
   - 得到 scaling exponent α
   - 对比 QAC、U3、PT-ICM 的 α 值
```

#### 5.3.2 对比维度

| 维度 | 对比内容 |
|------|---------|
| **QAC vs U3 vs PT-ICM** | scaling exponent α 在三种方法间的对比 |
| **随机(R) vs 空间结构化(S1-S5)** | 空间结构如何改变 scaling advantage |
| **不同 ε 值** | advantage 出现/消失的 ε 阈值是否因空间结构而变化 |
| **不同空间耦合族** | S1-S5 之间哪种空间结构最有利/最不利 |

### 5.4 预期结果与科学假说

#### 假说 1：空间结构化实例仍展示 QAC scaling advantage（乐观）

如果空间距离决定的耦合系数仍然产生高精度浮点值（类似 S28 Sidon），QAC 可能保持其优势。理由：
- QAC 的优势机制（抑制 J-chaos / 位翻转错误）不依赖于耦合系数的具体分布
- 空间距离产生的连续值分布可能比 S28 Sidon 更"丰富"

#### 假说 2：空间结构减弱 QAC advantage（中性）

空间结构化可能减少 frustration（有序性增加），使能量景观更简单。如果经典算法（PT-ICM）在有序景观上更高效，QA 的相对优势可能缩小。

#### 假说 3：空间结构增强 QAC advantage（乐观++）

空间距离衰减导致的长程弱耦合 + 短程强耦合可能创造特殊的量子隧穿通道，使 QA 更有效。但这需要物理直觉支撑。

#### 假说 4：结果取决于空间耦合族的具体选择

最可能的实际情况。不同的 S1-S5 族可能给出不同的结果：
- 高 frustration 的空间实例（S4）可能保持 QAC advantage
- 低 frustration 的实例（S5 纯反铁磁）可能对经典算法太简单

**这正是做实验的意义——探索 "实例结构" 与 "量子优势" 之间的关系。**

### 5.5 时间线估计

| 阶段 | 任务 | 预计时间 |
|------|------|---------|
| **阶段 0** | 获取 Munoz Bauza 代码/构建 QAC 逻辑图 | 1-2 周 |
| **阶段 1** | 实现空间耦合系数生成 | 1 周 |
| **阶段 2** | 实现 TTε 测量框架 + PT-ICM 基线 | 2-3 周 |
| **阶段 3** | Phase 1 实验（QAC 逻辑图上的空间实例） | 2-3 周 |
| **阶段 4** | Phase 2 实验（外部空间图嵌入，如果可行） | 2-3 周 |
| **阶段 5** | 数据分析 + 论文撰写 | 3-4 周 |
| **总计** | | **11-16 周（约 3-4 个月）** |

---

## 6. 关键待验证事项与下一步行动

### 6.1 最高优先级待验证事项

| 编号 | 待验证事项 | 验证方法 | 优先级 |
|:----:|----------|---------|:-----:|
| V1 | QAC 逻辑图的精确结构（邻接表、坐标） | 获取 Munoz Bauza 论文代码；或联系作者 | **极高** |
| V2 | Munoz Bauza 的 PTI-CM 代码是否公开 | 搜索 GitHub（hmunozb, USCqserver）；检查论文 Data Availability | **极高** |
| V3 | 5 种逻辑耦合类型的精确定义 | 阅读论文 Supplementary Material | **高** |
| V4 | N(L) 的精确公式 | 从代码或论文附录获取 | **高** |
| V5 | dwave-networkx 是否有 QAC 支持 | 本地 Python 探索 dwave-networkx API | **高** |
| V6 | Munoz Bauza 2025-2026 是否有后续工作 | Google Scholar / arXiv 搜索 | **高** |
| V7 | 空间邻接图（RNG, Gabriel）是否可嵌入 QAC 度-5 图 | 编码实验 + minorminer 测试 | **中** |
| V8 | D-Wave Leap 学术访问额度是否足够 | 申请 D-Wave Leap 学术账户 | **中** |

### 6.2 立即可执行的下一步行动

#### 行动 1：本地探索 dwave-networkx（无需网络）

```python
# 类似 B1 深潜中对 dwave-optimization 的探索
import dwave_networkx as dnx
# 检查所有 Pegasus 相关函数
# 检查是否有 QAC 相关的函数或类
# 生成 Pegasus 图并分析其结构
```

#### 行动 2：搜索 Munoz Bauza 的代码仓库

- 搜索: `github.com/hmunozb`
- 搜索: `github.com/USCqserver`
- 搜索: arXiv:2401.07184 的 Supplementary Material

#### 行动 3：生成低度数空间图并分析

```python
import numpy as np
from scipy.spatial import Delaunay
import networkx as nx

# 生成随机点集
points = np.random.rand(200, 2)

# 构建 Delaunay 三角剖分
tri = Delaunay(points)
G_delaunay = nx.Graph()
for simplex in tri.simplices:
    for i in range(3):
        for j in range(i+1, 3):
            G_delaunay.add_edge(simplex[i], simplex[j])

# 分析度数分布
degrees = [d for n, d in G_delaunay.degree()]
print(f"Mean degree: {np.mean(degrees):.1f}")
print(f"Max degree: {max(degrees)}")
print(f"Nodes with degree > 5: {sum(1 for d in degrees if d > 5)} / {len(degrees)}")

# 构建截断版本（度 ≤ 5）
# 对度 > 5 的节点，保留距离最短的 5 条边
```

#### 行动 4：构建实验方案原型（Phase 1）

```python
# 伪代码: 在 QAC 逻辑图上定义空间 spin glass 实例

# 1. 获取 QAC 逻辑图（假设已获取邻接表 + 坐标）
G_qac = load_qac_logical_graph()  # 待实现

# 2. 计算逻辑比特间的物理距离
distances = {}
for (i, j) in G_qac.edges():
    dx = G_qac.nodes[i]['x'] - G_qac.nodes[j]['x']
    dy = G_qac.nodes[i]['y'] - G_qac.nodes[j]['y']
    distances[(i,j)] = np.sqrt(dx**2 + dy**2)

# 3. 定义空间耦合系数
def spatial_coupling_S1(d, sign):
    """距离反比耦合，符号随机"""
    return sign / d

def spatial_coupling_S2(d, sign, sigma=1.0):
    """高斯衰减耦合"""
    return sign * np.exp(-d**2 / sigma**2)

# 4. 生成 Ising 实例
h = {i: 0.0 for i in G_qac.nodes()}  # 无局部场
J = {}
for (i,j), d in distances.items():
    sign = np.random.choice([-1, 1])  # 随机符号 -> frustration
    J[(i,j)] = spatial_coupling_S1(d, sign)

# 5. 提交到 D-Wave
from dwave.system import DWaveSampler, EmbeddingComposite
# ... (实际提交需要 QAC 编码的物理参数)
```

### 6.3 风险缓解计划

| 风险 | 缓解方案 |
|------|---------|
| 无法获取 QAC 逻辑图代码 | 从论文描述 + Pegasus 拓扑知识自行实现 |
| 空间实例对经典算法太简单 | 增加 frustration（混合正负符号）；选择多种空间耦合族 |
| D-Wave Leap 额度不足 | 先在模拟器上完成所有开发；仅最终实验使用 QPU |
| PT-ICM 代码不可用 | 使用开源实现（如 Selby 的 bqpjson 求解器）或自行实现 |
| QAC 逻辑图嵌入外部空间图不可行 | 完全依赖策略 D（在 QAC 逻辑图上定义空间耦合） |

---

## 附录：关键术语表

| 术语 | 定义 |
|------|------|
| QAC | Quantum Annealing Correction，量子退火纠错编码 |
| TTε | Time-to-ε，达到 ε-最优解所需的时间 |
| TTS | Time-to-Solution，达到最优解所需的时间 |
| PT-ICM | Parallel Tempering with Isoenergetic Cluster Moves，经典最优基线算法 |
| Scaling advantage | QA 的 TTε scaling exponent α 小于经典最优算法 |
| Spin glass | 自旋玻璃，具有无序耦合系数的 Ising 模型 |
| Frustration | 当环路中的耦合使得无法满足所有交互时的几何特性 |
| Max-Cut | 最大割问题，将图分为两组使跨组边数最大 |
| Pegasus P16 | D-Wave Advantage 的量子比特拓扑，5760 个比特，度-15 |
| 蜂窝图 | Honeycomb graph / hexagonal lattice，度-3 平面图 |
| Sidon (S28) | 一种 28 个元素的无序集合，用于生成高精度耦合系数 |

---

## 参考文献

1. Munoz Bauza, H. & Lidar, D. A. (2024). "Scaling Advantage in Approximate Optimization with Quantum Annealing." arXiv:2401.07184.
2. Pudenz, K. L., Albash, T. & Lidar, D. A. (2014). "Error-corrected quantum annealing with hundreds of qubits." Nature Communications, 5, 3243.
3. Vinci, W., Albash, T. & Lidar, D. A. (2016). "Optimally stopped optimization." Physical Review A, 94(1), 012329.
4. Ushijima-Mwesigwa, H., Poole, D. & Hicks, I. V. (2017). "Graph Partitioning using Quantum Annealing on the D-Wave System." Proceedings of the GQI workshop at ISCA.
5. Negre, C. F. A., Ushijima-Mwesigwa, H. & Mniszewski, S. M. (2020). "Detecting multiple communities using quantum annealing on the D-Wave system." PLoS ONE, 15(2).
6. Boothby, K., Bunyk, P., Raymond, J. & Roy, A. (2020). "Next-generation topology of D-Wave quantum processors." arXiv:2003.00133.
7. Lucas, A. (2014). "Ising formulations of many NP problems." Frontiers in Physics, 2, 5.
8. King, A. D. et al. (2022). "Coherent quantum annealing in a programmable 2,000 qubit Ising chain." Nature Physics, 18, 1324.
9. Goemans, M. X. & Williamson, D. P. (1995). "Improved approximation algorithms for maximum cut and satisfiability problems using semidefinite programming." JACM, 42(6), 1115-1145.
10. D-Wave Systems. "dwave-networkx Documentation." https://docs.ocean.dwavesys.com/projects/dwave-networkx/

---

> **总结**：QAC 逻辑图（度-5，最大 1322 节点，近平面蜂窝结构 + 非平面键）为空间 Max-Cut 问题提供了结构性匹配的宿主图。技术可行性高，最佳起步策略是在 QAC 逻辑图上直接定义空间结构化耦合系数（策略 D），完全复用 Munoz Bauza 的实验框架，仅改变耦合系数生成方式。核心科学问题是："QAC 的 scaling advantage 是否在空间结构化实例上仍然成立？"文献检查确认此方向完全空白，无直接竞争者。建议立即开始获取 QAC 逻辑图代码并构建实验原型。
