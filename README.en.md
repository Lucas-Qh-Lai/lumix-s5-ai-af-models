<h1 align="center">LUMIX S5 AI Subject-Recognition AF Models (CEVA-XM4 CDNN v3)</h1>

<p align="center">
  <b>Open-Source On-Device CEVA-XM4 DSP Multi-Subject AF Models, Reverse-Engineering Spec &amp; QAT Training Toolchain for Panasonic Lumix DC-S5 &amp; DC-S5D</b>
</p>

> ⚠️ **Beta Prerelease Notice (Limited Testing — Use with Caution)**: Paired with `v1.2.0-beta`, these models and AF takeover path have **not** undergone exhaustive real-camera testing. Known bugs remain and certain scenarios **may cause misbehavior, freezes, or unexpected reboots** (Mode 0 restores stock AF; battery pull or official V2.90 recovers). Use with caution. **Experienced developers are warmly welcome to fork, tune, and submit PRs.**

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

> **v1.2 Benchmark**: All five 4 MiB `.BIN` packs were reloaded from disk and verified with valid ARM loader headers, `28.0 MiB` scratchpad, `0 NaN`, and hardware descriptor parity **`0/66 diffs across all 5 packs (all 42 shared hardware descriptors preserved)`** (`thr=0.5`, held-out `VOC n=1000` / `COCO n=1000` / `WIDER FACE n=600`).

### 1. Universal `ALL_SUBJECTS.BIN` (VOC Sharp / Optical Defocus `r=4px`)

| Category | Img Hit | Box Recall | Precision | mAP50 |
|---|---:|---:|---:|---:|
| Person (VOC sharp) | **75.6%** | 52.1% | **97.0%** | 60.4 |
| Cat / Dog / Mammal (VOC sharp) | **80.5%** | 66.5% | **88.9%** | 73.8 |
| Bird (VOC sharp) | **77.4%** | 52.1% | **83.3%** | 53.6 |
| Car / Bus / Truck (VOC sharp) | **81.1%** | 57.0% | **92.3%** | 68.3 |
| Motorbike / Bike (VOC sharp) | **79.0%** | 60.3% | **91.9%** | 67.4 |
| Airplane (VOC sharp) | **80.0%** | 59.2% | **90.0%** | 66.1 |
| Train (VOC sharp) | **67.2%** | 60.0% | **90.7%** | 71.5 |
| Car / Bus / Truck (defocus) | **75.0%** | 51.3% | **90.4%** | 58.1 |
| Bird (defocus) | **67.7%** | 45.8% | **81.5%** | 50.3 |
| Face / Eye (WIDER FACE) | **58.5%** | 10.2% | **75.7%** | 5.9 |

### 2. New Portrait & Eye Specialist `HUMAN_EYE.BIN`

| Benchmark & Category | Img Hit | Box Recall | Precision | mAP50 |
|---|---:|---:|---:|---:|
| WIDER FACE Face/Eye (`n=600`) | **74.7%** | 19.2% | **71.1%** | 11.4 |
| COCO Person (sharp) | **70.2%** | 30.3% | **91.1%** | 37.8 |
| COCO Head (sharp) | **61.3%** | 42.5% | **74.4%** | 39.9 |
| COCO Face/Eye (sharp) | **59.7%** | 40.1% | **75.0%** | 36.8 |
| COCO Face/Eye (defocus) | **48.5%** | 28.7% | **77.3%** | 29.2 |

### 3. Specialist Packs: `VEHICLE`, `WILDLIFE` & `SMALL_EYE`

| Model & Category | Img Hit | Box Recall | Precision | mAP50 |
|---|---:|---:|---:|---:|
| `VEHICLE`: Car / Bus / Truck (sharp) | **89.3%** | 70.1% | **92.8%** | 72.9 |
| `VEHICLE`: Motorbike / Bike (sharp) | **86.0%** | 72.2% | **95.6%** | 74.3 |
| `VEHICLE`: Airplane (sharp) | **81.8%** | 64.5% | **94.2%** | 73.1 |
| `VEHICLE`: Train (sharp) | **77.6%** | 70.8% | **88.5%** | 75.6 |
| `WILDLIFE`: Cat (COCO sharp) | **84.6%** | 81.0% | **94.0%** | 80.7 |
| `WILDLIFE`: Dog / Mammal (VOC sharp) | **80.3%** | 67.1% | **98.6%** | 77.5 |
| `WILDLIFE`: Bird (VOC sharp) | **77.4%** | 52.1% | **100.0%** | 75.0 |
| `SMALL_EYE`: Person (VOC sharp) | **74.9%** | 52.7% | **97.2%** | 62.4 |
| `SMALL_EYE`: Mammal (VOC sharp) | **81.2%** | 67.7% | **97.9%** | 78.5 |
| `SMALL_EYE`: Bird (VOC sharp) | **77.4%** | 52.1% | **100.0%** | 71.5 |
| `SMALL_EYE`: WIDER FACE Face/Eye | **68.2%** | 13.8% | **71.3%** | 9.0 |
| `SMALL_EYE`: COCO Small Face/Eye | **38.6%** | 22.3% | **53.7%** | 15.1 |


---

## Quick Start

### For Photographers (Ready-to-Use Models)
1. Download the five trained 4 MiB `.BIN` packs from **Releases** and copy them to `S5_AF/` on your SD card (or let LumiPrism sync them automatically): `ALL_SUBJECTS.BIN`, `HUMAN_EYE.BIN`, `SMALL_EYE.BIN`, `VEHICLE.BIN`, `WILDLIFE.BIN`.
2. On your DC-S5 running `lumix-s5-all-in-one` v1.2.0+, open **LumiPrism → AF Enhancement → AI Subject Category** and choose any category (Modes 1–10 suppress stock HW face detection and drive real AF focus windows; Mode 0 keeps stock).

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
