# Hailo Apps

[hailo-apps](https://github.com/hailo-ai/hailo-apps)は、Hailo AI アクセラレータ（AI HAT+ 2など）で動作する実用的なアプリケーション集です。このページでは、hailo-appsをサブモジュールとして追加し、主要なアプリケーションを実行する方法を説明します。

## hailo-appsについて

hailo-appsリポジトリには、Hailoアクセラレータの機能を活用した様々なアプリケーションが含まれています。これらのアプリケーションは、実際のユースケースに即した実装例を提供し、独自のアプリケーション開発の参考になります。

### 主な特徴

- リアルタイムのカメラストリーム処理
- 様々な物体検出・分類モデルの実装例
- GStreamerパイプラインの活用
- エッジAI処理の最適化手法

## サブモジュールとしての追加

このPlaygroundリポジトリに、hailo-appsをサブモジュールとして追加します。

### 初回追加

リポジトリのルートディレクトリで以下を実行します:

```bash
cd /path/to/rpi-aihat-plus2-playground
git submodule add https://github.com/hailo-ai/hailo-apps.git
git submodule update --init --recursive
```

### サブモジュールの更新

hailo-appsの最新版を取得する場合:

```bash
cd hailo-apps
git pull origin main
cd ..
git add hailo-apps
git commit -m "Update hailo-apps submodule to latest version"
```

### クローン時の注意

このリポジトリをクローンする際は、サブモジュールも一緒に取得します:

```bash
git clone --recurse-submodules https://github.com/YOUR_USERNAME/rpi-aihat-plus2-playground.git
```

既にクローン済みの場合:

```bash
git submodule update --init --recursive
```

## hailo-appsの構成

hailo-appsリポジトリには、様々なアプリケーションやサンプルが含まれています。

### 主要なディレクトリ構成（予想）

```
hailo-apps/
├── detection/          # 物体検出アプリケーション
├── classification/     # 画像分類アプリケーション
├── pose_estimation/    # 姿勢推定アプリケーション
├── segmentation/       # セグメンテーションアプリケーション
├── examples/           # 基本的なサンプルコード
├── pipelines/          # GStreamerパイプライン例
└── docs/               # ドキュメント
```

## 主要なアプリケーション

このセクションでは、hailo-appsに含まれる主要なアプリケーションを紹介し、実行方法を記載します。

### 物体検出（Object Detection）

YOLOベースの物体検出アプリケーション。

#### 実行方法

```bash
cd hailo-apps/detection
# 実行コマンドは、アプリケーションのREADMEを参照
```

#### 実行結果

- 実行日: YYYY-MM-DD
- 使用モデル:
- パフォーマンス:
- メモ:

（実際に実行した結果を[Experiments](Experiments)ページに記録します）

### 画像分類（Image Classification）

画像分類タスクのアプリケーション。

#### 実行方法

```bash
cd hailo-apps/classification
# 実行コマンドは、アプリケーションのREADMEを参照
```

### 姿勢推定（Pose Estimation）

人物の姿勢（骨格）を推定するアプリケーション。

#### 実行方法

```bash
cd hailo-apps/pose_estimation
# 実行コマンドは、アプリケーションのREADMEを参照
```

### セグメンテーション（Segmentation）

セマンティックセグメンテーションまたはインスタンスセグメンテーションのアプリケーション。

#### 実行方法

```bash
cd hailo-apps/segmentation
# 実行コマンドは、アプリケーションのREADMEを参照
```

## カスタムアプリケーションの開発

hailo-appsのコードを参考に、独自のアプリケーションを開発できます。

### 基本的な流れ

1. hailo-appsのサンプルコードを確認
2. 必要なモデルをHailo Model Zooから取得
3. GStreamerパイプラインまたはPython APIを使用してアプリケーションを構築
4. パフォーマンスのチューニング

### 参考リソース

- [Hailo Developer Zone](https://hailo.ai/developer-zone/)
- [hailo-rpi5-examples](https://github.com/hailo-ai/hailo-rpi5-examples)
- [HailoRT Documentation](https://github.com/hailo-ai/hailort)

## トラブルシューティング

### サブモジュールが空の場合

```bash
git submodule update --init --recursive
```

### 依存関係のエラー

hailo-appsに必要な依存パッケージをインストールします:

```bash
# hailo-appsのREADMEを参照して、必要なパッケージをインストール
sudo apt install [required-packages]
```

### パフォーマンスの問題

- ヒートシンクが正しく装着されているか確認
- システムリソース（CPU、メモリ）の使用状況を確認: `htop`
- カメラの解像度やフレームレートを調整

## 実験ログ

実際にhailo-appsを動かした結果は、[Experiments](Experiments)ページに記録していきます。

### 記録する項目

- 実行日時
- 使用したアプリケーション
- 使用したモデル
- パフォーマンス（FPS、レイテンシなど）
- 問題点や改善点
- スクリーンショットやログ

## 次のステップ

1. hailo-appsのREADMEを確認する
2. 興味のあるアプリケーションを選択する
3. 必要な依存関係をインストールする
4. アプリケーションを実行する
5. 結果を[Experiments](Experiments)ページに記録する
6. カスタマイズや改良を試みる

## 関連リンク

- [hailo-apps GitHub Repository](https://github.com/hailo-ai/hailo-apps)
- [Hailo Community Forum](https://community.hailo.ai/)
- [AI HAT+ 2 Overview](AI-HAT-Plus2-Overview)
- [Software Installation](Software-Installation)
