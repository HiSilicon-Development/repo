# DVB-IP Debian APT Repository

为 `DVBIP-1001` / `1002` / `1004` / `1006`（Debian 12/13 ARM64）提供的官方 GPG 签名 APT 仓库，支持一键 `apt update && apt upgrade` 更新内核、模块、固件、面板与多媒体组件。

## 1. 添加 APT 源（老用户首次配置，复制执行即可）

```bash
curl -fsSL https://hisilicon-development.github.io/apt/dvbip-archive-keyring.gpg | sudo tee /usr/share/keyrings/dvbip-archive-keyring.gpg >/dev/null
cat <<'EOF' | sudo tee /etc/apt/sources.list.d/dvbip.sources >/dev/null
Types: deb
URIs: https://hisilicon-development.github.io/apt
Suites: stable
Components: main
Signed-By: /usr/share/keyrings/dvbip-archive-keyring.gpg
EOF
sudo apt update
```

## 2. 按机型安装/更新内核与固件

```bash
# 根据你的机型五选一：
#   dvbip-kernel-1001
#   dvbip-kernel-1002
#   dvbip-kernel-1004-mxl214
#   dvbip-kernel-1004-r858
#   dvbip-kernel-1006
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
| `dvbip-kodi22` | Kodi 22 GBM（内置 `pvr.iptvsimple`、`pvr.hts`、`inputstream.adaptive`、`inputstream.ffmpegdirect` 与 `repository.dvbip`） |
| `linux-headers-6.18.67-dvbip-<机型>` | 内核头文件（编译第三方驱动按需安装） |
