<h1 align="center">LUMIX S5 AI Subject-Recognition AF Models (CEVA-XM4 CDNN v3)</h1>

<p align="center">
  <b>完全开源的松下 Lumix DC-S5 / DC-S5D 机内 DSP 多主体 AI 对焦识别模型、CEVA-XM4 底层逆向规范与训练量化工具链</b>
</p>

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

> **训练规模**：`37,611` 张多源实拍图 + 物理 Disk-PSF 光学失焦/运动模糊增强后共 **`37,611`** 训练样本；在 **502 张留出 VOC2007 Val（清晰 + 模拟 F1.4 `r=4px` 圆盘弥散圆失焦双基准）** 与 **128 张 COCO-Pose（真实眼鼻关键点）** 上，**从磁盘重新加载 4 MiB `.BIN` 执行比特精确 INT16 量化推理评测**（全部模型 `arm_loader_valid=True`、`28.0 MiB` 缓存、`0 NaN`）。

### 1. 通用全主体模型 `ALL_SUBJECTS.BIN` vs 松下原厂 `43_hm_d_nw.bin`

| 主体类别 | 原厂(清晰)命中/召回 | **训练版(清晰)命中 / 召回 / 精确率** | 原厂(失焦 `r=4px`)命中 | **训练版(失焦 `r=4px`)命中 / 精确率** |
|---|---:|---:|---:|---:|
| 人物身体（槽 1 蒸馏锁原厂） | 61.7% / 32.1% | **61.2% / 32.6% / 94.0%** | 1.9% | **1.9% / 100.0%** |
| 猫 / 狗 / 哺乳动物 + 头部 | 69.6% / 58.7% | **91.3% / 81.3% / 55.7%** | 27.8% | **72.2% / 58.1%** |
| 鸟类 + 鸟眼/鸟头 | 85.2% / 50.0% | **88.9% / 52.0% / 59.1%** | 37.0% | **63.0% / 58.6%** |
| 汽车 / 巴士 | 0.0% / 0.0% | **81.4% / 41.9% / 60.8%** | 0.0% | **59.8% / 51.2%** |
| 摩托车 / 自行车 | 0.0% / 0.0% | **88.6% / 69.5% / 54.1%** | 0.0% | **70.0% / 43.2%** |
| 飞机（民航/战机） | 0.0% / 0.0% | **76.9% / 48.8% / 80.8%** | 0.0% | **65.4% / 90.0%** |
| 火车 / 铁路机车 | 0.0% / 0.0% | **75.0% / 68.0% / 58.6%** | 0.0% | **60.0% / 48.1%** |

### 2. 交通工具专精包 `VEHICLE.BIN`（槽 3=汽车、槽 4=摩托、槽 5=飞机、槽 6=火车）

| 类别 | 清晰命中 / 召回 / 精确率 | 光学失焦(`r=4px`)命中 / 召回 / 精确率 |
|---|---:|---:|
| `person` | **61.7% / 32.6% / 96.4%** | **1.4% / 0.5% / 100.0%** |
| `car_bus` | **73.2% / 41.5% / 79.4%** | **51.5% / 24.1% / 87.9%** |
| `motorbike_bike` | **84.3% / 70.5% / 88.1%** | **67.1% / 45.7% / 90.6%** |
| `airplane` | **76.9% / 48.8% / 87.5%** | **53.8% / 34.9% / 83.3%** |
| `train` | **75.0% / 64.0% / 76.2%** | **60.0% / 52.0% / 72.2%** |

### 3. 宠物与鸟类专精包 `WILDLIFE.BIN` + COCO-Pose 人眼/人脸保持校验

| 类别 | 命中率 | 框召回率 | 精确率 | 平均置信度 |
|---|---:|---:|---:|---:|
| `WILDLIFE:dog` | **86.0%** | 83.3% | **54.1%** | 0.75 |
| `WILDLIFE:cat` | **96.3%** | 96.6% | **62.2%** | 0.83 |
| `WILDLIFE:bird` | **85.2%** | 54.0% | **58.7%** | 0.84 |
| `WILDLIFE:horse_cow_sheep` | **85.1%** | 68.5% | **60.2%** | 0.83 |
| `COCO-Pose:person_coco` | **55.7%** | 20.9% | **96.4%** | **0.90** |
| `COCO-Pose:person_face_eye_coco` | **29.8%** | 20.6% | **71.0%** | **0.94** |


---

## 快速上手

### 方式 A：面向摄影师（直接上机使用）

1. 在配套固件项目 **`lumix-s5-all-in-one` v1.1.0+** 环境下，从本仓库 **Releases** 下载所需 4 MiB 模型包并放入存储卡 `S5_AF/` 目录：
   - `S5_AF/ALL_SUBJECTS.BIN` — 全主体通用（人物/人眼 + 动物/鸟 + 汽车/摩托/飞机/火车）
   - `S5_AF/VEHICLE.BIN` — 交通工具专精（汽车、摩托、飞机、火车）
   - `S5_AF/WILDLIFE.BIN` — 宠物/鸟类/野生动物专精（狗、猫、鸟、哺乳动物与头部）
   - `S5_AF/SMALL_EYE.BIN` — 远距小目标人眼/鸟眼优化
2. 在相机内打开 **LumiPrism 控制中心 → 对焦增强 → AI 对焦主体识别分类**，自由选择目标类别，切换一次对焦模式或重启相机即可生效。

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
