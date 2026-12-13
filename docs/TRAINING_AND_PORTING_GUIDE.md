> **简体中文** | [English](./TRAINING_AND_PORTING_GUIDE.en.md)

# 自定义主体训练、量化打包与跨机型移植指南

本指南面向希望继续训练新主体（如赛车手头盔、飞机驾驶舱、高铁司机室、昆虫、野生动物细分物种）或移植至其他松下 Venus Engine v10 机型（S1 / S1H / S1R / GH5II）的开发者与 AI Agent。

---

## 1. 环境准备（macOS Apple Silicon MPS 或 Linux/Windows CUDA）

```bash
python3 -m venv .venv
.venv/bin/pip install torch torchvision pillow numpy
```

准备官方基准模型：从你自己的松下 DC-S5 V2.90 固件中解密提取 `43_hm_d_nw.bin`，放置于：
```text
work/s5_v29_cdnn/43_hm_d_nw.bin
```
> 仓库绝不包含任何松下官方原厂固件或受版权保护的二进制文件。

---

## 2. 一键高速拉取多源联邦数据集

```bash
# 使用 16 并发 HTTP Range 分片下载器高速拉取 COCO2017-val + CUB-200-2011 + Oxford-IIIT Pet + FGVC-Aircraft
.venv/bin/python tools/fast_fetch_datasets.py
```

### 多源联邦训练核心技术要点
1. **UniDet 部分标注梯度掩码**：对于单类数据集（如仅标注鸟类的 `CUB-200-2011`、仅标注飞机的 `FGVC-Aircraft`、仅标注猫狗头部的 `Oxford-IIIT Pet`），在 `annotated_labels` 中声明其有效标注集，未标注槽位目标矩阵置 `-1`（梯度置零），彻底消除跨数据集误惩罚。
2. **5 层空间 RPN 颈部（1.31 MiB）联合 INT16 QAT 微调**：不要只微调最后的 1×1 分类头！解锁 `uconv332 + rpn_5_1_conv + rpn_5_2_conv + rpn_3_1_conv + rpn_1_conv`（3×3 与 5×5 感受野），并对官方槽 1（人物）和槽 2（人脸/人眼）施加教师 Logit MSE 蒸馏锁死原厂高精度。
3. **物理光学散焦（Disk PSF 弥散圆）+ 运动模糊增强**：对 14%–20% 训练样本施加真实圆盘点扩散函数（`r=2..5 px`）与随机角度摇拍运动模糊，教会网络在 F1.4–F2.8 大光圈严重失焦时依然能够冷启动锁焦。
4. **STAL 小目标感知正样本分配 + 全网格校准 RetinaNet Focal Loss**：对 `<28×28` 小目标强制分配 Top-2 最佳 Anchor，避免远距离鸟眼、动物眼与高空飞机漏检。

---

## 3. 启动训练与比特精确 INT16 量化验收

```bash
# 自动完成多源特征提取(disk memmap 低内存) -> 5层颈部+4头 QAT 训练 -> 4 MiB SIMD 打包 -> 清晰/失焦双基准评测
.venv/bin/python -u tools/train_s5_cdnn_models.py

# 校验生成的 4 MiB 二进制头、缓存上限与 ARM 加载器兼容性
.venv/bin/python tools/s5_cdnn_studio.py inspect work/s5_v29_cdnn/ALL_SUBJECTS.BIN
.venv/bin/python tools/s5_cdnn_studio.py inspect work/s5_v29_cdnn/VEHICLE.BIN
.venv/bin/python tools/s5_cdnn_studio.py inspect work/s5_v29_cdnn/WILDLIFE.BIN
```

---

## 4. 如何新增你自己的自定义主体类别

1. 在 `tools/train_s5_cdnn_models.py` 中新增数据集解析函数，返回 `{"id", "path", "source", "boxes": [(label, [x1,y1,x2,y2])], "annotated_labels": {...}}`（坐标统一归一化到 `384×256`）。
2. 在 `main()` 中为槽位 `3..6` 定义你的 `slot_rules`（建议始终通过 `preserve_slots={1, 2}` 保留官方人物/人眼高精度头）。
3. 训练完成后将生成的 4 MiB `.BIN` 复制到相机 SD 卡 `A:\S5_AF\` 目录，在 LumiPrism 控制中心「对焦增强 → AI 对焦主体识别分类」选择对应档位即可零掉帧运行。
