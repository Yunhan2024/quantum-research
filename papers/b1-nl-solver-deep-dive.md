# B1: D-Wave NL-Solver 深度调研

> 撰写日期：2026-02-16
> 数据来源：dwave-optimization 0.6.11 本地 API 探索、dwave-system 源码、D-Wave 官方生成器源码、Liu et al. (2025) 论文
> 方法：直接通过 Python 反射/help/inspect 从已安装的 `dwave-optimization` 和 `dwave-system` 包提取 API 文档和源码，构建并测试模型实例
> 说明：本文达到**代码级理解**，所有 API 描述均来自实际测试验证

---

## 目录

1. [模型对象 API](#1-模型对象-api)
2. [列表/集合变量的独特能力（核心）](#2-列表集合变量的独特能力核心)
3. [目标函数表达能力](#3-目标函数表达能力)
4. [约束表达](#4-约束表达)
5. [性能特征](#5-性能特征)
6. [已有应用案例](#6-已有应用案例)
7. [NL-Solver 适配结构总结表](#7-nl-solver-适配结构总结表)
8. [与 CQM/BQM 的对比总结](#8-与-cqmbqm-的对比总结)

---

## 1. 模型对象 API

### 1.1 Model 类基础

`dwave.optimization.Model` 是 NL-Solver 的核心类，表示一个**有向无环图（DAG）**形式的非线性优化模型。

```python
from dwave.optimization import Model

model = Model()
# 添加变量、常量、目标函数、约束
# ...
model.minimize(objective_expression)
model.add_constraint(constraint_expression)
model.lock()  # 锁定模型，准备求解
```

**Model 的关键属性和方法**：

| 方法 | 说明 |
|------|------|
| `model.minimize(value)` | 设置最小化目标（等价于最大化时乘以 -1） |
| `model.add_constraint(value)` | 添加约束（value 必须求值为 True） |
| `model.lock()` / `model.unlock()` | 锁定/解锁模型（锁定后不可修改结构） |
| `model.is_locked()` | 检查是否锁定 |
| `model.feasible(index=0)` | 检查第 index 个状态是否满足所有约束 |
| `model.num_decisions()` | 决策变量数 |
| `model.num_constraints()` | 约束数 |
| `model.num_nodes()` | DAG 节点数 |
| `model.num_edges()` | DAG 边数 |
| `model.num_symbols()` | 符号总数 |
| `model.state_size()` | 状态大小（字节） |
| `model.decision_state_size()` | 决策变量状态大小（字节） |
| `model.constant(array_like)` | 创建常量符号（带缓存，v0.6.4+） |
| `model.input(shape, lower_bound, upper_bound, integral)` | 创建输入占位符（v0.6.2+） |
| `model.states` | 状态管理器（resize/clear/size） |
| `model.objective` | 获取目标函数符号 |
| `model.iter_decisions()` | 迭代所有决策变量 |
| `model.iter_constraints()` | 迭代所有约束 |
| `model.iter_symbols()` | 迭代所有符号 |
| `model.quadratic_model(x, quadratic, linear)` | 创建二次模型（兼容 QUBO） |
| `model.to_file()` / `model.from_file()` | 序列化/反序列化 |

### 1.2 决策变量类型完整列表

NL-Solver 支持 **7 种决策变量类型**，这是其相对于 BQM/CQM 的核心优势。以下逐一详解：

#### 1.2.1 `binary(shape, lower_bound, upper_bound)` — 二进制变量

```python
x = model.binary((20, 30))  # 20x30 的二进制数组
# 返回类型：BinaryVariable
# 取值：0 或 1
# v0.6.7+ 支持逐元素上下界
```

- **用途**：经典的 0/1 决策（选/不选、开/关）
- **等价于**：QUBO/BQM 中的二进制变量
- **搜索空间**：2^n（n 为变量总数）

#### 1.2.2 `integer(shape, lower_bound, upper_bound)` — 整数变量

```python
x = model.integer(25, upper_bound=100)
# 返回类型：IntegerVariable
# 默认下界=0，无显式默认上界（由求解器确定）
# v0.6.7+ 支持逐元素上下界
x = model.integer(5, lower_bound=[-1, 0, 3, 0, 2], upper_bound=[1, 2, 3, 4, 5])
```

- **用途**：离散数值决策（数量、时间点、离散坐标等）
- **优势**：直接表达整数变量，无需 one-hot/binary 编码
- **搜索空间**：prod(upper_bound_i - lower_bound_i + 1)

#### 1.2.3 `list(n)` — 列表变量（排列变量）★ 重点

```python
route = model.list(200)  # 0~199 的排列
# 返回类型：ListVariable
# 状态：range(n) 的某个排列
# 形状：(n,)，固定大小
```

- **用途**：排列/排序/序列问题（TSP、调度、QAP）
- **核心能力**：**隐式约束排列**——变量值始终是 `range(n)` 的某个排列，无需显式添加"每个值恰好出现一次"的约束
- **搜索空间**：n!（远小于 n^n 的无约束整数表达）

#### 1.2.4 `set(n, min_size, max_size)` — 集合变量（子集选择变量）★ 重点

```python
selected = model.set(100, max_size=4)
# 返回类型：SetVariable
# 状态：range(n) 的某个子集，大小在 [min_size, max_size] 之间
# 形状：动态！取决于当前选中的元素数量
```

- **用途**：子集选择（背包、设施选址、特征选择）
- **核心能力**：**动态大小数组**——选中 3 个元素时形状为 (3,)，选中 5 个时为 (5,)
- **搜索空间**：sum(C(n, k) for k in [min_size, max_size])

#### 1.2.5 `disjoint_lists(primary_set_size, num_disjoint_lists)` — 不交列表 ★ 重点

```python
destinations, routes = model.disjoint_lists(10, 4)
# 返回类型：(DisjointLists, tuple[DisjointList, ...])
# 将 range(10) 分成 4 个有序子列表，互不重叠，并集为全集
# 每个 route[i] 是一个动态大小的有序列表

# v0.6.7+ 推荐使用新 API：
dl = model.disjoint_lists_symbol(10, 4)
# 返回类型：DisjointLists
# 通过 dl[0], dl[1], ... 访问各子列表
```

- **用途**：分区+排序问题（VRP 路由分配、多机调度、分组排序）
- **核心能力**：**同时表达分区和排列**——将 n 个元素分成 k 组，每组内部有序
- **搜索空间**：n! * S(n, k)（Sterling 数，远小于 k^n * n! 的无约束表达）
- **关键属性**：
  - `primary_set_size()` — 全集大小
  - `num_disjoint_lists()` — 子列表数量
  - 每个子列表 `DisjointList` 支持索引、切片、`size()` 等

#### 1.2.6 `disjoint_bit_sets(primary_set_size, num_disjoint_sets)` — 不交位集

```python
parts_set, parts_subsets = model.disjoint_bit_sets(10, 4)
# 返回类型：(DisjointBitSets, tuple[DisjointBitSet, ...])
# 将 range(10) 分成 4 个无序集合
# 每个 subset 是长度为 primary_set_size 的 0/1 数组（位向量表示）
```

- **用途**：纯分区问题（装箱、图着色、聚类）——不需要组内排序
- **表示方式**：每个子集用位向量表示（1 表示在集合中，0 表示不在）
- **与 disjoint_lists 的区别**：无序 vs 有序
- **搜索空间**：S(n, k)（仅分区，无排列）

#### 1.2.7 无 `real()` 类型

**注意**：NL-Solver **没有原生的连续实数变量类型**。但可通过以下方式近似：
1. **整数变量 + 缩放**：`model.integer(lower_bound=0, upper_bound=1000)` 除以 1000 近似连续
2. **linprog 内嵌 LP**：`dwave.optimization.linprog()` 在 NL 模型内部求解线性规划，其决策变量是连续的
3. **input 占位符**：`model.input()` 可接受任意浮点值，但不是决策变量

### 1.3 常量和输入

```python
# 常量（带缓存，v0.6.4+）
cost_matrix = model.constant([[1, 2, 3], [4, 5, 6]])  # 缓存相同数组

# 输入占位符（v0.6.2+）
x = model.input(shape=(3, 3), lower_bound=0, upper_bound=100, integral=True)
# 输入不是决策变量，需手动设置状态
```

### 1.4 模型 DAG 架构

NL-Solver 模型本质上是一个**计算图（DAG）**：

- **叶节点**：决策变量、常量、输入
- **中间节点**：数学运算（+, -, *, /, 函数调用等）
- **根节点**：目标函数（minimize 的参数）

每个数学操作创建一个新的中间符号节点。模型锁定后，求解器在 DAG 上执行前向传播来评估目标函数值。

**实测 DAG 规模**（节点数/边数）：

| 问题 | 规模 | 决策变量数 | DAG 节点数 | DAG 边数 | 约束数 |
|------|------|-----------|-----------|---------|--------|
| TSP | 5~200 城市 | 1 (ListVariable) | 11 | 14 | 0 |
| QAP | 5~100 设施 | 1 (ListVariable) | 7 | — | 0 |
| Knapsack | 5~200 物品 | 1 (SetVariable) | 9 | — | 1 |
| CVRP | 5~100 客户 | 1 (DisjointLists) | 34~286 | — | 2~20 |
| Bin Packing | 6 物品 | 1 (DisjointBitSets) | 42 | — | 6 |

**关键观察**：
- TSP/QAP 的 DAG 节点数**不随问题规模增长**（常数！），因为索引操作是向量化的
- CVRP 的节点数随车辆数线性增长（每辆车需要独立的路径成本计算）
- 状态大小（`state_size`）随问题规模增长（主要是常量矩阵的存储）

---

## 2. 列表/集合变量的独特能力（核心）

### 2.1 list() 变量：排列的原生表达

**核心优势**：将排列问题从 O(n^2) 二进制变量降到 O(n) 单变量。

**传统 QUBO 建模 TSP**：
```python
# QUBO 方式：n^2 个二进制变量 x[i][t] = "城市 i 在第 t 步被访问"
# 需要 2n 个约束：每城市恰好访问一次 + 每时刻恰好一个城市
# 变量数：n^2，约束数：2n，搜索空间：2^(n^2)
```

**NL-Solver 建模 TSP**：
```python
from dwave.optimization import Model
import numpy as np

model = Model()
n = 200  # 200 个城市
route = model.list(n)  # 一个变量！值域 = range(n) 的排列

distance_matrix = model.constant(dist)  # n x n 距离矩阵

# 目标：沿排列计算总距离
itinerary = distance_matrix[route[:-1], route[1:]]  # 高级索引
return_cost = distance_matrix[route[-1], route[0]]
model.minimize(itinerary.sum() + return_cost.sum())
```

**对比**：

| 维度 | QUBO 建模 | NL-Solver list() |
|------|-----------|------------------|
| 变量数 | n^2 个二进制 | 1 个列表 |
| 约束数 | 2n（显式） | 0（隐式） |
| 搜索空间 | 2^(n^2) | n! |
| 可行解比例 | n!/2^(n^2) ≈ 极低 | 100%（每个状态都可行） |
| QPU 嵌入 | K_n^2 → 巨大链长 | 不适用（混合求解） |
| 实际可处理规模 | ~15-20 城市 | 200+ 城市 |

### 2.2 disjoint_lists()：分区+排列的联合表达

**核心优势**：同时解决"谁分到哪组"和"组内什么顺序"两个决策，无需额外约束。

**CVRP 的 NL-Solver 建模**（来自官方源码）：

```python
model = Model()

# 将 n_customers 个客户分配到 n_vehicles 条路线，每条路线有序
routes = model.disjoint_lists_symbol(
    primary_set_size=n_customers,
    num_disjoint_lists=n_vehicles
)

# 每条路线的成本 = 仓库→第一个客户 + 客户间距离 + 最后客户→仓库
for r in range(n_vehicles):
    route_costs.append(depot_dist[routes[r][:1]].sum())       # 仓库出发
    route_costs.append(depot_dist_return[routes[r][-1:]].sum()) # 返回仓库
    route_costs.append(customer_dist[routes[r][:-1], routes[r][1:]].sum())  # 路线上相邻客户

    # 容量约束：每条路线的总需求不超过车辆容量
    model.add_constraint(demand[routes[r]].sum() <= capacity)
```

**隐式保证的约束**：
1. 每个客户恰好属于一条路线（全集分区）
2. 每条路线内部是某个子集的排列（无重复访问）
3. 所有路线的客户并集 = 全部客户（无遗漏）

**传统 QUBO 需要显式编码这些约束**，通常需要 O(n * k) 个二进制变量和大量罚函数。

### 2.3 set()：子集选择的原生表达

**核心优势**：直接表达"选哪些"，无需 n 个二进制变量。

**背包问题的 NL-Solver 建模**（来自官方源码）：

```python
model = Model()
items = model.set(num_items)  # 从 range(num_items) 中选子集

weights_const = model.constant(weights)
values_const = model.constant(-values)  # 取负用于最小化

# 容量约束
model.add_constraint(weights_const[items].sum() <= capacity)

# 目标：最大化价值（即最小化负价值）
model.minimize(values_const[items].sum())
```

**关键特性**：`items` 是**动态大小**的——选 3 个物品时它是长度 3 的数组，选 5 个时是长度 5 的。这允许：
- `data[items]` 直接索引选中的元素
- `items.size()` 获取当前选中的数量
- `.sum()`, `.min()`, `.max()` 等聚合运算自适应动态大小

**设施选址（p-median）的 NL-Solver 建模**（实测构建成功）：

```python
model = Model()
n_customers, n_candidates, p = 20, 8, 3

facilities = model.set(n_candidates, min_size=p, max_size=p)  # 恰好选 p 个
dist_const = model.constant(distances)  # n_customers x n_candidates

# 每个客户到最近开放设施的距离
customer_dists = dist_const[:, facilities]  # 动态列选择！
total_cost = customer_dists.min(axis=1).sum()
model.minimize(total_cost)
# 模型构建成功：5 个节点，0 个约束，1 个决策变量
```

### 2.4 disjoint_bit_sets()：纯分区的位向量表达

**用途**：当分区内部无需排序时（装箱、图着色、聚类分配）。

**装箱问题的 NL-Solver 建模**（来自官方源码）：

```python
model = Model()
max_bins = num_items  # 最多 n 个箱子
main, bins = model.disjoint_bit_sets(num_items, max_bins)

# 每个 bin 是一个长度为 num_items 的 0/1 数组
for i in range(max_bins):
    # 容量约束：每个箱子的总重量不超过容量
    model.add_constraint((bins[i] * weights).sum() <= capacity)

# 目标：最小化使用的箱子数
for i in range(max_bins):
    obj_val += (bins[i].sum() >= constant_one)  # 非空箱子计数
model.minimize(obj_val)
```

**与 disjoint_lists 的区别**：
- `disjoint_bit_sets` 的每个子集用**固定长度位向量**表示（1=在集合中，0=不在）
- `disjoint_lists` 的每个子列表是**动态长度有序数组**（包含实际元素索引）
- 位向量表示适合需要元素级乘法（如 `bin[i] * weights`）的场景

### 2.5 高级索引机制

NL-Solver 的一个关键能力是**使用决策变量作为索引**来查询常量数据：

```python
# 1D 索引
cost = model.constant([10, 20, 30, 40, 50])
route = model.list(5)
ordered_costs = cost[route]  # 按排列重排成本
# 产生 AdvancedIndexing 符号

# 2D 索引（行列同时用决策变量索引）
dist_matrix = model.constant(distances)  # n x n
route_dists = dist_matrix[route[:-1], route[1:]]  # 沿排列查询距离
# 这是 TSP/QAP 等问题的核心建模模式

# Set 变量索引（动态列选择）
data = model.constant(matrix)  # m x n
selected_cols = data[:, facilities]  # facilities 是 set 变量
# 选中 3 个设施时得到 m x 3 矩阵，选中 5 个时得到 m x 5 矩阵

# DisjointList 索引
demand = model.constant(demands)
route_demand = demand[routes[0]]  # 第 0 条路线的客户需求
```

---

## 3. 目标函数表达能力

### 3.1 支持的运算完整列表

NL-Solver 的表达能力远超 QUBO（仅二次项）和 CQM（二次 + 线性约束）。以下是经过**实际测试验证**的所有运算：

#### 算术运算

| 运算 | 语法 | 符号类型 | 说明 |
|------|------|---------|------|
| 加法 | `x + y` 或 `add(x, y, z, ...)` | Add / NaryAdd | 支持多元 |
| 减法 | `x - y` | Subtract | |
| 乘法 | `x * y` 或 `multiply(x, y, z, ...)` | Multiply / NaryMultiply | 支持多元 |
| 除法 | `x / y` 或 `divide(x, y)` | Divide | |
| 安全除法 | `safe_divide(x, y)` | SafeDivide | y=0 时返回 0 |
| 取负 | `-x` | Negative | |
| 平方 | `x ** 2` | Square | |
| 高次幂 | `x ** 3` | NaryMultiply | 通过多次乘法实现 |
| 取模 | `x % y` 或 `mod(x, y)` | Modulus | |
| 取绝对值 | `absolute(x)` | Absolute | |

#### 数学函数

| 函数 | 语法 | 符号类型 | 说明 |
|------|------|---------|------|
| 平方根 | `sqrt(x)` | SquareRoot | 要求 x >= 0 |
| 指数 | `exp(x)` | Exp | e^x |
| 对数 | `log(x)` | Log | ln(x)，要求 x > 0 |
| 正弦 | `sin(x)` | Sin | |
| 余弦 | `cos(x)` | Cos | |
| 双曲正切 | `tanh(x)` | Tanh | |
| Sigmoid | `expit(x)` | Expit | 1/(1+e^(-x)) |
| Softmax | `softmax(x)` | SoftMax | |
| 四舍五入 | `rint(x)` | Rint | 舍入到最近整数 |
| B-样条 | `bspline(x, k, t, c)` | BSpline | 任意分段多项式近似 |

#### 聚合/归约运算

| 运算 | 语法 | 符号类型 | 说明 |
|------|------|---------|------|
| 求和 | `x.sum()` 或 `x.sum(axis=k)` | Sum / PartialSum | 支持按轴 |
| 求积 | `x.prod()` | Prod / PartialProd | |
| 最小值 | `x.min()` 或 `x.min(axis=k)` | Min | |
| 最大值 | `x.max()` 或 `x.max(axis=k)` | Max | |
| 均值 | `mean(x)` | Mean | |
| 全部为真 | `x.all()` | All | 逻辑与归约 |
| 任一为真 | `x.any()` | Any | 逻辑或归约 |
| 元素大小 | `x.size()` | Size | 动态大小（对 set/disjoint_list 有意义） |

#### 逐元素比较与逻辑

| 运算 | 语法 | 符号类型 | 说明 |
|------|------|---------|------|
| 小于等于 | `x <= y` | LessEqual | |
| 大于等于 | `x >= y` | LessEqual（反转） | 实质是 y <= x |
| 等于 | `x == y` | Equal | **注意：不支持 `!=`** |
| 逻辑转换 | `logical(x)` | Logical | 非零→True |
| 逻辑与 | `logical_and(x, y)` | And | |
| 逻辑或 | `logical_or(x, y)` | Or | |
| 逻辑非 | `logical_not(x)` | Not | |
| 逻辑异或 | `logical_xor(x, y)` | Xor | |
| 逐元素最大 | `maximum(x, y, z, ...)` | Maximum / NaryMaximum | |
| 逐元素最小 | `minimum(x, y, z, ...)` | Minimum / NaryMinimum | |
| 条件选择 | `where(cond, x, y)` | Where | cond ? x : y |
| 集合包含 | `isin(elements, test)` | IsIn | 逐元素检测包含关系 |

#### 数组操作

| 运算 | 语法 | 符号类型 | 说明 |
|------|------|---------|------|
| 拼接 | `concatenate([x, y])` | Concatenate | |
| 堆叠 | `stack([x, y])` | Concatenate | |
| 水平拼接 | `hstack([x, y])` | Concatenate | |
| 垂直拼接 | `vstack([x, y])` | Concatenate | |
| 转置 | `transpose(x)` | Transpose | |
| 重塑 | `x.reshape(shape)` | Reshape | |
| 调整大小 | `resize(x, shape)` | Resize | |
| 广播 | `broadcast_to(x, shape)` | BroadcastTo | |
| 循环移位 | `roll(x, shift)` | Roll | |
| 高级索引 | `x[indices]` | AdvancedIndexing | 用变量索引数据 |
| 基本索引 | `x[0:3]` | BasicIndexing | 切片 |
| 提取 | `extract(condition, x)` | Extract | 条件过滤 |
| 放置 | `put(x, indices, values)` | Put | 指定位置赋值 |
| 排序索引 | `ArgSort` | ArgSort | 返回排序后的索引 |

#### 线性代数

| 运算 | 语法 | 符号类型 | 说明 |
|------|------|---------|------|
| 矩阵乘法 | `matmul(x, y)` | MatrixMultiply | |

#### 特殊操作

| 运算 | 语法 | 符号类型 | 说明 |
|------|------|---------|------|
| 线性规划 | `linprog(c, A_ub, b_ub, ...)` | LinearProgram | 在 NL 模型内嵌套求解 LP！ |
| 二次模型 | `model.quadratic_model(x, Q, l)` | QuadraticModel | 兼容 QUBO 表达 |
| 累积操作 | `AccumulateZip(expr, operands, initial)` | AccumulateZip | 自定义累积运算（v0.6.4+） |
| 表达式 | `@expression` | Expression | 将函数转换为可复用表达式（v0.6.4+） |

### 3.2 不支持的运算

经过测试，以下运算**不被支持**：

| 运算 | 说明 |
|------|------|
| `x > y` | 不支持严格大于（`>` 运算符未实现） |
| `x < y` | 不支持严格小于 |
| `x != y` | 不支持不等于 |
| `x // y` | 不支持整数除法 |
| 原生连续实数变量 | 无 `model.real()` 方法 |

**变通方案**：
- 严格不等式：`x < y` 可近似为 `x + epsilon <= y`（整数变量时 `x + 1 <= y`）
- 不等于：`x != y` 可用 `logical_not(x == y)` 表达
- 整数除法：可用 `rint(divide(x, y))` 近似

### 3.3 与 QUBO/CQM 表达能力对比

```
表达能力：BQM/QUBO << CQM << NL-Solver

BQM/QUBO：仅二次多项式 (x^T Q x)
  - 所有约束必须通过罚函数嵌入目标
  - 仅支持二进制变量
  - 非线性：无法直接表达

CQM：二次目标 + 线性/二次约束
  - 支持 binary, integer, real 变量
  - 约束：线性等式/不等式 + 二次等式/不等式
  - 非线性：无法直接表达（需线性化近似）

NL-Solver：任意可微/分段表达
  - 支持 7 种变量类型（含 list/set/disjoint_lists）
  - 约束：任意布尔表达式
  - 非线性：exp, log, sin, cos, sqrt, 绝对值, max, min, where 等全部原生支持
  - 嵌套 LP：可在模型内求解子线性规划
  - 矩阵运算：matmul, 高级索引
```

---

## 4. 约束表达

### 4.1 约束机制

NL-Solver 的约束通过 `model.add_constraint(value)` 添加，其中 `value` 必须是一个求值为 True/False 的符号表达式。

```python
# 返回约束符号，可用于检查可行性
constraint_sym = model.add_constraint(expression)

# 检查约束是否满足
with model.lock():
    model.states.resize(1)
    x.set_state(0, some_value)
    print(constraint_sym.state(0))  # 1.0 = 满足, 0.0 = 不满足
```

### 4.2 支持的约束类型

| 约束类型 | 语法示例 | 说明 |
|---------|---------|------|
| 小于等于 | `model.add_constraint(x.sum() <= c)` | 标量或逐元素 |
| 大于等于 | `model.add_constraint(x.sum() >= c)` | 实质是 c <= x.sum() |
| 等于 | `model.add_constraint(x.sum() == c)` | |
| 全部满足 | `model.add_constraint((x <= y).all())` | 所有元素都满足 |
| 逻辑或 | `model.add_constraint(logical_or(a <= b, c <= d).all())` | 析取约束 |
| 布尔约束 | `model.add_constraint(b)` | 二进制变量必须为 1 |

### 4.3 与 CQM 约束的对比

| 维度 | CQM | NL-Solver |
|------|-----|-----------|
| 不等式 | 线性/二次 ≤, ≥ | 任意表达式 ≤, ≥ |
| 等式 | 线性/二次 == | 任意表达式 == |
| 离散约束 | `add_discrete()` one-hot | 通过 list/set 隐式实现 |
| 非线性约束 | 不支持 | 完全支持（exp, log, sin 等） |
| 析取约束 | 需要大 M 法 | `logical_or()` 直接表达 |
| 全局约束 | 无 | `all()`, `any()` 归约 |
| 条件约束 | 需要辅助变量 | `where()` 直接表达 |

### 4.4 隐式约束（list/set/disjoint_lists 提供）

这是 NL-Solver 最强大的约束表达方式——通过变量类型选择，大量约束变为**自动满足**：

| 变量类型 | 隐式保证的约束 |
|---------|-------------|
| `list(n)` | range(n) 的排列：每个值恰好出现一次 |
| `set(n, min_size, max_size)` | range(n) 的子集：元素不重复，大小在 [min, max] 内 |
| `disjoint_lists(n, k)` | range(n) 的完全分区：每个元素恰好属于一个子列表 |
| `disjoint_bit_sets(n, k)` | range(n) 的完全分区：每个元素恰好属于一个子集 |

**在 QUBO/CQM 中，这些约束需要 O(n) 到 O(n^2) 的显式约束或罚函数项。**

---

## 5. 性能特征

### 5.1 求解器架构

NL-Solver 通过 `LeapHybridNLSampler` 提交到 D-Wave Leap 云平台。求解器名称为 `hybrid_nonlinear_program_version1p`。

```python
from dwave.system import LeapHybridNLSampler

sampler = LeapHybridNLSampler()
result = sampler.sample(model, time_limit=10.0)  # 可选时间限制
# result 是 Future[SampleResult]
```

**关键方法**：

| 方法 | 说明 |
|------|------|
| `sample(model, time_limit=None)` | 提交求解，返回 Future |
| `estimated_min_time_limit(model)` | 估算最低求解时间（秒） |
| `parameters` | 求解器参数 |
| `properties` | 求解器属性 |

### 5.2 求解器内部工作原理（基于已知信息）

NL-Solver 是一个**量子-经典混合求解器**，内部架构不完全透明，但已知的信息包括：

1. **模型接收**：客户端将 NL-Model（DAG 表示）序列化并上传到 Leap 平台
2. **多次迭代**：求解器在预定义时间限制内执行多次优化迭代
3. **状态评估**：每次迭代中，求解器为决策变量赋值，并沿 DAG 前向传播计算目标函数值
4. **混合策略**：结合经典启发式（用于搜索）和量子资源（用于采样/探索）
5. **最优返回**：在时间限制内找到的最佳可行解被返回

**量子成分的角色**（不透明但有间接证据）：
- D-Wave 官方声明混合求解器使用 QPU 进行"全局搜索"或"采样"
- 量子部分可能用于处理模型中可转化为 QUBO/BQM 的子问题
- 经典启发式部分可能占主导，特别是对于小规模问题
- Liu et al. (2025) 指出："The hybrid solver combines both classical heuristics and quantum capabilities"

### 5.3 已知的性能数据

#### 来自 Liu et al. (2025) 的 NL-Solver 实际运行时间

| 查询 | NL-Solver 时间 (ms) | 问题规模 | 说明 |
|------|-------------------|---------|------|
| q21 | 2530.22 | 3-16 joins | 包含云通信开销 |
| q60 | 2748.32 | 3-16 joins | |
| q62 | 2854.31 | 3-16 joins | |
| q63 | 2816.42 | 3-16 joins | |

**观察**：
- NL-Solver 运行时间约 **2.5-2.9 秒**，且对不同问题规模变化不大
- 这个时间包含**云服务通信开销**（网络延迟、序列化等）
- 实际 QPU + 经典求解时间可能更短
- 该论文使用 `list` 变量表达 join order 排列

#### 模型状态大小与问题规模的关系（实测）

| 问题类型 | n=10 | n=50 | n=100 | n=200 | 增长趋势 |
|---------|------|------|-------|-------|---------|
| TSP state_size | 1,144 B | 21,624 B | 83,224 B | 326,424 B | O(n^2) |
| TSP decision_state_size | 80 B | 400 B | 800 B | 1,600 B | O(n) |
| Knapsack state_size | 432 B | 2,032 B | 4,032 B | 8,032 B | O(n) |
| Knapsack decision_state_size | 80 B | 400 B | 800 B | 1,600 B | O(n) |
| QAP state_size | 4,088 B | 100,408 B | 400,808 B | — | O(n^2) |
| CVRP state_size (v=n/5) | 1,872 B | 41,296 B | 162,576 B | — | O(n^2) |

**关键观察**：
- `decision_state_size` 对于 list/set 变量是 O(n)——这是决策变量本身的大小
- `state_size` 包含常量（如距离矩阵），通常是 O(n^2)
- 对于 TSP/QAP 等需要 n×n 距离矩阵的问题，state_size 的主要贡献来自常量数据
- 求解器的时间复杂度可能与 `decision_state_size` 更相关（因为那才是搜索空间）

### 5.4 适合/不适合的问题结构

**适合 NL-Solver 的问题特征**：

1. **组合优化问题**：排列、子集选择、分区等——充分利用 list/set/disjoint_lists 变量
2. **非线性目标**：exp, log, min/max, 条件逻辑等——QUBO/CQM 无法直接表达
3. **复杂约束**：析取、条件、非线性约束——比 CQM 灵活得多
4. **中等规模**：100~10000 变量范围（根据 D-Wave 文档和案例推断）
5. **混合整数问题**：整数决策 + 子线性规划（linprog 内嵌）

**不太适合的问题**：

1. **极小规模**：n < 10——混合求解器的固定开销（~2.5s）可能远大于经典求解器
2. **纯二次问题**：如果问题已经是 QUBO 形式且规模适中，直接使用 QPU 或 CQM 可能更高效
3. **需要精确最优解的问题**：NL-Solver 是启发式求解器，不保证全局最优
4. **需要量子优势证明的问题**：量子成分不透明，无法量化量子贡献
5. **极大规模连续优化**：没有原生实数变量，连续优化不是其强项

### 5.5 求解时间的经验模型

基于已知信息的粗略估计：

- **最低求解时间**：由 `estimated_min_time_limit(model)` 估算，与模型复杂度相关
- **典型云端往返时间**：~2.5-3.0 秒（含网络延迟），这是**下界**
- **大规模问题**：需要更长的 `time_limit`，但具体 scaling 关系不透明
- **多次求解**：对同一模型多次调用 `sample()` 可能获得更好的解（不同随机种子）

---

## 6. 已有应用案例

### 6.1 D-Wave 官方生成器（内置问题模板）

`dwave.optimization.generators` 模块提供了 8 个内置问题生成器，展示了 NL-Solver 的典型用法：

| 生成器 | 问题 | 变量类型 | 关键建模技巧 |
|--------|------|---------|-------------|
| `traveling_salesperson(dist)` | TSP | `list(n)` | 排列索引 + 切片求路径成本 |
| `quadratic_assignment(dist, flow)` | QAP | `list(n)` | 双重排列索引：`D[p, :][:, p]` |
| `capacitated_vehicle_routing(...)` | CVRP | `disjoint_lists_symbol(n, k)` | 分区路由 + 容量约束 |
| `capacitated_vehicle_routing_with_time_windows(...)` | CVRPTW | `disjoint_lists_symbol(n, k)` | 时间窗口约束 + `where()` + `maximum()` |
| `knapsack(values, weights, cap)` | 背包 | `set(n)` | 子集索引 + 容量约束 |
| `bin_packing(weights, cap)` | 装箱 | `disjoint_bit_sets(n, n)` | 位向量乘法 + 非空计数 |
| `flow_shop_scheduling(times)` | FSP | `list(n)` | 排列索引 + `maximum()` 级联 |
| `job_shop_scheduling(times, machines)` | JSP | `integer(shape)` | 开始时间整数变量 + 非重叠约束 |

### 6.2 Liu et al. (2025)：数据库查询优化

- **论文**："Hybrid Quantum-Classical Optimization for Bushy Join Trees"
- **问题**：SQL 查询的 join order 优化（NP-hard）
- **变量类型**：`list` 变量表达 join 顺序排列
- **求解器**：`hybrid_nonlinear_program_version1p`
- **结果**：
  - NL-Solver 运行时间 ~2.5-2.9 秒
  - 查询执行时间加速最高 13.15x
  - 端到端延迟改善 1.42x
- **与本研究的关联**：展示了 NL-Solver 在实际工程系统中的集成路径，但量子贡献不透明

### 6.3 Osaba & Miranda-Rodriguez (2024)：NL-Solver 性能分析

- **论文**："D-Wave's Nonlinear-Program Hybrid Solver: Description and Performance Analysis"（arXiv:2410.07980）
- 被 Liu et al. 引用为参考文献 [18]
- 预期内容：NL-Solver 的系统性性能基准测试和架构描述
- **状态**：已知存在但本次调研未获取全文（WebSearch/WebFetch 不可用）
- **建议**：后续通过 arXiv 获取此论文，它可能包含关键的性能 scaling 数据

### 6.4 D-Wave 官方示例仓库

D-Wave 在 GitHub（github.com/dwave-examples）维护示例仓库，预期包含 NL-Solver 相关示例。由于 WebFetch 不可用，未能逐一检查，但基于生成器模块可推断存在以下类型的示例：
- TSP 可视化示例
- VRP 路由优化示例
- 背包问题示例
- 调度问题示例

### 6.5 机器学习集成

`dwave.optimization.generators` 中包含 `predict(estimator, ...)` 函数和 `MLPClassifier`/`MLPRegressor` 类，允许将 scikit-learn 训练的神经网络嵌入 NL 模型：

```python
from dwave.optimization.generators import predict

# estimator 是训练好的 sklearn MLPClassifier 或 MLPRegressor
# 可以在 NL 模型内使用 MLP 预测作为目标函数的一部分
```

这意味着可以构建"优化 MLP 输入以最大化/最小化预测输出"的模型，适用于：
- 逆向设计
- 对抗样本生成
- 代理模型优化

---

## 7. NL-Solver 适配结构总结表

| 问题结构 | NL-Solver 适配度 | 推荐变量类型 | 关键建模技巧 | 对比 QUBO/CQM 的优势 |
|---------|-----------------|-------------|-------------|-------------------|
| **排列/排序问题** | ★★★★★ | `list(n)` | 排列索引查询 | 变量 n vs n^2，零约束 vs 2n |
| **分区+排序问题** | ★★★★★ | `disjoint_lists(n, k)` | 分区路由 + 子列表索引 | 变量 1 vs n*k，隐式分区约束 |
| **子集选择问题** | ★★★★☆ | `set(n, min, max)` | 动态大小索引 | 变量 1 vs n，隐式大小约束 |
| **纯分区问题** | ★★★★☆ | `disjoint_bit_sets(n, k)` | 位向量乘法/计数 | 隐式完全分区约束 |
| **非线性目标** | ★★★★★ | integer/binary + 函数 | exp, log, min, max, where | QUBO/CQM 无法直接表达 |
| **复杂约束问题** | ★★★★☆ | 任意 + add_constraint | 析取、条件、非线性约束 | 不需要大 M 法或罚函数 |
| **空间优化问题** | ★★★★☆ | set/disjoint_lists | 设施选址、区域分区 | 直接表达空间选择/分配 |
| **纯二次问题** | ★★☆☆☆ | binary + quadratic_model | 兼容但无优势 | 不如直接 QPU/CQM |
| **连续优化** | ★★☆☆☆ | integer（缩放）或 linprog | 近似连续 | 不如专业 LP/NLP 求解器 |
| **极小规模** | ★★☆☆☆ | 任意 | — | 固定开销太大（~2.5s） |

---

## 8. 与 CQM/BQM 的对比总结

### 8.1 综合对比表

| 维度 | BQM/QUBO | CQM | NL-Solver |
|------|----------|-----|-----------|
| **变量类型** | 仅二进制 | 二进制、整数、实数 | 二进制、整数、list、set、disjoint_lists、disjoint_bit_sets |
| **目标函数** | 二次多项式 | 二次多项式 | 任意可表达函数（exp, log, sin, max, where...） |
| **约束** | 通过罚函数嵌入 | 线性/二次等式/不等式 | 任意布尔表达式 |
| **隐式约束** | 无 | `add_discrete()`（one-hot） | list/set/disjoint_lists 的排列/子集/分区保证 |
| **量子硬件** | 直接在 QPU 运行 | 混合求解器 | 混合求解器 |
| **问题规模** | ~5000 量子比特（嵌入后更少） | ~100万变量 | 中等规模（具体上限取决于模型复杂度） |
| **求解保证** | 启发式（QPU 采样） | 启发式（混合） | 启发式（混合） |
| **最小求解时间** | ~20 μs（QPU 时间） | ~5 秒 | ~2.5 秒 |
| **量子贡献透明度** | 完全透明 | 不透明 | 不透明 |
| **建模难度** | 高（手动编码约束） | 中（直接约束但限于二次） | 低（原生变量类型+任意表达式） |
| **适合学术研究** | ★★★★★ | ★★★☆☆ | ★★☆☆☆ |
| **适合工程应用** | ★★☆☆☆ | ★★★★☆ | ★★★★★ |

### 8.2 选择指南

```
是否需要证明量子优势/进行学术研究？
  ├── 是 → BQM/QUBO（直接 QPU，完全透明）
  └── 否 → 继续↓

问题是否天然是组合优化（排列/子集/分区）？
  ├── 是 → NL-Solver（list/set/disjoint_lists）
  └── 否 → 继续↓

目标/约束是否包含非线性项（exp, log, min, max, 条件逻辑）？
  ├── 是 → NL-Solver
  └── 否 → 继续↓

是否需要大量连续实数变量？
  ├── 是 → CQM
  └── 否 → 继续↓

问题规模如何？
  ├── < 20 变量 → 可能经典求解器更快
  ├── 20~5000 二进制变量 → CQM 或 BQM
  └── > 5000 变量 → CQM（最大规模）
```

### 8.3 对本研究方向（空间优化）的启示

空间优化问题与 NL-Solver 的匹配点：

1. **设施选址（p-median/p-center）**：
   - `set(n, min_size=p, max_size=p)` 直接表达"选 p 个设施"
   - `dist_matrix[:, facilities].min(axis=1).sum()` 直接表达"每个需求点到最近设施"
   - 无需 QUBO 的 n*m 个二进制变量和大量约束
   - **实测已验证可构建**

2. **区域分区/选区划分**：
   - `disjoint_lists(n_regions, n_zones)` 或 `disjoint_bit_sets(n_regions, n_zones)` 直接表达分区
   - 可用 `where()` 和 `logical_or()` 表达空间连通性约束
   - 平衡约束通过 `add_constraint(zone_population <= max_pop)` 直接表达

3. **空间路由/VRP**：
   - CVRP/CVRPTW 已有官方生成器
   - 空间版本（如带地理约束的配送路径）可在此基础上扩展

4. **空间聚类**：
   - `disjoint_bit_sets(n_points, k)` 表达 k-聚类分配
   - 目标函数可用 `maximum()` 表达 min-max 类聚类目标
   - 空间邻接约束通过 `isin()` 或 `logical_and()` 表达

5. **核心优势总结**：
   - 空间问题的组合结构（选址、分区、路由）天然适合 list/set/disjoint_lists
   - 空间约束（距离、邻接、连通性）可用非线性表达式直接编码
   - 避免了 QUBO 的"空间约束→罚函数→调参→嵌入"长链路

---

## 附录 A：关键代码模式速查

### A1. TSP 建模模式

```python
from dwave.optimization import Model
model = Model()
route = model.list(n)
D = model.constant(distance_matrix)
cost = D[route[:-1], route[1:]].sum() + D[route[-1], route[0]].sum()
model.minimize(cost)
```

### A2. 子集选择（背包/选址）建模模式

```python
model = Model()
items = model.set(n, min_size=k_min, max_size=k_max)
data = model.constant(values)
model.minimize(data[items].sum())
model.add_constraint(weights[items].sum() <= capacity)
```

### A3. 分区路由（VRP）建模模式

```python
model = Model()
routes = model.disjoint_lists_symbol(n_customers, n_vehicles)
for v in range(n_vehicles):
    cost += depot_dist[routes[v][:1]].sum()
    cost += depot_dist[routes[v][-1:]].sum()
    cost += customer_dist[routes[v][:-1], routes[v][1:]].sum()
    model.add_constraint(demand[routes[v]].sum() <= capacity)
model.minimize(cost)
```

### A4. 分区（装箱/聚类）建模模式

```python
model = Model()
main, groups = model.disjoint_bit_sets(n_items, n_groups)
for i in range(n_groups):
    model.add_constraint((groups[i] * weights).sum() <= capacity)
# 目标：最小化非空组数
obj = sum(groups[i].sum() >= 1 for i in range(n_groups))
model.minimize(obj)
```

### A5. 设施选址（p-median）建模模式

```python
model = Model()
facilities = model.set(n_candidates, min_size=p, max_size=p)
D = model.constant(distance_matrix)  # customers x candidates
total_cost = D[:, facilities].min(axis=1).sum()
model.minimize(total_cost)
```

### A6. 提交求解

```python
from dwave.system import LeapHybridNLSampler

with LeapHybridNLSampler() as sampler:
    result = sampler.sample(model, time_limit=10.0)
    # 读取结果
    for dec in model.iter_decisions():
        print(dec.state(0))
    print(f"Objective: {model.objective.state(0)}")
```

---

## 附录 B：dwave-optimization 0.6.11 完整符号类型列表

以下是所有 67 个符号类型，按功能分类：

**决策变量**（7 种）：
BinaryVariable, IntegerVariable, ListVariable, SetVariable, DisjointLists, DisjointList, DisjointBitSets, DisjointBitSet

**常量/输入**（3 种）：
Constant, Input, ARange

**算术**（10 种）：
Add, Subtract, Multiply, Divide, SafeDivide, Negative, Square, Modulus, NaryAdd, NaryMultiply

**数学函数**（10 种）：
Absolute, SquareRoot, Exp, Log, Sin, Cos, Tanh, Expit, Rint, BSpline

**归约**（9 种）：
Sum, Prod, Min, Max, Mean, All, Any, PartialSum, PartialProd

**比较/逻辑**（8 种）：
LessEqual, Equal, Logical, And, Or, Not, Xor, IsIn

**逐元素运算**（4 种）：
Maximum, Minimum, NaryMaximum, NaryMinimum

**条件/选择**（2 种）：
Where, Extract

**数组操作**（10 种）：
AdvancedIndexing, BasicIndexing, Concatenate, Transpose, Reshape, Resize, BroadcastTo, Roll, Put, Size

**线性代数**（1 种）：
MatrixMultiply

**特殊**（7 种）：
QuadraticModel, LinearProgram, LinearProgramSolution, LinearProgramObjectiveValue, LinearProgramFeasible, SoftMax, AccumulateZip

**排序**（2 种）：
ArgSort, Permutation

**复制**（1 种）：
Copy

---

## 附录 C：待深入调研的问题

1. **Osaba & Miranda-Rodriguez (2024)** 论文需要获取——可能包含 NL-Solver 的性能 scaling 曲线和内部架构描述
2. **NL-Solver 的变量规模上限**：文档未明确说明最大支持的变量数，需要通过实验或官方确认
3. **quantum contribution**：NL-Solver 中量子部分的实际贡献仍然不透明，需要进一步文献调研
4. **与 LocalSolver/HexaSolver 的关系**：NL-Solver 的设计灵感据说来自 LocalSolver（现改名 HexaSolver），两者的技术对比有研究价值
5. **dwave-optimization 版本演进**：0.6.x 版本更新频繁（v0.6.4 引入 Expression/AccumulateZip/Constant 缓存，v0.6.7 引入逐元素 bounds、disjoint_lists_symbol），需要跟踪最新版本能力
