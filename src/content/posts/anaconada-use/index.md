---
title: "Anaconda 安装与使用教程：Conda 环境、换源和常用命令"
published: 2025-08-12
description: "Anaconda 在 Windows、macOS 和 Linux 上的安装步骤、Conda 虚拟环境管理、清华镜像源与 pip 换源配置，以及几个常见问题的处理方法。"
image: "./images/67544dd9af8a.png"
tags: ["Anaconda", "Conda", "Python", "虚拟环境", "镜像源"]
category: "Python"
draft: false
lang: "zh-CN"
excerpt: "记录 Anaconda 的下载安装、Conda 虚拟环境管理、国内镜像源配置以及常见依赖问题排查。"
keywords:
  [
    "Anaconda安装教程",
    "Anaconda使用教程",
    "Conda虚拟环境",
    "Conda常用命令",
    "Conda国内镜像源",
    "Python环境管理",
    "pip换源",
  ]
readingTime: 12
series: "Python环境配置"
seriesOrder: 1
---

![Anaconda](./images/67544dd9af8a.png)

## Anaconda 是什么？为什么使用它？

Anaconda 是面向数据科学、机器学习和 Python 开发的发行版，集成了 Python、Conda 包管理器、虚拟环境管理以及 Jupyter Notebook 等常用工具。本教程适合零基础读者，将依次讲解 Anaconda 安装、Conda 环境管理、国内镜像源配置、pip 换源和常见问题排查。

![Python 编程入门学习](./images/444c882f01f0.jpg)

**为什么很多人入门先装 Anaconda？**

简单来说，Anaconda 把 Python 解释器、Conda 包管理器和常用科学计算库（NumPy、pandas、Matplotlib 等）打包在了一起。除了省去逐个装库的麻烦，它最实用的地方是**隔离不同项目的运行环境**，不至于装新包时把原来的项目依赖冲坏。对刚接触数据分析或机器学习的人来说，上手比较省心。

![Python 数据科学生态系统](./images/f70d8672ed3c.png)

上图展示了 Python 数据科学生态的主要组件，Anaconda 把这些原本分散的工具打包到了一起，省得一个个装。

## Anaconda 安装前的准备工作

不需要编程基础，跟着命令复制粘贴就能走完。前几步大多在图形界面里点点鼠标，整个安装加配置大概需要 10 分钟左右，网络慢的话可能会久一点。文末也整理了几个新手常遇到的问题。

---

## 第一步：下载并安装 Anaconda

![Anaconda Navigator 界面](./images/64174c702d1c.jpg)

上图是安装完成后打开的 **Anaconda Navigator**，也就是 Anaconda 自带的图形化界面。平时启动 Jupyter Notebook、Spyder 或管理环境和包都可以在这里点，不一定要敲命令。

### 1.1 下载 Windows、macOS 或 Linux 安装包

官方下载地址：https://www.anaconda.com/download

各平台版本选择：

| 操作系统 | 选择哪个版本                         | 备注                                  |
| -------- | ------------------------------------ | ------------------------------------- |
| Windows  | Windows → 64-Bit Graphical Installer | 目前绝大多数电脑都是 64 位系统        |
| macOS    | macOS → PKG 安装包                   | 注意区分 Intel 芯片和 M 系列芯片      |
| Linux    | Linux → 对应发行版安装包             | 选择 Linux 的同学大概已经有一定基础了 |

> 安装包约 950 MB，如果浏览器下载容易中断，可以用迅雷、IDM 这类下载工具。

### 1.2 Windows 安装步骤

![Anaconda 安装向导界面](./images/5004b0f78808.png)

1. 双击安装包，出现欢迎界面后点 **"Next"**。
2. 许可协议页面点 **"I Agree"**。
3. 安装方式选 **"Just Me"**（仅当前用户），不需要管理员权限，也少一些权限问题，然后点 **"Next"**。
4. 选择安装路径。不建议放 C 盘，Anaconda 本体加后续的包很占空间，可以直接把盘符改成 `D:\Anaconda3`。
5. 高级选项把下面两项勾上，然后点 **"Install"**：
   - **"Add Anaconda3 to my PATH environment variable"**：勾选后可在任意终端直接调用 `conda`（官方近年默认不推荐勾选，因为可能与系统已有 Python 冲突；如果不用 Anaconda Prompt 而想在普通终端里用，再按需勾选）。
   - **"Register Anaconda3 as my default Python"**：把 Anaconda 设为系统默认 Python。
6. 等进度条走完后，取消勾选 "Learn about Anaconda Cloud"，点 **"Finish"**。

### 1.3 验证 Anaconda 和 Conda 是否安装成功

![Anaconda Prompt 终端](./images/ca6f263fd24f.png)

打开 **Anaconda Prompt**（开始菜单 → Anaconda3 文件夹 → Anaconda Prompt），然后依次输入以下两条验证命令：

```bash
conda --version
python --version
```

如果安装成功，你会看到类似如下的版本号输出：

- `conda 24.9.0`
- `Python 3.12.4`

> Anaconda Prompt 和普通 cmd 不同，启动时会自动激活 base 环境，所以能直接识别 `conda` 命令。

如果提示“conda 不是内部或外部命令”或找不到命令，先确认安装时是否勾选了 **"Add to PATH"**。已经勾选的话重启一下电脑再试（环境变量改动有时要重启才会全局生效）；还不行就按文末「问题 1」手动添加。

---

## 第二步：配置 Conda 和 pip 国内镜像源

### 2.1 为什么需要配置国内镜像源？

Anaconda 默认从海外官方源拉取软件包，国内直连经常速度慢或者中途超时。换源就是把下载地址切到国内高校的镜像站，平时装包会顺畅很多。

![CDN 镜像加速原理](./images/d9d3e2047e5d.png)

> 以安装 NumPy 为例，默认源通常要 2-5 分钟，换清华源后一般 5-10 秒就能装完。

### 2.2 配置 Conda 清华镜像源

#### Windows 系统

1. 打开 **Anaconda Prompt**：点击开始菜单 → 找到 **"Anaconda3"** 文件夹 → 点击 **"Anaconda Prompt"**（会打开一个黑色命令窗口，和普通的 cmd 长得不一样）。

2. 依次复制粘贴以下命令（**一行一行执行，每粘贴一行按一次回车**）：

```bash
# 添加清华大学镜像源（目前国内最稳定、更新最及时的镜像站）
conda config --add channels https://mirrors.tuna.tsinghua.edu.cn/anaconda/pkgs/main/
conda config --add channels https://mirrors.tuna.tsinghua.edu.cn/anaconda/pkgs/free/
# 设置搜索时显示包的下载地址，方便确认是否走了镜像源
conda config --set show_channel_urls yes
```

3. **验证是否换源成功**：输入 `conda info` 命令，在输出结果中找到 `channels` 部分。如果能看到以 `https://mirrors.tuna.tsinghua.edu.cn` 开头的地址，就说明换源成功了。

#### macOS / Linux 系统

1. 打开终端：
   - **macOS**：启动台 → 其他文件夹 → 终端（Terminal）
   - **Linux**：按下 `Ctrl + Alt + T` 快捷键

2. 执行与 Windows 完全相同的换源命令：

```bash
conda config --add channels https://mirrors.tuna.tsinghua.edu.cn/anaconda/pkgs/main/
conda config --add channels https://mirrors.tuna.tsinghua.edu.cn/anaconda/pkgs/free/
conda config --set show_channel_urls yes
```

### 2.3 配置 pip 清华镜像源

pip 是 Python 自带的包管理工具，很多库只能通过 pip 安装（conda 仓库里没有的），所以同样需要配置国内源。

#### Windows 系统

在 Anaconda Prompt 中依次执行：

```bash
# 创建 pip 配置目录
mkdir %APPDATA%\pip
# 写入清华大学 pip 镜像源配置
echo [global] > %APPDATA%\pip\pip.ini
echo index-url = https://pypi.tuna.tsinghua.edu.cn/simple >> %APPDATA%\pip\pip.ini
echo [install] >> %APPDATA%\pip\pip.ini
echo trusted-host = pypi.tuna.tsinghua.edu.cn >> %APPDATA%\pip\pip.ini
```

#### macOS / Linux 系统

在终端中执行：

```bash
mkdir ~/.pip
cat > ~/.pip/pip.conf <<EOF
[global]
index-url = https://pypi.tuna.tsinghua.edu.cn/simple/
[install]
trusted-host = pypi.tuna.tsinghua.edu.cn
EOF
```

> 验证方法很简单：执行 `pip install numpy`，几秒内能下载完就说明换源生效了。

---

## 第三步：Conda 常用命令与虚拟环境管理

### 3.1 创建、激活和删除 Conda 虚拟环境

![Python 虚拟环境概念](./images/776b3a555c3d.jpg)

**什么是虚拟环境？为什么要用它？**

不同项目经常需要不同版本的 Python 和库。比如项目 A 用 Python 3.8 + TensorFlow 1.x，项目 B 用 Python 3.11 + TensorFlow 2.x，全装在同一个全局环境里很容易撞版本。

**虚拟环境**就是给每个项目开一个独立环境，里面有自己的 Python 版本和依赖包，彼此不干扰。

| 操作         | 命令                                | 通俗解释                                                    |
| ------------ | ----------------------------------- | ----------------------------------------------------------- |
| 创建环境     | `conda create -n myenv python=3.11` | 创建一个名为 "myenv" 的新环境，指定使用 Python 3.11         |
| 激活环境     | `conda activate myenv`              | 切换到目标环境（激活后命令行前面会出现 `(myenv)` 前缀）     |
| 退出环境     | `conda deactivate`                  | 离开当前虚拟环境，回到默认的 base 环境                      |
| 查看所有环境 | `conda env list`                    | 列出电脑上已创建的全部虚拟环境（带 `*` 的为当前激活的环境） |
| 删除环境     | `conda remove -n myenv --all`       | 彻底删除指定环境及其中的所有包（操作不可逆，注意核对环境名） |

![conda env list 输出示例](./images/9d8d1c005e7b.png)

上图为执行 `conda env list` 后的典型输出效果。注意带有 `*` 号的行表示当前激活的环境，每个环境都有独立的安装路径，互不干扰。

**示例：创建一个数据分析环境**

```bash
# 创建一个名为 data-analysis 的虚拟环境，使用 Python 3.10（建议用英文名，避免部分库的中文路径兼容问题）
conda create -n data-analysis python=3.10

# 激活刚刚创建的环境
conda activate data-analysis

# 在这个环境中安装数据分析常用的包
pip install pandas matplotlib seaborn jupyter
```

激活后命令行提示符前面会多一个 `(data-analysis)` 前缀，表示接下来的安装和运行都在这个环境里进行。

### 3.2 使用 Conda 安装、更新和卸载软件包

![Python 包管理与依赖关系](./images/2752b5d121e3.png)

日常用得最多的就是装包、升包、删包。conda 和 pip 都能用，只是仓库不完全一样。

| 操作           | conda 命令                  | pip 命令                       | 说明                                        |
| -------------- | --------------------------- | ------------------------------ | ------------------------------------------- |
| 安装包         | `conda install numpy`       | `pip install numpy`            | 推荐优先用 conda 安装，解决依赖更智能       |
| 指定版本安装   | `conda install pandas=2.0`  | `pip install pandas==2.0.0`    | conda 用 `=`，pip 用 `==`                   |
| 更新包         | `conda update pandas`       | `pip install --upgrade pandas` | 将指定包更新到最新版本                      |
| 卸载包         | `conda remove tensorflow`   | `pip uninstall tensorflow`     | 从当前环境中移除指定包                      |
| 查看已安装的包 | `conda list`                | `pip list`                     | 列出当前环境中所有已安装的包                |
| 搜索包         | `conda search scikit-learn` | `pip search scikit-learn`      | 在仓库中搜索可用的包（pip search 已被禁用） |

![pip install 安装包输出](./images/57a4267de4dc.png)

上图为使用 `pip install` 安装包时的典型终端输出，可以看到包的下载、安装和依赖解析过程。

**conda 和 pip 怎么选**

优先用 `conda install`。它会自动算依赖，像 NumPy、pandas 这类带 C 扩展的科学计算库也有预编译包，装起来省事。如果某个包只在 PyPI 上发布、conda 里找不到，再用 `pip install`。

注意在同一个环境里混用 conda 和 pip 有时会把依赖搞乱。真碰到不好排查的冲突，删掉环境重建往往比逐个修更快。

---

## Anaconda 与 Conda 常见问题

![代码调试与问题排查](./images/a38202bb57a3.png)

> 下面是几个安装和使用中比较容易碰到的问题。

### 问题 1：命令行提示 "conda 不是内部或外部命令"

**原因**：安装时没有勾选 **"Add Anaconda3 to my PATH environment variable"**，或者环境变量没有正确生效。

![Windows 环境变量设置](./images/bd032a0cabe1.jpg)

**解决方法（手动添加环境变量）：**

1. 找到你的 Anaconda 安装路径（例如 `D:\Anaconda3`）。
2. 右键点击 **"此电脑"** → 选择 **"属性"** → 点击 **"高级系统设置"** → 点击 **"环境变量"**。
3. 在下方的 **"系统变量"** 区域中找到变量名为 **"Path"** 的条目，双击打开编辑。
4. 点击 **"新建"**，依次添加以下 3 个路径（请将 `D:\Anaconda3` 替换为你实际的安装路径）：

```
D:\Anaconda3
D:\Anaconda3\Scripts
D:\Anaconda3\Library\bin
```

5. 一路点击"确定"保存，然后**重启命令行窗口**（或重启电脑）使配置生效。

### 问题 2：换源后下载仍然很慢或报错

**解决步骤：**

1. **清除 conda 缓存**：有时候缓存的旧索引信息会导致问题，执行以下命令清理：

   ```bash
   conda clean -i
   ```

2. **检查配置文件**是否有多余的默认源：
   - Windows：打开 `C:\Users\你的用户名\.condarc`
   - macOS / Linux：打开 `~/.condarc`

   用记事本或任意文本编辑器打开，确保文件中**没有** `defaults` 这一行。如果有的话，删除它并保存。

3. 如果清华源不稳定，可以临时加中科大源：

   ```bash
   conda config --add channels https://mirrors.ustc.edu.cn/anaconda/pkgs/main/
   ```

### 问题 3：创建环境时一直卡在 "Solving environment"

**原因**：conda 装包前需要计算所有依赖的版本兼容性。环境里包多了以后，老求解器会算得很慢。

![mamba 与 conda 速度对比](./images/5cb34f17ae48.png)

上图是 mamba 和 conda 在依赖解析速度上的对比，mamba 快了不少。

**解决方法：换用 mamba**

mamba 用 C++ 重写了依赖求解部分，解析速度比 conda 快 **10-100 倍**，命令语法基本一致。

```bash
# 在 base 环境中安装 mamba
conda install -n base -c conda-forge mamba

# 之后所有 conda 命令都可以用 mamba 替代，语法完全一样：
mamba create -n myenv python=3.11
mamba install pandas numpy
mamba update --all
```

> 装好之后，平时直接把 `conda` 换成 `mamba` 来用就行。

---

## 小结

![Python 数据科学工作流](./images/3516487eff54.png)

日常用 Anaconda 主要就是三件事：

1. **确认环境变量正常**：终端里跑 `conda --version` 能正确输出版本号。
2. **配好国内镜像源**：把 conda 和 pip 都切到清华或中科大源，省去等下载的时间。
3. **按项目建虚拟环境**：用好 `conda create`、`conda activate`、`conda deactivate`、`conda remove`，不同项目各用各的环境。

---

## Anaconda 与 Python 学习资源

![Jupyter Notebook 交互式编程环境](./images/c1acd5e0ca23.png)

装好配顺之后，可以看看下面几个资料：

- [Anaconda 官方文档](https://docs.anaconda.com)：查命令和配置细节用
- Jupyter Notebook：Anaconda 自带（如上图所示），写数据分析代码时边跑边看结果比较方便
- [菜鸟教程 Python 入门](https://www.runoob.com/python/python-tutorial.html)：补 Python 基础语法
- [Kaggle](https://www.kaggle.com)：找公开数据集练手
