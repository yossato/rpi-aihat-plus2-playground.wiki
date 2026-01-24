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

![ブラウザ越しのターミナル接続](image-1.png)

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

### パフォーマンス最適化

- (記入してください)

### トラブルシューティング

- **sudoのパスワード設定**: 初期セットアップ後、`sudo`コマンド実行時にパスワードが要求されない場合は、`/etc/sudoers.d/010_pi-nopasswd`の設定を確認・修正する

### モデル選択

- (記入してください)

## 今後の実験予定

- [ ] Raspberry Pi Cameraを接続して基本的な物体検出デモを実行
- [ ] rpicam-helloでの動作確認
- [ ] 各種サンプルアプリケーションの実行
- [ ] LLM（Qwen2）の実行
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
