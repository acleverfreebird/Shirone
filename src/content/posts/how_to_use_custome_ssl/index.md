---
title: "Netlify 自定义域名添加 SSL 证书开启 HTTPS 完整指南"
published: 2026-02-23
description: "记录如何在 Netlify 上为自定义域名配置自定义 SSL 证书，解决多平台部署时的证书续期问题，并说明 Intermediate certs 的获取方法。"
tags: ["Netlify", "SSL证书", "HTTPS", "静态博客", "部署"]
category: "技术教程"
draft: false
lang: "zh-CN"
---

# Netlify 自定义域名添加 SSL 证书开启 HTTPS 完整指南

把静态博客同时绑到 Vercel 和 Netlify 做双平台容灾时，Netlify 自带的 Let's Encrypt 证书经常因为 DNS 解析分流而续期失败。最省事的办法就是自己签一张证书手动传上去。下面记录一下在 Netlify 后台上传自定义 SSL 证书以及补齐中间证书（Intermediate certs）的步骤。

## 为什么会用到 Netlify 和自定义证书

Netlify 是常见的静态站点托管平台，连上 Git 仓库推送就能自动构建部署，也带 CDN 和默认的 Let's Encrypt 证书。和 GitHub Pages 相比，大致差异是这样：

| 特性 | Netlify | GitHub Pages |
|------|---------|--------------|
| 国内访问速度 | 较快 | 较慢 |
| 自动 HTTPS | 支持 | 支持 |
| 自定义构建 | 灵活 | 有限 |
| 回滚机制 | 完善 | 基础 |

我这个博客同时部署在 Vercel 和 Netlify 上做备份，某个平台出故障时还能切过去。不过双平台共用一个域名后，Netlify 的自动证书续期很容易失败。除了这种情况，如果是想用特定 CA 签发的证书（如 ZeroSSL、Cloudflare），或者要用通配符证书统一管多个子域名，也得手动上传证书。

## 准备材料

开始前需要提前准备好：

- [ ] 网站已部署在 Netlify 并绑好自定义域名
- [ ] 一张 SSL 证书（可以在 [ZeroSSL](https://zerossl.com/) 免费申请）
- [ ] 证书对应的两个文件：`Certificate`（通常是 `.crt` 或 `.pem`）和 `Private key`（通常是 `.key`）

## 配置步骤

### 1. 进入 HTTPS 设置页面

登录 Netlify 控制台，进入目标项目：

1. 点击左侧菜单栏的 **Project navigation**
2. 选择 **Domain management**
3. 向下滚动找到 **HTTPS** 设置区域

![HTTPS 设置入口](./https.png "HTTPS 设置")

### 2. 打开自定义证书上传

在 HTTPS 设置区域，点击 **Update custom certificate** 按钮：

![更新证书按钮](./Update.png "Update custom certificate")

### 3. 获取 Intermediate Certs

在证书配置表单中，你需要填写三项内容：

| 字段 | 说明 | 获取来源 |
|------|------|----------|
| Certificate | 域名证书 | SSL 提供商下载 |
| Private key | 私钥 | SSL 提供商下载 |
| Intermediate certs | 中间证书 | [What's My Chain Cert?](https://whatsmychaincert.com/) |

**Intermediate certs 获取方法**：

1. 访问 [What's My Chain Cert?](https://whatsmychaincert.com/)
2. 在输入框中粘贴你的 **Certificate** 内容
3. 点击 **Generate Chain** 按钮
4. 浏览器会自动下载一个证书文件

![生成中间证书](./Generate.png "Generate Intermediate certs")

5. 用文本编辑器打开下载的文件，复制全部内容

### 4. 填写并安装证书

回到 Netlify 控制台，依次填入：

1. **Certificate**：粘贴你的域名证书内容
2. **Private key**：粘贴私钥内容
3. **Intermediate certs**：粘贴刚才获取的中间证书内容

确认无误后，点击 **Install certificate** 完成安装。

> 注意：装好之后可能要等几分钟才会生效。

## 验证

装完用 HTTPS 打开域名看看证书是否正常，也可以丢进 [SSL Labs](https://www.ssllabs.com/ssltest/) 检查一下证书链。记得顺手记一下到期时间。

## 常见问题

**安装后网站打不开怎么办？**  
检查证书链是否完整，确认域名证书、私钥和中间证书是一套且格式没贴错。

**Intermediate certs 是什么？**  
用来把域名证书和根证书连起来的中间证书，缺少它的话部分浏览器会提示不信任。

**到期后怎么续期？**  
重新签一张，按上面的步骤把新证书覆盖贴进去就行。

## 小结

手动传证书唯一容易卡住的地方就是 Netlify 必填的 `Intermediate certs`，用 [What's My Chain Cert?](https://whatsmychaincert.com/) 生成一下证书链贴进去就能解决。如果用的是 90 天有效期的免费证书，记得在日历里设个到期提醒。