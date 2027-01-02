**简体中文** · [English](README.en.md)

# LUMIX S5 AI AF Models

**松下 LUMIX DC-S5 / DC-S5D 主体识别模型**

[下载模型 v1.2.1](https://github.com/Lucas-Qh-Lai/lumix-s5-ai-af-models/releases/tag/v1.2.1)　·　[配套固件](https://github.com/Lucas-Qh-Lai/lumix-s5-all-in-one)　·　[评测报告](docs/EVALUATION_REPORT.md)　·　[技术细节](docs/CEVA_XM4_CDNN_V3_REVERSE_ENGINEERING.md)　·　[训练与移植](docs/TRAINING_AND_PORTING_GUIDE.md)

拍人像、飞鸟或赛车时，先在机内选定想跟随的主体。模型负责在画面中找出候选框，配套固件负责筛选、切换和跟踪。**只用原厂对焦可以跳过下载。** 仅把模型复制到卡上，原厂固件无法调用这些文件。

> 本页按模型发布版 **v1.2.1** 和仓库内的 AF 参考实现说明。先在主库确认机型、固件和运行文件兼容性。公开数据来自离线检测评测，不能据此推断机内帧率、眼部合焦率或跟焦延迟。

## 按拍摄题材选文件

| 拍摄题材 | 机内模式 | 卡根目录下的路径 |
|---|---|---|
| 原厂主体识别 | 0 | 无需文件 |
| 街拍、多人和混合场景 | 1 | `S5_AF/ALL_SUBJECTS.BIN` |
| 人像、人脸与眼部 | 2 | `S5_AF/HUMAN_EYE.BIN` |
| 宠物与鸟类 | 3 动物 · 4 鸟类 | `S5_AF/WILDLIFE.BIN` |
| 赛道、航展与铁路 | 5 全部交通工具 · 6 汽车/巴士 · 7 摩托车/自行车 · 8 飞机 · 9 火车 | `S5_AF/VEHICLE.BIN` |
| 远处的小主体 | 10 | `S5_AF/SMALL_EYE.BIN` |

例如，拍火车只需下载 `VEHICLE.BIN`，选模式 9。换拍飞机时切到模式 8，沿用同一文件。每个文件 4 MiB，五个合计 20 MiB。

## 摄影师安装与检查

1. 从上方下载页的 **Assets** 取所需的 `.BIN` 和 `SHA256SUMS.txt`。源码压缩包只含代码和资料。
2. 核对文件大小为 4,194,304 字节。macOS 可运行 `shasum -a 256 VEHICLE.BIN`，Windows PowerShell 可运行 `Get-FileHash .\VEHICLE.BIN -Algorithm SHA256`。将文件名换成所选模型，逐项比对清单。
3. 在存储卡根目录创建 `S5_AF`，保留原文件名复制进去，安全弹出。关机插卡，开机后在控制中心的对焦菜单选择对应主体。
4. 固定镜头、光线和构图，先用模式 0 拍一组，再切换目标模式。分别检查识别框是否跟对主体、回放放大后焦点是否清晰。

**选了模式却看不出变化？** 先排查双层目录、重复扩展名和两张卡上的同名旧文件。模式 2 缺少有效人像包时可能改用小目标包或通用包。出现异常先切回模式 0，关机后再检查卡。

## 如何读评测

在 WIDER FACE 的 600 张图上，人像包的图像命中率为 **74.7%**，通用包为 **58.5%**。但人像包的目标框召回率只有 **19.2%**。一张合照中检出一张脸就可能算图像命中，其他人仍可能漏检。详见 [分场景数据与指标说明](docs/EVALUATION_REPORT.md)。

![原厂模型与通用模型的离线检测示例](docs/screenshots/cdnn_inference_eval.png)

## 开发者与 AI Agent 快速开始

在仓库根目录用 Python 3 运行。导出配置示例无需下载权重或安装 PyTorch。最后一条命令假设已将对应发布文件放在当前目录。

```bash
python3 tools/s5_cdnn_studio.py --help
python3 tools/s5_cdnn_studio.py generate-train-spec work/vehicle.json --pack vehicle
python3 tools/s5_cdnn_studio.py inspect VEHICLE.BIN
```

检查 `arm_loader_valid`、类别和层数后再继续。 [训练指南](docs/TRAINING_AND_PORTING_GUIDE.md) 列出所需输入、会覆盖的输出，以及当前脚本能生成的三种模型。

## 许可与来源

本项目的原创代码与文档采用 [Apache License 2.0](LICENSE)。请保留作者与许可声明。仓库不附带松下原厂固件镜像。数据集和第三方材料各自适用原许可。
