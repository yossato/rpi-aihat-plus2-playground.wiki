# Raspberry Pi AI HAT+ 2：エッジ生成AIの新時代

Raspberry Pi AI HAT+ 2は、**Hailo-10Hニューラルネットワークアクセラレータ**と**8GB専用メモリ**を搭載し、**40 TOPS（INT4精度）**の推論性能を実現する、ラズベリーパイ初の生成AI対応アクセラレータです。**価格は$130（約£125）**で、2026年1月15日に発売されました。従来のAI HAT+がコンピュータビジョン専用だったのに対し、AI HAT+ 2はローカルでLLM（大規模言語モデル）やVLM（視覚言語モデル）を実行できる点が革命的な進化です。

ただし、対応するLLMは1〜1.5Bパラメータクラスに限定され、クラウドLLMほどの知識や能力は持ちません。

## ハードウェア仕様と物理的特徴

AI HAT+ 2の心臓部は**Hailo-10H**チップで、第2世代Hailoアーキテクチャを採用しています。INT4精度で**40 TOPS**、INT8精度で**20 TOPS**の演算性能を持ちます。最大の特徴は**8GB LPDDR4X-4267メモリ**がボード上に搭載されている点で、ホストであるRaspberry Pi 5のシステムRAMを消費せずにAI処理が可能です。将来的に2GBおよび4GBバリアントも計画されています。

### 物理仕様
- サイズ: 約**65mm × 56.5mm × 5.5mm**（ボードのみ）
- HAT+規格に準拠
- 消費電力: Hailo-10Hチップ単体で**最大3W、通常2.5W**程度
- システム全体では推論中に約5.2Wを消費（Pi 5アイドル時の3.4Wと比較）
- 接続: **PCIe Gen 3.0**経由、Raspberry Pi 5標準のFFCコネクタを使用
- 動作温度範囲: 0℃〜50℃

### パッケージ内容
- 本体ボード
- プッシュピン式ヒートシンク
- 16mm延長GPIOヘッダー
- 取り付けスペーサー

Hailo-10Hには従来のHailo-8にあったメタルヒートスプレッダーがないため、**付属ヒートシンクの装着を推奨**します。

## 前世代AI HAT+との決定的な違い

| 項目 | AI HAT+ (13 TOPS) | AI HAT+ (26 TOPS) | AI HAT+ 2 |
|------|-------------------|-------------------|-----------|
| **チップ** | Hailo-8L | Hailo-8 | Hailo-10H |
| **性能** | 13 TOPS (INT8) | 26 TOPS (INT8) | 40 TOPS (INT4) |
| **オンボードRAM** | なし | なし | **8GB LPDDR4X** |
| **LLM対応** | 不可 | 不可 | **対応** |
| **価格** | $70 | $110 | $130 |

最も重要な違いは**生成AI対応**です。従来のAI HAT+はコンピュータビジョン専用でしたが、AI HAT+ 2はLLM、VLM、音声認識（Whisper）をローカルで実行できます。8GB専用メモリにより、最大約**1.5Bパラメータのモデル**（Qwen2:1.5b、DeepSeek-R1:1.5b、Llama3.2:1bなど）を動作させられます。

### 重要な注意点

INT8からINT4への精度変更により、40 TOPSという数値は26 TOPS AI HAT+の単純な1.5倍向上ではありません。**純粋なコンピュータビジョンタスクでは、26 TOPS AI HAT+とほぼ同等の性能**であり、ビジョン用途だけなら26 TOPSモデル（$110）のほうがコストパフォーマンスが良いです。

## 対応するAI/機械学習タスク

### コンピュータビジョン系

AI HAT+ 2は多様なビジョンタスクに対応しています:

- **物体検出**: YOLOv3〜YOLOv12、SSD、CenterNet
- **画像分類**: MobileNet、ResNet、EfficientNet、Vision Transformer
- **姿勢推定**: CenterPose、HigherHRNet
- **セグメンテーション**: DeepLabv3、YOLOベース（セマンティック/インスタンス）
- **深度推定**: StereoNet
- **顔認識**
- **OCR**: PaddleOCR-v5

リアルタイムのカメラストリーム処理が可能で、CPUの約**10倍高速**な推論を実現します。

### 生成AI系（AI HAT+ 2専用）

- **LLM**: チャット/会話（Qwen2、Qwen2.5-Instruct、DeepSeek-R1-Distill-Qwen）
- **コード生成**: Qwen2.5-Coder
- **翻訳・要約**: テキスト処理タスク
- **音声認識**: Whisper（Speech-to-Text）によるオフライン音声アシスタント構築
- **VLM**: カメラ映像の内容説明や視覚的質問応答

### 主な制限

- LLMのトークン生成速度: **3〜8トークン/秒**程度（メモリ帯域制限）
- 7B以上の大規模モデルは実行不可
- Stable Diffusionは現時点で未対応
- モデルの学習はデバイス上では行えず、x86マシンが必要

## 対応フレームワークとモデルエコシステム

### Hailo Dataflow Compiler (DFC)

モデルの変換・最適化・量子化・コンパイルを行うツールで、ONNX形式またはTensorFlow形式のモデルをHailo Executable Format（HEF）に変換します。

**重要**: **DFCはx86_64 Linux（Ubuntu 20.04/22.04）でのみ動作**し、Raspberry Pi上では実行できません。推奨スペックは32GB以上のRAMです。

### HailoRT

Raspberry Pi 5上で動作するランタイム環境で、Python API（PyHailoRT）とC/C++ APIを提供します。GStreamerとの統合によりカメラパイプラインを構築でき、rpicam-appsやPicamera2との連携もスムーズです。

### hailo-ollama

生成AI向けに提供される、Ollama互換のREST APIを持つC++実装です。OpenAI APIフォーマットにも対応しており、**Open WebUI**と組み合わせることで、ブラウザベースのチャットインターフェースを利用できます。

### Hailo Model Zoo

事前学習済みモデルが用意されています:

**ビジョン系**:
- YOLO各バージョン
- ResNet、MobileNet
- ViT、CLIP、SigLIP

**GenAI系**:
- Qwen2、Llama3.2、DeepSeek
- Whisper

カスタムモデルを使う場合は、約100枚のキャリブレーションデータセットを用意し、DFCで量子化・コンパイルします。

## システム要件

- **対応ハードウェア**: Raspberry Pi 5専用（Pi 4以前やRaspberry Pi 500には非対応）
- **OS**: Raspberry Pi OS Trixie（Debian 13、64ビット）必須
- **ファームウェア**: 2023年12月以降のバージョン

## セットアップ

詳細な手順は以下のページを参照してください:
- [Hardware Setup](Hardware-Setup) - ハードウェアの取り付け
- [Software Installation](Software-Installation) - ソフトウェアのインストール

### クイックスタート

```bash
# システムの更新
sudo apt update && sudo apt full-upgrade

# ファームウェアの確認
sudo rpi-eeprom-update

# Hailoソフトウェアスタックのインストール
sudo apt install hailo-all

# 再起動
sudo reboot

# デバイス認識の確認
hailortcli fw-control identify

# カメラを使った物体検出デモ
rpicam-hello -t 0 --post-process-file /usr/share/hailo-models/object_detection.json
```

PCIe Gen 3.0は**自動的に有効化**されるため、手動設定は不要です。

## 実践的なプロジェクト例と活用シーン

### スマートホーム/セキュリティ

**Frigate NVR**との公式統合（v0.16.0以降）により、Home Assistantと連携したリアルタイム監視システムを構築できます:
- 推論レイテンシ: 約7ms
- 最大580 FPS（Hailo-8）の検出性能
- 人物・車両・動物を識別
- すべての処理がローカルで完結（プライバシー保護、クラウド依存の排除）

### ロボティクス

AIによるCPU負荷軽減がGPIO制御との両立を可能にします:
- 視覚ランドマークベースの自律ナビゲーション
- 障害物検知
- 姿勢推定による人間-ロボットインタラクション

**対応ロボットキット**: Hiwonder（ArmPi、SpiderPi）、Waveshare（PiRacer）、Yahboom（ROSMaster）

### オフライン音声アシスタント

Whisper（音声認識）+ LLM + Piper（音声合成）を組み合わせ、完全オフラインで動作するポケットサイズのAIアシスタントを構築できます。

[Hackster.io](https://www.hackster.io/)には詳細なチュートリアルが公開されています。

### 産業/商用用途

- 品質管理用の外観検査システム
- 道路のポットホール（陥没穴）検出システム（カスタムYOLOv8モデル使用）
- 交通監視ダッシュボード

## 開発者リソースとコミュニティ

### 公式ドキュメント

- [Raspberry Pi Documentation - AI HAT+](https://www.raspberrypi.com/documentation/accessories/ai-hat-plus.html)
- [AI Software Guide](https://www.raspberrypi.com/documentation/computers/ai.html)

### GitHubリポジトリ

- [hailo-rpi5-examples](https://github.com/hailo-ai/hailo-rpi5-examples) - 基本パイプラインとデモ
- [hailo_model_zoo](https://github.com/hailo-ai/hailo_model_zoo) - ビジョンモデル
- [hailo_model_zoo_genai](https://github.com/hailo-ai/hailo_model_zoo_genai) - LLM/VLMモデル
- [hailo-apps-infra](https://github.com/hailo-ai/hailo-apps-infra) - カスタムパイプライン構築フレームワーク
- [hailort](https://github.com/hailo-ai/hailort) - ランタイム

### コミュニティサポート

- [Hailo Community Forum](https://community.hailo.ai/)
- Raspberry Pi公式フォーラム
- [Hailo Developer Zone](https://hailo.ai/developer-zone/)（登録制）- DFCのダウンロードや詳細ドキュメント

### 学習リソース

- Jeff Geerlingのベンチマーク記事
- [Hackster.io](https://www.hackster.io/)のプロジェクト集
- Seeed Studioの「Tutorial-of-AI-Kit-with-Raspberry-Pi-From-Zero-to-Hero」コース
- [Model Explorer](https://hailo.ai/products/hailo-software/model-explorer-vision/) - 対応モデルをインタラクティブに検索

## 誰に向いているか

AI HAT+ 2は、**エッジでの生成AI実行**という新しい可能性を開く製品です。8GB専用メモリと40 TOPS性能により、1〜1.5Bパラメータのローカルチャットボット、Whisper音声認識、VLMによる映像理解を実現します。

### 適している用途

- プライバシー重視のアプリケーション
- オフライン動作が必要な環境
- 低消費電力（3W）が求められる場面
- Frigate NVRによる監視システム
- オフライン音声アシスタント
- ロボティクス
- 教育用AIプラットフォーム

### 注意点

- **純粋なコンピュータビジョン用途のみ**なら26 TOPS AI HAT+（$110）のほうがコスト効率が良い
- LLMの性能はクラウドサービスには遠く及ばない
- 「ローカルで動く小規模LLM」という制約を理解した上で選ぶべき

**価格は$130**で、この価値を考えれば妥当な投資といえます。
