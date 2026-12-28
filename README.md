# SViewer

[中文](#简介) | [English](#overview)

**SViewer** 是一款轻量、本地优先的桌面看图与文档浏览工具，现已支持 **Windows (x64)** 与 **Linux (x86-64)**。所有图片、文档和压缩包均在本地离线处理，无账号体系、无云端上传、无广告追踪。

> **说明**：本仓库仅用于官方安装包的公开发布与产品说明，**不包含源代码**（闭源软件，保留所有权利）。

---

## 立即下载（v2.6.0）

- **Windows 用户（推荐）**：请优先前往 [**Microsoft Store 微软商店下载 SViewer**](https://apps.microsoft.com/detail/9MZT4RTVF8C9)，支持商店自动更新与官方签名验证。
- **Linux 用户 / Windows 离线安装**：可前往 [Releases 页面](https://github.com/1548san/SViewer/releases/latest) 或点击下方直链下载：

| 平台 | 推荐渠道 / 文件 | 直接链接 | 安装 / 运行方式 |
| --- | --- | --- | --- |
| **Windows（推荐）** | **Microsoft Store 微软商店** | [**前往微软商店下载**](https://apps.microsoft.com/detail/9MZT4RTVF8C9) | 在商店点击「获取」，自动接收后续更新 |
| **Windows（离线 EXE）** | `S_VIEWER_Setup_2.6.0.exe` | [下载 Windows 安装包](https://github.com/1548san/SViewer/releases/download/v2.6.0/S_VIEWER_Setup_2.6.0.exe) | 双击运行安装向导（不方便使用微软商店时选用） |
| **Linux (Ubuntu / Debian x86-64)** | `sviewer_2.6.0-linux.2_amd64.deb` | [下载 Linux `.deb` 安装包](https://github.com/1548san/SViewer/releases/download/v2.6.0/sviewer_2.6.0-linux.2_amd64.deb) | `sudo apt install ./sviewer_2.6.0-linux.2_amd64.deb` |
| **Linux (通用 x86-64 免安装版)** | `SViewer-2.6.0-linux.2-x86_64.tar.gz` | [下载 Linux 免安装版](https://github.com/1548san/SViewer/releases/download/v2.6.0/SViewer-2.6.0-linux.2-x86_64.tar.gz) | `tar -xzf SViewer-2.6.0-linux.2-x86_64.tar.gz && ./SViewer/SViewer` |
| **校验文件** | `SHA256SUMS.txt` | [下载 SHA-256 校验文件](https://github.com/1548san/SViewer/releases/download/v2.6.0/SHA256SUMS.txt) | 核对安装包完整性 |

---

## 简介

### 软件截图与功能展示

#### 1. 照片与插画 · 拖进来就能看
浏览整个文件夹，放大每个细节。支持 JPG / JPEG、PNG、BMP、动图 GIF、TIFF、WebP、TGA / TAG、PSD 合成图以及 PDF。

![照片与插画](screenshots/01-Gallery.png)

#### 2. 压缩包预览 · 无需解压直接看
将 ZIP、7z、TAR、TAR.GZ、TAR.BZ2、TAR.XZ 拖入窗口即可按自然顺序直接预览其中的图片和 PDF；普通浏览文件夹时自动跳过相邻压缩包。

![压缩包预览](screenshots/02-Archive.png)

#### 3. 本地文字识别 · 图里的字选中就能复制
完全在本地识别图片中的文字，长按并拖动即可框选复制，截图里的文字也能直接提取（Linux 端需本机安装 `tesseract-ocr` 及对应语言包）。

![文字识别](screenshots/03-OCR.png)

#### 4. PDF 阅读 · 翻到你要的那一页
支持通过文档目录跳转章节；无目录时使用分页缩略图快速定位，放大后按视口高清重渲染。

![PDF 阅读](screenshots/04-PDF.png)

#### 5. 绘画参考 · 参考图始终在眼前
支持窗口置顶、滚轮缩放、自由旋转、水平/垂直翻转、右键框选放大、区域截图，并内置 24fps 动画计时器（6 秒一页），提供深色、浅色与「鈴 美映」三套主题。

![绘画参考](screenshots/05-Reference.png)

#### 6. 工作时间统计 · 记录每周投入
自动记录本地工作时间并按天统计，1 分钟无输入或窗口最小化时自动暂停，记录仅保存在本机。

![工作时间统计](screenshots/06-WorkTime.png)

#### 7. 原生 Linux 桌面版（Ubuntu / Debian x86-64）
原生 Linux ELF 启动，随包内置 .NET 运行时与 Noto Sans / Noto Sans SC / Noto Sans JP 字体，无需 Wine；主窗口与设置布局对齐 Windows 原版，支持硬件加速平滑手势缩放、触摸屏优先防自动隐藏栏，以及 Wayland 下通过 `xdg-desktop-portal` 授权后带手柄的框选截屏。

![Linux 桌面版](screenshots/07-Linux.png)

### Linux 端补充说明

- 若个别显卡驱动出现渲染异常，可使用 `SVIEWER_SOFTWARE=1 sviewer`（安装版）或 `SVIEWER_SOFTWARE=1 ./SViewer`（免安装版）回退至软件渲染。
- 如需在 Linux 端使用本地 OCR 选字，可安装 Tesseract 与语言包：
  ```bash
  sudo apt install tesseract-ocr tesseract-ocr-chi-sim tesseract-ocr-jpn tesseract-ocr-eng
  ```

---

## Overview

**SViewer** is a lightweight, local-first desktop viewer for images, archives, PSD, and PDF files on **Windows (x64)** and **Linux (x86-64)**. All files are processed locally with no account system, no ads, and no cloud uploads.

> **Notice**: This repository is for official binary distribution and release notes only. **Source code is not included** (All Rights Reserved).

- **Windows (Recommended)**: Download from [**Microsoft Store**](https://apps.microsoft.com/detail/9MZT4RTVF8C9) for automatic updates and Store signing.
- **Windows (Offline Installer)**: Download [`S_VIEWER_Setup_2.6.0.exe`](https://github.com/1548san/SViewer/releases/download/v2.6.0/S_VIEWER_Setup_2.6.0.exe) and run the installer.
- **Linux (Ubuntu / Debian x86-64)**: Download [`sviewer_2.6.0-linux.2_amd64.deb`](https://github.com/1548san/SViewer/releases/download/v2.6.0/sviewer_2.6.0-linux.2_amd64.deb) and install with `sudo apt install ./sviewer_2.6.0-linux.2_amd64.deb`.
- **Linux (Portable x86-64)**: Download [`SViewer-2.6.0-linux.2-x86_64.tar.gz`](https://github.com/1548san/SViewer/releases/download/v2.6.0/SViewer-2.6.0-linux.2-x86_64.tar.gz), extract, and run `./SViewer/SViewer`.

---

## License

Copyright © 2026 Suzukaze. All rights reserved.
Third-party component notices and license texts are bundled inside each release package.
