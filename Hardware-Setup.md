# Hardware Setup

Raspberry Pi AI HAT+ 2のハードウェアセットアップ手順です。

## 必要なもの

- Raspberry Pi 5（Pi 4以前は非対応）
- Raspberry Pi AI HAT+ 2
- 付属品（ボードに同梱）
  - プッシュピン式ヒートシンク
  - 16mm延長GPIOヘッダー
  - 取り付けスペーサー
  - FFC（フレキシブルフラットケーブル）

## 事前準備

### 1. OSの最新化

AI HAT+ 2を取り付ける前に、Raspberry Pi OSを最新状態に更新します。

```bash
sudo apt update
sudo apt full-upgrade
```

### 2. ファームウェアの確認

ファームウェアが2023年12月以降のバージョンであることを確認します。

```bash
sudo rpi-eeprom-update
```

古いバージョンの場合は、以下のコマンドで更新します。

```bash
sudo rpi-eeprom-update -a
sudo reboot
```

### 3. 電源を切る

ハードウェアを取り付ける前に、必ずRaspberry Piの電源を切ってください。

```bash
sudo shutdown -h now
```

電源が完全に切れたことを確認してから、電源ケーブルを抜きます。

## AI HAT+ 2の取り付け

### 1. ヒートシンクの取り付け

Hailo-10Hチップにプッシュピン式ヒートシンクを取り付けます。Hailo-10Hにはメタルヒートスプレッダーがないため、ヒートシンクの装着を推奨します。

### 2. FFCケーブルの接続

- Raspberry Pi 5のPCIeコネクタ（ボード上のFFCコネクタ）にFFCケーブルを接続します
- AI HAT+ 2のPCIeコネクタにもう一方の端を接続します
- コネクタの向きに注意してください

### 3. GPIOヘッダーの接続

16mm延長GPIOヘッダーを使用して、AI HAT+ 2をRaspberry Pi 5のGPIOピンに接続します。

### 4. スペーサーで固定

取り付けスペーサーを使用して、AI HAT+ 2を安定させます。

## 起動と確認

### 1. 電源投入

電源ケーブルを接続してRaspberry Piを起動します。

### 2. デバイス認識の確認

起動後、以下のコマンドでAI HAT+ 2が認識されているか確認します（Hailoソフトウェアインストール後）。

```bash
hailortcli fw-control identify
```

正常に認識されている場合、Hailo-10Hのデバイス情報が表示されます。

## PCIe設定

AI HAT+ 2では、PCIe Gen 3.0が自動的に有効化されるため、手動設定は不要です。

## 仕様

- 物理サイズ: 約65mm × 56.5mm × 5.5mm（ボードのみ）
- 消費電力: Hailo-10Hチップ単体で最大3W、通常2.5W程度
- 動作温度範囲: 0℃〜50℃
- 接続: PCIe Gen 3.0経由

## トラブルシューティング

### デバイスが認識されない場合

1. FFCケーブルの接続を確認
2. GPIOヘッダーが正しく接続されているか確認
3. ファームウェアが最新か確認
4. Hailoソフトウェアが正しくインストールされているか確認

### 過熱が心配な場合

- ヒートシンクが正しく装着されているか確認
- ケースの通気性を確保
- 必要に応じて追加のファンを設置

## 次のステップ

ハードウェアのセットアップが完了したら、[Software Installation](Software-Installation)に進んでソフトウェア環境を構築します。
