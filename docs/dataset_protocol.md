# 数据集协议

本页对应 2026-11-16 版主稿，数据集由原始提供方发布；不上传数据集或本地数据路径。

- **SOTS-Indoor：** RESIDE 室内协议，ITS 训练、500 张 SOTS-Indoor 图像评测；A0–A4 使用统一 300-epoch 从头训练。
- **Haze4K：** 1,000 张测试图像；主表 PHFD-Net 为该基准训练结果，PHFD-Net-FT 从 SOTS-Indoor 初始化后适配目标域。
- **SOTS-Outdoor：** 500 张测试图像，采用清理后的完整 OTS 设置及 Pillow 8.3.2 解码协议；匹配训练与微调分开报告。
- **I-HAZE、O-HAZE、NH-HAZE：** 当前稿件展示成对真实雾图像的零样本输出、GT 与局部放大，以及失败案例；不作为新增定量主基准。
- **Rain13K / Rain100L：** 辅助顺序实验采用共同 Rain13K 训练协议，Rain100L 提供验证集。两臂参数相同，仅改变 PreRoute 与 SF 顺序；不将这一验证集观察泛化为所有去雨任务。

训练使用 256 x 256 随机裁剪、batch size 16，余弦学习率从 1e-4 到 1e-6；损失权重为 L1 1.0、对比项 0.1。

[图表总目录](paper_materials.md) / [评测协议](evaluation_protocol.md)
