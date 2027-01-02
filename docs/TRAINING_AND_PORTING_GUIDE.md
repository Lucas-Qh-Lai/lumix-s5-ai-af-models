**简体中文** · [English](TRAINING_AND_PORTING_GUIDE.en.md)　·　[README](../README.md)

# 训练、量化与移植指南

先确定目标。核验现成模型只需 Python 3。训练需要自备原厂基准和数据集。当前 v4 入口训练通用、交通、野生动物三个包，无法单靠这条命令复现 v1.2.1 五个发布文件及其评测结果。

## 1. 创建独立工作副本

以下为 macOS / Linux 命令。开发者和自动化 Agent 都应先在新目录运行，避免覆盖已有输出。

```bash
git clone https://github.com/Lucas-Qh-Lai/lumix-s5-ai-af-models.git
cd lumix-s5-ai-af-models
python3 -m venv .venv
.venv/bin/python tools/s5_cdnn_studio.py generate-train-spec work/vehicle.json --pack vehicle
```

该 JSON 是示例配方。v4 的 `main()` 直接使用 Python 中的类别规则和训练参数，不读取此文件。仅检查发布包时，按 [README](../README.md) 完成校验即可。

## 2. 检查输入

将有权使用的 DC-S5 V2.90 六类基准文件放在 `work/s5_v29_cdnn/43_hm_d_nw.bin`。不要提交原厂文件。

```bash
stock=work/s5_v29_cdnn/43_hm_d_nw.bin
.venv/bin/python tools/s5_cdnn_studio.py inspect "$stock"
.venv/bin/python tools/s5_cdnn_studio.py verify-roundtrip "$stock"
```

预期 4,194,304 字节、6 类、117/117 层、`byte_diffs=0`。若不符，先复核输入版本和 [封装字段](CEVA_XM4_CDNN_V3_REVERSE_ENGINEERING.md)。

数据根目录为 `work/cdnn_dataset.nosync/`。按 [`load_dataset_records`](../tools/train_s5_cdnn_models.py) 实际读取的路径准备数据。

| 相对路径 | 用途与注意事项 |
|---|---|
| `VOCdevkit/VOC2007/{JPEGImages,Annotations}` | 准备图像与 XML。解析后的记录按索引每十条取一条验证，其余训练。 |
| `VOCdevkit/VOC2012`, `coco2017`, `CUB_200_2011`, `oxford_pet`, `fgvc-aircraft-2013b` | 可选训练来源。COCO val2017 在这里会进入训练，另做评测时要检查样本重叠。 |
| `coco128/images/train2017`, `coco128/labels/train2017`, `coco-pose/labels/train2017` | COCO128 与姿态评测。核对图像和同名标签，缺样本时不要报告该项成绩。 |

可选的 [fast_fetch_datasets.py](../tools/fast_fetch_datasets.py) 只覆盖部分来源，不会补齐 VOC、COCO128 和姿态标签。脚本会清理部分已有压缩包并解压下载内容，运行前检查来源、授权和目录，完成后核对样本数。

## 3. 运行训练并验收

先备份同名文件。 [train_s5_cdnn_v4.py](../tools/train_s5_cdnn_v4.py) 优先使用 MPS，否则使用 CPU。入口未自动选择 CUDA。

```bash
.venv/bin/python -m pip install torch numpy pillow
.venv/bin/python -u tools/train_s5_cdnn_v4.py
for pack in ALL_SUBJECTS VEHICLE WILDLIFE; do
  .venv/bin/python tools/s5_cdnn_studio.py inspect "work/s5_v29_cdnn/$pack.BIN"
done
```

- `work/s5_v29_cdnn/` — 三份模型。回读检查头部、槽名、层数和 Proposal，再记录各自的 SHA-256。
- `reports/cdnn_training_eval.json` — 本次训练报告。记录设备、数据拆分、清晰和模拟失焦结果，单独保留 [v1.2 评测快照](EVALUATION_REPORT.md)。
- `docs/screenshots/cdnn_inference_eval.png` — 会覆盖仓库中的示例图。检查工作区差异，避免误提交。

## 4. 新增类别与跨机型检查

先以车辆包为例，沿着 `veh_rules`、打包类名、`eval_groups_veh` 和 ARM 掩码核对同一个槽位。槽 6 为火车，模式 9 使用 `0x20`。替换类别时同步修改标注映射、训练规则、评测分组和显示名称，并用原类别负样本检查误检。只改文件头不会训练出新类别。

迁移时先离线核对目标机的输入尺寸、图结构、工作内存、Proposal 偏移、检测记录布局与回退路径。Studio 的输入尺寸和若干偏移是 S5 常量。任一条件未经核实，都应停在离线阶段。
