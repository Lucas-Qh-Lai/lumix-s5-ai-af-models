> [简体中文](./EVALUATION_REPORT.md) | **English**

# CEVA-XM4 CDNN v3 INT16 Quantized Evaluation Report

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

![Stock vs Trained Quantized Inference](screenshots/cdnn_inference_eval.png)
