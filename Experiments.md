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

### [2026-01-24] 初期セットアップ

**目的**: AI HAT+ 2のハードウェア取り付けとソフトウェア環境構築

**環境**:
- ハードウェア: Raspberry Pi 5 + AI HAT+ 2
- OS: Raspberry Pi OS Trixie (Debian 13, 64-bit)

**手順**:
1. [Hardware Setup](Hardware-Setup)に従ってハードウェアを取り付け
2. [Software Installation](Software-Installation)に従ってソフトウェアをインストール
3. デバイス認識の確認: `hailortcli fw-control identify`

**結果**:
- セットアップ状況: (完了/未完了)
- デバイス認識: (成功/失敗)

**問題点・改善点**:
- (記入してください)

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

### パフォーマンス最適化

- (記入してください)

### トラブルシューティング

- (記入してください)

### モデル選択

- (記入してください)

## 今後の実験予定

- [ ] LLM（Qwen2）の実行
- [ ] Whisper音声認識の実行
- [ ] VLM（視覚言語モデル）の実行
- [ ] カスタムYOLOモデルの変換と実行
- [ ] Frigate NVRとの統合
- [ ] (追加してください)

## 参考資料

実験中に参考にしたリンクや資料を記録します。

- [Hailo Community Forum](https://community.hailo.ai/)
- [hailo-apps Repository](https://github.com/hailo-ai/hailo-apps)
- [Hailo Model Zoo](https://github.com/hailo-ai/hailo_model_zoo)
- (追加してください)
