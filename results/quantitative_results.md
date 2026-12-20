# 定量比较

本文档同步自 2026-11-16 版主稿，保留原表数值与精度；英文表头、方法名称和数学符号沿用原文。这是资料同步，不是本次重新训练或评测的结果。

[图表总目录](../docs/paper_materials.md) / [表格原件与引用](tables/README.md)

PSNR / SSIM 采用原稿的成对 RGB 评测口径。PHFD-Net 的参数量为部署态 4.744M；外部方法的结果与参数量按稿件所引文献转录。

## 表 2：SOTS-Indoor / SOTS-Outdoor 主比较

[CSV](tables/table_02_sots_results.csv) / [原始 LaTeX](tables/table_02_sots_results.tex)

| Method | Venue | Params | SOTS-Indoor | SOTS-Outdoor |
| --- | --- | --- | --- | --- |
| DCP | TPAMI'11 | -- | 16.61 / 0.855 | 19.14 / 0.861 |
| AOD-Net | ICCV'17 | 0.002M | 20.51 / 0.816 | 24.14 / 0.920 |
| GridDehazeNet | ICCV'19 | 0.960M | 32.16 / 0.984 | 30.86 / 0.982 |
| FFA-Net | AAAI'20 | 4.456M | 36.59 / 0.989 | 33.57 / 0.984 |
| MSBDN | CVPR'20 | 31.35M | 32.77 / 0.981 | 34.81 / 0.986 |
| AECR-Net | CVPR'21 | 2.611M | 37.17 / 0.990 | -- |
| DehazeFormer-M | TIP'23 | 4.634M | 38.46 / 0.994 | 34.29 / 0.983 |
| DEA-Net-CR | TIP'24 | 3.653M | 41.31 / 0.995 | 36.59 / 0.990 |
| SFMN | TIP'25 | 3.424M | 41.44 / 0.995 | 37.72 / 0.991 |
| SAD-Net | Sci. Rep.'25 | 3.15M | 41.71 / 0.993 | 37.78 / 0.990 |
| SEMN | Vis. Intell.'26 | 3.379M | 41.46 / 0.995 | 37.60 / 0.991 |
| DCAF-Net | Sensors'26 | 43.66M | 41.58 / 0.996 | 37.88 / 0.991 |
| PHFD-Net | Ours | 4.744M | 42.36 / 0.995 | 36.58 / 0.990 |
| PHFD-Net-FT | Ours | 4.744M | -- | 38.36 / 0.991 |

PHFD-Net 为目标基准的匹配／从头训练结果；PHFD-Net-FT 从 SOTS-Indoor 检查点初始化后进行目标域微调，属于适配结果，不与从头训练混同。`--` 表示未报告的划分。SOTS-Outdoor 沿用 Pillow 8.3.2 JPEG 解码口径。

## 表 3：Haze4K 主比较

[CSV](tables/table_03_haze4k_results.csv) / [原始 LaTeX](tables/table_03_haze4k_results.tex)

| Method | Venue | Params | Haze4K |
| --- | --- | --- | --- |
| GridDehazeNet | ICCV'19 | 0.960M | 23.29 / 0.930 |
| FFA-Net | AAAI'20 | 4.456M | 26.96 / 0.950 |
| MSBDN | CVPR'20 | 31.35M | 22.99 / 0.850 |
| FRNet-Big | Electronics'23 | 4.079M | 33.19 / 0.990 |
| DRGNet-L | J. Imaging'23 | 3.146M | 33.21 / 0.988 |
| DEA-Net-CR | TIP'24 | 3.653M | 34.25 / 0.989 |
| DMFE-T | Mult. Syst.'25 | 1.287M | 34.84 / 0.989 |
| PGARN | SIVP'25 | 24.05M | 33.34 / 0.988 |
| FIGD-Net | Symmetry'25 | 1.780M | 28.645 / 0.953 |
| MCRFS-Net | Sci. Rep.'25 | 8.116M | 34.58 / 0.991 |
| PHFD-Net | Ours | 4.744M | 34.95 / 0.990 |
| PHFD-Net-FT | Ours | 4.744M | 38.54 / 0.994 |

Haze4K 的 PHFD-Net 同样为该基准训练结果；末行 PHFD-Net-FT 单独表示从 SOTS-Indoor 初始化的目标域适配。

本页采用最新稿件分开的两张主表，不再沿用旧仓库合并表的方法集合；旧表中的 MixDehazeNet、WDMamba 等不属于本版主表。表内来源键及 BibTeX 见表格目录，未在本次同步中独立复核外部论文数值。
