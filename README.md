# Qua Station (au HVD1 / RTD1295) — mainline Linux 7.3 / 6.18 LTS + Ubuntu 26.04

> ⚠️ **状態: v0.4.0 (pre-release)**。v0.4.0 は 7.3.8-qua1 の uImage・DTB と、7.3.8 のモジュール入りの rootfs が1つのリリースにそろっていて、これだけで導入できます。この配布セットは稼働中の実機（同じカーネル設定・同じ DTB・同じ構成の手組み rootfs）から再構成したものですが、**配布イメージそのものでの実機起動はまだ検証していません**。試した結果は Issue で知らせてもらえると助かります。

au **Qua Station (HVD1, Realtek RTD1295)** を、ベンダー 4.9 カーネルではなく **mainline Linux**（主系統 **7.3**、安定系統 **6.18 LTS**）と
**Ubuntu 26.04 (arm64)** で動かすための配布セットです。ハードウェアはひととおり Linux から使える状態にしてあります。

## カーネルの系統（2026-10-19〜）

| 系統 | 版 | 位置づけ | 置き場 |
|---|---|---|---|
| **主系統** | **7.3**（`7.3.8-7x10m`・2026-12-13〜） | 実機で稼働中。新しい stable が出たらこの差分を当て直す | 素の v7.3.8 ＋ [`kernel/patches-7.3.8/`](kernel/patches-7.3.8/)（9 本・`git am --3way` で当たることを確認済み）＋ [`kernel/config-7.3.8-7x10m`](kernel/config-7.3.8-7x10m)（実機用）／[`kernel/config-7.3.8-dist`](kernel/config-7.3.8-dist)（v0.3.0 の配布 uImage `7.3.8-qua1` 用・`root=LABEL=qua-root`） |
| 主系統の旧版 | 7.3.0（`7.3.0-7x07`／配布用 `7.3.0-qua1`） | v0.2.0 の uImage（`7.3.0-qua1`） | 素の v7.3 ＋ [`kernel/patches-7.3.0/`](kernel/patches-7.3.0/) ＋ [`kernel/config-7.3.0-7x07`](kernel/config-7.3.0-7x07)（実機用）／[`kernel/config-7.3.0-dist`](kernel/config-7.3.0-dist)（配布 uImage 用・`root=LABEL=qua-root`） |
| 経由 | 7.2.11 | 7.3 の前段。パッチは 7.3 用と `0008` 以外同じ | [`kernel/patches-7.2.11/`](kernel/patches-7.2.11/) |
| 安定系統・戻し先 | 6.18 LTS（`6.18.56`） | v0.1.0 の uImage はこちら。7.x で困ったときの戻り道 | fork [`okura1234/monarch-6.18`](https://github.com/okura1234/monarch-6.18) ブランチ `qua-dist-6.18.56` ＋ [`kernel/config-6.18.52-qua1`](kernel/config-6.18.52-qua1) |

7.x は「素の mainline にパッチを当てる」形、6.18 は「symops/monarch-6.18 の fork」形で、持ち方が違います。
RTD1295 対応は約 1.8 万行のほぼ純粋な追加なので、6.18 → 7.2 は衝突 4 件・API 修正 5 件、7.2 → 7.3 は衝突 0・API 修正 1 件で済みました。
**7.3 にして良くなるところは、この機体では特にありません**（ADS-B の受信もネットワークも同じ）。上げる理由は「次の LTS に乗り換えられる状態を保つ」ことです。

[English README](README.en.md) ／ 解説記事: [Qiita 導入記録（6）配布イメージ公開編](https://qiita.com/kaz32/items/9984c6e11d5331066a3e) ／ [（7）Linux 7.2→7.3 移植編](https://qiita.com/kaz32/items/6e37a54b2a68b7f5e27d)

## 何が動くか

| ハード | 状態 | 備考 |
|---|---|---|
| CPU 4 コア (Cortex-A53) / 2 GB RAM | ✅ | zram swap (768 MB, lz4) ＋ root 上に 2 GB swapfile |
| SATA (内蔵 2.5 インチベイ) | ✅ | **root はここ**。`LABEL=qua-root` で探す |
| USB 3.0 ×2 / 本体 USB 2.0 | ✅ | USB-LAN・USB メモリ・RTL-SDR など |
| Wi-Fi 5 GHz (RTL8812AE, PCIe) | ✅ | mainline `rtl8821ae`。主回線向け |
| Wi-Fi 2.4 GHz (RTL8192EE, PCIe) | ✅ | 予備回線。rx が 1 Mbps に張り付く持病あり |
| Bluetooth (RTL8761ATV, UART H5) | ✅ | 起動時に pinmux と `rtk_hciattach` を自動実行 |
| LTE モデム (ASKEY WWHC060, USB) | 🟡 | 検出は `cdc_ether`/`qmi_wwan`。**作者の機体で mineo（au 回線）の SIM を挿し、LTE でインターネットに出られることを確認**（2026-11・7.3 系）。モデムの USB 構成を MBIM に切り替えて `cdc_mbim`＋`mbimcli` で接続。受信感度は弱め。切り替え・接続の自動化スクリプトは配布 rootfs には入れていない |
| eMMC (8 GB) | ❌ | 6.18 では未認識（ベンダー 4.9 では読めた）。起動にも使わない |
| LED 11 個・COPY ボタン | ✅ | `/sys/class/leds/`。起動完了で HDD LED が赤→緑 |
| 内蔵 GMAC | — | 筐体に RJ45 が無い個体がほとんど。ドライバは載るが link down のまま |
| Mali GPU | — | ヘッドレス前提。未対応 |


## 7.x で 6.18 と違うところ

- Wi-Fi 5 GHz は mainline `rtl8821ae` でそのまま繋がる（6.18 で要ったベンダー `8812ae.ko` へのバインドし直し service は不要）
- 内蔵 GMAC（`r8169soc`）は config で無効。USB-LAN が `eth0` になる（`.network` はドライバ名で一致させているので実害なし）
- Wi-Fi が起動時に無言ハングする問題（上流 rtlwifi の `WQ_UNBOUND` 化）は `0005` で回避
- 2.4 GHz 側の PCIe リンク落ち（6.18 でも起きる個体差）に `0006`/`0007` の自動再トレーニングを追加

## 配布物

| ファイル | 内容 |
|---|---|
| `uImage` | **v0.4.0: カーネル 7.3.8-qua1**（v0.3.0 と同じ）／ v0.2.0: 7.3.0-qua1 ／ v0.1.0: 6.18.52-qua1（安定系統）。いずれも initramfs 内蔵、raw arm64 Image を U-Boot 向けにヘッダ調整済み |
| `QuaStation.dtb` | Qua Station 用 Device Tree |
| `quastation-ubuntu2604-rootfs.tar.gz` | Ubuntu 26.04 root filesystem（モジュール・ファームウェア・起動用サービス込み）。**v0.4.0 のものは 7.3.8-qua1 のモジュール入り**（v0.1.0 のものは 6.18 用） |
| `tools/flash-ssd.sh` | SSD を 1 パーティションで初期化して rootfs を展開 |
| `tools/make-boot-usb.sh` | 起動用 USB メモリ（FAT32, `BOOT`）を作る |

## 導入手順

必要なもの: 2.5 インチ SATA SSD/HDD、USB メモリ（1 GB 以上）、USB-LAN アダプタ（Realtek RTL8153 系推奨）、
作業用 Linux PC（USB-SATA 変換があると楽）。

1. **SSD を作る**（PC で）
   ```bash
   sudo tools/flash-ssd.sh /dev/sdX quastation-ubuntu2604-rootfs.tar.gz   # sdX = SSD。全消去
   ```
   出来上がる SSD はこれだけです（パーティションは 1 つ。swap は区画ではなく root 上の `/swapfile` と zram）:

   ```text
   /dev/sdX   msdos ラベル
   └─ sdX1    ext4  LABEL=qua-root   1MiB〜末尾   ← rootfs。カーネルは cmdline の root=LABEL=qua-root でこれを探す
   ```

   カーネル・DTB は SSD には置きません（U-Boot が読むのは USB の `BOOT` 区画だけ）。
   手で作るなら `parted mklabel msdos mkpart primary ext4 1MiB 100%` → `mkfs.ext4 -L qua-root` → tar 展開（`--keep-directory-symlink --xattrs --xattrs-include='*' --acls` 必須）と同じことです。

   起動 USB 側も 1 区画です:

   ```text
   /dev/sdY   msdos ラベル
   └─ sdY1    FAT32 LABEL=BOOT   uImage / QuaStation.dtb（+ 任意で wpa_supplicant.conf）
   ```
2. **起動 USB を作る**（PC で）
   ```bash
   sudo tools/make-boot-usb.sh /dev/sdY uImage QuaStation.dtb              # sdY = USB メモリ。全消去
   ```
   Wi-Fi を最初から使いたい場合は、この USB に `wpa_supplicant.conf` を置いてください
   （雛形: `overlay/etc/wpa_supplicant/wpa_supplicant.conf.example`）。初回起動時に取り込まれます。
3. SSD をベイに、USB メモリを背面 USB に挿し、**USB-LAN をルーターに繋いで**電源 ON。
   前面左 LED が点灯 → 約 40〜60 秒で HDD LED が赤から緑に変われば起動完了。
4. **ログイン**
   ```bash
   ssh qua@quastation.local        # mDNS。だめならルーターの DHCP 一覧で "quastation" を探す
   ```
   ユーザー `qua` / パスワード `qua`。**初回ログインでパスワード変更を求められます**。`sudo` 可。
   ルーターが無く PC と直結する場合は PC 側を `192.168.1.x` にして `ssh qua@192.168.1.44`。

## 初回起動時に自動で行われること
`qua-firstboot.service` が SSH ホスト鍵の生成、`/swapfile` (2 GB) の作成、BOOT USB 上の `wpa_supplicant.conf` の取り込みを行います。

## 導入したら自分の環境に合わせて直すところ
配布イメージは「どこでもひとまず繋がる」ことを優先した既定値になっています。使い始める前に、次を自分の環境に合わせてください。

1. **パッケージを最新にする**: イメージの Ubuntu パッケージは v0.1.0（2026-10）作成時のままです。初回ログイン後に必ず `sudo apt update && sudo apt full-upgrade` を実行してください。
2. **固定 IP `192.168.1.44` の予備アドレス**: `/etc/systemd/network/11-eth-usb-r8152.network` と `20-any.network` は、DHCP に加えて `192.168.1.44/24` を必ず付けます（ルーター無しで PC と直結するための予備）。LAN が `192.168.1.0/24` で、`.44` を別の機器が使っていると衝突します。不要なら両ファイルの `Address=` 行を消すか、空いているアドレスに変えて `sudo systemctl restart systemd-networkd`。
3. **ホスト名 `quastation`**: 2台以上を同じ LAN に置くと、mDNS の名前（`quastation.local`）がぶつかります。`sudo hostnamectl set-hostname <新しい名前>` と `/etc/hosts` の `127.0.1.1` の行を直してください。
4. **SSH のパスワードログインが有効**: `/etc/ssh/sshd_config.d/10-qua.conf` は `PasswordAuthentication yes` です（初回ログイン用）。公開鍵を `~/.ssh/authorized_keys` に置いてから `no` に変え、`sudo systemctl restart ssh`。
5. **Wi-Fi の国コード**: 配布イメージには無線の規制データ（`wireless-regdb`）が入っていないため、`country=JP` を書いても効かず、全世界共通の最小限の設定（`iw reg get` で `country 00`）で動きます（実機で確認）。国ごとのチャンネルを使うなら `sudo apt install wireless-regdb` の後に再起動してください。国コードを書き換える場所は、BOOT USB に置く前なら `wpa_supplicant.conf` の `country=`、導入後なら `/etc/wpa_supplicant/wpa_supplicant-wlan0.conf` と `-wlan1.conf` の2つです。
6. **BOOT USB に Wi-Fi のパスフレーズが残る**: 取り込んだ `wpa_supplicant.conf` は消されず、USB 上で `wpa_supplicant.conf.imported` に改名されるだけです。この USB は起動のたびに挿しておくものなので、取り込みを確かめたら USB からそのファイルを消してください。
7. **ルートの探し方 `LABEL=qua-root`**: カーネルはラベル `qua-root` のパーティションを root にします。同じラベルのディスクを2本挿さないでください。

## ネットワークの考え方
`systemd-networkd` で **ドライバ名で NIC を判定**しています（`Name=` は使いません。wlan0/wlan1 の割り当ては起動ごとに入れ替わるため）。
優先度: 内蔵 GMAC (10) → USB-LAN (20) → 5 GHz (100) → 2.4 GHz (600) → その他 (1000)。
Wi-Fi は `wpa_supplicant@wlan0` と `@wlan1` の両方に同じ設定を入れます（`/etc/wpa_supplicant/README`）。

## Bluetooth
mainline 6.18 には RTD1295 の pinctrl ドライバが無いため、`qua-uart1-pinmux.service` が起動ごとにレジスタ `0x98007310` を書いて
uart1 のピンを有効化し、`rtk-bluetooth.service` が `rtk_hciattach` で `/dev/ttyS1` に H5 で attach します。`bluetoothctl` で使えます。

## 既知の問題・注意
- **root I/O ハング**（SATA が無言で止まり、ping は通るのに何も exec できなくなる）が稀に起きます。`qua-iowd.service` が検知して
  `sysrq b` で自動再起動します。不要なら `systemctl disable qua-iowd`。
- 5 GHz カード側の PCIe 割り込みがログを埋めることがあります（無害だが `dmesg` が読みにくい）。
- 2.4 GHz カードは受信が 1 Mbps に固着することがあります。SSH は通ります。
- USB-LAN で `rtl_nic/rtl8153a-2.fw` の読み込み失敗が出ますが、無くても動きます（気になるなら `linux-firmware` を入れる）。
- eMMC からの起動は未対応。U-Boot（ベンダー 2015.07）は USB の `uImage`/`QuaStation.dtb` しか読みません。
  シリアルコンソール（内部 UART, 115200）があると `bootcmd` を変えられます。
- タイムゾーンは UTC。`sudo timedatectl set-timezone Asia/Tokyo` で変更。

## 自分でビルドする
```bash
# カーネル 7.3（主系統。ホスト: Ubuntu 26.04 x86_64, gcc-aarch64-linux-gnu）
git clone --depth=1 -b v7.3.8 https://github.com/gregkh/linux.git linux-7.3
(cd linux-7.3 && git am --3way ../kernel/patches-7.3.8/*.patch)
LOCALVERSION=-qua1 build/build-kernel.sh linux-7.3 out/kernel   # 既定 config = kernel/config-7.3.8-dist（root=LABEL=qua-root）
# カーネル 6.18（安定系統）
git clone -b qua-dist-6.18.56 https://github.com/okura1234/monarch-6.18 linux-qua
build/build-kernel.sh linux-qua out/kernel kernel/config-6.18.52-qua1
# rootfs（qemu-user-binfmt が必要）
sudo build/build-rootfs.sh ubuntu-base-26.04.1-base-arm64.tar.gz out/kernel/modules/lib/modules/<release> out/rootfs
```
`DIST_USER` / `DIST_PASS` 環境変数で初期ユーザーを変えられます。

## 中身の出典・謝辞
- カーネル土台: [symops/monarch-6.18](https://github.com/symops/monarch-6.18)（WD My Cloud Home＝同じ RTD1295）。Qua 向けに DTS、SATA クロック/電源、PCIe(MSI 修正)、USB2.0、LED、initramfs を追加
- 参考: Andreas Färber 氏の rtd1295 実験ツリー、kisgezenguz/linux-4.9（ベンダー BSP）
- `rtk_hciattach`: radxa/rtkbt を本機でビルドしたもの
- Wi-Fi ファームウェア: linux-firmware の `rtlwifi/`（再配布可）
- ⚠️ BT ファームウェア `rtlbt/rtl8761a_fw`・`rtl_bt/rtl8761a_fw.bin`: **本機 eMMC の Android 領域から取り出したもの**（linux-firmware 収録の `rtl8761a_fw.bin` とは別物・ハッシュ不一致）。再配布の可否は各自判断。差し替える場合は linux-firmware 版を同名で置く（動作未確認）

## ライセンス
カーネル・スクリプトは GPL-2.0。ファームウェアは各ベンダーのライセンスに従います。
