---
title: '手把手教你用Python构建一个MCP天气服务器：从零基础到SSE与Streamable HTTP实战'
published: 2026-03-25
description: '记录如何用 Python 和 FastMCP 搭建一个接入和风天气 API 的 MCP 服务器，并支持在 stdio、SSE 与 Streamable HTTP 三种传输协议之间切换。'
image: ''
tags: ['MCP', 'Python', 'FastMCP', 'AI', '实战']
category: 'AI'
draft: false
lang: 'zh-CN'
excerpt: '用 Python 和 FastMCP 搭建一个接入和风天气 API 的 MCP 服务器，支持 stdio、SSE 与 Streamable HTTP 三种传输协议切换。'
keywords: ['MCP', 'Model Context Protocol', 'FastMCP', 'Python', '天气API', 'SSE', 'Streamable HTTP', 'AI协议']
readingTime: 8
series: 'MCP开发实战'
seriesOrder: 1
---

这篇笔记记录怎么用 Python 的 `FastMCP` 写一个查天气的 MCP 服务器，接入和风天气 API，并支持在 `stdio`、`SSE` 和 `Streamable HTTP` 三种传输协议之间切换。

## MCP 是什么

如果不想给每个 AI 模型单独写一套工具适配代码，Model Context Protocol（MCP）就是用来统一这件事的。它常被比作 AI 世界的“USB-C 接口”：用一套标准协议（基于 JSON-RPC 2.0 双向通信），让不同模型和客户端以一致的方式调用外部工具、读取数据。

一个 MCP 服务器主要包含三个组件：

- Tools（工具）：AI 模型可以直接调用的函数，比如“获取当前天气”“发送邮件”，也是本文主要写的部分。
- Resources（资源）：可被读取的结构化数据，比如配置文件、数据库记录。
- Prompts（提示词）：预定义的提示模板，用来约束特定场景下的交互方式。

## 准备环境

按最省事的方式把环境搭起来。

### Python 环境

确保 Python 版本在 3.10 以上，终端里看一眼：

```bash
python --version
```

如果版本不够，去 Python 官网装新版本，安装时记得勾选 “Add Python to PATH”。

### 安装 MCP SDK

这里用官方推荐的 `uv`，比 `pip` 快不少，也方便管依赖：

```bash
# 安装uv（Windows用PowerShell，Mac/Linux用Terminal）
pip install uv

# 验证安装
uv --version
```

创建项目目录并初始化：

```bash
mkdir weather-mcp-server
cd weather-mcp-server
uv init
```

添加依赖：

```bash
uv add "mcp[cli]"
uv add requests python-dotenv
```

装好之后目录大概长这样：

```
weather-mcp-server/
├── .venv/          # 虚拟环境（自动生成）
├── main.py         # 入口文件
├── pyproject.toml  # 项目配置
└── README.md       # 项目说明
```

`uv` 生成的 `pyproject.toml` 和 `uv.lock` 会直接把依赖版本管住，比手动维护 `requirements.txt` 省心。

### 获取和风天气 API Key

去 [和风天气开发者控制台](https://console.qweather.com) 注册账号，创建一个免费订阅的项目，就能拿到一个 API Key。

免费版每天有 1000 次查询额度，个人开发够用。在项目根目录新建 `.env` 文件把 Key 存进去：

```bash
# .env
QWEATHER_API_KEY=你的API_KEY
```

不要把 API Key 硬编码进代码里，也别不小心提交到 GitHub。

## Step 1：搭一个 FastMCP 骨架

在项目目录下创建 `server.py`：

```python
# server.py
from mcp.server.fastmcp import FastMCP
from dotenv import load_dotenv
import os
import requests
import json

# 加载环境变量
load_dotenv()

# 创建MCP服务器实例，名字叫"WeatherServer"
mcp = FastMCP("WeatherServer")

if __name__ == "__main__":
    # 使用STDIO协议运行服务器
    mcp.run(transport='stdio')
```

就这几行，一个最基础的 MCP 服务器就有了。`FastMCP` 把协议层的细节封装掉了，写代码时只需要管自己的业务逻辑。

## Step 2：接入和风天气 API

和风天气的实时天气接口地址是 `https://devapi.qweather.com/v7/weather/now`。

这个接口要传 LocationID 而不是城市名，所以先写个函数用城市名查对应的 LocationID，再写个函数拿实时天气。把下面两个函数加进 `server.py`：

```python
def get_location_id(city_name: str) -> str:
    """
    根据城市名称获取和风天气的LocationID
    """
    url = "https://geoapi.qweather.com/v2/city/lookup"
    params = {
        "location": city_name,
        "key": os.getenv("QWEATHER_API_KEY")
    }
    
    try:
        response = requests.get(url, params=params, timeout=10)
        data = response.json()
        
        if data.get("code") == "200" and data.get("location"):
            return data["location"][0]["id"]
        else:
            return None
    except Exception as e:
        print(f"查询城市ID失败: {e}")
        return None


def fetch_weather(location_id: str) -> dict:
    """
    根据LocationID获取实时天气数据
    """
    url = "https://devapi.qweather.com/v7/weather/now"
    params = {
        "location": location_id,
        "key": os.getenv("QWEATHER_API_KEY")
    }
    
    try:
        response = requests.get(url, params=params, timeout=10)
        data = response.json()
        
        if data.get("code") == "200":
            return data.get("now", {})
        else:
            return {"error": f"API返回错误码: {data.get('code')}"}
    except Exception as e:
        return {"error": f"请求失败: {e}"}
```

## Step 3：注册 MCP 工具函数

用 `@mcp.tool()` 装饰器把天气查询函数暴露成客户端可以调用的 Tool。完整代码：

```python
# server.py 完整代码
from mcp.server.fastmcp import FastMCP
from dotenv import load_dotenv
import os
import requests
import json

load_dotenv()

# 创建MCP服务器实例
mcp = FastMCP("WeatherServer")


def get_location_id(city_name: str) -> str:
    """根据城市名称获取和风天气的LocationID"""
    url = "https://geoapi.qweather.com/v2/city/lookup"
    params = {
        "location": city_name,
        "key": os.getenv("QWEATHER_API_KEY")
    }
    
    try:
        response = requests.get(url, params=params, timeout=10)
        data = response.json()
        
        if data.get("code") == "200" and data.get("location"):
            return data["location"][0]["id"]
        return None
    except Exception as e:
        print(f"查询城市ID失败: {e}")
        return None


def fetch_weather(location_id: str) -> dict:
    """根据LocationID获取实时天气数据"""
    url = "https://devapi.qweather.com/v7/weather/now"
    params = {
        "location": location_id,
        "key": os.getenv("QWEATHER_API_KEY")
    }
    
    try:
        response = requests.get(url, params=params, timeout=10)
        data = response.json()
        
        if data.get("code") == "200":
            return data.get("now", {})
        return {"error": f"API返回错误码: {data.get('code')}"}
    except Exception as e:
        return {"error": f"请求失败: {e}"}


@mcp.tool()
def get_current_weather(city_name: str) -> str:
    """
    获取指定城市的当前天气信息
    
    Args:
        city_name: 城市名称，例如"北京"、"上海"、"广州"
    
    Returns:
        包含温度、湿度、天气状况等信息的字符串
    """
    # 获取LocationID
    location_id = get_location_id(city_name)
    if not location_id:
        return f"抱歉，没有找到城市「{city_name}」的天气信息，请检查城市名称是否正确。"
    
    # 获取天气数据
    weather_data = fetch_weather(location_id)
    
    if "error" in weather_data:
        return weather_data["error"]
    
    # 格式化返回结果
    result = f"""
📍 城市：{city_name}
🌡️ 温度：{weather_data.get('temp', 'N/A')}°C
💧 湿度：{weather_data.get('humidity', 'N/A')}%
☁️ 天气：{weather_data.get('text', 'N/A')}
💨 风向：{weather_data.get('windDir', 'N/A')}
🌀 风力等级：{weather_data.get('windScale', 'N/A')}级
👁️ 能见度：{weather_data.get('vis', 'N/A')} km
    """
    return result.strip()


@mcp.tool()
def get_weather_by_location(latitude: float, longitude: float) -> str:
    """
    根据经纬度获取当前天气信息
    
    Args:
        latitude: 纬度，例如 39.9042
        longitude: 经度，例如 116.4074
    
    Returns:
        包含温度、湿度、天气状况等信息的字符串
    """
    # 构建经纬度格式
    location = f"{longitude},{latitude}"
    
    url = "https://devapi.qweather.com/v7/weather/now"
    params = {
        "location": location,
        "key": os.getenv("QWEATHER_API_KEY")
    }
    
    try:
        response = requests.get(url, params=params, timeout=10)
        data = response.json()
        
        if data.get("code") != "200":
            return f"获取天气信息失败，错误码: {data.get('code')}"
        
        now = data.get("now", {})
        result = f"""
📍 位置：{latitude}, {longitude}
🌡️ 温度：{now.get('temp', 'N/A')}°C
💧 湿度：{now.get('humidity', 'N/A')}%
☁️ 天气：{now.get('text', 'N/A')}
💨 风向：{now.get('windDir', 'N/A')}
🌀 风力等级：{now.get('windScale', 'N/A')}级
👁️ 能见度：{now.get('vis', 'N/A')} km
        """
        return result.strip()
    except Exception as e:
        return f"请求失败: {e}"


if __name__ == "__main__":
    # 使用STDIO协议运行服务器（本地调试用）
    mcp.run(transport='stdio')
```

不到 120 行代码，两个 Tool 分别支持按城市名和经纬度查天气，客户端连上之后就能直接调。

## Step 4：切换传输协议（SSE 与 Streamable HTTP）

前面用的是 `transport='stdio'`（标准输入输出），适合本地调试；如果要把服务独立跑起来给多个客户端连，就得看 SSE 和 Streamable HTTP 这两种传输协议。

### 三种协议的区别

| 传输协议 | 适用场景 | 特点 |
|---------|---------|------|
| stdio | 本地开发、命令行工具 | 最简单，客户端启动服务器子进程，1 对 1 通信 |
| SSE | 服务器独立运行、多客户端连接 | 基于 HTTP 的服务器推送，仅单向通信 |
| Streamable HTTP | 远程部署、云原生、企业级应用 | 双向流式通信，支持断点续传 |

SSE 模式让服务器可以作为独立进程运行，支持多个客户端连接和断开，解开了 `stdio` 模式下“一个客户端绑一个子进程”的耦合。客户端通过 EventSource 建长连接，服务器往外推送数据。

Streamable HTTP 是 MCP 在 2025 年 3 月引入的新传输方式，用来补 SSE 的短板。它基于 HTTP 做双向流式传输，比单向推送灵活不少。

### 切到 SSE 模式

改一下 `mcp.run()` 的 `transport` 参数就行：

```python
if __name__ == "__main__":
    # SSE模式：服务器独立运行，支持多客户端连接
    mcp.run(transport='sse', host='0.0.0.0', port=8000)
```

启动后会暴露两个端点：`GET /sse` 用于建立持久连接，`POST /message` 用于接收 JSON-RPC 消息。

### 切到 Streamable HTTP 模式

同样改参数即可：

```python
if __name__ == "__main__":
    # Streamable HTTP模式：现代HTTP流式传输
    mcp.run(transport='streamable-http', host='0.0.0.0', port=8000, path='/mcp')
```

和 SSE 相比的主要变化：

| 特性 | SSE | Streamable HTTP |
|------|-----|-----------------|
| 通信方向 | 仅服务器→客户端 | 双向通信 |
| 断点续传 | 不支持 | 支持 |
| 无状态设计 | 不支持 | 支持，适合 Serverless 部署 |
| 防火墙/代理兼容性 | 长连接可能被终止 | 兼容性较好 |
| 企业级部署 | 有限 | 原生支持 |

Streamable HTTP 的思路是单一端点加按需升级：客户端用 HTTP POST 发 JSON-RPC 消息，服务器可以回单个 JSON 响应，也可以切到 SSE 流继续推送。多轮交互或长任务场景下会顺手很多。

### 用命令行参数切换协议

调试时不想反复改代码的话，可以从命令行参数读 `transport` 和端口：

```python
# server.py 末尾添加
if __name__ == "__main__":
    import sys
    
    # 默认使用stdio
    transport = sys.argv[1] if len(sys.argv) > 1 else "stdio"
    port = int(sys.argv[2]) if len(sys.argv) > 2 else 8000
    
    if transport == "sse":
        print(f"🚀 启动SSE模式服务器，端口: {port}")
        mcp.run(transport='sse', host='0.0.0.0', port=port)
    elif transport == "streamable-http":
        print(f"🚀 启动Streamable HTTP模式服务器，端口: {port}")
        mcp.run(transport='streamable-http', host='0.0.0.0', port=port, path='/mcp')
    else:
        print("🚀 启动STDIO模式服务器（本地调试）")
        mcp.run(transport='stdio')
```

运行方式：

```bash
# stdio模式（默认）
python server.py

# SSE模式
python server.py sse 8000

# Streamable HTTP模式
python server.py streamable-http 8000
```

### 怎么选协议

本地开发调试直接用 `stdio` 就行；内网多客户端共用一个服务可以考虑 `SSE`；如果是云原生部署、Serverless 或正式线上环境，优先用官方推荐的 `Streamable HTTP`。

## 测试与调试

### 用 MCP Inspector 调试

MCP 官方带了一个调试工具 `Inspector`，前面装过 `mcp[cli]` 的话直接能用，没装就先补上：

```bash
uv add "mcp[cli]"
```

启动调试：

```bash
# 测试stdio模式
mcp dev server.py

# 测试SSE模式
mcp dev server.py --transport sse --port 8000

# 测试Streamable HTTP模式
mcp dev server.py --transport streamable-http --port 8000
```

它会打开一个 Web 界面，可以直接在里面调 `get_current_weather` 看返回结果。

### 用 curl 测试 Streamable HTTP

如果起了 Streamable HTTP 服务（端口 8000，路径 `/mcp`），可以用 `curl` 发个初始化请求确认服务通没通：

```bash
# 发送初始化请求
curl -X POST http://localhost:8000/mcp \
  -H "Content-Type: application/json" \
  -d '{
    "jsonrpc": "2.0",
    "method": "initialize",
    "params": {
      "protocolVersion": "2025-03-26",
      "capabilities": {}
    },
    "id": 1
  }'
```

跑通之后，把它配进 Cursor、Claude Desktop 或 Cherry Studio，问一句“北京今天天气怎么样”，客户端就会自动调 `get_current_weather` 拉回实时数据。

如果想继续往里加功能，和风天气还有 `/v7/weather/7d`（7 天预报）、`/v7/warning/now`（天气预警）、`/v7/astronomy/sun`（日出日落）和 `/v7/air/now`（空气质量）这几个现成接口，各自包一个 `@mcp.tool()` 函数就行，协议层的东西交给 `FastMCP` 处理。

如果要部署到云端，把 `.env` 里的 API Key 改成环境变量，`transport` 选 `streamable-http` 模式，前面再挂一层反向代理（Nginx 或 Caddy）和必要的鉴权，基本就能稳定跑起来。

## 参考链接

- [和风天气开发服务](https://dev.qweather.com/)：API 文档和注册入口
- [MCP 官方文档](https://modelcontextprotocol.io/)：协议规范和参考文档
- [MCP Python SDK](https://github.com/modelcontextprotocol/python-sdk)：官方 Python 实现
- [MCP Inspector 使用指南](https://modelcontextprotocol.io/docs/tools/inspector)：调试工具的使用方法
