<h1 align="center">LUMIX S5 AI Subject-Recognition AF Models (CEVA-XM4 CDNN v3)</h1>

<p align="center">
  <b>完全开源的松下 Lumix DC-S5 / DC-S5D 机内 DSP 多主体 AI 对焦识别模型、CEVA-XM4 底层逆向规范与训练量化工具链</b>
</p>

> ⚠️ **Beta 测试版提示（未经充分实测 · 请谨慎使用）**：配套 `v1.2.0-beta` 模型与对焦接管链路**尚未经过充分实机长期测试**，当前版本已知存在**较多 Bug**，部分场景下**可能出现识别异常、死机或自动重启**（模式 0 可切回原厂，拔电池或刷回官方 V2.90 还原卡可恢复）。请谨慎操作，重要拍摄切勿依赖。**非常欢迎有能力的开发者继续二次开发、微调模型与提交 PR。**

<p align="center">
  <b>简体中文</b> | <a href="README.en.md">English</a>
</p>

<p align="center">
  <a href="docs/CEVA_XM4_CDNN_V3_REVERSE_ENGINEERING.md">🔬 CEVA-XM4 完整逆向规范</a> ·
  <a href="docs/TRAINING_AND_PORTING_GUIDE.md">🧪 自定义训练与移植指南</a> ·
  <a href="docs/EVALUATION_REPORT.md">📊 量化推理实测报告</a>
</p>

---

## 核心亮点

- **零掉帧机内原生 DSP 推理**：严格兼容松下初代 DC-S5（Venus Engine v10 + CEVA-XM4 DSP）原厂 **117 层纯 CNN `PVANET-lite` 静态图**（`4,194,304 B` / `28.0 MiB` 缓存 / 原生 3:2 `384×256` 输入），机内推理帧率与延迟与原厂 **100% 一致**。
- **彻底破译 CEVA-XM4 统一 4×4 SIMD INT16 权重打包协议**：支持对 `uconv332 + rpn_5_1 + rpn_5_2 + rpn_3_1 + rpn_1` 共 **5 层空间 RPN 颈部（1.31 MiB 3×3/5×5 卷积）** 与 6 并行检测头联合做 INT16 量化感知训练（QAT），往返打包误差 `< 4×10⁻⁶`。
- **补齐原厂缺失的全主体识别 + 光学失焦冷启动鲁棒性**：在冻结蒸馏锁死原厂 0.97+ 人物/人脸/人眼精度的同时，基于多源联邦高质量数据集（PASCAL VOC 2007+2012、COCO 2017 val + 人眼关键点、CUB-200-2011 鸟眼关键点、Oxford-IIIT Pet 猫狗头 XML、FGVC-Aircraft 航空实拍）+ UniDet 部分标注梯度掩码 + 物理 Disk-PSF 光学散焦增强，原生新增 **汽车/巴士、摩托车/单车、飞机、火车、猫狗鸟类及其眼部/头部** 识别。
- **配合 11 档自由主体分类选择（`lumix-s5-all-in-one` / LumiPrism）**：ARM 侧支持按 6-bit 槽位掩码自由选择「全主体 / 仅人物 / 仅动物 / 仅鸟类 / 全交通工具 / 仅汽车 / 仅摩托 / 仅飞机 / 仅火车 / 远距小目标」，自动执行孤立 Group 3 提升与非人类分类硬件人脸屏蔽。

<p align="center">
  <img src="docs/screenshots/cdnn_inference_eval.png" alt="Stock vs Trained CEVA-XM4 INT16 Quantized Inference Comparison" width="100%" />
</p>

---

## 实测 INT16 量化推理评测结果

> **v1.2 评测基准**：全部 5 个 4 MiB `.BIN` 模型均已从磁盘回读并校验 ARM 加载头合法、`28.0 MiB` 缓存、`0 NaN`、硬件描述符一致性 **`0/66 diffs across all 5 packs (all 42 shared hardware descriptors preserved)`**（阈值 `0.5`，留出集 `VOC n=1000` / `COCO n=1000` / `WIDER FACE n=600`）。

### 1. 通用全主体模型 `ALL_SUBJECTS.BIN`（VOC 清晰 / 光学失焦 `r=4px`）

| 类别 | 清晰 命中 | 召回 | 精确率 | mAP50 |
|---|---:|---:|---:|---:|
| 人物（VOC 清晰） | **75.6%** | 52.1% | **97.0%** | 60.4 |
| 猫/狗/哺乳动物（VOC 清晰） | **80.5%** | 66.5% | **88.9%** | 73.8 |
| 鸟类（VOC 清晰） | **77.4%** | 52.1% | **83.3%** | 53.6 |
| 汽车/巴士/卡车（VOC 清晰） | **81.1%** | 57.0% | **92.3%** | 68.3 |
| 摩托/自行车（VOC 清晰） | **79.0%** | 60.3% | **91.9%** | 67.4 |
| 飞机（VOC 清晰） | **80.0%** | 59.2% | **90.0%** | 66.1 |
| 火车（VOC 清晰） | **67.2%** | 60.0% | **90.7%** | 71.5 |
| 汽车/巴士/卡车（失焦） | **75.0%** | 51.3% | **90.4%** | 58.1 |
| 鸟类（失焦） | **67.7%** | 45.8% | **81.5%** | 50.3 |
| 人脸/人眼（WIDER FACE） | **58.5%** | 10.2% | **75.7%** | 5.9 |

### 2. 新增人像人眼专精模型 `HUMAN_EYE.BIN`

| 基准与类别 | 命中率 | 召回率 | 精确率 | mAP50 |
|---|---:|---:|---:|---:|
| WIDER FACE 人脸/人眼（`n=600`） | **74.7%** | 19.2% | **71.1%** | 11.4 |
| COCO 人物（清晰） | **70.2%** | 30.3% | **91.1%** | 37.8 |
| COCO 头部（清晰） | **61.3%** | 42.5% | **74.4%** | 39.9 |
| COCO 人脸/人眼（清晰） | **59.7%** | 40.1% | **75.0%** | 36.8 |
| COCO 人脸/人眼（失焦） | **48.5%** | 28.7% | **77.3%** | 29.2 |

### 3. 交通工具、宠物鸟类与远距小目标专精包

| 模型与类别 | 命中率 | 召回率 | 精确率 | mAP50 |
|---|---:|---:|---:|---:|
| `VEHICLE`: 汽车/巴士/卡车（清晰） | **89.3%** | 70.1% | **92.8%** | 72.9 |
| `VEHICLE`: 摩托/自行车（清晰） | **86.0%** | 72.2% | **95.6%** | 74.3 |
| `VEHICLE`: 飞机（清晰） | **81.8%** | 64.5% | **94.2%** | 73.1 |
| `VEHICLE`: 火车（清晰） | **77.6%** | 70.8% | **88.5%** | 75.6 |
| `WILDLIFE`: 猫（COCO 清晰） | **84.6%** | 81.0% | **94.0%** | 80.7 |
| `WILDLIFE`: 狗/哺乳动物（VOC 清晰） | **80.3%** | 67.1% | **98.6%** | 77.5 |
| `WILDLIFE`: 鸟类（VOC 清晰） | **77.4%** | 52.1% | **100.0%** | 75.0 |
| `SMALL_EYE`: 人物（VOC 清晰） | **74.9%** | 52.7% | **97.2%** | 62.4 |
| `SMALL_EYE`: 哺乳动物（VOC 清晰） | **81.2%** | 67.7% | **97.9%** | 78.5 |
| `SMALL_EYE`: 鸟类（VOC 清晰） | **77.4%** | 52.1% | **100.0%** | 71.5 |
| `SMALL_EYE`: WIDER FACE 人脸/人眼 | **68.2%** | 13.8% | **71.3%** | 9.0 |
| `SMALL_EYE`: COCO 小目标人脸/人眼 | **38.6%** | 22.3% | **53.7%** | 15.1 |


---

## 快速上手

### 方式 A：面向摄影师（直接上机使用）

1. 在配套固件项目 **`lumix-s5-all-in-one` v1.2.0+** 环境下，从本仓库 **Releases** 下载所需 4 MiB 模型包并放入存储卡 `S5_AF/` 目录（或使用 LumiPrism 桌面端一键自动同步）：
   - `S5_AF/ALL_SUBJECTS.BIN` — 全主体通用（人物/人眼 + 动物/鸟 + 汽车/摩托/飞机/火车）
   - `S5_AF/HUMAN_EYE.BIN` — 新增人像与人眼专精（WIDER FACE + COCO 人物/头部/眼部强化）
   - `S5_AF/SMALL_EYE.BIN` — 远距小目标人眼/鸟眼优化
   - `S5_AF/VEHICLE.BIN` — 交通工具专精（汽车、摩托、飞机、火车）
   - `S5_AF/WILDLIFE.BIN` — 宠物/鸟类/野生动物专精（狗、猫、鸟、哺乳动物与头部）
2. 在相机内打开 **LumiPrism 控制中心 → 对焦增强 → AI 对焦主体识别分类**，自由选择目标类别（模式 1–10 自动关闭原厂人脸干扰并启用真实对焦区域接管，模式 0 保留原厂）。

### 方式 B：面向开发者与 AI 编程助手（从源码复现训练）

```bash
git clone https://github.com/Lucas-Qh-Lai/lumix-s5-ai-af-models.git
cd lumix-s5-ai-af-models
python3 -m venv .venv
.venv/bin/pip install torch torchvision pillow numpy

# 1. 放入从自有 DC-S5 V2.90 固件提取的基准模型：work/s5_v29_cdnn/43_hm_d_nw.bin
# 2. 拉取多源联邦数据集
.venv/bin/python tools/fast_fetch_datasets.py

# 3. 执行 5 层空间颈部 + 光学失焦 QAT 训练、打包与清晰/失焦双基准评测
.venv/bin/python -u tools/train_s5_cdnn_v4.py

# 4. 校验生成的 4 MiB CEVA-XM4 二进制头与 ARM 加载合法性
.venv/bin/python tools/s5_cdnn_studio.py inspect work/s5_v29_cdnn/ALL_SUBJECTS.BIN
```

---

## 开源许可与合规声明

- 本仓库全部原创逆向脚本、训练与打包代码、ARM 参考钩子与技术文档均以 **Apache License 2.0** 完全开源，欢迎社区自由二次开发与跨机型移植。
- 本仓库 **不包含** 任何松下官方原厂固件镜像。训练所用公开数据集（VOC / COCO / CUB-200 / Oxford-Pet / FGVC-Aircraft）均归原发布机构所有，请仅用于个人非商业研究与开源社区学习交流。
