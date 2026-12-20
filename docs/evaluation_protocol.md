# 评测协议

本页同步稿件协议，不表示本次运行了推理或评测。

- PSNR 与 SSIM 基于成对 RGB 恢复图像和清晰 GT 计算。
- `PHFD-Net` 为对应基准的匹配／从头训练结果；`PHFD-Net-FT` 为从 SOTS-Indoor 检查点初始化的目标域微调，不替换匹配结果。
- SOTS-Outdoor 使用 Pillow 8.3.2 JPEG 解码协议；主比较 PHFD-Net 为 36.58 / 0.990。
- A0–A4 消融为统一 300-epoch ITS -> SOTS-Indoor 协议；表中 8.88M 等为训练态参数量。定量主表的 PHFD-Net 参数量 4.744M 为部署态。
- 机制诊断覆盖全部 500 张 SOTS-Indoor 图像；图注中的 commitment / total variation 来自 8 张路由分析图像，两者不混为同一统计集合。
- 真实雾输出仅作零样本定性观察。图 4 的 FFA-Net 与 DehazeFormer-M 在 Haze4K 使用 indoor 检查点，属于跨数据集可视化，不与 Haze4K 定量主表混同。
- Rain100L 是辅助顺序实验的验证集；不声明独立于验证选模的跨任务泛化结论。
- 效率评测使用一张 NVIDIA RTX 4090、batch size 1、FP32、`torch.inference_mode`，关闭 AMP 与 TF32。同机架构开销表使用随机初始化权重与相同预热／计时设置，不用随机权重比较恢复精度。

[图表总目录](paper_materials.md) / [部署与效率表](../results/complexity_profile.md)
