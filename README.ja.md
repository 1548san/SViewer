# SViewer

[English](./README.md) | [简体中文](./README.zh-CN.md) | 日本語

**Windows (x64)** および **Linux (x86-64)** 向けの軽量・ローカル完結型デスクトップ画像／ドキュメントビューアです。描画・アーカイブ展開・OCR はすべてローカルでオフライン実行され、アカウント登録・テレメトリ・クラウド送信は一切行いません。

> **注意**：本リポジトリは公式リリースバイナリおよびドキュメントの配布専用です。**ソースコードは含まれません**。

## ダウンロード（v2.6.2）

- **Windows（推奨）**：自動更新とストア署名に対応した [**Microsoft Store**](https://apps.microsoft.com/detail/9MZT4RTVF8C9) からの導入を推奨します。
- **Linux / Windows オフライン版**：下表の直リンクまたは [Releases ページ](https://github.com/1548san/SViewer/releases/latest) から取得できます。

| プラットフォーム | 配布形式 / チャネル | ダウンロード | インストール / 実行方法 |
| :--- | :--- | :--- | :--- |
| **Windows（推奨）** | Microsoft Store | [Microsoft Store](https://apps.microsoft.com/detail/9MZT4RTVF8C9) | ストアから導入（自動更新対応） |
| **Windows（オフライン）** | `S_VIEWER_Setup_2.6.2.exe` | [`.exe` をダウンロード](https://github.com/1548san/SViewer/releases/download/v2.6.2/S_VIEWER_Setup_2.6.2.exe) | インストーラーを実行 |
| **Linux (Ubuntu / Debian x86-64)** | `sviewer_2.6.2-linux.1_amd64.deb` | [`.deb` をダウンロード](https://github.com/1548san/SViewer/releases/download/v2.6.2/sviewer_2.6.2-linux.1_amd64.deb) | `sudo apt install ./sviewer_2.6.2-linux.1_amd64.deb` |
| **Linux (ポータブル x86-64)** | `SViewer-2.6.2-linux.1-x86_64.tar.gz` | [`.tar.gz` をダウンロード](https://github.com/1548san/SViewer/releases/download/v2.6.2/SViewer-2.6.2-linux.1-x86_64.tar.gz) | `tar -xzf SViewer-2.6.2-linux.1-x86_64.tar.gz && ./SViewer/SViewer` |
| **チェックサム** | `SHA256SUMS.txt` | [SHA-256 をダウンロード](https://github.com/1548san/SViewer/releases/download/v2.6.2/SHA256SUMS.txt) | `sha256sum -c` で整合性を検証 |

## 主な機能

### 画像閲覧・対応フォーマット

高速な起動と省メモリ動作を重視し、フォルダ内の連続閲覧や滑らかなズームに対応しています。**JPG / JPEG、PNG、BMP、アニメーション GIF、TIFF、WebP、TGA / TAG、PSD（合成画像）、および PDF** をサポートします。

![画像閲覧](screenshots/01-Gallery.png)

### アーカイブ直接プレビュー

**ZIP、7z、TAR、TAR.GZ、TAR.BZ2、TAR.XZ** をウィンドウへドラッグ＆ドロップすると、解凍せずに内部の画像・PDF を自然順で直接閲覧できます。通常フォルダ閲覧時は隣接するアーカイブファイルを自動でスキップします。

![アーカイブプレビュー](screenshots/02-Archive.png)

### オフライン OCR テキスト認識

表示中の画像に対してローカルで文字認識を実行し、長押しドラッグによる範囲選択でテキストをコピーできます（Linux 版ではローカルの `tesseract-ocr` および言語パックが必要です）。

![オフライン OCR](screenshots/03-OCR.png)

### PDF リーダー

文書アウトライン（目次）による章移動に対応。目次を持たない PDF ではページサムネイルから素早く移動でき、拡大時は表示領域に合わせて高解像度で再レンダリングします。

![PDF リーダー](screenshots/04-PDF.png)

### 描画リファレンスモード・アニメーションタイマー

イラストや作画資料の閲覧向けに、最前面固定、ホイール拡大縮小、自由回転、左右／上下反転、右ドラッグ範囲拡大、領域スクリーンショットを搭載しています。**24 fps アニメーションタイマー**（1 枚 6 秒）および 3 種類のテーマ（ダーク、ライト、「鈴 美映」）を備えています。

![リファレンスモード](screenshots/05-Reference.png)

### ローカル作業時間トラッキング

アクティブな作業時間をローカルで自動記録し、日別に集計します。1 分間の無操作またはウィンドウ最小化時に自動一時停止し、記録はすべてローカル端末内にのみ保存されます。

![作業時間統計](screenshots/06-WorkTime.png)

### ネイティブ Linux デスクトップ対応（x86-64）

.NET ランタイムおよび Noto Sans / Noto Sans SC / Noto Sans JP フォントを同梱したネイティブ Linux ELF ビルドです（Wine 不要）。Windows 版と統一された UI・設定構成に加え、ハードウェアアクセラレーションによるジェスチャズーム、タッチ操作に配慮したツールバー制御、および Wayland 環境での `xdg-desktop-portal` 連携による範囲スクリーンショットに対応しています。

![Linux デスクトップ版](screenshots/07-Linux.png)

## Linux 版に関する補足

- **ソフトウェアレンダリングへのフォールバック**：一部の GPU ドライバで描画不具合が生じる場合は、環境変数を指定して起動できます：
  ```bash
  SVIEWER_SOFTWARE=1 sviewer          # .deb 版
  SVIEWER_SOFTWARE=1 ./SViewer        # tar.gz ポータブル版
  ```
- **ローカル OCR の有効化**：Tesseract 本体と必要な言語データをインストールしてください：
  ```bash
  sudo apt install tesseract-ocr tesseract-ocr-jpn tesseract-ocr-eng tesseract-ocr-chi-sim
  ```

## ライセンス

Copyright © 2026 Suzukaze. All rights reserved.
サードパーティ製コンポーネントの帰属表記およびライセンス本文は各リリースパッケージ内に同梱されています。
