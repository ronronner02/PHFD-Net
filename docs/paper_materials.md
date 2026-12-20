# 论文图表资料

**论文标题（原文）：** Pixel-Wise Routing of Deep Historical States Before Spatial-Frequency Correction for Single-Image Dehazing

**稿件版本：** 2026-11-16。**同步日期：** 2026-12-20。

本目录对应主稿的 6 张图和 8 张表。原图与原始 LaTeX 数值按源稿保留；中文说明只用于导航与解释协议。未上传整篇未发表稿件、代码、权重、训练日志或检查点。

## 六张论文图片

| 编号 | 内容 | 文件 |
|---|---|---|
| 图 1 | 网络整体框架 | [原件](../assets/framework.png) |
| 图 2 | A3/A4 路由行为 | [原件](../assets/figure_routing_maps.png) |
| 图 3 | 额外四组路由对照 | [原件](../assets/figure_routing_pairs.png) |
| 图 4 | 三个合成基准的定性比较 | [原件](../assets/main_qualitative_current_table.pdf) |
| 图 5 | 真实雾零样本可视化 | [原件](../assets/teaser.png) |
| 图 6 | 真实雾失败与边界案例 | [原件](../assets/figure_real_haze_failure.png) |

图 4 同时提供 [网页 PNG 预览](../assets/qualitative_comparison.png)；PDF 为原件，PNG 仅由该单页 PDF 渲染，未修改面板或图内文字。

### 图注中的协议边界

- 图 2、图 3：A3 为 PreRoute -> SF，A4 为反序；额外四组对照来自同一组 8 张路由分析图像。
- 图 4：SOTS-Indoor、Haze4K、SOTS-Outdoor。FFA-Net 与 DehazeFormer-M 的 SOTS 面板采用相应 indoor/outdoor 检查点；Haze4K 面板采用 indoor 检查点，属于跨数据集可视化。DEA-Net 面板沿用原可视化的方法标签。
- 图 5、图 6：成对 I-HAZE、O-HAZE、NH-HAZE 的零样本可视化及边界案例，不新增定量基准结论。

## 八张论文表格

| 编号 | 内容 | 网页表格 |
|---|---|---|
| 表 1 | 符号与张量形状 | [查看](../results/notation.md) |
| 表 2 | SOTS-Indoor / SOTS-Outdoor 主比较 | [查看](../results/quantitative_results.md) |
| 表 3 | Haze4K 主比较 | [查看](../results/quantitative_results.md) |
| 表 4 | A0–A4 顺序消融 | [查看](../results/ablation_results.md) |
| 表 5 | 频率与空间结构诊断 | [查看](../results/mechanism_diagnostics.md) |
| 表 6 | 重参数化前后部署开销 | [查看](../results/complexity_profile.md) |
| 表 7 | RTX 4090 同机效率比较 | [查看](../results/complexity_profile.md) |
| 表 8 | Rain100L 参数匹配顺序对照 | [查看](../results/ordering_outside_dehazing.md) |

[全部 CSV、原始 LaTeX 与表内引用](../results/tables/README.md)。

## 来源与校验

[机器可读来源清单](paper_materials_manifest.json) 记录源稿、原图、表格来源行号、SHA-256、数据行数和文件映射。

本次同步前已核对源稿 `package_manifest_20261116.json` 列出的 26 个文件，哈希全部一致。原表 LaTeX 逐块提取；CSV 与 Markdown 展开多层表头并去除加粗等展示命令，数值及精度保留。

英文表题、图注、引用条目等原文保留在 [原文图表说明](paper_captions_original.tex) 和各表 LaTeX 中。表格片段依赖原稿模板与宏定义，不是独立可编译的完整论文。

本次没有重新训练、推理、评测或独立重验外部方法数值；记录的是已核对源文件的资料一致性。
