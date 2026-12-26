---
title: "WSL 迁移指南：如何将 Linux 发行版安全移动到其他盘符"
published: 2026-06-06T14:00:00.000Z
description: "记录如何用 wsl --export 和 --import 把已装好的 WSL 发行版迁到其他盘符，以及导入后恢复默认登录用户的方法。"
image: ""
tags: ["WSL2", "Linux", "Windows", "系统优化", "运维"]
category: "Linux"
draft: false
lang: "zh-CN"
author: "freebird2913"
---

## 前言

从 Microsoft Store 装的 WSL 发行版默认放在 C 盘 `AppData` 目录下。平时往 Linux 里塞开发环境、Docker 镜像和依赖包，用不了多久 `ext4.vhdx` 虚拟磁盘就会涨到几十 GB，把 C 盘吃满。

好在 WSL 自带了 `--export` 和 `--import` 命令，不需要重装环境就能把整个子系统直接搬到 D 盘或其他分区。下面记录完整的迁移步骤，以及导入后默认变成 `root` 用户的恢复方法。

---

## 1. 准备工作

迁移前先确认两件事：

1. **确定要迁移的发行版名称**
   打开 PowerShell，执行以下命令查看当前已安装的发行版：

   ```powershell
   wsl --list --verbose
   ```

   _注意输出中的 `NAME` 栏，例如 `Ubuntu-22.04` 或 `kali-linux`。_

2. **关闭所有运行中的 WSL 实例**
   先把所有 WSL 实例关掉，避免文件还在读写：
   ```powershell
   wsl --shutdown
   ```
   确认状态后，可以再次运行 `wsl --list --verbose` 确认其 `STATE` 变为了 `Stopped`。

---

## 2. 导出（打包）Linux 发行版

我们将原有的发行版打包成一个 `.tar` 文件。

1. **新建临时存放目录或目标目录**
   例如，我们希望将发行版最终迁移到 `D:\WSL\Ubuntu`。我们可以先在 D 盘新建该文件夹。

2. **执行导出命令**
   在 PowerShell 中运行以下命令（名字和路径按自己的改）：
   ```powershell
   # 语法：wsl --export <发行版名称> <导出路径及文件名>
   wsl --export Ubuntu-22.04 D:\WSL\Ubuntu-22.04-backup.tar
   ```
   _耗时看里面文件有多少，跑完不报错就行。_

---

## 3. 注销（删除）C 盘中的旧发行版

在将备份导入新路径之前，需要先注销并清理掉原来位于 C 盘的发行版。

> 注意：注销会删掉 C 盘上这个发行版的所有数据，执行前先确认上一步的 `.tar` 文件已经导出了。

在 PowerShell 中执行：

```powershell
# 语法：wsl --unregister <发行版名称>
wsl --unregister Ubuntu-22.04
```

再跑 `wsl -l -v`，列表中已经没有它了，C 盘空间也释放出来。

---

## 4. 导入发行版到新盘符

把刚才导出的 `.tar` 导回新路径：

1. **创建存放目标路径的文件夹（若未创建）**

   ```powershell
   mkdir D:\WSL\Ubuntu
   ```

2. **执行导入命令**
   ```powershell
   # 语法：wsl --import <新发行版名称> <目标安装路径> <备份tar文件路径> --version 2
   wsl --import Ubuntu-22.04 D:\WSL\Ubuntu D:\WSL\Ubuntu-22.04-backup.tar --version 2
   ```
   _注：你也可以通过指定不同的新发行版名称来达到“克隆”或“重命名”发行版的效果。_

导入完成后，再跑 `wsl -l -v` 能看到新发行版处于 `Stopped` 状态，可以启动了。

此时，你可以删除第 2 步中生成的临时备份文件 `D:\WSL\Ubuntu-22.04-backup.tar` 以释放空间。

---

## 5. 恢复默认登录用户

用 `wsl --import` 导入后，默认会以 `root` 登录，家目录、环境变量和文件权限都容易乱，最好改回原来的普通用户。

### 方法一：改注册表（通用）

所有发行版都能这么改。

1. 按下 `Win + R` 键，输入 `regedit` 并回车，打开注册表编辑器。
2. 导航到以下路径：
   ```text
   HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Lxss
   ```
3. 该路径下会有几个类似于 UUID 的子项（如 `{a1b2c3d4-e5f6-...}`），依次点击它们，查看右侧的 `DistributionName` 键值，找到你刚才迁移的发行版名称（例如 `Ubuntu-22.04`）。
4. 找到对应子项后，双击右侧的 `DefaultUid`。
5. 将基数切换为 **十进制**，修改其值为你原用户的 UID（通常第一个创建的普通用户 UID 是 `1000`）。
   _如果不确定，可以先进入 WSL 运行 `id -u <用户名>` 查看。若想用 root，则设为 `0`。_
6. 关掉注册表编辑器，重新开终端进 WSL，就恢复成原来的用户了。

### 方法二：通过发行版可执行文件修改（部分发行版适用）

如果是从 Microsoft Store 装的发行版，而且别名还在，也可以直接用命令改：

```powershell
# 语法：<发行版命令> config --default-user <用户名>
# 例如 Ubuntu 22.04：
ubuntu2204 config --default-user myusername
```

_如果提示命令未找到，代表该发行版不是通过 Store 管理的或被注销后别名失效，请直接采用**方法一**。_

---

## 6. 验证迁移结果

启动迁好的发行版检查一下：

```powershell
wsl -d Ubuntu-22.04
```

进入后，检查以下几点：

- 当前登录用户是否正确（`whoami`）
- 原来的文件和目录是否完好
- 网络连接及 Docker、各服务是否能正常运行

确认文件、权限和服务都没问题后，如果之前还没删掉导出的 `.tar` 备份包，记得顺手清理掉即可。
