# Linux 7.3.8 用の移植パッチ（2026-12-13・実機稼働中）

mainline **v7.3.8**（7.3 系の stable）に当てると Qua Station（RTD1295）で起動する一連のパッチです。
実機で `7.3.8-7x10m` として稼働中です（SATA root・USB 3.0/2.0・USB-LAN 1000 Mb/s・Wi-Fi 5 GHz / 2.4 GHz・Docker 13 コンテナを確認）。

[`../patches-7.3.0/`](../patches-7.3.0/) の 8 本は v7.3.8 にも衝突なしで当たります。これに `0009` を足しただけです。

| ファイル | 内容 |
|---|---|
| `0001`〜`0008` | 7.3.0 用と同じ（中身の説明は [`../patches-7.3.0/README.md`](../patches-7.3.0/README.md)） |
| `0009` | DTS のコメント修正のみ（USB の `clk_en_usb` の開け方と、VBUS の GPIO とポートの対応の記述が誤っていたのを直した）。動作は変わりません |
| `../config-7.3.8-7x10m` | 実機で動かしている `.config`（稼働中カーネルの `/proc/config.gz` そのもの。`CONFIG_INITRAMFS_SOURCE` だけ `kernel/initramfs` に置き換え）。`CONFIG_INITRAMFS_SOURCE` と `CONFIG_CMDLINE` の `root=` は自分の環境に合わせること。7x07 からの変更は下表 |

### `config-7.3.0-7x07` からの変更

| 種類 | 項目 |
|---|---|
| 機能（7x10） | `CONFIG_USB_EHCI_HCD_PLATFORM=m` / `CONFIG_USB_OHCI_HCD_PLATFORM=m`（本体 USB 2.0 口の EHCI/OHCI） |
| 機能（7x09） | 光学ドライブ・ISO: `CONFIG_CDROM=m` / `CONFIG_BLK_DEV_SR=m` / `CONFIG_CHR_DEV_SG=m` / `CONFIG_JOLIET=y` / `CONFIG_ZISOFS=y` |
| 機能（7x08） | ポリシールーティング: `CONFIG_IP_MULTIPLE_TABLES=y`（連動して `CONFIG_NET_VRF` の行が出る） |
| 版の違い（7.3.0→7.3.8） | `ARM64_WORKAROUND_BROKEN_AMU_CORECNT` / `ARM64_ERRATUM_2738461` / `HAVE_EXIT_THREAD` が増え、`INTEL_SSEI` / `SATA_INIC162X` が消えた |
| 生成環境の違い | `CC_VERSION_TEXT` などコンパイラ由来の行（kernel.org の GCC 16.2.0 で生成）、`RUSTC_*`（rustc の無い環境）、`OPENSSL_SUPPORTS_ML_DSA`。`olddefconfig` で手元の環境に合わせて書き換わる |

## 当て方

```bash
git clone --depth=1 -b v7.3.8 https://github.com/gregkh/linux.git linux-7.3
cd linux-7.3
git am --3way ../patches-7.3.8/*.patch          # 素の v7.3.8 に 9 本すべて当たることを確認済み（2026-12-13）
cp ../config-7.3.8-7x10m .config
# CONFIG_INITRAMFS_SOURCE（kernel/initramfs の絶対パス）と root= を自分の環境に直す
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- olddefconfig
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- LOCALVERSION=-7x10m -j4 Image dtbs modules   # 実機は 7.3.8-7x10m
```

## 再現ビルドの確認

このパッチ・設定・initramfs から、別々の 2 環境（クラウドの VM と手元の Ubuntu 24.04 コンテナ）で
`Image`・`vmlinux`・DTB・モジュール 416 個がビット単位で一致することを確認し、その片方で焼いたカーネルで実機を起動しています。
一致させるには、コンパイラ（kernel.org の GCC 16.2.0 nolibc）・作業ディレクトリの絶対パス・
`LOCALVERSION`・`KBUILD_BUILD_TIMESTAMP` / `KBUILD_BUILD_USER` / `KBUILD_BUILD_HOST` / `KBUILD_BUILD_VERSION` / `SOURCE_DATE_EPOCH` などをそろえる必要があります。
