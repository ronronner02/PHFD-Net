# 部署开销与同机效率

本文档同步自 2026-11-16 版主稿，保留原表数值与精度；英文表头、方法名称和数学符号沿用原文。这是资料同步，不是本次重新训练或评测的结果。

[图表总目录](../docs/paper_materials.md) / [表格原件与引用](tables/README.md)

## 评测口径

NVIDIA GeForce RTX 4090，batch size 1，FP32，`torch.inference_mode`，关闭 AMP 与 TF32。表 6 比较 PHFD-Net 局部分支重参数化前后；表 7 是另一组同机架构比较，二者的计时数值分别保留，不互相替换。

## 表 6：重参数化前后部署开销

[CSV](tables/table_06_deployment.csv) / [原始 LaTeX](tables/table_06_deployment.tex)

| Input | Params before/after (M) | Latency before/after (ms) | Speedup | Peak memory before/after (MB) | Memory reduction |
| --- | --- | --- | --- | --- | --- |
| 256x256 | 8.880 / 4.744 | 28.24 / 11.96 | 2.36x | 2151.5 / 86.3 | 24.93x |
| 512x512 | 8.880 / 4.744 | 30.26 / 16.48 | 1.84x | 8447.9 / 256.4 | 32.95x |
| 1024x1024 | 8.880 / 4.744 | 82.08 / 69.69 | 1.18x | 17272.5 / 939.3 | 18.39x |

before/after 分别表示重参数化前／后。训练态 8.880M、部署态 4.744M；PreRoute 与 SF 在转换后仍为显式模块。

## 表 7：RTX 4090 同机效率比较

[CSV](tables/table_07_same_machine_efficiency.csv) / [原始 LaTeX](tables/table_07_same_machine_efficiency.tex)

| Method | Venue | Params (M) | Latency 256^2 (ms) | Latency 512^2 (ms) | Latency 1024^2 (ms) | Peak memory 256^2 (MB) | Peak memory 512^2 (MB) | Peak memory 1024^2 (MB) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| DEA-Net-CR | TIP'24 | 3.653 | 6.55 | 10.58 | 55.02 | 86.3 | 304.2 | 1163.0 |
| FFA-Net | AAAI'20 | 4.456 | 17.87 | 98.64 | 469.91 | 130.7 | 471.2 | 1833.2 |
| DehazeFormer-M | TIP'23 | 4.634 | 22.01 | 41.03 | 240.90 | 197.6 | 689.2 | 2649.6 |
| ConvIR | TPAMI'24 | 8.631 | 21.68 | 24.25 | 114.06 | 137.9 | 452.6 | 1711.3 |
| PHFD-Net (deploy) | Ours | 4.744 | 12.95 | 16.17 | 70.23 | 87.1 | 260.4 | 951.3 |

表 7 的所有架构均使用随机初始化权重以及相同预热／计时设置，比较可执行架构开销，而非使用这些权重比较恢复精度。本次仅同步稿件记录，未在当前机器重新测速。
