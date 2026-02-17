# 量子退火与空间优化研究项目

## 项目概述

本项目探索**量子退火（Quantum Annealing）**与**空间优化（Spatial Optimization）**问题的结合。这是一个**文献研究与分析项目**，核心工作是搜索论文、记录内容、进行多步分析，而非编写代码。

## 研究方向

**核心问题**：不是"哪个空间问题适合 QA"，而是"D-Wave 的什么能力 × 空间问题的什么结构 = 有意义的匹配"。

三个并行深潜方向：

- **A. 空间问题全景**：不限于已有 QA 文献，从空间信息科学/GIS/城市计算自身的角度梳理问题类型和计算瓶颈
- **B. D-Wave 求解器深潜（重点 NL-Solver + CQM）**：聚焦 NL-Solver 和 CQM 的模型表达力、API 约束、适配结构；BQM/DQM 仅作背景参考
- **C. 巧妙工程化案例收集**：找到通过聪明的问题分解/编码/混合策略让 QA 真正有用的案例（不限于空间问题）

最终通过 **D. 交叉匹配** 将 A×B×C 进行结构性匹配，识别有前景的新方向。

## Background 论文洞察

基于 `Background/` 目录下两篇论文的分析，提炼出量子退火形成优势的三条路径，作为后续所有分析的参照框架：

### 路径一：混合求解器路径

**来源**：Liu et al., "Hybrid Quantum-Classical Scheduling Optimization Using Join Tree" (2024)

利用 D-Wave 的 CQM/NL-Solver 等混合求解器绕开硬件嵌入限制。适合天然小规模但约束复杂的问题（如手术排程、设施调度）。混合求解器允许更大变量规模和原生约束表达，但需警惕"量子成分实际贡献"的问题——即性能增益是否来自量子部分还是经典启发式主导。

### 路径二：原生拓扑匹配路径

**来源**：Munoz Bauza & Lidar, "Scaling Advantage in Approximate Optimization with Quantum Annealing" (2024)

当问题图结构天然匹配硬件拓扑时，嵌入开销为零。Munoz Bauza 在 Pegasus 拓扑上直接构造 spin glass 实例，展示了 QA 的 scaling advantage。对空间问题的启示：具有 2D 网格/平面图结构的空间问题可能天然匹配 Pegasus 子图。

### 路径三：近似优化路径

**来源**：Munoz Bauza & Lidar (同上)

放弃精确求解，在 ε ≥ 1% 优化间隙（optimality gap）下，QA 的 TTε（time-to-epsilon）scaling 可胜出经典算法。关键发现：QA 的 scaling exponent α 在 ε > 0 时显著降低，且 QAC（Quantum Annealing Correction）编码可进一步提升性能。这为"实用量子优势"开辟了务实路径——许多实际空间问题并不需要精确最优解。

## 工作流程

1. **论文搜索**: 通过关键词检索相关领域的论文（量子退火、空间优化、QUBO建模等）
2. **内容记录**: 提取论文的核心思路、方法、结果，整理为结构化笔记
3. **多步分析**: 对比不同论文的方法，识别研究空白，梳理技术路线
4. **综合总结**: 形成对研究现状的全局理解，明确可切入的创新点

## 项目结构

```
quantum-research/
├── CLAUDE.md              # 项目指南（本文件）
├── task.md                # 任务分解与进度跟踪
├── progress.md            # 研究进度与经验教训
├── Background/            # 背景论文原文及阅读笔记（提供研究框架的基础文献）
├── papers/                # 论文笔记与深潜报告
│   ├── t0-*.md            # 阶段零基础认知（已完成）
│   ├── b1-nl-solver-deep-dive.md      # NL-Solver 深潜
│   ├── b2-cqm-deep-dive.md           # CQM 深潜
│   ├── b3-dwave-success-patterns.md   # D-Wave 成功案例模式
│   └── c1-creative-qa-engineering.md  # 创新工程化案例
├── analysis/              # 多步分析与综合报告
│   ├── t1-1-candidate-list.md         # 候选清单（旧框架，供参考）
│   ├── a1-spatial-problem-taxonomy.md # 空间问题分类学
│   ├── d1-structural-matching-matrix.md # 结构性匹配矩阵
│   ├── d2-qac-feasibility.md          # QAC 空间图划分可行性
│   ├── novelty-check.md               # 五方向创新性检验
│   └── connectivity-encoding.md       # 连通性约束编码方案（嵌套LP）
└── references/            # 参考文献列表与资源汇总
```

## 记录规范

- 所有笔记使用中文记录
- 论文笔记应包含：标题、作者、年份、核心问题、方法概述、关键结果、与本研究的关联
- 分析文档应清晰标注推理过程和结论依据
- 重要发现和踩过的坑记录在 progress.md 中

## 工具与环境

- 研究过程中如果缺少所需工具（PDF解析、数据处理等），**直接安装或暂停告知用户**，不要因为工具缺失而跳过任务
- 已安装的 Python 库：PyPDF2、PyMuPDF（fitz）—— 用于 PDF 文本提取
- 读取本地 PDF 论文时，使用 Python + PyMuPDF 提取文本（系统 PDF 工具不可用）

## 核心原则

1. **系统性**: 有计划地覆盖相关领域，避免遗漏关键文献
2. **批判性**: 不仅记录论文说了什么，还要分析其局限性和可改进之处
3. **关联性**: 始终将文献内容与本项目的研究方向联系起来
4. **渐进深入**: 先建立全局认知，再深入具体子方向
5. **务实性**: 优先关注能在现有硬件上实际运行并产生有意义结果的方案，不追求纯理论优势
