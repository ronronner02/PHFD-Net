# 表格下载与引用

对应 2026-11-16 版主稿。CSV 与网页表格保留数值精度；LaTeX 文件保留完整原表、原题和脚注。

| 表 | 内容 | 数据行 | CSV | LaTeX |
|---|---|---:|---|---|
| 1 | 符号与张量形状 | 7 | [下载](table_01_notation.csv) | [下载](table_01_notation.tex) |
| 2 | SOTS-Indoor / SOTS-Outdoor 主比较 | 14 | [下载](table_02_sots_results.csv) | [下载](table_02_sots_results.tex) |
| 3 | Haze4K 主比较 | 12 | [下载](table_03_haze4k_results.csv) | [下载](table_03_haze4k_results.tex) |
| 4 | A0–A4 顺序消融 | 5 | [下载](table_04_ablation.csv) | [下载](table_04_ablation.tex) |
| 5 | 频率与空间结构诊断 | 5 | [下载](table_05_mechanism.csv) | [下载](table_05_mechanism.tex) |
| 6 | 重参数化前后部署开销 | 3 | [下载](table_06_deployment.csv) | [下载](table_06_deployment.tex) |
| 7 | RTX 4090 同机效率比较 | 5 | [下载](table_07_same_machine_efficiency.csv) | [下载](table_07_same_machine_efficiency.tex) |
| 8 | Rain100L 参数匹配顺序对照 | 2 | [下载](table_08_rain100l.csv) | [下载](table_08_rain100l.tex) |

## 表内引用

[BibTeX 原条目](references.bib) 仅包含八张表实际引用的文献；键名和条目正文沿用源稿，不添加出版状态或 DOI。

- `chen2024deanet`
- `cui2024convir`
- `dong2020msbdn`
- `guo2025dmfenet`
- `he2011dark`
- `hou2025pgarn`
- `li2017aodnet`
- `li2026dcafnet`
- `liu2019griddehazenet`
- `niu2025sadnet`
- `qin2020ffanet`
- `qin2025mcrfs`
- `shen2025sfmn`
- `shen2026semn`
- `song2023dehazeformer`
- `wang2023drgnet`
- `wu2021aecrnet`
- `yang2025figdnet`
- `yu2023frnet`

## 使用说明

LaTeX 表格是原稿片段，使用 `tabular*`、`booktabs` 规则，以及原稿定义的 `\tablefont`、`\tablecite` 等宏；不是自包含编译项目。

表 1 的 CSV 保留 LaTeX 数学记号。其他 CSV 将加粗／下划线去除、顺序箭头写为 `->`、勾选写为 `yes`、叉号写为 `x`；`--` 表示原稿未报告的值。

[返回图表总目录](../../docs/paper_materials.md)。
