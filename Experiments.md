# Experiments

このページでは、Raspberry Pi AI HAT+ 2を使った実験の記録を時系列で管理します。

## 実験ログのフォーマット

各実験は以下のフォーマットで記録します:

```markdown
### [YYYY-MM-DD] 実験タイトル

**目的**: 何を試すか

**環境**:
- ハードウェア: Raspberry Pi 5 + AI HAT+ 2
- OS: Raspberry Pi OS Trixie
- 使用モデル:
- 使用アプリケーション:

**手順**:
1. ステップ1
2. ステップ2
3. ...

**結果**:
- パフォーマンス: XX FPS、レイテンシ XX ms
- 観察事項:

**問題点・改善点**:
- 問題1
- 改善案1

**スクリーンショット・ログ**:
![説明](../assets/screenshot.png)
```

---

## 実験履歴

### [2026-01-24] ハードウェアセットアップ開始

**目的**: AI HAT+ 2のハードウェア取り付けと初期起動

**環境**:
- ハードウェア: Raspberry Pi 5 + AI HAT+ 2
- OS: Raspberry Pi OS Trixie (Debian 13, 64-bit)
- セットアップツール: Raspberry Pi Imager

**手順**:
1. Raspberry Pi ImagerでOSをSDカードに書き込み
   - 新しいImagerでは事前設定が充実している
   - Wi-Fiスポットの情報を事前設定可能
   - Raspberry Pi Connectの設定も事前に可能
2. SDカードをRaspberry Piに挿入
3. AI HAT+ 2を取り付け
4. 電源投入

**結果**:
- セットアップ状況: 初期起動成功
- Wi-Fi接続: 成功（事前設定により自動接続）
- Raspberry Pi Connect: いきなりリモートで画面接続できた
- キーボードやディスプレイ不要: ブラウザからリモート接続のみで完結

**観察事項**:
- Raspberry Pi Imagerの進化により、セットアップが大幅に簡素化された
- 以前は必要だったSDカード内の設定ファイル（`wpa_supplicant.conf`など）の手動編集が不要に
- Raspberry Pi Connectにより、キーボードやモニターを接続せずにセットアップ可能
- ブラウザにつなげる端末があれば、完全にリモートで作業できる

![リモートデスクトップ](image.png)

**参考資料**:
- [Raspberry Pi AI HAT+ Documentation](https://www.raspberrypi.com/documentation/accessories/ai-hat-plus.html) - 組み立て図と詳細な手順が掲載されている

---

### [2026-01-24] ソフトウェアインストール

**目的**: Hailo関連ソフトウェアのインストール

**環境**:
- ハードウェア: Raspberry Pi 5 + AI HAT+ 2
- OS: Raspberry Pi OS Trixie (Debian 13, 64-bit)

**手順**:
1. sudoのパスワード設定を修正
   - `sudo apt update`実行時にパスワード要求されなかった
   - `010_pi-nopasswd`の記述を修正
2. 公式ドキュメントに従いソフトウェアをインストール
   ```bash
   sudo apt install dkms
   sudo apt install hailo-h10-all
   ```

**結果**:
- dkmsインストール: 成功
- hailo-h10-allインストール: 成功
- ファームウェアバージョン確認: ファームウェアのバージョンなどが正常に表示された

**次のステップ**:
- Raspberry Pi Cameraを探して接続し、サンプルアプリケーションを試す予定
- カメラを使った物体検出デモなどを実行可能

**注意点**:
- AI HAT+ 2（Hailo-10H）の場合、`hailo-all`ではなく`hailo-h10-all`を使用する

**参考資料**:
- [Raspberry Pi AI Documentation](https://www.raspberrypi.com/documentation/computers/ai.html) - 公式インストール手順と詳細情報

---

### [2026-01-25] Qwen2:1.5b LLMの実行

**目的**: AI HAT+ 2でローカルLLM（Qwen2:1.5b）を動かす

**環境**:
- ハードウェア: Raspberry Pi 5 + AI HAT+ 2
- OS: Raspberry Pi OS Trixie (Debian 13, 64-bit)
- 使用モデル: Qwen2:1.5b
- バックエンド: hailo-ollama

**手順**:
1. Hailo Ollama サーバーのインストール（[Software Installation](Software-Installation)参照）
2. hailo-ollamaサーバーを起動
3. Qwen2:1.5bモデルをダウンロード
4. LLMとの対話を実施

**結果**:
- モデルのダウンロード: 成功
- LLMの起動: 成功
- 応答速度: 快適
- 回答品質: 1.5bモデル相応で、簡単な質疑応答ができる程度

**観察事項**:
- AI HAT+ 2の8GB専用メモリにより、Raspberry Pi本体のRAMを消費せずにLLMを実行できた
- レスポンスは体感的に快適で、エッジデバイスでのLLM実行としては十分実用的
- 1.5Bパラメータという制約上、複雑な推論や専門的な質問への回答は限定的
- オフラインで動作する小規模LLMとしては有用

**用途の評価**:
- ✅ 簡単な質疑応答
- ✅ 基本的な翻訳
- ✅ シンプルなテキスト生成
- ⚠️ 複雑な推論や専門知識が必要なタスク（制約あり）

**参考資料**:
- [Raspberry Pi AI Documentation - LLM](https://www.raspberrypi.com/documentation/computers/ai.html#step1-llm)

---

### [2026-01-25] Open WebUIの導入とブラウザ経由でのLLMアクセス

**目的**: Open WebUIを使ってブラウザからLLMに快適にアクセスする

**環境**:
- ハードウェア: Raspberry Pi 5 + AI HAT+ 2
- OS: Raspberry Pi OS Trixie (Debian 13, 64-bit)
- 使用モデル: Qwen2:1.5b
- バックエンド: hailo-ollama
- フロントエンド: Open WebUI (Docker)

**手順**:
1. Dockerのインストール（[Software Installation](Software-Installation)参照）
2. Open WebUIイメージのダウンロード
3. hailo-ollamaバックエンドと連携してOpen WebUIコンテナを起動
4. ブラウザから`http://127.0.0.1:8080`にアクセス
5. 同じローカルネットワーク上のMacBookからもアクセス

**結果**:
- Open WebUIのインストール: 成功
- LLMとのブラウザ経由での対話: 成功
- 操作性: curlコマンドよりも快適
- ネットワークアクセス: 同じローカルネットワーク内の他デバイス（MacBook）からもアクセス可能

**観察事項**:
- Open WebUIはChatGPTライクなUIで、curlコマンドよりも格段に使いやすい
- 会話履歴の管理、複数モデルの切り替えなど、UIを通じた操作が直感的
- Raspberry Pi上で動作するLLMに、ネットワーク内の他のデバイスからブラウザでアクセスできるため、実用性が高い
- Dockerコンテナとして動作するため、セットアップも比較的簡単

**利点**:
- ✅ ChatGPTライクな使いやすいUI
- ✅ 会話履歴の保存と管理
- ✅ ローカルネットワーク内の他デバイスからアクセス可能
- ✅ 複数モデルの簡単な切り替え
- ✅ curlコマンドより快適な操作性

**参考資料**:
- [Raspberry Pi AI Documentation - Open WebUI](https://www.raspberrypi.com/documentation/computers/ai.html#step1-llm)
- [Open WebUI GitHub](https://github.com/open-webui/open-webui)

---

### [2026-01-27] Raspberry Pi Cameraとカメラ物体検出デモの実行

**目的**: Raspberry Pi Cameraを使ったリアルタイム物体検出を試す

**環境**:
- ハードウェア: Raspberry Pi 5 + AI HAT+ 2
- カメラ: Raspberry Pi Camera (OV5647)
- OS: Raspberry Pi OS Trixie (Debian 13, 64-bit)
- 使用モデル: YOLOv8m (Hailo-10H用)

**手順**:
1. Raspberry Pi Cameraを接続
2. `rpicam-hello`でカメラ動作確認
3. YOLOv6での物体検出を試みる（エラー発生）
4. YOLOv8での物体検出に切り替え

**結果**:
- カメラ認識: 成功
- YOLOv6での物体検出: 失敗（HEFファイルなし）
- YOLOv8での物体検出: **成功**
- パフォーマンス: 30 FPS で安定動作

![alt text](image-3.png)

**トラブルシューティング**:

**問題1: YOLOv6で「Unable to use a suitable HEF file」エラー**
```bash
rpicam-hello -t 0 --post-process-file /usr/share/rpi-camera-assets/hailo_yolov6_inference.json
# エラー: Unable to use a suitable HEF file. HailoRT not ready!
```

**原因**:
- YOLOv6のJSON設定ファイルにHailo-10H用の設定がない
- `/usr/share/hailo-models/`に`yolov6n_h10.hef`が存在しない（Hailo-8/8L用のみ）
- AI HAT+ 2（Hailo-10H）では使用不可

**解決策**:
YOLOv8に切り替え:
```bash
rpicam-hello -t 0 --post-process-file /usr/share/rpi-camera-assets/hailo_yolov8_inference.json
```

**観察事項**:
- YOLOv8m（`yolov8m_h10.hef`）はHailo-10H用のモデルが正しく提供されている
- 30 FPSで安定して物体検出が動作
- リアルタイムで検出結果がカメラ映像にオーバーレイ表示される
- CPUをほとんど使わず、AI HAT+ 2のアクセラレータで処理されている

**利用可能なHailo-10H用モデル**:
確認したところ、以下のモデルが使用可能:
- `yolov8m_h10.hef` - YOLOv8m 物体検出 ✅
- `yolov8m_pose_h10.hef` - YOLOv8m 姿勢推定
- `yolov8s_pose_h10.hef` - YOLOv8s 姿勢推定
- `yolov11m_h10.hef` - YOLOv11m 物体検出
- `yolov5n_seg_h10.hef` - YOLOv5n セグメンテーション
- `resnet_v1_50_h10.hef` - ResNet 画像分類

**推奨コマンド**:
```bash
# YOLOv8で物体検出（推奨）
rpicam-hello -t 0 --post-process-file /usr/share/rpi-camera-assets/hailo_yolov8_inference.json

# YOLOv8で姿勢推定
rpicam-hello -t 0 --post-process-file /usr/share/rpi-camera-assets/hailo_yolov8_pose.json
```

**参考資料**:
- [Raspberry Pi AI Documentation](https://www.raspberrypi.com/documentation/computers/ai.html)

---

### [YYYY-MM-DD] hailo-appsサブモジュールの追加

**目的**: hailo-appsをサブモジュールとして追加し、リポジトリ構成を整える

**手順**:
1. `git submodule add https://github.com/hailo-ai/hailo-apps.git`
2. `git submodule update --init --recursive`
3. hailo-appsの内容を確認

**結果**:
- サブモジュール追加: (成功/失敗)
- 含まれているアプリケーション:

**問題点・改善点**:
- (記入してください)

---

### [YYYY-MM-DD] 物体検出デモの実行

**目的**: Raspberry Piカメラを使った基本的な物体検出を試す

**環境**:
- カメラ: Raspberry Pi Camera Module X
- 使用モデル: (モデル名)

**手順**:
1. カメラを接続
2. `rpicam-hello -t 0 --post-process-file /usr/share/hailo-models/object_detection.json`を実行

**結果**:
- 動作状況: (成功/失敗)
- パフォーマンス: XX FPS
- 検出精度:

**問題点・改善点**:
- (記入してください)

---

### [YYYY-MM-DD] hailo-apps: (アプリケーション名)

**目的**: hailo-appsの(アプリケーション名)を実行

**環境**:
- 使用アプリケーション: hailo-apps/(ディレクトリ名)
- 使用モデル:

**手順**:
1. (記入してください)

**結果**:
- パフォーマンス:
- 観察事項:

**問題点・改善点**:
- (記入してください)

---

## パフォーマンスベンチマーク

実験結果から得られたパフォーマンスデータをまとめます。

| 日付 | タスク | モデル | FPS | レイテンシ | 備考 |
|------|--------|--------|-----|-----------|------|
| YYYY-MM-DD | 物体検出 | YOLOv8 | XX | XX ms | |
| YYYY-MM-DD | 画像分類 | ResNet50 | XX | XX ms | |
| YYYY-MM-DD | 姿勢推定 | HigherHRNet | XX | XX ms | |

## 学んだこと・Tips

実験を通じて得られた知見やTipsを記録します。

### セットアップの効率化

- **Raspberry Pi Imagerの事前設定機能を活用する**: 最新のImagerでは、Wi-Fi情報やRaspberry Pi Connectの設定を書き込み時に設定できる。これにより、SDカード内の設定ファイルを手動で編集する必要がなくなった
- **Raspberry Pi Connectでヘッドレスセットアップ**: キーボードやディスプレイを接続せずに、ブラウザからリモートで完全にセットアップ可能。物理的な周辺機器が不要になり、作業環境の制約が大幅に減った
- **Open WebUIでLLMアクセスを快適に**: curlコマンドよりもOpen WebUIを使う方が圧倒的に快適。ローカルネットワーク内の他デバイスからもアクセスできるため、実用性が高い

### パフォーマンス最適化

- (記入してください)

### トラブルシューティング

- **sudoのパスワード設定**: 初期セットアップ後、`sudo`コマンド実行時にパスワードが要求されない場合は、`/etc/sudoers.d/010_pi-nopasswd`の設定を確認・修正する
- **YOLOv6で「HEFファイルがない」エラー**: AI HAT+ 2（Hailo-10H）ではYOLOv6のHEFファイルが提供されていない。代わりにYOLOv8またはYOLOv11を使用する
- **Hailo-10H用モデルの確認**: `/usr/share/hailo-models/`ディレクトリで`*_h10.hef`ファイルを確認し、対応するモデルを使用する

### モデル選択

- **LLMモデルのサイズと性能**: AI HAT+ 2では1〜1.5Bパラメータのモデルが快適に動作する。Qwen2:1.5bは簡単な質疑応答には十分だが、複雑な推論には制約がある。用途に応じて適切なモデルを選択することが重要
- **物体検出モデルの選択**: AI HAT+ 2（Hailo-10H）では、YOLOv8/YOLOv11が推奨。YOLOv6は旧世代（Hailo-8/8L）用のモデルしかなく使用できない。利用可能なモデルは`ls /usr/share/hailo-models/*_h10.hef`で確認できる

## 今後の実験予定

- [x] Raspberry Pi Cameraを接続して基本的な物体検出デモを実行 - 完了（2026-01-27）
- [x] rpicam-helloでの動作確認 - 完了（2026-01-27）
- [x] LLM（Qwen2:1.5b）の実行 - 完了（2026-01-25）
- [x] Open WebUIでのブラウザベースLLM操作 - 完了（2026-01-25）
- [ ] YOLOv8姿勢推定のテスト
- [ ] YOLOv11物体検出のテスト
- [ ] セグメンテーションモデルのテスト
- [ ] 各種サンプルアプリケーションの実行
- [ ] 他のLLMモデル（Llama3.2、DeepSeek-R1など）の実行
- [ ] Whisper音声認識の実行
- [ ] VLM（視覚言語モデル）の実行
- [ ] カスタムYOLOモデルの変換と実行
- [ ] Frigate NVRとの統合

## 参考資料

実験中に参考にしたリンクや資料を記録します。

- [Hailo Community Forum](https://community.hailo.ai/)
- [hailo-apps Repository](https://github.com/hailo-ai/hailo-apps)
- [Hailo Model Zoo](https://github.com/hailo-ai/hailo_model_zoo)
- (追加してください)
