> [简体中文](./CEVA_XM4_CDNN_V3_REVERSE_ENGINEERING.md) | **English**

# Lumix DC-S5 CEVA-XM4 CDNN v3 Reverse-Engineering Spec & Architecture

> **Target Hardware**: Original Panasonic Lumix DC-S5 (`MC801`, FW V2.90, Venus Engine v10 `panasonic,pvc03v` + CEVA-XM4 Vision DSP)
> **Cross-Model Portability**: Same-generation Venus Engine v10 bodies (S1 / S1H / S1R / GH5II / BGH1) share the same CEVA-XM4 CDNN v3 pipeline.

---

## 1. Model Partitions & 4 MiB Binary Container (`43_hm_d_nw.bin` / `44_hm_d_nw_sng.bin`)

Panasonic DC-S5 firmware embeds two plaintext CEVA-XM4 CDNN v3 model partitions with **no RSA/ECDSA signature and no CRC check** at load time:

| Partition | NAND Load Address | Size | Input Tensor | Classes | Role |
|---|---|---:|---|---:|---|
| `43_hm_d_nw.bin` | `0x43E00000` (`0x067E0774`) | `4,194,304 B` (4 MiB) | `1×256×384` (Y-only, 3:2) | 6 | Full-frame primary detector (person, face/eye, animal, animal head, bird, bird head) |
| `44_hm_d_nw_sng.bin` | `0x44200000` (`0x067E07A0`) | `4,194,304 B` (4 MiB) | `1×272×512` (Y-only ROI) | 2 | Secondary ROI refinement pass |

### 1.1 256-Byte Header (`0x0000..0x00FF`)

The ARM loader (`0x067E077A` / `0x067E07A6` → `0x068099B6`) validates only:

```c
typedef struct {
    uint32_t magic;              /* +0x00: 0x4E4E4443 ("CDNN") */
    uint32_t version;            /* +0x04: 0x0000801F (CDNN v3 XM4) */
    uint32_t header_size;        /* +0x08: 0x00000100 (256 bytes) */
    uint32_t scratch_bytes;      /* +0x0C: <= 0x01D08000 (29.03 MiB; stock 28.0 MiB) */
    uint16_t num_classes;        /* +0x10: 6 (43_hm_d_nw) or 2 (44_hm_d_nw_sng) */
    uint16_t flags;              /* +0x12 */
    uint8_t  reserved[12];       /* +0x14..+0x1F */
    char     class_names[7][32]; /* +0x20..+0xFF: 7 x 32 B ASCII names */
} S5CdnnHeader;
```

### 1.2 117-Layer `PVANET-lite` Static Graph (`0x0100..0x8900`)

1. **Input Quantization**: Single-channel luma `Y ∈ [0, 255]`, mean-subtracted (`117.0`) and quantized with step `0.00631733` to INT16.
2. **85-Layer Shared Backbone (`L001..L078`)**: `conv1`..`inc4e` + bilinear upsample concatenated as `[maxpool(conv3), inc3e, upsample(inc4e)]` → `544 × 16 × 24`.
3. **5-Layer Spatial RPN Neck (`1.31 MiB`, `L079..L085`)**: `uconv332` (`544→192`) split into `rpn_5_1` + `rpn_5_2` (5×5 RF), `rpn_3_1` (3×3 RF), and `rpn_1` (`544→64`), concatenated to `448 × 16 × 24` (`o_sc = 0.00027707207`).
4. **6 Parallel Class Heads + 1 Shared BBox Head**: `rpn_cls_score1..6` (`448→50`, padded to 52 for 4-way SIMD) and `rpn_bbox_pred` (`448→100`) over 25 anchors (`ratios = [0.5, 0.667, 1.0, 1.5, 2.0]`, `scales = [3, 6, 9, 16, 32]`, `stride = 16`).

---

## 2. CEVA-XM4 4×4 SIMD INT16 Weight Packing

All 65 convolution layers are stored contiguously in `0x038D00..0x33B1E0` using the same 4×4 SIMD block layout (`round-trip error < 4e-6`), with bias scale invariant `b_sc == in_sc * w_sc`:

```python
w_packed = w_pad.reshape(d0 // 4, 4, L // 4, 4).transpose(0, 2, 1, 3).reshape(-1).astype("<i2")
b_dual = np.repeat(b_int32, 2).astype("<i4")
```

---

## 3. ARM 40-Slot Routing, Orphan Group-3 Promotion & Hardware Face Masking

- CEVA-XM4 delivers 40 `AfDspDet16` entries per frame through `0x067F3720` (`BL 0x06768D60`), organized into 4 groups of 10.
- **Orphan Group-3 Promotion**: Stock firmware only consumes Group 3 (`30..39`) when nested inside a Group 2 box; our hook promotes standalone Group-3 detections (e.g., motorcycles, trains, cats) to Group 2 while preserving head-in-body hierarchy.
- **Hardware Face Suppression**: When the active category mask excludes humans (`(mask & 0x03) == 0`), `0x06702BA0` clears the independent hardware face buffer `0x090C714C` via `0x06703234()`.
- **Full 6-Class Consumption**: Hooking all 7 callers of `0x06703208` enables Groups 2–3 regardless of stock Animal Detect toggle state.

---

## 4. Real-Time Multi-Subject OSD & Arbitrary Touch Tracking

1. **Live Y Frame Hook (`0x067F380C` → `0x0673CB54`)**: Captures the live luma DRAM pointer (`+0x10`) and stride (`+0x14`) sent to DSP mailbox `0x810E` (`cmd 0x66`).
2. **Lock-Free Live Bus (`S5AfLiveBus @ 0x071F9000`)**: Publishes up to 12 live boxes to the Control Center HUD across both LCD (`960×640`) and EVF (`1024×768`).
3. **Touch Selection & Arbitrary Target Tracking (`0x06475BCC`)**: Tapping an AI box locks that subject; tapping any non-AI object runs an 8-ray luma/edge extent scan + 8×8 integer coarse-to-fine template tracker (zero VFP) and feeds the tracked box directly into `dets[20]` and `AF_CDNN_BOX_VA (0x090C663C)`.
