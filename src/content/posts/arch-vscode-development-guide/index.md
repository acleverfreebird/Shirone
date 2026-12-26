---
title: Arch Linux 上优雅使用 VSCode：安装、配置与开发环境实践
published: 2026-09-06
publishedAt: 2026-09-06T12:23:00+08:00
description: '记录在 Arch Linux 上使用 VSCode 的常用配置，包括版本选择、字体、终端、Wayland、Git、扩展和常见问题排查。'
image: ''
permalink: 'arch-vscode-development-guide'
tags: ['ArchLinux', 'VSCode', '开发环境', 'Linux', '编辑器']
category: '技术教程'
series: 'Arch Linux 开发环境'
seriesOrder: 2
draft: false
lang: 'zh-CN'
---

Arch Linux 软件包新、环境干净，搭 VSCode 写代码挺顺手。刚装完一般会碰到版本怎么选、Wayland 下输入法或画面闪烁、扩展市场搜不到插件之类的小问题。

这篇把自己日常在 Arch Linux 上用 VSCode 的配置整理了一遍，从版本选择、字体终端、Wayland 标志位到扩展和常见排障，按实际装机后的顺序记下来。

---

## 1. 先选择适合自己的 VSCode 版本

在 Arch Linux 上，常见就这三个版本：

| 版本 | 包名 | 来源 | 适合人群 |
| --- | --- | --- | --- |
| Code - OSS | `code` | Arch 官方仓库 | 想要简单、开源、稳定安装的用户 |
| Visual Studio Code | `visual-studio-code-bin` | AUR | 需要微软官方扩展市场和完整功能的用户 |
| VSCodium | `vscodium` | AUR | 更重视开源和隐私的用户 |

想省事直接装官方仓库的 `code`；要用微软官方市场里的远程开发、同步之类的闭源扩展，就从 AUR 装 `visual-studio-code-bin`。

```bash
sudo pacman -S code
```

如果你使用 AUR 助手，也可以安装微软官方版本：

```bash
yay -S visual-studio-code-bin
```

装完在终端输入：

```bash
code
```

能正常打开就行。

---

## 2. 建议先做的基础系统准备

VSCode 本身只是编辑器，真正影响开发体验的还有字体、语言环境、Git、终端 Shell、构建工具链等基础组件。

可以先安装一些常用工具：

```bash
sudo pacman -S git base-devel openssh ripgrep fd nodejs pnpm
```

这些工具分别对应：

- `git`：版本管理；
- `base-devel`：编译 AUR 软件和本地依赖时常用；
- `openssh`：远程仓库、服务器连接；
- `ripgrep`：更快的全文搜索，很多编辑器工具也会调用它；
- `fd`：更好用的文件查找工具；
- `nodejs`、`pnpm`：前端、Astro、Svelte、Vite 等项目常用环境。

如果你主要写 Python，可以继续安装：

```bash
sudo pacman -S python python-pip python-virtualenv
```

如果你主要写 Rust：

```bash
sudo pacman -S rustup
rustup default stable
```

---

## 3. 配置中文、字体和编辑体验

默认就能显示中文，不过默认字体一般不好看，顺手装一套中文字体和等宽字体：

```bash
sudo pacman -S noto-fonts noto-fonts-cjk noto-fonts-emoji
```

如果你喜欢更适合编程的字体，可以安装 JetBrains Mono：

```bash
sudo pacman -S ttf-jetbrains-mono
```

然后在 VSCode 的 `settings.json` 中写入：

```json
{
  "editor.fontFamily": "JetBrains Mono, Noto Sans Mono CJK SC, monospace",
  "editor.fontSize": 15,
  "editor.lineHeight": 1.7,
  "editor.fontLigatures": true,
  "terminal.integrated.fontFamily": "JetBrains Mono, Noto Sans Mono CJK SC, monospace"
}
```

如果你更喜欢稳定朴素的显示效果，也可以把 `editor.fontLigatures` 设为 `false`。

---

## 4. 集成终端

Arch 用户通常会自定义 Shell，例如 Bash、Zsh 或 Fish。VSCode 的集成终端可以直接指定默认配置。

以 Zsh 为例：

```bash
sudo pacman -S zsh
chsh -s /bin/zsh
```

然后在 VSCode 配置中指定默认终端：

```json
{
  "terminal.integrated.defaultProfile.linux": "zsh",
  "terminal.integrated.profiles.linux": {
    "zsh": {
      "path": "/bin/zsh"
    },
    "bash": {
      "path": "/bin/bash"
    }
  }
}
```

如果你使用 Fish，可以改成：

```json
{
  "terminal.integrated.defaultProfile.linux": "fish",
  "terminal.integrated.profiles.linux": {
    "fish": {
      "path": "/usr/bin/fish"
    }
  }
}
```

这样编辑、跑命令、看 Git 状态都在同一个窗口里完成。

---

## 5. Wayland 环境下的 VSCode 设置

如果你使用 KDE Plasma Wayland、GNOME Wayland、Hyprland、Sway 等环境，可能希望让 Electron 应用使用更原生的 Wayland 支持。

对于 Code / VSCode，可以创建：

```bash
mkdir -p ~/.config
echo "--enable-features=UseOzonePlatform --ozone-platform=wayland" > ~/.config/code-flags.conf
```

对于 VSCodium：

```bash
mkdir -p ~/.config
echo "--enable-features=UseOzonePlatform --ozone-platform=wayland" > ~/.config/codium-flags.conf
```

如果启用后遇到窗口闪烁、输入法异常或缩放问题，可以先删除对应 flags 文件，回退到默认 XWayland 模式：

```bash
rm ~/.config/code-flags.conf
```

不同显卡、桌面环境和 Electron 版本在 Wayland 下表现不太一样。出问题时先确认是不是 flags、输入法或显卡驱动导致的。

---

## 6. 推荐的通用 VSCode 设置

下面是一份适合日常开发的基础配置，可以按需复制到用户配置中。

```json
{
  "editor.tabSize": 2,
  "editor.insertSpaces": true,
  "editor.formatOnSave": true,
  "editor.wordWrap": "on",
  "editor.minimap.enabled": false,
  "editor.renderWhitespace": "boundary",
  "files.autoSave": "onFocusChange",
  "files.trimTrailingWhitespace": true,
  "files.insertFinalNewline": true,
  "workbench.startupEditor": "none",
  "explorer.confirmDelete": false,
  "git.autofetch": true,
  "git.confirmSync": false,
  "terminal.integrated.scrollback": 10000
}
```

主要是关掉些用不上的小地图和启动页，顺便把缩进与保存格式化统一起来。

需要注意的是，`formatOnSave` 依赖具体语言的格式化器。如果一个项目已经配置了 Biome、Prettier、ESLint、Black、Ruff 或 rustfmt，最好优先遵守项目自己的配置。

---

## 7. 常用扩展推荐

扩展按手头项目需要装就行，装太多反而拖慢启动。

### 通用开发

- GitLens：增强 Git 历史查看；
- Error Lens：把错误提示直接显示在代码旁边；
- EditorConfig：遵守项目中的 `.editorconfig`；
- YAML：编辑 YAML 配置；
- Markdown All in One：写 Markdown 更方便。

### 前端开发

- Astro：Astro 项目支持；
- Svelte for VS Code：Svelte 项目支持；
- Vue - Official：Vue 项目支持；
- ESLint：JavaScript / TypeScript 代码检查；
- Prettier：通用格式化工具。

### Python 开发

- Python；
- Pylance；
- Ruff；
- Jupyter。

### Rust 开发

- rust-analyzer；
- Even Better TOML；
- CodeLLDB。

### AI 辅助编程

如果你经常需要阅读项目、生成代码、修改多文件或排查 Bug，可以安装 AI 编程插件。例如 ZooCode、GitHub Copilot 或其他支持 OpenAI Compatible 接口的扩展。

使用 AI 插件时要注意两点：

1. 不要把 API Key、私有仓库代码、服务器凭据随意发送给不可信服务；
2. AI 生成的代码需要自己审查，尤其是安全、依赖版本和边界条件。

---

## 8. 项目级配置优先于个人习惯

一个常见问题是：自己的 VSCode 配置和项目配置冲突。

比如你个人喜欢 2 空格缩进，但项目要求 4 空格；你喜欢 Prettier，但项目使用 Biome；你喜欢自动保存，但项目生成文件很多，自动保存可能触发频繁构建。

更推荐的做法是：

- 个人通用偏好放在 User Settings；
- 项目强约束放在 `.vscode/settings.json`；
- 团队共享的格式规则放在项目配置文件中，例如 `.editorconfig`、`biome.json`、`.prettierrc`、`pyproject.toml`、`rustfmt.toml`。

示例项目级配置：

```json
{
  "editor.defaultFormatter": "biomejs.biome",
  "editor.formatOnSave": true,
  "typescript.tsdk": "node_modules/typescript/lib"
}
```

这样可以减少“我这里格式化后怎么全变了”的问题。

---

## 9. 性能优化：少装扩展，按项目启用

VSCode 卡顿多半不是编辑器本身的问题，通常是扩展过多、监听目录太大。

可以从这几个方向优化：

### 排除不需要搜索的目录

```json
{
  "search.exclude": {
    "**/node_modules": true,
    "**/.git": true,
    "**/dist": true,
    "**/.astro": true,
    "**/.next": true,
    "**/target": true
  },
  "files.watcherExclude": {
    "**/node_modules/**": true,
    "**/.git/**": true,
    "**/dist/**": true,
    "**/target/**": true
  }
}
```

### 定期检查扩展耗时

打开命令面板，执行：

```text
Developer: Show Running Extensions
```

如果某个扩展长期占用过高，就可以考虑禁用、换替代品，或者只在特定工作区启用。

### 不要全局启用所有语言插件

例如你只是偶尔打开 Rust 项目，就不一定需要在所有工作区都启用 Rust 相关扩展。VSCode 支持按工作区启用或禁用扩展，这是保持编辑器轻量的好习惯。

---

## 10. 常见问题排查

### 扩展市场里找不到某些插件

如果你安装的是 Code - OSS 或 VSCodium，默认使用的可能不是微软官方 Marketplace，而是 Open VSX。某些插件可能搜索不到。

解决思路：

- 换用 `visual-studio-code-bin`；
- 或者查找该插件是否在 Open VSX 上发布；
- 或者使用对应的 marketplace 修补包，但要自行理解许可证和维护风险。

### Git 推送提示权限错误

先确认 SSH Key 是否配置：

```bash
ssh -T git@github.com
```

如果没有配置，可以生成新密钥：

```bash
ssh-keygen -t ed25519 -C "your_email@example.com"
```

然后把公钥添加到 GitHub、GitLab 或其他代码托管平台。

### 输入法在 VSCode 中异常

Arch Linux 上输入法问题通常与桌面环境、Wayland / X11、Fcitx5 环境变量有关。可以检查是否安装了 Fcitx5 相关组件：

```bash
sudo pacman -S fcitx5 fcitx5-configtool fcitx5-chinese-addons
```

顺便确认下环境变量设没设好。不同桌面环境写法不一样，直接看 Arch Wiki 对应页面最准。

### 更新后 VSCode 行为异常

Arch 是滚动更新系统，更新后如果出现异常，可以按顺序排查：

1. 重启 VSCode；
2. 禁用最近安装或更新的扩展；
3. 用 `code --disable-extensions` 启动测试；
4. 检查 Electron / Wayland flags；
5. 查看 Arch Linux 近期包更新和相关 issue。

```bash
code --disable-extensions
```

禁用扩展后正常了，多半就是某个扩展的问题。

---

## 11. 几点使用体会

在 Arch 上折腾 VSCode，没必要追求一步到位配满插件。平时更省心的做法是：

1. 先把字体、终端和 Git 配顺手；
2. 只装手头项目用得上的扩展，不常用的语言插件按工作区启用；
3. 缩进、格式化等规则优先交给项目里的 `.editorconfig`、`biome.json` 或 `.prettierrc`；
4. 遇到滚动更新后出问题，先用 `code --disable-extensions` 和检查 Wayland flags 缩小范围。

编辑器终归是干活的工具，打开快、搜索快、格式化不乱改代码，用起来就足够舒服了。
