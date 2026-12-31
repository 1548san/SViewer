# SViewer

[English](./README.md) | 简体中文 | [日本語](./README.ja.md)

轻量、本地优先的桌面图像与文档浏览器，支持 **Windows (x64)** 与 **Linux (x86-64)**。所有图像渲染、压缩包解析与文字识别均在本地离线完成，无账号系统、无遥测上报、无云端上传。

> **说明**：本仓库仅用于官方发行版安装包与文档发布，**不包含源代码**。

## 下载（v2.6.2）

- **Windows（推荐）**：优先通过 [**Microsoft Store**](https://apps.microsoft.com/detail/9MZT4RTVF8C9) 安装，支持自动更新与商店签名校验。
- **Linux / Windows 离线包**：可通过下表直接下载，或在 [Releases 页面](https://github.com/1548san/SViewer/releases/latest) 查看历史版本。

| 平台 | 分发渠道 / 文件 | 下载链接 | 安装 / 运行方式 |
| :--- | :--- | :--- | :--- |
| **Windows（推荐）** | Microsoft Store | [Microsoft Store](https://apps.microsoft.com/detail/9MZT4RTVF8C9) | 在商店内安装并自动接收更新 |
| **Windows（离线安装）** | `S_VIEWER_Setup_2.6.2.exe` | [下载 `.exe`](https://github.com/1548san/SViewer/releases/download/v2.6.2/S_VIEWER_Setup_2.6.2.exe) | 运行安装向导 |
| **Linux (Ubuntu / Debian x86-64)** | `sviewer_2.6.2-linux.1_amd64.deb` | [下载 `.deb`](https://github.com/1548san/SViewer/releases/download/v2.6.2/sviewer_2.6.2-linux.1_amd64.deb) | `sudo apt install ./sviewer_2.6.2-linux.1_amd64.deb` |
| **Linux (通用免安装 x86-64)** | `SViewer-2.6.2-linux.1-x86_64.tar.gz` | [下载 `.tar.gz`](https://github.com/1548san/SViewer/releases/download/v2.6.2/SViewer-2.6.2-linux.1-x86_64.tar.gz) | `tar -xzf SViewer-2.6.2-linux.1-x86_64.tar.gz && ./SViewer/SViewer` |
| **完整性校验** | `SHA256SUMS.txt` | [下载 SHA-256](https://github.com/1548san/SViewer/releases/download/v2.6.2/SHA256SUMS.txt) | 使用 `sha256sum -c` 核验文件完整性 |

## 主要功能

### 图像浏览与格式支持

针对快速启动与低内存占用优化，支持整个目录连续浏览与平滑缩放。兼容 **JPG / JPEG、PNG、BMP、动图 GIF、TIFF、WebP、TGA / TAG、PSD 合成图以及 PDF**。

![图像浏览](screenshots/01-Gallery.png)

### 压缩包直读

将 **ZIP、7z、TAR、TAR.GZ、TAR.BZ2、TAR.XZ** 拖入窗口即可免解压按自然排序直接浏览其中的图片与 PDF；在常规目录翻页时自动跳过相邻压缩包。

![压缩包直读](screenshots/02-Archive.png)

### 本地 OCR 文字识别

内置离线文字识别能力，长按并拖动即可框选提取图片或截图中的文字，全程不依赖网络服务（Linux 平台需安装本机 `tesseract-ocr` 及对应语言包）。

![本地 OCR](screenshots/03-OCR.png)

### PDF 文档阅读

支持文档目录（Outline）跳转；无目录文档自动提供分页缩略图导航，放大浏览时按当前视口动态高清重渲染。

![PDF 阅读](screenshots/04-PDF.png)

### 绘画参考模式与动画计时

面向绘画与动画创作流程：支持窗口置顶、滚轮缩放、自由旋转、水平/垂直翻转、右键框选放大与区域截图，内置 **24 fps 动画计时器**（6 秒一页），提供深色、浅色与「鈴 美映」三套界面主题。

![绘画参考模式](screenshots/05-Reference.png)

### 本地工作时间统计

自动记录活跃使用时长并按日汇总统计，无输入满 1 分钟或窗口最小化时自动暂停计时；所有统计记录仅存储于本机。

![工作时间统计](screenshots/06-WorkTime.png)

### 原生 Linux 桌面支持（x86-64）

原生 Linux ELF 独立构建，随包内置 .NET 运行时与 Noto Sans / Noto Sans SC / Noto Sans JP 字体，无需 Wine。主界面与设置项与 Windows 版保持一致，支持硬件加速手势缩放与触控翻页、触控屏工具栏防误隐藏，以及 Wayland 下基于 `xdg-desktop-portal` 的交互式区域截屏。

![Linux 桌面版](screenshots/07-Linux.png)

## Linux 平台说明

- **软件渲染回退**：如在个别显卡驱动下遇到画面异常，可通过环境变量回退至软件渲染：
  ```bash
  SVIEWER_SOFTWARE=1 sviewer          # .deb 安装版
  SVIEWER_SOFTWARE=1 ./SViewer        # tar.gz 免安装版
  ```
- **启用本地 OCR**：安装 Tesseract 与所需语言包即可：
  ```bash
  sudo apt install tesseract-ocr tesseract-ocr-chi-sim tesseract-ocr-jpn tesseract-ocr-eng
  ```

## 许可与声明

Copyright © 2026 Suzukaze. All rights reserved.
第三方组件声明与完整许可文本已随各平台发行包一同分发。
