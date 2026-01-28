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

LLM（大規模言語モデル）機能を使用する場合、Hailo Ollamaサーバーをインストールします。

詳細な手順は公式ドキュメントを参照してください:
[Raspberry Pi AI Documentation - LLM](https://www.raspberrypi.com/documentation/computers/ai.html#step1-llm)

#### Step 1. Hailo Ollama サーバーのインストール

Hailo Model Zoo GenAI Debian パッケージ（バージョン5.1.1）をダウンロードしてインストールします:

```bash
sudo dpkg -i hailo_gen_ai_model_zoo_5.1.1_arm64.deb
```

#### Step 2. Hailo Ollama サーバーの起動とLLMの実行

サーバーを起動してLLMを実行します:

```bash
# Hailo Ollamaサーバーを起動
hailo-ollama

# 別のターミナルで利用可能なLLMのリストを取得
curl --silent http://localhost:8000/hailo/v1/list

# モデルのダウンロード（例: qwen2:1.5b）
curl --silent http://localhost:8000/api/pull \
     -H 'Content-Type: application/json' \
     -d '{ "model": "qwen2:1.5b", "stream" : true }'

# LLMにクエリを送信
curl --silent http://localhost:8000/api/chat \
     -H 'Content-Type: application/json' \
     -d '{"model": "qwen2:1.5b", "messages": [{"role": "user", "content": "Translate to French: The cat is on the table."}]}'
```

### Dockerのインストール（Open WebUI用）

Open WebUIを使用する場合のみ必要です。詳細な手順は[Docker公式ドキュメント](https://docs.docker.com/engine/install/debian/)を参照してください。

```bash
# 既存のDockerパッケージを削除
sudo apt remove $(dpkg --get-selections docker.io docker-compose docker-doc podman-docker containerd runc | cut -f1)

# Dockerの公式GPGキーを追加
sudo apt update
sudo apt install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# リポジトリをAptソースに追加
sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/debian
Suites: $(. /etc/os-release && echo "$VERSION_CODENAME")
Components: stable
Signed-By: /etc/apt/keyrings/docker.asc
EOF

sudo apt update

# Dockerのインストールと起動
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo systemctl start docker

# Dockerグループの作成とユーザー追加
sudo groupadd docker
sudo usermod -aG docker $USER
newgrp docker

# 動作確認
docker run hello-world
```

### Open WebUIのインストール（ブラウザベースUI用）

Open WebUIをDockerで導入すると、ブラウザから`http://127.0.0.1:8080`でLLMにアクセスできます。

```bash
# Open WebUIイメージのダウンロード
docker pull ghcr.io/open-webui/open-webui:main

# hailo-ollamaが起動していることを確認してから、Open WebUIコンテナを起動
docker run -d -e OLLAMA_BASE_URL=http://127.0.0.1:8000 \
  -v open-webui:/app/backend/data \
  --name open-webui \
  --network=host \
  --restart always \
  ghcr.io/open-webui/open-webui:main

# コンテナの起動を監視（初期化に最大1分かかる）
docker logs open-webui -f
```

ブラウザで`http://127.0.0.1:8080`にアクセスして、チャットインターフェースを使用できます。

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
