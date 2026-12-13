<h1 align="center">LUMIX S5 AI Subject-Recognition AF Models (CEVA-XM4 CDNN v3)</h1>

<p align="center">
  <b>Open-Source On-Device CEVA-XM4 DSP Multi-Subject AF Models, Reverse-Engineering Spec &amp; QAT Training Toolchain for Panasonic Lumix DC-S5 &amp; DC-S5D</b>
</p>

<p align="center">
  <a href="README.md">简体中文</a> | <b>English</b>
</p>

<p align="center">
  <a href="docs/CEVA_XM4_CDNN_V3_REVERSE_ENGINEERING.en.md">🔬 CEVA-XM4 Reverse-Engineering Spec</a> ·
  <a href="docs/TRAINING_AND_PORTING_GUIDE.en.md">🧪 Training &amp; Porting Guide</a> ·
  <a href="docs/EVALUATION_REPORT.en.md">📊 Quantized Evaluation Report</a>
</p>

---

## Highlights

- **Zero Frame-Rate Penalty on Real Camera DSP**: Strictly adheres to Panasonic DC-S5's factory **117-layer pure-CNN `PVANET-lite` static graph** (`4,194,304 B`, `28.0 MiB` scratchpad, native 3:2 `384×256` Y-only input) — identical real-time inference speed to stock firmware.
- **Bit-Exact CEVA-XM4 4×4 SIMD INT16 Weight Packing Cracked**: Unlocks end-to-end INT16 Quantization-Aware Training (QAT) of **all 5 spatial RPN neck convolutions (`uconv332` + `rpn_5_1` + `rpn_5_2` + `rpn_3_1` + `rpn_1`, 1.31 MiB of 3×3/5×5 filters)** plus 6 parallel RPN heads with `< 4e-6` pack/unpack error.
- **Federated Multi-Dataset Training + Optical Defocus Adaptation**: Preserves Panasonic's factory Person & Face/Eye accuracy via logit distillation while adding **Cars/Buses, Motorcycles/Bicycles, Airplanes, Trains, Cats/Dogs/Birds & Bird/Animal Heads** using VOC07+12, COCO2017-val + Keypoints, CUB-200-2011 (exact bird-eye keypoints), Oxford-IIIT Pet (exact cat/dog head boxes), FGVC-Aircraft, UniDet partial-annotation gradient masking, STAL, and physical Disk-PSF bokeh defocus blur!
- **11-Mode Selectable Subject Categories**: Pairs seamlessly with `lumix-s5-all-in-one` v1.1.0+ (`S5_AF.S5P`) ARM 6-bit slot filtering, orphan Group-3→Group-2 promotion, and hardware face-detector suppression (`0x090C714C`) when tracking non-human subjects.

<p align="center">
  <img src="docs/screenshots/cdnn_inference_eval.png" alt="Stock vs Trained CEVA-XM4 INT16 Quantized Inference Comparison" width="100%" />
</p>

---

## Bit-Exact INT16 Quantized Evaluation Results

> **Training Scale**: `37,611` real multi-source images (`37,611` total with physical Disk-PSF optical defocus & motion blur). Reloaded **from disk** as 4 MiB `.BIN` files and evaluated with **bit-exact INT16 quantized inference** on **502 held-out VOC2007 Val (Sharp + Optical Defocus `r=4px`)** and **128 COCO-Pose** (`arm_loader_valid=True`, `28.0 MiB` scratchpad, `0 NaN`).

### 1. Universal `ALL_SUBJECTS.BIN` vs Stock Panasonic `43_hm_d_nw.bin`

| Subject Category | Stock (Sharp) Hit/Rec | **Trained (Sharp) Hit / Rec / Prec** | Stock (Defocus `r=4`) Hit | **Trained (Defocus `r=4`) Hit / Prec** |
|---|---:|---:|---:|---:|
| `person` | 61.7% / 32.1% | **61.2% / 32.6% / 94.0%** | 1.9% | **1.9% / 100.0%** |
| `cat_dog_mammal` | 69.6% / 58.7% | **91.3% / 81.3% / 55.7%** | 27.8% | **72.2% / 58.1%** |
| `bird` | 85.2% / 50.0% | **88.9% / 52.0% / 59.1%** | 37.0% | **63.0% / 58.6%** |
| `car_bus` | 0.0% / 0.0% | **81.4% / 41.9% / 60.8%** | 0.0% | **59.8% / 51.2%** |
| `motorbike_bike` | 0.0% / 0.0% | **88.6% / 69.5% / 54.1%** | 0.0% | **70.0% / 43.2%** |
| `airplane` | 0.0% / 0.0% | **76.9% / 48.8% / 80.8%** | 0.0% | **65.4% / 90.0%** |
| `train` | 0.0% / 0.0% | **75.0% / 68.0% / 58.6%** | 0.0% | **60.0% / 48.1%** |

### 2. Dedicated Motorsport / Aviation / Rail Pack `VEHICLE.BIN`

| Category | Sharp Hit / Recall / Precision | Defocus (`r=4px`) Hit / Recall / Precision |
|---|---:|---:|
| `person` | **61.7% / 32.6% / 96.4%** | **1.4% / 0.5% / 100.0%** |
| `car_bus` | **73.2% / 41.5% / 79.4%** | **51.5% / 24.1% / 87.9%** |
| `motorbike_bike` | **84.3% / 70.5% / 88.1%** | **67.1% / 45.7% / 90.6%** |
| `airplane` | **76.9% / 48.8% / 87.5%** | **53.8% / 34.9% / 83.3%** |
| `train` | **75.0% / 64.0% / 76.2%** | **60.0% / 52.0% / 72.2%** |

### 3. Dedicated Pet / Bird / Wildlife Pack `WILDLIFE.BIN` + COCO-Pose Face/Eye Check

| Category | Img Hit | Box Recall | Precision | Mean Conf |
|---|---:|---:|---:|---:|
| `WILDLIFE:dog` | **86.0%** | 83.3% | **54.1%** | 0.75 |
| `WILDLIFE:cat` | **96.3%** | 96.6% | **62.2%** | 0.83 |
| `WILDLIFE:bird` | **85.2%** | 54.0% | **58.7%** | 0.84 |
| `WILDLIFE:horse_cow_sheep` | **85.1%** | 68.5% | **60.2%** | 0.83 |
| `COCO-Pose:person_coco` | **55.7%** | 20.9% | **96.4%** | **0.90** |
| `COCO-Pose:person_face_eye_coco` | **29.8%** | 20.6% | **71.0%** | **0.94** |


---

## Quick Start

### For Photographers (Ready-to-Use Models)
1. Download the trained 4 MiB `.BIN` packs from **Releases** and copy them to `S5_AF/` on your SD card (`ALL_SUBJECTS.BIN`, `VEHICLE.BIN`, `WILDLIFE.BIN`, `SMALL_EYE.BIN`).
2. On your DC-S5 running `lumix-s5-all-in-one` v1.1.0+, open **LumiPrism Control Center → AF Enhancement → AI Subject Category** and choose any category (`All Subjects`, `Person Only`, `Animals Only`, `Birds Only`, `All Vehicles`, `Cars Only`, `Motorcycles Only`, `Airplanes Only`, `Trains Only`, or `Small-Eye`).

### For Developers & AI Coding Agents (Reproduce & Extend)
```bash
git clone https://github.com/Lucas-Qh-Lai/lumix-s5-ai-af-models.git
cd lumix-s5-ai-af-models
python3 -m venv .venv
.venv/bin/pip install torch torchvision pillow numpy
# Place your own extracted stock baseline at: work/s5_v29_cdnn/43_hm_d_nw.bin
.venv/bin/python tools/fast_fetch_datasets.py
.venv/bin/python -u tools/train_s5_cdnn_v4.py
.venv/bin/python tools/s5_cdnn_studio.py inspect work/s5_v29_cdnn/ALL_SUBJECTS.BIN
```

---

## License & Compliance
- All original reverse-engineering scripts, training/packing tools, ARM reference hooks, and technical docs are open-sourced under **Apache License 2.0**.
- No official Panasonic firmware binaries are included in this repository. Public training datasets retain their respective non-commercial research/open licenses.
