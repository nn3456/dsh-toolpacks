# FFmpeg / OCR source and build provenance

`ocr-2026-11-27-r2.tar.xz` is the trimmed repack: Python 3.14 scientific stack + PP-OCRv6 det/rec models, with native libs selected by ELF `DT_NEEDED` closure against the shipped base snapshot. Only `_imaging` from Pillow is kept (JPEG/PNG/in-memory path); AVIF/WebP/FreeType/CMS/Tk optional extensions are excluded. No model or Python package source was modified; `ppocr.py` only changed its model directory to `DSH_OCR_MODEL_DIR` with a payload-local fallback. `ocr.tar.xz` is the earlier full-snapshot repack retained for clients pinned to its sha256.

- PP-OCRv6 models: PaddleOCR (Apache-2.0), https://github.com/PaddlePaddle/PaddleOCR
- onnxruntime: https://github.com/microsoft/onnxruntime (MIT)
- numpy: https://numpy.org (BSD-3-Clause)
- scipy: https://scipy.org (BSD-3-Clause)
- Pillow: https://python-pillow.org (HPND)
- native libs: Termux packages, https://github.com/termux/termux-packages

`ffmpeg.tar.xz` is a repack of the Termux `ffmpeg` 9.1 Android/arm64 package closure. No FFmpeg source was modified.

- FFmpeg release source: https://ffmpeg.org/releases/ffmpeg-9.1.tar.xz
- Termux build recipe: https://github.com/termux/termux-packages/tree/master/packages/ffmpeg
- Termux package index used: https://packages.termux.dev/apt/termux-main/dists/stable/main/binary-aarch64/Packages

Build configuration reported by the binary:

```text
--arch=aarch64 --as=aarch64-linux-android-clang --cc=aarch64-linux-android-clang
--cxx=aarch64-linux-android-clang++ --nm=llvm-nm --ar=llvm-ar --ranlib=llvm-ranlib
--pkg-config=/home/builder/.termux-build/_cache/android-r30-api-24-v0/bin/pkg-config
--strip=llvm-strip --cross-prefix=aarch64-linux-android-
--disable-indevs --disable-outdevs --enable-indev=lavfi --enable-indev=xcbgrab
--disable-static --disable-symver --enable-cross-compile --enable-gpl
--enable-version3 --enable-jni --enable-lcms2 --enable-libaom --enable-libass
--enable-libbluray --enable-libbs2b --enable-libdav1d --enable-libdvdnav
--enable-libdvdread --enable-libfontconfig --enable-libfreetype
--enable-libfribidi --enable-libgme --enable-libharfbuzz --enable-libjxl
--enable-libmysofa --enable-libmp3lame --enable-libopencore-amrnb
--enable-libopencore-amrwb --enable-libopenmpt --enable-libopus
--enable-libplacebo --enable-librav1e --enable-librubberband --enable-libsoxr
--enable-libsrt --enable-libssh --enable-libsvtav1 --enable-libtheora
--enable-libv4l2 --enable-libvidstab --enable-libvmaf --enable-libvo-amrwbenc
--enable-libvorbis --enable-libvpx --enable-libwebp --enable-libx264
--enable-libx265 --enable-libxcb --enable-libxcb-shm --enable-libxcb-xfixes
--enable-libxcb-shape --enable-libxml2 --enable-libxvid --enable-libzimg
--enable-libzmq --enable-mediacodec --enable-opencl --enable-openssl
--enable-shared --prefix=/data/data/com.termux/files/usr --target-os=android
--extra-libs='-landroid-glob -landroid-shmem' --enable-vulkan --enable-neon
--disable-libfdk-aac
```
