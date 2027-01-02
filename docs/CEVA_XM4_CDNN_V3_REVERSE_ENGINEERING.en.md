[简体中文](CEVA_XM4_CDNN_V3_REVERSE_ENGINEERING.md) · **English**　·　[README](../README.en.md)

# CEVA-XM4 CDNN v3 · From binary to live-view box

The reference platform is the original DC-S5 (MC801, FW V2.90). The sections below distinguish measured release fields, assumptions in the Python tools and behavior in the ARM reference. Other bodies and firmware builds need separate validation.

## 1. Header and loader checks

All five v1.2.1 files contain 4,194,304 bytes. [`parse_cdnn`](../tools/s5_cdnn_studio.py) reads little-endian integers. Offsets are relative to the start of the file.

| Offset | Field | v1.2.1 |
|---|---|---|
| `0x00` | Magic | `CDNN` |
| `0x04` / `0x08` | Wrapper version / header size | `0x801F` / 256 B |
| `0x0C` | Scratch request | `0x01C00000` (28 MiB) |
| `0x10` | Foreground classes, low 16 bits | 6 |
| `0x20` | ASCII names including background | 7 × 32 B |
| `0x100` / `0x104` | CDNN / DSP | 3 / XM4 |
| `0x114` / `0x118` | Graph / weight bytes | 34,736 / 3,356,320 |

The tool sets `arm_loader_valid` from the magic, scratch limit of `0x01D08000` and a class count of 2 or 6. The reference loader distinguishes the six-class main path from the two-class SNG path. All five packs target the main path. Check size and SHA-256 separately for release integrity.

## 2. How six foreground slots are reused

These values come from release `classes` and the first proposal’s `scales`. Slot 0 is background. Slots 1 and 2 are `person` and `person_face`. One slot may combine multiple training labels. The example `PACK_SCHEMAS` differs from the release header, notably in general pack slot 3.

| Stem | 3 | 4 | 5 | 6 | Scales |
|---|---|---|---|---|---|
| `ALL_SUBJECTS` | animal_vehicle | animal_head | bird_plane | bird_nose | 3.0, 6.0, 9.0, 16.0, 32.0 |
| `HUMAN_EYE` | person_head | tight_eye | profile_face | small_eye | 1.6, 3.2, 6.0, 11.0, 22.0 |
| `SMALL_EYE` | mammal | animal_head | bird | bird_eye | 1.5, 3.0, 6.0, 10.0, 18.0 |
| `WILDLIFE` | dog | cat | bird | wildlife_head | 3.0, 6.0, 9.0, 16.0, 32.0 |
| `VEHICLE` | car_bus | motorbike | airplane | train | 3.0, 6.0, 9.0, 16.0, 32.0 |

The tool assumes a 1 × 256 × 384 luminance input. In the 117-layer PVANET-lite graph, L078 concatenates features into 544 × 16 × 24. The neck uses `uconv332` and parallel RPN branches to produce 448 × 16 × 24 features. Five ratios and five scales per cell yield 9,600 candidates per head. Each of six binary classifiers emits 50 channels, with a shared 100-channel box regressor.

## 3. Weight packing and readback

[train_s5_cdnn_models.py](../tools/train_s5_cdnn_models.py) flattens kernels by output channel to width `L` and pads to `d0` rows. These scales reserve headroom for both weights and biases.

```python
w_sc = max(w_max / 30000, b_max / (2e9 * max(in_scale, 1e-12)), 1e-6)
b_sc = in_scale * w_sc
packed = w_pad.reshape(d0 // 4, 4, L // 4, 4).transpose(0, 2, 1, 3)
```

Weights are clipped to ±32767 and written as little-endian INT16 in 4 × 4 tiles. Each little-endian INT32 bias is stored twice consecutively. Check `w_bytes` and `b_bytes`, then reload and compare classifier and regressor outputs. Studio’s `verify-roundtrip` rewrites proposal parameters only. The v4 `verify_v4_bitexact_roundtrip` separately checks that both maximum absolute output differences are below 0.05 on random input. Neither test establishes bit parity on silicon.

## 4. From proposals to tracking

The following behavior comes from [p_af_reference.c](../firmware/p_af_reference.c). The installed plugin determines camera behavior.

1. **Selection** — `k_subj_pack_idx` picks a pack and `k_subj_slot_mask` selects classes. The loader checks A before B. When no portrait header passes in mode 2, it tries SMALL_EYE then ALL_SUBJECTS and limits substitutes to slots 1 and 2. Failed SD loads return to the stock loader.
2. **Filtering** — Forty 16-byte records form four groups of ten. After class, confidence and geometry checks, a group 3 candidate whose center lies outside every surviving group 2 box can move to group 2. This allows independent subjects such as trains to compete.
3. **Lock and touch** — The reference defaults to 0.45 for entry and 0.33 for retention, adjustable through AFTUNE. A tap selects a detection or, outside the boxes, can seed a luminance tracker via `af_auto_extent_from_tap`. Tracking state can survive short occlusions. Boxes travel over `S5AfLiveBus` and do not certify optical focus.

[Training and porting](TRAINING_AND_PORTING_GUIDE.en.md) · [Offline evaluation](EVALUATION_REPORT.en.md)
