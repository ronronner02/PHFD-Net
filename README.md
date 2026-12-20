# PHFD-Net

**论文标题（原文）：** Pixel-Wise Routing of Deep Historical States Before Spatial-Frequency Correction for Single-Image Dehazing

本仓库是 PHFD-Net 的论文资料页，现已与 **2026-11-16 版稿件**同步。仅说明稿件与资料版本，不声明已录用或已发表。

当前公开方法概览、6 张论文图片、8 张表格及评测协议说明。**实现、训练／评测脚本和预训练权重计划在论文录用后发布**，详见[发布计划](docs/release_plan.md)。

## 方法概览

PHFD-Net 在层次化去雾网络的深层瓶颈中，先由 PreRoute 将四个历史深层状态压缩为两个记忆张量，再以逐像素 query–key softmax 路由其残差贡献，最后进行空间–频率校正。

- **A3：PreRoute -> SF**，先选择历史表示，再执行移位窗口交互与 RFFT 幅度／相位调制。
- **A4：SF -> PreRoute**，相同模块与参数量的反序对照。
- 局部分支结构重参数化将训练态约 8.880M 参数折叠为部署态约 4.744M；PreRoute 与 SF 保持显式。

![PHFD-Net 网络框架](assets/framework.png)

## 论文图表

**[完整图表目录：6 张图、8 张表](docs/paper_materials.md)** · **[CSV / LaTeX / 表内引用](results/tables/README.md)**

- [定量比较：SOTS-Indoor、SOTS-Outdoor 与 Haze4K](results/quantitative_results.md)
- [A0–A4 消融：统一 300-epoch 协议](results/ablation_results.md)
- [空间–频率机制诊断与路由行为](results/mechanism_diagnostics.md)
- [部署开销与 RTX 4090 同机效率](results/complexity_profile.md)
- [Rain100L 辅助顺序对照](results/ordering_outside_dehazing.md)
- [符号与张量形状](results/notation.md)

![SOTS-Indoor、Haze4K、SOTS-Outdoor 定性比较](assets/qualitative_comparison.png)

上图的 [PDF 原件](assets/main_qualitative_current_table.pdf) 与稿件一致。Haze4K 中 FFA-Net 和 DehazeFormer-M 使用 indoor 检查点作跨数据集可视化；详细边界见[图表目录](docs/paper_materials.md)。

### 路由与真实雾场景

- [A3/A4 路由图](assets/figure_routing_maps.png) / [额外四组对照](assets/figure_routing_pairs.png)
- [真实雾零样本可视化](assets/teaser.png) / [失败与边界案例](assets/figure_real_haze_failure.png)

真实雾图片来自成对 I-HAZE、O-HAZE、NH-HAZE，仅作为零样本定性证据，不新增定量基准结果。

## 数据与评测协议

[数据集协议](docs/dataset_protocol.md) · [评测协议](docs/evaluation_protocol.md)

主比较区分匹配／从头训练与 PHFD-Net-FT 目标域微调。主消融为 300-epoch，不与旧 100-epoch 表混合；参数量区分训练态与部署态。SOTS-Outdoor 沿用 Pillow 8.3.2 JPEG 解码协议。

## 引用与发布

[CITATION.cff](CITATION.cff) 已同步论文标题及稿件作者，正式出版信息待发表后补充。[发布计划](docs/release_plan.md) 保持录用后公开代码与权重的边界。

本次为资料同步，未重新训练或评测。[来源与 SHA-256 清单](docs/paper_materials_manifest.json) 可用于核对文件版本。

## 许可

保留仓库现有的 [MIT License](LICENSE)。
