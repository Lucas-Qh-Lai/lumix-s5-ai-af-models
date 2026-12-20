> [简体中文](./TRAINING_AND_PORTING_GUIDE.md) | **English**

# Custom Subject Training, Quantization & Cross-Model Porting Guide

This guide covers reproducing the v1.2 models, adding new custom subjects, or porting the toolchain to other Panasonic Venus Engine v10 bodies (S1 / S1H / S1R / GH5II).

---

## 1. Environment Setup (Apple Silicon MPS or CUDA)

```bash
python3 -m venv .venv
.venv/bin/pip install torch torchvision pillow numpy
```

Extract `43_hm_d_nw.bin` from your own Panasonic DC-S5 V2.90 firmware and place it at:
```text
work/s5_v29_cdnn/43_hm_d_nw.bin
```
> This repository contains no official Panasonic firmware or copyrighted binaries.

---

## 2. Fetch Multi-Source Federated Datasets

```bash
.venv/bin/python tools/fast_fetch_datasets.py
```

Key training techniques:
1. **UniDet Partial-Annotation Gradient Masking**: Unannotated class slots per dataset are masked (`-1`, zero gradient) so single-category datasets (CUB-200, Oxford-IIIT Pet, FGVC-Aircraft) never penalize other classes.
2. **5-Layer Spatial RPN Neck QAT + Distillation**: Joint INT16 QAT over `uconv332 + rpn_5_1 + rpn_5_2 + rpn_3_1 + rpn_1` while distilling Slots 1–2 (Person & Face/Eye) to preserve factory precision.
3. **Physical Disk-PSF Optical Defocus & Motion Blur**: Trains cold-start lock-on under severe F1.4–F2.8 bokeh blur (`r=2..5 px`) and panning motion.
4. **STAL Small-Target Assignment + Focal Loss**: Forces Top-2 anchor assignment for `<28×28` distant eyes and aircraft.

---

## 3. Train, Pack & Validate

```bash
.venv/bin/python -u tools/train_s5_cdnn_v4.py
.venv/bin/python tools/s5_cdnn_studio.py inspect work/s5_v29_cdnn/ALL_SUBJECTS.BIN
.venv/bin/python tools/s5_cdnn_studio.py inspect work/s5_v29_cdnn/VEHICLE.BIN
.venv/bin/python tools/s5_cdnn_studio.py inspect work/s5_v29_cdnn/WILDLIFE.BIN
.venv/bin/python tools/s5_cdnn_studio.py inspect work/s5_v29_cdnn/SMALL_EYE.BIN
```

---

## 4. Adding Your Own Subject Category

1. Add a dataset loader in `tools/train_s5_cdnn_v4.py` returning `{"id", "path", "source", "boxes": [(label, [x1,y1,x2,y2])], "annotated_labels": {...}}` normalized to `384×256`.
2. Map your new classes onto slots `3..6` while keeping `preserve_slots={1, 2}` for stock Person/Eye accuracy.
3. Copy the resulting 4 MiB `.BIN` to `S5_AF/` on your SD card and select it in the LumiPrism Control Center.
