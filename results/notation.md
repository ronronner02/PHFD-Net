# 符号与张量形状

本文档同步自 2026-11-16 版主稿，保留原表数值与精度；英文表头、方法名称和数学符号沿用原文。这是资料同步，不是本次重新训练或评测的结果。

[图表总目录](../docs/paper_materials.md) / [表格原件与引用](tables/README.md)

## 表 1：符号与张量形状

[CSV](tables/table_01_notation.csv) / [原始 LaTeX](tables/table_01_notation.tex)

| Symbol | Shape and meaning |
| --- | --- |
| $\mathbf{X},\mathbf{Z}_{i},\mathbf{H}_{t},\mathbf{R}$ | $\mathbb{R}^{C\times H\times W}$, feature or routed memory |
| $\bar{\mathbf{q}},\bar{\mathbf{k}}_{t}$ | $\mathbb{R}^{d\times H\times W}$, normalized query/key |
| $\alpha_{t}$ | $\mathbb{R}^{1\times H\times W}$, per-pixel memory weight |
| $\mathcal{F}_{r}(\mathbf{V})$ | $\mathbb{C}^{C\times H\times(W/2+1)}$, RFFT spectrum |
| $\mathbf{A},\mathbf{\Theta}$ | $\mathbb{R}^{C\times H\times(W/2+1)}$, amplitude and phase |
| $\mathbf{S},\mathbf{F},\mathbf{B},\mathbf{Y}$ | $\mathbb{R}^{C\times H\times W}$, SFBlock features |
| $\mathbf{S}_{k},\mathbf{D},\mathbf{Y}_{f}$ | $\mathbb{R}^{C\times H\times W}$, skip, decoder, fused feature |
