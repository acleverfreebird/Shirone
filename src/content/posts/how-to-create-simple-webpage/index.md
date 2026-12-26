---
title: '如何编写最简单的网页'
published: 2025-12-21
description: '用最基础的 HTML 和 CSS 写一个能直接用浏览器打开的网页，介绍文档结构、常用标签和简单样式写法。'
image: ''
tags: ['HTML', 'CSS', 'Web开发', '前端基础', '入门教程']
category: 'Web开发'
draft: false
lang: 'zh-CN'
excerpt: '从零建一个 index.html，熟悉 HTML 基本结构、常用标签和简单的 CSS 样式。'
keywords: ['HTML教程', '网页制作', '前端入门', 'HTML基础', 'CSS入门', 'Web开发教程']
readingTime: 8
---

# 如何编写最简单的网页

做网页是入门编程里反馈很快的一种练习，写几行代码，保存后用浏览器打开就能看到效果。下面从零写一个最基础的网页。

## 准备工作

只需要一个文本编辑器（记事本、VSCode、Sublime Text 都行）和一个浏览器（Chrome、Firefox、Edge 等）。

## 第一个 HTML 文件

创建一个名为 `index.html` 的文件，输入以下代码：

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>我的第一个网页</title>
</head>
<body>
    <h1>欢迎来到我的网页</h1>
    <p>这是我创建的第一个网页！</p>
</body>
</html>
```

保存后双击文件用浏览器打开，就能看到页面了。

## 理解 HTML 结构

这几行标签的作用分别是：

- `<!DOCTYPE html>`：告诉浏览器这是HTML5文档
- `<html>`：HTML文档的根元素
- `<head>`：包含网页的元数据（标题、样式等）
- `<title>`：浏览器标签页显示的标题
- `<body>`：网页的可见内容
- `<h1>`：一级标题
- `<p>`：段落文本

## 常用 HTML 标签

### 标题标签
```html
<h1>一级标题</h1>
<h2>二级标题</h2>
<h3>三级标题</h3>
```

### 文本格式化
```html
<p>这是一个段落</p>
<strong>粗体文本</strong>
<em>斜体文本</em>
<br>  <!-- 换行 -->
```

### 链接和图片
```html
<a href="https://www.example.com">点击访问网站</a>
<img src="image.jpg" alt="图片描述">
```

### 列表
```html
<!-- 无序列表 -->
<ul>
    <li>项目1</li>
    <li>项目2</li>
</ul>

<!-- 有序列表 -->
<ol>
    <li>第一步</li>
    <li>第二步</li>
</ol>
```

## 添加 CSS 样式

在 `<head>` 标签中添加样式：

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>带样式的网页</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            max-width: 800px;
            margin: 0 auto;
            padding: 20px;
            background-color: #f5f5f5;
        }
        h1 {
            color: #333;
            text-align: center;
        }
        p {
            line-height: 1.6;
            color: #666;
        }
    </style>
</head>
<body>
    <h1>欢迎来到我的网页</h1>
    <p>这是一个带有样式的网页！</p>
</body>
</html>
```

## 完整示例

把上面的内容拼在一起，就是一个简单的个人主页示例：

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>我的个人主页</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            max-width: 800px;
            margin: 0 auto;
            padding: 20px;
            background-color: #f0f0f0;
        }
        h1 {
            color: #2c3e50;
            border-bottom: 3px solid #3498db;
            padding-bottom: 10px;
        }
        .section {
            background: white;
            padding: 20px;
            margin: 20px 0;
            border-radius: 5px;
            box-shadow: 0 2px 5px rgba(0,0,0,0.1);
        }
    </style>
</head>
<body>
    <h1>关于我</h1>
    
    <div class="section">
        <h2>个人简介</h2>
        <p>我是一名编程爱好者，正在学习Web开发。</p>
    </div>
    
    <div class="section">
        <h2>我的技能</h2>
        <ul>
            <li>HTML</li>
            <li>CSS</li>
            <li>JavaScript（学习中）</li>
        </ul>
    </div>
    
    <div class="section">
        <h2>联系方式</h2>
        <p>邮箱：<a href="mailto:example@email.com">example@email.com</a></p>
    </div>
</body>
</html>
```

## 下一步学习

写熟这些之后，可以接着看：

1. CSS 布局：Flexbox、Grid
2. JavaScript：给页面加交互
3. 响应式设计：适配不同屏幕尺寸
4. 现代框架：React、Vue、Astro 等

## 写代码时的习惯

- 保持缩进整齐，方便自己回头看
- 尽量用语义化标签
- 改完就刷新浏览器确认效果
- 多用开发者工具（F12）看元素和样式

## 小结

一个基础网页其实就是用 HTML 搭好骨架，再用 `<style>` 里的 CSS 调整字号、颜色和间距。先把上面的完整示例保存成 `index.html` 跑起来，试着改改里面的文字和颜色，很快就能摸清规律。