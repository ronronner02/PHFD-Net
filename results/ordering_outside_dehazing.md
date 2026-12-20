# Rain100L 辅助顺序对照

本文档同步自 2026-11-16 版主稿，保留原表数值与精度；英文表头、方法名称和数学符号沿用原文。这是资料同步，不是本次重新训练或评测的结果。

[图表总目录](../docs/paper_materials.md) / [表格原件与引用](tables/README.md)

A3' 与 A4' 采用共同的 Rain13K 训练协议，验证集由 Rain100L 提供。两者各有 8,880,150 个训练态参数，仅改变 PreRoute 与 SF 的顺序。

## 表 8：Rain100L 参数匹配顺序对照

[CSV](tables/table_08_rain100l.csv) / [原始 LaTeX](tables/table_08_rain100l.tex)

| Configuration | PSNR | SSIM | Delta PSNR |
| --- | --- | --- | --- |
| A4': SF -> PreRoute | 35.2697 | 0.9668 | -- |
| A3': PreRoute -> SF | 35.4916 | 0.9668 | +0.2219 |

A3' 比 A4' 高 0.2219 dB，显示精度下 SSIM 相同。该表是 Rain100L 验证集上的辅助观察，不代表所有去雨数据集或所有恢复任务。Rain100H、Test100 及真实雾 few-shot 表未出现在本版主稿，本次不将本地未提交的补充结果并入远程论文表格。
