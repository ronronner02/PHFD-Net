# A0–A4 顺序消融

本文档同步自 2026-11-16 版主稿，保留原表数值与精度；英文表头、方法名称和数学符号沿用原文。这是资料同步，不是本次重新训练或评测的结果。

[图表总目录](../docs/paper_materials.md) / [表格原件与引用](tables/README.md)

五个变体采用统一的 ITS 从头训练 300-epoch 协议，在 SOTS-Indoor 上评测；A3 与 A4 使用相同模块和训练态参数量，只改变 PreRoute 与 SF 的顺序。

## 表 4：A0–A4 顺序消融

[CSV](tables/table_04_ablation.csv) / [原始 LaTeX](tables/table_04_ablation.tex)

| Variant | PreRoute | SF | Order | PSNR | SSIM | Params |
| --- | --- | --- | --- | --- | --- | --- |
| A0 Baseline | x | x | -- | 41.41 | 0.9945 | 7.79M |
| A1 +PreRoute | yes | x | -- | 41.55 | 0.9947 | 7.88M |
| A2 +SFBlock | x | yes | -- | 41.78 | 0.9947 | 8.79M |
| A3 PHFD-Net | yes | yes | PreRoute -> SF | 42.36 | 0.9950 | 8.88M |
| A4 Reversed | yes | yes | SF -> PreRoute | 41.66 | 0.9947 | 8.88M |

A3 相对 A4 高 0.70 dB；相对 A0 高 0.95 dB。表内参数量是训练态参数，不与主比较表的 4.744M 部署态参数混用。

本页只收录本版主稿的 300-epoch 表。旧仓库的 100-epoch 消融不属于本版表 4，也不与本表拼接或互换行标签。
