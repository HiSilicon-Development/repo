# HiSilicon-Development 官方 APT 软件源

面向 **DVBIP-1001 / 1002 / 1004 / 1006**、**HG680-KA / HG680-KB**、**CM311-5S-ZG**、**CM311-3**（Debian 12 / 13 ARM64）的签名软件源，当前维护 **Linux `6.18.y`** 分支（最新版本：`6.18.70`）。

- **已安装系统**：直接通过本源 `sudo apt update && sudo apt upgrade` 无损升级内核、头文件与组件。
- **首次刷机**：请前往 [HiSilicon-Development/firmware](https://github.com/HiSilicon-Development/firmware/releases/latest) 下载完整线刷包。

> **机型限制**：所有 `dvbip-*` 软件包**仅限歌华 `DVBIP-1001 / 1002 / 1004 / 1006` 安装**；`HG680-KA/KB`、`CM311-5S-ZG`、`CM311-3` 请只安装各自的内核与头文件包。

## 1. 添加软件源

```bash
curl -fsSL https://hisilicon-development.github.io/repo/dvbip-archive-keyring.gpg | sudo tee /usr/share/keyrings/dvbip-archive-keyring.gpg >/dev/null
cat <<'EOF' | sudo tee /etc/apt/sources.list.d/dvbip.sources >/dev/null
Types: deb
URIs: https://hisilicon-development.github.io/repo
Suites: stable
Components: main
Signed-By: /usr/share/keyrings/dvbip-archive-keyring.gpg
EOF
sudo apt update
```

## 2. 按机型安装内核与头文件

| 机型 | 内核包 | 头文件包 |
| --- | --- | --- |
| DVBIP-1001 | `dvbip-kernel-1001` | `linux-headers-6.18.70-dvbip-1001` |
| DVBIP-1002 | `dvbip-kernel-1002` | `linux-headers-6.18.70-dvbip-1002` |
| DVBIP-1004（MxL214） | `dvbip-kernel-1004-mxl214` | `linux-headers-6.18.70-dvbip-1004` |
| DVBIP-1004（R858） | `dvbip-kernel-1004-r858` | `linux-headers-6.18.70-dvbip-1004` |
| DVBIP-1006 | `dvbip-kernel-1006` | `linux-headers-6.18.70-dvbip-1006` |
| HG680-KA | `histb-kernel-hg680ka`（自动带上 Wi-Fi/蓝牙固件包） | `linux-headers-6.18.70-hg680ka-mv310` |
| HG680-KB | `histb-kernel-hg680kb` | `linux-headers-6.18.70-hg680kb-mv310` |
| CM311-5S-ZG | `linux-kernel-cm311-5s` | `linux-headers-6.18.70-cm311-5s` |
| CM311-3（MSO9385） | `linux-kernel-cm311-3` | `linux-headers-6.18.70-cm311-3` |

## 3. DVBIP* 专属组件

| 包名 | 说明 |
| --- | --- |
| `dvbip-firmware` | DVB-IP 硬件固件与一键回滚工具 `dvbip-rollback` |
| `dvbip-panel` | HDMI 电视前端与网页管理面板（兼容 Debian 12 / 13） |
| `dvbip-hivxe-ffmpeg` | 海思硬件加速 FFmpeg 9.1（兼容 Debian 12 / 13） |
| `dvbip-oscam` | OSCam（支持内置读卡器、PCSC 与 USB 读卡器，兼容 Debian 12 / 13） |
| `dvbip-kodi22` | Kodi 22 GBM（内置 IPTV Simple、Tvheadend 客户端、InputStream Adaptive、FFmpeg Direct 与插件源） |

## 4. Kodi 22 插件源

下载 [`repository.dvbip-1.0.0.zip`](https://hisilicon-development.github.io/repo/kodi-addons/repository.dvbip-1.0.0.zip) 在 Kodi 中从 ZIP 安装，即可在线更新 `pvr.iptvsimple`、`pvr.hts`、`inputstream.adaptive`、`inputstream.ffmpegdirect`。

## 5. 安全与回滚
- 内核包受系统保护，防止 `apt remove` 误删；卸载不会擦除 eMMC 内核分区。
- 更新前自动备份旧内核到 `/var/backups/dvbip-kernel/prev/`，异常时可执行 `sudo dvbip-rollback && sudo reboot` 一键回滚。
