# SViewer

English | [简体中文](./README.zh-CN.md) | [日本語](./README.ja.md)

A lightweight, local-first desktop viewer for images, archives, PSD, and PDF files on **Windows (x64)** and **Linux (x86-64)**. All rendering, archive parsing, and OCR run locally with no accounts, telemetry, or cloud uploads.

> **Note**: This repository hosts official release packages and documentation only. Source code is not published here.

## Download (v2.6.2)

- **Windows (Recommended)**: Install via [**Microsoft Store**](https://apps.microsoft.com/detail/9MZT4RTVF8C9) for automatic updates and Store package signing.
- **Linux / Windows Offline**: Download directly below or browse all releases on the [Releases page](https://github.com/1548san/SViewer/releases/latest).

| Platform | Package / Channel | Download | Installation |
| :--- | :--- | :--- | :--- |
| **Windows (Recommended)** | Microsoft Store | [Microsoft Store](https://apps.microsoft.com/detail/9MZT4RTVF8C9) | Install from Store; updates automatically |
| **Windows (Offline)** | `S_VIEWER_Setup_2.6.2.exe` | [Download `.exe`](https://github.com/1548san/SViewer/releases/download/v2.6.2/S_VIEWER_Setup_2.6.2.exe) | Run the setup wizard |
| **Linux (Ubuntu / Debian x86-64)** | `sviewer_2.6.2-linux.1_amd64.deb` | [Download `.deb`](https://github.com/1548san/SViewer/releases/download/v2.6.2/sviewer_2.6.2-linux.1_amd64.deb) | `sudo apt install ./sviewer_2.6.2-linux.1_amd64.deb` |
| **Linux (Portable x86-64)** | `SViewer-2.6.2-linux.1-x86_64.tar.gz` | [Download `.tar.gz`](https://github.com/1548san/SViewer/releases/download/v2.6.2/SViewer-2.6.2-linux.1-x86_64.tar.gz) | `tar -xzf SViewer-2.6.2-linux.1-x86_64.tar.gz && ./SViewer/SViewer` |
| **Checksums** | `SHA256SUMS.txt` | [Download SHA-256](https://github.com/1548san/SViewer/releases/download/v2.6.2/SHA256SUMS.txt) | Verify package integrity (`sha256sum -c`) |

## Features

### Image & Format Support

Fast folder browsing with smooth zoom and low memory footprint. Supports **JPG / JPEG, PNG, BMP, animated GIF, TIFF, WebP, TGA / TAG, PSD (composite), and PDF**.

![Image Gallery](screenshots/01-Gallery.png)

### Direct Archive Preview

Drop **ZIP, 7z, TAR, TAR.GZ, TAR.BZ2, or TAR.XZ** archives into the window to browse contained images and PDFs in natural sort order without extracting. Adjacent archives are automatically skipped during regular folder navigation.

![Archive Preview](screenshots/02-Archive.png)

### Offline OCR Text Extraction

Local optical character recognition directly on displayed images: press and drag to select and copy text from photos or screenshots without external services (on Linux, requires local `tesseract-ocr` and language data).

![Offline OCR](screenshots/03-OCR.png)

### PDF Reader

Supports document outline (table of contents) navigation, thumbnail strip fallback when no outline is present, and crisp viewport-based re-rendering when zoomed in.

![PDF Reader](screenshots/04-PDF.png)

### Artist Reference Mode & Animation Timer

Designed for illustration and animation workflows: always-on-top window mode, wheel zoom, free rotation, horizontal/vertical flip, right-click marquee zoom, region capture, a built-in **24 fps animation timer** (6 seconds per sheet), and three themes (Dark, Light, and *Suzu Mie* / 鈴 美映).

![Reference Mode](screenshots/05-Reference.png)

### Local Work-Time Tracking

Tracks active session time locally with daily breakdowns. Automatically pauses after 1 minute of inactivity or when the window is minimized; all data stays on the local device.

![Work-Time Tracking](screenshots/06-WorkTime.png)

### Native Linux Desktop Support (x86-64)

Self-contained native Linux ELF build bundling the .NET runtime and Noto Sans / Noto Sans SC / Noto Sans JP fonts (no Wine required). Features feature-parity layout with Windows, hardware-accelerated gesture zoom and touch navigation, touch-friendly toolbar behavior, and interactive region screenshot capture on Wayland via `xdg-desktop-portal`.

![Linux Desktop](screenshots/07-Linux.png)

## Linux Notes

- **Software rendering fallback**: If a GPU driver exhibits rendering glitches, launch with:
  ```bash
  SVIEWER_SOFTWARE=1 sviewer          # .deb package
  SVIEWER_SOFTWARE=1 ./SViewer        # portable archive
  ```
- **Offline OCR support**: Install Tesseract and the desired language packs:
  ```bash
  sudo apt install tesseract-ocr tesseract-ocr-eng tesseract-ocr-chi-sim tesseract-ocr-jpn
  ```

## License

Copyright © 2026 Suzukaze. All rights reserved.
Third-party component notices and license texts are bundled inside each release package.
