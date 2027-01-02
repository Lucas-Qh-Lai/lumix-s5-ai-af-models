**简体中文** · [English](CEVA_XM4_CDNN_V3_REVERSE_ENGINEERING.en.md)　·　[README](../README.md)

# CEVA-XM4 CDNN v3 · 从模型文件到取景框

以初代 DC-S5（MC801，FW V2.90）为分析基线。下文区分发布文件的实测字段、Python 工具的实现假设和 ARM 参考代码的行为。其他机身与固件需单独验证。

## 1. 文件头与加载条件

五个 v1.2.1 文件均为 4,194,304 字节。 [`parse_cdnn`](../tools/s5_cdnn_studio.py) 按小端读取整数。表中偏移从文件开头计算。

| 偏移 | 字段 | v1.2.1 |
|---|---|---|
| `0x00` | Magic | `CDNN` |
| `0x04` / `0x08` | 封装版本 / 头长度 | `0x801F` / 256 B |
| `0x0C` | 工作内存请求 | `0x01C00000` (28 MiB) |
| `0x10` | 前景类别数，低 16 位 | 6 |
| `0x20` | 含背景的 ASCII 名称 | 7 × 32 B |
| `0x100` / `0x104` | CDNN / DSP | 3 / XM4 |
| `0x114` / `0x118` | 图 / 权重字节数 | 34,736 / 3,356,320 |

工具的 `arm_loader_valid` 只判断魔数、工作内存不超过 `0x01D08000`、类别数为 2 或 6。参考加载器还区分六类主模型与两类 SNG 通道。五个包都走主通道，不能拿来替换 SNG。核验发布文件仍需比对长度和 SHA-256。

## 2. 六个前景槽位如何复用

下表来自发布文件的 `classes` 和首个 Proposal 的 `scales`。槽 0 为背景，槽 1、2 分别为 `person`、`person_face`。槽名可能合并多个训练标签。配置示例 `PACK_SCHEMAS` 与发布头存在差异，例如通用包槽 3。

| 文件名 | 3 | 4 | 5 | 6 | Scales |
|---|---|---|---|---|---|
| `ALL_SUBJECTS` | animal_vehicle | animal_head | bird_plane | bird_nose | 3.0, 6.0, 9.0, 16.0, 32.0 |
| `HUMAN_EYE` | person_head | tight_eye | profile_face | small_eye | 1.6, 3.2, 6.0, 11.0, 22.0 |
| `SMALL_EYE` | mammal | animal_head | bird | bird_eye | 1.5, 3.0, 6.0, 10.0, 18.0 |
| `WILDLIFE` | dog | cat | bird | wildlife_head | 3.0, 6.0, 9.0, 16.0, 32.0 |
| `VEHICLE` | car_bus | motorbike | airplane | train | 3.0, 6.0, 9.0, 16.0, 32.0 |

工具将输入固定描述为单通道亮度 1 × 256 × 384。117 层 PVANET-lite 的共享特征在 L078 拼为 544 × 16 × 24。颈部经 `uconv332` 和多分支 RPN 生成 448 × 16 × 24 特征。每个网格位置有 5 个宽高比 × 5 个尺度，每个分类头处理 9,600 个候选。六个二分类头各输出 50 个通道，框回归头共享 100 个通道。

## 3. 权重打包与回读

[train_s5_cdnn_models.py](../tools/train_s5_cdnn_models.py) 将卷积核按输出通道展平，行宽为 `L`，补零后行数为 `d0`。按下式选择权重和偏置步长，使两者都有量化余量。

```python
w_sc = max(w_max / 30000, b_max / (2e9 * max(in_scale, 1e-12)), 1e-6)
b_sc = in_scale * w_sc
packed = w_pad.reshape(d0 // 4, 4, L // 4, 4).transpose(0, 2, 1, 3)
```

量化权重限制在 ±32767，按 4 × 4 块以小端 INT16 写出。偏置以小端 INT32 连续写两份。先检查 `w_bytes`、`b_bytes`，再回读比较分类和回归输出。Studio 的 `verify-roundtrip` 只重写 Proposal 参数。v4 的 `verify_v4_bitexact_roundtrip` 另用随机输入检查两种输出最大绝对差均小于 0.05。两项检查均无法证明 DSP 实机逐位一致。

## 4. 从候选框到跟踪

以下行为来自 [p_af_reference.c](../firmware/p_af_reference.c)，实际机内行为以所装插件为准。

1. **选择文件** — `k_subj_pack_idx` 选包，`k_subj_slot_mask` 选类。先查 A 再查 B。模式 2 找不到头部有效的人像包时，依次尝试 SMALL_EYE、ALL_SUBJECTS，并将替代包限制在槽 1、2。SD 加载失败则调用原厂加载函数。
2. **筛选** — 40 条 16 字节记录分为 4 组，每组 10 条。过滤类别、置信度与几何异常后，若第 3 组候选中心不在第 2 组的保留框内，可提升到第 2 组。这样火车等独立主体也能参与选择。
3. **锁定与触控** — 参考实现默认进入/保持阈值为 0.45/0.33，可由 AFTUNE 调整。触摸候选框可指定主体，点在框外则可通过 `af_auto_extent_from_tap` 在亮度平面估计区域并跟踪。短时遮挡时保留跟踪状态。取景框经 `S5AfLiveBus` 传递，显示框本身不代表镜头已合焦。

[训练与移植](TRAINING_AND_PORTING_GUIDE.md) · [离线评测](EVALUATION_REPORT.md)
