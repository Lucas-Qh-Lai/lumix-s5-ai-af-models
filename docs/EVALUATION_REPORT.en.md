[简体中文](EVALUATION_REPORT.md) · **English**　·　[README](../README.en.md)

# Offline subject recognition benchmarks

[Source JSON](cdnn_v12_eval_merged.json) · [Model release](https://github.com/Lucas-Qh-Lai/lumix-s5-ai-af-models/releases/tag/v1.2.1) · [Technical notes](CEVA_XM4_CDNN_V3_REVERSE_ENGINEERING.en.md)

The snapshot is labeled **1.2**. All five SHA-256 values match their **v1.2.1** release counterparts. Tables below quote existing results. The record says `hardware_tested=false` and contains no camera frame rate, motor response or final focus measurements.

## How to compare

- There are 31 runs at score threshold 0.5, with 1,000 images per VOC or COCO run and 600 per WIDER FACE run. Conditions on the same dataset do not count as independent samples.
- Hit rate measures success per image, recall covers annotated boxes and precision concerns predicted boxes. The mAP50 field and scale follow the JSON. The snapshot lacks a complete evaluator and sample manifest, limiting split verification and comparisons to external benchmarks.
- The first two columns map to keys in `evals` and `groups`. Match dataset, condition and group before comparing. Animal group definitions vary by pack.

## Portraits and small targets

WIDER FACE contains 6,638 annotated boxes here. The portrait pack gains 9.0 percentage points of recall over the general pack at a cost of 4.6 points of precision. This group cannot isolate pupil localization error.

| Pack · dataset · condition | Group | Positive images / GT boxes | Hit rate | Recall | Precision | mAP50 |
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

## General pack and simulated defocus

| Pack · dataset · condition | Group | Positive images / GT boxes | Hit rate | Recall | Precision | mAP50 |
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

## Vehicles and wildlife

On sharp VOC images, train recall rises from 60.0% with the general pack to 70.8% with the vehicle pack. The 100% bird precision applies only to this sample. Recall shows that some birds were missed.

| Pack · dataset · condition | Group | Positive images / GT boxes | Hit rate | Recall | Precision | mAP50 |
|---|---|---:|---:|---:|---:|---:|
| `VEHICLE_voc_sharp` | `car_bus_truck` | 196 / 314 | 89.3% | 70.1% | 92.8% | 72.9 |
| `VEHICLE_voc_sharp` | `motorbike_bike` | 100 / 151 | 86.0% | 72.2% | 95.6% | 74.3 |
| `VEHICLE_voc_sharp` | `airplane` | 55 / 76 | 81.8% | 64.5% | 94.2% | 73.1 |
| `VEHICLE_voc_sharp` | `train` | 58 / 65 | 77.6% | 70.8% | 88.5% | 75.6 |
| `WILDLIFE_voc_sharp` | `dog_mammal` | 223 / 322 | 80.3% | 67.1% | 98.6% | 77.5 |
| `WILDLIFE_voc_sharp` | `cat` | 80 / 87 | 80.0% | 78.2% | 94.4% | 84.1 |
| `WILDLIFE_voc_sharp` | `bird` | 62 / 96 | 77.4% | 52.1% | 100.0% | 75.0 |
| `WILDLIFE_coco_sharp` | `cat` | 52 / 58 | 84.6% | 81.0% | 94.0% | 80.7 |

## File checks and audit trail

All five `verified_binaries` entries report 117 layers, 28 MiB scratch, `factory_o_sc_diffs=0` and `nan_count=0`. Match the digest before looking up a group. Run this example from the repository root.

```bash
python3 -c 'import json; d=json.load(open("docs/cdnn_v12_eval_merged.json")); print(d["evals"]["HUMAN_EYE_wider_sharp"]["groups"]["person_face_eye"])'
```
