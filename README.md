# PP-OCRv6 CoreML Models

为 [VibeType](https://github.com/rowan719/VibeType) 的本地 OCR 功能提供的 PP-OCRv6 模型，已转换为 Apple CoreML（`.mlpackage`）格式。包含 tiny / small / medium 三种规模，每种含检测（det）+ 识别（rec）两个模型，以及各自配套的字符字典。

应用通过 `src-tauri/src/ocr/download.rs` 在运行时按需从本仓库 `main` 分支拉取，**文件命名必须与该文件中的 URL 规则严格一致，否则下载会 404**。

## 文件清单

| 文件 | 说明 |
|------|------|
| `ppocr-v6-{variant}-det.mlpackage.zip` | 文本检测模型（DB），动态输入尺寸 |
| `ppocr-v6-{variant}-rec.mlpackage.zip` | 文本识别模型（CTC），固定输入 `1×3×48×1600` |
| `ppocr-v6-{variant}-keys.txt` | 字符字典，**每种规模不同** |

`{variant}` ∈ `{tiny, small, medium}`。

## 下载地址规则

应用拼接的 URL 形如（`download.rs` 中的 `BASE_URL` + 文件名）：

```
https://github.com/rowan719/PP-OCRv6-models/raw/main/ppocr-v6-{variant}-det.mlpackage.zip
https://github.com/rowan719/PP-OCRv6-models/raw/main/ppocr-v6-{variant}-rec.mlpackage.zip
https://github.com/rowan719/PP-OCRv6-models/raw/main/ppocr-v6-{variant}-keys.txt
```

下载后 zip 解压为 `det.mlpackage` / `rec.mlpackage`，字典存为本地 `ppocr_keys.txt`。

> 改动本仓库文件名时，必须同步修改 `download.rs` 的 `model_files()`，反之亦然。

## 模型规格

rec 模型输出维度 = 字典字符数 + 2（CTC blank + space）。Swift 端解码逻辑为
`dictionary = [""] + keys + [" "]`，因此字典行数必须精确等于「输出词表 − 2」。

| 规模 | det 大小 | rec 大小 | rec 输出 shape | 字典字符数 |
|------|---------|---------|----------------|-----------|
| tiny | ~0.8 MB | ~2.0 MB | `[1, 200, 6906]` | 6904 |
| small | ~3.6 MB | ~9.0 MB | `[1, 200, 18710]` | 18708 |
| medium | ~14 MB | ~31 MB | `[1, 200, 18710]` | 18708 |

- tiny 使用独立的小字典（6904 字）；small 与 medium **共用同一份大字典**（18708 字）。
- 字典提取自各 rec 模型 `inference.yml` 的 `PostProcess.character_dict`，并非 PaddleOCR 通用的 `ppocr_keys_v1.txt`。

## 来源与转换

- ONNX 原始模型：HuggingFace `PaddlePaddle/PP-OCRv6_{variant}_{det,rec}_onnx`
- 下载脚本：VibeType 仓库 `scripts/download-ppocr-models.py`
- 转换脚本：VibeType 仓库 `scripts/convert-ppocr-to-coreml.py`（ONNX → PyTorch → CoreML）

```bash
python scripts/download-ppocr-models.py --variant all
python scripts/convert-ppocr-to-coreml.py --variant tiny   --pack
python scripts/convert-ppocr-to-coreml.py --variant small  --pack
python scripts/convert-ppocr-to-coreml.py --variant medium --pack
```
