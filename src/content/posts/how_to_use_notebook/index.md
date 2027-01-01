---
title: 如何使用Jupyter Notebook
published: 2025-08-13
description: 'Jupyter Notebook 入门笔记：安装 Anaconda、创建 Notebook、区分代码和 Markdown 单元格、用 matplotlib 画一张简单折线图，以及几个常见问题排查。'
image: ''
tags: ['Python', 'Jupyter Notebook', 'Anaconda', '数据分析', '可视化']
category: 'Python'
draft: false
lang: 'zh-CN'
---

## 什么是 Jupyter Notebook

平时刚学 Python 或者做数据分析时，每次改一行代码都要从头跑一遍 `.py` 脚本挺麻烦的。Jupyter Notebook 把代码、运行结果和 Markdown 笔记放在同一个页面里，写一段就能单独跑一段，即时看输出和图表，非常适合拿来写实验代码和记学习笔记。

## 安装与启动

### 下载 Anaconda

Python Notebook 需要 Python 环境支持，最省事的方式是直接装 **Anaconda**：

1. 访问 Anaconda 官网（https://www.anaconda.com/download）
2. 按系统（Windows/macOS/Linux）下载对应的 Python 3.x 版本
3. 运行安装程序

### 安装时注意

- Windows 用户：如果看到 **"Add Anaconda to my PATH environment variable"** 选项，按需勾选
- macOS/Linux 用户：默认选项一路装完就行

### 启动 Jupyter Notebook

安装完成后：

1. Windows 从开始菜单打开 "Anaconda Navigator"，macOS 从启动台打开
2. 在 Navigator 里找到 "Jupyter Notebook"，点 "Launch"

等一会儿，浏览器会自动打开 Notebook 界面。

## 界面和单元格

打开后主要就是四个区域：

- 标题栏：显示当前 Notebook 的名称（默认 "Untitled"）
- 菜单栏：File / Edit / View 等操作菜单
- 工具栏：保存、添加单元格、运行代码等常用按钮
- 单元格区域：主要写代码和文字的地方

### 单元格（Cell）

Notebook 页面由一个个单元格组成，常用两种：

- 代码单元格：用来写 Python 代码（左边有 `In [ ]:` 标记）
- Markdown 单元格：用来写文字说明

## 基本操作

### 创建新 Notebook

1. 在文件列表页右上角点 **"New"**
2. 在下拉菜单中选择 **"Python 3"**（或类似选项）

点顶部的 "Untitled" 可以直接重命名。

### 跑第一段代码

1. 在第一个单元格中输入以下代码：
   ```python
   print("Hello World! 你好，世界！")
   ```

2. 运行方式有三种：
   - 点击工具栏的运行按钮
   - 按快捷键 `Shift + Enter`
   - 菜单栏选择 Cell → Run Cells

3. 运行后单元格下方会输出：
   ```
   Hello World! 你好，世界！
   ```

### 添加和编辑单元格

- 添加单元格：点工具栏的 `+` 按钮，或者按快捷键 `B` 在下方插入
- 删除单元格：选中后点工具栏的剪刀按钮
- 切换单元格类型：选中后在工具栏下拉菜单里把默认的 "Code" 切到 "Markdown"

## 常用 Markdown 语法

写说明文字时可以切到 Markdown 单元格，常用语法有这几个：

### 标题

```markdown
# 一级标题（最大）
## 二级标题
### 三级标题（这样的大小）
#### 四级标题
```

### 列表

无序列表：
```markdown
- 苹果
- 香蕉
- 橙子
```

有序列表：
```markdown
1. 第一步：准备材料
2. 第二步：开始烹饪
3. 第三步：享用美食
```

### 文字样式

```markdown
**加粗文字**（像这样）
*斜体文字*（像这样）
`代码样式`（用于突出关键词）
```

### 链接和图片

```markdown
[百度一下](https://www.baidu.com)  <!-- 链接 -->
![猫咪图片](https://example.com/cat.jpg)  <!-- 图片 -->
```

## 画一张折线图

下面用 Notebook 和 matplotlib 画一个简单的折线图。

### 准备工作

在新的代码单元格中输入并运行（`Shift + Enter`）：

```python
# 导入绘图库
import matplotlib.pyplot as plt
# 设置中文显示（避免中文乱码）
plt.rcParams["font.family"] = ["SimHei", "WenQuanYi Micro Hei", "Heiti TC"]
```

### 绘制折线图

```python
# 准备数据（x轴和y轴的值）
x = [1, 2, 3, 4, 5]  # 天数
y = [2, 4, 6, 8, 10]  # 学习时间（小时）

# 创建图表
plt.figure(figsize=(8, 4))  # 设置图表大小

# 绘制折线
plt.plot(x, y, marker='o', color='skyblue', linewidth=2)

# 添加标题和标签
plt.title('我的学习进度')  # 图表标题
plt.xlabel('学习天数')      # x轴标签
plt.ylabel('累计学习时间（小时）')  # y轴标签

# 显示网格线
plt.grid(True, linestyle='--', alpha=0.7)

# 显示图表
plt.show()
```

运行后就会在单元格下方直接看到生成的折线图。

## 常见问题

### 没装 Anaconda 怎么办

如果已经装了 Python，直接用 pip 装 Notebook 就行：
```
pip install jupyter notebook
```
装完在命令行运行 `jupyter notebook` 启动。

### 怎么装新的 Python 库

在代码单元格里用 `!pip install 库名`：
```python
!pip install pandas  # 安装数据分析库pandas
!pip install numpy   # 安装数值计算库numpy
```

### 单元格运行没反应

1. 检查代码有没有语法错误
2. 菜单栏选择 Kernel → Restart 重启内核
3. 关掉标签页，从 Anaconda Navigator 重新启动

## 后续可以看看

用熟了单元格操作和快捷键（`Shift + Enter` 运行、`B` 在下方新建单元格）之后，日常写小脚本和画图基本就够用了。后面如果需要同时管理多个文件或终端，可以试试 **JupyterLab**，或者直接在 VS Code 里装 Jupyter 插件打开 `.ipynb` 文件。

- 官方文档：https://jupyter-notebook.readthedocs.io