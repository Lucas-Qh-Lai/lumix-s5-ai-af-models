> [简体中文](./EVALUATION_REPORT.md) | **English**

# CEVA-XM4 CDNN v3 INT16 Quantized Evaluation Report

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

![Stock vs Trained Quantized Inference](screenshots/cdnn_inference_eval.png)
