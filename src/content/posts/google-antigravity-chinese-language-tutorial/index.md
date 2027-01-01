---
title: 'Antigravity（反重力）设置中文教程'
author: 'freebird2913'
published: 2026-12-20
description: 'Google Antigravity（反重力）设置中文教程，2027 年 1 月更新：官方已内置简体中文界面，桌面端在 Settings → Appearance → Language 直接切换；智能体回复中文靠 ~/.gemini/GEMINI.md 全局规则。附 IDE 版语言包、找不到 Language 选项的排查和旧汉化工具的退场说明。'
image: ''
tags: ['Antigravity', 'Google', 'Gemini', 'AI编程', '汉化', '中文设置']
category: '技术教程'
draft: false
lang: 'zh-CN'
excerpt: '官方中文界面已经上线，桌面端设置里直接切。智能体回复中文还是靠全局规则文件，两层分开配。'
keywords: ['Antigravity 设置中文', '谷歌反重力汉化', 'Google Antigravity 中文', 'Antigravity 界面中文', 'GEMINI.md 中文规则']
readingTime: 6
---

Gemini 4 这波热度起来之后，Google 的 Antigravity（大家都叫它反重力）跟着被装爆了。模型确实能打，但装完打开一看，界面全是英文不说，你用中文给它派活，它制定的实施计划、进度汇报时不时还切回英文，读起来很别扭。

> **2027 年 1 月 1 日更新**：官方中文界面已经上线了。2026 年 12 月 22 日的 2.43.0 开始推出多语言界面，12 月 24 日的 2.43.1 修了部分人看不到语言菜单的问题。桌面端和网页版现在内置 30 种语言，包括简体中文，设置里直接切，不用再装社区汉化工具。下面第二层已经按官方方法重写，旧工具只在末尾留一句退场说明。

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

## 第二层：界面菜单汉化（官方已内置）

### 桌面端和网页版：设置里直接切

先把桌面端更新到 2.43.1 或以上，然后：

1. 打开设置：`Ctrl + ,`（macOS 是 `Cmd + ,`），或点左侧边栏底部的 Settings。
2. 进入 Appearance（外观），找到 Language（语言）下拉菜单。
3. 选 **Chinese (Simplified)**，繁体用户选 Chinese (Traditional)，注意别选错。
4. 想长期跟随系统语言就选 System default，系统是中文的话它会自动切过去，窗口上方会提醒一次。

有两个前提要知道：一是这个功能向个人 Google 账号分批开放，公司账号不在官方列出的范围里；二是分批开放意味着更新到最新版也可能暂时看不到 Language 菜单，这不是你设置错了，等推送到你的账号再切就行。

### IDE 版：跟随编辑器显示语言

IDE 版没有单独的语言菜单，官方的说法是跟随 IDE 本身的显示语言。IDE 版是 VS Code 内核，走标准语言包流程，和 VS Code 设置中文一模一样：

1. 按 `Ctrl + Shift + P`（macOS 是 `Cmd + Shift + P`）打开命令面板。
2. 输入 `Configure Display Language`，回车。
3. 选 **中文(简体) (zh-cn)**，繁体用户选中文(繁體) (zh-hant)。
4. 点 Install 安装语言包，按弹窗提示 Restart 重启，界面就变中文了。

有个小遗憾：官方语言包只翻译编辑器本体的菜单，Antigravity 自己的 Agent 面板、权限档位这些专有部分可能还是英文。介意的话，扩展市场里搜 `AntigravityLanguagePack`，社区做的语言包把 Agent 面板也覆盖了，装完同样是点 Change Language and Restart 生效。注意如果已经装了微软的中文包，先卸载再装社区包，避免冲突。

想切回英文，同样在命令面板跑 `Configure Display Language`，选回 `en` 即可。

手机版跟随手机的系统语言，CLI 目前只有英文界面，这两个不用找语言菜单。

### 旧汉化工具可以退场了

官方中文出来之前，桌面端只能靠社区工具，比如零改包注入翻译的 Antigravity-Hans，或者更早期直接改 `app.asar` 的补丁。官方界面上线之后这些都不需要了。装过改包类补丁的人注意：官方更新会把 `app.asar` 整个覆盖，界面会自己回到英文或官方中文；如果更新后界面怪怪的，先把补丁的还原步骤走一遍，再更新到 2.43.1 以上切官方中文。公司账号暂时用不了官方中文的，先别急着还原补丁，还原完可能既没有中文也没有语言菜单。

## 几个常见问题

**更新到最新版还是找不到 Language？** 先确认版本在 2.43.1 以上，再看账号类型：官方中文目前只列个人 Google 账号，且分批开放。个人账号也看不到的话，就是还没推送到你，等几天再看，不用重装。

**升级之后汉化没了？** IDE 版语言包是扩展，跟着扩展机制自动更新，一般不会丢；桌面端官方中文是内置的，升级不会丢。用旧改包补丁的，升级后补丁会被覆盖，正好顺势切官方中文。

**智能体还是偶尔回英文？** 先确认 `GEMINI.md` 的位置对不对：是用户主目录下的 `.gemini` 文件夹，不是项目目录。老对话不会重新加载规则，新开一个对话再试。

**只想让它回中文，界面英文无所谓？** 那只做第一层就够了，五分钟的事，界面汉化完全可以不装。

说到底，这篇教程写的时候 Antigravity 还是「模型懂中文、界面没跟上」，十天后官方就把中文界面做进了设置里。全局规则解决回复，官方语言菜单解决菜单，两层都配好，用起来就顺了。社区汉化方案，正式退场。

如果你还在挑 AI 编程工具，可以顺便看看我之前写的 [VS Code 里用 AI 编辑器插件](/posts/how-to-use-ai-editor-plugin-in-vscode/) 和 [Zoo Code 使用指南](/posts/zoocode-use-guide/)，几家放在一起对比着选。

## 来源

- [Antigravity 中文介面怎麼開？官方繁中已上線](https://gwarket.com/articles/antigravity-traditional-chinese-interface/)
- [Google Antigravity 介面正式支援繁體中文：30 種語言怎樣切換](https://www.luciusstudio.com/blog/google-antigravity-traditional-chinese-language-settings/)
- [Antigravity汉化教程：谷歌反重力设置中文与双视图新手第一课](https://stackonward.com/zh/posts/antigravity-chinese-localization-first-15-minutes/)（初版来源）
