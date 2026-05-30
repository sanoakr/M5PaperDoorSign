# M5Paper Door Sign

[English](./README.md) | 日本語

[M5Paper](https://docs.m5stack.com/en/core/m5paper) をワイヤレスドアサインとして使う PlatformIO プロジェクト。スマートフォンから Wi-Fi 経由で画像をアップロードして電子インク画面に表示します。

## 使い方

1. microSD カードに `form.html` と `wifi.txt`（SSID/パスワードを記入）をコピー
2. M5Paper の電源を入れると Wi-Fi に接続し QR コードを表示
3. スマートフォンで QR コードを読み取る
4. 画像を選択してアップロードボタンを押す
5. 電子インク画面に画像が表示され、M5Paper は自動でシャットダウン（電子インクは電源なしで画像を保持）

## 必要環境

- [M5Paper](https://docs.m5stack.com/en/core/m5paper)（ESP32 搭載電子インクデバイス）
- PlatformIO
- ライブラリ: [M5EPD](https://github.com/m5stack/M5EPD)

## ビルド & 書き込み

```fish
pio run --target upload
```

## 設定

microSD カードの `wifi.txt` を編集:

```
SSID名
パスワード
```

## 参考

- [SimpleAirPaper](https://github.com/k-natori/SimpleAirPaper) by k-natori をベースに作成
- [M5EPD ライブラリ](https://github.com/m5stack/M5EPD)

## ライセンス

MIT
