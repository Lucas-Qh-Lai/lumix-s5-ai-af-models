[简体中文](TRAINING_AND_PORTING_GUIDE.md) · **English**　·　[README](../README.en.md)

# Training, quantization and porting

Choose the scope first. Inspecting existing models needs only Python 3. Training requires your own stock baseline and data. The v4 entry point trains the general, vehicle and wildlife packs. Running it alone cannot reproduce all five v1.2.1 binaries and their published metrics.

## 1. Use a separate checkout

These commands target macOS and Linux. Developers and automation agents should start in a fresh directory to protect existing outputs.

```bash
git clone https://github.com/Lucas-Qh-Lai/lumix-s5-ai-af-models.git
cd lumix-s5-ai-af-models
python3 -m venv .venv
.venv/bin/python tools/s5_cdnn_studio.py generate-train-spec work/vehicle.json --pack vehicle
```

This JSON is an example recipe. The v4 `main()` reads class rules and training settings directly from Python. For release inspection only, follow the [README](../README.en.md) and stop after verification.

## 2. Check inputs

Place an authorized DC-S5 V2.90 six-class baseline at `work/s5_v29_cdnn/43_hm_d_nw.bin`. Keep stock material out of commits.

```bash
stock=work/s5_v29_cdnn/43_hm_d_nw.bin
.venv/bin/python tools/s5_cdnn_studio.py inspect "$stock"
.venv/bin/python tools/s5_cdnn_studio.py verify-roundtrip "$stock"
```

Expect 4,194,304 bytes, six classes, 117/117 layers and `byte_diffs=0`. If any check fails, revisit the input version and [header fields](CEVA_XM4_CDNN_V3_REVERSE_ENGINEERING.en.md).

Data lives under `work/cdnn_dataset.nosync/`. Check the paths used by [`load_dataset_records`](../tools/train_s5_cdnn_models.py) before starting.

| Relative path | Purpose and caveats |
|---|---|
| `VOCdevkit/VOC2007/{JPEGImages,Annotations}` | Supply images and XML. Every tenth parsed record starting at index zero goes to validation. The rest train the model. |
| `VOCdevkit/VOC2012`, `coco2017`, `CUB_200_2011`, `oxford_pet`, `fgvc-aircraft-2013b` | Optional training sources. COCO val2017 enters training here. Check for overlap before evaluating on COCO. |
| `coco128/images/train2017`, `coco128/labels/train2017`, `coco-pose/labels/train2017` | COCO128 and pose evaluation. Match labels to images by stem and omit scores if samples are missing. |

The optional [fast_fetch_datasets.py](../tools/fast_fetch_datasets.py) covers only some sources and omits VOC, COCO128 and pose labels. It removes some existing archives and extracts downloads. Review sources, terms and paths before running and verify sample counts afterwards.

## 3. Train and verify

Back up existing outputs first. [train_s5_cdnn_v4.py](../tools/train_s5_cdnn_v4.py) selects MPS when available and otherwise CPU. This entry point does not select CUDA automatically.

```bash
.venv/bin/python -m pip install torch numpy pillow
.venv/bin/python -u tools/train_s5_cdnn_v4.py
for pack in ALL_SUBJECTS VEHICLE WILDLIFE; do
  .venv/bin/python tools/s5_cdnn_studio.py inspect "work/s5_v29_cdnn/$pack.BIN"
done
```

- `work/s5_v29_cdnn/` — Three binaries. Read back headers, slots, layers and proposals, then record each SHA-256.
- `reports/cdnn_training_eval.json` — Run report. Record device, splits, sharp and simulated defocus results separately from the [v1.2 snapshot](EVALUATION_REPORT.en.md).
- `docs/screenshots/cdnn_inference_eval.png` — Overwrites the tracked example image. Review the diff before sharing changes.

## 4. Adding classes and testing another body

Trace a vehicle slot through `veh_rules`, packed names, `eval_groups_veh` and the ARM mask. Slot 6 represents trains and mode 9 uses `0x20`. For a replacement class update annotation mapping, training rules, evaluation groups and UI labels together. Test former positives as negatives. Renaming a header field cannot teach a new class.

For another body, verify input shape, graph layout, scratch limits, proposal offsets, detection records and fallback behavior offline. Studio hardcodes the S5 input shape and several offsets. Stay offline until every assumption is verified.
