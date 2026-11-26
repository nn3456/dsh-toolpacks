# dsh-toolpacks

DSH Android 按需工具包。当前放 `ffmpeg` 与 `ocr`；`base-tools` 改为内置，`pdf`/`qpdf` 留给后续需要。

## ocr 2026-11-27

- 文件：`ocr.tar.xz`
- 大小：72,588,532 B
- sha256：`3117037e0926ef65ed97b822668c361a3622e3cbd502c5fec109107d49f80861`
- 安装后位置：`termux-pure/opt/ocr`；解压约 260 MiB
- 内容：PP-OCRv6 det/rec 模型、onnxruntime、numpy/scipy/Pillow、Termux native libs
- 安装：

```bash
dsh-toolpack install ocr \
  --url https://raw.githubusercontent.com/nn3456/dsh-toolpacks/main/ocr.tar.xz \
  --sha256 3117037e0926ef65ed97b822668c361a3622e3cbd502c5fec109107d49f80861
```

`dsh-ocr` 插件首次调用 `ocr_image` / `ocr_pdf` 会自动执行上面这条安装命令，不需要手动装。

## ffmpeg 9.1

- 文件：`ffmpeg.tar.xz`
- 大小：89,602,136 B
- sha256：`526a9280a701de93ca4c4492a036e0ab41078d8b745094f88581b6bf25d772ed`
- 安装：

```bash
dsh-toolpack install ffmpeg \
  --url https://raw.githubusercontent.com/nn3456/dsh-toolpacks/main/ffmpeg.tar.xz \
  --sha256 526a9280a701de93ca4c4492a036e0ab41078d8b745094f88581b6bf25d772ed
```

这是按需安装，不进 APK。解压约 405 MiB。

## 许可

FFmpeg 以 GPLv3 发布。二进制来源为 Termux `ffmpeg` 9.1 包；许可证与源码说明见 [LICENSE-NOTICE.md](LICENSE-NOTICE.md)。

OCR 包内 PP-OCRv6 模型来自 PaddleOCR（Apache-2.0）；onnxruntime（MIT）、numpy（BSD-3-Clause）、scipy（BSD-3-Clause）、Pillow（HPND）；其余 Termux 库保留各自许可证。
