# dsh-toolpacks

DSH Android 按需工具包。当前只放 `ffmpeg`；`base-tools` 改为内置，`pdf`/`qpdf` 留给后续 OCR 插件。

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
