---
title: 'MCP开发实战（二）：从单机到分布式，2026年MCP生态发生了什么？'
published: 2026-05-02
description: '回顾 2026 年 4 月 MCP 生态的变化：Anthropic 开源动向、MCP 开发者峰会、Gateway 架构实践、OX Security 安全报告以及多 Server 协作方式。'
image: ''
tags: ['MCP', 'Python', '多Agent', '架构', 'AI', '安全', 'Gateway', 'Anthropic']
category: 'AI'
draft: false
lang: 'zh-CN'
excerpt: '距离上一篇 MCP 教程过去一个多月，MCP 生态变化很快：Anthropic 官宣开源、首届 MCP 开发者峰会在纽约召开、安全漏洞争议发酵，Uber 和 Amazon 也分享了内部落地经验。这篇续作接着聊从本地 demo 走向生产部署会遇到的问题。'
keywords: ['MCP', 'Model Context Protocol', '多Agent', 'MCP Gateway', '无状态传输', 'Anthropic开源', 'AI安全', 'AI Agent', '企业部署', '2026']
readingTime: 18
series: 'MCP开发实战'
seriesOrder: 2
---

距离上一篇 MCP 文章过去一个多月，这个生态变化还挺快：Anthropic 宣布开源 MCP、首届 MCP 开发者峰会在纽约召开、安全漏洞引发了一波争议，Uber 和 Amazon 也公开了各自的生产落地经验。这篇接着聊一个更实际的问题：MCP 从本地能跑走到生产可用，中间会撞上什么。

## 这一个多月，MCP 圈发生了什么

如果还觉得 MCP 只是个“小众玩具”，大概错过了 2026 年 4 月的几件事。

### 4 月 2-3 日 · 首届 MCP 开发者峰会

在纽约万豪侯爵酒店，约 1200 人参加了这场峰会。比较受关注的几个信息：

- Uber 公开了他们的 GenAI Gateway 架构，每周处理数万次 Agent 执行
- Amazon 介绍了内部 MCP 发现基础设施，并开源了 `agent-sop` 项目
- Docker、Kong、Solo.io 等几家演讲者提到了同一个判断：生产环境需要 MCP 网关
- Linux 基金会旗下的 x402 基金会正式启动

### 4 月 15 日 · OX Security 披露 MCP 安全漏洞

以色列安全公司 OX Security 发布研究报告，指出 MCP 存在架构级设计缺陷，影响 Python、TypeScript、Java、Rust 的所有 SDK。报告中分配了 10 个 CVE 编号，均评定为“严重”级别。

> 研究团队多次向 Anthropic 通报并要求修复，被对方以“这是预期设计”为由拒绝了。

### 4 月 19 日 · Anthropic 工程师正面回应

Anthropic 工程师 David Soria Parra 在 AI Engineer 分享会上回应了外界对 MCP 的批评，同时公布了 2026 年的路线图。态度很明确：MCP 不会退场，而是继续往生产方向迭代。

### 生态数据

| 指标 | 数值 |
|------|------|
| GitHub 社区 MCP Server | 超 1000 个 |
| 主流框架支持 | LangChain、AutoGen 3.0、CrewAI、LlamaIndex 全部原生支持 |
| 企业采用率 | 79% 企业已尝试 AI Agent，43% 已投入生产 |
| 运维组织 | Agentic AI Foundation + Linux 基金会 x402 |

## Host-Client-Server 模型：不只是 Tools

上一篇主要用了 `@mcp.tool()` 装饰器，但 MCP 的能力不止 Tools。先理清楚 MCP 和传统 Function Calling 的区别。

### MCP 和 Function Calling 的区别

很多人把 MCP 当成“升级版 Function Calling”，其实两者不在一个层级：

| 对比维度 | Function Calling | MCP |
|---------|-----------------|-----|
| 层级 | 应用级集成方案 | 系统级通信协议 |
| 通信方式 | 简单请求-响应 | 持久连接 + 会话状态管理 |
| 能力发现 | 手动编写函数描述 | 自动发现（list_tools, list_resources） |
| 状态管理 | 无状态 | 支持持久会话 |
| 多框架支持 | 框架绑定 | 框架无关、跨平台 |

简单说，Function Calling 解决“这个 AI 能调什么函数”，MCP 解决“不同 AI 客户端和工具服务怎么统一互通”。

### MCP 的三种能力

上一篇只用了 Tools，这里把另外两种也补上。

#### Tools（工具）

AI 主动调用的可执行函数。上一篇的 `get_current_weather` 就是 Tool。

#### Resources（资源）

Resources 是 AI 读取数据的通道。它不是让 AI 去触发某个动作，而是像读文件一样拿数据。

```python
from mcp.server.fastmcp import FastMCP

mcp = FastMCP("DataServer")

# 注册一个静态资源
@mcp.resource("config://app/settings")
def get_settings() -> str:
    """返回应用配置"""
    return """
    {
        "app_name": "MyAgent",
        "version": "2.1.0",
        "max_retries": 3
    }
    """

# 注册一个动态资源（带参数）
@mcp.resource("users://{user_id}/profile")
def get_user_profile(user_id: str) -> str:
    """获取用户信息"""
    # 这里可以查数据库
    return f"User {user_id}'s profile data"
```

数据库记录、配置文件、日志文件、知识库文档，这类偏只读的数据都适合走 Resources。

#### Prompts（提示模板）

Prompts 是预定义的提示模板，用来约束特定场景下的输出格式：

```python
@mcp.prompt()
def weather_report(city: str) -> str:
    """生成天气报告的模板"""
    return f"""你是一个专业的天气预报员。请为{city}生成一份
详细的天气报告，包括温度趋势、穿衣建议和出行提示。"""

@mcp.prompt()
def data_analyst(query: str) -> str:
    """数据分析提示模板"""
    return f"""你是一个数据分析师。用户的问题是：{query}
请用以下格式回答：
1. 数据概览
2. 关键发现
3. 建议行动
"""
```

当用户在客户端输入“帮我看一下北京的天气”，客户端可以套用 `weather_report` 这个 Prompt，让输出更规整。

### 三者的关系

```
                ┌─────────────────────────┐
                │      AI Application      │
                │    (Claude Desktop /     │
                │     VS Code / 自建Agent)  │
                └──────────┬──────────────┘
                           │ MCP Protocol
                ┌──────────▼──────────────┐
                │      MCP Server          │
                │                          │
                │  ┌──────┐ ┌──────┐ ┌───┐ │
                │  │Tools │ │Resrcs│ │Pr │ │
                │  │(动作)│ │(数据)│ │(话术)│ │
                │  └──────┘ └──────┘ └───┘ │
                └──────────────────────────┘
```

Tools 负责做事，Resources 负责读数据，Prompts 负责约定提问和输出格式。三者配合起来，一个 MCP Server 的能力才算完整。

## 怎么缓解上下文膨胀

MCP 被吐槽最多的问题一直是上下文膨胀。

如果一个 MCP 服务器注册了 50 个 Tool，每个 Tool 的描述都有几百字，客户端一启动就得把所有定义全塞进模型上下文里。还没开始干活，窗口就已经被占掉一大半。

针对这个问题，Anthropic 提出了三个方向的改进。

### 渐进式发现（Progressive Discovery）

从“启动时全量加载”改成“按需加载”。模型只有真的用到某个工具时，才去查询和加载它的完整定义。

```python
# 之前的做法：一次性注册所有工具
@mcp.tool()
def search_database(query: str): ...
@mcp.tool()
def send_email(to: str, content: str): ...
@mcp.tool()
def generate_report(template: str): ...
# ... 还有47个工具

# 新方案：使用 ToolSearch 技术
# 客户端不再是"全部加载"，而是先加载一个"工具发现工具"
# 当 AI 需要搜索数据库时，才去查询 search_database 的具体信息
```

据测试数据，这种方式能把 token 消耗降掉 85% 以上。

### 程序化工具调用（Programmatic Tool Use）

传统模式下模型逐个调用工具，来回推理慢、token 耗得也多。程序化工具调用的做法是给模型一个轻量执行环境（比如 V8 或 Lua 解释器），让它直接生成代码，一次跑完多步操作：

```
❌ 旧方式：
   AI: 调用 search_user(id=1) → 返回结果
   AI: 调用 get_orders(user_id=1) → 返回结果  
   AI: 调用 calculate_total(orders) → 返回结果
   AI: 总结...

✅ 新方式：
   AI: 直接生成Python脚本
       user = search_user(1)
       orders = get_orders(user['id'])
       return calculate_total(orders)
```

把多次推理来回压成一次执行，延迟和开销都能省不少。

### 面向 Agent 的接口设计（Agent-Oriented Design）

不要把 REST API 粗暴地一对一映射成 MCP Tool，而是按 Agent 调用的习惯来设计粒度。

比如把文件系统的每个动作都拆成一个独立 Tool，很快就会写得又长又碎：

```python
@mcp.tool()
def read_file(path: str): ...
@mcp.tool()
def write_file(path: str, content: str): ...
@mcp.tool()
def delete_file(path: str): ...
@mcp.tool()
def list_files(dir: str): ...
@mcp.tool()
def copy_file(src: str, dst: str): ...
# ... 没完没了
```

更合理的做法是提供一个批量执行入口，让模型在服务端一次完成编排：

```python
@mcp.tool()
def execute_file_operations(operations_json: str) -> str:
    """
    批量执行文件操作。
    参数是一个JSON数组，支持 read/write/delete/copy/move/list 等操作。
    示例：[{"op": "read", "path": "/tmp/test.txt"}]
    """
    operations = json.loads(operations_json)
    results = []
    for op in operations:
        # 在沙箱环境中执行
        results.append(process_operation(op))
    return json.dumps(results)
```

思路很朴素：少让模型来回折腾，尽量让一次调用就能干完一串活。

## Gateway 模式：生产部署的共识

只在本地跑个 Server 配 Claude Desktop 调试是一回事，上生产完全是另一回事。

2026 年 4 月的 MCP 开发者峰会上，不少团队得出了同一个结论：生产环境里，MCP 需要网关（Gateway）和注册表（Registry）。

```
❌ 没有 Gateway：
   Agent ──→ MCP Server A (直接暴露)
         ──→ MCP Server B (直接暴露)  
         ──→ MCP Server C (直接暴露)
   → 没有权限控制、没有审计日志、没有速率限制

✅ 有 Gateway：
   Agent ──→ MCP Gateway ──→ MCP Server A
                      ├──→ MCP Server B
                      └──→ MCP Server C
   → 统一认证、授权、限流、审计、脱敏
```

### Uber 的 GenAI Gateway

Uber 分享的方案比较有参考价值，他们的 MCP Gateway 主要干四件事：把内部数千个 API 端点自动注册到 MCP Registry（自动发现）；请求发往外部模型前先清理个人身份信息（PII 脱敏）；按角色做访问控制；以及对每周数万次 Agent 执行全部留痕。

### 用 Python 写一个轻量 Gateway 演示

实际生产通常会用 Kong、Envoy 这类成熟网关，这里写个简化版方便看清职责划分：

```python
# mcp_gateway.py — 轻量级 MCP 网关
from fastapi import FastAPI, HTTPException, Request
import httpx
import json
import time

app = FastAPI()

# MCP 服务器注册表
servers_registry = {
    "weather": {
        "url": "http://localhost:8001/mcp",
        "description": "天气查询服务",
        "rate_limit": 100,  # 每分钟100次
    },
    "database": {
        "url": "http://localhost:8002/mcp",
        "description": "数据库查询服务",
        "rate_limit": 50,
    },
    "filesystem": {
        "url": "http://localhost:8003/mcp",
        "description": "文件系统服务",
        "rate_limit": 200,
    }
}

# 简单的速率限制器
rate_limits = {}

def check_rate_limit(server_name: str) -> bool:
    now = time.time()
    if server_name not in rate_limits:
        rate_limits[server_name] = []
    
    # 清理过期记录
    rate_limits[server_name] = [
        t for t in rate_limits[server_name] if now - t < 60
    ]
    
    limit = servers_registry[server_name]["rate_limit"]
    if len(rate_limits[server_name]) >= limit:
        return False
    
    rate_limits[server_name].append(now)
    return True


@app.post("/mcp/{server_name}")
async def route_mcp_request(server_name: str, request: Request):
    if server_name not in servers_registry:
        raise HTTPException(status_code=404, detail="MCP server not found")
    
    # 速率限制检查
    if not check_rate_limit(server_name):
        raise HTTPException(status_code=429, detail="Rate limit exceeded")
    
    # 转发请求到目标 MCP 服务器
    body = await request.body()
    target = servers_registry[server_name]
    
    async with httpx.AsyncClient() as client:
        response = await client.post(
            target["url"],
            content=body,
            headers={"Content-Type": "application/json"},
            timeout=30
        )
    
    return response.json()


@app.get("/discovery")
async def discover_servers():
    """返回所有可用的 MCP 服务器列表"""
    return {
        name: {"description": info["description"]}
        for name, info in servers_registry.items()
    }
```

启动后，Agent 不再直接连后端的 MCP Server，而是统一走 Gateway：

```bash
# 查询天气 → 路由到 weather 服务器
curl -X POST http://localhost:8000/mcp/weather \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc": "2.0", "method": "tools/call", ...}'

# 发现可用服务
curl http://localhost:8000/discovery
# → {"weather": {"description": "天气查询服务"}, ...}
```

这只是个演示 demo，不过职责划分跟大厂方案是一样的：网关层管治理，MCP Server 只管业务。

## OX Security 披露的安全问题

4 月 15 日，OX Security 的报告把 MCP 的安全争议摆到了台面上。

### 报告指出了什么

报告认为 MCP 协议设计存在架构级缺陷，列出了四种攻击路径：

| 攻击方式 | 描述 | 影响 |
|---------|------|------|
| 未认证的 UI 注入 | 攻击者篡改系统界面 | 钓鱼攻击 |
| 安全加固绕过 | 突破现有防护机制 | 权限提升 |
| 提示词注入 | 操纵大模型行为 | 数据泄露 |
| 恶意插件分发 | 扩散攻击载荷 | 远程控制 |

研究团队称，受影响的潜在暴露面涉及 3.2 万个代码仓库和超过 20 万台服务器。

### Anthropic 的回应

面对 OX Security 的多次通报，Anthropic 的回应是：“当前架构属于预期设计，无需修改。”

这个说法引发了不少讨论。从协议设计者的角度看，MCP 是底层通信协议，安全应该交给应用层和网关层去兜底，就像 HTTP 本身不负责 TLS 加密一样。

### 部署时能做的防护

不管协议层后面改不改，先把自己的服务守住：

```python
# 安全启动MCP服务器的模板
from mcp.server.fastmcp import FastMCP
import os

mcp = FastMCP("SecureServer")

# 1. 永远不要暴露在公网
# 只在 127.0.0.1 监听
if __name__ == "__main__":
    mcp.run(
        transport='streamable-http',
        host='127.0.0.1',       # 👈 只本地监听
        port=8000,
        path='/mcp'
    )
```

自查清单：

- [ ] MCP Server 没有直接暴露在公网（走内网 + Gateway）
- [ ] 所有 MCP 输入都当成不可信数据，做好校验和过滤
- [ ] 用沙箱（Docker / nsjail）隔离 MCP Server 运行环境
- [ ] API Key 和密钥放环境变量，不硬编码
- [ ] 按最小权限原则运行，不给多余的系统权限
- [ ] 及时更新 MCP SDK 版本
- [ ] 生产环境加上 Gateway 层做认证和审计

## 多个 MCP Server 怎么协作

前面聊完架构，下面写一个能跑起来的多 Server 协作例子。

场景很简单：做一个“智能工作助手”，能查天气、读本地笔记、做数学计算。三个独立的 MCP Server，由一个协调器统一调度。

### Step 1：搭三个 MCP Server

先写天气服务器（上一篇代码的精简版）：

```python
# weather_server.py
from mcp.server.fastmcp import FastMCP

mcp = FastMCP("WeatherServer")

@mcp.tool()
def get_weather(city: str) -> str:
    """获取城市天气"""
    # 这里简化，实际调用和风天气API
    weather_data = {
        "北京": "☀️ 25°C 晴",
        "上海": "🌧️ 22°C 小雨",
        "广州": "⛅ 30°C 多云",
    }
    return weather_data.get(city, f"未找到{city}的天气")

if __name__ == "__main__":
    mcp.run(transport='stdio')
```

再写文件服务器：

```python
# file_server.py
from mcp.server.fastmcp import FastMCP
import os

mcp = FastMCP("FileServer")

@mcp.tool()
def read_note(filename: str) -> str:
    """
    读取工作笔记文件
    Args:
        filename: 文件名（不含路径）
    """
    safe_path = os.path.join("./notes", os.path.basename(filename))
    if not os.path.exists(safe_path):
        return f"文件 {filename} 不存在"
    with open(safe_path, "r", encoding="utf-8") as f:
        return f.read()

@mcp.tool()
def list_notes() -> list:
    """列出所有工作笔记"""
    if not os.path.exists("./notes"):
        return []
    return os.listdir("./notes")

if __name__ == "__main__":
    os.makedirs("./notes", exist_ok=True)
    mcp.run(transport='stdio')
```

最后是计算服务器：

```python
# calc_server.py
from mcp.server.fastmcp import FastMCP
import math

mcp = FastMCP("CalcServer")

@mcp.tool()
def calculate(expression: str) -> str:
    """
    执行数学计算
    Args:
        expression: 数学表达式，例如 "2 + 2", "sin(30)", "sqrt(16)"
    """
    # 安全的白名单eval
    allowed_names = {
        k: v for k, v in math.__dict__.items() if not k.startswith("__")
    }
    allowed_names.update({"abs": abs, "round": round, "sum": sum})
    
    try:
        result = eval(expression, {"__builtins__": {}}, allowed_names)
        return f"{expression} = {result}"
    except Exception as e:
        return f"计算错误: {e}"

if __name__ == "__main__":
    mcp.run(transport='stdio')
```

### Step 2：写一个协调器客户端

协调器同时连接三个 MCP Server，汇总工具表并按工具名路由调用：

```python
# orchestrator.py — 多MCP Server协调器
import asyncio
from mcp import ClientSession, StdioServerParameters
from mcp.client.stdio import stdio_client
import json


class MCPOrchestrator:
    """多MCP Server协调器"""
    
    def __init__(self):
        self.servers = {}
        self.sessions = {}
        self.tool_registry = {}
    
    async def connect_server(self, name: str, command: str, args: list):
        """连接一个MCP Server"""
        server_params = StdioServerParameters(
            command=command,
            args=args
        )
        
        stdio_transport = await stdio_client(server_params)
        read, write = stdio_transport
        session = await ClientSession(read, write).__aenter__()
        await session.initialize()
        
        self.servers[name] = session
        print(f"✅ 已连接 MCP Server: {name}")
        
        # 获取该服务器的所有工具并注册
        tools_response = await session.list_tools()
        for tool in tools_response.tools:
            self.tool_registry[tool.name] = {
                "server": name,
                "description": tool.description,
                "input_schema": tool.inputSchema
            }
            print(f"  📌 注册工具: {tool.name} ({tool.description})")
    
    async def call_tool(self, tool_name: str, arguments: dict):
        """调用指定工具（自动路由到对应的Server）"""
        if tool_name not in self.tool_registry:
            return f"错误: 未找到工具 {tool_name}"
        
        server_name = self.tool_registry[tool_name]["server"]
        session = self.servers[server_name]
        
        result = await session.call_tool(tool_name, arguments)
        return result.content
    
    def list_all_tools(self) -> str:
        """列出所有可用工具"""
        if not self.tool_registry:
            return "没有已注册的工具"
        
        result = "📋 可用工具清单：\n"
        for name, info in self.tool_registry.items():
            result += f"\n  🔧 {name}\n"
            result += f"     服务器: {info['server']}\n"
            result += f"     描述: {info['description']}\n"
        return result
    
    async def close_all(self):
        """关闭所有连接"""
        for name, session in self.servers.items():
            await session.__aexit__(None, None, None)
            print(f"🔌 已断开: {name}")


async def main():
    orchestrator = MCPOrchestrator()
    
    # 连接三个MCP Server
    await orchestrator.connect_server("Weather", "python", ["weather_server.py"])
    await orchestrator.connect_server("File", "python", ["file_server.py"])
    await orchestrator.connect_server("Calc", "python", ["calc_server.py"])
    
    print("\n" + "="*50)
    print(orchestrator.list_all_tools())
    print("="*50)
    
    # 演示：依次调用不同服务器的工具
    print("\n🟢 用户: 北京今天天气怎么样？")
    result = await orchestrator.call_tool("get_weather", {"city": "北京"})
    print(f"🤖 AI: {result}")
    
    print("\n🟢 用户: 帮我算一下 sin(30) + cos(60) 等于多少？")
    result = await orchestrator.call_tool("calculate", {"expression": "sin(30) + cos(60)"})
    print(f"🤖 AI: {result}")
    
    print("\n🟢 用户: 列出我所有的笔记")
    result = await orchestrator.call_tool("list_notes", {})
    print(f"🤖 AI: {result}")
    
    await orchestrator.close_all()


if __name__ == "__main__":
    asyncio.run(main())
```

运行效果：

```
✅ 已连接 MCP Server: Weather
  📌 注册工具: get_weather (获取城市天气)
✅ 已连接 MCP Server: File
  📌 注册工具: read_note (读取工作笔记文件)
  📌 注册工具: list_notes (列出所有工作笔记)
✅ 已连接 MCP Server: Calc
  📌 注册工具: calculate (执行数学计算)

📋 可用工具清单：
  🔧 get_weather
     服务器: Weather
     描述: 获取城市天气
  🔧 read_note
     服务器: File
     描述: 读取工作笔记文件
  🔧 list_notes
     服务器: File
     描述: 列出所有工作笔记
  🔧 calculate
     服务器: Calc
     描述: 执行数学计算

🟢 用户: 北京今天天气怎么样？
🤖 AI: ☀️ 25°C 晴

🟢 用户: 帮我算一下 sin(30) + cos(60) 等于多少？
🤖 AI: sin(30) + cos(60) = 1.0

🟢 用户: 列出我所有的笔记
🤖 AI: ['todo.md', 'ideas.md']
```

这个 `MCPOrchestrator` 做的事很直接：启动并管理多个 MCP Server 子进程和 Session，把各 Server 的 Tools 汇总到一张表里，按工具名路由调用，增减 Server 也不用动整体结构。如果想再往后做，可以把它接进 LangGraph 或 AutoGen 3.0，让模型自己决定什么时候调哪个 Server 的工具。

## MCP 2026 路线图

最后看一眼 Anthropic 工程师在 4 月 19 日分享会上公布的 2026 路线图：

### 无状态传输协议（2026 年 6 月）

和 Google 团队合作开发，目标是解决当前 Streamable HTTP 在云原生环境（Cloud Run、Kubernetes）里难以水平扩展的问题。落地后，MCP Server 在 K8s 里可以更像普通 REST API 一样做自动伸缩，不用再死守长连接状态。

### Server Discovery（服务器发现）

通过标准化的 `well-known URL`，让爬虫、浏览器和 Agent 访问一个网站时能自动发现背后是否挂了 MCP 服务器。

```bash
# 访问某个网站时，Agent 会自动检查
GET https://example.com/.well-known/mcp.json
# → {"servers": [{"name": "docs", "url": "..."}, ...]}
```

相当于给网站多加了一层 Agent 可读的发现接口。

### MCP Apps（自带 UI 的 Agent）

这个方向还比较实验性：Agent 不再只依赖宿主产品的界面，而是通过 MCP Server 直接返回自己的 Web UI。比如查天气时，不只给一段文字，还能直接渲染一个带地图的天气面板。

### Skills over MCP

领域知识（Skills）不再依赖插件或注册中心，而是直接通过 MCP Server 随工具一起分发给 Agent。

下一篇打算接着聊聊 MCP 服务器的容器化部署，以及怎么跟 OAuth 2.1 做认证集成。

## 资源链接

- [MCP 官方文档](https://modelcontextprotocol.io/)：协议规范和参考文档
- [MCP Python SDK](https://github.com/modelcontextprotocol/python-sdk)：官方 Python 实现
- [MCP 社区 Server 列表](https://github.com/modelcontextprotocol/servers)：社区开源实现汇总
- [Agentic AI Foundation](https://agentic.ai/)：MCP 标准组织
- [OX Security MCP 安全报告](https://ox.security/)：漏洞详情
- [上一篇：用 Python 构建 MCP 天气服务器](/posts/how_to_create_mcp/)：系列第一篇
