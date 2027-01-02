[简体中文](README.md) · **English**

# LUMIX S5 AI AF Models

**Subject recognition models for the Panasonic LUMIX DC-S5 and DC-S5D**

[Download models v1.2.1](https://github.com/Lucas-Qh-Lai/lumix-s5-ai-af-models/releases/tag/v1.2.1)　·　[Companion firmware](https://github.com/Lucas-Qh-Lai/lumix-s5-all-in-one)　·　[Benchmarks](docs/EVALUATION_REPORT.en.md)　·　[Technical notes](docs/CEVA_XM4_CDNN_V3_REVERSE_ENGINEERING.en.md)　·　[Training and porting](docs/TRAINING_AND_PORTING_GUIDE.en.md)

Choose the subject you want to follow, whether it is a portrait sitter, a bird in flight or a race car. The model proposes boxes. The companion firmware filters them, switches targets and tracks the selection. **Skip the download for stock AF.** Stock firmware alone cannot load these files from the card.

> This guide covers model release **v1.2.1** and the bundled AF reference code. Check the main project for body, firmware and runtime compatibility. The published offline detection results do not measure camera frame rate, eye focus accuracy or tracking latency.

## Choose a file for your subject

| Subject | Mode | Path from card root |
|---|---|---|
| Stock recognition | 0 | No file required |
| Street scenes and mixed subjects | 1 | `S5_AF/ALL_SUBJECTS.BIN` |
| People, faces and eyes | 2 | `S5_AF/HUMAN_EYE.BIN` |
| Pets and birds | 3 Animals · 4 Birds | `S5_AF/WILDLIFE.BIN` |
| Motorsport, air shows and railways | 5 All vehicles · 6 Cars/buses · 7 Motorcycles/bicycles · 8 Aircraft · 9 Trains | `S5_AF/VEHICLE.BIN` |
| Small or distant subjects | 10 | `S5_AF/SMALL_EYE.BIN` |

For trains, download just `VEHICLE.BIN` and select mode 9. Switch to mode 8 for aircraft using the same file. Each file is 4 MiB, or 20 MiB for all five.

## Install and check the models

1. Get the desired `.BIN` files and `SHA256SUMS.txt` from **Assets** above. The source archives contain code and documentation only.
2. Check for 4,194,304 bytes per file. Run `shasum -a 256 VEHICLE.BIN` on macOS or `Get-FileHash .\VEHICLE.BIN -Algorithm SHA256` in Windows PowerShell. Substitute your filename and compare the digest with its entry in the manifest.
3. Create `S5_AF` at the card root, copy the files without renaming them and eject safely. Insert the card with the camera off. Power on and choose the subject in the Control Center focus menu.
4. Keep the lens, lighting and framing fixed. Record a baseline in mode 0 and repeat in the target mode. Check box placement in live view and focus separately in magnified playback.

**No visible change?** Check for nested folders, doubled extensions and older copies on a second card. Mode 2 can fall back to the small-target or general pack. If results look wrong, return to mode 0 and power off before checking the card.

## Reading the results

On 600 WIDER FACE images the portrait pack achieved a **74.7%** image hit rate versus **58.5%** for the general pack. Portrait box recall was only **19.2%**. Finding one face in a group photo can count as an image hit while missing other faces. See the [results by scene and metric definitions](docs/EVALUATION_REPORT.en.md).

![Offline detection examples for the stock and general models](docs/screenshots/cdnn_inference_eval.png)

## Quick start for developers and AI agents

Run from the repository root with Python 3. Exporting a sample specification requires neither weights nor PyTorch. The last command assumes you downloaded the release file into the current directory.

```bash
python3 tools/s5_cdnn_studio.py --help
python3 tools/s5_cdnn_studio.py generate-train-spec work/vehicle.json --pack vehicle
python3 tools/s5_cdnn_studio.py inspect VEHICLE.BIN
```

Review `arm_loader_valid`, classes and layer counts before proceeding. [The training guide](docs/TRAINING_AND_PORTING_GUIDE.en.md) lists required inputs, overwritten outputs and the three packs the current training script produces.

## License and provenance

Original code and documentation are licensed under [Apache License 2.0](LICENSE). Retain attribution and license notices. Panasonic firmware images are excluded. Datasets and third-party materials retain their own terms.
