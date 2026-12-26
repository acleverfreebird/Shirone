---
title: "使用 IndexNow API 自动推送网站更新到搜索引擎"
published: 2026-02-21
description: "记录如何用 Python 脚本配合 IndexNow API 自动推送网站更新到 Bing 等搜索引擎，包括密钥配置、sitemap 解析、批量提交和 GitHub Actions 集成。"
image: './images/cover.png'
tags: ["SEO", "IndexNow", "Python", "Bing", "搜索引擎优化"]
category: "技术教程"
draft: false
lang: "zh-CN"
---

![IndexNow 把新页面推送给搜索引擎](./images/cover.png)

*图：新页面发布后，第一时间推送给搜索引擎（AI 生成插图）*

发了新文章，最烦的事之一就是等搜索引擎慢慢来抓。IndexNow 可以省掉一部分等待：站点更新后主动发个请求通知搜索引擎来抓就行。下面记录一下用 Python 脚本配合 sitemap 自动推送到 IndexNow 的配置过程。

## 什么是 IndexNow

IndexNow 是一个开放协议，通过一次 HTTP 请求通知搜索引擎哪些 URL 有变化。目前主要支持的搜索引擎有 Bing、Yandex 和 Seznam.cz。

### 和传统抓取的区别

| 特性 | 传统方式 | IndexNow |
|------|----------|----------|
| 收录速度 | 数天至数周 | 几分钟到几小时 |
| 主动性 | 被动等待 | 主动通知 |
| 资源消耗 | 频繁爬取 | 按需抓取 |
| 配置难度 | 简单 | 中等 |

本站启用 IndexNow 后，新发布的文章通常在 10-30 分钟内就能在 Bing 里搜到。

## 准备工作

### 1. 申请 IndexNow API 密钥

去 [Bing 网站管理员工具](https://www.bing.com/webmasters) 或 [IndexNow 官网](https://www.indexnow.org/) 生成一个 API 密钥。

拿到密钥后放到网站根目录：

1. 新建一个文本文件，文件名用密钥本身（例如：`5474f3826c5b4b9ea03c15dcee108f7c.txt`）
2. 文件内容也填同一个密钥
3. 上传到网站根目录，保证能通过 `https://你的域名/密钥.txt` 访问

验证方法很简单，浏览器直接打开 `https://your-domain.com/your-key.txt`，能看到纯文本密钥就对了。

### 2. 确认站点地图可访问

确保你的网站已经生成了标准的 XML 格式站点地图（sitemap），并且可以通过 URL 直接访问，例如：

```
https://www.yourdomain.com/sitemap-0.xml
https://www.yourdomain.com/sitemap.xml
```

## 推送脚本

下面的 Python 脚本会拉取 sitemap 并逐条推送到 IndexNow：

```python
import requests
import xml.etree.ElementTree as ET
import json
import time

# --- 配置区域 ---
# 你的站点地图 URL
SITEMAP_URL = "https://www.yourdomain.com/sitemap-0.xml"

# 你的 IndexNow API 密钥
INDEXNOW_API_KEY = "your_api_key_here"

# 你的网站域名
HOST = "www.yourdomain.com"

# IndexNow API 端点
INDEXNOW_API_URL = "https://api.indexnow.org/indexnow"


def fetch_and_parse_sitemap():
    """获取并解析站点地图，提取所有 URL。"""
    print(f"正在获取站点地图: {SITEMAP_URL}")
    
    try:
        response = requests.get(SITEMAP_URL, timeout=10)
        response.raise_for_status()
    except requests.exceptions.RequestException as e:
        print(f"获取站点地图失败: {e}")
        return []

    print("站点地图获取成功，正在解析 URL...")
    
    try:
        # 注册 XML 命名空间
        namespaces = {'sm': 'http://www.sitemaps.org/schemas/sitemap/0.9'}
        root = ET.fromstring(response.content)
        
        # 提取所有 <loc> 标签中的 URL
        urls = [elem.text for elem in root.findall('sm:url/sm:loc', namespaces)]
        return urls
    except ET.ParseError as e:
        print(f"解析 XML 时出错: {e}")
        return []


def submit_to_indexnow(url_list):
    """将 URL 列表提交到 IndexNow API。"""
    if not url_list:
        print("没有需要提交的 URL。")
        return

    key_location = f"https://{HOST}/{INDEXNOW_API_KEY}.txt"

    payload = {
        "host": HOST,
        "key": INDEXNOW_API_KEY,
        "keyLocation": key_location,
        "urlList": url_list
    }

    headers = {
        'Content-Type': 'application/json; charset=utf-8'
    }

    print(f"正在提交: {url_list[0]}")
    
    try:
        response = requests.post(
            INDEXNOW_API_URL,
            headers=headers,
            data=json.dumps(payload),
            timeout=10
        )
        
        # IndexNow 返回 200 或 202 都表示成功
        if response.status_code in [200, 202]:
            print(f"✅ 提交成功 (状态码: {response.status_code})")
        else:
            print(f"❌ 提交失败 (状态码: {response.status_code})")
            print(f"响应内容: {response.text}")

    except requests.exceptions.RequestException as e:
        print(f"请求异常: {e}")


if __name__ == "__main__":
    urls_to_submit = fetch_and_parse_sitemap()
    
    if urls_to_submit:
        print(f"\n共发现 {len(urls_to_submit)} 个 URL，开始推送...\n")
        
        for i, url in enumerate(urls_to_submit, 1):
            print(f"[{i}/{len(urls_to_submit)}] ", end="")
            submit_to_indexnow([url])
            # 添加延迟，避免请求过于频繁
            time.sleep(0.5)
        
        print("\n✨ 所有 URL 推送完成！")
    else:
        print("未能从站点地图中获取任何 URL。")
```

### 关键点

解析 sitemap XML 时需要带上命名空间，不然 `findall` 会查空：
```python
namespaces = {'sm': 'http://www.sitemaps.org/schemas/sitemap/0.9'}
urls = [elem.text for elem in root.findall('sm:url/sm:loc', namespaces)]
```

请求体里同时要带上密钥和密钥文件 URL，供搜索引擎核对站点归属：
```python
payload = {
    "host": HOST,
    "key": INDEXNOW_API_KEY,
    "keyLocation": key_location,
    "urlList": url_list
}
```

## 使用方法

先装一下依赖：

```bash
pip install requests
```

然后把脚本开头的三个配置改成自己的：

| 配置项 | 说明 | 示例值 |
|--------|------|--------|
| `SITEMAP_URL` | 你的站点地图完整 URL | `https://example.com/sitemap.xml` |
| `INDEXNOW_API_KEY` | 从 Bing 获取的 API 密钥 | `a1b2c3d4e5f6...` |
| `HOST` | 你的域名（不含协议） | `www.example.com` |

直接运行：

```bash
python indexnow_pusher.py
```

运行后你会看到类似这样的输出：

```
正在获取站点地图: https://www.example.com/sitemap-0.xml
站点地图获取成功，正在解析 URL...

共发现 25 个 URL，开始推送...

[1/25] 正在提交: https://www.example.com/post-1
✅ 提交成功 (状态码: 200)
[2/25] 正在提交: https://www.example.com/post-2
✅ 提交成功 (状态码: 200)
...
✨ 所有 URL 推送完成！
```

## 集成到 CI/CD

用 GitHub Actions 的话，可以配个工作流在推送到主分支时自动跑一次：

```yaml
name: Push to IndexNow

on:
  push:
    branches: [main]

jobs:
  indexnow:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Setup Python
        uses: actions/setup-python@v5
        with:
          python-version: '3.11'
      
      - name: Install dependencies
        run: pip install requests
      
      - name: Push to IndexNow
        run: python scripts/indexnow_pusher.py
```

这样，每次你推送代码到主分支时，站点地图中的 URL 都会自动推送给搜索引擎。

## 常见问题

**推送返回成功，但文章还是搜不到？**  
IndexNow 只是发个通知，什么时候抓、收不收录还是搜索引擎说了算。通常等几分钟到几小时，内容太薄也可能不收。

**单次推送有数量上限吗？**  
官方建议单次不超过 10,000 个 URL，个人博客一般碰不到这个限制。

**可以频繁推送吗？**  
最好只在内容真有更新时推。一直发重复或无效推送容易被限流。

**密钥文件一定要放根目录吗？**  
是的，协议要求放到域名根路径下做所有权校验。

**Google 支持 IndexNow 吗？**  
目前还不认，Google 那边继续交 Sitemap 就行。

## 小结

把 IndexNow 推送脚本挂到 GitHub Actions 后，每次发新文章基本不用再手动去 Bing 站长后台提交 URL 了。不过要注意 Google 目前还不认 IndexNow，Google 那边还是得靠常规的 Sitemap 和 Search Console。
