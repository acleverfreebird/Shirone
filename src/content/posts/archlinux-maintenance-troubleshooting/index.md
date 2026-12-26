---
title: 'Arch Linux 日常维护与故障修复完全指南'
published: 2026-08-10
description: '记录 Arch Linux 日常维护和常见故障处理：pacman 更新与缓存清理、日志检查、数据库锁定、keyring 签名报错、内核回退、GRUB 修复和 AUR 维护。'
image: './00-cover-arch-maintenance.jpg'
tags: ['ArchLinux', 'pacman', '系统维护', '故障排查', 'GRUB', 'AUR']
category: 'Linux'
draft: false
lang: 'zh-CN'
excerpt: '从 pacman 正确更新、日志与磁盘检查，到 keyring、内核和 GRUB 修复，整理一份 Arch Linux 日常维护备忘。'
keywords: ['Arch Linux维护', 'pacman故障修复', 'Arch Linux黑屏', 'GRUB修复', 'AUR维护', 'Arch Linux新手']
readingTime: 18
series: 'ArchLinux安装系列'
seriesOrder: 3
---

> 跑完 [ArchLinux 基础安装教程](/posts/archinstaller/) 和 [ArchLinux 桌面环境安装配置教程](/posts/archmore/) 之后，系统已经能应付日常使用了。不过 Arch 是滚动发行版，平时怎么更包、出问题去哪看日志，直接决定了它能安稳用多久。这篇把日常维护和几种常见报错的救砖命令整理在一起，留作备查。

![安装完成只是起点，建立维护习惯才是关键](./01-installation-start.jpg)

---

## 平时要注意的三件事

![Arch Linux 官方 Logo](./02-arch-linux-logo.jpg)

1. 建议一两周更新一次，别拖半年再更；大更新前先扫一眼 Arch 官网新闻。
2. 始终做完整系统升级，别只刷数据库然后单独升级某个包（Partial Upgrade）。
3. 出事先看日志，手边常备一个 Live USB，真挂了还能进 `arch-chroot` 救回来。

![Arch Linux 日常维护](./03-maintenance-rules.jpg)

---

## 一、日常更新与 pacman 基本功

![pacman 包管理器](./04-pacman-core.jpg)

### 1. 更新系统

在 Arch Linux 中，更新系统的标准命令是：

```bash
sudo pacman -Syu
```

**命令参数说明**：
- `-S`: 同步模式（Sync）
- `-y`: 刷新远程软件仓库数据库（Refresh）
- `-u`: 升级所有过期的软件包（sysUpgrade）

> 注意：不要用 `pacman -Sy <package>` 单独装包。只刷新数据库不升级系统会造成「部分升级（Partial Upgrade）」，新包可能依赖新版基础库，导致已有程序动态链接出错甚至系统崩溃。

![pacman -Si 查看软件包详细信息](./05-pacman-package-info.jpg)

### 2. 清理软件包缓存

pacman 默认会将下载的软件包一直保存在 `/var/cache/pacman/pkg/` 中，不会自动删除旧版本，方便你在需要时降级。但时间久了会大量占用磁盘空间。

推荐安装并使用 `pacman-contrib` 提供的 `paccache` 工具：

```bash
sudo pacman -S pacman-contrib
```

保留最近的 2 个版本并删除其余缓存：

```bash
paccache -rk2
```

如果想使用 pacman 原生命令清理未安装包的缓存：

```bash
sudo pacman -Sc
```

> 注意：避免用 `pacman -Scc`，它会把缓存全删光，出问题时没法离线降级。

### 3. 清理孤立包（Orphans）

当某个软件被卸载后，其依赖项可能仍然残留在系统中（孤立包）。

先检查当前有哪些孤立包：

```bash
pacman -Qtdq
```

确认没问题后一起清理：

```bash
sudo pacman -Rns $(pacman -Qtdq)
```

**参数说明**：
- `-R`: 移除软件包
- `-n`: 连同备份的配置文件一起删除
- `-s`: 级联删除不再被其他包依赖的依赖项

![日常终端维护](./06-terminal-maintenance.jpeg)

---

## 二、系统健康检查清单

![先了解系统基本信息：fastfetch 一目了然](./07-fastfetch-system-info.png)

### 1. 检查启动错误日志

每次开机后，可以通过 `systemd` 日志查看是否有严重报错：

```bash
# 查看本次启动以来的所有错误（优先级 err 及以上）
journalctl -b -p err
```

如果日志过多占用空间，可以限制 journal 日志大小：

```bash
sudo journalctl --vacuum-size=200M
```

![journalctl 查看错误日志](./08-journalctl-error-log.jpg)

### 2. 查看崩溃或失败的系统服务

```bash
systemctl --failed
```

如果有服务处于 `failed` 状态，使用 `systemctl status <service_name>` 查看具体原因，或用 `journalctl -u <service_name>` 排查。

![systemctl status：查看服务运行状态与启动日志](./09-systemctl-status.png)

### 3. 时间同步检查

时间不同步会导致 HTTPS 证书校验失败、pacman 签名报错等诡异问题：

```bash
timedatectl status
```

如果 NTP 未激活，开启 systemd 内置的时间同步服务：

```bash
sudo systemctl enable --now systemd-timesyncd
```

![一台健康 Arch 的日常面貌](./10-healthy-arch-desktop.jpg)

---

## 三、pacman 常见报错与修复

![查看报错日志](./11-troubleshooting-logs.jpg)

### 1. 数据库被锁定：`unable to lock database`

报错信息一般长这样：

```
error: failed to init transaction (unable to lock database)
error: could not lock database: File exists
```

多半是上次 pacman 被强行中断（按了 Ctrl+C 或断电），留下了锁文件。处理办法：

1. 先确认没有 pacman 进程还在跑：
   ```bash
   pgrep pacman
   ```
2. 没有任何输出的话，删掉锁文件就行：
   ```bash
   sudo rm /var/lib/pacman/db.lck
   ```

![典型的 unable to lock database 报错与 Arch Wiki 给出的 db.lck 修复方案](./12-pacman-db-lock.jpg)

### 2. 密钥环错误：`PGP signature invalid` / `key could not be imported`

通常是开发者公钥更新了，本地 `archlinux-keyring` 太旧导致验签失败。先单独更 keyring 再更系统，不行再重置密钥库：

```bash
# 1. 优先单独升级密钥环包
sudo pacman -Sy archlinux-keyring && sudo pacman -Su

# 2. 如果依然报错，重置本地密钥数据库
sudo rm -rf /etc/pacman.d/gnupg
sudo pacman-key --init
sudo pacman-key --populate archlinux
```

![PGP 签名报错现场：升级 archlinux-keyring 可解](./13-pgp-signature-error.png)

### 3. 文件冲突：`file exists in filesystem`

```
error: failed to commit transaction (conflicting files)
package: /usr/bin/xxx exists in filesystem
```

处理步骤：

1. 先查这个文件属不属于某个已安装的包：
   ```bash
   pacman -Qo /usr/bin/xxx
   ```
2. 如果提示 `No package owns /usr/bin/xxx`，一般是以前手动编译或脚本留下的残留文件。
3. 确认没重要数据后，加 `--overwrite` 让 pacman 覆盖掉：
   ```bash
   sudo pacman -S <package_name> --overwrite "/usr/bin/xxx"
   ```

---

## 四、内核升级与引导故障恢复

### 1. 升级后黑屏：回退备用内核

![Failed to start Switch Root：启动失败的 emergency 现场](./14-switch-root-failure.jpeg)

如果你在安装时配置了 `linux-lts` 长期支持版内核，遇到新内核驱动冲突（常见于 NVIDIA 显卡用户）时：

![nouveau 驱动报错导致启动中断：正是新内核驱动冲突的真实现场](./15-nouveau-driver-error.png)

1. 开机在 GRUB 界面选择 **Advanced options for Arch Linux**。
2. 选择 **Linux LTS** 内核启动。
3. 进入系统后重新生成 initramfs 或排查驱动：
   ```bash
   sudo mkinitcpio -P
   ```

![GRUB 中的多内核菜单](./16-grub-kernel-menu.jpeg)

> 建议：平时同时装 `linux` 和 `linux-lts` 两个内核，更新完先看一眼输出有没有报错再重启。

### 2. 引导损坏：从 Live USB 执行 arch-chroot 修复

如果系统彻底无法进入引导界面，插上安装 U 盘启动：

![从 U 盘启动 Arch Live 环境](./17-arch-live-usb.png)

![Live USB 救援盘](./18-live-usb-rescue.jpg)

```bash
# 1. 查看分区情况
lsblk

# 2. 挂载根分区（以 btrfs 或 ext4 为例）
# 如果是 ext4:
mount /dev/nvme0n1p2 /mnt

# 3. 挂载 EFI 分区
mount /dev/nvme0n1p1 /mnt/boot

# 4. 进入系统的 chroot 环境
arch-chroot /mnt

# 5. 重新安装并更新 GRUB
grub-install --target=x86_64-efi --efi-directory=/boot --bootloader-id=GRUB
grub-mkconfig -o /boot/grub/grub.cfg

# 6. 重建 initramfs
mkinitcpio -P

# 7. 退出并重启
exit
umount -R /mnt
reboot
```

![GRUB 命令行编辑界面](./19-grub-command-edit.jpeg)

---

## 五、AUR 与第三方包管理

如果你使用的是 `yay` 或 `paru` 等 AUR 助手：

![yay 工具界面](./20-yay-aur-entry.jpg)

### 1. 完整升级（官方源 + AUR）

```bash
yay -Syu
```

### 2. 清理 AUR 编译构建残留

AUR 包在编译时会在 `~/.cache/yay/` 产生大量源码和中间文件：

```bash
# 清理无用的构建依赖与缓存
yay -Yc
yay -Sc
```

![yay -c 与 yay -Sc：清理构建依赖与 AUR 缓存](./21-yay-cache-cleanup.png)

### 3. AUR 包编译报错

- 检查是不是缺少 `base-devel` 元包：`sudo pacman -S --needed base-devel`
- 查看 AUR 页面评论区（Pin comment），通常已有用户给出当前版本的补丁或解决方法。

![在 Arch 上安装与使用 yay](./22-yay-install-usage.png)

---

## 六、维护速查表

| 场景 | 命令 | 说明 |
| :--- | :--- | :--- |
| **日常更新** | `sudo pacman -Syu` | 官方源全量升级 |
| **AUR更新** | `yay -Syu` | 官方 + AUR 一并升级 |
| **清理缓存** | `paccache -rk2` | 保留最近 2 个版本缓存 |
| **清理孤立包** | `sudo pacman -Rns $(pacman -Qtdq)` | 卸载不再被依赖的包 |
| **查看错误日志** | `journalctl -b -p err` | 查看本次开机严重错误 |
| **解锁数据库** | `sudo rm /var/lib/pacman/db.lck` | 清除异常退出的锁文件 |
| **修复密钥环** | `sudo pacman-key --populate archlinux` | 重新载入官方签名公钥 |
| **重建 initramfs** | `sudo mkinitcpio -P` | 为所有内核重新生成引导映像 |
| **更新 GRUB 配置** | `sudo grub-mkconfig -o /boot/grub/grub.cfg` | 重新扫描并生成启动菜单 |

---

## 结语

Arch 其实没有传言中那么脆弱。平时养成习惯：用 `pacman -Syu` 完整更新、不单独 `-Sy` 装包、大更新前顺手打个快照（可以参考 [Btrfs 快照 + 备份方案实战](/posts/btrfs-snapshot-backup-guide/)），基本很少会遇到真正滚挂的场面。

![Timeshift 快照回滚](./23-timeshift-one-click-rollback.png)

![Timeshift 快照列表与恢复向导](./24-timeshift-restore-wizard.png)
