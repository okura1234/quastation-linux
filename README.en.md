# Qua Station (au HVD1 / RTD1295) — mainline Linux 7.3 / 6.18 LTS + Ubuntu 26.04

> ⚠️ **Status: v0.4.0 (pre-release).** v0.4.0 bundles the 7.3.8-qua1 uImage/DTB and a rootfs with the 7.3.8 modules — everything needed in one release. Rebuilt from a running unit (same kernel config, same DTB, hand-built rootfs of the same shape), but **this exact image has not yet been boot-tested on hardware**. Reports welcome via Issues.

Distribution kit that runs the au **Qua Station (HVD1, Realtek RTD1295)** on **mainline Linux 7.3** (old line: 6.18 LTS) with
**Ubuntu 26.04 (arm64)** instead of the vendor 4.9 kernel. All on-board hardware that is reachable from Linux is enabled.

Japanese walkthrough: [Qiita (6)](https://qiita.com/kaz32/items/9984c6e11d5331066a3e)

## Kernel lines (since 2026-10-19)

| line | version | role | where |
|---|---|---|---|
| **main** | **7.3** (`7.3.8-7x10m`, since 2026-12-13) | running on the real box; re-applied onto each new stable | vanilla v7.3.8 + [`kernel/patches-7.3.8/`](kernel/patches-7.3.8/) (9 patches, verified with `git am --3way`) + `kernel/config-7.3.8-7x10m` (device) / `kernel/config-7.3.8-dist` (v0.3.0 distributed uImage `7.3.8-qua1`, `root=LABEL=qua-root`) |
| main (previous) | 7.3.0 (`7.3.0-7x07` / distributed as `7.3.0-qua1`) | the v0.2.0 uImage (`7.3.0-qua1`) | vanilla v7.3 + [`kernel/patches-7.3.0/`](kernel/patches-7.3.0/) + `kernel/config-7.3.0-7x07` (device) / `kernel/config-7.3.0-dist` (distributed uImage, `root=LABEL=qua-root`) |
| stable / fallback | 6.18 LTS | the v0.1.0 uImage | fork [`okura1234/monarch-6.18`](https://github.com/okura1234/monarch-6.18), branch `qua-dist-6.18.56` |

Nothing gets noticeably better on this box with 7.3; the point is staying on a line that can move to the next LTS.

## Hardware status
CPU 4× A53 / 2 GB ✅ · SATA bay ✅ (root lives here, found by `LABEL=qua-root`) · USB 3.0 ×2 + USB 2.0 ✅ · Wi-Fi 5 GHz RTL8812AE ✅ (`rtl8821ae`) ·
Wi-Fi 2.4 GHz RTL8192EE ✅ (rx can stick at 1 Mbps) · Bluetooth RTL8761ATV ✅ (auto pinmux + `rtk_hciattach`) · LTE modem 🟡 (data over LTE confirmed on the author's unit with a mineo/au SIM after switching the modem's USB composition to MBIM — `cdc_mbim` + `mbimcli`; weak reception; the automation is not in the rootfs) ·
eMMC ❌ (not detected on 6.18; vendor U-Boot only boots from USB anyway) · 11 LEDs + COPY button ✅ · internal GMAC — (no RJ45 on most units) · Mali GPU — (headless).

## Files
`uImage` (v0.4.0 = v0.3.0: kernel 7.3.8-qua1 / v0.2.0: 7.3.0-qua1 / v0.1.0: 6.18.52-qua1, with built-in initramfs, header patched for the vendor U-Boot), `QuaStation.dtb`,
`quastation-ubuntu2604-rootfs.tar.gz` (v0.4.0: with 7.3.8-qua1 modules; v0.1.0: 6.18), `tools/flash-ssd.sh`, `tools/make-boot-usb.sh`.

## Install
1. `sudo tools/flash-ssd.sh /dev/sdX quastation-ubuntu2604-rootfs.tar.gz` — erases the SSD, one ext4 partition labelled `qua-root`.
   Resulting layout (that is all of it; swap is a `/swapfile` on root plus zram, not a partition):
   ```text
   /dev/sdX   msdos label
   └─ sdX1    ext4  LABEL=qua-root   1MiB..end   <- rootfs; the kernel finds it via root=LABEL=qua-root
   ```
   The kernel and DTB never live on the SSD; U-Boot only reads the `BOOT` partition of the USB stick:
   ```text
   /dev/sdY   msdos label
   └─ sdY1    FAT32 LABEL=BOOT   uImage / QuaStation.dtb (+ optional wpa_supplicant.conf)
   ```
2. `sudo tools/make-boot-usb.sh /dev/sdY uImage QuaStation.dtb` — erases the USB stick, FAT32 labelled `BOOT`.
   Optionally drop a `wpa_supplicant.conf` on it (template in `overlay/etc/wpa_supplicant/`); it is imported on first boot.
3. Insert SSD and USB stick, plug a USB Ethernet adapter (Realtek RTL8153 recommended) into your router, power on.
   Front-left LED lights up, then after ~40–60 s the HDD LED turns from red to green.
4. `ssh qua@quastation.local` (mDNS) — user `qua`, password `qua`, **password change is forced at first login**, `sudo` works.
   Direct PC-to-box cable without a router: set the PC to 192.168.1.x and use `192.168.1.44`.

First boot (`qua-firstboot.service`) generates SSH host keys, creates `/swapfile` (2 GB) and imports the Wi-Fi config from the BOOT stick.

## Adjust these after installing
The image uses defaults chosen so that it comes up on most networks. Change them for your own setup before real use.

1. **Update packages**: the Ubuntu packages are as of v0.1.0 (2026-10). Run `sudo apt update && sudo apt full-upgrade` after the first login.
2. **Fallback static IP `192.168.1.44`**: `/etc/systemd/network/11-eth-usb-r8152.network` and `20-any.network` always add `192.168.1.44/24` besides DHCP (for a direct PC link without a router). It collides if your LAN is `192.168.1.0/24` and `.44` is taken. Remove or change the `Address=` lines, then `sudo systemctl restart systemd-networkd`.
3. **Hostname `quastation`**: two boxes on one LAN clash on `quastation.local`. Use `sudo hostnamectl set-hostname <name>` and fix the `127.0.1.1` line in `/etc/hosts`.
4. **SSH password login is on**: `/etc/ssh/sshd_config.d/10-qua.conf` sets `PasswordAuthentication yes` (for the first login). Put your key in `~/.ssh/authorized_keys`, set it to `no`, then `sudo systemctl restart ssh`.
5. **Wi-Fi country code**: the image has no wireless regulatory database (`wireless-regdb`), so `country=JP` has no effect and the radio stays in the world domain (`iw reg get` shows `country 00`; checked on hardware). To get your country's channels, `sudo apt install wireless-regdb` and reboot. Set the code in `wpa_supplicant.conf` before putting it on the BOOT USB, or after install in both `/etc/wpa_supplicant/wpa_supplicant-wlan0.conf` and `-wlan1.conf`.
6. **Wi-Fi passphrase stays on the BOOT USB**: the imported `wpa_supplicant.conf` is only renamed to `wpa_supplicant.conf.imported`, not deleted. The USB stays plugged in for every boot, so delete that file once the import has worked.
7. **Root by `LABEL=qua-root`**: the kernel mounts the partition labelled `qua-root`. Do not attach two disks with that label.

## Networking
systemd-networkd matches NICs by **driver name** (never `Name=`: wlan0/wlan1 swap between boots).
Route metrics: GMAC 10 → USB-LAN 20 → 5 GHz 100 → 2.4 GHz 600 → anything else 1000. Both `wpa_supplicant@wlan0` and `@wlan1` get the same config.

## Bluetooth
Mainline has no RTD1295 pinctrl driver, so `qua-uart1-pinmux.service` writes register `0x98007310` every boot to route uart1 to the pins;
`rtk-bluetooth.service` then attaches the chip on `/dev/ttyS1` (H5) with `rtk_hciattach`.

## Known issues
Rare silent root I/O hang (ping works, nothing can exec) — `qua-iowd.service` detects it and reboots via sysrq; disable if unwanted.
PCIe IRQ chatter from the 5 GHz card in `dmesg`. 2.4 GHz rx may stick at 1 Mbps. `rtl_nic/rtl8153a-2.fw` load failure is harmless.
No eMMC boot (vendor U-Boot 2015.07 reads only USB `uImage`/`QuaStation.dtb`; a serial console is needed to change `bootcmd`). Timezone defaults to UTC.

## Build it yourself
Kernel 7.3 (main): vanilla v7.3.8 + `git am --3way kernel/patches-7.3.8/*.patch`, then `LOCALVERSION=-qua1 build/build-kernel.sh <linux-7.3 tree> out/kernel` (default config = `kernel/config-7.3.8-dist`).
Kernel 6.18 (old line): `build/build-kernel.sh <okura1234/monarch-6.18, branch qua-dist-6.18.56> out/kernel kernel/config-6.18.52-qua1`.
Rootfs: `sudo build/build-rootfs.sh ubuntu-base-26.04.1-base-arm64.tar.gz out/kernel/modules/lib/modules/<release> out/rootfs` (needs qemu-user-binfmt on x86).
`DIST_USER`/`DIST_PASS` override the default account.

## Credits
Kernel base: [symops/monarch-6.18](https://github.com/symops/monarch-6.18) (WD My Cloud Home, same SoC) plus Qua-specific DTS, SATA clock/power, PCIe MSI fixes,
USB 2.0, LEDs and initramfs. References: Andreas Färber's rtd1295 tree, kisgezenguz/linux-4.9 (vendor BSP). `rtk_hciattach` built from radxa/rtkbt.
Wi-Fi firmware from linux-firmware (redistributable). ⚠️ BT firmware `rtlbt/rtl8761a_fw` / `rtl_bt/rtl8761a_fw.bin` was extracted from the device's own Android eMMC image and differs from the linux-firmware `rtl8761a_fw.bin`; redistribution is at your own discretion (the linux-firmware file can be dropped in with the same name, untested).

Kernel and scripts: GPL-2.0. Firmware under the respective vendor licences.
