---
title: "Rust 1.93.1 发布：三个 Bug 修了，建议赶紧升级"
published: 2026-02-27
description: 'Rust 1.93.1 发布，修复了 1.93.0 引入的三个问题：rustfmt 崩溃（ICE）、Clippy panicking_unwrap 误报和 wasm32-wasip2 文件描述符泄漏，可通过 rustup update stable 升级。'
tags: ["Rust", "编译器"]
category: "技术教程"
draft: false
lang: "zh-CN"
---

Rust 1.93.1 是个小版本，主要修掉了 1.93.0 引入的三个问题。还在用 1.93.0 的话，直接跑 `rustup update stable` 升上去就行。

## 修复内容

### 1. rustfmt 崩溃（ICE）

1.93.0 在处理部分关键字时会触发编译器内部错误（ICE），rustfmt 格式化代码时比较容易撞上。1.93.1 修掉了这个关键字处理问题。

### 2. Clippy `panicking_unwrap` 误报

`panicking_unwrap` 规则本来用于提示可能 panic 的 `unwrap`，但 1.93.0 遇到隐式解引用（比如智能指针自动转成普通引用）时会误报。1.93.1 修正了这个判断逻辑。

### 3. `wasm32-wasip2` 文件描述符泄漏

1.93.0 更新的部分 WebAssembly 相关底层依赖在 `wasm32-wasip2` 目标上会导致文件描述符泄漏，程序长时间运行或频繁读写文件时可能耗尽资源。1.93.1 回退了有问题的依赖。

不过官方公告提到，这一项只修复了 rustup 分发的官方工具链；自建工具链的话需要自行核查对应依赖。

## 升级

```bash
rustup update stable
```

常用 rustfmt、开了较严格 Clippy 检查，或者在维护 WebAssembly 项目的话，升一下更稳妥。

---

[原文链接]: https://blog.rust-lang.org/2026/02/12/Rust-1.93.1/
