---
title: 'Google Antigravity（反重力）设置中文教程：界面汉化 + 智能体中文回复'
author: 'freebird2913'
published: 2026-12-20
description: 'Gemini 4 大火之后，Google Antigravity（反重力）成了很多人装的 AI 编程工具，但它默认全英文界面，智能体还时不时回英文。这篇教程分两层讲清 Antigravity 设置中文的方法：用 ~/.gemini/GEMINI.md 全局规则让智能体默认中文回复，再给 IDE 版和独立桌面端分别做界面汉化，附切回英文和升级失效的处理办法。'
image: ''
tags: ['Antigravity', 'Google', 'Gemini', 'AI编程', '汉化', '中文设置']
category: '技术教程'
draft: false
lang: 'zh-CN'
excerpt: 'Antigravity 设置中文要分两层：智能体回复中文靠全局规则文件，界面菜单汉化 IDE 版和桌面端各有各的办法。这篇把两条路线都写清楚了。'
keywords: ['Antigravity 设置中文', '谷歌反重力汉化', 'Google Antigravity 中文', 'Antigravity 界面中文', 'GEMINI.md 中文规则']
readingTime: 6
---

Gemini 4 这波热度起来之后，Google 的 Antigravity（大家都叫它反重力）跟着被装爆了。模型确实能打，但装完打开一看，界面全是英文不说，你用中文给它派活，它制定的实施计划、进度汇报时不时还切回英文，读起来很别扭。

其实 Antigravity 设置中文是两件完全独立的事，很多人只做了一件，然后纳闷为什么还是半英文：

1. **智能体回复中文**：让它写计划、汇报、生成文档时默认用简体中文。
2. **界面菜单汉化**：把软件本身的按钮、设置面板翻译成中文。

两层分开配，互不影响。下面分别讲。

## 第一层：让智能体默认中文回复（全局规则）

Antigravity 每次新建对话都会自动读取用户目录下的全局规则文件 `~/.gemini/GEMINI.md`，不需要写任何 YAML 头，写进去就生效。macOS 和 Linux 在终端执行：

```bash
mkdir -p ~/.gemini
cat << 'EOF' > ~/.gemini/GEMINI.md
## 全局中文交互与交付规范
- 所有对话回复、实施计划、任务进度汇报与说明类文档一律使用自然清晰的简体中文撰写。
- 代码变量与函数名、终端命令参数、文件路径、JSON 与 YAML 配置键名、Git 分支名及原始报错日志严格保持英文原样，不强行翻译技术标识符。
EOF
```

Windows 的路径是 `C:\Users\你的用户名\.gemini\GEMINI.md`，手动建好文件夹和文件，把上面两条规则粘进去就行。

第二条规则别省。只写「全部用中文」的话，模型偶尔会把变量名、报错信息也一起翻译，出了问题反而没法搜。把技术标识符锁死英文，中文只管叙述部分，这是最稳的写法。

这份规则对桌面端、IDE 版、编辑器扩展都生效，配一次就不用再管了。

## 第二层：界面菜单汉化

Antigravity 目前没有官方的中文界面选项，汉化要看你用的是哪个客户端，两条路线不一样。

### Antigravity IDE 版：装中文语言包

IDE 版是 VS Code 内核，走标准语言包流程，和 VS Code 设置中文一模一样：

1. 按 `Ctrl + Shift + P`（macOS 是 `Cmd + Shift + P`）打开命令面板。
2. 输入 `Configure Display Language`，回车。
3. 选 **中文(简体) (zh-cn)**，繁体用户选中文(繁體) (zh-hant)。
4. 点 Install 安装语言包，按弹窗提示 Restart 重启，界面就变中文了。

有个小遗憾：官方语言包只翻译编辑器本体的菜单，Antigravity 自己的 Agent 面板、权限档位这些专有部分还是英文。介意的话，扩展市场里搜 `AntigravityLanguagePack`，社区做的语言包把 Agent 面板也覆盖了，装完同样是点 Change Language and Restart 生效。注意如果已经装了微软的中文包，先卸载再装社区包，避免冲突。

想切回英文，同样在命令面板跑 `Configure Display Language`，选回 `en` 即可。

### 独立桌面端：用零改包的汉化工具

独立桌面端没有扩展市场，菜单汉化只能靠社区工具。这里有个坑先说清楚：早期那种直接解包修改 `app.asar` 的汉化方式不要用，macOS 上会破坏代码签名导致打不开，而且官方每次小版本升级后都得重新打补丁。

现在比较省心的是开源工具 **Antigravity-Hans**，它通过本机调试接口实时注入翻译，不改原始安装包、不破坏签名，官方升级后一般也不受影响。用法大致是：

1. 去它的 GitHub Releases 下载对应系统的单文件版本（Windows 双击 exe，macOS 和 Linux 下载后 `chmod +x` 再运行），不需要装 Node 或 Python。
2. 汉化生效后，窗口顶部标题栏会多一个翻译图标，点它就能免重启在中文和英文界面之间切换。
3. 建议在菜单里勾上「选项名保留英文」：设置项说明是中文，但 `Request Review`、`Auto`、`Turbo` 这类权限档位保持英文原名，看教程对号入座时不会对不上。

## 几个常见问题

**升级之后汉化没了？** IDE 版语言包是扩展，跟着扩展机制自动更新，一般不会丢；桌面端如果用了改包类工具，升级后大概率要重打，这也是推荐零改包方案的原因。

**智能体还是偶尔回英文？** 先确认 `GEMINI.md` 的位置对不对：是用户主目录下的 `.gemini` 文件夹，不是项目目录。老对话不会重新加载规则，新开一个对话再试。

**只想让它回中文，界面英文无所谓？** 那只做第一层就够了，五分钟的事，界面汉化完全可以不装。

说到底，Antigravity 的中文支持现在是「模型懂中文、界面没跟上」的状态。全局规则解决回复，语言包或零改包工具解决菜单，两层都配好，用起来就顺了。等官方哪天把中文界面做进设置里，这些社区方案自然就退场了。

如果你还在挑 AI 编程工具，可以顺便看看我之前写的 [VS Code 里用 AI 编辑器插件](/posts/how-to-use-ai-editor-plugin-in-vscode/) 和 [Zoo Code 使用指南](/posts/zoocode-use-guide/)，几家放在一起对比着选。

## 来源

- [Antigravity汉化教程：谷歌反重力设置中文与双视图新手第一课](https://stackonward.com/zh/posts/antigravity-chinese-localization-first-15-minutes/)
- [Antigravity 2.0 怎么设置简体与繁体中文](https://wavovo.com/guides/10338-antigravity-2-0-chinese-traditional-language-settings)
