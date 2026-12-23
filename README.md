# PiTower Gen 2 フルNVMe RAID1 構築

Raspberry Pi 5 と ELECROW PiTower Gen 2 を使い、**SDカードを一度も使わずに**、NVMe SSD 2枚の RAID1（ミラーリング）で OS 全体を動かすための手順書とスライドです。

## 動画

[![【ラズパイ5】格安SSD2枚で「RAID 1」ミラーリングに挑戦！](https://img.youtube.com/vi/zEWhxg3O4G8/hqdefault.jpg)](https://youtu.be/zEWhxg3O4G8)

[【ラズパイ5】格安SSD2枚で「RAID 1」ミラーリングに挑戦！片方引っこ抜いて故障テストする【PiTower Gen 2】](https://youtu.be/zEWhxg3O4G8)

## ファイル

| ファイル | 内容 |
| --- | --- |
| [PiTower_RAID1_構築手順書.md](PiTower_RAID1_構築手順書.md) | OSの書き込みから検証、SSD交換までの手順（コマンドをコピー＆ペーストで実行できます） |
| [PiTower_RAID1_概要.pptx](PiTower_RAID1_概要.pptx) | 構成・構築の流れ・検証結果をまとめたスライド（3枚） |

## 構成

| 項目 | 内容 |
| --- | --- |
| 本体 | Raspberry Pi 5 + ELECROW PiTower Gen 2 |
| SSD | Netac NV3000（250GB）、TAIMI Vulcan（256GB） |
| OS | Raspberry Pi OS（64-bit）Desktop |
| ルート（`/`） | mdadm の RAID1（`/dev/md0`・ext4） |
| ブート領域（`/boot/firmware`） | RAIDではなく、2枚のSSDへ自動で同期 |

## 確認できたこと

- 2枚の全領域を読み比べて、不一致は0
- 稼働中に片方を故障扱いにしても読み書きでき、戻すと差分だけが同期される
- 最初にOSを入れたSSD（SSD-A）を抜いても、残りの1枚だけで自動で起動する
- PiTower の電源ボタンで終了しても、RAIDは正常なまま

## 注意

- 手順の中に、**SSDのデータをすべて消去するコマンド**（`wipefs`、`sfdisk`、`mkfs` など）があります。実行する前に、対象のSSDを必ず確認してください。
- RAID1 はSSDの故障に備えるもので、バックアップの代わりにはなりません。大切なデータは別の場所にも保存してください。
- 作者の環境（2026年12月時点）で確認した手順です。OSやブートローダーの版、SSDの種類によって、結果が異なることがあります。実行は自己責任でお願いします。
