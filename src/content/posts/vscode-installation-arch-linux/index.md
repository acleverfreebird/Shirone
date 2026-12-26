---
title: Arch Linux 上安装和配置 Visual Studio Code 完全指南
published: 2025-08-24
description: '对比 Arch Linux 上 Code - OSS、微软官方版和 VSCodium 三个版本的差异，记录安装方式、扩展市场切换、权限处理、Wayland 标志位和几个常见小问题。'
image: ''
permalink: 'vscode-installation-arch-linux'
tags: ['ArchLinux', 'VSCode', 'Code-OSS', 'VSCodium', '开发环境']
category: '技术教程'
series: 'Arch Linux 开发环境'
seriesOrder: 1
draft: false
lang: 'zh-CN'
---

在 Arch Linux 上装 VS Code，很多新手第一次搜包时会困惑：官方仓库里的 `code`、AUR 里的 `visual-studio-code-bin` 和 `vscodium` 到底装哪个？这篇笔记把三个版本的区别、插件市场限制以及 Wayland / 密钥环等常见坑整理在了一起。

## VSCode 版本介绍

在 Arch Linux 上，Visual Studio Code 主要有三个版本：

| 版本 | 包名 | 许可证 | 扩展市场 | 说明 |
| --- | --- | --- | --- | --- |
| Code - OSS | [`code`](https://archlinux.org/packages/extra/x86_64/code/) | MIT | [Open VSX](https://open-vsx.org/) Registry（扩展相对较少） | Arch 官方仓库开源版本 |
| Visual Studio Code | [`visual-studio-code-bin`](https://aur.archlinux.org/packages/visual-studio-code-bin)（AUR） | 专有许可证 | 官方 Visual Studio Marketplace（扩展最全） | 微软官方专有版本 |
| VSCodium | [`vscodium`](https://aur.archlinux.org/packages/vscodium)（AUR） | MIT | Open VSX Registry | 社区开源版本，去除了微软遥测功能 |

## 安装方法

### 方法一：安装 Code - OSS（推荐新手）

```bash
sudo pacman -S code
```

直接从官方仓库装，最省事。

### 方法二：安装微软官方版本

```bash
# 安装 yay（如果未安装）
sudo pacman -S yay

# 安装 VSCode 官方版本
yay -S visual-studio-code-bin
```

### 方法三：安装 VSCodium

```bash
yay -S vscodium
```

## 启动应用程序

根据安装的版本不同，启动命令也不同：

- **Code - OSS**：`code` 或 `code --no-sandbox`
- **Visual Studio Code**：`code`
- **VSCodium**：`codium`

如果需要打开多个实例，可以使用 `-n` 选项：

```bash
code -n
```

## 重要：主题插件权限配置

注意：装修改 VSCode 主题的插件时，有时会报权限错误。可以把目录所有权改给当前用户：

```bash
sudo chown -R $(whoami) /usr/lib/code
```

这条命令把 `/usr/lib/code` 的所有权改给当前用户，主题插件就能正常写文件了。

如果你使用的是微软官方版本，路径可能会有所不同。可以通过以下命令找到正确的安装路径：

```bash
which code
```

## 扩展市场配置

由于许可证限制，Code - OSS 和 VSCodium 默认只能用 Open VSX Registry，访问不了微软官方扩展市场。想用官方市场的话，可以装对应的修补包：

- Code - OSS：`yay -S code-marketplace`
- VSCodium：`yay -S vscodium-marketplace`

这两个包自带 pacman 钩子，每次更新后会自动修改 `product.json`。

## 基本配置

### 配置文件位置

不同版本的配置文件位置：

- **Code - OSS**：
  - 配置：`~/.config/Code - OSS/User/settings.json`
  - 扩展：`~/.vscode-oss`

- **Visual Studio Code**：
  - 配置：`~/.config/Code/User/settings.json`
  - 扩展：`~/.vscode`

- **VSCodium**：
  - 配置：`~/.config/VSCodium/User/settings.json`
  - 扩展：`~/.vscode-oss`

### 集成终端配置

默认情况下，VSCode 使用 Bash 作为集成终端。你可以通过修改配置文件来更改默认终端：

```json
{
  "terminal.integrated.shell.linux": "/usr/bin/fish",
  "terminal.integrated.shellArgs.linux": ["-l", "-d 3"]
}
```

### Wayland 支持

在 Wayland 桌面下，可以建个 flags 文件启用原生 Wayland：

**对于 Visual Studio Code 和 Code - OSS**：
```bash
echo "--enable-features=UseOzonePlatform --ozone-platform=wayland" > ~/.config/code-flags.conf
```

**对于 VSCodium**：
```bash
echo "--enable-features=UseOzonePlatform --ozone-platform=wayland" > ~/.config/codium-flags.conf
```

## 常见问题解决

### 1. 无法将文件移至回收站
设置环境变量来指定删除文件的方式：

```bash
export ELECTRON_TRASH=trash-cli
code
```

### 2. KDE 全局菜单失效
安装 `libdbusmenu-glib` 包：

```bash
sudo pacman -S libdbusmenu-glib
```

### 3. 找不到密钥环
在某些桌面环境（如 i3）中，需要手动指定密钥环。编辑 `argv.json` 文件：

```json
{
  "password-store": "gnome-libsecret"
}
```

### 4. 字体模糊问题（HiDPI）
高分屏字体发虚的话，可以在启动时手动指定缩放比例：

```bash
code --force-device-scale-factor=2
```

## 推荐配置

### 基本设置示例

```json
{
  "editor.fontSize": 14,
  "editor.tabSize": 2,
  "editor.insertSpaces": true,
  "editor.formatOnSave": true,
  "files.autoSave": "onDelay",
  "terminal.integrated.shell.linux": "/bin/zsh",
  "workbench.colorTheme": "Dark+ (default dark)"
}
```

## 小结

省流选择：如果你依赖 Remote-SSH、Pylance 等微软闭源插件或 GitHub 账号同步，直接用 AUR 装 `visual-studio-code-bin` 最省心；如果想直接走官方仓库 `pacman -S code`，记得补装 `code-marketplace` 来解锁完整扩展市场。