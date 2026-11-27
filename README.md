# dsh-toolpacks

DSH Android 按需工具包。当前放 `ffmpeg` 与 `ocr`；`base-tools` 改为内置，`pdf`/`qpdf` 留给后续需要。

## ocr 2026-11-27-r2（当前）

- 文件：`ocr-2026-11-27-r2.tar.xz`
- 大小：46,658,756 B
- sha256：`6d6eec30edbd7a5792d347518ba2b080c0eb0952ccd51c0b56fedb4c04067f43`
- 安装后位置：`termux-pure/opt/ocr`；解压约 139 MiB
- 内容：PP-OCRv6 det/rec 模型、onnxruntime、numpy/scipy/Pillow、按 ELF 依赖闭包选出的 9 个 native libs
- 安装：

```bash
dsh-toolpack install ocr \
  --url https://github.com/nn3456/dsh-toolpacks/releases/download/ocr-2026-11-27-r2/ocr-2026-11-27-r2.tar.xz \
  --sha256 6d6eec30edbd7a5792d347518ba2b080c0eb0952ccd51c0b56fedb4c04067f43
```

本版按依赖闭包重建：不再复制旧快照的整个 `usr/lib`，只保留 `onnxruntime`、`numpy/scipy`、Pillow `_imaging` 实际 `DT_NEEDED` 的库；Pillow 的 AVIF/WebP/FreeType/CMS/Tk 可选扩展已移除，OCR 只保留 JPEG/PNG 与内存图像路径。基础快照已有的 `libc++_shared`、`libpython3.14`、protobuf/absl/re2、zlib 等不再重复打包。

## ocr 2026-11-27（旧版，保留给旧客户端）

- 文件：`ocr.tar.xz`
- 大小：72,588,532 B
- sha256：`3117037e0926ef65ed97b822668c361a3622e3cbd502c5fec109107d49f80861`
- 安装后位置：`termux-pure/opt/ocr`；解压约 260 MiB
- 内容：旧版全量包，含旧快照全部 358 个 native libs
- 旧版客户端仍按这个 URL/sha 校验，因此不要覆盖或删除 `ocr.tar.xz`；新客户端使用上面的 r2 文件。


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
