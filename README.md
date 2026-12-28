# SViewer

[中文](#简介) | [English](#overview)

---

## 简介

**SViewer** 是一款轻量、本地优先的桌面看图与文档浏览工具，支持 **Windows** 与 **Linux (x86-64)** 平台。所有图片、文档和压缩包均在本地离线处理，无账号体系、无云端上传、无广告追踪。

> **说明**：本仓库仅用于官方安装包的公开发布与版本说明，**不包含源代码**（闭源软件，保留所有权利）。

### 下载

请前往 [Releases 页面](https://github.com/1548san/SViewer/releases/latest) 下载最新版本安装包：

- **Windows (x64)**：`S_VIEWER_Setup_2.6.0.exe` — 双击运行安装向导即可完成安装。
- **Linux (Ubuntu / Debian x86-64 安装包)**：`sviewer_2.6.0-linux.2_amd64.deb`
  ```bash
  sudo apt install ./sviewer_2.6.0-linux.2_amd64.deb
  ```
- **Linux (通用 x86-64 免安装版)**：`SViewer-2.6.0-linux.2-x86_64.tar.gz`
  ```bash
  tar -xzf SViewer-2.6.0-linux.2-x86_64.tar.gz
  ./SViewer/SViewer
  ```

### 主要功能

- **多格式本地浏览**：支持 JPG / JPEG、PNG、BMP、GIF（动图自动播放）、TIFF、WebP、TGA / TAG（线稿放大保持锐利像素边缘）、PSD 合成图以及 PDF（支持目录书签、分页缩略图与局部高清重渲染）。
- **压缩包直读**：显式打开或拖入 ZIP、7z、TAR、TAR.GZ、TAR.BZ2、TAR.XZ 时可直接按自然顺序浏览其中的图片与 PDF，无需解压到文件夹；普通浏览文件夹时自动跳过相邻压缩包。
- **高效看图与触屏操作**：支持滚轮缩放、左键拖动、按住 `R` 旋转、右键框选局部放大、水平/垂直翻转、全屏（`F11`）、窗口置顶、自定义工具栏按钮顺序；支持触控双指缩放与旋转、左右滑动切图。
- **屏幕截图**：一键框选屏幕区域并在独立窗口中查看，支持另存为 PNG、JPEG、BMP 或 TIFF。
- **本地 OCR 选字**：完全在本地识别图片中的文字，支持直接框选并 `Ctrl+C` 复制（Linux 端需本机安装 `tesseract-ocr` 及对应语言包）。
- **创作辅助工具**：内置 24fps 动画计时器（6 秒一页）与本地工作时间统计；支持深色、浅色与「鈴 美映」三套主题，提供简体中文、日本語与 English 界面。

### Linux 端补充说明

- 原生 Linux x86-64 ELF 程序，随包内置 .NET 运行时与 Noto Sans / Noto Sans SC / Noto Sans JP 字体，无需 Wine，也无需另装 .NET。
- 默认优先使用硬件加速渲染；若个别显卡驱动出现显示异常，可使用 `SVIEWER_SOFTWARE=1 sviewer`（或 `./SViewer`）回退至软件渲染。
- Wayland 环境下截屏通过系统桌面门户（`xdg-desktop-portal`）申请授权后进行框选。
- 如需在 Linux 端使用 OCR 选字功能，可安装本地 Tesseract：
  ```bash
  sudo apt install tesseract-ocr tesseract-ocr-chi-sim tesseract-ocr-jpn tesseract-ocr-eng
  ```

---

## Overview

**SViewer** is a lightweight, local-first desktop viewer for images, archives, PSD, and PDF files on **Windows** and **Linux (x86-64)**. All files are processed locally on your device with no accounts, no cloud uploads, and no telemetry.

> **Notice**: This repository is for official binary releases and release notes only. **Source code is not included** (All Rights Reserved).

### Downloads

Download the latest installers from the [Releases page](https://github.com/1548san/SViewer/releases/latest):

- **Windows (x64)**: `S_VIEWER_Setup_2.6.0.exe` — Run the installer directly.
- **Linux (Ubuntu / Debian x86-64 `.deb`)**: `sviewer_2.6.0-linux.2_amd64.deb`
  ```bash
  sudo apt install ./sviewer_2.6.0-linux.2_amd64.deb
  ```
- **Linux (Portable x86-64 `.tar.gz`)**: `SViewer-2.6.0-linux.2-x86_64.tar.gz`
  ```bash
  tar -xzf SViewer-2.6.0-linux.2-x86_64.tar.gz
  ./SViewer/SViewer
  ```

### Highlights

- **Wide format support**: JPG, PNG, BMP, animated GIF, TIFF, WebP, TGA/TAG (crisp pixel edges when zoomed), PSD composite preview, and PDF (with outline/thumbnails and high-DPI viewport rendering).
- **Direct archive viewing**: Open or drag in ZIP, 7z, TAR, TAR.GZ, TAR.BZ2, and TAR.XZ archives to view images and PDFs in natural filename order without extracting.
- **Smooth viewing & touch controls**: Zoom, pan, rotate (`R` + drag), right-click region zoom, horizontal/vertical flip, fullscreen (`F11`), always-on-top, customizable toolbar order, and multi-touch pinch zoom/rotate.
- **Screen capture & local OCR**: Capture screen regions into standalone viewer windows, and select/copy recognized text locally (Linux OCR requires `tesseract-ocr` and language packs).
- **Built-in artist tools**: 24fps animation timer, local work-time tracker, three themes (Dark, Light, Suzu Mie), and Chinese / Japanese / English UI.

---

## License

Copyright © 2026 Suzukaze. All rights reserved.
Third-party component notices and licenses are bundled inside each release package.
