---
title: "如何把 New API 接入 Cherry Studio 完整教程"
author: "freebird2913"
published: 2026-06-07
description: "记录如何把 New API 接入 Cherry Studio：创建令牌、复制 Base URL、添加模型列表，以及几个常见报错的排查办法。"
image: ""
tags: ["Cherry Studio", "New API", "One API", "大语言模型", "开发工具"]
category: "AI工具"
draft: false
lang: "zh-CN"
excerpt: "把 New API 接到桌面端 AI 客户端 Cherry Studio 上，只需填一套地址和 Key，就能切换后台聚合的不同模型。"
keywords:
  [
    "New API 接入 Cherry Studio",
    "One API Cherry Studio",
    "Cherry Studio 自定义 API",
    "OpenAI 兼容接口",
    "大模型客户端配置",
  ]
readingTime: 6
series: "AI与编程"
seriesOrder: 2
---

## 1. 为什么把 New API 接进 Cherry Studio？

- **New API** 是基于 One API 的接口聚合分发系统，可以把 OpenAI、Claude、DeepSeek、Gemini 等不同渠道的模型统一转成标准的 OpenAI 接口格式。
- **Cherry Studio** 是目前比较好用的跨平台桌面 AI 客户端，内置了多助手管理、代码高亮和文档解析。

把两者结合起来，最省心的地方在于本地只需要填一套服务商地址和 Key，就能直接调用后台聚合的所有模型，不用在客户端里挨个配不同厂商的密钥。

---

## 2. 准备工作：从 New API 获取接入凭证

在开始配置 Cherry Studio 之前，我们需要在 New API 的后台生成相应的令牌（API Key）并获取 API 的基础 URL。

### 步骤 2.1：获取 New API 基础 URL（Base URL）

New API 的基础 URL 通常就是你访问 New API 网页的前缀加上 `/v1`。

- 例如，如果你的 New API 访问地址是：`https://llmai.freebird2913.tech`
- 那么你的 API 基础 URL 就是：`https://llmai.freebird2913.tech`

> 提示：如果是本地部署且没有域名，一般是 `http://localhost:3000/v1`。

### 步骤 2.2：创建/获取 New API 令牌（API Key）

1. 登录你的 **New API** 管理后台。
2. 导航至左侧菜单的 **“令牌”**（Tokens）页面。
3. 点击 **“添加新的令牌”** 按钮。
4. 在弹出的窗口中设置令牌参数：
   - **名称**：起一个好记的名字，例如 `CherryStudio-Local`。
   - **过期时间**：建议设为“永不过期”，或者根据安全策略设定。
   - **额度限制**：可以设为“无限额度”，或者按需设一个上限以防超支。
5. 点击 **“提交”**。
6. 令牌创建成功后，在令牌列表中找到刚才创建的令牌，点击右侧的 **“复制”** 按钮。你将得到一个以 `sk-` 开头的长字符串，这就是你的 **API Key**。

---

## 3. 在 Cherry Studio 中配置 New API

Cherry Studio 对 OpenAI 兼容协议的支持比较省心。有两种接法：直接改内置的 **OpenAI** 选项，或者新建一个 **自定义 (OpenAI)** 服务商。一般建议新建自定义服务商，和官方 OpenAI 配置分开，免得以后搞混。

### 步骤 3.1：选择 New API

1. 打开 **Cherry Studio** 客户端。
2. 点击左下角的 **设置**（Settings）图标。
3. 在左侧导航栏选择 **“模型服务”**（Providers）。
4. 选择 **“New API”**。

### 步骤 3.2：配置 API 密钥和基础 URL

在 `New API` 选项下，填好第 2 步拿到的信息：

- **API 密钥 (API Key)**：粘贴以 `sk-` 开头的令牌。
- **API 地址 (Base URL)**：填入你的 New API 基础 URL（例如 `https://llmai.freebird2913.tech`）。

> 注意：部分 Cherry Studio 版本在输入 API 地址时，可能默认在末尾追加了 `/v1/chat/completions`，按界面上的提示决定要不要带 `/v1`。通常填到源地址即可（如 `https://llmai.freebird2913.tech`）。

配置可以参考下图：

![如图](image.png)

---

## 4. 在 Cherry Studio 中添加和管理模型

连接参数填完后，还需要把 New API 里可用的模型加到 Cherry Studio 中。

### 步骤 4.1：获取模型列表

在 Cherry Studio 的自定义服务商配置界面：

- 通常会有一个 **“管理模型”** 或 **“手动添加模型”** 的按钮。
- 点击 **“管理”** 按钮。

### 步骤 4.2：手动添加模型名称

由于 New API 承载了各种不同渠道的模型，Cherry Studio 无法总是自动获取到所有可用模型。你需要根据你在 New API 中配置好的可用模型，手动将它们的名字添加到列表中：

1. 在“添加模型”输入框中输入模型标识符（需与 New API 中的模型代码完全一致），例如：
   - `gpt-4o`
   - `claude-3-5-sonnet`
   - `deepseek-chat`
   - `gemini-1.5-pro`
2. 点击 **“添加”** 或保存。
3. 勾选激活这些模型，使它们在对话窗口的下拉菜单中可见。

---

## 5. 测试与使用

全部配置完成后，即可开始测试是否接入成功。

1. 点击 Cherry Studio 左侧边栏的 **对话**（Chat）图标。
2. 点击上方的新建对话按钮。
3. 在对话框顶部的模型下拉菜单里，选刚才配好的 `New API` 下的模型（比如 `deepseek-chat` 或 `gpt-4o`）。
4. 发一条测试消息（如 `你好，请问你是谁？`）。
5. 能正常回复，说明已经接通。

---

## 6. 常见问题排查 (FAQ)

### Q1: 发送消息时提示 `404 Not Found` 或者是 `401 Unauthorized`？

- **401 错误**：通常是 **API 密钥** 填写错误，请重新在 New API 复制令牌，确认没有多余的空格，并且该令牌在 New API 中没有被冻结或过期。
- **404 错误**：通常是 **API 地址 (Base URL)** 填写错误，或者请求的模型名称不正确。检查你的 API 地址是否写成了 `https://llmai.freebird2913.tech`，或者多写了 `/v1/chat/completions`。

### Q2: 提示额度不足 (Quota Insufficient)？

通常是你在 New API 创建的令牌额度用完了，或者绑定的渠道余额不足。去 New API 后台看下令牌剩余额度和渠道状态就行。

### Q3: 为什么部分模型无法使用流式传输（打字机效果）？

大部分主流模型都支持流式输出。如果失效了，先检查 New API 的渠道配置，再确认 Cherry Studio 模型设置里没关掉流式传输。

---

## 7. 小结

配好之后，后续如果新加了模型渠道，只需要在 New API 后台绑好上游，再回到 Cherry Studio 的模型管理里把模型名加进去就能直接切换使用。
