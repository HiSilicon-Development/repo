# DVB-IP Debian APT Repository

为 `DVBIP-1001` / `1002` / `1004` / `1006`（Debian 12/13 ARM64）提供的官方 GPG 签名 APT 仓库，支持一键 `apt update && apt upgrade` 更新内核、模块、固件、面板与多媒体组件。

## 1. 添加 APT 源（老用户首次配置，复制执行即可）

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

## 2. 内核与固件更新（Debian 12 / 13 通用）

- **新刷镜像**：出厂已预置 APT 源与对应机型内核包，直接执行 `sudo apt update && sudo apt upgrade` 即可自动升级。
- **老镜像首次接入**：以前通过旧镜像或 `update.sh` 升级的机器，首次接入需按本机机型执行一次安装登记（以 `1006` 为例，之后就只需 `apt upgrade`）：

```bash
# 示例（可选机型：1001 / 1002 / 1004-mxl214 / 1004-r858 / 1006）：
sudo apt install dvbip-kernel-1006
```

### 安全与回滚机制
- **防误删保护**：内核包启用了 `Protected: yes`，普通 `apt remove` 会被自动拒绝；即使强制卸载也绝不擦除 eMMC 内核分区。
- **防刷错机型**：安装前自动校验当前板型与分区容量，跨机型包会被直接拦截。
- **自动备份与一键回滚**：每次更新刷写 eMMC 前会自动备份旧内核至 `/var/backups/dvbip-kernel/prev/`；如需回到上一版内核，直接执行：
  ```bash
  sudo dvbip-rollback
  sudo reboot
  ```

## 3. 可选组件（均支持 `apt upgrade` 自动升级）

| 包名 | 说明 |
|---|---|
| `dvbip-firmware` | DVB 解调器 / Wi-Fi 固件 + `dvbip-rollback` 回滚工具（内核包自动依赖） |
| `dvbip-panel` | DVB-IP HDMI 电视前端 + Web 管理面板（端口 8080，含 Wi-Fi 软键盘管理） |
| `dvbip-hivxe-ffmpeg` | HiVXE 硬件加速 FFmpeg 9.1 |
| `dvbip-oscam` | OSCam（SCI + PCSC + libusb） |
| `dvbip-kodi22` | Kodi 22 GBM（仅 Debian 13；内置 `pvr.iptvsimple`、`pvr.hts`、`inputstream.adaptive`、`inputstream.ffmpegdirect` 与 `repository.dvbip`） |
| `linux-headers-6.18.68-dvbip-<机型>` | 内核头文件（编译第三方驱动按需安装） |

## 4. Kodi 22 在线二进制插件源（IPTV Simple / InputStream 等）

由于 Kodi 官方插件源不在 Linux 平台分发编译好的 `.so` 二进制插件，本仓库同时托管了与 `dvbip-kodi22` ABI 完全匹配的 ARM64 二进制插件在线源（位于 `kodi-addons/piers/`）：

| 插件 ID | 说明 | 当前版本 |
|---|---|---|
| `pvr.iptvsimple` | IPTV Simple Client（M3U 直播源 / EPG / 回看） | `22.7.1` |
| `pvr.hts` | TvHeadend HTSP Client | `22.9.8` |
| `inputstream.adaptive` | HLS / DASH 自适应流输入插件 | `22.3.24` |
| `inputstream.ffmpegdirect` | FFmpeg Direct 输入插件（IPTV 回看 / 特殊流） | `22.2.12` |

### 已刷机用户在 Kodi 界面内安装方法
1. 在 Kodi 中打开未知来源：**设置 → 系统 → 插件 → 打开「未知来源」**。
2. 下载 [`kodi-addons/repository.dvbip-1.0.0.zip`](https://hisilicon-development.github.io/repo/kodi-addons/repository.dvbip-1.0.0.zip)（放到 U 盘或 SMB 共享目录）。
3. 在 Kodi 中选择 **插件 → 从 ZIP 文件安装**，选中 `repository.dvbip-1.0.0.zip`。
4. 随后进入 **从库安装 → DVB-IP Linux ARM64 Add-on Repository**，即可在线安装与自动更新上述二进制插件（新安装的 `dvbip-kodi22` 已默认内置该源与全部 4 个插件）。
