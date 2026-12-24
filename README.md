# HiSilicon-Development 官方 APT 软件源

面向 **DVBIP-1001 / 1002 / 1004 / 1006**、**HG680-KA / HG680-KB**、**CM311-5S-ZG**、**CM311-3**（Debian 12 / 13 ARM64）的 GPG 签名在线软件源，当前维护 **Linux `6.18.y`** 分支（最新版本：`6.18.71`）。

- **已安装系统（推荐）**：直接通过本源在线热更新，无需重刷 HiTool / U 盘镜像，保留全部用户数据与配置。
- **每次热更新日志**：请查看 [repo Releases](https://github.com/HiSilicon-Development/repo/releases)。
- **首次完整刷机**：请前往 [HiSilicon-Development/firmware](https://github.com/HiSilicon-Development/firmware/releases/latest) 下载对应机型线刷包。

> **机型限制**：所有 `dvbip-*` 软件包**仅限歌华 `DVBIP-1001 / 1002 / 1004 / 1006` 安装**，非对应机型会被自动拦截；`HG680-KA/KB`、`CM311-5S-ZG`、`CM311-3` 请只安装各自的内核与头文件包。

## 1. 首次添加软件源（仅需执行一次）

新刷入的官方镜像已预置本源；如旧版系统尚未接入，执行一次即可：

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

## 2. 在线热更新（日常升级）

已安装对应机型内核包的设备，直接执行以下命令即可无损升级内核、模块、固件与配套组件：

```bash
sudo apt update && sudo apt upgrade
sudo reboot
```

如果旧版系统尚未通过 APT 管理内核，可先按下方「按机型安装内核与头文件」安装一次对应内核包，之后即可直接通过 `apt upgrade` 热更新。

## 3. 按机型安装内核与头文件

| 机型 | 内核包 | 头文件包 |
| --- | --- | --- |
| DVBIP-1001 | `dvbip-kernel-1001` | `linux-headers-6.18.71-dvbip-1001` |
| DVBIP-1002 | `dvbip-kernel-1002` | `linux-headers-6.18.71-dvbip-1002` |
| DVBIP-1004（MxL214） | `dvbip-kernel-1004-mxl214` | `linux-headers-6.18.71-dvbip-1004` |
| DVBIP-1004（R858） | `dvbip-kernel-1004-r858` | `linux-headers-6.18.71-dvbip-1004` |
| DVBIP-1006 | `dvbip-kernel-1006` | `linux-headers-6.18.71-dvbip-1006` |
| HG680-KA | `histb-kernel-hg680ka`（自动带上 Wi-Fi/蓝牙固件包） | `linux-headers-6.18.71-hg680ka-mv310` |
| HG680-KB | `histb-kernel-hg680kb` | `linux-headers-6.18.71-hg680kb-mv310` |
| CM311-5S-ZG | `linux-kernel-cm311-5s` | `linux-headers-6.18.71-cm311-5s` |
| CM311-3（MSO9385） | `linux-kernel-cm311-3` | `linux-headers-6.18.71-cm311-3` |

## 4. DVBIP* 专属组件

| 包名 | 说明 |
| --- | --- |
| `dvbip-firmware` | DVB-IP 硬件固件与一键回滚工具 `dvbip-rollback` |
| `dvbip-panel` | HDMI 电视前端与网页管理面板（兼容 Debian 12 / 13，含原生 RTL-SDR 收音机与硬件转码） |
| `dvbip-hivxe-ffmpeg` | 硬件加速 FFmpeg 9.1（兼容 Debian 12 / 13） |
| `dvbip-oscam` | OSCam（支持内置读卡器、PCSC 与 USB 读卡器，兼容 Debian 12 / 13） |
| `dvbip-kodi22` | Kodi 22 GBM（内置 IPTV Simple、Tvheadend 客户端、InputStream Adaptive、FFmpeg Direct 与插件源） |

## 5. Kodi 22 插件源

下载 [`repository.dvbip-1.0.0.zip`](https://hisilicon-development.github.io/repo/kodi-addons/repository.dvbip-1.0.0.zip) 在 Kodi 中从 ZIP 安装，即可在线更新 `pvr.iptvsimple`、`pvr.hts`、`inputstream.adaptive`、`inputstream.ffmpegdirect`。

## 6. 安全保护与一键回滚

- **机型与容量校验**：安装或升级内核前会自动核对设备型号与 eMMC 分区容量，不匹配直接中止。
- **自动备份与回读校验**：写入新内核前自动备份旧内核到 `/var/backups/dvbip-kernel/prev/`，写入后执行 SHA-256 回读校验；若校验失败会自动恢复上一版内核。
- **防误删与一键回滚**：内核包受系统保护，防止 `apt remove` 误删，卸载不会擦除 eMMC 内核分区；如升级后异常，歌华设备可执行 `sudo dvbip-rollback && sudo reboot` 一键回滚。
