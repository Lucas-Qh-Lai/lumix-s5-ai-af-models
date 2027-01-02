**简体中文** · [English](EVALUATION_REPORT.en.md)　·　[README](../README.md)

# 主体识别离线评测

[原始 JSON](cdnn_v12_eval_merged.json) · [模型发布页](https://github.com/Lucas-Qh-Lai/lumix-s5-ai-af-models/releases/tag/v1.2.1) · [技术细节](CEVA_XM4_CDNN_V3_REVERSE_ENGINEERING.md)

评测快照标为 **1.2**，其中五个 SHA-256 均与 **v1.2.1** 同名发布文件匹配。下表直接摘录已有数据。记录中 `hardware_tested=false`，没有机身帧率、马达响应或最终合焦测量。

## 怎样比较

- 共 31 组评测，分数阈值 0.5。VOC、COCO 每组 1,000 张，WIDER FACE 每组 600 张。同一数据集上的不同条件不能相加当作独立样本。
- 图像命中率按图看是否命中，召回率按标注框看漏检，精确率按预测框看误检。mAP50 沿用 JSON 的字段名与数值。快照未给出完整评测器和样本清单，不能独立确认拆分或直接对标其他榜单。
- 表中首列对应 `evals` 的键，第二列对应 `groups`。比较时固定数据集、条件和类别。各包的动物分组不同。

## 人像与远距小目标

WIDER FACE 共 6,638 个标注框。人像包相对通用包提高了 9.0 个百分点的召回率，精确率下降 4.6 个百分点。该分组无法单独衡量瞳孔定位误差。

| 模型 · 数据集 · 条件 | 类别 | 含目标图像 / 标注框 | 命中率 | 召回率 | 精确率 | mAP50 |
|---|---|---:|---:|---:|---:|---:|
| `ALL_SUBJECTS_wider_sharp` | `person_face_eye` | 600 / 6638 | 58.5% | 10.2% | 75.7% | 5.9 |
| `HUMAN_EYE_wider_sharp` | `person_face_eye` | 600 / 6638 | 74.7% | 19.2% | 71.1% | 11.4 |
| `SMALL_EYE_wider_sharp` | `person_face_eye` | 600 / 6638 | 68.2% | 13.8% | 71.3% | 9.0 |
| `HUMAN_EYE_coco_sharp` | `person` | 755 / 2961 | 70.2% | 30.3% | 91.1% | 37.8 |
| `HUMAN_EYE_coco_sharp` | `person_head` | 586 / 1399 | 61.3% | 42.5% | 74.4% | 39.9 |
| `HUMAN_EYE_coco_sharp` | `person_face_eye` | 586 / 1399 | 59.7% | 40.1% | 75.0% | 36.8 |
| `HUMAN_EYE_coco_defocus` | `person_face_eye` | 586 / 1399 | 48.5% | 28.7% | 77.3% | 29.2 |
| `HUMAN_EYE_coco_lowlight` | `person_face_eye` | 586 / 1399 | 44.0% | 25.0% | 72.2% | 25.6 |
| `HUMAN_EYE_coco_small` | `person_face_eye` | 461 / 1160 | 46.9% | 30.3% | 59.0% | 19.7 |
| `SMALL_EYE_coco_small` | `person_face_eye` | 461 / 1160 | 38.6% | 22.3% | 53.7% | 15.1 |
| `SMALL_EYE_voc_sharp` | `person` | 475 / 1073 | 74.9% | 52.7% | 97.2% | 62.4 |
| `SMALL_EYE_voc_sharp` | `mammal` | 298 / 409 | 81.2% | 67.7% | 97.9% | 78.5 |
| `SMALL_EYE_voc_sharp` | `bird` | 62 / 96 | 77.4% | 52.1% | 100.0% | 71.5 |

## 通用模型与模拟失焦

| 模型 · 数据集 · 条件 | 类别 | 含目标图像 / 标注框 | 命中率 | 召回率 | 精确率 | mAP50 |
|---|---|---:|---:|---:|---:|---:|
| `ALL_SUBJECTS_voc_sharp` | `person` | 475 / 1073 | 75.6% | 52.1% | 97.0% | 60.4 |
| `ALL_SUBJECTS_voc_sharp` | `cat_dog_mammal` | 298 / 409 | 80.5% | 66.5% | 88.9% | 73.8 |
| `ALL_SUBJECTS_voc_sharp` | `bird` | 62 / 96 | 77.4% | 52.1% | 83.3% | 53.6 |
| `ALL_SUBJECTS_voc_sharp` | `car_bus_truck` | 196 / 314 | 81.1% | 57.0% | 92.3% | 68.3 |
| `ALL_SUBJECTS_voc_sharp` | `motorbike_bike` | 100 / 151 | 79.0% | 60.3% | 91.9% | 67.4 |
| `ALL_SUBJECTS_voc_sharp` | `airplane` | 55 / 76 | 80.0% | 59.2% | 90.0% | 66.1 |
| `ALL_SUBJECTS_voc_sharp` | `train` | 58 / 65 | 67.2% | 60.0% | 90.7% | 71.5 |
| `ALL_SUBJECTS_voc_defocus` | `car_bus_truck` | 196 / 314 | 75.0% | 51.3% | 90.4% | 58.1 |
| `ALL_SUBJECTS_voc_defocus` | `bird` | 62 / 96 | 67.7% | 45.8% | 81.5% | 50.3 |

## 交通工具与野生动物

同一 VOC 清晰条件下，火车召回率从通用包的 60.0% 提高到车辆包的 70.8%。鸟类的 100% 精确率仅适用于表中样本，结合召回率看仍有漏检。

| 模型 · 数据集 · 条件 | 类别 | 含目标图像 / 标注框 | 命中率 | 召回率 | 精确率 | mAP50 |
|---|---|---:|---:|---:|---:|---:|
| `VEHICLE_voc_sharp` | `car_bus_truck` | 196 / 314 | 89.3% | 70.1% | 92.8% | 72.9 |
| `VEHICLE_voc_sharp` | `motorbike_bike` | 100 / 151 | 86.0% | 72.2% | 95.6% | 74.3 |
| `VEHICLE_voc_sharp` | `airplane` | 55 / 76 | 81.8% | 64.5% | 94.2% | 73.1 |
| `VEHICLE_voc_sharp` | `train` | 58 / 65 | 77.6% | 70.8% | 88.5% | 75.6 |
| `WILDLIFE_voc_sharp` | `dog_mammal` | 223 / 322 | 80.3% | 67.1% | 98.6% | 77.5 |
| `WILDLIFE_voc_sharp` | `cat` | 80 / 87 | 80.0% | 78.2% | 94.4% | 84.1 |
| `WILDLIFE_voc_sharp` | `bird` | 62 / 96 | 77.4% | 52.1% | 100.0% | 75.0 |
| `WILDLIFE_coco_sharp` | `cat` | 52 / 58 | 84.6% | 81.0% | 94.0% | 80.7 |

## 文件检查与复核

五包的 `verified_binaries` 均记录 117 层、28 MiB 工作内存、`factory_o_sc_diffs=0` 和 `nan_count=0`。复核时先匹配文件摘要，再读取具体分组。例如在仓库根目录执行

```bash
python3 -c 'import json; d=json.load(open("docs/cdnn_v12_eval_merged.json")); print(d["evals"]["HUMAN_EYE_wider_sharp"]["groups"]["person_face_eye"])'
```
