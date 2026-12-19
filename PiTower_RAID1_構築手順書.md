# PiTower Gen 2 フルNVMe RAID1 構築手順書（Claude版）

Dec 3, 2026 · @Fumitaka

## 0. 概要と前提

SDカードを使わずに、2枚のNVMe SSDだけで動く Raspberry Pi 5 を作ります。ルート（`/`）は mdadm の RAID1（`/dev/md0`）でミラーリングし、ブート領域（`/boot/firmware`）は2枚のSSDへ自動で同期します。これにより、**どちらか1枚を抜いても起動する**状態を目指します。

### 前提

- 本体：Raspberry Pi 5 + PiTower Gen 2（組み立て済み、SDカードでの動作確認済み）
- デュアルSSDボード：M.2 M-Key ×2、PCIeスイッチ経由
- OS：Raspberry Pi OS（64-bit）Desktop版の最新版を新規にインストール
- 作業端末：PC（SSHで接続し、コマンドをコピー＆ペーストする想定）

### この手順書でのSSDの呼び方

| 呼び名 | ラベルの容量 | 実際の容量（PCで確認） | 役割 |
| --- | --- | --- | --- |
| SSD-A | 250GB | 256,060,514,304 バイト（238.5GiB） | 最初にOSを入れるSSD。最後にRAIDへ合流させる |
| SSD-B | 256GB | 256,060,514,304 バイト（238.5GiB） | 空のSSD。先に片肺のRAIDを作る側 |

ラベルの容量は異なりますが、実際の容量は2枚でまったく同じでした（第2章 2-0 で確認）。

使用したSSD：SSD-A は Netac NV3000（NT01NV3000-250-E4X）、SSD-B は TAIMI Vulcan（TME38MB256-OL）。どちらも PCIe 3.0 x4 対応です。PCでのベンチマークでは SSD-A のほうが高速でしたが、Pi 5 の PCIe は1レーン（さらにPCIeスイッチで2枚が共有）なので、この構成ではその差はほとんど出ません。

`/dev/nvme0n1` のようなデバイス名は、起動のたびに入れ替わることがあります。そのため、コマンドでは**シリアル番号を含む固定パス**（`/dev/disk/by-id/nvme-…`）を使います。

### 最終構成

| パーティション | SSD-A | SSD-B | 方式 |
| --- | --- | --- | --- |
| 第1パーティション（約512MB・FAT32） | `/boot/firmware`（マウントする側） | 同じ内容のコピー | apt実行時と1日1回、自動でrsync |
| 第2パーティション（残り全部） | RAID1メンバー | RAID1メンバー | `/dev/md0`（ext4）を `/` としてマウント |

PiのブートローダーはmdのRAIDを読めません。そのため、ブート領域だけはRAIDではなく同期で冗長化します。動画では「OSのルートはRAID1、ブート領域は自動同期」と説明するのが正確です。

### 作業の流れ

1. SDカードを使わずにNVMeから起動する仕組みを確認する（第1章）
2. PCで2枚のSSDの容量を確認し、USBケースでSSD-AにOSを書き込み、PC上で config.txt に追記する（第2章）
3. SSD-Aだけで起動し、アップデートする（第3章）
4. PiTowerの制御ソフト（LCD・RGB・電源ボタン）を入れる（第4章）
5. SSD-Bを取り付け、パーティションを作り、片肺のRAID1を作る（第5〜7章）
6. ルートをRAIDへコピーし、起動先を切り替える（第8章）
7. SSD-AをRAIDに合流させ、ブート領域の自動同期を仕込む（第9〜10章）
8. 検証する（第11章）

### 注意

- 第6章以降の `wipefs` と `sfdisk` は、指定したSSDのデータを消去します。コマンドを実行する前に、毎回 `lsblk` で対象を確認してください。
- SSDを抜き差しするときは、必ずシャットダウンしてから電源ケーブルを抜いてください（Wikiの指示どおり）。

## 第1章 SDカードなしでNVMeから起動する仕組み

この構成では、最初から最後まで**SDカードを一度も使いません**。Pi 5 はSDカードが挿さっていなければ、自動でNVMe SSDを探して起動します。

- Pi 5 の標準の起動順は「SDカード → NVMe → USB」です。SDカードがなければ、そのままNVMeを探しにいきます
- PCIeスイッチ経由で2枚挿すボードから起動するには、2024年半ば以降のブートローダー（EEPROM）が必要です。最近購入したPi 5なら、出荷時点でこの条件を満たしている可能性が高いです
- それでも起動しない場合は、ブートローダーにボードを探させる設定（`PCIE_PROBE=1`）が足りないことが考えられます

そのため、まずはそのまま第2章・第3章へ進み、SSD-A を直接SSDスロットに挿して起動を試します。うまくいけば、この章で行う作業はありません。

### 起動しないときの対処（SDカードは使いません）

Pi 5 はUSBからも起動できます。SSD-A をUSBケースに入れたまま起動し、ブートローダーを更新してからSSDスロットへ移します。

1. 電源ケーブルを抜き、SSDスロットからSSD-Aを外してUSBケースに入れ、PiのUSB 3.0ポート（青）に挿して起動します。
   - 電源は公式の27W（5V/5A）電源を推奨します。電源の容量が足りないと、USBから起動できない場合があります
2. OSとブートローダーを最新にします。

```bash
sudo apt update && sudo apt full-upgrade -y
sudo rpi-eeprom-update -a
sudo reboot
```

3. 再起動したら、ブートローダーの設定を開きます。

```bash
sudo rpi-eeprom-config --edit
```

4. 次の2行になるように編集して保存します（`BOOT_ORDER` がすでにあれば書き換え、`PCIE_PROBE` がなければ追加します）。

```ini
BOOT_ORDER=0xf416
PCIE_PROBE=1
```

`0xf416` は右から順に「NVMe → SD → USB → 最初からやり直し」という意味です。保存すると、次回の再起動時にEEPROMへ書き込まれます。

5. 再起動して、設定が反映されたことを確認します。

```bash
sudo reboot
# 再起動後
sudo rpi-eeprom-config | grep -E 'BOOT_ORDER|PCIE_PROBE'
sudo rpi-eeprom-update
```

6. `sudo poweroff` でシャットダウンし、電源ケーブルを抜いてから、SSD-A をUSBケースからSSDスロットへ移して起動します。

それでも起動しない場合は、画面とLCDの表示を写真に撮っておくと原因を調べやすくなります。

## 第2章 SSD-AにOSを書き込み、config.txt に追記する

Piに入れる前に、PC上で config.txt の設定まで済ませておきます。NVMeからの初回起動に `dtparam=pciex1` が間に合うようにするためです。

### 2-0 書き込む前に、2枚のSSDの容量をPCで確認する

この構成は「SSD-B の容量が SSD-A 以上」であることが前提です（第6章でSSD-Aのパーティション配置をSSD-Bへ写すため）。250GB・256GB は公称値なので、実際のバイト数で確かめます。第6章でも確認しますが、そこで逆だと分かると第2〜5章をやり直すことになるため、最初に確認しておきます。

1. SSD を1枚ずつ USBケースに入れてPCにつなぎ、PowerShell で次を実行します。

```powershell
Get-Disk | Select-Object Number, FriendlyName, SerialNumber, BusType, @{n='SizeBytes';e={$_.Size}}, @{n='SizeGB';e={[math]::Round($_.Size/1GB,1)}}
```

2. `BusType` が `USB` の行の `SizeBytes` を、SSD-A と SSD-B でそれぞれメモします。**SSD-B の値が SSD-A の値以上**であれば問題ありません。逆の場合は、2枚の役割（A/B）を入れ替えてください。
3. 取り違えないよう、2枚のSSDにテープなどで「A」「B」と書いておきます。

### 2-1 OSを書き込む

1. SSD-A をUSBケースに入れてPCにつなぎます。書き込みでSSDの中身はすべて消えるので、2-0 の `Get-Disk` をもう一度実行し、`BusType` が `USB` のディスクが SSD-A の1台だけであることを確認します。
2. Raspberry Pi Imager で次のように選んで書き込みます。
   - デバイス：Raspberry Pi 5
   - OS：Raspberry Pi OS (64-bit)（Desktop版）
   - ストレージ：SSD-A
   - OSのカスタマイズ：ホスト名、ユーザー名とパスワード、Wi-Fi（必要な場合）を設定し、**SSHを有効化**する
3. 書き込みが終わったら、USBケースをPCにつなぎ直します。`bootfs` というドライブが表示されます。
4. `bootfs` の `config.txt` をテキストエディタで開き、ファイルの末尾（最後の `[all]` の下）に次の5行を追記して保存します。

```ini
# PCIe（デュアルNVMeボード）
dtparam=pciex1
# PiTower Gen 2（I2C・SPI・1-Wire）
dtoverlay=i2c0
dtparam=spi=on
dtoverlay=spi1-3cs
dtoverlay=w1-gpio
```

5. ドライブを安全に取り外します。

メモ：PCIeスイッチ経由ではGen3を強制しても速度はほとんど変わらないため、`pciex1_gen=3` は設定しません。

## 第3章 SSD-Aだけで起動し、アップデートする

1. 電源ケーブルを抜いた状態で、SSD-A を一方のSSDスロットに取り付けます。SSD-B はまだ取り付けません。
2. 電源を入れて起動します。初回起動ではルートパーティションの拡張などが自動で行われ、何度か再起動することがあります。
   - 起動しない場合：SSD-A をもう一方のスロットに移して試してください。PCIeスイッチ経由の起動では、スロットによって結果が変わる可能性があります。**起動できたスロットをメモしておくと**、第11章の検証で役立ちます。どちらのスロットでも起動しない場合は、第1章の「起動しないときの対処」に進みます。
3. PCからSSHでログインし、**アップデートする前に**、出荷時のブートローダーの版と設定を記録しておきます。Raspberry Pi OS はアップデート後の起動時にブートローダー（EEPROM）を自動で更新することがあるため、更新前の版はここでしか確認できません。

```bash
vcgencmd bootloader_version
sudo rpi-eeprom-config
```

1行目の日付が、SDカードなしでNVMeから直接起動できたブートローダーの版です。`BOOT_ORDER` や `PCIE_PROBE` の有無とあわせて控えておくと、動画で「EEPROM の更新なしで起動できた条件」として紹介できます。

注意：新しい Raspberry Pi OS では、`sudo rpi-eeprom-update` を引数なしで実行すると、更新があれば `Install the update now? [y/N]` と聞かれ、`y` と答えるとその場で更新の準備が行われます（次の再起動で書き込まれます）。版を見るだけなら、上の `vcgencmd bootloader_version` を使ってください。

参考（作者の実機、2026-12）：出荷時の版は 2026-01-16、設定は `BOOT_ORDER=0xf461`（SD → NVMe → USB）で `PCIE_PROBE` はなし。この状態で、EEPROM を更新せずに上段スロット（基板の「HD0」付近）のSSDから起動できました。

4. アップデートします。

```bash
sudo apt update && sudo apt full-upgrade -y
sudo reboot
```

5. NVMeから起動していることと、initramfsが有効になっていることを確認します。

```bash
lsblk -o NAME,SIZE,MODEL,FSTYPE,LABEL,MOUNTPOINTS
findmnt /
findmnt /boot/firmware
cat /proc/cmdline
grep -n initramfs /boot/firmware/config.txt
ls -l /boot/firmware/initramfs*
```

確認するポイントは次のとおりです。

- `/` が `nvme0n1p2`、`/boot/firmware` が `nvme0n1p1` になっている
- `cmdline` に `root=PARTUUID=xxxxxxxx-02` が含まれている
  - `xxxxxxxx` の値は、PCで書き込んだ直後の `cmdline.txt` の値とは**変わっています**。Raspberry Pi OS は初回起動時にディスクIDを新しく作り直し、cmdline.txt と fstab を自動で書き換えるためです。異常ではありません
- config.txt に `auto_initramfs=1` があり、`/boot/firmware/initramfs_2712` が存在する

RAID化では、起動時に initramfs がRAIDを組み立てます。そのため `auto_initramfs=1` は必須です。もし見つからなければ、ここで作業を止めてください。

### Tips：モニターなしでデスクトップを見る（VNC）

モニターをつながずにSSHだけで作業していても、VNCを有効にすると、PCからRaspberry Piのデスクトップ画面を見たり操作したりできます。第11章でSSDを抜いて起動したときに「デスクトップまで普通に起動した」ことを画面で確かめられるので、GUIで試したい人や、撮影をする人におすすめです。この設定はいつ行ってもかまいません。

1. SSHでログインし、VNCを有効にして、モニターがないときの画面の解像度を決めます。

```bash
sudo raspi-config nonint do_vnc 0
sudo raspi-config nonint do_vnc_resolution 1920x1080
```

`raspi-config` を引数なしで起動し、メニューから同じ設定をしてもかまいません。

2. 第10章まで終わっている場合は、念のためブート領域をもう一方のSSDへ同期します（作者の実機では、上の設定で cmdline.txt や config.txt は変わりませんでしたが、バージョンによってはブート領域に書き込まれる可能性があるためです）。

```bash
sudo sync-bootfs
```

3. 再起動します。

```bash
sudo reboot
```

4. PCに VNC ビューアー（RealVNC Viewer や TigerVNC など）を入れ、接続先にRaspberry PiのIPアドレス（またはホスト名）を入力します。ユーザー名とパスワードは、第2章のOSのカスタマイズで設定したものです。

メモ：

- デスクトップ版で、自動ログイン（OSのカスタマイズで設定したユーザーで自動的にログインする設定）が有効になっていれば、ログイン済みのデスクトップが映ります。
- VNCの設定はルート（`/`）側に保存されるので、RAID化したあとも、SSDを1枚抜いたときも、そのまま使えます。
- OSが起動する前の段階（第11章 11-5 の `(initramfs)` の入力待ちなど）では、VNCは使えません。そのときはモニターとキーボードが必要です。

## 第4章 PiTower Gen 2 の制御ソフト（LCD・RGB・電源ボタン）を入れる

公式リポジトリ（Elecrow-RD/PiTower\_Gen2）の README と同じ構成で入れます。README から変えたのは次の3点です。

- 依存パッケージをまとめて先に入れる
- `.service` ファイルの権限を `0644` にする（`0755` だとsystemdが警告を出すため）
- config.txt は第2章で設定済みなので、再起動せずにすぐサービスを動かせる

以下を順番に実行してください。手順2以降のブロックは、それぞれの先頭でフォルダの移動と変数の設定を行うので、途中でログインし直しても続きから実行できます。

1. 依存パッケージを入れ、リポジトリを取得します。

```bash
sudo apt-get install -y git python3-psutil python3-smbus python3-pil python3-numpy python3-spidev python3-gpiozero
git clone https://github.com/Elecrow-RD/PiTower_Gen2.git "$HOME/PiTowerGen2"
cd "$HOME/PiTowerGen2"
sudo mkdir -p /opt/pitower-gen2/Pictures
sudo cp -a "$HOME/PiTowerGen2/." /opt/pitower-gen2/
sudo chown -R root:root /opt/pitower-gen2
```

2. LCD・RGBのモジュールとサービスを配置します。

```bash
cd "$HOME/PiTowerGen2"
PYTHON_SITE_PACKAGES="$(/usr/bin/python3 -c 'import sysconfig; print(sysconfig.get_path("purelib"))')"
echo "$PYTHON_SITE_PACKAGES"

# LCD
sudo install -m 0644 LCD_Module_RPI_code/RaspberryPi/python/lib/LCD_2inch8.py "$PYTHON_SITE_PACKAGES/LCD_2inch8.py"
sudo install -m 0644 LCD_Module_RPI_code/RaspberryPi/python/lib/lcdconfig.py "$PYTHON_SITE_PACKAGES/lcdconfig.py"
sudo install -m 0755 lcd_display.py /opt/pitower-gen2/lcd_display.py
sudo cp -a Pictures/. /opt/pitower-gen2/Pictures/
sudo install -m 0644 cfg/lcd_script.service /etc/systemd/system/lcd_script.service

# RGB
sudo cp -a RGB_Module_RPI_code/rpi5_ws2812 "$PYTHON_SITE_PACKAGES/"
sudo cp -a RGB_Module_RPI_code/rpi5_ws2812-0.1.2.dist-info "$PYTHON_SITE_PACKAGES/"
sudo install -m 0755 rgb_control.py /opt/pitower-gen2/rgb_control.py
sudo install -m 0644 cfg/rgb_control.service /etc/systemd/system/rgb_control.service
```

3. 電源ボタンとセーフシャットダウンの仕組みを配置します。

```bash
cd "$HOME/PiTowerGen2"
sudo install -m 0755 cfg/rc.shutdown /etc/rc.shutdown
sudo install -m 0644 cfg/rcshutdown.service /etc/systemd/system/rcshutdown.service
sudo install -m 0755 cfg/shutdown.py /usr/local/bin/shutdown.py
sudo install -m 0644 cfg/shutdown.service /etc/systemd/system/shutdown.service
sudo install -m 0755 cfg/shutdownsignal.py /usr/local/bin/shutdownsignal.py
```

4. サービスを有効にして起動します。

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now lcd_script.service rgb_control.service rcshutdown.service shutdown.service
```

5. 動作を確認します。

```bash
sudo /usr/bin/python3 -c "import LCD_2inch8, lcdconfig; print('LCD modules: OK')"
sudo /usr/bin/python3 -c "import rpi5_ws2812; print('RGB module: OK')"
systemctl --no-pager status lcd_script.service rgb_control.service rcshutdown.service shutdown.service
```

4つのサービスが `active` になり、LCDに状態が表示され、RGBが点灯すれば完了です。LCDの「ROM」欄には `/` の使用量が表示されます（コード上 `psutil.disk_usage('/')`）。RAIDへ移行すると、自動的にRAIDの容量が表示されるようになります。

うまく動かないときは、ログを確認してください。

```bash
sudo journalctl -u lcd_script.service -u rgb_control.service -u shutdown.service -n 50 --no-pager
```

6. 電源ボタンを3〜5秒長押しして、正常にシャットダウンできることを確認します。

## 第5章 SSD-Bを取り付けて認識を確認する

1. `sudo poweroff` でシャットダウンし、電源ケーブルを抜きます。
2. 空いているスロットに SSD-B を取り付け、M2×3ネジで固定します。
3. 電源を入れます。SSD-B は空なので、ブートローダーは SSD-A から起動するはずです。
   - 起動しない場合：2枚のSSDのスロットを入れ替えて試してください。
4. 2枚とも認識されていることを確認します。

```bash
lspci
lsblk -o NAME,SIZE,MODEL,SERIAL,FSTYPE,LABEL,MOUNTPOINTS
```

`lspci` にはPCIeスイッチ（作者の実機では ASMedia ASM1182e、PCIe Gen2 x1 の2ポートスイッチ）と2台のNVMeコントローラーが表示されます。`lsblk` では2枚とも約238.5Gと表示されます。容量では見分けられないので、`MODEL` と `SERIAL`、そして `/` がマウントされているかどうかで SSD-A と SSD-B を見分けます。SSD-B に以前のパーティション（Windows で使っていた NTFS など）が残っていても、第6章で消すので問題ありません。

注意：`SERIAL` に表示される値は、SSDのラベルに印刷されたシリアル番号と一致しないことがあります（作者の実機では、Netac のラベルは `A9BNXXXXXXX`、OS上では `AA2026XXXXXXXXXXXXXX`）。MODEL と容量、マウント状態で判断してください。

5. RAIDの作業に使うツールを入れます。メールサーバーのような不要なパッケージが一緒に入らないよう、`--no-install-recommends` を付けます。

```bash
sudo apt-get install -y --no-install-recommends mdadm rsync dosfstools
```

6. 2枚のSSDの固定パスを調べます。

```bash
for d in /dev/disk/by-id/nvme-*; do
  case "$d" in *-part*|*eui.*|*_1|*/nvme-nvme.*) continue ;; esac
  echo "$d  ->  $(readlink -f "$d")  $(lsblk -dno SIZE "$d")"
done
```

SSD 1枚につき1行、`nvme-<型番>_<シリアル>` の形のパスが表示されます。

参考（作者の実機。シリアル番号の一部は `X` で伏せています）：

```
/dev/disk/by-id/nvme-Netac_NVMe_SSD_250GB_AA2026XXXXXXXXXXXXXX  ->  /dev/nvme0n1  238.5G
/dev/disk/by-id/nvme-TME38MB256-OL_TS26XXXXXXXXXXXXXXX  ->  /dev/nvme1n1  238.5G
```

`/dev/disk/by-id/` には、ほかに `nvme-nvme.1e4b-…-00000001` のような長い名前も同じSSDを指して作られます。上のコマンドではこれを除いています。

7. 表示されたパスを使って、変数ファイル `~/raid.env` を作ります。`XXXX` と `YYYY` は、手順6の結果に置き換えてください。

```bash
cat > ~/raid.env <<'EOF'
SSD_A=/dev/disk/by-id/nvme-XXXX   # SSD-A（OSが入っている）
SSD_B=/dev/disk/by-id/nvme-YYYY   # SSD-B（空）
EOF

source ~/raid.env
lsblk -o NAME,SIZE,MODEL,FSTYPE,MOUNTPOINTS "$SSD_A" "$SSD_B"
```

**以降の章では、最初に必ず `source ~/raid.env` を実行**してから作業します。固定パスなので、再起動して `nvme0` と `nvme1` が入れ替わっても、同じSSDを指し続けます。パーティションは `"${SSD_A}-part1"` のように末尾に `-partN` を付けて指定します。

## 第6章 SSD-Bにパーティションを作る

SSD-A のパーティション配置を SSD-B へそのまま写します。2枚は実際の容量がまったく同じなので、同じサイズのパーティションがそのまま入り、未使用領域も残りません。

**ディスクID（`label-id`）だけは写しません。** 写すと2枚でPARTUUIDが重複し、`/boot/firmware` をどちらのSSDからマウントするか決まらなくなるためです。

**この章のコマンドで SSD-B の中身は消えます。**

1. 対象を確認します。

```bash
source ~/raid.env
lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINTS "$SSD_A" "$SSD_B"
A=$(sudo blockdev --getsize64 "$SSD_A"); B=$(sudo blockdev --getsize64 "$SSD_B")
echo "SSD-A=$A bytes / SSD-B=$B bytes"
[ "$B" -ge "$A" ] && echo "OK: SSD-B は SSD-A 以上の容量です" || echo "NG: 中止してください"
```

SSD-B にマウントポイントがなく、`OK` と表示されたら次へ進みます。

2. SSD-B の古い情報を消し、ディスクIDを除いてパーティション配置を写します。

```bash
sudo wipefs -a "$SSD_B"
sudo sfdisk -d "$SSD_A" | grep -v '^label-id' | sudo sfdisk "$SSD_B"
sudo udevadm settle
```

3. 写した結果を確認します。

```bash
sudo sfdisk -d "$SSD_A"
sudo sfdisk -d "$SSD_B"
sudo blockdev --getsize64 "${SSD_A}-part2" "${SSD_B}-part2"
```

確認するポイントは次の2つです。

- 2枚で `label-id`（ディスクID）が**異なる**こと
- 第2パーティションのサイズ（バイト数）が**完全に一致**すること

4. SSD-B の第1パーティションをFAT32でフォーマットし、第2パーティションに残っている古い情報を消します。

```bash
sudo mkfs.vfat -F 32 -n BOOTFS2 "${SSD_B}-part1"
sudo wipefs -a "${SSD_B}-part2"
```

BOOTFS2 の中身は、第8章で `/boot/firmware` から複製します。

## 第7章 片肺のRAID1（/dev/md0）を作り、initramfsに組み込む

SSD-A の第2パーティションは、今 `/` として使われています。そのため、まず SSD-B だけで「1台欠け（`missing`）」のRAID1を作ります。

1. RAIDを作ります。mdadm のバージョンによっては `Continue creating array?` と聞かれるので、その場合は `y` を入力します（作者の実機の mdadm 4.4 では聞かれず、そのまま `array /dev/md0 started.` と表示されました）。

```bash
source ~/raid.env
sudo mdadm --create /dev/md0 --level=1 --raid-devices=2 --metadata=1.2 --bitmap=internal missing "${SSD_B}-part2"
cat /proc/mdstat
```

`md0 : active raid1` と `[2/1] [_U]`（2台中1台で稼働）が表示されれば成功です。`--bitmap=internal` を付けておくと、切り離したディスクを戻したときに差分だけを同期するので、第11章の検証が速く済みます。

2. ext4でフォーマットします。

```bash
sudo mkfs.ext4 -L rootfs-md /dev/md0
```

3. RAIDの定義を mdadm.conf に登録します。二重登録を防ぐため、先に `ARRAY` 行がないことを確認します（この登録は1回だけ行います）。

```bash
if grep -q '^ARRAY' /etc/mdadm/mdadm.conf; then echo "ARRAY行がすでにあります。中止して内容を確認してください"; grep '^ARRAY' /etc/mdadm/mdadm.conf; else sudo mdadm --detail --scan | sudo tee -a /etc/mdadm/mdadm.conf; fi
```

`ARRAY /dev/md0 metadata=1.2 UUID=…` のような1行が表示されれば登録できています。

4. initramfsを作り直し、mdadmが組み込まれたことを確認します。

```bash
sudo update-initramfs -u -k all
ls -l --time-style=long-iso /boot/firmware/initramfs*
lsinitramfs /boot/firmware/initramfs_2712 | grep -E 'mdadm'
lsinitramfs /boot/firmware/initramfs_2712 | grep -E '/(raid1|md-mod)\.ko'
rm -rf /tmp/ird; mkdir -p /tmp/ird && unmkinitramfs /boot/firmware/initramfs_2712 /tmp/ird && find /tmp/ird -path '*etc/mdadm/mdadm.conf' -exec grep -H '^ARRAY' {} \;
```

確認するポイントは次のとおりです。

- `initramfs_2712` の更新日時が、たった今の時刻になっている
- `mdadm` 本体（`usr/sbin/mdadm`）と `etc/mdadm/mdadm.conf` が一覧に出てくる
- RAID1 のカーネルモジュール `raid1.ko`（`.ko.xz` の場合もあります）が入っている
- initramfs の中の `mdadm.conf` に、手順3で登録した `ARRAY` 行が入っている

参考：Raspberry Pi OS の initramfs は `MODULES=dep`（今の環境に必要なモジュールだけを入れる設定）なので、作り直すと元のファイルよりサイズが小さくなることがあります（作者の実機では約23MB → 約19MB）。上の確認で `raid1.ko` が入っていれば問題ありません。

どちらかでも満たさない場合は、次の章へ進まないでください。そのまま進むと、起動時にRAIDを組み立てられずに止まります。

## 第8章 ルートを /dev/md0 へコピーし、起動先を切り替える

この章がいちばん大事な作業です。この段階では SSD-A の元の `/` には手を付けないので、失敗しても第12章の手順で元に戻せます。

1. `/dev/md0` をマウントし、`/` を丸ごとコピーします（1回目）。`-x` を付けているので、`/proc` や `/boot/firmware` など別のファイルシステムの中身はコピーされず、空のフォルダだけが作られます。
   - スワップ用のファイル `/var/swap`（約2GB）も一緒にコピーされます。Raspberry Pi OS の rpi-swap が zram の退避先として使うファイルで、RAID 上に置かれても問題ありません（むしろスワップも二重化されます）。

```bash
sudo mkdir -p /mnt/newroot
sudo mount /dev/md0 /mnt/newroot
sudo rsync -aAXHx --numeric-ids --info=progress2 / /mnt/newroot/
```

2. LCDとRGBのサービスを止め、差分をもう一度コピーします（2回目）。1回目のコピー中に書き換わったファイルを拾うためです。ブラウザなどのアプリも閉じておきましょう。

```bash
sudo systemctl stop lcd_script.service rgb_control.service
sudo rsync -aAXHx --numeric-ids --delete --info=progress2 / /mnt/newroot/
```

3. 新しいルートの fstab を書き換えます。変更するのは次の2点です。
   - `/` の行：古い `PARTUUID=…-02` を `UUID=<md0のUUID>` に置き換える
   - `/boot/firmware` の行：`nofail` を付ける。SSD-A が故障して SSD-B から起動したときに、このマウントの失敗で緊急モードに入らないようにするためです

```bash
NEW_ROOT_UUID=$(sudo blkid -s UUID -o value /dev/md0)
echo "NEW_ROOT_UUID=${NEW_ROOT_UUID}"
sudo cp /mnt/newroot/etc/fstab /mnt/newroot/etc/fstab.bak
sudo sed -i -E "s|^[^#[:space:]]+([[:space:]]+/[[:space:]])|UUID=${NEW_ROOT_UUID}\1|" /mnt/newroot/etc/fstab
sudo sed -i -E '/[[:space:]]\/boot\/firmware[[:space:]]/ s/defaults/defaults,nofail,x-systemd.device-timeout=10s/' /mnt/newroot/etc/fstab
cat /mnt/newroot/etc/fstab
```

次のような形になっていればOKです（`proc` の行はそのままです）。

```
PARTUUID=xxxxxxxx-01  /boot/firmware  vfat  defaults,nofail,x-systemd.device-timeout=10s  0  2
UUID=<md0のUUID>      /               ext4  defaults,noatime  0  1
```

4. 起動設定（cmdline.txt）をバックアップしてから、`root=` を md0 に変えます。

```bash
sudo cp /boot/firmware/cmdline.txt /boot/firmware/cmdline.txt.bak
sudo sed -i -E "s|root=[^ ]+|root=UUID=${NEW_ROOT_UUID}|" /boot/firmware/cmdline.txt
cat /boot/firmware/cmdline.txt
```

`root=UUID=<md0のUUID>` と `rootwait` が含まれ、全体が1行のままであればOKです。

5. ブート領域を SSD-B（BOOTFS2）へコピーします。ブートローダーがどちらのSSDを読んでも同じ設定で起動するようにするためです。FATには所有者の情報がないので、`-a` ではなく `-rt` を使います。

```bash
source ~/raid.env
sudo mkdir -p /mnt/bootfs2
sudo mount "${SSD_B}-part1" /mnt/bootfs2
sudo rsync -rt --delete --modify-window=2 /boot/firmware/ /mnt/bootfs2/
cat /mnt/bootfs2/cmdline.txt
sudo umount /mnt/bootfs2
```

6. マウントを解除して再起動します。

```bash
sudo umount /mnt/newroot
sudo reboot
```

7. 再起動したら、RAIDから起動していることを確認します。

```bash
findmnt /
findmnt /boot/firmware
cat /proc/mdstat
```

`/` が `/dev/md0`、`/boot/firmware` が SSD-A の第1パーティションで、md0 が `[2/1] [_U]` であれば成功です。

LCDの「ROM」欄も md0 の容量に変わりますが、2枚が同じ容量のSSDなので、変化はわずかです（作者の実機では Total が 234.2GB → 233.0GB。RAIDの管理情報とビットマップの分だけ小さくなります）。動画では、第3章の時点の表示と並べると違いが分かります。

起動しない場合は、第12章の「第8章で起動しなくなったとき」を参照してください。

## 第9章 SSD-AをRAIDに合流させて完全なミラーにする

第8章の古い `/` は、ここで消えます。**第8章の手順7で `/` が `/dev/md0` になっていることを確認してから**進めてください。

1. SSD-A の第2パーティションがどこにもマウントされていないことを確認します。

```bash
source ~/raid.env
findmnt /
lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINTS "$SSD_A" "$SSD_B"
```

2. 古いファイルシステムの情報を消し、RAIDに追加します。

```bash
sudo wipefs -a "${SSD_A}-part2"
sudo mdadm /dev/md0 --add "${SSD_A}-part2"
```

2枚の第2パーティションは同じサイズなので、「容量不足」で追加を断られることはありません。

3. 同期（リビルド）の進み具合を確認します。`Ctrl + C` で表示を終了します。

```bash
watch -n 5 cat /proc/mdstat
```

`recovery = XX.X%` が進み、`[2/2] [UU]` になれば完了です。約238GiBを丸ごとコピーするので、目安は数十分です（SSDとPCIeスイッチの速度によります）。同期中も通常どおり使えます。動画では、ここを早送りすると分かりやすいです。

4. 完了後の状態を確認します。

```bash
sudo mdadm --detail /dev/md0
```

`State : clean`、`Active Devices : 2`、`Working Devices : 2` で、下の一覧に2つのパーティションが `active sync` と表示されていれば完成です。

補足：mdadm.conf と initramfs をここで更新し直す必要はありません。mdadm.conf に書いたのはRAIDのUUIDだけで、メンバーを追加しても変わらないためです。

## 第10章 ブート領域（/boot/firmware）を自動で同期する

カーネルや config.txt が更新されると、SSD-A 側のブート領域だけが新しくなります。そのまま SSD-A が壊れると、SSD-B からは古いカーネルで起動しようとして失敗します。そこで、次の3つのタイミングで SSD-B 側へ自動で同期します。

| タイミング | 仕組み |
| --- | --- |
| `apt` でパッケージを入れたり更新したりした直後 | apt のフック |
| 起動から10分後と、1日1回 | systemd のタイマー |
| config.txt などを手で編集した後 | `sudo sync-bootfs` を手で実行 |

1. 同期スクリプトを作ります。RAIDのメンバー情報から同期先を探すので、デバイス名が入れ替わっても正しく動きます。また、RAIDから外れているディスク（同期中を含む）には書き込みません。

```bash
sudo tee /usr/local/sbin/sync-bootfs > /dev/null <<'EOF'
#!/bin/bash
# /boot/firmware の内容を、RAID(md0)を構成するもう一方のSSDの第1パーティションへ複製する
set -euo pipefail

SRC=/boot/firmware
MD=/dev/md0
MNT=/run/sync-bootfs

# 同時に2つ動かないようにする
exec 9>/run/sync-bootfs.lock
flock -n 9 || exit 0

cleanup() {
  if mountpoint -q "$MNT"; then umount "$MNT"; fi
  rmdir "$MNT" 2>/dev/null || true
}
trap cleanup EXIT

SRC_DEV=$(findmnt -no SOURCE "$SRC" || true)
if [ -z "$SRC_DEV" ]; then
  echo "[sync-bootfs] $SRC がマウントされていないため、何もしません"
  exit 0
fi
SRC_DEV=$(readlink -f "$SRC_DEV")

# md0 で「active sync」のメンバーが載っているSSDの第1パーティションのうち、
# 今マウントしている側以外へ同期する
for member in $(mdadm --detail "$MD" | awk '/active sync/ {print $NF}'); do
  disk=$(lsblk -ndo PKNAME "$member")
  dst=$(readlink -f "/dev/${disk}p1")
  [ "$dst" = "$SRC_DEV" ] && continue
  [ -b "$dst" ] || continue
  mkdir -p "$MNT"
  mount -t vfat "$dst" "$MNT"
  rsync -rt --delete --modify-window=2 "$SRC/" "$MNT/"
  sync
  umount "$MNT"
  echo "[sync-bootfs] $SRC_DEV -> $dst を同期しました"
done
EOF
sudo chmod 0755 /usr/local/sbin/sync-bootfs
```

2. 手で実行して、動作を確認します。

```bash
sudo sync-bootfs
```

`/dev/nvme?n1p1 -> /dev/nvme?n1p1 を同期しました` と表示されれば成功です。

3. apt のフックを登録します。

```bash
sudo tee /etc/apt/apt.conf.d/99-sync-bootfs > /dev/null <<'EOF'
DPkg::Post-Invoke { "if [ -x /usr/local/sbin/sync-bootfs ]; then /usr/local/sbin/sync-bootfs || true; fi"; };
EOF
```

4. systemd のサービスとタイマーを登録します。

```bash
sudo tee /etc/systemd/system/sync-bootfs.service > /dev/null <<'EOF'
[Unit]
Description=Sync /boot/firmware to the other RAID1 SSD
After=local-fs.target

[Service]
Type=oneshot
ExecStart=/usr/local/sbin/sync-bootfs
EOF

sudo tee /etc/systemd/system/sync-bootfs.timer > /dev/null <<'EOF'
[Unit]
Description=Sync /boot/firmware daily

[Timer]
OnBootSec=10min
OnCalendar=daily
Persistent=true

[Install]
WantedBy=timers.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now sync-bootfs.timer
systemctl list-timers sync-bootfs.timer
```

5. apt のフックが動くことを確認します。何か小さなパッケージを入れ直すと、最後に同期のメッセージが表示されます。

```bash
sudo apt-get install --reinstall -y dosfstools
```

## 第11章 本当にRAID1になったか検証する（動画の見せ場）

「状態を見る → 中身が一致しているか確かめる → 片方を壊しても動くか確かめる」の順に、段階的に検証します。どの検証も、始める前に `[2/2] [UU]` であることを確認してください。

撮影するときや、画面で起動を確かめたいときは、第3章の「Tips：モニターなしでデスクトップを見る（VNC）」でVNCを有効にしておくと便利です。11-4・11-5 で、SSDを1枚抜いてもデスクトップまで起動する様子をそのまま見せられます。ただし `(initramfs)` で止まった場合に備えて、11-5 ではモニターとキーボードも用意しておいてください。

### 11-1 構成を見る

```bash
source ~/raid.env
lsblk -o NAME,SIZE,FSTYPE,LABEL,MOUNTPOINTS
cat /proc/mdstat
sudo mdadm --detail /dev/md0
sudo mdadm --examine "${SSD_A}-part2" "${SSD_B}-part2" | grep -E 'Array UUID|Device Role|Array State|Events'
```

2枚とも同じ `Array UUID` と `Events` を持ち、`Array State : AA` であれば、同じRAIDの正常なメンバーです。LCDの「ROM」欄が md0 の容量になっていることも、ここで映しておくと良いです。

### 11-2 2枚の中身が一致しているか確かめる

md に2枚を全領域読み比べさせます。

```bash
echo check | sudo tee /sys/block/md0/md/sync_action
watch -n 5 cat /proc/mdstat      # check = XX.X% が終わるまで待つ
cat /sys/block/md0/md/mismatch_cnt
```

`mismatch_cnt` が `0` であれば、2枚の中身は完全に一致しています。

### 11-3 ソフト的に片方を壊してみる（電源を入れたまま行う）

1. テスト用のファイルを作ります。

```bash
echo "RAID1 test $(date)" | sudo tee /root/raid-test.txt
```

2. SSD-B を故障したことにして、切り離します。

```bash
sudo mdadm /dev/md0 --fail "${SSD_B}-part2"
cat /proc/mdstat                   # [2/1] と (F) が表示される
sudo cat /root/raid-test.txt       # そのまま読める
echo "degraded write $(date)" | sudo tee -a /root/raid-test.txt
sudo mdadm /dev/md0 --remove "${SSD_B}-part2"
```

3. 戻して同期します。bitmap のおかげで、切り離していた間の差分だけが短時間で同期されます。

```bash
sudo mdadm /dev/md0 --re-add "${SSD_B}-part2" || sudo mdadm /dev/md0 --add "${SSD_B}-part2"
watch -n 2 cat /proc/mdstat        # [UU] に戻るまで待つ
```

### 11-4 SSD-Bを物理的に抜いて起動する

1. `sudo poweroff` でシャットダウンし、電源ケーブルを抜いてから SSD-B を外します。
2. 起動して、次を確認します。

```bash
findmnt /
findmnt /boot/firmware
cat /proc/mdstat                   # [2/1] で動いている
sudo cat /root/raid-test.txt
```

3. シャットダウンして SSD-B を元のスロットに戻し、起動します。一度外れたディスクは自動では戻らないことが多いので、`[2/1]` のままなら手で戻します。

```bash
source ~/raid.env
cat /proc/mdstat
sudo mdadm /dev/md0 --re-add "${SSD_B}-part2" || sudo mdadm /dev/md0 --add "${SSD_B}-part2"
watch -n 2 cat /proc/mdstat        # [UU] に戻るまで待つ
sudo sync-bootfs
```

### 11-5 SSD-Aを物理的に抜いて起動する（いちばんの見せ場）

SSD-B の BOOTFS2 から起動し、RAIDの片側だけでOSが動くことを確かめます。

1. シャットダウンし、電源ケーブルを抜いてから SSD-A を外します。
2. 起動して、次を確認します。

```bash
findmnt /                          # /dev/md0
cat /proc/mdstat                   # [2/1]
findmnt /boot/firmware || echo "/boot/firmware not mount"
sudo cat /root/raid-test.txt
```

`/boot/firmware not mount` と表示されるのは想定どおりです（Raspberry Pi OS に日本語フォントを入れていないと日本語が表示できないため、メッセージは英語にしています）。

**実機の結果**：SSD-B を右スロット（HD1）に挿したまま、SSD-A を抜いて電源を入れると、`(initramfs)` で止まらずにデスクトップまで自動で起動しました。mdstat は `nvme0n1p2[1]` だけの `[2/1] [_U]`（SSD-B は Device Role 1 のため `[_U]`）、テスト用のファイルも2行とも残っていました。PiTower の前面LCDが表示されることで、ログインする前から起動したと分かります。

`/boot/firmware` がマウントされていないのは、fstab が SSD-A のブート領域を指しているためで、想定どおりです（`nofail` のおかげで起動は止まりません）。**この状態では `apt upgrade` をしないでください。**

3. シャットダウンして SSD-A を戻し、起動してから SSD-A をRAIDに戻します。

```bash
source ~/raid.env
sudo mdadm /dev/md0 --re-add "${SSD_A}-part2" || sudo mdadm /dev/md0 --add "${SSD_A}-part2"
watch -n 2 cat /proc/mdstat        # [UU] に戻るまで待つ
findmnt /boot/firmware
sudo sync-bootfs
```

うまくいかないときは、次の2つを試してください。

- **電源を入れても起動しない**：SSD-B を、第3章で SSD-A が起動できたスロットへ移して試してください。
- **画面が `(initramfs)` の入力待ちで止まる**：RAIDが1台欠けのため、自動で起動されなかった状態です。次を入力してください。

```bash
cat /proc/mdstat
mdadm --run /dev/md0 || mdadm --assemble --scan --run
exit
```

この2つの挙動は実機で確かめる必要がある点です。どうなったかをそのまま動画で紹介すると、視聴者にとって役に立つ情報になります。

### 11-6 電源ボタンで終了してもRAIDが壊れないか確かめる

PiTower の電源ボタンでシャットダウンすると、終了処理の途中で電源管理チップに電源オフの信号が送られます。RAIDが正しく停止する前に電源が落ちていないかを確かめます。

1. 電源ボタンを3〜5秒長押ししてシャットダウンし、もう一度起動します。
2. 起動したら、すぐに次を確認します。

```bash
cat /proc/mdstat
sudo mdadm --detail /dev/md0 | grep -E 'State :|Events'
```

`resync` が始まっておらず、`State : clean` であれば問題ありません。もし `resync` が始まっていた場合も、bitmap のおかげで短時間で終わりますが、結果は動画で紹介する価値があります。

**実機の結果**：電源ボタンで終了してから起動した直後も `[2/2] [UU]` のままで、`resync` は始まらず `State : clean` でした。PiTower の電源ボタンでの終了は、RAIDを正しく停止してから電源を切っています。

検証が終わったら、テストファイルを削除しておきます（`sudo rm /root/raid-test.txt`）。

## 第12章 運用・SSD交換・ロールバック

### 日常の確認

| やること | コマンド |
| --- | --- |
| RAIDの状態を見る（`[UU]` なら正常、`[U_]` や `[_U]` なら片方が外れている） | `cat /proc/mdstat` |
| RAIDの詳しい状態を見る | `sudo mdadm --detail /dev/md0` |
| config.txt や cmdline.txt を手で編集した後に、もう一方のSSDへ同期する | `sudo sync-bootfs` |
| 同期の履歴を見る | `journalctl -u sync-bootfs.service -n 20 --no-pager` |

### SSD-Bが壊れたとき

1. まだRAIDに残っていれば切り離し、シャットダウンします。

```bash
source ~/raid.env
sudo mdadm /dev/md0 --fail "${SSD_B}-part2" --remove "${SSD_B}-part2"
sudo poweroff
```

2. 今のSSDと同じ容量（256,060,514,304 バイト）以上の新しいSSDに交換して起動します。公称250GBのSSDは容量が足りないことが多いので、256GB以上を選んでください。第5章の手順6と同じ方法で固定パスを調べ、`~/raid.env` の `SSD_B` を書き換えます。
3. パーティションを作り、RAIDに追加します。同期が終わったらブート領域も同期します。

```bash
source ~/raid.env
sudo wipefs -a "$SSD_B"
sudo sfdisk -d "$SSD_A" | grep -v '^label-id' | sudo sfdisk "$SSD_B"
sudo udevadm settle
sudo mkfs.vfat -F 32 -n BOOTFS2 "${SSD_B}-part1"
sudo mdadm /dev/md0 --add "${SSD_B}-part2"
watch -n 5 cat /proc/mdstat        # [UU] になるまで待つ
sudo sync-bootfs
```

### SSD-Aが壊れたとき

SSD-B から起動します（第11章 11-5 と同じ状態）。fstab の `/boot/firmware` は壊れた SSD-A を指しているので、SSD-B の第1パーティションを指すように書き換えます。

1. シャットダウンし、今のSSDと同じ容量（256,060,514,304 バイト）以上の新しいSSDに交換して起動します。固定パスを調べ、`~/raid.env` の `SSD_A` を新しいSSDに書き換えます。
2. `/boot/firmware` を SSD-B 側でマウントするように変更します。

```bash
source ~/raid.env
P1=$(sudo blkid -s PARTUUID -o value "${SSD_B}-part1")
sudo cp /etc/fstab /etc/fstab.bak
sudo sed -i -E "s|^PARTUUID=[^[:space:]]+([[:space:]]+/boot/firmware[[:space:]])|PARTUUID=${P1}\1|" /etc/fstab
cat /etc/fstab
sudo systemctl daemon-reload
sudo mount /boot/firmware
findmnt /boot/firmware
```

3. 新しいSSDにパーティションを作り、RAIDに追加します。同期が終わったら、ブート領域を新しいSSDへ同期します。

```bash
sudo wipefs -a "$SSD_A"
sudo sfdisk -d "$SSD_B" | grep -v '^label-id' | sudo sfdisk "$SSD_A"
sudo udevadm settle
sudo mkfs.vfat -F 32 -n bootfs "${SSD_A}-part1"
sudo mdadm /dev/md0 --add "${SSD_A}-part2"
watch -n 5 cat /proc/mdstat        # [UU] になるまで待つ
sudo sync-bootfs
```

これ以降は SSD-B のブート領域がマウントされ、SSD-A 側へ同期されます。役割が入れ替わるだけで、運用方法は変わりません。

### 第8章で起動しなくなったとき（ロールバック）

第8章では、SSD-A の元の `/` と fstab には手を付けていません。そのため、cmdline.txt を戻すだけで元の状態に戻ります。

1. 電源ケーブルを抜き、SSD-A と SSD-B を両方外します。
2. SSD-A を USBケースでPCにつなぎ、`bootfs` ドライブの `cmdline.txt` を削除して、`cmdline.txt.bak` の名前を `cmdline.txt` に変えます。
3. SSD-A だけを PiTower に戻して起動します。元の `/`（SSD-A の第2パーティション）で起動します。
4. 原因を調べます。よくある原因は次の2つです。
   - initramfs に mdadm が入っていない（第7章の手順4を確認）
   - cmdline.txt の `root=` の UUID が `/dev/md0` の UUID と違う（`sudo blkid /dev/md0` で確認）
5. SSD-B を戻し、第6章からやり直します（SSD-B の中身は消してかまいません）。

## 変更履歴

| 日付 | 変更 | 理由 |
| --- | --- | --- |
| 2026-12-13 | 第2章に「2-0 書き込む前に、2枚のSSDの容量をPCで確認する」を追加し、2-1 の手順1に書き込み先の確認を追加 | SSD-B ≥ SSD-A は構成の前提だが、従来は第6章まで確認していなかった。逆だと第2〜5章のやり直しになるため、最初にPCで実バイト数を確認する。また Imager の書き込みはSSDを消去するので、対象を確認してから書き込む |
| 2026-12-13 | SSDの容量の記述を実測値に修正（第0章の表、第2章見出し、第5章の lsblk の説明と raid.env のコメント、第6章冒頭、第9章の同期量、第12章の交換用SSDの条件）。「SSD-B 末尾の約6GB未使用」を削除 | 2-0 の確認で、ラベル250GBのSSD-Aもラベル256GBのSSD-Bも 256,060,514,304 バイトで同じ容量だと分かったため。交換用SSDの条件「250GB以上」では、一般的な250GB品（約250,059,350,016 バイト）が容量不足になる |
| 2026-12-13 | 第0章に使用したSSDの型番を追記 | 視聴者が同じ構成を再現できるようにするため |
| 2026-12-13 | 第3章に「アップデート前にブートローダーの版と設定を記録する」手順を追加（以降の手順番号を1つずつ繰り下げ） | 実機で EEPROM 更新なしに直接起動できたため、その条件（出荷時の版・BOOT_ORDER・PCIE_PROBE）を記録して動画で紹介する。apt full-upgrade 後は EEPROM が自動更新され得るので、記録はアップデート前に行う必要がある |
| 2026-12-13 | 第3章 手順3の版の確認を `rpi-eeprom-update` から `vcgencmd bootloader_version` に変更し、注意書きと実機の結果を追記 | 実機で `rpi-eeprom-update` が `[y/N]` の確認を出し、確認のつもりで更新の準備まで進んでしまったため。版を見るだけなら確認の出ないコマンドを使う |
| 2026-12-13 | 第3章 手順5の確認ポイントに、PARTUUID が書き込み直後から変わる旨の注記を追加 | 実機で、書き込み直後の `0d94cc0e-02` が初回起動後に `46146a62-02` へ変わった。Raspberry Pi OS の初回起動処理がディスクIDを作り直すためで、正常な動作 |
| 2026-12-13 | 第8章 手順1に `/var/swap` の扱いを注記 | 実機の Raspberry Pi OS では、スワップが zram0＋退避用ファイル `/var/swap`（loop0 経由）の構成だった。rsync でそのままコピーしてよいことを明記する。なお fstab は proc・`/boot/firmware`・`/` の3行のみで、第8章の sed がそのまま使える形であることを確認済み |
| 2026-12-13 | 第4章 手順2・3のブロックの先頭に `cd "$HOME/PiTowerGen2"` を追加し、「同じターミナルのまま」の条件を外した | 手順2・3は相対パスでファイルを指定しており、ログインし直すとフォルダの位置が変わって失敗するため。変数 `PYTHON_SITE_PACKAGES` はもともと手順2の先頭で設定しているので、各ブロックが単独で動くようになる |
| 2026-12-13 | 第5章 手順6の除外条件に `*/nvme-nvme.*` を追加し、実機の出力例を追記。手順4に、SSDの見分け方とシリアル番号の注意、実機のPCIeスイッチの型番を追記 | 実機では `/dev/disk/by-id/` に `nvme-nvme.<ベンダーID>-<シリアル16進>-<型番16進>-00000001` という別名もあり、従来の条件では1枚につき2行表示された。想定した `*_1` の名前は作られなかった。また Netac はラベルのシリアル番号とOS上のシリアル番号が異なっていた |
| 2026-12-13 | 第7章 手順1に「確認が出ないこともある」と追記。手順3の ARRAY 行の確認と登録を、ARRAY 行がすでにあれば登録しない1行のコマンドに変更 | 実機の mdadm 4.4 では `Continue creating array?` の確認が出なかった。また従来の手順3は、確認の結果にかかわらず2行目で登録してしまう書き方で、二重登録を防げていなかった |
| 2026-12-13 | 第7章 手順4の確認に、`raid1.ko` の有無と、initramfs 内の mdadm.conf の `ARRAY` 行の確認を追加 | `grep mdadm` だけでは、起動時にRAIDを組み立てるのに必要な raid1 モジュールと、mdadm.conf の中身を確かめられないため。実機の initramfs は `MODULES=dep` で、作り直すとサイズが約23MB→約19MBに減ったので、必要なものが入っているかを明示的に確認する |
| 2026-12-13 | 第3章・第8章・第11章の `findmnt / /boot/firmware` を、`findmnt /` と `findmnt /boot/firmware` の2行に分けた。第8章 手順7に LCD の ROM 欄の変化がわずかである旨を追記 | `findmnt` に引数を2つ渡すと「SOURCE が `/` で TARGET が `/boot/firmware` のマウント」を探す意味になり、何も表示されない（実機で確認）。また2枚が同容量のため、ROM 欄の変化は 234.2GB→233.0GB と小さかった |
| 2026-12-13 | 第10章 sync-bootfs の `lsblk -no PKNAME` を `lsblk -ndo PKNAME` に変更 | パーティションの上に md0 がある状態で `lsblk -no PKNAME <パーティション>` を実行すると、子の md0 の行（親名 = そのパーティション）も一緒に出力され、2行になる。その結果、同期先のパスが壊れて同期できない。`-d` を付けて、指定したデバイス自身の行だけを出す |
| 2026-12-13 | 第3章の最後に「Tips：モニターなしでデスクトップを見る（VNC）」を追加し、第11章の冒頭から参照 | 視聴者の多くはGUIで試すと考えられ、撮影でもSSDを抜いたあとにデスクトップまで起動する様子を見せたいため。実機（2026-12 版）では `do_vnc_resolution` で cmdline.txt は変わらなかったが、念のため sync-bootfs を案内する |
| 2026-12-16 | 第11章 11-5 の確認コマンドの echo のメッセージを英語（`/boot/firmware not mount`）に変更し、実機の結果を追記 | Raspberry Pi OS のデスクトップのターミナルは、日本語フォントを入れていないと日本語を表示できず、撮影でそのまま使えなかったため（実機でユーザーが英語に変更）。また、右スロットの SSD-B だけで、`(initramfs)` で止まらずに自動で起動することを実機で確認したため |
| 2026-12-16 | 第11章 11-6 に実機の結果を追記 | 電源ボタンで終了しても resync が始まらず clean だったことを実機で確認し、未確認だった点の答えを手順書に残すため |
| 2026-12-19 | 第5章の作者のSSDのシリアル番号（注意書きと by-id の出力例の計3か所）を一部伏せ字にした | YouTube の視聴者に公開するため。1台ごとの識別番号は公開する必要がなく、伏せても「ラベルとOS上の番号が違う」という注意の意味は変わらない |
