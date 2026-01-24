# Software Installation

Raspberry Pi AI HAT+ 2を使用するためのソフトウェア環境構築手順です。

## システム要件

- Raspberry Pi 5
- Raspberry Pi OS Trixie (Debian 13, 64-bit) **必須**
- ファームウェア: 2023年12月以降のバージョン

## 基本セットアップ

### 1. システムの更新

まず、システムを最新の状態に更新します。

```bash
sudo apt update
sudo apt full-upgrade
```

### 2. Hailoソフトウェアスタックのインストール

Hailo関連のすべてのソフトウェアをインストールします。

**重要**: AI HAT+ 2（Hailo-10H）の場合、`hailo-h10-all`を使用します。

```bash
sudo apt install dkms
sudo apt install hailo-h10-all
```

このコマンドで以下がインストールされます:
- HailoRT (ランタイム環境)
- PyHailoRT (Python API)
- GStreamer統合
- 事前学習済みモデル
- サンプルアプリケーション

### 3. 再起動

インストール後、システムを再起動します。

```bash
sudo reboot
```

### 4. デバイス認識の確認

再起動後、AI HAT+ 2が正しく認識されているか確認します。

```bash
hailortcli fw-control identify
```

正常に動作している場合、Hailo-10Hのデバイス情報（ファームウェアバージョン、シリアル番号など）が表示されます。

## 動作確認

### カメラを使った物体検出デモ

Raspberry Piカメラを接続している場合、以下のコマンドで物体検出のデモを試せます。

```bash
rpicam-hello -t 0 --post-process-file /usr/share/hailo-models/object_detection.json
```

これでリアルタイムの物体検出が動作すれば、基本的なセットアップは完了です。

## 追加コンポーネント（オプション）

### hailo-ollamaのインストール（LLM機能用）

LLM（大規模言語モデル）機能を使用する場合は、Hailo Developer Zone（要登録）からhailo-ollamaをダウンロードしてインストールします。

1. [Hailo Developer Zone](https://hailo.ai/developer-zone/)にアクセスして登録
2. hailo-ollamaをダウンロード
3. インストール手順に従ってセットアップ

### Open WebUIのインストール（ブラウザベースUI用）

Open WebUIをDockerで導入すると、ブラウザから`http://localhost:8080`でLLMにアクセスできます。

```bash
# Dockerのインストール（必要な場合）
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh

# Open WebUIの起動
docker run -d -p 8080:8080 --name open-webui ghcr.io/open-webui/open-webui:main
```

## 開発環境のセットアップ

### Python環境

```bash
# 必要なPythonパッケージのインストール
pip3 install numpy opencv-python pillow
```

### GStreamerプラグイン

GStreamerを使用したカスタムパイプラインを構築する場合:

```bash
sudo apt install gstreamer1.0-tools gstreamer1.0-plugins-base \
  gstreamer1.0-plugins-good gstreamer1.0-plugins-bad
```

## hailo-appsサブモジュールの追加

このPlaygroundプロジェクトでhailo-appsを使用するには、サブモジュールとして追加します。

```bash
cd /path/to/rpi-aihat-plus2-playground
git submodule add https://github.com/hailo-ai/hailo-apps.git
git submodule update --init --recursive
```

詳細は[Hailo Apps](Hailo-Apps)ページを参照してください。

## 環境変数の設定（オプション）

必要に応じて、以下の環境変数を設定します。

```bash
# ~/.bashrcまたは~/.zshrcに追加
export HAILO_INSTALL_PATH=/opt/hailo
export PATH=$PATH:$HAILO_INSTALL_PATH/bin
```

## ソフトウェアスタックの概要

### HailoRT
Raspberry Pi 5上で動作するランタイム環境。Python API（PyHailoRT）とC/C++ APIを提供します。

### Hailo Dataflow Compiler (DFC)
モデルの変換・最適化・量子化・コンパイルを行うツール。**注意: DFCはx86_64 Linux（Ubuntu 20.04/22.04）でのみ動作**し、Raspberry Pi上では実行できません。

### Hailo Model Zoo
事前学習済みモデルが用意されています:
- ビジョン系: YOLO各バージョン、ResNet、MobileNet、ViTなど
- GenAI系: Qwen2、Llama3.2、DeepSeek、Whisperなど

## トラブルシューティング

### `hailo-all`パッケージが見つからない場合

Raspberry Pi OS Trixie (Debian 13, 64-bit)を使用していることを確認してください。

```bash
cat /etc/os-release
```

### デバイスが認識されない場合

1. ハードウェアが正しく取り付けられているか確認（[Hardware Setup](Hardware-Setup)参照）
2. ファームウェアが最新か確認: `sudo rpi-eeprom-update`
3. 再起動: `sudo reboot`

### 権限エラーが発生する場合

ユーザーを`video`グループに追加します。

```bash
sudo usermod -a -G video $USER
```

ログアウトして再ログインするか、システムを再起動します。

## 次のステップ

ソフトウェアのインストールが完了したら、以下に進みます:
- [Hailo Apps](Hailo-Apps) - hailo-appsの主要なアプリケーションを試す
- [Experiments](Experiments) - 実験を開始する
- [AI HAT+ 2 Overview](AI-HAT-Plus2-Overview) - AI HAT+ 2の詳細な技術仕様を確認する
